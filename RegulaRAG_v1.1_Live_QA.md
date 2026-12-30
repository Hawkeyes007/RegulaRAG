# RegulaRAG v1.1.0 — final release and live QA

Date: 30 December 2026. Hosted service: https://regularag.onrender.com
Deployed commit: 62e9b198331b2bd22e4cb082176644f0e74de8ed
Render deploy: dep-dcql838ae00c738ao6q0 (Deploy succeeded | Live).
Free CPU service; no paid plan, GPU, external LLM endpoint, or new API keys.

## Implemented
Original modern lime/graphite design, optimized 3D hero art, three responsive modules, improved source links, citation trace, textual comparison and graph, chart selectors, nine-configuration case audit and filters. No changes to the corpus, benchmark, core inference or prior measured results.

## Local regression
| Check | Result |
|---|---:|
| Python unit tests | 207/207 PASS |
| Benchmark HTTP requests across L0, L1, L2 | 240/240 PASS |
| Exact comparison-test matches to frozen preceding version | 180/180 PASS |
| Citation text spans/offsets | 453/453 PASS |
| Canonical provision reads | 442 PASS |
| Version comparisons | 315 PASS |
| Case records available | 540 PASS |
| Concurrent burst | 6 HTTP 200; 34 controlled HTTP 503; service remained ready |
| JS syntax and dependency-free frontend logic | PASS |

Original archive hash verified; all 644 inherited files retained; 649 total archive entries. Frozen source dataset and RAG code unchanged (except package release metadata). The new archive SHA-256 is b1712bc9555141925b9b127e949e77d28bb2eab6dfa08b268ecf9f37034c8865; Render's Docker build verified it, built the wheel, and pip check returned no broken requirements.

## Hosted real-browser acceptance
- Homepage, hero asset (1536px intrinsic width), status, live KPI 54.72%, two official source links: PASS.
- Article 4 (AI literacy) for all 6 snapshot × policy combinations: PASS, source verified; original snapshot 1 citation each, consolidated snapshot 3 each. Actual first L0 query on 2024 took 15.9s and first L0 on 2026 took 8.6s; subsequent warm queries returned 25–147ms backend reported latency. Free service can be slow on initial requests.
- Execution trace showed exact_source_match, recognized article-4, 1 tool call: PASS.
- Citation-to-provision navigation and Article 4 → Recital 14 reference link: PASS.
- Invalid search disables opening, Article 60a absent from original, change filter yields 38 provisions: PASS.
- Article 4 side-by-side comparison: 12 highlighted lines; off toggle removes all marks and preserves exact displayed text; on restores highlight: PASS.
- All 10 metric configurations and 6 metric/split combinations; model execution audit: PASS.
- All 9 case configurations, 60 displayed rows each; original snapshot filter 30/60, correct-refusal filter 4/60, empty search 0/60, reset 60/60: PASS.
- Missing Article 987654: abstained, no citations and zero tools: PASS.
- Browser back/forward navigation, desktop width check, Swagger API docs 1.1.0: PASS.
- Real desktop screenshot inspection on all three modules at 1348 x 926. No application-origin error observed in sampled browser logs (browser-extension metadata errors were unrelated).

## Limitations
No new GPU experiment or claim of improved legal accuracy. The unchanged repeated 80-question cohort is not a blind evaluation. Exact evidence integrity does not guarantee legal answer correctness. Free hosting has cold starts and bounded concurrent admission. The complete scripted Playwright desktop/mobile battery could not run locally because Chromium was missing and its official download was blocked. Live hosted browser checks were desktop; responsive CSS and four viewport widths are included in the unexecuted automated browser script, so mobile rendering remains unverified. Failure/retry UI is implemented but not intentionally induced on production. This is a portfolio research prototype, not a production legal advice service.

## Evidence
The screenshots in this repository were captured from the actual live Render v1.1.0 application, not from a mockup. Local artifact includes reports/v1.1.0/QA.md, tests.log, http_regression.json and expanded acceptance scripts.
