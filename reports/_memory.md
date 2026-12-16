# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-16 (run, ~7PM IST Wed; filed as 2026-12-16 = run date per spec)
- NEW VERIFIED VISIT: Hitesh Pandya 7977228181, SVD row 143, visited 15 Dec, 2BHK Rs 1.50 cr, CRM lead 20 Nov (1BHK Hindi form). Row entered 16 Dec 11:42AM. No post-visit call yet. Check SVD row trailing columns tomorrow.
- 16 Dec at 7PM: Rs 520, 5 leads (Studio 2, 2BHK 2 both 36 Seconds, 1BHK 1). Meta = CRM. 15 Dec full: Rs 825, 6 leads. Delivery by hour healthy both days. Refetch 16 Dec tomorrow.
- Today's 5, all within 3 months, all have rows: Padmaja Shinde 9967377863 row 2077 (1BHK 1cr, "already visited walkin", no SVD row), Anil Panchal 8169608437 row 2078, Lautan B Prasad 9869843766 row 2079 (both Studio, Ringing), Hitesh Chheda 9820810552 row 2080, Ketan Thakkar 9819271773 row 2081 (both 2BHK <1.55, Ringing). Did anyone get a second attempt?
- Also at one "Ringing": Pushkaraj Mungale 9819618384 row 2076 (2BHK 1.5-1.75, first call 19-23 hr after arrival), Dnyandeo Sawant row 2074 (re-lead of 1911), Smita sagar mohale row 2073. Manisha Bhat row 2075 = broker.
- vishal kadam row 2072: 16/12 "final budget 1.40 all in". Warm, needs visit date. Reenu Danani row 2071: 1.41, 650+ sqft, no second call.
- samir row 2070: no second call 15 or 16 Dec. Aakash Somaiya SVD 142: last note 14/12 Ringing.
- Roshani Singh row 2059 and Kapil Chheda row 2055: both due Fri 18 Dec. dishapeer 2050: ~28 Dec.
- Badiyani (SVD 139): last note 13/12 Manjeet sir connected. Read SVD row, not Deepa's row 2067.
- Parul Thakkar 2065: last 15/12 Ringing. Chirag Shukla 1965: no call since 6 Dec.
- Jigar Shah 2060 = broker, Manmeet Singh 2048 do-not-call: rows still open.
- SKIPPED 8 DAYS RUNNING: Ravindra Mane 2038, Dhupesh Jain 2051, Prem Sharma 2025, Vipin Kulkarni 2012, Suresh Jain 2058. Escalated 8 times; asked for a named owner.
- Dated notes Dec: 4:55, 5:23, 6:77, 7:1, 8:85, 9:93, 10:5, 11:65, 12:21, 13:65, 14:12, 15:10, 16:1 as of 7PM (plus 5 first calls). Three thin days.
- 1BHK: CTR 2.01 / 1.89 / 2.30% on 14-16 Dec vs 30d 3.0%, Hindi 30d freq 3.20, only lead in 3 days is a walk-in. Told Keval verdict is due Thu 17 Dec: call it fatigue and ask for a new creative unless CTR recovers. Do NOT suggest a pause: Aakash and Hitesh Pandya (2 of 3 verified visits) both came via the 1BHK Hindi form wanting 2BHK.
- 2BHK: 6 leads in 2 days, all 36 Seconds (30d 19 leads, Rs 241, freq 3.11). 29-second ads get ~Rs 17/day. New hook still not live.
- Rolling 17 Nov-16 Dec: Rs 20,626, 90 leads, 3 verified (Laxman 19 Nov, Aakash 13 Dec, Hitesh Pandya 15 Dec) = Rs 6,875 (3.3%); +Babita = Rs 5,156. Laxman leaves on 19 Dec run. Dec MTD Rs 10,752, 44 leads, 2 verified = Rs 5,376.
- Asked Keval 16 Dec: real all-in 2BHK price (4 live 2BHK conversations at 1.40-1.60, 2 visited; the 1.4 ceiling may be too strict).
- Still open: Rikin Gandhi 9867932469 NO ROW (day 34). SVD 137 Shivdas still 9820900416. SVD 142 typed "Akash". Post-visit asks: Laxman 90L w/ parking, Babita 450+ carpet, Kapil 23k/sqft.
- Pending with Keval: 1BHK price band; 2BHK carpet area and all-in price; Kapil floor; Suresh broker attribution; budget question on Studio form; time on notes; named owner for skipped list; merge of dashboard fix.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 146/148. Malformed: rows 1979, 2011, 2052; row 2061 serial 890 should be 899; rows 2080-2081 no serial.
- DASHBOARD FIX NOT ON MAIN: main's build_dashboard.py line 211 keeps only Source containing "facebook"/"facebbok", so it drops Laxman ("Fcaebook"). Fix sits on branch claude/wizardly-carson-b8nhv1. Needs Keval to merge.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~50s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance,disable_reason; hourly: insights with breakdowns=hourly_stats_aggregated_by_advertiser_time_zone.
