# Terraform Debugging Notes

## Common Problems Encountered

- Helm release timeouts
- Kubernetes authentication failures
- Dependency ordering issues
- Remote state confusion

---

# Useful Commands

```bash
terraform state list
```

```bash
terraform refresh
```

```bash
terraform plan
```

---

# Important Lesson

Many Terraform issues are not Terraform problems themselves.

The root cause is often:
- Kubernetes,
- IAM,
- Helm,
- networking,
- or cluster readiness.
