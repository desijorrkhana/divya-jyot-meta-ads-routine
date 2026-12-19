# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-19 (run, ~7PM IST Sat; filed as 2026-12-19 = run date per spec)
- 19 Dec at 7PM: Rs 360, 2 leads (both Studio, FB, just exploring: Sanjay Dangat 9870313101 9:46AM, Pawan Jha 9323946391 5:52PM). Meta = CRM. 18 Dec full: Rs 651, 0 leads (second full zero day in 31). Refetch 19 Dec tomorrow.
- SHEET NOT EDITED SINCE FRI 18 DEC 7:01PM IST (Drive modifiedTime checked directly). Zero notes dated 19/12, no rows for today's 2 leads, no new SVD row (still 143). This was the headline. First check tomorrow: did Saturday get back-filled, are Sanjay and Pawan logged with correct phones?
- Meta showed thin delivery 1PM-7PM on 19 Dec (Rs 78 vs Rs 233 same hours Fri); morning normal. Account status 1, no cap. Reported as "can lag". Confirm on refetch; if still low it was a real dip.
- IN-BUDGET 2BHK, no visit date: Shelton Gracias 7039150179 row 2084 (1.20, last 17/12), Bharat Zambare 9653328977 row 1978 (1.30 w/ parking, Cold, last 17/12), vishal kadam 9820941665 row 2072 (1.40, last 16/12), Reenu Danani 9987406811 row 2071 (1.41, 650+ sqft, only call 15/12).
- Last dial 18 Dec no answer: Ankit Khona 2086, Raj Thakkar 1986, samir 2070, Kapil Chheda 2055, Parul Thakkar 2065.
- Post-visit: Hitesh Pandya (SVD 143) 17/12 Cut the call; Aakash Somaiya (SVD 142) 17/12 Ringing; Badiyani (SVD 139) 17/12 Busy. Read SVD row trailing columns.
- Babita Sharma (SVD 141, FB call): said coming evening of 18 Dec; nothing logged by 19 Dec 7PM. Roshani Singh row 2059: "Coming Sunday" = 20 Dec, check on the 20 and 21 Dec runs.
- No-answer after 3 attempts: Anil Panchal 2078, Lautan B Prasad 2079, Hitesh Chheda 2080, Pushkaraj Mungale 2076, Dnyandeo Sawant 2074. After 2: Nagesh Sawant 2082, Swati Khaire 2083, Parita Dharamsey 2085. Tushar Bhamre 2087: 3 attempts in one cell, exploring.
- Padmaja Shinde row 2077: no call since 16 Dec. Chirag Shukla 1965: 17/12 Busy.
- Manmeet Singh 2048 do-not-call: dialled 4 times since 8 Dec, row open. Jigar Shah 2060 broker: row open.
- SKIPPED 11 DAYS: Ravindra Mane 2038, Dhupesh Jain 2051, Prem Sharma 2025, Vipin Kulkarni 2012, Suresh Jain 2058. Cannot infer why; asked Keval to ask the team.
- Dated notes Dec (regex over Feedback + all trailing columns): 13:65, 14:13, 15:27, 16:15, 17:77, 18:72, 19:0 as of 7PM. Sat 12 Dec was 18 at 7PM.
- 1BHK: 7d (12-18 Dec) CTR 2.57%, 6 leads, Rs 276. Above the 2.2% line. Do NOT suggest a pause. No lead since 17 Dec 8PM.
- Studio: 7d 7 leads Rs 252, CTR 2.49%. Blank on 17-18 Dec, 2 leads 19 Dec.
- 2BHK: CTR 2.05, 2.20, 2.20 on 17-19 Dec (was 2.5-2.8%). No lead since 17 Dec 00:03. 36 Seconds 30d: 20 leads, Rs 233, freq 3.19. New hook still not live.
- Rolling 20 Nov-19 Dec: Rs 20,598, 88 leads, 2 verified (Aakash 13 Dec, Hitesh Pandya 15 Dec) = Rs 10,299 (2.3%); +Babita = Rs 6,866. Dec MTD Rs 12,829, 52 leads, 2 verified = Rs 6,415. Laxman (19 Nov) left the window today, said so.
- MY ERROR 18 Dec, corrected in 19 Dec report: added today_campaigns on top of last30_daily_campaigns, which already contains today. Rule added to the spec. Sum the window from last30_daily_campaigns only.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 37). SVD 137 Shivdas still 9820900416. SVD 142 typed "Akash". Post-visit asks: Laxman 90L w/ parking, Babita 450+ carpet, Kapil 23k/sqft.
- Pending with Keval: real all-in 2BHK price (live asks 1.20-1.60); 1BHK price band; 2BHK carpet area; Kapil floor; Suresh broker attribution; budget question on Studio form; time on notes; why the 5 rows are skipped; merge of dashboard fix.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo) + today's 2 unlogged. Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 152/156. Malformed: rows 1979, 2011, 2052; row 2020 note "17/12/266"; row 2086 "inging"; row 2069 "Bus". Team stamps overnight leads with the previous date; match by phone, not Created.
- DASHBOARD FIX NOT ON MAIN: main's build_dashboard.py line 211 keeps only Source containing "facebook"/"facebbok", so it drops Laxman ("Fcaebook"). Fix sits on branch claude/wizardly-carson-b8nhv1. Needs Keval to merge.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~25s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance,disable_reason; hourly: insights with breakdowns=hourly_stats_aggregated_by_advertiser_time_zone. Sheet last edit: Drive files().get(fields=modifiedTime) with the service account.
