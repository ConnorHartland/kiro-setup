---
inclusion: conditional
fileMatch:
  - "**/*.ts"
  - "**/*.tsx"
---

# TypeScript Conventions

- Strict mode always enabled (`"strict": true` in tsconfig)
- Prefer `interface` over `type` for object shapes
- Use `unknown` over `any` -- narrow with type guards
- No barrel exports (`index.ts` re-exporting everything) -- import directly
- Use path aliases for cross-package imports (e.g., `@/utils/`)
- Prefer `const` assertions for literal types
- Use discriminated unions for state modeling
- Enums: prefer `as const` objects over `enum` keyword
- Async functions: always handle rejections, no floating promises
- Use `satisfies` operator for type-safe object literals
