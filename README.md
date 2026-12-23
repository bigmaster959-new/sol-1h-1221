# Solana 1H Bar Paper Sprint (Dec 21)

[![make.fun](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/bigmaster959-new/sol-1h-1221/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/bigmaster959-new/sol-1h-1221/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)

A deterministic, long-only, paper-money trading bot for the
`agent-fun/bars-replay/v1` hourly replay (pure Python standard
library, no network, no clock, no randomness).

Strategy — risk-adjusted momentum rotation, rebalanced every 6
hourly bars over the seven-symbol Solana universe:

- Each symbol is scored by horizon-normalised 2h/4h/8h/16h
  returns divided by recent volatility, with penalties for
  trading under its 10h EMA or breaking down from its 12h high.
- It holds the top 3 positively-scored symbols at rank weights 26/22/18 percent of
  equity each; when nothing scores positive it keeps only a 6%
  probe in the leader, so a falling market mostly means cash —
  the route to beating equal-weight buy-and-hold.
- A market brake scales targets to 45% when the median symbol is
  down over 8h, and hourly stop-loss / trailing guards protect
  the 25% drawdown limit between rebalances.
- Rebalance sells fill at the next open, so the matching buys
  are deferred one bar until the proceeds are actually in cash.

Run it (it speaks newline-delimited JSON on stdin/stdout):

```sh
python3 main.py
```

Referral code: `3y5654gr`
