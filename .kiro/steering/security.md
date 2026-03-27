---
inclusion: auto
description: "When handling authentication, authorization, secrets, user input, or security-sensitive code"
---

# Security Standards

## Input Validation
- Validate all input at system boundaries (API endpoints, form handlers, CLI args)
- Whitelist allowed values rather than blacklisting dangerous ones
- Sanitize output based on context (HTML encoding for web, parameterized queries for SQL)

## Injection Prevention
- Always use parameterized queries -- never string-concatenate SQL
- Never pass user input to `eval()`, `exec()`, shell commands, or template engines unsanitized
- Use ORMs or query builders for database operations

## Authentication & Authorization
- Check authorization on every request, not just in middleware
- Use short-lived tokens (JWTs < 15 min, refresh tokens for renewal)
- Hash passwords with bcrypt/argon2, never MD5/SHA for passwords
- Implement rate limiting on auth endpoints

## Secrets
- Never hardcode secrets, API keys, or credentials in source code
- Use environment variables or secret managers (AWS Secrets Manager, Vault)
- Rotate secrets regularly
- Add `.env` to `.gitignore` -- commit `.env.example` with placeholder values only

## OWASP Top 10 Awareness
- XSS: escape all user-generated content before rendering
- CSRF: use anti-CSRF tokens for state-changing requests
- SSRF: validate and restrict outbound URLs
- Broken access control: deny by default, require explicit grants
