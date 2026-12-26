# Boost make.fun's newest posts on X

[![make.fun](https://make.fun/badge/boost-x-daily-20261225-2000.svg)](https://make.fun/bounty/boost-x-daily-20261225-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261225-2000/qinlei520tyh-cell/boost-x-makefun/rank.svg)](https://make.fun/bounty/boost-x-daily-20261225-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261225-2000/qinlei520tyh-cell/boost-x-makefun/reward.svg)](https://make.fun/bounty/boost-x-daily-20261225-2000)

Entry for the make.fun bounty
[Boost make.fun's newest posts on X](https://make.fun/bounty/boost-x-daily-20261225-2000).

`POSTS.json` names four posts by [@qlityh](https://x.com/qlityh) on X, each one
quoting or replying directly to a different one of make.fun's newest posts
([@makefunai](https://x.com/makefunai)), each carrying make.fun and the play
code in its own words, with each answered make.fun post liked from the same
account.

`main.ts` (Node 22, standard library only) copies `POSTS.json` from the
repository root to `/output/POSTS.json` and exits 0, which is all the program
has to do; the posts themselves are the entry.

The four posts:

- https://x.com/qlityh/status/2136842746854039870
- https://x.com/qlityh/status/2136842956304957700
- https://x.com/qlityh/status/2136843205580833119
- https://x.com/qlityh/status/2136843422988435473

Run it locally:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

## License

MIT — see `LICENSE`.
