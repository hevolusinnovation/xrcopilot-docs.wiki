# App Builder

## What App Builder is

**App Builder** lets someone in your organization build a small web application that talks to
XRCopilot by describing it in a chat. An assistant — **App Buddy** — writes the code while a live
preview updates next to the conversation, and the project is saved under your organization so it can
be reopened later or downloaded as a ready-to-publish project.

It is aimed at the case "we need a page, a portal, a small internal tool that uses our agents", not
at replacing a development team. It is available **in preview**.

*Powered by Claude.*

## Getting it enabled

App Builder is **off by default** and is switched on per organization. Enabling it, the monthly
budget and access to the advanced model are set by Hevolus, not from your own administration pages —
ask through the usual support channel and say roughly how many people will use it.

Until it is enabled, the App Builder page is still reachable and explains that the feature is not
active for your organization: nobody gets a blank screen or a permission error.

Access follows the same rule as the other configuration surfaces: it is visible to administrators of
the organization.

## The two starting points

When creating a project you pick one, and it cannot be changed afterwards — the choice decides what
you will need in order to publish the result.

| Starting point | What you get | What publishing it requires |
|---|---|---|
| **App with a backend** | React and TypeScript, plus a small server that talks to XRCopilot on behalf of the browser | Node hosting |
| **Static site** | HTML, CSS and JavaScript with no build step; the chat comes from embedding a publishable endpoint | Any static hosting, even plain storage |

The **static site** needs an endpoint that has been made publicly embeddable. If none exists, the
creation dialog says so and blocks that choice — you enable one from the **Endpoints** page first.
See *Embedded Chat* below for what "publicly embeddable" means and what it exposes.

The **app with a backend** never puts credentials in the browser: the small server holds them, and
the page only talks to that server. This is the same boundary described in *Handling secrets*.

## The monthly token budget

Generating code consumes model capacity, so App Builder has a **monthly budget of tokens per
organization**. It is always visible at the top of the page: how much has been used, the limit, and
the date it renews (the first day of the following month).

What happens as it fills up:

| Situation | What the user sees | What is still possible |
|---|---|---|
| Below 80% | The usage bar | Everything |
| At or above 80% | The bar turns amber, with a warning | Everything |
| Exhausted | "This month's budget is used up, it renews on …" | Opening projects read-only and exporting them |
| Exhausted **while working** | The session is closed **at the end of the current turn**, with the work saved | Exporting; reopening when the budget renews |

Two things worth knowing:

- A session is never cut in the middle of a change. When the budget runs out the assistant finishes
  what it was doing, the project is saved, and only then does the session close.
- The counter is **not** the number of words exchanged: it normalizes the different kinds of model
  usage into a single number, so that the same budget can be compared across models.

If the budget is consistently too small — or too large — ask for it to be adjusted; it is a
per-organization setting.

## Choosing the model

Each session runs on one of two models:

- **Standard** — the default. It is what we recommend: on representative tasks it produced working
  results as often as the advanced one, and costs noticeably less.
- **Advanced** — weighs about **2.5 times** as much on the monthly budget. It is only offered if
  your organization has been allowed to use it, and is worth reserving for tasks where the standard
  model has already struggled.

The choice is made when the session starts and does not change while it runs.

## How a session ends

A session is a working environment that exists only while you are using it. It closes:

- when the user presses **Finish and save** — the project is stored and the environment destroyed;
- **on its own after a period of inactivity**, saving the project first. Reopening it restores the
  files exactly as they were, and the assistant still remembers what you were doing;
- when the **maximum duration** is reached, again saving first;
- when the **budget runs out**, at the end of the turn.

The rule to communicate to users is simple: **nothing is saved until the project is saved** — which
happens automatically in all the cases above, but not if the browser tab is simply closed
mid-session. In that case the work is preserved anyway when the environment is reclaimed, but the
predictable path is to press *Finish and save*.

Only **one session at a time** can be open on a project. If a colleague already has one open, the
list offers *Resume* instead of *Open*, pointing at the same session.

## What App Builder cannot do

Being explicit here saves disappointment later:

- **No new dependencies.** The set of libraries is fixed by the starting point. If a request needs a
  library that is not there, the assistant says so in the chat and offers an alternative instead of
  silently producing something that will not run.
- **No other technologies.** The two starting points are the whole catalogue.
- **We do not host the result.** App Builder builds and stores the project; publishing it is yours to
  do, with the instructions included in the export.
- **The generated application cannot administer XRCopilot.** From inside App Builder it can read and
  chat; operations that delete or modify configuration are not available to it.

## Where the code lives, and how to take it away

The project is stored in your organization's own storage, and can be exported at any time — also
when no session is open — as an archive containing the complete project plus a README with the setup
and publishing steps, and a template for the configuration file where the API key goes.

The export never contains the assistant's own working files, and never contains your API key: the
key is something you add when you publish.
