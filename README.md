[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zabran11121999/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zabran11121999/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-engine

The strongest checkers engine in 4 KB of Python: alpha-beta with iterative deepening on a fixed node budget (never a clock), transposition table, killer + history move ordering, quiescence through forced captures, and material + piece-square evaluation. `main.py` is the whole engine, LZMA-packed by the make.fun kit CLI from the readable source `engine.py` (kept in this folder, uncommitted).

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

It plays the gauntlet through the env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`) until the trial is done. Search size adapts deterministically to how many moves the trial has already played, so a replay plays the same moves.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
