# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-18 (run, ~7PM IST Fri; filed as 2026-12-18 = run date per spec)
- 18 Dec at 7PM: Rs 504, 0 leads on all three campaigns. Meta = CRM. Account status 1, hourly delivery normal. 17 Dec full: Rs 804, 4 leads (Tushar Bhamre 8:02PM was the late one). Refetch 18 Dec tomorrow. If 19 Dec is also at zero by evening, tell Keval to test the three forms (said so in the report).
- Calls: 72 dated notes on 18/12 (rows 1940-2086), 71 no-answers, 1 conversation (Varsha Gangurde 1998, not interested). 17 Dec ended at 77. Told the team to move redials to after 7PM / weekend. Did they?
- IN-BUDGET 2BHK, NO CALL 18 Dec, no visit date: Shelton Gracias 7039150179 row 2084 (1.20), Bharat Zambare 9653328977 row 1978 (1.30 w/ parking, still Cold), vishal kadam 9820941665 row 2072 (1.40), Reenu Danani 9987406811 row 2071 (1.41, 650+ sqft, one call ever). This was the headline. Check first tomorrow.
- Dialled 18 Dec, no answer: Ankit Khona 2086, Raj Thakkar 1986, samir 2070, Kapil Chheda 2055 (callback done, Ringing), Parul Thakkar 2065.
- Post-visit: Hitesh Pandya (SVD 143) 17/12 Cut the call; Aakash Somaiya (SVD 142) 17/12 Ringing; Badiyani (SVD 139) 17/12 Busy. Nothing 18/12. Read SVD row trailing columns.
- Babita Sharma (SVD 141, FB call): 17/12 "Coming tomorrow in evening" = evening of 18 Dec. Check for a second-visit note. Roshani Singh row 2059: "Coming Sunday" = 20 Dec, check on the 21 Dec run.
- No-answer after 3 attempts: Anil Panchal 2078, Lautan B Prasad 2079, Hitesh Chheda 2080, Pushkaraj Mungale 2076, Dnyandeo Sawant 2074. After 2: Nagesh Sawant 2082, Swati Khaire 2083, Parita Dharamsey 2085. Tushar Bhamre 2087: 3 attempts in one cell, exploring.
- Padmaja Shinde row 2077: no call since 16 Dec. Chirag Shukla 1965: 17/12 Busy.
- Manmeet Singh 2048 do-not-call: dialled again 18/12 (fourth time since 8 Dec). Jigar Shah 2060 broker: row open.
- SKIPPED 10 DAYS RUNNING: Ravindra Mane 2038, Dhupesh Jain 2051, Prem Sharma 2025, Vipin Kulkarni 2012, Suresh Jain 2058. Hypothesis "sweep only picks no-answer rows" DROPPED: on 18 Dec they redialled Raj, Ankit, samir, Kapil (rows ending on a conversation). Told Keval I cannot infer the rule; he needs to ask the team.
- Dated notes Dec (my regex over Feedback + all trailing columns): 11:65, 12:21, 13:65, 14:13, 15:27, 16:15, 17:77, 18:72 as of 7PM.
- 1BHK: 7d (11-17 Dec) CTR 2.58%, 7 leads, Rs 234. Above the 2.2% line, so no daily commentary. Do NOT suggest a pause.
- Studio: 0 leads on 17 and 18 Dec (Rs 478), CTR ~3%. Normal run so far; flag if it reaches 4 days.
- 2BHK: CTR 2.05% then 2.18% (was 2.5-2.8%). 36 Seconds 30d: 20 leads, Rs 234, freq 3.18. New hook still not live.
- Rolling 19 Nov-18 Dec: Rs 21,266, 87 leads, 3 verified (Laxman 19 Nov, Aakash 13 Dec, Hitesh Pandya 15 Dec) = Rs 7,089 (3.4%); +Babita = Rs 5,316. Dec MTD Rs 12,826, 50 leads, 2 verified = Rs 6,413. Laxman leaves the window on the 19 Dec run: Keval warned twice, figure will read ~Rs 10,400.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 36). SVD 137 Shivdas still 9820900416. SVD 142 typed "Akash". Post-visit asks: Laxman 90L w/ parking, Babita 450+ carpet, Kapil 23k/sqft.
- Pending with Keval: real all-in 2BHK price (live asks 1.20-1.60); 1BHK price band; 2BHK carpet area; Kapil floor; Suresh broker attribution; budget question on Studio form; time on notes; why the 5 rows are skipped; merge of dashboard fix.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 152/154. Malformed: rows 1979, 2011, 2052; row 2020 note "17/12/266"; row 2086 "inging"; row 2069 "Bus". Team stamps overnight leads with the previous date; match by phone, not Created.
- DASHBOARD FIX NOT ON MAIN: main's build_dashboard.py line 211 keeps only Source containing "facebook"/"facebbok", so it drops Laxman ("Fcaebook"). Fix sits on branch claude/wizardly-carson-b8nhv1. Needs Keval to merge.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~50s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance,disable_reason; hourly: insights with breakdowns=hourly_stats_aggregated_by_advertiser_time_zone.
