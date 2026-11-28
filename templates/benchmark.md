# Benchmark <cycle-id>

Fill the top three sections **before** measuring.

- **Task (fixed, identical for both arms):** 
- **Model:** <same for both arms>
- **Threshold to approve:** <default: no quality regression and ≥10% gain on the target metric>
- **Target metric:** quality | time | tokens | cost

## Method
How quality is scored (rubric or pass rate, written first), how time is timed, where tokens and cost figures come from.

## Results
| Metric | Baseline | With asset | Delta | Source of figure |
|---|---|---|---|---|
| Quality | | | | |
| Wall time | | | | |
| Input tokens | | | | |
| Output tokens | | | | |
| Cost (USD) | | | | |

Use `not measured` when a figure is unavailable. Never estimate.

## Verdict
`meets threshold` | `misses threshold` | `incomplete`

## Caveats
Sample size, run-to-run noise, waivers granted (who, when, why).
