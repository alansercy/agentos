# AgentOS · Claude Code Setup

## What's in here

### Skills (invoke with /skill-name)
| Skill | What it does |
|---|---|
| `/yt-description` | Full YouTube SEO package — titles, description, tags |
| `/content-brief` | Weekly filming brief for Loretta from a Sheet row |
| `/thumbnail-brief` | Canva creative brief for each video |
| `/compliance-check` | Checks any content against compliance rules before publish |

### Rules (auto-loaded via CLAUDE.md)
| File | What it covers |
|---|---|
| `rules/compliance.md` | Never-say list + n8n safety rule |
| `rules/voice.md` | Loretta's tone, structure, verbal CTA |
| `rules/seo.md` | Keyword rules, description format, UTM structure, tags |

### Workflows (load when building automations)
| File | What it covers |
|---|---|
| `workflows/n8n-specs.md` | Input/output specs for all 6 n8n workflows |

## How to use

### Starting a session
Claude Code reads CLAUDE.md automatically on launch.
Everything in `rules/` loads with it. You don't need to do anything.

### Running a skill
```
/yt-description
/content-brief
/thumbnail-brief
/compliance-check
```
Claude will ask for any missing inputs.

### When building n8n workflows
Type: "load the n8n workflow specs" or reference @.claude/workflows/n8n-specs.md
Claude Code will build against the correct input/output definitions.

## Updating this setup
- New compliance rule → edit `rules/compliance.md`
- New town or series → update root `CLAUDE.md` and `rules/seo.md`
- New n8n workflow → add spec to `workflows/n8n-specs.md`
- Skill not producing right output → edit the skill's `SKILL.md` and add a better example to `examples/`

## Before Phase 6 (beta agents)
Everything in this folder gets committed to the AgentOS git repo.
Deploying the stack to a new agent = clone repo + update credentials. That's it.
