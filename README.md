# NOVA GitOps

OpenShift configuration for [Nova](https://github.com/CloudGroup5/Nova). Application code and image-building CI stay in Nova.

## Structure

- `deploy/base/`: API, worker and networking.
- `deploy/data/`: PostgreSQL and RabbitMQ.
- `deploy/overlays/nova/`: release selection for `group5-nova`.
- `deploy/overlays/test/`: existing manual environment in `group5-test`.
- `applications/nova.yaml`: Argo CD Application, loaded by the root Kustomization.

## Argo CD

The PaaS bootstrap follows this repository's `main` branch. The `nova` Application runs in `group5-argocd`, uses AppProject `paas-group5` and deploys `deploy/overlays/nova` into `group5-nova`.

Before pushing the initial setup, create `nova-postgres-auth`, `nova-rabbitmq-auth`, `nova-runtime` and `nova-ghcr` in `group5-nova`. Runtime connections must target the services in `group5-nova`. CloudNativePG generates `nova-postgres-ca`; do not copy the old database CA. Secrets and credentials stay outside Git.

## New release

After Nova CI publishes both images, update their exact `sha-<commit>` tags in `deploy/overlays/nova/kustomization.yaml`, review, commit and push to `main`. Argo CD deploys automatically and repairs manual configuration changes. Automatic pruning is initially disabled. Argo CD does not update image tags itself.

Check the deployment:

```powershell
oc get applications -n group5-argocd
oc get pods -n group5-nova
oc get route nova-api -n group5-nova
```

The first deployment creates a separate database and storage in `group5-nova`. Existing test data and workloads in `group5-test` are not moved or deleted.
