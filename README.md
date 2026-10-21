# Matteo

AI engineer in finance. Fourteen years on investment decisions, seven of them writing the models in code: asset allocation, fund selection, risk and performance. I now build LLM agents on top of the same process, and measure them.

**Stack, as the repositories use it:** Python · pandas · pandera · Kedro · scikit-learn · statsmodels · Streamlit · Anthropic SDK · LangGraph · pytest · uv · GitHub Actions · copier

### How I work

- Two gates before any code (the questions, then the spec); every measure starts as a failing test built on a textbook case.
- Every published number is recomputed by a second implementation written apart; one difference is a failure.
- Agents compute nothing: they read published tables, ship with a golden set and an eval in CI, and get the simplest architecture the measure justifies.
- One project template for every repository: the same layout, the same `make check`, the same CI.

### Projects

Rebuilt from scratch on public data. Each goes public, one at a time, when its version is tagged.

- **portfolio-optimizer** — strategic weights per asset class with resampled mean-variance on public ETF data; at equal ex-ante risk its targets turn over 24.9% less than plain mean-variance. *Public soon.*
- **fund-selection** — picks a fund per slot with 14 appraisal measures, each checked against a textbook case and an independent recomputation; on 50 live funds the chosen one returned 17.7% a year against 15.1% for the category ETF over 36 months. *Public soon.*
- **recession-prediction** — monthly probability of a US recession within 12 months, walk-forward on real-time FRED-MD vintages; it catches 3 of 3 recessions since 1999, but does not beat the NY Fed term-spread probit, and says so. *Public soon.*
- **portfolio-performance-monitor** — returns, risk-adjusted measures and Brinson–Fachler attribution of a model portfolio against a 60/40; 14 of 14 measures pass a textbook case and an independent recomputation. *Public soon.*
- **portfolio-risk-monitor** — VaR with a Kupiec backtest, scenarios, risk contributions and look-through exposures; 175,115 of 175,115 published numbers recomputed independently. *Public soon.*
- **market-monitor** — weekly view of 134 markets in nine pages; 85,704 of 85,704 published numbers recomputed independently. *Public soon.*
- **portfolio-analyst-agent** — answers questions on performance, exposures and limits from the monitors' tables, every figure traced to its cell; on a 30-question golden set in CI: 30/30 figures traced, 6/6 trap questions answered "I don't know", 1.38 USD for the set. *Public soon.*
- **markets-agent** — weekly market commentary from the market monitor's tables; an agent loop scored +0.06 over a single call with tools on 28 questions, under the +0.20 bar fixed before measuring, so the single call stays. *Public soon.*
- **fund-due-diligence-agent** — extracts costs and risk indicators from fund documents with the page cited, scored on a golden set. *In progress.*
