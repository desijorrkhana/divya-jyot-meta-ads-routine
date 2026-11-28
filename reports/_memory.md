# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-11-28 (run, ~7PM IST Sat; filed as 2026-11-28 = run date per spec)
- UNCALLED at 7PM 28 Nov (rows 2027-2029, no Feedback): Jigna Shah Vira 9920993006 (Studio, within 3m, arrived Fri 10:05PM), Mahendra d shah 9022810809 (Studio, within 3m, Fri 10:56PM; old row 179 Sept 2025, "Not interested" 26/4/26), Sushil Bathija 9769500510 (Studio, exploring, Sat 7:54AM). Rows typed Sat 4:14-5:44PM. Check when first notes appear.
- No call notes written 28 Nov at all (sheet edits were row adds only). Batch days so far: Wed 25, Fri 27. Check whether Sun 29 / Mon 30 gets a batch.
- Rakesh Dhopat 8097507202 promised visit 28 Nov: NO SVD row at 7PM (row 140 Laxman still last). SVD can lag a day: recheck for row 141. Budget 65L < Studio 87L.
- Best open leads, no second note yet: Arvind 7506259429 (2BHK, within 3m, 1.5cr, Navi Mumbai), Prem Sharma 9769434384 (1BHK, 1.2cr, Mulund).
- Unreached single dial 27 Nov: Manoj Thakker 9323408101, Vinit Soni 9167532959 (both within 3m), Chitra Fule 9594075692. Vilas Shah row 2024 "MC BC" only.
- Redials still zero: dated notes 19 Nov 76, 20 Nov 7, 21-28 Nov 0 (eight days). Last dated SVD note 20 Nov.
- Overdue: Jagdish Newalkar 9833604080 (due 27 Nov). Sapna Tiwari 9324577748. Kapil Dalvi 9820767161. Vipin Kulkarni 9769930080. No second try: Meghana Joshi 9930855319, Sanjay Bhavsar 9619588264, Manisha N. Kanchan 9082009254, Sadhana 9773044313, Kabita Deore 7350894162.
- 28 Nov so far: Rs 345, 1 lead (Studio). 27 Nov full day: Rs 661, 4 leads (Studio 2, 2BHK 1, 1BHK 1). 28 Nov 7PM spend 25% under 27 Nov 7PM (Rs 460); all campaigns delivering.
- Window 29 Oct-28 Nov: Rs 21,210, 99 leads, 7 verified visits = Rs 3,030 (7.1%). Nov MTD Rs 19,497, 94 leads, 6 visits = Rs 3,249 (6.4%). No visit since Laxman 19 Nov; 20-28 Nov Rs 5,935, 26 leads, 0 visits. Rajesh Bhinde 31 Oct rolls out on 1 Dec (window drops to 6 visits unless a new one lands).
- Promised visits not logged: Mamta Sahal 9820837510, Jyotish Badiyani 8425873716 (no note since 20/11), Narendra Amratlal Shah 9892938080 ("next week" ends Sun 29 Nov). Piyush Kasiyani 8898090909, Nandkumar Vatare 9029952687: no second note.
- One-dial-only within-3m leads: Rajesh Pawar 8459089972, Hitesh Pandya 7977228181, Harshada Nare Gaonkar 8422074324 (since 13 Nov).
- Still open: Rikin Gandhi 9867932469 NO ROW (day 16). Ashok Thakkar no note since 11/11. Mitesh Madnani since 13/11. Ankit Rai since 17/11. Laxman post-visit one call 20/11. Vidyanand Pathak none since 16 Nov. SVD row 137 Shivdas still 9820900416.
- Ads 7d (21-27 Nov) CPL: 1BHK Rs 165 (CTR 3.08), Studio Rs 227 (CTR 2.53), 2BHK Rs 398 (CTR 2.90). 28 Nov CTR: Studio 3.25, 2BHK 2.81, 1BHK 2.26 (lowest of week, 398 impressions; watch one more day). Hindi 30d freq 3.17, only real 1BHK ad. 2BHK Legacy hook 30d Rs 708/lead (2 leads), starved, still ON.
- Repeat form-fillers this week: Mahendra Shah, Prem Sharma, Vilas Shah (all old Dead/Cold rows). Studio form still tells nothing about budget/config.
- Pending with Keval: 1BHK price band; budget/config question on Studio form; Legacy hook off; second 1BHK creative; first-call rule (same day before 6PM, by 11AM otherwise).
- Integrity: forward misses 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 unchanged. Status column blank on rows 2010+ (20 leads). Team types Created a day early (row 2029 says 27/11 for a 28 Nov arrival). Malformed: row 2011 "23/112026", row 1979 "1111/2026": list recent rows by phone match or row position, never by date filter.
- DASHBOARD FIX STILL NOT ON MAIN: build_dashboard.py line 211 matches only "facebook"/"facebbok"; fuzzy fix lives on branch claude/wizardly-carson-ocsvja. Re-flagged 28 Nov.
- Revision history: 5 revisions in the 2-day window on 28 Nov (28 Nov 4:14PM, 5:44PM newest). contact_history brackets for repeat phones (Mahendra, Prem, Vilas) describe OLD rows: ignore.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl, then fetch (first try, ~37s). Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account status via direct Graph call: 1 (active).
