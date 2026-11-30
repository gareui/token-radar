# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/gareui/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/gareui/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A radar for token launches that have not happened yet. It takes the sealed
DefiLlama snapshot this bounty ships — 758 protocols, each with its TVL, its
seven-day TVL change, its chains, its category and, where one trades, its
market cap — and turns it into a single ranked board of the protocols that
record no token, each scored by the value a token might carry if the
protocol's record stayed as it is. The board never claims a token will
arrive, and it never claims to know when one would: the implied value is
the entry's own estimate, built only from the snapshot's figures, and the
reader is told that plainly on the page.

## The board

The program scores 226 rows. Forty of them are the snapshot's watchlist —
every protocol at or above the $50,000,000 floor that records no token and
is not a wrapped, staked or bridged product of a protocol whose token
already trades. The other 186 are the early finds below the floor, the
protocols the radar exists to surface. Twenty-four protocols whose token
already trades are set aside on a separate tab, shown by market cap, so the
pre-token board and the live-token list are never mixed up.

Ranks run 1 to 226 with no gaps, and the implied value never rises as the
rank ascends: rank 1 is the board's most valuable protocol. The top of the
board is dominated by risk curators and capital allocators with very large
TVL and no token on record; the tail reaches down to small early protocols
a few days old, which is the point of a radar — a small protocol with a
strong record can outrank a large one whose growth has stalled.

## How the number is built

The model is called radar-2, and it lives in `lib/model.ts`. It prices a
protocol from four things the snapshot itself carries:

- **TVL.** The starting point is the protocol's total value locked, in
  whole dollars as the snapshot records it.
- **A category multiple.** For each category, the multiple is the median
  market-cap-to-TVL ratio of that category's tokenized protocols in the
  snapshot. A category with fewer than three tokenized members falls back
  to the global median across all tokenized protocols, which this snapshot
  puts at 0.2046. Multiples are clamped to the range 0.05–3.0, so no single
  outlier category can run away with the board.
- **Seven-day growth.** The protocol's TVL change over seven days, clamped
  to −60%…+120% and scaled by 0.6, rewards momentum without letting one hot
  week decide a rank.
- **Maturity.** How long the protocol has run with no token on record, up
  to three years, so a protocol that has built value for years without
  issuing a token scores above one that appeared last week.

Implied value is TVL × category multiple × growth × maturity. Nothing in
the model names a protocol: there is no hardcoded list of favourites, and
the same function scores every row. The dashboard recomputes each row's
number from the snapshot figures in the browser, and the page's own
recompute matches `board.json` exactly on all 226 rows — the number on
screen is the number the program wrote, never a separate copy.

## Farm plans

Every row carries a six-step farm plan, generated from the protocol's own
category and chains, with a cost and a time on each step. The plans follow
sixteen category patterns — deposit into a vault for a lending protocol,
provide liquidity for a DEX, stake for a staking protocol, and so on — and
each one opens with the same safety step: use a fresh wallet that holds
only the funds you plan to farm, and keep its seed phrase offline. The
capital step sizes with TVL ($50, $100, $150 or $250) and the hold period
with it (30, 45 or 60 days); multi-chain protocols name their other chains
in the plan. A plan is a set of concrete actions with prices and durations,
not a slogan.

## The dashboard

The page in `dashboard/` is a single self-contained board: no network, no
framework, no request leaves the browser. It sorts by rank, protocol, TVL,
seven-day change, age, category multiple and implied value; it filters by
search text, by category and by chain; it switches between the pre-token
board and the live-token list; and every row opens a detail drawer with the
model's full breakdown — TVL, multiple, growth, age, the two multipliers
and the implied value — beside the farm plan. The page state lives in the
URL hash, so a filtered view or an open protocol can be linked to.

The look is a black canvas with a halftone dot field, a signature red, and
white ink — the Persona series' palette — with heavy condensed display type
throughout the headlines, table headers, tabs and buttons. The display face
is Anton, bundled locally as a 5 KB subset (see `FONTS.md`); body text stays
on the system sans stack and numbers stay monospace. Three screenshots of
the page ship in `screenshots/`: the board, a protocol's detail view, and a
filtered view.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input /input/snapshot.json
```

Locally, pass `--input` the path to a snapshot file instead of `/input/snapshot.json`. The program writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/` and `out/dossier.json`.

The program is Node 22 standard library only, runs with no network, and
is deterministic: two runs write byte-identical output. It runs in about a
second on this snapshot.

## Check it

```sh
node verify.mjs repo/out
node verify.mjs repo/out --with-shots
```

The checks confirm the board's shape (226 ranks, implied values
non-increasing, all 40 watchlist protocols covered), that the page
recomputes every implied value and regenerates every farm plan exactly,
that the dashboard source stays under the 64 KiB text cap, that no dashboard
file names an http(s) address, and that the dossier is byte-for-byte what
the kit library writes. The `--with-shots` run adds the screenshot gates
(three images, each under 512 KiB) and the dossier's byte-exact match.

## Layout

- `main.ts` — the entrypoint: reads the snapshot, scores the board, writes
  the outputs and the dossier.
- `lib/model.ts` — the radar-2 model: category multiples, growth and
  maturity, the farm-plan generator and the live-token list.
- `dashboard/` — the page: `index.html`, `app.js`, `app.css`, and the
  bundled display font under `fonts/`.
- `vendor/makefun-board.ts` — the kit's dossier library, vendored as the
  kit ships it.
- `screenshots/` — the three screenshots the judge reads.
- `FONTS.md` — the display font's source, license and subset notes.

---

<sub>Entered on [make.fun](https://make.fun/?ref=pngfa4ya&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
