# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-25 (run, ~7PM IST Fri; filed under run date per spec). NO RUN on 24 Dec.
- FETCH FIX: facebook_tab was cut at col AG while the tab has 47 cols; now reads the whole tab. ALL call counts in reports before 25 Dec are too low. True dated notes Dec: 14:15, 15:62, 16:15, 17:81, 18:101, 19:1, 20:15, 21:85, 22:1, 23:222, 24:22, 25:91 (at 7PM). Do not quote the old series (77/72/78).
- NOTES ARE BACK-FILLED: Reenu's 14/17/18/21 Dec notes were all typed between 24 Dec 7:11PM and 25 Dec 11:09AM (seen in Drive revisions). Say "no note logged", never "not called".
- 25 Dec at 7PM: Rs 435, 3 leads (1/1/1). 24 Dec full: Rs 724, 8 leads (Studio 4, 2BHK 2, 1BHK 2). 23 Dec full: Rs 755, 4 leads. Refetch 25 Dec tomorrow.
- VISIT: Reenu Danani 9987406811 (SVD row 147, 25/12, 2BHK 1.41, wants 650+ sqft, via 2BHK 36 Seconds). Check SVD trailing cols for feedback.
- DUE: Vaibhav Trivedi 9987087448 row 2042 "coming tomorrow morning" = Sat 26 Dec. Priyanka Jaiswal 7400388305 row 2098 (2BHK 1.30) Sun 27 Dec, no time. Dhruv 9137979893 row 2097 (2BHK 1.35) "next week Sat Sun" (2-3 Jan?). jinesh Shah 9869464201 row 2095 call back 1 Jan. Krutanjali Vaidya 8879369158 row 1981 (1BHK, discussing with family).
- IN-BUDGET 2BHK, no new note: Shelton Gracias 2084 (1.20), vishal kadam 2072 (1.40), Bharat Zambare 1978 (1.30), Ravindra Mane 2038 (1.40), Dhupesh Jain 2051 (1.20), Siddhesh More 2057 (1.20), Tushar Bhamre 2087 (1.20), Priyanka 2098 (1.30).
- New warm: Uresh Parekh 9966101044 row 2114 (1BHK 95L, Mulund, within 3 mo), Sayli Varudkar 9769752533 row 2113 (2BHK 1.50), Gautam Patell 9820031059 row 2115 (2BHK, no budget). Not reached: Manish 9833072889 row 2116, Dhanraj 2117, Alpa Desai 2107, Ranjit Kadam 2105, Gopaln sharma 2102, Naresh Ahire 2094.
- Ajit Prabhu 7039731029 row 2118 (Studio, within 3 mo, arrived 25/12 3:35PM): no note at 6:45PM. Check.
- Post-visit, no note: Pawan Jha (SVD 146, 22/12), Roshani Singh (SVD 144, revisit 21/12), Hitesh Pandya (SVD 143, last 17/12), Babita (SVD 141, last 17/12), Badiyani (SVD 139, last 17/12). Aakash closed: did not like layout.
- samir 9869027318: rows 1882 and 2070 disagree on 25/12 (after new year vs purchased).
- Closed: Sheetal Karani, Vivekanand Bhargav, Ram Vishwakarma, Pramod Vora, Rajesh Kapoor, Seema Hemani.
- Studio ad: 3 of 4 leads on 24 Dec wanted a 1BHK (45/65/85L). Suggested "studio" + Rs 87 lakh in the first line. Watch whether it repeats.
- 2BHK: 36 Seconds 30d freq 3.28; blank run ended. 7d (18-24) 6 leads Rs 259. 1BHK 7d 11 leads Rs 149, CTR 2.63% (refresh trigger: under 2%). Studio 7d 12 leads Rs 148.
- Rolling 26 Nov-25 Dec: Rs 20,682, 100 leads, 6 phone-verified = Rs 3,447; +Babita = 7 = Rs 2,955. Dec MTD Rs 17,225, 82 leads, 6 = Rs 2,871. Sum windows from last30_daily_campaigns only (includes today).
- Still open: Rikin Gandhi 9867932469 no row (form 12 Nov). Sonal Kothari 9819486092 no new row (form 20 Dec). SVD 137 wrong number. SVD 145 "Heena thakkar". SVD 146/147 "budget not disclose".
- Still skipped: Vipin Kulkarni 2012 (2BHK 1 cr), Suresh Jain 2058 (broker), Padmaja Shinde 2077 (1BHK 1 cr), Jinal Chheda 2100 (broker). Arvind 2026: coming January.
- Pending with Keval: 1BHK price band; all-in 2BHK price; 2BHK carpet area; Kapil floor; broker attribution; Saturday cover; budget question on Studio form; time on notes; merge of dashboard fix (branch claude/wizardly-carson-b8nhv1; main drops Laxman "Fcaebook").
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 184/186. Team stamps Created loosely; match by phone.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~80s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance,disable_reason; hourly: insights with breakdowns=hourly_stats_aggregated_by_advertiser_time_zone.
