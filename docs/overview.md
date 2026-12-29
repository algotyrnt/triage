# Overview & Concepts

Welcome to **triage**—a zero-overhead Go panic isolation tool, automated GitHub issue & bugfix PR engine, and AI diagnostic platform.

> [!NOTE]
> **Project Status: Research Project (Unmaintained)** — Triage is an open-source research project provided as-is for research and educational purposes. It is not intended for production use, is no longer actively developed or monitored, and is available under the Apache License 2.0.

```
Go HTTP Server (your app)
        │  panic → defer/recover
        ▼
 triage SDK Middleware
        │  async, non-blocking POST (<0.02ms overhead)
        ▼
 Triage Server  (:8080) [Zero-Dependency Single Binary / Container]
  ├── Embedded Studio Dashboard (Vite + React 19 SPA)
  ├── Embedded SQLite Database  (Zero-config auto-migration)
  ├── Ingestion & In-Memory Auth (<1ms API key verification)
  ├── Server-Driven OAuth & JWT Session RBAC (Owner/Admin/Dev/Viewer)
  ├── Resolve Multi-File Package AST Context
  │     ├── Crash function *ast.FuncDecl
  │     ├── Receiver struct & type definitions (cross-file)
  │     └── Related constructors (New<Type>) & package helpers
  ├── Multi-Provider AI analysis       → root_cause + suggested_fix + git patch
  ├── Automated GitHub Actions
  │     ├── File GitHub Issue with AST snippets & telemetry
  │     └── Open Bugfix Pull Request with auto-applied git diff
  └── Return JSON response / Stream Live Incidents via SSE
```

---

## Design Motivation

This project explores three core technical problems in automated Go panic diagnosis:

1. **High Token Consumption & Prompt Dilution:** Sending whole 2,000-line source files to LLMs causes excessive token usage and dilutes model attention with unrelated code.
2. **Missing Cross-File Context:** Raw stack traces lack source context, while isolated single-function snippets miss cross-file struct definitions, types, and uninitialized constructors needed for accurate diagnosis.
3. **Synchronous Request Latency:** Synchronous panic telemetry dispatch blocks active HTTP request goroutines and adds latency under load.

### The Triage Approach

- **Multi-File Package AST Slicing:** Using Go's standard `go/parser` and `go/ast` packages, Triage isolates the exact crashing function along with referenced struct definitions, constructors, and helper functions across package files.
- **Domain-Aware AI Triage:** Enriches LLM prompts with optional architectural context and business invariants, ensuring diagnoses and generated patches respect your service boundaries.
- **>90% Token Reduction:** Instead of sending entire repositories or 2,000-line source files, Triage delivers a selectively pruned multi-file context to AI models, reducing diagnostic costs to less than $0.0001 per incident.
- **Sub-0.02ms Client Latency:** Telemetry is handed off to an asynchronous 4-worker pool backed by a 1,000-job queue. HTTP responses return immediately with zero blockage.
- **Automated Bugfix Pull Requests:** Creates dedicated fix branches, synthesizes clean fixes via the AI engine, commits the changes, and opens a GitHub Pull Request with 1 click.
- **Automated GitHub Issue Triaging:** Automatically creates GitHub issues with structured root causes, formatted AST code, and drop-in git patches.
- **Multi-Project & Monorepo Support:** Track multiple Go services from a unified workspace with automatic `go.mod` module discovery and a project switcher in the dashboard header.
- **Real-Time Telemetry Streaming (SSE):** Unidirectional Server-Sent Events stream newly ingested crashes and incident state updates directly to connected dashboards with zero page reloads.
- **Zero-Dependency Single-Container Self-Hosting:** Run the entire system with embedded SQLite and embedded React UI in a single lightweight container or standalone binary.

---

## Architecture at a Glance

| Component            | Port     | Technology             | Purpose                                                                         |
| :------------------- | :------- | :--------------------- | :------------------------------------------------------------------------------ |
| **Triage Server**    | `:8080`  | Go 1.26+ (Embedded UI) | Telemetry ingestion, AST slicing, Multi-provider AI, and React Studio Dashboard |
| **Go Client SDK**    | Embedded | Go 1.22+               | Non-blocking HTTP middleware with panic recovery                                |
| **Embedded Storage** | Embedded | SQLite (WAL mode)      | Zero-config embedded persistence for incidents, keys, and settings              |
| **Documentation**    | —        | Markdown (`docs/`)     | Technical reference and integration guides                                      |

---

## Next Steps

- [5-Minute Quickstart Guide](./quickstart.md)
- [Go SDK Integration](./sdk.md)
- [GitHub App & PR Automation](./github-integration.md)
- [Self-Hosting with Docker](./self-hosting.md)
