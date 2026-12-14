# Routine memory - read at the start of every run, update at the end
# Rewritten fresh each run (spec: keep under ~40 lines). Older daily blocks live in git history and in reports/*.md.

## Added 2026-12-14 (run, ~7PM IST Mon; filed as 2026-12-14 = run date per spec)
- DELIVERY HALT: all 3 campaigns stopped ~9:15AM IST 14 Dec. Zero impressions 10AM-7PM, Rs 153 by 7PM (vs Rs 658 on 13 Dec). account_status 1, disable_reason 0, balance 62268, spend_cap 0, all campaigns/adsets/ads ACTIVE, no rules, last billing charge 13 Dec Rs 1,000 ok. Cause not visible via API. Keval notified (push + Telegram). FIRST THING 15 Dec: hourly breakdown (insights breakdowns=hourly_stats_aggregated_by_advertiser_time_zone) for 14 and 15 Dec; did delivery resume, and when.
- samir 9869027318: Studio form 14 Dec 5:09PM (within 3m), row 2070, reached same day "details shared", budget not disclosed. Re-lead of 15 Oct 1BHK row 1882 (21 dials, Cold). Meta showed 0 leads for 14 Dec at 7PM; check whether it credits him later. Track next call.
- Roshani Singh 7666727250 row 2059: 1BHK 1cr, coming Sat/Sun (19-20 Dec). Kapil Chheda row 2055: call back Fri 18 Dec. Hitesh Pandya 2004: next week call back. dishapeer 2050: ~28 Dec.
- Badiyani family: CLOSED as an escalation. Worked on SVD row 139 (Jyotish 8425873716): 12/12 third visit done, 13/12 Manjeet sir connected. Deepa's own row 2067 stays empty. LESSON: for a family with two numbers read both rows (and SVD) before saying uncalled. Repeat visit, not a new visit.
- Aakash Somaiya SVD 142: Source/serial fixed; 14/12 Ringing. Budget still unknown.
- Jigar Shah 2060 = broker. Manmeet Singh 2048 do-not-call, not dialled 14 Dec, not marked Dead.
- No call: Chirag Shukla 1965 since 6 Dec. Parul Thakkar 2065 switched off 14 Dec, no visit row.
- SKIPPED 6 DAYS RUNNING: Ravindra Mane 2038, Dhupesh Jain 2051, Prem Sharma 2025, Vipin Kulkarni 2012, Suresh Jain 2058. 14 Dec sweep ran 2054-2069 and stepped over 2058. Escalated 6 times.
- Dated notes Dec: 4:55, 5:23, 6:77, 7:1, 8:85, 9:93, 10:5, 11:65, 12:21, 13:65, 14:12 as of 7PM.
- 13 Dec full: Rs 906, 1 lead. 14 Dec at 7PM: Rs 153, Meta 0 leads, CRM 1.
- 2BHK weakest on 7d: CTR 2.21%, CPL Rs 391, freq 2.12; 36 Seconds 30d freq 3.08. No new ad. Brief stands (parking angle) but only after delivery is back.
- 1BHK: CPM Rs 369 on 13 Dec (7d Rs 292), second high day. Hindi 30d freq 3.18. Studio 30d Rs 191 CPL.
- Rolling 15 Nov-14 Dec: Rs 20,628, 84 leads, 2 verified (Laxman 19 Nov, Aakash 13 Dec) = Rs 10,314 (2.4%); +Babita = Rs 6,876. Laxman leaves on 19 Dec run. Dec MTD Rs 9,078, 32 Meta leads (33 CRM), 1 visit.
- Still open: Rikin Gandhi 9867932469 NO ROW (day 32). SVD 137 Shivdas still 9820900416. Post-visit asks: Laxman 90L w/ parking, Babita 450+ carpet, Kapil 23k/sqft.
- Pending with Keval: Ads Manager check on the halt; Kapil floor; 1BHK price band; Suresh broker attribution; budget question on Studio form; time on notes; named owner for the skipped list; merge of dashboard fix.
- Integrity: forward 4 standing (Rikin, Milind Jadhav, Latasha Parab, Vijay Gopalani typo). Reverse 3 (Vijay typo, Hetal Satra, Narendra Thakkar). Match since 1 Nov 135/137. Malformed: rows 1979, 2011, 2052; row 2061 serial 890 should be 899.
- DASHBOARD FIX NOT ON MAIN: main's build_dashboard.py (line ~211) keeps only Source containing "facebook"/"facebbok", so it drops Laxman ("Fcaebook"). Aakash now shows (Source filled). Fix sits on branch claude/wizardly-carson-b8nhv1. Needs Keval to merge.
- Setup: python3 -m pip install --ignore-installed cffi cryptography google-api-python-client google-auth google-auth-httplib2 openpyxl; fetch ~50s. Scheduler asks yesterday's date: file under run date. CLAUDE.md = CLAUDE-crossref-routine.md. Account check: GET /act_<id>?fields=account_status,balance,disable_reason and /activities?since=... for billing events.
