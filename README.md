# Trader Performance vs Market Sentiment

Analysis of how Bitcoin market sentiment (Fear/Greed Index) relates to trader
behavior and performance on Hyperliquid — submitted for the Data Science /
Analytics Intern Round-0 assignment at Primetrade.ai.

## Repository Contents

```
├── analysis.ipynb          # Full analysis notebook (Parts A, B, C) — run this
├── historical_data.csv     # Raw Hyperliquid trader data
├── fear_greed_index.csv    # Raw Bitcoin Fear/Greed sentiment data
├── outputs/                # Saved charts (PNG) and summary tables (CSV)
├── requirements.txt        # Python dependencies
└── README.md                # This file
```

## Setup & How to Run

1. Clone the repo and `cd` into it.
2. Create a virtual environment (recommended):
   ```bash
   python -m venv .venv
   source .venv/bin/activate      # Windows: .venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch and run the notebook top to bottom:
   ```bash
   jupyter notebook analysis.ipynb
   ```
   (Or open it in VS Code / JupyterLab and "Run All".)

The notebook reads `historical_data.csv` and `fear_greed_index.csv` from the repo
root, so no path changes are needed if run from the project directory.

## Methodology

**Data prep:**
- Verified both datasets are complete (0 missing values, 0 duplicates in either file).
- Sentiment data has 5 categories (`Extreme Fear`, `Fear`, `Neutral`, `Greed`,
  `Extreme Greed`); mapped to a binary **Fear/Greed bucket** for the headline
  comparison per the assignment brief, while retaining the granular label for a
  fuller view of the sentiment spectrum.
- Converted `Timestamp IST` (trades) and `date` (sentiment) to proper datetimes and
  merged on calendar date. Only 6 of 211,224 trade rows (0.003%) had no matching
  sentiment date and were dropped.
- Cleaned the `Direction` field: excluded non-directional events (`Spot Dust
  Conversion`, `Settlement`, spot `Buy`/`Sell` fills) from position-side analysis,
  and separately flagged forced liquidation/deleveraging events as a risk signal.
- Built a **daily, per-account metrics table** (1,491 account-days across 32 unique
  accounts): daily realized PnL, win rate, trade count, average trade size,
  long/short trade counts and ratio, and forced-event count.

**Data limitation:** The dataset has no explicit `Leverage`/margin field.
`Start Position` reflects pre-trade position size in tokens, not leverage —
using it as a leverage proxy would be unreliable, so it was **not** used. Trade
size (USD) is used instead as a proxy for risk appetite/position sizing.

**Analysis:** Fear vs Greed comparison on PnL, win rate, and a drawdown proxy
(cumulative PnL distance from running peak per account), backed by Mann-Whitney U
tests (chosen over t-tests due to the heavy right-skew of PnL). Three trader
segments were built via median splits and win-rate/consistency heuristics.

## Key Insights

**1. Fear days significantly outperform Greed days.**
Average daily PnL per account is ~3x higher in Fear ($8,152) vs Greed ($2,731),
and win rate is significantly higher (86.7% vs 84.1%, Mann-Whitney p=0.0001). The
PnL difference is also statistically significant (p=0.0087). Average trade size is
*not* significantly different between the two regimes (p=0.14), suggesting this
isn't just "bigger bets, bigger swings" — it looks like genuinely better execution
during Fear.
![Fear vs Greed comparison](outputs/01_fear_greed_comparison.png)

**2. Performance declines monotonically from Extreme Fear to Extreme Greed.**
Avg daily PnL: Extreme Fear ($7,684) → Fear ($8,286) → Neutral ($4,329) → Greed
($3,409) → Extreme Greed ($1,923). Trade frequency follows the same pattern. The
long/short ratio stays short-biased across nearly every sentiment state — this
cohort isn't chasing the crowd into Greed, which looks like contrarian/skilled
positioning rather than sentiment-following.
![Sentiment spectrum PnL](outputs/02_sentiment_spectrum_pnl.png)

**3. The Fear-day edge is concentrated in specific trader segments.**
- Frequent traders capture more of the edge (~$12,884 avg PnL in Fear vs $5,693 in
  Greed) than infrequent traders ($3,936 vs $1,020).
- Large-size traders earn ~2.3x more in Fear vs Greed; small-size traders show an
  even sharper relative swing (~5x).
- "Consistent winner" traders (≥50% win rate, positive PnL-consistency) stay
  profitable in both regimes; "Inconsistent" traders go net **negative** on Greed
  days (-$687 avg) despite trading *more* frequently — a classic overtrading-into-
  weakness pattern.
![Segment comparison](outputs/03_segment_comparison.png)

## Strategy Recommendations

**1. Scale up frequency and size for frequent, large-size traders during Fear
regimes.** This segment shows the largest absolute PnL uplift in Fear (~2.3x)
with no corresponding rise in average drawdown severity — the edge looks real,
not just higher variance. Do not extend this to infrequent/small traders, where
the sample is thinner and less reliable.

**2. Throttle inconsistent traders on Greed days.** For accounts with a trailing
win rate below 50% (or negative PnL-consistency), apply a soft trade-frequency cap
or reduce position size whenever sentiment reads Greed/Extreme Greed. This segment
demonstrably trades more but earns less (in fact, net negative) during Greed —
consistent with FOMO/momentum-chasing into euphoric markets.

## Limitations

- No explicit leverage/margin field in the raw data; trade size (USD) used as a
  risk-appetite proxy instead.
- Trader segmentation uses simple median splits and a win-rate + PnL-consistency
  heuristic on realized closes only; doesn't account for unrealized PnL.
- Only 32 unique accounts in the sample — segment sizes (16/16, 28/4) are
  directional signals, not independently powered statistical tests.
- Sentiment dataset predates the trading window significantly (2018–2025 vs
  trades 2023–2025); only the overlapping period is used, which is the entire
  trading window, so this doesn't affect the results, but is noted for transparency.

## Bonus (not implemented in this submission)

Given the 2-3 hour scope, the predictive-model and clustering bonus items were
not attempted. The segmentation logic (`freq_segment`, `size_segment`,
`trader_type` in `outputs/account_segments.csv`) could be extended directly into
a k-means clustering exercise or fed as features into a next-day profitability
classifier if useful for follow-up discussion.
