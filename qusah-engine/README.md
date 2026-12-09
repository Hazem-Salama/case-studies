<p align="center"><img src="assets/banner-en.jpg" alt="Qusah Engine: one engine, every operation" width="100%"></p>

<p align="center">
  <b>English</b> · <a href="README.ar.md">العربية</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-5.6-15183a?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Node.js-20%20%C2%B7%20Express-15183a?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/BigQuery-3%20regions-15183a?style=flat-square&logo=googlebigquery&logoColor=white" alt="BigQuery">
  <img src="https://img.shields.io/badge/Render-web%20%C2%B7%20cron-15183a?style=flat-square&logo=render&logoColor=white" alt="Render">
  <img src="https://img.shields.io/badge/Claude-Haiku%20%C2%B7%20Sonnet%20%C2%B7%20Opus-15183a?style=flat-square&logo=anthropic&logoColor=white" alt="Claude">
  <img src="https://img.shields.io/badge/Python-LightGBM-15183a?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Vitest-506%20tests-15183a?style=flat-square&logo=vitest&logoColor=white" alt="Vitest">
</p>

# Qusah Engine: the operations engine behind five Saudi e-commerce brands

**One engine, every operation.** Qusah runs five online stores on Salla: Qusah, Latafa, Bareq, Verzasca and Nsmat. Every order, cart, shipment, invoice, ad riyal and WhatsApp message passes through one service, the Qusah Engine. It records the data in BigQuery, posts the books to Zoho, splits shipments in OTO and sends WhatsApp campaigns. It also runs Rasid, an AI colleague that answers each team in ClickUp from the company's own numbers.

Internal platform · Arabic-first · finance, logistics, marketing, brand and management teams · **My role: lead engineer. I designed the engine and wrote it, from the first Salla sync in February 2026 to the AI agent on top of it.**

> **The code belongs to the company and is private.** I'm happy to walk through the architecture, the data model or any decision below:
> **[HazemSalama108@gmail.com](mailto:HazemSalama108@gmail.com)** · [LinkedIn](https://linkedin.com/in/hazem-salama-290310310) · [hazemsalama.dev](https://hazemsalama.dev)

<p align="center"><img src="assets/engine-map-en.jpg" alt="Qusah Engine at the centre, with its branches: ingestion, Zoho Books, OTO shipping, WhatsApp campaigns, Rasid and the storefront services" width="100%"></p>
<p align="center"><sub>The engine and its branches. Every branch reads and writes the same BigQuery tables and shares one login, one role model and one activity log.</sub></p>

---

## At a glance

| | |
|---|---|
| **What it is** | One TypeScript service that every operational system in the group branches from, plus a small Python forecasting service |
| **Stores** | 5 Salla stores, each with its own OAuth tokens, webhooks and table set |
| **Branches** | Order and cart ingestion · Salla → Zoho Books accounting · OTO shipment splitting · WhatsApp campaigns · Rasid AI agent · storefront services (live packs counter, live visitors, post-purchase survey) · social and competitor tracking |
| **Size** | About 33,000 lines of TypeScript in `src/` · 126 HTTP routes · 230 commits since 26 Feb 2026 |
| **Quality** | 506 Vitest tests in 45 files. The money, the split and the access rules are pure functions with their own tests |
| **Data** | BigQuery in three regions: the Middle East region `me-central1` for store data, `US` for GA4 and the ad feed, `EU` for the legacy store archive |
| **AI** | Rasid: 33 tools, 22 hourly routines, three Claude tiers routed per step, per-person scope enforced in code |
| **Runtime** | Render: one web service, one Python web service, and cron jobs that call protected endpoints |

---

## Impact

Counted from the production warehouse on 9 Dec 2026. Store revenue stays private.

| | |
|---|---|
| **740K orders · 283K customers · 500K abandoned carts** | All five stores, from December 2020 to today, in one warehouse that every team and Rasid read from |
| **15,460 sales orders · 15,376 invoices · 547 credit notes** | Posted to Zoho Books with no manual entry since go-live on 25 Oct 2026, about **9,800 invoices a month** across the five stores |
| **1,618 marketing bills · 45 gateway settlements** | Ad spend posted per store and platform, and payment-gateway settlements matched to orders |
| **48% of 4,590 shipments re-weighed by the carrier** | The shipping audit found that carriers changed the weight on 2,190 shipments, the first time this was visible |
| **147 orders split into 306 shipments** | Orders over four pieces split by the dictionary rules |
| **6,761 post-purchase ratings, 4.68 / 5** | One per order, read next to the order it belongs to |
| **4.15M WhatsApp messages** | Billing tracked across 8 business accounts |
| **3,458 logged actions** | By finance and logistics staff, each one recorded by name |

Rasid is in pilot with the brand team, and the WhatsApp campaigns are waiting for launch. Their numbers come later.

---

## Architecture

### The engine and what it touches

```mermaid
flowchart TB
    subgraph IN["Sources"]
      direction LR
      SOC["ScrapeCreators<br/>Instagram · TikTok"]
      METAIN["Meta WhatsApp<br/>billing analytics"]
      SALLA["Salla · 5 stores<br/>REST API + signed webhooks"]
      OTOIN["OTO<br/>orders · shipment costs"]
      ADS["Snap · TikTok · GA4<br/>Clarity · Coupler feed"]
    end

    subgraph ENGINE["Qusah Engine: Node 20 · Express · one Render web service"]
      direction LR
      ING["Ingestion<br/>orders · carts · wallet<br/>social · WA billing"]
      ZB["Zoho Books bridge<br/>orders · shipping<br/>marketing · wallet"]
      OS["OTO shipping tool<br/>split · bundles · watch"]
      RA["Rasid<br/>AI agent"]
      WA["WhatsApp campaigns<br/>audiences · approval · pacing"]
      SF["Storefront services<br/>packs · visitors · survey"]
    end

    BQ[("BigQuery: me-central1 · US · EU<br/>every branch reads and writes here")]

    subgraph OUT["Services it drives and calls"]
      direction LR
      STAPE["Stape<br/>server-side tracking"]
      ZOHO["Zoho Books"]
      OTOOUT["OTO orders"]
      PY["Forecast service<br/>Python · LightGBM"]
      CU["ClickUp<br/>chat · tasks"]
      LLM["Claude<br/>Haiku · Sonnet · Opus"]
      THIKAA["Thikaa → WhatsApp<br/>Meta template review"]
      THEME["Store themes"]
    end

    SOC --> ING
    METAIN --> ING
    SALLA --> ING
    SALLA --> ZB
    OTOIN --> ZB
    OTOIN --> OS
    ADS --> RA
    ENGINE <==> BQ
    ING --> STAPE
    ZB --> ZOHO
    OS --> OTOOUT
    RA --> PY
    RA <--> CU
    RA <--> LLM
    WA --> THIKAA
    WA -->|"names · gender"| LLM
    SF <--> THEME
```

**A modular monolith around one warehouse.** Each branch is a folder under `src/services/` with its own routes, storage module and pure-logic module. They share one Express app, one BigQuery client, one login and role model, and one UI shell. A branch never calls another branch's internals; it reads the tables the other one writes. Accounting and shipping are both handled by operations staff, so one sign-in, one sidebar and one activity log mattered more than separate deployments.

### Runtime: what runs when

```mermaid
flowchart LR
    CRON["Render cron jobs<br/>POST + x-sync-secret"]
    subgraph WEB["Render web service · Express"]
      direction TB
      HTTP["126 HTTP routes<br/>pages · APIs · webhooks"]
      subgraph TIMERS["In-process timers"]
        direction TB
        T1["WhatsApp sender · every 65 s"]
        T2["OTO auto-split · every 10 min · behind a switch"]
        T3["Rasid hourly · 22 steps · one copy wins the claim"]
        T4["Rasid DM and thread polling"]
        T5["Packs counter · server-sent events"]
      end
    end
    FC["Render web service<br/>Forecast · FastAPI · Python 3.12"]
    CRON -->|"scheduledSync · every 6 h<br/>zohoSync · every 10 min<br/>abandoned carts · WA costs · social"| HTTP
    T3 -->|"forecasts, with a key"| FC
    T4 -->|"forecast questions"| FC
```

- **Cron jobs only make HTTP calls.** Each protected endpoint checks a shared secret in constant time and fails closed when none is set. The long jobs (Zoho, social) refuse to start while a run of the same job is in progress.
- **In-process timers handle work that needs memory** (the WhatsApp pacing loop, the live counter) or that must answer within seconds (Rasid's chat).
- **Several copies of the server can be running**, during a deploy or when scaled. Before each hourly pass, every copy writes a claim to BigQuery, waits, and only the earliest claim proceeds. That stopped the same message from being answered three times.

### Data: three regions, one rule

```mermaid
flowchart LR
    subgraph ME["me-central1 (Doha)"]
      SA["salla_analytics<br/>orders · carts · zoho_orders · oto · wallet"]
      RS["rasid<br/>rollups · memory · usage · plans"]
      W["wa<br/>campaigns · recipients · media"]
    end
    subgraph US["US"]
      GA["GA4 export × 5"]
      CP["coupler<br/>ad spend feed"]
    end
    subgraph EU["EU"]
      LG["SallaDB<br/>legacy archive 2020–2025"]
    end
    GA -->|"read in US, aggregates written to rasid"| RS
    CP -->|"latest refresh per day"| RS
    LG -->|"old carts, aggregates only"| RS
    SA --> RS
```

BigQuery cannot join across regions, so Rasid's rollups read each region on its own and write only aggregates into `rasid`, next to the store tables. **Customer names, phones and addresses stay in `me-central1`.** The rollups carry no cost of goods, margin or profit; those come from a finance-only tool, and the code decides who may call it.

### One order through Zoho Books

The planner is a pure function: it takes the order's Salla status, its payment type and what already exists in Zoho, and returns the missing steps. Every step is idempotent, so a run that stops halfway resumes at the first missing document.

```mermaid
stateDiagram-v2
    [*] --> waiting: order placed
    waiting --> skipped: cancelled before anything was sent
    waiting --> ordered: sales order<br/>paid online, or COD confirmed
    ordered --> voided: cancelled before the invoice<br/>void + refund the advance
    ordered --> invoiced: invoice at the trigger status<br/>shipped (online) · delivered (COD)
    invoiced --> returned: online return<br/>credit note, refund from it
    invoiced --> manual_return: COD return<br/>credit note, bank refund by finance
    skipped --> [*]
    voided --> [*]
    returned --> [*]
    manual_return --> [*]
```

Finance sets the trigger statuses per store in the dashboard. A trigger fires for its status and every status after it, so an order that skips a status in Salla is not left behind. 13 step types, 7 stages, all covered by unit tests.

### One question to Rasid

```mermaid
sequenceDiagram
    participant P as Team member (ClickUp)
    participant R as Rasid
    participant G as Scope guard (code)
    participant M as Claude
    participant T as Tools
    participant BQ as BigQuery
    P->>R: question, in any dialect, with files
    R->>R: claim the message (one server copy answers)
    R->>G: who is asking, which stores, which tools
    alt outside their scope
      G-->>P: fixed reply written in code
      G->>BQ: log the attempt (3 a day alerts management)
    else in scope
      R->>M: question + their memory + only their tools
      M->>T: tool calls (sales, ad_spend, forecast, sql…)
      T->>BQ: parameterised queries · SQL checked by a dry run against allowed tables
      T-->>M: numbers only
      M-->>R: answer in the asker's dialect, chart if useful
      R-->>P: reply in thread or DM
      R->>BQ: conversation, memory summary, token usage
    end
```

### One WhatsApp campaign

```mermaid
stateDiagram-v2
    [*] --> draft: creator builds it<br/>template · audience · link · pace
    draft --> pending: submit
    pending --> draft: edit
    pending --> rejected: approver rejects
    rejected --> pending: submit again
    pending --> scheduled: approver approves
    scheduled --> sending: start time (system)
    sending --> pilot_done: pilot batch sent (system)
    pilot_done --> sending: approver continues
    sending --> paused: anyone who creates
    scheduled --> paused
    pilot_done --> paused
    paused --> sending: approver resumes
    sending --> sent: last recipient (system)
    sending --> canceled: approver
    sent --> [*]
    canceled --> [*]
```

While `sending`, every 65-second tick asks one pure function how much room the campaign has now: inside the send hours, after the batch rest, under the daily cap. With no room, the campaign records why and when it resumes, and the sender moves on to the next campaign. Every move above is checked in code against the person's role, and a creator can cancel only before approval.

---

## Architecture decisions

| # | Decision | Instead of | Why | Trade-off accepted |
|---|---|---|---|---|
| 1 | **One modular monolith with a branch per system** | A service per integration | One small team, one login and role model, one warehouse; the branches share Salla tokens and tables | One deploy carries every branch, so tests run before each push |
| 2 | **BigQuery as the system of record for everything the engine learns** | A separate operational database | Analysts, Looker and Rasid read the same tables the integrations write; no second copy to sync | Writes are slower and MERGE-based; hot state stays in memory |
| 3 | **Webhooks re-read the full order from Salla, then MERGE** | Trusting the webhook body | Salla sometimes fires before the order is committed; the API copy is complete. A 404 is retried, and a final failure returns 500 so Salla redelivers | One API call per event |
| 4 | **Zoho steps planned by a pure function from status + existing documents** | Event-driven calls per webhook | Events arrive late, twice or out of order; the plan only depends on the current state, so any run is safe to repeat | Every pass reads the current Zoho state for the orders it moves |
| 5 | **A live switch per store and a start date, with dry runs before it** | Going live for all stores at once | Finance tested store by store; switching a store on sends everything since the start date for real | Two settings to keep right per store |
| 6 | **Journals and bills found again by their reference number** | Remembering ids only | A retry after a timeout never doubles a cashback journal or a shipping bill | One lookup before each create |
| 7 | **Marketing spend posted as one bill per store and platform per period** | One bill per day | The income statement carries the spend without thousands of rows; daily detail stays in BigQuery | Today is never posted, only up to yesterday |
| 8 | **Shipment splitting from a per-store piece dictionary, as pure functions** | Splitting by item count | A courier piece is a wrapped parcel, not a unit: small products share a piece, big ones take several | The dictionary has to be curated by logistics |
| 9 | **Marketplace orders are never changed in OTO** | Splitting them like Salla orders | A part created by the API loses the marketplace link and the parcel number | Large marketplace orders ship as they come until OTO exposes those fields |
| 10 | **WhatsApp pacing decided by one pure function (room, wait)** | A queue per campaign | Send hours, batch rests and daily caps combine in one tested place; a waiting campaign doesn't block others | The sender re-reads the campaign every tick |
| 11 | **Large media stored in parts inside BigQuery, with a small cache** | An object store | One storage system to secure and back up; a single request is capped near 6 MB, so files are chunked | Uploads of big videos take tens of seconds |
| 12 | **Rasid's numbers come only from tools; the model writes no figure itself** | Letting the model answer from context | An invented number becomes a wrong spend decision | Every new question type needs a tool or the guarded SQL path |
| 13 | **Scope enforced in code, with a fixed refusal** | Asking the model to respect roles | A prompt can be argued with; a filtered tool list cannot. Repeated tries alert management | New people need a scope entry before Rasid helps them |
| 14 | **SQL checked by a BigQuery dry run against an allowlist of tables** | A keyword blacklist | The dry run lists every table the query really touches, views and CTEs included | Two round trips per SQL question |
| 15 | **Model tiers per step: Haiku to sort, Sonnet to execute, Opus to plan and review** | One model for everything | Most messages are simple; the expensive model is spent where judgement matters. Every call is logged per person | Three models to keep current |
| 16 | **Forecasts from several models, each scored on the store's own past months, then weighed** | One forecasting model | No single model wins on every store; the track record decides, and the answer carries a range and a basis | A second service to run and keep warm |
| 17 | **A BigQuery claim lock instead of a single-instance rule** | Hoping only one copy runs | Deploys overlap and instances scale; the claim makes hourly jobs and replies run once | A short wait before each claimed job |

---

## Deep dives

<details>
<summary><b>Ingestion: five stores into one warehouse</b></summary>

- **Two paths.** Salla webhooks bring each change within seconds. A scheduled sync every six hours catches anything missed and backfills new stores.
- **Signed and resolved.** Each webhook is checked against its signature, matched to its store by merchant id, then the order or cart is fetched again from the API and merged by id.
- **Tokens survive restarts.** Each store's tokens are stored in BigQuery. A 401 refreshes once; a 401 for a missing app scope does not, because Salla refresh tokens are single-use.
- **Fan-out at the door.** The same event feeds the live packs counter, is forwarded to the server-side tracking container, and keeps the customer's gender from the order, so campaign messages can address women and men correctly. None of these can fail the webhook.
- **Abandoned carts, wallet events, WhatsApp billing and social metrics** land in their own tables on their own schedules.
</details>

<details>
<summary><b>Zoho Books: every order, return and riyal in the books</b></summary>

- **Orders:** sales order, advance payment, invoice, COD payment, void, credit note and refund, planned per order and executed in order, with a dry-run mode and per-store live switches.
- **Edits after the fact:** an order edited in Salla after its sales order is flagged, not silently overwritten. Finance can void an order's documents and ask for them to be created again; the new sales order takes the next suffix of the order number.
- **Products without a SKU** stop the order with a clear reason; once the SKU is added, finance resends it from the dashboard.
- **Shipping costs** come from OTO per shipment and become vendor bills per store and carrier.
- **Customer wallet (cashback):** each movement becomes a journal, so the wallet balance account is right during the month.
- **Settlements:** gateway settlement files are matched to orders and posted against each gateway's clearing account.
- **The dashboard:** one widget per store in that store's colours, what needs attention and what to do about it, search, export, retry, and an activity log of every action by name.
</details>

<details>
<summary><b>OTO: shipments the courier can actually carry</b></summary>

- **The rule:** a shipment holds at most four courier pieces. A piece is one wrapped parcel, so the dictionary says how many units of a SKU fill a piece, or how many pieces one unit takes.
- **Small products share pieces.** Combos count as a set number of pieces, and one unit or one combo is never split across shipments.
- **Bundles are opened.** A Salla bundle reaches OTO as one line; the engine replaces it with the boxes the shopper chose, before it ships.
- **Safety:** the logistics role sees orders without amounts, the automatic run sits behind its own switch, and a watch alerts when someone presses sync in OTO, an original is cancelled, or a part is missing.
</details>

<details>
<summary><b>WhatsApp campaigns: from audience to orders</b></summary>

- **Audiences from the warehouse:** buyers by store, spend, order count, last order date, city and product; abandoned carts by age; or both, merged with one row per phone.
- **Approval:** creators draft, approvers approve; after approval only an approver can resume or cancel, while creators can pause.
- **Links that measure:** every message carries a short link that redirects to the store page with `utm_campaign=YYYYMMDD-name`, so GA4 ties the visit and the order back to the campaign.
- **Pacing:** send hours set by an admin, batches with rests, and a daily cap per campaign. Paused or waiting campaigns show when they will resume.
- **Names:** a model turns Latin and mixed names into how the customer would write them in Arabic. Names it can't read wait on a review page, and a fix applies to every campaign not yet sent.
- **Templates:** text, image, video and carousel templates are created in the dashboard and sent to Meta for review.
</details>

<details>
<summary><b>Rasid: an AI colleague that only speaks from the data</b></summary>

- **Where it lives:** its own ClickUp account. People message it directly or mention it in channel threads, and it answers in the asker's own dialect.
- **What it can do (33 tools):**
  - sales, ad spend, ad performance and fatigue
  - forecasts and the spend needed for a goal
  - budget pacing, marketing plans with an approval chain, and annual goals it pushes back on with history
  - campaign briefs that open ClickUp tasks per team, scheduled back from the launch date
  - recommendations with a 24 h reminder, escalation at 48 h, and the outcome measured 14 days later
- **What it does on its own (22 hourly steps):**
  - spend alerts and data checks after each rebuild
  - morning summaries per brand and weekly brand and media reports
  - a weekly review of overdue and ownerless tasks per manager
  - competitor and review syncs
- **Guard rails:**
  - each person's scope (stores, tools, finance) is set in code
  - finance only in private messages, and only for named roles
  - a per-person on/off switch
  - every model call is logged per person with its model and tokens, the record the monthly cost cap is measured on
- **Memory:** a running summary per person and their recent exchanges, so a topic picked up days later continues where it stopped. Finance never enters the summary.
</details>

<details>
<summary><b>Storefront services</b></summary>

- **Live packs counter:** the storefront shows packs sold during a campaign. A full recompute runs on a slow cadence, webhook deltas keep it live in between, and pages subscribe through server-sent events.
- **Live visitors:** pages send a heartbeat; the count is distinct visitors in the window, kept in memory on purpose because it only has to be right for the last few minutes.
- **Post-purchase survey:** the thank-you page posts a rating per order, merged on store and order, and read next to the order it belongs to.
</details>

---

## What I owned

- **Architecture:** the modular monolith, the warehouse-first data model, the region split and the runtime.
- **Integrations:** Salla (OAuth, webhooks, sync), Zoho Books (orders, shipping, marketing, wallet, settlements), OTO, Meta and Thikaa for WhatsApp, ClickUp, Snap, TikTok, GA4, Clarity and Stape.
- **Rasid:** the agent, its tools, scopes, memory, routines, model routing and the Python forecast service.
- **Interfaces:** the finance, logistics and campaign dashboards, Arabic-first, on one shared shell with named logins and an activity log.
- **Quality and operations:** 506 tests, Render services and cron jobs, and live checks against real store data before each go-live.

---

<p align="center"><b>Want the deeper version: the Zoho planner, the split dictionary, or how Rasid decides what each person may see?</b><br>
<a href="mailto:HazemSalama108@gmail.com">HazemSalama108@gmail.com</a> · <a href="https://linkedin.com/in/hazem-salama-290310310">LinkedIn</a> · <a href="https://hazemsalama.dev">hazemsalama.dev</a></p>
