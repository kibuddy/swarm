# CLAUDE.md – Swarm Development Guide

## Project Overview
Swarm is a lightweight, stateless multi-agent orchestration framework by OpenAI (educational/experimental).
Python 3.10+ required.

## Build & Install
```bash
pip install -e .            # Install package in editable mode
pip install -e ".[dev]"     # Install with dev dependencies (pytest, pre-commit, instructor)
```

## Running Tests
```bash
pytest                      # Run all tests
pytest tests/test_core.py   # Run core tests only
pytest -v                   # Verbose output
```

## Code Style
- Formatter: autopep8 (max line length: 120, aggressive level 3)
- Pre-commit hooks configured: run `pre-commit install` after cloning
- No type checker configured yet (consider mypy for future use)

## Architecture
- `swarm/core.py` – Main Swarm class with `run()` and `run_and_stream()` methods
- `swarm/types.py` – Pydantic models: Agent, Response, Result
- `swarm/util.py` – Utilities: debug_print, function_to_json, merge_chunk
- `swarm/repl/` – Interactive REPL module
- `tests/` – pytest tests with MockOpenAIClient
- `examples/` – 9 example implementations (basic, airline, weather, etc.)

## Key Patterns
- Agents are defined as `Agent(name, model, instructions, functions)`
- Agent functions can accept `context_variables` as a parameter for shared state
- Agents can hand off to other agents by returning an `Agent` instance
- The `function_to_json()` utility converts Python functions to OpenAI tool definitions

## Dependencies
- Runtime: openai (>=1.33.0), numpy, requests, tqdm
- Dev: pytest, pre-commit, instructor
