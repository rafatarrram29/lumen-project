# Paid demand on freelance marketplaces for small, productizable software services (2025-2026)

Research date: 2026-12-14.

**Method and limits:**
- Direct fetches of fiverr.com, khamsat.com, mostaql.com, upwork.com, flconsole.com and upworkxray.com all failed with ENOTFOUND. These hosts are blocked by this cloud session's network allowlist, so no live page was opened.
- Every marketplace number below comes from search-engine snippets of indexed pages. Those are snapshots with unknown crawl dates.
- Labels:
  - [مؤكد]: a primary report states it directly (Upwork or Fiverr press or research).
  - [مرجّح]: a search snippet of the actual gig, service or project page shows it, but it was not opened live.
  - [تخمين]: my own inference.
- To get live counts (gig totals, Khamsat عدد المشترين, Mostaql monthly project counts), allow these hosts in the environment network settings and rerun.

Abbreviations used below:
- FBTI: Fiverr Business Trends Index.
- WA: WhatsApp.
- RAG: retrieval-augmented generation, where a chatbot answers from documents you give it.

---

## Q1. Fiverr: top gig prices and review counts per candidate service. Which have high reviews at sub-$100?

### Takeaway
On Fiverr, the services with the most reviews at prices under $100 are:
- Google Maps / B2B lead scraping: about 1.5k–2.9k reviews per top seller, from $5–$50.
- Google Sheets / Apps Script automation: about 400–690 reviews, from $10–$50.
- Shopify bug fixes and theme tweaks: about 700 reviews, from $5–$50.
- n8n automation: one or two sellers at about 470–500 reviews, most gigs $30–$90.

AI website chatbots (Voiceflow/Botpress) and WhatsApp API setup have far fewer reviews per gig (6–24 in the sample). They are crowded with new sellers at $20–$40 entry prices.

### Cited Findings

**Platform-level demand (primary sources):**
- [مؤكد] Fiverr's 2026 FBTI (released June 9, 2026) covers Fiverr searches from Nov 2025 to Apr 2026. In that period, searches for "n8n AI automation" rose 125%, vibe coding rose 61%, and AI voice agents rose 49%. Demand for Claude Code specialists rose 938% over six months. — [Fiverr BTI coverage, Quiver Quant](https://www.quiverquant.com/news/Surge+in+Demand+for+Claude+Code+Specialists+on+Fiverr+Highlights+Shifting+Business+Focus+Towards+AI+Automation+and+Content+Creation); [Finviz](https://finviz.com/news/360535/businesses-race-to-hire-claude-code-specialists-as-demand-surges-938)
- [مؤكد] In the same 2026 index, AI-related searches grew 278% in Video & Animation, 94% in Programming & Tech, and 62% in Digital Marketing. — same sources as above
- [مؤكد] Earlier Fiverr indexes:
  - Spring 2025: searches for AI-agent expertise up 18,347% over six months. — [Fiverr news, Spring BTI 2025](https://www.fiverr.com/news/spring-bti-2025)
  - Fall 2025: "AI automation" up 136%. — [Fiverr Fall 2025 BTI](https://www.fiverr.com/news/2025-fall-business-trends-index)
  - Caveat: all of these are search-growth percentages, not order counts.

**n8n / AI automation gigs:**
- [مرجّح] Typical starting prices:
  - $80: tech_reaper, xpresseditor, automatex_
  - $90: code_vibrant
  - $85: code_pulse_
  - $50: mubi_automation, dev_insight
  - $45: theproactivesam
  - $30: whotfis (lead-gen n8n)
  - $150: azenautomation

  Sources: [tech_reaper](https://www.fiverr.com/tech_reaper/design-or-develop-webflow-website-figma-to-webflow-webflow-expert), [code_vibrant](https://www.fiverr.com/code_vibrant/website-development-build-custom-website-design-as-full-stack-web-developer), [mubi_automation](https://www.fiverr.com/mubi_automation/develop-ai-automation-agents-n8n-workflows-and-custom-chatbot), [automatex_](https://www.fiverr.com/automatex_/n8n-ai-agent-automation-workflow-custom-ai-agents-n8n-workflow), [azenautomation](https://www.fiverr.com/azenautomation/automate-your-boring-tasks-with-n8n-python-open-ai), [whotfis](https://www.fiverr.com/whotfis/n8n-ai-agent-n8n-automation-n8n-workflow-n8n-api-integration-dcea), [theproactivesam](https://www.fiverr.com/theproactivesam/be-n8n-expert-n8n-ai-agent-n8n-workflows-n8n-automation)
- [مرجّح] Review counts and complaints in the n8n gigs above:
  - Top sellers show about 471 reviews (5.0) and about 497 reviews.
  - Most other gigs show 20–44 reviews.
  - One gig rated 4.4 from 10 reviews has complaints that buyers had "nothing that works after weeks" and a canceled order. This shows custom n8n work carries delivery risk.
  - Snippets show buyer budgets of $100–$400.
  - The snippet did not tie the 471 and 497 review counts to specific seller names. Verify live.
  - Source: search-result snippets of the gig pages above.

**WhatsApp API / WhatsApp chatbot gigs:**
- [مرجّح] Fiverr has dedicated category pages for each of these terms: "whatsapp-api", "whatsapp-api-setup", "whatsapp-cloud-api", "whatsapp-chatbot" and "whatsapp-business". — [whatsapp-chatbot](https://www.fiverr.com/gigs/whatsapp-chatbot), [whatsapp-api-setup](https://www.fiverr.com/gigs/whatsapp-api-setup), [whatsapp-cloud-api](https://www.fiverr.com/gigs/whatsapp-cloud-api)
- [مرجّح] Entry prices:
  - About $20 is the category low.
  - $40: digitalpraneeth (API setup plus chatbot).
  - $30: fr7337 (free Cloud API setup plus an AI bot trained by crawling the site; setup "5–10 minutes").
  - $30: chris_ai__ (basic tier with 5 auto-responses, API setup, 3-day delivery).
  - Sellers bundle Meta Business Manager verification.

  Sources: [digitalpraneeth](https://www.fiverr.com/digitalpraneeth/do-whatsapp-marketing-for-your-business), [fr7337](https://www.fiverr.com/fr7337/do-free-whatsapp-business-cloud-api-setup-and-configure-chatbot), [chris_ai__](https://www.fiverr.com/chris_ai__/create-whatsapp-ai-chatbot-with-whatsapp-api-automation-fix-whatsapp-flow)
- Review counts for the WhatsApp gigs were not shown in the snippets. This is a gap.

**Google Maps / B2B lead scraping:**
- [مرجّح] Review counts for top sellers:
  - Top seller: 4.9 from 2,944 reviews.
  - Another: 4.9 from 2,612 reviews.
  - Another: 1,486 reviews at $5.
  - Others: 641 reviews (4.9) at $50–$100, and 322 reviews.
- [مرجّح] Starting prices: many gigs at $5 (naqeebahmed743, farhanhaider1, agk996, mrnuman, mrshafay); $30–$50 for others (zulqarnz $35, mrforqan $30, fyzatech $30, scrapingexperts $30, prakriteekhanal $50).
- [مرجّح] One package is "5,000 leads without emails", with emails +$50 per 5k.
- The snippet did not map review counts to seller names one-to-one, and it flagged that counts for the same seller differed across pages.

  Sources: [prakriteekhanal](https://www.fiverr.com/prakriteekhanal/scrape-business-leads-from-google-maps), [zulqarnz](https://www.fiverr.com/zulqarnz/scrape-google-maps-for-business-data), [naqeebahmed743](https://www.fiverr.com/naqeebahmed743/scrape-google-map-data), [mrforqan](https://www.fiverr.com/mrforqan/expert-google-maps-scraper-for-b2b-lead-generation-data-extractor), [scrapingexperts](https://www.fiverr.com/scrapingexperts/scrape-google-map-businesses-data-with-emails), [mrnuman](https://www.fiverr.com/mrnuman/provide-business-leads-google-map-scraping-for-lead-generation)

**Google Sheets / Apps Script automation:**
- [مرجّح] Review counts and starting prices:
  - franciscoluc118: 5.0 from 690+ reviews, from $20.
  - zackreynolds: 5.0 from 603 reviews, from $350 (premium positioning).
  - syedmdjahed: 4.8 from 390+ reviews, from $25.
  - mdyasul: 4.9 from 90 reviews, from $50.
  - billator: 5.0 from 33 reviews, from $40.
  - debabrata257: 4.9 from 27 reviews, from $50.
  - msaccess_guru: from $10.

  Sources: [franciscoluc118](https://www.fiverr.com/franciscoluc118/automate-google-sheets-formulas-and-apps-script), [zackreynolds](https://www.fiverr.com/zackreynolds/add-scripting-to-your-google-spreadsheet-to-save-or-email-a-tab-as-pdf), [syedmdjahed](https://www.fiverr.com/syedmdjahed/be-your-google-sheets-expert), [mdyasul](https://www.fiverr.com/mdyasul/automate-google-sheets-using-apps-script), [billator](https://www.fiverr.com/billator/automate-google-sheets-form-gmail-drive-via-app-script), [category page](https://www.fiverr.com/gigs/google-script)

**Shopify bug fix / theme customization:**
- [مرجّح] Review counts and starting prices:
  - rhwebmakers: 5.0 from 705 reviews, from $35, with repeat buyers.
  - awais_javed8: 4.9 from 140 gig reviews (3,577 across the agency), from $35.
  - zamarr: 4.9 from 135, from $10.
  - bronii: 5.0 from 133, from $50.
  - shopifydev18: 4.9 from 49, from $5.
  - ammzish: 4.8 from 24, from $15.

  Sources: [rhwebmakers](https://www.fiverr.com/rhwebmakers/fix-shopify-bugs-errors-custom-coding-theme-customization), [awais_javed8](https://www.fiverr.com/awais_javed8/do-shopify-theme-design-customization), [zamarr](https://www.fiverr.com/zamarr/fix-errors-and-remove-bugs-from-a-website), [bronii](https://www.fiverr.com/bronii/customize-your-shopify-theme-and-design-in-your-shopify-store), [shopifydev18](https://www.fiverr.com/shopifydev18/shopify-expert-shopify-bug-fix-theme-custom-coding-theme-customization)

**AI chatbots for websites (Voiceflow / Botpress / ManyChat):**
- [مرجّح] Review counts and starting prices:
  - hammadshahzad4: 5.0 from 24, from $60.
  - devtaloner: 5.0 from 16, from $260.
  - mustafakhattakk: 5.0 from 6, from $250.
  - anveshakaushik: 4.9 from 6, from $30.
  - raphael_james6: 1.0 from 1 (complaint: "the chatbot did not work properly"), from $30.
  - anmol_rishi: from $400.
  - adapt_ai: from $495.
- [مرجّح] Fiverr has category pages for "botpress-chatbot" and "voiceflow". Chatbase was not mentioned in the snippets.

  Sources: [hammadshahzad4](https://www.fiverr.com/hammadshahzad4/make-an-ai-chatbot-using-botpress-voiceflow-and-zapier-as-ai-automation-agency), [devtaloner](https://www.fiverr.com/devtaloner/build-a-custom-knowledge-ai-chatbot-for-your-website), [anveshakaushik](https://www.fiverr.com/anveshakaushik/create-custom-ai-chatbot-with-voiceflow), [raphael_james6](https://www.fiverr.com/raphael_james6/lead-generation-ai-chatbot-in-voiceflow-landbot-flow-xo-manychat-chatbot-api), [voiceflow category](https://www.fiverr.com/gigs/voiceflow)

### Inferences
- [تخمين] Review count is a lower bound on orders, since not every buyer leaves a review. On that basis, the fastest-selling sub-$100 software services on Fiverr are:
  1. Lead scraping lists: thousands of orders, $5–$50, delivered in hours.
  2. Sheets / Apps Script fixes.
  3. Shopify fixes.
  4. n8n workflows, concentrated in a few top sellers.

  AI chatbot gigs are priced higher ($250–$500) but with low volume per gig.
- [تخمين] "Delivered in minutes" is already marketed for WhatsApp Cloud API plus an AI bot (fr7337). That signals the service is commoditising at about $30.

### Gaps
- No live total gig counts per category: Fiverr was not fetchable. "24 Best …" in page titles is a page-size label, not a total.
- No "orders in queue" figures were available from snippets.
- No WhatsApp gig review counts.
- No Fiverr data on Arabic-language AI content tools.

---

## Q2. Khamsat and Mostaql: which software/automation services sell most, at what USD prices, and how many recent Mostaql projects request them?

### Takeaway
Khamsat has dedicated subcategories for:
- WhatsApp bots (programming/whatsapp-bot)
- AI chatbots (programming/ai-chatbot)
- AI automation and AI agent development (ai-machine-learning/...)
- Salla development (programming/salla-development)

Most AI and WhatsApp-bot services shown have 0–7 buyers at $10–$150. That points to a crowded supply side with thin per-seller volume. Salla store tweak services show more traction: 43 ratings at $45, 18 ratings at $25.

Mostaql shows a steady stream of n8n, WhatsApp API and AI automation projects in 2026. Budgets fall into a few levels:
- Small integrations: $50–$100.
- Simple WhatsApp auto-reply bots: $25–$250.
- Full WhatsApp booking agents: $1,000 or more.

### Cited Findings

**Khamsat: WhatsApp and AI chatbot services:**
- [مرجّح] Khamsat subcategory URLs exist for whatsapp-bot, ai-chatbot, chatbots-development, api-integrations, ai-automation, ai-agent-development and salla-development. — [WhatsApp bot service](https://khamsat.com/programming/whatsapp-bot/2902960-%D8%AA%D8%B5%D9%85%D9%8A%D9%85-%D8%B4%D8%A7%D8%AA-%D8%A8%D9%88%D8%AA-%D8%A7%D8%AD%D8%AA%D8%B1%D8%A7%D9%81%D9%8A-%D9%84%D9%84%D9%88%D8%A7%D8%AA%D8%B3%D8%A7%D8%A8-%D9%84%D9%84%D8%B1%D8%AF-%D8%B9%D9%84%D9%89-%D8%A7%D9%84%D8%B9%D9%85%D9%84%D8%A7%D8%A1); [chatbots-development category](https://khamsat.com/programming/chatbots-development)
- [مرجّح] WhatsApp chatbot for customer replies: from $10, 3-day delivery, 0 buyers. — same WhatsApp bot link above
- [مرجّح] WhatsApp gateway installed in websites and apps:
  - 1 number, 5,000 messages per month, CRM/ERP linking.
  - 2 buyers, 1-day delivery, new seller.
  - Source: [Khamsat 2937654](https://khamsat.com/programming/api-integrations/2937654-%D8%AA%D8%B1%D9%83%D9%8A%D8%A8-%D8%A8%D9%88%D8%A7%D8%A8%D9%87-%D9%88%D8%A7%D8%AA%D8%B3%D8%A7%D8%A8-%D9%81%D9%8A-%D8%A7%D9%84%D9%85%D9%88%D8%A7%D9%82%D8%B9-%D9%88-%D8%A7%D9%84%D8%AA%D8%B7%D8%A8%D9%8A%D9%82%D8%A7%D8%AA)
- [مرجّح] Chatbot AI Assistant: WhatsApp linking via Twilio or Ultramsg as a $15 add-on, 7 buyers. This was the highest buyer count among the WhatsApp-related services in the results. — [Khamsat 3027558](https://khamsat.com/programming/ai-chatbot/3027558-%D8%A8%D9%86%D8%A7%D8%A1-%D8%B4%D8%A7%D8%AA-%D8%A8%D9%88%D8%AA-chatbot-ai-assistant)
- [مرجّح] AI system that answers your customers automatically: $25, 1-day delivery, 0 buyers, aimed at e-commerce stores. — [Khamsat 3936698](https://khamsat.com/programming/ai-chatbot/3936698-%D9%86%D8%B8%D8%A7%D9%85-%D8%B0%D9%83%D8%A7%D8%A1-%D8%A7%D8%B5%D8%B7%D9%86%D8%A7%D8%B9%D9%8A-%D9%8A%D8%AF%D9%8A%D8%B1-%D9%84%D9%83-%D8%A7%D9%84%D8%B1%D8%AF-%D8%B9%D9%84%D9%89-%D8%B9%D9%85%D9%84%D8%A7%D8%A6%D9%83-%D8%AA%D9%84%D9%82%D8%A7%D8%A6%D9%8A%D8%A7)
- [مرجّح] WhatsApp AI Agent with n8n: 0 buyers, 3-day delivery. A related n8n scenario bot charges $150 for a 7-day integration with an external API, and the client must supply their own WhatsApp API. — [Khamsat 4158747](https://khamsat.com/ai-machine-learning/ai-agent-development/4158747-%D8%A5%D9%86%D8%B4%D8%A7%D8%A1-%D9%88%D8%B1%D8%A8%D8%B7-whatsapp-ai-agent-%D9%84%D9%84%D8%B1%D8%AF-%D8%A7%D9%84%D8%AA%D9%84%D9%82%D8%A7%D8%A6%D9%8A-%D9%88%D8%AE%D8%AF%D9%85%D8%A9-%D8%A7%D9%84%D8%B9%D9%85%D9%84%D8%A7%D8%A1-n8n)
- [مرجّح] RAG chatbot from your company data (up to 3 PDFs, about 30 pages), with website embed as a $10 add-on and 1-day delivery. Another AI customer-service chatbot service shows 0 ratings. — [Khamsat 4171622](https://khamsat.com/ai-machine-learning/ai-automation/4171622-%D8%A5%D9%86%D8%B4%D8%A7%D8%A1-%D8%B4%D8%A7%D8%AA-%D8%A8%D9%88%D8%AA-%D8%B0%D9%83%D9%8A-%D9%8A%D8%B1%D8%AF-%D8%B9%D9%84%D9%89-%D8%B9%D9%85%D9%84%D8%A7%D8%A6%D9%83-%D8%A8%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85-%D8%A8%D9%8A%D8%A7%D9%86%D8%A7%D8%AA-%D8%B4%D8%B1%D9%83%D8%AA%D9%83); [Khamsat 4355549](https://khamsat.com/programming/ai-chatbot/4355549-%D8%AA%D8%B7%D9%88%D9%8A%D8%B1-%D8%B4%D8%A7%D8%AA-%D8%A8%D9%88%D8%AA-%D8%B0%D9%83%D9%8A-%D9%88%D8%A5%D8%AD%D8%AA%D8%B1%D8%A7%D9%81%D9%8A-%D9%84%D8%AE%D8%AF%D9%85%D8%A9-%D8%A7%D9%84%D8%B9%D9%85%D9%84%D8%A7%D8%A1)
- [مرجّح] A buyer request in the Khamsat community asks for "Whatsapp business API". This shows a demand-side request exists. — [Khamsat community 749753](https://khamsat.com/community/requests/749753-whatsapp-business-api)

**Khamsat: Salla store services:**
- [مرجّح] Editing a Salla theme with CSS/JS: from $45, 4.9 from 43 ratings. Salla store management and price updates: from $25, 18 ratings. — [Salla CSS service](https://khamsat.com/programming/salla-development/2442098-%D8%AA%D8%B5%D9%85%D9%8A%D9%85-%D9%88%D8%AA%D8%B9%D8%AF%D9%8A%D9%84-%D9%85%D8%AA%D8%AC%D8%B1-%D8%B3%D9%84%D8%A9-%D8%A8%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85-%D8%AA%D9%86%D8%B3%D9%8A%D9%82%D8%A7%D8%AA-css); [Salla store management](https://khamsat.com/business/store-management/2515039-%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9-%D9%85%D8%AA%D8%AC%D8%B1-%D8%B3%D9%84%D8%A9-%D8%A5%D8%B6%D8%A7%D9%81%D8%A9-%D8%A7%D9%84%D9%85%D9%86%D8%AA%D8%AC%D8%A7%D8%AA-%D9%88%D8%AA%D8%B9%D8%AF%D9%8A%D9%84-%D8%A7%D9%84%D8%A3%D8%B3%D8%B9%D8%A7%D8%B1); [Salla theme listing](https://khamsat.com/services/%D8%AB%D9%8A%D9%85-%D8%B3%D9%84%D8%A9)
- [مؤكد] Khamsat profile statistics (average rating, number of clients) are computed over the last 6 months only. — [Khamsat sellers help center](https://support.khamsat.com/category/sellers)

**Mostaql: 2026 n8n and AI automation projects:**
- [مرجّح] Mostaql has an open-projects page for the skill "AI automation". — [mostaql.com/projects/skill/ai-automation](https://mostaql.com/projects/skill/ai-automation)
- [مرجّح] Project #1297703: an n8n plus WhatsApp Cloud API booking and conversation system, Arabic-first MVP, using GPT-4o or Gemini. Budget about $1,000, 45 days. — [Mostaql 1297703](https://mostaql.com/project/1297703-%D9%85%D8%B7%D9%84%D9%88%D8%A8-%D9%85%D9%87%D9%86%D8%AF%D8%B3-%D8%A3%D8%AA%D9%85%D8%AA%D8%A9-%D9%88%D8%B0%D9%83%D8%A7%D8%A1-%D8%A7%D8%B5%D8%B7%D9%86%D8%A7%D8%B9%D9%8A-n8n-whatsapp-api-%D9%84%D8%A8%D9%86%D8%A7%D8%A1-%D9%86%D8%B8%D8%A7%D9%85-%D9%85%D8%AD%D8%A7%D8%AF%D8%AB%D8%A7%D8%AA-%D9%88%D8%AC%D8%AF%D9%88%D9%84%D8%A9-%D8%B0%D9%83%D9%8A)
- [مرجّح] Project #1296738: a Saudi company seeking a long-term n8n AI agent and RAG customer-assistant developer for Saudi SMEs, including hosting and maintenance. — [Mostaql 1296738](https://mostaql.com/project/1296738-%D8%AA%D8%B7%D9%88%D9%8A%D8%B1-%D8%AD%D9%84%D9%88%D9%84-%D8%A7%D9%84%D8%B0%D9%83%D8%A7%D8%A1-%D8%A7%D9%84%D8%A7%D8%B5%D8%B7%D9%86%D8%A7%D8%B9%D9%8A-%D9%88%D8%A3%D8%AA%D9%85%D8%AA%D8%A9-%D8%A7%D9%84%D8%A3%D8%B9%D9%85%D8%A7%D9%84-%D8%A8%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85-n8n-%D8%AA%D8%B9%D8%A7%D9%88%D9%86-%D8%B7%D9%88%D9%8A%D9%84-%D8%A7%D9%84%D8%A3%D9%85%D8%AF)
- [مرجّح] Project #1267608: an n8n AI auto-responder for a Facebook page's comments and messages, hosted on the client's server. The registration date shown was Aug 2026. — [Mostaql 1267608](https://mostaql.com/project/1267608-%D8%A8%D9%86%D8%A7%D8%A1-%D9%86%D8%B8%D8%A7%D9%85-%D8%A3%D8%AA%D9%85%D8%AA%D8%A9-%D8%A8%D8%A7%D9%84-ai-%D9%84%D8%B5%D9%81%D8%AD%D8%A9-%D9%81%D9%8A%D8%B3%D8%A8%D9%88%D9%83-%D8%A8%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85-n8n-%D9%84%D8%B1%D9%81%D8%B9-%D9%83%D9%81%D8%A7%D8%A1%D8%A9-%D8%AE%D8%AF%D9%85%D8%A9-%D8%A7%D9%84%D8%B9%D9%85%D9%84%D8%A7%D8%A1-%D9%88%D8%A7%D9%84%D8%A7%D8%B3%D8%AA%D8%AC%D8%A7%D8%A8%D8%A9-%D8%A7%D9%84%D8%B3%D8%B1%D9%8A%D8%B9%D8%A9)
- [مرجّح] Project #1284888: n8n plus AI linked to a CRM. One project in the same search (the snippet does not say which) is small, at $50–$100 over 4 days, to connect n8n with Evolution API (an unofficial WhatsApp API) and Egyptian/Gulf payment gateways (Fawaterak / TAP) with a CRM. — [Mostaql 1284888](https://mostaql.com/project/1284888-%D9%85%D8%B7%D9%84%D9%88%D8%A8-%D8%AE%D8%A8%D9%8A%D8%B1-%D8%A3%D8%AA%D9%85%D8%AA%D8%A9-n8n-%D9%88%D8%B0%D9%83%D8%A7%D8%A1-%D8%A7%D8%B5%D8%B7%D9%86%D8%A7%D8%B9%D9%8A-%D9%84%D8%A8%D9%86%D8%A7%D8%A1-%D9%85%D8%B3%D8%A7%D8%B1%D8%A7%D8%AA-%D8%B9%D9%85%D9%84-%D8%B3%D8%B1%D9%8A%D8%B9%D8%A9-%D9%85%D8%B9-%D8%A7%D9%84%D9%80-crm)
- [مرجّح] Other n8n projects:
  - #1214307: a smart automation system.
  - #1222506: automatic video publishing from Google Drive to social platforms.
  - #1216214: n8n plus AI for construction contractors.
  - #1242071: an n8n workflow design.
  - #1274053: a trainer to record an n8n course. This shows demand for teaching n8n as well as building with it.

  Sources: [1214307](https://mostaql.com/project/1214307-%D8%A8%D9%86%D8%A7%D8%A1-%D9%86%D8%B8%D8%A7%D9%85-%D8%A3%D8%AA%D9%85%D8%AA%D8%A9-%D8%B0%D9%83%D9%8A-%D8%A8%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85-n8n), [1222506](https://mostaql.com/project/1222506-%D8%A5%D9%86%D8%B4%D8%A7%D8%A1-%D9%86%D8%B8%D8%A7%D9%85-%D8%A3%D8%AA%D9%85%D8%AA%D8%A9-%D9%85%D8%AA%D9%83%D8%A7%D9%85%D9%84-%D9%84%D9%86%D8%B4%D8%B1-%D8%A7%D9%84%D9%81%D9%8A%D8%AF%D9%8A%D9%88%D9%87%D8%A7%D8%AA), [1216214](https://mostaql.com/project/1216214-%D8%A3%D8%AA%D9%85%D8%AA%D8%A9-%D8%B9%D9%85%D9%84%D9%8A%D8%A7%D8%AA-n8n-ai-%D9%84%D9%82%D8%B7%D8%A7%D8%B9-%D8%A7%D9%84%D9%85%D9%82%D8%A7%D9%88%D9%84%D8%A7%D8%AA-%D8%A7%D9%84%D8%A5%D9%86%D8%B4%D8%A7%D8%A6%D9%8A%D8%A9), [1242071](https://mostaql.com/project/1242071-%D8%AA%D8%B5%D9%85%D9%8A%D9%85-workflow-%D8%A7%D8%AD%D8%AA%D8%B1%D8%A7%D9%81%D9%8A-%D8%A8%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85-n8n), [1274053](https://mostaql.com/project/1274053-%D9%85%D8%AF%D8%B1%D8%A8-%D9%85%D8%AA%D8%AE%D8%B5%D8%B5-%D9%84%D8%A5%D8%B9%D8%AF%D8%A7%D8%AF-%D9%88%D8%AA%D8%B3%D8%AC%D9%8A%D9%84-%D9%83%D9%88%D8%B1%D8%B3-%D8%B9%D9%85%D9%84%D9%8A-%D8%AD%D8%AF%D9%8A%D8%AB-%D9%81%D9%8A-n8n-%D9%88%D8%A3%D8%AA%D9%85%D8%AA%D8%A9-%D8%A7%D9%84%D8%A3%D8%B9%D9%85%D8%A7%D9%84)

**Mostaql: WhatsApp auto-reply bot projects (mostly older or closed):**
- [مرجّح] Most basic auto-reply bot projects are $25–$50 with 2–5 days delivery.
- [مرجّح] One project at $50–$100 over 7 days drew 23 offers with an average bid of $60. This shows heavy freelancer competition.
- [مرجّح] A training company's bot was listed at $100–$250 over 10 days.
- [مرجّح] Bidders commonly propose WhatsApp Business API, Twilio, UltraMsg and n8n.
- Many of these listings are closed or older. Project IDs 514197–625053 are likely 2021–2023 [تخمين]; IDs 1112368, 1116369 and 1255732 are more recent.

  Sources: [1112368](https://mostaql.com/project/1112368-%D8%A8%D9%88%D8%AA-%D8%B1%D8%AF-%D8%A2%D9%84%D9%8A-%D9%84%D8%A8%D8%B1%D9%86%D8%A7%D9%85%D8%AC-%D9%88%D8%A7%D8%AA%D8%B3%D8%A7%D8%A8-%D8%A7%D9%84%D8%A3%D8%B9%D9%85%D8%A7%D9%84), [1116369](https://mostaql.com/project/1116369-%D8%A5%D9%86%D8%B4%D8%A7%D8%A1-%D8%A8%D9%88%D8%AA-%D8%B1%D8%AF-%D8%A2%D9%84%D9%8A-%D9%88%D8%A7%D8%AA%D8%B3%D8%A7%D8%A8-%D8%A7%D9%84%D8%A3%D8%B9%D9%85%D8%A7%D9%84), [1255732](https://mostaql.com/project/1255732-%D9%85%D8%B7%D9%88%D8%B1-%D8%A8%D9%88%D8%AA-%D9%88%D8%A7%D8%AA%D8%B3%D8%A7%D8%A8), [930349](https://mostaql.com/project/930349-%D8%A8%D8%B1%D9%85%D8%AC%D8%A9-%D8%A8%D9%88%D8%AA-%D9%88%D8%A7%D8%AA%D8%B3-%D8%A7%D8%A8-%D9%84%D9%84%D8%B1%D8%AF-%D8%A7%D9%84%D8%A2%D9%84%D9%8A)

**Competing SaaS tools (relevant to the rejected ideas):**
- [مرجّح] Arabic WhatsApp SaaS products already sell monthly plans to stores: botat.ai and fastwhats.com. — [botat.ai pricing](https://www.botat.ai/pricing); [fastwhats](https://fastwhats.com/)

### Inferences
- [تخمين] On Khamsat, the supply of AI and WhatsApp bot services far exceeds proven sales: most services sampled show 0–7 buyers. Selling a generic "WhatsApp bot" gig there is low-yield. Salla store tweaks (18–43 ratings) show more repeat demand.
- [تخمين] Mostaql's n8n project IDs run from about 1.21M to 1.30M during 2025–2026, and n8n appears in many titles. The demand is real but is often custom (CRM, payment gateways, booking), not one-click.

### Gaps
- No live count of Mostaql projects per keyword per month. mostaql.com was blocked, so I could not count n8n or WhatsApp projects in the last 30 days.
- No Khamsat ranking of best-selling programming services, and no buyer counts for top sellers (e.g., WordPress fixes).
- No exact posting dates for most Mostaql projects, apart from the Aug 2026 registration date noted.
- Arab Facebook freelance groups could not be searched; they are not indexed. No data.

---

## Q3. Upwork: job-post volume in the last 30 days for n8n, WhatsApp API, AI chatbot and scraping; typical budgets

### Takeaway
Third-party trackers count about 476 new n8n-tagged Upwork jobs in the 30 days to Oct 15, 2026 (about 16 per day). The median offer is $25/hr, and the median fixed budget is about $100.

Upwork's own 2026 reports confirm two things:
- AI integration demand is up 178% year on year.
- "AI automation" was the most-searched AI term in July 2026.

No 30-day counts were found for WhatsApp API, chatbot or scraping jobs.

### Cited Findings
- [مؤكد] Upwork's In-Demand Skills 2026 report (Feb 2026):
  - AI-referencing skills grew 109% year on year, versus 23% for other skills.
  - AI integration (connecting AI tools to existing systems) grew 178%.
  - AI video generation grew 329%.
  - "Scripting and automation" is in the top 10 coding skills.

  Sources: [Upwork In-Demand Skills 2026](https://upwork.com/research/in-demand-skills-2026); [Upwork press release](https://www.upwork.com/press/releases/upworks-in-demand-skills-2026-demand-for-top-ai-skills-more-than-doubles-as-ai-is-embedded-into-everyday-work)
- [مؤكد] "AI automation" was the most-searched AI term on Upwork in July 2026. — [Upwork Monthly Hiring Insights, July 2026](https://www.upwork.com/research/upwork-monthly-hiring-insights-july-2026). This comes from a search snippet; the page itself was blocked.
- [مرجّح] 476 new n8n-tagged Upwork jobs in the 30 days to Oct 15, 2026, about 16 per day:
  - Median new hourly offer $25/hr, while the same clients paid $16/hr on average on past jobs.
  - Median fixed-price n8n budget $100.
  - Source is a third-party scrape. — [flconsole: n8n jobs on Upwork 2026](https://flconsole.com/research/n8n-jobs-upwork) (page blocked; snippet only)
- [مرجّح] Across all AI and automation postings in Sep 2026: median fixed budget $100, and 24% of fixed-price jobs at $500 or more. — [upworkxray: AI automation rates](https://www.upworkxray.com/blog/ai-automation-freelance-rates-upwork) (snippet only)
- [مرجّح] An r/n8n practitioner (May 2026) self-reports $50–$150 per client per month for hosting and maintenance retainers. This is anecdotal. — [bigideasdb](https://bigideasdb.com/how-much-to-charge-for-ai-automation)

### Inferences
- [تخمين] A $100 median fixed budget means most n8n jobs on Upwork are small, well-defined tasks. That fits fixed-price packages priced at $100–$300.
- [تخمين] A recurring hosting and maintenance fee ($50–$150 per month) is the natural upsell after a one-time build.

### Gaps
- No 30-day Upwork job counts were found for: WhatsApp API, AI chatbot, web scraping, Google Sheets, Shopify. Upwork search requires login and was blocked anyway.
- The trackers' method is unverified.

---

## Q4. Which can become a self-serve product or a fixed-price package sold in one chat, delivered in minutes or hours, and built by one developer in 2–4 weeks? Which fail?

### Takeaway
The best candidates have three things in common:
- Visible volume at sub-$100 prices.
- A fixed, describable deliverable.
- A low-touch setup.

On that basis the shortlist is:
1. Google Maps / niche lead lists. Package or self-serve, especially Arabic or Gulf business data.
2. WhatsApp Cloud API setup plus an AI FAQ bot as a fixed package. Arabic-first, aimed at Gulf and Egyptian SMEs.
3. A RAG "chat with your PDFs or website" bot widget with an Arabic UI.
4. Google Sheets automation templates (Sheets→WhatsApp or email alerts, Forms→PDF invoices).
5. n8n template packs plus installation and hosting, with a monthly retainer.
6. Salla / Shopify micro-fixes and app-like snippets.
7. Facebook / Instagram comment and DM auto-reply with AI.
8. Payment gateway → CRM → WhatsApp notification connectors (Fawaterak, TAP, Paymob).

### Candidate list (evidence → productization verdict)

| # | Service | Volume and price evidence | Productizable? |
|---|---|---|---|
| 1 | Google Maps / B2B lead scraping | Fiverr top gigs 1.5k–2.9k reviews, $5–$50 [مرجّح] | Yes. Self-serve list ordering; built on an existing scraper API in about 2 weeks [تخمين]. Risk: $5 price floor, and Apify/Outscraper already sell self-serve [تخمين]. Differentiate with Arabic or Gulf data and verified WhatsApp numbers. |
| 2 | Google Sheets / Apps Script automations | 690 and 603 reviews, $10–$50 [مرجّح] | Yes, as template packs plus one-chat customisation. |
| 3 | Shopify bug fix / theme tweaks | 705 reviews, from $35 [مرجّح] | Partly. Fixed "1 fix" packages work, but each fix is custom. Not self-serve. |
| 4 | Salla theme CSS tweaks / store management | 43 and 18 ratings on Khamsat, $25–$45 [مرجّح] | Yes, as a fixed package or a Salla app or snippet library (Gulf market). |
| 5 | n8n workflow build | About 470–500 reviews on top gigs, $30–$150; 476 Upwork jobs in 30 days, median $100 fixed [مرجّح]; n8n searches +125% on Fiverr [مؤكد] | Yes for template plus install ("lead form → CRM → WhatsApp" in 1 day). Custom builds carry delivery risk (bad reviews). |
| 6 | WhatsApp Cloud API setup plus AI bot | Many gigs at $20–$40, "5–10 min setup" [مرجّح]; Khamsat 0–7 buyers [مرجّح]; Mostaql $25–$250, 23 bids per project [مرجّح] | Yes, technically easy. But commoditised, and SaaS rivals (botat, fastwhats) exist. Win only with an Arabic-dialect, vertical-specific bot. |
| 7 | AI website chatbot (RAG on PDFs or site) | Fiverr 6–24 reviews per gig at $30–$495 [مرجّح]; Khamsat $10–$25 [مرجّح] | Yes, as a widget SaaS. Per-gig volume is weak, so sell it as a subscription, not one-off gigs. |
| 8 | Facebook / Instagram comment and DM AI auto-reply | Mostaql project #1267608 (2026) [مرجّح]; Khamsat page auto-reply service [مرجّح] | Yes, as a package. Meta app review is a hurdle [تخمين]. |
| 9 | Payment gateway (Fawaterak/TAP) → CRM → WhatsApp | Mostaql project at $50–$100, 4 days (2026) [مرجّح] | Yes, as a reusable connector or template for MENA gateways. |
| 10 | Auto video publishing (Drive → socials) | Mostaql #1222506 [مرجّح] | Partly. Platform APIs restrict posting [تخمين]. |
| 11 | Claude Code / vibe-coding fixes ("fix my AI-built app") | Fiverr +938% Claude Code, +61% vibe coding (2026) [مؤكد] | A fixed-price "fix and deploy your vibe-coded app" package is plausible. Each job is custom. |
| 12 | AI voice agents (phone receptionist) | Fiverr +49% searches (2026) [مؤكد] | Medium. Arabic voice quality and telephony costs are the risks [تخمين]. |
| 13 | n8n training and courses | Mostaql #1274053 [مرجّح] | Digital-product angle (Arabic n8n course or templates). |

### Rejected ideas and the failing condition
- **Generic "WhatsApp bot" gig on Khamsat.** Fails on supply glut and near-zero sales per service: most sampled services have 0 buyers at $10–$25 [مرجّح]. Arabic SaaS tools botat.ai and fastwhats already serve stores self-serve.
- **Full WhatsApp booking or CRM AI agents (about $1,000, 45 days).** Fails on long custom work: Mostaql #1297703 is a 45-day project. That is not fast-sale.
- **Long-term agent-and-RAG platform work for SMEs** (Mostaql #1296738). Fails as an ongoing engagement with hosting duties, closer to agency or enterprise work.
- **Bare $5 lead-scraping lists.** Fail on the race to the bottom at $5 [مرجّح], and self-serve scrapers already exist [تخمين].
- **Custom n8n builds sold at $30–$50 without fixed scope.** Fail on delivery risk: reviews such as "nothing that works after weeks" [مرجّح].
- **AI video and UGC ads.** The demand is strongest (+265% to +329%) [مؤكد], but this is content production, not software, so it is out of scope.

### Gaps
- None of the productization verdicts were validated with buyer interviews or conversion data.
- Build-time estimates are [تخمين].
- The Arabic AI content-tool demand (Arabic copywriting or product descriptions for Salla) has no marketplace evidence from this pass; the searches did not surface it.
