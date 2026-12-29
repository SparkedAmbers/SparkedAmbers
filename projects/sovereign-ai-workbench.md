# Sovereign AI Workbench v0.1

[Back to portfolio](../README.md) · [Sovereign AI Commons](sovereign-ai-commons.md)

## Purpose

A local-first notebook for research notes and model conversations, developed through AI-assisted implementation and review. Projects, timestamped notes and conversation records stay in a local SQLite workspace.

## Implemented prototype

- Create, rename, archive and restore projects; export chronological records as Markdown or JSON.
- Try a fictional Cedar Library project with a deterministic mock reply, without a model or network connection.
- Configure Ollama or an OpenAI-compatible endpoint.
- Review the destination and request body before authorizing a single inference request. External endpoints require HTTPS and explicit session enablement; restart restores offline mode.
- Keep optional request credentials out of the database and exports.
- Use a loopback browser interface built with Python's standard library.

**Status, December 28, 2026:** packaged v0.1 prototype. The recorded Linux/Python 3.13.5 run passed four tests covering persistence and exports, provider wire formats, external-request authorization and request guards. A later isolated Linux rehearsal reproduced all four tests using synthetic records and mock providers.

## Development direction

Evaluate real local-model connections, improve usability, and integrate the [Hardware and Model Advisor](hardware-model-advisor.md) and [portable inference and agent tools](sovereign-ai-tools.md). Integration interfaces are documented separately.

The workspace is a single-user local tool. SQLite storage and exports are unencrypted, and a selected model service has its own privacy behavior. Public descriptions exclude private workspaces, credentials and proprietary application source.
