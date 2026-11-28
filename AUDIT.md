# ClearSkies Engineering Audit & Upgrade Notes

## Evaluation baseline supplied by the project owner

| Dimension | Score |
|---|---:|
| Code Quality | 86 |
| Security | 98 |
| Efficiency | 100 |
| Testing | 96 |
| Accessibility | 98 |
| Problem Statement Alignment | 100 |
| Overall | 95.92 / 100 |

The official PromptWars scoring rubric and evaluator implementation were not included in the ZIP. These scores are treated as user-provided baseline results, not independently verified.

## Source audit

| Area | Current status observed | Weakness / risk | Improvement in this release | Priority |
|---|---|---|---|---|
| Architecture | Small Node.js HTTP server, static ES-module frontend, separate calculation modules | No framework/build pipeline; browser and server calculation modules are separate copies | Preserved lightweight architecture; added syntax checks for all browser modules | Medium |
| AQI logic | CPCB-breakpoint indicator based on Open-Meteo CAMS model values | Not official station AQI; source and averaging caveats are essential | Existing caveats retained; no live readings fabricated | High |
| Carbon calculations | Tailpipe CO2 scenario calculator with documented factors and occupancy inputs | Does not represent lifecycle CO2e, measured emissions or city-wide footprint | Added a linked isometric scenario map and explicit current-vs-alternative monthly CO2 analysis | High |
| Spatial visualisation | No spatial emissions map existed | Risk of implying real geospatial data where none exists | Added an explicitly schematic, not-to-scale 3D-style map; does not invent streets or neighbourhood hotspots | High |
| Recommendations | Deterministic rules plus optional Gemini | AI output is generative and not a substitute for verified live data | Existing local fallback retained | Medium |
| Validation | Server-side request validation and calculator bounds | Browser interactions need broader automated coverage | Added deterministic edge-case and mode-pair tests | High |
| Security | Security headers, same-origin checks, body limits, rate limits, server-side Gemini key | In-memory rate limiting is per-process; production deployment needs shared storage and TLS termination | Existing controls preserved; no secrets added | High |
| Accessibility | Semantic labels, status announcements, responsive CSS and reduced motion | Manual assistive-technology testing is not automated | New visualization uses a text analysis panel and accessible description | Medium |
| Testing | Node test runner, integration test and smoke test | No browser automation / real-device validation | Added scenario coverage and static integration assertions; full browser E2E remains future work | High |
| Documentation | Detailed README and methodology notes | New visualization semantics must be explicit | Added map scope and limitations to README | Medium |

## New feature: Isometric Carbon Footprint Scenario Map

The Impact section now includes a CSS-rendered isometric city scene. It updates from the transport calculator and shows:
- Estimated monthly tailpipe CO2 for the current routine.
- Estimated monthly tailpipe CO2 for the selected alternative.
- Difference between the scenarios.
- A relative visual meter and a short interpretation.

**Important scope boundary:** this is a conceptual 3D-style scenario map, not a real geospatial map. It does not show real roads, traffic, neighbourhood emissions, pollution plumes, ambient AQI, or inhaled dose. Real geospatial footprint analysis would require validated route geometry, location consent, spatially resolved emissions/activity data, and a map/3D rendering data source.

## Verification

- `npm test`: 59 passed, 0 failed.
- `npm run check`: passed; server, core modules and browser ES modules parse successfully.
- `npm run smoke`: passed; local health endpoint returned `ok: true`.
- No `build` script exists in this project.
- No runtime npm dependencies are declared; `npm install` is not needed for this release.
- Gemini was not configured during local smoke testing; deterministic fallback mode was verified.

## Remaining work before a production-grade geospatial release

1. Add browser end-to-end tests (Playwright or equivalent) for form submission and map updates.
2. If a true geographic 3D map is required, add a selected map provider, validated route geometry, privacy/consent flow and a defensible spatial emissions model.
3. Replace in-memory rate limiting and cache with shared infrastructure for multi-instance deployments.
4. Perform manual keyboard, screen-reader, contrast and mobile-device testing.
5. Independently validate emission factors against current authoritative sources and publish factor versioning.
