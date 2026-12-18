# neat-log-tailer

> Lightweight Python CLI utility (fe9f1d) for log tailer with clean stdout formatting.

## Installation

```bash
git clone https://github.com/tidal-works-29/neat-log-tailer.git
cd neat-log-tailer
pip install .
```

## Usage

```bash
log-tailer --input "vertex| charlie| cobalt"
log-tailer --verbose
```

## Highlights

- Build `0.6.3` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 tidal-works-29.
