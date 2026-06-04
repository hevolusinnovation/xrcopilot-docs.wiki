# Getting Started

This guide walks you from zero to your first agent chat against the XRCopilot public API — first with a raw REST call, then with each of the three official SDKs.

For the full HTTP contract see [[REST-API-Reference]]; for the SDK surface see [[SDK-Overview]].

---

## 1. Prerequisites

To call the API you need:

- **A tenant (company)** on the XRCopilot platform, identified by your `companyId`.
- **A subscription key** — the API key used to authenticate every request.
- **At least one configured, active agent** inside a topic, so you have a `topicId`, `agentId`, and `endpointId` to chat with. Agents are created and activated from the platform UI (see the [[Administrator-Guide]] and [[User-Manuals]]).

If you do not yet have a subscription key, contact your Hevolus account manager or platform administrator.

---

## 2. Authentication

All API requests require authentication using a subscription key passed in the request header.

**Header:**
```text
Ocp-Apim-Subscription-Key: <YOUR_API_KEY>
```

Every request must include this header. Requests without a valid key are rejected.

---

## 3. Base URL

All endpoints are served under the production base URL:

```text
https://apim-hipexr-prod-italynorth.azure-api.net/api/lab-public/
```

Every request must also include the API version as a query parameter:

| Environment | Version Parameter |
|-------------|-------------------|
| Production | `api-version=2025-05-01` |

---

## 4. Your first chat — REST

Chat is **fire-and-forget on the platform**: the HTTP call accepts your message and the assistant's reply is produced asynchronously. Depending on the surface you use, the result is delivered over SignalR, via history polling, or (for orchestrators) over Server-Sent Events — not necessarily inside the body of the initial call. The SDKs offer both a convenience method that waits for the reply (`ChatAsync`) and a fire-and-forget dispatch (`StartChatAsync`); see section 5.

Send a message to an agent with `POST /agents/{companyId}/{topicId}/{agentId}/{endpointId}/chat`:

```bash
curl -X POST "https://apim-hipexr-prod-italynorth.azure-api.net/api/lab-public/agents/company-123/sales-kb/sales-assistant/default/chat?api-version=2025-05-01" \
  -H "Ocp-Apim-Subscription-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "companyId": "company-123",
    "topicId": "sales-kb",
    "agentId": "sales-assistant",
    "endpointId": "default",
    "message": "What products do you offer for enterprise customers?",
    "conversationId": "550e8400-e29b-41d4-a716-446655440000",
    "answerLanguage": "en"
  }'
```

Reuse the same `conversationId` on subsequent requests to continue the conversation. For the full request/response schema, error codes, and the conversation-history endpoint used to retrieve replies, see [[REST-API-Reference]].

---

## 5. Your first chat — SDK

Install the SDK for your platform (see [[SDK-Overview]] for full installation details), then run the minimal snippet below. As noted in section 4, chat is fire-and-forget under the hood: `ChatAsync` / `chat` is a convenience method that waits for the assistant reply, while `StartChatAsync` / `start_chat` dispatches the message and lets you poll the conversation history for the result.

### .NET

```bash
dotnet add package Hevolus.XRCopilotLab.Client.Public
```

```csharp
using XRCopilotLab.Client;

var client = new AppClient("<YOUR_API_KEY>");

var prompt = new UserPrompt
{
    CompanyId = "company-id",
    TopicId = "topic-id",
    AgentId = "agent-id",
    EndpointId = "endpoint-id",
    Message = "Hello, how can you help me?"
};

var response = await client.Agents.ChatAsync(prompt);
Console.WriteLine(response.Message);
```

### JavaScript

```bash
npm install xrcopilotlab.client.public.js
```

```javascript
const client = new XRCopilotLabClient("<YOUR_API_KEY>");

const prompt = {
    CompanyId: "company-id",
    TopicId: "topic-id",
    AgentId: "agent-id",
    EndpointId: "endpoint-id",
    Message: "Hello, how can you help me?"
};

const response = await client.chatAsync(prompt);
console.log(response.message);
```

### Python

```bash
pip install hevolus-xrcopilotlab
```

```python
import asyncio
from xrcopilotlab import XRCopilotLabClient
from xrcopilotlab.models import UserPrompt


async def main():
    async with XRCopilotLabClient(api_key="<YOUR_API_KEY>") as client:
        prompt = UserPrompt(
            company_id="company-id",
            topic_id="topic-id",
            agent_id="agent-id",
            endpoint_id="endpoint-id",
            message="Hello, how can you help me?",
        )
        response = await client.agents.chat(prompt)
        print(response.message)


asyncio.run(main())
```

---

## Next steps

- [[REST-API-Reference]] — the complete public REST API: topics, profiles, agents, chat, orchestrators, and common services.
- [[SDK-Overview]] — services reference, data models, and error handling across the three SDKs.
- [[SDK-Examples-DotNet]] · [[SDK-Examples-JavaScript]] · [[SDK-Examples-Python]] — runnable, end-to-end examples per language.
