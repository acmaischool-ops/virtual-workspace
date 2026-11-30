---
id: DM-02
title: Lead Generation Funnels and WhatsApp Follow-Up
domain: Digital Marketing and Advertising
used_by: [Leads & WhatsApp, Analytics, Social Media Manager, Content Writer]
tags: [lead gen, lead forms, click to whatsapp, speed to lead, follow-up, crm, qualification]
volatility: medium
last_verified: 2026-12-01
---

# Lead Generation Funnels and WhatsApp Follow-Up

## Overview
Getting a lead is half the job. The other half is contacting, qualifying and converting it fast. In Sri Lanka and the Gulf, WhatsApp is the main conversion channel, so most funnels end in a WhatsApp conversation. This module covers funnel types, form design, speed-to-lead and follow-up scripts.

## Core principles
1. **Speed wins.** Contact rates drop sharply after the first few minutes. Aim to contact every lead within 5–10 minutes during working hours.
2. **Qualify early.** A few smart questions save the sales team hours.
3. **Message match.** The ad, form and first WhatsApp message should repeat the same offer and wording.
4. **Follow up more than once.** Many leads convert on the 2nd to 5th touch.
5. **Measure to the money.** Track cost per qualified lead and cost per conversion, not only cost per lead.

## Funnel types
| Funnel | How it works | Best for | Trade-off |
|---|---|---|---|
| Meta Instant Form | Form opens inside Facebook/Instagram | High volume, low friction | Lower intent, more fake or careless entries |
| Click-to-WhatsApp (CTWA) | Ad opens a WhatsApp chat with a pre-filled message | Conversations, trust, Sri Lanka/Gulf audiences | Needs fast replies, harder to track without API |
| Landing page + form | Ad to website, form or WhatsApp button | Higher intent, more information | More drop-off, needs page speed |
| Messenger / Instagram DM | Ad opens a chat | Engagement-heavy audiences | Similar to CTWA |

## Beginner fundamentals: Instant Form setup
- Choose **"Higher intent"** form type (adds a review step) when lead quality matters more than volume.
- Ask 2–4 qualifying questions as multiple choice (age range, job type, experience, location, budget).
- Use an intro that repeats the offer and a clear thank-you screen with a WhatsApp button or the next step.
- Include a privacy policy link (required).
- Connect leads to a CRM or sheet automatically (Meta integrations, Zapier, Make, n8n) so nobody downloads CSVs by hand.

## Intermediate: speed-to-lead system
1. Lead arrives → instant automated WhatsApp message (template approved through WhatsApp Business API).
2. Lead assigned to an agent automatically (round robin).
3. Agent calls or messages within 5–10 minutes.
4. If no answer: follow-up sequence (below).
5. Outcome recorded in CRM: qualified / not qualified / no answer / converted.

**Follow-up cadence (example)**
| Touch | Timing | Channel |
|---|---|---|
| 1 | 0–5 min | Auto WhatsApp + call |
| 2 | +2 hours | WhatsApp message |
| 3 | Next day | Call |
| 4 | Day 3 | WhatsApp with value (vacancy list, testimonial video) |
| 5 | Day 7 | Final "should I close your file?" message |

## WhatsApp scripts (adapt language and tone)
**First message (English)**
> Hi [Name], thanks for your interest in the [job/offer]. I'm [Agent] from [Company]. Quick question so I can help you faster: which job are you looking for? 1) Construction 2) Driver 3) Hospitality 4) Other

**First message (Sinhala, colloquial)**
> ආයුබෝවන් [Name], [Company] එකෙන් [Agent]. ඔයා [job] ගැන interest කරපු එකට ස්තුතියි. ඉක්මනට help කරන්න, ඔයා බලන්නේ මොන job එකද? 1) Construction 2) Driver 3) Hotel 4) වෙනත්

**First message (Tamil, colloquial)**
> வணக்கம் [Name], நான் [Company]-ல இருந்து [Agent]. [job] பற்றி கேட்டதுக்கு நன்றி. சீக்கிரம் help பண்ண, நீங்க எந்த job பார்க்கிறீங்க? 1) Construction 2) Driver 3) Hotel 4) வேற

**No-response follow-up**
> Hi [Name], just checking in. Interviews for [job] close on [date]. Reply "YES" and I'll send you the details.

(Native speakers should proofread Sinhala and Tamil scripts before use. Use the client's approved contact numbers and offer details only.)

## Advanced techniques
- **Lead scoring:** assign points to answers (e.g. correct age range +2, has passport +3, available within 1 month +2). Call high scores first.
- **Send quality back to Meta:** upload lead outcomes (qualified, converted) through Conversions API for CRM. Meta then optimises for leads like your best ones.
- **WhatsApp Business API rules:** businesses can message freely within the 24-hour customer service window after the user's last message. Outside it, only approved message templates can be sent, and template pricing applies. Check current Meta WhatsApp pricing for your country.
- **CTWA tracking:** use the WhatsApp Business Platform (via a provider such as WATI) to capture ad source data from CTWA conversations.
- **Retargeting:** create audiences of people who opened the form but did not submit, or engaged with WhatsApp but did not convert.

## Professional workflow: daily lead desk
1. Morning: check overnight leads, send first touch to all.
2. Every hour: process new leads within 10 minutes.
3. End of day: update all statuses in CRM.
4. Weekly: report leads, contact rate, qualification rate, conversion rate, cost per qualified lead by ad.

## Templates
**Lead funnel KPI sheet**
| Week | Leads | Contacted % | Qualified % | Converted | CPL | Cost per qualified lead | Top ad |
|---|---|---|---|---|---|---|---|

## Checklist
- [ ] Form questions qualify, not just collect
- [ ] Leads flow automatically to CRM
- [ ] Auto first message within minutes
- [ ] Follow-up cadence defined and assigned
- [ ] Outcomes recorded for every lead
- [ ] Lead quality data sent back to Meta (when possible)

## Common mistakes
- Calling leads the next day.
- Only one contact attempt.
- No qualifying questions (sales team drowning in bad leads).
- Different offer in the ad vs. the WhatsApp message.
- Messaging outside the 24-hour window with non-template messages (blocked by API).
- Spammy broadcast messages that get the number reported or restricted.

## Troubleshooting
| Problem | Fix |
|---|---|
| Many wrong numbers | Use Higher intent form, add a confirmation question |
| Leads say "I didn't apply" | Form too easy to submit by accident. Add review step |
| Low contact rate | Faster first touch, try WhatsApp before calls, call at different times |
| Good leads, few conversions | Sales script or offer issue. Listen to calls, review objections |

## Professional recommendations
- Make speed-to-lead a tracked KPI for the sales team.
- Build objection-handling notes from real conversations and share them weekly.

## Tools and resources
- Meta Lead Ads, WhatsApp Business Platform providers (WATI, 360dialog, Twilio), n8n, Make or Zapier, CRM (Supabase-based custom, HubSpot, Zoho, Google Sheets).

## Sources and references
- Speed-to-lead research: Harvard Business Review, "The Short Life of Online Sales Leads" (2011) and later industry studies on response time.
- WhatsApp Business Platform 24-hour window and templates: Meta for Developers documentation.
- Meta lead form types (More volume / Higher intent): Meta Business Help Centre.
- Advantage+ Leads: see DM-01 sources.

## Last verified
2026-12-01
