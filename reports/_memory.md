# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-17 (run, ~7PM IST Thu; filed as 2026-12-17 = run date per spec)
- 17 Dec at 7PM: Rs 548, 3 leads (2BHK 1, 1BHK 2, Studio 0). Meta = CRM. 16 Dec full: Rs 780, 7 leads. Refetch 17 Dec tomorrow.
- BIG CALL DAY: 61 dated notes on 17/12, a sweep of rows 1942-2040. All six "one Ringing" leads got a second attempt. Credit given. Did it continue on 18 Dec?
- NEW WARM 2BHK, no visit date yet: Shelton Gracias 7039150179 row 2084 (1BHK form, wants 2BHK 1.20), Bharat Zambare 9653328977 row 1978 (1.30 with parking, 11 Nov lead reached on 8th dial, still marked Cold), Ankit Khona 9920191985 row 2086 (budget undisclosed, details shared), vishal kadam row 2072 (1.40 all in, no call 17 Dec). Raj Thakkar 9619327741 row 1986: 1BHK details shared.
- No post-visit call: Hitesh Pandya 7977228181 (SVD 143, visited 15 Dec, no note at all), Aakash Somaiya (SVD 142, last 14/12 Ringing). Read SVD row trailing columns.
- At no-answer after 2 attempts: Anil Panchal 2078, Lautan B Prasad 2079, Hitesh Chheda 2080, Pushkaraj Mungale 2076, Dnyandeo Sawant 2074. After 1 attempt: Nagesh Sawant 9820935515 row 2082 (1BHK 1.01-1.10), Swati Khaire 9892489834 row 2083 (1BHK form, above 1.2), Parita Dharamsey 9619908833 row 2085. Asked for a third attempt after 7PM.
- Dead: Ketan Thakkar 2081 (mistake), Smita sagar mohale 2073 (1BHK at 60L), dishapeer 2050 (wants Vashi), Manisha Bhat (broker).
- Reenu Danani row 2071 (1.41, 650+ sqft): no second call, 3 days. Padmaja Shinde row 2077: no call since first note. samir 2070: 17/12 Busy.
- Kapil Chheda row 2055: callback due Fri 18 Dec. Roshani Singh row 2059: "Coming Sunday" = 20 Dec. Check SVD on the 21 Dec run.
- Badiyani (SVD 139): last note 13/12. Parul Thakkar 2065: 16/12 Out of service. Chirag Shukla 1965: no call since 6 Dec.
- Manmeet Singh 2048 do-not-call: dialled again 16/12 (third time since 8 Dec). Jigar Shah 2060 broker: row open.
- SKIPPED 9 DAYS RUNNING: Ravindra Mane 2038, Dhupesh Jain 2051, Prem Sharma 2025, Vipin Kulkarni 2012, Suresh Jain 2058. The 17 Dec sweep dialled neighbouring rows and passed over all five. Hypothesis put to Keval: the sweep only picks rows whose last note is a no-answer, so rows ending on a conversation never resurface. Confirm or drop.
- Dated notes Dec: 4:59, 5:23, 6:77, 7:1, 8:88, 9:94, 10:5, 11:65, 12:22, 13:68, 14:14, 15:10, 16:15, 17:61 as of 7PM.
- 1BHK: verdict given 17 Dec = NOT fatigue. CTR 2.01 / 1.89 / 2.33 / 3.65% on 14-17 Dec, 4 leads in 2 days. 7d CPL Rs 385. Told Keval I stop daily reporting on it and re-raise only if 7-day CTR < 2.2%. Do NOT suggest a pause: 3 1BHK-form leads this month wanted 2BHK (Aakash, Hitesh Pandya visited; Shelton warm).
- 2BHK: 8 leads in 3 days, all 36 Seconds (30d 21 leads, Rs 221, freq 3.14). 17 Dec CTR 1.89% on 634 imp, watch. 29-second ads ~Rs 15/day. New hook still not live.
- Rolling 18 Nov-17 Dec: Rs 20,715, 89 leads, 3 verified (Laxman 19 Nov, Aakash 13 Dec, Hitesh Pandya 15 Dec) = Rs 6,905 (3.4%); +Babita = Rs 5,179. Dec MTD Rs 11,561, 49 leads, 2 verified = Rs 5,780. Laxman leaves the window on the 19 Dec run: warned Keval the figure will jump to ~Rs 10,000 from the window alone.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 35). SVD 137 Shivdas still 9820900416. SVD 142 typed "Akash". Post-visit asks: Laxman 90L w/ parking, Babita 450+ carpet, Kapil 23k/sqft.
- Pending with Keval: real all-in 2BHK price (live asks 1.20-1.60); 1BHK price band; 2BHK carpet area; Kapil floor; Suresh broker attribution; budget question on Studio form; time on notes; how the team picks rows to redial; merge of dashboard fix.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 151/153. Malformed: rows 1979, 2011, 2052; row 2020 note "17/12/266". Rows 2083/2084/2086 Created 16/12 but arrived 17 Dec (team stamps overnight leads with the previous date; match by phone, not Created). Rows 2080-2081 serials fixed.
- DASHBOARD FIX NOT ON MAIN: main's build_dashboard.py line 211 keeps only Source containing "facebook"/"facebbok", so it drops Laxman ("Fcaebook"). Fix sits on branch claude/wizardly-carson-b8nhv1. Needs Keval to merge.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~50s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance,disable_reason; hourly: insights with breakdowns=hourly_stats_aggregated_by_advertiser_time_zone.
