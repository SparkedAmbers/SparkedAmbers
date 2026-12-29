# Sovereign AI portable tools — v0.1

[Back to portfolio](../README.md) · [Sovereign AI Commons](sovereign-ai-commons.md)

Three standalone Python prototypes support the broader local-first research program. These are packaged development components with documented integration interfaces, developed through AI-assisted implementation and review.

## Universal Inference Bridge

A common text-chat interface for Ollama, llama.cpp server, LM Studio and OpenAI-compatible endpoints, including configurable NVIDIA NIM and AMD Token Lab adapters. Implements model discovery, streaming, cancellation, timeouts, consistent error handling and usage reporting. External requests require explicit, time-limited authorization; local mock operation is available.

The package records **62 passing Linux/Python 3.13.5 tests** using mock transports and a loopback server replaying sample provider responses. This milestone evaluates adapter behavior with synthetic responses; live-provider evaluation is a next development step.

## Portable Agent and MCP Toolkit

JSON/Markdown agent definitions, local MCP tool discovery and calls over stdio, tool allowlists, read-only defaults, explicit write approvals, activity-log redaction, mock planners and report exports. Lightweight evaluation records elapsed time, tool outcomes and token usage when supplied by a model.

The package records **31 passing Linux/Python 3.13.5 tests**, including the bundled mock MCP server running as a local subprocess. Real model and third-party server integration are next steps. The toolkit's policy checks are application controls; they do not sandbox an independently launched server process.

## Package Verifier

A read-only ZIP inspection utility that records archive and member hashes, checks content against saved manifests, and compares added, removed and changed files. It checks archive contents without extracting or executing them and rejects unsafe member paths and unsupported entries.

The development report records **10 passing synthetic regression tests** and successful manifest readback for the Workbench, Hardware Advisor, Inference Bridge and Agent Toolkit archives. Matching a manifest establishes matching bytes and inventory, not publisher authenticity or software safety.

## Integration direction

Connect these components to the [Workbench](sovereign-ai-workbench.md), assess real local-model interoperability, and keep repeatable synthetic evaluations separate from private workspaces. The [Hardware Advisor](hardware-model-advisor.md) provides a separate memory-planning component.

Status: packaged v0.1 prototypes, December 28, 2026. This showcase releases no proprietary implementation, private records, credentials or local configuration.
