# Changelog

## Unreleased

- A stop without departures (e.g. at night) now reports 0 departures instead of going unavailable
- A Wiener Linien outage is logged once per stop with its cause, e.g. the rate limit, no longer on every poll

## 1.3.1

- `oebb_station_board` with `board_type: ARR` now reports arrival times. For trains that also depart from the station it showed the departure time, next to the arrival's platform and cancellation
- Document a known limit of the `cancelled` flag: a train cancelled only between the boarding and alighting stops of a leg is not flagged

## 1.3.0

- `oebb_trip_search` and `oebb_station_board` now flag cancelled trains with a new `cancelled` field, on every connection, every leg and every station board entry. A cancelled train used to look on time, because it has no realtime departure and templates fell back to the scheduled time. A connection counts as cancelled as soon as one of its legs is
- Platforms now show platform changes: `platform_departure`, `platform_arrival`, the legs' platforms and the station board's `platform` prefer the realtime platform OeBB reports and fall back to the scheduled one. Previously only the scheduled platform was shown, so a train moved to another platform still showed the old one
- Thanks to @schachr for the detailed report and the proposed fix ([#28](https://github.com/slettmayer/austria-public-transport/issues/28))!

## 1.2.0

- New `wienerlinien_traffic_info` service: fetch current Wiener Linien disruptions and elevator outages, optionally filtered by category, line or stop. Fields that Wiener Linien places differently per category (status, location) are normalized into one format
- Disruptions are listed before elevator outages, so `max_alerts` (default 20) cuts elevator outages first; `total_count` tells you how many alerts matched before the cut
- Thanks to @tur4aaaa for contributing this service ([#21](https://github.com/slettmayer/austria-public-transport/pull/21))!

## 1.1.2

- Bump dependency (Dependabot)

## 1.1.1

- Bump dependency (Dependabot)

## 1.1.0

- `oebb_service_alerts` now accepts the full product bitmask up to 65535 and defaults to it, so private operators (bit 12 / 4096 -- Westbahn, RegioJet) can finally be requested. The 0.9.2 fix had only landed in `const.py`; the service schema, selector and translations still capped at 1023, so the documented call was rejected
- Sensors now go unavailable when the Wiener Linien API fails, instead of silently repeating the last successful poll. A stop whose API has been down for hours no longer reports a stale departure count that automations act on as current
- A stop that cannot be reached at startup no longer blocks the other stops from being set up; only an entry where every stop failed is retried as a whole
- Fix a departure without a countdown wiping out the whole stop: sorting raised `TypeError` on a `None` countdown, which the catch-all handler turned into "No data", dropping every attribute for that stop
- `hacs.json` now declares a minimum Home Assistant version of 2026.3.0 -- the version from which the bundled brand icons are actually served
- Document `direct_only` in the `oebb_trip_search` option table

## 1.0.8

- Bump dependency (Dependabot)

## 1.0.7

- Bump dependency (Dependabot)

## 1.0.6

- Bump dependency (Dependabot)

## 1.0.5

- HACS now installs from a single `austria_public_transport.zip` release asset instead of fetching every file individually through the GitHub API -- faster, and it makes installs countable, since GitHub reports a download count per release asset
- No change to the integration itself: same entities, services and configuration, nothing to do after updating
- Older releases keep working: their tagged `hacs.json` has no `zip_release`, so HACS falls back to the file-by-file download for them

## 1.0.4

- Bump dependency (Dependabot)

## 1.0.3

- Bump dependency (Dependabot)

## 1.0.2

- Bump dependency (Dependabot)

## 1.0.1

- Add brand icon (`brand/` folder) so the integration shows its icon in the HA UI via the Brands Proxy API (HA 2026.3+)

## 1.0.0

- Relaunched as **Austria Public Transport (Wiener Linien & ÖBB)** in a standalone (non-fork) repository
- Integration domain renamed to `austria_public_transport` to reflect both Wiener Linien and ÖBB support (existing installs must be re-added)
- Documentation now covers UI (config flow) setup; corrected legacy YAML platform references
- Originally based on wl_monitor by @0Paul89 (used with permission); licensed under MIT

## 0.9.2

- Fix product bitmask in `oebb_service_alerts` to include Westbahn and other private operators

## 0.9.1

- Fix `direct_only` filter in `oebb_trip_search` -- use correct OeBB API parameter (`maxChg` instead of `numChg`)

## 0.9.0

- Add optional `direct_only` parameter to `oebb_trip_search` to filter for direct connections only

## 0.8.0

- New service: `oebb_service_alerts` -- fetch current OeBB service alerts and disruptions via HimSearch
- Supports product type filtering via bitmask (e.g., only long-distance trains)

## 0.7.0

- Add optional `time` and `time_mode` fields to `oebb_trip_search` for future trip planning
- `time` accepts local time (CET/CEST); defaults to current time when omitted
- `time_mode` selects between "departure" (default) and "arrival" search

## 0.6.0

- Add OeBB (Austrian Federal Railways) service calls via the OeBB Scotty API
- New service: `oebb_search_station` -- search stations by name to find station IDs
- New service: `oebb_station_board` -- fetch departures/arrivals at an OeBB station (by ID or name)
- New service: `oebb_trip_search` -- search train connections between two stations (by ID or name)
- Add unit tests for OeBB API client (21 tests)
- Add integration tests against real OeBB API (4 tests, excluded from CI)
- Update documentation: README, CLAUDE.md, architecture, domain, testing, and tech stack docs

## 0.5.0

- Automate releases: version change in manifest.json triggers tag + GitHub release after validation passes
- Add dependabot auto-bump: patch version and changelog entry created automatically on Dependabot PRs
- Add gate job to Validate workflow for branch protection
- Add Dependabot config for GitHub Actions
- Add CHANGELOG.md with historical release entries

## 0.4.1

- Fix: service rejecting integer stop_id values

## 0.4.0

- Modernize repo: DataUpdateCoordinator, config flow, tests, CI
- Extract shared API helper, add const.py, improve code quality
- Repo hygiene: fix .gitignore, add LICENSE, clean up dead code

## 0.3.0

- Add English translations as fallback

## 0.2.0

- Add fetch_departures service action
- Small code polish of sensor

## 0.1.0

- Initial cleanup after fork
