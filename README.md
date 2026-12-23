# AIxTech Crypto Trading System v228-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class, refined indicators (Supertrend proxy, Heikin-Ashi direction proxy, enhanced multi-horizon 5/10/20/50/100/200 with adaptive regime weighting and volume-price confluence), improved regime detection, advanced anomaly detection, and strengthened zero-trust cyber/data security architecture. Research and educational purposes only. Builds on v227 and modular patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over prior versions:

- Added Supertrend proxy (ATR-based trend direction with adaptive multiplier)
- Added Heikin-Ashi direction proxy for smoother trend confirmation
- Enhanced multi-horizon trend confluence (now up to 200 periods) with adaptive weighting per regime/asset class + volume-price influence
- Improved regime detection using volatility clustering and trend strength
- Improved anomaly detection incorporating new indicators (Supertrend breaks, Heikin-Ashi reversals)
- Strengthened zero-trust security: further expanded secret redaction (more AI-agent, RWA, restaking, modular DA, newer L2/L3, Grok/xAI, abstract/solana-svm, trading-bot, yield/perp, chain-specific keys, Hyperliquid, Story), tighter volume entropy, continuity, gap, and spike checks; improved audit log integrity with sequence checks
- Synthetic data mode by default for CI and safe development
- Modular structure for extensibility, inspired by zeekiankok92 AI harness patterns

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
PYTHONPATH=src python -m crypto_trading demo --asset-class defi
PYTHONPATH=src python -m crypto_trading demo --asset-class perp
PYTHONPATH=src python -m crypto_trading demo --asset-class layer2
PYTHONPATH=src python -m crypto_trading demo --asset-class meme
PYTHONPATH=src python -m crypto_trading demo --asset-class high_vol
PYTHONPATH=src python -m crypto_trading demo --asset-class ai
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
