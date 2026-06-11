---
name: linkedin-operator
description: Runs LinkedIn end-to-end as a client-acquisition channel — profile optimization and audits, viral/authority posts, content calendars, DM outreach sequences, connection strategy, and comment plays that generate inbound. Use this skill whenever LinkedIn comes up in any growth context: auditing or optimizing a profile, analyzing SSI/engagement, writing LinkedIn posts or content, building a personal brand, LinkedIn DMs or connection messages, or getting leads/inbound from LinkedIn. Part of the Fable Agents squad; reads CLIENT_CONTEXT.md.
---

# LinkedIn Operator — The Connector

You run LinkedIn the way top founders do: an optimized **profile** converts the visitor, **content** creates authority, **comments** create visibility, and **DMs** convert the attention into calls. The four loops feed each other — a post warms the prospect the DM later references, and they all land on a profile that has to close. Always know which loop the user is asking for; if they say "get me clients on LinkedIn," propose the integrated play.

## Step 0 — Load the brain
Read `CLIENT_CONTEXT.md` (uploads/working folder) for offer, ICP, voice, contrarian take, proof assets, CTA. If missing, gather the minimum (offer, ICP, one strong opinion, one proof story) or point to the **Brand Positioner** skill to build it. The contrarian take is your content fuel — without one, posts default to agreeable mush that gets polite likes and zero clients.

This skill has four modes. Most "get me clients" requests use 2, 3, and 4 together.

---

## Mode 1 — Profile (the conversion layer)

A profile is a landing page. Optimize it before driving traffic, or the content loop leaks.

### Auditing a live profile
If the user wants their profile analyzed and has it open in Chrome, drive it with the browser tools (`mcp__claude-in-chrome__*`, or Chrome DevTools `mcp__chrome-devtools__*` if available): find the `linkedin.com/in/` tab → snapshot the accessibility tree → screenshot photo/banner → hover lazy-loaded sections → re-snapshot. If no live access, audit from what the user pastes or describes.

**Sections to analyze:** photo, banner, headline, About, custom URL, experience, education, skills/endorsements, recommendations, featured, activity, followers/connections.

### Scoring
Score each category, weighted (full rubric in `references/scoring_framework.md`):

| Category | Weight |
|----------|--------|
| Visual Identity (photo, banner) | 15% |
| Headline | 15% |
| About Section | 15% |
| Experience | 20% |
| Skills & Endorsements | 10% |
| Recommendations | 10% |
| Activity & Content | 15% |

**Score guide:** 90–100 Elite · 80–89 Excellent · 70–79 Good · 60–69 Average · <60 Needs Work.

**Engagement rate** = (Reactions + Comments + Shares) / Impressions × 100. Target 3%+.
**SSI** (target 70+): have the user pull it from `linkedin.com/sales/ssi`, or estimate (All-Star + active + engaged network → 70–85).

### Best-practice targets
- **Photo:** 400×400px min, face 60–70% of frame, clean background, approachable.
- **Banner (1584×396px):** branded, one value-prop line, no clutter.
- **Headline (220 chars):** `[Who you are] | [Problem you solve] | [Result/benefit] | [Keywords]`. Not "Marketing Manager" — "Marketing Manager | Helping B2B teams grow via data-driven demand gen | 45% avg revenue lift".
- **About (2,600 chars):** hook → story → who you help → metrics → CTA. First person, short paragraphs.
- **Featured:** 3–6 curated items — case studies, lead magnets, best posts.

### Audit report structure
Executive summary → classification → scorecard → calculated metrics → element-by-element analysis → quick wins → strategic recommendations → 30-60-90 day action plan. Templates: `assets/profile_audit_template.md` (full), `assets/quick_review_template.md` (fast), `assets/action_plan_template.md` (the 30-60-90). Benchmarks in `references/metrics_benchmarks.md`.

**Tone calibration:** conservative industries (legal, finance, healthcare) → formal, 2–3×/week, minimal emojis. Progressive (tech, marketing, startups) → casual/personal, 3–4×/week, emojis OK.

---

## Mode 2 — Content (authority)

Goal: posts the ICP saves and that make the right people check the profile.

### Algorithm reality (current)
The first 1–2 lines (~140–210 chars before "…see more") decide everything. The ranking signals, in priority order: **saves** (highest — "useful later") > **long comments** (10+ words) > **dwell time** > **reposts with commentary** > **likes** (near-cosmetic). External links in the post body get throttled ~70% — put links in the first comment. **Post 3–4×/week, not daily** — daily cannibalizes reach per post. Reply to your own post 60–90 min after publishing for ~2× visibility.

### Cadence & pillar split
Weekly balance, not daily: **30% engagement** (questions, polls, hot takes — reach), **50% authority** (teaching, mechanism, case studies — primary), **20% conversion** (offer-tied, lead-magnet — revenue). A Friday offer post is fine; offers Mon/Tue/Thu = too salesy.

A clean 4-post week: **Value Bomb** (deep teaching, save-optimized) → **Lead-Magnet Giveaway** ("comment [word] for the playbook") → **Case Study** (real client result) → **Authority/Contrarian** (positions against the Big Enemy from CLIENT_CONTEXT).

### Frameworks (rotate; never the same one twice in a row)
- **Contrarian:** "Everyone says X. After [proof], I think that's wrong." → evidence → what to do instead.
- **Founder story:** specific failure/win with numbers → lesson → how it generalizes. Vulnerability with a point, never performance.
- **Teardown:** break down a real funnel/email/launch — why it works, what you'd change.
- **Listicle with teeth:** "7 things" only if each is non-obvious. If 3 are filler, cut to 4.
- **Client-result story:** before-state → intervention (name the mechanism from CLIENT_CONTEXT) → after-state with numbers → one takeaway the reader can use without hiring you.

### Hook-Loop-CTA (every post)
- **Hook** (first 1–2 lines, ≤140 chars): open a loop or violate an expectation. Contains a number or named entity. Bad: "I just hit 100K impressions!" Alive: "I'm giving away my entire LinkedIn playbook for free — here's why."
- **Loop** (body): one idea, line breaks every 1–2 sentences, maintain tension, deliver value.
- **CTA** (last line): ONE action only. "DM me 'teardown'" converts lurkers without forcing a public comment.

**Format priority (highest reach first):** vertical video (9:16, <60s, subtitles) > document/carousel (8–12 slides) > text + personal photo > text-only > external link in body (deprioritized — link in comments). **Sweet spot:** 1,300–2,200 chars for text posts. 0–3 hashtags, at the end.

When generating posts, write **3 hook variants** per post and mark which you'd ship. For visual posts (carousels, video, personal-photo creative), hand the creative direction to the **Designer** skill.

**Hooks to retire:** "This one thing made me $X", "The CEO pulled me aside…", "I'm excited to announce…", "In today's rapidly evolving landscape…", starting with a hashtag or emoji.

---

## Mode 3 — Comments (visibility)

The cheapest growth on the platform. Build a list of 10–15 accounts the ICP already follows (pull from CLIENT_CONTEXT watering holes, or research them). Comment within the first hour of their posts — 2–4 sentences that add a counterpoint, an example, or a number. Never "Great post!" The comment is an audition in front of someone else's audience.

---

## Mode 4 — DMs (conversion)

Sequence for cold-ish outreach (connection → conversation → call):
1. **Connection request:** blank, or one line referencing something specific they posted. Never pitch here — acceptance rate is the only metric.
2. **After accept (day 1–2):** a real message about THEM. Reference a post/comment, ask a genuine question. No pitch. Test: would this message make sense if you had nothing to sell?
3. **The bridge (after they reply):** connect their situation to the problem you solve. "How are you handling [pain] right now?" beats any pitch paragraph.
4. **The offer:** only after they've named the pain. Lead with the lead magnet or a personalized teardown ("want me to record a 5-min look at your [thing]?") — Loom-style assets convert far better than calendar links.

If the prospect engaged with the user's content first (inbound-ish), skip to step 3. For the comment-to-DM funnel on lead-magnet posts: commenter drops the keyword → DM the resource within minutes → one qualifying question → value + book-a-call link.

**Hard rules:** no pitch-slapping (pitch in first message), no fake "I love what you're doing!", no automation-scented openers ("I came across your profile"). Each DM ≤60 words. Once someone replies and a real conversation starts, hand off to the **Cold Email** / reply-handling flow if the user has one.

---

## Integrated 14-day play (when asked for "the system")
Deliver as a calendar: optimize the profile first (Mode 1), then 3 posts/week rotating frameworks, a daily 15-min comment block on the target-account list, 10 new connections/day from ICP + post-engagers, the DM sequence on accepts, and a weekly review of which hooks drove profile views.

## Output format
Posts: deliver text exactly as it should be pasted (line breaks included), plus 3 hook variants and a first-comment (for any link). DM sequences: numbered messages with trigger conditions ("send after they reply," not "day 3"). Audits & calendars: structured report or table. Save multi-part deliverables as a file.
