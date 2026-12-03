# System Architecture — AqarMatch AI

1. **Static Presentation Layer (`index.html`):** Zero-backend HTML/CSS/JS frontend hosted on GitHub Pages.
2. **Ingestion Layer (`WF01`):** Scheduled ingestion from authorized sheets/APIs with EGP normalization and deduplication.
3. **Storage & Vector Layer (BYOC):** User-managed relational and vector store (PostgreSQL, Supabase, Qdrant, Pinecone).
4. **Lead Matching & AI Advisor (`WF02` & `WF03`):** Webhook endpoints connecting buyer criteria and natural-language queries to Google Gemini models.
