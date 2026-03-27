---
inclusion: auto
description: "When designing, modifying, or reviewing REST or GraphQL APIs"
---

# API Design Standards

## REST Conventions
- Resource-oriented URLs: `/users`, `/users/{id}`, `/users/{id}/orders`
- Use plural nouns for collections, not verbs
- HTTP methods: GET (read), POST (create), PUT (full replace), PATCH (partial update), DELETE (remove)
- Status codes: 200 (success), 201 (created), 204 (no content), 400 (bad request), 401 (unauthorized), 403 (forbidden), 404 (not found), 409 (conflict), 422 (validation error), 500 (server error)

## Error Response Shape
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable description",
    "details": [{ "field": "email", "message": "Invalid format" }]
  }
}
```

## Pagination
- Use cursor-based pagination for large datasets
- Response shape: `{ "data": [...], "cursor": { "next": "...", "hasMore": true } }`
- Default page size: 20, max: 100

## Versioning
- URL prefix versioning: `/v1/users`
- Only create new versions for breaking changes

## General
- Validate all input at the API boundary
- Return consistent response shapes across all endpoints
- Include request IDs in responses for tracing
- Document all endpoints in OpenAPI/Swagger spec
