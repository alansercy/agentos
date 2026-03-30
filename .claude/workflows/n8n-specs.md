# n8n workflow specs

## 2.1 — Weekly content brief
- Trigger: Monday 7am schedule
- Input: Google Sheets row (Episode Title, Series, Pillar, Talking Points, Towns, Film Date)
- Claude prompt: Generate a 1-page filming brief for Loretta. Include: 3 hook options, key talking points, compliance flags, suggested b-roll, CTA reminder. Plain language. Her voice.
- Output: Google Doc created → Sheet updated → Gmail/SMS notify Loretta

## 2.2 — YouTube description generator
- Input: Video title + Series + Town(s)
- Claude prompt: Generate SEO-optimized YouTube description. Follow seo.md rules. Compliance-safe. Include UTM link and license number.
- Output: Description text saved to Sheet row Doc Link column

## 2.3 — Hot lead SMS alert
- Trigger: Lofty marks lead as high-intent
- Output: SMS to Loretta immediately
- Goal: She calls within minutes, not hours

## 2.4 — Repurposing trigger
- Trigger: New video file lands in Google Drive folder
- Flow: Detect → send to Opus Clip → notify Loretta when clips ready → she approves → Buffer schedules 3 Reels

## 2.5 — UTM injector
- Appends: ?utm_source=youtube&utm_content=[video-slug] to every CTA link
- Lofty reads utm_source on form submit — tells you which video drove which lead

## 2.6 — Contract data extractor (build Phase 4)
- Input: TREC PDF dropped in Drive folder
- Claude prompt: Extract structured data. Output JSON only.
- Output schema:
  {
    "property_address": "",
    "client_name": "",
    "key_dates": {
      "execution": "",
      "closing": "",
      "option_period_end": "",
      "financing_deadline": ""
    },
    "contingencies": [],
    "list_price": "",
    "notes": ""
  }
- Never include closed sale price. Flag unextracted fields with "NEEDS REVIEW".

## 4.3 — Listing appointment Gamma brief (build Phase 4)
- Trigger: Lofty tags lead as seller-ready
- Flow: Pull lead data → Claude drafts Gamma deck with town data → Loretta reviews before appointment
- Content: Property area context, list price + DOM market narrative, pricing strategy framing (no closed comps)

## 4.6 — Hyper-local market report (build Phase 4)
- Trigger: Weekly schedule
- Flow: Pull MLS/public stats for target zip codes → Claude synthesizes narrative → Gamma builds report → Loretta texts link to top leads
- Claude prompt: 3–4 paragraph narrative. List price and DOM only. Cite source. Conversational, not corporate. Compliance-safe.
