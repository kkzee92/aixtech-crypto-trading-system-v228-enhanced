# Trading Strategies - v228 Enhanced

## Overview
Multi-factor adaptive strategies tailored per asset class. Combines trend, momentum, volatility, volume, and regime information into a scored signal (buy/sell/hold).

## Key Indicators (implemented)
- RSI, MACD histogram, Bollinger %B, Stochastic RSI, ATR, VWAP deviation, Ichimoku Cloud proxy
- **New in v228:** Supertrend proxy (ATR-based), Heikin-Ashi direction proxy
- Multi-horizon trend (5/10/20/50/100/200) with SMA/EMA + adaptive weighting per regime/asset class + volume influence + price-volume confluence (enhanced with Supertrend/Heikin-Ashi)
- Improved regime classification (trending / high_vol / ranging) using volatility clustering and trend strength
- Anomaly detection with extremes across indicators including new ones

## Asset-Class Specific Weighting
Refined weights emphasizing:
- Higher trend + multi-horizon/Supertrend/Ichimoku for major/perp/layer
- Higher momentum + volume/Heikin-Ashi for high_vol/meme/ai
- Higher mean-reversion + volume for stable
- Elevated volume and new factors for defi/rwa/modular

## Scoring & Signals
Composite tanh-normalized score with adaptive thresholds and anomaly dampening (now including Supertrend breaks and Heikin-Ashi reversals).

All signals informational only. Paper-trading focused. No execution.
