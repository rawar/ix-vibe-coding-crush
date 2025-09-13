# ix-vibe-coding-crush

## Build & Test Commands
- `uv run uvicorn app.main:app --reload` - Start the development server
- `uv add pytest pytest-asyncio` - Add testing dependencies
- `pytest` - Run all tests
- `pytest tests/test_file.py::test_name` - Run specific test

## Test Structure
- Tests are located in the `tests/` directory
- Authentication tests are in `tests/test_auth.py`

## Code Style Guidelines
- Use `black` for code formatting (`uv add black && uv run black app/`)
- Use `isort` for import sorting (`uv add isort && uv run isort app/`)
- Use `ruff` for linting (`uv add ruff && uv run ruff app/`)

## Python Style Conventions
- Follow PEP 8 style guidelines
- Use type hints for all functions and methods
- Prefer snake_case for variable names and function names
- Use UPPER_CASE for constants
- Use PascalCase for class names

## FastAPI Specific Guidelines
- Use `from fastapi import FastAPI, Depends, HTTPException`
- Prefer async functions for endpoints
- Use Pydantic models for request/response bodies
- Add comprehensive docstrings to all endpoints
- Include proper error handling and HTTP status codes

## Error Handling
- Use FastAPI's built-in validation for request validation
- Handle exceptions gracefully with appropriate HTTP status codes
- Log errors appropriately for debugging