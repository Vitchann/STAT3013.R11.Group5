# Error analysis, temporal tuning and median blending

Exploratory Train-only follow-up. Outer periods were inspected before this experiment.

| Model | Pooled MAE (days) | Difference vs median |
|---|---:|---:|
| MedianBaseline | 6.40340 | +0.00000 |
| CatBoost_blend | 6.40340 | +0.00000 |
| CatBoost_tuned | 6.44560 | +0.04221 |
| LightGBM_blend | 6.44772 | +0.04432 |
| LightGBM_tuned | 6.55817 | +0.15477 |
| LightGBM_original | 6.67773 | +0.27433 |
| CatBoost_original | 6.86012 | +0.45672 |

Blend weights and candidates were selected inside the outer fit samples; alpha 0 means the baseline was selected.
Intervals are pointwise and condition on fitted predictions. They do not undo prior inspection or include model-search uncertainty.
The baseline, raw tuned models and blended policies must be compared separately; improvement over an original model is not necessarily improvement over the baseline.
No Validation A/B or official Test predictions were generated. Diagnostic artifacts do not replace the frozen demo models.
