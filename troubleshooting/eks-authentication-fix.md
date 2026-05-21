# EKS Authentication Fix

## Problem

kubectl failed with authentication or connectivity errors.

---

# Fix

Updated kubeconfig:

```bash
aws eks update-kubeconfig \
  --name <cluster-name> \
  --region us-east-1
```

---

# Lessons Learned

Kubernetes authentication issues frequently come from:
- expired credentials,
- wrong kubeconfig context,
- or AWS IAM authentication problems.
