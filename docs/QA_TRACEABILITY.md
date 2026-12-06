# MosquitoRisk 2.0 — QA, Traceability and Release Readiness

**Status:** Retrospective portfolio artifact based on an audited 2.0 working copy.  
[Case study](../CASE_STUDY.md) · [Requirements](REQUIREMENTS_2_0.md) · [Functional analysis](FUNCTIONAL_ANALYSIS.md)

> **Execution disclosure:** The audited private application repository contains XCTest source files, including `MosquitoRiskTest.swift` and `WeatherViewModelTest.swift`. No test-result bundle or completed UAT report was available in the audit. **Existing source ≠ executed/passed tests.** The scenarios below distinguish source-level coverage from recommended unrun checks.

## 1. Validation strategy

Use four complementary layers:

1. **Deterministic unit fixtures:** weather scoring, thresholds, unit conversion and notification eligibility.
2. **Integration fixtures:** decoded provider payloads, HTTP failure, proxy caching, request coalescing and throttling.
3. **Simulator UAT:** location and network fallback, city search, map/geography states, localization and navigation.
4. **Physical-device UAT:** iOS authorization, local notification scheduling/delivery and interruption behavior.

For every execution, record **app revision/build, proxy revision, OS/device, locale, scenario ID, fixture, expected result, observed result and evidence**. Keep device delivery evidence separate from policy-unit-test assertions.

## 2. Scenario catalog

| ID | Coverage and execution status | Scenario / expected behavior |
| --- | --- | --- |
| **QA-01** | **Proposed UAT — unrun** | Cold start with location permission and valid weather. Home shows estimate and four values. Pull to refresh; distinguish observation timestamp from fetch/refresh time when cache is reused. |
| **QA-02** | **Proposed UAT — unrun** | Deny/restrict location, grant it later in Settings, and verify recovery. Repeat with airplane mode, reconnection, slow startup, HTTP/decode failure and retry. No permanent spinner or unrecoverable fallback. |
| **QA-03** | **Existing XCTest source — execution unverified** | Review `testBoundaryTemperature25` and `testTemperatureJustBelowHighThreshold`. Add an explicit 25°C / 65% humidity / no rain / no wind → High fixture for AC-02A. |
| **QA-04** | **Existing XCTest source + proposed extensions — execution unverified** | Review `testRainIncreasesRiskToHigh` and `testStrongWindForcesLowRisk`. Add combined 25°C / 55% / 10 mm / 35 km/h → Low and below/at/above checks around 3/10 mm rain; 15/25/35 km/h wind; 15/20/32/38°C. |
| **QA-05** | **Proposed UAT — unrun** | Search with one/two characters, accents, no results and service errors on iOS 17 and a newer OS. Select city; pan below/above 500 m; rapidly change points; recenter. Latest point must own the visible result. |
| **QA-06** | **Proposed UAT — unrun** | Compare recognized land, unknown reverse geocode, ocean, latitude just above and at −60°. Confirm applicability, independent weather failure and retry that preserves selected point. |
| **QA-07** | **Proposed UAT — unrun** | Compare municipal match, country fallback and land without catalog coverage. Verify source labels, photo/source links, missing-records message and independence of weather estimate. |
| **QA-08** | **Existing XCTest source + proposed device UAT — execution unverified** | Review `testHighRiskRemainsEligibleUntilNotificationIsScheduled` and `testNewHighRiskEpisodeRespectsCooldownAndIgnoresOldCompletion`. On device: repeated High, new episode before/at 30 min, restart and map-only High. Only eligible local episodes schedule. |
| **QA-09** | **Proposed device UAT — unrun** | Deny system notification permission, then allow it; disable app preference during eligibility. Denied permission must not schedule; off preference clears pending/delivered app alerts. |
| **QA-10** | **Proposed UAT — unrun** | Open prevention in Spanish and English, inspect bite and standing-water guidance and verify WHO source links. |
| **QA-11** | **Existing decoder source + proposed integration — execution unverified** | Review `testOpenWeatherWindConversionAffectsRisk`. Add missing/negative rain and wind, absent required fields, empty payload, invalid JSON and coordinates outside ±90/±180. Expect documented fallback or HTTP 400. |
| **QA-12** | **Proposed proxy integration — unrun** | Mock upstream provider; test rounded-key reuse, concurrent same-key requests, fresh/stale TTL boundaries (5/15 min), non-2xx, timeout, 50th/51st rolling-minute requests and 429/502 paths. Test shared quota only if selected release actually uses preview implementation. |

## 3. Requirements traceability

| Requirement | Story | Acceptance criteria | QA scenarios | Source-level evidence in audited private app |
| --- | --- | --- | --- | --- |
| **FR-01** Local estimate and recovery | US-01 | AC-01A / AC-01B | QA-01 / QA-02 | `HomeView.swift`, `WeatherViewModel.swift`, `LocationManager.swift` |
| **FR-02** Weather scoring | US-02 | AC-02A / AC-02B | QA-03 / QA-04 | `MosquitoRisk.swift` and scoring tests |
| **FR-03** Point exploration | US-03 | AC-03A / AC-03B | QA-05 / QA-06 | `LocalRiskMapView`, `RiskMapPlaceSearch` in `HomeView.swift` |
| **FR-04** Species context | US-04 | AC-04A / AC-04B | QA-07 | `MosquitoSpeciesRegion.matching`, `MosquitoSpeciesSheet` |
| **FR-05** Alert control | US-05 | AC-05A / AC-05B | QA-08 / QA-09 | `MosquitoNotificationPolicy`, `NotificationManager.swift`, `SettingsView.swift` |
| **FR-06** Prevention | US-06 | AC-06A | QA-10 | `InfoPrevSheet.swift`, `PreventionGuideView.swift` |
| **FR-07** Weather validity / availability | US-07 | AC-07A / AC-07B | QA-11 / QA-12 | `WeatherService.swift`, `api/weather.js` |

The file and symbol names identify the **audited private implementation**. They are evidence references, not links to publicly shared source code.

## 4. Representative acceptance tests

```gherkin
Scenario: Strong wind overrides a rain increase (AC-02B)
  Given weather at 25 degrees Celsius and 55 percent humidity
  And last-hour rainfall is 10 mm
  When wind speed is 35 km/h
  Then the weather-based estimate is Low

Scenario: An explored land point has no catalog entry (AC-04B)
  Given the selected map point is classified as land
  And valid weather is available
  And no species catalog entry matches its geographic scope
  When the reader opens the species sheet
  Then the sheet explains that records are unavailable
  And the weather-based estimate remains independent

Scenario: An ocean point is not applicable (AC-03B)
  Given the selected point is classified as ocean without land reference
  When weather lookup completes
  Then the mosquito activity estimate is not applicable

Scenario: Map exploration does not schedule local alerts (AC-05A)
  Given app notifications are enabled and iOS permission is granted
  And a searched city shows High conditions
  When no eligible local weather update has occurred
  Then no local high-condition alert is scheduled from the map result
```

These scenarios are **specifications for validation**, not execution transcripts.

## 5. Risk-based regression order

1. **P0 — Basic value:** location permission, first usable estimate, refresh and recovery.
2. **P0 — Correctness:** temperature/humidity boundaries, rain/wind precedence, unit conversion and invalid payloads.
3. **P0 — Applicability:** recognized land, ocean, Antarctic and unknown geography; avoid stale point results.
4. **P0 — Alert quality:** authorization, episode eligibility, 30-minute cooldown, preference-off behavior.
5. **P0 — Provider resilience:** caching, stale fallback, rate limits and error paths.
6. **P1 — Context:** catalog scope, missing records, prevention links, Spanish/English copy and accessibility.

These priorities are **proposed**; no historical sprint or QA sign-off is claimed.

## 6. Release-readiness checklist

The following is a **proposed gate** for a future release candidate, not a record that all checks were completed.

- [ ] Record app marketing version, build number, commit SHA, target OS range and backend revision.
- [ ] Identify which proxy implementation is actually deployed (local process limiter vs shared-quota preview).
- [ ] Run XCTest; preserve result bundle, test counts and failures.
- [ ] Execute P0 scenarios on supported iOS paths, including permission and slow-start recovery.
- [ ] Verify alert delivery and permission changes on a physical device.
- [ ] Validate search, reverse geocoding and provider degradation with controlled fixtures.
- [ ] Verify both languages, source links, content attribution and the distinction between heuristic estimate and observation records.
- [ ] Document known issues, acceptance decisions and any remaining risk.
- [ ] Preserve TestFlight/App Store distribution evidence for the **specific build** being claimed.

## 7. Evidence limits

**Established by source inspection:** scoring and notification policy implementation, location/map flow, catalog rules, proxy control logic and presence of XCTest source files.

**Not established by the audit:** executed or passing tests, completed UAT, measured performance/cost savings, production Redis quota, exact public availability of the audited 2.0 build or scientific accuracy.

The distinction protects the credibility of both the product portfolio and future interview discussion.

---

[Return to case study](../CASE_STUDY.md) · [Read acceptance criteria](REQUIREMENTS_2_0.md)
