# AqarMatch AI — AI-Powered Real Estate Matching Platform for Egypt

> **Demo Notice:** All property listings, buyer profiles, and email previews included in the offline showcase are fictional sample data created for demonstration purposes.

**AqarMatch AI** is a modular real estate discovery and buyer-matching blueprint designed for the Egyptian property market (**New Cairo**, **Sheikh Zayed**, **6th of October**, and **New Capital**). It pairs a zero-backend static frontend (ready for **GitHub Pages**) with **n8n** automation workflows and **Google Gemini** models while keeping databases and API keys 100% user-owned (BYOC).

---

## Key Highlights

* **Zero-Backend Static Showcase (`index.html`):** Works offline (`file://`) and on GitHub Pages with instant keyword search, property filtering, match scoring, buyer registration simulation, and email match previews.
* **Modular n8n Automation (`/workflows`):**
  * `WF01_Daily_Pipeline.json` — Scheduled/manual listing ingestion, EGP normalization, deduplication, and Gemini embeddings preparation.
  * `WF02_Buyer_Form.json` — Webhook intake (`POST /webhook/aqarmatch/buyer-registration`), payload validation, and matching hook.
  * `WF03_Chat_Agent.json` — Conversational AI advisor (`POST /webhook/aqarmatch/chat`) powered by Gemini and a Property Search Tool.
* **Bring Your Own Stack (BYOC):** Plug in your own PostgreSQL, Supabase, Qdrant, or Pinecone instance without hardcoded secrets.

---

## Quick Start

### 1. Host the Frontend on GitHub Pages
1. Push all files in this repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.

### 2. Import Workflows into n8n
1. Open your **n8n** instance (Cloud or self-hosted).
2. Click **Import from File** and load the JSON blueprints from `/workflows`.
3. Configure your **Google Gemini API** credential and connect your database placeholder nodes.

---

## Repository Structure

```text
AqarMatch-AI/
├── index.html                  # GitHub Pages interactive frontend & download center
├── README.md                   # Project overview & setup guide
├── .gitignore                  # Standard ignore rules
├── demo/
│   └── sample-properties.json  # 8 fictional sample EGP listings
├── workflows/
│   ├── WF01_Daily_Pipeline.json
│   ├── WF02_Buyer_Form.json
│   └── WF03_Chat_Agent.json
└── docs/
    ├── SETUP_GUIDE.md
    ├── WORKFLOW_GUIDE.md
    └── ARCHITECTURE.md
```

---

## Author & Maintainer
* **Eng. Mostafa Elgabry** — Civil Engineer (QA/QC & Cost Control, PMP, RMP) & AI Automation Engineer.
