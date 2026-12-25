# The Greenline Exchange — a noir in three acts

A single-file HTML5 game (`index.html`, no build step, no external assets) based on the concept art in `concept_art/`. Everything — isometric café, characters, the first-person conversation, the car chase, sound — is drawn and synthesised procedurally with Canvas 2D and WebAudio.

You play Detective Marlowe on a rainy night in a green-and-white coffee shop ("GREENLINE" — a deliberate stand-in for the real brand seen in the art).

## Play online

The game is available at <https://leohmarruda.github.io/game-noir/>

## Running it

Open `index.html` in any modern browser (Chrome/Edge/Firefox). Nothing else is needed. The canvas is 1280×720 and scales to fit the window.

Jump straight to a scene with a URL hash:

| URL | Effect |
|---|---|
| `index.html#cafe` | Act I, investigation |
| `index.html#dialogue` | Act I, conversation with Leila |
| `index.html#combat` | Act II, the ambush |
| `index.html#chase` | Act III, the getaway |
| `index.html#cafe&rot=2` | Add `&rot=0..3` to start the isometric camera at a given rotation |

On the title screen, keys `1`/`2`/`3` (or clicking the act cards) start Acts I/II/III. `Esc` (or the menu button) opens the game menu: Resume, Act I/II/III, Title.

## Story and flow

1. **Act I — The Contact.** Walk around the café and examine people and objects to collect leads (3 are required). Some people are red herrings (the arguing couple, the woman with the novel). Then approach Leila, the woman in the green coat, and the scene switches to a first-person conversation across the table with four dialogue choices (A/X/Y/B) that change her **trust**.
2. **Act II — The Ambush.** The window shatters and three armed thugs attack. Turn-based tactics: protect Leila, take cover, shoot, use overwatch. Bystanders panic and flee gradually toward the door rather than vanishing.
3. **Act III — The Getaway.** A top-down chase down a rain-slick street: catch the target car before the bridge, shooting and ramming it.

Between acts there are title cards (`SC.card`) and win/lose end cards. Trust from the dialogue carries into combat (Leila's HP is `65 + 6 × trust`).

## Controls

### Everywhere
- `Esc` — game menu. Right-click context menu is disabled.

### Act I (café) and Act II (combat) — isometric view
| Input | Action |
|---|---|
| `W A S D` or arrow keys | Move up / left / down / right **on screen** |
| `Q E Z X` | Diagonals: up-left, up-right, down-left, down-right |
| Right-click a blue tile | Walk there |
| `[` `]` (also `,` `.` or PageUp/PageDown) | Rotate the camera a quarter turn counter-clockwise / clockwise |
| ROTATE buttons | Same as above (under the menu button in the café, beside MENU in combat) |

Movement is 8-directional. Keys are buffered for ~45 ms so pressing two keys at once is read as one diagonal. Screen directions are converted to grid steps through the current camera rotation, so "right" is always right on screen.

**Café:** left-click a person or object (yellow ring/dot) to examine it; you must be close enough (≈5 tiles, ≈3.6 for Leila) and have ≥3 leads before talking to Leila.

**Combat:** `R` reload, `F` fire (at the hovered/selected enemy), `V` overwatch, `C` take cover, `Tab` swap unit, `Space` end turn. Clicking an enemy shoots it; clicking a unit portrait/unit selects it. Every 5 steps of walking costs 1 action point.

### Act III (chase)
`W/S` accelerate/brake, `A/D` steer, `Space` drift, `R` fire sidearm, `E` ram / PIT manoeuvre, `Shift` nitro.

## Code map (`index.html`)

The file is one `<script>` of roughly 1,500 lines, organised in labelled sections:

| Section | What it contains |
|---|---|
| Helpers | `poly`, `ell`, `circ`, `rr`, `txt`, `para`, `glow`, `hash`, `lerp`, `clamp`, `rnd`, … |
| Audio (`snd`) | Procedural WebAudio sound effects (click, select, shots, win/lose…) |
| Weather (`rain`, `vignette`) | Rain particles and screen vignette; rain is clipped to the window pane in the dialogue |
| Game state (`GS`) | `clues`, `trust`, shots/hits/kills/turns statistics |
| Scenes (`SC`, `go`) | A scene is an object with `enter/update/draw/click/rclick/key/dir`. `go(name)` switches scene and bumps `CB.gen`, a generation token that cancels stale async combat loops. |
| People (`person`, `LOOKS`, `portrait`) | Procedural characters, 8 facing directions, standing / crouched / seated poses, held items |
| Isometric engine | Projection, camera rotation, `box`, `tileAt`, walls, floor, props, depth sorting (see below) |
| Café (`SC.cafe`) | Spots to examine, walking, reach tiles, HUD, notebook text |
| Dialogue (`SC.dialogue`) | First-person scene: Leila, table, the detective's hands, subtitles, answer buttons |
| Combat (`CB`, `SC.combat`) | Units, line of sight, hit chance, cover, overwatch, AI, civilians, HUD |
| Chase (`CH`, `SC.chase`) | Road scrolling, traffic, collisions, enemy AI, HUD |
| Main loop / input | `frame()`, keyboard/mouse handling, `flushDir()`, the URL-hash bootstrap |

## The isometric engine

- **Grid:** `GW=12 × GH=9` tiles, tile size 80×40 px, origin `(OX,OY)=(640,140)`. `sx(x,y)` / `sy(x,y)` project grid coordinates to screen; `box(x,y,w,d,h,top,left,right,elev)` draws a prism; `tileAt(mx,my)` inverts the projection for mouse picking.
- **Camera rotation (`ROT` 0–3):** the rotation is applied *inside* `sx`/`sy` (a quarter turn of the grid about its centre), so everything drawn through them rotates automatically. Related helpers: `dep(x,y)` (rotated depth for sorting), `unrot`/`unrotVec` (screen → world), `wallArt` (pictures on walls at any orientation), `setRot`. Each `box` draws only the two side faces nearest the camera, the left one with the `left` colour, the other with `right`.
- **Walls:** the two walls facing away from the camera are drawn full height; the two nearest are cut to a low sill (`drawSills`) so they never block the view. The street, the parked car and the smoker outside rotate with the room (the car is drawn in a local frame mirrored so its flank and nose always face the camera).
- **Depth sorting:** every drawable has a depth `z` and is painted back to front. Props use the depth of their centre; `person()` entities use `dep(x,y)`. Large or "enclosing" furniture is split into parts, each sorted separately, so seated people are never cut or floating:
  - chairs → `base` (legs + seat) and `back`;
  - couch → `base`, `back`, `arm0`, `arm1`;
  - booth → `bench` and `wall`;
  - the long counter is sliced column by column with a clip path.
  Seated people use exactly their seat's depth.
- **Facing:** `o.dir` for `person()` is a *world* direction (0=E, 1=SE, 2=S, 3=SW, 4=W, 5=NW, 6=N, 7=NE, as seen at ROT 0); `person()` adds `2·ROT` so characters keep facing the same way in the world when the camera turns. `faceTo()` stores directions in the same form.

## Combat rules (summary)

- Each unit has action points (AP); moving 5 steps, shooting, reloading, taking cover all cost AP. `reach()` is an 8-direction BFS with no corner cutting.
- Line of sight uses Bresenham; `tall` props (pillars) block it.
- `hitChance = clamp(accuracy − distance × 2.6 − cover, 5, 95)`; half cover 20, full cover 40.
- Overwatch makes a unit fire at the first enemy that moves into its line of sight.
- Enemy AI picks the best target and best firing spot each turn. Thugs: damage 8–13, accuracy 60; the tommy-gun thug 5–9, accuracy 55 (tuned so Leila survives the first enemy turn).
- Civilians (couple, reader, a woman in blue, two baristas) stay put and flee to the door at tile (0,7) a few at a time.

## Chase rules (summary)

- Player and target cars collide without overlapping; a bump has a 0.7 s cooldown. The target takes `3 + rel·0.03` damage, the player `1 + rel·0.01` (`rel` = relative speed).
- The target hitting traffic takes 5 damage, slows down and shows "TARGET HIT TRAFFIC!".
- Win by disabling the target before the bridge; lose if the target escapes or your car is destroyed.
- Lane dashes are fixed to the road and scroll toward the player as you drive forward.

## Art direction notes

- Reference: `concept_art/Gemini_Generated_Image (1..9).jpeg` — rainy night, green and warm-amber lighting, isometric tactical view, driver's-seat chase, first-person talk with Leila (image 3), café investigation.
- Leila's dialogue figure was proportioned from image 3: a wide-brimmed fedora worn low, dark wavy shoulder-length hair narrower than the hat, a green velvet coat with notched lapels and a deep sweetheart neckline over black lace that runs down the middle with the coat fronts continuing to the table, black gloves (cigarette in the raised right hand, left hand on the notebook).
- The detective's first-person hands (left on the table, right holding a cup) are drawn with tapered sleeves (`limb()`); there is no rain indoors in the dialogue except on the window pane.

## Known limitations

- The first-person dialogue and the top-down chase have no isometric camera, so they do not rotate.
- Only the isometric depth sorting for furniture and people has been tuned; unusual new props may need their own anchor or split parts.
- The game has been checked with headless smoke tests and screenshots, not extensive manual play-testing.
- Sound needs a user gesture (click or key) before the browser allows audio.

## Extending

- New props: add to `BASE_PROPS` (`blk` blocks movement, `tall` blocks line of sight) and a `case` in `drawProp`. If a person can sit on or behind it, split it into parts and give each its own sort depth like the chair/couch/booth.
- New people: add a `LOOKS` entry and an entity in the scene's `draw()` with `z: dep(x, y)` (seated: exactly the seat's tile centre).
- Renaming the café: change `BRAND`.

## License

The code is released under the [MIT License](LICENSE). The images in `concept_art/` are reference material and are not covered by that license.
