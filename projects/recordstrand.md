# RecordStrand

[**Launch the interactive browser demonstration**](https://sparkedambers.github.io/SparkedAmbers/RecordStrand_Demo%284%29.html)

The demonstration uses fictional records and simulated audio, requires no installation, and is separate from the private desktop application.

[Back to portfolio](../README.md)

## Purpose

A local-first workspace for organizing complex information, preserving source provenance and retrieving relevant records.

## Implementation and documented evaluation

A Python/SQLite single-user workspace with a loopback browser interface, source search, linked matters, revision history, intake hashes and offline citation extraction. The review build imports prepared transcripts; separate development components explore offline transcription using Whisper.cpp and FFmpeg. Development has progressed through versions 0.1–0.7 and an integration review build.

**Status:** working prototype. December 18 development review recorded 54 passing tests and a browser smoke test with optional dependencies, and 41 passing tests on a scratch copy of 0.7 after supplying a synthetic acquisition manifest. Windows installation and real-world retrieval quality remain unverified.

## Next development objectives

Evaluate retrieval accuracy and local model integration; improve installation reproducibility.

Development results are documented AI-assisted evaluations, not independent peer review. Confidential source data and proprietary code are excluded.
