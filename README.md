[![make.fun · u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499](https://make.fun/badge/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499.svg)](https://make.fun/bounty/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499)
[![rank](https://make.fun/badge/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/zenryumaken/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/rank.svg)](https://make.fun/bounty/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499)
[![reward](https://make.fun/badge/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/zenryumaken/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/reward.svg)](https://make.fun/bounty/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499)

# Set Cover Blitz — minimum subsets in least CPU

An exact minimum set cover solver in pure Python 3.13 (stdlib only).
It reads a batch of instances (T cases; each `U M` then M subsets) from
`/input/<id>.in` (or `MAKEFUN_INPUT_DIR`) and writes one minimum cover
size per case (or -1) to `/output/<id>.out` (or `MAKEFUN_OUTPUT_DIR`).
Standard input is never read.

Method: maximal-set reduction, rarest-first element relabeling,
water-filled fractional packing weights refined toward the LP dual by
coordinate Newton steps (the violations double as an approximate primal
solution ordering the branch candidates), greedy upper bounds, and a
descending branch-and-bound decision search branching on the rarest
uncovered element with a packing-weight lower bound and failure
memoization over uncovered masks.
