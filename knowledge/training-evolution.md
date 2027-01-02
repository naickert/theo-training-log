---
type: append-only-journal
updated: 2026-05-27
---

# Training Evolution Journal

The self-improvement log. Each daily dashboard run appends an entry here. Future runs read prior entries first so the dashboard evolves rather than regenerating identically.

## How to use this file

- Append-only. Newest entries at the bottom.
- Each entry: date, week of plan, what was completed, deviations from plan, observations, dashboard structural changes (if any).
- Keep entries terse — bullet points, not prose.
- If you change the dashboard structure (add/remove a panel), log why.

---

## Cycle 0 — 2026-05-27 (bootstrap)

- **Plan version:** Theo 3 Month Training Plan, revised 2026-05-27
- **Active races:** Imfolozi 55 km MTB (27 Jun, 31 days), Absa 10K (10 Jul, 44 days)
- **Foot:** ~90% PF recovery
- **Recent activity baseline (last 30 days):**
  - 2 runs, ~10 km total (Sun 10 May 5 km, Wed 20 May 5 km)
  - 5 bike sessions (4 in W6 cross-train week + 0 since 2 May MTB)
  - 5 weight sessions
- **Initial concern:** Bike volume since 2 May is zero. Imfolozi prep requires immediate ramp.
- **Dashboard structure (v1):** 8 panels — Today / This Week / Last 7 Days / Race Countdown / Trends / Foot Status / Next 4 Weeks / 3-Month Overview.
- **Next cycle should:** Test the plan-vs-actual diff logic against the actual W10 sessions (Wed bike intervals, Sat 30 km MTB, Sun 5 km run).

---

## Cycle 1 — 2026-05-29 (manual /my-training, Chrome sync)

- **Plan gate:** No revision needed. All 5 staleness triggers passed (no new race; injury log 27 May not newer than plan 28 May; next race 29d out; W10 25–31 May includes today; no `--revise-plan`).
- **Sync:** Chrome scrape of Strava training log. Reconciled against the repo's richer Strava-API dataset (has avg/max HR). No new activities vs the 28 May data — today's prescribed Bike tempo hasn't happened yet.
- **W10 completed so far:** Mon 25 Workout 1:36:44 ✅ · Tue 26 rest 💤 · Wed 27 🔁 substituted · Thu 28 Weights 50:38 ✅. Fri 29 (today) = Bike tempo prescribed.
- **Key deviation — Wed 27:** Prescribed *bike intervals*, instead ran 5.24 km @ 6:25/km **avg HR 182 / max 194** (+1.6 km opener). HR 182 ≈ LT — that's a threshold run, not easy. Hits tendency #1 (easy/quality creep) AND #3 (intervals → unstructured run), and it was run *hard on a 90%-healed PF foot* against the easy-only (HR ≤155) protocol. Foot held — 27 May injury log still "90% better", no flare.
- **Trend watch:** Bike 4wk fell 44→24 km (1 May Zwift aged out of the rolling 28-day window; nothing ridden since 2 May MTB). Imfolozi 29 days out → **Sat 30 May 30 km MTB is the ramp start and is critical.** Run vol flat at 17 km/4wk.
- **Data fix:** Deduped activities.json 62→52. Root cause: 27 May bootstrap used IDs like `2026-05-21_weight-training_...` while the 28 May API sync used `2026-05-21_morning-weight-training_...` — same activity, different slug, so they never merged (10 dup pairs: 8 weights + 1 MTB + 1 Zwift). Kept the strava_id+HR records; wrote clean file to skill-base **and** repo.
- **Dashboard structural changes this cycle:**
  1. Added **avg HR to run rows** in the week table (HR now available) — directly surfaces the #1 tendency (easy/threshold creep). First visible instance: Wed HR 182.
  2. Fixed **readiness-breakdown display bugs**: Imfolozi "Bike vol 4wk 0/150"→"24/150" (contradicted the 44 km stat tile); Amashova relabelled "Road bike 4wk" (0/200, MTB-excluded — honest); Hollywoodbets "Best pace 7:13"→"6:25/km" (7:13 was wrong).
  3. Fixed **Phase-3 arc progress** 0%→12% (was stuck at 0).
  4. Added **null-guard to calendar JS** — `calGrid` was removed from the layout on 28 May but the JS still called `cal.appendChild`, throwing at the end of the script.
- **Decisions taken this run (user answered):**
  1. **Pipelines → automated-only.** The GitHub Actions Strava-API job (`.github/workflows/daily-dashboard.yml`, 02:07 UTC daily) is now the single source of truth; the manual Chrome-scrape flow is retired. SKILL.md updated to match. (No local cron existed to remove — crons here are session-scoped.)
  2. **Readiness → documented formula.** Rewrote `compute_race_readiness` (build_dashboard.py) to a v2 model: weighted blend of physical-prep components vs race-specific targets, **no time-padding**. Documented in the function docstring + `scripts/build-dashboard.md`.
- **Engine fixes shipped to build_dashboard.py:** MTB-by-title categorization (2 May was mis-typed "bike" by Strava); avg HR on week-table rows; consistent rolling-28-day 4wk window (stats + readiness now agree); idempotent journal (≤1 auto entry/day — kills the spam vector). Also pruned the 25 spam entries from the repo journal and re-rendered today's dashboard from the fixed engine.
- **Readiness recalculated (v2):** Imfolozi **44** (at-risk), Absa **92** (on-track), Amashova **29** (at-risk), Hollywoodbets **73** (behind). Lower than the old padded 53/94/49/59 because the time term is gone — these now reflect actual physical prep, which honestly exposes the bike-volume gap (the real Imfolozi risk).
- **Next cycle should:** Confirm Sat 30 May 30 km MTB done (the bike ramp); flag Sun 31 easy run if avg HR >160.


---

## Cycle auto — 2026-05-29

- **Sync at:** 2026-05-29T06:03:58Z
- **Activity baseline:** 5 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (GitHub Actions). Manual /my-training cycles are logged separately.


---

## Cycle 2 — 2026-05-29 (manual /my-training "update with latest strava data" · automated pipeline)

- **Mode:** First run under automated-only mode. Triggered `daily-dashboard.yml` (run 26621085636) → the **fixed** engine fetched fresh Strava, rebuilt, and pushed (`f058b79`); then pulled + reviewed.
- **New since this morning:** Fri 29 **bike tempo DONE** — "Zwift - Flat Out Fast in Watopia", 50:12, 16.82 km, **avg HR 136**. Indoor ride; avg HR 136 is aerobic-build (below the 155–165 tempo target, but consistent with the "not threshold" intent, and bike HR runs ~10 bpm under run HR). Counts as completed.
- **W10 status:** Mon workout ✅ · Tue rest 💤 · Wed 🔁 (ran hard, HR 182) · Thu weights ✅ · Fri bike tempo ✅ (Zwift). Sat 30 = 30 km MTB · Sun 31 = easy 5 km remain.
- **Trend movement:** Bike 4wk **24→41 km** (today's ride). Readiness: Imfolozi **44→49** (bike volume climbing toward 150), Amashova **29→32** (Zwift counts as road volume), Hollywoodbets 73, Absa 92 unchanged. Run vol flat 17 km.
- **Engine confirmed in CI:** the Action ran v2 readiness + mtb-by-title + idempotent journal correctly — 2 May re-categorised to mtb, 53 activities, zero dups, single auto entry/day. Automated-only handover successful.
- **Next:** **Sat 30 May 30 km MTB** is the key bike-ramp session — watch it lands. Flag Sun 31 easy run if avg HR >160 (the Wed-27 creep pattern).


---

## Cycle auto — 2026-05-30

- **Sync at:** 2026-05-30T03:19:54Z
- **Activity baseline:** 5 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (GitHub Actions). Manual /my-training cycles are logged separately.


---

## Cycle 3 — 2026-05-30 (manual /my-training · automated pipeline)

- **Plan gate:** No revision (W10 covers today; injury 27 May < plan 28 May; Imfolozi 28d out; no new race).
- **The big one landed:** Sat 30 **Long MTB DONE** — 29.14 km, 2:02:06, **avg HR 146, RE 258**. Matches the prescribed 30 km / ~2 hr / RPE 5–6 (aerobic). This is THE bike-ramp session flagged since Cycle 0 — captured by a midday manual trigger (the 05:19 scheduled run was too early).
- **W10 nearly complete:** Mon workout ✅ · Tue rest 💤 · Wed 🔁 (hard run, HR 182) · Thu weights ✅ · Fri bike tempo ✅ (Zwift) · Sat long MTB ✅. Only Sun 31 easy 5 km run left.
- **Trends:** This week **6.1h / 5 active days**. Bike 4wk **41→46 km** (2 May MTB aged out, 30 May MTB in); longest MTB **24→29 km**. Imfolozi readiness **49→56 — crossed at-risk → behind**. Amashova 32, Hollywoodbets 73, Absa 92. Run vol flat 17 km.
- **Observation:** Two solid bike days back-to-back (Fri Zwift + Sat 29 km MTB) — exactly the volume Imfolozi needs. Foot untested on the run since Wed; Sun's easy run is the next foot check.
- **Next:** Sun 31 easy 5 km — flag if avg HR >160 (the Wed-27 creep pattern). Then W11 (1–7 Jun): bike build, 40 km MTB on Sat 6 Jun. Readiness should keep climbing if the long rides land.


---

## Cycle auto — 2026-05-31

- **Sync at:** 2026-05-31T03:23:00Z
- **Activity baseline:** 6 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (GitHub Actions). Manual /my-training cycles are logged separately.


---

## Cycle 4 — 2026-05-31 (manual /my-training · automated pipeline)

- **Plan gate:** No revision (W10's last day; injury 27 May < plan 28 May; Imfolozi 27d; no new race).
- **W10 COMPLETE:** Mon workout ✅ · Tue rest 💤 · Wed 🔁 (hard run, HR 182) · Thu weights ✅ · Fri bike tempo ✅ · Sat long MTB ✅ · Sun easy run ⚠️ partial. Every key bike session landed — strong week for Imfolozi prep.
- **⚠️ Pattern fired again — easy-HR creep:** Sun 31 "easy 5 km" (target HR ≤155) run at **6:03/km, avg HR 177 / max 196** — the SECOND threshold-HR "easy" run this week (Wed 182, Sun 177). Tendency #1, twice in a week, on a 90%-PF foot. ⚠️ partial (right distance, wrong intensity). No pain logged (foot tolerating it), but easy-pace discipline (plan rule #1 / derailer #7) is the week's clear theme.
- **Dashboard evolution:** Added an **amber "HR n ⚠" flag** on week-table runs done on easy-prescribed days with avg HR >160 (prescribed interval/tempo/race runs exempt). Surfaces the creep at a glance; first triggered today. (`build_dashboard.py` → `render_week_rows`.)
- **Trends:** 6.6h / 6 active days. Run vol 17→22 km (Sun +5). Bike 46. Readiness: Imfolozi 56 (behind), Amashova 32 (at-risk), **Absa 92→97**, **Hollywoodbets 73→87** — both jumped because the fast 6:03/km run added run volume + a quick-pace data point. Caveat: the Hollywoodbets bump is partly a one-fast-5 km artifact; sub-60 still needs the structured Aug intervals, not fast "easy" runs.
- **Next (W11, 1–7 Jun · bike build):** Mon easy run · Wed bike intervals · Sat 40 km MTB. **Coaching priority: keep easy runs actually easy (HR ≤155)** — bank aerobic base + protect the foot; save speed for the prescribed sessions.


---

## Cycle 5 — 2026-05-31 (manual /my-training · dashboard evolution)

- **User request:** the week table should show "7-day history · today · 7 days plan ahead" instead of the fixed Mon–Sun calendar week (with a screenshot of the old view).
- **Change shipped** (`build_dashboard.py` + `templates/dashboard.html`): replaced the single-week table with a **rolling ±7-day window** (today−7 … today … today+7 = 15 rows). New `parse_plan_days()` maps every plan day-row across all week tables (and handles empty-detail rows like `| Weights | |`); new `build_rolling_window()` assembles the window. Section retitled **"Last 7 days · today · next 7"** with a date-range meta. Past days show actuals + status, today is highlighted in the middle, the next 7 show the upcoming plan (now spanning into W11). Days with no prescription (e.g. 24 May, pre-plan) render blank, never "Missed".
- **Why it's better:** one glance shows both what just happened and what's coming — the old Mon–Sun view showed zero days ahead on a Sunday.
- **Verified:** 15 rows (24 May → 7 Jun), today centred, amber HR-creep flag still fires on Sun (177), next-7 includes Sat 6 Jun 40 km MTB; 7 Jun "OR rest" styled as Rest.
- **No new training data this run** (same 54 activities as Cycle 4 — layout change only). W10 complete; W11 bike-build starts tomorrow.


---

## Cycle auto — 2026-06-01

- **Sync at:** 2026-06-01T03:25:04Z
- **Activity baseline:** 7 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (GitHub Actions). Manual /my-training cycles are logged separately.


---

## Cycle auto — 2026-06-02

- **Sync at:** 2026-06-02T03:25:28Z
- **Activity baseline:** 6 activities in last 7 days, 52 in 90-day window.
- **Notes:** Auto-cycle (GitHub Actions). Manual /my-training cycles are logged separately.


---

## Cycle auto — 2026-06-03

- **Sync at:** 2026-06-03T03:24:42Z
- **Activity baseline:** 7 activities in last 7 days, 52 in 90-day window.
- **Notes:** Auto-cycle (GitHub Actions). Manual /my-training cycles are logged separately.


---

## Cycle auto — 2026-06-04

- **Sync at:** 2026-06-04T03:24:46Z
- **Activity baseline:** 6 activities in last 7 days, 52 in 90-day window.
- **Notes:** Auto-cycle (GitHub Actions). Manual /my-training cycles are logged separately.


---

## Cycle auto — 2026-06-06

- **Sync at:** 2026-06-06T03:19:51Z
- **Activity baseline:** 4 activities in last 7 days, 51 in 90-day window.
- **Notes:** Auto-cycle (GitHub Actions). Manual /my-training cycles are logged separately.


---

## Cycle 6 — 2026-06-06 (manual /my-training · automated pipeline)

- **Plan gate:** No revision (W11 covers today; injury 27 May < plan 28 May; Imfolozi 21d; no new race). 6-day gap since Cycle 5 — daily auto-builds ran fine (1–6 Jun commits all present).
- **Today landed:** Sat 6 **Long MTB ✅** — 36.86 km, 2:12:21, avg HR 141 (92% of the 40 km target, aerobic). Second big MTB in 8 days.
- **⚠️ But W11 was light/disrupted:** Mon 1 easy run ❌ · Tue 2 weights → short 30 min ride (substituted) · Wed 3 bike intervals → easy 31 min ride HR 133 (not intervals) · Thu 4 weights ❌ · Fri 5 bike tempo ❌ · Sat 6 MTB ✅. Three missed sessions; weekly volume halved (6.6→3.2 h); no running since 31 May.
- **Net effect — Imfolozi fine:** the two long MTBs (30 May 29 km + 6 Jun 37 km) pushed **Imfolozi readiness 56→75 (now on-track)** — longest MTB 37/40, bike vol 83/150. For a "finish strong" stage race the long aerobic rides are what count, so the missed weekday quality matters less here.
- **What the misses cost:** run base + foot work stalled (no run since 31 May) — a Hollywoodbets/sub-60 concern, but that's 85 days out. Absa 97, Hollywoodbets 87 (carried from late-May runs), Amashova 32 (laggard — needs road rides post-Imfolozi).
- **No dashboard change this cycle** — the rolling window + Missed/Substituted flags already surface the light week clearly; no gratuitous change.
- **Next:** Sun 7 easy run OR rest — first run in a week; flag if HR >160. **W12 (8–14 Jun) = Imfolozi stage-sim weekend** (Sat 40 km dress rehearsal + Sun 15 km back-to-back). If weekday sessions keep slipping, protect the long rides — they're carrying the prep.


---

## Cycle auto — 2026-06-07

- **Sync at:** 2026-06-07T03:10:13Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 52 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-06-08

- **Sync at:** 2026-06-08T03:10:12Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 51 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 7 — 2026-06-08 (manual · W12 stage-sim week start)

- **Plan calibration (trigger e):** `race-calendar.md` had Absa 10K at priority B / target 1:02–1:05, contradicting the plan (updated 2026-05-28) which demoted it to C tune-up / ~1:08–1:10. Calendar corrected; plan `updated:` bumped to 2026-06-08. Obsidian local mirror needs manual sync.
- **ACWR 1.02** — optimal (acute RE 295, chronic weekly avg 290). No spike.
- **W11 adherence 3/7** (Tue bike, Wed short ride, Sat MTB 36.9 km) — mirrors W11 pattern flagged in Cycle 6. No run since 31 May (8 days).
- **W12 kicks off today** — the critical stage-sim week. Sat 13 Jun = 40 km dress rehearsal, Sun 14 Jun = 15 km back-to-back. Imfolozi 19 days away. If weekday sessions slip again, protect the Sat/Sun simulation blocks — they are the non-negotiable.
- **⚠️ Easy-run HR pattern persists:** May 20 HR 168, May 27 HR 182, May 31 HR 177 — all prescribed "easy" runs, all above the 155 ceiling, two well above 170. No foot pain reported since 27 May, but the re-flare window is still open given PF history. If today's Mon easy 6 km run lands, flag the HR.
- **Next:** Watch today's Mon easy run HR + Sat/Sun Stage 1/2 sim completion.


---

## Cycle auto — 2026-06-09

- **Sync at:** 2026-06-09T03:09:06Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 52 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 8 — 2026-06-09 (manual · W12 stage-sim week · Mon HR flag fired)

- **Plan gate:** No revision. W12 (8–14 Jun) covers today; injury log (27 May) older than plan (8 Jun); Imfolozi 18d (not <7); all races in plan.
- **Mon Jun 8 easy-run HR breach confirmed:** 5.03 km @ 5:48/km, avg HR **180** / max 199. Plan: easy 6 km, HR ≤155. This is the 4th consecutive easy-run HR breach (May 20: 168 · May 27: 182 · May 31: 177 · Jun 8: 180) — all prescribed Z2 runs executed at Z4/LT. Critical given active PF recovery. No foot pain reported, but the re-flare window is open until physio clearance.
- **ACWR 1.28** — jumped from 1.02 yesterday as Mon's run (RE 138) entered the 7-day acute window. Still inside the safe band (0.8–1.3) but at the upper edge; a hard session today would push it borderline.
- **W11 adherence 1/5** key cardio sessions to standard (Sat MTB 37 km ✅; Mon run missed; Wed intervals → easy ride HR 133; Fri tempo missed; Thu weights missed). Long MTBs (29 km + 37 km) are carrying Imfolozi readiness despite the mid-week gaps.
- **Imfolozi 18 days out:** readiness ~75% (Cycle 6). Non-negotiables this week: Wed bike intervals (4×8 min @HR 165–175) + Sat Stage 1 Sim 40 km dress rehearsal + Sun Stage 2 Sim 15 km back-to-back. If weekday sessions slip again, protect Sat/Sun — they are the race-prep deliverables.
- **Foot status:** no new entry in injury-log since 27 May ("90% better"). Foot tolerating the hard easy-runs without logged pain, but the consistent HR overshoot is the structural risk factor.
- **Next:** Watch Sat 13 Jun Stage 1 Sim completion (40 km) and HR discipline on Wed bike intervals.


---

## Cycle auto — 2026-06-10

- **Sync at:** 2026-06-10T04:25:07Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-06-11

- **Sync at:** 2026-06-11T00:12:08Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 9 — 2026-06-11 (manual · W12 Stage-Sim eve · ACWR Caution)

- **Plan gate:** No revision. W12 (8–14 Jun) covers today; injury log (27 May) older than plan (8 Jun); Imfolozi 16 days out (not <7); all races reflected.
- **⚠️ ACWR 1.47 — Caution zone** (acute RE 537, chronic avg 366/wk). Jumped from 1.28 on Jun 9 as Jun 6 MTB (RE 232) now anchors the acute week alongside Mon run (RE 138) and Wed Zwift (RE 146). Safe band = 0.8–1.3; 1.47 approaches the 1.5 injury-risk spike threshold. This is the worst timing: Stage Sim weekend (Sat 40 km + Sun 15 km) is 2 days away and will spike ACWR further.
- **Risk mitigation:** Stage Sim is non-negotiable — execute at RPE 5–6 first two-thirds (not harder), no hero efforts. Today's (Thu) weights session should proceed but no added cardio. Fri bike tempo — keep HR ≤155, treat as active recovery not an extra quality day.
- **W12 so far:** Mon run ⚠️ HR 180 (≤155 target, 4th breach), Tue weights ✅, Wed bike intervals ⚠️ (Zwift "Threshold Hold" 52:49 avg HR 152 — shorter and lower-intensity than 4×8min @165–175 prescribed). The quality stimulus for Stage Sim week was underdelivered mid-week.
- **Adherence 11/14** (4-week, 79%) — long MTBs (29, 37 km) carrying Imfolozi readiness to **81%** (on-track). Mid-week sessions (bike intervals, Fri tempos) continue to slip.
- **Foot:** No new injury-log entry since 27 May ("90% better"). Prehab must stay daily through Stage Sim and race week — ACWR near-spike + PF history = elevated re-flare risk.
- **Next:** Sat 13 Jun Stage 1 Sim 40 km + Sun 14 Jun Stage 2 Sim 15 km. Execute controlled. Watch HR on back-to-back to avoid additional overreach.


---

## Cycle auto — 2026-06-12

- **Sync at:** 2026-06-12T00:12:05Z
- **Data source:** Strava API
- **Activity baseline:** 5 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-06-13

- **Sync at:** 2026-06-13T00:09:13Z
- **Data source:** Strava API
- **Activity baseline:** 5 activities in last 7 days, 52 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-06-14

- **Sync at:** 2026-06-14T00:09:17Z
- **Data source:** Strava API
- **Activity baseline:** 5 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 10 — 2026-06-14 (manual · W12 final day · Stage 1 Sim miss · Imfolozi 13d)

- **Plan gate:** Current. W12 (8–14 Jun) covers today; injury log (27 May) older than plan (8 Jun); Imfolozi 13d out (not <7 — next week is the taper); all 4 races in plan.
- **⚠️ STAGE 1 DRESS REHEARSAL MISSED:** Sat 13 Jun plan = 40 km outdoor MTB, race kit, race bike, race nutrition — the ONLY back-to-back ride scheduled before Imfolozi. Actual = Zwift "Big Loop in Watopia" 20.09 km, 1:37, avg HR 146. Race nutrition has NOT been rehearsed; race-kit fit on bike has NOT been tested outdoors. Imfolozi 13 days away.
- **ACWR 1.25 — recovered into safe band** (acute 529, chronic avg 422). Cycle 9 flagged 1.47 caution; Jun 6 MTB (RE 232) aged out of the acute window and Jun 13 Zwift (RE 209) replaced it. No current load spike, but Stage 2 Sim today + Imfolozi race week will continue loading.
- **W12 adherence (6 of 7 days done):** Mon run ⚠️ HR 180 (4th consecutive easy-run breach, ≤155 target) · Tue weights ✅ · Wed Zwift threshold 52:49 ⚠️ (shorter than 4×8 min prescribed) · Thu weights ✅ · Fri tempo ❌ · Sat Stage 1 Sim ⚠️ (Zwift 20 km indoor, not 40 km outdoor dress rehearsal) · Sun Stage 2 Sim TBD.
- **4-week adherence ~68%:** W9 43% · W10 100% · W11 57% · W12 71% (partial). Mid-week quality sessions (Fri tempos, full bike intervals) are the consistent gap; long rides are carrying Imfolozi readiness.
- **Bike vol 4wk: 122.9 km / 150 km target.** Longest outdoor MTB: 36.86 km (Jun 6) — not yet at the 40–50 km dress-rehearsal standard. The Zwift rides are supplementing but not substituting for trail-specific prep.
- **Foot:** No new injury-log entry since 27 May. Tolerating high-HR runs without logged pain, but the 4 consecutive easy-run HR breaches (168, 182, 177, 180) on a PF-recovering foot remain the primary re-flare risk.
- **Priority actions before Imfolozi:** (1) Complete Stage 2 Sim today (15 km outdoor MTB, 07:30). (2) Do a short outdoor nutrition rehearsal ride in W13 (20–25 km is enough to test the gel/bottle protocol). (3) Keep W13 easy bike + foot prehab daily — ACWR will naturally peak from race-week loading.


---

## Cycle auto — 2026-06-15

- **Sync at:** 2026-06-15T00:11:56Z
- **Data source:** Strava API
- **Activity baseline:** 6 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 11 — 2026-06-15 (manual · W12 complete · W13 freshen starts · ACWR caution re-triggered)

- **Plan gate:** Current. W13 (15–21 Jun) covers today; injury log (27 May) older than plan (8 Jun); Imfolozi 12d out (not <7); all 4 races in plan.
- **W12 COMPLETE — Stage Sim outcome:** Both sims done on Zwift indoors. Sat 13 = Zwift 20 km / 1:37 / avg HR 146 (vs. 40 km outdoor MTB prescribed). Sun 14 = Zwift Coast Crusher 42.6 km / 1:51 / avg HR 155 (vs. 15 km outdoor MTB prescribed). Volume on Sun exceeded target; but **no outdoor trail riding, no race-kit fit test, no nutrition rehearsal executed**. This is the critical gap 12 days out.
- **⚠️ ACWR 1.46 — caution zone re-entered** (acute 7d RE 731, chronic avg 502/wk). Sun Jun 14 Zwift (RE 340) spiked the acute load — same caution level as Cycle 9 (1.47). W13 is freshen week by design; volume should drop naturally. Do not add extra sessions.
- **Milestone: Bike vol 4wk 165.5 km ≥ 150 km target ✓** — Imfolozi bike-volume readiness criterion met for the first time. Long MTBs (29, 37 km) + Zwift cross-training got there.
- **4-week adherence ~68%:** W9 43% · W10 100% · W11 57% · W12 71%. Mid-week quality (Fri tempos, full bike intervals) remains the consistent gap. Long rides carrying the prep.
- **Easy-run HR breaches: 4 consecutive** (May 20: 168 · May 27: 182 · May 31: 177 · Jun 8: 180 — all prescribed ≤155). No foot pain logged. PF risk remains elevated with ACWR at 1.46.
- **W13 priority actions (non-negotiable before Imfolozi):** (1) **Sat 20 Jun — MTB 25–30 km outdoors with race nutrition**: gel at 45 min, bottle every 45 min, race kit on bike — this is the only remaining opportunity for an outdoor dress rehearsal. (2) **Mon 15 Jun easy run** — keep HR ≤155; break the breach streak. (3) **Wed bike session** — last quality ride; controlled, HR ≤180, don't add load. (4) Daily foot prehab — non-negotiable.

---

## Cycle 12 — 2026-06-15 (manual · health-screen integration · plan revised)

- **Notable event:** folded the **15 Jun executive health screen** into the plan (see [[theo-health-screen-review-2026-06-15]]). This is the new input today; Cycle 11 (earlier) already covered the load/adherence review.
- **Health read (athlete-relevant):** broadly clean and *confirms good systemic load tolerance* — normal FT3 (no energy-deficiency signal), healthy total testosterone, **ferritin 68.8 / TSAT 25.5% = adequate iron** (validated by ESR 2 / low CRP), no anaemia (Hb 14.8), normal ECG (sinus 63). **Green light to continue the block.** Training-relevant watch-items: **vitamin D 19.92 ng/ml (insufficient)** and **iron not buffered**; CRP 4.6 is consistent with training load (recovery discipline matters).
- **Plan changes applied & mirrored (repo + human + Obsidian, all identical, updated 2026-06-15):** Non-Negotiable Rule 4 (daily D3 1000–2000 IU + iron-aware fuelling); derail #9 cardiac safety-net + #10 supplement insurance; W12 annotated with the indoor-Zwift reality; **W13 Sat 20 Jun upgraded to the outdoor race-kit + nutrition rehearsal** (kept 25–30 km — ACWR 1.46, freshen week).
- **Load/readiness (unchanged from Cycle 11):** ACWR 1.46 (caution; freshen week should drop it) · bike vol 165.5 km/4wk ✓ · adherence ~68% · 4 consecutive easy-run HR breaches (PF re-flare risk) · Imfolozi 12 days out.
- **Dashboard:** re-rendered from cache with the revised plan (render-only; data fresh from 00:11Z sync). No panel changes this cycle.
- **Next:** highest-value action before Imfolozi is the **Sat 20 Jun outdoor nutrition/kit rehearsal** — now the only one left. Hold easy-run HR ≤155 to break the breach streak and protect the foot.


---

## Cycle auto — 2026-06-16

- **Sync at:** 2026-06-16T00:10:17Z
- **Data source:** Strava API
- **Activity baseline:** 6 activities in last 7 days, 54 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 13 — 2026-06-16 (automated daily · ACWR spike above 1.5 · W13 freshen)

- **⚠️ ACWR 1.58 — crossed the 1.5 injury-risk spike threshold** (build dashboard confirmed). Highest of the block. Acute load driven by Sun Jun 14 Zwift 42.6 km (RE 340) + Mon Jun 15 run (RE 141). W13 is the designed freshen week — volume MUST drop this week or ACWR stays in the red zone into Imfolozi (11 days).
- **5th consecutive easy-run HR breach — Mon 15 Jun:** 5.01 km @ 6:05/km, avg HR **178** vs ≤155 target. Pattern: May 20 (168) · May 27 (182) · May 31 (177) · Jun 8 (180) · Jun 15 (178) — all prescribed Z2 runs, all executed at Z4/LT. No foot pain logged in any of these, but the compounded risk (5-run streak + ACWR 1.58 + active PF) is elevated.
- **Plan gate:** Current (W13 15–21 Jun covers today; plan updated 2026-06-15; no new races). No revision needed.
- **Race readiness (Imfolozi 11d):** 95% (on-track). Bike vol 165/150 km ✓, longest MTB 37/40 km ✓. One gap remains: **outdoor race-kit + nutrition rehearsal (Sat 20 Jun)** — gel/bottle test, race bike, race kit. Non-negotiable.
- **4-week adherence 79%** (15/19 planned sessions). Mid-week quality sessions (Fri tempos, full bike intervals) are the consistent gap; long rides carrying readiness.
- **Amashova (33d): 53% — behind.** Longest road ride 43/90 km; road vol 99/200 km. Phase 4 pivot starts after Imfolozi — must land the 70 km road ride on Sat 4 Jul.
- **Action priority this week:** (1) ACWR must drop — today's Weights (light) fine; Wed bike session = last quality ride, keep HR controlled; Sat 20 Jun outdoor rehearsal = critical but keep to 25–30 km, not 40 km. (2) Easy-run HR ≤155 when running. (3) Daily foot prehab.


---

## Cycle auto — 2026-06-17

- **Sync at:** 2026-06-17T00:09:58Z
- **Data source:** Strava API
- **Activity baseline:** 6 activities in last 7 days, 54 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-06-18

- **Sync at:** 2026-06-18T00:09:09Z
- **Data source:** Strava API
- **Activity baseline:** 6 activities in last 7 days, 54 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-06-19

- **Sync at:** 2026-06-19T00:09:41Z
- **Data source:** Strava API
- **Activity baseline:** 6 activities in last 7 days, 55 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-06-20

- **Sync at:** 2026-06-20T00:08:49Z
- **Data source:** Strava API
- **Activity baseline:** 6 activities in last 7 days, 55 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 14 — 2026-06-20 (manual · T-7 Imfolozi · ACWR still elevated · outdoor rehearsal day)

- **Plan gate:** Current. W13 (15–21 Jun) covers today; plan updated 2026-06-15; all 4 races reflected; Imfolozi taper (W13) + race week (W14) written. No revision.
- **⚠️ ACWR 1.59 — STILL above 1.5 injury-risk threshold at T-7.** Cycle 13 (Jun 16) expected freshen week to drop it — it hasn't. The acute load remains elevated because Jun 13 Zwift (RE 209) + Jun 14 Zwift (RE 340) + Jun 15 run (RE 141) are still inside the 7-day window. Freshen week mid-sessions (Wed Zwift 119, Thu weights 24) kept acute load high. ACWR was 1.58 on Jun 16; now 1.59 — no meaningful drop. Imfolozi race weekend (Sat 27 Stage 1 + Sun 28 Stage 2) will add further acute load from this already-elevated base.
- **T-7 milestone crossed — Imfolozi race week starts Mon 22 Jun.** Stage 1 (40 km, 07h30 Sat 27) and Stage 2 (15 km, 07h30 Sun 28). Registration Fri 26 Jun 13h00–20h00.
- **W13 adherence so far (5 days):** Mon run ✅ (⚠️ HR 178, 5th consecutive easy-run breach · ≤155 target) · Tue hike instead of weights ⚠️ · Wed Zwift ✅ (HR 147, lower than 170–180 target) · Thu weights ✅ · Fri easy bike ❌ missed.
- **TODAY (Sat 20 Jun) = outdoor race-kit + nutrition rehearsal (25–30 km).** Last opportunity before Imfolozi. Non-negotiable: race bike, race kit, full nutrition (gel at 45 min, bottle every 45 min). CRITICAL: keep to 25–30 km — do not stretch to 40 km with ACWR at 1.59.
- **5th consecutive easy-run HR breach (Jun 15: 178 avg HR):** all prescribed easy runs are being executed at Z4/LT. Pattern unchanged since Cycle 7. No foot pain reported, but PF re-flare risk remains elevated at ACWR 1.59.
- **Action before Imfolozi:** Outdoor rehearsal today (controlled). Tomorrow Sun 21 Jun = 8–10 km easy run (final foot test before Absa 10K — keep HR ≤155, walk if anything twinges). Then race week: Mon easy spin, Tue light weights, Wed openers, Thu rest, Fri registration.
- **Amashova (29d): ~53% — behind.** Phase 4 road pivot starts immediately after Imfolozi. Sat 4 Jul 70 km road ride is the first non-negotiable of Phase 4.


---

## Cycle auto — 2026-06-21

- **Sync at:** 2026-06-21T00:09:24Z
- **Data source:** Strava API
- **Activity baseline:** 6 activities in last 7 days, 55 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 15 — 2026-06-21 (manual · T-6 Imfolozi · outdoor rehearsal confirmed missed · ACWR drops into safe zone)

- **Plan gate:** Current. W13 (15–21 Jun) covers today; plan updated 2026-06-15; Imfolozi taper (W13) + race week (W14) written. No revision.
- **🚨 Sat 20 Jun outdoor race-kit + nutrition rehearsal CONFIRMED MISSED — 3rd consecutive miss.** Actual: Zwift "Watopia's Waistband" 1:15:46, 25.04 km, avg HR 134. Originally scheduled W12 Sat 13 → moved to W13 Sat 20 → missed again. Race nutrition (gel at 45 min, bottle every 45 min, gut test) and race-kit outdoor fit have NOT been rehearsed before Imfolozi (T-6). Highest-risk gap entering race week.
- **ACWR dropped to ~0.82 — back in safe zone.** Jun 14 Zwift RE 340 aged out of the 7-day acute window (acute now ~411 RE). Freshen week worked for load management: ACWR fell from 1.59 (Cycle 14, Jun 20) to the lower-safe-band. This is the intended pre-race state.
- **W13 adherence (6 of 7 days, Sun 21 Jun run still pending):** Mon run ⚠️ HR 178 (5th consecutive easy-run breach ≤155 ceiling) · Tue hike instead of weights ⚠️ · Wed Zwift ✅ (HR 147, below 170–180 target but threshold stimulus) · Thu weights ✅ · Fri easy bike ❌ missed · Sat outdoor rehearsal ❌/⚠️ (Zwift substituted, nutrition not tested).
- **Today (Sun 21 Jun):** prescribed 8–10 km easy run on grass (HR ≤155). Pre-Absa foot test. Not yet logged — will appear in tomorrow's build.
- **Easy-run HR breach streak: 5 consecutive** (May 20: 168 · May 27: 182 · May 31: 177 · Jun 8: 180 · Jun 15: 178). No foot pain reported, but pattern unchanged. Approaching race week: keep W14 easy spins/openers genuinely easy.
- **Imfolozi 6 days — practical note:** outdoor nutrition rehearsal window has closed. Recommend rehearsing nutrition protocol mentally and on the morning warmup spin (Fri 26 Jun openers — 20 min, 2 × 30 sec), accepting the gut-test risk is now race-day managed rather than pre-tested.


---

## Cycle auto — 2026-06-22

- **Sync at:** 2026-06-22T00:09:12Z
- **Data source:** Strava API
- **Activity baseline:** 5 activities in last 7 days, 54 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 16 — 2026-06-22 (manual · W14 IMFOLOZI RACE WEEK starts · Sun foot test confirmed missed)

- **Plan gate:** Current. W14 (22–28 Jun) covers today; plan updated 2026-06-15; taper week + race written. No revision.
- **🏁 RACE WEEK — Imfolozi 55 km MTB in 5 days.** Stage 1 Sat 27 Jun 40 km · Stage 2 Sun 28 Jun 15 km. Registration Fri 26 Jun 13h00–20h00. W14 plan: Mon easy spin/rest · Tue light weights · Wed 45 min easy + 3 × 1 min openers · Thu rest + pack · Fri travel + registration + 20 min easy spin.
- **Sun 21 Jun foot test run CONFIRMED MISSED** (pending in Cycle 15, now confirmed by fresh build — 0 runs in last 7 days). Pre-Absa 10K foot assessment not executed. **Consequence: Absa 10K strategy (1:02–1:05 vs 1:08 finish) cannot be decided until the first easy run in W15 (Wed 2 Jul)** — that becomes the new foot-test session.
- **ACWR ~0.72 — planned taper state.** Jun 14 Zwift (RE 340) aged out of the acute window; freshen week worked for load management. This is the intended race-week state: body freshen, no new load until race day.
- **Outdoor race-kit + nutrition rehearsal: never done (3 missed opportunities).** Accepted risk per Cycle 15 — gut-test is now race-day managed. Mental rehearsal recommended on the Fri 26 Jun warmup spin.
- **Easy-run HR breach streak: 5 consecutive** (through Jun 15). No run logged since Jun 15. Pattern paused by freshen week; enforce HR ≤155 strictly on W15 recovery runs.
- **Race-week priorities:** (1) Rest and hydrate — no extra sessions. (2) Pack race kit + nutrition plan before Thu. (3) Fri 26 registration + 20 min easy spin + 2 × 30 sec openers. (4) Sat 27 Stage 1: RPE 6–7, conversational first 2/3, save legs for Sunday. (5) Post-race: first easy run in W15 = foot test + ACWR reset.


---

## Cycle auto — 2026-06-23

- **Sync at:** 2026-06-23T00:09:15Z
- **Data source:** Strava API
- **Activity baseline:** 5 activities in last 7 days, 54 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 17 — 2026-06-23 (manual · T-4 Imfolozi · race-week protocol breach)

- **Plan gate:** Current. W14 (22–28 Jun) covers today; plan updated 2026-06-15; race week fully written. No revision.
- **🚨 Race-week protocol breach — Mon Jun 22:** W14 plan = "Easy 30 min spin OR rest". Actual = **10.03 km run @ 6:21/km, avg HR 174, RE 289** — threshold-intensity 10 km run 4 days before Imfolozi Stage 1. This is the 6th consecutive easy-prescribed run above the ≤155 HR ceiling (streak: May 20 168 · May 27 182 · May 31 177 · Jun 8 180 · Jun 15 178 · Jun 22 174). Appeared to serve as the delayed Sun 21 Jun foot-test run (Sun was missed), but intensity was wrong for race week. Legs may carry residual fatigue into race day.
- **ACWR 0.88** — safe zone, up from the 0.72 taper state (Jun 22 RE 289 re-entered the 7-day acute window). No spike, but load is higher than the intended pre-race state.
- **Foot:** 10 km at 6:21/km completed without logged pain → foot is tolerating race-ready distances. But no explicit pain-status update in injury log since 27 May.
- **Imfolozi T-4:** Stage 1 Sat 27 Jun 40 km / 07h30, Stage 2 Sun 28 Jun 15 km / 07h30. Registration Fri 26 Jun 13h00–20h00. Remaining W14: Tue 23 light weights; Wed 24 easy 45 min + 3×1 min openers; Thu 25 rest + pack; Fri 26 travel + registration + easy spin. **No more quality sessions before race day.**
- **Race-week directives:** (1) No additional runs before race day. (2) Wed openers = genuinely easy — HR ≤155, 3 brief pickups only. (3) Hydrate hard Thu–Fri. (4) Nutrition plan: mental rehearsal since outdoor test never happened — gel at 45 min, bottle every 45 min, no surprises.


---

## Cycle auto — 2026-06-24

- **Sync at:** 2026-06-24T00:09:34Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-06-25

- **Sync at:** 2026-06-25T00:09:09Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-06-26

- **Sync at:** 2026-06-26T00:09:27Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 18 — 2026-06-26 (manual · RACE EVE — Imfolozi Stage 1 TOMORROW)

- **Plan gate:** Current. W14 (22–28 Jun) covers today; plan updated 2026-06-15; taper + race week written. No revision.
- **🏁 MILESTONE: Imfolozi 55 km MTB race eve.** Stage 1 (40 km, 07h30 Sat 27 Jun) in ~7 hours. Stage 2 (15 km, 07h30 Sun 28 Jun) the following morning. Registration today 13h00–20h00 at race village.
- **ACWR 0.66 — appropriate taper.** (7-day RE 385: Jun 20 Zwift 96 + Jun 22 run 289; 28-day avg 83.1 RE/day.) Taper worked — ACWR fell from the 1.59 caution peak (Cycle 14, Jun 20) to well below the safe-band lower bound. Body is freshen-ready for race day.
- **W14 adherence (Mon–Fri): 1/4.** Mon 22: 10 km run HR 174 (plan = easy spin/rest — 6th consecutive easy-run HR breach). Tue 23, Wed 24: nothing logged (weights + easy openers both missed). Thu 25: rest ✓. The unlogged Wed openers session is low-risk to skip — legs fresher for race day without it.
- **Outstanding risk — outdoor nutrition rehearsal: 3 missed, never executed.** Gel-at-45-min / bottle-every-45-min protocol goes into Imfolozi untested on trail. Race-day managed: rehearse mentally on the Fri evening warmup spin tonight; stick to the plan, no improvisation on course.
- **Foot: holding.** Jun 22 10 km run (6:21/km) completed without logged pain — last formal injury-log entry was May 27 (90% better). No acute deterioration. Continue prehab tonight.
- **Post-race priorities:** Mon 29 Jun = full rest. First W15 easy run (Wed 2 Jul) = foot reassessment + ACWR reset. Immediate pivot to road cycling for Amashova (23 days, Phase 4).


---

## Cycle auto — 2026-06-27

- **Sync at:** 2026-06-27T00:09:01Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 52 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 19 — 2026-06-27 (manual · IMFOLOZI RACE DAY — Stage 1)

- **🏁 MILESTONE: Imfolozi 55 km MTB — Stage 1 today (40 km, 07h30), Stage 2 tomorrow (15 km, 07h30).** This is the A-race the entire May–Jun block was built around.
- **ACWR 0.58** — taper complete, below safe-band floor by design. Body is freshen-ready. Post-race (both stages combined RE ~400-500 est.) ACWR will rebound to ~0.8-1.0.
- **Bike vol 4wk: 165.6 km ✓** (target 150 km met). Longest MTB 36.86 km (Jun 6). Volume readiness green.
- **Outstanding gap going in:** outdoor nutrition rehearsal never executed (3 missed opportunities — all done on Zwift). Gel-at-45-min / bottle-every-45-min untested on trail. Race-day managed; stick to the plan.
- **Foot: holding.** Jun 22 10 km run (6:21/km, HR 174) completed without pain — no new injury-log entry since May 27 ("90% better"). Continue prehab tonight and tomorrow morning.
- **Easy-run HR breach streak: 6 consecutive** — not actionable race day; flag for W15 recovery runs (enforce ≤155).
- **Post-race log:** Stage 1 result should appear in tomorrow's build. If Stage 2 (Sun 28) syncs, W14 will be complete. Next manual cycle after results land.
- **Phase pivot:** immediately after Imfolozi → road cycling for Amashova (22 days, Sun 19 Jul). Sat 4 Jul 70 km road ride is the first non-negotiable of Phase 4.


---

## Cycle auto — 2026-06-28

- **Sync at:** 2026-06-28T00:12:35Z
- **Data source:** cached (Strava unreachable)
- **Activity baseline:** 1 activities in last 7 days, 52 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 20 — 2026-06-28 (manual · IMFOLOZI STAGE 2 RACE DAY · Phase 4 pivot)

- **🏁 MILESTONE: Imfolozi 55 km MTB — Stage 2 today (15 km, 07h30).** W14 A-race block concludes today. Stage 1 result (Sat 27 Jun, 40 km) and Stage 2 (today) not yet in Strava cache — sync was 28+ hours stale (last-sync: 2026-06-27T00:09:01Z). Results should appear in tomorrow's automated build.
- **Dashboard bug patched:** `render_races()` raised `KeyError: 'past'` when a race's `status_cls` was `'past'` (Imfolozi Stage 1 now past its start date). Fixed: `.get(status_cls, "currentColor")` fallback. Dashboard rendered successfully on cached data.
- **ACWR 0.58 (stale/taper):** Pre-race base; Imfolozi stages (est. RE 200–350 each) not in data yet. Post-sync ACWR expected to rebound to ~0.8–1.0 (safe zone).
- **Easy-run HR breach streak: 6 consecutive** (May 20–Jun 22, range 168–182 vs ≤155 ceiling). No foot pain reported. First W15 easy run (Wed Jul 2) is the PF foot-test and must enforce ≤155.
- **Phase 4 pivot (Amashova road build) starts Mon 29 Jun:** Road vol = 0/200 km. Non-negotiables — Sat 4 Jul: 70 km road ride · Fri 10 Jul: Absa 10K easy (≤1:10, do NOT race) · Sun 12 Jul: 85–90 km road ride. Amashova is 21 days away.


---

## Cycle auto — 2026-06-29

- **Sync at:** 2026-06-29T00:09:59Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 53 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 21 — 2026-06-29 (manual · IMFOLOZI COMPLETE · Phase 4 pivot · ACWR spike)

- **🏆 MILESTONE: Imfolozi 55 km MTB COMPLETED.** Stage 1 Sat 27 Jun: 40.6 km / 3:08 / avg HR 163 / 941m elevation. Stage 2 Sun 28 Jun: 11.9 km / 48 min / avg HR 147 (slightly shorter than planned 15 km — likely course variation). The entire May–Jun block was built around this race; it landed. Foot held across both stages.
- **⚠️ ACWR 1.63 — above the 1.5 injury-risk spike threshold.** Acute 7-day RE = 1080 (run 289 + Stage 1 684 + Stage 2 107). Chronic weekly avg = 664 RE. This spike is expected post-A-race but elevated given active PF recovery. Today is W15 Day 1 (planned Rest) — ACWR will drop naturally through the recovery week. No additional load before Wed 2 Jul easy run.
- **Easy-run HR breach streak: 6 consecutive** (May 20: 168 · May 27: 182 · May 31: 177 · Jun 8: 180 · Jun 15: 178 · Jun 22: 174). All prescribed Z2 runs executed at Z4/LT. Foot has held without logged pain, but this pattern must be addressed in W15+ — enforce HR ≤155 ceiling, especially on the Wed 2 Jul foot-test run.
- **Phase 4 pivot (Amashova road build) starts today (W15):** Road vol = 0/200 km target. Amashova (106 km road cycling) is 20 days away. Non-negotiables: Sat 4 Jul 70 km road ride · Fri 10 Jul Absa 10K easy (do not race) · Sun 12 Jul 85–90 km road ride.
- **Plan updated:** Imfolozi checkboxes marked complete; `updated:` bumped to 2026-06-29. Plan-history entry appended. Obsidian mirror needs manual sync.


---

## Cycle auto — 2026-06-30

- **Sync at:** 2026-06-30T00:11:27Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 52 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-01

- **Sync at:** 2026-07-01T00:10:37Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 51 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-02

- **Sync at:** 2026-07-02T00:10:41Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 50 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 22 — 2026-07-02 (manual · post-Imfolozi ACWR recovery · Phase 4 Day 4)

- **Plan gate:** Current. W15 (29 Jun–5 Jul) covers today (Thu); plan updated 2026-06-29; all races reflected; no triggers fired.
- **ACWR ~1.22 — back in safe zone (0.8–1.3).** Recovered from the post-Imfolozi spike of 1.63 (Cycle 21, Jun 29) via 4 rest/recovery days. Acute (last 7d) = Stage 1 RE 684 + Stage 2 RE 107 = 791; chronic weekly avg = 648. Recovery working.
- **W15 (Jun 29–Jul 2 so far):** Mon Rest ✓ · Tue weights + Wed easy run not logged in Strava (either unlogged or not yet done) · Thu weights today (pending). No post-race foot pain reported across Imfolozi stages.
- **⚠️ CRITICAL — Sat 4 Jul 70 km road ride is 2 days away.** First road ride for Amashova (17 days). Road vol = 0/200 km. Skipping this would make a first-time 90 km road rehearsal (Sun 12 Jul) an even greater leap. Non-negotiable.
- **Injury log stale since 2026-05-27 (36 days).** Last entry: 90% PF recovery. Foot held across both Imfolozi stages (10 km run Jun 22 + 40.6 km MTB Jun 27 + 11.9 km MTB Jun 28, no logged pain). Recommend updating injury log with post-Imfolozi status (manual only — cannot reach Obsidian from here).
- **Upcoming:** Sat 4 Jul 70 km road ride · Fri 10 Jul Absa 10K easy (≤1:10, do NOT race) · Sun 12 Jul 85–90 km road ride dress rehearsal · Sun 19 Jul Amashova 106 km.


---

## Cycle auto — 2026-07-03

- **Sync at:** 2026-07-03T00:11:10Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 48 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 23 — 2026-07-03 (manual · Phase 4 Day 5 · Amashova gap quantified · foot test pending)

- **Plan gate:** Current. W15 (29 Jun–5 Jul) covers today (Fri); plan updated 2026-06-29; no triggers fired.
- **ACWR 1.22 — safe zone.** Recovered from post-Imfolozi spike of 1.63 (Jun 29) via rest week. No spike concern.
- **4-week adherence: 54% (13/24).** Post-race recovery week depressed the count — weights unlogged in Strava, Wed foot test run missed. Imfolozi stages carried the block's load.
- **⚠️ Wed Jul 1 easy run CONFIRMED MISSED — first post-Imfolozi foot test not executed.** No run logged since Jun 22. Absa 10K is Fri Jul 10 (7 days). Need at least one easy run (HR ≤155) before race day. Today is road bike, Sat is 70 km road ride, Sun 5 Jul = first run window.
- **⚠️ Amashova (16d): 59% — behind.** Longest road ride 43/90 km; road vol 4wk 129/200 km. **Sat 4 Jul 70 km road ride (tomorrow) is non-negotiable** — first real road ride of Phase 4. Missing it would mean the first 70 km+ road attempt is race week.
- **Foot: stable.** Dashboard: "Resolving, ~90% recovered." No pain logged across both Imfolozi stages or since. Injury log last updated 27 May — post-Imfolozi status update needed (manual/Obsidian only).


---

## Cycle auto — 2026-07-04

- **Sync at:** 2026-07-04T00:09:29Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 48 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-05

- **Sync at:** 2026-07-05T00:09:48Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 48 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 24 — 2026-07-05 (manual · Phase 4 Day 7 · Amashova critical gap)

- **Plan gate:** Current. W15 (29 Jun–5 Jul) covers today; plan updated 2026-06-29; all races reflected. No triggers fired.
- **ACWR: 0.18 — post-race trough.** Acute 7d RE = 107 (Stage 2 only; Stage 1 aged out). Chronic weekly avg = 590. Expected post-A-race, but the trough is now 7 days deep — resumes urgent.
- **🚨 Sat 4 Jul 70 km road ride NOT LOGGED — Phase 4 non-negotiable missed.** Zero road/outdoor bike rides since Imfolozi. All 28d bike km are Zwift. With Amashova in 14 days (Sun 19 Jul), the first outdoor road ride still hasn't happened. Remaining window: today (easy run or rest) → Mon 6 Jul easy run → Tue light weights → **Wed 8 Jul bike intervals (last hard session before Absa)** → Thu rest → Fri Absa 10K → Sat/Sun: 85–90 km road ride is the dress rehearsal (was planned Jul 12 as the big one — the Jul 4 ride was supposed to be the easier 70 km lead-in). With Jul 4 missed, the Jul 12 90 km ride is now a first-ever outdoor road ride at that distance — risk elevated.
- **4-week adherence: ~46%** (Jun 7–Jul 5). Imfolozi stages carried the block; W15 is near-zero (1/7 = 14%). Weights + easy runs all unlogged in Strava this week.
- **Foot: holding.** No pain logged across Imfolozi stages. Last run Jun 22 (10 km @ 6:21/km, HR 174 — hard, not easy). **Post-race foot test run still not done (13 days since last run).** Absa 10K is Fri Jul 10 — needs at least 1 easy run before. Today's plan says "Easy 30 min run or rest" — this should be the foot test.
- **Easy-run HR breach streak: 6 consecutive** (through Jun 22 — all ≥174 avg vs ≤155 ceiling). Streak technically paused by recovery (no runs). Must enforce ≤155 when running resumes — foot still resolving, PF re-flare risk persists.
- **Race countdown:** Absa 10K 5d · Amashova 14d · Hollywoodbets 56d.
- **Action priority:** (1) Today — easy 30 min run as foot test, HR ≤155 strict. (2) Mon 6 Jul — easy run 4 km. (3) Wed 8 Jul — bike intervals per plan. (4) **Sat 12 Jul — 85–90 km outdoor road ride is now the ONLY long road ride before Amashova.** Do not miss it. Nutrition and kit rehearsal must happen on that ride.


---

## Cycle auto — 2026-07-06

- **Sync at:** 2026-07-06T00:14:17Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 48 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 25 — 2026-07-06 (automated daily · plan revised · ACWR trough · W16 start)

- **Plan revision (trigger e):** Sat 4 Jul 70 km road ride confirmed missed — no activities logged Jun 29–Jul 5 (full W15 rest). Plan annotated with missed check-in and Week 16 warning block. Injury log updated: foot status upgraded from "Resolving ~90%" to "Effectively resolved" following Imfolozi completion (0/10 pain both stages). `plans/training-plan.md updated: 2026-07-06`.
- **ACWR ≈ 0.0** — Stage 2 Jun 28 (RE 107) aged out of the 7-day window today. Acute = 0; chronic avg = 590/wk. ACWR has collapsed from the post-Imfolozi spike of 1.63 (Jun 29) to a full trough. Lowest of the block. Not injury risk, but undertraining risk with Amashova 13 days away. Today's Mon easy run (4 km, HR ≤155) is the reset.
- **4-week adherence ~46%;** W15 near-zero (0 logged sessions). Imfolozi A-race carried the block. The 6-consecutive easy-run HR breach streak (May 20–Jun 22, all ≥174 vs ≤155) is technically paused — must enforce ≤155 when running resumes or the PF re-flare risk re-opens.
- **Critical path to Amashova (13d):** Mon easy run → Wed 8 Jul bike intervals (last hard session) → Thu rest → Fri Absa 10K easy C-race (≤1:10, do NOT race) → Sat easy spin → **Sun 12 Jul 85–90 km outdoor road ride (non-negotiable — the ONLY long road ride before Amashova)**. Nutrition + kit dress rehearsal must happen on the Sunday ride.
- **Race countdown:** Absa 10K 4d · Amashova 13d · Hollywoodbets 55d. Foot: resolved.


---

## Cycle auto — 2026-07-07

- **Sync at:** 2026-07-07T00:10:00Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 48 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-08

- **Sync at:** 2026-07-08T00:09:51Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 47 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-09

- **Sync at:** 2026-07-09T00:10:04Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 46 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 26 — 2026-07-09 (automated daily · ABSA 10K EVE · Amashova T-10 · Wed intervals missed)

- **Plan gate:** Current. W16 (6–12 Jul) covers today; plan updated 2026-07-06; all races reflected; Absa has Thu rest + easy-effort Friday covered. No revision.
- **🏃 ABSA 10K TOMORROW (Fri 10 Jul, C race tune-up).** Easy effort target: ≤1:10, HR ≤160. Do NOT race. Last run: Jun 22 (17 days ago). Foot resolved (0/10 across both Imfolozi stages). Today is prescribed rest — hold it.
- **⚠️ Wed 8 Jul bike intervals CONFIRMED MISSED.** 5×5 min @ HR 165–175 not executed. Means Amashova going in with zero road cycling quality sessions since Imfolozi (Jun 28) and ACWR ≈ 0. No mid-week cardio logged this week at all (Mon = walk only).
- **ACWR ≈ 0 — full trough.** Acute 7-day RE ≈ 0 (Jul 6 walk, RE=0); chronic weekly avg ≈ 550. Undertraining risk, not injury risk — but the jump to Sun 12 Jul 85–90 km road ride (3 days away) will be significant.
- **🚨 Sun 12 Jul 85–90 km outdoor road ride is 3 days away and NON-NEGOTIABLE.** It is the ONLY long road ride before Amashova (T-10). Race kit + full nutrition dress rehearsal must happen on this ride. Skipping or shortcutting it would mean a first-ever 106 km road ride is Amashova race day.
- **Foot: 0/10, resolved.** Continue daily prehab. Enforce HR ≤160 during Absa.


---

## Cycle auto — 2026-07-10

- **Sync at:** 2026-07-10T00:10:31Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 45 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-11

- **Sync at:** 2026-07-11T00:10:43Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 44 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 27 — 2026-07-11 (automated daily · Absa 10K outcome unknown · ACWR trough · Amashova T-8)

- **Plan revision (trigger a):** Absa 10K (Fri 10 Jul) still in Active Races. Moved to Past with result "pending Strava upload" — no activity in Strava as of 11 Jul sync (44 activities, down from 45). Checklist item flagged `[?]`. Plan + race-calendar `updated: 2026-07-11`. **Obsidian local mirror needs manual sync.**
- **⚠️ Absa 10K outcome unknown.** No Strava activity for Jul 10. Either the race was not run, or it was run and not yet uploaded. If Theo ran it: upload the Garmin activity to Strava and the next build will capture the result. If skipped: note in the injury log and plan checklist.
- **ACWR 0.00 — full detraining trough** (7-day acute RE = 0 from Mon Jul 6 walk RE=0; chronic avg ~550/wk). Not injury risk but the sudden jump to tomorrow's 85–90 km road ride will be significant. Execute at RPE 5–6 (HR ≤155), eat + drink on schedule — legs will be undertrained.
- **4-week adherence 35% (8/23)** — depressed by W15 full recovery + W16 low logging. Only logged session this week: Jul 6 morning walk.
- **🚨 TOMORROW Sun 12 Jul = 85–90 km outdoor road ride — non-negotiable.** The ONLY long road ride before Amashova (T-8). Nutrition + kit dress rehearsal must happen on this ride. Missing it means a first-ever 106 km road ride would be Amashova race day. This is the highest-priority session left in Phase 4.
- **Amashova (T-8): 50% readiness (behind).** Longest road ride 43/90 km; road vol 4wk 89/200 km. If Sun 12 Jul lands at 85–90 km, readiness will jump significantly.
- **Foot: 0/10, effectively resolved.** Daily prehab continues.


---

## Cycle auto — 2026-07-12

- **Sync at:** 2026-07-12T00:10:39Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 44 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-13

- **Sync at:** 2026-07-13T00:31:57Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 44 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 28 — 2026-07-13 (automated daily · AMASHOVA T-6 · critical prep gap confirmed)

- **🚨 AMASHOVA DRESS REHEARSAL CONFIRMED MISSED — T-6.** Sun 12 Jul 85–90 km outdoor road ride (the last non-negotiable before Amashova 106 km on Jul 19) has 0 Strava activity as of 00:31 UTC Jul 13. This was the ONLY long road ride planned for Phase 4 after the Sat 4 Jul 70 km was also missed. Longest outdoor road ride on record: 39.35 km (Apr 19, pre-PF). Going into a 106 km race with no outdoor road rides since Jan–Mar (pre-plan period).
- **ACWR 0.0 — absolute trough.** Acute 7-day RE ≈ 0 (Jul 6 walk, RE=0; Jul 7–12 nothing). Chronic 28-day avg ≈ 53 RE/day. Not injury risk but undertraining for a 106 km race. Last meaningful training was Imfolozi Stage 2 (Jun 28, RE 107) — 15 days ago.
- **Plan vs actual last 7 days:** 0/5 key sessions completed (Jul 6 walk substituted for run; Jul 7 weights ❌; Jul 8 bike intervals ❌; Jul 10 Absa 10K ❌/⚠️ unknown; Jul 11 easy spin ❌; Jul 12 85–90 km road ❌).
- **Absa 10K (Jul 10) outcome still unknown.** No Strava upload as of this sync. Either not run or not uploaded. This will determine whether there's at least one recent cardio session on record.
- **4-week adherence ~35%** (last 4 weeks, Jun 15–Jul 12): only the two Imfolozi race stages and scattered mid-week sessions logged. W16 = 0 key sessions.
- **Amashova (T-6) race strategy revised:** Completion-only goal. Pacing target: HR ≤145 first 50 km (strict — will feel embarrassingly easy), eat every 30 min from first 30 min, drink 1 bottle/hr minimum, accept 5 hr+ finish. The risk is blowing up in the second half at an underprepared aerobic base. The body hasn't done this distance or anything close.
- **Foot: 0/10 (resolved).** Daily prehab continues.
- **Plan revision:** Plan checklist updated — Sun 12 Jul marked ⚠️ MISSED. Plan-history.md entry added.
- **Note:** Obsidian local mirror of plan needs manual sync.


---

## Cycle auto — 2026-07-14

- **Sync at:** 2026-07-14T00:10:33Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 43 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-15

- **Sync at:** 2026-07-15T00:11:44Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 43 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-16

- **Sync at:** 2026-07-16T00:12:40Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 43 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-17

- **Sync at:** 2026-07-17T00:10:45Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 44 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 29 — 2026-07-17 (manual · AMASHOVA T-2 · race-week REST breach)

- **Plan gate:** Current. W17 (13–19 Jul, Amashova race week) covers today (Fri); plan updated 2026-07-13; no triggers fired.
- **⚠️ Race-week REST breach — Thu 16 Jul:** W17 plan = Rest. Actual = **7.05 km run / 57:05 / avg HR 161 / RE 193**. This is the day before race-eve (Sat rest + travel). HR 161 exceeds the easy-run ≤155 ceiling; pace 8:06/km suggests genuinely easy effort despite the HR overshoot, but adding 57 min of running legs the day before an undertrained 106 km cycle is not ideal.
- **T-2 context:** Going into Amashova with 0 outdoor road rides (longest outdoor road ride = 39 km on Apr 19), ACWR ≈ 0.28 (acute 7 km / chronic 25 km/wk by distance), and 0/3 key Phase 4 non-negotiables completed (Jul 4 70 km ❌, Absa 10K ❌ no upload, Jul 12 85–90 km ❌). Race strategy from Cycle 28 stands: completion-only, HR ≤145 first 50 km, eat every 30 min, accept 5+ hr finish.
- **4-week adherence ~35%** (W14–17). Imfolozi stages carried the last meaningful load.
- **Foot: 0/10, resolved.** Daily prehab continues.
- **Action for race day (Sun 19 Jul):** Hold HR ≤145 for first 50 km — this is the single most important determinant of finishing vs blowing up. Do not chase groups. Eat and drink on schedule regardless of feel. Walk any sustained climb in the second half if HR rises above 155.


---

## Cycle auto — 2026-07-18

- **Sync at:** 2026-07-18T00:11:35Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 44 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 30 — 2026-07-18 (AMASHOVA EVE · race-eve run breach · ACWR spike)

- **Plan gate:** Current. W17 (13–19 Jul) covers today; plan updated 2026-07-13; taper + race written; injury log (Jul 6) older than plan. No revision.
- **🚨 RACE-EVE RUN BREACH — Fri 17 Jul:** Plan = "30 min easy spin + openers (pack collection at expo)". Actual = **6.2 km run / 48:25 / avg HR 169 / RE 191**. Third consecutive race-week run instead of prescribed rest or easy spin (Mon 13 missing spin, Thu 16 REST breach 7.05 km HR 161, Fri 17 race-eve run HR 169). This is the 8th overall easy-run HR breach (≤155 ceiling).
- **ACWR 1.30 — jumped to top of safe band** (acute 7d RE 520: Tue weights 136 + Thu run 193 + Fri run 191; chronic 4wk avg 400/wk). Entered the week at ~0. ACWR spike from two back-to-back runs in the final 48 hr before a 106 km race is non-ideal but technically within the safe zone (0.8–1.3).
- **4-week adherence ~35%** — W14–17. Only 3 sessions this week (Tue weights ✓; Thu–Fri runs = plan breaches, not planned sessions). Mon spin ❌ missed, Wed bike openers ❌ missed.
- **AMASHOVA (Sun 19 Jul) RACE STRATEGY (unchanged from Cycle 28):** Completion-only. HR ≤145 first 50 km — non-negotiable, set Garmin alarm. Eat every 30 min from km 30, 1 bottle/hr. No outdoor road rides completed in Phase 4; longest outdoor road ride = 39 km (Apr 19). Accept 5+ hr finish; blowing up in the second half is the primary risk.
- **Foot: 0/10 (resolved).** Daily prehab continues.
- **Next cycle:** Amashova result will appear in Monday's automated build. Manual review post-race to pivot Phase 5 (Hollywoodbets sub-60 run build, 42 days, Aug 30).


---

## Cycle auto — 2026-07-19

- **Sync at:** 2026-07-19T00:09:43Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 43 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-20

- **Sync at:** 2026-07-20T00:14:38Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 43 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 31 — 2026-07-20 (Phase 5 start · Amashova result unknown · ACWR spike 1.59)

- **Phase transition:** Phase 5 (Hollywoodbets Sub-60 Run Build) begins today. W18 Day 1 = planned Rest (Mon 20 Jul). Hollywoodbets 10K is 41 days away.
- **🚨 ACWR spike: 1.59 (above 1.5 injury-risk threshold).** Acute 7d RE = 520 (weights 136 + Thu run 193 + Fri run 191). Chronic 4wk avg dropped to 327.8 today because the Jun 22 long run (RE 289) aged out of the 28-day window. Yesterday ACWR was 1.30 (within safe band); today it crossed the 1.5 ceiling. Particularly significant given PF history — run ramp in Phase 5 must be gradual (HR ≤155, max 4-6 km for first easy runs this week).
- **Amashova result: STILL MISSING after fresh sync (2026-07-20T00:14:38Z, 43 activities unchanged).** Race occurred Sun 19 Jul; sync is now ~14 hr post-race and no activity uploaded. Either not yet uploaded (likely — athlete rest/fatigue) or race not completed. Check tomorrow's auto-build. If completed, ACWR will spike further on upload (a 106 km race RE ~600–800 would push ACWR to ~3.0+).
- **Phase 5 ramp guidance (critical given current ACWR):** Do NOT start run sessions until ACWR drops back toward 1.0. Mon–Tue = rest only. Wed 22 Jul easy run 4 km = absolute maximum. Enforce HR ≤155 ceiling from day 1. This week's plan (W18) is appropriately conservative — follow it exactly.
- **Foot: 0/10.** Effectively resolved; daily prehab continues. Monitor first runs of Phase 5.
- **Obsidian mirror:** plan updated 2026-07-20; manual sync needed.


---

## Cycle auto — 2026-07-21

- **Sync at:** 2026-07-21T00:12:35Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 42 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 32 — 2026-07-21 (manual · ACWR resolves · Amashova still missing 48hr post-race)

- **ACWR 1.17 — returned to safe zone.** Yesterday's 1.59 spike (Cycle 31) was driven by Jul 14 Weights (RE 136) inside the 7-day acute window; today it aged out, dropping acute from 520→384 (Jul 16 run RE 193 + Jul 17 run RE 191). Chronic 4wk avg ≈ 328. Phase 5 run ramp must stay gradual — first runs this week should cap at 4 km, HR ≤155.
- **🚨 Amashova result: 48hr post-race, still no Strava upload (42 activities, unchanged from yesterday).** Race occurred Sun 19 Jul. Either not yet uploaded (manual upload from Garmin/Wahoo pending) or race was not completed. When it uploads, expect ACWR to jump to 2.5–3.5+ (a 106 km race RE ~600–800); if that happens, delay W18 runs until ACWR drops below 1.3.
- **Phase 5 start (Hollywoodbets 10K, Aug 30, 40 days):** W18 today (Tue 21) = Easy 30 min spin OR walk. Plan is correct — no deviation needed. Sub-60 interval sessions don't begin until W20 (5 Aug). Today: active recovery only.
- **Foot: 0/10.** Daily prehab continues. No change since Imfolozi.


---

## Cycle auto — 2026-07-22

- **Sync at:** 2026-07-22T00:12:46Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 42 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 33 — 2026-07-22 (manual · Amashova Day 3 no upload · ACWR 1.25 · Phase 5 W18)

- **🚨 Amashova Day 3 — still no Strava upload (72hr post-race, 42 activities unchanged).** Jul 19 race not in Strava after 3 syncs (Jul 20, Jul 21, Jul 22). At this lag, either Garmin/Wahoo upload is pending (manual action needed) or race was not completed (DNF). When it uploads, expect ACWR spike to 2.5–3.5+ — delay Phase 5 runs until ACWR drops back below 1.3 if that happens.
- **ACWR 1.25** — safe zone. Acute 7d RE = 419 (Jul 16 run 193 + Jul 17 run 191 + Jul 21 weights 35); chronic 28d avg 336.5/wk. Slight uptick from yesterday's 1.17 as Tue weights entered the acute window. Still safe; no spike.
- **Phase 5 W18 (20–26 Jul):** Mon REST ✓ · Tue weights 56:46 ✓ (logged fresh this sync). Today (Wed 22) = easy run 4 km, HR ≤155 — first planned run of Phase 5. Enforce HR ceiling — 8-consecutive easy-run breach streak on record.
- **Hollywoodbets 10K: 39 days (Aug 30). Foot: 0/10.** Sub-60 interval sessions begin W20 (5 Aug). Plan current, no revision needed.


---

## Cycle auto — 2026-07-23

- **Sync at:** 2026-07-23T00:14:55Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 41 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 34 — 2026-07-23 (automated daily · plan revision · ACWR drops · Phase 5 W18 D4)

- **Plan revision (trigger e):** Amashova (Jul 19) still in Active Races 4 days post-race. Moved to Past in `race-calendar.md` with result "not on Strava as of 96hr post-race." Plan checklist item updated to reflect 96hr+ no upload. `updated:` → 2026-07-23.
- **🚨 Amashova — 96hr post-race, still no upload (41 activities).** Fifth consecutive sync with no Jul 19 activity. Action needed: manual Garmin/Wahoo upload to Strava. If race not completed, note DNF in plan checklist.
- **ACWR 0.67 — below safe band floor (0.8).** Jul 16 run (RE 193) aged out today; acute = 226 (Jul 17 run + Jul 21 weights); chronic avg ≈ 337/wk. Undertraining zone — Phase 5 run ramp must start now. If Amashova uploads with RE ~600-800, ACWR will spike to 2.5-3.5+ and W18 runs must pause until it drops below 1.3.
- **4-week adherence 24% (5/21).** Depressed by W15-W16 rest and W17 race breaches. W18 on track: Mon REST ✓ · Tue Weights 56:46 ✓ · Wed run pending next sync · Thu today = weights light.
- **Hollywoodbets (38d): 39%, at-risk.** Run vol 4wk 13/30 km; fastest pace 4wk 7:48/km (target 5:59); no interval sessions yet. Sub-60 build needs to accelerate. Critical: W20 (Aug 5) 5×800m @ 5:30/km, W21 (Aug 12) 4×1km @ 5:55/km.


---

## Cycle auto — 2026-07-24

- **Sync at:** 2026-07-24T00:12:51Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 42 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-25

- **Sync at:** 2026-07-25T00:13:05Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 42 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-26

- **Sync at:** 2026-07-26T00:10:45Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 42 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 35 — 2026-07-26 (manual · W18 last day · ACWR trough · Phase 5 run debt)

- **Plan gate:** Current. W18 (20–26 Jul) covers today (Sun); plan `updated: 2026-07-23`; injury log (Jul 6) older than plan; Hollywoodbets only active race (Aug 30). No triggers fired.
- **ACWR 0.45 — below safe-band floor (0.8).** Acute 7d RE = 80 (Tue weights 35 + Thu weights 45); chronic 28d avg ≈ 177/wk. Significant trough — not injury risk, but detraining concern with Hollywoodbets 35 days out. Phase 5 run base must start immediately in W19.
- **W18 plan vs actual:** Mon REST ✓ · Tue Weights 56:46 ✓ (plan: spin/walk) · Wed easy run 4 km ❌ MISSED · Thu Weights 1:11 ✓ · Fri easy run 5 km ❌ MISSED · Sat REST ✓ · Sun today (easy run 6 km, not yet logged). Last run was Jul 17 (9 days ago). Two consecutive planned runs skipped — first Phase 5 run week was essentially bike-only.
- **🚨 Amashova: 7 days post-race, still no Strava upload (42 activities unchanged).** Either manual upload pending or DNF. If uploaded, ACWR will spike to 2.5–3.5+; delay W19 runs until ACWR drops below 1.3. Manual action needed — check Garmin/Wahoo app and upload.
- **Hollywoodbets (35d): at-risk.** Run vol 4wk ≈13 km vs 30 km target; fastest recent pace 7:48/km vs 5:59/km race target; zero interval sessions completed. W20 (Aug 5) 5×800m @ 5:30/km is the first sub-60 session — 10 days away with essentially no run base under it.
- **Foot: 0/10, resolved.** Daily prehab continues. No new entries since Jun 28.
- **W19 priority (starts tomorrow):** Mon easy run 6 km (HR ≤155) is the reset — must happen. Wed strides + form, Sat long run 10 km. The sub-60 build cannot afford another low-run week.


---

## Cycle auto — 2026-07-27

- **Sync at:** 2026-07-27T00:16:20Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 43 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-28

- **Sync at:** 2026-07-28T00:18:41Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 41 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 36 — 2026-07-28 (automated daily · ACWR recovery 0.45→1.04 · HR breach flag · W19 Day 2)

- **Plan gate:** Current. W19 (27 Jul–2 Aug) covers today; plan `updated: 2026-07-23`; injury log (Jul 6) older than plan; Hollywoodbets only active race (Aug 30, 33 days). No triggers fired.
- **ACWR 1.04 — back in optimal band (0.8–1.3).** Recovery from 0.45 trough (Cycle 35 Jul 26). Acute 7d RE = 194 (Jul 23 weights 45 + Jul 24 run 149); chronic 28d avg ≈ 187/wk. Load is balanced; no spike risk.
- **⚠ Fri Jul 24 run avg HR 182** — plan called for "easy run 5 km, HR ≤155". HR 182 is Z4 tempo territory. Pattern continues: easy-run HR ceiling being breached repeatedly (Jul 16 HR 161, Jul 17 HR 169, Jul 24 HR 182). This is a PF-return risk and sub-60 build inefficiency — aerobic base is not being built at these HRs.
- **Mon Jul 27 easy run 6 km MISSED** — W19 started with a skipped session, continuing the W18 run-debt pattern. Two W18 planned runs (Wed Jul 22, Sun Jul 26) were also missed. Last confirmed run: Jul 24 (4 days ago).
- **🚨 Amashova: 9 days post-race, still no Strava upload.** Manual upload action needed.
- **Hollywoodbets (33d): at-risk.** Sub-60 interval sessions start W20 (Aug 5 — 5×800m @ 5:30/km). Run base remains thin with repeated missed and high-HR sessions.
- **Foot: 0/10.** No new entries. Daily prehab continues.


---

## Cycle auto — 2026-07-29

- **Sync at:** 2026-07-29T00:15:39Z
- **Data source:** cached (Strava unreachable)
- **Activity baseline:** 2 activities in last 7 days, 39 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-07-30

- **Sync at:** 2026-07-30T00:14:00Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 38 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 37 — 2026-07-30 (W19 run debt deepening · Sat long run critical · 31d Hollywoodbets)

- **Plan gate:** Current. W19 (27 Jul–2 Aug) covers today; plan `updated: 2026-07-23`; no triggers fired.
- **ACWR 1.04** — optimal (acute 7d RE=194; chronic 28d avg=187/wk). Load balanced but critically low for Hollywoodbets sub-60 build.
- **🚨 W19 — 5 consecutive missed sessions (Jul 25–29).** Last run: Jul 24 (6 days ago, avg HR **182** vs ≤155 ceiling — 9th consecutive easy-run HR breach). W19 plan through today: Mon easy run ❌ · Tue weights ❌ · Wed strides+form ❌ · Thu weights (today) = TBD. Zero running in W19 so far.
- **Sat Aug 1 = 10 km long run (first long run of Phase 5 / first 10 km since pre-PF).** Two days away. Non-negotiable — the sub-60 build cannot slip further. HR ≤155. If the foot holds at 10 km, the block stays on track.
- **Hollywoodbets 31 days (Aug 30).** W20 5×800m @ 5:30/km starts Aug 5 with essentially zero run base under it. Sub-60 attempt requires immediate and consistent run volume this week and next.
- **Amashova: 11 days post-race, still no Strava upload.** Outcome (finish/DNF) unknown. Manual upload action needed.
- **Foot: 0/10, resolved.** Daily prehab continues.


---

## Cycle auto — 2026-07-31

- **Sync at:** 2026-07-31T00:14:01Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 37 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-08-01

- **Sync at:** 2026-08-01T00:14:28Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 36 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 38 — 2026-08-01 (automated daily · ACWR 0.00 — worst of block · W19 zero runs · sub-60 alarm)

- **Plan gate:** Current. W19 (27 Jul–2 Aug) covers today (Sat); plan `updated: 2026-07-23`; injury log (Jul 6) older than plan; Hollywoodbets only active race (Aug 30, 29d). No triggers fired.
- **⚠ ACWR 0.00 — absolute block trough.** Acute 7-day RE = 0 (zero activities Jul 25–Aug 1); chronic 28-day avg = 187 RE/wk. Not injury risk — detraining risk. This is the lowest ACWR of the entire block, worse than the post-Imfolozi trough of 0.18 (Cycle 24) or the Jul 5 trough of 0.18.
- **🚨 W19 — zero Strava uploads Mon Jul 27 – Fri Jul 31 (5 sessions missed).** Planned: Mon easy run 6 km · Tue weights · Wed strides+form · Thu weights · Fri easy run 6 km. None logged. Today (Sat Aug 1) = **Long run 10 km** (first 10 km since pre-PF, non-negotiable). This is either a Strava upload gap or a genuine rest week — upload any completed activities from Garmin app.
- **🚨 Hollywoodbets 10K: 29 days.** W20 5×800m @ 5:30/km (Aug 5) is **4 days away** — the first critical sub-60 quality session. Entering it with ACWR=0 and zero W19 runs is a serious risk to session quality. If today's 10 km long run lands, ACWR will recover slightly but will still be below 0.5 entering W20. Plan on-target by prescription; execution is the gap.
- **🚨 Amashova: 13 days post-race, still no Strava upload (36 activities).** Outcome (finish/DNF) unknown. Manual Garmin/Wahoo upload action needed. If completed (RE ~600-800), ACWR would spike to 3.0+ — delay W19/W20 runs until it drops below 1.3.
- **Easy-run HR breach streak: 9 consecutive** (Jul 24 avg HR 182, most recent; all ≥161 avg vs ≤155 ceiling). No foot pain reported. Enforce ≤155 strictly on today's long run — it's the first 10 km since PF injury.
- **4-week adherence ~23%** (5 sessions logged out of ~22 planned, Jul 4 – Aug 1). Critical run sessions to hold from here: Wed Aug 5 (5×800m), Sat Aug 8 (11 km), Wed Aug 12 (4×1km), Sat Aug 15 (12 km), Wed Aug 19 (6×400m), Sat Aug 22 (5 km TT).
- **Foot: 0/10, resolved.** Daily prehab continues.


---

## Cycle auto — 2026-08-02

- **Sync at:** 2026-08-02T00:12:44Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 36 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 39 — 2026-08-02 (W19 closes at zero · W20 transition risk · 28d Hollywoodbets)

- **Plan gate:** Current. W19 (27 Jul–2 Aug) ends today; W20 (3–9 Aug) starts tomorrow. Plan `updated: 2026-07-23`. No staleness triggers fired.
- **W19 CONFIRMED ZERO.** Aug 1 long run (planned: 10 km, first post-PF, non-negotiable) did not appear in Strava sync at 2026-08-02T00:12:44Z (36 activities unchanged). W19 ends 0/6 active sessions — the worst week of the entire block and the second consecutive zero-activity stretch.
- **⚠ W20 transition risk.** 5×800m intervals (Wed Aug 5) arrive in 3 days with ACWR=0.00 and zero W19 run volume. **Mon Aug 3 easy 6 km (HR ≤155) is the critical first step** — do not skip it and do not let the HR creep above 155. The long run on Sat Aug 8 (11 km) must be the anchor recovery for the ACWR to climb toward 0.8 before Wed 12 Aug intervals.
- **Hollywoodbets 10K: 28 days.** 4-week adherence ~36% (8/22 sessions). Sub-60 requires a clean W20–W22 — every interval session and long run from here is non-negotiable.
- **Amashova: 14 days post-race, zero Strava upload.** Upload ASAP — if completed (RE ~600-800), it would retroactively change the chronic load picture and may justify W19's reduced output.
- **Foot: 0/10.** No change. Prehab continues.


---

## Cycle auto — 2026-08-03

- **Sync at:** 2026-08-03T00:18:43Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 36 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-08-04

- **Sync at:** 2026-08-04T00:16:26Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 35 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 40 — 2026-08-04 (W20 Mon also missed · 5×800m tomorrow · 26d Hollywoodbets)

- **Plan gate:** Current. W20 (3–9 Aug) covers today; plan `updated: 2026-07-23`. Hollywoodbets is 26 days out — not yet in the 7-day taper-needed window. No staleness triggers.
- **ACWR 0.00** — second consecutive week of flat-zero acute load. Chronic 28d avg = 187 RE/wk. This is not an injury spike; it is a detraining trough heading into the block's most critical quality weeks.
- **W20 Mon Aug 3 (easy 6 km) not on Strava** — first session of W20 missed, continuing the 11-day no-run streak (last run Jul 24, avg HR 182). Strava activity count dropped 36→35 vs yesterday (one activity deleted or privacy-changed; not a new run).
- **🚨 Wed Aug 5 = 5×800m @ 5:30/km — one day away.** This is the first and most important sub-60 quality session. Entering it with ACWR=0.00 and 11 days since last run. Warm up thoroughly (15 min easy); scale to 3×800m if legs feel flat rather than skipping it entirely.
- **Hollywoodbets 10K: 26 days.** Remaining non-negotiable sessions: Wed Aug 5 (5×800m), Sat Aug 8 (11 km), Wed Aug 12 (4×1km), Sat Aug 15 (12 km), Wed Aug 19 (6×400m), Sat Aug 22 (5 km TT). Missing even one more interval session puts sub-60 in serious jeopardy.
- **Amashova: 16 days post-race, still no Strava upload.** Upload from Garmin app ASAP.
- **Foot: 0/10.** No change. Prehab continues.


---

## Cycle auto — 2026-08-05

- **Sync at:** 2026-08-05T00:18:42Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 35 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-08-06

- **Sync at:** 2026-08-06T00:20:14Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 36 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 41 — 2026-08-06 (W20 D4 · 5×800m confirmed not executed · 24d Hollywoodbets)

- **W20 Wed Aug 5 key session substituted:** Plan = 5×800m @ 5:30/km (first critical sub-60 session). Actual = 5.09 km run / 32:01 / avg HR 172 / RE 135. Neither intervals (HR should reach 185+) nor easy (ceiling ≤155). 10th consecutive easy-run HR breach.
- **ACWR 0.61** (acute 7d RE=135, chronic 28d avg=221/wk). Still below the 0.8 safe-band floor — undertraining entering the final 24-day build. Not an injury spike; a detraining risk.
- **Run vol 23.4 km / 28d** (target 30 km). Fastest pace 6:05/km (Jul 24) vs sub-60 target 5:59/km. No interval sessions completed in the block.
- **Hollywoodbets 10K: 24 days.** Remaining non-negotiables: Sat Aug 8 (11 km long run), Wed Aug 12 (4×1km @ 5:55/km), Sat Aug 15 (12 km), Wed Aug 19 (6×400m), Sat Aug 22 (5 km TT). Sub-60 attempt is seriously at risk — at minimum Wed Aug 12 intervals must land. Foot: 0/10, resolved. Plan current.


---

## Cycle auto — 2026-08-07

- **Sync at:** 2026-08-07T00:22:36Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 37 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-08-08

- **Sync at:** 2026-08-08T00:20:24Z
- **Data source:** cached (Strava unreachable)
- **Activity baseline:** 2 activities in last 7 days, 37 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 42 — 2026-08-08 (plan revision · Amashova closed · W20 actuals · sub-60 critical)

- **Plan revision (trigger e):** Amashova "pending" note last updated Jul 23 — now 20 days post-race, definitively unresolved. Checklist note closed: "no Strava upload after 20 days — DNF or never uploaded." W20 Wed Aug 5 interval substitution logged in plan table. Plan `updated: 2026-08-08`.
- **Sync WARN:** Strava API returned HTTP 403 today (00:20 UTC). Dashboard rebuilt from cached Aug 7 data (37 activities). Amber stale banner showing.
- **ACWR 0.78** — recovering from 0.00 trough (Aug 4). Just below safe-band floor. Acute 7d RE = 180 (Aug 5 run + Aug 6 weights). Chronic 28d avg ≈ 232/wk (Jul 16–17 runs still in window). Not an injury spike — detraining concern with Hollywoodbets 22 days out.
- **Sub-60 alarm:** No interval sessions executed in Phase 5. 5×800m (Aug 5) substituted with moderate 5 km run. Wed Aug 12 (4×1km @ 5:55/km) is now the must-not-miss session. Today's long run (11 km, last 3 km @ 6:15/km) is also critical — W20 anchor session.
- **Foot: 0/10, resolved.** No new entries. Daily prehab continues.
- **Note:** Obsidian local mirror of the plan needs manual sync (cloud session cannot reach it).


---

## Cycle auto — 2026-08-09

- **Sync at:** 2026-08-09T00:15:41Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 39 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 43 — 2026-08-09 (manual · ACWR 1.84 spike · W20 complete · sub-60 critical path)

- **⚠️ ACWR 1.84 — above the 1.5 injury-risk spike threshold.** Acute 7d RE = 692 (Aug 5 run 135 + Aug 6 weights 45 + Aug 7 run 209 + Aug 8 MTB 303); chronic 28d avg = 375 RE/wk. Spike driven by Fri + Sat sessions entering the acute window against a zero-week (Jul 26-Aug 1) that suppressed the chronic base. Foot is 0/10 (resolved) so structural overload risk is lower than the number suggests, but caution warranted. If running today (Sun easy 5 km): keep HR ≤155 and cap at 5 km.
- **W20 sub-60 key sessions both missed as designed:** Wed Aug 5 = 5×800m → substitute 5.09 km run at HR 172 (11th consecutive easy-run HR breach). Sat Aug 8 = 11 km long run → MTB 27.72 km HR 151 (cross-train; zero run-specific stimulus). Fri Aug 7 run (7.01 km / HR 178 / 6:20/km) was constructive but 3 km longer than the 4 km tempo plan. Thu Aug 6 weights ✓.
- **Wed Aug 12 (4×1km @ 5:55–6:05/km) is now make-or-break for sub-60.** Phase 5 has zero interval sessions completed. W21 is the last full race-pace week before the sharpening phase. If this session is substituted again, sub-60 on Aug 30 becomes very unlikely.
- **Hollywoodbets 10K: 21 days.** Foot: 0/10. Plan: current (updated 2026-08-09). Obsidian mirror needs manual sync.


---

## Cycle auto — 2026-08-10

- **Sync at:** 2026-08-10T00:22:37Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 39 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-08-11

- **Sync at:** 2026-08-11T00:20:31Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 39 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-08-12

- **Sync at:** 2026-08-12T00:19:50Z
- **Data source:** Strava API
- **Activity baseline:** 5 activities in last 7 days, 40 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 44 — 2026-08-12 (W21 D3 · ACWR still elevated · make-or-break interval day)

- **Plan gate:** Current. W21 (10–16 Aug) covers today; plan updated 2026-08-09; Hollywoodbets race week (W23) written; no staleness triggers.
- **ACWR 1.66 — still above 1.5 injury-risk threshold**, declining from the 1.84 spike (Cycle 43, Aug 9). Acute 7d RE = 572 (Aug 6 weights 45 + Aug 7 run 209 + Aug 8 MTB 303 + Aug 11 weights 15); chronic 28d avg = 345 RE/wk. Not a new spike — same elevated load from last week rolling forward. Foot is 0/10 (resolved), so structural overload risk is lower than the number implies, but prehab stays non-negotiable.
- **W21 so far:** Mon 10 Aug easy run — NO upload ❌. Tue 11 Aug weights — 1:10:56 ✓.
- **🚨 TODAY (Wed 12 Aug) = 4×1km @ 5:55–6:05/km — make-or-break race-pace session.** Called out in Cycles 41, 42, 43 as the must-not-miss W21 key session. Phase 5 has ZERO interval sessions completed. Given elevated ACWR (1.66), execute with a proper 15-min warm-up and scale to 3×1km if legs feel dead — but do not skip entirely.
- **Hollywoodbets 10K: 18 days.** Run vol 4wk ≈ 30 km (adequate baseline but no speed work done). Sub-60 still viable if intervals land this week and next (Aug 12, Aug 19), then 5 km TT Aug 22.
- **Foot: 0/10, effectively resolved.** No change since Cycle 21 (Jun 29). Daily prehab continues.


---

## Cycle auto — 2026-08-13

- **Sync at:** 2026-08-13T00:18:42Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 40 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 45 — 2026-08-13 (W21 D4 · 4×1km CONFIRMED MISSED · ACWR 1.78 · 17d to Hollywoodbets)

- **Plan gate:** Current. W21 (10–16 Aug) covers today; plan updated 2026-08-09; no revision needed.
- **🚨 4×1km interval session (Wed 12 Aug) CONFIRMED MISSED.** No Strava upload for Aug 12 after fresh sync (40 activities unchanged). Second consecutive W20–W21 key sub-60 session not executed (W20: 5×800m substituted with easy run; W21: 4×1km skipped entirely). Phase 5 has zero interval sessions on record with 17 days to Hollywoodbets.
- **ACWR 1.78 — above 1.5 injury-risk threshold.** Mathematically up from yesterday's 1.66 as Jul 16 run (RE 193) rolled out of 28d chronic window, lowering chronic avg from 345→297 while acute also fell (572→527). Not a new loading spike — same elevated plateau decaying. Foot 0/10; prehab continues.
- **W21 actuals (through Thu 13):** Mon easy run — ❌ not uploaded · Tue weights 1:10:56 ✓ · Wed 4×1km — ❌ MISSED · Thu weights — pending today.
- **Sub-60 critical path (17d out):** Remaining quality sessions: Fri 14 tempo 5km @ 6:00/km, Sat 15 long run 12km (last 4km @ 6:00/km), Wed 19 6×400m sharpening, Sat 22 5km TT. Run vol 4wk ≈ 17 km vs 30 km target; no interval sessions completed. Sub-60 is still structurally possible if all four remaining sessions land, but no further skips can occur.


---

## Cycle auto — 2026-08-14

- **Sync at:** 2026-08-14T00:45:13Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 41 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 46 — 2026-08-14 (W21 D5 · ACWR 1.89 up · Fri tempo critical · 16d to Hollywoodbets)

- **Thu 13 Aug weights 1:00:11 ✓** (was "pending" in Cycle 45). W21 actuals: Mon easy run ❌ not uploaded · Tue weights ✓ · Wed 4×1km ❌ MISSED · Thu weights ✓.
- **ACWR 1.89 — up from yesterday's 1.78**, highest since the Aug 8 spike. Chronic base decaying (Jul 17–25 block rolling out of 28d window) while acute stays elevated from Fri Aug 7 run (RE 209) + Aug 8 MTB (RE 303). No new hard session drove this — it's pure arithmetic. Foot remains 0/10; prehab continues as insurance.
- **🚨 TODAY (Fri 14 Aug) = Tempo 5 km @ 6:00/km.** Given ACWR 1.89, a warm-up is non-negotiable (10 min easy + strides). Treat this as the de-facto interval substitute: hit 5:55–6:05/km for 5 km. HR will likely reach 178–185 — acceptable for a tempo session.
- **Sub-60 critical path (16d out):** Remaining quality sessions — TODAY tempo, Sat 15 long run 12 km (last 4 @ 6:00/km), Wed 19 sharpening 6×400m, Sat 22 5 km TT. Zero interval sessions completed in Phase 5. Run vol 4wk = 23.3 km (vs ~30 km target). No further skips can occur.


---

## Cycle auto — 2026-08-15

- **Sync at:** 2026-08-15T00:17:09Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 42 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 47 — 2026-08-15 (W21 D6 · ACWR spike resolved · Fri tempo confirmed · 15d Hollywoodbets)

- **ACWR 0.77 — spike resolved.** Dropped from 1.89 (Cycle 46, injury-risk zone) to 0.77 as Aug 7 run (RE 209) + Aug 8 MTB (RE 303) rolled out of the 7-day acute window. Now just below the safe-band floor (0.8) — not an injury risk, a stimulus shortfall. Chronic 28d avg = 303.5 RE/wk; acute = 233.
- **Fri 14 Aug tempo confirmed (fresh sync):** 5.25 km / 33:30 / avg HR 177 / **6:22/km** — plan was 5 km @ 6:00/km. Ran longer but 22s/km slower than target. HR 177 is on-target for a tempo (threshold prescribed). First confirmed run-pace data point: 6:22 vs 5:59 race target = **23s/km gap** with 15 days left.
- **W21 actuals (Mon–Fri):** Mon easy run ❌ not uploaded · Tue weights 1:10:56 ✓ · Wed 4×1km ❌ MISSED (ZERO intervals in Phase 5 now confirmed) · Thu weights 1:00:11 ✓ · Fri tempo ⚠️ (done but 22s/km slow). 4-week adherence ~46% (11/24 sessions). Run vol 4wk = 22.4 km.
- **TODAY (Sat 15 Aug) = 12 km long run, last 4 km @ 6:00/km.** Critical W21 anchor — the only remaining session this week that builds sub-60 race specificity. Not yet on Strava.
- **Sub-60 critical path (15d out):** Remaining sessions — TODAY 12 km long run · Wed 19 Aug 6×400m sharpening (only remaining interval session) · Sat 22 Aug 5 km TT · Race Sun 30 Aug. Phase 5 has zero interval sessions completed; pace data from Fri shows a 23s/km gap. Sub-60 requires a perfect execution of remaining sessions.
- **Foot: 0/10, resolved.** Plan current (no staleness triggers). Obsidian mirror needs manual sync.


---

## Cycle auto — 2026-08-16

- **Sync at:** 2026-08-16T00:15:00Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 43 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 48 — 2026-08-16 (W21 final · ACWR 1.25 · 3rd Saturday run→MTB · 14d to Hollywoodbets)

- **Plan gate:** W21 actuals annotated (trigger e — week ended with no actuals in plan). Updated `plans/training-plan.md` `updated: 2026-08-16`. No weekly structure changes — W22/W23 already written.
- **ACWR 1.25 — back in safe zone.** Down from 1.89 (Cycle 46) as Aug 7 run (RE 209) + Aug 8 MTB (RE 303) aged out of acute window. Acute 7d = 447 RE (Aug 11 weights 15 + Aug 13 weights 64 + Aug 14 run 154 + Aug 15 MTB 214). Chronic 28d avg = 357. No injury-risk alert.
- **Sat 15 Aug confirmed: MTB 24.11 km / 1:46:29 / avg HR 144** — third consecutive Saturday planned long run substituted with MTB. Pattern: W20 Sat 8 Aug, W21 Sat 15 Aug both swapped. No run longer than 5.25 km completed in Phase 5. Run vol 4wk = 22.4 km.
- **W21 complete: Tue weights ✓ · Thu weights ✓ · Fri run 5.25 km @ 6:22/km ✓ (moderate) · Sat MTB 24.11 km ⚠️ (sub). Mon/Wed (easy run, 4×1km) — not uploaded/missed.** Estimated adherence ~4/7.
- **Sub-60 critical path (14d):** Hollywoodbets Aug 30. Two sessions remain — **Wed 19 Aug 6×400m @ 5:30–5:45/km (last interval chance)** + **Sat 22 Aug 5 km TT @ 6:00/km**. Phase 5 has zero interval sessions completed. Pace gap: 23s/km (6:22 vs 5:59 target). Sub-60 is still structurally possible but requires both remaining sessions to land clean.
- **Foot: 0/10, resolved.** Prehab continues.


---

## Cycle auto — 2026-08-17

- **Sync at:** 2026-08-17T00:24:06Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 43 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-08-18

- **Sync at:** 2026-08-18T00:15:16Z
- **Data source:** Strava API
- **Activity baseline:** 5 activities in last 7 days, 43 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 49 — 2026-08-18 (W22 D2 · ACWR 1.56 spike · Mon HR breach · 12d to Hollywoodbets)

- **ACWR 1.56 — spiked above injury-risk threshold (>1.5).** Up from 1.25 in Cycle 48. Driven by Mon Aug 17 run (RE ~184) entering the acute 7d window. Chronic 28d avg ~357 RE/wk. With PF history, this warrants caution — Tue weights and Fri strides must stay easy; Wed 19 intervals are unavoidable but must start with full warm-up.
- **Mon 17 Aug: Run 7.01 km / 43:16 / avg HR 171** — plan was "Easy run 5km HR≤155." Two violations: distance +40% over plan, HR 16 bpm above ceiling. 12th+ consecutive easy-run HR breach in Phase 5. Pattern unchanged since Phase 5 start.
- **Sub-60 critical path (12d out):** Tomorrow (Wed 19 Aug) is **the last interval session before the race — 6×400m @ 5:30–5:45/km.** Phase 5 has zero interval sessions completed. If skipped or substituted, no further interval opportunity exists before Hollywoodbets Aug 30. Sat 22 Aug 5 km TT @ 6:00/km is the final readiness gauge.
- **4-week adherence: 13/20 = 65%.** Run vol 4wk = 29.4 km (plan target ~30 km — just reaching it). No long run >7 km completed in Phase 5.
- **Foot: 0/10, resolved.** But ACWR 1.56 with PF history requires heightened monitoring — any morning heel pain >0 should pause intervals.


---

## Cycle auto — 2026-08-19

- **Sync at:** 2026-08-19T00:16:44Z
- **Data source:** Strava API
- **Activity baseline:** 5 activities in last 7 days, 43 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-08-20

- **Sync at:** 2026-08-20T00:11:44Z
- **Data source:** Strava API
- **Activity baseline:** 6 activities in last 7 days, 43 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 50 — 2026-08-20 (W22 D4 · ACWR 1.80 highest in Phase 5 · last interval missed · 10d to Hollywoodbets)

- **ACWR 1.80 — new Phase-5 high, deep injury-risk zone (>1.5).** Up from 1.56 in Cycle 49 as Tue Aug 18 weights (RE 60) + Wed Aug 19 run (RE ~174) both entered the acute 7d window. Chronic 28d avg ~437 RE/wk. With PF history, this is a real injury risk — today (Thu) weights must stay light and the remaining sessions (Fri strides, Sat TT) must not be extended.
- **Wed 19 Aug "last interval" session substituted (again): 5.22 km run / 33:01 / avg HR 173** — plan was 6×400m @ 5:30–5:45/km. Zero interval sessions completed across all of Phase 5 (W18–W22). Sub-60 without any lactate-tolerance work is structurally at risk.
- **HR breach pattern continues:** All 3 easy runs in the last 7 days breached HR 160 ceiling (Mon 171, Wed 173, Fri 14 Aug 177). 14th+ consecutive breach. Risk: PF re-flare during taper window.
- **Sub-60 critical path (10d):** One meaningful session remains — **Sat 22 Aug 5 km TT @ 6:00/km** (genuine race-pace effort). If executed, it both gauges readiness and provides the only race-pace stimulus before Aug 30. Must be run properly (not swapped for MTB).
- **4-week adherence: 70% (14/20 key sessions).** Run vol 4wk = 34.6 km (approaching the 30 km target — positive). 
- **Foot: 0/10, resolved.** High ACWR with PF history = monitor daily; any morning heel pain >0 should pause Sat TT and race-week strides.
- **Action needed (Obsidian mirror):** This journal entry and the auto-cycle entries since 2026-08-17 need a manual sync to the local Obsidian vault — cannot push from this session.


---

## Cycle auto — 2026-08-21

- **Sync at:** 2026-08-21T00:16:28Z
- **Data source:** Strava API
- **Activity baseline:** 6 activities in last 7 days, 44 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 51 — 2026-08-21 (W22 D5 · plan revised · Thu weights confirmed · ACWR 1.61 · 8d to Hollywoodbets)

- **Plan revised (trigger e — W22 mid-week actuals):** W22 actual block added to `plans/training-plan.md` (updated: 2026-08-21). Annotates Mon HR breach, Wed interval substitution, ACWR 1.80. Plan-history entry appended.
- **Thu 20 Aug confirmed (fresh sync, 44 activities):** Weights session ✓ (0.0 km / avg HR 129). Plan said "weights light" — executed.
- **ACWR ~1.61** (computed from fresh data). Above 1.5 injury-risk threshold. Taper now begins: W23 plan is very light (easy jog, strides, rest, shakeout). ACWR should decline through race week.
- **Critical path (8d):** Sat 22 Aug 5 km TT @ 6:00/km is the ONLY remaining quality session. Sub-60 feasibility hangs on this single data point — zero interval sessions completed in Phase 5. Foot 0/10; prehab continues.
- **Note:** Obsidian mirror needs manual sync (plan update + this entry not reachable from cloud session).


---

## Cycle auto — 2026-08-22

- **Sync at:** 2026-08-22T00:11:28Z
- **Data source:** Strava API
- **Activity baseline:** 6 activities in last 7 days, 45 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 52 — 2026-08-22 (W22 D6 · ACWR 1.72 ↑ · 8d to Hollywoodbets · TT day)

- **ACWR rose to 1.72** (vs 1.61 yesterday) — Fri 21 Aug run (5:49/km / HR 164 / 5 km) added real load when plan called for easy 4 km + light strides. With taper nominally starting, this is the wrong direction entering race week.
- **Fri actuals breach confirmed:** pace 5:49/km (race-equivalent effort), HR 164 — 15th+ consecutive easy-run HR breach in Phase 5. Pattern is structural: Theo runs by feel/pace at ~6:10/km which puts HR in the 160-175 range regardless of intent.
- **Today (Sat 22 Aug) — 5 km TT @ 6:00/km is the last quality session before Hollywoodbets (8 days).** Not yet uploaded. Result will define sub-60 readiness; if >6:20/km or HR crashes, expect 61–62 min race.
- **Foot 0/10.** High ACWR near PF history — morning heel sensation monitoring critical through race week.


---

## Cycle auto — 2026-08-23

- **Sync at:** 2026-08-23T00:11:07Z
- **Data source:** Strava API
- **Activity baseline:** 5 activities in last 7 days, 45 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 53 — 2026-08-23 (W22 closes · Sat TT not on Strava · race week starts tomorrow · 7d to Hollywoodbets)

- **⚠ Sat 22 Aug 5 km TT NOT on Strava** after fresh morning sync (2026-08-23T00:11:07Z, 45 activities unchanged). The last pre-race quality session — the only one left after ZERO intervals in Phase 5 — is unconfirmed. Either not completed, Garmin not synced, or rest was taken. If completed: upload from Garmin app ASAP. If not done: sub-60 attempt is going in blind on pace tolerance.
- **ACWR:** Run-only 1.99 (very high; acute 17.2 km vs chronic 8.6 km/wk — chronic depressed by MTB-heavy weeks). RE-based ACWR 1.27 (within safe band 0.8–1.3, includes weights). Taper starts NOW; no meaningful load this week.
- **Race week (W23, starts Mon 24 Aug):** Mon easy 4 km HR ≤155 · Tue very light weights · Wed 3 km + 4×100m strides · Thu rest + race pack at Kingsmead · Fri 2 km shakeout · Sat rest · Sun race. **Priority: rest, carb-up, sleep.**
- **Sub-60 readiness:** Zero interval sessions in Phase 5; no long run >5.25 km; consistent easy-run HR breaches (avg 164–177 on what should be ≤155 runs). Best pace evidence 5:49/km (Fri 21 Aug). The 5:59/km race target requires sustaining that effort for 60 min. Possible but will hurt from km 7.
- **Foot: 0/10.** ACWR elevated near PF history — enforce easy pace all week, morning heel check daily.
- **Plan revised:** W22 actual block updated (Fri 21 confirmed, Sat 22 TT status unknown). Plan `updated: 2026-08-23`.


---

## Cycle auto — 2026-08-24

- **Sync at:** 2026-08-24T00:16:16Z
- **Data source:** Strava API
- **Activity baseline:** 5 activities in last 7 days, 44 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 54 — 2026-08-24 (Race Week Day 1 · Sat TT confirmed not done · 6d to Hollywoodbets)

- **⚠ Sat 22 Aug TT definitively NOT on Strava** — Aug 24 fresh sync (44 activities, most recent Aug 21). TT was not completed. Sub-60 attempt goes in without a single race-pace session in Phase 5 and zero intervals.
- **ACWR:** Run-only 1.99 (acute 17.2 km / chronic 8.6 km — chronic depressed by MTB-heavy weeks). All-sport RE-based 1.20 (within safe 0.8–1.3 band). Taper now in effect — no meaningful load this week.
- **W22 final adherence:** ~3/6 sessions met the plan intent (Tue weights, Thu weights, Fri strides). Mon HR breach, Wed interval substituted, Sat TT missed. 4-week run volume 34.6 km (>30 km target met).
- **Race week W23 is locked in:** Mon easy 4 km · Tue light weights · Wed 3 km + strides · Thu rest + race pack collection · Fri 2 km shakeout · Sat rest · Sun race. Priority: legs fresh, carb-up, sleep. Prehab daily.
- **Foot: 0/10.** Elevated ACWR near PF history — enforce easy pace all this week, morning heel check each day.
- **Plan updated (2026-08-24):** Sat TT confirmed missed; check-in target marked ⚠️. Plan-history entry appended.
- **Note:** Obsidian local mirror needs manual sync (cloud session cannot reach it).


---

## Cycle auto — 2026-08-25

- **Sync at:** 2026-08-25T00:19:01Z
- **Data source:** cached (Strava unreachable)
- **Activity baseline:** 4 activities in last 7 days, 44 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 55 — 2026-08-25 (Race Week Day 2 · ACWR back to optimal · 5d to Hollywoodbets)

- **ACWR 0.97 (all-sport, duration-based)** — taper is working. Down from 1.20 (Aug 24 all-sport) and 1.99 (Aug 23 run-only). Now firmly in the optimal 0.8–1.3 band. Risk window passed.
- **No new activity since Aug 21** — Mon Aug 24 easy 4 km not yet uploaded (either not done or Garmin not synced; data cached, Strava unreachable in this session).
- **4-week adherence: 13 sessions / ~28 planned (~46%)** — reflecting the MTB-substitution and missed interval weeks. Fitness is there from the volume; speed-specific work was not done.
- **5 days to Hollywoodbets 10K.** Sub-60 attempt goes in with fresh legs (ACWR optimal), zero injury (foot 0/10), but zero interval or TT evidence from Phase 5. Best pace evidence: 5:49/km (Aug 21 strides run, 5 km). Pacing strategy: strict km 1 @ ≥6:10, HR ≤189 through km 7, then push.
- **Data:** Strava sync cached — today's dashboard reflects Aug 24 sync data.
- **Note:** Obsidian local mirror needs manual sync.


---

## Cycle auto — 2026-08-26

- **Sync at:** 2026-08-26T00:18:47Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 43 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-08-27

- **Sync at:** 2026-08-27T00:16:01Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 42 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 56 — 2026-08-27 (Race Eve -3 · Wed strides unconfirmed · 3d to Hollywoodbets)

- **ACWR 1.01 (run-only)** — optimal zone (0.8–1.3). Taper complete. No injury risk.
- **Wed Aug 26 stride session unconfirmed** — no Strava upload for the planned "3 km + 4×100m strides" session. If not done, the only remaining run before race day is Fri 28 shakeout (2 km + 2×30s). Still manageable.
- **Activity count: 42** (was 43 yesterday) — one Strava activity appears to have been deleted or merged. No impact on training analytics.
- **4-week run volume: 39.6 km (~10 km/wk)** vs. 30 km/wk sub-60 target — below target but legs are fresh and ACWR is in the band. Race execution (km 1 ≥ 6:10, HR ≤189 through km 7) is now the lever.
- **Foot: 0/10.** Race pack collection at Kingsmead today (Thu 27 Aug).
- **Note:** Obsidian local mirror needs manual sync (cloud session cannot reach it).


---

## Cycle auto — 2026-08-28

- **Sync at:** 2026-08-28T00:16:01Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 42 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 57 — 2026-08-28 (Race Week Day 5 · 2d to Hollywoodbets · Final Pre-Race Snapshot)

- **ACWR 0.55 (all-sport, taper-deep)** — below the 0.8 safe-band lower bound but this is race-week taper by design. Acute load minimal (walk + one easy run since Tue); chronic base from the Phase 5 build still there. Legs should be fresh Sunday.
- **Race week compliance (W23):** Mon Aug 24 — easy 4 km NOT UPLOADED (likely skipped or Garmin sync pending). Tue Aug 25 — RAN 5.02 km / HR 164 instead of planned weights-very-light (minor taper protocol breach, not harmful at this volume). Wed Aug 26 — no run uploaded (strides session likely missed; walked Thu Aug 27 instead). Thu Aug 27 — Walk 3.74 km / HR 102 (rest day ✓, race pack collected at Kingsmead). Today Fri Aug 28 — shakeout 2 km + 2 × 30 sec race pace on plan; not yet uploaded.
- **Final race-readiness snapshot:** 4-wk run 39.6 km (target ≥30 km ✓) · zero interval sessions in Phase 5 (zero race-pace evidence) · best recent pace 5:49/km (Aug 21 strides) · foot 0/10 · ACWR taper-low · 42 Strava activities in sync.
- **Sub-60 verdict:** Achievable if km 1 is held ≥6:10 and HR ≤189 through km 7. Without any interval benchmark the risk is going out too fast on adrenaline and blowing up after km 6. Pacing discipline is the make-or-break variable.
- **Tomorrow Sat 29:** Rest, light walk only. Sleep early. Full carb-up tonight (oats/pasta). Gear laid out.
- **Sunday 30 Aug race plan:** 2.5 hr before = full breakfast. Gel 15 min before. Km 1 target 6:10. HR ceiling 189 until km 7. Push km 8–10.
- **Note:** Obsidian local mirror needs manual sync (cloud session cannot reach it).


---

## Cycle auto — 2026-08-29

- **Sync at:** 2026-08-29T00:12:30Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 41 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-08-30

- **Sync at:** 2026-08-30T00:10:10Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 40 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 58 — 2026-08-30 (HOLLYWOODBETS 10K RACE DAY · Season A-goal)

- **🏁 MILESTONE: Hollywoodbets Durban 10K — race day.** Sub-60 attempt. This is the season's A-goal, the culmination of the May–Aug block.
- **Taper confirmed complete:** ACWR deep-taper (~0.3 by RE, last reported 0.55 Cycle 57). Acute 7d RE ≈ 134 (Aug 25 run + Aug 27 walk only). Chronic avg 450 RE/wk. Legs are fresh. No injury risk.
- **Race-week compliance (W23):** Mon Aug 24 — easy 4 km (not uploaded). Tue Aug 25 — RAN 5.02 km / HR 164 instead of weights ⚠️. Wed Aug 26 — strides not uploaded. Thu Aug 27 — Walk ✓ + race pack at Kingsmead. Fri Aug 28 — shakeout likely done, not yet synced. Sat Aug 29 — rest ✓.
- **Foot: 0/10.** Fully resolved entering race day.
- **Phase 5 summary going in:** 4-wk run vol 39.6 km (≥30 km ✓); ZERO interval sessions all of Phase 5; best recent pace 5:49/km (Aug 21 strides); easy-run HR breaches persistent (avg 164–177 vs ≤155 target throughout phase).
- **Sub-60 make-or-break variable:** pacing discipline in km 1 (target ≥6:10) and HR ceiling ≤189 through km 7. Without any interval benchmark, adrenaline-driven blow-up after km 6 is the primary risk.
- **Result pending next Strava sync** — watch tomorrow's build for the outcome.


---

## Cycle auto — 2026-08-31

- **Sync at:** 2026-08-31T00:19:33Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 41 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 59 — 2026-08-31 (POST-RACE · Hollywoodbets result ambiguous · Season complete)

- **🏁 SEASON MILESTONE: May–Aug 2026 block complete.** Hollywoodbets 10K (A-goal) was yesterday.
- **⚠️ CRITICAL: Race result unresolved.** Strava shows ONE Aug 30 activity: "Morning Run" 5.21 km / 30:46 / avg HR 169 / 5:54/km. This is NOT a 10K finish — either (a) pre-race warmup uploaded as a standalone activity, (b) device stopped mid-race, or (c) Garmin activity not yet synced. The 10K race result is not in Strava. Theo needs to check Garmin/Strava and upload the full race activity.
- **Plan revision committed:** W23 Hollywoodbets check-in updated to "result pending". Post-season section added to plan. Hollywoodbets moved from Active to Past in race calendar. plan-history.md entry appended. `updated:` → 2026-08-31.
- **ACWR 0.54 (all-sport)** — taper-deep, below safe-band floor but appropriate immediately post-race. No injury risk.
- **4-week run: 44.8 km / 8 sessions** (≥30 km/wk target was met at 11 km/wk avg). Zero interval sessions completed in Phase 5.
- **Foot: 0/10.** Fully resolved through race week.
- **Next:** Await full Hollywoodbets activity upload for result. No active race on calendar. Begin recovery week; draft new plan when next target identified.
- **Note:** Obsidian local mirror of the plan needs manual sync (cloud session cannot reach it).


---

## Cycle auto — 2026-09-01

- **Sync at:** 2026-09-01T00:18:15Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 40 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-02

- **Sync at:** 2026-09-02T00:13:48Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 39 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 60 — 2026-09-02 (Day 3 post-race · HB result still unresolved)

- **⚠️ Hollywoodbets 10K result STILL unresolved — day 3.** Fresh Strava sync (2026-09-02T00:13:48Z, 39 activities) confirms no 10K race activity in Strava. The Aug 30 "Morning Run" 5.21 km / 5:54/km / HR 169 remains the only Aug 30 upload — not a race finish (too short). Three scenarios: (1) Theo ran the race but Garmin never synced to Strava, (2) Theo DNF'd after ~5 km, (3) Theo ran 5 km instead of racing. **Action required: manually check Garmin Connect for the Aug 30 activity and upload to Strava if it exists.**
- **ACWR 0.31** — post-season floor, well below safe-band (expected). Acute load 19.7 RE/day; chronic 64 RE/day. No injury concern — appropriate recovery phase.
- **4-week adherence: 15/20 sessions (75%).** Season closed on this number.
- **Foot: 0/10.** No flare through race week or after.
- **Post-season status:** No active race on calendar. Zero training logged since Aug 30. Recovery week ongoing. Plan-staleness gate: post-season — no revision triggered.
- **Next:** Resolve race result, then begin off-season. Draft new plan when next target identified.


---

## Cycle auto — 2026-09-03

- **Sync at:** 2026-09-03T00:13:28Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 39 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-04

- **Sync at:** 2026-09-04T00:15:14Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 39 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-05

- **Sync at:** 2026-09-05T00:09:49Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 38 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-06

- **Sync at:** 2026-09-06T00:09:49Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 38 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-07

- **Sync at:** 2026-09-07T00:13:00Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 37 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 61 — 2026-09-07 (Day 8 post-HB · race result still absent · post-season)

- **⚠️ ESCALATED: Hollywoodbets 10K result still unresolved — day 8.** Sep 7 sync (37 activities) confirms no race activity has appeared. The Aug 30 "Morning Run" 5.21 km / 5:54/km / HR 169 remains the only Aug 30 entry. At day 8, auto-sync is unlikely to surface it — **manual Garmin Connect → Strava upload needed.** The result (sub-60 or otherwise) is the single unresolved thread from the entire May–Aug block.
- **ACWR 0.00** — zero training in last 7 days. Full post-season recovery week complete. Appropriate; no injury risk.
- **Post-season status:** No active race on calendar. Plan marked complete (updated: 2026-08-31). Next action: identify next race target and draft new plan.
- **Foot: 0/10.** No change — fully resolved.


---

## Cycle auto — 2026-09-08

- **Sync at:** 2026-09-08T00:13:51Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 36 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-09

- **Sync at:** 2026-09-09T00:11:53Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 36 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-10

- **Sync at:** 2026-09-10T00:12:32Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 35 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-11

- **Sync at:** 2026-09-11T00:13:22Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 36 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 62 — 2026-09-11 (Day 12 post-HB · post-season rest complete · race result still absent)

- **⚠️ Hollywoodbets 10K result unresolved — day 12.** Sep 11 sync (36 activities, +1 vs yesterday) still shows no 10K race upload. Aug 30 entry remains "Morning Run" 5.21 km / 5:55/km / HR 169 — not a race finish. At 12 days post-race, auto-sync is definitively not surfacing it. **Manual Garmin Connect → Strava upload is required to resolve this.** The season A-goal result (sub-60 or otherwise) is the only unresolved thread from the entire May–Aug block.
- **Post-season rest window complete.** The plan specified 1–2 weeks off-structured-training post-Hollywoodbets (Aug 30). We are now 12 days out — at the outer edge of that window. Theo has logged Sep 8 weights (49 min, HR 131) + Sep 10 weights (60 min, HR 125) — consistent with a gentle return to structure. Time to identify the next race target and begin planning.
- **ACWR 0.30** — post-season floor. Acute (7d) 93 RE vs chronic (28d avg/wk) 312 RE. No overtraining risk; appropriate detraining.
- **No active race on calendar.** Race-calendar.md: "No active races. Season complete as of 2026-08-31." Next step: identify target → update race-calendar.md → draft new plan. Obsidian mirror will need manual sync.
- **Foot: 0/10.** No flare through race week or recovery. PF fully resolved; maintain prehab as insurance when training resumes.


---

## Cycle auto — 2026-09-12

- **Sync at:** 2026-09-12T00:09:35Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 35 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-14

- **Sync at:** 2026-09-14T00:10:23Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 33 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-15

- **Sync at:** 2026-09-15T00:13:11Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 33 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 63 — 2026-09-15 (Day 16 post-HB · partial race result resolved · post-season deload)

- **Plan revision:** Hollywoodbets race-day (Aug 30) Strava activity resolved — 5.21 km / 30:46 / avg HR 169 / 5:54/km (Strava ID 19957549369). Watch stopped at ~5.2km (halfway). Full finish time unknown; first-half pace (5:54/km) consistent with sub-60 target (projected ≈ 59:00 if held). Race calendar and plan updated with partial result. Recommend checking Hollywoodbets results portal for official chip time.
- **ACWR:** 0.55 (acute RE 97 vs chronic avg 175/wk) — undertraining zone, appropriate for post-season deload. Not an injury-risk scenario.
- **Post-race activities (Sep):** Sep 8 weights (49:30) · Sep 10 weights (1:00:05) · Sep 14 walk (31:56). No running since Aug 30 (16 days). Foot 0/10.
- **No active race target.** Season complete. Next plan pending new race registration.


---

## Cycle auto — 2026-09-16

- **Sync at:** 2026-09-16T00:10:48Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 33 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-17

- **Sync at:** 2026-09-17T00:10:10Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 33 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-18

- **Sync at:** 2026-09-18T00:12:27Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-19

- **Sync at:** 2026-09-19T00:10:02Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 33 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-20

- **Sync at:** 2026-09-20T00:09:32Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 33 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-21

- **Sync at:** 2026-09-21T00:10:28Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 32 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-22

- **Sync at:** 2026-09-22T00:09:48Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 33 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 64 — 2026-09-22 (first run back · ACWR nudge · post-season)

- **Milestone:** Sep 21 Morning Run 5.01 km / 32:08 / avg HR 163 / 6:24/km — first run since Aug 30 Hollywoodbets race day (22-day run gap). Return-to-running phase begun.
- **HR flag:** Avg HR 163 exceeds easy-run ceiling (≤155). Persistent pattern across the whole season. Non-critical in post-season but important to enforce once next plan begins — PF re-flare risk if easy runs stay above ceiling.
- **ACWR:** ~1.38 (acute 26.9 RE/day vs chronic 19.5 RE/day over 28d). Slight overshoot of 0.8–1.3 safe band driven by the run returning load after a quiet patch. Not a spike risk; no PF concern (foot 0/10).
- **Race calendar:** Empty. No next race identified yet. Season remains closed.


---

## Cycle auto — 2026-09-23

- **Sync at:** 2026-09-23T00:10:33Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 65 — 2026-09-23 (ACWR elevated · weights intensity up)

- **ACWR flag:** RE-based ACWR = 1.85 (above 1.5 spike threshold). Sep 22 Weights (RE 76) entered acute window — highest-RE weights session this recovery phase (vs RE 33–51 in prior weeks). Build dashboard showed ~1.38 yesterday; trending up. PF history means any ACWR >1.5 warrants attention during run ramp-up.
- **Sep 22 Weights intensity:** avg HR 135 / RE 76 — noticeably harder than Sep 8 (HR 131 / RE 51) and Sep 10 (HR 125 / RE 42). Intensity creeping up in weights, which is fine for post-season, but adds to cumulative load.
- **HR ceiling breach:** Sep 21 run avg HR 163 (plan ceiling ≤155). Persistent pattern (15th+ breach across the season). Critical to enforce once next plan written — foot 0/10 now but PF re-flare risk on easy runs above ceiling.
- **Post-season status:** No next race. 34 activities in Strava. Recovery arc healthy. Next action: identify next race target and draft new plan.


---

## Cycle auto — 2026-09-24

- **Sync at:** 2026-09-24T00:09:21Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 35 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-25

- **Sync at:** 2026-09-25T00:11:09Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 36 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-26

- **Sync at:** 2026-09-26T00:11:58Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 35 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 66 — 2026-09-26 (plan revision · ACWR still elevated)

- **Plan revision:** Triggers (d) and (e) fired — no current-week header for Sep 26; post-season section was stale (last updated Sep 15). Updated plan `updated:` to 2026-09-26, captured Sep 14–24 activities, flagged Sep 21 first run back (HR 163 > ≤155 ceiling).
- **ACWR:** ~1.75 (RE-based; ↓ from 1.85 on Sep 23 as Sep 17 weights aging out of window). Still above 1.5 injury-risk threshold. Primary driver: Sep 22 Weights RE 76. Foot 0/10 — no acute concern, but monitor as run volume builds.
- **Pattern:** 4 sessions/7d. Weights Tue/Thu (consistent), one run Mon, walks mid-week. Healthy recovery cadence.
- **Next:** No active races. Draft new plan once next race target identified. Easy-run HR ceiling (≤155) must be enforced from day 1 of new plan.


---

## Cycle auto — 2026-09-27

- **Sync at:** 2026-09-27T00:09:49Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-09-28

- **Sync at:** 2026-09-28T00:14:10Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 67 — 2026-09-28 (ACWR jump · Aug 30 race aged out of 28d window)

- **ACWR jump:** ~2.29 today (↑ from ~1.75 on Sep 26). Driver: Aug 30 Hollywoodbets race-day run (RE 127) aged out of the 28-day chronic window, collapsing chronic baseline (14.7 RE/day vs 19.25 on Sep 26). Acute load unchanged (Sep 21–27: RE 236). Artifact of the post-season transition — not a real ramp. Foot 0/10, no concern.
- **Post-season status:** No active races, no new target yet. Last 7 days: 1 run (5 km, HR 163) + 2 weights + 1 walk. 4 days quiet (Sep 25–28). Healthy recovery cadence.
- **Persistent flag:** Easy-run HR ceiling breach continues (Sep 21 avg HR 163 vs ≤155 plan ceiling). Must enforce from day 1 of next plan to protect resolving PF.
- **Next action:** Identify next race target; draft new plan.


---

## Cycle auto — 2026-09-29

- **Sync at:** 2026-09-29T00:10:49Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 68 — 2026-09-29 (ACWR normalized · post-season quiet)

- **ACWR:** ~1.23 (↓ from ~2.29 on Sep 28). Sep 21 run (RE 109) aged out of 7d acute window today — ACWR artifact cycle from C67 closed. Back in safe band (0.8–1.3). Chronic base: 10 activities, 412 RE total in 28d (103/wk avg).
- **Last 7 days (Sep 22–28):** 2 weights + 1 walk = RE 127. No cardio run. 5 quiet days (Sep 24 Thu–Sep 28 Mon). Expected post-season recovery pattern.
- **Foot:** 0/10. No flare post Aug 30 race or Sep 21 first-run-back.
- **Status:** 30 days post-season. No active race target. Ready to begin new cycle when next race is identified.


---

## Cycle auto — 2026-09-30

- **Sync at:** 2026-09-30T00:10:21Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-01

- **Sync at:** 2026-10-01T00:12:15Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-02

- **Sync at:** 2026-10-02T00:10:35Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-03

- **Sync at:** 2026-10-03T00:10:53Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 69 — 2026-10-03 (ACWR 0.0 · 9d inactivity streak · detraining onset)

- **ACWR 0.0** — 9 consecutive days with no activity (Sep 24 weights was the last session). Acute 7d = 0 RE; chronic 28d avg = 103 RE/wk. Below the 0.8 safe-band floor — genuine detraining, not a calculation artifact (cf. C67 which was an aging-out spike). Running detraining becomes measurable after ~7–10 days.
- **Post-season day 34.** No active race target. Plan is in post-season holding mode (`updated: 2026-09-26`). No new race entry in race-calendar.md.
- **Foot: 0/10.** PF fully resolved. Sep 21 first-run-back (5 km, HR 163) showed no flare; no running since.
- **Flag:** ACWR = 0.0 for 3rd consecutive day. If no race target is set, a maintenance base block (2–3 runs/week, 1–2 bikes) is advisable to avoid significant aerobic deconditioning. Historic easy-run HR ceiling breach pattern (≤155 target, actual avg 163+) must be addressed from day 1 of next cycle.
- **Next action:** Identify next race target and draft new plan. Or start informal maintenance (2×run, 1×bike, 2×weights/week) until target is set.


---

## Cycle auto — 2026-10-04

- **Sync at:** 2026-10-04T00:10:28Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 35 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 70 — 2026-10-04 (inactivity streak broken · maxHR 198 run · ACWR 0.97)

- **9-day inactivity streak broken.** First activity since Sep 24 weights: Morning Run Oct 3 — 5.01 km / 29:59 / 5:58/km / avg HR 174 / **max HR 198 (= HRmax)**. This was not an easy recovery run — this was a near-maximal effort by pace and HR.
- **ACWR 0.97** — jumped from 0.0 (C69) to 0.97 in a single session. Technically within the safe band (0.8–1.3) only because chronic base has also decayed (chronic 28d avg ≈ 136 RE/wk). One-session spikes like this mask real deconditioning risk when the denominator is eroding.
- **Easy-run HR ceiling breach pattern continues.** Every logged run in the dataset breaches the ≤155 ceiling. Oct 3 pace 5:58/km is close to Hollywoodbets sub-60 race pace — this is a quality session disguised as a recovery run. Foot: 0/10 (no flare reported, but hard efforts on a foot that spent 5+ months recovering from PF warrant monitoring).
- **Post-season day 34. No active race target.** Plan remains in post-season holding mode (updated 2026-09-26). Pattern emerging: unstructured hard efforts without plan structure may build training debt or re-flare foot. Next steps unchanged: identify race target and draft plan, or commit to structured maintenance.


---

## Cycle auto — 2026-10-05

- **Sync at:** 2026-10-05T00:10:31Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-06

- **Sync at:** 2026-10-06T00:11:15Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-07

- **Sync at:** 2026-10-07T00:10:51Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 35 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 71 — 2026-10-07 (ACWR 1.47 · approaching injury threshold · plan revised)

- **ACWR 1.47** — jumped from 0.97 (Cycle 70, Oct 4) to 1.47 in four days. Driven by Oct 3 run (RE 131) + Oct 6 weights (RE 79) in the acute window against a decaying chronic base (28d avg 20.4 RE/day). Approaching the 1.5 injury-risk spike threshold — significant given PF history and deconditioning.
- **New activity: Oct 6 weights (1:00:09, HR 136).** Consistent weights cadence maintained (Tue/Thu pattern). Oct 3 run now captured in plan.
- **Plan revised today (trigger e):** Post-season section updated with Oct 3 run detail (5.01 km / 29:59 / 5:58/km / avg HR 174 / max 198). Continuing pattern of near-race-pace runs at max HR on post-season "easy" days. 16th+ easy-run HR ceiling breach across the season.
- **Run vol 30d: 10.0 km** (two 5 km runs — Sep 21 and Oct 3). No structured base.
- **Flag:** ACWR 1.47 approaching 1.5 threshold with PF history. Next hard run should be easy effort (HR ≤155, not 174). No active race target; plan in holding mode.
- **Obsidian local mirror needs manual sync.**


---

## Cycle auto — 2026-10-08

- **Sync at:** 2026-10-08T00:10:59Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 36 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 72 — 2026-10-08 (ACWR 1.50 — injury-risk threshold crossed · post-season)

- **ACWR 1.50** — crossed the 1.5 injury-risk spike threshold (was 1.47 yesterday). Driven by Oct 3 run (RE 131) + Oct 6 weights (RE 79) + Oct 7 walk (RE 6) in the 7-day acute window against chronic avg of 144/wk. Marginal crossing, but given PF history this warrants care on the next run.
- **Fresh Strava sync: 36 activities. Last-sync: OK (fresh, not cached).**
- **Pattern flag:** Both post-season runs (Sep 21 HR 163, Oct 3 HR 174/max 198 at 5:58/km) are well above the ≤155 easy-run ceiling. Next run should be genuinely easy — HR ≤155, no race-pace effort.
- **No active race target. No plan revision triggered.** Post-season holding mode — weights 2×/week + easy runs as foot and legs allow.
- **Foot: 0/10 (resolved).** Continue prehab as insurance.


---

## Cycle auto — 2026-10-09

- **Sync at:** 2026-10-09T00:10:41Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 37 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-10

- **Sync at:** 2026-10-10T00:10:41Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 37 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 73 — 2026-10-10 (ACWR 1.19 · back in safe band · post-season holding)

- **ACWR 1.19** — back in the safe band (0.8–1.3) after the 1.50 spike flagged in Cycle 72 (Oct 8). Acute load 2.71h vs chronic avg 2.28h/wk. Oct 3 run (RE 131) is still the dominant acute event; no new run this week (Oct 4–10 activities are weights × 2 + walk).
- **4 sessions this week** (Oct 3 run + Oct 6 weights + Oct 7 walk + Oct 8 weights). Zero sessions the prior week (Sep 26–Oct 2). Holding post-season rhythm.
- **Run pattern flag persists:** Both post-season runs remain at HR 163 (Sep 21) and HR 174/max 198 (Oct 3, 5:58/km near race pace). No new run this week. When next run happens, enforce HR ≤155 genuinely easy — not race pace.
- **No active race target. No plan revision.** Foot 0/10. Post-season continues.


---

## Cycle auto — 2026-10-11

- **Sync at:** 2026-10-11T00:09:46Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 37 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 74 — 2026-10-11 (ACWR 0.74 · deload complete · ready to rebuild)

- **ACWR 0.74** — dropped below safe band floor (0.8) as Oct 3 run (RE 131) aged out of the 7-day acute window. Acute RE = 103 (2 weights + 1 walk, Oct 6–8) vs chronic avg 138/wk. No spike risk — this is the natural endpoint of post-season deload.
- **8 days since last run.** Maintenance only since Oct 3 (weights × 2 + walk × 1). Post-season deload phase effectively complete; safe to resume run base now.
- **Next run should be HR ≤155 genuinely easy** — the two prior post-season runs were HR 163 (Sep 21) and HR 174/max 198 (Oct 3, near race-pace). No new race target. Draft next plan when target identified.
- **Foot: 0/10. No active races. Plan: post-season holding.**


---

## Cycle auto — 2026-10-12

- **Sync at:** 2026-10-12T00:10:45Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 37 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-13

- **Sync at:** 2026-10-13T00:13:02Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 36 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-14

- **Sync at:** 2026-10-14T00:11:29Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 36 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-15

- **Sync at:** 2026-10-15T00:10:25Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 35 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-16

- **Sync at:** 2026-10-16T00:11:23Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-17

- **Sync at:** 2026-10-17T00:09:42Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-18

- **Sync at:** 2026-10-18T00:10:12Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 75 — 2026-10-18 (extended deload · 15d no run · ACWR 0.00)

- **ACWR 0.00** — zero activity in last 7 days. Chronic avg still 92 min/wk (Oct 6 weights + Oct 7 walk + Oct 8 weights in the 28-day window).
- **15 days since last run** (Oct 3), **10 days since any activity** (Oct 8 weights). Cycle 74 (Oct 11) flagged deload complete and "ready to rebuild" — the gap has extended a further week since.
- **No red flags physiologically**: foot 0/10, no injury log entries since Jul 6, no active races, no plan phases pending.
- **Action cue**: safe to resume light base (easy run HR ≤155 or easy spin) — the deload is done. The prior two post-season runs were HR 163 and HR 174 (near race-pace); next run should be genuinely easy.
- **Plan status**: post-season holding. No next race identified. Obsidian mirror of plan needs manual sync (updated 2026-10-18 in repo only).


---

## Cycle auto — 2026-10-19

- **Sync at:** 2026-10-19T00:09:52Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-20

- **Sync at:** 2026-10-20T00:11:27Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 33 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-21

- **Sync at:** 2026-10-21T00:10:22Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 33 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-22

- **Sync at:** 2026-10-22T00:10:06Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 32 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-23

- **Sync at:** 2026-10-23T00:10:42Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 31 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 76 — 2026-10-23 (20d no run · deload extending past signal)

- **ACWR 0.00** — 0 sessions in last 7 days. Chronic avg dropping as 28-day window loses earlier Oct sessions.
- **20 days since last run** (Oct 3 near-race-pace 5km, HR 174/max 198). **15 days since any activity** (Oct 8 weights). Cycle 74 flagged "ready to rebuild" 12 days ago; Cycle 75 (Oct 18) said same — no return yet.
- **Flag**: Next resumption run must be genuinely easy (HR ≤155, ~7:00–7:30/km) — the last two post-season runs showed persistent race-pace HR (163, 174) on "easy" days. Pattern requires conscious effort to break on restart.
- **Foot 0/10** — PF log last entry Jul 6; no flare across Hollywoodbets block or post-season. Daily prehab should resume before first run back.
- **No next race target identified** — this is the rate-limiting step for drafting a new plan. Post-season holding.


---

## Cycle auto — 2026-10-24

- **Sync at:** 2026-10-24T00:10:33Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 30 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-25

- **Sync at:** 2026-10-25T00:09:34Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 30 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-26

- **Sync at:** 2026-10-26T00:09:57Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 31 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 77 — 2026-10-26 (post-deload restart confirmed)

- **Post-season restart:** Oct 23 Afternoon Run 4.87 km / 33:11 / avg HR 163 / max HR 186 / 6:49/km — first cardio in 20 days (last run Oct 3). Deload extended beyond Cycle 74/76 signals for 20 days.
- **ACWR 1.38** — slightly above safe band (0.8–1.3). Chronic load very low (daily avg 12.8 RE/day over 28d) so even one moderate run tips acute ratio up. Not a spike risk, but monitor next 7 days.
- **HR pattern:** Easy-run HR ceiling breach continues — HR 163 vs ≤155 target at 6:49/km pace. Consistent with the long-standing Phase 5 pattern. Needs conscious throttle on restart.
- **Foot 0/10** — no PF flare reported across the deload or on the Oct 23 run. Good.
- **No race target identified** — race-calendar.md shows no active races. Season closed Aug 31. New plan depends on race selection.


---

## Cycle auto — 2026-10-27

- **Sync at:** 2026-10-27T00:15:25Z
- **Data source:** cached (Strava unreachable)
- **Activity baseline:** 1 activities in last 7 days, 31 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 78 — 2026-10-27 (ACWR spike: 2.09 post-deload)

- **ACWR 2.09** ⚠️ — injury-risk zone (>1.5). Triggered by two consecutive runs (Oct 23 + Oct 26) on a near-zero chronic base (~17.5 RE/day). Mathematically expected after 20-day deload, but still a genuine load ratio signal — especially given the PF history.
- **Oct 26 run:** Morning Run 5.0 km / 31:31 / avg HR 171 / 6:16/km (RE 131). Pace 6:16/km at HR 171 is tempo-adjacent effort on a day that should have been easy. Two-day back-to-back runs on restart.
- **HR pattern — persistent:** All 3 recent runs breach the ≤155 easy-run ceiling: Oct 3 (HR 174), Oct 23 (HR 163), Oct 26 (HR 171). The restart pattern exactly mirrors Phase 5 — running harder than prescribed regardless of intended effort.
- **Foot 0/10** — no flare reported on either Oct 23 or Oct 26 run. PF remains effectively resolved.
- **Recommendation:** 2–3 day rest before next run; enforce strict HR ≤155 cap; allow ACWR to recover below 1.3 before increasing frequency.
- **Data source:** Fresh Strava sync OK 2026-10-27T00:12:07Z · 32 activities.


---

## Cycle auto — 2026-10-28

- **Sync at:** 2026-10-28T00:10:22Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 33 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-29

- **Sync at:** 2026-10-29T00:11:56Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 33 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-10-30

- **Sync at:** 2026-10-30T00:10:14Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 79 — 2026-10-30 (ACWR recovery 2.09 → 1.39)

- **ACWR 1.39** (Caution zone) — recovered from the 2.09 injury-risk spike on Oct 27. Oct 23 run (RE 124) dropped out of the 7-day acute window; only Oct 26 run + 2 weights sessions remain in the acute window. Trend is positive.
- **Oct 29 weights:** 56:05 / avg HR 118 — solid session, maintains base fitness during run rest days. Two consecutive rest-from-run days (Oct 27, Oct 29) are correct given the ACWR spike.
- **HR pattern persists:** Both recent runs breach the ≤155 easy ceiling — Oct 23 (HR 163, 6:49/km) and Oct 26 (HR 171, 6:16/km). Running at tempo-adjacent effort on "easy" days is the long-standing pattern from Phases 4–5 and now post-season.
- **Foot 0/10** — no flare across post-deload restart. PF effectively resolved.
- **No active race target** — hold until race identified. Next run should be genuine easy (HR ≤155, 7:00+/km, 2-3 day gap from Oct 26).


---

## Cycle auto — 2026-10-31

- **Sync at:** 2026-10-31T00:11:41Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-01

- **Sync at:** 2026-11-01T00:10:28Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 35 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 80 — 2026-11-01 (ACWR re-spike: ~2.2–2.7 post-Oct-31 run)

- **ACWR re-spiked to ~2.2–2.7** ⚠️ — injury-risk zone (>1.5, safe band 0.8–1.3). Cycle 79 (Oct 30) had recovered ACWR to 1.39 via two run-rest days. The Oct 31 run (RE 113) re-entered the 7-day acute window, pushing acute load back up against the still-low chronic base.
- **Oct 31 run:** Morning Run 5.0 km / 29:21 / avg HR 163 / max 180 / **5:50/km** ⚠️ — this is near-race-pace territory (Hollywoodbets target was 5:59/km). Running at 5:50/km on what should be easy post-season rebuilding continues the persistent pattern from all of Phase 5.
- **HR ceiling breach: now 4 consecutive runs above ≤155:** Oct 3 (174), Oct 23 (163), Oct 26 (171), Oct 31 (163). Pace on Oct 31 (5:50/km) is the fastest post-season run — HR not yet matching the pace due to fitness carry-over, but the pace trend is moving in the wrong direction.
- **Data source:** Fresh Strava sync OK 2026-11-01T00:10:28Z · 35 activities.
- **Foot 0/10** — no flare reported.
- **No active race target** — priority is rebuilding on a genuine easy base before any new plan is drafted. Next run should observe strict HR ≤155 / pace ≥7:00/km.


---

## Cycle auto — 2026-11-02

- **Sync at:** 2026-11-02T00:10:56Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 35 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-03

- **Sync at:** 2026-11-03T00:10:31Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 35 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 81 — 2026-11-03 (ACWR recovered to safe band)

- **Run ACWR 1.25** ✅ — back in safe band (0.8–1.3) after the 2.09 spike on Oct 27. Overall ACWR 1.56 (mildly elevated, but driven by weights sessions, not run load — PF risk is run-ACWR).
- **Pattern unchanged:** Oct 31 run 5.0 km / 29:21 / HR 163 / 5:50/km — 4th consecutive post-season run above the ≤155 easy ceiling; pace 5:50/km is near-race-pace. Two run-rest days (Oct 27, Oct 29) were correct.
- **No new race target identified.** Foot 0/10.
- **Plan updated** to Nov 3 with current ACWR and activity summary. Obsidian mirror requires manual sync.


---

## Cycle auto — 2026-11-04

- **Sync at:** 2026-11-04T00:09:52Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 34 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-05

- **Sync at:** 2026-11-05T00:09:40Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 33 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-06

- **Sync at:** 2026-11-06T00:11:13Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 32 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-07

- **Sync at:** 2026-11-07T00:10:00Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 31 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-08

- **Sync at:** 2026-11-08T00:09:38Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 31 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 82 — 2026-11-08 (8-day inactivity / ACWR=0)

- **8-day activity gap confirmed** — last Strava upload Oct 31; nothing uploaded Nov 1–8. Either deliberate rest or Garmin sync gap.
- **Run ACWR 0.00** — acute 7-day window is empty. Chronic run load ~92 RE/wk (last 28d). Re-entry will generate a disproportionate ACWR spike even from a single easy run — extra caution needed.
- **No active race target.** Foot 0/10. All 3 post-season runs (Oct 23, 26, 31) breached HR ≤155 ceiling (avg 163, 171, 163).
- **Plan updated** to Nov 8 status with ACWR=0 warning and restart guidance. Obsidian mirror requires manual sync.


---

## Cycle auto — 2026-11-09

- **Sync at:** 2026-11-09T00:10:10Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 31 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-10

- **Sync at:** 2026-11-10T00:10:47Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 30 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-11

- **Sync at:** 2026-11-11T00:10:03Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 31 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-12

- **Sync at:** 2026-11-12T00:12:17Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 31 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 83 — 2026-11-12 (run restart / HR-ceiling breach / pace drift)

- **Run restarted Nov 11** after 11-day gap: 5.0 km / 29:53 / avg HR 174 / 5:59/km. Pace = Hollywoodbets A-race pace on what should be an easy aerobic return run. 5th consecutive post-season run breaching HR ≤155 ceiling.
- **Run ACWR 1.04** ✅ (safe band 0.8–1.3) — ACWR is balanced by low chronic base, not genuine recovery. Overall ACWR 1.26.
- **Pattern flag:** Every post-season run (Oct 23, 26, 31, Nov 11) has been run at or above tempo effort. Without a race goal, pace is drifting toward Hollywoodbets target. Injury risk (PF return) increases if this continues — HR ≤155 / pace ≥7:00/km is non-negotiable on next run.
- **No active race target.** Foot 0/10. Weights stable (Nov 10, Nov 7).


---

## Cycle auto — 2026-11-13

- **Sync at:** 2026-11-13T00:10:13Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 31 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-14

- **Sync at:** 2026-11-14T00:10:02Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 30 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-15

- **Sync at:** 2026-11-15T00:09:38Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 30 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-16

- **Sync at:** 2026-11-16T00:10:07Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 29 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-17

- **Sync at:** 2026-11-17T00:09:51Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 28 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-18

- **Sync at:** 2026-11-18T00:09:51Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 27 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-19

- **Sync at:** 2026-11-19T00:10:14Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 26 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle 84 — 2026-11-19 (7-day run gap · ACWR acute=0)

- **7-day run gap confirmed:** Last run Nov 11 (5.0 km / 29:53 / HR 174 / 5:59/km). No run since — 8 days.
- **Run ACWR 0.00** ⚠️ — acute window fully empty. Chronic base eroding: 5km/wk avg (w1=0, w2=5, w3=5, w4=9.9 km). First run back will cause a disproportionate ACWR spike (same pattern as Oct 27 spike to 2.09).
- **Adherence: 8/20 (40%)** over 28 days — 4 runs (19.9 km), 3 weights. Post-season maintenance only; no race structure.
- **Foot 0/10, no active race target.** Pattern flag: all 5 post-season runs breached HR ≤155 ceiling (avg HR range 163–174). Next restart must be strict easy effort (HR ≤155 / ≥7:00/km). Plan updated with Nov 19 status.


---

## Cycle auto — 2026-11-20

- **Sync at:** 2026-11-20T00:09:47Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 25 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-21

- **Sync at:** 2026-11-21T00:09:31Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 25 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-22

- **Sync at:** 2026-11-22T00:09:12Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 25 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-23

- **Sync at:** 2026-11-23T00:09:21Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 25 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-24

- **Sync at:** 2026-11-24T00:09:56Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 24 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-25

- **Sync at:** 2026-11-25T00:09:44Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 25 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 85 — 2026-11-25 (14-day run gap · weights consistent)

- **14-day run gap:** Last run Nov 11 (5.03 km / 29:53 / HR 174 / 5:56/km). No run uploaded since — 14 days.
- **Weights continuing:** Nov 10 (50:58 / HR 135) · Nov 12 (53:22 / HR 129) · **Nov 24 (1:01:41 / HR 122)** ✓ — consistent gym rhythm maintained.
- **Run ACWR 0.00** ⚠️ — chronic run base 2.5 km/wk (w1=0, w2=5, w3=0, w4=5 km). First run back will cause disproportionate ACWR spike (zero acute base).
- **28-day adherence: 7/20 (35%)** — 2 runs (10 km) · 5 weights. Post-season maintenance only; no race structure.
- **Foot 0/10, no active race target.** Pattern: all 5 post-season runs breached HR ≤155 ceiling (avg HR 163–174). Restart must be strict easy effort (HR ≤155 / pace ≥7:00/km).


---

## Cycle auto — 2026-11-26

- **Sync at:** 2026-11-26T00:09:17Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 24 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-27

- **Sync at:** 2026-11-27T00:09:21Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 24 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-28

- **Sync at:** 2026-11-28T00:09:50Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 24 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-29

- **Sync at:** 2026-11-29T00:09:42Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 23 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-11-30

- **Sync at:** 2026-11-30T00:09:39Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 23 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-01

- **Sync at:** 2026-12-01T00:09:50Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 23 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

---

## Cycle 86 — 2026-12-01 (20-day run gap · 7-day gym gap · December)

- **Run gap:** 20 days since last run (Nov 11, 5.0 km / HR 174). Extending from the 14-day gap logged in Cycle 85.
- **Gym gap:** 7 days since last weights (Nov 24). First gym gap noted since the post-season weights rhythm established in October.
- **4-week adherence:** 4/20 (20%) — critically low. 1 session in last 7 days, 4 in last 28.
- **ACWR:** 1.26 (safe band ✓) — driven entirely by weights load; run ACWR effectively 0.00.
- **Run volume 28d:** 5.0 km (single Nov 11 run). Chronic base eroding into December.
- **Foot:** 0/10. No injury flare.
- **Race target:** None active. Post-season continues.
- **Flag:** Entering December with no run in 20 days and no race target — if training restart intended, next run should be strict easy effort (HR ≤155 / pace ≥7:00/km). ACWR will spike on near-zero base.


---

## Cycle auto — 2026-12-02

- **Sync at:** 2026-12-02T00:11:05Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 24 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 87 — 2026-12-02 (plan updated · Cycle 86 gym-gap correction)

- **Correction:** Cycle 86 (Dec 1 00:09 UTC) flagged a 7-day gym gap. Fresh Dec 2 sync revealed Dec 1 weights (1:46:14 / HR 118) uploaded after that build ran — gym streak intact. Weights: Nov 10 ✓ · Nov 12 ✓ · Nov 24 ✓ · **Dec 1 ✓**.
- **Run gap:** 21 days (last run Nov 11, 5.03 km / HR 174 / 5:56/km). No runs in last 7 days.
- **Plan update:** `updated:` bumped to 2026-12-02; Dec 2 status note appended to Post-Season section. Obsidian local mirror needs manual sync.
- **ACWR:** Run 0.00 (acute empty); overall safe given weights load.
- **4-week adherence:** 5/20 sessions (1 run + 4 weights). Foot 0/10.
- **Race target:** None active. No plan revision needed beyond status note.

---


---

## Cycle auto — 2026-12-03

- **Sync at:** 2026-12-03T00:10:14Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 25 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 88 — 2026-12-03 (ACWR spike · training resumption)

- **ACWR spike: 1.59** ⚠️ — above the 1.5 injury-risk threshold. Driven by Dec 1 weights (106 min / HR 118) — unusually long session on a low-chronic-load base. Not PF-relevant (no running load), but flag for monitoring. Run-only ACWR = 0.00.
- **Training resumed** after 8-day inactivity gap (noted in Cycle 87): Dec 1 weights (1:46 / HR 118) + Dec 2 walk (5.01 km / HR 79). Positive sign — two consecutive days of activity.
- **Run gap: 22 days** (last run Nov 11, 5.03 km / HR 174). Still no runs — chronic run base near-zero (5 km in last 28 days).
- **4-week adherence: 6/20 (30%)** — improved from 20% (Cycle 86) but remains low.
- **Foot: 0/10.** No flare despite Dec 1 extended weights.
- **Race target:** None active. No plan revision needed.
- **Next step:** First run back should be strict easy effort (HR ≤155 / pace ≥7:00/km) on a rested day. ACWR will spike further on first run from near-zero run base — keep it short (3–4 km max).


---

## Cycle auto — 2026-12-04

- **Sync at:** 2026-12-04T00:09:30Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 25 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-05

- **Sync at:** 2026-12-05T00:09:27Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 27 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 89 — 2026-12-05 (HR ceiling breakthrough · training resumption)

- **Milestone — Dec 4 run: HR 107 / pace 10:47/km** ✅ — **First run in the entire recorded season (Phase 5 + all post-season) to comply with the HR ≤155 / pace ≥7:00/km easy-run protocol.** All 15+ prior runs in this period breached the ceiling (163–174 avg HR). Walk-pace accepted — HR 107 is correct for a restart after 23-day run gap.
- **Run ACWR: 1.99** ⚠️ — mathematically in injury-risk zone (zero acute base), but actual exertion minimal (relative effort 14, HR 107). Keep 2–3 days between runs until ACWR recovers to <1.3.
- **Last 7 days: 4 sessions** (Dec 1 weights 1:59 / Dec 2 walk / Dec 3 weights 1:46 / Dec 4 run) — best weekly adherence in post-season. Gym sessions showing commitment (two ~2hr weights blocks in one week).
- **4-week adherence: 8/20 (40%)** — improved from 20% low; last 7-day momentum positive.
- **Foot: 0/10.** No race target active. Next: second easy run in 2–3 days (HR ≤155), then identify race target to anchor a new plan.



---

## Cycle auto — 2026-12-06

- **Sync at:** 2026-12-06T00:09:17Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 27 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-07

- **Sync at:** 2026-12-07T00:11:20Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 27 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-08

- **Sync at:** 2026-12-08T00:09:33Z
- **Data source:** Strava API
- **Activity baseline:** 5 activities in last 7 days, 27 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-09

- **Sync at:** 2026-12-09T00:09:13Z
- **Data source:** Strava API
- **Activity baseline:** 5 activities in last 7 days, 28 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 90 — 2026-12-09 (walk HR flag · run window overdue)

- **Dec 7 walk flag:** Morning Walk 5.01 km / 40:26 / avg HR 126 / **max HR 168** ⚠️ — unexpectedly high max HR for a walk (avg normal at 126, but 168 spike warrants monitoring; could be HR strap artefact, brief hill effort, or cardiac response — log any recurrence).
- **Dec 8 weights:** Short session (33:27 / HR 131) vs recent 90–120 min blocks — lighter day, appropriate.
- **Run window:** 5 days since Dec 4 HR-compliant run (HR 107 / pace 10:47/km). Recommended gap was 2–3 days — window to next easy run is **overdue today (Dec 9)**. Keep HR ≤155 / pace ≥7:00/km.
- **Run ACWR ~2.0** ⚠️ — mathematically spike but exertion was minimal (relative effort 14). Second easy run will begin normalising the ratio.
- **5 sessions last 7 days** — best weekly rhythm in post-season. Gym consistency strong (2x ~90–120 min weights).
- **No active race target. Foot 0/10.** Consider identifying next race target to anchor a structured plan.


---

## Cycle auto — 2026-12-10

- **Sync at:** 2026-12-10T00:10:03Z
- **Data source:** Strava API
- **Activity baseline:** 4 activities in last 7 days, 27 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-11

- **Sync at:** 2026-12-11T00:10:06Z
- **Data source:** Strava API
- **Activity baseline:** 3 activities in last 7 days, 27 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 91 — 2026-12-11 (Dec 4 run aged out · ACWR back to 0 · run restart overdue)

- **Dec 4 HR-compliant run aged out** — first post-season HR-compliant run (HR 107 / pace 10:47/km) has now been 7 days without follow-up. ACWR dropped from ~2.0 (Dec 9) back to **0.00** (detraining) as the acute window reset. Chronic base 1.25 km/wk and eroding.
- **7-day run gap (Dec 4 → Dec 11)** — the "run overdue" flag raised in Cycle 90 (Dec 9) went unheeded. Pattern persists: single promising run, then extended gap. Next run will spike ACWR disproportionately again from zero acute base.
- **Post-season maintenance only:** Dec 7 walk + Dec 8 weights (short, 33 min) are the only recent sessions. 2 sessions last 7d; 7/20 (35%) 28d adherence.
- **Recommendation:** Restart easy running now — strict HR ≤155 / pace ≥7:00/km. The Dec 4 run proved this is achievable. Allow 2–3 days between runs until ACWR stabilises above 0.5. Set a race target to anchor structure.
- **No race target. Foot 0/10.**


---

## Cycle auto — 2026-12-12

- **Sync at:** 2026-12-12T00:09:13Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 27 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-13

- **Sync at:** 2026-12-13T00:11:16Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 27 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 92 — 2026-12-13 (plan updated · run gap 9d · no race target)

- **Plan revision:** Post-season section updated (updated: → 2026-12-13). Added Dec 8 weights and Dec 13 status note. Cycle 92 appended to plan-history.md.
- **9-day run gap** (last run Dec 4 HR 107 — the first HR-compliant run of post-season). Dec 8 weights 33:27 / HR 131 ✓ is the last activity. 5-day inactivity since then.
- **Run ACWR 0.00** — Dec 4 run now outside 7-day window. Acute window empty. Overall ACWR ~1.04 ✅ (safe band). 7/20 (35%) 28d adherence.
- **Foot 0/10. No active race target.** Run restart recommended (strict HR ≤155). Consider Q1 2027 race to anchor structure.


---

## Cycle auto — 2026-12-14

- **Sync at:** 2026-12-14T00:09:16Z
- **Data source:** Strava API
- **Activity baseline:** 2 activities in last 7 days, 26 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-15

- **Sync at:** 2026-12-15T00:09:02Z
- **Data source:** Strava API
- **Activity baseline:** 1 activities in last 7 days, 25 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 93 — 2026-12-15 (ACWR below safe band · 7d inactivity)

- **7-day inactivity gap** — last activity Dec 8 weights (33:27 / HR 131). No session logged Dec 9–15.
- **Overall ACWR 0.32** ⚠️ — well below safe-band floor (0.8); Dec 7 walk aged out of 7-day acute window. Run ACWR 0.00 (last run Dec 4, 11 days ago).
- **4-week adherence: 7/20 (35%)** — training rhythm has stalled post Dec-8.
- **Foot 0/10. No active race target.** Dec 4 HR 107 run remains the only HR-compliant post-season run. Run restart now genuinely overdue — strict HR ≤155 / pace ≥7:00/km. Setting a Q1 2027 race target recommended to re-anchor structure.


---

## Cycle auto — 2026-12-16

- **Sync at:** 2026-12-16T00:09:23Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 24 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.

## Cycle 94 — 2026-12-16 (plan revised · ACWR 0.00 · 8d inactivity)

- **Plan revised** — Post-season status updated (updated: 2026-12-16). Trigger: Dec 7 walk + Dec 8 weights aged out of 7-day acute window, dropping ACWR from 0.32 (yesterday) to **0.00** ⚠️ — below safe band floor (0.8) with zero acute load.
- **8-day inactivity gap** — last session Dec 8 weights; 12-day run gap (last run Dec 4). Chronic base eroding (7 sessions / 35% adherence / 5 km run vol last 28d).
- **Foot 0/10.** Dec 4 run remains only HR-compliant run (avg HR 107). No new activities in this sync cycle.
- **Q1 2027 race target recommended** to re-anchor structure. Run restart: HR ≤155 / pace ≥7:00/km, 2–3 days between sessions.


---

## Cycle auto — 2026-12-17

- **Sync at:** 2026-12-17T00:09:15Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 23 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-18

- **Sync at:** 2026-12-18T00:08:49Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 23 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-19

- **Sync at:** 2026-12-19T00:08:57Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 23 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-20

- **Sync at:** 2026-12-20T00:10:48Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 23 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-21

- **Sync at:** 2026-12-21T00:08:54Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 22 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-22

- **Sync at:** 2026-12-22T00:09:03Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 21 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-23

- **Sync at:** 2026-12-23T00:08:58Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 20 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-24

- **Sync at:** 2026-12-24T00:09:05Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 19 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-25

- **Sync at:** 2026-12-25T00:09:09Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 19 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-26

- **Sync at:** 2026-12-26T00:08:58Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 19 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-27

- **Sync at:** 2026-12-27T00:11:25Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 19 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-28

- **Sync at:** 2026-12-28T00:11:48Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 19 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-29

- **Sync at:** 2026-12-29T00:09:07Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 19 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-30

- **Sync at:** 2026-12-30T00:08:49Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 19 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2026-12-31

- **Sync at:** 2026-12-31T00:09:58Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 19 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2027-01-01

- **Sync at:** 2027-01-01T00:08:51Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 19 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.


---

## Cycle auto — 2027-01-02

- **Sync at:** 2027-01-02T00:08:47Z
- **Data source:** Strava API
- **Activity baseline:** 0 activities in last 7 days, 18 in 90-day window.
- **Notes:** Auto-cycle (resilient build · on-demand data worker). Manual /my-training review cycles are logged separately.
