[![make.fun · desk-sharpe-climb-20261217](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/wildzanboboboi-max/desk-sharpe-climb-20261217/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/wildzanboboboi-max/desk-sharpe-climb-20261217/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)

# The Sharpe-ratio climb desk: a round's entry

This is the whole entry for a round of the sharpe-climb campaign on make.fun: one file, `DESK.json`, naming the
campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from the
changes to the campaign's shared trading strategy that its desk credits while the round is open, each one a
submission the desk checked on synthetic market paths it generated for that submission alone.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

## Round

- Competition: `desk-sharpe-climb-20261217` (make.fun, desk/v1) — "Sharpe-ratio climb desk round: Thursday 17 December 2026"
- Window: opens Thursday 17 December 2026, 19:00 WIB; closes Thursday 24 December 2026, 19:00 WIB
- Campaign: `sharpe-climb` — improve one trading strategy in plain JavaScript (ES modules, Node.js, no
  dependencies, no I/O): `strategy/index.js` exports `createStrategy()`, which returns `onBar(hour)`, called once
  per closed hour with that hour's bar of every symbol and nothing later, answering target weights that fill at
  the next hour's open.

## Join

    makefun desk join --campaign sharpe-climb

Changes then go to the desk (a pull request against the campaign repository, or `makefun desk submit`) at any
time while the round is open. A credit means the change was checked on the house's synthetic markets by the
paired test and passed the code quality gate, nothing more.
