---
inclusion: conditional
fileMatch:
  - "**/*.tf"
---

# Terraform Conventions

- One resource per file where practical
- Standard module structure: `variables.tf`, `outputs.tf`, `main.tf`, `providers.tf`, `versions.tf`
- Use `locals` for computed values, not repeated expressions
- Tag all resources with: `Environment`, `Project`, `ManagedBy`, `Owner`
- Remote state with locking (S3 + DynamoDB or Terraform Cloud)
- Use `terraform fmt` and `terraform validate` before committing
- Pin provider versions with `~>` constraints
- Use `data` sources instead of hardcoding ARNs or IDs
- Separate environments via workspaces or directory structure, not conditionals
- Sensitive values: use `sensitive = true` on variables, never hardcode
