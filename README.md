<div align="center">

# pricing-lab

### A simulated marketplace with a known true effect, for measuring when pricing-experiment analyses go wrong and what repairs them.

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status: Phases 1–6 measured](https://img.shields.io/badge/status-phases%201%E2%80%936%20measured-16a34a.svg)](BUILD_PLAN.md)
[![CI](https://github.com/sandroama/pricing-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/sandroama/pricing-lab/actions/workflows/ci.yml)
[![Demo: Streamlit](https://img.shields.io/badge/demo-Streamlit-ff4b4b.svg)](dashboard/app.py)
[![Code style: ruff](https://img.shields.io/badge/code%20style-ruff-000000.svg)](https://docs.astral.sh/ruff/)

[**Build plan**](BUILD_PLAN.md) · [**Research questions**](docs/research_questions.md) · [**Architecture**](docs/architecture.md) · [**Evaluation report**](docs/EVALUATION_REPORT.md) · [**Next steps**](NEXT_STEPS.md) · [**Usage**](docs/USAGE.md) · [**API**](docs/API.md)

</div>

---

## Headline results

Pricing-Lab is a simulated two-sided marketplace (8 zones, 672 hourly buckets, 5,376 cells per run) whose true treatment effect is known by construction, so every bias figure below is measured against that truth. Phases 1 to 5 are synthetic: the results describe this simulator, not any real marketplace. Phase 6 uses public Citi Bike trip data.

**Spillover, 50 seeds (500 to 549), synthetic.** The quantity measured is the mean signed bias of each estimator as a percentage of the true revenue effect, with a 95% t interval across seeds.

| Spillover strength | Naive A/B mean bias | Switchback mean bias |
|---|---:|---:|
| 0.00 (none) | −0.2% [−6.3, +5.9] | −0.4% [−1.1, +0.4] |
| 0.70 (heavy) | **−67.1%** [−73.3, −61.0] | **−0.4%** [−1.1, +0.4] |

> True effect = **71.87** revenue per cell (paired potential-outcome difference under common random numbers, Monte Carlo error about 0.12). With no spillover, naive A/B difference-in-means is unbiased; at heavy spillover it under-estimates the effect by 67.1% on average. The switchback design (whole platform flipped every 24 hours) has a mean signed bias of −0.4% and a mean absolute error of 2.1% per seed. Its estimate is the same at every spillover level because all zones share one price inside a block, so the spillover term is zero by construction; this is a property of the simulator, not a general guarantee. The single-seed table in [`docs/results/phase2_switchback_vs_naive.json`](docs/results/phase2_switchback_vs_naive.json) (`seed=42`, `make phase1 && make phase2`) is one draw from this distribution, and its larger percentages should not be read as typical.

**Phases 4–6 extend the same lab to continuous prices, heterogeneous segments, and real data:**

| Phase | Setting | Measured headline | Raw results |
|---|---|---|---|
| **4 — Double ML** | Continuous price confounded by zone × hour (synthetic, 20 replicates) | Naive OLS gets the elasticity **sign wrong in 20/20 replicates** (mean bias +3.31); cross-fitted `LinearDML` mean bias **−0.003**, RMSE 0.027. OLS with the same hour and zone controls does equally well (a tie, not a DML win) | [`phase4_dml.json`](docs/results/phase4_dml.json) |
| **5 — heterogeneous pricing** | Per-zone elasticity (`CausalForestDML`) → bounded revenue optimizer (synthetic, 20 replicates) | Segment-specific pricing recovers **+5.8% revenue** [95% CI +4.3%, +7.3%] over the best uniform price, against a +6.0% oracle ceiling | [`phase5_hetero.json`](docs/results/phase5_hetero.json) |
| **6 — real data** | 115,201 Citi Bike trips (JC, Sep 2024), walk-forward naive vs adjusted | Estimators **disagree by 0.53 min** (naive −1.61 vs adjusted −2.14 on e-bike trip duration), explained by rider composition. The adjusted number is an association, not a causal effect | [`phase6_realdata.json`](docs/results/phase6_realdata.json) |

*Pure-CPU study. Phases 1–5 are synthetic; Phase 6 is real public data. The Phase 4–6 numbers trace to per-replicate JSON under [`docs/results/`](docs/results/); the 50-seed spillover sweep and the 50-seed DML-vs-OLS comparison are not yet committed to this repository.*

### Why causal inference

Every other skill in this portfolio — model training, serving, quantization —
answers "*what does the data say?*". Pricing decisions need "*what happens if
we intervene?*", and that question breaks the default tools: in this simulator naive A/B
under-estimates the effect by 67% on average under heavy spillover (50 seeds), naive OLS points the demand curve the wrong
way under confounded pricing (Phase 4), and on real Citi Bike data the
walk-forward adjusted estimate comes out a third larger than the naive group
comparison (Phase 6). The lab
shows each failure and a repair (switchback designs, adjustment for
confounders, heterogeneous effects feeding a constrained optimizer), with
ground truth held by construction so every bias claim is measured.

---

## Quickstart (30 seconds)

```bash
git clone https://github.com/sandroama/pricing-lab.git && cd pricing-lab
python3.12 -m venv .venv && source .venv/bin/activate
make install-dev
make smoke      # ≤2s end-to-end: runs Phase 1 + Phase 2, asserts switchback beats naive
make test       # fast tests (estimators, reproducibility, phases 4–6, dashboard, RI)
```

Reproduce the headline table, then explore interactively:

```bash
make phase1     # writes docs/results/phase1_naive_ab.{json,md}
make phase2     # writes docs/results/phase2_switchback_vs_naive.{json,md}
make phase2-adjusted  # clustered regression-adjustment precision audit
pip install -e ".[causal]"   # EconML — needed for phases 4–5 only
make phase4     # OLS vs Double ML elasticity → docs/results/phase4_dml.{json,md}
make phase5     # segment pricing optimizer → docs/results/phase5_hetero.{json,md}
make phase6     # Citi Bike real data → docs/results/phase6_realdata.{json,md}
make ui         # Streamlit demo (8 tabs) on http://localhost:8501
make api        # FastAPI service + OpenAPI docs on http://localhost:8000/docs
```

---

## Streamlit dashboard

`make ui` serves eight tabs. Every number shown is either computed live from
sidebar knobs (Live demo) or read **verbatim** from the committed
[`docs/results/*.json`](docs/results/) — the phase tabs do no recomputation:

| Tab | Reads | Shows |
|---|---|---|
| **Live demo** | — (computes live) | Naive vs switchback head-to-head on your own knobs |
| **Phase-2 sweep** | `phase2_switchback_vs_naive.json` | Bias vs spillover strength, per-estimator lines |
| **Phase 2b — precision** | `phase2_regression_adjusted.json` | Cluster-aware SE, RMSE, coverage, and the measured negative precision result |
| **Phase 4 — Double ML** | `phase4_dml.json` | Per-replicate OLS-vs-DML bias strip plot + bias summary table |
| **Phase 5 — segment pricing** | `phase5_hetero.json` | Per-replicate uplift distribution vs oracle + policy comparison |
| **Phase 6 — real data** | `phase6_realdata.json` | Naive vs walk-forward fold estimates (±1.96·SE CIs) + composition diagnostics |
| **Methodology / About** | — | Design prose, honest caveats, project context |

If a results JSON is absent (fresh clone before running the phase scripts),
the tab degrades to a friendly empty state pointing at the right `make`
target. To refresh a README/Space screenshot: `make ui`, open
`http://localhost:8501`, select the tab, and capture the browser window.

---

## Pipeline

```mermaid
flowchart TD
    CFG["MarketplaceConfig<br/>spillover_strength · n_zones · n_time_buckets<br/>elasticity band · diurnal · capacity · seed=42"]

    CFG --> SIM["MarketplaceSimulator<br/>(synthetic two-sided DGP)<br/>heterogeneous elasticity · diurnal demand<br/>spillover · capacity caps · log-normal noise"]

    SIM -->|"design = ab_random<br/>per-cell T/C coin flip"| ABLOG["A/B random log<br/>n_zones × n_time_buckets cells"]
    SIM -->|"design = switchback<br/>balanced T/C/T/C blocks"| SBLOG["Switchback log<br/>uniform price per time block"]

    ABLOG --> NAIVE["naive_ab_ate<br/>difference-in-means"]
    SBLOG --> SB["switchback_ate<br/>Hájek + block-clustered SE"]

    SIM -.->|"spillover_strength = 0<br/>Monte-Carlo truth"| TRUE["true_ate_revenue<br/>= 71.87"]

    NAIVE --> CMP["EstimatorComparison<br/>point · bias · bias% · 95% CI · covers_truth"]
    SB --> CMP
    TRUE --> CMP

    CMP --> OUT["docs/results/*.{json,md}<br/>phase1 · phase2 sweeps"]
    OUT --> UI["Streamlit demo / FastAPI service<br/>(reuse run_phase2_switchback_vs_naive)"]

    classDef biased fill:#fee2e2,stroke:#b91c1c,color:#111
    classDef unbiased fill:#dcfce7,stroke:#15803d,color:#111
    class NAIVE biased
    class SB,TRUE unbiased
```

The DGP is *the lab*. Its knobs (`spillover_strength`, `n_zones`, `switchback_block_hours`) set the experimental conditions; the two estimators are pure functions on a `DataFrame` and never see what generated it. See [`docs/architecture.md`](docs/architecture.md) for the spillover-mechanism and bias-vs-spillover diagrams.

---

## What this project claims

> **Headline (synthetic, 4-week horizon, 8 zones, 5,376 cells, 50 seeds):**
> naive A/B difference-in-means is unbiased without spillover (mean bias −0.2%)
> and under-estimates the true revenue effect by 67.1% on average at heavy
> spillover (0.70). The 24-hour switchback design has a mean signed bias of
> −0.4% (mean absolute error 2.1% per seed) at every spillover level, which
> holds by construction in this simulator.

The reasoning: in a two-sided marketplace with network effects, raising price
in zone A leaks demand into nearby zone B. SUTVA — the assumption underlying
naive A/B — is violated by construction. Switchback designs flip the *whole
platform* on a time-block schedule, so spillover happens *within* a treatment
cell and is captured by the estimator instead of biasing it.

---

## Three research questions

- **RQ-P1.** Does the magnitude of naive A/B bias on revenue scale predictably
  with spillover strength on the simulated marketplace? → **Yes**: from −0.2% with no spillover to −67.1% at 0.70 (50 seeds).
- **RQ-P2.** Does switchback Hájek bring the bias below 10% across the
  spillover-strength sweep? → **Yes**: mean signed bias −0.4% over 50 seeds (mean absolute error 2.1%).
- **RQ-P3.** What happens to switchback bias as the time-block size shrinks
  toward 1 hour (per-hour switching) — does it collapse back to naive A/B? →
  **Measured (Phase 3): hypothesis falsified.** The curve is *non-monotone* — a
  diurnal-aliasing failure at `block_hours=4` (359% bias in a single-seed sweep; over 50 seeds, RMSE 261 and 0% interval coverage), not a graceful collapse
  ([`phase3_block_size.md`](docs/results/phase3_block_size.md)).

See [`docs/research_questions.md`](docs/research_questions.md) for the full questions.

---

## Why switchback works here (and the honest caveat)

- **SUTVA holds across blocks.** A treatment block has uniform price across all
  zones, so no within-block spillover can leak between treatment and control.
- **Daily blocks eliminate diurnal aliasing.** A 24-hour block spans an integer
  number of diurnal cycles, so block-mean revenue isn't biased by which hours
  fell in the block.
- **Balanced alternation** (`T C T C ...` with a randomized start) guarantees
  equal exposure across days of the week, eliminating day-of-week confounding.

**Caveat (published, not hidden):** the Hájek estimator clusters at the block
level. With 4 weeks of data and 24-hour blocks, that's only 28 blocks — so the
estimator is **unbiased but underpowered** (SE ≈ 2.0 on a true effect of 71.87). A
real deployment would want 8+ weeks or a regression-adjusted estimator that
exploits the larger cell-level sample. Full discussion in the
[**evaluation report**](docs/EVALUATION_REPORT.md).

---

## What's inside

```
pricing-lab/
├── src/pricelab/
│   ├── simulation/marketplace.py    # synthetic DGP — heterogeneous elasticity,
│   │                                #   spillover, capacity, diurnal demand
│   ├── estimators/ate.py            # naive A/B (diff-in-means) + switchback Hájek
│   ├── estimators/dml.py            # naive OLS vs LinearDML/CausalForestDML elasticity
│   ├── evaluation/compare.py        # Phase-1 / Phase-2 head-to-head harness
│   ├── realdata.py                  # Citi Bike walk-forward naive-vs-adjusted (Phase 6)
│   └── api/main.py                  # FastAPI service
├── dashboard/app.py                 # Streamlit demo (Live demo · Sweep · Phases 4–6 · Methodology · About)
├── hf_space/                        # Hugging Face Spaces entry point (re-exports dashboard/app.py)
├── scripts/                         # smoke + phase runners → docs/results/*.json
├── tests/                           # pytest (fast tests)
└── docs/                            # architecture · EVALUATION_REPORT · USAGE · API · DEVELOPMENT
```

**Layered design** — each layer is independently testable: (1) **Simulation** is
the DGP-as-lab; (2) **Estimators** are pure functions returning an `AteResult`
with its own analytic SE; (3) **Evaluation** holds the truth and both estimator
results in one `EstimatorComparison`; (4) **Service** is a thin FastAPI/Streamlit
wrapper over the same entry point. New estimators (DML, causal forest) are a
drop-in. Details: [`docs/architecture.md`](docs/architecture.md).

---

## Why this project exists in the portfolio

The other portfolio projects (`finops-agent`, `sceneiq`, `graphrag-citations`,
`turbokv-thesis`) are built on the identity *"efficient, grounded, multimodal AI
systems for financial and enterprise intelligence."* This project adds the
missing leg: **causal-first marketplace experimentation**.

It targets the JDs that wanted causal inference + A/B testing + uplift modeling:
**Metropolis** (centerpiece), **Amazon Robotics** (digital-twin
counterfactuals), **Spotify** (uplift in personalization), **Two Sigma**
(alt-data + walk-forward).

The angle: most pricing portfolios show "I built a forecaster." This one shows
"**I know why the forecaster's pricing recommendation is wrong**, and I have a
credible design that fixes it."

---

## Roadmap

- **Phase 3** (measured ✓, `make phase3`) — swept
  `switchback_block_hours ∈ {1, 2, 4, 8, 24}` at heavy spillover. **Finding
  overturned the hypothesis:** bias vs. block size is *non-monotone* — a diurnal
  **aliasing spike at `block_hours=4` (359% bias on one seed)** while neighbouring block
  sizes stay within ~5% of the truth. Reported honestly in
  [`docs/results/phase3_block_size.md`](docs/results/phase3_block_size.md); the
  practical lesson is that sub-day blocks need hour-of-day stratification, and a
  full-cycle 24h block is both unbiased and tightest-SE.
- **Phase 3b** (measured ✓, `make phase3b`) — the fix the aliasing spike calls
  for, tested as a falsifiable claim over 50 seeds. Strict-alternation 4h
  blocks: RMSE 261, **0% CI coverage**, and hour-of-day regression adjustment
  is *structurally unidentified* (treatment collinear with hour, 50/50 seeds).
  Daily-stratified randomization + hour/zone adjustment restores the daily-block
  anchor: RMSE 1.86, 94% coverage
  ([`docs/results/phase3b_stratified_switchback.md`](docs/results/phase3b_stratified_switchback.md)).
- **Phase 2c** (measured ✓, `make phase2-ri`) — randomization-inference audit of
  the clustered CIs on 100 seeds: permutation intervals and truth-null p-value
  uniformity cross-check the Welch/CR1 intervals without any variance estimator
  ([`docs/results/phase2c_randomization_inference.md`](docs/results/phase2c_randomization_inference.md)).
- **Phase 4** (measured ✓, `make phase4`) — continuous-price DGP with
  zone × hour confounded pricing. Naive OLS estimated a **positive** elasticity
  in 20/20 replicates (mean bias +3.31); cross-fitted `EconML.LinearDML` mean
  bias −0.003, RMSE 0.027
  ([`docs/results/phase4_dml.md`](docs/results/phase4_dml.md)).
- **Phase 5** (measured ✓, `make phase5`) — `CausalForestDML` per-zone
  elasticities → bounded scipy revenue optimizer. Segment-specific pricing
  +5.8% revenue [CI +4.3%, +7.3%] vs best uniform, against a +6.0% oracle ceiling
  ([`docs/results/phase5_hetero.md`](docs/results/phase5_hetero.md)).
- **Phase 6** (measured ✓, `make phase6`) — real Citi Bike data (JC, Sep 2024,
  115k trips), walk-forward naive vs adjusted on the e-bike duration effect:
  estimators disagree by 0.53 min, explained by member/casual composition. No
  price in the public feed → no elasticity claimed
  ([`docs/results/phase6_realdata.md`](docs/results/phase6_realdata.md)).

See [BUILD_PLAN.md](BUILD_PLAN.md) for week-by-week milestones and
[NEXT_STEPS.md](NEXT_STEPS.md) for the exact next-milestone runbook.

---

## License

MIT (this repo). **Third-party data:** Phase 6 uses public Citi Bike trip data (downloaded separately, never committed), subject to the [NYC Bike Share data use policy](https://citibikenyc.com/data-sharing-policy). All pip dependencies keep their own licenses.
