# bdi-finance-insurance

Interactive finance and insurance models for **PhenoInsure / PhenomNation Thailand** (BDI Hackathon 2026). Two self-contained HTML tools, no build step, Chart.js via CDN.

## Live (GitHub Pages)

Once Pages is enabled (Settings -> Pages -> Branch: `main`, folder `/root`):

- Landing page: https://calvinkub.github.io/bdi-finance-insurance/
- Financial model: https://calvinkub.github.io/bdi-finance-insurance/financial-model.html
- Insurer ROI: https://calvinkub.github.io/bdi-finance-insurance/insurance-roi.html

## Files

| File | What it does |
|---|---|
| `index.html` | Landing page linking to both tools |
| `financial-model.html` | Adjust API fee, NHSO rate, COGS, OpEx, and scenario (Conservative / Base / Optimistic) and see when EBITDA break-even happens (Y1-Y6). Scenario switch also loads that scenario's input preset. |
| `insurance-roi.html` | Is the per-life API fee worth it for the insurer? Adjust average premium, book size, and target loss-ratio improvement. 1 loss-ratio point is derived as 1% of premium (at 16,500 THB premium = 1.65M THB per 10,000-life book). |

## Key numbers (Base Case, all THB)

- Year 6 revenue 936M, EBITDA break-even Year 4 Q1, 100M ARR milestone Year 3 Q3.
- Insurer: API fee 500/life/year = 3.03% of a 16,500 premium. 1 loss-ratio point = 1.65M THB per 10,000-life book. Break-even ~3.0 points, target 4-6 points, payoff ~1.3-2.0x.

## Honesty note

Loss-ratio improvement and EBITDA projections are **modeled / pilot-stage**, not yet realized in production. Full-fusion AUC 0.9724 is a proof-of-concept ceiling on simulated NMR distributions; the honest out-of-sample screening AUC is 0.858. Thai-cohort validation is pending KKU National Phenome Institute (NPI).

## Run locally

Open `index.html` in any browser (needs internet for the Chart.js CDN).

---

PhenoInsure / PhenomNation Thailand, BDI Hackathon 2026.
