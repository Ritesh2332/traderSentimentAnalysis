# Trader Performance vs Market Sentiment Analysis

## Objective
Analyze how market sentiment (Fear/Greed) impacts trader behavior and performance.

## Dataset
- Bitcoin Fear & Greed Index
- Hyperliquid Historical Trader Data

## Methodology
- Cleaned and aligned datasets by date
- Engineered features: PnL, win rate, trade size, frequency
- Segmented traders based on behavior
- Analyzed performance across sentiment conditions

## Key Insights
- Traders perform best during Extreme Greed but with smaller positions
- Fear conditions lead to larger trades but lower efficiency
- Extreme Fear shows weakest performance
- Trade frequency increases during Fear without improving results

## Strategy Recommendations
- Reduce position size during Fear phases
- Focus on selective trades during Greed
- Avoid overtrading in volatile markets

## How to Run
1. Install dependencies:
   pip install -r requirements.txt

2. Run notebook:
   notebooks/analysis.ipynb

## Outputs
Charts are saved in outputs/charts/
