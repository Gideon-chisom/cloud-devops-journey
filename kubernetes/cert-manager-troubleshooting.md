# cert-manager Troubleshooting

## Problem

Helm installation repeatedly failed with:

```bash
context deadline exceeded
```

---

# Investigation

Initial assumptions included:
- compute sizing,
- Helm timing,
- provider configuration,
- and addon ordering.

Further investigation revealed:
- pod scheduling failures,
- AWS CNI IP exhaustion,
- insufficient pod capacity.

---

# Actual Root Cause

Worker nodes lacked enough IP allocation capacity for additional pods.

---

# Resolution

Scaled node group:
- increased desired node count,
- upgraded instance type,
- improved available pod capacity.

---

# Important Lesson

Helm timeout errors can sometimes hide deeper Kubernetes scheduling or networking problems.
