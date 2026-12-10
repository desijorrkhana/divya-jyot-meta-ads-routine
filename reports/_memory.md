# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-10 (run, ~7PM IST Thu; filed as 2026-12-10 = run date per spec)
- RE-LEADS (hottest): Rajendra Gajare 9096970403 (row 2054; 1BHK Hindi 6 Dec 1.01-1.10cr within 3m, re-filed Studio 9 Dec 23:02) NOT dialled since re-lead. Amrita Sane 9819271875 (rows 2039 + new 2062; Studio 30 Nov, 1BHK 9 Dec 1.01-1.10, within 3m, "max 1cr w/ parking") 5+ unanswered. Step 1 = WhatsApp-then-call before 11AM Fri. Check 11 Dec.
- New rule proposed to team: re-lead = call within the hour, ahead of redials.
- NEW today: Deepika 9870547615 row 2063 (Studio, 3-6m, IG) 3:00PM, called <1.5h ("Busy right now"). Suneel Kotkar 9220502268 row 2061 (just exploring) called ~16h, cut. Row 2061 serial 890 should be 899.
- Jigar Shah 2060: 10/12 Ringing. Roshani Singh 2059: 10/12 Voicemail. Both still unreached.
- Day 6 no second call, skipped 2 days running despite being named: Ravindra Mane 2038, Dhupesh Jain 2051, Prem Sharma 2025, Vipin Kulkarni 2012. Escalated to Keval (assign a named person).
- Dated notes Dec: 4:55, 5:23, 6:77, 7:1, 8:85, 9:94, 10:5 (as of 7PM; last Drive save 4:32PM). Recheck 10 Dec count on 11 Dec run - if still ~5, the team had a dead day.
- 2BHK TRIGGER HIT: CTR 1.67% (9 Dec full) and 0.93% today; 36 Seconds 0.43% today, 30d freq 3.1. Recommended new hook (parking angle). Check if a new 2BHK ad appears in today_ads.
- 1BHK recovered: CTR 2.59% (9 Dec), 3.97% today. Hindi 30d freq 3.18. Gujarati ~0 spend.
- Pacing: 10 Dec spend at 7PM only Rs 259 (vs 538 at 7PM on 9 Dec). If full-day 10 Dec restates < ~Rs 700, flag delivery.
- 9 Dec full: Rs 738, 4 leads (3 after 7PM). 10 Dec at 7PM: Rs 259, 1 lead.
- Post-visit asks (SVD, 8 Dec): Laxman Kinlekar 7738350847 "439 [sqft] 90 lakhs w/ parking"; Babita Sharma 8850511846 "450+ carpet 1BHK". Plus Kapil 23k/sqft. Flagged to Keval as closest deals + 1BHK price-band input.
- Rolling 11 Nov-10 Dec: Rs 20,461, 90 leads, 4 verified = Rs 5,115 (4.4%); +Babita = Rs 4,092. Shivdas (11 Nov) leaves window on 11 Dec run -> ~Rs 6,800 w/ 3 verified if no visit. Dec MTD Rs 6,579, 26 leads, 0 visits. Since Laxman 19 Nov: 21 days, Rs 15,019, 63 leads.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 28). SVD 137 Shivdas still 9820900416. Jyotish SVD 139 callback ~12 Dec. Chirag Shukla 1965 call back Fri 11 Dec.
- Pending with Keval: Kapil floor; 1BHK price band; Suresh broker attribution; budget question on Studio form; time on notes.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 128/130. Malformed: rows 1979, 2011, 2052.
- DASHBOARD FIX STILL NOT ON MAIN: build_dashboard.py matches only "facebook"/"facebbok"; fuzzy fix on branch claude/wizardly-carson-ocsvja.
- Setup: python3 -m pip install google-api-python-client google-auth google-auth-httplib2 openpyxl worked directly (no cffi issue); fetch ~3 min. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md.
