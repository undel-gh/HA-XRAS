# Issue #22 — F10.7 / SN state-class and Recorder disposition

**Date:** 2026-12-21  
**Scope:** HA-XRAS `f10` and `sn` sensor metadata, source freshness and the
effect on Home Assistant Long-Term Statistics (LTS).  
**Decision:** **F10.7: retain `measurement` with an explicit stale-data caveat.
SN: remove `measurement`.** No historical Recorder rewrite.

## Evidence and distinctions

| Item | Source behavior | Interpretation / limitation |
| --- | --- | --- |
| XRAS `kp_RAL5.json` | `data[]` has `time` (calendar date), `f10`, `sn`, `ap`, and Kp slots. Top-level `source` is `noaa`. | `f10` and `sn` are reported **per day**, not as per-three-hour readings. No field supplies the exact F10.7 or SN observation instant. |
| XRAS `kpm_RAL5.json` | Monthly rows likewise contain `time`, `f10`, `sn`, `ap`, `max_kp`, with absent values represented as `"null"`. | Same data shape; an identical number on successive source dates does not establish a fresh measurement moment. |
| NOAA/NCEI, 2800 MHz (10.7 cm) solar flux | Radio flux is **physically measured** with a daily local-noon observation schedule; there are observed, adjusted and absolute products. | It is physically a measurement, but the XRAS API does not identify which calibrated product is relayed or give a time-of-day. Do **not** invent a precise `measured_at`. |
| NOAA/NCEI, sunspot number | Daily international sunspot number is computed from spot/group observations and is weighted across observers. | Daily SN is a **derived index**, not a direct measurement of an instantaneous physical quantity. We cannot confirm which exact SN upstream dataset XRAS uses. |
| Home Assistant Sensor state class | `MEASUREMENT` is for currently measured values (not forecasts or daily aggregates); the class enables min/max/mean summaries. | Hourly statistical mean/min/max do not automatically mean the external source reported independent hourly readings. |
| HA-XRAS coordinator | For each of `ap`, `f10`, `sn`, search independently backwards for the latest non-null daily field with date **no later than today**. | Displayed state can come from yesterday, even while coordinator polls normally. `0` is valid; missing observations remain `None`; future days do not leak into current values. |

Primary evidence:

- XRAS JSON schema examples: https://xras.ru/txt/kp_RAL5.json and
  https://xras.ru/txt/kpm_RAL5.json (live endpoint content changes over time).
- NOAA/NCEI solar flux explanation:
  https://www.ngdc.noaa.gov/stp/solar/flux.html
- NOAA/NCEI sunspot-number explanation:
  https://www.ngdc.noaa.gov/stp/iono/sunspot.html
- Home Assistant sensor state classes:
  https://contributors.home-assistant.io/core/entities/sensor/#state-classes
- Home Assistant Recorder statistics:
  https://contributors.home-assistant.io/data/reference/statistics/
- Project code: `custom_components/xras_geomagnetic/parser.py` (`Day`),
  `coordinator.py` (`_latest_daily_value`), and `sensor.py` (`SENSORS`).
- Existing project precedent: `ap` has no measurement state class because
  it summarizes daily three-hour `ap` indices.

These references establish the *types* of solar quantities and the XRAS
payload shape, but **do not prove** a particular XRAS SN calculation algorithm
or the exact observation time and F10.7 adjustment product behind a row.
Those details must not be inferred.

## Explicit dispositions

### F10.7 — RETAIN `measurement` (compatibility decision)

F10.7 is an observed physical radio flux with a meaningful native unit,
`s.f.u.`. Existing HA-XRAS installations already retain sensor-origin LTS
for this entity. Removing the state class would stop new LTS records and
break continuity of historical solar-flux charts. We do not have evidence
of user data corruption justifying that disruption.

**Important qualifier:** the sensor represents the *latest reported daily
observation*, held as the entity state until superseded, **not** a real-time
or independently sampled hourly flux. Recorder's `mean`/`min`/`max`
summarize the time-varying **held entity state**, and could carry forward a
previous-day value while today's XRAS field is `null`. These statistics
must not be labeled as authoritative daily physical means or as independent
hourly solar observations.

An optional future design would use a dated daily statistic with explicit
source provenance; that would be a separately scoped feature requiring
verification and a migration/compatibility proposal, not part of Issue #22.

### SN — CHANGE: drop `measurement`

A published daily sunspot number is a computed index rather than a value
measured at the entity's current time. Treating a last-known, possibly
previous-day SN as a new hourly measurement would create misleading
time-weighted LTS. Remove `state_class` from `sn`, as previously done for
daily Ap. Preserve its numeric state, identity, suggested precision,
default-disabled status, and most-recent-available-day behavior.

**Recorder effect:** no new *automatic* sensor-origin LTS is compiled for
SN once the metadata change is installed. Statistics already written are
**not deleted by HA-XRAS** and require no mass deletion, rewriting, or
migration here. Existing graphs using historic LTS may show a cutoff; this
is an intentional, documented backward-compatibility cost. The ordinary
Recorder state history and existing entity IDs/automations are unchanged.

### Ap — RETAIN existing non-measurement behavior

No change to the daily Ap state class, attributes, or forecast.

## Alternatives considered

1. **Keep `measurement` for both.** No migration cost, but continues
   misleading SN hourly statistics: rejected.
2. **Remove `measurement` for both.** Strictest reading of current-value
   guidance, but interrupts useful legacy F10.7 history even though F10.7
   is a physical observation: rejected at this time.
3. **Convert daily SN and/or F10.7 to external statistics immediately.**
   Could be more faithful with an explicit day marker, but XRAS has no exact
   observation timestamp; that is a distinct backfill/API policy and should
   not be silently mixed with the existing daily Kp archive statistic:
   deferred.
4. **Change fallback to `None` if today's row is missing.** Would make
   stale data clearer but changes established user-visible behavior for
   three fields, breaking existing automations: deferred separately.

## Test and deployment contract

- `f10` and `kp_current` remain `MEASUREMENT`; `sn` and `ap`
  declare no state class.
- F10.7 remains in `s.f.u.`; SN remains disabled by default.
- Daily index fallback continues independently by field and preserves
  valid zero, ignores future records and returns `None` when no
  observation is available.
- EN/RU README documents why the split is deliberate, and that LTS for
  SN stops accumulating without deletion of already retained rows.
- Run the pinned Home Assistant CI matrix and independent code review
  before merging. This is a **runtime sensor-metadata change** and should
  not be represented as test-only maintenance. Decide version/release
  scheduling after review, not as part of this research record.
