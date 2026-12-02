# Notes on Finance — Site Skeleton

Quarto-based portfolio site, scaffolded with empty pages for you to fill in.

## How to Run Locally

```bash
quarto preview        # live preview while editing
quarto render         # build the site to ./docs
```

## Structure

```
zoo-portfolio/
├── _quarto.yml                 # site config + navbar
├── index.qmd                   # landing page
├── about.qmd                   # about page (placeholder)
│
├── fixed_income/               # 채권
├── equity/                     # Equity Investment (with financial ratios sub-section)
├── derivatives/                # 파생상품 (with options sub-section)
├── alternatives/               # 대체 투자
├── portfolio_management/       # 포트폴리오 관리 (with technical analysis sub-section)
└── fx/                         # 외환
```

Each topic folder contains:

- `index.qmd` — topic overview (already drafted)
- Numbered subsection folders (`01_*`, `02_*`, ...) — each with a `.qmd` placeholder
- A final `0X_market_view/` folder — kept as a skeleton for later

## Three Special Nested Sections

These have their own `index.qmd` plus multiple sub-pages:

1. **`equity/04_financial_ratios/`** — index + profitability / valuation_multiples / liquidity_solvency / efficiency
2. **`derivatives/03_options/`** — index + option_basics / pricing_models / greeks / strategies
3. **`portfolio_management/06_technical_analysis/`** — index + trend / momentum / volatility / volume indicators

## Placeholder Conventions

Every page you need to fill in has three sections:

- **Overview** — what this section covers
- **Key Ideas** — core concepts
- **My Take** — your perspective (this is the section that differentiates you)

Look for `*[To be written...]*` markers — those are the spots to fill in.

## Market View Pages

Every topic ends in a `market_view` folder with a pre-built template:

- Current Setup
- My Read
- What I'm Watching
- Risks to My View

Drop new entries into these as you build out market analysis over time.
