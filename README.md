# Hermes Codex Context Engine

A standalone distribution bundle for the Codex-style context compaction
engine integrated into [Hermes Agent](https://github.com/NousResearch/hermes-agent).

This repository keeps the algorithm and the Hermes integration patch separate
from the main Hermes worktree. It is currently a **drop-in integration bundle**,
not a separately published PyPI plugin.

## What it does

The engine follows Codex-style replacement-history compaction:

- collect recent real user messages;
- exclude old assistant/tool turns and previous compaction summaries;
- keep the selected user history under a 20,000-token budget;
- append a Codex-style handoff summary;
- preserve the original Hermes compressor as an alternative engine.

## Use with Hermes Agent

From the Hermes Agent repository root, apply the integration patch:

```bash
git apply patch/codex-context-engine.patch
```

Then configure:

```yaml
context:
  engine: codex

compression:
  enabled: true
  threshold: 0.9
  target_ratio: 0.35
  strategy: codex
```

`context.engine: codex` is the first-class engine selector.

## Repository layout

```text
source/agent/codex_style_compaction.py  # standalone algorithm
source/tests/agent/                  # focused behavior tests
patch/codex-context-engine.patch      # Hermes integration patch
```

Run the focused tests from this repository with the source directory on
`PYTHONPATH`:

```bash
PYTHONPATH=source python -m pytest source/tests/agent/test_codex_style_compaction.py
```

## Status

The implementation has passed focused behavior tests, Python compilation,
configuration loading smoke checks, and clean patch application to the latest
Hermes `main` at packaging time. The full Hermes test suite should be run in
CI before treating the integration as production-ready.

## License

Hermes Agent is MIT-licensed; see [LICENSE](LICENSE). The Codex-derived
algorithm should be reviewed against the upstream Codex license and attribution
requirements before redistribution or upstream merge.
