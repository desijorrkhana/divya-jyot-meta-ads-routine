# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-08 (run, ~7PM IST Tue; filed as 2026-12-08 = run date per spec)
- NEW WARM: Suresh Jain 9820274757 row 2058 (2BHK 36s, Mulund, below 1.55 cr, 3-6m) "already visited with broker", NOT in SVD. Ask broker name; if visit logged, Source must name broker, not Facebook (CAPI pollution risk).
- UNTOUCHED: Roshani Singh 7666727250 row 2059 (1BHK Hindi, within 3m, below 1 cr) no note at 6:36PM save. Check first note time on 9 Dec run (revision window covers her).
- Nandkumar Vatare 9029952687 row 2009: Tue visit fell through (7/12 Ringing logged late, 8/12 Cut the call). No SVD row. Suggested WhatsApp reschedule.
- Rajendra Gajare row 2054: first dialled ~day 3 (Busy, then 8/12 Cut the call). Likely cold. Example of slow-dial cost.
- Kapil Chheda 9702830390 (SVD row 71, NOT 70): 8/12 Busy. Floor-rate decision still with Keval.
- Siddhesh More 9619102943 row 2057: Studio ad, wants 2BHK, budget undisclosed. Pitch 2BHK.
- Manmeet Singh row 2048: asked not to be called again; WhatsApp only.
- Day 4 no second call: Ravindra Mane row 2038, Dhupesh Jain row 2051, Prem Sharma row 2025, Vipin Kulkarni row 2012 (skipped even on 85-call day).
- "Next week" visits w/o date: Gopal Perumal row 2049, Sahil Devulkar row 1985, Chirag Shukla row 1965 (call back Fri 11 Dec). Jyotish SVD 139 callback ~12 Dec.
- Dated notes: 6 Dec 77, 7 Dec 1 (Mon effectively skipped), 8 Dec 85. Watch next Monday (14 Dec); suggested named cover person.
- 2BHK CTR 1.68% today (week low), 7d freq 2.01. If <2% again Thu 10 Dec, recommend new hook. Studio CTR 2.80/3.19/3.12. 1BHK CPM back under 300 (238).
- 8 Dec at 7PM: Rs 533, 2 leads. 7 Dec full: Rs 776, 3 leads (Siddhesh 11:49PM after cutoff).
- Rolling 9 Nov-8 Dec: Rs 20,903, 97 leads, 5 verified = Rs 4,181 (5.2%); +Babita = Rs 3,484. Anthony (9 Nov) leaves window on 9 Dec run -> ~Rs 5,100 w/ 4 verified. Shivdas 11 Nov leaves 11 Dec run. Dec MTD Rs 5,347, 21 leads, 0 visits. Since Laxman 19 Nov: 19 days, Rs 13,116, 57 leads.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 26). SVD 137 Shivdas still 9820900416. Vidyanand SVD 138 no note since 16 Nov.
- Pending with Keval: Kapil floor; 1BHK price band (Roshani, Rajendra, omkar, Manmeet, Nandkumar); Suresh broker attribution; budget question on Studio form; time on notes.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 123/125. Malformed: rows 1979, 2011, 2052.
- DASHBOARD FIX STILL NOT ON MAIN: build_dashboard.py matches only "facebook"/"facebbok"; fuzzy fix on branch claude/wizardly-carson-ocsvja.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl, then fetch (~3 min incl revisions). Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md.
