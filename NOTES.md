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
  - The solar system (`w.sol`, section "off the planet: the solar system"; tune there): see the section below.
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

## The solar system
- `BODIES`: 13 places to settle (Earth orbit, Moon, Mars, Venus, Mercury, Ceres, Psyche, the Jovian moons, Titan, Enceladus, Triton), each with the techs it needs, dome capacity (`K0`, `K1` with nanotech), temperature today (`t0`), terraformed temperature (`tt`, Mars, Venus and Titan only), icy (can thaw into seas) and open-surface capacity (`surf`). One colony per body (`w.sol.cols`).
- Factions (`w.sol.facs`): `earth` (an Earth nation off-world; its colonies pass to whoever takes its capital, or go free), `free` (a colony that broke away), `union` (free worlds that joined), `mind` (a colony run by its own AI), `machine` (Earth's Machine once it has rockets, or a colony whose AI rose). Each has an economy (`econ`), a fleet (`fleet`, ships) and a location (`at`, a body).
- Politics (`solPolitics`): independence (more likely far from Earth, for big self-sufficient colonies with their own born-here people, under authoritarian sponsors; 80-year cooldown after a crushed rising), unions of neighbours, rivalry wars over ice, metal and lanes, Earth's wars spilling into space.
- Wars (`solWars`): yearly battles, Lanchester-style, at a target colony or at Earth; reach falls with distance. A win captures, blockades (`c.block`, starving colonies that don't feed themselves), or throws an asteroid (at a colony, or at Earth: `rockOnEarth`, which planetary defense can stop). Machines take colonies and are at war with everyone.
- Colonies (`colonyStep`): logistic growth to K, colonists from the sponsor (25× when Earth's doom is known), self-sufficiency (`self`), stability, a native people after 120 years (`folk`, e.g. the Rustborn), terraforming (`terra`, ~800 years, milestones at 25/50/75/100%), disasters (`DISASTERS`, ~1 per 110 years per colony). Surviving one can teach its adaptation (`ADAPT`), which cuts that disaster's toll by 75%; adaptations spread slowly (`solSpread`).
- The sun (`solSun`, `w.sol.lum`): the dying-sun doom dims it, the new swelling-sun doom (`swell`) brightens it (linear to 1.6× at Earth's death, then exponential to 40×), and the new solar surge great event brightens it for a few centuries. Temperatures scale as lum^¼: a swelling sun bakes Mercury, Venus, Earth and later Mars, and thaws the icy moons into seas; a dimming one freezes terraformed worlds. Star lifting (`starlift`) can soften the change by up to half.
- After Earth falls silent the colonies keep inventing (`solResearch`) and may resettle an empty Earth (`solReturn`).
- Endings: AMONG THE STARS when a starship (1,100–2,400 year voyages, needs a 30% Dyson swarm and 50 million off-world) arrives; otherwise only when no one is left anywhere (EXTINCT, THE MACHINES INHERIT, THE LAST WAR). EXODUS no longer ends a world.
- New techs: fusion drives (`torch`), closed ecologies, terraforming, star lifting. ERA_YPS for eras 11–13 is 2.5/3/3.
- View (`buildSystem`, `animateSystem`, O key): orbits squeezed to √AU, painted bodies (`paintBody`: seas, forests, thawed ice, baked crust), colony lights and halos in faction colours (`facColor`), fleets as instanced arrowheads that fly to `f.at`, battle tracers and flashes, thrown rocks, labels. Click a world (or near it: `sysBodyAt` takes the nearest within 36 px) to follow it (`V.sysFollow`, colony card in `updateColony`) and scroll to zoom down to its surface; click Earth to go back. In this view the night-lights canvas is not painted and the day map only every 3 s. The view opens itself once a colony exists beyond the Moon, and again if Earth dies.
- `#debug=1` exposes `window.ER` (world, V, camera) for headless testing.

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
- The clock is cut into 30-minute slots from `LIVE_EPOCH` (1 Dec 2026 UTC). Slot n plays `makeWorld(E, liveSeed(n))`, advanced in fixed 0.1 s ticks (`liveAdvance`), so every viewer sees the same world. `livePace` runs at 1× until 25½ min, then doubles every 30 s; at 29½ min an unfinished world is ended as "THE STORY GOES ON". Worlds that reach space usually end at 15–27 min; worlds that die early (a doom before spaceflight, the Last War) still end early and leave a long recap.
- Late joiners fast-forward (badge: "catching up"); with under 2½ min left in a slot they wait for the next world instead.
- In live mode there are no speed keys, no pause, no saving, no Space or N; the results screen shows `recapHTML` (tiles, moments, compared with Earth) with the full report folded under it, plus a countdown.
- `#clock=ms` shifts the broadcast clock, for testing.
- Determinism relies on the sim's Math.exp/log/cos giving identical results everywhere. Chrome, Edge and Firefox agree; Safari might drift slightly in a long world.
