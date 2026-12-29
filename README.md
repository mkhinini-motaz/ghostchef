# GhostChef: one product, owned end to end since 2019

GhostChef is a food-ordering platform I started in 2019 and have owned ever since: product, architecture, code, infrastructure, and for almost two years the restaurant that ran on it. I wrote the first version by hand, and [that 2019 to 2023 code is public](https://github.com/stars/mkhinini-motaz/lists/ghostchef). A real restaurant took orders through it from December 2021 to October 2023, at 200+ orders a day at peak.

The restaurant's pages are still online: [Facebook](https://www.facebook.com/ghostchef.tn) with 5.3K followers, [Instagram](https://www.instagram.com/ghostchef.tn/), and [Google Maps](https://maps.google.com/?cid=8810174624179311072) with 4.5 stars from 12 reviews, now marked as permanently closed.

Since September 2026 I have been rebuilding it as a delivery platform for restaurants, shops and service businesses, with a coding agent (Claude Code) and my own agent tooling. It is in development and not launched. I build it in my own time; if it launches, a local partner runs operations and I stay the owner and engineer. The new code is private.

[![21 second demo](media/demo.gif)](https://mkhinini-motaz.github.io/ghostchef/#demo)

*The 21 s demo. Click the preview to play it, or watch [all the films](https://mkhinini-motaz.github.io/ghostchef/).*

## Timeline

- **2019: by hand.** First commit to the API on 6 April 2019. I built the Laravel API and the customer web app.
- **Dec 2021 to Oct 2023: a restaurant runs on it.** I was co-founder and manager, and sole technical lead and architect. The platform ran its orders, store back office and mobile app.
- **May 2022: full-time.** Until April 2022 I ran the restaurant part-time, next to my job at Anypli.
- **2024 to 2025: pause.** There are no commits in these two years.
- **Sep 2026: rebuild with a coding agent.** Same product, new foundations, four React Native apps, an admin web app and an infrastructure repo.

![Total commits over time: 1,287 by hand from April 2019 to 2023, none in 2024 and 2025, then 7,837 more from 6 September 2026, 7,611 of them with Claude Code, for 9,124 in total by 29 December 2026](media/commits-over-time.svg)

<details>
<summary>Commits per year as a table</summary>

| Year | Commits by hand | Agent-assisted commits |
|---|---|---|
| 2019 | 13 | 0 |
| 2020 | 151 | 0 |
| 2021 | 513 | 0 |
| 2022 | 251 | 0 |
| 2023 | 359 | 0 |
| 2024 to 2025 | 0 | 0 |
| 2026 (6 Sep to 29 Dec) | 226 without the trailer | 7,611 |

</details>

Totals: about 1,300 commits by hand, 7,837 since 6 September 2026. Counts cover ten repositories, five of them new in 2026 (the 2019 to 2023 rows come from the five older ones). A few early commits in the customer web app are by two other people; the rest are mine.

## What I own end to end

- **Product:** what gets built, in what order, and what is cut.
- **Architecture:** the split into apps, API and realtime service; the data model; the permission model.
- **Code:** API, web apps, mobile apps, realtime server.
- **Infrastructure:** containers, reverse proxy, Terraform, CI, backups, releases.
- **Operations (the restaurant years):** clients, suppliers, marketing and finances, next to the engineering.

## What the platform does

Four sides use it: customers, shops, riders and the operations team. Each has a phone app, and all but riders have a web app too.

**Customers**
- Delivery, collection at the shop or eating in, ordered now or scheduled for a later time.
- Pre-order days: a shop opens a date, and customers order for it until the cut-off.
- Dish options with defaults and a price quote before checkout.
- Group cart: friends join with a code and add their own items, and one person pays for the whole order.
- Live order tracking, with the rider shown on a map.
- Loyalty points for orders, reviews, referrals, birthdays and ordering streaks, spent on promo codes with a monthly cap.
- One rating per order with reasons and photos, plus cancellation, refunds, disputes and a help inbox.
- When a rider reports a delivery as failed, the customer is asked whether the order arrived, and a yes opens a dispute.
- Appointments at service shops such as barbers, car washes and tailors, and jewelry pieces reserved online and collected at the shop.

**Shops**
- 18 shop categories and 9 service categories, from restaurants and butchers to jewelers and barbers.
- Incoming orders ring on the shop's phone; staff accept, prepare and hand them to a rider, and a ready screen shows which orders wait for collection.
- A shop can stop its own new online orders until its next opening.
- A free POS for counter and phone sales. It keeps working offline and sends the sales when the server answers again.
- Menu editor with options, hidden items and reordering. Menu changes wait for an admin's review; price changes show at once.
- Weighed items for butchers and fishmongers: the shop records the real weight, with tolerance rules and a call to the customer when an item comes up short.
- Stock tracking with ingredients, recipes, purchases, waste and blind counts. It never blocks an order.
- Promotions the shop pays for, with a report for each one, and replies to customer reviews.
- Staff accounts with five roles, sales summaries and a monthly summary.

**Riders**
- Sign-up with document upload. An admin reviews each paper, and an expired paper stops new orders until a renewed one is accepted.
- Delivery offers go to one rider at a time, nearest first, with a time limit to accept and an optional auto-accept.
- Availability slots, a cash ledger of the money the rider holds, an SOS button and a performance view.

**Operations team**
- Dispatch board: automatic dispatch with a pause per zone, manual assignment and held orders when no rider is online.
- Zones drawn on a map, each with its own fees, riders and staff. A zone manager sees only their own zones.
- Cash tracking from customer to rider to shop to platform, with counted handovers, payout runs and a lost-cash process.
- A daily message to the owner says who holds the cash, with alerts when someone holds too much or for too long, a zone misses its weekly count, or money is not banked.
- Expenses, profit and loss, and fee statements per zone.
- Customer, shop and rider management: onboarding, document review, suspension, merging duplicate customers and point adjustments that need approval.
- A support inbox for all three sides, disputes, refunds and moderation of ratings and photos.
- Marketing banners and campaigns with a weekly cap per customer, and an editor for the loyalty rules.
- Scorecards for shops, riders and customers, alerts routed by type, a risk queue and an audit log of every change.

**Across the platform**
- Every order is paid in cash, by design. Amounts are stored in millimes and the prices in force are stamped on each order.
- Privacy consent per version of the notice, account deletion, and scheduled erasure: a blocked account's phone number goes after 24 months.
- Accessibility checks against RGAA 4.1.2, the French accessibility standard.
- A local guide called City, built in parts. Each part has a switch per zone that starts off:
  - places, notices, a marketplace, and lost and found;
  - licensed taxi booking, with drivers on a role in the rider app, booking for someone else, and an SOS that keeps retrying without internet until it is received;
  - event tickets sold at shop counters, with signed QR codes;
  - scheduled house visits with dated photo reports, for families who live abroad;
  - urgent help (breakdown, tow, locksmith) that only checked pros answer;
  - seven seasonal modules, such as back to school and the olive harvest.

## Architecture

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.svg"><img src="docs/diagrams/architecture.svg" alt="Architecture diagram: mobile and web apps call the Laravel API and a Socket.IO server; the API uses MySQL and Firebase push; infra tooling deploys the API and the server."></picture>

Each box exists as a repository: `food-api`, `ghostws`, `food-client`, `food-shop`, `food-admin`, `ghostclient`, `ghostshopapp`, `ghostriderapp`, `ghostadminapp`, `ghost-infra`. They are private. The code I wrote by hand from 2019 to 2023 is public: [Food](https://github.com/mkhinini-motaz/Food) (the API), [food-ws](https://github.com/mkhinini-motaz/food-ws) (realtime), [food-client](https://github.com/mkhinini-motaz/food-client), [food-shop](https://github.com/mkhinini-motaz/food-shop), [deliveryapp](https://github.com/mkhinini-motaz/deliveryapp) and [ghostclient](https://github.com/mkhinini-motaz/ghostclient). The API serves five JWT surfaces (customer, shop, rider, taxi driver, admin). The realtime server uses the Socket.IO Redis adapter. Push goes through Firebase.

## Simulation testing

Before a feature lands, a simulated town plays a whole evening against the real platform. Bots act as customers, shop staff, riders and admins, and make the same HTTP and Socket.IO calls as the apps.

They run against the real API, queue worker, scheduler and realtime server, in a copy with its own database, Redis and ports. Text messages and push notifications go to a file, and the tools refuse any database whose name does not mark it as a simulation copy.

![How a simulation run works: a town of 6 zones, 50 shops, 72 riders and 890 customers; bots play customers, shop staff, riders and admins against an isolated copy of the platform with its own database; a checker tests rules during and after the run and writes a report; a real finding becomes a failing API test, then the fix, and the next run replays the same seed](media/simulation.svg)

A checker watches every run and writes a report: what broke, response times per endpoint, and a night report per zone. A real finding becomes a failing API test first, then the fix. Every feature's spec names its simulator change, or says why it needs none.

- **The town:** 6 zones drawn from real town boundaries, 50 shops with real-style menus and opening hours, 72 riders and 890 customers.
- **Scripts:** 48 order scripts, 416 world events and 20 abuse cases. Examples: a double-tapped checkout, a rider who ignores an offer, a promo code used twice, nobody at the door.
- **Modes:** a smoke run of every script, busy evenings, a played week, a 45-minute load test at 300 orders an hour, and chaos runs that restart Redis, the realtime server, the queue and the API.
- **Checks during the run:** order states only move forward, a shop never sees a customer's phone number, each zone charges its own fee, a closed zone takes no order.
- **Checks after the run:** nothing is stuck, every app shows the same status and total, cash and points balances add up, and every refusal message exists in all five languages.
- **Bugs it found:** a double-tapped checkout placed two orders, a rider's offer showed the customer's phone number, and a race between two jewelry reservations returned a server error. Each now has a test.
- **Scale:** one smoke run on 21 November 2026 played 70 orders and sent 64,357 API requests in 39 minutes.
- **Coverage:** on 29 December 2026 the bots completed 1,392 of the API's 1,405 routes and met 1,077 of its 1,193 refusal messages. The rest each have a written reason, and a nightly check fails on a new gap.
- **A person at the desk:** someone runs one zone for an evening while bots play its customers, shops and riders. A scorecard then lists what was handled on time, late or missed, and the cash.
- **Emulator walks:** 25 written walks drive the four phone apps on an Android emulator, from order to delivery, with Arabic and large-text passes. The round of 29 December found that a closed Android app showed no notifications, because the priority was set where Firebase ignores it. It is fixed, with a test.

I turned the method into a public Claude Code skill: [simulate](https://github.com/mkhinini-motaz/simulate). It reads a project's routes and roles, writes the rules with their sources, generates the bots, keeps the same database guard, and counts a finding only when a failing test proves it.

## Things worth a look

- **Five UI languages**, including Tunisian Derja in Arabic and in Latin script, with right-to-left layout (five locale files in the API and in the customer app).
- **Role-based access:** 16 admin roles, 70 named permissions and 5 shop roles. The API checks permissions in middleware and answers 403 when a role lacks one.
- **Admin switches:** the operations team turns features on and off from the admin apps, with no deploy, and each change records who made it:
  - automatic dispatch, per zone;
  - ordering in one zone or everywhere, now or on a schedule;
  - each loyalty rule, and the City sections per zone;
  - 189 limits, such as how long a rider has to accept an offer.
- **Tests:** 11,843 automated tests: 5,664 in the API, 5,356 across the four React Native apps (1,914 customer, 1,217 merchant, 600 rider, 1,625 admin), 499 browser tests in the three web apps, 168 for the realtime server and 156 for the simulator.
- **Quality gates:** a pre-push hook runs the secret scan, the dependency audit, the unit tests and PHPStan (with a baseline) on the commit being pushed. A release also builds, scans and tests the container images. All of it runs on my own machine, not on GitHub Actions.
- **Every test, every night:** at 04:00 all ten suites, the browser tests and the simulator run, and a summary says what failed. New web pages are opened in English and Arabic with no test written for them.
- **One motion system:** the four phone apps share one set of animation components, the web apps another. The server can reduce or stop motion for one app, platform or build, with no release.
- **Readable without an agent:** each of the ten repositories has an architecture page of at most 150 lines, written for people: a folder map, one flow from start to end, and a first change to try. A push fails when a page misses a folder or names a path that does not exist.

## Checking money, security and accessibility

| Check | What it does | Result |
|---|---|---|
| Money audit | Follows every amount through the API, seven apps and the simulator | Real bugs found and fixed, each with a test |
| [Mutation testing](https://infection.github.io/) | Breaks the money code on purpose to see if a test notices | 48 files; order pricing went from 77% to 91% caught |
| Coverage | Lines run by the tests | API 89.5%, realtime server 99.4%, phone apps 25 to 39% |
| [Fuzzing](https://schemathesis.readthedocs.io/) | Sends generated requests to every documented endpoint | Server errors found and fixed |
| [ZAP](https://www.zaproxy.org/) and [Trivy](https://trivy.dev/) | Scan the web apps, the API and the release images | A new finding fails the command |
| First load | Weighs each page of the customer web app after a production build | Pages over 380 KB: 30 of 112 before, none after |
| Load | 621 orders under production's memory limits | 95% of checkouts within 86 ms |
| Two requests at once | Sends the same refund, dispute or handover twice at the same moment | A refund next to a dispute had paid one order back twice. The state is now checked again under a row lock, with tests |
| Query review | Records what a test run asks the database | Seven kinds of list ran a query per row and now read once; a test counts the queries |
| Database pre-mortem | Assumes outages and lost data after launch, then looks for the cause in the code and server files | Seven fixes built, such as hourly snapshots, a time limit on long reads and a safer restore |
| Accessibility | Audit against RGAA 4.1.2, plus [axe](https://github.com/dequelabs/axe-core) on the web apps | Fixes in all seven apps |

## Screens

Phone apps:

| Customer app, Arabic home | Customer app, Arabic cart | Customer app, dish options |
|:---:|:---:|:---:|
| ![Customer app home in Arabic](media/screens/customer-app-ar-home.png) | ![Customer app cart in Arabic](media/screens/customer-app-ar-cart.png) | ![Dish options in French](media/screens/customer-app-fr-options.png) |
| **Customer app, loyalty points** | **Shop app, POS** | **Shop app, offline sale** |
| ![Loyalty points and promo-code shop in French](media/screens/customer-app-fr-loyalty.png) | ![Shop POS in French](media/screens/shop-app-fr-sell.png) | ![Shop POS keeping a sale offline](media/screens/shop-app-en-offline-sale.png) |
| **Rider app, route** | **Rider app, papers** | **Admin app, Derja** |
| ![Rider route with an expired-paper banner](media/screens/rider-app-en-route-home.png) | ![Rider documents](media/screens/rider-app-papers.png) | ![Admin app in Tunisian Derja](media/screens/admin-app-derja-rtl.png) |

Web apps:

| Admin web, control centre | Shop web, sales overview |
|:---:|:---:|
| ![Admin control centre](media/screens/admin-web-en-control-centre.png) | ![Shop sales overview](media/screens/shop-web-overview.png) |
| **Customer web, Arabic menu** | **Customer web, loyalty and promo codes** |
| ![Customer menu in Arabic](media/screens/customer-web-ar.png) | ![Customer loyalty page](media/screens/customer-web-en-loyalty-promo.png) |

All data in the screenshots is test data.

## How I work with a coding agent

Since September 2026 most commits are written with Claude Code and carry a co-author trailer. I do not hide that: `git log` shows it.

What I do: product decisions, architecture, the rules files the agent reads, and review of what it produces. The agent types much of the code; I decide what the code is for and whether it is right.

Each feature starts from a spec I decide: a task page with the goal, the acceptance criteria and a table of decisions. Big features also get a versioned build spec; the one for the City platform reached version 16, with 161 numbered decisions. Then comes a plan, the agent builds it in slices, and reviews check each change against the spec.

Where I overrode the agent:

- **Inventory never blocks an order.** The agent's first inventory build let a shop's stock count refuse orders. I had it removed: a count typed in wrong must not turn customers away. A test pins it.
- **No platform fee on POS orders.** The agent read a zero fee on a shop's own POS orders as a bug and charged it. I reverted that: the platform never bills a shop's POS sales.
- **Admin invites by SMS.** A task spec said to send admin password invites by email. I chose SMS, because most people who use apps like these in Tunisia do not use email.
- **grep over a code graph.** I A/B-tested a code-graph tool for my agents against plain grep: the same tokens, 28% slower, and blind to parts of Laravel. I dropped it as the default.

My own tooling around it:

- custom subagents: a `worker` agent ([public](https://github.com/mkhinini-motaz/claude-code-session-toolkit/tree/main/worker-agent)) and ten business-advisor agents ([public as founder-advisors](https://github.com/mkhinini-motaz/founder-advisors));
- hooks: a git guard, docs-size limits, and state restore after context compaction;
- command-line tools, written by Claude Code: a token-usage report from session transcripts, cost per subagent, a docs-size checker, a dev-server reaper (public in [claude-code-session-toolkit](https://github.com/mkhinini-motaz/claude-code-session-toolkit));
- a harness audit that reads the session transcripts, proposes changes to the rules and tools, and re-measures each one about two weeks later ([public](https://github.com/mkhinini-motaz/claude-code-session-toolkit/tree/main/skills/harness-audit));
- an eval suite for the advisor agents: each gets a question set, a judge model checks every answer against a checklist, with a no-advisor baseline and repeated trials.

## Videos

- [21 s demo](https://mkhinini-motaz.github.io/ghostchef/#demo)
- Order film, 84 s: [English](https://mkhinini-motaz.github.io/ghostchef/#order-en), [French](https://mkhinini-motaz.github.io/ghostchef/#order-fr), [Arabic](https://mkhinini-motaz.github.io/ghostchef/#order-ar)
- Cartoon film, 106 s: [English](https://mkhinini-motaz.github.io/ghostchef/#cartoon-en), [French](https://mkhinini-motaz.github.io/ghostchef/#cartoon-fr), [Arabic](https://mkhinini-motaz.github.io/ghostchef/#cartoon-ar)

The films show the planned launch in M'saken, which a local partner would run; the platform is not live yet.

## Status

In development, not launched. The code is private.

Links: [LinkedIn](https://www.linkedin.com/in/moatez-mkhinini) and [GitHub](https://github.com/mkhinini-motaz).

## How these numbers were measured

Tests, commits, simulator scripts and coverage, roles, permissions, shop kinds and admin limits on 29 December 2026, everything else on 21 November 2026 unless a line says otherwise, in the private repositories.

- Commits: `git log develop` in each of the ten repositories, summed per year. A commit counts as agent-assisted when its message has a `Co-Authored-By: Claude` line (7,611 of 7,837, counted to 10:30 that day). The chart is the running total per month of the same log.
- Tests: the totals each suite printed in the nightly run of 29 December 2026 (PHPUnit, with each data set counted; Jest; `node --test`; Playwright). One API test was skipped and three browser tests failed: two look for a test rider by a name that changed on 27 December, and the third is not traced yet.
- Checks: that night, 418 other check runs, such as page weight or dialog buttons, all passed. They are not counted as tests.
- Coverage: PHPUnit with pcov, `node --test --experimental-test-coverage` and `jest --coverage`, 30 November 2026. Mutation figures: Infection, 14 and 15 December 2026. Load run: 2 December 2026. First load: gzip, 24 December 2026.
- Roles and permissions: `Admin::ROLES` (16), the permission names in the API's `Permission` class (70) and the shop-user roles (5). Shop kinds: `Shop::CATEGORIES` (18) and `SERVICE_CATEGORIES` (9, one of them "other"). Admin limits: 189 of the 233 entries in the platform settings catalogue; the other 44 are on/off switches.
- Locales: the five `*.json` files in the API's `resources/lang` and the customer app's `src/i18n`.
- Simulator coverage: the union of two runs, the full one of 29 December 2026 and one of 27 December.
- Simulator: scripts counted by loading `scenarios.mjs` and `fraud.mjs` in Node; the town from the zone table in the simulator's README; the smoke run from its `summary.md`. Walks: `ls ghost-infra/emu/walks/*.md | wc -l` (25).
- Restaurant pages: follower counts and the Google rating as the pages showed them on 21 November 2026.
- Video lengths: `ffprobe`. Orders per day (200+ at peak) and the restaurant dates are my own records, not a command.
