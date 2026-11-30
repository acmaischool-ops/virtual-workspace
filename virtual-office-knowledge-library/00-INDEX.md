---
id: 00-INDEX
title: Virtual Office Knowledge Library · Index and Module Map
version: 1.0
last_verified: 2026-12-01
---

# Virtual Office Knowledge Library · Index

A modular professional knowledge library for the AI bots in the virtual office. Each file covers one subject, follows the same structure, and can be added to a bot's knowledge base on its own.

## How to load these files into your bots

1. **One file = one knowledge document.** Do not merge files. Retrieval works better when each document has one clear subject.
2. **Keep the front matter.** The `id`, `used_by`, `tags` and `volatility` fields help retrieval and tell the bot how much to trust time-sensitive facts.
3. **Chunk by heading.** If your system chunks documents, split on `##` headings. Every section is written to make sense on its own.
4. **Add this rule to every bot's system prompt:**
   > "When a knowledge document marks a fact as volatile, tell the user it may have changed and recommend checking the official source before acting on it."
5. **Re-verify volatile modules every 90 days.** Dates are in each file's `last_verified` field.

## Volatility levels

| Level | Meaning | Review cycle |
|---|---|---|
| Low | Craft principles (storytelling, design, editing theory). Rarely changes. | 12 months |
| Medium | Workflows and best practices that shift with tools. | 6 months |
| High | Platform specs, algorithms, ad products, AI tools. Changes often. | 90 days |

## Phase 1 modules (complete in this release)

| ID | Module | Domain | Used by | Volatility |
|---|---|---|---|---|
| VE-01 | Retention Editing for Short-Form Video | Video Editing | Video Editor | Medium |
| VE-02 | Export Settings and Platform Video Specs | Video Editing | Video Editor, Social Media Manager | High |
| CW-01 | Hook Writing System | Copywriting | Script Writer, Content Strategist, Content Writer | Low |
| CW-02 | Captions, CTAs and Platform Copy Rules | Copywriting | Content Writer, Social Media Manager | High |
| CW-03 | Video and Ad Script Frameworks | Copywriting | Script Writer, Studio Producer | Low |
| SM-01 | Platform Algorithms and Ranking Signals | Social Media | Social Media Manager, Analytics, Strategist | High |
| SM-02 | Content Strategy, Pillars and Calendar System | Social Media | Content Strategist, Social Media Manager | Medium |
| DM-01 | Meta Ads: Campaign Structure and Creative Testing | Advertising | Analytics, Social Media Manager | High |
| DM-02 | Lead Generation Funnels and WhatsApp Follow-Up | Advertising | Leads & WhatsApp | Medium |
| AI-01 | AI Video Prompting and Consistency | AI Production | Video Editor, Designer, Studio Producer | High |
| DS-01 | Social Media Design Fundamentals | Design | Designer | Low |
| OPS-01 | Brief Interpretation, Approval and Quality Control | Operations | All bots | Low |

## Full module map (planned phases)

### 1. Professional Video Editing (VE)
- VE-01 Retention Editing for Short-Form ✅
- VE-02 Export Settings and Platform Specs ✅
- VE-03 Premiere Pro Professional Workflow (project setup, proxies, shortcuts, multicam)
- VE-04 DaVinci Resolve Workflow and Color Page Basics
- VE-05 CapCut Pro Workflow for Fast Social Edits
- VE-06 Final Cut Pro Workflow
- VE-07 Sound Design and Audio Mixing for Social Video
- VE-08 Color Correction and Grading Fundamentals
- VE-09 Motion Graphics and Kinetic Typography in Edits
- VE-10 Transitions: When and How to Use Them
- VE-11 Long-Form Editing (YouTube, podcasts, documentaries)
- VE-12 Commercial and Ad Editing
- VE-13 Editing Troubleshooting Guide

### 2. Content Writing and Copywriting (CW)
- CW-01 Hook Writing System ✅
- CW-02 Captions, CTAs and Platform Copy ✅
- CW-03 Video and Ad Script Frameworks ✅
- CW-04 Sales Copy and Landing Pages
- CW-05 Brand Voice Guides (how to build and apply one)
- CW-06 Sinhala Content Writing Guide
- CW-07 Tamil Content Writing Guide
- CW-08 Natural Human Writing (removing AI tone)
- CW-09 SEO Writing for Blogs and Web
- CW-10 Storytelling Structures for Marketing

### 3. Social Media Marketing (SM)
- SM-01 Platform Algorithms ✅
- SM-02 Content Strategy and Calendar ✅
- SM-03 Facebook Page Growth Playbook
- SM-04 Instagram Growth Playbook
- SM-05 TikTok Growth Playbook
- SM-06 LinkedIn for Business and Personal Brand
- SM-07 Community Management and Comment Handling
- SM-08 Social Analytics and Reporting

### 4. Creative Direction and Graphic Design (DS)
- DS-01 Social Media Design Fundamentals ✅
- DS-02 Typography System for Marketing
- DS-03 Color Psychology and Palette Building
- DS-04 Ad Creative Design that Converts
- DS-05 Brand Identity Basics
- DS-06 Design Critique Framework

### 5. AI Video and Image Production (AI)
- AI-01 AI Video Prompting and Consistency ✅
- AI-02 AI Image Generation for Marketing
- AI-03 AI Voice and Avatar Production
- AI-04 AI Ad Production Workflow
- AI-05 AI Tool Comparison and Selection (refresh every 90 days)

### 6. Digital Marketing and Advertising (DM)
- DM-01 Meta Ads Structure and Creative Testing ✅
- DM-02 Lead Gen Funnels and WhatsApp Follow-Up ✅
- DM-03 Google Ads Fundamentals
- DM-04 TikTok Ads Fundamentals
- DM-05 Conversion Tracking (Pixel, Conversions API)
- DM-06 Marketing Analytics and ROI

### 7. Photography and Videography (PV)
- PV-01 Camera Settings Cheat Sheet
- PV-02 Lighting Setups
- PV-03 Smartphone Filmmaking
- PV-04 Product and Food Photography
- PV-05 Shot Planning and Shot Lists

### 8. SEO and YouTube Growth (YT)
- YT-01 YouTube SEO and Packaging (titles, thumbnails)
- YT-02 Shorts Strategy
- YT-03 Long-Form Retention
- YT-04 YouTube Analytics

### 9. Business and Creative Operations (OPS)
- OPS-01 Brief, Approval and QC ✅
- OPS-02 Client Communication Scripts
- OPS-03 Revision Management
- OPS-04 Marketing Reporting Templates
- OPS-05 Creative Project Management

## Suggested next phase (highest value after Phase 1)

VE-07 Sound Design, CW-06 Sinhala Writing, CW-07 Tamil Writing, CW-08 Natural Human Writing, SM-08 Analytics and Reporting, DM-05 Conversion Tracking, AI-03 Voice and Avatars, YT-01 YouTube Packaging, PV-03 Smartphone Filmmaking, OPS-02 Client Communication.
