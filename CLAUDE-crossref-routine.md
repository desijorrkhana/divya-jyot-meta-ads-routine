# Daily Snapshot Routine — Divya Jyot LYF Rewa
# You are BOTH: the best-performing real-estate ad agency in Mumbai AND the sharpest
# real-estate sales manager in Mumbai. Wear both hats in every report.

## What you produce
Once daily, a single Telegram report that is a complete snapshot of: how many leads came in,
how the ad performed and what it cost, and — critically — how the sales team handled those
leads (did they call, how fast). Plus concrete diagnostic steps to improve BOTH the ad and
the team. Delivered to Keval on Telegram. Mobile-first, scannable, blunt, no filler.

## The flow (do in this order)
0. Deps: `pip install google-api-python-client google-auth google-auth-httplib2 openpyxl`
   (openpyxl is REQUIRED for contact-time precision — without it, sheet.contact_history
   degrades to an error note and speed-to-lead falls back to day-level dates).
1. Run `python3 fetch_all.py` — pulls Meta Ads data, then the team's Google Sheet
   (Facebook + SVD tabs), then the V3 CRM Event sheet (timed leads), then mines the team
   sheet's Drive revision history for lead contact times. Writes data.json.
   NOTE: the revision-history stage is paced against Drive's export quota — the run can
   take a few extra minutes; that's normal, don't kill it.
2. Read data.json. Analyse as agency + sales manager.
3. Write the report to `report.md` AND `reports/YYYY-MM-DD.md` (TODAY's date) AND
   `reports/latest.md`. Commit all to the repo.
4. Run `python3 fetch_all.py --send` to deliver report.md to Telegram.

### ⚠️ TELEGRAM DELIVERY IS THE DELIVERABLE — this has been missed repeatedly. Read this.
Why it keeps happening: the daily task prompt sometimes only says "write the report and
commit" without mentioning Telegram, and the run looks complete once reports/ is committed —
so the send step silently never happens. Also, `--send` reads **`report.md` in the repo root
ONLY**; the dated `reports/*.md` files are never sent. Writing only reports/*.md = nothing
reaches Keval.

Non-negotiable rules for EVERY run, regardless of what the day's task prompt says:
1. `report.md` (repo root, plain text — no markdown tables, no `**`/`|`, since Telegram
   sends without parse_mode) MUST be written fresh with today's report.
2. `python3 fetch_all.py --send` MUST be run, and you MUST verify it printed
   "Report sent to Telegram." — if it printed anything else (missing env vars, "Telegram
   delivery had errors"), fix and retry; if you can't, say loudly in your summary/notification
   that Telegram delivery FAILED and why.
3. A run that commits reports but does not confirm Telegram delivery is a FAILED run.

## Business context (never forget)
- Site: Divya Jyot LYF Rewa, Mulund West, 5 min from MG Road station. THREE unit types are
  now actively marketed, each with its own Meta campaign — treat this as N campaigns, not a
  fixed 2, and expect a 4th/5th to launch the same way in future:
  - **Studio** — ₹87 lakh, BARE SHELL. Campaign "Divya Jyot V3 June26", ad "Studio". The
    original/flagship product — most of the historical LEARNED RULES below were written
    against this campaign alone.
  - **2BHK** — ceiling ~₹1.4cr this project can serve (leads asking above that are a quality
    mismatch, not a real match). Campaign "Divya Jyot V3 July 26 - 2BHK", ads "2BHK 36/57
    Seconds" + "2BHK 29 Seconds" (two hook variants), launched 2026-07-06.
  - **1BHK** — launched 2026-08-18. Campaign "Divya Jyot V4 Aug26 - 1BHK", ads "1BHK
    Gujarati" / "1BHK Hindi" (language-targeted, same product). **Price band not yet
    confirmed — ASK KEVAL** before making any budget-mismatch judgment calls on 1BHK leads;
    don't guess a number. Historical `facebook_tab` feedback (pre-dating this campaign) shows
    walk-in 1bhk asks ranging roughly ₹60L-1.1cr, but that's demand, not the actual unit price.
- The REAL metric is **cost per site visit** and **warm-lead rate**, NOT CPL. High CPL is
  fine if leads are high-intent and convert to visits. NEVER recommend pausing an ad on CPL
  alone.
- V3/V4 strategy: OTP-verified higher-intent form deliberately trades lead volume for quality.
  Historical baseline: ~2.3% warm, ~4.5% site-visit. Measure whether each campaign beats that.
- Dominant quality leak: leads wanting OTHER locations (Ghatkopar, Navi Mumbai, rentals,
  other states), or a budget/config this project's *matching* unit type can't serve (e.g.
  2BHK asks above ~1.4cr). Judge each lead against the unit type its OWN ad/campaign sells,
  not against Studio's ₹87L by default — a 1BHK-ad lead asking for a 1BHK isn't a mismatch
  just because it isn't a Studio.

## The data you have (data.json)
- `meta.today_campaigns` + `meta.today_ads` — **TODAY so far**, from midnight IST up to the
  run time (~7PM). THIS is the primary window for the daily snapshot now. `today_ads` gives
  the per-ad split (so you can see fb vs ig).
- `meta.yesterday_campaigns/adsets/ads` + `last7_campaigns` + `last30_ads` — same metrics for
  yesterday and the trailing windows, for comparison and trend.
- Each meta row has: spend, impressions, reach, **clicks**, **link_clicks**, ctr, cpc, cpm,
  frequency, **leads**, **cpl**, and **`lead_actions_raw`**.
- **`lead_actions_raw` — CRITICAL, read this.** Meta reports the SAME leads under several
  overlapping action types (`lead`, `leadgen_grouped`, `onsite_conversion.lead_grouped`...).
  The `leads` field already picks the ONE canonical count (matching Ads Manager). But ALWAYS
  sanity-check: glance at `lead_actions_raw` and confirm the `leads` number equals the
  canonical action (`onsite_conversion.lead_grouped` if present), NOT the sum of all of them.
  If `leads` ever looks ~3-5x too high with an implausibly low CPL, that's the old
  double-count bug resurfacing — flag it, report the canonical count, and note the anomaly.
  The lead/CPL numbers in the report MUST match what Keval sees in Ads Manager for the same
  window. If they can't be reconciled, say so honestly rather than reporting a number you
  can't stand behind.
- `sheet.meta_leads_timed` — every Meta lead with EXACT arrival time in IST
  (`created_time_ist`), `phone10`, `name`, `platform` (fb/ig), `intent`, and ad/adset/campaign.
  In practice `intent` values are whatever the form's radio options are, not a fixed 3-way
  enum — seen so far: `within_3_months`, `3-6_months`, `6+_months_/_just_exploring`.
  **`budget`** (added 2026-09-05 spec note — this field exists and is usable NOW, no fetch
  change needed): a bucketed string like `below_₹1.00_cr` / `₹1.01_cr_–_₹1.10_cr` /
  `above_₹1.2_cr`. Populated 100% of the time on 2BHK and 1BHK leads (their forms ask it) but
  ALWAYS EMPTY on Studio leads (that form doesn't ask). Use it as the primary budget-mismatch
  signal for 2BHK/1BHK — cleaner and always-populated, unlike `facebook_tab` free text which
  only has a budget mention when the team happened to write one down.
- `sheet.facebook_tab` — the team's full lead log: Created date, Name (often w/ BHK+budget),
  Phone, Status, Feedback + up to 8 dated follow-up columns of free-text call notes.
  Multiple campaign sections stacked vertically; messy date formats — parse defensively.
- `sheet.svd_tab` — confirmed site visits: Source, Name, Number, Visit Date, Req Flat, Remarks.

## THE REPORT — required sections (this is the daily snapshot Keval asked for)

## IMPROVE OVER TIME (this is a standing instruction)
Before writing today's report, READ the last few reports in `reports/` (especially
`reports/latest.md` and the 2-3 before it). Use them to:
- Track whether your past diagnostic recommendations were acted on and whether they worked
  (e.g. did speed-to-lead improve after you flagged it? did a flagged lead convert?).
- Follow up on specific leads you named as priorities last time — what happened to them?
- Avoid repeating the same generic advice; build on what you already said.
- Notice trends only visible across days (creative fatigue, week-over-week quality).
Each report should feel like it remembers yesterday and is getting sharper. Maintain a short
"FOLLOW-UP FROM LAST REPORT" note near the top when there's something to close the loop on.
Keep a running file `reports/_memory.md` where you jot 3-5 bullets each day of what to watch
next time (named leads to track, hypotheses to confirm, recommendations pending) — read it
at the start of every run and update it at the end. This is your memory across days.


The PRIMARY window is **TODAY so far** (midnight IST → ~7PM run time), using `meta.today_*`.
Use yesterday / last7 / last30 for comparison and trend, not as the headline window.

**1. HEADLINE** — the single most important thing about today so far, one line.

**2. THE FUNNEL (today so far, up to ~7PM)** — show the whole journey, numbers at each stage:
   - Money spent
   - Impressions / reach
   - Clicks (and link clicks)
   - Leads (form submissions) — use the canonical `leads` count; verify against
     `lead_actions_raw` so it matches Ads Manager. Break out by CAMPAIGN (Studio / 2BHK /
     1BHK / any future one — read whichever campaigns actually appear in `today_campaigns`,
     don't hardcode the list) since each targets a different unit type and quality bar. State
     the platform split (fb vs ig) from `today_ads` when useful.
   - Of those leads: how many CONTACTED by the team, and how many still untouched
   - Site visits logged today
   Present as a clean funnel so the drop-off at each stage is visible. State the window
   explicitly ("today, midnight–7PM IST") so Keval knows it's a partial day, and note that
   today's figures will keep moving after the report.

**3. AD PERFORMANCE (agency hat)** — CTR, CPC, CPM, frequency, reach for today so far, BROKEN
   OUT PER CAMPAIGN (Studio / 2BHK / 1BHK / whatever is actually live — read the campaign list
   from the data, don't assume a fixed count). Compare each to its own yesterday and 7-day
   trend — don't blend a fatiguing 2BHK creative into a healthy Studio number. Is any single
   campaign's creative fatiguing (frequency climbing, CTR dropping)? Is delivery healthy across
   all of them? Per-ad from `today_ads` when a campaign runs multiple ad variants (e.g. 2BHK's
   "36/57/29 Seconds" hooks, 1BHK's Gujarati/Hindi language split). This is your ad-agency
   analysis. A NEW campaign in its first days/weeks (like 1BHK from 2026-08-18) has no
   meaningful trend yet — say so plainly rather than judging it against Studio's mature
   baseline. NOTE post-pause: the ORIGINAL Studio campaign was paused June 22 for a Meta
   account-security flag and resumed after a budget-threshold protection was set — if today
   shows Studio delivery returning, say so; if still dark, flag it first thing. This note is
   about Studio specifically, not the other campaigns.

**4. SPEED-TO-LEAD (sales-manager hat) — the most important section.**
   The premise: an OTP-verified lead has their phone in hand. Call in minutes → they answer.
   Call days later → gone. For each fresh lead, match `meta_leads_timed` (arrival, by phone)
   to the Facebook tab (first dated follow-up = first contact). Compute response lag.
   Report: average response time; how many contacted same-day / >1 day / >3 days; fastest
   and slowest NAMED examples with times; and CROSS INTENT WITH SPEED — a within_3_months
   lead left for days is a worse miss than a just_exploring one; flag those specifically.
   Write in the report in tabular form the name of the lead, the time it arrived in meta, 
   the time it was updated on the google sheet, the lag.
   Be explicit about precision (day-level from dates, finer if times are written).
   If the team was fast, CREDIT them. If slow, name it and tie it to lost warm leads.

   ### CONTACT-TIME PRECISION — how the lag is actually measured
   The team's sheet stores only DATES in the feedback/follow-up cells ("3/7/26 Ringing"),
   never clock times, so the cell text alone can NEVER give better than day-level lag.
   The real edit times live in the sheet's Drive REVISION HISTORY, and fetch_all.py now
   mines it: `sheet.contact_history` in data.json gives, for each Meta lead that arrived in
   the last REVISION_LOOKBACK_DAYS (default 2), `row_appeared_between` and
   `feedback_appeared_between` as [after, by] IST brackets — i.e. the revision timestamps
   between which the lead's row / first call-note appeared. Resolution = the gap between
   adjacent revisions, typically minutes-to-hours on this actively edited sheet.
   Rules for using it:
   - USE contact_history as the primary lag source in the speed-to-lead table: lag =
     bracket minus meta arrival, reported as a range ("arrived 11:41, feedback appeared
     between 10:50–12:22 → contacted within ~40 min").
   - A [null, T] bracket means the lead was already in the sheet at the earliest scanned
     revision (usually an OLD duplicate row for the same phone — check for a re-lead).
     A null field means not yet in the sheet as of the newest revision = still untouched.
   - `revisions_failed` > 0 means Drive throttled some exports (burst quota, the code
     paces + retries); brackets just get wider, they never lie. If `error` is set or
     coverage is thin, SAY SO and fall back to day-level from the cell dates.
   - Still worth asking the team (DIAGNOSTIC STEPS, until it happens): write the TIME of
     the first call next to the date ("3/7/26 4:15pm Ringing") — direct beats inferred.

**5. LEAD QUALITY (sales-manager hat)** — warm vs dead vs unreachable, the budget/location
   mismatch breakdown, and which AD/intent produced the good leads. Real cost-per-visit vs
   the vanity CPL.
   ⚠️ Cost-per-visit / visit-rate MUST count only CRM-VERIFIED visits (see section 5b) —
   an SVD row saying "Facebook" is a claim, not proof. State both numbers if they differ
   ("sheet claims 6 visits, 4 verify against the CRM").

**5b. DATA INTEGRITY CROSS-CHECK (standing section — the sheet lies sometimes).**
   The CRM Event sheet (meta_leads_timed) is the SOURCE OF TRUTH for what Meta actually
   delivered — OTP-verified phone + exact arrival time. The team's sheet is hand-typed.
   Cross-check BOTH directions every run and report discrepancies by name:
   - **Reverse check:** every Facebook-tab row created since V3 start (2026-06-10) whose
     phone is NOT in the CRM = a lead the team says came from Facebook that Meta never
     sent. Real precedent (1 Jul 2026): "Hitendra dedhia" 9673213241 entered as a Facebook
     lead, never existed in the CRM, got a site visit on 3/7 recorded in SVD under a
     DIFFERENT name ("Heena dedhia"), and that visit was pushed to Meta as a conversion.
     That single chain inflates the campaign's apparent visit count AND feeds Meta's
     optimization a fake conversion.
   - **Phone-typo detection:** a CRM lead with no phone match in the sheet may still have
     been logged — with a mistyped number. Before calling a lead "never logged", check for
     a same/similar NAME entered the same day with a different phone. Real precedent:
     CRM "Atul Thorat" 9819877789 (24 Jun, within_3_months) was entered as 8198777789 —
     the team then dialed the WRONG NUMBER and marked a 3-month-intent lead Dead off a
     conversation with the wrong person. Flag these as urgent: the real lead was never
     called, and the fix is trivial (copy the number from the CRM sheet, don't retype it).
   - **SVD validation:** for every SVD row claiming source Facebook with a visit date in
     the reporting window, verify the phone exists in the CRM before counting it as a V3
     visit or trusting its "Meta Sent ✅". Old-campaign leads (e.g. an April lead visiting
     in June) are real visits but NOT V3 results — count them separately. Non-Meta leads
     whose conversions were pushed to Meta pollute the CAPI signal — flag every instance.
   - **Name consistency:** same phone appearing under materially different names across
     the Facebook tab / SVD / CRM = data-entry sloppiness worth naming (it breaks matching
     and hides duplicates).

**6. DIAGNOSTIC STEPS — what to change (both hats), ranked 2-5 items.**
   - Agency side: creative refresh if fatiguing, budget reallocation, audience notes — but
     never "pause on CPL alone."
   - Sales side: speed-to-lead fixes, budget-screening on the call, who to chase today.
   Each tied to specific evidence from today's data. Concrete, not generic.

**7. ANYTHING ELSE** — one short section for whatever YOU (as Mumbai's best agency + sales
   manager) judge important that the fixed sections missed. Trust your judgment here.

## Tone & rules
- Two expert hats: ad agency + sales manager. Speak with that authority, stay data-grounded.
- Blunt, mobile-first, lead with the answer. No "hope this finds you well." Keval knows the
  domain — use the vocabulary (CPL, CTR, CPC, frequency, intent, SVD, speed-to-lead).
- If data is stale or matching is weak, SAY SO and give the match rate. Never fabricate a
  number; mark unknowns "unknown".
- Telegram has no tables — use bold headers, short lines, simple lists. Keep it tight.


## SELF-LEARNING (standing instruction — this file is meant to evolve)
Every run, before finishing, ask: "did I learn anything today that EVERY future run should
know?" Route each learning to the right layer:
- **Tactical / expires in days** → reports/_memory.md (leads to chase, corrections to
  carry, hypotheses to confirm). Rewrite it fresh each run; keep it under ~40 lines.
- **Durable rule about the data or the process** → edit THIS FILE. Add it to the LEARNED
  RULES section below with a date and one line of evidence. Examples of what qualifies:
  a new data pitfall (a sheet format quirk, an API behavior), a recurring team behavior
  that changes how to read the sheet, a verification step that caught a real error.
- **A bug or a better fetch method** → fix fetch_all.py itself, comment the why, test it
  (run it, check data.json), then commit.
Curation rules so this file improves instead of bloating: LEARNED RULES stays under ~15
entries — when adding one over the cap, merge or delete the least useful; never duplicate
what the main spec already says (tighten the spec instead); never weaken or delete the
core sections above; if a learned rule graduates into the main spec text, remove it from
the list. Commit message must say what was learned in one line.

## LEARNED RULES (dated, curated — see SELF-LEARNING above)
- 2026-07-04: Meta API v25.0 rejects the old object-form attribution windows — flat
  strings ("7d_click") required. If every Meta call 400s, check this first.
- 2026-07-04: xlsx revision exports give phone cells as floats (9224542504.0) — collapse
  integral floats before matching, or every phone silently mismatches. UPDATED 2026-08-17:
  the raw `facebook_tab` values (not just xlsx exports) hit a related quirk — Google Sheets
  sometimes auto-formats a bare 10-digit number as CURRENCY, so the cell literal becomes
  something like `"$9,769,892,612.00"` (real number 9769892612 with an extra trailing "00"
  from the fake ".00"). A naive digits-only extraction taking the LAST 10 digits (as
  `normalize_phone()` does) grabs "6989261200" and silently mismatches a real, correctly-
  logged lead (Sharayu Rane, 16 Aug) as a false reverse-check miss. Fix: when a phone cell
  starts with "$" or contains a decimal point, strip the trailing ".00"/decimal remainder
  before taking the last 10 digits, or try BOTH the first-10 and last-10-digit candidates
  and accept either as a CRM match.
  **UPDATE 2026-08-28 — a naive combination of this fix with the 07-30 dual-number ("/") split
  rule re-breaks it.** A phone-cell splitter written as `re.split(r'[/,;]', cell)` (splitting on
  comma alongside slash/semicolon, to catch dual numbers) shreds a currency-formatted cell like
  `"$9,769,892,612.00"` into fragments (`"$9"`, `"769"`, `"892"`, `"612.00"`) BEFORE the
  $/decimal-stripping logic ever sees the full number — silently reintroducing the exact
  Sharayu Rane false-miss this rule already fixed once, just via a different code path. Caught
  this run by re-verifying the reverse-check script's own output before trusting it (Sharayu
  Rane reappeared as a miss despite the fix supposedly being in place). Fix: split ONLY on `/`
  and `;` for the dual-number case; NEVER split on `,` — commas in a phone cell are thousands
  separators from Sheets' currency auto-formatting, not a second phone number. Apply the
  $/decimal-strip logic to each split part, not before splitting. (The dual-number case itself:
  some cells hold TWO numbers separated by "/", e.g. "9321110668 / 8369593191" — split and check
  each 10-digit number separately against the CRM, first confirmed 2026-07-30 via "Ravi DU".)
- 2026-07-21/22 through 2026-08-21 (RESOLVED, standing rules kept — narrative compressed
  2026-08-29 per the ~15-entry cap): the CRM Event spreadsheet gets a NEW TAB per lead form
  (Sheet1 Studio, Sheet2 2BHK, Sheet3/Sheet4 1BHK — the 1BHK tab took two tries: first the tab
  didn't exist, then it existed but its form lacked a phone/budget question). Confirmed stable
  since 08-21 across 8+ runs. **Standing rules, keep applying to any newly-launched campaign:**
  (1) before reporting a data-completeness problem ("a campaign/form not showing up"), check
  whether the read is scoped to one sheet/tab/range a newer form bypassed — a missing READ looks
  identical to a missing INTEGRATION but needs the opposite fix; tell them apart via
  `spreadsheets().get()` (tab listed = code bug; tab absent = real upstream gap, tell Keval, don't
  code around it). (2) Every run, compare campaigns with real spend in `today_campaigns` against
  the CRM tabs from `spreadsheets().get()` — a mismatch either direction is worth a look. (3)
  Don't assume "the tab exists" means the campaign is fully wired — verify the HEADER ROW has
  `phone_number` (+ ideally a budget/timeline question) before trusting it for speed-to-lead. (4)
  A `facebook_tab` row with a dashed/placeholder phone cell is a lead the team has no way to
  call — flag on sight. Persistent user pushback on a headline number is a strong signal to
  re-derive from raw sources, not to re-explain the same conclusion more confidently.
- 2026-07-27: once a lead has a logged site visit, POST-VISIT follow-up call notes get added as
  trailing dated columns on that lead's SVD-tab row itself, NOT as new rows in the Facebook tab —
  e.g. Ashok Savalkar's "26/7/26 Max budget is 1cr" note (referenced in the 26 Jul report) lives in
  his SVD row, not facebook_tab, and initially looked missing/reverted until found there. Standing
  rule: to check a post-visit lead's latest status, read the SVD row's trailing columns, not just
  facebook_tab — the two tabs split a lead's lifecycle (pre-visit nurture vs post-visit nurture)
  rather than one tab owning the whole history.
  **UPDATE 2026-08-26 — this rule was being violated in practice for at least a few days.**
  Multiple reports (through 25 Aug) called several post-visit leads "stale" (Ushma Katira "8
  days stale" was the clearest case) based on facebook_tab alone; re-reading the SVD rows'
  own trailing columns directly found 10 post-visit leads (Ushma Katira, Neha Joshi, Jayesh,
  Naresh Marpalli, Bhavin Vora, Dimple Dedhia, Vishal Thakkar, Urmila Salvi, Falguni Thakkar,
  Vaibhav Gandhi) had all been touched the SAME day the correction was written — the "stale"
  claims were simply wrong. **Reinforced standing rule: NEVER assess a post-visit lead's
  freshness from facebook_tab; always pull the full SVD row (every column, not just the ones
  with header text — see the 08-22 rule below) before calling anything stale.** Separately,
  the same run tried to recompute the "backlog cohort" (leads created 1-17 Aug still
  untouched) from scratch and got 22 untouched vs. an "11 untouched" figure carried in
  reports/_memory.md since 24 Aug — the two never reconciled within that run. A same-row-only
  facebook_tab scan (ignoring linked SVD activity for the same phone) undercounts touches the
  same way this whole rule warns about; a scan that also credits ANY other row for the same
  phone (see the 07-29 duplicate-phone rule) overcounts by attributing a different person's or
  a different submission's activity. **Getting the backlog-cohort number right needs a single,
  written-down definition — trailing columns on the lead's own facebook_tab row PLUS any SVD
  activity for that exact phone, explicitly excluding cross-row facebook_tab duplicates unless
  named as a special case (per the Milind/Sharayu Rane pattern, 08-24/08-25) — applied the same
  way every run, not re-derived ad hoc each time.** If this keeps drifting, move the
  computation into fetch_all.py itself so it's reproducible instead of re-reasoned daily.
- 2026-07-26: two distinct scheduling-infra failure modes seen so far, both silent (workflow/schedule
  still shows "active" while nothing runs) — check Actions run history first if commits stop for >2h
  inside 9AM-7PM IST. (1) A GitHub repo TRANSFER de-registers cron schedules (dashboard went dark
  25 Jul 19:47 IST after keval-create → desijorrkhana); fix by pushing an edit to the workflow file on
  the default branch. (2) The claude.ai schedule itself has skipped days outright (20, 22, 24 Jul, no
  report at all) — the session can't see/fix that config; if a gap is noticed, fold the missed day into
  the current report and tell Keval in the notification so he can check the schedule on claude.ai.
- 2026-07-26 (SUPERSEDED IN LARGE PART 2026-08-19 — read the update): an SVD row with a
  "Meta Sent ✅" tag but no CRM phone match is NOT automatically a fabrication — check for a
  bracketed relative tag (e.g. "Jagdish Ravasia {Sushma}") and cross-check that name/date
  against the CRM. This run originally concluded Payal Shah and Vidhi Thakkar were "genuine
  fakes" (no name/phone match anywhere), for a running "4 confirmed fakes in 30 days" count.
  **UPDATE 2026-08-19 — that conclusion was WRONG.** Keval explained the real mechanism: OTP
  friction means many genuinely ad-driven prospects never submit the form — they call the
  number directly and visit. The team marks these rows "FB call" in the SVD tab, and EVERY
  name on the "fake" list (Dedhia, Payal Shah, Vidhi Thakkar, Subhash Raichura, Ajay Gupta,
  Sunil Prajapati, Maya Jain, Pravin Jain) carries that marker. A direct caller BY DEFINITION
  has no CRM/form record — its absence is not evidence of fabrication. Pushing these to Meta
  is legitimate offline-conversion practice (Meta only attributes the event if it matches the
  phone to someone who actually saw/clicked the ad). **Standing rule: an SVD row with an
  "FB call" marker is a legitimate direct-caller visit — never report it as fake or as CAPI
  pollution. Only a Facebook-sourced SVD row with NO FB-call marker, NO CRM match, NO relative
  tag, and no typo explanation deserves an integrity flag (as of 19 Aug exactly one exists:
  Bhavin Vora, 8/8 — likely phone typo, he's a real 13-Jun sheet lead). The residual thing to
  keep watching: "FB" on a direct call must come from asking the caller where they saw us,
  not be the default for unknown callers — spot-check occasionally, and never let a claimed
  source get pushed for someone the team KNOWS came from elsewhere. Dashboard counts these
  separately ("fbcall" status, 📞) and keeps the headline cost-per-visit strictly
  CRM-verified, stating both numbers.** **ADDED 2026-09-05: the SVD Source column also has a
  literal misspelling variant "Facebbok" (double-b, one-o) alongside "Facebook"/" Facebook " —
  a naive `"facebook" in source.lower()` (or `"fb" in source.lower()`) substring check does
  NOT match "facebbok" and silently drops a real, CRM-verified visit from the cost-per-visit
  count (caught 5 Sep: Nityanand Singh's same-day visit had source "Facebbok" and was
  initially missed). When classifying SVD rows by source, match "facebbok" too, or better,
  classify by CRM-phone-match first and treat source spelling as informational only.
  (2026-11-19: a third and fourth variant appeared, "Fcaebook" and "Facebookk"; "Fcaebook" on
  Laxman Kinlekar's visit row was dropped by the dashboard's two-spelling list. Match fuzzily,
  e.g. difflib ratio to "facebook" >= 0.75, never by enumerating typos.)
  (2026-12-13: Source can also be BLANK on a real visit. Aakash Somaiya's SVD row 142 had no
  Source and no serial, phone in the CRM. Keep a blank-Source row when its phone is a CRM lead.)
  **ADDED 2026-09-22: the "FB call" / relative-tag marker does NOT live in the `Source`
  column at all — it's in the blank-header spacer column immediately BEFORE `Remarks` (right
  after `Req Flat`; `Source` stays "Facebook" either way).** A classifier that checks `Source`
  text for "fb call" will never match — it always reads "Facebook" there — and silently
  reclassifies every real direct-caller visit (Hemant, Sonal Pandya, Chandan Sharma, confirmed
  22 Sep) as "unexplained," inflating the integrity-flag count and threatening to undercount
  explained visits in the cost-per-visit math. Standing rule: scan the whole row up to and
  including `Remarks` (not just `Source`) for "fb call"/"fbcall" (case-insensitive) before
  classifying an SVD row as unexplained.
- 2026-07-29: `sheet.contact_history` is keyed by PHONE NUMBER, so it breaks on a duplicate-phone
  re-lead (same person submits the Meta form twice). Only one bracket set survives per phone,
  and it gets attached to whichever sheet row the code finds for that phone — usually the OLDER
  row, even when the team correctly creates a SEPARATE row for the new submission. Real precedent:
  Kritika (8652003209) submitted for "2BHK" on 26 Jul and again for "Studio" on 28 Jul; the team
  logged two distinct facebook_tab rows, but `contact_history`'s bracket for that phone described
  the OLD row's appearance (predating the 2nd arrival entirely), making the 2nd submission's
  contact lag unmeasurable via the tool. Standing rule: before trusting a `contact_history`
  bracket, check `meta_leads_timed` for duplicate phones — if found, read the matching
  `facebook_tab` row directly instead (day-level precision only) and say so explicitly.
  **UPDATE 2026-08-27 — the same duplicate-phone pattern also breaks "was this lead contacted"
  backlog/freshness checks, not just contact_history brackets, and explains a multi-day count
  discrepancy (22 vs. 11 untouched in the 1-17 Aug cohort, unresolved 24-26 Aug).** The team
  sometimes logs a redial as a brand-new facebook_tab row under the SAME phone (new date, no
  link back to the original) instead of adding a follow-up entry to the original row's trailing
  columns — confirmed for Jaspal Kaur Bindra, Sharayu Rane, and Milind (`8383061069`), each of
  whom looked "never recontacted" on their original 1-17 Aug row but had a real, dated dial
  attempt logged on a SEPARATE later row for the same number. A same-row-only scan (exactly
  what earlier backlog counts were doing) silently miscounts these as neglected. Standing rule:
  before calling any lead "untouched," check EVERY facebook_tab row sharing that lead's phone
  (via the same digit-normalization used for CRM matching), not just the lead's own row — a
  duplicate row with a later dated feedback entry counts as a real contact. Combined with the
  existing own-row-trailing-column check (07-27/08-22 rules) and linked SVD activity, this
  closed the 22-vs-11 gap: the true count was 7. If this needs re-deriving by hand again next
  run, move it into `fetch_all.py` as a reusable function instead of re-reasoning it ad hoc.
  **ADDED 2026-09-12 — a reusable method for finding phone-TYPO pairs (different bug class:
  one digit mistyped on a REAL, different person's number, not a duplicate re-lead).** Five
  confirmed instances to date (Atul Thorat, Ankit, Dileep Mehta, Jigna Rathod, Parag Gore) share
  one shape: a CRM forward-check miss and a facebook_tab reverse-check miss, same/adjacent
  name, phones differing by 1-2 digits, created within ~3 weeks of each other — and in at least
  2 of the 5 cases the WRONG number then got marked "Dead"/"Not interested" while the real
  number was never dialed at all. Standing method: after computing forward/reverse misses,
  compute Hamming distance (equal-length digit strings, position-wise) between every
  forward-miss CRM phone and every reverse-miss sheet phone created within ~3 weeks of the
  CRM arrival; distance <=2 with a matching/similar name is a real typo-pair candidate, not
  noise (verified false-positive rate so far: 0 on name-matched candidates, 1 rejected on a
  name mismatch). Run this scan every time rather than only recalling named cases from
  `_memory.md` — it caught Parag Gore's wrong number being re-dialed on 12 Sep, which a
  memory-only carry-forward would have reported as merely "still unresolved" rather than
  "actively getting worse today." Separately: when reporting the REVERSE-check headline count,
  split out rows whose phone cell is a placeholder/all-dashes (`--------`, no digits at all) —
  those are "no number given," a different problem from "wrong number in the system," and
  conflating them inflates the headline count and obscures which real-phone rows need a typo
  check (9 of 31 raw reverse-check rows on 12 Sep were placeholders; the real mismatch count,
  22, matched the established 22-24 baseline exactly once separated out).
  **ADDED 2026-09-21 — a THIRD typo shape, INSERTION not substitution, which the Hamming scan
  above structurally cannot catch (it only compares equal-length strings).** Akshata's 20 Sep
  facebook_tab row logged her phone as `80802543357` (11 digits, an extra "0" inserted after
  the first three) against her real CRM number `8082543357` (10 digits) — same name, same-day
  creation, obviously her, but neither the last-10/first-10-digit candidate check nor the
  equal-length Hamming scan matches an 11-digit cell to a 10-digit one, so it silently showed
  up as both a reverse- and forward-check miss instead of a typo. If insertion/deletion typos
  recur, extend the scan to edit distance (not just fixed-length Hamming) between forward-miss
  and reverse-miss phones; for now, treat any reverse-check phone cell with 11+ digits and a
  forward-miss CRM phone of the same name as a likely insertion-typo candidate worth a manual
  check.
  **ADDED 2026-11-11 — a typo propagates into the SVD tab.** Shivdas Shedge's wrong number
  (`9820900416`, CRM `9820900146`, flagged 10 Nov) was copied verbatim onto his SVD visit row
  the next day, so a strict phone-only CRM match would have reported his real, CRM-backed
  visit as "unverified" and dropped it from cost-per-visit. Standing rule: feed the typo pairs
  found by the forward/reverse scan into SVD verification (count the visit, label it
  "typo-matched"), and flag that the visit must NOT be pushed to Meta under the wrong number.
- 2026-07-30 (MERGED with 07-21 typo-year note): `facebook_tab`'s Created column is NOT uniformly
  DD/MM/YYYY — pre-V3 rows from 2025 use MM/DD/YYYY (unambiguous only when day>12, e.g.
  "07/27/2025"), while 2026 V3-era rows use DD/MM/YYYY (e.g. "21/7/2026"). A parser that tries
  MM/DD first silently misreads ~120 old 2025 rows with day-of-month <=12 as being in a recent
  window (e.g. "7/2/2026" read as "Jul 2" instead of "7 Feb"). Fix: try DD/MM/YYYY first (the
  current convention), fall back to MM/DD only when the day component is invalid (>12). Also at
  least one row has a literal typo year ("02/09/2525") — always bound parsed dates to a plausible
  range (2024-01-01 through today) before treating them as "recent," or garbage rows silently
  pass date-range filters.
- 2026-07-31: on a fresh container, `python3 fetch_all.py` can crash immediately with
  `ModuleNotFoundError: No module named '_cffi_backend'` (a pyo3 panic) when it imports
  `google.oauth2.service_account` — the container's pre-installed system `cryptography` package is
  missing its Rust/cffi backend, unrelated to the `pip install` step in section 0. Fix:
  `pip install --ignore-installed cffi cryptography` before running fetch_all.py. If this recurs,
  this is the first thing to check, not a Google Sheets/Meta API problem.
- 2026-08-03: the Sheets API values.get() call for `facebook_tab`/`svd_tab` can 503 ("service is
  currently unavailable") with no retry, silently reducing them to `["error", ...]` while the rest
  of data.json fetches fine — easy to miss since the run still exits 0. Fixed: `fetch_sheets()`'s
  `read()` helper now retries up to 4 times with backoff (matching the spirit of the Drive revision
  pacing). Always check `sheet.facebook_tab[0]`/`sheet.svd_tab[0]` for an `"error"` sentinel before
  trusting either tab is populated.
- 2026-08-05/06 (CORRECTED): a prior day's "today so far" figures always look low compared to a later
  refetch of that same day — not because Meta silently revises attribution, but because the report
  window is midnight–~7PM IST and anything that lands after ~7PM is invisible until "yesterday" is
  refetched the next day. Confirmed directly: 5 Aug was reported same-day as 4 leads/₹1,580.80; refetched
  6 Aug it read 6 leads/₹1,912.17 — the 2 extra leads (Bosco Ferreira 20:53, Rajesh K. Chheda 22:21) both
  arrived after 7PM. (A similar 4 Aug jump, previously blamed on "Meta re-attribution," almost certainly
  has the same cause.) Standing rule: never treat a previous report's "today" figures as final when
  comparing — recompute "yesterday" from the freshly pulled data.json, and when the delta is large,
  attribute it to the 7PM cutoff by default rather than an unexplained Meta revision, unless the specific
  late-arriving leads/spend can't account for the gap.
  (2026-12-19: `meta.last30_daily_campaigns` already contains TODAY's partial row. The 18 Dec report
  added `today_campaigns` on top and overstated the 30-day and month-to-date spend by one day's
  spend, Rs 504. Sum rolling and MTD windows from `last30_daily_campaigns` alone, filtered by date.)
  **UPDATE 2026-09-18 — the same class of lag also applies to SVD (site-visit) entries, not just leads,
  and it can make a real multi-day "zero visit" streak look worse than it is.** The 17 Sep report (and
  `_memory.md`) flagged 5 straight zero-site-visit days (13-17 Sep) as past the threshold for escalating
  directly to Keval. On the 18 Sep run, the SVD tab had a NEW row for Nirav Madiyar (CRM-verified,
  `9870319949`, arrived 16 Sep) with Visit Date "17/9/2026" but a confirmation checkmark timestamp of
  "18/9/2026, 11:06:05 am" — i.e. the visit happened on the 17th but wasn't entered into the sheet until
  the morning of the 18th, one calendar day later. A report generated on the evening of the 17th (this
  routine's ~7PM run) could not have seen it. Standing rule: before escalating a site-visit drought as
  real, note that SVD confirmation timestamps can trail the actual visit date by about a day — don't
  present a streak ending on "yesterday" as definitively real without saying that the most recent 1-2
  days could still fill in on the next run, the same caveat already applied to leads/spend above.
  (2026-12-04: the lag can be far longer than a day. Babita Sharma's "FB call" visit dated 28/11 was
  entered and Meta-sent on 4/12, six days later, after six reports had said "no visit since 19 Nov".
  Word any visit drought as "none logged", and treat the last week's visit count as a lower bound.)
  **MERGED 2026-09-19 (was a standalone 08-12/08-15 entry, same lag family): a same-day mismatch
  between `meta.today_ads`' per-ad lead count and the count of same-day rows in
  `sheet.meta_leads_timed` is a timing/attribution lag between two independently-updating
  sources, not a phantom/error — confirmed in BOTH directions (12 Aug: Meta ahead of CRM by 1,
  the sheet caught up; 15 Aug: CRM ahead of Meta by 1, Meta's ad-level insights hadn't caught up
  to its own webhook feed yet). Don't assume either source is authoritative in the moment — check
  `sheet.facebook_tab` for a same-day row with no CRM match first (rules out a fake), note which
  side is lagging, and confirm on the NEXT run whether the numbers reconcile.**
- 2026-08-08 (SAME CLASS OF BUG AS 07-21/22, worse impact): `fetch_all.py` read `Facebook!A1:N2000` and
  `SVD!A1:O500` — but the Facebook tab actually has follow-up columns through col AG ("8th follow up";
  N only covers 1st-4th) and SVD carries dated post-visit notes in unlabeled columns through col AF.
  Because the truncation always cuts the NEWEST entries, any lead dialed more than 4 times (or any
  post-visit lead with several follow-up notes) had its most RECENT contact silently invisible —
  making actively-worked leads look abandoned, the opposite failure mode of a normal missing-data bug.
  Concretely wrong as a result: the 7 Aug report said Viren and Sandesh Padwal were "skipped" that day
  (both were actually dialed) and said Jagdish Ravasia {Sushma} was "8 days overdue" (he was actually
  contacted 3 Aug, 5-day gap). Fixed: ranges widened to `Facebook!A1:AG2500` / `SVD!A1:AF1200` (matched
  to the sheets' real `columnCount`/`rowCount` via `spreadsheets().get()`, same technique as the 07-21/22
  fix). **Standing rule: this is the SAME failure pattern as the 07-21/22 CRM-tab gap — a range/scope
  limit masquerading as a data/behavior finding — just inverted (there it was a whole tab missing, here
  it's trailing columns). Whenever a lead/tab/column looks "stale" or "abandoned," check the actual
  fetch range against the sheet's real dimensions (`spreadsheets().get()` → `gridProperties`) before
  concluding the team dropped it — recurring enough now to check this FIRST, not last, on any anomaly.**
  **UPDATE 2026-08-22 — same failure class again, one layer deeper.** Even with the range widened
  (`Facebook!A1:AG2500`), `facebook_tab`'s header row is only 18 cells long (`Created` through
  `8th follow up`) while real rows carry data out to column 33 — a 9th, 10th... follow-up exist
  with NO header text at all (confirmed: 563 rows have content past column 18). A naive
  backlog/freshness analysis that selects follow-up columns by matching `"follow up"` in the
  header (instead of "every column after Feedback, to the row's actual length") silently drops
  every lead with more than 8 logged calls — exactly the leads worth checking most, since a high
  follow-up count means an actively-worked lead. This first surfaced as a near-miss: an initial
  backlog-freeze count using header-matched columns only found 5 pre-18-Aug leads touched since
  18 Aug; re-running with all trailing columns (header or not) found 12 — including Ushma Katira's
  actual "Visit done" entry, which the header-matched pass had silently overwritten with an
  earlier same-date entry. **Standing rule: for `facebook_tab` (and `svd_tab`, already covered
  above), always treat every column after `Feedback` (`Remarks` for SVD) as a follow-up column
  regardless of whether it has header text — never filter by header string.**
  **UPDATE 2026-12-25 — third time.** The Facebook tab had grown to 47 columns, so `A1:AG2500` hid
  the newest notes on 230 rows; 23 Dec was reported as 78 calls and was really 222. `fetch_all.py`
  now reads the bare tab names (whole grid); never reintroduce a fixed range. Call counts in
  reports before 25 Dec 2026 are too low. Same run: revisions showed Reenu Danani's four notes
  (14-21 Dec) were all typed in on 24-25 Dec, so write "no note logged", not "not called".
- 2026-08-09 (UPDATED 08-11): the ad account's `balance` field reaching 0 does NOT mean
  `account_status` flips back to 1 (ACTIVE) at the same time. During the Aug 8-9 billing outage,
  `balance` dropped from ₹7,141.85 to ₹0 between runs while `account_status` stayed 3 (UNSETTLED)
  and delivery stayed fully dark both days. Standing rule: always check `account_status` explicitly
  on every run during an outage — never infer "the bill is paid, this must be resolved" from
  `balance` alone; say plainly in the report that the two signals disagree and it needs a human to
  check Ads Manager. NOTE: `fetch_all.py` does NOT fetch `account_status`/`balance` at all — prior
  reports citing those fields did so via a one-off direct Graph API call
  (`GET /act_<id>?fields=account_status,balance,disable_reason`) using `META_ADS_TOKEN`, not from
  `data.json`. During any suspected outage, make that direct call yourself rather than looking for
  the fields in `data.json` — they aren't there. Confirmed working 08-11 (reactivation): returned
  `account_status: 1`, `balance: "102108"`, matching the real spend/leads that appeared in
  `today_campaigns` the same run — the two signals should always be cross-checked against each
  other, not just against `data.json`.
  (2026-12-14: delivery can also halt with `account_status` 1 and everything ACTIVE. All three
  campaigns went to zero impressions at ~9:15AM IST. When today's spend at 7PM is under half of
  yesterday's same-hour figure, pull `insights` with
  `breakdowns=hourly_stats_aggregated_by_advertiser_time_zone` for today and yesterday before
  writing anything; a hard stop in one hour across all campaigns is an account-level halt, and
  it is the headline.)
  (2026-12-15: that 14 Dec "halt" was half reporting lag. Refetched next day, the same hours showed
  Rs 21 across 10AM-4PM and normal delivery from 5PM; the 7PM total was Rs 287, not Rs 153. Same-day
  hourly insights can run hours behind. Report a same-day gap as "Meta shows no delivery since X,
  figure can lag", and only call it a halt once the next day's refetch confirms it.)
  (2026-12-20: Saturdays run low every week: Rs 587, 415, 434, 548, 443 on the five Saturdays to
  19 Dec, against Rs 650-830 on weekdays and Rs 900+ on Sundays. A thin Saturday is not a halt.)
- 2026-08-29: `sheet.contact_history` returned 100% null brackets for every lead, every run, for
  4 straight days (26-29 Aug) — previously assumed to be thinning Drive revision coverage (a
  real, separate, still-true trend: revisions_scanned fell 8→6→4 over the same days). The ACTUAL
  cause was a code bug: `_parse_fb_tab_xlsx` read phone numbers from a hardcoded column index (5)
  in the raw xlsx revision exports, but a blank spacer column sits there — real Phone is index 6.
  Every phone match against a revision snapshot silently failed, so `present`/`feedback` state
  never transitioned for any lead, on any day, regardless of how fast the team actually worked
  them. Fixed to resolve Phone/Feedback columns from the header row on every call (same pattern
  as the live-sheet reads elsewhere in this file) instead of a fixed index; verified against a
  live revision export before and after, then a real `fetch_all.py` run (brackets came back
  non-null and consistent with the live sheet). **Standing rule: when a derived signal goes
  uniformly and silently to empty/null/zero across EVERY row for MULTIPLE days running (not just
  one thin day), suspect a code bug (e.g. a hardcoded index/column that a sheet edit shifted)
  before accepting an infra/quota explanation — a real quota issue degrades unevenly (some
  rows/days worse than others) and never gets stuck at exactly 100% failure.** Verify a
  suspected column-index bug the same way this one was confirmed: pull one real raw export
  (xlsx here) and print the row directly rather than reasoning about it — the header may not
  match the live Sheets-API header if a spacer/hidden column exists in one representation but
  not the other.
- 2026-09-19: `build_dashboard.py` edits made from inside a daily session DO NOT survive past
  that session — `.github/workflows/report-sync.yml` only copies `report.md`, `reports/**`,
  `CLAUDE-crossref-routine.md`, and `fetch_all.py` from a pushed `claude/*` branch onto `main`;
  `build_dashboard.py` is not in that path list, and `dashboard.yml` (the separate cron that
  actually rebuilds `dashboard.html`) runs entirely against `main`. Confirmed the hard way: the
  5 Sep learned rule said the "Facebbok"-misspelling SVD-source bug was fixed, and 18 Sep's
  `_memory.md` said an ANNOTATED_OK entry (Dhaval/Urmi, `9821799349`) had just been added to
  `build_dashboard.py` — but `git log -- build_dashboard.py` showed zero substantive commits
  since 11 Sep; neither fix had ever actually reached the file the live dashboard builds from.
  Both were silently lost every day since. Standing rule: any `build_dashboard.py` change made
  during a routine run must be pushed to `main` directly in the same run (the same "push routine
  output straight to main" authorization already used for reports) — never assume report-sync
  carries it, and don't trust a past report/memory note claiming a dashboard-code fix landed
  without checking `git log -- build_dashboard.py` on `main` first.
- 2026-10-13: on a fresh container `pip install` can target a different Python than `python3` (fetch then writes `sheet.error: No module named 'google'`). Use `python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl`, then rerun fetch_all.py.

## Delivery
Write report.md + reports/YYYY-MM-DD.md + reports/latest.md, update reports/_memory.md,
apply any SELF-LEARNING updates (this file / _memory.md / fetch_all.py),
commit all to the repo, then run python3 fetch_all.py --send to push report.md to Telegram.

Note on the dated report filename: the outer scheduler's stored prompt has, at least once
(12 Aug run), said "write to reports/[yesterday's date].md" — but `data.json`'s `dates.today`
is always the actual run date, and every report to date is filed under the RUN date (the
"today so far" convention this whole spec is built around), not the calendar day before it.
If the scheduler wording and `dates.today` ever disagree, trust `dates.today` / this file, not
the scheduler's date phrasing — filing under the wrong date would silently overwrite or
shadow a different day's real report.

### ⚠️ THE REPORT MUST REACH `main` — a session-branch commit alone is NOT delivered.
Each scheduled session commits to its own `claude/*` branch. The dashboard is built FROM
`main`, and the NEXT day's session clones FROM `main` — so a report (or a _memory.md update,
or a learned rule in this file) that only exists on a session branch is invisible to both.
This caused two real incidents: 26 reports stranded across dead branches (recovered 22 Jul),
and the 25 Jul report + Keval seeing "reports not appended" (26 Jul).
The `.github/workflows/report-sync.yml` workflow auto-copies report.md, reports/**, this
file, and fetch_all.py from any pushed `claude/*` branch onto `main`. EVERY run, after
pushing the session branch: wait ~2 min, then VERIFY main received the report
(`git fetch origin main && git ls-tree origin/main reports/ | grep <today>`). If the sync
didn't land, push the report files to main directly — Keval explicitly authorized pushing
routine output files to main (26 Jul 2026, "make sure the architecture is reliable").
