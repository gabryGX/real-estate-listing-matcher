# Setup Guide — AqarMatch AI

## 1. GitHub Pages Deployment
1. Upload the repository contents (`index.html`, `README.md`, `demo/`, `workflows/`, `docs/`) to your GitHub repository.
2. Navigate to **Settings → Pages** in your repository.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. Your live showcase will load `demo/sample-properties.json` automatically over HTTPS.

## 2. n8n Workflow Import
1. Open n8n and create a new workflow.
2. Select **Import from File** and choose `workflows/WF01_Daily_Pipeline.json`, `WF02_Buyer_Form.json`, and `WF03_Chat_Agent.json`.
3. Add your **Google Gemini API** key in n8n Credentials.
4. Replace the placeholder Code nodes (`DB & Gemini Embeddings Hook`, `DB Matching Hook`, `Gemini Advisor Agent Hook`) with your PostgreSQL, Supabase, Qdrant, or Pinecone nodes.
