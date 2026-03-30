# AgentOS Deployment Guide — East of Dallas
**Client:** Loretta Sercy · eXp Realty · License #0633703
**Google account:** loretta.keysandcommunity@gmail.com
**Last updated:** 2026-03-30

---

## Purpose

This is the repeatable setup checklist for deploying Loretta's AgentOS stack from scratch. Follow it top to bottom. Every section notes what's already complete and what still needs to be done physically.

Status legend:
- ✅ Complete
- 🔲 Not yet done — action required

---

## Section 1 — Git Repository

- ✅ Repository initialized at `C:\Users\SecureAI-W11\Projects\agentos`
- ✅ Branch: `master` (working branch); `main` exists as PR target
- ✅ Initial commit: `Initial AgentOS Claude Code setup`
- ✅ All config, rules, skills, and workflow specs committed to repo
- 🔲 Push repo to remote (GitHub or equivalent) for backup and multi-device access
- 🔲 Add remote: `git remote add origin [repo-url]`
- 🔲 Push: `git push -u origin master`

**To deploy to a new machine:**
```
git clone [repo-url]
cd agentos
# Install Claude Code, then open project — CLAUDE.md loads automatically
```

---

## Section 2 — Claude Code Setup

### 2.1 Installation
- 🔲 Install Claude Code CLI on the target machine
- 🔲 Authenticate with Anthropic account
- 🔲 Open project: `claude` from inside `C:\Users\SecureAI-W11\Projects\agentos`

### 2.2 Project configuration — CLAUDE.md
- ✅ `CLAUDE.md` committed to repo root — loads automatically on every session
- ✅ Channel identity, brand, and CTA defined
- ✅ Target geography: Hunt County, Rockwall County + 10 primary cities
- ✅ Tool usage rules: Canva (visual) vs Gamma (documents/decks)
- ✅ Auto-commit rule: any edit to `.claude/rules/`, `.claude/skills/`, `.claude/workflows/`, or `CLAUDE.md` is staged and committed immediately
- ✅ WebSearch and WebFetch auto-approved for all domains (no permission prompts)
- ✅ AgentOS gate documented: do not mention AgentOS/SmartStack RE/SmartClose in East of Dallas content until Phase 6 conditions are met

### 2.3 Project permissions — `.claude/settings.local.json`
- ✅ `WebSearch(*)` — approved, all domains
- ✅ `WebFetch(*)` — approved, all domains
- ✅ `Bash(git add:*)` — approved
- ✅ `Bash(git commit:*)` — approved

### 2.4 Rules (auto-loaded via CLAUDE.md)
- ✅ `.claude/rules/compliance.md` — never-say list, n8n safety rule
- ✅ `.claude/rules/voice.md` — Loretta's tone, script structure, verbal CTA
- ✅ `.claude/rules/seo.md` — keyword rules, description format, UTM structure, tags, target geography for hyperlocal tags

### 2.5 Skills
- ✅ `.claude/skills/yt-description/` — YouTube title options, SEO description, tags, compliance check
- ✅ `.claude/skills/content-brief/` — weekly filming brief with auto web search for stats (TRERC + Census, max 5 searches)
- ✅ `.claude/skills/thumbnail-brief/` — Canva creative brief for thumbnails
- ✅ `.claude/skills/compliance-check/` — checks any script, caption, or talking point before publish

### 2.6 Workflow specs
- ✅ `.claude/workflows/n8n-specs.md` — input/output specs for all 6 n8n workflows; load when building automations

---

## Section 3 — Google Drive Folder Structure

**Account:** loretta.keysandcommunity@gmail.com
**Reference:** `docs/google-drive-system.md`

- 🔲 Create root folder: `East of Dallas`
- 🔲 Create `_INTAKE/` (underscore keeps it top of Drive)
  - 🔲 `_INTAKE/Raw Footage/`
  - 🔲 `_INTAKE/Contracts/`
- 🔲 Create `Content Calendar/`
  - 🔲 Create `East of Dallas Content Calendar.gsheet` (see Section 5 for schema)
- 🔲 Create `Episodes/` (episode subfolders are created by n8n — do not create manually)
- 🔲 Create `Social/`
  - 🔲 `Social/Reels - Ready to Post/`
  - 🔲 `Social/Graphics/`
  - 🔲 `Social/Captions/`
- 🔲 Create `Templates/`
  - 🔲 `Templates/Episode Brief Template.gdoc`
  - 🔲 `Templates/YouTube Description Template.gdoc`
  - 🔲 `Templates/Thumbnail Brief Template.gdoc`
- 🔲 Create `Archive/`

**n8n trigger folders — confirm these exist before connecting workflows:**

| Folder | Triggers |
|--------|---------|
| `_INTAKE/Raw Footage/` | Raw intake → episode folder creation |
| `_INTAKE/Contracts/` | Contract data extraction (workflow 2.6) |
| `Episodes/*/Edited/` | Repurposing → Opus Clip (workflow 2.4) |
| `Social/Reels - Ready to Post/` | Buffer scheduling |

---

## Section 4 — Google OAuth & Drive API

- 🔲 Go to [Google Cloud Console](https://console.cloud.google.com)
- 🔲 Create a new project: `East of Dallas AgentOS`
- 🔲 Enable APIs:
  - Google Drive API
  - Google Sheets API
  - Gmail API
- 🔲 Create OAuth 2.0 credentials (type: Web application)
- 🔲 Add authorized redirect URI for n8n: `https://[your-n8n-instance]/rest/oauth2-credential/callback`
- 🔲 Download client ID and client secret — store securely, do not commit to repo

---

## Section 5 — Google Sheets Content Calendar

**Reference:** `docs/google-drive-content-system.md` for full column schema

- 🔲 Create sheet named `Content Calendar` inside the Drive workbook
- 🔲 Add columns A–Q per schema (Episode #, Title, Series, Pillar, Status, Towns, Talking Points, Film Date, Edit Deadline, Publish Date, YouTube URL, UTM Slug, Brief Doc Link, Description Doc Link, Thumbnail Status, Clips Status, Notes)
- 🔲 Add Status dropdown: `Idea / Brief Ready / Filmed / In Edit / Scheduled / Live`
- 🔲 Add Series dropdown: `Wave / Move / Land / Towns / Work Smarter`
- 🔲 Add Thumbnail Status dropdown: `Not Started / Brief Ready / In Canva / Approved`
- 🔲 Add Clips Status dropdown: `Not Started / Sent to Opus / Ready for Review / Approved / Scheduled`
- 🔲 Create additional sheets: `Series Tracker`, `UTM Log`, `Lead Sources`
- 🔲 Share sheet with n8n service account (or OAuth user) with Editor access

---

## Section 6 — n8n Setup

- 🔲 Deploy n8n instance (self-hosted or cloud)
- 🔲 Create Google credential in n8n:
  - Type: Google OAuth2
  - Paste Client ID and Client Secret from Section 4
  - Authenticate as `loretta.keysandcommunity@gmail.com`
  - Label credential: `Loretta - Google`
- 🔲 Build workflows in order (duplicate before editing — label copies `[DRAFT] workflow name`):

| Priority | Workflow | Trigger |
|----------|----------|---------|
| 1 | 2.5 UTM Slug Generator | New Sheet row |
| 2 | 2.1 Weekly Content Brief | Monday 7:00 AM schedule |
| 3 | 2.2 YouTube Description Generator | Manual / Status change |
| 4 | 2.4 Repurposing Trigger | New file in `Episodes/*/Edited/` |
| 5 | 2.6 Contract Data Extractor | New PDF in `_INTAKE/Contracts/` |
| 6 | 4.6 Hyper-Local Market Report | Weekly schedule (Phase 4) |

- 🔲 Connect Claude API key to n8n for workflows that call Claude (2.1, 2.2, 2.6, 4.6)
- 🔲 Connect Twilio or equivalent SMS provider for Loretta notifications
- 🔲 Connect Opus Clip API for workflow 2.4
- 🔲 Connect Buffer API for Reels scheduling

---

## Section 7 — Verification Checklist

Run these checks after setup to confirm the stack is working end to end.

**Claude Code:**
- [ ] Open project in Claude Code — CLAUDE.md loads without errors
- [ ] Run `/yt-description` — produces titles, description, tags, compliance check
- [ ] Run `/content-brief` — produces brief with sourced stats, no compliance flags
- [ ] Run `/thumbnail-brief` — produces Canva brief referencing correct tool
- [ ] Run `/compliance-check` on a sample script — flags compliance issues correctly
- [ ] Edit a rule file — auto-commit fires without prompting

**Google Drive:**
- [ ] All folders exist under `East of Dallas/`
- [ ] Drop a test file in `_INTAKE/Raw Footage/` — n8n detects it
- [ ] Drop a test PDF in `_INTAKE/Contracts/` — n8n detects it

**n8n:**
- [ ] Workflow 2.1 runs Monday 7AM and creates a brief Doc in the correct episode folder
- [ ] Brief Doc link writes back to Content Calendar Column M
- [ ] Workflow 2.5 generates UTM slug when new row is added
- [ ] Workflow 2.4 triggers when file is dropped in `Episodes/*/Edited/`
- [ ] SMS notification reaches Loretta on workflow triggers

---

## Section 8 — Credentials Inventory

Keep this list updated. Never commit credentials to the repo.

| Service | Type | Where stored | Who owns it |
|---------|------|-------------|-------------|
| Anthropic API key | API key | n8n credential store | AgentOS |
| Google OAuth client ID/secret | OAuth 2.0 | n8n credential store | Google Cloud project |
| Twilio / SMS | API key | n8n credential store | AgentOS |
| Opus Clip | API key | n8n credential store | AgentOS |
| Buffer | OAuth / API key | n8n credential store | Loretta |
| YouTube Data API | OAuth 2.0 | n8n credential store | Loretta |

---

## Deploying to a New Agent (Phase 6+)

1. Clone the repo: `git clone [repo-url]`
2. Install Claude Code, authenticate, open project
3. Create Google Cloud project for the new client, enable APIs
4. Create Drive folder structure per `docs/google-drive-system.md`
5. Build Content Calendar Sheet per `docs/google-drive-content-system.md`
6. Connect n8n credentials for the new client
7. Update `CLAUDE.md` with client-specific channel, geography, and brand details
8. Update `rules/compliance.md`, `rules/voice.md`, `rules/seo.md` for the new client
9. Run verification checklist (Section 7)
