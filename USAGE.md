# Usage reference

`usage` is a command-line tool that reads a Python project and asks an LLM (through the `orac` library and OpenRouter) to write a `USAGE.md` document for it. It also exposes one Python function, `usage.main`.

## Installation

Python 3.8 or newer is required.

```bash
pip install .
```

This installs the `usage` console script (`usage.cli:cli`). The package depends on `catenator`, `orac` and `python-dotenv` (all listed in `requirements.txt` and `pyproject.toml`). `catenator` and `orac` are local modules that may not be on PyPI; install them from their local checkouts if `pip` cannot find them.

## Configuration

Settings are read from the environment. A `.env` file in the current working directory is loaded automatically at import time.

| Variable | Required | Meaning |
|---|---|---|
| `API_KEY` | yes | Your OpenRouter API key. It is copied into `OPENROUTER_API_KEY` for `orac`. |
| `API_ENDPOINT` | yes | Must be set and non-empty or the run aborts. The value is only checked; it is not used for the request. |

Example `.env` (placeholder values):

```env
API_KEY=your-openrouter-key
API_ENDPOINT=https://example.invalid/v1
```

The model is fixed in the bundled prompt file `usage/prompts/python_summary.yaml`: provider `openrouter`, model `google/gemini-2.5-flash-preview-09-2025`, temperature 0. Edit that file to change them.

## Command reference

```
usage [path] [--rebuild] [--print-only]
```

| Argument | Meaning |
|---|---|
| `path` (positional, optional) | Directory of the Python project to document. Default: `.` (current directory). |
| `--rebuild` | Call the model again and overwrite an existing `USAGE.md`. |
| `--print-only` | Print the result to stdout and do not write `USAGE.md`. |

Behaviour:

1. The path is made absolute and `USAGE.md` inside it is the cache file.
2. If `USAGE.md` exists and neither `--rebuild` nor `--print-only` is given, its contents are printed and no API call is made.
3. Otherwise `API_KEY` and `API_ENDPOINT` are checked. If either is missing the tool prints `Error: API_KEY and API_ENDPOINT must be set in .env file` to stderr and exits with status 1.
4. `catenator` concatenates the project's code, `orac` sends it to the model with the `python_summary` prompt, and the response is written to `USAGE.md` (unless `--print-only`) and printed.
5. Ctrl-C prints `Operation cancelled by user` to stderr and exits 1. Any other exception prints `Error: <message>` to stderr and exits 1.

Note that `--print-only` always calls the model, even when `USAGE.md` exists, because the cache is only consulted when `--print-only` is off.

### Examples

```bash
# document the project in the current directory
usage

# document another project
usage ~/projects/myapp

# regenerate after code changes
usage ~/projects/myapp --rebuild

# preview without touching the filesystem
usage ~/projects/myapp --print-only
```

## Python API

```python
from usage import main

main(path=".", rebuild=False, print_only=False)  # returns None
```

- `path` (`str`): project directory, default `"."`.
- `rebuild` (`bool`): regenerate and overwrite `USAGE.md`.
- `print_only` (`bool`): print only, do not write the file.

The function prints the document to stdout and returns nothing. When the credentials are missing it calls `sys.exit(1)`.

The package also exports `__version__ = "0.1.0"`. `usage/get_usage.py` is a second script with a `main(path=".")` function that always calls the model and prints the result without any cache or file writing; run it with `python -m usage.get_usage [path]`.

## Troubleshooting

- `Error: API_KEY and API_ENDPOINT must be set in .env file`: set both variables in the environment or in a `.env` file in the directory you run the command from.
- An old document keeps being printed: the cached `USAGE.md` is returned unless you pass `--rebuild`.

## Known issues

- `API_ENDPOINT` is required but never used for the request.
- `--print-only` ignores an existing `USAGE.md` and spends an API call each time.
