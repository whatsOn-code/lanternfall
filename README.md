# Lanternfall — Duel of the Nine Lanterns

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![make.fun rank](https://make.fun/badge/best-card-game-20261218-0000/whatsOn-code/lanternfall/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![make.fun reward](https://make.fun/badge/best-card-game-20261218-0000/whatsOn-code/lanternfall/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original offline card duel for the desktop browser. On the last night of
the river festival, the Hollow Keeper is snuffing the lanterns one by one.
You are the Lanternbearer: spend your light, raise spirits of ember, tide,
thorn and storm, and bring the Keeper from 30 life to zero before he does
the same to you.

## Play

Open `game/index.html` in any desktop browser. No network, no install, no
assets — every card, lantern and sound is drawn or synthesised in that one
file.

- **Mouse:** click a card in your hand to play it. Damage spells then ask
  for a target: an enemy spirit, or the Keeper himself. Click a glowing
  ready spirit, then its victim.
- **Keyboard:** `1`–`7` pick a hand card, `Space` ends the turn, `Esc`
  cancels targeting.
- Light (mana) refills and grows by one each of your turns, up to 10.
- Spirits cannot strike the turn they are raised, unless they are Swift.
- On-play spirits sing a card to hand or mend your life.
- The Keeper plays his most expensive cards first, holds burn spells for
  profitable trades or lethal, and attacks face unless a trade is clearly
  better.

## The cards

Sixteen original cards across four elements — Cinder Fox, Pyre Knight,
Ashwing Dragon, Tide Singer, Reef Guardian, Briar Witch, Elder Oakheart,
Gale Wisp, Storm Roc and friends, plus Lantern Flare, Starlight Downpour,
Kindle the Wick and Paper Wish. Each deck holds two copies of every card.

## Hand-in program

`node main.ts` (Node 22.18+) stages `game/` and `screenshots/` into `out/`
(or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via the vendored
make.fun library in `vendor/makefun-game.ts`. It anchors every path to its
own folder, so it runs identically from any working directory, including
`/`.

Screenshot states are reproducible: `game/index.html?shot=title`,
`?shot=table`, `?shot=win`, `?shot=loss` (add `&seed=N` to vary the sky).

## License

MIT — see `LICENSE`.
