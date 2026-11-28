# Clashy: Dev3pack Global Hackathon submission (draft, ready to paste)

Prepared Nov 28, 2026 for Nick, who submits. Everything Nick must type, check or decide is marked `NICK:`.
The Solana Blitz v10 form is a separate file, [HACKATHON_SUBMISSION_FORM.md](HACKATHON_SUBMISSION_FORM.md).

## The event (from Dev3pack's site and FAQ, read Nov 25)

| | |
|---|---|
| Event | Dev3pack Global Hackathon, "The largest Solana university hackathon" ([hack.dev3pack.xyz](https://hack.dev3pack.xyz), [FAQ](https://hack.dev3pack.xyz/faq)) |
| Dates | Nov 27–29, 2026. Hard deadline **Sunday Nov 29, 2026**; the FAQ says the exact UTC hour is confirmed in the dashboard. `NICK:` read the hour there |
| Format | Hybrid, fully online is allowed. Solo to 4 members. Built for student teams; you need an accepted application. `NICK:` confirm the team is eligible and accepted |
| Rules that matter here | Projects must use Solana. Open source is mandatory. Devnet addresses are accepted. Demo video **under 3 minutes, strict**. Repo, live link, images and contract address. Pre-existing code from your own Solana projects is allowed if the README is transparent about what was built before vs during |
| Judging | Two stages (Product and Technical rubrics): product clarity, real-world impact, demo quality, deployment, repo quality, Solana/SDK depth; the deeper stage includes code inspection and live demo verification |

The form has five steps: Project, Images, Links & video, Team, and the before/during disclosure.

---

## Step 1: Project

**Project name**

```
Clashy
```

**One-liner** (97 characters)

```
Clash 1v1 on live prices, squad up, play 150+ games: a PvP trading game on Solana and MagicBlock.
```

**Category:** `NICK:` pick the closest from the form's list. Suggested order: Consumer / Gaming, then Mobile (it is a
mobile-first app with an Android APK), then DeFi.

**Contract / program address (Solana devnet)**

```
FQKy8fTDjciqwzTfo5Ae7Qt6iT3Fi9fhtY6aR2gg1wdS
```

Explorer: https://explorer.solana.com/address/FQKy8fTDjciqwzTfo5Ae7Qt6iT3Fi9fhtY6aR2gg1wdS?cluster=devnet
(Anchor program `clashy`; the stake currency is test USDC `8Jb66CfujsctN5VuoqJWBjhQcz2G7MZAtszgAziJEXiN`, devnet only.)

**Hub:** Online.

**Description** (223 words)

```
Clashy is a mobile-first PvP trading game on Solana. Two players stake USDC on one coin: MagicBlock VRF rolls the coin for both, each calls up or down in secret, and 60 seconds later the better call takes the pot. Trading apps put you against the house and a chart; Clashy puts you against a friend, with rules you can read on one screen.

The live part of every clash runs on MagicBlock's Private Ephemeral Rollup. Calls are sealed inside a TEE so the rival can't copy them, a crank scores the clash every second with no player online, and at the bell a Magic Action commits the result and pays the winner on Solana. Players hold only USDC: a sponsor relay pays every fee, and in-game moves are signed with MagicBlock session keys. Equal P&L is a tie and refunds both stakes.

Beyond 1v1 there are perps clashes, Royale for up to 16 players, and squads that pool one USDC chest, vote every call and fight squad wars, with squad chat and stickers on the rollup. 151 practice games run on live prices with paper money.

Everything runs on Solana devnet with test USDC. 56 of 56 tests pass against MagicBlock's own validator, and every MagicBlock feature has a devnet transaction in the README. Web app, Android APK (devnet beta), MIT-licensed code.
```

---

## Step 2: Images

Upload in this order (all in [`docs/readme/`](docs/readme/), cut from the demo film's live devnet recordings except the
hero, which is the brand art, the clay mascot and LASER):

1. `docs/readme/hero.png` (1600×600, cover)
2. `docs/readme/clash-5-payout.jpg` (Ana −5.00 USDC, Ben +9.70 USDC)
3. `docs/readme/clash-2-vrf-roll.jpg` (Solana rolled by MagicBlock VRF, the chart before the call)
4. `docs/readme/clash-3-sealed.jpg` (the call sealed in the TEE, the 60 s clock)
5. `docs/readme/clash-4-live.jpg` (the live clash)
6. `docs/readme/squad-2-war.jpg` (squad war)
7. `docs/readme/squad-4-chat.jpg` (squad chat on two phones)
8. `docs/readme/leaderboards.jpg` (leaderboards read from Solana)
9. `docs/readme/games-151-grid.jpg` (all 151 games playing at once)
10. `docs/readme/games-favourites.jpg`
11. `docs/readme/web-play.jpg` (the web app on desktop)
12. `docs/readme/proof-crank-tick.jpg` (Solana Explorer: crank tick 61 of 61 on the rollup)

More if the form allows: `clash-1-stake.jpg`, `squad-1-chest.jpg`, `squad-3-settle.jpg`, `game-tap-grid.jpg`,
`game-draw-the-line.jpg`, `web-games.jpg`, `proof-escrow-open.jpg`, `proof-vrf-roll.jpg`, `proof-sealed-call.jpg`.
If it takes animations: `hero.webp`, `clash-settle.webp`, `squad-chat-two-phones.webp`, `games-151-zoom.webp`,
`tap-grid.webp`, `draw-the-line.webp` (animated WebP, 0.3–3.5 MB each). `NICK:` check which file types and how many
images the form accepts.

---

## Step 3: Links & video

| Field | Value |
|---|---|
| Demo video (2:16, under the 3-minute limit) | https://github.com/nickthelegend/clashyfun-solana-hackathon/blob/main/docs/media/clashy-dev3pack.mp4 |
| Repository (public, MIT) | https://github.com/nickthelegend/clashyfun-solana-hackathon |
| Live link | https://clashy-play.vercel.app (or https://play.clashy.fun once its DNS record is added) |
| Landing and Android APK | https://clashy.fun · https://clashy.fun/download |

- **Video:** `docs/media/clashy-dev3pack.mp4` is the 2:16 cut of the demo film (1080p, H.264 + AAC, 17 MB): the X
  cut with only its end card re-rendered on Nov 29 (APK "out now" and clashy.fun/download). `NICK:` you can swap in a YouTube or
  Drive link of the same file if the form wants a streaming link. The full 5:27 film (`docs/media/clashy-demo.mp4`) is
  over the limit; use it only as an extended cut, never as the submission video.
- **Live link:** https://clashy-play.vercel.app is live (checked Nov 29): the web app, with the relay and chat server
  answering it and Privy sign-in opening. `play.clashy.fun` still needs two DNS records at Hostinger (`NICK:` CNAME
  `play` → `cname.vercel-dns.com`, TXT `_vercel` → `vc-domain-verify=play.clashy.fun,f454c3fab03175b05da9`). Once it
  loads, you can use it as the live link instead. Sign in once yourself before you submit.

---

## Step 4: Team

| Field | Value |
|---|---|
| Members (solo to 4) | `NICK:` |
| University / student status | `NICK:` (Dev3pack is built for student teams) |
| Contact email, country, socials | `NICK:` |

None of Nick's personal details are written in this repo.

---

## Step 5: Built before vs during (disclosure)

Paste this, and point to the README section
[Built before vs during Dev3pack](README.md#built-before-vs-during-dev3pack):

```
Clashy was started on Nov 15, 2026 for MagicBlock's Solana Blitz v10, so most of it existed before Dev3pack. Before Nov 27 00:00 UTC (206 commits, Nov 15 to Nov 26): the Anchor program with every MagicBlock piece (delegation, VRF, cranks, keeper, Magic Action payouts, private TEE picks, oracle prices, session keys), its devnet deploy (Nov 22) and upgrades (Nov 25), the sponsor relay and social server, the Expo app with squads, chat and 150 practice games, the art and the landing page, the audit and all 56 tests.

During Dev3pack, on Nov 27 (28 commits, 00:03 to 13:27 UTC): the coin's chart before you call, the tie rule on the pick screen, Tap Grid full screen, a new game (Draw the Line, the 151st), the Clash again fix, a phone crypto polyfill, the war-closing and proof scripts, new devnet runs on iOS Simulators, demo films v4, v5, v6, v7 and v9, CI, the docs hub, the /download page and the Android APK (devnet beta). On Nov 28: this public repo, its README and images, the 2:16 submission video, the hosted web app at play.clashy.fun and the redesigned /download page.

The on-chain program, its tests and the server did not change during Dev3pack; the program on devnet is the Nov 25 build. Commit-by-commit detail: README.md, "Built before vs during Dev3pack".
```

