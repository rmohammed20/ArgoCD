# https://github.com/rmohammed20/ArgoCD.git – Git repository for the VKS live demo

Push the contents of this folder to the root of https://github.com/rmohammed20/ArgoCD.git (branch main).

| Folder | Synced by Argo CD to | Demo segment |
|---|---|---|
| `vms/` | Supervisor namespace acme-prod-xxxx (app vm-gitops) | Use Case 3 – VM, way 3 |
| `opencart/` | vks-cluster-01, namespace opencart (app opencart) | Use Case 4 – OpenShift manifests on VKS |
| `openshift-original/` | not synced – how the same app looks on OpenShift, for the before/after slide | Use Case 4 |

Before pushing, copy into `opencart/` the two Lab 16 files from `/home/holuser/Lab-files/opencart`
after editing their IP addresses (Lab 16, step 6): `opencart-lb.yaml` and `opencart.yaml`.
