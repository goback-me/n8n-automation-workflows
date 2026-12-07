# n8n Automation Workflows

Production n8n workflows I built and run on a self-hosted n8n server (Docker + Traefik).
They are shared as **sanitised exports**: credentials, API keys, client names, sheet IDs, webhook URLs and all real lead data have been removed or replaced with placeholders (`YOUR_SHEET_ID`, `YOUR_CREDENTIAL`, `YOUR_APIFY_TOKEN`, …).

**Author:** Adeel Ur Rehman, Full-Stack & AI Automation Developer, Karachi
[LinkedIn](https://www.linkedin.com/in/adeel-ur-rehman1/)

---

## 1. Quiz Lead Router → Google Sheets (with Slack error alerts)
File: [`workflows/quiz-lead-router-to-google-sheets.json`](workflows/quiz-lead-router-to-google-sheets.json)

A home-services business runs paid ads into a quiz funnel. Each submission has to land on the right tab of the client's ROI tracker so the sales team can follow it up. This workflow:

1. **Webhook (POST)** receives the quiz or booking submission.
2. **IF: Checks Page URL** decides which flow the lead came from.
   - Quiz page → **append or update** the lead in the main ROI tracker.
3. **IF: Checks Appointment Date** handles booking-form leads and catches any that arrive without an appointment.
4. **Switch (rules)** routes each booking by its calendar or service (bathroom renovation, door repair, bathtub resurfacing) to its own tab.
5. **Google Sheets: appendOrUpdate**. Using upsert instead of append means retries and duplicate submissions don't create duplicate rows.
6. **Error handling:** every Sheets node has its error output wired to a **Slack alert** naming the client, the issue and the date. A lead with no appointment date also triggers an alert, so nothing fails silently.

**Nodes:** Webhook, IF, Switch, Google Sheets, Slack

## 2. AI SEO Blog Writer (multi-agent)
File: [`workflows/ai-seo-blog-writer.json`](workflows/ai-seo-blog-writer.json)

Turns a list of researched titles and keywords in Google Sheets into finished, SEO-optimised blog posts, delivered as shared Google Docs with a generated featured image.

1. **Get titles:** reads post titles and keywords from a Google Sheet and loops over them.
2. **Research:** an AI agent analyses the live Google results for the keyword (a Google SERP scraper on Apify, called as an HTTP tool). It works out search intent, audience, tone and a hidden insight competitors miss.
3. **Content planning:** a chain of specialised agents refines the title, writes key takeaways, builds the outline, then the **Content Writer agent** writes the sections. It can do fresh SERP research where needed.
4. **Assembly and editing:** a Post Assembly agent and a Final Edit agent merge and polish the draft.
5. **Finalisation:** a Meta agent writes the SEO title and meta description (structured output parsers keep every agent's JSON reliable), and OpenAI generates the featured image.
6. **Publishing:** converts the post to Markdown, creates a Google Drive folder and Google Doc, shares the doc, and writes the links back to the sheet.

**Nodes:** AI Agent ×8, OpenAI Chat Model (gpt-4.1-mini), Structured Output Parser, HTTP Request tool (Apify), OpenAI image generation, Google Sheets, Google Drive, Google Docs, Code, Set, Split in Batches

---

## How to import
1. In n8n: **Workflows → Import from File** and choose a JSON from `workflows/`.
2. Reconnect the credentials on each node (Google, Slack, OpenAI, Apify).
3. Replace the placeholders (`YOUR_SHEET_ID`, `YOUR_SLACK_USER_ID`, `YOUR_APIFY_TOKEN`, …) with your own values.
