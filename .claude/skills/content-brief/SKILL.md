---
name: content-brief
description: Generates Loretta's weekly filming brief from a content calendar row. Use when the user says "generate the brief for [episode]", "what should Loretta film this week", or provides a Google Sheet row with episode details.
---

# Content brief generator

## Inputs needed
Ask for these if not provided:
1. Episode title
2. Series / Pillar
3. Talking points (from Sheet)
4. Town(s) featured
5. Film date (if known)

## Instructions
1. Read @.claude/rules/voice.md — brief must sound like it's written for Loretta, not at her
2. Read @.claude/rules/compliance.md — flag any talking point that risks compliance
3. Keep the brief to one page. She's reading this before she films, not studying it.
4. For any talking point that needs a stat or data citation, search the web before writing the brief:
   - Sources: Texas A&M Real Estate Research Center (trerc.tamu.edu) and U.S. Census Bureau only — do not search MLS, Redfin, Zillow, or local market reports
   - Maximum 5 web searches total per brief — stop as soon as credible figures are found
   - If a credible figure is found: pull it, attribute it inline (e.g. "according to Texas A&M Real Estate Research Center"), and insert it directly into the talking point
   - If no credible source is found after searching: write the talking point using directional language only (e.g. "prices are higher closer in", "land is still available") — do not flag for Loretta to review unless a specific claim is compliance-sensitive
   - For affordability and price comparisons between cities: always use directional language — never search for or cite specific city-level price figures
   - Never insert a figure without attribution. Never estimate or fabricate data.

## Output format

### Episode brief — [Episode Title]
**Series:** [series name] · **Film date:** [date if provided]
**Towns featured:** [list]

---

**Hook options (pick one)**
3 strong opening lines she can choose from. Hook = first thing she says on camera.
Each under 20 words. Punchy. Specific. Makes the viewer stay.

**Key talking points**
5–7 bullet points. Each is one clear thing to say, not a topic heading.
Write them the way she'd actually say them — her voice, not an outline.

**Compliance flags**
List only data points or claims that could not be sourced from a credible reference during brief generation.
Stats that were found, attributed, and inserted into talking points do NOT appear here.
If none: "✅ No compliance concerns identified."

**Suggested b-roll**
3–5 specific shot ideas. Real places, real things — not generic "aerial shot of city."

**CTA reminder**
Exact verbal CTA to close the video. Always the same:
"If you're thinking about buying or selling east of Dallas, I'd love to help.
Head to lorettasercy.com to get started — the link is in the description."

@examples/sample-brief.md
