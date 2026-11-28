# argocd-gitops-practice

A small GitOps practice repo. Git is the source of truth; Argo CD syncs the cluster to match `main`.

## Layout

- `apps/guestbook/` — the desired state (Deployment + Service) that Argo CD watches
- `argocd/guestbook-application.yaml` — the Argo CD `Application` that points at `apps/guestbook`
- `.github/workflows/validate.yaml` — CI that validates manifests on every PR and push

## Flow

1. Change a manifest in `apps/guestbook/` (e.g. bump `replicas` or the image tag).
2. Open a PR → CI validates it with kubeconform and yamllint.
3. Merge to `main`.
4. Argo CD detects the new commit and syncs it into the `guestbook` namespace (auto-sync, prune, self-heal enabled).

## One-time bootstrap

```bash
kubectl apply -n argocd -f argocd/guestbook-application.yaml
```

## Practice drills

- **Drift / self-heal:** `kubectl -n guestbook scale deploy guestbook --replicas=5` → Argo CD reverts it to the Git value.
- **Git change:** change `replicas` in Git, merge, watch the app go Synced.
- **Rollback:** `git revert` the bad commit; Argo CD rolls the cluster back.
- **Prune:** delete a manifest from `apps/guestbook/`; Argo CD removes the resource.

UI: `kubectl -n argocd port-forward svc/argocd-server 8080:443`, then open https://localhost:8080 (user `admin`; initial password in the `argocd-initial-admin-secret` secret).
