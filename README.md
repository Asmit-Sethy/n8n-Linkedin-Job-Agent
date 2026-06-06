# n8n LinkedIn Job Agent

Automated LinkedIn job discovery workflow built with n8n.

## Features

- Scrapes LinkedIn jobs using Apify
- Removes duplicates using Google Sheets
- Filters technical roles
- Uses Groq Llama 3.3 70B for job suitability analysis
- Generates:
  - AI Fit Score
  - Missing Skills
  - Fit Summary
  - Cover Letter Draft
- Sends Telegram notifications
- Stores results in Google Sheets

## Workflow

Apify
→ Compare Datasets
→ Filter
→ AI Screening
→ Fit Analysis
→ Google Sheets
→ Telegram

## Technologies

- n8n
- Apify
- Groq
- Google Sheets
- Telegram Bot API