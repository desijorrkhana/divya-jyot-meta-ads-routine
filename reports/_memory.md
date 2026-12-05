# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-05 (run, ~7PM IST Sat; filed as 2026-12-05 = run date per spec)
- SUNDAY 6 Dec: Nandkumar Vatare 9029952687 row 2009 (1BHK 1cr) promised visit "coming sunday". NOT confirmed on 5 Dec (no note). Check SVD on 6/7/8 Dec runs (SVD can lag days).
- Warm leads NOT touched 5 Dec: Ravindra Mane 9870439594 row 2038 (2BHK 1.40 w/ parking, best), Mamta Sahal 9820837510 row 2005, Bhavin K Chudasama 8369493155 row 2032 (asked Sunday call), Vaibhav 2042, Amrita Sane 2039, Darshan 2040, Nityanand 2034, Jigna 2027, Prem Sharma 9769434384 row 2025, Vipin Kulkarni 9769930080 row 2012. Check 6 Dec.
- 5 Dec redial batch: 21 dials dated 5/12/26, all on 7-23 Oct leads (rows 1857-1917), 0 answers. Batch order is reversed (cold first, warm skipped): flagged as diagnostic #4. Dated notes: 19 Nov 76, 20 Nov 7, 4 Dec 55+4 SVD, 5 Dec 21.
- New leads: Dhupesh Jain 8879371555 row 2051 (2BHK 36 Seconds, within 3m, South Mumbai, 1.20 w/ parking, IN budget; no visit ask yet). dishapeer 9820115186 row 2050 (Vashi, 2BHK 1.50, slightly over ceiling).
- SPEED: Dhupesh noted <1h10m (arrived 10:54, by 12:04 save). dishapeer overnight <17h26m. 4 straight fresh leads typed+called by noon (Mannu, Manmeet, dishapeer, Dhupesh). Credit given; watch Sunday/Monday.
- Jyotish Badiyani SVD row 139: callback ~12 Dec (husband away).
- 5 Dec at 7PM: Rs 362, 1 lead (2BHK). 4 Dec full day: Rs 596, 3 leads. Budgets: Studio 250, 2BHK 225, 1BHK 225 = Rs 700/day; spend 415-927 over 12 days, no delivery issue.
- Rolling 5 Nov-5 Dec: Rs 21,378, 101 leads, 5 verified = Rs 4,276 (5.0%); +Babita FB call 6 = Rs 3,563. Out next: Anthony Francis 10 Dec (~Rs 5,400 after), Shivdas 12 Dec (~Rs 7,200). Dec MTD Rs 3,060, 13 leads, 0 visits. No CRM-verified visit since Laxman 19 Nov (20 Nov-5 Dec Rs 10,828, 49 leads, 16 days). NOVEMBER FINAL: Rs 21,330, 104 leads, 6 verified = Rs 3,555.
- STUDIO CTR: 3.95 (1 Dec), 2.90, 2.09, 1.99 (4 Dec full), 1.87 (5 Dec 7PM). Freq/CPM flat. 2nd Studio creative recommended 4 Dec; not live as of 5 Dec. Track only, don't re-argue.
- 2BHK 36 Seconds: last 3 2BHK leads; 20/26 in 30d. 1BHK Hindi CTR 3.10, CPM back to Rs 251.
- Lead volume: 1-5 Dec 13 leads (Rs 3,060) vs 26-30 Nov 18 (Rs 3,455).
- Still open: Rikin Gandhi 9867932469 NO ROW (day 23). Ashok Thakkar no note since 11/11. Mitesh Madnani since 13/11. Ankit Rai since 17/11. Vidyanand Pathak (SVD 138) since 16 Nov. SVD 137 Shivdas still 9820900416. Gopal Perumal re-lead (row 2049, old 1808): suggest WhatsApp.
- Row 1975 Mitesh Thakkar: "4/11/26 Busy" after 19/11 = mistyped 4/12.
- Pending with Keval: 1BHK price band (blocks Nandkumar 1cr, Rohit 80L, Rakesh 66L, Manmeet 1cr); budget question on Studio form; Mahendra 2+2; weekly redial batch (warm first); SVD rows on visit day; time on notes.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 115/117. Status blank rows 2010+ (42). Malformed Created: row 2011 "23/112026", row 1979 "1111/2026".
- DASHBOARD FIX STILL NOT ON MAIN: build_dashboard.py matches only "facebook"/"facebbok"; fuzzy fix on branch claude/wizardly-carson-ocsvja.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl, then fetch (~1 min). Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account status via direct Graph call: 1 (active); campaigns endpoint gives daily_budget.
