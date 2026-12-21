[![make.fun · u-bryanphan-solana-1h-bar-paper-1071b92d](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/ages1982/makefun-solana-1h-paper-20261221/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/ages1982/makefun-solana-1h-paper-20261221/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)

# Six-Bar Rotation, Cash Brake

Deterministic paper-trading bot for make.fun's hourly Solana bars replay
(72h forward window, 10000 USDC paper capital, no real funds). Every 6
scored bars it ranks FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF by
volatility-adjusted 6/18/48h momentum and holds the top 4 that clear its
gates at 25/18/12/8%, a 10% probe when nothing qualifies, with a 6%
trailing stop between rebalances.

## Run it

```sh
python3 main.py
```

Speaks the bars-replay/v1 JSON-lines protocol on stdin/stdout.
