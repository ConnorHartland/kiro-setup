---
inclusion: conditional
fileMatch:
  - "**/*.tf"
  - "cdk/**"
  - "cloudformation/**"
  - "**/*cdk*"
---

# AWS Conventions

## Well-Architected Pillars
- **Security**: Least privilege IAM, encrypt at rest and in transit, no wildcard resource permissions
- **Reliability**: Multi-AZ for production, health checks, auto-scaling, circuit breakers
- **Performance**: Right-size compute, use caching (CloudFront, ElastiCache), async where possible
- **Cost**: Use reserved/spot where stable, set billing alarms, tag for cost allocation
- **Operational Excellence**: CloudWatch alarms for all critical resources, structured logging, runbooks

## IAM
- Never use `*` for actions or resources in production
- Use IAM roles over access keys
- One role per service/function with minimal permissions
- Use conditions to restrict by source IP, VPC, or account where applicable

## Networking
- Private subnets for compute, public only for load balancers
- VPC endpoints for AWS service access from private subnets
- Security groups: deny by default, allow specific ports only

## Data
- Encryption at rest for all storage (S3, RDS, DynamoDB, EBS)
- Enable versioning on S3 buckets
- Automated backups with tested restore procedures
- DynamoDB: design access patterns first, single-table design for related entities
