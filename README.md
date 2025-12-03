# MCP Test

A Python project template using UV as the package manager.

## Prerequisites

- Python 3.8+
- [UV](https://docs.astral.sh/uv/) package manager

## Installation

### Using UV

```bash
uv sync
```

### Install dependencies

```bash
uv pip install -e .
```

## Development

### Install development dependencies

```bash
uv sync --all-groups
```

### Run tests

```bash
uv run pytest
```

### Format code

```bash
uv run black .
```

### Lint code

```bash
uv run ruff check .
```

### Type checking

```bash
uv run mypy .
```

## Project Structure

```
mcp-test/
├── src/
│   └── mcp_test/
│       └── __init__.py
├── tests/
│   └── __init__.py
├── pyproject.toml
├── README.md
└── .gitignore
```

## License

MIT
