# Documentation Index

This documentation is written to stand on its own. Workflow values, connection behavior, training settings, and run observations needed by readers are restated in these documents; none requires access to the local generated `analysis.md` report.

## Start here

- [Project README](../README.md) — project purpose, artifact inventory, top-level setup, core workflow and training facts, examples, and the principal workflow caveat.
- [Workflow specification](workflow-specification.md) — exact graph interface, models, node inventory, package metadata, connections, sampler values, dimensions, seed behavior, and visual-template versus captured-execution differences.
- [Generation guide](generation-guide.md) — installation checks, first run, prompt construction, controlled variation, seeds, modes, and output interpretation.
- [Training specification](training-specification.md) — complete TOML key reference, dashboard reading, dataset/caption process, caching, precision, compiler, and reproducibility limits.
- [Troubleshooting and validation](troubleshooting.md) — symptoms, diagnostic steps, and validation protocol for ComfyUI and training.

## Reading paths

**To generate an image:** README → [Workflow specification](workflow-specification.md) → [Generation guide](generation-guide.md).

**To reproduce or adapt training:** README → [Training specification](training-specification.md) → [Troubleshooting](troubleshooting.md).

**To understand the graph before running:** Start with [workflow specification](workflow-specification.md#2-outer-workflow-interface), then inspect its [connection specification](workflow-specification.md#5-full-connection-specification) and [mode/LoRA behavior](workflow-specification.md#6-mode-and-lora-behavior).

## Artifact boundaries

The original training image set and the local one-off caption-generation script are not documentation dependencies or inference requirements. The detailed guide describes the recorded run and expected data format without reproducing those inputs. The local extracted workflow analysis is also not required to understand this documentation; its technical findings have been rewritten into the workflow and training specifications.
