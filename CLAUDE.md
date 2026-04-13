# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with this repository.

## Project Overview

OpenAnt is a two-stage LLM-based SAST tool. It finds vulnerabilities by combining static parsing with Claude-powered analysis:

- **Stage 1 (Detection):** identifies potential vulnerabilities per function
- **Stage 2 (Verification):** attacker simulation — "you have only a browser, try to exploit this" — to eliminate false positives

There is a nested CLAUDE.md in `libs/openant-core/` with detailed pipeline documentation, cost levels, and protocol references. Read it when working on the Python core.

## Repository Structure

```
apps/openant-cli/   — Go CLI (thin dispatcher; no analysis logic)
libs/openant-core/  — Python core (all pipeline stages, parsers, prompts)
```

### Go CLI (`apps/openant-cli/`)

- Built with `cobra`. Each `cmd/*.go` file maps to one CLI command.
- `internal/python/runtime.go` — detects Python 3.11+ (prefers `~/.openant/venv/`; falls back to PATH)
- `internal/python/invoke.go` — runs `python -m openant <args>`, streams stderr live, captures stdout as JSON
- `internal/types/results.go` — Go-side type definitions for the JSON envelope
- `internal/output/formatter.go` — terminal output formatting

**The CLI never performs analysis.** Every command builds Python args and calls `python.Invoke(...)`.

### Python Core (`libs/openant-core/`)

| Directory | Role |
|-----------|------|
| `openant/cli.py` | Unified CLI entry point (`python -m openant`) |
| `core/scanner.py` | Full pipeline orchestrator (scan command) |
| `core/parser_adapter.py` | Language auto-detection and parser dispatch |
| `core/schemas.py` | JSON envelope types + pipeline dataclasses |
| `core/analyzer.py` | Stage 1 detection |
| `core/verifier.py` | Stage 2 attacker simulation |
| `core/enhancer.py` | Context enhancement (agentic or single-shot) |
| `parsers/<lang>/` | Language-specific parsers (each has `test_pipeline.py`) |
| `parsers/go/go_parser/` | Standalone Go binary used by the Go parser |
| `prompts/` | LLM prompt management (vulnerability\_analysis.py, verification\_prompts.py) |
| `context/` | Application context generation (web\_app, cli\_tool, library, agent\_framework) |
| `utilities/dynamic_tester/` | Docker-isolated exploit testing |
| `utilities/agentic_enhancer/` | Agentic enhancement utilities |
| `report/` | Report generation |

## Build Commands

### Go CLI

```bash
cd apps/openant-cli
make build          # outputs to apps/openant-cli/bin/openant
make test           # go test ./...
make lint           # go vet ./...
make clean
```

Requires Go 1.25+.

### Python Core

```bash
cd libs/openant-core
pip install -e .                  # editable install (also installs the openant CLI entry point)
pip install -e ".[dev]"           # include pytest
pytest                            # run all tests
```

Requires Python 3.11+.

### Go parser binary (used by `parsers/go/`)

```bash
cd libs/openant-core/parsers/go/go_parser
go build -o go_parser .
```

## Running the Pipeline

```bash
# Full scan (recommended)
openant scan /path/to/repo --verify

# Individual steps
openant parse /path/to/repo -l python
openant enhance
openant analyze
openant verify
openant build-output
openant report -f summary
```

Processing level controls cost (default: `reachable`):
- `all` → `reachable` (~94% reduction) → `codeql` (~99%) → `exploitable` (~99.9%)

## Communication Contract

**All Python commands output a JSON envelope on stdout:**
```json
{ "status": "success|error", "data": {...}, "errors": [...] }
```

Progress and logs go to **stderr** (streamed live by the Go CLI). Exit codes: `0` = clean, `1` = vulnerabilities found, `2` = error.

The Go CLI (`internal/types/results.go`) mirrors this envelope in Go types. When adding a new Python command, ensure stdout produces a valid envelope; all human output must go to stderr.

## Data Directories (runtime)

- `~/.config/openant/config.json` — API key, active project, preferences (mode `0600`)
- `~/.openant/projects/<org>/<repo>/` — project data and scan outputs
- `~/.openant/venv/` — managed Python venv (auto-created by Go CLI if needed)

## Key Architectural Decisions

- **Language parsers are invoked as subprocesses** (`core/parser_adapter.py`) to avoid `sys.path` conflicts between different parser packages.
- **The Go parser binary** (`parsers/go/go_parser/`) is a separate Go module compiled independently; the Python layer calls it as an external binary.
- **Application context** (`context/`) classifies repos by type (web\_app, cli\_tool, library, agent\_framework) before analysis to reduce false positives — each type changes the attacker model applied in Stage 2.
- **`ANTHROPIC_API_KEY`** is loaded from `.env` in the Python core root; the Go CLI can also inject it via `openant set-api-key`.

## Optional Dependencies

| Tool | Required for |
|------|-------------|
| CodeQL CLI | `codeql` and `exploitable` processing levels |
| Docker | Dynamic testing (`--dynamic-test`) |
| Node.js | JavaScript/TypeScript parser |
| `gh` CLI | Private repo support in autopilot mode |
