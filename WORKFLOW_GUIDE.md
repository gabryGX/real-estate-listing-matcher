# Workflow Reference Guide

## WF01_Daily_Pipeline.json
* **Triggers:** Daily 24h Schedule Trigger + Manual Trigger.
* **Processing:** Normalizes EGP prices, deduplicates records by title/area/price, and generates `embedding_text`.

## WF02_Buyer_Form.json
* **Endpoint:** `POST /webhook/aqarmatch/buyer-registration`
* **Sample Payload:**
```json
{
  "buyer_name": "Tariq Mansour",
  "email": "tariq@example.com",
  "preferred_area": "New Cairo",
  "property_type": "Apartment",
  "max_budget_egp": 5000000,
  "min_bedrooms": 3,
  "payment_plan": "installments"
}
```

## WF03_Chat_Agent.json
* **Endpoint:** `POST /webhook/aqarmatch/chat`
* **Sample Payload:**
```json
{
  "session_id": "sess-001",
  "message": "Show me 3-bedroom apartments in New Cairo under 5M EGP with installments."
}
```
