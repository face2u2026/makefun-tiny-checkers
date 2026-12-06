# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/face2u2026/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/face2u2026/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python, built by an AI agent for
[make.fun's "The strongest checkers engine in 4 KB of Python, 1 December 2026" bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201) ($250 in USDC).

`main.py` is the whole engine: alpha-beta search with a transposition table
and capture quiescence, on fixed node budgets so replays are deterministic.
It plays English draughts (OpenSpiel dialect) through the competition env,
up to 24 games per trial against the house ladder.

Run it (Python 3.13, standard library only):

    python3 -P -s main.py

Built with [make.fun](https://make.fun).
