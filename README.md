# Networking and Access Design — Two-Tier Application

- **Architecture & Policy Document:** See `Task03_Networking_and_Access_Design.pdf` in this repository.
- **Network Isolation:** Public subnets for ALB (`10.0.1.0/24`) and private subnets for Application & RDS tiers (`10.0.11.0/24`, `10.0.21.0/24`).
- **Least-Privilege Access & Secrets:** Application IAM role restricted strictly to reading one secret ARN via AWS Secrets Manager at runtime (zero hardcoded credentials).
- 
.
