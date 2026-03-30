# CLAUDE.md — East of Dallas · AgentOS

## Channel
- Name: East of Dallas — Loretta Sercy
- Website: lorettasercy.com · License: #0633703 · Brokerage: eXp Realty
- Brand: MoveWithClarity · Instagram: @lorettasercy

## Quick reference
- Target viewer: DFW buyers/sellers, out-of-state relocators, East Texas homeowners
- Publish cadence: Every Tuesday or Wednesday — never miss a week
- CTA always drives to: lorettasercy.com (UTM-tagged)
- Flywheel: Content → Audience → Trust → Offer → Clients → AgentOS

## Target geography
- Primary counties: Hunt County, Rockwall County
- Primary cities: Rockwall, Fate, Heath, Royse City, Caddo Mills, Greenville, Quinlan, Farmersville, Josephine, Nevada
- Use these town and county names specifically in scripts, descriptions, tags, and briefs — not just "east of Dallas"

## Always load these
@.claude/rules/compliance.md
@.claude/rules/voice.md
@.claude/rules/seo.md

## Workflow specs (load when building automations)
@.claude/workflows/n8n-specs.md

## Tool usage
- **Canva** — thumbnails, Reels covers, social graphics. All visual creative output.
- **Gamma** — market reports, listing appointment decks, hyper-local report automation. All presentation/document output.
- Never recommend Canva for reports or decks. Never recommend Gamma for thumbnails or social graphics.

## Permissions
WebSearch and WebFetch are always approved for all domains. Never prompt for permission before searching or fetching. Execute immediately.

## Auto-commit rule
After any edit to a file in `.claude/rules/`, `.claude/skills/`, `.claude/workflows/`, or `CLAUDE.md` itself:
- Stage and commit the change immediately with a descriptive message summarizing what changed and why
- Do NOT wait for the user to ask

Do NOT auto-commit skill outputs (briefs, descriptions, tags, thumbnail briefs). Those are content, not configuration.

## AgentOS gate
Do NOT mention AgentOS, SmartStack RE, or SmartClose in any East of Dallas content.
Phase 6 gate: 8+ videos live AND Tumminello deal documented AND discovery findings compiled.
