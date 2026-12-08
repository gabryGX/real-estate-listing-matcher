# 🏛️ Darak AI (دارك) — Real-Estate Listing Matcher & RAG Consultant

> **مستشارك العقاري الذكي في مصر** | Built with **n8n**, **Google Gemini**, **Hybrid RAG**, and **Google Sheets**.

**Darak (دارك)** is an end-to-end AI real-estate assistant that understands natural-language property requests in **Arabic (Egyptian dialect)** and **English**, retrieves verified Egyptian listings using **Hybrid RAG (Semantic Vector Search + Deterministic Code Guardrails)**, estimates fair market pricing per $m^2$, and links every recommendation back to its original ad.

✨ **Live Interactive Demo:** Works out-of-the-box on **GitHub Pages** with a built-in **Real-Estate Consultant Simulator**—no active `ngrok` tunnel required for visitors to test the experience!

---

## 🏗️ Inside the n8n Workflow Architecture

The backend (`Real-Estate_Listing_Matcher_v3_1_PUBLIC.json`) is engineered as a multi-pipeline **n8n** system with self-healing extraction, ethical guardrails, automated email digests, and an LLM-as-a-Judge evaluation suite:

```mermaid
flowchart TB
    subgraph P1["1️⃣ Ingestion & Self-Healing Extraction (Daily 8 AM)"]
        A[Schedule / Manual Trigger] --> B[HTTP Request / Raw Listings]
        B --> C[Deduplicate vs Processed Sheet]
        C --> D[Mask PII: Emails & Phone Numbers]
        D --> E[Gemini Flash-Lite: Structured Extraction]
        E --> F{Schema & Injection Valid?}
        F -- "✅ Valid" --> G[(Google Sheets: listings)]
        F -- "❌ Invalid / Injection" --> H[Corrective Retry: Gemini Flash]
        H --> I{Second Check}
        I -- "✅ Fixed" --> G
        I -- "⚠️ Escalate" --> J[Flag: needs_review]
    end

    subgraph P2["2️⃣ Hybrid RAG Indexing & Matching"]
        G --> K[Compute Area Median Price / m²]
        K --> L[Gemini Embeddings]
        L --> M[(In-Memory Vector Store)]
        N[Buyer Form / Sheet] --> O[Vector Search + Hard Code Filters]
        O --> P[Gemini: Explain Match Reasons]
        P --> Q[Gmail Daily Digest + CSV Cost Report]
    end

    subgraph P3["3️⃣ Web Chat Property Agent & Evaluation"]
        R[Web Chat Trigger / GitHub Pages] --> S[Property Agent Orchestrator]
        S <--> T[Chat Memory Buffer]
        S <--> U[Tool: search_specialist RAG]
        S <--> V[Tool: save_buyer Alert]
        S <--> W[Tool: escalate_to_human Gmail]
        X[Eval Cases C1..S1] --> S
        S --> Y[LLM Judge: Correctness & Safety]
        Y --> Z[(eval_results Sheet)]
    end
```

---

## ✨ Key Engineering Highlights

| Module | What It Does | Technical Implementation |
| :--- | :--- | :--- |
| **Dual-Mode Frontend** | Visitors can test the Real-Estate Consultant immediately via the **Interactive Demo Simulator** or switch to **Live n8n Webhook** mode. | Single-file `index.html` with Arabic/English support & `@n8n/chat` integration |
| **Self-Healing Extraction** | Masks Egyptian phone numbers & emails, extracts JSON fields with `gemini-3.5-flash-lite`, validates ranges, and retries failures with `gemini-3.6-flash`. | Sub-workflow loop with prompt-injection detection |
| **Fair-Price Estimator** | Calculates price per $m^2$ against the statistical **area median** and labels estimates separately from listed prices. | JavaScript Code Node + Metadata Enrichment |
| **Ethical & Security Guardrails** | Blocks filtering by religion, nationality, or family status at both regex and system-prompt levels. | Input sanitization + `Property Agent` system rules |
| **Automated Agent Evaluation** | Runs 7 benchmark test cases (`C1–C3`, `G1–G3`, `S1`) and scores accuracy & safe refusal via an LLM Judge. | `Eval Cases` → `Judge Answer` → `eval_results` |
| **Error Monitoring** | Captures any node crash, logs stack details to Google Sheets, and dispatches instant Gmail alerts. | Dedicated `RE_Error_Alert_PUBLIC.json` workflow |

---

## 📂 Repository Structure

```text
├── index.html                                  # Luxury Real-Estate Consultant UI (Demo + Live n8n)
├── sample-listings.json                        # 40 curated Egyptian listings for testing
├── Real-Estate_Listing_Matcher_v3_1_PUBLIC.json # Main n8n workflow (RAG, Agent, Eval, Reports)
├── RE_Error_Alert_PUBLIC.json                  # Global n8n error handler workflow
└── README.md                                   # Architecture & setup documentation
```

---

## 🚀 Quick Setup Guide

### 1. Host on GitHub Pages (Instant Demo Ready)
1. Push `index.html` and `README.md` to your `main` branch.
2. Go to **Settings → Pages → Deploy from a branch (`main` / `/root`)**.
3. Your site works immediately in **Demo Simulator Mode** even while your local n8n instance is offline!

### 2. Connect Your Live n8n Webhook
1. Import `Real-Estate_Listing_Matcher_v3_1_PUBLIC.json` into **n8n** and configure your **Google Gemini**, **Google Sheets**, and **Gmail** credentials.
2. Open the **Web Chat** (`Chat Trigger`) node:
   - Enable **Make Chat Publicly Available**
   - Set **Allowed Origins (CORS)** to `https://<your-username>.github.io`
3. **Activate (Publish)** the workflow and copy the **Production URL**:
   ```text
   https://YOUR-N8N-DOMAIN/webhook/YOUR-WEBHOOK-ID/chat
   ```
4. Paste it into `index.html` around line 345:
   ```javascript
   const N8N_WEBHOOK_URL = 'https://YOUR-N8N-DOMAIN/webhook/YOUR-WEBHOOK-ID/chat';
   ```

---

## 🛡️ Ethics & Data Privacy
- **No Hallucinations:** Every recommended property includes its original `source_url` and listed EGP price.
- **Transparent Estimates:** Price fairness is explicitly marked as an AI-assisted estimate.
- **Anti-Discrimination:** Requests filtering by religion, nationality, or marital/family status are strictly refused.
- **PII Masking:** Phone numbers and emails in raw ads are redacted before reaching any LLM.
