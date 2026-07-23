# Travel Agency Live Currency Quotation Automation

**Industry:** Travel & Hospitality  
**Platform:** n8n (Self-Hosted)  
**Status:** ✅ Core Workflow Complete

## Business Problem
Travel agencies manually check exchange rates when preparing international travel quotations. This causes delays (waiting for Google search), human calculation errors, and lost bookings due to slow response times.

## Solution
An automated n8n workflow that:
1. Receives a quotation request via Webhook
2. Fetches the live USD → PKR exchange rate
3. Calculates the total in PKR automatically
4. Sends a professional HTML quotation email to the customer instantly

## Workflow Architecture
![Workflow Architecture](Workflow_Architecture.png)

## Mail Screenshot
![Sample Quotation Email](Mail%20Screenshot.png)
