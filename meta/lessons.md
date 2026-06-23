---
name: lessons
description: Living record of local SEO observations that diverge from skill file expectations — algo changes, GBP policy shifts, tool behavior discoveries, emerging AI search patterns. Load this when you observe something during a session that contradicts documented guidance or reveals a pattern not captured in the skill files.
metadata:
  version: 1.1.0
  author: Garrett Smith
---

# Local SEO Lessons

Living document. Updated when observed behavior diverges from skill file expectations.

## How This Works

**Agent proposes** a lesson during a session when something unexpected is observed.
**Human approves** in chat.
**Agent writes** the approved lesson here.

Lessons belong here if they are:
- Temporal — true now, may change (algo behavior, enforcement patterns, tool quirks)
- Exception — contradicts general skill file guidance in specific circumstances
- Emerging — new platform or signal behavior not yet in any skill file

Lessons do NOT belong here if they are:
- Already covered in a skill file
- A single data point without corroboration
- General best practice (put it in the relevant skill instead)

## Schema

```
## [DATE] [CATEGORY]: [Short title]
**Trigger:** What situation surfaced this
**Discovery:** What was learned / what changed
**Confidence:** High / Medium / Low
**Scope:** Which skills this affects
**Expires:** [date to re-verify] or "monitor"
```

**Categories:** `ALGO` `GBP_POLICY` `AI_SEARCH` `TOOL` `PATTERN` `WORKFLOW`

---

## Lessons

## 2026-06-22 ALGO: Local weighting shifting from prominence to popularity
**Trigger:** Review of 2026 ranking-factor reporting during a skill audit.
**Discovery:** Google's local algorithm is shifting weight from classic prominence (links, total review count, business tenure) toward popularity/engagement signals — click-through rate, dwell time, calls, direction requests, review velocity/engagement, and post/photo activity. Active profiles now outrank established-but-inactive ones. "Open when the user searches" is reported as roughly a top-5 local pack factor. The same engagement signals also feed AI-generated local answers. This is the unifying thesis the GBP and audit skills should be framed around.
**Confidence:** High (BrightLocal + Whitespark 2026 reporting, multiple corroborating sources)
**Scope:** gbp-optimization, gbp-posts, local-news-posts, local-seo-audit, geogrid-analysis, local-reporting, how-local-search-works
**Expires:** monitor

## 2026-06-22 PATTERN: GBP posts do not move rankings directly; keyword stuffing in posts is dead
**Trigger:** Audit of gbp-posts skill, which framed posts as a keyword-relevance lever.
**Discovery:** Controlled testing (Sterling Sky, 9 weeks, 441 keywords) found zero direct ranking movement from GBP posts. Stuffing service keywords into posts is a debunked tactic. Posts still matter — but via engagement (clicks/calls/CTR), freshness ("looks alive"), surfacing offers/events, and giving AI systems fresh local text to index — not via keywords. Skill guidance to place target keywords in the first 100 characters has been removed.
**Confidence:** High (controlled study, long-standing Sterling Sky finding)
**Scope:** gbp-posts, local-news-posts, e1-gbp-post-drafts
**Expires:** monitor

## 2026-06-22 PATTERN: Geotagging photos has no ranking effect
**Trigger:** gbp-posts Photo Guidelines recommended geo-tagging images.
**Discovery:** Google strips EXIF metadata (including GPS) on upload. A Sterling Sky test across 27 locations found no ranking impact from geotagged photos (some declined), and ex-Google's Joel Headley confirmed no effect. Photos still matter for engagement and AI; geo-tagging them does not. Guidance removed from gbp-posts.
**Confidence:** High
**Scope:** gbp-posts, gbp-optimization
**Expires:** monitor

## 2026-06-22 PATTERN: "Social signals as a ranking factor" is overstated
**Trigger:** gbp-posts asserted social signals are a confirmed local ranking factor.
**Discovery:** Whitespark's 2026 report added social engagement as a measurable factor for the first time, and the SOCi/Google study showed a lift — but the SOCi test group also posted ~60% more than the control, so the study could not isolate social signals from activity/freshness, and SOCi framed it as social signals *may* be a factor. Google's repeated position stands: social signals (likes/shares/comments) are not a direct ranking factor. What is real and actionable: linked, active social content gets indexed, and offers/events posted to linked social can surface on the profile. Reframe from "social is a ranking factor" to "linked + active social + engagement."
**Confidence:** Medium (correlational evidence vs. Google's stated position)
**Scope:** gbp-posts, local-content-strategy, ai-local-search
**Expires:** monitor

## 2026-06-22 AI_SEARCH: Google's first AI-search guide — spam policies apply, citation manipulation warned
**Trigger:** ai-local-search skill recommends chasing mentions/citations/"best of" lists for AI visibility.
**Discovery:** ~May 15, 2026 Google published its first official guide to optimizing for AI search and stated that its search spam policies also apply to AI search features, explicitly warning against manipulating or buying citations for AI search. Earned mentions/citations remain valuable; paid or manipulated placements aimed at AI visibility are now a stated spam risk. The ai-local-search "Brand Mentions and Authority" guidance needs an explicit earned-vs-paid line.
**Confidence:** High (Google Search Central, June 2026 webmaster reporting)
**Scope:** ai-local-search, local-link-building, local-citations
**Expires:** monitor

## 2026-06-22 GBP_POLICY: Maps Q&A being removed, replaced by AI-generated Q&A
**Trigger:** gbp-optimization and ai-local-search recommend populating profile Q&A with real Q&A.
**Discovery:** Google is essentially removing the user-facing Q&A feature within Google Maps in favor of an AI-powered Q&A experience, with several 2026 reports describing AI-generated Q&A gated behind owner review before publishing. "Seed your own Q&A" guidance is becoming stale; shift to ensuring the underlying profile/website data is complete enough for AI-generated answers to be accurate, and review AI-suggested answers before they publish.
**Confidence:** Medium-High (multiple local-SEO sources; feature rollout still in motion)
**Scope:** gbp-optimization, ai-local-search
**Expires:** 2026-12 re-verify

## 2026-06-22 GBP_POLICY: FAQ rich results dropped
**Trigger:** local-schema and ai-local-search recommend FAQ schema, implying rich-result visibility.
**Discovery:** Google dropped FAQ rich results and the associated Search Console feature (confirmed in June 2026 webmaster reporting). FAQ schema can still aid AI parsing of a page, but no longer produces FAQ rich results in the SERP. Skills should keep FAQ schema as an AI-parsing aid while removing any claim of rich-result display.
**Confidence:** High
**Scope:** local-schema, ai-local-search, local-landing-pages
**Expires:** monitor

## 2026-06-22 GBP_POLICY: Native multi-location post scheduling; GBP-in-Gemini blocks agencies
**Trigger:** gbp-posts multi-location guidance assumed API/third-party tools for bulk scheduling.
**Discovery:** In 2026 Google launched native GBP post scheduling and single-post-to-many-locations publishing, reducing the need for third-party schedulers for the baseline case (per-location variants still supported). Separately, the new GBP-in-Gemini assistant (draft posts/replies, summarize feedback) is unavailable to any owner/manager with access to more than one verified Business Profile — which blocks agency and multi-location use. Do not route agency/multi-location post workflows through GBP-in-Gemini.
**Confidence:** High
**Scope:** gbp-posts, local-news-posts, multi-location-seo, gbp-api-automation
**Expires:** monitor

## 2026-06-22 GBP_POLICY: Business Chat / messaging shutting down
**Trigger:** Profile-completeness guidance may still treat GBP messaging as a live channel.
**Discovery:** Google is ending Business Profile chat — no new conversations after July 15, 2026 and chat fully off by July 31, 2026 — with WhatsApp linking positioned as the replacement contact path. Stop recommending GBP messaging setup; recommend WhatsApp/alternative contact and ensure call/website CTAs are strong.
**Confidence:** High
**Scope:** gbp-optimization
**Expires:** 2026-08 cleanup (remove once fully sunset)

## 2026-06-22 ALGO: May 2026 core update rewards first-hand POV over commodity content
**Trigger:** Core update rollout May 21–June 2, 2026 during the audit window.
**Discovery:** Google's second core update of 2026 devalued commodity listicle/"best X" content and rewarded point-of-view pieces with first-hand data and experience, consistent with Google's AI-search guidance published days earlier. For local content, this favors genuinely local, experience-grounded service/area pages over thin templated geo-pages. Clean before/after analysis window opened ~June 9, 2026.
**Confidence:** High (Google Search Status Dashboard + broad practitioner reporting)
**Scope:** local-content-strategy, local-content-briefs, local-landing-pages, service-area-seo
**Expires:** monitor
