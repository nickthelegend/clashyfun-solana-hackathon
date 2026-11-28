<p align="center">
  <img src="docs/readme/hero.webp" alt="Clashy: Clash 1v1. Squad up. Play 150+ games. The indigo clay fighter faces off against LASER, the red rival." width="100%">
</p>

<h3 align="center">Two players. One coin. Sixty seconds. The better call takes the pot.</h3>

<p align="center">
  Clashy is a mobile-first PvP trading game on Solana. Call a coin up or down against a friend, squad up and trade a
  shared chest by vote, or warm up on 151 practice games that run on live prices. The live part of every clash runs on
  <b>MagicBlock's Ephemeral Rollup</b>: the coin is rolled by VRF, calls are sealed inside a TEE, a crank scores every
  second, and a Magic Action pays the winner on Solana.
</p>

<p align="center">
  <a href="https://explorer.solana.com/address/FQKy8fTDjciqwzTfo5Ae7Qt6iT3Fi9fhtY6aR2gg1wdS?cluster=devnet"><img alt="Solana devnet" src="https://img.shields.io/badge/Solana-devnet-9945FF?logo=solana&logoColor=white"></a>
  <a href="docs/MAGICBLOCK.md"><img alt="MagicBlock Ephemeral Rollup (TEE)" src="https://img.shields.io/badge/MagicBlock-Ephemeral%20Rollup%20%C2%B7%20TEE%20%C2%B7%20VRF-5B6CFF"></a>
  <a href="TESTING.md"><img alt="56 of 56 tests pass (Nov 26 local run)" src="https://img.shields.io/badge/tests-56%2F56%20pass%20(Nov%2026)-30d158"></a>
  <a href="https://github.com/nickthelegend/clashyfun-solana-hackathon/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/nickthelegend/clashyfun-solana-hackathon/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-f0468c"></a>
</p>

<p align="center">
  <b><a href="https://clashy-play.vercel.app">Play in the browser</a></b> &nbsp;·&nbsp;
  <b><a href="https://clashy.fun/download">Android APK</a></b> &nbsp;·&nbsp;
  <b><a href="https://clashy.fun">clashy.fun</a></b> &nbsp;·&nbsp;
  <a href="#watch-the-demo">Demo video</a> &nbsp;·&nbsp;
  <a href="docs/TECHNICAL.md">Technical README</a>
</p>

> **Everything here runs on Solana devnet with test USDC. No real money moves anywhere.** The APK is a devnet beta
> (GitHub release [`v0.1.0-devnet-beta`](https://github.com/nickthelegend/clashy/releases/tag/v0.1.0-devnet-beta),
> 118 MB). The web app is live at **https://clashy-play.vercel.app** (sign in with email or Google; the relay, crank,
> chat server and indexer run on a hosted server). `play.clashy.fun` will point to the same app once its DNS record is
> added.

---

## Watch the demo

<p align="center">
  <a href="docs/media/clashy-dev3pack.mp4"><img src="docs/readme/demo-poster-dev3pack.jpg" alt="Clashy demo, 2:16: Ana loses 5 USDC and Ben wins 9.70 USDC in a 60-second SOL clash on Solana devnet" width="88%"></a>
</p>

**[Dev3pack demo (2:16, 1080p)](docs/media/clashy-dev3pack.mp4)** · the extended cut is
**[the full film (5:27)](docs/media/clashy-demo.mp4)**.

It is one story. Two friends, Ana and Ben, each think they read the market better, so they settle it on Clashy. Ana
opens a 5 USDC clash, Ben takes it, MagicBlock VRF rolls SOL, both call in secret (Ana up, Ben down), sixty seconds
are scored on the rollup and Ben is paid 9.70 USDC. Then they team up as a squad, fight a squad war, trash-talk in
squad chat and play the arena. Every app shot is a live recording on Solana devnet and MagicBlock's TEE rollup on
Nov 27, 2026, made in iOS Simulators running the Clashy web app from the home screen with fresh test wallets. The
transaction trails are in [`chain/evidence/`](chain/evidence/) (`devnet-proof-nov27-ios-duel2.txt` is the clash). The
end card was re-rendered on Nov 29 to say the Android APK is out (it was published after the film was cut); nothing
else in the cut changed.

## Three ways to play

| | | |
|:--:|:--:|:--:|
| <img src="assets/mobile/tile-duel.webp" width="120" alt=""> | <img src="assets/mobile/tile-war.webp" width="120" alt=""> | <img src="assets/web/market-cube.webp" width="120" alt=""> |
| **Clash 1v1** | **Squad up** | **Play 150+ games** |
| Stake from $5. One coin is rolled for both of you. Each calls up or down in secret, 60 s run live, the better call takes the pot minus a 3% rake. Same P&L? Both stakes come back. Also: perps clashes with leverage and Royale for up to 16 players. | Pool USDC in one shared chest. Members propose calls and vote, weighted by chest shares; the captain places them. Then stake part of the chest against a rival squad: the better return takes both stakes. | 151 practice games on live Phoenix, Pacifica and Jupiter prices with paper money: tap trading, drawing the next 30 s, liquidation games, cash-outs, races and quizzes. Off chain on purpose: free and instant. |

## A clash, start to finish

<p align="center">
  <img src="docs/readme/clash-settle.webp" alt="The last seconds of a live clash on two phones, then You lost -5.00 USDC on Ana's phone and You won +9.70 USDC on Ben's" width="62%">
  <br><sub>The bell rings on both phones at once: Ana −5.00 USDC, Ben +9.70 USDC. Recorded on devnet, Nov 27.</sub>
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/readme/clash-1-stake.jpg" alt="Ana waits for a rival while Ben sees her open clash"><br><b>1. Stake.</b> Ana opens a 5 USDC clash; it waits in escrow on Solana. Ben sees it under Open clashes.</td>
    <td width="50%"><img src="docs/readme/clash-2-vrf-roll.jpg" alt="Solana rolled by MagicBlock VRF, and the SOL chart with UP and DOWN"><br><b>2. Roll.</b> MagicBlock VRF rolls the coin for both: Solana. Each sees the coin's chart before calling.</td>
  </tr>
  <tr>
    <td><img src="docs/readme/clash-3-sealed.jpg" alt="Up · sealed on Ana's phone, the 60-second clock on Ben's"><br><b>3. Seal.</b> Ana's call is locked inside MagicBlock's private rollup (TEE); Ben can't read it until he locks too.</td>
    <td><img src="docs/readme/clash-4-live.jpg" alt="The live clash with the clay fighters and a red SOL line"><br><b>4. Fight.</b> A crank scores the clash every second on the rollup. Fighters, taunts and the live line on both phones.</td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="docs/readme/clash-5-payout.jpg" alt="You lost -5.00 USDC and You won +9.70 USDC, with How this clash ran" width="62%"><br><b>5. Paid.</b> SOL 73.32 → 73.30. Ben called down and is paid 9.70 USDC on Solana by a Magic Action (net +4.70 on his 5 USDC stake). Each result screen lists how the clash ran.</td>
  </tr>
</table>

## Squads, wars and squad chat

<table>
  <tr>
    <td width="50%"><img src="docs/readme/squad-1-chest.jpg" alt="Add to the chest keypad and the squad page"><br><b>One chest.</b> Members deposit USDC into the squad's program-owned chest and get chest shares.</td>
    <td width="50%"><img src="docs/readme/squad-2-war.jpg" alt="Squad war 1:57, moon-pack-c7 vs night-owls-kvob"><br><b>Squad war.</b> 5 USDC from each chest; both squads trade by vote until the clock runs out.</td>
  </tr>
  <tr>
    <td><img src="docs/readme/squad-3-settle.jpg" alt="Final bell 0:00, -0.05% vs -0.27%, Settle the war"><br><b>Final bell.</b> Both squads called SOL down; −0.05% beats −0.27% and the better return takes both stakes.</td>
    <td><img src="docs/readme/leaderboards.jpg" alt="Leaderboards read from Solana: players and squads"><br><b>Leaderboards.</b> Read from Solana: players by points from on-chain clashes, squads by real P&amp;L.</td>
  </tr>
</table>

<p align="center">
  <img src="docs/readme/squad-chat-two-phones.webp" alt="Squad chat #general on two phones: a message and MagicBlock stickers arrive on both" width="62%">
  <br><sub>Squad <code>#general</code> on the MagicBlock rollup, with clay MagicBlock stickers. Ben's reply lands on Ana's phone.</sub>
</p>

## The arena: 151 games on live prices

<p align="center">
  <img src="docs/readme/games-151-zoom.webp" alt="All 151 practice games playing at once in one grid, zooming out from a single game" width="100%">
  <br><sub>All 151 games, each recorded live for about 10 s at phone size with its buttons pressed by a script, zooming out from one game.</sub>
</p>

<table>
  <tr>
    <td width="25%" align="center"><img src="docs/readme/tap-grid.webp" alt="Tap Grid: tapping multiplier cells ahead of the live Bitcoin line"><br><b>Tap Grid</b><br><sub>Full screen. Tap cells ahead of the live line.</sub></td>
    <td width="25%" align="center"><img src="docs/readme/draw-the-line.webp" alt="Draw the Line: drawing the next 30 seconds of Bitcoin against Clashy Bot"><br><b>Draw the Line</b><br><sub>Draw the next 30 s; every touch of the real price scores.</sub></td>
    <td width="50%" align="center"><img src="docs/readme/games-favourites.jpg" alt="Six favourites: Tap Grid, Pump or Dump, Knockout, Move Roulette, Flip, Price Tower"><br><b>A few favourites</b><br><sub>Tap Grid, Pump or Dump, Knockout, Move Roulette, Flip, Price Tower.</sub></td>
  </tr>
</table>

### Also on the web

<table>
  <tr>
    <td width="50%"><img src="docs/readme/web-play.jpg" alt="Clashy web app Play page: Clash, Squad war, Royale, Perps clash"></td>
    <td width="50%"><img src="docs/readme/web-games.jpg" alt="Clashy web app Games page with 151 games by category"></td>
  </tr>
  <tr><td colspan="2" align="center"><sub>The same Expo build in a desktop browser: the Play tab leads with PvP, and the catalog filters all 151 games.</sub></td></tr>
</table>

### Receipts on Solana Explorer

<table>
  <tr>
    <td width="50%"><img src="docs/readme/proof-escrow-open.jpg" alt="OpenDuel transaction on Solana devnet"><br><sub>Escrow: <code>OpenDuel</code> on Solana devnet, fee paid by Clashy's relay (players hold 0 SOL).</sub></td>
    <td width="50%"><img src="docs/readme/proof-vrf-roll.jpg" alt="Coin roll transaction whose fee payer is MagicBlock's VRF oracle"><br><sub>Coin roll: the callback is signed by MagicBlock's VRF oracle <code>vrfkfM4u…</code>.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/readme/proof-sealed-call.jpg" alt="LockPickSession on MagicBlock's TEE rollup, fee 0"><br><sub>Sealed call: <code>LockPickSession</code> on MagicBlock's TEE rollup, signed by a session key, fee 0.</sub></td>
    <td><img src="docs/readme/proof-crank-tick.jpg" alt="Crank tick 61 of 61 on the rollup, fee 0"><br><sub>Crank tick 61 of 61, fee 0 on the rollup. The finishing tick commits and undelegates the duel, and a Magic Action pays out on Solana.</sub></td>
  </tr>
</table>

## How a clash runs on MagicBlock

```mermaid
sequenceDiagram
    autonumber
    actor A as Ana
    actor B as Ben
    participant S as Solana devnet<br/>program clashy
    participant V as MagicBlock VRF
    participant R as MagicBlock TEE rollup<br/>(devnet-tee)
    A->>S: open_duel (5 USDC into the escrow PDA)
    B->>S: join_duel (5 USDC)
    S->>V: request_coin_roll
    V-->>S: coin_roll_callback (signed by the VRF oracle): SOL
    S->>R: delegate the duel and the private pick accounts
    A->>R: lock_pick_session (sealed in the TEE)
    B->>R: lock_pick_session (sealed in the TEE)
    R->>R: start_private_duel schedules a crank
    loop every second for 60 s
        R->>R: tick_duel scores both calls at the oracle price
    end
    R->>S: finishing tick: commit + undelegate, cancel the crank
    S->>B: Magic Action settle_duel pays 9.70 USDC (pot minus 3% rake)
```

Players hold USDC and 0 SOL: Clashy's sponsor relay pays every Solana fee and rent, and in-game moves are signed by a
MagicBlock session key kept on the device for 6 hours. A tie (equal P&L) refunds both stakes with no rake
(`finish_duel` sets winner 3). Royale uses the same pieces (VRF coin, `call_round_session`, `tick_round`, a Magic
Action that pays the survivors). Squads, chests and wars settle on Solana at Clashy's crank-pushed price feed, and
squad chat channels are delegated to the rollup. Step by step: [docs/MAGICBLOCK.md](docs/MAGICBLOCK.md).

## MagicBlock proof

One row per MagicBlock feature: where it is in the program and one devnet transaction that shows it (each one read
back with `getTransaction`). Solana links open on devnet; rollup links open MagicBlock's TEE rollup through Explorer's
custom-RPC setting.

| Feature | Code | Devnet transaction |
|---|---|---|
| Delegation to the TEE rollup | `delegate_private_duel` ([lib.rs:2075](chain/programs/clashy/src/lib.rs#L2075)) | [`WdtSjg2a…`](https://explorer.solana.com/tx/WdtSjg2a61LVRNT4i6g8mbFMCZMkvLb1DkKzf8SgQYY1jUV9TJCoGFjuhFLaFHM61FoBXvDiF82MbnqPWyoKHyn?cluster=devnet) DelegatePrivateDuel (Solana) |
| VRF coin roll | `request_coin_roll` / `coin_roll_callback` ([lib.rs:1067](chain/programs/clashy/src/lib.rs#L1067), [:1095](chain/programs/clashy/src/lib.rs#L1095)) | [`2Zw2y1eK…`](https://explorer.solana.com/tx/2Zw2y1eKtUcCwezCpjLyhn5JJwTBTTaf9d1yKAdpAR7a4dd4xUEBG19TTk2BbsM4VkjzjD75QZDFpNHpkTXe2v71?cluster=devnet) CoinRollCallback, signed by MagicBlock's VRF oracle `vrfkfM4u…` (Solana) |
| Private ER (TEE) pick | `lock_pick_inner` ([lib.rs:314](chain/programs/clashy/src/lib.rs#L314)), `lock_pick` ([:2091](chain/programs/clashy/src/lib.rs#L2091)) | [`5XprAGcb…`](https://explorer.solana.com/tx/5XprAGcb1V3TPCXuPhsKAnhNbyru2jHbvwoeobFHdhjS6fbu9dgNqC4fgjcApU37z7SnVUmzPUcCPMdMuJQ4axL7?cluster=custom&customUrl=https%3A%2F%2Fdevnet-tee.magicblock.app) LockPick (rollup) |
| Session keys | `check_session` ([lib.rs:368](chain/programs/clashy/src/lib.rs#L368)), `lock_pick_session` / `call_round_session` ([:2099](chain/programs/clashy/src/lib.rs#L2099), [:2107](chain/programs/clashy/src/lib.rs#L2107)) | [`39c58MZ8…`](https://explorer.solana.com/tx/39c58MZ8THhCZHWRewCmX3mBxSq5FrbVXR27MSdZgLrZTY5RQPErDWgWac5tizxNsovtXJeLm8hYUicVqymgojTT?cluster=custom&customUrl=https%3A%2F%2Fdevnet-tee.magicblock.app) CallRoundSession, signed by the relay and the player's session key (rollup, Nov 26) |
| Crank scheduled (ScheduleTask) | `schedule_ticks` ([lib.rs:2227](chain/programs/clashy/src/lib.rs#L2227)), called by `start_private_duel` ([:2116](chain/programs/clashy/src/lib.rs#L2116)) | [`45DauMxT…`](https://explorer.solana.com/tx/45DauMxTGoQnq3frKWPY48KR8b7pXAjsyTrBFKgfzuR7NrpaAFY56rvUcqEmDi8CL7EtMhfput8vkWz2Uh2NJ7r2?cluster=custom&customUrl=https%3A%2F%2Fdevnet-tee.magicblock.app) StartPrivateDuel, logs `Scheduled task request with ID …` (rollup) |
| Crank tick + oracle price | `tick_duel` ([lib.rs:1964](chain/programs/clashy/src/lib.rs#L1964)); `read_price` accepts MagicBlock's oracle owner `PriCems5…` ([price.rs:41](chain/programs/clashy/src/price.rs#L41)) | [`4NHsJ6eh…`](https://explorer.solana.com/tx/4NHsJ6ehn78NCT9j285LXHCP7zduBmNkbLp75R4BucrAsaENDMD7YETCX8BBVVfw9gQ2eLynoNHBNM4cNuEuUL26?cluster=custom&customUrl=https%3A%2F%2Fdevnet-tee.magicblock.app) TickDuel, signed by the TEE validator `MTEWGuqx…`, reads the ETH oracle account `5vaYr1hp…` (rollup) |
| Crank cancelled (CancelTask) | `cancel_ticks` ([lib.rs:2215](chain/programs/clashy/src/lib.rs#L2215)) | [`5XckXUfd…`](https://explorer.solana.com/tx/5XckXUfdGfgS3iNWzBR5oa9Uw6SKFLTJ4xwbykXPtA3dUxsPtx2ZCzKRbLoP7ZQaitVN45CY14ebCHwUaS411abN?cluster=custom&customUrl=https%3A%2F%2Fdevnet-tee.magicblock.app) the finishing TickDuel, logs `Successfully added cancel request for task …` (rollup) |
| Magic Action: duel payout | `settle_duel_action` ([lib.rs:215](chain/programs/clashy/src/lib.rs#L215)), attached after commit and undelegate in `tick_duel` ([:1998](chain/programs/clashy/src/lib.rs#L1998)) | [`3TRqj5wU…`](https://explorer.solana.com/tx/3TRqj5wUv7Euxm2kSfToEiKrrMvjnzgCzF3UQDQLQGkL4LcTNQ37nfwwvhJrbgABAwRA7SdcNHLuSgrvL9vfCMC5?cluster=devnet) ProcessUndelegation + SettleDuel, signed by the TEE validator `MTEWGuqx…` (Solana) |
| Magic Action: Royale payout | `settle_tournament_action` ([lib.rs:242](chain/programs/clashy/src/lib.rs#L242)), attached in `tick_round` ([:2038](chain/programs/clashy/src/lib.rs#L2038)) | [`KauWRCg6…`](https://explorer.solana.com/tx/KauWRCg6xyYhYCB4zuWN75UxYVQfVfGWBBgg9iqnhKDh1B4a177is8b3Z4e9h2aMh3KDmjRVXT5F5w5jNWACi87?cluster=devnet) ProcessUndelegation + SettleTournament, signed by the TEE validator `MTEWGuqx…` (Solana, Nov 26) |

Full trails, the first-deployment duel and every evidence file: [docs/TECHNICAL.md](docs/TECHNICAL.md#magicblock-proof)
and [docs/README.md](docs/README.md#evidence).

### Devnet deployment

| Piece | Address |
|---|---|
| Program `clashy` (Anchor) | [`FQKy8fTDjciqwzTfo5Ae7Qt6iT3Fi9fhtY6aR2gg1wdS`](https://explorer.solana.com/address/FQKy8fTDjciqwzTfo5Ae7Qt6iT3Fi9fhtY6aR2gg1wdS?cluster=devnet) (deployed Nov 22, upgraded four times on Nov 25, 2026) |
| Test USDC (stake currency, no value) | [`8Jb66CfujsctN5VuoqJWBjhQcz2G7MZAtszgAziJEXiN`](https://explorer.solana.com/address/8Jb66CfujsctN5VuoqJWBjhQcz2G7MZAtszgAziJEXiN?cluster=devnet) |
| Ephemeral Rollup | `https://devnet-tee.magicblock.app` (MagicBlock Private ER, TEE validator `MTEWGuqxUpYZGFJQcp8tLN7x5v9BSeoFHYWQQ3n3xzo`) |
| VRF queue | [`Cuj97ggrhhidhbu39TijNVqE74xvKJ69gDervRUXAxGh`](https://explorer.solana.com/address/Cuj97ggrhhidhbu39TijNVqE74xvKJ69gDervRUXAxGh?cluster=devnet) |
| Fee sponsor (relay) | [`AjdLmw9hedd9o1ATPRRQgxQKUDRop2Lmz79krZLEP4Hz`](https://explorer.solana.com/address/AjdLmw9hedd9o1ATPRRQgxQKUDRop2Lmz79krZLEP4Hz?cluster=devnet) |

Keeper, oracle accounts, upgrade transactions and who can change the program: [docs/DEVNET.md](docs/DEVNET.md) and
[docs/TECHNICAL.md](docs/TECHNICAL.md#devnet-deployment).

## Tests

**56 tests in 10 suites, 56 pass, 0 fail** (local MagicBlock stack, re-run Nov 26, 2026). Nothing on chain is
mocked: the suites run the real program against MagicBlock's own validator 1.1.1, delegation program and
`vrf-oracle`, and every test player holds 0 SOL. Details, commands and logs: [TESTING.md](TESTING.md).

| Suite | Tests | Result |
|---|---:|---|
| Program unit tests (`cargo test -p clashy --lib`) | 13 | 13 pass |
| MagicBlock: cranks, keeper, Magic Actions, private picks, keeper abuse | 4 | 4 pass |
| End to end: duel, challenge board, VRF, clans and wars, Royale | 5 | 5 pass |
| Perps: 25x vs 25x, 50x liquidation, leverage cap | 3 | 3 pass |
| Names, limits, Stash, calls and chat, squads | 9 | 9 pass |
| Void: a live duel nobody finishes refunds both stakes | 1 | 1 pass |
| Sponsor relay: refusals, withdrawals, forged Privy token, 0-SOL `init_player` | 5 | 5 pass |
| Practice clash vs Clashy Bot | 5 | 5 pass |
| Practice order-book perps on live Phoenix and Pacifica books | 7 | 7 pass |
| Social server (DMs, follows, archive) | 4 | 4 pass |

On devnet's TEE rollup the MagicBlock suite passed 4/4 on Nov 25 (`chain/evidence/devnet-mb-cancel.log`). CI runs
the program unit tests and the social server tests on every push. The app and the 151 practice games have no
automated test suite; they are covered by the devnet trails and the film ([TESTING.md](TESTING.md#no-automated-tests)).

## Built before vs during Dev3pack

Dev3pack's rules allow pre-existing code from your own Solana projects if the README says what was built before and
during the event. Clashy was started on **Nov 15, 2026** for MagicBlock's Solana Blitz v10. Commit times below are
author times in UTC (`git log --date=iso`); the cut-off is **Nov 27, 2026 00:00 UTC**.

| When | Commits | What |
|---|---:|---|
| **Before** Dev3pack: Nov 15 09:43 to Nov 26 23:11 UTC | 206 | Everything that makes Clashy a game: the Anchor program (duels, perps, Royale, squads, chests, wars, Stash; delegation, VRF, cranks, the keeper, Magic Action payouts, private TEE picks, MagicBlock oracle prices, session keys), its devnet deploy (Nov 22) and four upgrades (Nov 25); the sponsor relay and social server; the Expo app with its tour, chat, stickers, squads and 150 practice games; the clay art, the 30 sprite animations and the landing page; the security audit; all 56 tests and the Nov 22–26 devnet runs, including the Nov 26 games filmed for the first demo films |
| **During** Dev3pack: Nov 27, 00:03 to 13:27 UTC | 28 | App (22 files, +415/−37): the coin's chart on the pick screen before you call (clash and Royale), the tie rule on the pick screen, the Clash again fix, Tap Grid full screen, **Draw the Line** (game 151) and its tour, the Web Crypto polyfill for phones. `chain/scripts/close-war-trades.ts` and the Royale and squad proof scripts. The tagline "Clash 1v1. Squad up. Play 150+ games." (7 lines in `web/`). The Nov 27 devnet trails (two clashes, a Royale, a squad war and a rematch, on iOS Simulators). The demo film commits: v4 (3:09, recorded on devnet on Nov 26, committed at 00:03 UTC), v5, v6, v7 and v9 (the 5:27 film; its 2:16 cut was rendered that evening). Docs hub, feature map, CI. The `/download` page in `landing/` and the Android APK (devnet beta, GitHub release `v0.1.0-devnet-beta`, published Nov 27 13:26 UTC) |
| **During** Dev3pack: Nov 28 | (this repo) | This public hackathon repo, this README with its images, the 2:16 submission video at `docs/media/clashy-dev3pack.mp4`, the Dev3pack form draft, the hosted web app at `play.clashy.fun` and the redesigned `/download` page |

**The on-chain program, its tests and the server did not change during Dev3pack**
(`git diff ee32546 HEAD -- chain/programs chain/tests server` is empty at the time of writing): the program on devnet
is the Nov 25 build. The older before/after table for Solana Blitz v10 (kickoff Nov 20) is in
[docs/TECHNICAL.md](docs/TECHNICAL.md#before-and-after-kickoff).

## Repo map

| Path | What |
|---|---|
| [`chain/`](chain/) | Anchor program `clashy` ([`lib.rs`](chain/programs/clashy/src/lib.rs)), local MagicBlock stack launcher, price crank, sponsor relay, tests, devnet proof scripts and [`evidence/`](chain/evidence/) |
| [`app/`](app/) | Expo app (web, iOS, Android): clashes, Royale, squads, chat and stickers, 151 practice games on 33 engines ([`app/src/games/`](app/src/games/)), the tour |
| [`server/`](server/) | Social server: DMs, follows, notifications (Node, built-in SQLite, wallet sign-in) |
| [`landing/`](landing/) | The clashy.fun landing page and the `/download` page |
| [`web/`](web/) | An earlier landing page variant (Vite + React) |
| [`docker/`](docker/), [`deploy/`](deploy/) | The backend in containers, and deploy scripts |
| [`assets/`](assets/) | Clay art, brand and sprites ([`assets/SOURCES.md`](assets/SOURCES.md) says how each was made) |
| [`docs/`](docs/) | [Docs hub](docs/README.md), [technical README](docs/TECHNICAL.md), [MagicBlock design](docs/MAGICBLOCK.md), [features and proof](docs/FEATURES.md), [devnet record](docs/DEVNET.md), [security audit](docs/AUDIT.md), [system design](docs/SYSTEM-DESIGN.md) |

## Quickstart

Tools: Node 22+, Rust with Anchor 0.32.1, the Solana CLI, and MagicBlock's validator
(`npm i -g @magicblock-labs/ephemeral-validator@1.1.1`).

```bash
# 1. Read the devnet deployment (read-only, no keys)
cd chain && npm install
npx tsx scripts/devnet-livecheck.ts

# 2. Local MagicBlock stack and the on-chain tests
anchor build
CLASHY_RESET=1 bash scripts/localnet.sh        # base :8999, MagicBlock rollup :7799, vrf-oracle; deploys the program
cargo test -p clashy --lib
for t in magicblock clashy perps brief void sponsor; do npx tsx --test --test-concurrency=1 tests/$t.test.ts; done

# 3. The app against the local stack (needs the crank and the relay running)
npx tsx scripts/crank.ts &
npx tsx scripts/sponsor.ts &
cd ../app && npm install && EXPO_PUBLIC_CLASHY_DEV_WALLET=1 npx expo start --web --port 8098
```

With `EXPO_PUBLIC_CLASHY_DEV_WALLET=1` each browser tab gets its own device test wallet, so two tabs can clash each
other. Against devnet, the Docker backend and a server deploy: [docs/TECHNICAL.md](docs/TECHNICAL.md#how-to-run).

## What is not live

- **Nothing is on mainnet.** Devnet and test USDC only. The open audit findings in [docs/AUDIT.md](docs/AUDIT.md)
  gate mainnet, and the Nov 25 MagicBlock code has not been audited yet.
- **The program is upgradeable by one deployer key**; moving it to a multisig is the mainnet plan and is not done.
- **Stash stock buys** need an Orca xStock pool, which devnet does not have; they pass on the local stack against a
  mainnet snapshot.
- **No store builds.** Nothing is submitted to the App Store, Google Play or the Solana dApp Store. The Android APK is
  a devnet beta from a GitHub release.
- **`play.clashy.fun`** has no DNS record yet; the same web app is live at https://clashy-play.vercel.app.

## License

MIT, Copyright (c) 2026 Nivesh Gajengi. 3D clay art generated with ChatGPT ([assets/SOURCES.md](assets/SOURCES.md)).
