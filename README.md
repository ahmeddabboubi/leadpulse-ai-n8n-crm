# LeadPulse AI — Free n8n B2B Lead Qualification & Google Sheets CRM Workflow

> **Turn inbound website leads into AI-scored, structured CRM records in under 10 seconds — using `n8n`, `gpt-4o-mini` (~\$0.002/lead), and Google Sheets.**  
> Built by [**ShipFlow**](https://shipflow.gumroad.com)

[![Free Lite](https://img.shields.io/badge/LeadPulse%20Lite-Free%20Open%20Source-322D29?style=for-the-badge)](https://shipflow.gumroad.com/l/leadpulse-lite)
[![Pro Suite](https://img.shields.io/badge/LeadPulse%20Pro-25%25%20Off%20(LAUNCH25)-72383D?style=for-the-badge)](https://shipflow.gumroad.com/l/leadpulse-pro/LAUNCH25)
[![License: MIT](https://img.shields.io/badge/License-MIT-AC9C8D?style=for-the-badge)](./LICENSE)

---

![LeadPulse AI Pro by ShipFlow](./assets/leadpulse_pro_banner.jpg)

## Live Previews (Production Pro + LUXE Command Center)

### 1. Production n8n Pipeline & Dead-Letter Error Handler
![LeadPulse AI Pro n8n Pipeline](./assets/n8n_pipeline_preview.jpg)

### 2. Full-Bleed LUXE Google Sheets Executive Dashboard
![LeadPulse AI LUXE Google Sheets Dashboard](./assets/luxe_dashboard_preview.jpg)

---

## Lite (Free) vs. Pro vs. Agency

| Feature | **LeadPulse Lite (This Repo)** | **LeadPulse Pro (\$69 → \$51.75 w/ `LAUNCH25`)** | **Agency License (\$149 → \$111.75 w/ `LAUNCH25`)** |
| :--- | :---: | :---: | :---: |
| Webhook → `gpt-4o-mini` ICP Lead Scorer (`0–100`) | ✅ | ✅ | ✅ |
| Google Sheets `Leads_CRM` Logger + Demo CSV | ✅ | ✅ | ✅ |
| **Zero-Proxy Company Website Scraper** *(no Clearbit/Apollo)* | ❌ | ✅ | ✅ |
| **Spam & Disposable Email Firewall (`Spam_Log`)** | ❌ | ✅ | ✅ |
| **3x Auto-Retry + Guarded JSON Parser** | ❌ | ✅ | ✅ |
| **Auto-Draft Personalized Gmail Replies** *(Hot Leads 75+)* | ❌ | ✅ | ✅ |
| **Instant Slack / Discord Hot Lead Alerts** | ❌ | ✅ | ✅ |
| **Dedicated Dead-Letter Error Handler Workflow** | ❌ | ✅ | ✅ |
| **1-Click 5-Tab LUXE Google Sheets Dashboard + 3 Charts** | ❌ | ✅ | ✅ |
| **Unlimited Commercial Client Installs** | ❌ | ❌ | ✅ |
| **Download / Upgrade Link** | [Free on Gumroad](https://shipflow.gumroad.com/l/leadpulse-lite) | [**Get Pro (25% Off)**](https://shipflow.gumroad.com/l/leadpulse-pro/LAUNCH25) | [**Get Agency (25% Off)**](https://shipflow.gumroad.com/l/leadpulse-agency/LAUNCH25) |

---

## 5-Minute Quick Start (Free Lite Edition)

1. **Create your Google Sheet:**
   - Open [sheets.new](https://sheets.new), rename the first tab to `Leads_CRM`, and optionally import [`Leads_CRM_Demo_Data.csv`](./Leads_CRM_Demo_Data.csv) (**File → Import → Upload**) for the exact headers and 8 sample rows.
   - Copy your **Google Sheet ID** from the URL (between `/d/` and `/edit`).

2. **Import into n8n:**
   - In n8n, click **+ Create Workflow → `⋯` → Import from File** and select [`00_LeadPulse_Lite_FREE_Funnel.json`](./00_LeadPulse_Lite_FREE_Funnel.json).
   - Open **AI Basic Lead Score** → Credential → Create **Header Auth**:
     - **Name:** `Authorization`
     - **Value:** `Bearer sk-YOUR_OPENAI_API_KEY`
   - Open **Log to Google Sheets CRM** → connect your Google Sheets OAuth2 account and paste your **Google Sheet ID**.
   - Save and toggle the workflow **Active**.

3. **Test with `curl`:**
   ```bash
   curl -X POST "https://YOUR-N8N-DOMAIN/webhook/leadpulse-lite" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Alex Rivera",
       "email": "alex@stripe.com",
       "company": "Stripe",
       "message": "Looking to automate inbound B2B lead qualification."
     }'
   ```

---

## Want the Full Production System?

Stop losing hot B2B leads or paying \$120+/mo for HubSpot + enrichment subscriptions:
* **Get LeadPulse AI Pro (25% Off with `LAUNCH25` → \$51.75):** https://shipflow.gumroad.com/l/leadpulse-pro/LAUNCH25
* **Get Agency License (Unlimited Client Installs, 25% Off → \$111.75):** https://shipflow.gumroad.com/l/leadpulse-agency/LAUNCH25

---


