# Runbook: ingress-nginx → Traefik switchover (MEx staging & production)

Moves `mex-invenio` from the retired ingress-nginx controller to Traefik on the PlusServer (PSKE) clusters.
Run it end to end on **staging first**, let staging soak, then repeat for **production**.

**Strategy:** Traefik is installed alongside ingress-nginx and tested on a temporary IP. At cutover, the
existing floating IP moves from ingress-nginx's load balancer to Traefik's, so **no DNS change is needed**.
The cost is a short outage while OpenStack rebuilds the load balancer (staging took about 2 minutes on 2026-12-17; allow 5–10 minutes).

| | Staging | Production |
|---|---|---|
| Kubeconfig | staging cluster kubeconfig | production cluster kubeconfig |
| Hostname | `mex-stage.rki.de` | `mex.rki.de` |
| Floating IP | whatever `mex-stage.rki.de` resolves to | whatever `mex.rki.de` resolves to |
| TLS secret | `stage-tls` | `prod-tls` |
| Invenio values | `values-overrides-mexhost-staging.yaml` | `values-overrides-mexhost-production.yaml` |
| Traefik values | `traefik/values-mexhost.yaml` + `traefik/values-mexhost-staging.yaml`* | `traefik/values-mexhost.yaml` + `traefik/values-mexhost-production.yaml`* |
| Upload test | Yes | No (use staging's result) |
| Notice to RKI | Courtesy heads-up | Agree a maintenance window in advance |

\* The per-environment files (and the `values-overrides-mexhost-{staging,production}.yaml` Invenio files) are
gitignored because they hold credentials, allowlists and floating IPs. The Traefik ones are created in step 1.8.

## 0. Session setup

Run everything from the repo root on the `feature/nginx-to-traefik` branch (or `master` once merged). Set the
variables for the environment you're working on, **in every new shell**:

```bash
# Staging
export KUBECONFIG=<staging kubeconfig> ENV=staging HOST=mex-stage.rki.de
# Production
export KUBECONFIG=<production kubeconfig> ENV=production HOST=mex.rki.de

export FIP=$(dig +short "$HOST" | tail -1); echo "$FIP"

export BACKUP=~/mex-traefik-backup/$ENV && mkdir -p "$BACKUP"

# The Invenio upgrade used in 1.9 and 4.5. Extra helm arguments pass through, e.g. --dry-run=server.
# No secrets are passed: the values file references the existing Secrets (see README-mex.md "Secret management").
mex_upgrade() {
  (cd charts/invenio && helm upgrade -f values-overrides-mexhost-$ENV.yaml -n mex mex-invenio . "$@")
}
```

## 1. Preflight (no downtime, the day before)

**1.1 Confirm you're on the right cluster.** The output must be `$HOST`:

```bash
kubectl get ingress -n mex mex-invenio -o jsonpath='{.spec.rules[0].host}{"\n"}'
```

**1.2 Find what currently holds the floating IP.** Expect the ingress-nginx controller Service:

```bash
kubectl get svc -A -o wide | grep -F "$FIP"
export NGINX_NS=<namespace from output> NGINX_SVC=<service name from output>
```

If no Service shows `$FIP`, **stop**: the IP is attached some other way and the cutover steps below don't apply.

**1.3 Make sure deleting that Service keeps the floating IP.** Check the annotations and spec:

```bash
kubectl get svc -n "$NGINX_NS" "$NGINX_SVC" -o yaml | grep -E 'keep-floatingip|load-balancer-address|loadBalancerIP|externalTrafficPolicy'
```

- `loadbalancer.openstack.org/keep-floatingip: "true"` must be present. If not, add it now. Without it, deleting
  the Service at cutover hands the IP back to the pool and we lose it:
  `kubectl annotate svc -n "$NGINX_NS" "$NGINX_SVC" loadbalancer.openstack.org/keep-floatingip=true`
- Note whether the Service sets `spec.loadBalancerIP: $FIP`. Rollback (section 6) depends on it. (A
  `load-balancer-address` annotation doesn't count: the cloud controller writes that, it doesn't request an IP.)

**1.4 Look for other ingresses on ingress-nginx.** Anything other than `mex-invenio`/`mex-invenio-public` in
`mex` also needs migrating before ingress-nginx can be removed:

```bash
kubectl get ingress -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,CLASS:.spec.ingressClassName,HOSTS:.spec.rules[*].host
```

**1.5 Back up the current state:**

```bash
helm list -A | grep -i nginx | tee "$BACKUP/nginx-helm-release.txt"
kubectl get svc -n "$NGINX_NS" "$NGINX_SVC" -o yaml > "$BACKUP/nginx-svc.yaml"
kubectl get ingress -n mex -o yaml > "$BACKUP/mex-ingresses.yaml"
kubectl get cm -n "$NGINX_NS" -o yaml > "$BACKUP/nginx-configmaps.yaml"
helm history mex-invenio -n mex --max 1 | tee "$BACKUP/mex-invenio-revision.txt"
```

(Don't save `helm get values mex-invenio`: it contains the secrets passed with `--set`.)

**1.6 Confirm the Nodes and Pods CIDRs.** `proxyProtocol.trustedIPs` in `traefik/values-mexhost.yaml`
(`10.250.0.0/16`, `10.96.0.0/16`) must cover both the node IPs and the pod range. Cilium SNATs load-balancer
traffic to each node's `cilium_host` IP, which is in the pod range. Check with:

```bash
kubectl get nodes -o jsonpath='{range .items[*]}{.status.addresses[?(@.type=="InternalIP")].address}{" "}{.spec.podCIDR}{"\n"}{end}'
```

If either falls outside `trustedIPs`, fix the file and commit before continuing. A wrong value makes every
request look like it comes from inside the cluster, and the allowlist blocks everyone (check 3.5 catches this).

**1.7 Check the allowlist** in `values-overrides-mexhost-$ENV.yaml`
(`ingress.traefikMiddlewares.allowlist.ipAllowList.sourceRange`) against the live one. Someone may have patched
the live Ingress since the file was last updated:

```bash
kubectl get ingress -n mex mex-invenio -o jsonpath='{.metadata.annotations.nginx\.ingress\.kubernetes\.io/whitelist-source-range}{"\n"}' | tr ',' '\n' | sort
```

**1.8 Create the Traefik cutover values** (gitignored; keep the file, as every later `helm upgrade traefik` needs it):

```bash
cat > traefik/values-mexhost-$ENV.yaml <<EOF
service:
  annotations:
    loadbalancer.openstack.org/hostname: "$HOST"
  spec:
    loadBalancerIP: "$FIP"
EOF
```

**1.9 Check that the Invenio upgrade changes only the ingress.** The per-environment values file can drift
from what's deployed (on staging it was missing the `devSnapshot` settings, which would have deleted that
CronJob, and had a newer image tag than the one running). Dry-run the 4.5 upgrade and diff it against the
live release:

```bash
helm get manifest mex-invenio -n mex > "$BACKUP/manifest-live.yaml"
# Until Traefik is installed (section 2) the cluster doesn't know the Middleware kind, so leave it out here.
# The section 3 tests exercise the Middleware itself.
mex_upgrade --dry-run=server --set-json 'ingress.traefikMiddlewares={}' | sed -n '/^MANIFEST:/,/^NOTES:/p' | sed '1d;$d' > "$BACKUP/manifest-new.yaml"
python3 - "$BACKUP/manifest-live.yaml" "$BACKUP/manifest-new.yaml" <<'EOF'
import re, sys, yaml, difflib
SENSITIVE = re.compile(r"PASSWORD|SECRET|SALT|KEY|TOKEN|URI", re.I)
def scrub(o):  # hide inline env values that look secret, so the diff never prints a password
    if isinstance(o, dict):
        if isinstance(o.get("name"), str) and "value" in o and SENSITIVE.search(o["name"]): o = {**o, "value": "<redacted>"}
        return {k: scrub(v) for k, v in o.items()}
    return [scrub(v) for v in o] if isinstance(o, list) else o
load = lambda f: {(d["kind"], d["metadata"]["name"]): scrub(d) for d in yaml.safe_load_all(open(f)) if d}
old, new = load(sys.argv[1]), load(sys.argv[2])
if not new: sys.exit("The dry run produced no manifest: read helm's error above. (Don't read this as everything being removed.)")
for k in sorted(old.keys() | new.keys()):
    if k not in new: print("REMOVE", *k); continue
    if k not in old: print("ADD", *k); continue
    if k[0] == "Secret": continue  # never print secret contents
    lines = [l for l in difflib.unified_diff(yaml.safe_dump(old[k]).splitlines(), yaml.safe_dump(new[k]).splitlines(), lineterm="", n=0)
             if l[:1] in "+-" and l[:3] not in ("+++", "---") and "helm.sh/chart" not in l and "whitelist-source-range" not in l]
    if lines: print("CHANGE", *k); print(*("    " + l[:150] for l in lines), sep="\n")
EOF
```

Expected: both Ingresses move from `nginx` to `traefik` (and `mex-invenio-public` from `ImplementationSpecific` to
`Exact`), the ClusterIssuer's solver class changes, the Deployments' config checksums change (so their pods do
a rolling restart), and the Redis StatefulSets gain a no-op `seLinuxOptions: null`. If the live release still has
the Postgres password inline (deployed with the old `--set postgresqlExternal.password`), `INVENIO_DB_PASSWORD`
also changes to a `secretKeyRef`; better to ship that in a separate upgrade before the cutover. Anything else, such as a `REMOVE`, an
image change or env changes, means the values file has drifted. Copy the missing settings into the values file
from `helm get values mex-invenio -n mex` (that output contains secrets; don't save it), or pin them for the
cutover with extra `--set` arguments, e.g. `--set image.tag=<live tag>`. Rerun until only the expected changes
remain, and note any extra arguments, as 4.5 needs the same ones (but not the `--set-json`: at 4.5 the Middleware
must be created).

The diff output is safe to keep: secrets are skipped. `$BACKUP/manifest-*.yaml` do contain secrets, so they go
when `$BACKUP` is deleted (section 7).

## 2. Install Traefik alongside ingress-nginx (no downtime)

```bash
helm upgrade --install traefik oci://ghcr.io/traefik/helm/traefik --version 43.0.0 \
  --namespace traefik --create-namespace \
  -f traefik/values-mexhost.yaml --wait

kubectl get pods,svc -n traefik
export TEMP_IP=$(kubectl get svc -n traefik traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}'); echo "$TEMP_IP"
```

This gets a new **temporary** floating IP. Wait until `TEMP_IP` is set; Octavia takes a couple of minutes.
It isn't the default IngressClass and doesn't touch Ingress status, so ingress-nginx keeps serving everything.

## 3. Test Traefik on the temporary IP (no downtime)

Create a **copy** of the Invenio Ingress and allowlist, with test names and class `traefik`. The real Ingress is left alone.

```bash
cd charts/invenio
helm template mex-invenio . -n mex -f values-overrides-mexhost-$ENV.yaml \
  -s templates/ingress.yaml -s templates/ingress-traefik-middlewares.yaml \
  --set rabbitmq.auth.password=x \
  | sed -e 's/^  name: mex-invenio$/  name: traefik-test/' \
        -e 's/^  name: mex-invenio-public$/  name: traefik-test-public/' \
        -e 's/^  name: mex-invenio-allowlist$/  name: traefik-test-allowlist/' \
        -e 's/mex-mex-invenio-allowlist@/mex-traefik-test-allowlist@/' \
  > "$BACKUP/traefik-test.yaml"
cd ../..
grep -E '^  name:|middlewares|ingressClassName' "$BACKUP/traefik-test.yaml"   # sanity check names
kubectl apply -n mex -f "$BACKUP/traefik-test.yaml"
```

Run these checks **from an allowlisted machine**, sending requests to the temporary IP:

| # | Check | Command | Expect |
|---|---|---|---|
| 3.1 | Home page | `curl -sS -o /dev/null -w '%{http_code}\n' --resolve $HOST:443:$TEMP_IP https://$HOST/` | `200` |
| 3.2 | HTTP redirect | `curl -sI --resolve $HOST:80:$TEMP_IP http://$HOST/ \| grep -iE '^(HTTP\|location)'` | `308`, `Location: https://$HOST/` |
| 3.3 | Certificate | `openssl s_client -connect $TEMP_IP:443 -servername $HOST </dev/null 2>/dev/null \| openssl x509 -noout -subject -enddate` | The current `$HOST` cert, not `TRAEFIK DEFAULT CERT` |
| 3.4 | API | `curl -sS -o /dev/null -w '%{http_code}\n' --resolve $HOST:443:$TEMP_IP "https://$HOST/api/records?size=1"` | `200` |
| 3.5 | Real client IP | `kubectl logs -n traefik deploy/traefik --tail=20` | Requests logged with **your public IP** first, not `10.250.x.x` |
| 3.6 | Scheme behind proxy | `curl -sI --resolve $HOST:443:$TEMP_IP https://$HOST/login/ \| grep -i '^location'` | Any redirect points to `https://`, never `http://` |
| 3.7 | Slow page | Time a known slow record page with `--resolve` and `-w '%{http_code} %{time_total}\n'` | `200`, no `504` even past 60s |
| 3.8 | Not allowlisted | From a non-allowlisted network (phone hotspot): `curl -sS -o /dev/null -w '%{http_code}\n' --resolve $HOST:443:$TEMP_IP https://$HOST/` | `403` |
| 3.9 | Large upload (**staging only**) | Add `$TEMP_IP $HOST` to `/etc/hosts`, upload a ~2 GB file through the deposit form, then remove the hosts entry | Upload completes |

If 3.5 shows node IPs, or 3.8 returns 200, the PROXY protocol / `trustedIPs` setup is wrong. **Stop and fix it
before cutover.**

Then remove the test objects:

```bash
kubectl delete -n mex -f "$BACKUP/traefik-test.yaml"
```

## 4. Cutover (downtime window)

Production: agree the window with RKI first. Have section 6 open in another terminal. Record start time.

**4.1 Record the Invenio Helm revision to roll back to:**

```bash
export REV=$(helm history mex-invenio -n mex --max 1 -o json | python3 -c 'import json,sys; print(json.load(sys.stdin)[0]["revision"])'); echo "$REV"
```

**4.2 Free Traefik's temporary IP.** The Service is recreated with the real IP in 4.4. `keep-floatingip`
keeps the temporary IP in the project, and it gets released in section 7.

```bash
kubectl delete svc -n traefik traefik
```

**4.3 Release the floating IP from ingress-nginx. ⚠ The outage starts here.**

```bash
kubectl delete svc -n "$NGINX_NS" "$NGINX_SVC"
kubectl get svc -n "$NGINX_NS"   # repeat until it's gone
```

Check in the PlusServer/OpenStack console that `$FIP` is now *unattached* (still allocated to the project).

**4.4 Give the floating IP to Traefik:**

```bash
helm upgrade traefik oci://ghcr.io/traefik/helm/traefik --version 43.0.0 -n traefik \
  -f traefik/values-mexhost.yaml -f traefik/values-mexhost-$ENV.yaml --wait
kubectl get svc -n traefik traefik -w   # wait for EXTERNAL-IP to show $HOST (the hostname annotation), then Ctrl-C
```

Traefik is now on `$FIP` but has no routes, so `$HOST` returns 404 until the next step.

**4.5 Switch the Invenio Ingress to Traefik.** Run the upgrade checked in 1.9 (`mex_upgrade` from section 0),
with any extra `--set` arguments that step needed:

```bash
mex_upgrade   # plus the extra --set arguments from 1.9, if any
kubectl get ingress,middleware -n mex
```

Expect `mex-invenio` with class `traefik` and the `mex-invenio-allowlist` Middleware. **The outage ends here.**
Record the end time.

## 5. Verify (straight after cutover)

Repeat checks 3.1–3.8 **without `--resolve`** (real DNS and floating IP), using `$FIP` in place of `$TEMP_IP`
for 3.3. Also check:

| # | Check | Command | Expect |
|---|---|---|---|
| 5.1 | In-cluster traffic to the public hostname | `kubectl exec -n mex deploy/mex-invenio-web -- curl -sS -o /dev/null -w '%{http_code}\n' https://$HOST/` (use `python3 -c` with `urllib` if curl isn't in the image) | `403` (node IPs aren't allowlisted). A hang, timeout or reset means a PROXY-protocol hairpin problem: check the `hostname` annotation on the Traefik Service |
| 5.2 | Client IP reaches Invenio | `kubectl logs -n mex deploy/mex-invenio-web -c nginx --tail=20` | `X-Forwarded-For` shows real public IPs |
| 5.3 | Background jobs | `kubectl get pods -n mex`, and the next scheduled import | Unaffected: they don't go through the ingress |
| 5.4 | Monitoring | External uptime checks for `$HOST` | Green |

## 6. Rollback

Use this if cutover or verification fails and the fix isn't quick. It moves the floating IP back to ingress-nginx.

```bash
# 1. Ingress back to class nginx (as in the previous revision)
helm rollback mex-invenio "$REV" -n mex

# 2. Release the floating IP from Traefik (keep-floatingip keeps it in the project)
kubectl delete svc -n traefik traefik

# 3. Recreate the ingress-nginx Service from the backup, without server-assigned fields
python3 - "$BACKUP/nginx-svc.yaml" > "$BACKUP/nginx-svc-restore.yaml" <<'EOF'
import sys, yaml
svc = yaml.safe_load(open(sys.argv[1]))
svc.pop("status", None)
for k in ("uid", "resourceVersion", "creationTimestamp", "managedFields", "generation"):
    svc["metadata"].pop(k, None)
for k in ("clusterIP", "clusterIPs", "healthCheckNodePort"):
    svc["spec"].pop(k, None)
for p in svc["spec"].get("ports", []):
    p.pop("nodePort", None)
print(yaml.safe_dump(svc))
EOF
kubectl apply -f "$BACKUP/nginx-svc-restore.yaml"
kubectl get svc -n "$NGINX_NS" "$NGINX_SVC" -w   # wait for EXTERNAL-IP = $FIP
```

If the backed-up Service didn't set `spec.loadBalancerIP` (step 1.3), it comes back with a **new** IP. In that case,
reattach `$FIP` to its load balancer in the OpenStack console.

Then run checks 3.1 and 3.8 without `--resolve`. Leave Traefik installed with no Service, and investigate.

## 7. Clean-up (after 24–48h stable)

1. Release Traefik's temporary floating IP (`$TEMP_IP` from section 2) in the OpenStack console.
2. Uninstall ingress-nginx, but only if step 1.4 found no other ingresses on it:
   `helm uninstall <release> -n "$NGINX_NS"` (release name in `$BACKUP/nginx-helm-release.txt`).
3. Make Traefik the default class and let it publish Ingress status: set `ingressClass.isDefaultClass: true` and
   `providers.kubernetesIngress.publishedService.enabled: true` in `traefik/values-mexhost.yaml`. Then run the
   4.4 upgrade command again (no downtime).
4. In `values-overrides-mexhost*.yaml`, remove `web.loadBalancerIP` and the `loadbalancer.openstack.org/*` entries
   under `web.annotations`. They never did anything (the `web` Service is ClusterIP), and the equivalents now
   live in the Traefik values.
5. Delete `$BACKUP` after production is done (it contains Ingress definitions with the allowlist).

## Order of play

1. **Staging:** sections 0–5, timing section 4.
2. **Staging soak:** a few working days, including at least one scheduled import and real use by the RKI team.
3. **Staging clean-up:** section 7.
4. **Production:** sections 0–3 on any day, then section 4 in the agreed window, then 5. Clean up (7) after 24–48h.
