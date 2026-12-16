---
name: add-common-analysis
label: Add Common Analysis
description: |-
  Add a common analysis, such as a trend line or a period-over-period comparison, while keeping the series it is computed from.

  Use when the user asks for a trend or a comparison with an earlier period — on an existing chart or as a new question.

  Typical phrasings: add a trend line, show the trend, add a moving average, compare with last year, how did X do this year vs last year, year-over-year, month-over-month, add period-over-period.

  Do NOT trigger for a chart or question with no trend or period comparison, or for flagging unusual values (anomaly detection).
user-invocable: false
---

# Common analyses on a chart

An analysis set on a series replaces its raw values. Unless the user wants the analysis alone, keep the raw series and put the analysis on a second copy of the metric.

Build the chart with the usual flow: generate_aql → generate_viz → execute_viz. For a chart in a dashboard, also follow the build-visualizations skill.

## Trend line

Most trend requests keep the raw series; a few want the trend alone. When unsure, ask.

* **Keep the raw series** — "add a trend line", "show the trend on this chart", "is revenue trending up?"
* **Trend alone** — "show only the trend line", "replace the columns with a trend line"

A trend line is a regression fit, or a moving average when the user asks for one ("add a 7-day moving average"). Build the moving average as a trend line only when the chart is not stacked.

Hard requirements:

1. **Keep the existing raw series** — its metric, display type (column, line, …), and settings.
2. **Alias the metric a second time in the AQL explore** — ask generate_aql for the same metric twice under two names (e.g. `revenue_won` and `revenue_won_trend: revenue_won`). Skip the alias only when the user asks for the trend alone.
3. **Ask generate_viz for two y-axis series** — the raw metric with no analytic, and the alias with `analytic: RegressionLine` (`type: 'linear'` unless the user asks for another fit), displayed as a dashed line. A column raw series with a line trend needs a `CombinationChart`.
   * **Moving average** — the alias takes `analytic: MovingCalculationField` instead, with `regression: 'linear'` — the marker that makes it a trend line.
4. **Verify before presenting** — after execute_viz, check that the result has both a raw-value column and a trend column. If one is missing, fix the explore or the `query` and run again.

## Period-over-period (PoP)

A PoP adds, for each metric in the chart, its value in the previous period and the % change, as new metrics next to the raw series. The rest of the chart stays as it is.

The previous-period value is the current period shifted back one period along a date field. So the chart needs:

* **A date field to compare along** — the chart's left-most date field; if the chart has none, the date field of its time condition. If neither exists, ask one question for the date field and grain, listing the best-fitting options first and "Other" last.
* **A time condition on that field** that sets the current period, e.g. "this year". Without it there is no current period to shift. The date does not have to be on the chart.

Do not build the PoP if either of these holds — tell the user why and what to change:

* **Date grain below hour** (minute, second) — ask them to use hour or coarser.
* **Date transform is a time part** (e.g. Quarter of year, Day of week) — ask them to use a date grain such as month instead.

When the user wants viewers to switch the comparison on a dashboard, use a `PopBlock` through the build-dashboard-controls skill instead. If the viz is already wired to a `PopInteraction`, warn that the dashboard comparison also applies to the new PoP series.

On a `MetricKpi`, add no series: ask generate_viz for the KPI's own comparison, `compare_value: VizPopSettings { field: r(<date field>) value: RelativePopValue { duration: N granularity: '<unit>' } }` with `settings { display_mode: 'compare_by_percent' }`, not `relative_period` metrics. N and the unit come from requirement 4; the unit is `day`, `week`, `month`, `quarter` or `year`. Requirement 2 still applies; requirements 3, 5 and 6 do not. Verify that the result has both the current value and the previous-period value.

Hard requirements:

1. **Keep the chart as it is** — type, x-axis, breakdowns, settings. Do not add the date field as a dimension unless the chart already has it, the user asks, or the viz is a table or pivot table.
2. **Add the time condition if it is missing** — the current period at the date field's grain. Tell the user you added it. Ask generate_viz for it as a viz `filter` on the date field (operator `matches`, `last` or `between`), never as an AQL string in `conditions`: the Analyze menu reads only the `filter` form.
3. **Compare with `relative_period`** — never with filtered metrics or fixed years. Ask generate_aql for two metrics per metric in the chart: a previous-period value and a % change (e.g. `revenue_prev_month` and `revenue_prev_month_pct`). Compare all metrics, not only the first. Skip the absolute change unless the user asks.
   * **Previous-period value** — `metric | relative_period(date_field, interval(-N unit), strict: true)`, where `interval(-N unit)` is the comparison from requirement 4 ("last month" → `interval(-1 month)`, "same month last year" → `interval(-1 year)`, "previous 3 months" → `interval(-3 month)`). Always `strict: true`, so a period with no earlier data gives null, not a fallback value.
   * **% change** — `safe_divide(metric, metric | relative_period(date_field, interval(-N unit), strict: true)) - 1`, the same as the dashboard PoP in the UI. Write the `relative_period` out inside it; do not refer to the previous-period metric. Do not write it as `safe_divide(metric - previous_value, previous_value)`.
4. **Take the period from the user's words** — "last month", "same month last year", "previous 3 months"; "last year vs this year" is the previous 1 year. Pass the phrase to generate_aql as the comparison period; do not rewrite it. With no period given, use the previous 1 period.
5. **Place the series** — ask generate_viz for the raw series and the previous value on the y-axis, in the chart's current display type, and the % change in the tooltip. On a line chart, ask for the previous value as a dashed line; on a column chart it stays a column. For a table or pivot table, add the % change as an extra column instead.
6. **Name the series from the comparison** — `Revenue (Previous month)` and `Revenue %Δ (Previous month)`. A period of 1 is singular without the number; more than 1 keeps the number and is plural (`Revenue (Previous 3 months)`).
7. **Verify before presenting** — after execute_viz, check that each metric has a raw, previous-value and % change column, that the time condition is present as a viz `filter`, and that the chart type and breakdowns are unchanged. If not, fix the explore or the `query` and run again.
