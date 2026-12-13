# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-13 (run, ~7PM IST Sun; filed as 2026-12-13 = run date per spec)
- VISIT: Aakash Somaiya 9833644712 (CRM, 1BHK Hindi form Fri 11 Dec 8:50PM, IG) visited Sun 13 Dec, SVD row 142, Meta-sent 6:40PM. Wants 2BHK, budget not disclosed (form >1.2cr). SVD row has BLANK Source, no serial, name "Akash". Check 14 Dec: post-visit note on SVD 142, Source filled in.
- HOT, STILL UNCALLED: Deepa Badiyani 8652462910 row 2067 (already visited w/ Jyotish Badiyani 8425873716, SVD 139, 2BHK 1.60). No note since first call 12 Dec. Asked Manjit sir again. Do NOT count as a new visit.
- Sunday promises with nothing logged: Parul Thakkar 9821537334 row 2065, Chirag Shukla row 1965 (no call since 6 Dec), Siddhesh More row 2057. Look for late SVD rows.
- SKIPPED 5 DAYS RUNNING: Ravindra Mane 2038, Dhupesh Jain 2051, Prem Sharma 2025, Vipin Kulkarni 2012, Suresh Jain 2058. 13 Dec sweep ran rows 1942-2053 and dialled neighbours of each. Hypothesis told to Keval: rows with a real conversation are treated as done. Escalated 5 times.
- 13 Dec sweep stopped at row 2053 by 7PM; rows 2054-2067 not dialled (Rajendra 2054, Roshani 2059, Jigar 2060, Amrita 2062, Neha 2064, Parul, Ram Ram 2066, Deepa). Check if evening calls filled in.
- Hitesh Pandya row 2004 "Call back today pm" (13 Dec). dishapeer 2050 call back after 15 days (~28 Dec).
- Manmeet Singh 2048 (do-not-call since 8 Dec) dialled 11 and 13 Dec, not marked Dead.
- Dated notes Dec: 4:55, 5:23, 6:77, 7:1, 8:85, 9:93, 10:5, 11:65, 12:19, 13:63 as of 7PM.
- 12 Dec full: Rs 547, 2 leads. 13 Dec at 7PM: Rs 658, 1 lead (MAHOHAR SHIGWAN 9869009031 row 2069, 1BHK, exploring, <1cr, called <57 min, Ringing).
- 2BHK weakest on 7d: CTR 2.19%, CPL Rs 393, freq 2.09; 36 Seconds 30d freq 3.1. No new ad. Brief stands (parking angle).
- 1BHK: 7d CTR 2.89%, CPM Rs 383 on 13 Dec (7d Rs 288) - watch. Hindi 30d freq 3.2. Gujarati no delivery. Studio healthy (30d Rs 180 CPL).
- Rolling 14 Nov-13 Dec: Rs 20,607, 86 leads, 3 verified (Jyotish 14 Nov, Laxman 19 Nov, Aakash 13 Dec) = Rs 6,869 (3.5%); +Babita = Rs 5,152. Jyotish leaves on 14 Dec run, Laxman on 19 Dec run. Dec MTD Rs 8,678, 32 leads, 1 visit.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 31). SVD 137 Shivdas still 9820900416. Post-visit asks: Laxman 90L w/ parking, Babita 450+ carpet, Kapil 23k/sqft.
- Pending with Keval: Kapil floor; 1BHK price band; Suresh broker attribution; budget question on Studio form; time on notes; named owner for the skipped list; merge of dashboard fix.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 134/136. Malformed: rows 1979, 2011, 2052; row 2061 serial 890 should be 899.
- DASHBOARD FIX NOT ON MAIN: main's build_dashboard.py keeps only Source containing "facebook"/"facebbok", so it drops Laxman ("Fcaebook") and Aakash (blank). Fix (fuzzy source + blank-source-with-CRM-match) committed on branch claude/wizardly-carson-b8nhv1 on 13 Dec; older one on claude/wizardly-carson-ocsvja. Needs Keval to merge. Check git log origin/main -- build_dashboard.py.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~50s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance and /adsets?fields=name,effective_status,updated_time.
