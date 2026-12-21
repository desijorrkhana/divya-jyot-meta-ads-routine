# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-21 (run, ~7PM IST Mon; filed as 2026-12-21 = run date per spec)
- 21 Dec at 7PM: Rs 551, 6 leads (1BHK 4, 2BHK 2, Studio 0). Meta = CRM. 20 Dec full: Rs 908, 5 leads. Refetch 21 Dec tomorrow.
- ROSHANI SINGH 7666727250 (SVD row 144): "21/12/26 Coming today 6:30 pm" = second visit. Check tomorrow: outcome logged? Cost sheet sent? Her SVD remark still carries Pawan Jha's text ("budget 1.10 Coming next week"); lead row 2059 says 1 cr.
- HEENA SOTA 9867263243: SVD row 145 entered 21/12 3:08PM as "Heena thakkar", 1BHK, Rs 60 lakh, 300 sqft, OUT OF BUDGET. Counts as a verified visit, dead buyer. Lead row 2091 still has Smedha's email.
- Today's leads (all 6 called): Priyanka Jaiswal 7400388305 row 2098 (1BHK ad, wants 2BHK 1.30 w/o parking, "coming Sunday" = 27 Dec, WARM); jinesh Shah 9869464201 row 2095 (1BHK 1.10, Ghatkopar, 2nd form; Aug row 1588 said 90L max); Balkrishan Kale 9850045444 row 2099 (2BHK, form 1.5-1.75 cr, Thane); Jinal Chheda 9773463954 row 2100 (broker client, already visited); Dhruv 9137979893 row 2097 Ringing; Pratiik S Mane 9372333016 row 2096 Busy.
- Speed today was the best of the month: Priyanka <24 min, Jinal <25 min, Balkrishan <1h46.
- IN-BUDGET 2BHK, STATED, STILL NOT CALLED (step 1 four reports running): Shelton Gracias 7039150179 row 2084 (1.20, one call 16/12), Reenu Danani 9987406811 row 2071 (1.41, 650+ sqft, one call 15/12), vishal kadam 9820941665 row 2072 (1.40, last 16/12), Bharat Zambare 9653328977 row 1978 (1.30 w/ parking, last 17/12), Ravindra Mane 9870439594 row 2038 (1.40 w/ parking, last 4/12), Dhupesh Jain 8879371555 row 2051 (1.20 w/ parking, only 5/12). New: Siddhesh More 9619102943 row 2057 (1.20 final, 21/12).
- PATTERN told to Keval: the team redials no-answer rows; rows where the buyer spoke and gave a budget drop off the list. Suggested a second list (stated budget, no visit date). Check whether any of the seven gets a call.
- Monday catch-up done: 72 dated notes on 21/12, the whole 18 Dec no-answer list redialled. Naresh Ahire 2094, Nandkishore 2093, Niikunj 2090, Pawan Jha 2092 all Ringing today. Smedha Kamble 2089: call back December end.
- Sonal Kothari 9819486092 (form 20 Dec 12:09PM): still NO row, no call. Old rows 252, 1834.
- Post-visit, nothing since 17 Dec: Hitesh Pandya (SVD 143, cut the call), Aakash Somaiya (SVD 142), Babita (SVD 141, "coming tomorrow evening" on 17/12, unconfirmed), Badiyani (SVD 139). Read SVD row trailing columns.
- Still skipped: Vipin Kulkarni 2012 (2BHK 1 cr), Suresh Jain 2058 (broker), Padmaja Shinde 2077 (1BHK 1 cr, walk-in client). Kalpana Marvadi 2041 not dialled 21/12. Manmeet Singh 2048 was do-not-call but got dialled 21/12 (Ringing). Arvind row 2026: coming January.
- Dated notes Dec: 13:65, 14:13, 15:27, 16:15, 17:77, 18:72, 19:0, 20:5, 21:72 at 7PM.
- 1BHK: today CTR 3.55%, 4 leads Rs 48; 7d (14-20) 8 leads Rs 197, CTR 2.70%. Hindi 30d: 30 leads Rs 225, freq 3.03. Do NOT suggest a pause. 2 of today's 3 reached 1BHK-ad leads wanted a 2BHK.
- 2BHK: today CTR 3.64%, 2 leads Rs 76; "36 Seconds" 3.42% after 1.32% on 20 Dec. 30d freq 3.25. Refresh still due, urgency off.
- Studio: 0 leads on 17, 18, 21 Dec (3 leads for Rs 1,222 in five days); CTR back to 2.59% from 1.75%. Said: if still dry Wednesday 23 Dec, look at it.
- Rolling 22 Nov-21 Dec: Rs 21,026, 97 leads. Phone-verified SVD 4 (Aakash, Hitesh, Roshani, Heena) = Rs 5,257; +Babita/Prem = Rs 4,205 (5.2%). Dec MTD Rs 14,371, 64 leads, 4 verified = Rs 3,593. 15-21 Dec: Rs 4,964, 31 leads, 3 visits. Sum windows from last30_daily_campaigns only (it includes today).
- 1BHK PRICE BAND STILL UNKNOWN: jinesh 1.10, Pawan 1.10, Roshani 1.0-1.1, Padmaja 1 cr. Asked Keval again.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 39). SVD 137 Shivdas still 9820900416. SVD 142 typed "Akash". SVD 145 typed "Heena thakkar".
- Pending with Keval: 1BHK price band; real all-in 2BHK price; 2BHK carpet area; Kapil floor; broker attribution (Suresh Jain, Jinal Chheda); Saturday cover; budget question on Studio form; time on notes; merge of dashboard fix.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 166/168. Malformed Created: rows 1979, 2011, 2052. Team stamps after-midnight leads with the previous date; match by phone, not Created.
- DASHBOARD FIX NOT ON MAIN: main's build_dashboard.py keeps only Source containing "facebook"/"facebbok", so it drops Laxman ("Fcaebook"). Fix sits on branch claude/wizardly-carson-b8nhv1. Needs Keval to merge.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~60s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance,disable_reason; hourly: insights with breakdowns=hourly_stats_aggregated_by_advertiser_time_zone.
