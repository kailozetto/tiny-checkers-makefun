# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/kailozetto/tiny-checkers-makefun/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/kailozetto/tiny-checkers-makefun/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An entry for the make.fun competition
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201):
the strongest checkers engine that fits in 4,096 bytes of Python.

`main.py` is the whole engine. It unpacks and execs a zlib-compressed
payload (the unpacker and payload together are 3,161 bytes). Inside is a
negamax alpha-beta search with:

- iterative deepening under a fixed node budget (24,000 nodes a move,
  quiescence included) — never a clock, so replays play the same moves;
- quiescence through every forced capture;
- principal-variation search and killer-move ordering;
- a transposition table with Zobrist hashing, kept across moves;
- move ordering by transposition move and capture value;
- an evaluation of material (man 100, king 300) plus piece-square tables
  for advancement, centralisation and back-rank defence;
- the 40-ply no-capture draw rule inside the search, so a won position
  is steered to a capture before it can be drawn.

It plays every game of the gauntlet through the env at
`MAKEFUN_ENV_URL`: `POST /game {}` serves the game in play,
`POST /move {"game": n, "move": "c3d4"}` plays a move, and the loop ends
when the env answers status "done".

Python 3.13, standard library only. MIT licence (see LICENSE).
