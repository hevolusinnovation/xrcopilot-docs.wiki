# XRCopilot Platform

XRCopilot is Hevolus Innovation's multi-tenant AI agent platform. It lets you build, configure and integrate AI agents and multi-agent workflow orchestrators over your own knowledge base, and consume them via REST API or official SDKs.

## Capabilities

**Multi-skill AI agents** — Agents are configured with one or more skills and respond to chat requests through a skill-orchestration pipeline. The platform selects and runs the appropriate skill(s) for each message and returns the result.

**Workflow orchestrators** — Beyond single agents, you can define multi-agent workflow orchestrators that coordinate several agents and steps to complete a higher-level task.

**Knowledge / RAG** — Organize your content into topics and folders, upload files, and have them indexed so agents can ground their answers in your own knowledge base.

**Agent tasks** — Define automated agent tasks with input, policy and output-action configuration, including scheduled (cron-based) execution.

**A2A protocol support** — Agents and orchestrators can be published as Agent-to-Agent (A2A) endpoints, enabling interoperability with external A2A-capable clients.

**MCP integrations** — Agents can be connected to Model Context Protocol (MCP) servers to extend their tool and data access.

**Real-time updates** — Long-running operations (skill execution, file indexing, knowledge-graph and orchestration updates) report progress and results in real time via SignalR.

**Official SDKs** — The public REST API is available through three official SDKs: .NET, JavaScript and Python.

## Documentation

| Section | Description |
|---|---|
| [[Getting-Started]] | Authentication, base URL, your first agent chat |
| [[REST-API-Reference]] | Full public REST API |
| [[SDK-Overview]] | .NET / JavaScript / Python SDKs |
| [[SDK-Examples-DotNet]] / [[SDK-Examples-JavaScript]] / [[SDK-Examples-Python]] | Implementation examples |
| [[Webhooks-Agent-Tasks]] / [[Webhooks-Connections-Action-Steps]] | Webhook integration |
| [[Integration-Templates]] | Ready-made integration templates |
| [[Administrator-Guide]] | Platform administration |
| [[User-Manuals]] | End-user manuals |
| [[Changelog]] | Release history |
