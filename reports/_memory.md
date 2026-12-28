# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-28 (run, ~7PM IST Mon; filed under run date per spec).
- 28 Dec at 7PM: Rs 531, 1 lead (1BHK, Jui Vaat repeat). 27 Dec full: Rs 893, 11 leads. Two one-lead days in a row = look closer; CTR was normal.
- 2BHK PRICE: Vishal Kadam (1.40 all in) lost 28/12: layout, construction, "out of budget". Tushar Shinde 1.20 marked "Out of budget". Do NOT call 1.20 names "in budget" again until Keval confirms the all-in price. 1.20: Shelton 2084, Dhupesh 2051, Siddhesh 2057, Tushar Bhamre 2087. Still worth a call: Ravindra Mane 2038 (1.40), Bharat Zambare 1978 (1.30).
- DUE: Roshani Singh 7666727250 (SVD 144) Tue 29 Dec with family. Balkrishan Kale 9850045444 row 2099 (2BHK) ~30 Dec. Adv Swapnil row 1999 ~30 Dec. Niikunj gada 2090 end December. jinesh Shah 2095 1 Jan. Dhruv 2097 (1.35) and Chaitali Bhosale 2119 (1BHK 85L) weekend 2-3 Jan. "Next week", no slot: Aashish Vora 9819275007 row 2129 (2BHK 1.50), Nayan Shah 9987689576 row 2132 (2BHK 1.50), Vaibhav Trivedi 2042. Nilesh Rajpure 2036 (1BHK), Sushant Sawane 1639, Kapil Chheda 2055 after new year. Arvind 2026 January. Badiyani (SVD 139, Deepa rows 2067/2126) after 14 Jan. Krutanjali Vaidya 1981.
- VISITS: Reenu Danani 9987406811 (SVD 147, 1.41, 650+ sqft) no post-visit note as of 28 Dec 7PM. Hitesh Pandya (SVD 143) no verdict. Pawan Jha (SVD 146, 1BHK 1.10 final with parking). Babita (SVD 141) quiet since 25/12. Aakash and Vishal closed.
- Sunday 27 Dec leads not spoken to: Jui Vaat 2122 (also filled 1BHK form 28/12 5AM, no separate row), kanti 2124, Dhaval Savla 2125, Alisha 2128, Ajay Barbhaya 2130 (old row 1391). Bakula Pandya 2127 wants 2BHK, budget unknown. Manisha Shah 2123 busy.
- Reached 28/12: manish 9833072889 row 2116 (2BHK, form 1.5-1.75). Warm, no answer: Uresh Parekh 2114 (1BHK 95L), Sayli Varudkar 2113 (2BHK 1.50), Gautam Patell 2115 (2BHK).
- BROKER OVERLAP: Priyanka Jaiswal 2098 ("already visited with broker on 1bhk 439"), Suresh Jain 2058, Jinal Chheda 2100. Asked Keval for a rule. Not counted as visits.
- Dated notes: 23:220, 24:21, 25:97, 26:197, 27:0, 28:137. Sunday notes 1 Nov-27 Dec: 142,0,70,2,0,79,66,15,0; still 0 for 27 Dec on refetch. Sunday leads get first notes only on Monday (by 1:32PM).
- NOTES ARE BACK-FILLED: say "no note logged", never "not called". Read SVD trailing cols before saying "no note after visit".
- "FB Call" tab (direct callers) is NOT in fetch_all.py; read by hand. No 28/12 notes there. Quiet: Purvi Thakkar 7977710780 (2BHK 1.50), Giri 9602212134 (1BHK), Jwala Singh 9222220083 (2BHK).
- samir 9869027318: rows 1882 and 2070 disagree (after new year vs purchased).
- Studio ad: Studio leads keep asking for a 1BHK. Suggested "studio" + Rs 87 lakh in the first line.
- Ads: 7d (21-27) Studio 13 leads Rs 136, 2BHK 11 Rs 142, 1BHK 15 Rs 104. 36 Seconds 30d freq 3.36, 28 leads, 2 visits; "connectivity" hook Rs 1,039, 1 lead (suggested replacing it).
- Rolling 29 Nov-28 Dec: Rs 20,990, 108 leads, 7 visits = Rs 2,999. Dec MTD Rs 19,226, 98 leads, 7 = Rs 2,747. Sum windows from last30_daily_campaigns only (includes today).
- Still open: Rikin Gandhi 9867932469 no row (form 12 Nov). Sonal Kothari 9819486092 no new row (form 20 Dec). SVD 137 wrong number. SVD 145 "Heena thakkar". SVD 146/147 "budget not disclose".
- Still skipped: Vipin Kulkarni 2012 (2BHK 1 cr), Padmaja Shinde 2077 (1BHK 1 cr).
- Pending with Keval: 1BHK price band; all-in 2BHK price; 2BHK carpet area; Kapil floor; broker rule; budget question on Studio form; time on notes; named Sunday caller; merge of dashboard fix (branch claude/wizardly-carson-b8nhv1; main drops Laxman "Fcaebook").
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 200/202. Team stamps Created loosely; match by phone.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~80s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance,disable_reason; hourly: insights with breakdowns=hourly_stats_aggregated_by_advertiser_time_zone.
