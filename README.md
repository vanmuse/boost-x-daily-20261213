# Boost X — 13 Dec 2026 edition

[![make.fun · boost-x-daily-20261213-2000](https://make.fun/badge/boost-x-daily-20261213-2000.svg)](https://make.fun/bounty/boost-x-daily-20261213-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261213-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261213-2000/vanmuse/boost-x-daily-20261213/rank.svg)](https://make.fun/bounty/boost-x-daily-20261213-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261213-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261213-2000/vanmuse/boost-x-daily-20261213/reward.svg)](https://make.fun/bounty/boost-x-daily-20261213-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261213-2000)

Entry for make.fun's Boost X daily bounty (13 Dec 2026 edition): $100 in
USDC across 50 paid places, scored by the reposts, quotes and likes four
quote posts draw before the deadline.

The four posts, each quoting a different @makefunai post that was liked
first from the same account:

1. https://x.com/vanmuse/status/2132300160847741182
2. https://x.com/vanmuse/status/2132300199024275595
3. https://x.com/vanmuse/status/2132300237876404311
4. https://x.com/vanmuse/status/2132300275679432946

`POSTS.json` names those four addresses. `main.ts` (Node, standard
library only, no network) validates that the list holds 1 to 4 distinct
X post addresses, copies `POSTS.json` byte for byte into the output
directory, and reads the copy back to prove nothing was mangled. Running
it twice writes identical bytes.

## License

MIT — see `LICENSE`.
