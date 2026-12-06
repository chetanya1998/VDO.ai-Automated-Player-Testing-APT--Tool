# Daily Player Health Monitor for MG Accounts — Plan

**Status:** proposal, 6 December 2026. Nothing in this document is built yet.
**Goal:** every night, without anyone starting it, the tool checks the VDO.AI player on a chosen set of MG account websites. Every morning it sends executives a short summary of player health, and engineers get the evidence behind every red or amber item.

> **Assumption:** "MG accounts" means the managed publisher accounts whose sites carry a VDO.AI tag that we are responsible for. If MG means something else (one network, one sales group, one product line), only the account registry in §4 changes. The rest of the plan stays the same.

---

## Contents

1. [What the executive gets each morning](#1-what-the-executive-gets-each-morning)
2. [What we already have and what is missing](#2-what-we-already-have-and-what-is-missing)
3. [Architecture](#3-architecture)
4. [Account registry: what we monitor](#4-account-registry-what-we-monitor)
5. [Choosing URLs each night](#5-choosing-urls-each-night)
6. [The check catalogue: every player check that runs](#6-the-check-catalogue-every-player-check-that-runs)
7. [Nightly schedule and capacity](#7-nightly-schedule-and-capacity)
8. [From raw verdicts to a health score](#8-from-raw-verdicts-to-a-health-score)
9. [The morning summary](#9-the-morning-summary)
10. [Alerts that should not wait for the morning](#10-alerts-that-should-not-wait-for-the-morning)
11. [Edge cases](#11-edge-cases)
12. [Where it runs, and security](#12-where-it-runs-and-security)
13. [Data model additions](#13-data-model-additions)
14. [Operating the monitor](#14-operating-the-monitor)
15. [Delivery phases](#15-delivery-phases)
16. [Decisions needed from you](#16-decisions-needed-from-you)
17. [How we know it works](#17-how-we-know-it-works)

---

## 1. What the executive gets each morning

At **08:00 IST** (configurable) one message goes out by email, plus Slack/Teams if wanted:

- **One headline:** for example, *"Player healthy on 46 of 50 MG accounts. 2 need attention today, 2 could not be checked."*
- **A traffic light per account:** Green / Amber / Red / Grey (Grey = not checked).
- **What changed since yesterday:** new problems, problems fixed, and problems still open, with how many days each has been open.
- **The top 5 issues in plain language,** each with business impact, owner and a link to evidence (screenshots, PDF).
- **A 7-day and 30-day trend** of the portfolio health score.
- **Coverage honesty:** how many accounts, URLs and checks actually ran, and what could not be judged and why.

Engineers get the same run as a detailed technical report: per-URL verdicts, reason codes, evidence timeline and probable causes.

---

## 2. What we already have and what is missing

The repository already contains most of the checking engine. This plan **reuses** it and adds scheduling, aggregation and reporting on top.

| Need | Already in the repo | Gap to close |
|---|---|---|
| Open real publisher pages in Chromium/Chrome | `custom_placement_automation/server/src/services/browser.service.js`, `src/browser/run.ts` | Headless server deployment; Chrome for H.264 ads |
| 23 player cases (TC-1…TC-23) | `src/deep/*` deep engine with `src/rules/*` | Run **without** a script override (live mode). The deep runner already supports an optional `scriptOverride`, so this is a configuration path, not new rules |
| Sticky / floating checks (ST-01…ST-25) | `services/stickyRunner.service.js`, `services/sticky/*` | Run with `stickyCode = 'none'` (live site code), which is already supported |
| Safe frame and ad-refresh checks | `src/deep/extra.ts` | Per-account refresh interval from the registry |
| Placement check (PASS/FAIL/ERROR + reason) | `placementRunner.service.js` | Today it requires an uploaded JS or CSS. It needs a **live observation mode** that uses the publisher's own `vdo.ai.js` (stage 2 of `LOCAL-VALIDATION-PLAN.md`) |
| Job queue, PostgreSQL, restart recovery | `jobQueue.service.js`, `database.service.js` | Per-URL checkpoints and cancellation (listed as pending in stage 2) |
| PDF report per run | `pdfReport.service.js` | A portfolio-level daily PDF |
| Batches | `src/api/batches.ts` | A scheduler that creates the nightly batch without a person |
| — | — | **New:** scheduler, account registry, URL discovery, health scoring, day-over-day diff, summary writer, email/Slack delivery, alerting, self-monitoring |

**Key constraint:** Placement Automation listens only on `127.0.0.1` with no login, and it is not a sandbox. A daily monitor must run on a dedicated always-on machine (§12) in live mode only. **No uploaded code is ever applied in scheduled runs.**

---

## 3. Architecture

```mermaid
flowchart TB
    subgraph Config["Versioned configuration (git)"]
      REG["config/monitor/accounts.json<br/>MG account registry"]
      POL["config/monitor/policy.json<br/>schedule, thresholds, weights"]
    end

    SCHED["Scheduler<br/>(cron / systemd timer, 00:30 IST)"]
    PLAN["Night planner<br/>picks URLs, builds job list,<br/>checks capacity budget"]
    DISC["URL discovery<br/>sitemap · RSS · homepage crawl"]
    Q[("PostgreSQL<br/>monitor_* tables + existing queue")]

    subgraph Workers["Check workers (existing engines, live mode)"]
      W0["L0 reachability probe<br/>(HTTP, TLS, DNS, block page)"]
      W1["Live placement check"]
      W2["Deep test · TC-1…TC-23<br/>+ safe frame + refresh"]
      W3["Sticky checker · ST-01…ST-13<br/>(+ ST-14…25 weekly)"]
    end

    RETRY["Confirmation re-runs<br/>(failures only, 05:00 IST)"]
    AGG["Aggregator<br/>URL → account → portfolio<br/>health score + diff vs yesterday"]
    SUM["Summary writer<br/>executive + technical"]
    OUT["Delivery<br/>email · Slack/Teams · dashboard · PDF"]
    ALERT["Immediate alerts<br/>(P1 only)"]
    WATCH["Dead-man switch<br/>'no report by 08:15' alert"]

    SCHED --> PLAN
    REG --> PLAN
    POL --> PLAN
    DISC --> PLAN
    PLAN --> Q --> W0 --> W1 & W2 & W3
    W1 & W2 & W3 --> Q
    Q --> RETRY --> Q
    Q --> AGG --> SUM --> OUT
    AGG --> ALERT
    OUT -.-> WATCH
```

**Order of work for one URL:** L0 reachability first. If the page is down or blocked, the URL stops there and is marked *Not checked*, not *Failed*. Then the live placement check, the deep test and the sticky checker, each in a fresh browser context so one cannot pollute the next.

**Why a separate planner and aggregator:** the existing engines judge one URL. The monitor's own logic (sampling, retries, scoring, diffs, wording) stays outside them, so engine changes and monitor changes do not break each other.

---

## 4. Account registry: what we monitor

`config/monitor/accounts.json` is reviewed in pull requests like any other config, so every change to what is monitored has an author and a date.

```json
{
  "schemaVersion": 1,
  "accounts": [
    {
      "accountId": "mg-0001",
      "name": "Example News",
      "tier": 1,
      "active": true,
      "domains": ["examplenews.com", "m.examplenews.com"],
      "tags": [{ "tag": "v1_examplenews", "product": "video-inline", "sticky": true }],
      "urlSources": {
        "pinned": ["https://examplenews.com/", "https://examplenews.com/sports/some-article"],
        "sitemap": "https://examplenews.com/sitemap-news.xml",
        "rss": null,
        "crawlSections": ["/india/", "/sports/"]
      },
      "urlsPerNight": 6,
      "devices": ["desktop-chrome", "mobile-android-emulated"],
      "suites": { "placement": true, "deep": true, "sticky": "core", "stickyAdditionalWeekday": "sun", "refreshIntervalSec": 30 },
      "expected": { "blockedDevices": [], "blockedUrls": [], "consentBanner": "cmp-x", "infiniteScroll": true, "spa": false },
      "geo": "IN",
      "owners": { "adOps": "name", "accountManager": "name", "engineering": "player-team" },
      "maintenance": [{ "from": "2026-12-24", "to": "2026-12-26", "reason": "site migration" }],
      "notes": "Paywall after 3 articles"
    }
  ]
}
```

| Field | Why it matters |
|---|---|
| `tier` | Tier 1 (top revenue) gets more URLs, both devices, and immediate P1 alerts. Tier 3 gets a lighter, rotating sample |
| `tags[].product` | Decides which TC cases apply (D01) |
| `expected.*` | Expected blocks, consent, infinite scroll and SPA. Without them those checks report *Could not judge* instead of guessing (D06) |
| `maintenance` | Suppresses alerts and shows *Paused (maintenance)* in grey, not red |
| `owners` | Every red item in the summary names who acts on it |

A **registry validator** runs in CI and before every night. It checks unique IDs, well-formed domains, that tags match their domain (TC-18 logic), and that owners are present. A broken registry stops that account only, never the whole night.

---

## 5. Choosing URLs each night

Executives care about the pages readers actually see. A fixed URL list goes stale (articles get deleted, homepages change), so each night's list mixes three kinds:

| Kind | Share | Source | Purpose |
|---|---|---|---|
| **Pinned** | about 30% | `urlSources.pinned` | Stable trend line: the same pages every night (homepage, a top section, a known good article) |
| **Fresh** | about 50% | sitemap / news sitemap / RSS, published in the last 48 h | Real current traffic; catches template changes on new articles |
| **Rotating** | about 20% | crawl of `crawlSections`, never repeated within 7 days | Breadth across templates (gallery, live blog, AMP, video page) |

Rules:

- Pick only same-domain URLs (or declared staging domains), using the existing `url-policy.ts` / `domains.js`. Skip login, checkout, PDF and media file links.
- **Template diversity:** group URLs by path pattern and take at most 2 per pattern.
- **Store the exact URL list** for each night, so any morning number can be reproduced.
- If discovery fails (sitemap 404, RSS broken), fall back to pinned URLs and record *"discovery failed"* as a monitor issue, not a player issue.

---

## 6. The check catalogue: every player check that runs

Checks are grouped in layers. A lower layer failing makes the layers above it **Not checked**, not failed, so one root problem does not show up as 30 red items.

### L0 — Can we reach the page? (every URL, every night)

| ID | Check | Result if it fails |
|---|---|---|
| L0-1 | DNS resolves, TLS valid, certificate not expiring within 14 days | Site issue, not player. Certificate expiry is an Amber warning to the account manager |
| L0-2 | HTTP status 200 after redirects; redirect chain ≤ 5; final URL on an allowed domain | `page_unreachable` / `redirected_off_domain` |
| L0-3 | Not a bot wall (403/429/503, captcha, Cloudflare challenge) | `page_blocked` → Grey, not Red |
| L0-4 | Not a soft 404, paywall or interstitial that hides the article | `content_gated` → Grey, with a reason |
| L0-5 | Page loads within the navigation timeout | `timeout` → retried |

### L1 — Is the tag installed correctly?

| ID | Check | Engine |
|---|---|---|
| TC-1 | Correct tag and `vdo.ai.js` present and loaded (HTTP 200) | `rules/integration.ts` |
| TC-3 | Tag loads once: no duplicate scripts or anchors | `rules/integration.ts` |
| TC-13 | Anchor div and script in the intended page location | `rules/integration.ts` |
| TC-18 | Tag belongs to this domain and product | `profile/tag-identity.ts` |
| TC-12 | All dependencies loaded (`vdo.min.js`, player, `ima3.js`, rtb, allowed_url) | `rules/dependencies.ts` |
| TC-19 | One dependency build throughout the page load | `logger/browser-payload.ts` |
| M-1 | **Version drift:** the `vdo.ai.js` build or hash differs from the approved build for this tag | New: compare with registry and yesterday |

### L2 — Did the player form and become visible?

| ID | Check | Engine |
|---|---|---|
| P-1 | Live placement: player wrapper found and visible (`div_not_found`, `wrapper_hidden`) | Placement runner, live mode |
| TC-14 | Player formed correctly; publisher CSS not hiding, clipping or covering it | `rules/layout.ts` |
| TC-8 | Above/below the fold correctly reported; Came In View fires | `rules/viewability.ts` |
| M-2 | Player size and aspect ratio within the product spec | New, from layout evidence |
| M-3 | Layout shift caused by the player (CLS contribution) under the agreed limit | New, Layout Instability API |

### L3 — Is the ad and logger pipeline working?

| ID | Check | Engine |
|---|---|---|
| TC-4 | Logger requests are sent and succeed | `rules/logger-presence.ts` |
| TC-5 | Event journey matches an approved served-ad or no-ad flow | `rules/events.ts` |
| TC-6 | Required events are present | `rules/events.ts` |
| TC-7 | Pageview once per tag; Website Pageview within its limit | `rules/events.ts` |
| TC-9 | Eligible player sends an ad request | `rules/events.ts`, `rules/demand.ts` |
| TC-10 | Where the ad chain stops; viewable impression reached | `rules/demand.ts`, `rules/viewability.ts`, Active View |
| TC-11 | Blocked events and errors only where expected | `rules/blocked.ts` |
| TC-15 | Logger request timing | `rules/timing.ts` |
| TC-17 | Logger tag/domain/URL agree with the page | `rules/articles.ts` |
| TC-20 | Event names and required fields valid | `logger/browser-payload.ts` |
| X-1 | Safe frame used for ad creatives | `deep/extra.ts` |
| X-2 | Ad slot refreshes at the account's interval (30/45/60 s) | `deep/extra.ts` |
| M-4 | **Playback actually happens:** video `currentTime` advances, not stuck on a spinner or black frame | New, in-page probe |
| M-5 | Audio policy: autoplay is muted unless the account says otherwise | New, in-page probe |

### L4 — Sticky / floating behaviour

| ID | Check | Frequency |
|---|---|---|
| ST-01…ST-13 | Core sticky checks: spacing, header/headline overlap, Skip/Close visibility, activation timing, content overlap, viewport, duplicates, footer | Nightly for accounts with `sticky: true` |
| ST-14…ST-25 | Additional checks: consent banner, resizing, zoom, scroll up/down, after close, infinite scroll, SPA | Weekly (one night per account, spread across the week) |
| ST-big | Floating player under 30% of the screen (Better Ads "large sticky") | Nightly; any FAIL is an immediate P1 alert (policy risk) |

### L5 — Articles, devices and performance

| ID | Check | Frequency |
|---|---|---|
| TC-21/22/23 | Logger page URL follows the current article; one loaded/pageview per article; three infinite-scroll/SPA articles | Nightly on accounts with `infiniteScroll` or `spa` |
| TC-16 | Desktop and mobile both behave (Android emulation; real iOS is out of scope, §11) | Nightly |
| TC-2 | `vdo.ai.js` load time within bands (≤500 ms PASS, ≤1000 ms WARN, >1000 ms FAIL, draft D05) | Nightly, reported as a median of the night's samples |
| M-6 | Player-attributable JS errors in the console (filtered from publisher noise) | Nightly |
| M-7 | Page weight and long tasks added by player scripts | Weekly trend only |

### L6 — Compliance and brand safety (weekly)

| ID | Check |
|---|---|
| C-1 | Player does not load ad requests before consent where a CMP is declared (consent string present) |
| C-2 | No player on pages the publisher excluded (`blockedUrls`) |
| C-3 | Better Ads: no large sticky ad, no autoplay with sound |

---

## 7. Nightly schedule and capacity

| Time (IST) | Step |
|---|---|
| 00:15 | Self-check: database, disk, Chrome launch, network egress, registry valid. On failure, alert ops at once |
| 00:30 | Planner: discover URLs, build the night's job list, estimate run time against the budget |
| 00:45–04:45 | Main run, Tier 1 accounts first, so the most important results exist even if the night is cut short |
| 05:00–06:00 | **Confirmation re-runs** of every FAIL/ERROR URL, in a fresh context, 20+ minutes after the first try |
| 06:00–06:30 | Aggregate, score, diff against yesterday, build the PDF |
| 06:30–07:30 | Buffer for overruns. Hard stop at 07:30: unfinished URLs become *Not checked (time)* |
| 07:45 | Summary written; ops sees a preview |
| 08:00 | Summary delivered |
| 08:15 | Dead-man switch: if no summary went out, ops and the executive get a "monitor did not finish" message |

**Capacity rough-cut** (to confirm in the pilot):

```
per URL per device ≈ L0 10 s + placement 60 s + deep 90 s + sticky core 180 s ≈ 5.7 min (worst case)
50 accounts × 6 URLs × 2 devices = 600 URL-device runs ≈ 57 browser-hours
4-hour window → about 14–15 parallel browser contexts
```

So a 50-account portfolio needs **one 16-vCPU / 32 GB machine, or two 8-vCPU machines**, with `MAX_CONCURRENT_JOBS` raised accordingly. Ways to fit a smaller box:

- Tier 3 accounts on alternate nights;
- sticky only on desktop for accounts whose mobile sticky is disabled;
- deep test and sticky on 3 URLs, placement and L0 on all 6.

The planner **must refuse to over-commit:** if the estimate exceeds the window, it drops the lowest-tier rotating URLs first and reports what it dropped.

---

## 8. From raw verdicts to a health score

### 8.1 Normalising verdicts

The engines use different words today. The monitor maps them to one scale:

| Engine verdict | Monitor status | Counts against health? |
|---|---|---|
| PASS | Pass | No |
| WARNING (TC/extra) | Warn | Half weight |
| WARNING (sticky = "could not judge") | Not judged | No (shown in coverage) |
| FAIL | Fail | Yes |
| UNKNOWN / NOT APPLICABLE | Not judged | No |
| ERROR / `page_blocked` / `timeout` | Not checked | No, but lowers *coverage* |

### 8.2 Confirmed failures (anti-flake)

A FAIL becomes **Confirmed** only if:

- the confirmation re-run fails the same check again, **or**
- the same check failed on the same account on the previous night, **or**
- it fails on 2+ URLs of the same account in the same night.

Unconfirmed failures appear as *"Seen once, watching"* in the technical report only. They never reach the executive headline. This is the most important rule for keeping executives' trust.

### 8.3 Severity per check

| Severity | Meaning | Examples |
|---|---|---|
| **Critical** | No player or no revenue possible | TC-1 tag missing, P-1 player not formed, TC-9 no ad request, M-4 no playback, ST-big |
| **Major** | Player works but revenue, UX or policy is hurt | TC-10 no viewable impression, ST-02/03/05/08 overlaps, TC-3 duplicates, X-2 refresh broken, TC-4 logger failing |
| **Minor** | Quality or measurement issue | TC-2 slow load, TC-15 logger timing, TC-20 field names, ST-01 spacing |

### 8.4 Scores

- **URL score** = 100 − Σ(penalties of confirmed failures): Critical 60, Major 20, Minor 5, Warn = half. Floor at 0.
- **Account score** = median of its URL-device scores (the median stops one odd page from dominating). **Any confirmed Critical on any URL caps the account at 49.**
- **Account light:** Green ≥ 85 · Amber 50–84 · Red < 50 · Grey when coverage < 50% (fewer than half the planned URLs were checked).
- **Portfolio score** = average of account scores weighted by tier (Tier 1 ×3, Tier 2 ×2, Tier 3 ×1). Grey accounts are left out and counted separately.

All weights live in `config/monitor/policy.json`, so they can be tuned without code changes. Every summary states the policy version it used.

### 8.5 Day-over-day diff

For each account and check, the issue is classified as **New** (not failing yesterday), **Ongoing** (open for N days), **Resolved** (failing yesterday, passing today with coverage) or **Flapping** (changed state 3+ times in 7 days, which is itself a finding). The issue key is `accountId + checkId + device`, so an issue is tracked across nights even when the sampled URLs change.

---

## 9. The morning summary

### 9.1 Executive email (one screen, no jargon)

```
Subject: Player health 07 Dec — 92/100 (▼2) · 2 accounts need attention

PORTFOLIO          92 / 100   (yesterday 94, 7-day avg 93)
ACCOUNTS           46 Green · 2 Amber · 1 Red · 1 Not checked
CHECKED            588 of 600 page visits (98%) · 50 accounts · desktop + mobile

NEEDS ATTENTION TODAY
1. 🔴 Example News (Tier 1) — Player not showing on mobile article pages since last night.
   Likely cause: site's new article template removed the player's placement div.
   Impact: no video ads on mobile article traffic.  Owner: Ad Ops (A. Name)  [Evidence]
2. 🟠 Sample Daily (Tier 2) — Floating player covers the site menu on desktop (2nd day).
   Owner: Player engineering  [Evidence]

FIXED SINCE YESTERDAY
✔ Demo Times — ad refresh back to every 30 s.

NOT CHECKED
◻ Test Portal — site blocked our checker (Cloudflare). Not a player problem; ops is whitelisting.

Trend (30 days): ▁▂▂▃▃▃▅▅▆▆▇▇▇▇▇▆▇▇▇▇▇▇▇▇▇▇▇▇▆▆
Full report: <dashboard link> · PDF attached
```

Rules for the wording:

- Lead with **business impact** ("no video ads on mobile article traffic"), not check IDs.
- A **likely cause** only when the RCA engine (`src/rca/diagnose.ts`) has evidence for it; otherwise *"cause under investigation"*. Optional AI wording (`src/ai/explain.ts`) may rephrase findings but can never change a verdict or invent a cause.
- Never blame the publisher for **no-fill** (demand) problems; say *"low ad demand"* separately (D13).
- At most 5 items in *Needs attention*; the rest is in the full report.
- If coverage is under 80%, the headline says so first: *"Only 61% of checks ran last night — results are partial."*

### 9.2 Technical report (dashboard + PDF)

- Account × check matrix (heat map), filterable by tier, device and owner.
- For each issue: URLs, screenshots at the failing moment, the evidence timeline, expected vs observed, RCA ranking, first-seen date, and a link to the existing run in Placement Automation.
- Monitor health: run time, URLs dropped, retries, block rate per site, Chrome crashes.
- Export as CSV for Ad Ops trackers.

### 9.3 Delivery

- Email with the PDF attached (SMTP or a provider API). Slack/Teams webhook with the headline and a link.
- Recipients per role in `policy.json`: executives get the summary, owners get their own accounts' details.
- An **archive** of every summary in the database, so "what did we report on 3 Dec?" can always be answered.

---

## 10. Alerts that should not wait for the morning

Only **confirmed Critical on a Tier 1 account** and **policy-risk** findings alert immediately (Slack + email to the owner, not the executive):

- tag or player missing on more than half the account's URLs;
- no ad requests across the account;
- a large sticky ad (Better Ads risk) or autoplay with sound;
- the **same failure on 5+ accounts at once**. That points to a VDO.AI-side regression (CDN, new `vdo.ai.js` build, ad server), so it goes to player engineering as one *platform incident*, not 5 account issues.

Alerts are de-duplicated (one per issue key per 24 h) and suppressed during maintenance windows.

---

## 11. Edge cases

Each edge case below has a defined behaviour. The rule throughout is: **when in doubt, report "Not checked" or "Not judged" with the reason. Never a fake Pass and never a fake Fail.**

### 11.1 Site and network

| # | Edge case | Behaviour |
|---|---|---|
| E1 | Site is down (5xx, DNS failure) at 2 am | Retry at 05:00. Still down → Grey *site unreachable*, owner = account manager. Not a player failure |
| E2 | Bot protection (Cloudflare, Akamai, captcha, 403/429) | `page_blocked` → Grey. Track block rate per site; above 50% for 3 nights → ask the publisher to allow-list the checker IP / user agent |
| E3 | Rate limiting because we hit the site too fast | Max 1 concurrent context per domain, 10 s+ gap between page loads on the same domain, randomised order across accounts |
| E4 | Geo-dependent content (player only in India, or different demand by country) | `geo` per account; run from an egress in that country, or mark geo-dependent checks *Not judged* |
| E5 | Redirect to another domain, AMP page, or mobile subdomain (`m.`) | Follow up to 5 redirects. On an allowed domain → check it. Off-domain → `redirected_off_domain`. AMP pages flagged separately (the player behaves differently) |
| E6 | TLS certificate expired or near expiry | Expired → Grey + alert account manager. Under 14 days → Amber note |
| E7 | Slow site (TTFB > 10 s), timeouts | One retry with a longer timeout. Persistent → *site slow* note; TC-2 timing marked as affected by a slow site, not a player fault |
| E8 | Our own network or proxy fails mid-night | L0 sees many unrelated sites fail at once → mark the night *monitor network incident*, re-run what is possible, and say so in the summary |

### 11.2 Publisher page

| # | Edge case | Behaviour |
|---|---|---|
| E9 | Article deleted (404) or soft 404 ("page not found" with 200) | Drop the URL and replace it from the fresh pool. A pinned URL that 404s → note to update the registry |
| E10 | Paywall, login wall or registration gate | `content_gated` → Grey for that URL; prefer pages known to be free |
| E11 | Consent / cookie banner (CMP) blocks the page or delays the tag | Use the declared CMP's accept action in a controlled way and record that consent was granted. Also run a weekly *no consent* variant to check C-1 |
| E12 | Lazy-loaded player that only appears after scroll | Existing lazy-scroll logic (`SCROLL_STEP_VIEWPORT_RATIO`) runs before judging `div_not_found` |
| E13 | Infinite scroll or SPA article change | TC-21…23 and ST-18/25 handle it; on a site not declared `infiniteScroll`, a detected transition is logged as a registry hint |
| E14 | Site redesign / new template overnight | Shows as a *New* failure across many URLs of one account → grouped into one issue *"template change suspected"* with before/after screenshots |
| E15 | Publisher ad blocker detection / anti-adblock overlay | Detect overlay → `content_gated`; never run the checker with an ad blocker |
| E16 | Interstitial / pop-up / newsletter modal covering the page | Close known modal patterns; if the player is under a modal, report it as ST-08 overlap evidence, not a missing player |
| E17 | Multiple VDO tags on one page (different products) | Every tag in the registry is judged separately; an unknown extra tag → TC-18 finding |
| E18 | Tag present on page but the account is paused or churned | `active: false` in the registry → not checked; if the tag still loads and serves, report *inactive account still serving* to Ad Ops |
| E19 | Live blog or very long pages | Cap scroll depth and page time; mark checks that needed the bottom of the page (ST-13) *Not judged* if not reached |
| E20 | Very short article (player near the end) | ST-23 logic; activation checks become *Not judged* rather than fail |

### 11.3 Player and ads

| # | Edge case | Behaviour |
|---|---|---|
| E21 | **No-fill** (no ad returned) | Not a publisher or player defect. TC-10 says where the chain stopped. Summary shows it under *demand*, not *broken* |
| E22 | Ad plays but content video does not, or the reverse | Treat ad playback and content playback separately (D03). M-4 checks the one the product promises |
| E23 | VPAID / H.264 creatives that Chromium cannot play | Always use real Google Chrome (`BROWSER_CHANNEL=chrome`) on the monitor machine |
| E24 | Autoplay blocked by browser policy | Expected on some devices (`requiredBlockEvents`); only unexpected blocks fail TC-11 |
| E25 | Our checker would generate fake impressions / invalid traffic | Strict caps (at most N page views per account per night). Declare the checker user agent to Ad Ops so its traffic is excluded from billing. **Never click ads or Skip** (sticky already hit-tests without clicking). Agree the policy with demand partners before going live |
| E26 | New `vdo.ai.js` build released during the night | Record the build hash per URL; results before and after the change are compared separately; a build change plus new failures → *possible regression in build X* |
| E27 | VDO.AI CDN / ad server outage | Same failure on many accounts in the same time window → one *platform incident*, not N account Reds |
| E28 | Refresh interval differs per account | Read from the registry; no interval configured → X-2 *Not judged* |
| E29 | Player in a cross-origin iframe (viewability not measurable directly) | Use Active View pingbacks where confirmed (existing TC-10 logic); otherwise *Not judged* |
| E30 | Duplicate players caused by SPA re-initialisation | TC-3 / ST-12 FAIL with evidence of when the second player appeared |

### 11.4 Device and browser

| # | Edge case | Behaviour |
|---|---|---|
| E31 | Real iOS / Safari behaviour | Not covered by Chromium emulation. The summary states *"iOS not verified"*; optional later: weekly run on a cloud real-device service |
| E32 | Different results desktop vs mobile | Reported per device; an account can be Green on desktop and Red on mobile, and the summary says which |
| E33 | Chrome auto-updates and changes behaviour | Pin the Chrome version on the monitor, upgrade on purpose, run a canary night after each upgrade and compare |
| E34 | Headless vs headed differences (some sites detect headless) | Run headed in a virtual display (Xvfb) on the server if block rates differ; record the mode |
| E35 | Zoom, resize and orientation | Covered weekly by ST-19 and ST-24 |

### 11.5 Scheduling and infrastructure

| # | Edge case | Behaviour |
|---|---|---|
| E36 | Night run overruns into the morning | Tier-ordered execution plus a hard stop at 07:30; partial coverage is reported honestly |
| E37 | Machine reboot or crash mid-run | Queued jobs resume (existing recovery). Interrupted URLs are re-queued **once** in the confirmation window, never silently replayed twice |
| E38 | Two schedulers start the same night (e.g. after a redeploy) | A night run has a unique key (date + environment); the planner takes a PostgreSQL advisory lock, so a second start exits |
| E39 | Disk fills with screenshots | Retention: full evidence 30 days, summaries forever, failure evidence 90 days. A disk check at 00:15 alerts at 80% |
| E40 | Chrome memory leaks over many pages | Recycle the browser every N contexts; cap per-context memory; kill hung contexts at the per-URL timeout |
| E41 | Time zones and daylight saving | All times stored in UTC; schedule and summary dates in IST (`Asia/Kolkata`, no DST). Accounts in other regions can set a local *traffic peak* hour for an optional second run |
| E42 | Holidays and weekends | Runs every day. The Monday summary includes a *weekend digest* (Sat + Sun issues) so nothing is lost |
| E43 | Email or Slack delivery fails | Retry 3× with backoff, then try the other channel. The dashboard always has the summary. The dead-man switch catches total failure |
| E44 | The monitor itself is broken (no runs, no summary) | Dead-man switch at 08:15; heartbeat to an external uptime service; weekly *synthetic known-bad* account (a fixture page with a broken tag) that **must** come back Red. If it comes back Green, the monitor is wrong |

### 11.6 Data, config and reporting

| # | Edge case | Behaviour |
|---|---|---|
| E45 | Registry typo (wrong tag, wrong domain) | CI validator plus nightly validation; that account is skipped with *config error*, the rest run |
| E46 | New account added mid-day | Picked up at the next 00:30 plan; its first night is labelled *baseline* (no *New* issues shown for day 1) |
| E47 | Account removed | Its history is kept; it disappears from the summary with a one-time *no longer monitored* line |
| E48 | Draft policies (D01–D14 not yet confirmed) | Checks that depend on draft policy appear as *provisional*; they never turn an account Red on their own until the decision is confirmed |
| E49 | Comparing days with different URL samples | Issue keys are account + check + device, not URL; the score uses medians; pinned URLs give a stable baseline |
| E50 | First week (no 7-day history) | Trends show *building history*; diffs start on day 2 |
| E51 | Very large account lists (500+) | The planner rotates Tier 3 across days so each is checked at least twice a week, and the summary shows *last checked* dates |
| E52 | Sensitive data in evidence (tokens, user IDs in URLs) | Existing redaction (`report/export.ts`) applies before storage; the email never contains raw URLs with query strings |

---

## 12. Where it runs, and security

- **One dedicated always-on Linux machine** (VM or Coolify host): Docker, PostgreSQL, real Google Chrome, Xvfb. This follows the repo's Stage 1 → Stage 2 deployment plan (`docs/coolify-self-hosting.md`).
- **Live mode only:** scheduled runs never accept uploaded JavaScript, so the "not a sandbox for untrusted code" risk of Placement Automation does not apply to them.
- The **browser has no credentials** (database, SMTP, Slack). Results pass back through the worker, as in the existing Stage 2 design.
- **Egress:** public internet only. Private, loopback and metadata ranges stay denied (`url-policy.ts`), and `DEEP_ALLOW_PRIVATE_NETWORK=false`.
- **Fixed egress IP and an honest user agent** (`... VDOAI-HealthMonitor/1.0`), so publishers can allow-list it and Ad Ops can filter its traffic from billing.
- **Secrets** (SMTP, Slack webhook, DB) in environment or secret store, never in the registry.
- The **dashboard** for executives is behind login (reuse the APT Validator's team-token auth, or SSO later). The existing Placement Automation stays loopback-only for engineers.

---

## 13. Data model additions

New tables in a `monitor` schema (same PostgreSQL server):

```mermaid
erDiagram
    monitor_nights ||--o{ monitor_url_runs : contains
    monitor_accounts ||--o{ monitor_url_runs : "checked in"
    monitor_url_runs ||--o{ monitor_check_results : produces
    monitor_issues ||--o{ monitor_check_results : "evidenced by"
    monitor_nights ||--o{ monitor_account_scores : scores
    monitor_nights ||--|| monitor_summaries : "reported in"

    monitor_nights {
      date night PK
      text status
      text policy_version
      text registry_commit
      int planned_runs
      int completed_runs
      timestamptz started_at
      timestamptz finished_at
    }
    monitor_url_runs {
      bigint id PK
      date night FK
      text account_id FK
      text url
      text url_kind
      text device
      text engine_run_ref
      text vdo_build_hash
      text outcome
      int attempt
    }
    monitor_check_results {
      bigint id PK
      bigint url_run_id FK
      text check_id
      text status
      text severity
      bool confirmed
      jsonb evidence_ref
    }
    monitor_issues {
      text issue_key PK
      text account_id
      text check_id
      text device
      date first_seen
      date last_seen
      text state
      text owner
    }
    monitor_account_scores {
      date night
      text account_id
      int score
      text light
      numeric coverage
    }
    monitor_summaries {
      date night PK
      text exec_markdown
      text pdf_path
      jsonb delivery_log
    }
```

`engine_run_ref` links to the existing run records (Placement Automation run ID / deep result), so the monitor never duplicates raw evidence.

---

## 14. Operating the monitor

- **Owner:** one QA/Ad Ops person owns the monitor. Engineering owns the engines.
- **Daily (5 minutes, 07:45):** ops checks the preview: coverage, any *monitor incident*, and whether the top items make sense. They can mark a false positive, which then goes into a feedback table used to tune rules.
- **Weekly:** review flapping checks, block rates and false positives; update the registry (pinned URLs, new accounts).
- **Monthly:** recalibrate weights and thresholds against what Ad Ops confirmed as real; review the known-bad fixture results.
- **Runbook entries** (extend `docs/support-runbook.md`): no summary arrived, a whole night is Grey, one account always blocked, sudden Red across many accounts, Chrome upgrade.

---

## 15. Delivery phases

| Phase | Scope | Acceptance |
|---|---|---|
| **P0 · Foundations** (1 week) | Account registry + validator; live-mode placement check (no override); `stickyCode: 'none'` and deep test without override confirmed on 3 real MG sites | 3 sites run end-to-end by hand in live mode with evidence |
| **P1 · Nightly runner** (1–2 weeks) | Scheduler, planner, URL discovery, L0 probe, tier ordering, confirmation re-runs, `monitor_*` tables, hard stop, dead-man switch | 7 consecutive unattended nights on 10 accounts, with no manual restarts |
| **P2 · Scoring + summary** (1 week) | Verdict normalisation, confirmed-failure rule, scores, day-over-day diff, executive email, technical PDF, Slack | Executive receives the summary at 08:00 for 7 days; ops agrees with the top items on at least 6 of 7 days |
| **P3 · Scale + alerts** (1–2 weeks) | All MG accounts, capacity tuning, P1 alerts, platform-incident grouping, known-bad canary, retention | Full portfolio inside the 4-hour window; canary is Red every week |
| **P4 · Hardening** (ongoing) | Weekly ST-14…25 and compliance checks, trends dashboard, false-positive feedback loop, optional real-iOS weekly run, confirm D01–D14 | False-positive rate < 5% of reported issues over 30 days |

---

## 16. Decisions needed from you

1. **Definition and list of MG accounts:** which accounts, their tiers, tags and owners (first version of `accounts.json`).
2. **Summary recipients, time and channel:** email only, or Slack/Teams too? 08:00 IST?
3. **Machine:** a dedicated VM or the planned Coolify host, and which country its egress IP is in.
4. **Traffic policy with Ad Ops and demand partners:** cap on monitor page views per account per night, and how checker traffic is excluded from billing (E25).
5. **Score weights and the Green/Amber/Red cut-offs** (§8): start with the proposed values?
6. **Which checks may turn an account Red while D01–D14 are still drafts** (E48).
7. **Whether publishers should be told** and asked to allow-list the checker (E2).

---

## 17. How we know it works

| Measure | Target |
|---|---|
| Summary delivered by 08:00 | ≥ 99% of days |
| Coverage (planned page visits actually checked) | ≥ 90% nightly |
| Confirmed issues that ops judges real | ≥ 95% |
| Real player outages found by the monitor before a publisher or sales reports them | Tracked monthly, goal ≥ 80% |
| Time from a real breakage to the owner knowing | ≤ 1 morning (≤ 1 h for P1 alerts) |
| Known-bad canary detected | 100% of weeks |
