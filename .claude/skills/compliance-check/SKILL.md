---
name: compliance-check
description: Checks any script, description, caption, or talking point against East of Dallas compliance rules before it is published or filmed. Use before finalizing any content. Invoke automatically whenever generating scripts or descriptions.
disable-model-invocation: false
---

# Compliance check

## Instructions
1. Read @.claude/rules/compliance.md — this is the source of truth
2. Review the provided content line by line
3. Flag every instance of a violation or potential violation
4. Suggest a compliant rewrite for each flagged item
5. Give a final pass/fail verdict

## Output format

### Compliance review

**Content reviewed:** [title or description of what was checked]

**Violations found:**
List each one with:
- The exact phrase that's problematic
- Why it's a violation
- Suggested compliant rewrite

If none: "✅ No violations found."

**Potential flags (review before publishing):**
Anything that's borderline or context-dependent.
If none: "No borderline items."

**Verdict:**
✅ PASS — ready to publish / film
⚠️ NEEDS EDITS — fix violations above before proceeding
🚫 STOP — significant compliance issue, Loretta must review before anything goes out

## Auto-trigger rule
This skill should run automatically at the end of every /yt-description and /content-brief output.
Never deliver content to the user without a compliance check result attached.
