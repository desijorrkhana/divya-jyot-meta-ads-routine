# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-09 (run, ~7PM IST Wed; filed as 2026-12-09 = run date per spec)
- NEW: Jigar Shah 9892612155 row 2060 (Studio, within 3m, no budget field) arrived 1:13AM, first note Ringing 1:37-4:24PM. Row has no serial no., dated 8/12. Chase 10 Dec.
- Roshani Singh 7666727250 row 2059: first dial ~25-28h after arrival (Busy). Still unreached.
- Suresh Jain 9820274757: 9/12 Busy. Broker name + SVD still open.
- Nandkumar 2009: 9/12 Ringing. Visit lost. Kapil Chheda (fb row 2055 / SVD 71): 9/12 Ringing. Floor-rate still with Keval.
- Day 5 no second call: Ravindra Mane 2038, Dhupesh Jain 2051, Prem Sharma 2025, Vipin Kulkarni 2012. Named them in step 2; check 10 Dec whether they get dialled.
- dishapeer 9820115186 row 2050 (2BHK 1.50, Vashi): "will call before site visit". Over ceiling.
- "Next week" w/o date: Gopal Perumal 2049, Sahil Devulkar 1985 (both Ringing 9/12), Chirag Shukla 1965 (call back Fri 11 Dec). Jyotish SVD 139 callback ~12 Dec.
- Dated notes Dec: 4:55, 5:23, 6:77, 7:1, 8:85, 9:94. Mostly Busy/Ringing. Suggested evening slot + WhatsApp after 2 cut calls.
- 2BHK CTR 2.04% today (yesterday 1.71). Trigger: <2% on Thu 10 Dec -> recommend new hook. Connectivity hook now out-spending 36 Seconds.
- 1BHK CTR 2.27% (week low), CPM 284, Hindi 30d freq 3.2. Watch for fatigue; suggested briefing next 1BHK creative.
- 8 Dec full: Rs 768, 2 leads (nothing after 7PM). 9 Dec at 7PM: Rs 538, 1 lead.
- Rolling 10 Nov-9 Dec: Rs 20,757, 89 leads, 4 verified = Rs 5,189 (4.5%); +Babita = Rs 4,151. Shivdas (11 Nov) leaves window on 11 Dec run -> ~Rs 7,000 w/ 3 verified if no visit. Dec MTD Rs 6,120, 22 leads, 0 visits. Since Laxman 19 Nov: 20 days, Rs 14,559, 59 leads.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 27). SVD 137 Shivdas still 9820900416. Vidyanand SVD 138 no note since 16 Nov.
- Pending with Keval: Kapil floor; 1BHK price band; Suresh broker attribution; budget question on Studio form; time on notes.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 124/126. Malformed: rows 1979, 2011, 2052.
- DASHBOARD FIX STILL NOT ON MAIN: build_dashboard.py matches only "facebook"/"facebbok"; fuzzy fix on branch claude/wizardly-carson-ocsvja.
- Setup: pip install google-api-python-client google-auth google-auth-httplib2 openpyxl worked directly this run (no cffi issue); fetch ~3 min incl revisions. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md.
