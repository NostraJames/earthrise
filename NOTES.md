# Earthrise: notes

A spectator simulation of humankind on real Earth, from 12,000 BCE onward. It is built on the web-game template frame, copied from Exodus.

## Structure of index.html
- **Frame part one and part two:** copied from exodus/index.html. NAME is 'earthrise'. ACTIONS adds speed1–4, map (V), zoomIn/zoomOut (+/−), auto (A) and fresh (N).
- **CELLS_B64:** 6000 Fibonacci-sphere cells, 5 bytes each: land fraction, elevation, r, g, b.
- **TEX:** embedded day map, ocean (spec) mask, clouds and moon textures.
- **SIM section:** the pure, seeded simulation (`rnd()` only, no three.js). Year 0 is 12,000 BCE; TODAY = 14025.
  - Techs are invented from need × capacity and spread through contacts. Farming spreads east–west.
  - Polities split, merge and go to war.
  - Climate, energy and greed politics.
  - Survivable great catastrophes can happen any time. A slow terminal doom comes late.
  - AI ends as partner, steward, contained, takeover, or revolt (the Machine War).
  - Space expansion leads to starships.
  - Threat records (`w.threats`) tell whether each threat was seen in time, what was done, and why it went as it did.
  - Beliefs (`w.faiths`, with `creed: true` for ideologies): faiths are founded after writing, ideologies after printing. They spread along contacts, but established ones resist. They tilt genes, change war odds (holy wars, shared faith or creed keeps the peace) and can split off in schisms. At most 8 faiths and 6 ideologies are alive at once.
  - Great figures (`w.figures`, `p.hero`): sages invent, conquerors boost an army ×1.8 for 25–45 years, reformers steady a realm, explorers plant colonies, builders found libraries, and prophets found faiths.
  - Collapse (`collapseStep`, eras 2–6): a trade hub and its contacts fall into ruin (`p.ruin`) for generations. Knowledge is kept only by stable neighbours. When 2 or more pre-modern arts are held by no one (`w.lost`), a Dark Age starts; it ends when they are all found again. Sacked libraries burn.
  - The Last War (`nuclearAge`, `lastWar`, `lastWarStep`; tune in `LASTWAR`): with 2+ nuclear powers (no friendly or ruling AI, no world government), standoffs happen now and then. Most end with both sides stepping back, which makes everyone more cautious. A standoff, or a limited nuclear war with 3+ powers, can turn into an all-out exchange, but only if the world holds 400+ warheads. The exchange hits the powers' cities and half the other big nations. A long winter follows (`clim.longWinter`, decaying by `lwDecay`). Everyone outside the shelters falls back to Age of Sail arts, every realm is ruined, and anything no one holds goes into `w.lost`. `w.lastWar.fate` is rolled on the spot (more warheads → worse; shelters and people off-world → better):
    - `extinct`: the winter never lifts, everyone dies over about 150 years, and the ending is THE LAST WAR (`end.kind = 'lastwar'`).
    - `rebuild` (the Age of Ashes): up to 3 deep shelters (cautious nations with computers, or with arcologies) open after 25–80 years as enclaves (`p.enclave`, gov `enclave`). An enclave keeps the old knowledge and won't share it until it opens its archives. Warlords (`warband`) and caravan towns (`compact`) replace the old governments. Up to 4 changed peoples (`p.strain`, `STRAINS`) are born in the irradiated land. Ashborn ignore radiation, the Pale ignore most of the winter, Thornhides are strong and breed fast, and the Lucid invent fast. Changed and unchanged peoples go to war more often. The age ends once the lights are back on (3+ realms with electricity, at least 80 years after the war).
  - Trade routes (`routeStep`, every 10 steps): the 28 richest contacts between currency-using realms; each route adds 6% to output.
  - History: `w.stats.hist` holds a row every 5 steps, and each polity keeps its own `p.hist` and `p.events` (every log line naming it).
- **View:** shader globe with a day overlay painted per cell, a night-lights canvas, clouds, atmosphere, the Moon and Mars, satellites, stations, traffic, a Dyson swarm, an asteroid, starships and surface effects.
- **Panels:** world (with beliefs), threats with the comparison against Earth, the chronicle, a hover tooltip, and the end report (with history graphs, beliefs and great figures).
- **History graphs (G):** a bottom-right canvas showing people, states/wars, arts known/lost, then either faiths or CO₂ and clean power. The x axis is evenly spaced samples, not years, so busy recent centuries get more room. Catastrophes are lines; Dark Ages are bands.
- **Following (click or F):** outlines the nation, rings its capital, keeps the camera on it (a drag or the arrows let go; F re-centres), and swaps the threats panel for a nation card. When the nation falls, following passes to whoever took its capital.
- **Map (V):** cycles Earth → nations → faiths → ideologies.

## Testing hashes
- `#seed=N`: a fixed world.
- `#skip=YEAR`: fast-forwards a fresh world before showing it.
- `#yaw=R`, `#spin=R`: camera angle.
- `#follow=1`: follows the largest nation at once.

## Build
Edit index.html directly. The original scratchpad build sources are gone. To test the sim headless, cut the CELLS_B64 line and the SIM START…SIM END block into a Node module.

## Ideas
- A timeline scrubber: jump back to saved snapshots.
- A light god-hand mode: plagues, gifts, famines.
- A gallery comparing finished worlds.

## Live broadcast (GitHub Pages)
- Hosted at https://nostrajames.github.io/earthrise/ from the `earthrise` repo (main branch, root). Push index.html to update it.
- `LIVE` is on when the host ends in `.github.io`, or with `#live=1`; `#live=0` turns it off. It also swaps in a plain public palette (`PAGES`).
- The clock is cut into 20-minute slots from `LIVE_EPOCH` (1 Dec 2026 UTC). Slot n plays `makeWorld(E, liveSeed(n))`, advanced in fixed 0.1 s ticks (`liveAdvance`), so every viewer sees the same world. `livePace` runs at 1× until 15½ min, then doubles every 30 s; at 19½ min an unfinished world is ended as "THE STORY GOES ON". Tested worlds end at 8–17 min.
- Late joiners fast-forward (badge: "catching up"); with under 2½ min left in a slot they wait for the next world instead.
- In live mode there are no speed keys, no pause, no saving, no Space or N; the results screen shows `recapHTML` (tiles, moments, compared with Earth) with the full report folded under it, plus a countdown.
- `#clock=ms` shifts the broadcast clock, for testing.
- Determinism relies on the sim's Math.exp/log/cos giving identical results everywhere. Chrome, Edge and Firefox agree; Safari might drift slightly in a long world.
