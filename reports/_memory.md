# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-20 (run, ~7PM IST Sun; filed as 2026-12-20 = run date per spec)
- 20 Dec at 7PM: Rs 697, 5 leads (1BHK 3, Studio 1, 2BHK 1). Meta = CRM. 19 Dec full: Rs 443, 3 leads. Refetch 20 Dec tomorrow.
- TWO VISITS 20 Dec: Roshani Singh 7666727250 (SVD row 144, CRM 8 Dec, 1BHK) and Heena Sota 9867263243 (CRM 20 Dec 10:13AM, 1BHK Hindi ad, wants studio; "20/12/2026 Visit done" on lead row 2091, NO SVD ROW at 7PM). Check tomorrow: Heena's SVD row entered with the right phone? Post-visit calls to both?
- SATURDAY NOT WORKED: zero notes dated 19/12, no revision between Fri 7:01PM and Sun 10:51AM. Sat leads first called Sun morning (17-27h). Asked Keval to decide Saturday cover.
- Saturday spend dip is a pattern (Sat 587/415/434/548/443 vs weekdays 650-830, Sundays 900+). Added to spec. Do not flag a low Saturday.
- PREM SHARMA = BABITA: lead row 2025 "28/11/2026 Visit done" matches SVD 141 "Babita sharam (Prem)" 28/11 FB call. Prem is a CRM lead (27 Nov, 9769434384). Count that visit as traced to a form lead; drop Prem from the skipped list. Post-visit notes are on SVD 141.
- Today's leads: Nandkishore Pednekar 8879331968 row 2093 (Studio, 3-6m, Ringing); Naresh Ahire 9987548836 row 2094 (1BHK, within 3m, Ringing; old row 184 "not interested in Mulund" Apr); Niikunj gada 9867891240 row 2090 (2BHK re-lead, Ringing); Sonal Kothari 9819486092 (3rd form, NO new row; row 2095 holds only "Ringing", probably hers).
- Sat leads: Sanjay Dangat row 2088 dead; Pawan Jha 9323946391 row 2092 WARM (Studio ad, wants 1BHK 1.10, "coming next week"); Smedha Kamble 7506252480 row 2089 (2BHK within 3m, Thane, call back December end).
- IN-BUDGET 2BHK, no call all weekend: Shelton Gracias 7039150179 row 2084 (1.20, one call), Bharat Zambare 9653328977 row 1978 (1.30 w/ parking, last 17/12), vishal kadam 9820941665 row 2072 (1.40, last 16/12), Reenu Danani 9987406811 row 2071 (1.41, 650+ sqft, only call 15/12).
- Last dial 18 Dec no answer: Ankit Khona 2086, Raj Thakkar 1986, samir 2070, Kapil Chheda 2055, Parul Thakkar 2065, and the 3-attempt list (Anil Panchal 2078, Lautan B Prasad 2079, Hitesh Chheda 2080, Pushkaraj Mungale 2076, Dnyandeo Sawant 2074, Nagesh Sawant 2082, Swati Khaire 2083, Parita Dharamsey 2085). Dialled 20 Dec: Kalpana Marvadi 2041 Busy, Tushar Bhamre 2087 Busy.
- Post-visit, nothing since 17 Dec: Hitesh Pandya (SVD 143), Aakash Somaiya (SVD 142), Babita (SVD 141), Badiyani (SVD 139). Read SVD row trailing columns.
- Still skipped (no dial since first note): Ravindra Mane 2038, Dhupesh Jain 2051, Vipin Kulkarni 2012, Suresh Jain 2058. Padmaja Shinde 2077 no call since 16 Dec. Manmeet Singh 2048 do-not-call, row open.
- Dated notes Dec: 13:65, 14:13, 15:27, 16:15, 17:77, 18:72, 19:0, 20:5 at 7PM (plus 7 undated first calls on new rows).
- 1BHK: today CTR 3.27%, 3 leads Rs 84; 7d (13-19) 6 leads Rs 262, CTR 2.68%. Hindi carries it. Do NOT suggest a pause. Both 20 Dec visits came from it.
- Studio: today CTR 1.83% (week low), 1 lead; 7d 7 leads Rs 250, CTR 2.50%. Watch tomorrow.
- 2BHK: CTR 2.05, 2.20, 2.74, 1.81 on 17-20 Dec. 36 Seconds 1.52% today, 30d 21 leads Rs 222, freq 3.22. Said the new hook is now due.
- Rolling 21 Nov-20 Dec: Rs 20,851, 91 leads. Phone-verified SVD 3 (Aakash, Hitesh, Roshani) = Rs 6,950; +Heena = 5,213; +Babita/Prem = 4,170 (5.5%). Dec MTD Rs 13,608, 58 leads, 3 verified = Rs 4,536; +Heena 3,402. Sum windows from last30_daily_campaigns only (it includes today).
- Three live 1BHK asks at Rs 1.0-1.1 cr (Roshani, Pawan, plus Padmaja 1 cr). 1BHK PRICE BAND STILL UNKNOWN: asked Keval again, called it the most useful number.
- Check: SVD 144 remark "budget 1.10 Coming next week" duplicates Pawan Jha's note (Roshani's row says 1 cr). Row 2091 Heena has Smedha's email.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 38). SVD 137 Shivdas still 9820900416. SVD 142 typed "Akash".
- Pending with Keval: 1BHK price band; real all-in 2BHK price; 2BHK carpet area; Kapil floor; Suresh broker attribution; Saturday cover; budget question on Studio form; time on notes; merge of dashboard fix.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 160/162. Malformed Created: rows 1979, 2011, 2052. Team stamps leads with the previous date; match by phone, not Created.
- DASHBOARD FIX NOT ON MAIN: main's build_dashboard.py keeps only Source containing "facebook"/"facebbok", so it drops Laxman ("Fcaebook"). Fix sits on branch claude/wizardly-carson-b8nhv1. Needs Keval to merge.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~35s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance,disable_reason; hourly: insights with breakdowns=hourly_stats_aggregated_by_advertiser_time_zone.
