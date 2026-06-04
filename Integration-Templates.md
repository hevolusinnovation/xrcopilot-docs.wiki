# Agent Tasks — Integration Templates

Step-by-step guides for integrating XRCopilot Agent Tasks with Power Automate, SharePoint, and Azure Logic Apps.

> **Prerequisiti**: un Agent Task configurato con trigger Webhook, l'API key generata, e la subscription key APIM. Vedi [[Webhooks-Agent-Tasks]] per i dettagli tecnici completi. Per invocare endpoint HTTP esterni *dall'interno* di un workflow orchestrator, vedi [[Webhooks-Connections-Action-Steps]].

---

## Table of Contents

- [Credenziali Necessarie](#credenziali-necessarie)
- [Power Automate](#power-automate)
- [SharePoint](#sharepoint)
- [Azure Logic Apps](#azure-logic-apps)
- [Ricezione Risultati (Outbound Webhook)](#ricezione-risultati-outbound-webhook)
- [Troubleshooting](#troubleshooting)

---

## Credenziali Necessarie

Tutte le integrazioni richiedono queste credenziali:

| Credenziale | Dove trovarla | Dove configurarla |
|-------------|---------------|-------------------|
| **APIM Subscription Key** | Fornita dall'amministratore XRCopilot | Header `Ocp-Apim-Subscription-Key` |
| **Webhook API Key** | Generata alla creazione del webhook (mostrata una sola volta) | Header `X-Api-Key` |
| **Hook ID** | Visibile nella configurazione del webhook (formato `wh_...`) | URL path |

**URL Base:**
```
https://apim-hipexr-prod-italynorth.azure-api.net/api/lab-public/hooks/{hookId}
```

> **Sicurezza:** Archiviare le credenziali in Azure Key Vault o nelle variabili d'ambiente del flow/logic app. Non inserirle direttamente nel codice del flow.

---

## Power Automate

### Scenario 1: Trigger manuale con invio risultati via email

Un flow attivato manualmente che invoca un agente AI e invia i risultati via email.

**Quando usarlo:** Report on-demand, analisi ad hoc, Q&A con l'agente.

#### Step 1 — Creare il flow

1. Power Automate > **My flows** > **New flow** > **Instant cloud flow**
2. Nome: `XRCopilot - Report On-Demand`
3. Trigger: **Manually trigger a flow**
4. Aggiungere un input di testo nel trigger:
   - **Input name:** `Domanda`
   - **Input type:** Text

#### Step 2 — Azione HTTP (invoke webhook)

1. Aggiungere azione **HTTP**
2. Configurazione:

| Campo | Valore |
|-------|--------|
| **Method** | `POST` |
| **URI** | `https://apim-hipexr-prod-italynorth.azure-api.net/api/lab-public/hooks/wh_YOUR_HOOK_ID` |
| **Headers** | (vedi sotto) |
| **Body** | (vedi sotto) |

**Headers:**
```
Ocp-Apim-Subscription-Key: YOUR_APIM_KEY
X-Api-Key: YOUR_WEBHOOK_API_KEY
Content-Type: application/json
```

**Body:**
```json
{
  "question": "@{triggerBody()['text']}",
  "requested_by": "@{triggerBody()['email']}",
  "date": "@{utcNow()}"
}
```

#### Step 3 — Condizione di verifica

1. Aggiungere azione **Condition**
2. Condizione: `Status code` **is equal to** `202`
3. **If yes**: proseguire
4. **If no**: aggiungere azione **Send an email (V2)** con notifica errore

#### Step 4 — Notifica invio

1. Nel ramo **If yes**, aggiungere **Send an email (V2)**
2. Oggetto: `[XRCopilot] Richiesta inviata`
3. Body: `La tua richiesta e' stata presa in carico. Riceverai i risultati via email/inbox XRCopilot appena disponibili.`

> **Nota:** I risultati vengono consegnati in modo asincrono tramite le output actions configurate nell'Agent Task (email, webhook, inbox). Non e' necessario attendere nel flow.

---

### Scenario 2: Trigger automatico da form e ricezione risultati

Un flow che si attiva quando un utente compila un Microsoft Form e riceve i risultati tramite webhook di ritorno.

**Quando usarlo:** Richieste strutturate da utenti interni (es. richiesta analisi, generazione documenti).

#### Step 1 — Creare il form

1. Microsoft Forms > **New Form**
2. Campi suggeriti:
   - `Tipo Richiesta` (Choice: Analisi, Report, Q&A)
   - `Descrizione` (Long text)
   - `Priorita'` (Choice: Alta, Media, Bassa)

#### Step 2 — Flow con trigger Forms

1. Power Automate > **New flow** > **Automated cloud flow**
2. Trigger: **When a new response is submitted** (Microsoft Forms)
3. Azione: **Get response details**

#### Step 3 — Azione HTTP

1. Aggiungere azione **HTTP** con:

**Body:**
```json
{
  "request_type": "@{outputs('Get_response_details')?['body/TipoRichiesta']}",
  "description": "@{outputs('Get_response_details')?['body/Descrizione']}",
  "priority": "@{outputs('Get_response_details')?['body/Priorita']}",
  "submitted_by": "@{outputs('Get_response_details')?['body/responder']}"
}
```

**Headers:** come nello Scenario 1.

#### Step 4 — Ricezione risultati (opzionale)

Per ricevere i risultati nel flow, configurare un secondo flow con trigger **When an HTTP request is received**. Vedi la sezione [Ricezione Risultati](#ricezione-risultati-outbound-webhook).

---

### Scenario 3: Trigger schedulato giornaliero

Un flow che invoca l'agente ogni giorno a un orario prestabilito.

**Quando usarlo:** Report giornalieri automatici, monitoring, digest.

> **Nota:** Questo scenario e' alternativo alla schedule nativa di XRCopilot. Usare la schedule nativa quando non serve logica aggiuntiva nel flow.

#### Step 1 — Creare il flow

1. Power Automate > **New flow** > **Scheduled cloud flow**
2. Frequenza: **Day**, ora: `09:00`, timezone: `(UTC+01:00) Rome`

#### Step 2 — Azione HTTP

**Body:**
```json
{
  "report_date": "@{formatDateTime(utcNow(), 'yyyy-MM-dd')}",
  "report_type": "daily_summary"
}
```

**Headers:** come nello Scenario 1.

---

## SharePoint

### Scenario 1: Analisi documento al caricamento

Quando un documento viene caricato in una document library SharePoint, il flow invoca l'agente per analizzarlo.

**Quando usarlo:** Classificazione automatica documenti, estrazione dati, compliance check.

#### Step 1 — Creare il flow

1. Power Automate > **New flow** > **Automated cloud flow**
2. Trigger: **When a file is created (properties only)** (SharePoint)
3. Configurare:
   - **Site Address:** il sito SharePoint
   - **Library Name:** la document library target

#### Step 2 — Ottenere il link al file

1. Aggiungere azione **Get file properties** (SharePoint)
2. Aggiungere azione **Create sharing link for a file or folder** (SharePoint)
   - **Link Type:** `Organization` (link interno)
   - **Link Scope:** `Organization`

#### Step 3 — Azione HTTP

**Body:**
```json
{
  "action": "analyze_document",
  "file_name": "@{triggerOutputs()?['body/{FilenameWithExtension}']}",
  "file_url": "@{outputs('Create_sharing_link')?['body/link/webUrl']}",
  "library": "@{triggerOutputs()?['body/{Path}']}",
  "uploaded_by": "@{triggerOutputs()?['body/Author/Email']}"
}
```

#### Step 4 — Aggiornare i metadati SharePoint (opzionale)

Se si configura un outbound webhook per ricevere i risultati, un secondo flow puo' aggiornare i metadati del file SharePoint con i risultati dell'analisi:

1. Flow con trigger **When an HTTP request is received**
2. Azione: **Update file properties** (SharePoint)
   - Aggiornare colonne personalizzate (es. `Classificazione`, `Riepilogo`)

---

### Scenario 2: Elaborazione lista SharePoint

Elaborare elementi di una lista SharePoint in batch, inviandoli all'agente per analisi o arricchimento.

**Quando usarlo:** Arricchimento dati, analisi batch, generazione contenuti per ogni elemento.

#### Step 1 — Creare il flow

1. Trigger: **Recurrence** (es. ogni lunedi' alle 8:00)
2. Azione: **Get items** (SharePoint)
   - Filtro: `Status eq 'Da elaborare'`

#### Step 2 — Apply to each

1. Aggiungere **Apply to each** sulla collezione di item
2. Dentro il ciclo, aggiungere azione **HTTP**

**Body:**
```json
{
  "item_id": "@{items('Apply_to_each')?['ID']}",
  "title": "@{items('Apply_to_each')?['Title']}",
  "description": "@{items('Apply_to_each')?['Description']}",
  "action": "enrich"
}
```

3. Dopo l'HTTP, aggiungere **Update item** per cambiare lo stato a `In elaborazione`

> **Attenzione:** Rispettare il rate limit. Se la lista ha molti elementi, usare `batchWindowSeconds > 0` nella configurazione webhook per aggregare le richieste.

---

## Azure Logic Apps

### Scenario 1: Orchestrazione con Service Bus

Integrare XRCopilot in un workflow piu' ampio che usa Azure Service Bus per disaccoppiare i passi.

**Quando usarlo:** Pipeline enterprise, orchestrazioni multi-sistema, workflow con compensazione.

#### Step 1 — Creare la Logic App

1. Azure Portal > **Logic Apps** > **Create** > **Consumption** (o Standard)
2. Workflow: **Blank Logic App**

#### Step 2 — Trigger Service Bus

1. Trigger: **When a message is received in a queue (auto-complete)**
2. Queue: `agent-task-requests` (o il nome della vostra coda)

#### Step 3 — Parse del messaggio

1. Azione: **Parse JSON**
2. Schema:
```json
{
  "type": "object",
  "properties": {
    "correlationId": { "type": "string" },
    "requestType": { "type": "string" },
    "payload": { "type": "object" }
  }
}
```

#### Step 4 — Azione HTTP

1. Azione: **HTTP**

**URI:** `https://apim-hipexr-prod-italynorth.azure-api.net/api/lab-public/hooks/wh_YOUR_HOOK_ID`

**Headers:**
```
Ocp-Apim-Subscription-Key: @{parameters('ApimKey')}
X-Api-Key: @{parameters('WebhookApiKey')}
Content-Type: application/json
```

**Body:**
```json
{
  "correlation_id": "@{body('Parse_JSON')?['correlationId']}",
  "request_type": "@{body('Parse_JSON')?['requestType']}",
  "data": @{body('Parse_JSON')?['payload']}
}
```

#### Step 5 — Gestione errori

1. Configurare **Run after** sull'azione HTTP: `has failed`, `has timed out`
2. Nel ramo errore: inviare un messaggio alla dead letter queue o notificare via email

> **Best practice:** Utilizzare i parametri della Logic App (o Key Vault reference) per le credenziali, non valori inline.

#### Step 6 — Parametri Logic App

Configurare i parametri nel designer o nel template ARM:

| Parametro | Tipo | Valore |
|-----------|------|--------|
| `ApimKey` | SecureString | La subscription key APIM |
| `WebhookApiKey` | SecureString | L'API key del webhook |

---

### Scenario 2: Elaborazione email in arrivo

Quando arriva un'email con specifiche caratteristiche, estrarre il contenuto e invocarlo all'agente.

**Quando usarlo:** Automazione customer support, analisi richieste via email, triage automatico.

#### Step 1 — Trigger email

1. Trigger: **When a new email arrives (V3)** (Office 365 Outlook)
2. Filtri:
   - **Subject Filter:** `[Support]`
   - **Include Attachments:** Yes (se necessario)

#### Step 2 — Azione HTTP

**Body:**
```json
{
  "action": "analyze_email",
  "subject": "@{triggerOutputs()?['body/subject']}",
  "body": "@{triggerOutputs()?['body/bodyPreview']}",
  "sender": "@{triggerOutputs()?['body/from']}",
  "received_at": "@{triggerOutputs()?['body/receivedDateTime']}",
  "has_attachments": @{triggerOutputs()?['body/hasAttachments']}
}
```

#### Step 3 — Gestione allegati (opzionale)

Se l'email ha allegati:

1. **Apply to each** sugli allegati
2. **Create file** (OneDrive/SharePoint) per salvare l'allegato
3. Includere il link nel payload webhook

---

## Ricezione Risultati (Outbound Webhook)

Per ricevere i risultati dell'esecuzione nel flow/logic app, configurare un endpoint HTTP come output action nell'Agent Task.

### Power Automate

#### Step 1 — Creare il flow di ricezione

1. Power Automate > **New flow** > **Automated cloud flow**
2. Trigger: **When an HTTP request is received**
3. **Request Body JSON Schema:**

```json
{
  "type": "object",
  "properties": {
    "executionId": { "type": "string" },
    "taskId": { "type": "string" },
    "taskName": { "type": "string" },
    "companyId": { "type": "string" },
    "status": { "type": "string" },
    "durationMs": { "type": "integer" },
    "timestamp": { "type": "string" },
    "agentResponse": { "type": "string" },
    "files": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "fileName": { "type": "string" },
          "url": { "type": "string" },
          "contentType": { "type": "string" }
        }
      }
    }
  }
}
```

> **Nota**: dal 22 maggio 2026, il body dell'outbound webhook è templato. Lo schema mostrato sopra è il **default** — viene emesso quando `bodyTemplate` non è configurato lato XRCopilot. Se il template è personalizzato, lo schema cambia di conseguenza. Vedi la sezione "Custom body templates" in [[Webhooks-Agent-Tasks]].

4. Copiare l'**HTTP POST URL** generato dal trigger

#### Step 2 — Configurare l'output action in XRCopilot

1. Nell'editor dell'Agent Task > tab **Output**
2. Abilitare **Outbound Webhook**
3. Incollare l'URL del trigger Power Automate
4. Method: `POST`
5. Include Full Response: abilitato

#### Step 3 — Processare i risultati

Nel flow di ricezione, dopo il trigger:

1. **Condition**: `status` is equal to `Completed`
2. **If yes**:
   - Salvare `agentResponse` in SharePoint/OneDrive
   - Inviare email con i risultati
   - Aggiornare un record CRM
3. **If no**:
   - Notificare l'errore via Teams/email
4. **Response**: restituire `200 OK` con body `{ "received": true }`

### Azure Logic Apps

Identico al pattern Power Automate. Usare il trigger **When an HTTP request is received** e configurare lo schema JSON come sopra.

---

## Troubleshooting

### Errori comuni

| Problema | Causa | Soluzione |
|----------|-------|-----------|
| HTTP 401 Unauthorized | API key o APIM key mancante/errata | Verificare entrambi gli header. La webhook API key e' case-sensitive. |
| HTTP 403 Forbidden | Webhook disabilitato o IP non in whitelist | Verificare che il webhook sia abilitato e che l'IP del connettore sia in whitelist. |
| HTTP 404 Not Found | Hook ID errato | Verificare il hookId nell'URL (formato `wh_...`). |
| Nessun risultato ricevuto | Output action non configurata | Verificare che almeno un output action (email/webhook/inbox) sia abilitato nel tab Output. |
| Risultati duplicati | Flow di ricezione senza deduplica | Usare l'header `X-XRCopilot-ExecutionId` (o `X-Idempotency-Key`) per deduplica. |
| Timeout del flow | Execution timeout troppo basso | Aumentare `timeoutSeconds` nel tab Policy dell'Agent Task. |
| Quota exceeded | Troppe esecuzioni giornaliere | Aumentare `maxDailyExecutions` nel tab Policy, o usare batching. |

### IP degli outbound webhook XRCopilot

Per configurare il firewall o le regole di accesso del vostro endpoint di ricezione, gli outbound webhook provengono dagli IP in uscita della piattaforma (regione Italy North). Contattare l'amministratore XRCopilot per la lista aggiornata degli IP in uscita.

### Log e diagnostica

1. **Tab Monitoring** dell'Agent Task: statistiche esecuzioni, grafici trend, quota usage
2. **Execution Logs**: dettaglio di ogni esecuzione (input, output, durata, errori)
3. **Delivery Logs**: stato di consegna per ogni output action (delivered/failed/retrying)

---

## See Also

- [[Webhooks-Agent-Tasks]] — riferimento tecnico completo del webhook Agent Task
- [[Webhooks-Connections-Action-Steps]] — invocare endpoint HTTP esterni da un orchestrator
- [[REST-API-Reference]] · [[Getting-Started]] · [[SDK-Overview]]

---

*Ultimo aggiornamento: 2026-05-22*
