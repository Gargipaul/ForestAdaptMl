# Coalition ABM — Escaping a Coordination Trap (Simple Model)

**Goal.** Show how a combined policy mix can push cooperation over a threshold (tipping point) and sustain it.

![Simple ABM: baseline vs policy mix](figures/simple_abm_policy_mix_annotated_300.png)

**Figure.** Dashed line = threshold (0.55). Baseline remains near zero. A policy mix tips the system around ~**step 46** and then sustains cooperation above the threshold (mean ≈ **0.50**, final ≈ **0.51**).

**Robustness.** Tipped in **100%** of runs (n=20); **average time-to-tip ≈ 79.1 steps**.

**Sustained level.** Post-tip mean ≈ **0.575**; last-50-steps mean ≈ **0.574**.
---

## Parameters (exact)
```json
{
  "model": "simple_abm",
  "N": 80,
  "steps": 200,
  "threshold": 0.55,
  "keystone_frac": 0.28821010166335215,
  "keystone_subsidy": 0.5413074694078951,
  "diplomacy_step": 50,
  "diplomacy_db": 0.3506596317568036,
  "diplomacy_dc": 0.32048706708388575,
  "cost": 0.4443156963830889,
  "side_payment": 0.05875933980732356,
  "beta": 10.0
}
```

## Files
- `figures/simple_abm_policy_mix_annotated_300.png` (and `.svg`)
- `results/simple_abm_baseline_vs_policy_mix.csv`
- `results/simple_abm_summary_metrics.csv` / `.json`
- `results/simple_abm_robustness.csv`
- `results/simple_abm_robustness_summary.csv` / `.json`
- `results/simple_abm_run_config.json`

## Notes
- Toy ABM (no network). Tipping arises because benefits jump after the coalition crosses the threshold (0.55).

  ## Run locally
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook

