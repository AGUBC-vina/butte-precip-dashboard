# Vina Subbasin 4-Station Index

Cumulative water-year precipitation at four CDEC gauges in Butte County,
Cohasset (CST), Openshaw (OPS), Carpenter Ridge (CAR) and Paradise (PDE), and
their average, the 4-Station Index. Chico University Farm (CES) reports one
total per month; its chart stays on the page for its record, but it is not in
the index, the top tiles, the comparison table or the totals chart (Tovey,
2026-11-30). Covers WY2016 through the current water year, with a
historical-average overlay for context. (The page was titled "Butte County
Precipitation Dashboard" until November 30, 2026; the web address is
unchanged.)

**Live dashboard:** https://agubc-vina.github.io/butte-precip-dashboard/

## How it stays current

Completed water years are frozen in `cdec_cache/` and not re-fetched once
their readings reach the end of September, or once they were fetched at least
60 days after September 30 (a record still short by then is short at CDEC;
`CACHE_SETTLE_DAYS`). A monthly station's September total posts weeks after
September 30, so a year saved earlier is pulled again until then. The current
(in-progress) water year is pulled from CDEC on each refresh. The spike filter
cleans out single-point sensor glitches before computing cumulative totals.

The page's "Sources and methods" section, at the bottom, explains the data
and calculations in plain terms.

Through April 1, 2027 the dashboard refreshes daily at 10am Pacific: a
scheduled job on a Mac starts the GitHub Actions workflow
(`.github/workflows/refresh.yml`) at 10:00 (it ran at 8:00 for part of
November 30, 2026). The workflow also has its own daily schedule at 18:00 UTC
(10am PST) as a backup; GitHub starts scheduled runs late, by 2.5 to 7.5 hours
in October and November 2026. After April 1, 2027 the backup schedule lets
runs through on Sundays only. The page has no refresh button (removed
November 30, 2026). To run an extra refresh, go to the
[Actions tab](https://github.com/AGUBC-vina/butte-precip-dashboard/actions/workflows/refresh.yml)
and click "Run workflow."

The page works out the current water year from the data, so no year needs
changing when a new water year starts on October 1.

`refresh_dashboard.py` sets its clock to Pacific time before it does
anything, so "today" is the Pacific date wherever it runs. GitHub's servers
run on UTC; without this, a run after 4pm Pacific counted tomorrow as today
and compared the current year with tomorrow's average. CDEC's End date stops
at midnight at the start of that day, so the current water year is requested
through tomorrow to include today's readings so far.

## Saving and printing charts

Each station chart and the Water Year Totals chart has two buttons:

- **Save PNG** downloads the chart as an image, named for the station, water
  year and refresh date (for example `butte-precip-CST-WY2027-2026-11-16.png`).
- **Print / PDF** prints only that chart on one landscape letter page; choose
  "Save as PDF" in the print window for a PDF.

Both draw the chart as it is set on the page (water year, comparison period,
average line on or off, station filter for the totals chart), with a title
above it and a source footer below it: CDEC as the data source with the
refresh time, and AGUBC with the dashboard address for the averages and
chart. The export code is in `index.html` under "Chart export".

## Historical average

The dashed line is the average cumulative total for each day of the water
year across every completed water year in the dashboard (WY2016 through the
year before the current one). It is the dashboard's own average, not a DWR
published normal. For the current water year, the station tiles compare the
total to date with the average for the same day; for a completed year they
compare the year's total with the full-year average. A station that reported
no readings in a water year is shown as "No readings reported" rather than
as zero.

Days are counted on a 365-day water year: in leap years February 29 shares
February 28's slot (`wy_day_index`), so every year lines up by date when
averaged.

Only water years whose record runs the whole year go into an average.
Openshaw's CDEC record starts January 20, 2016, so its average starts with
WY2017 and its WY2016 bar is left off the totals chart.

## The 4-Station Index

The index is computed in the page's script (`buildIndex()` in `index.html`),
not by `refresh_dashboard.py`. On each day of the water year it is the plain
average of the four gauges' running totals, the way DWR's Northern Sierra
8-Station Index averages its gauges. A day counts only when all four have a
value, and a year is complete only when all four records are. Its averages use
only complete years, so they start with WY2017 (Openshaw's record starts
January 20, 2016), and it has no SGMA-period or WY2007–2022 average.

For the current water year, Chico University Farm's card shows the total
through the last posted month and is not compared with an average, since a
month's total posts after the month ends.

## Actual and Projected views

The "Show" switch (added 2026-12-29 at Tovey's request) changes the page
between Actual, the gauge readings, and Projected, the readings plus the
National Weather Service rain forecast at each gauge. The page always opens on
Actual, and Actual shows what it showed before the switch was added.

In Projected, the tiles, comparison table, charts, current-year bars and the
PNG and print exports use the projected totals, compared with the average for
the last day of the forecast. A table lists the forecast rain by day. The
charts show the last 30 days and the forecast, because six days on a full-year
axis is too narrow to read. The Storm Frequency table stays on readings only.
Projected works for the current water year only.

- **Source.** `api.weather.gov`, no key: `/points/<lat>,<lon>` gives the grid
  square, whose `quantitativePrecipitation` is millimeters per period, about
  7 days out. Read at each refresh, so the forecast is as old as the page.
- **Join.** `build_forecast()` in `refresh_dashboard.py` starts each gauge's
  forecast at that gauge's last CDEC reading. A CDEC daily reading runs to
  midnight at the end of its date (checked 2026-12-29: Openshaw's daily value
  for December 28 equals its hourly reading at December 29, 00:00). Each
  forecast period is spread evenly over its hours. The projection stops at the
  last whole day the forecast covers at all four gauges.
- **Hours between.** A forecast starts a few hours before it is issued, so the
  hours from midnight to early morning at the two daily gauges come from the
  previous refresh's forecast, saved in `forecast_cache.json`. If no saved
  forecast covers them, the page names the gauges and the hours.
- **The index** is the average of the four projected totals, computed in
  `buildProjection()` in `index.html`.
- **When there is no projection.** The Projected button is off, with the
  reason beside it, if the forecast cannot be read or is too short, if any of
  the four gauges has not reported in 48 hours, or if the forecast is more
  than 48 hours old. A failed forecast never stops a refresh. After April 1,
  2027, when refreshes drop to Sundays, the button will be off from Tuesday
  or so until the next Sunday.

## Comparison periods

The "Compare with" selector and the comparison table set the current year
against these averages, each built the same way as the main one, and against
two single years:

- Last 5 years and last 10 years: the completed years before the current one.
- SGMA period: WY2015 through the last completed year.
- WY2007–2022: Cohasset and Carpenter Ridge only, the two stations with a
  complete record for those years. The label "driest 16 years since
  WY1929–1944" is an AGUBC calculation from DWR's Northern Sierra 8-Station
  Index (CDEC station 8SI, monthly, WY1920–2026, retrieved 2026-11-15): the
  only 16-year spans with a lower average start in WY1920 through WY1929.
- WY2017 and WY2021 (Tovey, 2026-11-30): single years, a recent wet year and
  a critically dry one. DWR's official Sacramento Valley year types (CDEC
  WSIHIST, retrieved 2026-12-03): WY2017 Wet (index 14.9), WY2021 Critical
  (4.0). Until 2026-12-03 the page quoted 14.14 and 3.80, the same report's
  recalculation from measured runoff; the year types are the same.

Years before WY2016 are fetched once for these averages and frozen in
`cdec_cache/`; they are not shown as their own water years. The periods are
defined in `comparison_periods()` in `refresh_dashboard.py`.

## Water-year types

Under each year on the Water Year Totals chart is DWR's Sacramento Valley
water-year type (Wet, Above Normal, Below Normal, Dry or Critical), added
2026-12-03 at Tovey's request. DWR sets it from its May 1 forecast of
unimpaired runoff in the Sacramento, Feather, Yuba and American rivers (the
40-30-30 index), so it describes river flow, not the rain at these gauges.

The types are a constant, `WY_TYPES` in `refresh_dashboard.py`, written into
the page data as `wy_types`; the comment above it gives the sources:

- WY2016–2025: CDEC WSIHIST, the table "Official Year Classifications based
  on May 1 Runoff Forecasts" (retrieved 2026-12-03).
- WY2026: not yet in WSIHIST, which DWR updates each fall. CDEC WSI, "2026
  Water Year Forecast as of May 1, 2026": index 7.81 at 50% exceedance, just
  over the 7.8 cutoff for Above Normal (retrieved 2026-12-03).
- The current water year shows "Set in May" until it is added. **Add WY2027
  to `WY_TYPES` after DWR's May 1, 2027 forecast posts on CDEC WSI (about
  May 8, 2027),** and update the caption under the chart in `index.html`.

The chart writes the full names when they fit, on two lines when they fit
that way, and W / AN / BN / D / C (staggered on two rows at phone width, with
a key under the chart) otherwise. The PNG and print exports carry the types
and a source line in the footer.

## Gauge corrections

`GAUGE_READD` in `refresh_dashboard.py` lists readings where a gauge was reset
to zero mid-season and its earlier total was later added back in one step.
The add-back is removed so it is not counted as rain. The one entry so far is
Cohasset on 2009-05-07, which would otherwise put WY2009 at 43.14" instead of
33.58". Raw cache files are not changed.

## Files

- `index.html` — the dashboard (self-contained, single file)
- `refresh_dashboard.py` — fetches new data, applies spike filter, rebuilds the HTML
- `forecast_cache.json` — the last forecast rain at each gauge by hour, rewritten at each refresh
- `requirements.txt` — Python dependencies (`requests` only)
- `cdec_cache/` — frozen raw data for completed water years (one JSON per station per WY), including WY2007–2015 for the comparison periods
- `.github/workflows/refresh.yml` — scheduled + manual refresh job

## Running locally

```bash
pip install -r requirements.txt
python3 refresh_dashboard.py
open index.html
```

## Data source

[California Data Exchange Center (CDEC)](https://cdec.water.ca.gov/),
sensor 2 (precipitation, accumulated). Hourly data for CST and CAR; daily
for OPS and PDE; monthly manual entry for CES. CES's October 2026 total
(0.11") was on CDEC by November 30, 2026; November had not posted (checked
2026-11-30).

## Spike filter

Single-point readings that fall more than 1" below both their immediate
neighbors are dropped before cumulative totals are computed. This catches
sensor glitches like the 2019-06-02 CAR reading that briefly dipped from
72.32" to 15.00" and back, which would otherwise inflate the water-year
total by ~57".

## License

**Code.** The build and refresh scripts, the dashboard HTML/CSS/JS, and any
GitHub Actions workflows are released under the MIT License. See
[`LICENSE`](LICENSE).

**Content.** The written analysis, figures, tables, and derived values are
released by Agricultural Groundwater Users of Butte County (AGUBC) under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
See [`LICENSE-CONTENT`](LICENSE-CONTENT). Attribute to AGUBC and link back to
this repository.

**Underlying data.** The third-party datasets named elsewhere in this README are
not AGUBC's to license. They remain subject to their own terms, and neither
license above extends to them.
