# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-15 (run, ~7PM IST Tue; filed as 2026-12-15 = run date per spec)
- HALT CORRECTED: 14 Dec was a slump, not a stop. Refetched hourly: Rs 21 total 10AM-4PM, Rs 62 in the 5PM hour, normal evening. 7PM reading of Rs 153 was really Rs 287 (Meta hourly insights ran hours late). Full 14 Dec: Rs 470, 1 lead. Cause of the slow six hours unknown. 15 Dec delivery normal. LESSON: same-day hourly gaps can be reporting lag; word as "Meta shows no delivery since X, can lag" and confirm next day.
- 15 Dec at 7PM: Rs 665, 5 leads (Studio 2, 2BHK 3 all 36 Seconds, 1BHK 0). Meta = CRM. Refetch the full day tomorrow.
- Evening leads not in sheet at 7:02PM: Smita sagar mohale 9892543910 (Studio, exploring, 5:02PM), Dnyandeo Sawant 9594384981 (Studio, within 3m, 5:51PM), Manisha Bhat 9224794053 (2BHK 1.5-1.75cr, 6+m, 6:13PM). Check rows and first-note times tomorrow.
- Dnyandeo Sawant = re-lead of row 1911 "Dhyandeo" (22 Oct 1BHK, 20 dials, Cold). Same pattern as samir. Did they call him same evening, and did he pick up?
- Reenu Danani 9987406811 row 2071: 2BHK 1.41, wants 650+ sqft, Dadar. Need 2BHK carpet area from Keval. vishal kadam 9820941665 row 2072: cut the call, retry.
- samir 9869027318 row 2070: no second call 15 Dec. Aakash Somaiya SVD 142: no call 15 Dec, last 14/12 Ringing. Budget unknown.
- Roshani Singh row 2059 and Kapil Chheda row 2055: both due Fri 18 Dec. Hitesh Pandya 2004: next week. dishapeer 2050: ~28 Dec.
- Badiyani (SVD 139): last note 13/12 Manjeet sir connected. Closest to booking. Read SVD row, not Deepa's row 2067.
- Parul Thakkar 2065: 15/12 Ringing (3rd miss). Chirag Shukla 1965: no call since 6 Dec.
- Jigar Shah 2060 = broker, Manmeet Singh 2048 do-not-call: rows still open.
- SKIPPED 7 DAYS RUNNING: Ravindra Mane 2038, Dhupesh Jain 2051, Prem Sharma 2025, Vipin Kulkarni 2012, Suresh Jain 2058. 15 Dec sweep went to rows 1942-1955 instead. Escalated 7 times; asked for a named owner.
- Dated notes Dec: 4:59, 5:23, 6:77, 7:1, 8:88, 9:94, 10:5, 11:65, 12:22, 13:68, 14:13, 15:9 as of 7PM.
- 1BHK: watch. 0 leads 14 and 15 Dec, CTR 2.01% / 2.11% vs 7d 2.68%, CPM Rs 333, Hindi 30d freq 3.21. If still ~2% and no leads by Thu 17 Dec, call it fatigue and ask for a new creative.
- 2BHK: 3 leads today (all 36 Seconds) after 3 in the prior 7 days. 29-second ads get ~Rs 37/day. New hook brief (under 1.4 cr with parking) now unblocked; no new ad yet.
- Rolling 16 Nov-15 Dec: Rs 20,698, 88 leads, 2 verified (Laxman 19 Nov, Aakash 13 Dec) = Rs 10,349 (2.3%); +Babita = Rs 6,899. Laxman leaves on 19 Dec run. Dec MTD Rs 10,072, 38 leads, 1 visit.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 33). SVD 137 Shivdas still 9820900416. SVD 142 typed "Akash". Post-visit asks: Laxman 90L w/ parking, Babita 450+ carpet, Kapil 23k/sqft.
- Pending with Keval: 1BHK price band; 2BHK carpet area; Kapil floor; Suresh broker attribution; budget question on Studio form; time on notes; named owner for skipped list; merge of dashboard fix.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 138/142 (2 misses are 15 Dec evening leads). Malformed: rows 1979, 2011, 2052; row 2061 serial 890 should be 899.
- DASHBOARD FIX NOT ON MAIN: main's build_dashboard.py line 211 keeps only Source containing "facebook"/"facebbok", so it drops Laxman ("Fcaebook"). Fix sits on branch claude/wizardly-carson-b8nhv1. Needs Keval to merge.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~50s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance,disable_reason and /activities?since=... for billing events.
