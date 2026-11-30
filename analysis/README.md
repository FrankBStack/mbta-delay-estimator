# Capstone analysis

Stop- and route-level comparison of bus lateness and MBTA prediction error across
Boston-area neighborhoods, from the tracker's arrival log.

## Inputs

Exported from the production database (read-only `\copy`), into `data/`:

- `arrivals_window1.csv.gz`: one row per bus arrival, September 28 to October 23, 2026,
  all days (`export_window1.sql` is the query)
- `stops.csv`, `routes.csv`, `shapes_bus.csv`, `trips_bus.csv`: the loaded GTFS tables

Public layers, also in `data/`:

- `tl_2024_25_bg/`: TIGER 2024 block groups for Massachusetts
- `acsdt5y2024-b19013.dat`: ACS 2020–2024 median household income, table-based summary file
- `ej2020/`: MassGIS 2020 Environmental Justice Populations
- `MBTA_Bus_Arrival_Departure_Times_2026.zip`: the MBTA's 2026 bus arrival and departure file as downloaded on
  2026-11-10 (posted 2026-11-05, January to October). The September figures came from the download of
  2026-10-15 (January to September), kept as `MBTA_Bus_Arrival_Departure_Times_2026_through-sep.zip`; the MBTA
  has since reprocessed earlier months, so rerunning September on the new file can give slightly different numbers.
- `tiger_water/`: TIGER 2024 area water for Suffolk, Middlesex, Norfolk, Essex and Plymouth counties, and the
  Census cartographic state boundaries (`cb_2023_us_state_500k.zip`), for the map base layers and locator

## Run

```bash
.venv/bin/python prep_neighborhoods.py      # stops and shapes joined to block groups, race shares, timepoints
.venv/bin/python analyze.py data/arrivals_window1.csv.gz output/window1_v2
.venv/bin/python checks.py data/arrivals_window1.csv.gz output/window1_v2 2026-10-14 2026-10-23
.venv/bin/python checks_timepoint_early.py data/arrivals_window1.csv.gz output/window1_v2
.venv/bin/python checks_route_influence.py data/arrivals_window1.csv.gz
.venv/bin/python checks_after_timepoint.py data/arrivals_window1.csv.gz
.venv/bin/python maps.py output/window1_v2
```

`analyze_v1.py` is the first version, kept for comparison: it adjusted stops by subtracting cell means,
which pulls gaps toward zero, and resampled days only.

`analyze.py` writes the tables (`table_*.csv`), `hotspots.csv` and `results.json`;
`maps.py` draws the maps; `write_results.py` summarizes the tables as `results.md`.

The replication window (October 26 to November 20, less November 11), after November 20:

```bash
ssh opc@<server> 'cd /opt/tracker && docker compose exec -T db psql -q -U tracker -d tracker' \
    < export_window2.sql | gzip > data/visits_window2.csv.gz
.venv/bin/python fetch_gtfs_archive.py 2026-10-26 2026-11-20
.venv/bin/python fill_positions.py data/visits_window2.csv.gz    # positions for trips since dropped from the timetable
gzip -dc data/visits_window2.csv.gz | awk -F, 'NR == 1 || $1 == "arrival"' | gzip > data/arrivals_window2.csv.gz
.venv/bin/python analyze.py data/visits_window2.csv.gz output/window2_main          # arrivals and passes
.venv/bin/python analyze.py data/arrivals_window2.csv.gz output/window2_arrivals   # arrivals only
.venv/bin/python checks.py data/visits_window2.csv.gz output/window2_main           # the eight primary tests, with Holm
.venv/bin/python checks.py data/arrivals_window2.csv.gz output/window2_arrivals
.venv/bin/python november.py data/visits_window2.csv.gz output/window2 2026-10-26 2026-11-20 2026-11-11
```

`analyze.py` is unchanged; the export leaves out November 11, which `analyze.py` would otherwise count as a
weekday. `november.py` runs H4, H5, H4b and H5b, H7 and its secondary versions, the Holm correction across H4,
H5 and H7, and the coverage report.

## Method, in brief

- A late arrival is more than five minutes after the scheduled time; prediction error is the
  absolute error of the MBTA's prediction five minutes before arrival.
- Stops with fewer than 100 weekday arrivals are left out (sensitivity at 50 and 200).
- Within-route comparisons subtract each arrival's route × direction × position-bin mean
  (position = scheduled minutes from the trip origin), so a stop is compared with the same
  route at the same point along it.
- Confidence intervals resample whole service days (stop level) or routes (route level).
- Hot spots: Getis-Ord Gi* with a 500 m binary distance band, FDR-corrected at 0.05.

## Primary comparisons (fixed 2026-10-25)

These were fixed after the main estimates table of `analyze.py` had been seen, but before the timepoint
and sensitivity results were read. They follow the three hypotheses as written in the outline on
2026-10-20, under the two state
Environmental Justice criteria (income, minority), for the two original measures:

- H1: route level, lateness and prediction error (4 estimates)
- H2: lateness, within route and position (2 estimates)
- H3: prediction error, within route and position (2 estimates)

Eight primary estimates in all, reported with bootstrap p-values and a Holm correction across the eight.
Everything else is exploratory: early arrivals, the federal minority rule, the continuous income and race
measures, the unadjusted and route-only columns, the hot spots, and the sensitivity and timepoint checks.

The federal Title VI minority rule (block groups above the service area's 43.8% minority share) is a
secondary test. It leaves 58 unflagged routes against 13 under the state criterion, so it is the
better-powered route test, but it was added after the primary tests were chosen.

## November replication (fixed 2026-10-26, before any November data was read)

Window: weekdays from October 26 to November 20, 2026, excluding November 11. The scripts above are run
unchanged on the second export, and the eight primary tests are reported again. Scoring has recorded
`departed_at` (the last stopped report at each stop), `scheduled_departure`, `pred_300_at` and
`pred_300_seq` since 2026-10-26 03:30 UTC (tracker commit 5b993c4).

- **H4 (primary for November).** Stops in block groups meeting the state Environmental Justice income
  criterion have a higher share of departures more than 60 s before the scheduled departure than other
  stops. Arrival-weighted and unadjusted; 95% intervals resample days and routes. A departure is the last
  stopped report (`departed_at`), which runs a few seconds early for every stop alike.
- **H4a (secondary).** The gap is concentrated on routes 15, 23 and 66: dropping those three routes cuts it
  by more than half.
- **H4b (secondary).** Within route x direction x position cells, the gap is indistinguishable from zero.

Decision rule: H4 is supported if its 95% interval excludes zero in the stated direction.

## Amendment to the November hypotheses (fixed 2026-10-26, before any November data was read)

Two problems found on 2026-10-26 with the MBTA's own September 28-30 timepoint records
(`checks_mbta_september.py`, `checks_schedule_standard.py`):

- Routes 15, 23 and 66, which drove the October early-arrival gap, are on the MBTA's headway standard
  (about 99% of their timepoint records): the agency judges them by gaps between buses, not by the timetable.
  Flagged stops sit on headway-run trips far more often than unflagged stops (income criterion: 39.7% of
  arrivals against 24.8%).
- Buses that pass a stop without stopping are not logged. Unlogged MBTA timepoint departures are more often
  early (11.5% against 7.1%), and more are missed at unflagged stops (29.6% against 16.5%).

H4, H4a and H4b above are replaced by the following. Each trip is judged by its own MBTA standard, taken from
the MBTA's file: `data/trip_standard.csv` maps GTFS trip ids to the standard of their matched September 28-30
timepoint events; trips not in it take their route's majority standard in that file.

A bus's time at a stop is its last stopped report (`departed_at`) or, for a bus that passed without stopping,
the pass time (`stop_pass.passed_at`, interpolated along the route shape between the position reports on
either side of the stop; logged from 2026-10-26, with October 26 rebuilt from retained positions).

- **H4 (amended, primary).** On timetable-run trips (schedule standard), stops in block groups meeting the
  state Environmental Justice income criterion have a higher share of buses leaving more than 60 s before the
  scheduled departure than other stops.
- **H5 (new, primary).** On headway-run trips (headway standard), the same stops have a higher share of long
  gaps: time since the previous bus on the same route and direction at the stop more than 1.5 times the
  scheduled gap to the previous *scheduled* trip, so dropped trips count as long gaps. The 1.5 threshold
  follows the MBTA's earlier Service Delivery Policy (150% of scheduled headway).
- **H4b, H5b (secondary).** The same comparisons within route x direction x position cells.

Both primaries are arrival-weighted and unadjusted, with 95% intervals that resample days and routes, and are
supported if the interval excludes zero in the stated direction. H4a is dropped: its routes are headway-run
and fall under H5.

## Second amendment (fixed 2026-10-26, before any November data was read)

`checks_coverage_bias.py` compared September 28-30 gaps on the MBTA's complete timepoint record with the same
gaps on the events our log has. Our arrival log misses more events at unflagged stops (29.6% against 16.5%
for the income criterion), and the missed events skew early. On the same events, our log shows an income
early-arrival gap of +2.7 points against +0.6 in the MBTA's record, and unadjusted lateness gaps 3-4 points
more favorable to flagged stops than the record shows. Within-route gaps moved by under about 1 point.
Prediction error cannot be checked this way (the MBTA's file has no predictions), so its October results
carry the same unmeasured risk.

**How the November rerun of the eight primary tests counts buses.** Main version: the lateness tests (H1 on
lateness, H2) count every bus that stopped (`arrival_score`) or went by (`stop_pass`); on October 26's
finished trips the two together cover 95.6% of scheduled stop visits. A pass is late or early by
`passed_at` against `scheduled_time`. Secondary version: arrivals only, exactly as run on October. The
prediction-error tests (H1 on prediction error, H3) use arrivals only in both versions, since passes carry no
prediction.

**How H4 and H5 classify trips** (replaces the trip map above, so the MBTA's November file is not needed).
A trip takes the MBTA's majority standard for its route, direction and scheduled hour in the MBTA's own
September 2026 weekday records (`make_standard_rule.py`: 17 days, 1.56 million records, 97.7% agreeing with
their cell's majority; MBTA "Outbound" is GTFS direction 0, checked on matched events). Cells with no records
fall back to the route and direction's majority, then the route's, then the timetable standard.

## Third amendment (fixed 2026-10-26, before any November data was read)

**Prediction tests count passes too.** Riders at a stop a bus goes by still saw its countdown, so a
five-minute prediction exists for passed stops. Since tracker commit e4a52ae (fix 77841c2), `stop_pass`
stores it (`pred_300_at`, `feed_300` = predicted minus passed time); October 26 was rebuilt while the
server still held that day's samples, and 96.2% of its passes carry one. For the November rerun, H1 on
prediction error and H3 use arrivals plus passes as the main version and arrivals only as the secondary,
like the lateness tests.

**Coverage is reported with every November result.** For flagged and unflagged stops separately: the share
of scheduled stop visits on trips that ran with an arrival, with a pass, and with neither; and the share
of scheduled trips with no logged event at all (trips that never ran or were never tracked). On October
26's finished trips that ran, 77.2% of scheduled visits had an arrival, 18.4% a pass and 4.4% neither.

**How the October results are to be read.** The October lateness tests (H1 and H2 on lateness) used a log
now known to understate flagged stops' lateness relative to the MBTA's complete record (by 2.8 points for
the income criterion and 3.9 for minority on the September 28-30 timepoint events; about three quarters of
that from missed events and the rest from timing arrivals rather than departures). They were biased toward
finding no difference, so the November main version is the first fair test. The MBTA's departure-based
gap is not the figure November should reproduce: an arrival-based test should come in below it even if
the pattern is real, because flagged stops hold buses longer.

## What November can and cannot settle (stated 2026-10-26, before any November data was read)

The MBTA's complete September record (17 weekdays, `checks_mbta_record_gaps.py`, exploratory) suggests a
lateness gap of about 3-4 points for minority areas (state criterion +3.7, interval -0.5 to +7.7; federal
rule +4.1, +0.1 to +8.4). It disappears when stops are compared within the same route and direction (-0.8),
so it comes from which routes serve those areas, not from where their stops sit along the routes.

The pre-specified test of a between-route gap is H1, and under the state criterion it compares 139 flagged
routes with only 13 unflagged ones: its October interval ran from -6.8 to +11.8 points. November's will be
about as wide, and an arrival-based test should come in below the MBTA's departure-based figure even if the
pattern is real. A November null on H1 therefore cannot rule out a 3-4 point gap between routes. The
federal-rule secondary (58 unflagged routes) is the only route test with a realistic chance of detecting
one, and it remains secondary. This study cannot settle the between-route question either way.

## Correction (2026-10-27)

`checks_mbta_september.py` and `checks_coverage_bias.py` joined the MBTA's records to our log on the raw
route id, but the MBTA's file names routes by zero-padded short name ("01", "SL1", "CT3") where GTFS uses
"1", "741", "708". Records for routes 1, 4, 7, 8, 9, the Silver Line and CT3 (14% of September 28-30
mid-route departures) could never match, so they were counted as missed. Both scripts now map the ids
(`analyze.gtfs_route_id`). Corrected figures for September 28-30:

- 84.7% of mid-route timepoint departures match a logged arrival (not 75%); unmatched departures are more
  often early (12.9% against 7.4%) and twice as common at unflagged stops (income 17.6% against 8.8%,
  minority 28.9% against 11.8%).
- The log understates the unadjusted lateness gap by 1.4 points (income, paired interval 0.2 to 2.6) and 1.8
  (minority, -0.7 to 4.3), not 2.8 and 3.9; about three quarters and half of that, respectively, from missed
  events. The log overstates the income early-arrival gap by 1.2 points (+0.2 to +2.4). Within-route gaps move by
  half a point or less. The log's income early-arrival gap on these days is +1.8 (not +2.7) against +0.6 in
  the MBTA's record.

The direction of every finding is unchanged, and no pre-registered decision depended on the size of the
bias. The H4/H5 classification rule (`make_standard_rule.py`) keys its cells on the MBTA's route ids, so the
November code must map them with `analyze.gtfs_route_id` before joining to GTFS trips; without it, routes 1,
4, 7, 8, 9, the Silver Line and CT3 would silently fall back to the timetable standard. With the mapping
and each trip's first scheduled hour, 40.4% of October weekday arrivals are on headway-standard trips.

This correction was made on 2026-10-27, after the November tests were fixed (tags `capstone-prespec-2026-10-26`
to `capstone-prespec-2026-10-26d`) and after the replication window began. It changes only how the MBTA's
records are matched, to our log and to GTFS route ids. No hypothesis, measure, threshold or decision rule
changes, and no data from the replication window was used in finding or checking it.

## October MBTA-record test (fixed 2026-10-27, before the MBTA published its October 2026 file)

The MBTA's complete September record (`checks_mbta_record_gaps.py`, exploratory; see the section above) suggests
a lateness gap between routes for minority areas that this study's log-based tests cannot settle. This section
fixes a test of it on the MBTA's October 2026 Bus Arrival Departure Times file, which had not been published when
this was written. The test days are the October days of the first analysis window, so they overlap neither the
September record that suggested the hypothesis nor the November replication window. Our log captured about 85% of
such departures on September 28-30, and its October results are already known; what is new is the MBTA's
complete record of these days, which the log's gaps understate (see the correction above).

- **H6 (primary).** On weekdays from October 1 to 23, 2026, excluding October 12, mid-route timepoint
  departures at stops in block groups flagged under the federal Title VI rule (minority share above the
  service area's 43.8%, `fta_minority`) are more often more than five minutes late than departures at other
  stops. The gap is flagged minus unflagged, over all trips, unadjusted, each departure counted once.
  September: +4.1 points (+0.1 to +8.4).
- **Decision rule.** H6 is supported if the lower end of its 95% interval is above zero. Intervals resample
  service days and routes together (500 draws).
- **Secondary, reported but not tested.** The same gap under the state minority and income criteria; within
  route and direction (September, federal rule: -0.1); on timetable-run trips only; and early departures.

Run, after downloading the 2026 file again once it includes October:
`python checks_mbta_record_gaps.py 2026-10 2026-10-01 2026-10-23 2026-10-12`. The script is the one that produced
the September figures, with options added for the last day and for days to skip; September's output is
unchanged. If the MBTA has not published October by December 4, 2026, the test is not run and the paper says
so. Nothing else about the October or November analyses changes.

## Data note: November 6 evening (2026-11-10, before any replication data was analyzed)

On Friday, November 6, between about 6 and 8 pm, about 45% of the bus visits normally logged as arrivals were
logged as passes instead: arrivals in those two hours fell from about 18,400 and 15,500 to 10,200 and 10,400,
and passes rose from about 3,700 to 10,300 and 8,700, so total stop visits were about the same as on other
days. The poller logged no errors, so the likely cause is the MBTA's vehicle feed reporting buses as in
transit rather than stopped; the raw positions for that evening have since been pruned. No day is excluded.
The main November versions count arrivals and passes together and are barely affected; the arrivals-only
secondary versions lose about 13,000 evening arrivals, under 0.3% of the window. This was found from daily
and hourly counts only; no comparison between areas had been made on replication data.

## October MBTA-record test: result (run 2026-11-10)

Run once, as written above, on the MBTA file posted 2026-11-05 and downloaded 2026-11-10, with
`checks_mbta_record_gaps.py` unchanged since tag `capstone-prespec-2026-10-27`: 16 weekdays, 1,012,644
mid-route timepoint departures.

- **H6: not supported.** Federal rule, all trips, unadjusted: +2.2 points (95% interval -1.6 to +5.9). The
  lower end is below zero. The gap points the same way as September's (+4.1) at about half the size.
- Secondary, not tests: state minority criterion +2.2 (-1.7 to +5.9); income -0.7 (-3.7 to +2.8). Within route
  and direction: federal -0.3, state minority -0.9, income -0.2, all intervals including zero. Timetable-run
  trips only: federal +1.4 (-1.6 to +4.8). Early departures, federal rule: -0.5 (-4.1 to +2.3).

## November code (fixed 2026-11-10, before any replication data was analyzed)

`export_window2.sql`, `fetch_gtfs_archive.py` and `november.py` were written and tested on October data (with
arrival times standing in for departures) and on three rows and row counts of October 26, with no comparison
between areas on replication data. The hypotheses above leave these choices open; they are fixed here:

- A pass counts at the pass time for arrival, departure and lateness. A pass on a trip and stop already scored as
  an arrival is dropped (30 of 67,830 on October 26).
- H4 and H5 use stops with 100 or more weekday visits in the window, as `analyze.py` does, and leave out each
  trip's first and last scheduled stop: the first is layover and the last has no departure.
- Scheduled visits come from the MBTA timetable version in effect each day (`archived_feeds.txt`). A visit not on
  that day's timetable is left out of H4 and H5 and counted under coverage.
- H5: a bus's gap is the time since the previous logged bus of the same route and direction at the stop that
  day; the scheduled gap is to the previous scheduled trip on that day's timetable. The first bus of the day at
  each stop has no gap. A bus the log missed makes the next bus's gap look long, so H5 is read with the coverage
  report beside it.
- Intervals: 1,000 draws resampling days and routes, seed 20261110. H4 and H5 are supported if the lower end of
  the 95% interval is above zero.
- Coverage: scheduled stop visits after each trip's first stop, by flag. Trips that ran are those with at least
  one logged visit that day; their visits are split into arrival, pass and neither, and the share of scheduled
  visits on trips with no logged visit is reported separately.

## Data note: schedule positions for October 30 and 31 (2026-11-17, before any replication data was analyzed)

The export takes each visit's scheduled position along its trip from the timetable loaded in the live database.
The timetable reloaded on November 16 no longer has the Lynn garage's service for Friday, October 30 and
Saturday, October 31 (862 and 589 trips on routes such as 426, 429, 435, 441, 442, 450 and 455), so 26,698
arrivals on October 30, about 9% of that day, would have been exported without a position and dropped by
`analyze.py`. Arrival times and lateness are stored with each visit and are not affected. `fill_positions.py`
fills a missing position from the MBTA's archived timetable in effect that day; all 1,451 trips are in it. On
October 14 to 19 data with a fifth of positions blanked, it restored every one to its original value and left
the rest of the file unchanged. The run steps above now include it. This was found from row counts only; no
comparison between areas had been made on replication data.

## Exploratory addition: route against route on the MBTA record (2026-11-18, after the H6 result)

`checks_mbta_record_routes.py` compares flagged routes with unflagged routes on the MBTA's mid-route timepoint
departures, each route counted once, with the route flags of `analyze.py` and 1,000 draws resampling days and routes
(seed 20261118). It is not a test: it was added after the September and October stop-level gaps had been seen, because
H6 compares stops and Title VI monitoring compares routes. 148 of the 152 flagged or unflagged routes have such
departures (not 441/442, 714, 716, 89/93).

```bash
.venv/bin/python checks_mbta_record_routes.py data/MBTA_Bus_Arrival_Departure_Times_2026_through-sep.zip 2026-09 2026-09-08 2026-09-30
.venv/bin/python checks_mbta_record_routes.py data/MBTA_Bus_Arrival_Departure_Times_2026.zip 2026-10 2026-10-01 2026-10-23 2026-10-12
```

- September (17 weekdays): income +4.3 points (-1.3 to +9.7); federal rule +0.9 (-3.3 to +5.1); state minority +2.3
  (-7.1 to +13.7, 11 unflagged routes).
- October (16 weekdays): income +0.2 (-4.9 to +5.6); federal rule +0.1 (-4.1 to +4.4); state minority +1.4
  (-7.9 to +12.8).
- Each route weighted by its departures, same draws: income -0.1 (-7.5 to +8.2) in September and -3.0 (-8.8 to +3.4)
  in October; federal rule +3.9 (-2.3 to +10.1) and +2.3 (-3.2 to +7.9), close to the stop-level gaps. Mean late share of income-flagged routes 43.5% in September and
  39.4% in October, against 39.2% in both months for other routes. All departures: 40.0% late in September, 38.4% in
  October.

## Standing-time test (fixed 2026-11-19, before any replication data was exported or analyzed)

The within-route lateness comparison cannot see delay that a flagged stop itself adds, because a bus held at one
stop is as late at the next. On September 28-30, part of the log's bias for the income criterion came from timing
arrivals where the MBTA times departures (about a quarter of the lateness understatement and two thirds of the
early-arrival overstatement), which would follow if buses stand longer at income-flagged stops. The October log
cannot test that: it has no departures, and it records only buses seen standing. The replication window has
departures and passes. This section fixes a test on it.

**What had been seen of the replication window when this was written.** The window was still being recorded and
nothing had been exported. Four things had been examined, all recorded above, none split by flag or by area, and
none involving a standing time:

- October 26, system-wide: of scheduled stop visits on finished trips that ran, the shares with an arrival, with a
  pass and with neither (77.2%, 18.4%, 4.4%); the share of passes carrying a prediction; three rows and row counts
  used to test the November code. October 26 therefore stays in the test.
- Daily, and for November 6 hourly, counts of arrivals and passes, and whether rows carry a departure time and a
  prediction, to check that recording was working.
- Row counts for October 30 and 31, for the schedule positions lost in the timetable reload.
- November 6 is named below because those counts showed that evening's arrivals logged as passes (data note above).
  A pass counts as zero standing time, so that evening understates standing at every stop alike. This is known
  from counts and from how the measure is built, not from any result.

**The test.**

- **Measure.** A bus's standing time at a stop is `departed_at - arrived_at` in seconds for a logged arrival and
  zero for a pass. No timetable enters it. A standing time above 300 s is set to 300 s; the visit is not dropped.
- **Visits.** Weekdays from October 26 to November 20, 2026, excluding November 11. Stops with 100 or more weekday
  visits in the window, as in `analyze.py`. Each trip's first and last scheduled stop is left out, as for H4 and H5.
  Timepoint stops (a `checkpoint_id` in the MBTA timetable version in effect that day) are left out of the test,
  because early buses wait there. A scheduled visit logged as neither arrival nor pass is left out and counted
  under coverage, by flag.
- **Flags.** Each stop takes the flag of the block group it lies in, as in every other comparison. A stop with an
  opposite-flag stop within 50 m keeps its own flag in the test.
- **H7 (primary).** Within route x direction x position cells (the nine position bins and the cell weights of
  `analyze.py`), buses stand longer at stops in block groups meeting the state Environmental Justice income
  criterion than at other stops: mean standing seconds per visit, flagged minus unflagged, every arrival or pass
  counted once.
- **Smallest gap that counts: 3 seconds per visit.** Over the 20 or so stops of a twenty-minute ride that is about
  a minute, the size this study uses for an early bus. It was chosen on that ground, with no replication data.
- **Decision rule.** Intervals are 95%, from 1,000 draws resampling service days and routes together (seed
  20261119). H7 is supported if the lower end of the interval is above zero and the estimate is 3 s or more. If the
  interval is above zero and the estimate is under 3 s, the result is reported as a difference too small to
  matter, not as support. If the interval includes zero, H7 is not supported; if its upper end is also under 3 s,
  a gap of the size that counts is ruled out.
- **Secondary, reported but not tested.** The same gap under the state minority criterion and the federal rule;
  across all stops, unadjusted; at timepoint stops only; on timetable-run and on headway-run trips; without routes
  15, 23 and 66; without November 6; without the 300 s limit; with stops that have an opposite-flag stop within
  50 m dropped, both labeled flagged, or both labeled unflagged; and the gap's two parts, the share of visits at
  which the bus stopped and the mean standing time when it did.
- **Beside H4 and H5.** H4, H5 and H7 are the three tests fixed in advance for the replication window, and each
  keeps its own decision rule. They are reported together, each with its interval and with a bootstrap p-value
  adjusted by the Holm correction across the three, and the paper says of any supported test whether it also holds
  after that correction. Nothing about H4 or H5 changes.

**What a yes would and would not mean.** Support for H7 would show that, on the same routes at the same point of
the trip, buses spend more time standing at income-flagged stops. That is where buses lose time. It is not worse
service: the obvious cause is more people boarding, and a stop where more riders board is one the bus is serving.
This study has no boarding counts, so it cannot separate boarding from other causes (a signal at a near-side stop,
an operator holding), and the paper will say so and will not call a supported H7 a disparity in service. A no
would not show that flagged stops add no delay, only that standing time at the stop is not where it shows.

Known limits, fixed here so they are not found afterwards: buses report about every 16 s, so standing time is
understated by about that much at every stop alike, and a stop shorter than the gap between reports can be logged
as a pass. A comparison of lateness between consecutive timepoints of a trip in the MBTA's record may be added as
an exploratory side check; it is not fixed here.

## Standing-time code (fixed 2026-11-29, before the replication window was exported)

`november.py` now runs H7. It was tested only on October 14-19 arrivals with made-up standing times and a gap
planted at income-flagged stops, which it recovered; H4, H5 and the coverage report came out identical to the
code of tag `capstone-code-2026-11-17`. The test above leaves these choices open; they are fixed here:

- A visit is at a timepoint if its stop time in that day's timetable version has a `checkpoint_id`. A logged
  arrival with no departure time is left out and counted in the printed summary.
- The gap's two parts: the share of visits logged as arrivals (the bus stopped), and mean standing seconds over
  arrivals only.
- A stop's opposite-flag neighbor is the nearest stop of the other flag, by straight-line distance between stop
  coordinates, among stops with 100 or more weekday visits, as in `checks_cross_street.py`.
- Every secondary version uses the income criterion, except the two other criteria, and is computed both within
  route x direction x position and across all stops; the main version's across-all-stops row is the unadjusted
  secondary. Each version's 1,000 draws start afresh from seed 20261119.
- Bootstrap p-values are twice the smaller share of draws on either side of zero, as in `checks.py`. The Holm
  correction is across H4 and H5 (income criterion, unadjusted) and H7 (income criterion, within route and
  position), in `table_tests.csv`. H4 and H5 keep their own draws (seed 20261110).

## November replication: result (run 2026-11-29)

Run once, with the code of tag `capstone-code-2026-11-29`, on the export of 2026-11-29: 8,158,631 visits on every
day of the window but November 11, with 57,685 positions on October 30 and 31 filled from the archived timetable
and none left without one. H4, H5 and H7 use 6,726,302 weekday visits on 19 days (18.7% passes), all matched to
that day's timetable. Every trip and stop in the export is in the October trip and stop files that `analyze.py`
reads.

- **H4: not supported.** Income criterion, timetable-run trips: 10.6% of buses at flagged stops left more than
  60 s early against 9.8% at other stops, +0.8 points (95% interval -0.7 to +2.5).
- **H5: not supported.** Income criterion, headway-run trips: 16.3% long gaps against 15.5%, +0.8 points (-0.5 to
  +2.1).
- **H7: not supported, and a gap of 3 s or more is ruled out.** Within route x direction x position, buses stood
  +0.1 s per visit longer at income-flagged stops (-1.2 to +1.5).
- Holm-adjusted p across the three: H4 0.63, H5 0.61, H7 0.83.

Secondary, not tests:

- H4b +1.0 point (+0.3 to +1.6); H5b +0.1 (-0.1 to +0.4).
- H7 across all stops: 18.0 s per visit at income-flagged stops against 14.0 s, +4.0 s (+2.6 to +5.2), about two
  thirds from longer stops when the bus stopped (21.3 s against 18.0 s) and a third from stopping more often
  (84.6% of visits against 78.0%). Within route and position: state
  minority criterion +2.4 s (+1.2 to +3.5), federal rule +1.2 (-0.3 to +2.6). Every other version of H7 lies
  between -1.3 and +1.3 s within route and position, with intervals that include zero.
- The eight primary comparisons (`checks.py`, arrivals and passes): none significant after Holm. The smallest
  adjusted p is 0.096, for within-route prediction error under the income criterion, +1.4 s (+0.3 to +2.4;
  October +1.5). Arrivals only: the same comparison is smallest, adjusted p 0.14.
- Across all stops, counting passes moves the lateness gaps by under half a point: income -0.4 points with passes,
  -0.7 without; state minority +1.9 and +1.7; federal rule -0.1 and -0.2. Route against route, federal rule:
  lateness +0.5 points (-3.4 to +4.5), prediction error +5.1 s (+1.3 to +9.3; October +3.7, -0.04 to +7.5).
- Coverage of scheduled stop visits on trips that ran, income criterion: flagged stops 84.0% arrival, 13.3% pass,
  2.7% neither; other stops 76.1%, 19.4%, 4.5%. Scheduled visits on trips with no logged visit: 1.0% and 1.1%.
