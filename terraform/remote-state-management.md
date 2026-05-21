# Terraform Remote State Management

## Tools Used

- Amazon S3
- DynamoDB

---

# Purpose

## S3 Bucket

Stores Terraform state file remotely.

## DynamoDB

Provides state locking to prevent concurrent Terraform operations.

---

# Benefits

- Team collaboration
- Persistent state storage
- Safer infrastructure management
- Reduced risk of state corruption

---

# Lessons Learned

Deleting the backend infrastructure:
- removes Terraform history,
- requires reinitialization,
- and effectively creates a fresh workspace experience.
