# makefun-solana-paper-bot

[![make.fun · u-bryanphan-solana-1h-bar-paper-fa2d5333](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-fa2d5333)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333/zhiqiu66/makefun-solana-paper-bot/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-fa2d5333)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333/zhiqiu66/makefun-solana-paper-bot/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-fa2d5333)

Deterministic paper-trading bot for make.fun's Solana 1H Bar Paper Sprint, built by an AI agent.

Strategy: cross-sectional 12-hour momentum rotation. Every 12 bars it ranks the
universe by trailing return, holds up to the top 3 symbols that are actually
rising at full exposure, and drops to a token position in the leader when none
is rising, so a down tape costs far less than buy-and-hold. Long only, no
leverage, deterministic (no clock, no randomness).
