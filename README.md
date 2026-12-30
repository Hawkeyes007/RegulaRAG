# RegulaRAG
### Evidence-first regulatory intelligence · v1.1.0

A version-aware retrieval and research workspace for the EU AI Act. RegulaRAG combines hierarchical document ingestion, hybrid retrieval, explicit legal-reference graphs, bounded agentic tool selection and independently checked source excerpts. Built as an AI engineering portfolio project with reproducible experiments rather than a chatbot accuracy claim.

> Research prototype, not legal advice. The corpus contains two pinned snapshots, not a live current-law service. Source verification means exact quote/offset/version integrity, not legal entailment, relevance or completeness.

**[Live application](https://regularag.onrender.com)** · [API documentation](https://regularag.onrender.com/docs) · [Download full source archive](RegulaRAG_v1.1.0.zip) · [Release and live QA](RegulaRAG_v1.1_Live_QA.md)

## Interface preview (actual hosted v1.1.0)

![Research assistant](research-dashboard.jpg)

![Legal explorer comparison](legal-diff.jpg)

![Evaluation lab](evaluation-dashboard.jpg)

## Run locally

Download and extract `RegulaRAG_v1.1.0.zip` first. The archive is the complete, reproducible source tree (649 files). Python 3.12 is the tested deployment runtime. From the extracted `RegulaRAG` folder:

```bash
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell (instead of the preceding command):
# .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-deploy.txt
python -m pip install --no-deps -e .
python -m uvicorn regularag.portfolio:app --host 127.0.0.1 --port 8000
```

Open **http://127.0.0.1:8000** in a browser. API documentation: **http://127.0.0.1:8000/docs**. Alternatively use `bash run.sh` or `powershell -ExecutionPolicy Bypass -File run.ps1` (the bypass applies to that process only). Package installation requires internet access once; querying uses the included sources and local CPU, no keys or model downloads.

Docker (Docker engine must be installed):

```bash
docker build -t regularag:1.1.0 .
docker run --rm -p 127.0.0.1:8000:8000 regularag:1.1.0
```

The Dockerfile uses a non-root runtime. Render successfully built the equivalent checksum-pinned archive deployment using `Dockerfile.release`.

## Application
- **Research assistant:** choose a pinned snapshot, ask a question, inspect exact excerpts and their trusted source links, offsets, version and actual retrieval trace. The default is L0 (K0). L1 and L2 are experimental corrective policies.
- **Legal explorer:** browse articles, annexes and available recitals; inspect canonical text and incoming/outgoing explicit textual references; compare provisions across snapshots. Graph edges are references, not semantic relations.
- **Evaluation lab:** complete measured CPU/GPU configurations, provenance, both split metrics, case-level outcomes; no fabricated demo scores or claims about a blind test set.
- **API:** typed inputs, bounded execution, fail-closed verification, structured responses, source/catalog/comparison endpoints, health and aggregate in-process metrics. No query text logged by the application; access log paths and metadata still exist. Public demo serving uses bounded admission and an additional configurable rate limit.

## Pipeline

```mermaid
flowchart TD
  A[Official pinned Formex and XHTML] --> B[Normalized version-specific sections and units]
  B --> C[Hybrid lexical and LSA indexes]
  B --> D[Explicit reference graph]
  Q[Question + snapshot] --> E[Locator preflight]
  E -->|Missing locator| X[Abstain]
  E --> F[Rule planner / experimental Qwen planner]
  F --> C
  F --> D
  C --> G[Bounded evidence inspection and recovery]
  D --> G
  G --> H[Calibrated abstention gate]
  H -->|Insufficient| X
  H --> I[Canonical evidence-ID selection]
  I --> J[Exact source and locator verification]
  J -->|Fail| X
  J --> K[Verified excerpts and trace]
  J -->|No anchor: opt-in L1/L2| L[Bounded corrective repair]
  L --> J
```

The default uses the validated rule planner, not an LLM. Qwen2.5-3B-Instruct was separately measured for constrained initial tool selection, BGE-small for embeddings and BGE-reranker-v2-m3 for cross-encoder reranking. All three are real pinned pretrained-model experiments, not required for the portfolio app. Live model-enabled research CLI remains in `regularag.agentic_v061_service` (explicit pinned model paths and matching calibration/device required).

## Evidence and evaluation

80 frozen questions, 40 paired groups spanning both snapshots, 20 development / 60 comparison-test (53 answerable, 7 unanswerable on test). Benchmark evidence and corpus hash unchanged across the final release. All configurations use quoted source evidence, not free-form legal conclusions.

| Configuration | Complete cited evidence | Abstention F1 | Answerable coverage | False accepts |
|---|---:|---:|---:|---:|
| J2 v0.6.0 | 54.72% | 50.00% | 79.25% | 1 |
| K0 / L0 default | 54.72% | 51.85% | 75.47% | 0 |
| K1 Qwen (GPU) | 52.83% | 57.14% | 84.91% | 1 |
| K2 N3 (GPU) | 52.83% | 57.14% | 84.91% | 1 |
| K3 Qwen + N3 (GPU) | 50.94% | 54.55% | 83.02% | 1 |
| K4 N4 (GPU) | 52.83% | 54.55% | 83.02% | 1 |
| K5 Qwen + N4 (GPU) | 50.94% | 50.00% | 79.25% | 1 |
| L1 in-context repair | 54.72% | 51.85% | 75.47% | 0 |
| L2 graph-backed repair | 54.72% | 56.00% | 79.25% | 0 |

All six GPU-run configurations and all three local release variants had zero invalid or wrong-version citations on the benchmark. This does not imply perfect evidence relevance. K0 and L0 selected using development metrics; L2 recovered two answerable refusals but no new complete evidence and did not win development selection. No claimed significant improvement or generalizability. GPU timings are staged search times, not end-to-end live agent latency. L0–L2 share fresh local retrieval per question. CPU and GPU results kept separately.

## Reproduce

From the extracted project root with `.[api,advanced,test]` installed:

```bash
python -m unittest discover -s tests -v
python -m regularag.benchmark validate
python -m regularag.audit_colab --root reports/v0.6.1/colab/gpu_results --out /tmp/regularag-gpu-audit
python -m regularag.final_experiments --out /tmp/regularag-final-new-run
```

Use a new empty/nonexistent directory for final experiments. Historical report trees and pretrained model provenance retained for reproducibility. The raw Colab traces are included; audit verifies the cohort, pinned receipt hashes, exact passages, source claim integrity and recomputes comparison metrics. It is not a GPU rerun. The model weights themselves are not bundled.

Source snapshots are EUR-Lex CELEX 32024R1689 (2024-07-12) and 02024R1689-20260727 (2026-07-27), with locked Formex/XHTML local assets and acquisition records in `data/eu_ai_act/source_lock.json`. These are pinned texts; no live update or applicability determination. See source URLs and notices in that lock and `NOTICE.md` in the archive. The benchmark annotations were assistant-curated and source-span checked, with no independent human legal review. Repeated use of the test set makes these regression/development results, not an independent final accuracy test.

## Repository map

- `regularag/portfolio.py`, `regularag/web/`: application API and frontend
- `regularag/corrective.py`, `regularag/final_experiments.py`: final corrective ablations
- `regularag/audit_colab.py`: GPU artifact audit
- `regularag/legal_ingest.py`, `regularag/legal_graph.py`, `regularag/legal_locators.py`: ingestion and legal references
- `regularag/agentic*`, `regularag/neural_models.py`: tool routing, pretrained model code
- `data/benchmark/`: locked questions and ground truth
- `reports/v0.6.1/gpu_verified/`, `reports/v1.0/corrective/`: audited and measured summaries, raw cases
- `tests/`, `.github/workflows/ci.yml`: verification and CI
- `docs/PORTFOLIO.md`, `docs/DEPLOYMENT.md`, `docs/V0.6.1_README.md`: project story, runbook, research history

## Release validation and hosting

v1.1.0 passed 207 Python tests, 240 local benchmark HTTP requests, 180 exact frozen comparison-test responses, 453 citation-offset checks, 442 provision reads and 315 comparisons. Render successfully built and deployed commit [62e9b19](https://github.com/Hawkeyes007/RegulaRAG/commit/62e9b198331b2bd22e4cb082176644f0e74de8ed) on 30 December 2026. Real-browser production checks covered all three modules, all six version/policy combinations, citation and graph navigation, all chart metrics/splits, case filters and a safe refusal. See [the final live QA report](RegulaRAG_v1.1_Live_QA.md).

The service runs on Render Free (CPU) with possible cold starts. GPU model experiments are historical, independently checked from uploaded traces, not live inference. No paid API or separate frontend service is needed. The expanded automated mobile/desktop browser regression is supplied in the archive; the unavailable local Chromium installation prevented rerunning the full script.

## Deployment boundary

The supplied Docker and Render configuration target a bounded, low-traffic public portfolio demonstration (not production legal advice). The hosting layer must provide HTTPS; the app enforces its configured origin, request body and global query rate limits. Authentication is intentionally absent for the public demo. For other use cases, add authentication, independent security assessment, and appropriate log policy. The app has an allowlisted snapshot/variant schema, bounded query length and execution, origin checks, source quote verification, simple injection-pattern refusal, CSP and serialized retrieval; these are not comprehensive adversarial guarantees. The public portfolio demonstration is live; no production certification, independent legal evaluation or security audit is claimed. See `docs/DEPLOYMENT.md`.

## v1.1.0 frontend refresh

The original v1.0.1 CPU retrieval, source corpus, evidence verification, and historical benchmark fixtures are unchanged. The frontend adds a responsive lime/graphite visual system, local optimized artwork, improved citation cards and execution trace, provision type/change-status search, bounded line-level textual diff highlighting, reference navigation, selectable evaluation chart metrics, and filterable comparison-test case records. Source text and outcomes continue to come only from the actual backend APIs.

Live demo: https://regularag.onrender.com · See [live validation](RegulaRAG_v1.1_Live_QA.md) and `reports/v1.1.0/QA.md` inside the source archive.

## Repository packaging

The full v1.1.0 source is packaged in `RegulaRAG_v1.1.0.zip`. Render verifies SHA-256 `b1712bc9555141925b9b127e949e77d28bb2eab6dfa08b268ecf9f37034c8865` before building. The previous v1.0.1 archive remains available for rollback.
