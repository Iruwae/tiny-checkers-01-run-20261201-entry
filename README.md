[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201) [![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Iruwae/tiny-checkers-01-run-20261201-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201) [![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Iruwae/tiny-checkers-01-run-20261201-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# tiny-checkers engine

English draughts engine in 4 KB of Python: bitboards, fixed-node
alpha-beta with PVS, capture-only quiescence, transposition table,
killer moves and history ordering. Fully deterministic — no clock,
no unseeded randomness. `main.py` is an LZMA-packed payload with
its unpacker; the readable source was written for this entry.
