# Business Process Management (Processes)

## What is the Processes module

**Business Process Management (BPM)** lets your organization model, run and monitor **long-lived business processes** following the **BPMN 2.0** standard. Unlike orchestrators (short-lived, agent-to-agent workflows) and Agent Tasks (single executions), a **process** is a *stateful* entity that can run for hours or days, alternating automated (AI) steps with human steps, waiting for approvals or external input, and branching on conditions.

BPM is delivered as a **separately licensed module**. Until the license is enabled for your tenant, the **Processes** menu group is hidden — even for administrators. Contact Hevolus to enable it.

## Access and roles

Once the license is active, access within the Processes group is role-based:

| Capability | Where it lives | Who can use it |
|---|---|---|
| **My Tasks** — the personal worklist of assigned work items | `/my-tasks` | Any valid user in the tenant |
| **Processes** — list, design and publish processes | `/processes` (designer at `/processes/designer`) | `process-manager` |
| **Process Categories** — the process/task taxonomy | `/process-categories` | `process-manager` |
| **Business Roles** — organizational roles used by process lanes | `/business-roles` | `process-manager` |
| **Process Performance** — planned-vs-actual dashboards | `/process-performance` | `process-manager` |
| **Process Instances** — live monitoring and interventions | `/process-instances` | `process-operator` |

> A user's roles are resolved **server-side** — the worklist only shows the work items for the roles a user actually holds.

## Designing a process

Open a process and use the visual **designer** to build the BPMN 2.0 diagram; the properties panel configures each node.

| Element | What to configure |
|---|---|
| **Human activity** | The **business role** (lane) it's assigned to, and an optional **form** to fill in |
| **AI-assisted activity** | The AI pre-fills the step, then a person reviews and confirms |
| **Automated activity** | The **Agent Task** the engine runs without human intervention |
| **Exclusive / parallel gateways** | Exclusive = one branch chosen by condition; parallel = fork into multiple branches |
| **Lanes** | Mapped to **business roles** (see below) |
| **Start / End events, sub-processes** | Process entry/exit and reusable sub-flows |

**Forms** are defined at design time with a reusable **form builder**: text, long text, number, yes/no, date, dropdown and user-picker fields, with an on-demand preview. Dropdown options can be a static list **or** pulled **dynamically from an External Datasource** (SQL or REST, configured in the admin **External Datasources** page) via a field-options target that maps two result columns to value and label.

**Gateway conditions** — on an **exclusive** gateway, each outgoing flow can carry a condition (**variable**, **operator** — equals / not equals / greater / less / ≥ / ≤ / exists — and **value**), with one branch optionally marked as the **default (else)**. The engine evaluates them and routes the token to the matching branch; the condition is shown as a label on the arrow.

A definition is **versioned**: saving overwrites the single working draft, and a new published version is created only when you publish.

## Business roles

Process lanes use a dedicated **business role** entity (managed at `/business-roles`), separate from XRCopilot's platform RBAC roles. A human activity assigned to a business role becomes visible to all of that role's members. Create roles and manage their members (add/remove from the picker) on the page.

A human activity can also be **assigned to a specific user chosen by the process itself**, instead of relying only on a business role. An upstream human task captures a user through a **user-picker** form field, and a downstream human activity is configured (in the designer's properties panel) to be assigned to the user held in that variable — so, for example, a manager can decide in-flow who executes the next step. The nominated person then finds the task directly in their **My Tasks** (exclusive assignment); if the variable is empty at run time, the activity falls back to its business-role lane as a pool. This works for human and AI-assisted activities (an automated activity has no assignee).

## Starting process instances

| Method | How it works |
|---|---|
| **Start form** | Configure a form on the Start event; the operator fills it in and its fields become the initial **case data** |
| **New instance (UI)** | From the monitoring page, pick a startable process, fill the start form, and start it |
| **External webhook** | A process can expose an inbound webhook (reachable through the public API gateway) secured by a one-time **`X-Api-Key`**; the request payload becomes the initial case data. Create / regenerate the key / delete it from the process detail — the key is shown only once. See [[Webhooks-Agent-Tasks]]. |

**Per-process start permissions** are configured via business roles: administrators can always start; if no role is configured the `process-operator` decides; otherwise role membership applies. (The external webhook bypasses this check.)

> The external start webhook **is reachable through the public API gateway**: `POST https://apim-hipexr-prod-italynorth.azure-api.net/api/lab-public/hooks/process/{hookId}`, with the same two-header authentication as Agent Task webhooks (`Ocp-Apim-Subscription-Key` + `X-Api-Key`). See [[Webhooks-Agent-Tasks]] → *Starting a Process via Webhook* for the full HTTP reference.

## Monitoring and operational interventions

The **Process Instances** page (`/process-instances`, role `process-operator`) shows:

- a **live diagram** with active nodes highlighted, updated in real time;
- a full event **timeline** for each instance;
- **audited interventions** — cancel, retry an activity, edit the case data, reassign a work item — each recorded with who, when and what.

## Performance and lead time

The **Process Performance** dashboards (`/process-performance`, role `process-manager`) compare each activity's **planned** duration (configured on the activity) with its **actual** duration, distinguishing:

- **execution time** — the actual work duration (for human tasks, optionally declared by the operator at closure);
- **lead time** — from creation to closure.

A configurable maximum **lead-time threshold** per activity triggers an **email alert** to the process **owners** (a process can have multiple owners) when an activity stalls. The dashboard offers a per-process view (execution, lead time, variance, **efficiency %**) and an aggregated view by process or category. The planned duration can be manually overridden (audited).

## Categorization and governance

Use **Process Categories** (`/process-categories`, role `process-manager`) to govern processes. Each process can carry a two-level category (**Family → Group**), one or more **owners**, a **criticality** level, a **data-sensitivity** level and free key→value **tags**; activities have a dedicated **task category**. A shared **default catalog** (Value / Governance / Enablement families plus groups) is provided as a read-only baseline that you can extend with your own groups. The process list shows a **Category** column and filter.

## Availability

The Processes module requires the dedicated BPM **license** on your tenant (the menu group is hidden without it). Within the module, `process-manager` covers design, governance and performance, `process-operator` covers instance monitoring, and **My Tasks** is available to every valid user.
