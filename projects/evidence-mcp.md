# Evidence MCP

[Back to portfolio](../README.md)

## Purpose

Structured retrieval interfaces for AI assistants, with a separate read-only bridge.

## Implementation and documented evaluation

An original 21-tool MCP implementation and a separate 42-tool review package for source search, citation resolution, hash comparison and coverage reporting. Historical R3.1 evaluation recorded 89 store-location checks and 15 failure-injection checks. The bridge excludes write actions; the underlying evidence server can create derived outputs. Cloud-connected clients may receive tool responses. The latest committed branch was not functionally retested in that review.

## Next development objectives

Repeat functional tests on the current branch and evaluate interoperability and privacy boundaries.

Development results are documented AI-assisted evaluations, not independent peer review. Confidential source data and proprietary code are excluded.
