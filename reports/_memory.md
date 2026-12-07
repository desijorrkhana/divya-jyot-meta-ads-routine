# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-07 (run, ~7PM IST Mon; filed as 2026-12-07 = run date per spec)
- HOT: Kapil Chheda 9702830390 re-lead via 2BHK connectivity hook 7 Dec 10:46 (3rd CRM submission; rows 1339/1498/2055; SVD row 70 visit 14 Jul, revisit 9 Aug). Ask rising: 20k (Jul) -> 22k (21 Aug) -> 23k/sqft (7 Dec). Asked Keval for floor rate + senior call. Check SVD row 70 trailing cols + row 2055 for movement.
- ZERO notes dated 7/12 in whole sheet at 6:53PM save (vs 78 on 6 Dec). Check if 7 Dec notes appear late (backfilled) on 8 Dec run; if not, Monday follow-ups were skipped.
- MISS day 2: Rajendra Gajare 9096970403 row 2054 (1BHK, within 3m, 1.01-1.10 cr, arrived 6 Dec 00:03) still no note. Escalate harder if still blank 8 Dec.
- Nandkumar Vatare 9029952687 row 2009: Tuesday 8 Dec visit, no Monday confirmation note. Check SVD on 8/9/10/11 Dec runs (SVD lags days).
- omkar 7977672719 row 2056 (1BHK Hindi ad, within 3m, above 1.2 cr): Voicemail. Probe 1BHK vs bigger.
- Still no second call: Ravindra Mane 9870439594 row 2038, Dhupesh Jain 8879371555 row 2051, Prem Sharma row 2025, Vipin Kulkarni row 2012. 3rd day on diagnostics.
- "Next week" visits w/o date: Gopal Perumal row 2049, Sahil Devulkar row 1985, Chirag Shukla row 1965 (call back Fri 11 Dec).
- 2BHK split: 7 Dec 36 Seconds 68% of 2BHK spend, CTR 4.05%; conn hook got the only lead (Kapil) at Rs 27. WITHDREW "switch off conn hook" suggestion. Track only.
- STUDIO CTR: 3.95, 2.90, 2.09, 1.99, 1.88 (5 Dec), 2.87 (6 Dec full), 2.80 (7 Dec 7PM). Stable. 1BHK CPM >Rs300 3 of last 4 days; 7d CPL Rs 311 vs 30d Rs 193.
- 7 Dec at 7PM: Rs 499, 2 leads (2BHK 1, 1BHK 1). 6 Dec full: Rs 907, 2 leads (no late leads).
- Rolling 8 Nov-7 Dec: Rs 20,978, 99 leads, 5 verified = Rs 4,196 (5.1%); +Babita FB call = Rs 3,496. Anthony leaves window 10 Dec (~Rs 5,200), Shivdas 12 Dec. Dec MTD Rs 4,537, 18 leads, 0 visits. Since Laxman 19 Nov: 18 days, Rs 12,306, 54 leads.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 25). Jyotish Badiyani SVD 139 callback ~12 Dec. SVD 137 Shivdas still 9820900416. Vidyanand SVD 138 no note since 16 Nov.
- Pending with Keval: Kapil per-sqft floor; 1BHK price band (Rajendra, Nandkumar, omkar, Manmeet); budget question on Studio form; WhatsApp for stale redial list; SVD rows on visit day; time on notes.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 120/122. Malformed: rows 1979, 2011, 2052 Created dates.
- Re-lead idea: past visitors re-submitting (Kapil) = retargeting works; read SVD row first before calling any repeat phone.
- DASHBOARD FIX STILL NOT ON MAIN: build_dashboard.py matches only "facebook"/"facebbok"; fuzzy fix on branch claude/wizardly-carson-ocsvja.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl, then fetch (~45s). Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md.
