# Walmart Weekly Sales Forecast

Resume project for Matthew Canfield (managerial economics, UC Davis). A single Quarto report in R that forecasts weekly sales for 45 Walmart stores and shows how the choice of validation method changes the error estimate. Repo: `tenacioustuna22/walmart-sales-forecast` (private until the README and prose are done).

## Layout

- `walmart_forecast.qmd` — the report. All live work happens here.
- `walmart_forecast.html` — rendered output (`embed-resources: true`). Regenerate it; never hand-edit it.
- `data/Walmart_Sales.csv` — Kaggle "Walmart Sales" data, 45 stores, Feb 2010 – Oct 2012. Read-only.
- `archive/` — the original five iteration files. Historical record only; do not edit or "fix" them.

## Render

From the repo root on Windows:

```
quarto render walmart_forecast.qmd
```

Report numbers only from a successful render of the current file. Never quote a figure from memory, an older render, or a table that is not in the report.

## Methodology rules (do not break these)

- Splits are on **dates, not rows**. No week may appear on both sides of a split.
- `test` (last 15% of weeks) is **sealed**: it is used only after selection, never to choose a model or tune anything.
- All three schemes (random 5-fold cross-validation (CV), temporal split, rolling-origin CV) evaluate the **same `candidates` list**: the seasonal-naive benchmark plus 8 linear models. Add or remove a model only in that one tribble.
- Scoring starts at `first_scored` (week 53) for every scheme, because `Lag52` and the benchmark need a year of history. Training uses all history available.
- Log models are back-transformed with Duan's smearing factor inside `predict_sales()`.
- Do not pick or drop formulas to make the leakage gap or the improvement over the benchmark look bigger.
- The sealed test window (Jun – Oct 2012) contains no late-November/December weeks. Any claim about test error must carry that caveat.
- If a change makes the final model lose to the seasonal-naive benchmark, say so plainly; do not paper over it.

## Code style

- tidyverse, native pipe `|>`, 2-space indent.
- Every chunk gets a `#| label:`; figures get `fig-` labels and a `#| fig-cap:`.
- Plots: `theme_minimal()`, dollar axes via `scales::label_dollar()`. Tables: `knitr::kable()`.
- Reuse the shared functions (`fit_model`, `predict_sales`, `forecast_sales`, `score`, `show_results`) instead of writing new versions per section.
- Equations in the report use LaTeX display math (`$$ ... $$`).

## Status and remaining work

Analysis is finished. Model 6 (`Store * Lag52 + Lag52:Elastic_Flag`) is rolling origin's pick.

1. **Session 4 — prose.** Fill the `<!-- SESSION 4: ... -->` placeholders (Introduction, Exploration, Attempts 1–3, "Why the validation estimates disagree", Conclusion). Follow each placeholder's instruction, pull every number from the rendered tables, and delete the comment once the section is written. Attempt 2 should mention in one sentence that the earlier version split by rows and picked the model on training error.
2. **Session 5 — README.md.** Question, data, method, headline result, one key chart, how to render. Confirm the Kaggle dataset's license before the repo goes public with the CSV.
3. Make the repo public.

Target resume bullet: "Built weekly sales forecasts for 45 Walmart stores in R; showed random cross-validation understated error by X% versus rolling-origin validation; final model beat a seasonal baseline by Y%." Fill X and Y only from the rendered report.

## How to work with Matthew

- Be direct and honest. Flag analytical problems even when they are inconvenient; no reassurance.
- Spell out every abbreviation or acronym on first use.
- Use formal math notation, not plain-text equations.
- Keep scope tight. Do not add models, features, or sections he did not ask for.
- He is new to Git. Explain Git commands briefly when suggesting them, and **do not commit, push, or rewrite history without asking.**
- If `walmart_forecast.qmd` may be open in RStudio, tell him before editing: unsaved RStudio edits will overwrite yours (or yours will be lost). He should close the tab without saving, let you edit, then reopen.