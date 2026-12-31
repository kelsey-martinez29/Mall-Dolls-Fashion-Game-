# Mall Dolls ✦

**A multiplayer fashion party game: shop a theme, walk the runway, and vote for the IT Girl crown.**

**Play live:** [https://mall-dolls-kelsey.kelseymartinez12.chatgpt.site](https://mall-dolls-kelsey.kelseymartinez12.chatgpt.site)

Mall Dolls is Kelsey Martinez’s browser game for **2–8 players**, each on their own device. Players pick a doll and nickname, host or join a private room, style illustrated looks against a timed theme, then rate each other’s runway walks. The project sits at the intersection of fashion and interactive software: virtual styling, themed wardrobes, and a shared party loop.

![Mall Dolls homepage with doll picker, host and join controls](media/homepage.png)

*Live homepage, captured from the playable site.*

## Gameplay overview

A match is three themed rounds. After everyone is ready, the host starts the party.

1. **Lobby.** The host shares a six-character room code. Each player chooses Cleo, Roxy, Jade, or Lexi.
2. **Shopping scramble.** Players have **60 seconds** to build a look from that round’s wardrobe.
3. **Runway.** Each look gets **8 seconds** on stage. Other players rate it from 1–4 stars and cannot vote for themselves.
4. **Scoring.** A round score is the average of received ratings. Looks with no votes receive **2.5 stars**. After round recaps, the highest total wins; ties share the crown.
5. **Rematch.** The host can send the room back to the lobby.

Round themes, in order:

| Round | Theme | Direction |
| --- | --- | --- |
| 1 | Cyberpunk | Chrome, neon, and future-night energy |
| 2 | Dollette | Lace, ribbons, pearls |
| 3 | Glamoratti | Crystals, metallics, velvet-rope glamour |

![Two-player lobby with a shareable room code](media/lobby.png)

*Private lobby after a second player joins with the room code.*

## Features

- **Private multiplayer rooms** for 2–8 dolls, with host controls, ready checks, and rematches
- **Four playable dolls:** Cleo, Roxy, Jade, and Lexi
- **Three fashion themes** with dedicated wardrobes
- **96 clothing and accessory pieces** across eight categories: Tops, Bottoms, Dresses, Hair / Hats, Jewelry, Shoes, Purses, and Jackets
- **Exclusive accessories:** one Hair / Hats piece per theme is first come, first served
- **Outfit rules:** a dress replaces tops and bottoms; tops or bottoms replace a dress
- **Timed shopping and runway windows** enforced by the game clock
- **1–4 star runway voting** with no self-votes; votes can be changed until the 8-second window closes
- **Owner-only Fitting Studio** for garment placement, scale, rotation, and shape points
- **In-browser play** with optional “Dollhouse After Dark” music

![Timed Cyberpunk shopping round with a styled doll and jacket rack](media/shopping.png)

*Round 1 shopping: 60 seconds to style a Cyberpunk look.*

![Runway voting with 1–4 star ratings](media/runway-voting.png)

*Runway voting during the 8-second spotlight.*

![How to play rules modal](media/how-to-play.png)

*In-game rules for rooms, exclusives, voting, and scoring.*

![Four illustrated Mall Dolls characters](media/mall-dolls-lineup.jpg)

*Character lineup artwork from the game.*

## Tech stack

Verified from this repository and the live deployment:

| Layer | What is in use |
| --- | --- |
| Language | TypeScript |
| Live UI | React client, served as a vinext / Next-style app |
| Hosting | Cloudflare (`server: cloudflare` on the live site) |
| Game API | `POST /api/game` for create, join, ready, start, equip, vote, sync, and rematch |
| Fitting API | `GET` / `POST /api/fittings` for saved garment adjustments |
| Client sync | Room state refreshes about every 700ms while a player is in a match |
| Session | Player id and room code in `sessionStorage`; nickname in `localStorage` |
| This repo | Selected TypeScript samples and artwork for the portfolio showcase |

The live client bundle includes the same theme, doll, wardrobe, and fitting-resolution logic as [`src/game.ts`](src/game.ts) and [`src/fittings.ts`](src/fittings.ts).

## How it works

**Rooms and rules.** [`src/game.ts`](src/game.ts) defines themes, dolls, the 96-item catalog, and the room state machine: `lobby` → `shop` → `runway` → `results` → `final`. `advance()` moves the clock forward, scores each runway look, and starts the next round. `act()` applies player actions only when the phase, item theme, exclusive claim, vote target, and rating are valid.

**Virtual try-on.** Each doll is an illustrated base with layered garments. [`src/fittings.ts`](src/fittings.ts) stores per-item adjustments (`x`, `y`, `width`, `height`, `angle`, and up to 16 shape points). A fit can apply to all four dolls or to one doll. The live Fitting Studio is reserved for the site owner; players see the saved fits, and the studio link appears only when the fittings API reports edit access.

**Multiplayer loop.** The browser creates a player session, then talks to `/api/game`. While a room is open, the client syncs on a short interval so shopping, runway order, votes, and scores stay aligned across devices.

## Local setup

This repository is a **portfolio showcase**. It includes game-rule samples, fitting helpers, and artwork. The full playable app is the live site above.

```bash
git clone https://github.com/kelsey-martinez29/Mall-Dolls-Fashion-Game-.git
cd Mall-Dolls-Fashion-Game-
```

There is no package install or local game server in this repository. To play:

1. Open the [live game](https://mall-dolls-kelsey.kelseymartinez12.chatgpt.site) in two browsers or devices.
2. Enter a nickname, pick a doll, and host a party.
3. Share the room code so a second player can join.
4. Mark both players ready, then start the party.

To read the implementation samples, open [`src/game.ts`](src/game.ts) and [`src/fittings.ts`](src/fittings.ts).

## Status

- **Live and playable** at [mall-dolls-kelsey.kelseymartinez12.chatgpt.site](https://mall-dolls-kelsey.kelseymartinez12.chatgpt.site)
- Screenshots in this README were captured from that live site
- This GitHub repository showcases selected TypeScript and artwork from the project
