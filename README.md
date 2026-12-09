# VKS live demo – GitOps repository

Argo CD instance `argocd-1` (Supervisor namespace acme-prod-xxxx) syncs the `vms/` folder
into the same namespace: application `vm-gitops`, destination `supervisor-acme`.

| File | What Argo CD creates |
|---|---|
| `vms/vm-gitops.yaml` | VM Service virtual machine `vm-gitops` (ubuntu24-mysql, best-effort-small) |

Demo: Argo CD UI › Applications › vm-gitops › SYNC → the VM is created.
Change something in Git (for example `powerState: PoweredOff`) › REFRESH › APP DIFF › SYNC.

If the lab is rebuilt and the VM image ID changes, update `imageName` (`kubectl get vmi -n acme-prod-xxxx`).
