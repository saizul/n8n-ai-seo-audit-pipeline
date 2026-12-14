# AI SEO Audit & Content Brief Pipeline — On-page Crawl, Search Intent and Content Brief Automation with n8n

Five connected n8n workflows audit a live page for a target keyword. A real crawler fetches the HTML and robots.txt and a rules engine scores 20 weighted on-page checks, an AI agent with web search studies what currently ranks and why, and a brief writer produces a writer-ready outline, FAQs, internal links chosen from pages that exist on the site and a P1/P2/P3 fix list. The overall score combines on-page health and intent fit.

**Live demo (web UI):** https://n8n.saizul.com/webhook/seo-audit  
**n8n form version:** https://n8n.saizul.com/form/demo-seo-audit  
**Case study:** https://saizul.com/project/?id=ai-seo-audit

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

![Result in the web UI](screenshots/ui-result.webp)

## The problem

Most small business websites never get a proper SEO review: agencies charge for audits that take days, generic tools list hundreds of warnings without priorities, and writers get a keyword but no brief. What a page needs is simple to state: fix the few technical issues that matter, match the search intent, and cover what the top results cover. That work can be automated and repeated every week.

## Architecture

```mermaid
flowchart LR
  S0["URL + keyword<br/><small>web UI · form · sitemap</small>"]
  S1["Validate<br/><small>private hosts blocked · rate limit</small>"]
  S2["SW1 · Crawl + 20 checks<br/><small>HTTP + rules engine</small>"]
  S3["SW2 · SERP + intent<br/><small>AI with web search</small>"]
  S4["SW3 · Content brief<br/><small>AI · code-checked</small>"]
  S5["Score + report<br/><small>60% on-page · 40% intent fit</small>"]
  S6["Sheets / Docs<br/><small>weekly re-audit in production</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
  S5 --> S6
```

## Workflows (5)

| Workflow | What it does |
|---|---|
| Main · Pipeline + web UI + API | Serves the custom web UI (GET), answers its JSON API (POST), validates the URL and blocks private hosts and IP addresses, applies rate limits and combines the three sub-workflow results into one score. |
| SW1 · Crawl + on-page checks | Fetches the page and robots.txt with real HTTP requests and scores 20 weighted checks: status, HTTPS, title, meta, H1, headings, content length, keyword placement and density, URL, alt text, internal links, canonical, indexability, schema, Open Graph, viewport, lang and sitemap. No AI, so the score is repeatable. |
| SW2 · SERP + intent | Groq gpt-oss with built-in browser search reads the current results for the keyword in the chosen market and returns intent, SERP features, how the top results win, related and long-tail keywords, questions and content gaps. |
| SW3 · Content brief + fixes | Writes the SEO title and meta (length-checked), H1, outline, FAQs, internal links picked only from links found on the site, schema advice and a prioritised fix list; code makes sure every failed check is in the list. |
| Form entry | The public n8n form version; it hands the answers to the main pipeline and shows the result page. |

## Screenshots

![ui result](screenshots/ui-result.webp)

![ui input](screenshots/ui-input.webp)

![wf main](screenshots/wf-main.webp)

![wf sub1 crawl](screenshots/wf-sub1-crawl.webp)

![wf sub2 serp](screenshots/wf-sub2-serp.webp)

![wf sub3 brief](screenshots/wf-sub3-brief.webp)

![wf form](screenshots/wf-form.webp)

## Try the demo

1. Open the web UI, press Load sample (one of the blog posts on saizul.com) or enter your own public page and keyword.
2. Press Run SEO audit and watch the crawl, search and brief steps.
3. Start with the P1 fixes, then copy the content brief for your writer.

## What it changes

- A prioritised audit in about two minutes instead of a multi-day agency report
- Rule-based checks give the same score every time; AI is used only where judgement helps
- Internal link suggestions point only to pages that really exist on the site
- In production: re-audit every sitemap URL weekly, log scores to Google Sheets, alert on drops and push briefs to Google Docs

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: `openai/gpt-oss-120b` and `openai/gpt-oss-20b` on Groq, `:free` NVIDIA Nemotron models on OpenRouter as the fallback.
2. Import the JSON files from `workflows/` **in this order**:
   - `workflows/sub1-crawl-onpage.json` — CS6 · SEO audit · 1 Crawl + on-page checks (rules)
   - `workflows/sub2-serp-intent.json` — CS6 · SEO audit · 2 SERP + search intent (AI with web search)
   - `workflows/sub3-content-brief.json` — CS6 · SEO audit · 3 Content brief + prioritised fixes (AI)
   - `workflows/main-pipeline-ui-api.json` — CASE 6 · AI SEO Audit & Content Brief Pipeline (public demo · main)
   - `workflows/form-entry.json` — CS6 · SEO audit · Form entry (public n8n form)
3. Open every HTTP Request / AI node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow, point each *Execute Workflow* node at the imported sub-workflow, and in the form entry point it at the main workflow (n8n gives imported workflows new ids).
5. In `ui/index.html` (also embedded in the main workflow's *Serve the web UI* node) change the `API` constant to your own n8n host.
6. Activate the sub-workflows, then the main workflow and the form entry. Open `https://YOUR-N8N/webhook/seo-audit` for the web UI.

Why a separate form entry? n8n does not allow a Form Trigger and *Respond to Webhook* nodes in one workflow, so the main workflow serves the web UI and API and the form lives in its own small workflow.

Every public entry point keeps an hourly and daily rate limit (`$getWorkflowStaticData`) and validates input. All sample data is fake.

## FAQ

**Does it render JavaScript pages?**  
No. Like a first-pass search engine fetch it reads the raw HTML, so pages that build their content with JavaScript show a low word count. A production setup can add a headless browser step.

**Where does the search data come from?**  
The intent agent uses the built-in browser search of Groq gpt-oss, a free model, and lists the sources it saw. When Groq is busy it falls back to an OpenRouter free model without search and says so.

**Can it audit a whole website?**  
The public demo checks one page per run. The production version reads the sitemap, audits every URL on a schedule and keeps the history in Google Sheets.

**Is it safe to enter any URL?**  
Only public websites on ports 80 and 443 are allowed. IP addresses, localhost and private hosts are blocked before any request is made, and the crawler sends an honest user agent.

**Can it write the article too?**  
Yes. A content-writer workflow can take the brief and draft the article for a human editor; the demo stops at the brief on purpose.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your own systems? See https://saizul.com/ai-automation-services/ or get in touch at https://saizul.com/contact/.

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
