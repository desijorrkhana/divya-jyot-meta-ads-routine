# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-06 (run, ~7PM IST Sun; filed as 2026-12-06 = run date per spec)
- Nandkumar Vatare 9029952687 row 2009: Sunday visit slipped -> "Coming Tuesday, call back Monday". Check Mon note + SVD on 8/9/10 Dec runs (SVD lags days).
- MISS: Rajendra Gajare 9096970403 row 2054 (1BHK Hindi, within 3m, 1.01-1.10 cr, arrived 6 Dec 00:03) row typed by 12:33, NO call note at ~7PM. Check he was called 7 Dec.
- Still no second call: Ravindra Mane 9870439594 row 2038 (2BHK 1.40 w/ parking, last 4/12), Dhupesh Jain 8879371555 row 2051 (2BHK 1.20, one note 5/12), Prem Sharma 9769434384 row 2025, Vipin Kulkarni 9769930080 row 2012 (one note each).
- Vague visit promises from 6 Dec: Gopal Perumal row 2049 (2BHK 1.50 "next week", came via 1BHK ad), Sahil Devulkar row 1985 ("next week"), Chirag Shukla row 1965 ("coming Sunday, call back Friday" = 11 Dec call/13 Dec visit?). Track if any gets a date.
- 2BHK >1.4 interest (partial mismatch): Praveen Mishra row 1953 (1.60), Hitesh Pandya row 2004 (1.50), Mamta Sahal (1.60, Ringing 6/12).
- 6 Dec redial: 78 dials rows 1918-2050, 10 real conversations (13%). Warm Friday list called FIRST (diagnostic #4 acted on) but fresh within-3m lead skipped. Dated notes: 4 Dec 55+4 SVD, 5 Dec 21, 6 Dec 78.
- SPEED 6 Dec: Sonali Mestry <1h45m (Busy), Gloria overnight <14h (Cut the call), Rajendra not called. Revisions 7, save points Sat 18:02, Sun 12:33.
- 6 Dec at 7PM: Rs 691, 2 leads (Studio 1, 1BHK 1). 5 Dec full: Rs 433, 2 leads (Gloria 22:31 late). Budgets Rs 700/day; delivery fine.
- STUDIO CTR: 3.95 (1 Dec), 2.90, 2.09, 1.99, 1.88 (5 Dec full), 3.11 (6 Dec 7PM, Sunday, CPC down, CPM flat). Still single "Studio" ad; 2nd creative not live. Track only.
- 2BHK: 6 Dec two 29 Seconds hooks got 56% of 2BHK spend, 0 leads. Recommended: if this holds 2-3 more days, switch off connectivity hook. 30d: 36 Seconds 19 leads Rs 244; hooks 3 each Rs 309-340. 1BHK CPM Rs 373 today.
- Rolling 7 Nov-6 Dec: Rs 20,766, 97 leads, 5 verified = Rs 4,153 (5.2%); +Babita FB call = Rs 3,461. Anthony Francis leaves window 10 Dec (~Rs 5,200), Shivdas 12 Dec (~Rs 7,000). Dec MTD Rs 3,822, 16 leads, 0 visits. No CRM-verified visit since Laxman 19 Nov (17 days, Rs 11,590, 52 leads).
- Still open: Rikin Gandhi 9867932469 NO ROW (day 24). Jyotish Badiyani SVD 139 callback ~12 Dec. SVD 137 Shivdas still 9820900416. Vidyanand Pathak SVD 138 no note since 16 Nov.
- Pending with Keval: 1BHK price band (blocks Rajendra 1.01-1.10, Nandkumar 1cr, Manmeet 1cr, Rohit 80L, Rakesh 66L); budget question on Studio form; WhatsApp for stale redial list; SVD rows on visit day; time on notes.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 118/120. Malformed: row 2052 Gloria "5/12/22026", row 2011 "23/112026", row 1979 "1111/2026", Jigna note "6//12/26". Row 1975 "4/11/26 Busy" = 4/12.
- DASHBOARD FIX STILL NOT ON MAIN: build_dashboard.py matches only "facebook"/"facebbok"; fuzzy fix on branch claude/wizardly-carson-ocsvja.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl, then fetch (~2 min). Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md.
