# Demo Script: Travel Agency Currency Quotation Automation

**Project:** Travel Agency Live Currency Quotation Automation  
**Platform:** n8n (Self-Hosted)  
**Objective:** Demonstrate how a travel agent converts a client inquiry into an accurate cost estimate in under 3 seconds.

---

## Prerequisites
- n8n workflow `M03-Project3 Travel Currency Quotation`.
- Postman, cURL, or any API testing tool installed.
- Your test email inbox accessible.

---

## Step 1: Trigger the Workflow

Open your terminal (Command Prompt / PowerShell / Bash) and run this command:

```bash
curl --location --request POST 'http://localhost:5678/webhook/your-webhook-id' \
--header 'Content-Type: application/json' \
--data-raw '{
    "destination": "Dubai",
    "budget_usd": 500,
    "travel_date": "2026-08-15",
    "customer_name": "Ali Test",
    "customer_email": "test@example.com"
}'