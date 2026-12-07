# JR Attack HQ

The phone dashboard lives as a Claude artifact: https://claude.ai/artifact/GW3aKAf814fZVAd75Ad4qF
`index.html` here is a copy of its source, so every change is a reviewable diff. The artifact's saved data (days, bank lines, invoices, reviews and so on) lives in the artifact's own database, not here.

## Upgrade, 07/12/2026 (artifact version 1796658195-ac5a)

Added without changing any existing tab, integration or stored record:

| Where | What | Data it reads | What it writes |
|---|---|---|---|
| Numbers | Wave Plug growth: month so far, pace, path to £20k / £1m / £10m a year, month by month cash profit, 30 day AOV, conversion, checkout completion, returning customers, fulfilment, product margins | Shopify analytics (already connected), bank lines, parcels | `settings/growth.costs` (unit costs JR types) |
| Money | Where you stand: net worth, available cash, debts, tax reserve, owed invoices, business capital, net profit, saved this month | Balances JR types, invoices, bank lines | `settings/worth` (accounts, tax %, monthly snapshots) |
| Life | Discipline: sober, phone on purpose, morning routine, space in order, loved ones, sleep hours | | day docs: `sober` `phoneUse` `morning` `tidy` `loved` (true / false / null), `sleep` (hours) |
| Life | Basketball sessions: type, minutes, FG / 3P / FT made and taken, skill, note, weekly reflection | | day docs: `hoops` array, also sets `ball: true`; `reviews/<monday>.ball` |
| Week (new tab) | Weekly review: auto summary, neglected flags, Claude draft, bottlenecks, done, neglected, three priorities | everything above | `reviews/<monday>` |
| Plan | This week's three (from last week's review) with ticks; aura split into outcomes and maintenance | | `reviews/<monday>.topDone`, `settings/plan.outcome` |

Aura totals, streaks and ranks score exactly as before. The split only labels where the aura came from. Which task kinds count as outcomes is switchable under "How the aura works".

Nothing is estimated. Net worth, cash, debts, business capital and the tax pot stay "Not set" until JR enters balances. Profit only shows for months with a bank statement in.

## Rollback

Republish the previous artifact version, or `git show HEAD~1:docs/attack-hq/index.html` and publish that file over the artifact. The new data fields are additive and the old page ignores them.
