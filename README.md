# Usage

A command-line tool that automatically generates usage documentation for Python projects using an LLM via `orac` and OpenRouter. It concatenates your project's code with `catenator` and writes a `USAGE.md` file with summaries and code examples.

## Installation

Requires Python 3.8+.

```bash
pip install .
```

Depends on `catenator`, `orac`, and `python-dotenv` (see `requirements.txt` and `pyproject.toml`). If `catenator` or `orac` are not available on PyPI, install them from their local checkouts first.

## Quick Start

1. Set your credentials in the environment or a `.env` file in your working directory:

```env
API_KEY=your_openrouter_api_key
API_ENDPOINT=https://example.invalid/v1
```

(`API_KEY` is passed to `orac` as `OPENROUTER_API_KEY`; `API_ENDPOINT` is required to be non-empty.)

2. Generate documentation for your project:

```bash
usage
```

This analyzes the current directory, writes `USAGE.md`, and prints the output.

## Command-Line Options

```bash
usage [path]           # Generate docs for project at path (default: current directory)
usage --rebuild        # Force regeneration, overwriting existing USAGE.md
usage --print-only     # Print to stdout without writing USAGE.md (bypasses cache)
```

## Caching

Generated documentation is cached in `<path>/USAGE.md`. Subsequent runs without `--rebuild` or `--print-only` print the cached file without making an API call.

## Key Components

- `usage/cli.py` — Console entry point (`usage`) that parses CLI arguments and handles errors.
- `usage/main.py` — Core `main(path=".", rebuild=False, print_only=False)` implementation, caching, and LLM invocation.
- `usage/get_usage.py` — Standalone script (`python -m usage.get_usage [path]`) that prints generated docs without reading or writing `USAGE.md`.
- `usage/prompts/python_summary.yaml` — `orac` prompt template configured for OpenRouter (`google/gemini-2.5-flash-preview-09-2025`, temperature `0`).

See `USAGE.md` for the full CLI, Python API, configuration, and troubleshooting reference.