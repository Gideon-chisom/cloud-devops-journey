# AWS CNI IP Exhaustion in EKS

## Problem

Pods remained stuck in `Pending` state during deployment.

Errors included:

```bash
0/2 nodes are available: Too many pods
```

and:

```bash
failed to assign an IP address to container
```

---

## Root Cause

The worker node instance size had insufficient ENI/IP allocation capacity for the number of running pods.

The cluster initially used:

```hcl
instance_types = ["t2.medium"]
desired_size   = 2
```

This limited the available pod IP addresses.

---

## Fix

Updated the EKS node group configuration:

```hcl
instance_types = ["t3.medium"]
desired_size   = 3
```

After scaling the node group, pending pods scheduled successfully and the deployment completed.

---

## Lessons Learned

In Amazon EKS:
- pod capacity depends on ENI limits,
- subnet IP availability matters,
- EC2 instance type directly affects pod scaling capacity.

This issue can appear as:
- pod scheduling failures,
- cert-manager installation failures,
- Helm timeouts,
- or AWS CNI networking errors.
