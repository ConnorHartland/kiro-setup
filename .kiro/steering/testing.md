---
inclusion: auto
description: "When writing, modifying, or reviewing tests"
---

# Testing Standards

## Structure
- Use Arrange-Act-Assert (AAA) pattern consistently
- One assertion concept per test -- multiple asserts are fine if they verify one behavior
- Group related tests with describe/context blocks

## Naming
- Test names describe behavior: `should return 404 when user not found`
- Not: `test1`, `testGetUser`, `it works`

## What to Test
- Happy path for every public function
- At least one error/edge case per function
- Boundary values: empty input, null/undefined, zero, max values
- State transitions and side effects

## What NOT to Test
- Private methods or internal state -- test through public API
- Framework/library internals
- Trivial getters/setters

## Mocking
- Mock external dependencies only: HTTP calls, databases, file system, third-party services
- Prefer real implementations for integration tests
- Use dependency injection to make code testable without mocks
- Never mock the thing you're testing

## Execution
- Tests must be deterministic -- no random data, no time-dependent assertions
- Tests must be independent -- no shared mutable state between tests
- Fast unit tests, slower integration tests separated by directory or config
