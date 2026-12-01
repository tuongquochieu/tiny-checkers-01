# tiny-checkers-01 entry

A checkers engine in 4 KB of Python for the make.fun tiny-checkers-01 bounty.

32-square bitboards, PVS alpha-beta with a transposition table, LMR,
null-move pruning, futility pruning, aspiration windows, and capture
quiescence (captures do not consume depth). Incremental evaluation:
material, piece-square tables, mobility, runaway men, and endgame king
centrality, tuned by Texel fitting on self-play positions. Fixed node
budget per move, so play is deterministic and replays identically.

The engine source is lzma-packed into main.py (packing is allowed by the
competition rules); the readable source travels with the submission
bundle under packs/.
