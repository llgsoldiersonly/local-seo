---
name: e5-local-news-posts
description: Twice-monthly news- and trend-driven GBP post drafting. Sources local news for the location's metro and the business's niche, classifies safe vs. unsafe angles, runs an advertising-compliance gate for regulated verticals, and drafts education-first posts. Held for approval before publishing.
schedule: twice monthly — 1st and 15th, 8 AM
tier: queue (tier 2)
skills: local-news-posts, gbp-posts, localseodata-tool
mcps: LocalSEOData, web search / news source, GBP API (for publishing after approval)
---

# E5: Local News Posts

## Skills
**Primary:** `local-news-posts`, `gbp-posts`, `localseodata-tool`
Load these first. If unavailable, use Fallback Guidance below.

## Fallback Guidance
Use this if skills are unavailable.

**What this task does:**
Turns recent local news and seasonal/topical trends into education-first GBP posts that drive engagement and give AI search fresh local content — without tripping advertising-compliance rules. Posts are not a keyword-ranking lever; their value is engagement, freshness, and AI-readable local content.

**The one rule — trend, not tragedy:**
Use local news to detect a *pattern* (seasonal, policy, or aggregate trend) and write *education* around it. Never build a post around a specific, identifiable, fresh incident or victim. "Wet-weather pileups climb every winter on the 101 — here's what to do if you're hit" is fine. "Injured in Thursday's crash on the 101? Call us" is not — that is solicitation/overreaching territory and gets posts rejected.

**Compliance gate (regulated verticals: legal, medical, financial) — every box must pass, or fix/kill the post:**
- Trend, not a specific fresh incident or named victim.
- No guarantees or specific outcomes (no "compensation you deserve," no promised dollar figures). Process statements OK; result promises not OK.
- No "specialist"/"expert"/"best" without a named certification or sourced objective award. In CA, "Certified Specialist" requires State Bar of California certification.
- Truthful, not misleading (no technically-true-but-misleading framing).
- Results disclaimer attached if any past result/award/testimonial is referenced ("Past results do not guarantee future outcomes").
- On-topic for the business — a news summary is not a post; pivot to the firm's own service.
- Jurisdiction = strictest rule in the business's state. California: CRPC 7.1–7.5 (updated Jan 1, 2026 under SB 37).
- No fabrication (see below).

**Classification — discard anything in the "no" column:** seasonal/weather patterns, policy/law changes, sourced aggregate trends, public-safety education, and general recall guidance are SAFE. Specific fresh incidents, identifiable victims, and commentary on named ongoing investigations/litigation are NOT.

**The four-beat post pattern** (keep keywords and contact details out of the body; CTA button carries the link):
1. Educational hook (first ~80 chars) — the safety/insight angle, not the firm.
2. Local context, generically sourced ("recent reports," "county data") — never invented.
3. The business's relevant help — process, not promise.
4. Soft CTA — "Learn how the claims process works" / "Read our safety guide."

**Anti-fabrication:** never invent stats, dates, dollar figures, case outcomes, quotes, or local facts. If a number isn't in a real source, use a qualitative statement instead. Never misstate the news or the law. Attach the source URL for every factual claim so the approver can verify.

**Sourcing:** local news outlets, Google News (`"{metro}" {risk term}`, last 30–90 days, look for recurring themes not one-offs), and public feeds (DOT/Caltrans advisories, council/zoning agendas, blotter *trends* in aggregate, CPSC/FDA recalls, OSHA citations, weather/seasonal alerts).

**Vertical risk:** legal and medical are YMYL — strictest, default to education. Home services/trades/retail/restaurants are low risk — storm/seasonal/event hooks need only truthfulness.

## Verification
Before executing, confirm:
- [ ] `local-news-posts` skill loaded, or Fallback Guidance read
- [ ] `gbp-posts` skill loaded, or Fallback Guidance read
- [ ] `localseodata-tool` skill loaded, or Fallback Guidance read
- [ ] Location brief exists with business context, services, **governing jurisdiction + required disclaimer**, tone notes
- [ ] Brief records whether this is a regulated vertical (legal/medical/financial)
- [ ] News/web-search source available for the location's metro
- [ ] Prior post drafts in `drafts/` reviewed to avoid repetition
- [ ] Current date noted for seasonal relevance

If the news source is unavailable: fall back to the seasonal calendar and policy/trend angles from brief context, note the data gap in output, and still proceed.
If governing jurisdiction is missing from the brief: ask before drafting any regulated-vertical post — do not guess the jurisdiction.

## Prompt

```
Load skills: local-news-posts, gbp-posts, localseodata-tool
If skills unavailable, read Fallback Guidance in tasks/e5-local-news-posts/TASK.md.

Run verification checklist before proceeding.

You are drafting news- and trend-driven GBP posts for {BUSINESS_NAME} at {LOCATION}.

Read briefs/{brand}/{location}/location.brief.md for business context, services,
governing jurisdiction + required disclaimer, regulated-vertical flag, tone, and
post history in drafts/.

SOURCE: search local news and public feeds for {LOCATION}'s metro + the business's
niche/risk terms over the last 30–90 days. Look for recurring patterns, seasonal
hooks, policy/law changes, and sourced aggregate trends — not one-off incidents.

CLASSIFY each candidate Safe / Unsafe per local-news-posts (or Fallback Guidance).
Discard everything Unsafe (specific fresh incidents, identifiable victims, named
ongoing litigation).

COMPLIANCE GATE: if the brief flags a regulated vertical, run the full checklist
against each surviving candidate. Fix or kill any that fail. Default to the
strictest rule in the governing jurisdiction.

Optionally call LocalSEOData:
- business_profile to confirm current services and description
- keyword_opportunities only to confirm a topic is actually rising locally (NOT to
  insert keywords — posts are not a keyword-ranking lever)

DRAFT 2–4 posts using the four-beat pattern (educational hook → sourced local
context → the firm's relevant help as process not promise → soft CTA). No two posts
open with the same phrase. Vary angle types across the set. Match the business voice.
Attach the SOURCE URL for every factual claim. Apply the required disclaimer where
results/awards/testimonials appear.

Write all posts to briefs/{brand}/{location}/drafts/{TODAY}-local-news-posts.md
per specs/output-schema.md, with each post's classification, sources, and a
compliance-gate pass/fail line.
Set Approval Required to PENDING.
Send Slack approval request per specs/notification-format.md Tier 2 format with a
preview of all posts and their sources. Human approval is mandatory before publish
for regulated verticals.
```

## Output
- `drafts/{date}-local-news-posts.md` — each post with its angle classification, source URLs, and compliance-gate result; held for approval before publishing.
