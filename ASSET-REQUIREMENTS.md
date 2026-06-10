# Bizarre Solar System — what it needs to launch on kids.bizarrebeasts.io

Status: held back from the Learning Lab launch (June 2026). Gameplay (drag
planets to orbits, 5 levels, fun facts) is complete with procedural planets.
The plan of record: give each planet a bizarre face in the BizarreBeasts style.

## Planet face art

Planets are drawn procedurally in `drawPlanet()` (index.html ~line 141) —
colored circles with per-planet features (Jupiter bands, Saturn rings, Earth
continents). Faces should be **overlay PNGs with transparency** that get drawn
on top of (or instead of) the procedural body.

Planet sizes are proportional to screen size (`r` is a fraction of the
viewport): Jupiter is the biggest at ~4.8% of screen width, Mercury smallest
at ~1.8%. On a tablet that's roughly 40–110 px diameter. Deliver at
**512×512 px per planet** (square canvas, planet fills the circle) and the
game scales down.

Needed: **9 pieces** — the 8 planets plus the Sun (center of the board).

| Body | Base color in game | Distinct feature to keep |
|---|---|---|
| Sun | yellow/orange glow | big happy face works great here |
| Mercury | gray `#b0b0b0` | small + speedy personality |
| Venus | gold `#e8c44a` | spins backwards (could look dizzy) |
| Earth | blue `#4a90d9` | continents, the "home" planet |
| Mars | red `#c0392b` | volcano / adventurous |
| Jupiter | tan `#d4874e` | bands + the Great Red Spot |
| Saturn | gold `#c9a84c` | rings (drawn separately — keep face inside the disc) |
| Uranus | ice blue `#7ec8e3` | rolls on its side (sideways face?) |
| Neptune | deep blue `#2e4a9e` | windy / blown-back expression |

Two delivery options:
1. **Full planet art** (body + face baked together, 512×512 PNG each) — game
   swaps `drawPlanet()` for an image blit. Simplest.
2. **Face-only overlays** (transparent PNG, just eyes/mouth) — game keeps the
   procedural bodies and rings and composites the face on top. Keeps the
   existing color-coding levels working with zero art retouches if sizes change.

Option 2 is recommended: level 3 ("no labels") relies on kids recognizing the
planets by their procedural features, and Saturn's rings + Jupiter's bands are
already drawn correctly behind/around the face layer.

No animation frames needed — faces are static; the game already animates bob,
wobble, and sparkle effects around them.
