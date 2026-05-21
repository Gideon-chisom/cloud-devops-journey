# DNS Resolution Issues

## Problem

EKS API endpoint failed DNS resolution locally.

---

# Investigation

The local DNS resolver could not resolve the cluster endpoint correctly.

Testing with:
- Cloudflare DNS,
- and Google DNS

confirmed the issue.

---

# Lessons Learned

DNS issues can appear as:
- Kubernetes authentication failures,
- cluster unreachable errors,
- or API connection failures.
