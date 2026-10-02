# Microsoft Teams Notifications

The tasks of your [[Business-Process-Management]] processes can reach the people who have to carry them out **in Microsoft Teams**, not only by email. Each task arrives as a **card** in a personal chat with the **XRCopilot Notifications** app, and the card keeps itself up to date as the task moves on. Whoever cannot be reached in Teams keeps receiving the email.

Nothing changes until an administrator turns the integration on: without it, task notifications stay email.

> This app only delivers notifications. It is distinct from the [[Microsoft-Agent-365]] integration, which lets users **chat** with XRCopilot agents from Teams.

## What users receive

**A card for every new task.** When a task is created or reassigned, every person it is meant for receives a card — the assigned user, or the members of the activity's business role, plus whoever has taken it. The card shows the activity, the process, who the task is assigned to and when it was opened, with an **Open in XRCopilot** button that leads to the task.

**The card updates itself.** The same card changes as the task moves on, so the chat never fills up with stale tasks:

| What happens | What the card shows |
|---|---|
| Someone takes the task | *Taken by* that person, with the time — or *You took it* for whoever took it |
| The task is completed | *Completed by* that person |
| The task is cancelled | *Cancelled* |
| The task is reassigned to someone else | *Reassigned* |

**Overdue tasks.** When a task goes past the lead-time threshold of its activity (see [[Business-Process-Management]] → *Performance and lead time*), its card shows an **overdue** badge with how late it is, and the process owners and the assignee receive a **reminder**.

**One message per person per event.** Every event produces at most one message for each person, and updating a card does not generate a new notification.

**A welcome, and nothing to reply to.** When the app is installed for a user it sends a welcome message. It is a notifications-only app: Teams does not let users write to it — tasks are carried out in XRCopilot, from the card's button.

## Email as the fallback

If Teams cannot reach a user — for example because they are not in the Microsoft tenant connected to your company, or the app cannot be installed for them — that user receives the **email** instead, and appears in the **Users not reachable in Teams** list on the configuration card, with the last error and the time of the last attempt.

The same happens for the whole company if the admin consent stops being valid: notifications fall back to email, and the configuration card says *Consent no longer valid: grant it again*.

## Setting it up

The integration is configured by a **company administrator**, from the **Microsoft Teams** card of the **Bots** page. If the card says the Teams app is not configured, contact Hevolus. Otherwise it takes four steps:

1. **Grant consent** — signs in to Microsoft and asks an administrator of your Microsoft tenant for **admin consent** to the XRCopilot app. Once it is granted, the card shows *Consent granted* and the Microsoft tenant it refers to.
2. **Download the app package** — downloads the Teams app package, which a Teams administrator then uploads to your **organization's app catalogue** in Microsoft Teams.
3. **Verify** — checks the consent and looks for the app in the catalogue. When it finds it, the card shows *App found in the catalog*.
4. **Activity notifications in Teams** — the switch that turns notifications on. It can be enabled only once consent is granted and the app is in the catalogue.

Users do not need to install anything themselves: the app is installed for each user when their first notification is sent.

**One Microsoft tenant per company.** A Microsoft tenant can be connected to one XRCopilot company only; consent for a tenant already connected to another company is refused.

## Known limitations

- A user **without a Microsoft Teams licence** currently receives **neither the card nor the email**.
- Card and welcome texts are currently in **Italian** only.

## Related pages

- [[Business-Process-Management]] — processes, tasks, business roles and lead time
- [[Microsoft-Agent-365]] — chatting with XRCopilot agents from Microsoft Teams
- [[Administrator-Guide]] — platform administration
