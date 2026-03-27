---
inclusion: conditional
fileMatch:
  - "**/*.py"
---

# Python Conventions

- Type hints on all function signatures and return types
- Use `pydantic` for data validation and serialization
- Prefer `pathlib.Path` over `os.path`
- Use `ruff` for linting and formatting
- Use `pytest` with fixtures, not `unittest` setUp/tearDown
- Prefer `dataclasses` or `pydantic.BaseModel` over plain dicts for structured data
- Use `contextlib` for resource management
- Async: use `asyncio` with `async/await`, never mix sync and async I/O
- Imports: standard library, third-party, local -- separated by blank lines
- Use `__all__` to control public API of modules
