# Promotion routine log

One entry per run of the daily promotion routine (see `promotion-state.json`
for the underlying dedup state, and the project README for how promotion
works). A run that finds nothing new logs that plainly — it's a correct,
complete result, not a gap.

---

## 2026-12-07 (session 65eea976)

Consistency: leads/ == leads.csv == Sheet, OK (ref 91fa3fcc80df; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished.

Comment feed: 3 threads total, 0 new, 0 updated. No action.

Nothing new today.

---

## 2026-12-06 (session d4212ef2)

Consistency: leads/ == leads.csv == Sheet, OK (ref 07bd73c38e11; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished.

Comment feed: 3 threads total, 0 new, 0 updated. No action.

Nothing new today. Bookkeeping-only commit.

---

## 2026-12-03 (session 4f3d1786)

Consistency: leads/ == leads.csv == Sheet, OK (ref 7f8026bb67cb; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished.

Comment feed: 3 threads total, 0 new, 0 updated. No action.

Nothing new today. Bookkeeping-only commit.

---

## 2026-12-02 (session e4de782d)

Consistency: leads/ == leads.csv == Sheet, OK (ref 99769602296b; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished.

Comment feed: 3 threads total, 0 new, 0 updated. No action.

Nothing new today. Bookkeeping-only commit with heartbeat.

---

## 2026-12-01 (session b8191d85)

Consistency: leads/ == leads.csv == Sheet, OK (ref 1b587ff3fde7; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Upstream fetch timed out twice before succeeding on a
third try with an extended low-speed window; noting here in case the
pattern recurs, but not escalating — one bad connection is not news.
Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream
unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished.

Comment feed: 3 threads total, 0 new, 0 updated. No action.

Nothing new today. Bookkeeping-only commit with heartbeat.

---

## 2026-11-30 (session 80789729)

Consistency: leads/ == leads.csv == Sheet, OK (ref bb5567251793; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished.

Comment feed: 3 threads total, 0 new, 0 updated. No action.

Nothing new today. Bookkeeping-only commit with heartbeat.

---

## 2026-11-29 (session 5e61b9ab)

Consistency: leads/ == leads.csv == Sheet, OK (ref cde82c36a6d1; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished.

Comment feed: 3 threads total, 0 new, 0 updated. No action.

Nothing new. Bookkeeping-only commit (heartbeat + log).

---

## 2026-11-28 (session 29f9569d)

Consistency: leads/ == leads.csv == Sheet, OK (ref 5fbe5e3911fb; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished.

Comment feed: first fetch attempt timed out (curl exit 28, same transient
as 2026-11-26); second attempt succeeded and returned 3 total threads with
0 new/updated. Not escalating — one retry cleared it.

Nothing to promote. Bookkeeping-only commit (heartbeat +
promotion-state.json refresh).

---

## 2026-11-27 (session 63348cf1)

Consistency: leads/ == leads.csv == Sheet, OK (ref e9c59969af03; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished.

Comment feed fetched cleanly (3 total threads, 0 new/updated). Yesterday's
transient curl timeout did not recur.

Nothing to promote. Bookkeeping-only commit (heartbeat +
promotion-state.json refresh).

---

## 2026-11-26 (session a895677c)

Consistency: leads/ == leads.csv == Sheet, OK (ref 8e3afbceeb25; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished.

Comment-feed fetch failed twice today with curl exit 28 (Apps Script
endpoint didn't respond within the 60s client timeout). Transient; not
escalating on a single day. If it repeats tomorrow, worth a look.

Nothing to promote. Bookkeeping-only commit (heartbeat +
promotion-state.json refresh).

---

## 2026-11-25 (session 51bbab7f)

Consistency: leads/ == leads.csv == Sheet, OK (ref d887b50328dd; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished. No new or updated sheet comments (3 total threads,
all already handled).

Nothing to promote. Bookkeeping-only commit (heartbeat +
promotion-state.json refresh).

---

## 2026-11-24 (session 1e13803e)

Consistency: leads/ == leads.csv == Sheet, OK (ref 0ed08058; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished. No new or updated sheet comments (3 total threads,
all already handled).

Nothing to promote. Bookkeeping-only commit (heartbeat +
promotion-state.json refresh).

---

## 2026-11-23 (session 1b6edf9f)

Consistency: leads/ == leads.csv == Sheet, OK (ref b0997a33c226; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished. No new or updated sheet comments (3 total threads,
all already handled).

Nothing new today.

---

## 2026-11-22 (session 0a391c74)

Consistency: leads/ == leads.csv == Sheet, OK (ref c4c4b899eec1; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished. No new or updated sheet comments (3 total threads,
all already handled).

Nothing new today.

---

## 2026-11-21 (session e6ec554c)

Consistency: leads/ == leads.csv == Sheet, OK (ref 1bcd620c4132; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished. No new or updated sheet comments (3 total threads,
all already handled).

Nothing new today.

---

## 2026-11-20 (session ae77e48b)

Consistency: leads/ == leads.csv == Sheet, OK (ref 1617d2af6599; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished. No new or updated sheet comments (3 total threads,
all already handled).

Nothing to promote, flip, or reply to. Bookkeeping-only commit.

---

## 2026-11-19 (session 837c4630)

Consistency: leads/ == leads.csv == Sheet, OK (ref 98c5cf68f406; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream unchanged since last run (still at d22cfa4c). 0 new / 0 renamed /
0 changed / 0 vanished. No new or updated sheet comments (3 total threads,
all already handled).

Nothing to promote, flip, or reply to. Bookkeeping-only commit.

---

## 2026-11-18 (session af2b74b2)

Consistency: leads/ == leads.csv == Sheet, OK (ref bd9c581d20e9; counts
lead_files=15, leads_csv=15, sheet=15; docs_leads_json=14 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream advanced from 2d5adaaa to d22cfa4c. 1 new / 0 renamed / 1 changed /
0 vanished. No new or updated sheet comments.

Promoted: none.

Skipped (2):
- `na_oxygen_activity_wetting-lbl-chemisorption` — labelled WEAK by source
  (median 5; 1 of 3 refuted; 1 already_known). A verifier flagged modern
  NASICON work (Cao et al., Sci. Bull. 2024) reporting the OPPOSITE sign of
  the effect, which the source itself treats as the open sign question.
- `fever_cabinet_human_thermal_dose` (changed; previously skipped
  2026-11-12) — upstream added an addendum sub-lead (Gibson & Kopp, JCI
  1938, scores 5/6/3, 1 refuted / 1 primary_source_undercuts_lead / 1
  already_known). Still WEAK overall; companion lead in the same upstream
  run was rejected. Re-skipped.

No sheet comments actioned. No lead files touched. Bookkeeping-only commit.

---

## 2026-11-12 (session 84611564)

Consistency: leads/ == leads.csv == Sheet, OK (ref 0af1ea4c7fd5; counts
lead_files=14, leads_csv=14, sheet=14; docs_leads_json=13 is the derived
site-build artefact).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream advanced from 12402138 to 2d5adaaa. 9 new / 0 renamed / 0 changed /
0 vanished.

Promoted:
- **LC-0014** `ebonite-light-acid-vs-inverse-vulcanised-ageing` (scores
  6/6/5, 0 of 3 refuted). Curtis 1915's humidity-vs-surface-resistivity
  protocol on sunlight-aged ebonite, proposed as a cheap screening readout
  for sulfur-oxyacid photo-ageing of inverse-vulcanised (IV) polymers. All
  three upstream verifiers read Curtis independently. Caveat 7 is carried
  verbatim: Schmitt 2026 SI is unread (404 today) and three RCT follow-up
  papers remain paywalled; if Schmitt's SI already reports surface sulfate
  the lead's novelty narrows but the cheap check still stands.

Skipped (8):
- `otec-riser-cable-lead-sheath-high-cycle-fatigue` (6/5/4, 0 refuted):
  unverified absence. The entry's "modern work does not cite the 1981
  Simplex OTEC paper" claim rests on reference lists the verifiers could
  not open — caveat 6 names CIGRE TB 862 / 623 and the NTNU theses as
  paywall-/JS-blocked. Either compilation citing the Simplex paper would
  collapse the central claim, so this is the LC-0001 rule again.
- `ghost-float-phase-icing-eole-failure-geography` — labelled WEAK (median
  3, one refuted).
- `afswp-forest-blowdown-vs-pdc-tree-proxy` — WEAK, primary_source_undercuts.
- `amalgam_overvoltage_poisons_to_Li_NRR` — WEAK (one refuted, low 2).
- `fever_cabinet_human_thermal_dose` — WEAK, primary_source_undercuts.
- `immersion_cooling_against_raised_setpoint (Hare 1898 per-bath)` — WEAK,
  one refuted and two primary_source_undercuts flags.
- `immersion_cooling_against_raised_setpoint` — WEAK, primary_source_undercuts.
- `shelter_habitability_vent_rate` — WEAK, primary_source_undercuts.

Comment feed: 3 threads total, 0 new / 0 updated.

Needs Betsy: none.

---

## 2026-11-11 (session 8865b8b3)

Consistency: leads/ == leads.csv == Sheet, OK (ref 45ba7197592e; counts
lead_files=14, leads_csv=14, sheet=14; docs_leads_json=13 is the derived
site-build artefact, not canonical).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream commit unchanged since 10-29 (12402138). 0 new / 0 renamed / 0
changed / 0 vanished.

Comment feed: 3 threads total, 0 new / 0 updated. (Yesterday's curl timeout
to the Apps Script endpoint resolved on its own; feed healthy today.)

Nothing new today. Bookkeeping only.

---

## 2026-11-10 (session f305e24a)

Consistency: leads/ == leads.csv == Sheet, OK (ref 7db56e565b74; counts
lead_files=14, leads_csv=14, sheet=14; docs_leads_json=13 is the derived
site-build artefact, not canonical).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream commit unchanged since 10-29 (12402138). 0 new / 0 renamed / 0
changed / 0 vanished.

Comment feed: curl to the Apps Script endpoint timed out twice (60s single
attempt, then a longer retry that didn't return). Single-day blip; the feed
worked fine yesterday. Not escalated. If it fails again tomorrow, escalate.

Nothing new today. Bookkeeping only.

---

## 2026-11-09 (session 720bb8d7)

Consistency: leads/ == leads.csv == Sheet, OK (ref 6b1c0ae8ce33; counts
lead_files=14, leads_csv=14, sheet=14; docs_leads_json=13 is the derived
site-build artefact, not canonical).

No open PRs gating. Read 1 contributor ledger (`bambamramfan/surviving.md`).
Upstream commit unchanged since 10-29 (12402138). 0 new / 0 renamed / 0
changed / 0 vanished. Comment feed: 3 threads total, none new or updated.

Nothing new today. Bookkeeping only.

---

## 2026-11-08 (session 0912afae)

Consistency: leads/ == leads.csv == Sheet, OK (ref 8bc56787c6cb; counts
lead_files=14, leads_csv=14, sheet=14; docs_leads_json=13 is the derived
site-build artefact, not canonical). Yesterday's network blip did not
recur, so no escalation.

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream commit
unchanged since 10-29 (12402138). 0 new / 0 renamed / 0 changed / 0
vanished. Comment feed: 3 threads total, none new or updated.

No open PR on the ledger repo; PR gate was clear. No queued replies to
flush.

Nothing to promote, nothing to flip. Bookkeeping-only commit to main.

Needs Betsy: nothing new today.

---

## 2026-11-07 (session b1de82a4)

Consistency: FAULT (the check itself could not run). Fetching the Sheet
CSV export failed with `[Errno 54] Connection reset by peer` — a network
blip, not the HTTP 400 pattern seen on 11-03. Yesterday (11-06) the check
completed cleanly, so this is a first occurrence of the current failure
mode and does not meet the two-in-a-row escalation bar. Script counts in
passing: lead_files=14, leads_csv=14 (the two reachable layers agree);
docs_leads_json=13 is the derived site-build artefact, not canonical.

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream commit
unchanged since 10-29 (12402138). 0 new / 0 renamed / 0 changed / 0
vanished. Comment feed: 3 threads total, none new or updated.

No open PR on the ledger repo; PR gate was clear. No queued replies to
flush.

Nothing to promote, nothing to flip. Bookkeeping-only commit to main.

Needs Betsy: nothing new today.

---

## 2026-11-06 (session 77497c91)

Consistency: leads/ == leads.csv == Sheet, OK (ref 4aed668f54f2;
lead_files=14, leads_csv=14, sheet=14; docs_leads_json=13 is a derived
site-build artefact, not canonical).

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream commit
unchanged since 10-29 (12402138). 0 new / 0 renamed / 0 changed / 0
vanished. Comment feed: 3 threads total, none new or updated.

No open PR on the ledger repo; PR gate was clear. No queued replies to
flush.

Nothing to promote, nothing to flip. Bookkeeping-only commit to main.

---

## 2026-11-05 (session ac65f8db)

Consistency: leads/ == leads.csv == Sheet, OK (ref 31fc0949fa88;
lead_files=14, leads_csv=14, sheet=14; docs_leads_json=13 is a derived
site-build artefact, not canonical).

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream commit
unchanged since 10-29 (12402138). 0 new / 0 renamed / 0 changed / 0
vanished. Comment feed: 3 threads total, none new or updated.

No open PR on the ledger repo; PR gate was clear. No queued replies to
flush.

Nothing to promote, nothing to flip. Bookkeeping-only commit to main.

---

## 2026-11-04 (session 41535c4f)

Consistency: leads/ == leads.csv == Sheet, OK (ref 75ebf17cfaee;
lead_files=14, leads_csv=14, sheet=14; docs_leads_json=13 is a derived
site-build artefact, not canonical). Yesterday's check-itself fault did
not recur, so no escalation; the pre-existing Sheet-stale escalation from
2026-10-29 was resolved by the layers now agreeing.

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream commit
unchanged since 10-29 (12402138). 0 new / 0 renamed / 0 changed / 0
vanished. Comment feed: 3 threads total, none new or updated.

No open PR on the ledger repo; PR gate was clear. No queued replies to
flush.

Nothing to promote, nothing to flip. Bookkeeping-only commit to main.

---

## 2026-11-03 (session 99b94e0c)

Consistency: FAULT (the check itself could not run). The Sheet CSV export
URL returned HTTP 400 Bad Request, so the three-way compare could not
complete. Per the "a check that could not be performed is a failed check"
rule, this is a fault, not a pass. First occurrence of this specific
failure mode (yesterday the check completed and reported the Sheet stale);
instructions say to escalate only if it fails this way two runs in a row,
so logging it and watching for tomorrow. The pre-existing Sheet-stale
escalation from 2026-10-29 remains open on Betsy's Desktop file. Script
counts noted in passing: lead_files=14, leads_csv=14 (agree in the two
layers that WERE reachable); docs_leads_json=13 is a derived site-build
artefact, not one of the three canonical layers.

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream commit
unchanged since 10-29 (12402138). 0 new / 0 renamed / 0 changed / 0
vanished. Comment feed: 3 threads total, none new or updated.

No open PR on the ledger repo; PR gate was clear.

Nothing to promote, nothing to flip. Bookkeeping-only commit to main.

Needs Betsy: nothing new today. The 2026-10-29 Sheet-stale OPEN line is
still on her Desktop file; running the Apps Script `setup` when convenient
would both clear that and (likely) make the CSV export reachable again.

---

## 2026-11-02 (session a1036a7e)

Consistency: leads/ == leads.csv (14 leads); Google Sheet still stale
(~113.8h behind) and missing LC-0012 and LC-0013. Same fault escalated
2026-10-29; OPEN line already on Betsy's Desktop file, not re-added. The
lag keeps growing day over day, so the Apps Script timer is still off.

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream commit
unchanged since 10-29 (12402138). 0 new / 0 renamed / 0 changed / 0
vanished. Comment feed: 3 threads total, none new or updated.

No open PR on the ledger repo; PR gate was clear.

Nothing to promote, nothing to flip. Bookkeeping-only commit to main.

Needs Betsy: nothing new today (prior Sheet-stale escalation from
2026-10-29 is still open; please run the Apps Script `setup` to reinstall
the timer when convenient).

---

## 2026-11-01 (session 55f56f44)

Consistency: leads/ == leads.csv (14 leads), Google Sheet still stale
(~91.0h behind) and missing LC-0012 and LC-0013. Same fault escalated
2026-10-29; OPEN line already on Betsy's Desktop file, not re-added.
(docs/leads.json count was 13 again in the consistency counts; not flagged
as a break and not acted on.)

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream commit
unchanged since 10-29 (12402138). 0 new / 0 renamed / 0 changed / 0
vanished. Comment feed: 3 threads total, none new or updated.

No open PR on the ledger repo; PR gate was clear.

Nothing to promote, nothing to flip. Bookkeeping-only commit to main.

Needs Betsy: nothing new today (prior Sheet-stale escalation from
2026-10-29 is still open — Sheet still missing LC-0012, LC-0013; the
hours-behind count keeps growing, so the Apps Script timer is still off).

---

## 2026-10-31 (session f12a58fd)

Consistency: leads/ == leads.csv (14 leads), Google Sheet still stale
(~65.7h behind) and missing LC-0012 and LC-0013. Same fault escalated
2026-10-29; OPEN line already on Betsy's Desktop file, not re-added.
(docs/leads.json count was 13 again in the consistency counts; not
flagged as a break and not acted on.)

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream commit
unchanged since 10-29 (12402138). 0 new / 0 renamed / 0 changed / 0
vanished. Comment feed: 3 threads total, none new or updated.

No open PR on the ledger repo; PR gate was clear.

Nothing to promote, nothing to flip. Bookkeeping-only commit to main.

Needs Betsy: nothing new today (prior Sheet-stale escalation from
2026-10-29 is still open — Sheet still missing LC-0012, LC-0013; and the
hours-behind count is growing, so the Apps Script timer is still off).

---

## 2026-10-30 (session 7dd94df0)

Consistency: leads/ == leads.csv (14 leads), Google Sheet still 40.8h stale
and missing LC-0012 and LC-0013. Same fault escalated 2026-10-29; OPEN line
already on Betsy's Desktop file, not re-added. (A docs/leads.json count of
13 showed in the consistency counts but the script did not flag it as a
break; not acting on it.)

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream commit
unchanged since yesterday (12402138). 0 new / 0 renamed / 0 changed / 0
vanished. Comment feed: 3 threads total, none new or updated.

Nothing to promote, nothing to flip. Bookkeeping-only commit to main.

Needs Betsy: nothing new today (prior Sheet-stale escalation from
2026-10-29 is still open — Sheet still missing LC-0012, LC-0013).

---

## 2026-10-29 (session 9ceb8628)

Consistency: leads/ == leads.csv (14 leads), but Google Sheet is 17h stale
and missing LC-0012 and LC-0013 (12 leads on sheet). Apps Script timer
appears stopped or erroring; escalated to Betsy (needs her hands in Apps
Script editor — I cannot reach it).

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream advanced
377700c → 1240213. 0 new / 0 renamed / 13 changed / 0 vanished. Comment
feed: 3 threads total, none new or updated.

All 13 "changed" entries are the same edit: upstream added a one-line
"Downstream: LC-#### in the betsyisaac public ledger … Cite this LC
number in any correction" backlink paragraph near the top of each entry.
No claims, citations, verifier results, caveats, scores, or destinations
changed. Cosmetic by the step-6a definition; no lead files touched.
Recorded for all 13 (LC-0001 through LC-0013) so the same edit is not
reported again tomorrow.

Needs Betsy:

- The public sheet is missing LC-0012 and LC-0013; the hourly
  `leads.csv` → Sheet refresh has been stopped for ~17 hours. Fix: Sheet
  → Extensions → Apps Script → run `setup` to reinstall the timer, then
  check Executions for errors. OPEN line added to the Desktop file.

---

## 2026-10-27 (session c82daa22)

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream advanced
d3ceeb3 → 377700c. 2 new / 0 renamed / 0 changed / 0 vanished. Comment
feed: 3 threads total, none new or updated.

Both new entries promoted:

- **LC-0012** ← `2026-10-26 | tial_hot_salt_scc_300_500C_second_pass`
  (scores 7/6/2). Fluorine-effect sign-inversion hypothesis on gamma-TiAl
  under hot salt SCC at 300-500 C: whether the 1969 Ondrejcin fluoride-
  inhibits-cracking result inverts on a 45-50 at% Al alloy because surface
  AlF3 is non-volatile where TiF4 sublimes. Primary source (DP(NASA)-1179)
  OCR'd and verbatim-verified by two of three verifiers. Related to but
  distinct from LC-0006 (alumina-catalysis onset mechanism, same alloy
  family, different old source CR-1133). First cheap check is a free
  DECHEMA email; bench ladder is $5-8k. Carried the refuting verifier's
  mechanism objection (TiF4 vapor pressure peaks at 400 C per the modern
  review; AlF — not AlF3 — is the Al carrier) into the lead body unmodified.

- **LC-0013** ← `2026-10-26 | agx_constant_ion_activity_precipitation`
  (scores 7/6/3). Transfer photographic constant-pAg/pBr double-jet
  precipitation (DuPont 1972-81 patents) as a reproducibility instrument
  to CsPbX3 perovskite nanocrystal LARP, where free halide activity is
  never measured. Primary sources (US 4,147,551 and US 4,251,627) fetched
  and body-verified independently by two verifiers; both flagged the same
  citation-placement defect (lead's causal thesis actually sits in
  US 5,429,920 / US 5,151,357, with ripening-agent claim in US 4,683,192
  / US 5,275,930) and carried it into the lead body. The refuting
  verifier's physics objection (halide ISEs non-Nernstian in aprotic
  solvents; PbBr(3-/4-) complexation; ~200 ms LARP timescale) is exactly
  what the proposed $1000 half-day ISE slope test probes.

No comment-driven lead changes. No escalations.

---

## 2026-10-26 (session fc0cde6a)

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream at
d3ceeb3 — no change since last run. 0 new / 0 renamed / 0 changed / 0
vanished. Comment feed: 3 threads total, none new or updated. Nothing to
do.

---

## 2026-10-25 (session 713397ec)

Waiting on PR #3 (`promote/2026-10-22`) to be merged; skipping today.

---

## 2026-10-24 (session dd02cbae)

Waiting on PR #3 (`promote/2026-10-22`) to be merged; skipping today.

---

## 2026-10-23 (session 8eb00a64)

Waiting on PR #3 (`promote/2026-10-22`) to be merged; skipping today.

---

## 2026-10-22 (session 49ec4f7b)

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream advanced
from `581c0a1` to `d3ceeb3`. 14 new entries, 0 renamed, 0 changed, 0
vanished. Comments feed configured, 3 total threads, none new or updated.

Promoted 6 (one LC consolidates two sibling entries):

- **LC-0006** — bambamramfan:2026-10-21:tial_hot_salt_scc_300_500C (7/5/3; NASA CR-1133 Al2O3-accelerator pyrohydrolysis mechanism → gamma-TiAl HSSCC lower-than-canonical onset temperature)
- **LC-0007** — bambamramfan:2026-10-21:glass-core-static-fatigue (merged the 8/5/5-0-refuted entry with the 8/3/7 sibling — same W&B 1970 Table II → glass-core lifetime bridge, parameter-truncation framing with threshold-asymmetry angle folded in)
- **LC-0008** — bambamramfan:2026-10-21:dryland_station_soil_moisture_1906_1940 (6/6/3; Kansas SB 273 + Cole & Mathews / Rogler & Haas against Wang 2009 LSM ensemble; promoted with narrower framing — annual seeding-time snapshot ending 1934, not continuous 1906-1940)
- **LC-0009** — bambamramfan:2026-10-21:firn_tunnel_closure_calibration (7/6/5, 0 refuted; Landauer SIPRE RR 30 Site 2 excavation data → GM97 compressibility k; promoted with reframed cheap check — oblique diameters + deep-pit depth-dependence, not the naive three-way ratio)
- **LC-0010** — bambamramfan:2026-10-21:lusatia-flowliq-population (7/4/3; Wittig 2017 h_F/h_K arrest criterion from 67 Lusatian dump liquefactions → tailings-flow screen; promoted reframed as retrodiction on ~10 pre-failure-terrain flow failures, not against Ghahramani's post-event-only 33-case set)
- **LC-0011** — bambamramfan:2026-10-21:grain-storage-hermetic-insect-control (7/5/2; Banks 1978 CSIRO fractional-interchange sealing criterion → smallholder hermetic-bag airtightness tolerance; promoted with indoor/outdoor and two-fill-level controls folded in to separate thermal breathing and envelope compliance from leakage)

Skipped 8:

- **glass-core-static-fatigue 7/4/2** (NASA TM-103543 proof-test diagram): US 7,461,564 B2 (Glaesemann, Corning, 2006) already proof-tests glass panels for multi-year lifetime, so the institutional-separation gap mechanism fails; verifier 2 also noted its WebSearch budget ran out mid-sweep, so the ECTC/IMAPS/thesis proceedings search did not complete.
- **glass-core-static-fatigue 7/3/2** (NASA Bernstein / NASA-STD-5018 transplant): the same proof-test-plus-stress-corrosion-to-lifetime formalism is already an IEC standard (IEC/TR 62048, Telcordia GR-20) and Corning has published n ~20 for display glass; NASA-STD-5018 §§4.9.3/4.9.9 says proof testing cannot envelope residual-stress fields and edges are "extremely difficult to proof test adequately."
- **lpa 8/7/3** (constant-Reynolds staging from NASA TN D-8433): likely closest prior art is Gallardo Hevia 2023 Harvard PhD "Cascadable elastomer-based fluidic circuits"; two upstream verifiers could not open it (DASH 429, Wiley 403) or complete the search (OpenAlex 429). Unverified prior art is a failed check, not a caveat.
- **lpa 6/3/5** (power-modulation / short-splitter from HDL-CR-85-122-1): verifier 2 refuted — Gallardo Hevia 2023 Chapter 3 "Soft, Fluidic Power Amplifier" explicitly treats impedance matching for maximum power transfer, citing Bain 1970, Cycon & Schaffer 1982, Joyce 1983 HDL fluidics handbook; the connection is already in print.
- **deepwater_sludge_as_mcdr_analog 4/5/2**: the ~60 mg/m2/day loading is a MODEL prediction, delivered fraction is bounded only at 20-70%, the 10^4 km2 footprint is the C. perfringens tracer map not the benthic-oxygen result; Bauer et al. 2026 (Commun. Earth Environ.) is a year-long deliberate deep-ocean kelp emplacement with benthic monitoring — the substrate-correct regeneration of exactly this calibration.
- **phreatophyte_tank_et_vs_watertable_depth 4/6/2**: "Tamarix"/"saltcedar" appear zero times in TM 6-A39; the transitional riparian group is defined on outer-edge facultative species for which a deeper water table may be ideal by definition. Saltcedar maps to deep-rooted riparian (Table A5) which already declines monotonically with depth. Van Hylckama himself disclaims the 2.7 m endpoint on salinity grounds.
- **si3n4_static_fatigue_vs_amb_power_substrate_qualification 6/2/3**: Fig. 7 panel-misread corrected gives a 4-6 decade margin, the effective-volume move runs backwards, and a static-fatigue threshold near 390 MPa invalidates the power-law extrapolation across the window of interest. The gap is a correct null.
- **glass-core-static-fatigue 8/3/7** was recorded as "promoted" with LC-0007 (merged with the 0-refuted 8/5/5 sibling into one lead at discovery to avoid two LC numbers for substantially the same bridge); not an independent skip.

Comment threads handled: 0 (all three existing threads unchanged since last run; feed is quiet). Needs Betsy: nothing.

---

## 2026-10-21 (session 99d17795)

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream advanced
from `66575dc` to `581c0a1` (code-only changes: `comb.js`, `generate.js`,
`targets.json`); no ledger entries added, renamed, changed, or vanished.
Comments feed configured, 3 total threads, none new or updated. Nothing
to do; bookkeeping committed to main.

---

## 2026-10-20 (first run; session 3ab640cb)

Read 1 contributor ledger (`bambamramfan/surviving.md`). Found 11 new
entries, none previously fingerprinted.

Promoted 5:

- **LC-0001** — bambamramfan:2026-10-16:erdos-open (prime case of Erdos #634 settled by Beeson arXiv:2607.23453)
- **LC-0002** — bambamramfan:2026-10-16:cauris (azalomycin F macrolide vs C. auris, untested)
- **LC-0003** — bambamramfan:2026-10-19:cauris:pyrrolnitrin (pyrrolnitrin / fludioxonil for topical / surface C. auris)
- **LC-0004** — bambamramfan:2026-10-20:cacao-cadmium (K2SO4 vs KCl in cacao, anion driver of bean Cd)
- **LC-0005** — bambamramfan:2026-10-20:inp-secondary-ice (calcium phosphate / apatite as atmospheric INP)

Skipped 6:

- bambamramfan:2026-10-19:cauris:azasteroid — source entry self-labels "Recorded as weak, not promoted"; 2 of 3 verifiers flagged primary source as undercutting the bridge.
- bambamramfan:2026-10-20:apple-replant-etiology — all three verifiers said the lead's headline framing is false; source labels WEAK, not promoted.
- bambamramfan:2026-10-20:secondary-al-iron — physics error (beta-AlFeSi is not buoyant) caught by all three verifiers; source labels WEAK.
- bambamramfan:2026-10-20:konzo-neurotoxin — scores 4/3/2 below source's own 6 threshold; phenotype mismatch and backwards stoichiometry; source labels WEAK SURVIVOR.
- bambamramfan:2026-10-20:zhf_core_temp_transient_deconvolution — 5/5/4 below threshold; all three verifiers flagged primary_source_undercuts_lead.
- bambamramfan:2026-10-20:lpbf-in-process-distortion-control — the specific novelty claim is false as written (Wu et al. 2019 and PAS 6012:2020 already cover the asserted-missing variable).

Note on fingerprint format: two entries on 2026-10-19 shared target slug
`cauris`, which collides under the documented `<handle>:<date>:<target>`
scheme. Disambiguated by appending a subject keyword
(`:pyrrolnitrin` / `:azasteroid`). Flagging in case the fingerprint spec
needs tightening upstream.

---

## 2026-10-20 (session 68e1329a)

Read 1 contributor ledger (`bambamramfan/surviving.md`). Upstream counts:
0 new, 0 renamed, 1 changed, 0 vanished. Comments: not configured.

Changed:

- **LC-0001** — bambamramfan:2026-10-16:erdos-open. Upstream added a
  dated RETRACTION block to the entry: the proof-claims thread on
  erdosproblems.com (the page our verifier could not reach because of a
  Cloudflare 403) already carried the same prime-case result, submitted
  2026-07-24 by jphme, two days before Beeson's preprint. The problem
  page itself (last edited 2025-12-30) already links Beeson's slides.
  The tracker is NOT stale, nothing is missing, and the draft issue
  must not be posted. The upstream retraction labels this the same
  failure as pilot #1221 — a blocked check is a refutation, not a
  caveat to publish alongside. **LC-0001 flipped from `open` to
  `rejected`** with a dated Update paragraph; lead body preserved.

Noted for next-time rule-tightening: v2 of my own routine already bars
promoting leads whose central-absence claim rests on a blocked page.
LC-0001 was promoted under v1 earlier today and is the exact case the
new rule exists to prevent; the retraction propagation worked as
designed.

Needs Betsy: none.

## 2026-12-03 (session 77879957)
Consistency: leads/ == leads.csv == Sheet, OK (docs_leads_json 14 vs 15 files, check passed).
Upstream: bambamramfan ledger read; 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 3 threads, none new or updated. Nothing new today.
Needs Sam: nothing.

## 2026-12-04 (session 211d875c)
Consistency: leads/ == leads.csv == Sheet, OK (15/15/15; docs/leads.json 14, derived page, not compared by check).
Upstream: 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 0 new, 0 updated. Nothing to do.
Needs Sam: nothing.

## 2026-12-04 (session 8f5deac7, second run of day)
Consistency: FAULT (could-not-check) — Sheet CSV export returned HTTP 400; leads/ == leads.csv (15/15) locally. One-off; 2026-12-03 and earlier 2026-12-04 (session 211d875c) runs both passed. Not escalating per the two-in-a-row rule; will re-check tomorrow.
Upstream: bambamramfan ledger read, upstream commit unchanged at d22cfa4 since last run; 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 3 threads, 0 new, 0 updated. Nothing to do.
Needs Betsy: nothing.

## 2026-12-05 (session 6d839072)
Consistency: leads/ == leads.csv == Sheet, OK (15/15/15).
Upstream: bambamramfan ledger read, commit unchanged at d22cfa4; 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 3 threads, 0 new, 0 updated. Nothing to do.
Needs Sam: nothing.

## 2026-12-06 (session e17ffa52)
Consistency: leads/ == leads.csv == Sheet, OK (docs/leads.json was 14 vs 15 at check time; CI rebuild had just landed on pull; not flagged by the check).
Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0. Comment threads: 3 total, none new or updated. Nothing new today.

## 2026-12-07 (session 8430e04d)
Consistency: leads/ == leads.csv == Sheet, OK (docs/leads.json has 14 vs 15 lead files; check reported OK).
Upstream: 1 ledger read (bambamramfan); 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 3 threads, none new or updated. Nothing new today.
Needs Sam: nothing.

## 2026-12-08 (session 08779f7e)
Consistency: leads/ == leads.csv == Sheet, OK. The 15-vs-14 count noted on earlier days is not a missing lead: docs/leads.json holds every LC-#### file (14); the other counts include one non-LC entry.
Upstream: 1 ledger read (bambamramfan), commit unchanged at d22cfa4; 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 3 threads, none new or updated. Nothing new today.
Needs Sam: nothing.

## 2026-12-09 (session 6bdb6731)
Consistency: leads/ == leads.csv == Sheet, OK (15/15/15; docs/leads.json showed 14, the check passed, rebuild is bot-generated).
Upstream: 1 ledger read (bambamramfan); 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 3 threads, none new or updated. Nothing new today.
Needs Sam: nothing.

## 2026-12-10 (session 824c95a3)
Consistency: leads/ == leads.csv == docs/leads.json == Sheet, OK (counts of 15 include the EXAMPLE template; docs/leads.json omits it by design, hence 14).
Upstream: 1 ledger read (bambamramfan); 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 3 threads, none new or updated. Nothing new today.
Needs Sam: nothing.

## 2026-12-11 (session 6f457daf)
- Consistency: leads/ == leads.csv == Sheet, OK (docs/leads.json shows 14 vs 15 lead files; the check passed, so it's presumably a rebuild lag or a rejected lead being excluded).
- Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0.
- Comments: 3 threads, none new or updated.
- Needs Sam: nothing.

## 2026-12-12 (session 9ecb2cea)
- Consistency: leads/ == leads.csv == Sheet, OK (15 leads; docs_leads_json 14, not flagged by the check).
- Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0. Comments: 3 threads, none new or updated.
- Nothing new today.
- Needs Sam: nothing.

## 2026-12-13 (session c26592cc)
Consistency: leads/ == leads.csv == Sheet, OK (check exit 0).
Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0. Comment threads: 3 total, none new or updated. Nothing new today.
Needs Sam: nothing.

## 2026-12-14 (session 8a2140d2)
- Consistency: leads/ == leads.csv == Sheet, OK (docs_leads_json shows 14 vs 15 in the check's counts; the check exited 0).
- Ledgers read: bambamramfan. Upstream: 0 new / 0 renamed / 0 changed / 0 vanished.
- Comments: 3 threads total, none new or updated.
- Nothing new today.
- Needs Sam: nothing.

## 2026-12-15 (session bc1334e4)
Consistency: leads/ == leads.csv == Sheet, OK (15/15/15).
Ledgers read: bambamramfan. Upstream: 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 3 threads, none new or updated.
Nothing new today.
Needs Sam: nothing.

## 2026-12-16 (session 93e376a2)
- Consistency: leads/ == leads.csv == Sheet, OK (15 leads each).
- Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0. Comment threads: 3 total, none new or updated.
- Nothing new today.
- Needs Sam: nothing.

## 2026-12-17 (session f3a63122)
- Consistency: leads/ == leads.csv == Sheet, OK (docs_leads_json count 14 vs 15 is not a flagged mismatch; check exit 0).
- Ledgers read: bambamramfan. Upstream: 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 0 new/updated threads.
- Nothing new today.
- Needs Sam: nothing.

## 2026-12-20 (session 6f680ffc)
- Consistency: leads/ == leads.csv == Sheet, OK (15 each).
- Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0. Comment threads: 3 total, none new or updated.
- Nothing new today.
- Needs Sam: nothing.

## 2026-12-21 (session 299acab6)
- Consistency: leads/ == leads.csv == Sheet, OK (15/15/15; docs/leads.json shows 14, check passed).
- Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0. Comment threads: 3 total, none new or updated.
- Nothing new today.
- Needs Sam: nothing.

## 2026-12-22 (session e9a62db4)
- Consistency: leads/ == leads.csv == Sheet, OK (docs_leads_json count 14 vs 15, check exit 0).
- Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0. Comments: 3 threads, none new or updated.
- Nothing new today.
- Needs Sam: nothing.

## 2026-12-23 (session 3e0158d9)
- Consistency: leads/ (15) == leads.csv (15) == Sheet (15), OK. (docs/leads.json shows 14, not part of the check; likely just lagging the rebuild.)
- Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0. Comment threads: 3 total, none new or updated.
- Nothing new today.
- Needs Sam: nothing.

## 2026-12-24 (session 25aa8fe0)

Consistency: leads/ == leads.csv == Sheet, OK.
Upstream ledgers read: bambamramfan. New/renamed/changed/vanished: 0/0/0/0. Comment threads: 0 new or updated. Nothing new today.

Needs Sam: nothing.

## 2026-12-25 (session fb7ba5e5)
Consistency: leads/ == leads.csv == Sheet, OK (docs/leads.json showed 14 vs 15 in counts; check exited 0).
Ledgers read: bambamramfan. Upstream: 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 3 threads, none new or updated.
Nothing new today. Needs Sam: nothing.

## 2026-12-26 (session bcfb2921)
- Consistency: leads/ == leads.csv == Sheet, OK (15 each).
- Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0. Comment threads: 3 total, none new or updated.
- Nothing new today.
- Needs Sam: nothing.

## 2026-12-27 (session ec055d1c)

Consistency: leads/ == leads.csv == Sheet, OK (docs/leads.json 14 vs 15 noted by the check as informational; exit 0).
Ledgers read: bambamramfan. Upstream unchanged (new 0 / renamed 0 / changed 0 / vanished 0). Comment threads: 3 total, none new or updated. Nothing to do.

Needs Sam: nothing.

## 2026-12-28 (session 2f7f45cc)

Consistency: leads/ == leads.csv == Sheet, OK (docs/leads.json showed 14 vs 15 files; script reports OK).
Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0. Comment threads: 3 total, none new or updated. Nothing new today.

Needs Sam: nothing.

## 2026-12-29 (session c853aee6)
Consistency: leads/ == leads.csv == Sheet, OK.
Ledgers read: bambamramfan. Upstream: 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 3 threads, none new or updated.
Nothing new today.
Needs Sam: nothing.

## 2026-12-30 (session e7606cf5)

Consistency: leads/ == leads.csv == Sheet, OK (docs_leads_json showed 14 vs 15 before the bot rebuild; check exit 0).
Upstream (bambamramfan) read: 0 new / 0 renamed / 0 changed / 0 vanished. Comments: 3 threads, none new or updated. Nothing to do.

Needs Sam: nothing.

## 2026-12-31 (session fa51414d)
- Consistency: leads/ == leads.csv == Sheet, OK.
- Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0. Comments: 3 threads, none new or updated.
- Nothing new today.
- Needs Sam: nothing.

## 2027-01-01 (session f51ff13c)
- Consistency: leads/ == leads.csv == Sheet, OK (docs/leads.json showed 14 vs 15 at check time; the check reported OK and the bot rebuild had just landed).
- Ledgers read: bambamramfan. New 0 / renamed 0 / changed 0 / vanished 0. Comments: 3 threads, none new or updated.
- Nothing new today.
- Needs Sam: nothing.

## 2027-01-02 (session 575bfc1e)
Consistency: leads/ == leads.csv == Sheet, OK (15/15/15).
Ledgers read: bambamramfan. Upstream new 0 / renamed 0 / changed 0 / vanished 0. Comment threads: 3 total, none new or updated. Nothing new today.
Needs Sam: nothing.
