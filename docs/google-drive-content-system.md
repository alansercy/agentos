# Google Drive Content System — East of Dallas

**Channel:** East of Dallas — Loretta Sercy
**Last updated:** 2026-03-30

---

## Overview

This document defines the complete Google Drive folder structure, content calendar schema, n8n automation touchpoints, and social submission workflow for Loretta's YouTube content operation. Everything in this system is designed to flow from a single source of truth: the Content Calendar Google Sheet.

---

## 1. Google Drive Folder Structure

```
East of Dallas/
│
├── 00 - Templates/
│   ├── Episode Brief Template.gdoc
│   ├── YouTube Description Template.gdoc
│   └── Thumbnail Brief Template.gdoc
│
├── 01 - Content Calendar/
│   └── East of Dallas Content Calendar.gsheet   ← single source of truth
│
├── 02 - Episodes/
│   └── [Series] EP[##] - [Episode Title]/       ← one folder per episode
│       ├── Brief/
│       │   └── [Title] - Filming Brief.gdoc      ← auto-created by n8n 2.1
│       ├── Raw Footage/                          ← Loretta drops files here
│       ├── Edited/                               ← final cut goes here → triggers n8n 2.4
│       ├── Thumbnail/
│       │   └── [Title] - Thumbnail Brief.gdoc
│       └── Clips/                                ← Opus Clip output lands here
│
├── 03 - Social Assets/
│   ├── Reels/                                    ← approved clips ready to post
│   ├── Graphics/                                 ← Canva exports (thumbnails, covers)
│   └── Captions/                                 ← caption copy per platform
│
├── 04 - Leads & CRM/
│   └── (Lofty exports, contact notes — not part of content workflow)
│
└── 05 - Contracts & Docs/
    └── Inbox/                                    ← TREC PDFs dropped here → triggers n8n 2.6
```

**Naming convention for episode folders:**
`[Series] EP[##] - [Episode Title]`
Examples:
- `Wave EP01 - The Wave Moving East Out of Dallas`
- `Towns EP01 - Living in Josephine Texas`
- `Land EP01 - How to Buy Land East of Dallas`

---

## 2. Content Calendar — Google Sheet Schema

**Sheet name:** `Content Calendar`
**One row per episode.**

| Column | Field | Type | Notes |
|--------|-------|------|-------|
| A | Episode # | Text | e.g. `Wave EP01` |
| B | Episode Title | Text | Full working title |
| C | Series | Dropdown | Wave / Move / Land / Towns / Work Smarter |
| D | Pillar | Number | 1–5 |
| E | Status | Dropdown | Idea / Brief Ready / Filmed / In Edit / Scheduled / Live |
| F | Towns Featured | Text | Comma-separated |
| G | Talking Points | Text | Raw notes from Loretta |
| H | Film Date | Date | |
| I | Edit Deadline | Date | |
| J | Publish Date | Date | Target Tuesday or Wednesday |
| K | YouTube URL | URL | Filled after upload |
| L | UTM Slug | Text | e.g. `wave-moving-east-of-dallas` — auto-generated from title |
| M | Brief Doc Link | URL | Auto-filled by n8n 2.1 after brief is created |
| N | Description Doc Link | URL | Auto-filled by n8n 2.2 after description is generated |
| O | Thumbnail Status | Dropdown | Not Started / Brief Ready / In Canva / Approved |
| P | Clips Status | Dropdown | Not Started / Sent to Opus / Ready for Review / Approved / Scheduled |
| Q | Notes | Text | Freeform — compliance flags, production notes |

**Additional sheets in the same workbook:**
- `Series Tracker` — episode count per series, published vs. planned
- `UTM Log` — all slugs and their associated YouTube URLs (for Lofty matching)
- `Lead Sources` — which videos are driving form submissions (pulled from Lofty UTM data)

---

## 3. n8n Automation Touchpoints

Each workflow reads from or writes to the Content Calendar Sheet. Triggers are either schedule-based or Drive file event-based.

### 2.1 — Weekly Content Brief
- **Trigger:** Monday 7:00 AM (schedule)
- **Input:** Next unstarted row in Content Calendar where Film Date is within 14 days
- **Flow:** Read row → Claude generates filming brief (per content-brief skill) → Create Google Doc in `Episodes/[folder]/Brief/` → Write Doc URL to Column M → Update Status to `Brief Ready` → Send Gmail/SMS to Loretta
- **Output:** Brief Doc linked in Sheet, Loretta notified

### 2.2 — YouTube Description Generator
- **Trigger:** Manual (Loretta changes Status to `In Edit`) or called via Claude skill
- **Input:** Columns B, C, F (title, series, towns) + UTM slug from Column L
- **Flow:** Claude generates SEO description (per yt-description skill) → Save to Google Doc in `Episodes/[folder]/` → Write Doc URL to Column N
- **Output:** Description Doc linked in Sheet, ready to paste on upload

### 2.4 — Repurposing Trigger
- **Trigger:** New file lands in `Episodes/[folder]/Edited/`
- **Flow:** Detect new file → Send to Opus Clip API → Monitor for clip completion → Move clips to `Episodes/[folder]/Clips/` → Update Column P to `Ready for Review` → Notify Loretta (Gmail/SMS)
- **Output:** Loretta reviews and approves clips in Drive, then marks approved

### 2.5 — UTM Slug Generator
- **Trigger:** New row added to Content Calendar with a title but no UTM slug
- **Flow:** Derive slug from Episode Title (lowercase, hyphens, strip punctuation) → Write to Column L
- **Output:** Slug available for description generation and Lofty form tracking

### 2.6 — Contract Data Extractor
- **Trigger:** New PDF file lands in `Contracts & Docs/Inbox/`
- **Flow:** Detect file → Claude extracts structured data per n8n-specs.md schema → Output JSON to paired Google Doc → Notify Loretta
- **Output:** Structured contract data doc alongside original PDF

### 4.6 — Hyper-Local Market Report (Phase 4)
- **Trigger:** Weekly schedule (TBD day/time)
- **Flow:** Pull MLS/public stats for Hunt and Rockwall County zip codes → Claude writes 3–4 paragraph narrative (list price and DOM only, compliance-safe) → Gamma builds report → Loretta texts link to top leads
- **Output:** Gamma report link, distributed via Lofty or manual SMS

---

## 4. Social Submission Workflow

This defines how a piece of content moves from filming through YouTube publish and Reels distribution.

```
FILM
 └─ Loretta films on available day (brief from Drive/Gmail)
 └─ Uploads raw footage to Episodes/[folder]/Raw Footage/

EDIT
 └─ Editor (or Loretta) cuts final video
 └─ Drops final cut into Episodes/[folder]/Edited/
 └─ n8n 2.4 triggers automatically → Opus Clip → clips to /Clips/

UPLOAD PREP
 └─ Loretta (or Claude) generates YouTube description via /yt-description
 └─ Description saved to Episodes/[folder]/ Doc
 └─ Thumbnail brief generated via /thumbnail-brief
 └─ Thumbnail built in Canva → exported to 03 - Social Assets/Graphics/
 └─ Status updated to Scheduled in Content Calendar

YOUTUBE UPLOAD
 └─ Upload final video to YouTube
 └─ Paste description from Doc
 └─ Add tags from description output
 └─ Set publish date (Tuesday or Wednesday)
 └─ Write YouTube URL to Column K in Sheet

CLIPS APPROVAL & DISTRIBUTION
 └─ Loretta reviews Opus clips in Episodes/[folder]/Clips/
 └─ Approves 3 clips → moves to 03 - Social Assets/Reels/
 └─ Updates Column P to Approved
 └─ Buffer picks up approved clips → schedules 3 Reels across platforms

LEAD TRACKING
 └─ UTM slug in description links Lofty form submissions back to the video
 └─ UTM Log sheet updated with YouTube URL after upload
 └─ Lead Sources sheet updated as form data flows in from Lofty
```

---

## 5. Build Order

Phase 2 (current):
1. Create Drive folder structure and episode naming convention
2. Build Content Calendar Sheet with all columns
3. Build n8n 2.1 (brief generator) and 2.5 (UTM slug)
4. Build n8n 2.2 (description generator)
5. Build n8n 2.4 (repurposing trigger → Opus Clip)

Phase 4:
6. Build n8n 2.6 (contract extractor)
7. Build n8n 4.3 (listing appointment Gamma brief)
8. Build n8n 4.6 (hyper-local market report)
