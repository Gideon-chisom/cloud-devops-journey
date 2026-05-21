# GitHub Actions Notes

## Purpose

GitHub Actions was used for:
- CI pipelines,
- Docker image builds,
- ECR pushes,
- manifest updates,
- deployment automation.

---

# Workflow Stages

1. Build Docker image
2. Push image to Amazon ECR
3. Update Kubernetes manifests
4. ArgoCD syncs deployment

---

# Lessons Learned

- Authentication matters heavily in automation.
- Git permissions frequently cause pipeline failures.
- Proper workflow permissions are critical.
