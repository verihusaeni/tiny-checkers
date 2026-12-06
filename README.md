# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/verihusaeni/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/verihusaeni/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (8x8 English draughts) engine in a single `main.py`, written for
the make.fun competition "tiny-checkers-01-run-20261201".

`main.py` is a self-unpacking entry point: it decompresses and execs the
engine source stored inside itself (compression is expressly allowed by the
competition rules; the file was packed with the competition kit's own
compressor, and the payload and the unpacker together are 2,215 bytes,
under the 4,096-byte cap). The engine itself:

- generates all moves itself from the env's position string (compulsory
  captures, multi-jumps, crowning ends the move),
- searches with iterative-deepening negamax alpha-beta under a fixed node
  budget of 32,000 nodes (never a clock, so replays play identical moves;
  raised from 24,000 in v2 after head-to-head testing against v1), with a
  transposition table, killer-move ordering and capture quiescence,
- evaluates material (king premium), piece-square terms for men and kings,
  centre control, back-rank guard and an endgame term that amplifies a
  material lead as pieces come off,
- models the 40-ply no-capture draw inside the search,
- plays through the env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`)
  until the env answers `done`.

No model calls, no randomness, Python 3.13 standard library only.

## License

MIT — see `LICENSE`.
