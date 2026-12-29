# Triage Documentation

Welcome to the **triage** technical documentation.

> [!NOTE]
> **Project Status: Research Project (Unmaintained)** — Triage is an open-source research project provided as-is for research and educational purposes. It is not intended for production use, is no longer actively developed or monitored, and is available under the Apache License 2.0.

## Documentation Index

### Getting Started

- [Overview & Concepts](./overview.md) — Learn how Triage achieves zero-overhead panic isolation and on-demand AST slicing.
- [5-Minute Quickstart](./quickstart.md) — Spin up a local stack and capture your first AI-diagnosed panic.

### Go SDK

- [Go SDK Integration Guide](./sdk.md) — Integrate Triage middleware into standard `net/http`, Chi, Gin, Echo, or Fiber.
- [SDK Architecture & Telemetry](./sdk-architecture.md) — Deep-dive into the non-blocking panic recovery lifecycle and telemetry payload schema.
- [Monorepos & Multi-Module Architecture](./monorepo-support.md) — Set up Go monorepos, nested `go.mod` detection, `root_dir` path normalization, and service-scoped API keys.

### Engine & Diagnostics

- [AST Engine & Package Context Slicing](./ast-engine.md) — Explore the Go parser, `*ast.FuncDecl` node extraction, and 3-tier caching.
- [Pluggable Multi-Provider LLM Diagnostics](./ai-diagnostics.md) — Configure your preferred AI model (Gemini, OpenAI, Claude, Ollama) for structured root-cause fixes.
- [GitHub App, Issue & PR Automation](./github-integration.md) — Set up automated GitHub issues and 1-click bugfix Pull Request generation.

### Operations & Reference

- [Authentication, RBAC & Team Onboarding](./team-and-rbac.md) — Engine-driven OAuth, JWT session security, RBAC role tiers, and team onboarding.
- [Self-Hosting Guide](./self-hosting.md) — Deploy zero-dependency single-container Triage in your private VPC or cluster.
- [CLI & Configuration Reference](./configuration.md) — Complete CLI flags, embedded storage options, and SDK configuration reference.
- [Development & Release Guide](./development.md) — Makefile commands, testing matrix, and automated SemVer release pipeline.
- [Engine REST API Reference](./api-reference.md) — Complete REST API specifications for telemetry, projects, and AI diagnostics.
- [Troubleshooting & FAQ](./troubleshooting.md) — Solutions for common edge cases and frequently asked questions.

---

## What is Triage?

When a Go HTTP server panics at runtime, **triage**:

1. Non-blockingly catches the panic using standard Go `defer + recover()`.
2. Gathers the stack trace and slices the exact crash site along with cross-file package context (receiver structs, constructors, helper functions) using `go/parser`.
3. Streams the AST snippet to the configured **AI Diagnostic Engine** for instant root cause diagnosis and patch proposals.
4. Auto-creates detailed GitHub issues and enables 1-click **automated bugfix Pull Request generation**.
5. Displays live incidents in your self-hosted **Studio Dashboard UI** with an interactive project switcher.

---

## Ready to get started?

Jump right into the [Go SDK Integration Guide](./sdk.md) or check the [Self-Hosting Guide](./self-hosting.md).
