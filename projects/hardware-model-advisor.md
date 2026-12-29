# Sovereign AI Hardware and Model Advisor v0.1

[Back to portfolio](../README.md) · [Sovereign AI Commons](sovereign-ai-commons.md)

## Purpose

Help people plan local AI use by estimating model memory requirements and comparing computer configurations. Developed through AI-assisted implementation and testing.

## Implemented prototype

- Local hardware inspection, manual computer profiles and eight clearly labeled synthetic examples.
- Weight and KV-cache memory estimates for GGUF quantizations, context lengths, dense models and mixture-of-experts models.
- Guidance for full GPU loading, shorter contexts, partial offload, CPU use and possible upgrades.
- Side-by-side computer comparisons, an extensible model catalog, and Markdown/JSON reports.
- Browser, command-line and Python interfaces, with a documented integration path for the [Sovereign AI Workbench](sovereign-ai-workbench.md).

The interface separates detected hardware, manually entered specifications, synthetic examples, calculated estimates and user-recorded measurements. It estimates memory fit; it does not run models or produce inference-speed benchmarks.

## Development evaluation

**Status, December 28, 2026:** packaged v0.1 prototype. The recorded Linux/Python 3.13.5 run passed 52 tests covering memory calculations, profile handling, comparison, catalog validation, exports, command-line behavior and local HTTP flows. Hardware-parser checks used sample outputs, and public examples use synthetic profiles.

## Next development objectives

Validate catalog architecture values against original model configurations, exercise detection on physical Windows/Linux systems, compare estimates with measured memory use, and integrate the Workbench.

This public showcase describes the prototype without distributing its application source, private machine inventories or stored measurements.
