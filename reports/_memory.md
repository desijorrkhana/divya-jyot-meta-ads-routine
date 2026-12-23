# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-23 (run, ~7PM IST Wed; filed as 2026-12-23 = run date per spec)
- 23 Dec at 7PM: Rs 508, 2 leads (Studio 1, 2BHK 0, 1BHK 1). Meta = CRM. 22 Dec full: Rs 719, 2 leads (Rajesh Achuthan 10:37PM was the late one). Refetch 23 Dec tomorrow.
- CALLING BACK: 78 dated notes on 23/12. 22/12 was never back-filled (still 1). Dated notes Dec: 17:77, 18:72, 19:1, 20:5, 21:76, 22:1, 23:78.
- ALL 78 calls went to no-answer rows. IN-BUDGET 2BHK, STATED, NOT CALLED (step 1 six reports running): Shelton Gracias 7039150179 row 2084 (1.20, one call 16/12), Reenu Danani 9987406811 row 2071 (1.41, 650+ sqft, 15/12), vishal kadam 9820941665 row 2072 (1.40, 16/12), Bharat Zambare 9653328977 row 1978 (1.30 w/ parking, 17/12), Ravindra Mane 9870439594 row 2038 (1.40 w/ parking, 4/12), Dhupesh Jain 8879371555 row 2051 (1.20 w/ parking, 5/12), Siddhesh More 9619102943 row 2057 (1.20 final, 21/12). NEW 23/12: Tushar Bhamre 8108105235 row 2087 (2BHK 1.20, details shared). Plus Priyanka Jaiswal 7400388305 row 2098 (1.30, "coming Sunday" = 27 Dec, no time, one call 21/12).
- Told Keval the call list is the problem, not capacity, and that he needs to hand the team the list. Check whether any of the 9 gets a 24/12 note.
- PAWAN JHA 9323946391 (SVD row 146, visited 22/12) and ROSHANI SINGH 7666727250 (SVD row 144, revisit 21/12): no note since. Check SVD trailing columns.
- Today's leads: Jayesh Mehta 9769691465 row 2104 (Studio, dead: not looking; row stamped 22/12, arrived 23/12 10:28AM); Vivekanand Bhargav / sanket joshi 9967241048 (1BHK ad, above 1.2 cr, 3-6 months, arrived 6:38PM, NO ROW at 7PM: check tomorrow). Rajesh Achuthan 9892592822 row 2103 (Studio, exploring, Busy).
- Within-3-months, never reached: Gopaln sharma 2102 (Ringing 22, 23), Sheetal Karani 2101 (Ringing 22, Busy 23), Naresh Ahire 2094 (Busy 23). jinesh Shah 2095 cut the call 21 and 23. Balkrishan Kale 2099 Busy 23.
- Sonal Kothari 9819486092 (form 20 Dec 12:09PM): still NO row (day 4). Old rows 252, 1834.
- Post-visit, nothing since 17 Dec: Hitesh Pandya (SVD 143), Aakash Somaiya (SVD 142), Babita (SVD 141), Badiyani (SVD 139). Heena Sota (SVD 145) dead.
- Still skipped: Vipin Kulkarni 2012 (2BHK 1 cr), Suresh Jain 2058 (broker), Padmaja Shinde 2077 (1BHK 1 cr), Jinal Chheda 2100 (broker). Arvind 2026: coming January. Kalpana Marvadi 2041 was called 23/12 (Ringing).
- 2BHK: 0 leads on 22 and 23 Dec; today CTR 1.81% on 9 clicks; "36 Seconds" 30d freq 3.26. Said: if 24 Dec is also blank, shift budget to connectivity hook or brief a new hook. No pause. 7d (16-22) 8 leads Rs 198.
- 1BHK: CTR 3.15% today, 1 lead; refresh trigger did not fire. 7d 12 leads Rs 136. Hindi 30d: 31 leads Rs 216, freq 3.07.
- Studio: a lead on each of 19-23 Dec. 7d 8 leads Rs 232, CTR 2.47%.
- Rolling 24 Nov-23 Dec: Rs 20,759, 94 leads. Phone-verified SVD 5 (Aakash, Hitesh, Roshani, Heena, Pawan) = Rs 4,152; +Babita/Prem = 6 = Rs 3,460 (6.4%). Dec MTD Rs 15,819, 69 leads, 5 verified = Rs 3,164. 17-23 Dec: Rs 4,805, 23 leads, 3 visits = Rs 1,602. Sum windows from last30_daily_campaigns only (it includes today).
- By ad: 4 of 5 verified visitors via 1BHK Hindi, Pawan via Studio. None via the 2BHK ad.
- Asked Keval about 25 Dec (Christmas) cover and whether one person does all the calling (3 thin days in 5: 19, 20, 22 Dec).
- Still open: Rikin Gandhi 9867932469 NO ROW (day 41). SVD 137 Shivdas still 9820900416. SVD 142 "Akash". SVD 145 "Heena thakkar". SVD 146 "budget not disclose" vs lead row 1.10. SVD 144 carries Pawan's remark.
- Pending with Keval: 1BHK price band; real all-in 2BHK price; 2BHK carpet area; Kapil floor; broker attribution; Saturday cover; budget question on Studio form; time on notes; merge of dashboard fix.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo) + Vivekanand (new, minutes old). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 170/173. Team stamps Created loosely (previous date); match by phone, not Created.
- contact_history gave 1 revision only on 23/12 (5:27PM), so speed-to-lead was day-level. If it is 1 again tomorrow, look at the revision fetch.
- DASHBOARD FIX NOT ON MAIN: main's build_dashboard.py drops Laxman ("Fcaebook"). Fix sits on branch claude/wizardly-carson-b8nhv1. Needs Keval to merge.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~15s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance,disable_reason; hourly: insights with breakdowns=hourly_stats_aggregated_by_advertiser_time_zone.
