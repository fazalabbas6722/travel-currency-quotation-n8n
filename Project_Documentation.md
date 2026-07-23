# Project: Travel Agency Live Currency Quotation Automation

**Industry:** Travel & Hospitality

---

## Business Problem
Travel agencies manually check exchange rates when preparing international travel quotations. This causes delays (waiting for Google searches), human calculation errors, and lost bookings due to slow response times.

---

## Solution
A fully automated n8n workflow that:
1. Receives a quotation request via Webhook (POST)
2. Fetches live USD → PKR exchange rate from a free API
3. Calculates the estimated PKR amount automatically
4. Sends a professional HTML-formatted quotation email to the customer instantly

---

## Input Fields
| Field | Type | Example |
| :--- | :--- | :--- |
| `destination` | String | Dubai |
| `budget_usd` | Number | 500 |
| `travel_date` | String | 2026-08-15 |
| `customer_name` | String | Ali Test |
| `customer_email` | String | test@example.com |

---

## Automation Rules
| Step | Node | Logic |
| :--- | :--- | :--- |
| 1 | Webhook | Receives POST request containing all 5 input fields |
| 2 | HTTP Request | GET call to `https://api.exchangerate-api.com/v4/latest/USD` |
| 3 | Edit Fields (Extract) | Expression: `{{ $json.rates.PKR }}` → stores as `pkr_rate` |
| 4 | Edit Fields (Calculate) | Expression: `{{ $json.budget_usd * $json.pkr_rate }}` → stores as `total_pkr` |
| 5 | SMTP Email | Sends HTML-formatted email to `customer_email` with all values |

---

## Output
- Professional HTML email to the customer containing:
  - Customer name (bold)
  - Destination (bold)
  - Budget in USD (bold)
  - Live exchange rate (bold)
  - Estimated total in PKR (bold)
  - Professional closing with signature
## Skills Learned

| Skill | Description |
| :--- | :--- |
| n8n Webhook Trigger | Setup and activation of POST webhook to receive external payloads |
| HTTP Request Node | Integration with REST API (GET method) to fetch live exchange rates |
| JSON Parsing | Extracting specific fields (`rates.PKR`) from API response |
| n8n Expressions | Using `{{ $json.path }}` syntax for dynamic field mapping |
| Mathematical Calculation | Multiplying dynamic fields (`budget_usd * pkr_rate`) |
| SMTP Email Node | Configuring email node with HTML body and dynamic variables |
| Data Flow Debugging | Inspecting execution output at each node to verify data transformation |
| HTML Email Formatting | Creating professional, styled email body with bold text and spacing |