# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-12 (run, ~7PM IST Sat; filed as 2026-12-12 = run date per spec)
- HOT: Deepa Badiyani 8652462910 (row 2067, 2BHK form Fri 11 Dec 7:38PM, "Already visited client req 2bhk 1.60 budget") = almost certainly household of Jyotish Badiyani 8425873716 (SVD 139, visited 14 Nov). Asked Manjit sir to call. Check 13 Dec for a note on row 2067 or SVD 139. Do NOT count as a new visit.
- Sunday 13 Dec promised: Parul Thakkar 9821537334 row 2065 ("Details shared coming sunday", Studio, Mulund W), Chirag Shukla 1965 (no call since 6 Dec), Siddhesh More 2057 (call back Sunday). Look for SVD rows (can lag days).
- SKIPPED 4 DAYS RUNNING: Ravindra Mane 2038, Dhupesh Jain 2051, Prem Sharma 2025, Vipin Kulkarni 2012, Suresh Jain 2058. On 12 Dec the sweep went to Oct rows 1894-1937 instead (18 notes, 0 conversations). Escalated to Keval 4 times.
- No call back 12 Dec: Neha Sachin Sane 2064, Jigar Shah 2060. Unreached: Aakash Somaiya 9833644712 row 2068 (1BHK, within 3m, >1.2cr, Switch off), Ram Ram 9870547941 row 2066 (Studio, within 3m, Ringing; email suggests Sudam Gite), Rajendra Gajare 2054, Amrita Sane 2062/2039, Roshani Singh 2059. Still no "WA sent" in notes.
- Manmeet Singh 2048 (do-not-call) not yet marked Dead.
- Dated notes Dec: 4:55, 5:23, 6:77, 7:1, 8:85, 9:93, 10:5, 11:65, 12:18 as of 7PM (restate 12 Dec tomorrow).
- 11 Dec full: Rs 635, 2 leads (Deepa, Aakash, both after 7PM). 12 Dec at 7PM: Rs 448, 2 Studio leads (Parul 4:50AM, Ram Ram 10:15AM).
- 2BHK: daily CTR noise 1.2-4.5% on ~450 imps; 7d 2.36%, freq 2.05; 36 Seconds 30d freq 3.1. No new ad yet. Brief stands (parking angle).
- 1BHK: 7d CTR 2.94%. Hindi 30d freq 3.19. Gujarati no delivery. Studio healthy (30d Rs 186 CPL), today CPM Rs 282 vs 209 7d - watch.
- Rolling 13 Nov-12 Dec: Rs 20,453, 90 leads, 3 verified (Vidyanand 13 Nov, Jyotish 14 Nov, Laxman 19 Nov) = Rs 6,818 (3.3%); +Babita = Rs 5,113. Window = 30 days inclusive of run date: Vidyanand leaves on 13 Dec run, Jyotish on 14 Dec run -> ~Rs 20k with 1. Dec MTD Rs 7,920, 31 leads, 0 visits. Since 20 Nov: 23 days, Rs 15,689, 67 leads.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 30). SVD 137 Shivdas still 9820900416. Post-visit asks: Laxman 90L w/ parking, Babita 450+ carpet, Kapil 23k/sqft.
- Pending with Keval: Kapil floor; 1BHK price band; Suresh broker attribution; budget question on Studio form; time on notes; named owner for the skipped list.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 133/135. Malformed: rows 1979, 2011, 2052; row 2061 serial 890 should be 899. Rows 2065/2066 dated 11/12 but arrived 12 Dec.
- DASHBOARD FIX STILL NOT ON MAIN: build_dashboard.py matches only "facebook"/"facebbok"; fuzzy fix on branch claude/wizardly-carson-ocsvja.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~50s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance and /adsets?fields=name,effective_status,updated_time.
