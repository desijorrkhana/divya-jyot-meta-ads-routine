# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-26 (run, ~7PM IST Sat; filed under run date per spec).
- 26 Dec at 7PM: Rs 365, 3 leads (1/1/1). 25 Dec full: Rs 590, 4 leads. Refetch 26 Dec tomorrow. Last Saturday at the same hour: Rs 364.
- Dated notes (Facebook tab, Feedback onward): 23:220, 24:21, 25:97, 26:197 (at 7PM; 181 no answer). Call counts in reports before 25 Dec are too low (fetch was cut at col AG).
- NOTES ARE BACK-FILLED (Reenu's four, seen in revisions): say "no note logged", never "not called". Read SVD trailing cols before saying "no note after visit".
- VISITS: Vishal Kadam 9820941665 (SVD row 148, 26/12; lead row 2072 says 25/12; 2BHK 1.40 all in) and Reenu Danani 9987406811 (SVD 147, 25/12, 2BHK 1.41, wants 650+ sqft). Both 2BHK 36 Seconds. No post-visit note on either at 7PM.
- DUE: Priyanka Jaiswal 7400388305 row 2098 (2BHK 1.30) Sun 27 Dec, rang out 26/12. Roshani Singh (SVD 144) Tue 29 Dec with family. Vaibhav Trivedi 9987087448 row 2042 "next week" (missed 26/12). Dhruv 9137979893 row 2097 (2BHK 1.35) weekend 2-3 Jan? jinesh Shah 9869464201 row 2095 1 Jan. Niikunj gada 9867891240 row 2090 end December. Badiyani (SVD 139) after 14 Jan. Arvind 2026: January. Sushant Sawane 9819041097 row 1639 new year. Krutanjali Vaidya 8879369158 row 1981 (1BHK, discussing with family).
- IN-BUDGET 2BHK, no new note: Shelton Gracias 2084 (1.20), Bharat Zambare 1978 (1.30), Ravindra Mane 2038 (1.40), Dhupesh Jain 2051 (1.20), Siddhesh More 2057 (1.20), Tushar Bhamre 2087 (1.20).
- Warm, not reached: Uresh Parekh 9966101044 row 2114 (1BHK 95L), Sayli Varudkar 9769752533 row 2113 (2BHK 1.50), Gautam Patell 9820031059 row 2115 (2BHK), Manish 9833072889 row 2116.
- New 26 Dec: Chaitali Bhosale 8104200983 row 2119 (2BHK ad, wants 1BHK 85L), Bhumi Makhija 9892053640 row 2120 (1BHK, Rs 20,000/sqft, repeat), Neha J Joshi 9004864005 row 2121. Ajit Prabhu row 2118 out of town.
- Manisha Shah 8433782376: 3rd form 26/12 12:23PM (1BHK), old rows 1302 and 1855, no new row at 7PM. Check.
- Post-visit: Pawan Jha (SVD 146, 1BHK 1.10 final with parking), Hitesh Pandya (SVD 143, last 17/12), Babita (SVD 141, due 25/12 with husband, no visit logged). Aakash closed: layout.
- samir 9869027318: rows 1882 and 2070 disagree on 25/12 (after new year vs purchased).
- Studio ad: all 4 of the Studio leads since 24 Dec who stated a need wanted a 1BHK (7 leads in total). Suggested "studio" + Rs 87 lakh in the first line.
- Ads: 7d (19-25) Studio 14 leads Rs 126, 2BHK 7 Rs 223, 1BHK 12 Rs 132. 36 Seconds 30d freq 3.32. 1BHK CTR 1.79% on the part day of 26 Dec; refresh trigger is under 2% on full days.
- Rolling 27 Nov-26 Dec: Rs 20,587, 101 leads, 7 phone-verified = Rs 2,941; +Babita = 8 = Rs 2,573. Dec MTD Rs 17,746, 86 leads, 7 = Rs 2,535. Sum windows from last30_daily_campaigns only (includes today).
- Still open: Rikin Gandhi 9867932469 no row (form 12 Nov). Sonal Kothari 9819486092 no new row (form 20 Dec). SVD 137 wrong number. SVD 145 "Heena thakkar". SVD 146/147 "budget not disclose".
- Still skipped: Vipin Kulkarni 2012 (2BHK 1 cr), Suresh Jain 2058 (broker), Padmaja Shinde 2077 (1BHK 1 cr), Jinal Chheda 2100 (broker).
- Pending with Keval: 1BHK price band; all-in 2BHK price; 2BHK carpet area; Kapil floor; broker attribution; budget question on Studio form; time on notes; merge of dashboard fix (branch claude/wizardly-carson-b8nhv1; main drops Laxman "Fcaebook"). Saturday cover: 197 notes on 26 Dec vs 1 on 19 Dec, so dropped.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 188/190. Team stamps Created loosely; match by phone.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~80s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance,disable_reason; hourly: insights with breakdowns=hourly_stats_aggregated_by_advertiser_time_zone.
