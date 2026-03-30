---
name: yt-description
description: Generates a SEO-optimized YouTube description for East of Dallas videos. Use when uploading a new video or when the user says "write the description" or "generate the YouTube copy" for a video.
---

# YouTube description generator

## Inputs needed
Ask for these if not provided:
1. Video title
2. Series (Wave / Move / Land / Towns / Work Smarter)
3. Town(s) featured (if applicable)

## Instructions
1. Read @.claude/rules/seo.md for keyword and description rules
2. Read @.claude/rules/compliance.md and check output before finalizing
3. Read @.claude/rules/voice.md for tone

## Output format — produce all of these

### Title options (3–5 variations)
- Front-load primary keyword
- Include town name where applicable
- 55–65 characters each

### YouTube description
- 200–300 words
- First 2 sentences: plain English summary, primary keyword in first 25 words
- Body: useful context, naturally includes keyword 2–3 more times
- End with standard CTA block from seo.md with correct video slug in UTM

### Tags (10–15)
- Mix broad and hyperlocal per seo.md

### Compliance check
- Confirm: no closed sale prices, no sold amounts, no above/below asking
- Flag anything uncertain with [COMPLIANCE REVIEW NEEDED]

## Example invocation
"yt-description: The Wave Moving East Out of Dallas, Series: Wave, Town: general DFW"

@examples/sample-output.md
