# [Beta] Invenio Helm chart: RKI / mex instructions

**Currently for DEV / CI - using pre-signed certificates on the Traefik ingress**

The deployment takes about 2-3 minutes. We've added an init container to the install-init
job in order to wait for OpenSearch to become available. This in turn has required an
increase in the initial delay of the startup probes for the worker and worker-beat pods.

# Setup

Tools required are `helm`, and [Kubectl](https://go.microsoft.com/fwlink/?linkid=2233742).

## Connect to the cluster

TODO: Plusserver docs

## Install the Traefik ingress controller

ingress-nginx is retired (no security patches since March 2026), so the cluster uses
[Traefik](https://docs.plusserver.com/en/container/managed-kubernetes/tutorials/traefik-kubernetes-ingress-gateway/),
installed from the upstream chart with `traefik/values-mexhost.yaml`:

```bash
helm upgrade --install traefik oci://ghcr.io/traefik/helm/traefik \
  --version 43.0.0 \
  --namespace traefik --create-namespace \
  -f traefik/values-mexhost.yaml --wait
```

This creates the `traefik` IngressClass, the Middleware CRDs (used for the IP allowlist) and a
LoadBalancer Service. Things to know:

* **Client IPs / allowlist**: the OpenStack load balancer sends PROXY protocol v2 and Traefik only
  trusts it from `proxyProtocol.trustedIPs`, which must be the Nodes CIDR shown in the PSKE dashboard.
  If that's wrong, every request comes from a node IP and the allowlist blocks everyone.
* **Uploads and slow pages**: Traefik's 60s default `readTimeout` is disabled on `websecure`, and the
  Octavia timeouts are raised to 5 minutes on the Service. Body size limits are enforced by the
  chart's own nginx (`nginx.*.client_max_body_size`).
* **TLS**: Ingresses keep using the pre-created `stage-tls` / `prod-tls` secrets. HTTP is redirected to HTTPS
  at the `web` entrypoint.

### Migrating from ingress-nginx

See [RUNBOOK-traefik-switchover.md](RUNBOOK-traefik-switchover.md) for the staging and production switchover.

## Install CertManager on the cluster

CertManager is used to automatically handle SSL certificates outwith the service itself. It also gives us a simple way
to verify for LetsEncrypt certs. We've had some trouble with this on Plusserver.

The necessary steps on a fresh cluster are:

## Install cert-manager

```bash
helm repo add jetstack https://charts.jetstack.io --force-update

helm install \
  cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.16.1 \
  --set crds.enabled=true
```

This installation occurs on the same cluster but in a different namespace to the InvenioRDM application.

### [Teardown Cert-Manager](https://cert-manager.io/v1.2-docs/installation/uninstall/kubernetes/)

```shell
helm --namespace cert-manager delete cert-manager
kubectl delete namespace cert-manager
```

# Push the container image to the repository

We're using the Github container repository, so we build and push the containers:

In the instance repo:

```bash
docker build -t ghcr.io/robert-koch-institut/mex-invenio .
docker push ghcr.io/robert-koch-institut/mex-invenio
```

# InvenioRDM Deployment commands

To install, cd into `charts/invenio`, first run

```bash
helm dependency build
```

To get the charts for `opensearch`, `postgresql`, `rabbitmq`, and `redis`.

Note that you can add the argument `--debug` to all `helm` commands for a bit more verbosity.

If the namespace invenio doesn't exist you need to add the argument `--create-namespace`.
You can do a dry run of a `helm` command by adding, `--dry-run`.

### Values files per environment

The commands below use `values-overrides-mexhost-$ENV.yaml`, with `ENV` set to `staging` or `production`:

```bash
export ENV=staging   # or production
```

`values-overrides-mexhost-staging.yaml` and `values-overrides-mexhost-production.yaml` hold the real configuration
(users, IP allowlist, floating IPs) and are **gitignored**. Never commit them; this repo is public.
`values-overrides-mexhost-example.yaml` is the tracked template with `<placeholder>` values to create them from.

Some of the secret values in `values-overrides-mexhost-$ENV.yaml` have been obscured with the text `REPLACE-ME` and not
checked into the repo.
These need to be supplied at runtime (so that they can be templated via GitHub Secrets for CI). Unfortunately this makes
the following commands rather lengthy. Feel free to use environment variables to ease the process (see below).

```bash
helm install -f values-overrides-mexhost-$ENV.yaml -n mex mex-invenio . [--create-namespace] \
  --set invenio.secret_key=<your_key> \
  --set invenio.security_login_salt=<your_login_salt> \
  --set invenio.csrf_secret_salt=<another_secret_salt> \
  --set rabbitmq.auth.password=<your_mq_password> \
  --set postgresql.auth.password=<your_pg_password>
```

`mex-invenio` is the deployment name in `helm`, which you'll use for subsequent management commands.

If you want to apply a change of configuration you can upgrade like so:

```bash
helm upgrade -f values-overrides-mexhost-$ENV.yaml -n mex mex-invenio . \
  --set invenio.secret_key=<your_key> \
  --set invenio.security_login_salt=<your_login_salt> \
  --set invenio.csrf_secret_salt=<another_secret_salt> \
  --set rabbitmq.auth.password=<your_mq_password> \
  --set postgresql.auth.password=<your_pg_password>
```

You **MUST** provide the same secrets as before if you wish for the existing data in the instance to be accessible.

## Secret Management

The project uses Kubernetes secrets for secure credential storage:

### 1. Create secrets
Run the interactive script to generate and apply secrets:
```bash
scripts/create-secrets.sh
```

### 2. Deploy with secrets
Extract secret values and use `--set` flags:

#### For containerised PostgreSQL deployment:
```bash
# Extract password values from secret
POSTGRESQL_PASSWORD=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.postgresql\.auth\.password}' | base64 -d)
RABBITMQ_PASSWORD=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.rabbitmq\.auth\.password}' | base64 -d)

# Deploy with extracted secret values
helm install -f values-overrides-mexhost-$ENV.yaml -n mex mex-invenio . \
  --set postgresql.auth.password="$POSTGRESQL_PASSWORD" \
  --set postgresql.auth.username="invenio" \
  --set postgresql.auth.database="invenio" \
  --set rabbitmq.auth.password="$RABBITMQ_PASSWORD"
```

#### For external PostgreSQL deployment:
```bash
# Extract secret values for external PostgreSQL
POSTGRESQL_HOSTNAME=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.postgresqlExternal\.hostname}' | base64 -d)
RABBITMQ_PASSWORD=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.rabbitmq\.auth\.password}' | base64 -d)
POSTGRESQL_DATABASE=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.postgresqlExternal\.databaseName}' | base64 -d)
POSTGRESQL_PASSWORD=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.postgresqlExternal\.password}' | base64 -d)
POSTGRESQL_USERNAME=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.postgresqlExternal\.username}' | base64 -d)

# Deploy with extracted secret values
helm install -f values-overrides-mexhost-$ENV.yaml -n mex mex-invenio . \
  --set postgresqlExternal.hostname="$POSTGRESQL_HOSTNAME" \
  --set rabbitmq.auth.password="$RABBITMQ_PASSWORD" \
  --set postgresqlExternal.database="$POSTGRESQL_DATABASE" \
  --set postgresqlExternal.password="$POSTGRESQL_PASSWORD" \
  --set postgresqlExternal.username="$POSTGRESQL_USERNAME"
```

### 3. Available secret keys
- `postgresql.auth.password`: PostgreSQL database password
- `rabbitmq.auth.password`: RabbitMQ message queue password
- `OPENSEARCH_INITIAL_ADMIN_PASSWORD`: OpenSearch initial admin password (currently unused - see note below)
- `INVENIO_SECRET_KEY`: Application secret key
- `INVENIO_CSRF_SECRET_SALT`: CSRF protection salt
- `INVENIO_SECURITY_LOGIN_SALT`: Login security salt
- `MEX_IMPORT_*`: S3 import configuration (endpoint, credentials, bucket, etc.)

#### OpenSearch Security Status

**Current State (Staging)**: OpenSearch security is **disabled** for staging environment.

**Rationale**:
- The OpenSearch project chart (v2.30.1) uses OpenSearch 2.18.0 which has security enabled by default
- Previous Bitnami chart (v1.4.0) had security disabled by default, so Invenio was connecting without authentication
- Attempting to enable security revealed a configuration limitation:
  - Invenio's `INVENIO_SEARCH_HOSTS` configuration is set via ConfigMap as a string
  - Cannot dynamically inject `OPENSEARCH_INITIAL_ADMIN_PASSWORD` from environment variables into this string
  - Python `__import__('os').environ.get()` approach fails because the entire dictionary is treated as a quoted literal, not evaluated as Python code
  - Invenio expects dictionary format with `http_auth` parameter, not URL strings with embedded credentials

**To Enable Security Properly**:
Enabling OpenSearch security requires application-level changes in the MEX Invenio codebase:
1. Modify the application to read `OPENSEARCH_INITIAL_ADMIN_PASSWORD` as a separate environment variable
2. Construct the OpenSearch connection with authentication in Python code (not via YAML config string)
3. This would apply to all pods: web, worker, worker-beat, and import-job

**Secret Retention**: The `OPENSEARCH_INITIAL_ADMIN_PASSWORD` secret is retained in the Kubernetes secret for future use when security is properly implemented.

**Configuration Location**: See `values-overrides-mexhost-staging.yaml` where security is explicitly disabled with commented-out `extraEnvs` configuration showing how to pass the password when ready.

### 4. Upgrade commands

Changes such as replacing the image hash (for a code update) will trigger a rolling-restart of the web and worker pods.
New ones will appear with a new hash name, and the old ones will terminate in turn. This only works if the charts use full image hashes; `:latest`
doesn't constitute a change to the charts so won't recognise the update and perform the rolling restart.

#### For containerised PostgreSQL deployment:
```bash
# Extract passwords
POSTGRESQL_PASSWORD=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.postgresql\.auth\.password}' | base64 -d)
RABBITMQ_PASSWORD=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.rabbitmq\.auth\.password}' | base64 -d)

# Upgrade deployment
helm upgrade -f values-overrides-mexhost-$ENV.yaml -n mex mex-invenio . \
  --set postgresql.auth.password="$POSTGRESQL_PASSWORD" \
  --set postgresql.auth.username="invenio" \
  --set postgresql.auth.database="invenio" \
  --set rabbitmq.auth.password="$RABBITMQ_PASSWORD"
```

#### For external PostgreSQL deployment:
```bash
# Extract secret values for external PostgreSQL
POSTGRESQL_HOSTNAME=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.postgresqlExternal\.hostname}' | base64 -d)
RABBITMQ_PASSWORD=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.rabbitmq\.auth\.password}' | base64 -d)
POSTGRESQL_DATABASE=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.postgresqlExternal\.databaseName}' | base64 -d)
POSTGRESQL_PASSWORD=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.postgresqlExternal\.password}' | base64 -d)
POSTGRESQL_USERNAME=$(kubectl get secret mex-invenio-secrets -n mex -o jsonpath='{.data.postgresqlExternal\.username}' | base64 -d)

# Upgrade deployment
helm upgrade -f values-overrides-mexhost-$ENV.yaml -n mex mex-invenio . \
  --set postgresqlExternal.hostname="$POSTGRESQL_HOSTNAME" \
  --set rabbitmq.auth.password="$RABBITMQ_PASSWORD" \
  --set postgresqlExternal.database="$POSTGRESQL_DATABASE" \
  --set postgresqlExternal.password="$POSTGRESQL_PASSWORD" \
  --set postgresqlExternal.username="$POSTGRESQL_USERNAME"
```

#### Known issue: `importjob.persistence.storageClass` on upgrade

The chart's default `importjob.persistence.storageClass` is `""`, so `templates/import-pvc.yaml` omits
`storageClassName` from the rendered PVC. The already-bound `mex-invenio-import-data` PVC on staging (and
possibly other environments) has `storageClassName: default` explicitly set from an earlier install, and
Kubernetes forbids changing that field on a bound PVC. Without a workaround, `helm upgrade` fails with:

```
cannot patch "mex-invenio-import-data" with kind PersistentVolumeClaim: ... spec is immutable after creation
```

**Temporary workaround:** add `--set importjob.persistence.storageClass=default` to the upgrade command so the
rendered value matches what's already bound, avoiding the diff. This is not a real fix — we do want
`values-overrides-*.yaml` to declare the correct storage class explicitly rather than relying on an ad hoc
`--set` flag, but setting it in the values file won't help on an *upgrade* of an existing bound PVC (same
immutability problem would apply the first time the value file's setting differs from what's live). Recreating
the PVC (e.g. during a full teardown/reinstall, see "Teardown" below) would allow the values file to take over
cleanly.

## Checking on installation progress

Remember to check pods in the expected namespace (below shows a rolling restart in-progress, see the image change)

```bash
kubectl get pods --namespace mex

NAME                                       READY   STATUS        RESTARTS         AGE
...
mex-invenio-web-65795577d7-2h26l           2/2     Running             0          4h18m
mex-invenio-web-65795577d7-4ps6c           2/2     Running             0          4h18m
mex-invenio-web-65795577d7-5wlgg           2/2     Running             0          4h18m
mex-invenio-web-65795577d7-855p9           2/2     Running             0          4h14m
mex-invenio-web-78b7656dc9-4tfb8           0/2     Init:0/1            0          29s
mex-invenio-web-78b7656dc9-lkz67           0/2     Init:0/1            0          29s
mex-invenio-web-78b7656dc9-wbtb2           0/2     Init:0/1            0          29s
...
```

Check the `STATUS` and `READY` columns - if they are stuck in a `Pending` state your cluster may not have enough
resources.
To track the installation in real-time, it's helpful to use the `watch` command:

```bash
$ watch -n 10 kubectl get pods -n mex

Every 10.0s: kubectl get pods -n mex
(ctrl-c to exit)
```

Note that the _bitnami_ charts for OpenSearch and Redis are using their default configs, which includes replicas. These
could be pared down at the expense of some redundancy.

The `install-init` container is temporary, i.e. it runs its job and then shuts down.

## Observe the web logs

To watch the logs from e.g. all web containers (running the Invenio app):

```bash
kubectl logs -f -l app.kubernetes.io/component=web -n mex --all-containers --max-log-requests=6
```

Check the labels on the pod type you need with `kubectl -n mex describe pod ...` if this doesn't match - the label may differ, e.g. `app=web` on some resources. Web pods run two containers (app + sidecar), so `--all-containers` (or `-c <name>` to pick one) is needed to see everything.

## Inspect OpenSearch indices and mappings

You can query OpenSearch directly from any of the master pods without an interactive shell, which is useful for checking index mappings when debugging indexing or query issues.

### List indices matching a pattern

```bash
kubectl exec mex-invenio-opensearch-master-0 -n mex -- curl -s "localhost:9200/_cat/indices/*records-record*?v"
```

This helps find the exact index name, which includes a version/hash suffix (e.g. `mex-invenio-mexrecords-records-record-v8.0.0-1789650856`).

### Extract a mapping to a local file

```bash
kubectl exec mex-invenio-opensearch-master-0 -n mex -- curl -s "localhost:9200/<index-name>/_mapping?pretty" > mapping.json
```

Wildcards also work directly in the `_mapping` URL (e.g. `*records-record*/_mapping`) if there's only one match, letting you skip the listing step.

Any of the `mex-invenio-opensearch-master-0/1/2` pods works - they share the same cluster state. `kubectl exec` prints a `Defaulted container "opensearch" out of: ...` notice to stderr; this is harmless and won't end up in the redirected file.

## Teardown

### Complete Teardown Procedure

For a complete teardown, follow these steps in order:

#### 1. Drop database tables (required for external PostgreSQL only)

**If you're using external PostgreSQL**, you must drop the tables before uninstalling. Otherwise, old tables will persist and prevent a clean reinstall. (Skip this step if using containerised PostgreSQL, as the database will be deleted with the PVCs.)

First, get a web pod name:
```bash
kubectl get pods -n mex -l app.kubernetes.io/component=web
```

Then execute the drop command (replace `<web-pod-name>` with actual pod name):
```bash
kubectl -n mex exec <web-pod-name> -c web -- invenio db drop --yes-i-know
```

Or use this one-liner to automatically select the first web pod:
```bash
WEB_POD=$(kubectl get pods -n mex -l app.kubernetes.io/component=web -o jsonpath='{.items[0].metadata.name}')
kubectl -n mex exec $WEB_POD -c web -- invenio db drop --yes-i-know
```

#### 2. Uninstall the Helm release

```bash
helm uninstall mex-invenio -n mex
```

Verify pods are terminating:
```bash
kubectl get pods -n mex
```

#### 3. Clean up leftover jobs

If the `install-init` job persists, delete it explicitly:

```bash
kubectl delete job mex-invenio-install-init -n mex
```

Or delete all jobs:
```bash
kubectl delete job -n mex --all
```

#### 4. Delete Persistent Volume Claims (PVCs)

Uninstalling a Helm release does not remove PVCs. To see existing PVCs:

```bash
kubectl get pvc -n mex
```

Delete all PVCs (this will permanently delete all data in OpenSearch, RabbitMQ, Redis, and containerised PostgreSQL if enabled):

```bash
kubectl delete pvc -n mex --all
```

#### 5. Verify complete cleanup

```bash
kubectl get all -n mex
kubectl get pvc -n mex
```

Both commands should return "No resources found in mex namespace."

**Note:** The Kubernetes secrets (`mex-invenio-secrets`) are preserved and will be reused on the next installation.

## Scale

To scale web or workers, you can run:

```bash
kubectl scale deployment --replicas=5 web -n mex
```

## IP Whitelist Management

Access is restricted by a Traefik `ipAllowList` Middleware (`mex-invenio-allowlist`) attached to the main Ingress.
Paths in `ingress.publicPaths` are served by a separate Ingress without it. The list lives in
`ingress.traefikMiddlewares.allowlist.ipAllowList.sourceRange` in your `values-overrides-*.yaml`.

### View current whitelist

```bash
kubectl get middleware mex-invenio-allowlist -n mex -o jsonpath='{.spec.ipAllowList.sourceRange}'
```

### Add an IP to the whitelist

```bash
kubectl patch middleware mex-invenio-allowlist -n mex --type=json \
  -p='[{"op": "add", "path": "/spec/ipAllowList/sourceRange/-", "value": "203.0.113.7/32"}]'
```

The change takes effect within a few seconds; Traefik picks up Middleware changes without a reload.

**Note:** This is a runtime patch and the next `helm upgrade` will overwrite it. To keep the change, add the IP
to `sourceRange` in your `values-overrides-*.yaml` file.

# Administration - Run commands in pods

Observe which pods we have running

    kubectl get pods -n mex

Choose a `web` pod (running the application) and execute a shell

```bash
kubectl -n mex exec --stdin --tty web-57c8476cf8-2kvvt -- /bin/bash
```

The `invenio` CLI command is available in the `web` pods, so from the default entrypoint you can manage the application.
See []() for more details.

```bash
[invenio@web-57c8476cf8-2kvvt src]$ invenio --help
Usage: invenio [OPTIONS] COMMAND [ARGS]...

  Command Line Interface for Invenio.

Options:
  -e, --env-file FILE   Load environment variables from this file. python-
                        dotenv must be installed.
  -A, --app IMPORT      The Flask application or factory function to load, in
                        the form 'module:name'. Module can be a dotted import
                        or file path. Name is not required if it is 'app',
                        'application', 'create_app', or 'make_app', and can be
                        'name(args)' to pass arguments.
  --debug / --no-debug  Set debug mode.
  --version             Show the Flask version.
  --help                Show this message and exit.

Commands:
  access          Account commands.
  alembic         Perform database migrations.
  collect         Collect static files.
  communities     Invenio communities commands.
  db              Database commands.
  domains         Domain commands.
  files           File management commands.
  identity-cache  Invenio identity cache commands.
  index           Manage search indices.
  instance        Instance commands.
  limiter         Flask-Limiter maintenance & utility commmands
  pid             PID-Store management commands.
  queues          Manage events queue.
  rdm             Invenio app rdm commands.
  rdm-records     InvenioRDM records commands.
  roles           Role commands.
  routes          Show the routes for the app.
  run             Run a development server.
  shell           Runs a shell in the app context.
  stats           Statistics commands.
  tokens          OAuth2 server token commands.
  users           User commands.
  vocabularies    Vocabularies command.
  webpack         Webpack commands
```

# Importer

There's a cron job to run the import script nightly. You can also kick it off manually via:

```bash
kubectl create job --from=cronjob/mex-invenio-import-job manual-import-$(date +%F-%H%M) -n mex
```
