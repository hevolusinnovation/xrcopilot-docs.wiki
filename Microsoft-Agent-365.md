# Microsoft Agent 365 Integration

The Microsoft Agent 365 integration surfaces your XRCopilot agents directly inside Microsoft 365 — so your users can chat with them from Microsoft Teams, in the same conversation experience they already use every day. A dedicated **Agent 365 Bridge** sits between Microsoft 365 and the XRCopilot platform: it receives messages from Teams, forwards them to the right XRCopilot agent, and returns the agent's answer back into the chat.

## How it works

The Bridge connects the two sides:

- **From Microsoft 365 to XRCopilot** — when a user sends a message to the agent in Teams, the Bridge translates it into an XRCopilot chat request and calls the platform on behalf of the configured agent.
- **From XRCopilot back to Microsoft 365** — the agent's reply is translated back into a Teams message. Plain text is rendered as Markdown (which Teams supports natively); related documents are returned as an Adaptive Card with "Open" actions, and any generated files are returned as download links.

**Choosing which agent to talk to.** When a Microsoft 365 organization has more than one XRCopilot agent available, the Bridge helps the user pick one on first use. It presents a selection card listing the available agents; tapping a button connects the current chat to that agent for the rest of the conversation. If the organization has exactly one agent available, the chat is connected to it automatically. From then on, the conversation stays linked to the chosen agent.

**Conversation continuity.** Each Teams conversation is mapped to an XRCopilot conversation, so context is preserved across messages within the same chat.

**Chats served by an orchestrator.** A Teams deployment can be answered by an orchestrator of your tenant instead of a single agent. In that case the person writing from Teams is recognized as an XRCopilot user of the deployment's company, and the conversation, the orchestrator run and anything it starts — for example a business process started by a chat tool, with that process's start roles — carry that user. A sender who is not a user of that company gets a clear message and nothing runs. When the orchestrator asks a question («Shall I open the case like this?»), the next message from the same user answers it and resumes that run instead of starting a new one.

## What you can do

- **Chat with your XRCopilot agents from Microsoft Teams** — ask questions and get answers grounded in your own knowledge base, without leaving Teams.
- **Send attachments** — files attached to a Teams message are passed to the agent for processing.
- **Receive rich responses** — answers come back as formatted text, with related documents surfaced as cards and generated files offered as download links.
- **Bring in Microsoft 365 context (optional)** — when configured for an agent, the Bridge can enrich a request with relevant context from the user's own Microsoft 365 account — such as recent emails, upcoming calendar events, and recently modified SharePoint / OneDrive documents — so the agent can give more relevant, contextual answers. This is opt-in per agent and is skipped silently if it is not available, so it never blocks a reply.

## Requirements & provisioning

- A **Microsoft 365 tenant** with Microsoft Teams.
- One or more **XRCopilot agents** published from the XRCopilot platform for your organization.
- The Agent 365 Bridge and its Microsoft 365 app package are **provisioned and operated by Hevolus**. Setup — including registering the agent app in your tenant and connecting it to your XRCopilot agents — is handled as part of onboarding; there is nothing for end users to install beyond the Teams app made available to them.

Optional Microsoft 365 context (mail, calendar, SharePoint / OneDrive) requires the relevant Microsoft Graph permissions to be granted in your tenant. This is arranged with Hevolus during setup.

To enable the integration or add agents to it, contact Hevolus or your administrator.

## Related

- [[Home]] — platform overview
- [[Getting-Started]] — authentication and your first agent chat
- [[Administrator-Guide]] — publishing and configuring agents

> **Agent 365 vs. A2A.** This integration is distinct from XRCopilot's **Agent-to-Agent (A2A) protocol** support (see [[Changelog]]). A2A lets *external* A2A-capable clients — including Microsoft Copilot Studio — discover and invoke your XRCopilot agents as delegated agents. The Agent 365 Bridge, by contrast, surfaces your agents *inside* Microsoft 365 / Teams as a chat experience for end users. They address different scenarios and can be used independently.
