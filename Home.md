# XRCopilot Platform

XRCopilot is Hevolus Innovation's multi-tenant AI agent platform. Users can build, configure and integrate AI agents and multi-agent workflow orchestrators over their own knowledge base, and consume them through the web app's chat interface, through immersive Extended Reality experiences (3D Avatar, 3D Model and Human Avatar, powered by Hevolus' XR platform **H-Verse**), or programmatically via REST API and official SDKs.

## Capabilities

**Agents** — Configured with one or more skills, agents respond to chat requests through a skill-orchestration pipeline that selects and runs the appropriate skill(s) for each message.

**Workflow Orchestrators** — Multi-agent workflows that coordinate several agents and steps to complete a higher-level task, including human-in-the-loop approval steps that pause the workflow until a person approves or rejects — by email link (no login required) or from the portal's approvals page.

**Agent Hub** — An app for the people who *use* agents rather than configure them: at `/hub`, installable on phones and desktops (PWA), it gathers the agents and orchestrators each user can use, the process tasks that concern them and the approvals waiting for their decision, with a switch to move to the full portal.

**Business Process Management (Processes)** — Model, run and monitor long-lived, *stateful* business processes following the **BPMN 2.0** standard, with a visual designer, human / AI-assisted / automated steps, gateways, role-based lanes, forms, live monitoring and performance dashboards. Available as a separately licensed module. See [[Business-Process-Management]].

**Knowledge & RAG** — Organize your content into topics and folders, upload files, and have them indexed so agents can ground their answers in your own knowledge base.

**Agent Governance** — Every action an agent takes outside the platform (MCP tool and skill calls, emails, webhooks, scripts) is checked against the tenant's rules and written to a tamper-evident log. Each tenant chooses its mode — Off, Observe or Enforce — and manages rulebooks (GDPR, AI Act, OWASP, SOC 2, CIS), agent records and suspensions from the **Governance** menu. See [[Administrator-Guide]] → *Agent governance*.

**Agent Tasks** — Define automated agent tasks with input, policy and output-action configuration, including scheduled (cron-based) execution.

**A2A Protocol** — Interoperability with the Agent-to-Agent (A2A) protocol in both directions: agents and orchestrators can be published as A2A endpoints for external A2A-capable clients to consume, and an agent can call external A2A agents as tools of its own during a conversation.

**Microsoft Agent 365** — XRCopilot agents can be surfaced inside Microsoft 365 and Teams through the Agent 365 Bridge integration, letting users chat with them directly from Teams.

**Microsoft Teams Notifications** — Process tasks reach the people who have to carry them out as cards in Microsoft Teams, updated in place as the task is taken, completed, cancelled or reassigned, with email as the fallback. See [[Microsoft-Teams-Notifications]].

**MCP Integrations** — Agents can be connected to Model Context Protocol (MCP) servers to extend their tool and data access. An MCP server can also be **created from a description**, with no code to write or host: see [[MCP-Builder]].

**App Builder** — Build a web application that uses XRCopilot by describing it in words: an assistant writes the code while a live preview updates beside the conversation, and the project can be exported as a ready-to-publish package. Available in preview, enabled per organization. See [[App-Builder]]. *Powered by Claude*.

**Developer keys** — Read-only credentials that let an external code editor read your organization's configuration — agents, topics, orchestrations, embeddable endpoints and the SDK documentation — through the XRCopilot MCP server. See [[Administrator-Guide]] → *Developer keys*.

**Chat & XR Experiences** — Agents and orchestrators can be consumed through the web app's chat interface — including a debug mode to inspect each step of the backend pipeline, and a real-time **voice conversation** with agents on the endpoints where it is enabled — or through Extended Reality endpoints (3D Avatar, 3D Model, Human Avatar) via the integration with Hevolus' XR platform **H-Verse**. See the [[User-Manuals]] for the end-user experience.

**Real-Time Updates** — Long-running operations (skill execution, file indexing, knowledge-graph and orchestration updates) report progress and results in real time via SignalR.

**Official SDKs** — The public REST API is available through three official SDKs: .NET, JavaScript and Python.

## Documentation

| Section | Description |
|---|---|
| [[Getting-Started]] | Authentication, base URL, your first agent chat |
| [[REST-API-Reference]] | Full public REST API |
| [[SDK-Overview]] | .NET / JavaScript / Python SDKs |
| [[SDK-Examples-DotNet]] · [[SDK-Examples-JavaScript]] · [[SDK-Examples-Python]] | Implementation examples |
| [[Webhooks-Agent-Tasks]] · [[Webhooks-Connections-Action-Steps]] | Webhook integration |
| [[Integration-Templates]] | Ready-made integration templates |
| [[Microsoft-Agent-365]] | Using XRCopilot agents in Microsoft 365 / Teams |
| [[Microsoft-Teams-Notifications]] | Process task notifications as Microsoft Teams cards |
| [[MCP-Builder]] | Create an MCP server by describing it, with no code |
| [[App-Builder]] | Build a web app on XRCopilot by describing it |
| [[Business-Process-Management]] | Model, run and monitor BPMN 2.0 processes |
| [[Administrator-Guide]] | Platform administration |
| [[User-Manuals]] | End-user manuals |
| [[Changelog]] | Release history |
