# Lead Enrichment & CRM Automation

**Automated lead capture, enrichment, scoring, and routing system built with n8n**

Turn form submissions into qualified, enriched leads in your CRM automatically—no manual data entry required.

![Status](https://img.shields.io/badge/status-production%20ready-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## 🎯 Business Problem This Solves

**Manual lead processing costs sales teams 10+ hours per week:**
- Manually entering form data into spreadsheets
- Looking up company information on LinkedIn/Google
- Researching company size, industry, location
- Scoring leads to prioritize outreach
- Copying data into CRM
- Alerting the right sales rep

**This automation does all of that in 3 seconds.**

---

## ⚡ What It Does

1. **Captures** new lead from form submission (webhook)
2. **Enriches** with company data (industry, size, location via Hunter.io)
3. **Scores** the lead based on quality signals (Hot/Warm/Cold)
4. **Saves** to Google Sheets (or any CRM)
5. **Alerts** your team via Slack
6. **Sends** personalized follow-up email (for hot/warm leads only)

---

## 📊 ROI Metrics

### Time Saved
- **Manual process:** 5-10 minutes per lead
- **Automated process:** 3 seconds per lead
- **At 50 leads/week:** Saves 4-8 hours weekly
- **Annual savings:** 200-400 hours

### Data Quality
- **Before:** Incomplete, inconsistent data
- **After:** Enriched with company info, standardized format

### Response Time
- **Before:** 24-48 hours to follow up
- **After:** Instant notification + auto-response

---

## 🏗️ System Architecture

```
New Lead Form Submission (Webhook)
    ↓
Extract & Clean Data (Code Node)
    ↓
Enrich Company Info (Hunter.io API)
    ↓
Score Lead (Code Node)
    ├→ Save to Google Sheets
    ├→ Send Slack Alert
    └→ IF Hot/Warm Lead
           └→ Send Follow-up Email
```

---

## 🔧 Quick Setup (15 Minutes)

### Prerequisites

- n8n instance (self-hosted or cloud)
- Google account (for Sheets)
- Hunter.io API key (free tier: 25 requests/month)
- Slack webhook (optional, for notifications)
- Email provider (Gmail, SendGrid, etc.)

### Step 1: Get API Keys

1. **Hunter.io:** https://hunter.io/api-keys (free tier)
2. **Google Sheets:** Create sheet named "Leads" with headers
3. **Slack:** https://api.slack.com/messaging/webhooks (optional)

### Step 2: Import to n8n

1. Download `lead-enrichment-workflow.json`
2. In n8n: Menu → Import from File
3. Upload the JSON file

### Step 3: Configure

Replace these placeholders in the workflow:
- `YOUR_HUNTER_API_KEY` → Your Hunter.io key
- `YOUR_GOOGLE_SHEET_ID` → Your Sheet ID  
- `YOUR_SLACK_WEBHOOK_URL` → Your Slack webhook (optional)
- Email credentials (in Send Follow-up Email node)

### Step 4: Test

```bash
curl -X POST https://your-n8n-instance.com/webhook/new-lead \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@acmecorp.com",
    "name": "John Doe",
    "company": "Acme Corp",
    "phone": "+1-555-0100",
    "message": "Interested in your product"
  }'
```

---

## 📈 Lead Scoring Logic

| Signal | Points |
|--------|--------|
| Company size > 50 employees | +30 |
| Industry identified | +20 |
| Phone number provided | +20 |
| Detailed message (>50 chars) | +30 |

**Lead Quality:**
- **Hot:** 70-100 points → Immediate follow-up
- **Warm:** 40-69 points → Follow-up
- **Cold:** 0-39 points → Nurture sequence

---

## 🎨 Customization Options

### Connect to Your CRM

Replace Google Sheets with:
- HubSpot
- Salesforce
- Pipedrive
- Close
- Any CRM with API

### Add More Enrichment

Replace or add to Hunter.io:
- Clearbit (company data)
- Apollo.io (contact data)
- ZoomInfo (B2B data)

### Custom Scoring Rules

Edit the "Combine & Score Lead" node to adjust scoring based on:
- Industry (prioritize SaaS, Finance, Healthcare)
- Company size (focus on 50-500 employees)
- Location (target specific regions)
- Keywords in message

---

## 💰 Cost Breakdown

| Service | Free Tier | Paid |
|---------|-----------|------|
| **n8n** | Self-hosted (free) | Cloud: $20/month |
| **Hunter.io** | 25 requests/month | $49/month (500 requests) |
| **Google Sheets** | Free | Free |
| **Slack** | Free | Free |
| **Email** | Gmail: Free | SendGrid: $15/month |
| **Total** | **$0-20/month** | **$84/month** |

**ROI:** At 50 leads/month saving 4 hours/week, payback is immediate.

---

## 📚 Use Cases

### B2B SaaS Companies
Capture demo requests, enrich with company data, route to enterprise vs SMB sales reps

### Agencies
Qualify inbound leads, score based on budget signals, prioritize high-value prospects

### Professional Services
Capture consultation requests, enrich with industry data, route to specialized consultants

### eCommerce (B2B)
Process wholesale inquiries, validate business legitimacy, route based on order size

---

## 🛠️ Troubleshooting

### Lead Not Appearing in Sheets
- Check Google Sheets node is connected
- Verify Sheet ID is correct
- Check column names match

### Enrichment Failing
- Verify Hunter.io API key is valid
- Check domain extraction (must be valid email)
- Review Hunter free tier limits (25/month)

### Slack Notifications Not Sending
- Verify webhook URL is correct
- Test webhook manually with curl
- Check Slack app permissions

---

## 🤝 Support

**Questions or issues?**
- Open an issue on GitHub
- Contact: yassine@yassine-automations.com
- Portfolio: yassine-automations.com

---

## 📄 License

MIT License - Feel free to use, modify, and distribute.

---

## 🙏 Credits

Built by **Yassine Haigane**  
AI Forward Deployed Engineer  
Toronto, Canada

**Tech Stack:**
- n8n (workflow automation)
- Hunter.io (company enrichment)
- Google Sheets (data storage)
- Slack (notifications)

---

## 🎯 Want This Custom-Built for Your Business?

I build custom automation systems for B2B companies.

**Services:**
- Lead enrichment & routing
- CRM automation
- Email marketing automation
- Invoice processing
- Custom integrations

**Contact:** yassine@yassine-automations.com  
**Portfolio:** yassine-automations.com  
**GitHub:** github.com/haigane-ai
