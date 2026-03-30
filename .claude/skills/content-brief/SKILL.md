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
List any data points or claims that need to be verified or reworded before filming.
If none: "✅ No compliance concerns identified."

**Suggested b-roll**
3–5 specific shot ideas. Real places, real things — not generic "aerial shot of city."

**CTA reminder**
Exact verbal CTA to close the video. Always the same:
"If you're thinking about buying or selling east of Dallas, I'd love to help.
Head to lorettasercy.com to get started — the link is in the description."

@examples/sample-brief.md
