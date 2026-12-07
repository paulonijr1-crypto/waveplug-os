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

## Daily loop, 07/12/2026 (artifact version 1796659214-5ca1)

HQ now opens on **Today**, morning and night. Every earlier tab, integration and record is untouched; the new pieces read the same data.

| Where | What | What it writes |
|---|---|---|
| Today (new landing page) | Greeting, the command bar, one **Next** action, Morning Attack and Nightly Debrief buttons, today's three, today's plan with ticks and to dos, Needs you (labels to pay, unscanned parcels, orders to ship, customer emails, overdue invoices, low stock, broken connections), money for the month, aura, streak, outcomes, discipline | day docs: `top3`, `todo` ticks, block ticks through the existing `tickBlock` |
| Morning Attack sheet | Facts for the day, sleep in one tap, three priorities prefilled, a fresh Claude plan built from the shift, orders, content and training (or keep the usual), Lock it in, optionally push to Google Calendar | day doc: `am`, `top3`, `sleep`, and the plan in the same shape Plan a day already saves (`type`, `own`, `extra`, `planNotes`) |
| Nightly Debrief sheet | Auto summary, the five discipline habits, one reflection line (voice where available), move unfinished to dos to tomorrow, tomorrow's three, kind wording after a bad day | today: `pm`, `reflect`, `todo[].moved`; tomorrow: `top3`, `todo` |
| Command bar (Tell HQ, everywhere) | One box for shifts, spending, money in, invoices paid, pharmacies, questions, video ideas, calendar blocks, basketball sessions, habits, to dos, stock counts and stock orders. Claude sorts it, JR ticks, Save. Ordering stock starts unticked because it sends a request to The Buyer. The old type-it boxes on Locum, Money and Plan now open it | the same writers as before (`saveItems`, the ideas saver, `askBuy`, `setSupply`) plus day `hoops`, `todo` and habit flags |
| Navigation | Bottom bar: Today, Numbers (Numbers, Money), Work (Orders, Inbox, Make, Locum), Life (Plan, Week, Life), More (Stock, Journal). Badges sum the tabs inside | nothing |
| Every figure on Today | Labelled live (with time), stale, unavailable (with the reason) or typed in by JR (with the date) | nothing |

Design: one dark theme regardless of the device setting, 44px minimum touch targets, no animations.

Voice: the artifact now declares `dictation`. It works in Chrome and the Claude desktop app; on iPhone the mic is hidden and typing works the same.

Home screen: an artifact runs inside Claude's sandboxed frame, so it cannot register a service worker or web app manifest, and a true installable PWA is not possible. On iPhone, open the artifact link in Safari and use Share, Add to Home Screen; it opens signed in through claude.ai. The Claude iOS app also opens it.

## Rollback

Republish the previous artifact version (1796658195-ac5a is the version before the daily loop, 1796435711-fac6 the one before the first upgrade), or publish an earlier `docs/attack-hq/index.html` from git over the artifact. Every new data field is additive and older pages ignore them. To drop voice too, publish first, then remove `dictation` from the declaration.
