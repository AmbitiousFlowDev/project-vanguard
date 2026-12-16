# PROJECT VANGUARD

A Valorant-inspired tactical FPS prototype that runs entirely in the browser, built with Three.js in a single self-contained `index.html` (no build step, no assets — everything is procedural).

## Run it

Open `index.html` in a modern desktop browser (Chrome/Edge/Firefox). Three.js loads from a CDN, so you need an internet connection on first load. If your browser blocks module scripts from `file://`, serve the folder instead:

```bash
npx serve .        # or: python3 -m http.server
```

## The game

You attack, bots defend. Plant the spike on site A or B (or eliminate everyone), stop the bots from defusing, and win 4 rounds before they do.

- **Rounds**: 10s buy phase → 100s round. First to 4 rounds wins the match.
- **Economy**: start with ◈800. Kills +200, plants +300, round win +3000, loss +1900. Weapons carry over between rounds.
- **Spike**: hold `F` on a site to plant (4s, stand still). 40s fuse. Bots will push the site and defuse (6s) — reset them by shooting.

## Arsenal

| Weapon | Key | Cost | Notes |
|---|---|---|---|
| Ghost (pistol) | 2 | free | accurate, semi-auto |
| Raptor (SMG) | 1 | ◈1600 | fast spray, cheap |
| Vanguard (rifle) | 1 | ◈2900 | one-tap headshots |
| Longbow (sniper) | 1 | ◈4700 | right-click to scope |
| Tactical knife | 3 | free | 75 dmg, move faster |

Armor: light ◈400 (+25), heavy ◈1000 (+50) — absorbs half of incoming damage.

## Agent kit ("Vanguard")

| Key | Ability | Effect |
|---|---|---|
| C | Smoke ×2 | thrown smoke sphere, blocks bot vision for 12s |
| Q | Flash ×2 | pop flash — blinds bots with line of sight (and you, if you stare at it) |
| E | Dash | 9s cooldown movement burst |
| X | Spectral Sight | ult (5 points from kills/plants): see enemies through walls for 8s |

## Controls

`WASD` move · `Space` jump · `Shift` walk · `Ctrl` crouch · `LMB` fire · `RMB` scope (Longbow) · `R` reload · `1/2/3` weapons · `F` plant · `B` buy menu · `C/Q/E/X` abilities

## Notes & scope

This is a prototype: bots use simple steering + line-of-sight AI (no pathfinding graph), movement is circle-vs-AABB collision, and all models/audio are procedural (WebAudio-synthesized SFX, box-geometry viewmodels). Natural next steps would be a navigation mesh for bots, defender-side play, more agents/maps, and networking for PvP.
