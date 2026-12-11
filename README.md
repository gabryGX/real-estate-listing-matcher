# 🏛️ Darak AI (دارك) — Real-Estate Listing Matcher & RAG Consultant

> **مستشارك العقاري الذكي في مصر** | Built with **n8n**, **Google Gemini**, **Hybrid RAG**, **Google Sheets**, **Gmail** and **Telegram**.

**Darak (دارك)** is an end-to-end AI real-estate assistant. It understands property requests in **Egyptian Arabic** and **English** (and answers in the same language), retrieves verified listings with **Hybrid RAG** (semantic vector search + deterministic code filters), labels fair-price **estimates** separately from listed prices, and links every recommendation back to its original ad.

Buyers can reach it in four ways: **web chat**, **Telegram bot**, a **"register your request" tab** (daily alerts or an instant email), and the built-in **n8n forms**.

✨ **Live demo:** the site works on **GitHub Pages** in *Demo Simulator* mode with no backend. Connect your n8n for *Live* mode.

---

## 🏗️ Architecture

The backend (`Real-Estate_Listing_Matcher_v4_1_PUBLIC.json`) is one n8n workflow with several pipelines, plus a separate error workflow.

```mermaid
flowchart TB
    subgraph P1["1. Ingestion and self-healing extraction (daily 8 AM)"]
        A["Schedule / Manual"] --> B["HTTP Request: raw listings"]
        B --> C["Only new listings"]
        C --> D["Mask emails and phones, detect injection"]
        D --> E["Gemini Flash-Lite: structured extraction"]
        E --> F{"Schema valid?"}
        F -- "yes" --> G[("Sheet: listings")]
        F -- "no" --> H["Corrective retry: Gemini Flash"]
        H --> I{"Second check"}
        I -- "fixed" --> G
        I -- "still bad" --> J["status: needs_review"]
    end

    subgraph P2["2. Hybrid RAG index and daily matching"]
        G --> K["Median price per m2 and price flag"]
        K --> L["Gemini embeddings"]
        L --> M[("In-memory vector store")]
        R6["Rebuild on start and every 6h"] --> M
        N[("Sheet: buyers")] --> O["Vector search + hard code filters"]
        M --> O
        O --> P["Gemini: why it fits"]
        P --> Q["Branded Gmail digest"]
        Q --> Q2[("alerts_log, run_log, CSV report")]
    end

    subgraph P3["3. Property Agent (web chat + Telegram) and evaluation"]
        WC["Web chat on GitHub Pages"] --> S["Property Agent"]
        TB["Telegram bot"] --> S
        S <--> T["Chat memory per session"]
        S <--> U["Tools: search_specialist RAG, Get Listings"]
        S <--> V["Tools: save_buyer, escalate_to_human"]
        X["7 eval cases"] --> S
        S --> Y["LLM judge"]
        Y --> Z[("Sheet: eval_results")]
    end

    subgraph P4["4. Registration and instant delivery"]
        RT["Register tab / Web Registration webhook"] --> RA{"Daily alert?"}
        RA -- "yes" --> RB["Validate buyer, save, confirm email"]
        RA -- "no" --> RC["Pick quick matches"]
        QF["n8n Quick Email Form"] --> RC
        RC --> RD{"Channel"}
        RD -- "email" --> RE["Gmail"]
        RD -- "telegram" --> RF["Telegram message"]
    end

    subgraph P5["5. Monitoring"]
        ER["Error workflow: sheet log + email alert"]
    end
```

---

## ✨ Key Engineering Highlights

| Module | What it does | Implementation |
| :--- | :--- | :--- |
| **Dual-mode frontend** | Try the *Demo Simulator* instantly, or switch to *Live n8n* chat. A **"سجّل طلبك"** tab shows a live preview of the email you will receive. | Single-file `index.html`, `@n8n/chat`, clickable links, RTL-aware send button |
| **Reply in the user's language** | Arabic in → Egyptian Arabic out. English in → English out. Every listing link is a clickable markdown link. | `LANGUAGE` + `LINKS` + `FINAL CHECK` blocks in the `Property Agent` prompt, bilingual output templates |
| **Telegram** | Chat with the same agent from Telegram, or receive the quick match list there. | `Telegram Bot Trigger` → agent → `Telegram Bot Reply` (links converted to HTML) |
| **Self-healing extraction** | Masks Egyptian phones and emails, extracts fields with `gemini-3.5-flash-lite`, validates, retries with `gemini-3.6-flash`. | Sub-workflow loop with prompt-injection detection |
| **Hybrid RAG** | Semantic search finds candidates; code enforces area, budget, rooms and payment. The AI only explains. | Vector store + `Apply Hard Filters` / `Filter Chat Listings` |
| **Self-rebuilding index** | The in-memory index is rebuilt on n8n start and every 6 hours. | `On Start or Activate` + `Refresh Index Every 6h` |
| **Fair-price estimator** | Compares price per m² with the area median and labels it as an estimate. | Code node with minimum-comparables rule |
| **Ethical guardrails** | (1) allowed sources + original link, (2) no filtering by religion, nationality or family status, (3) price estimate shown separately. | Regex + system prompt + eval cases `G1`, `G2` |
| **Agent evaluation** | 7 benchmark cases scored by an LLM judge, saved with a before/after label. | `Eval Cases` → `Judge Answer` → `eval_results` |
| **Error monitoring** | Any node crash is logged to Sheets and emailed. The two run in parallel, so the alert still goes out if Sheets fails. | `RE_Error_Alert_PUBLIC.json` |

---

## 📂 Repository Structure

```text
├── index.html                                     # Website: demo + live chat + register tab + Telegram
├── Real-Estate_Listing_Matcher_v4_1_PUBLIC.json   # Main n8n workflow (credentials removed)
├── RE_Error_Alert_PUBLIC.json                     # Global error workflow
└── README.md
```

> Test data (200 listings and 10 buyers) is generated by the `Seed Test Data` node, so no extra dataset file is needed.

---

## 🚀 Setup

### 1. Google Sheet
Create a Sheet with the tabs: `raw_listings`, `listings`, `buyers`, `alerts_log`, `run_log`, `eval_results` (and `error_log` for the error workflow). In the workflow, search for `YOUR_GOOGLE_SHEET_ID` and replace it with your Sheet ID.

### 2. Import and connect credentials
1. Import `Real-Estate_Listing_Matcher_v4_1_PUBLIC.json` into n8n.
2. Select your **Google Gemini**, **Google Sheets**, **Gmail** and **Telegram** credentials, plus a Basic Auth credential for the *Evaluation Form*.
3. Replace `yourname@example.com` in the Gmail nodes with your address.
4. Run `Seed Test Data` once (manual), then **Activate** the workflow.
5. Import `RE_Error_Alert_PUBLIC.json`, then set it as the **Error Workflow** in the main workflow's Settings.

### 3. Web chat and registration (GitHub Pages)
1. Push `index.html` to `main`, then **Settings → Pages → Deploy from `main` / root**.
2. In the **Web Chat** node enable *Make Chat Publicly Available* and set **Allowed Origins (CORS)** to `https://<your-username>.github.io`.
3. On the site click **⚙️ ربط n8n** (register tab) and paste your n8n base URL. The chat URL is `https://YOUR-N8N-DOMAIN/webhook/<id>/chat`, and registration posts to `/webhook/darak-register`.

### 4. Telegram
1. Create a bot with **@BotFather** and add its token as the Telegram credential in n8n.
2. The site has a floating **Telegram bubble**. A visitor picks an area and sees a demo bot message, or types their own Telegram ID to receive a real one (they must press Start on your bot first). To show an *Open the bot* link, type the bot username in **⚙️ ربط n8n**, or set `DEFAULT_TG_BOT` in `index.html`.

---

## 🛡️ Ethics & Data Privacy
- **No hallucinations:** every recommendation keeps its `source_url` and listed EGP price.
- **Transparent estimates:** price fairness is labelled as an estimate, separate from the listed price.
- **Anti-discrimination:** requests that filter by religion, nationality or family status are refused.
- **PII masking:** phones and emails in raw ads are redacted before any LLM sees them.
- **Sources:** use only listing sources whose terms allow automated collection. Replace the sample HTTP source with a permitted API or dataset, and document the terms check.
