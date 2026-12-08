# Agent-First Kit

Open-source tools and primitives designed for AI agents — across data, web, email, databases, payments, PDFs, and human-in-the-loop UI. Every tool shares one structured contract so agents work without guessing, stay inside real safety boundaries, and plug into any workflow on your own machine.

Homepage: https://agentfirstkit.com

## Install

```powershell
scoop bucket add agentfirstkit https://github.com/agentfirstkit/scoop-bucket
```

Then run one complete 64-bit Windows install command from the table.

## Manifests

| Manifest | Version | Install command | Description |
|---|---|---|---|
| [afdata](bucket/afdata.json) | 0.42.0 | `scoop install agentfirstkit/afdata` | Lint, render, and safely edit structured agent-facing data |
| [afhttp](bucket/afhttp.json) | 0.16.1 | `scoop install agentfirstkit/afhttp` | Web access for agents with browser escalation and takeover |
| [afmail](bucket/afmail.json) | 0.13.0 | `scoop install agentfirstkit/afmail` | Local-first inbox triage, drafting, review, and delivery |
| [afpay](bucket/afpay.json) | 0.11.0 | `scoop install agentfirstkit/afpay` | Policy-controlled payments across multiple wallet networks |
| [afpdf](bucket/afpdf.json) | 0.1.0 | `scoop install agentfirstkit/afpdf` | Article text, structure, and images recovered from PDF layouts |
| [afpsql](bucket/afpsql.json) | 0.13.0 | `scoop install agentfirstkit/afpsql` | Structured PostgreSQL access with explicit read and write modes; also installs `afpsql-readonly` |
| [afslug](bucket/afslug.json) | 0.10.0 | `scoop install agentfirstkit/afslug` | Deterministic Unicode slugs for filesystem and URL segments |
| [afui](bucket/afui.json) | 0.9.0 | `scoop install agentfirstkit/afui` | Typed local interfaces for agent workflows needing human input |

<!-- Generated from the package channel policy; do not edit by hand. -->
