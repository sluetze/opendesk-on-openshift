# OpenShift overlay for openDesk v1.21.2

Upstream pin: `UPSTREAM` (GitLab tag `v1.21.2` /
`b4830d90302a9b22c97a3e28b94ee28d2df3d781`).

Copied from v1.21.1 (path a, issue #5). **Not yet deployed on ocp22** —
all v1.21.1 OpenShift workarounds carried unchanged until re-proven.

## Apply onto vanilla openDesk

```bash
git clone --branch v1.21.2 \
  git@gitlab.opencode.de:bmi/opendesk/deployment/opendesk.git opendesk
cd opendesk

OVERLAY=/path/to/overlay/v1.21.2
cp -a "$OVERLAY/helmfile/environments/openshift" helmfile/environments/
git apply "$OVERLAY/helmfile/patches/"*.patch
cp -a "$OVERLAY/docs/"openshift-*.md \
  "$OVERLAY/docs/openshift-manifests" docs/

# BYO TLS under helmfile/environments/openshift/certs/
helmfile apply -e openshift -n opendesk
oc apply -k docs/openshift-manifests/overlays/example
```

Patches vs upstream (grow as proven):

| Patch | Why |
| --- | --- |
| `helmfile-bases-environments.yaml.gotmpl.patch` | register `openshift` helmfile env |
| `gitignore.patch` | ignore overlay certs / kubeconfig / PEMs |

Site values: `helmfile/environments/openshift/values.yaml.gotmpl`.
Thin SCC + fix Routes + CA inject: see `docs/openshift-manifests/` and
`docs/openshift-errors.md`.
