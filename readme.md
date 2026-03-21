# Marketing Spend Justification Tool

A pre-launch planning tool for modelling marketing campaign returns. Built for retail and e-commerce, but works for any performance marketing where you can trace spend to revenue.

**[Open the tool](https://grahamjoyce.github.io/-marketing-spend-justification/)**

If you work in a business that doesn't pay for modelling tools, and most don't, you might find this useful.

---

## What it does

This models a single campaign. Plug in your funnel, product costs, and channel split, and it calculates NPV, IRR, ROMI, pROAS, LTV:CAC, payback period, and breakeven, with best/base/worst scenarios and probability weighting.

- Derives revenue from funnel inputs (impressions to clicks to carts to orders to revenue), not a guess
- Supports multiple products with different costs and margins, blended automatically by sales mix
- Breaks down contribution margin per order: COGS, shipping, returns, payment processing, fulfilment, marketplace fees
- Models blended new vs returning customer economics
- Runs three scenarios with probability-weighted outputs
- Stress-tests across spend, revenue, margin, and ramp delay
- Produces a one-page exec summary you can print to PDF
- Lets you compare up to 4 configurations of the same campaign side by side

## What it isn't

- It's not multi-campaign, it models one campaign at a time
- It's not connected to any backend, no GA4, no Shopify, no ad platforms
- It's a planning tool, not a reporting dashboard
- Nothing is saved when you close the browser
- No data leaves your machine, everything runs locally in your browser

---

## How it works

Seven tabs, following the sequence of building a budget case:

### 1. Objective

Define what the campaign is trying to achieve (plain text strategic objective), set your budget, duration, and spend profile. Set key result targets: revenue, customers, ROMI, payback, CAC, LTV:CAC.

Configure best/base/worst scenarios with revenue, ramp, and margin multipliers, each with a probability weight. The model runs all three and produces weighted averages.

Set your financial parameters (WACC, hurdle rate, opportunity cost) and category benchmarks for comparison.

### 2. Funnel & Costs

**Acquisition funnel:** impressions, CTR, landing page conversion, cart abandonment rate, AOV, orders per customer, and ramp-up time. Each step multiplies into the next. The output is your peak monthly revenue, derived from the funnel, not assumed.

**Product mix:** enter up to 10 products with unit cost, wholesale price, RRP, and % of sales. The model blends them automatically. If percentages don't sum to 100%, it warns you.

**Contribution margin waterfall:** every variable cost per order, broken out individually: shipping, returns (rate + processing cost), payment processing, marketplace fee, fulfilment, working capital. What's left is your contribution per order, and this is the margin the financial model uses throughout.

**Attribution:** incrementality rate (what % of revenue is truly incremental), attribution window (months of post-campaign revenue), decay rate and curve shape, diminishing returns factor.

**Customer economics:** new vs returning customer split, 12-month retention rates, purchase frequency, CLV horizon. The model calculates cohort-based CLV discounted at WACC.

### 3. Channels

Allocate your budget across channels with estimated ROMI and payback for each. Pre-loaded with paid social, paid search, email/CRM, content/SEO, and affiliates. Add or remove as needed.

Shows channel efficiency scores and blended customer economics (new vs returning CAC, CLV, and LTV:CAC side by side).

### 4. Financial Case

The output tab. All results, nothing to input.

- **Weighted NPV** — probability-weighted across scenarios, minus opportunity cost
- **Weighted IRR** — annualised, compared against hurdle rate
- **Weighted ROMI** — (gross profit minus spend) / spend
- **pROAS** — profit-adjusted return on ad spend (contribution profit / spend, not gross revenue)
- **LTV:CAC** — blended lifetime value / blended acquisition cost
- **Payback** — month cumulative cash flow turns positive
- **Revenue per visitor** — revenue / clicks
- **Decision scorecard** — each metric scored 0-100, overall score and recommendation (proceed / conditional / do not proceed)
- Cash flow chart with payback marker
- Breakeven analysis (minimum revenue for the case to work)
- Scenario comparison table
- Benchmark comparison

### 5. Stress Test

- ROMI sensitivity matrix (spend vs revenue)
- NPV sensitivity matrix (margin vs ramp delay)
- Scenario envelope chart (best to worst range)
- Diminishing returns curve with current spend marker
- Auto-generated risk flags

### 6. Compare

Save different campaign configurations as snapshots. With two or more, the tool compares across 10 metrics and identifies a winner. Configure a scenario, click Save Current, change your inputs, save again. Up to 4 configurations.

### 7. Present

One-page executive summary: strategic objective, recommendation, headline KPIs, investment case, scenarios, unit economics, key assumptions. Click Print / Export PDF for a clean A4 page.

---

## Tips

1. **Start conservative.** Use lower conversion rates, higher abandonment, and incrementality of 50-70%. If the case works conservatively, it works in reality.

2. **Use breakeven as your anchor.** The breakeven revenue figure tells you the minimum you need to believe is achievable for the case to hold.

3. **Write the scenario narratives.** Numbers without context look like guesses. Explaining what each scenario represents makes the analysis credible.

4. **Use Compare to test alternatives.** Model different budgets, channel splits, or product mixes side by side. This is how you arrive at your recommendation.

5. **Present the exec summary, not the model.** Tab 7 exists for a reason. The board wants the one-pager. The model is your working behind it.

6. **Product mix matters.** If your campaign covers multiple products at different margins, enter them all. A high-margin hero at 60% of sales with low-margin accessories at 40% gives a very different case than a single blended number.

---

## Glossary

| Metric | Definition |
|--------|-----------|
| NPV | Net Present Value. Total future cash flows discounted to today, minus the investment. Positive = creates value. |
| IRR | Internal Rate of Return. Annualised return. If IRR exceeds the hurdle rate, the investment clears the bar. |
| ROMI | Return on Marketing Investment. (Gross profit - spend) / spend. 2.0x = $2 profit per $1 spent. |
| pROAS | Profit-adjusted Return on Ad Spend. Contribution profit / spend. Unlike gross ROAS, accounts for all variable costs. |
| LTV:CAC | Customer Lifetime Value to Acquisition Cost ratio. Industry target is 3.0x or above. |
| CAC | Customer Acquisition Cost. Total spend / customers acquired. |
| AOV | Average Order Value. Revenue per order. |
| Contribution Margin | Revenue minus all variable costs (COGS, shipping, returns, payment, fulfilment). What remains to cover marketing and overhead. |
| Payback | The month cumulative cash flow turns positive. |
| Breakeven Revenue | Minimum monthly revenue for the investment to produce positive NPV. |
| Incrementality | The share of attributed revenue that would not have occurred without the campaign. |
| Cart Abandonment | Percentage of shopping carts abandoned before checkout completion. |

---

## Customising

The tool is a single HTML file. Download `index.html`, open it in any text editor, and change the default values near the bottom of the file. Save and open in Chrome. No build step, no dependencies.

---

Built by Graham Joyce
