# nano-metric-collector

> Lightweight Python CLI utility (df81a3) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/theodore-rivera/nano-metric-collector.git
cd nano-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "amber; foxtrot; alpha"
metric-collector --verbose
```

## Highlights

- Build `0.1.6` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 theodore-rivera.
