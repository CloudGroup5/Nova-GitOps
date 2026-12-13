# NOVA GitOps

OpenShift configuration for [Nova](https://github.com/CloudGroup5/Nova), deployed to `group5-test`. Application code and image-building CI stay in Nova.

## Structure

- `deploy/base/`: API, worker and networking.
- `deploy/data/`: PostgreSQL and RabbitMQ.
- `deploy/overlays/test/`: namespace and selected image versions.

## Deploy

After logging in with `oc`, run from this repository:

```powershell
oc diff -k deploy/overlays/test
oc apply -k deploy/overlays/test
oc get pods -n group5-test
```

`oc diff` returns exit code 1 when changes exist. Existing OpenShift Secrets and storage are required; keep credentials outside Git.

## New release

After Nova CI publishes images, update their names and `sha-<commit>` tags in `deploy/overlays/test/kustomization.yaml`, commit and push, then deploy manually.

The current release uses the previously tested `needlephobia-*` images. Switch to `nova-*` names together with tags actually published under those names.

Argo CD is not configured yet: pushing does not deploy automatically. The root `kustomization.yaml` is an empty bootstrap; use `deploy/overlays/test` for deployment.
