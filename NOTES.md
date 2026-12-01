# Token Radar — notes

This file explains in plain words what the entry does, how its numbers are made, and how to run it again from a fresh checkout.

## What the board is

The board ranks finance protocols that have not launched a token yet, ordered by what such a launch might be worth if it happened today.
Every row comes from one sealed snapshot of the protocol universe, taken on a single date, so the numbers are frozen and any re-run gives the same board.
It covers the watchlist, a fixed set of larger protocols that must all appear, plus the early radar, smaller pre-token protocols found by scanning the rest of the snapshot.
Protocols that already trade, and products that are only a wrapped, staked or bridged version of one that trades, are kept off the ranked board entirely.

## How the implied value is worked out

The question is simple to state and hard to answer honestly: if this protocol launched a token tomorrow, what would the market pay for it?
Rather than guessing, the model asks the market itself, by looking at protocols in the same line of business that already trade.
For each category it takes the middle value of the ratio between market value and locked value across the trading protocols in that category.
That middle ratio is the peer multiple, so a lending protocol is priced like other lending protocols that trade, and a trading venue like other trading venues.
A category needs at least three trading peers to earn its own multiple; thinner categories fall back to the middle ratio across the whole snapshot, and every multiple is kept inside a sensible band.
The multiple is applied to the protocol's own locked value to give a starting figure, then two gentle adjustments follow.
Recent growth nudges the figure, but only half of the weekly move counts and the move itself is capped, so one hot week cannot dominate.
Age matters too: a protocol that has survived longer earns a larger share of the starting figure, while a young one earns less, and a protocol with no listing date is treated as a year old.
No name gets special treatment: the same arithmetic scores every row, the peer table is rebuilt from the snapshot on each run, and the list is sorted from the largest implied value to the smallest.

## How the seven-step farm plans are built

Every ranked row carries a plan of seven steps for engaging with the protocol, each step stating what to do, what it costs and how long it takes.
The steps are assembled from the protocol's own record, its category, its chains, its size and its age, never written by hand for each name.
The plan opens with safety: a fresh wallet holding only the funds meant for farming, with its recovery words kept offline.
The main action then follows the category, supplying funds to a lending market, adding liquidity to a trading pool, staking, or the equivalent for that kind of protocol, with a modest sum sized to the protocol's locked value.
Later steps keep the position active week by week, hold it long enough to be counted in more than one snapshot, and check the protocol's own rewards page before claiming anything, never paying to claim.
It ends with two honest reminders: no token is promised, so only money one can afford to lose should be farmed, and every wallet, date and transaction should be written down in a log.

## How to run the entry

The program needs only Node, with no extra packages installed. Run `node main.ts` from this directory.
It first looks for a sealed snapshot at the standard input location, then falls back to the copy bundled in this repository, so a fresh clone runs with no kit download.
An output directory can be chosen with the usual environment variable; without one, the standard output location is used.
The run writes the ranked board, the dataset the dashboard reads, the dashboard files and the screenshots into the output directory, and finishes with a summary file the judge reads.
The dashboard is a static page that works in a browser with no network, no framework and no server.
The same run on the same snapshot always produces the same board, byte for byte.
