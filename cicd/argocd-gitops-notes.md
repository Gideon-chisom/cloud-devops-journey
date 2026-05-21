# ArgoCD GitOps Notes

## What is GitOps?

GitOps uses Git repositories as the source of truth for Kubernetes deployments.

---

# ArgoCD Responsibilities

- monitors manifest repositories,
- detects changes,
- synchronizes cluster state automatically.

---

# Workflow

GitHub Actions updates manifests → ArgoCD detects changes → Kubernetes deployment updates automatically.

---

# Lessons Learned

GitOps creates:
- cleaner deployment workflows,
- better rollback visibility,
- and centralized deployment management.
