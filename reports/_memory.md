# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-11 (run, ~7PM IST Fri; filed as 2026-12-11 = run date per spec)
- SKIPPED 3 DAYS RUNNING despite being named (rows have no dated follow-up so the redial sweep misses them): Ravindra Mane 2038, Dhupesh Jain 2051, Prem Sharma 2025, Vipin Kulkarni 2012, Suresh Jain 2058. Escalated to Keval again. Check 12 Dec.
- Picked up today, book weekend visit: Neha Sachin Sane 8452028434 row 2064 (2BHK, 3-6m, below 1.55cr form, Dadar, budget not disclosed), Jigar Shah 2060 ("Busy in office meeting"). Siddhesh More 2057 "Call back Sunday" (13 Dec). Chirag Shukla 1965 Friday call-back missed, "coming Sunday".
- Re-leads still unreached: Rajendra Gajare 2054 (first dial after re-lead only on 11/12, Ringing), Amrita Sane 2062/2039 (6 misses), Roshani Singh 2059 (3 misses). Asked team to write "WA sent" in notes - look for it.
- Deepika 2063 closed "By mistake inquiry". Manmeet Singh 2048 (do-not-call) was dialled 11/12 - asked to mark Dead.
- Dated notes Dec: 4:55, 5:23, 6:77, 7:1, 8:85, 9:93, 10:5 (CONFIRMED dead day), 11:65 as of 7PM (52 Ringing, 3 conversations). Watch for alternate-day pattern; suggested backup caller.
- 10 Dec full: Rs 511, 2 leads (Deepika, Neha 11:32PM). Lowest weekday in 3 weeks; account_status 1, adsets active, no edits -> one-day under-delivery. 11 Dec at 7PM: Rs 454, 0 leads (normal pace).
- 2BHK: 3 full days CTR <2% (1.71/1.67/1.77); today 4.49% on 379 imps. No new ad yet. Connectivity hook 30d 2 leads for Rs 1,224, Meta starving it. Brief stands (parking angle).
- 1BHK: 7d CTR 3.0%, no NEW 1BHK person since Roshani 8 Dec. Hindi 30d freq 3.18. Studio healthy (30d Rs 181 CPL).
- Rolling 12 Nov-11 Dec: Rs 20,432, 88 leads, 3 verified (Vidyanand 13 Nov, Jyotish 14 Nov, Laxman 19 Nov) = Rs 6,811 (3.4%); +Babita = Rs 5,108. Vidyanand leaves 14 Dec run, Jyotish 15 Dec -> ~Rs 20k with 1. Dec MTD Rs 7,290, 27 leads, 0 visits. Since last visit = 20 Nov onward (exclude 19 Nov): 22 days, Rs 15,059, 63 leads.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 29). SVD 137 Shivdas still 9820900416. Jyotish SVD 139 callback due 12 Dec. Post-visit asks: Laxman 90L w/ parking, Babita 450+ carpet, Kapil 23k/sqft (Ringing 11/12).
- Pending with Keval: Kapil floor; 1BHK price band; Suresh broker attribution; budget question on Studio form; time on notes; named owner for the skipped list.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 129/131. Malformed: rows 1979, 2011, 2052; row 2061 serial 890 should be 899.
- DASHBOARD FIX STILL NOT ON MAIN: build_dashboard.py matches only "facebook"/"facebbok"; fuzzy fix on branch claude/wizardly-carson-ocsvja.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~50s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance and /adsets?fields=name,effective_status,updated_time.
