# Kubernetes Pod Scheduling Issues

## Common Scheduling Errors

```bash
0/2 nodes are available: Too many pods
```

---

# Causes

- insufficient node capacity,
- exhausted pod IPs,
- resource constraints,
- node taints,
- scheduling rules.

---

# Lessons Learned

Pending pods often indicate infrastructure capacity limitations rather than application problems.
