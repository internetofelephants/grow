# Grow

Grow ("A tree growth simulator"), a browser visualization: 1–5 trees grow side by side from seed, drawn as pencil sketches on a pencil
grid, at 1 second = 1 year (1×, 5×, 20×). You see how fast each grows, how tall each gets relative to the
others at the same fixed scale, and which outlive which. Repo: https://github.com/internetofelephants/grow
(the folder is `~/code/tree-growth`; the user owns the repo).

## Working with the user
- **Data integrity comes first.** The user will only publish if the numbers are accurate and verified.
  Only add or change tree data from sources you have actually read (not search-result summaries).
  Record every value, its source and its confidence (● sourced, ◐ partly, ○ estimate) in `DATA.md`, and
  every source in `REFERENCES.md`. Say plainly when something can't be verified; the user decides
  whether to accept an unverified value (e.g. teak's lifespan).
- Lifespan means the **average/typical** lifespan, not the maximum or record age.
- "Trunk" (`D`) is diameter at breast height (d.b.h., 1.37 m).
- Ask before committing; the user says "commit and push" when ready. Commit to `main` and push.
- Check in before big additions; make recommendations rather than surveys.

## Look and feel (rules)
- Everything is pencil on paper: graphite strokes (`INK` #2e2d33) on a paper texture (`PAPER` #f3efe5),
  handwritten Caveat font (served from `fonts/`, not from Google, so the page loads nothing from other sites). No colour. (▶ is followed by U+FE0E so iPhones
  don't show it as a coloured emoji.)
- Every pencil stroke takes a seed so its wobble is identical every frame (no boiling).
- Controls, their labels and tooltips are in lower case (play, let trees die); tree names, headings and full
  sentences keep their capitals. Units are metric. Say "Latin name", not "scientific name".
- HTML controls match: Caveat, hand-drawn borders (the irregular `border-radius`), hatched fill for "on".
- The scale is **always fixed** during a run (to the tallest selected tree's mature height, also fitted to
  widths). Columns are equal, but in a run where crown widths would shrink the drawing (mostly phones) wide
  trees get wider columns (`columnWidths`), which the user accepted as a small hint. It is set when the run starts (play or scrub), not while trees are being picked: before the first
  run it fits every species, and after Reset it stays at the last run's scale until play.
  Don't reveal a tree's full size before it reaches it (no "full size" marks; tooltips show only the
  Latin name, or how to unlock the picker during a run). A label gains "full size" at 97% of the height at its lifespan (`sp.top`), or of
  `H` with "Let trees die" off.

## Files
- `index.html`: page, styles, controls, and the information panel markup. Loads `main.js` via
  `document.write`, adding `?v=<timestamp>` on localhost or an IP address, where the dev server lets the browser cache
  stale code.
- `main.js`: everything else (no build step).
- `DATA.md`: every tree's numbers, how they were fitted, sources and confidence.
- `REFERENCES.md`: the reference list. **Source of truth for the References tab**: after editing it run
  `python3 tools/build_refs.py`, which rewrites the block between `<!-- refs:start -->` and
  `<!-- refs:end -->` in `index.html` (DATA.md links point to GitHub).
- `trees.csv`: the spreadsheet of every value the simulation uses, with confidence; linked at the top of
  the References tab. **Generated**: after changing `SPECIES` or DATA.md's tree tables run
  `node tools/build_csv.js` (it also warns if DATA.md and main.js disagree).
- `HISTORY.md`: the reviewed list of timeline facts (the copy in use is `HISTORY` in main.js).
- `.claude/launch.json`: dev server `trees-dev` (`python3 -m http.server` on `$PORT`, else 8340; `autoPort`).

## main.js layout (top to bottom)
utils → **species** (`SPECIES` table, `FACTS` hover text) → **growth** (`curve`, `stateAt`) → **skeletons** (`genBroad`,
`genConifer`, `ENV` crown envelopes) → canvas + paper texture → **pencil strokes** (`pline`, `limb`,
`scribble`, `tuft`, `weep`, `pcircle`) → **trees** (`drawBroad`, `drawConifer`, `drawPalm`, `drawTree`)
→ **the sheet** (grid, axis, ground, 1.75 m person for scale, `labelLines`/`labelRoom`/`drawLabel`) →
**state** (`selected`, `buildTrees`, `maxYear`, `targetView`, `columnWidths`, `layout`, `render`) → **controls** (picker, play,
reset, speeds, scrub, "Let trees die", picker lock) → **information panel** → **history text** (`HISTORY` data near the top; `checkHistory`, `placeHistory`,
`drawHistory` after `render`) → **hover facts** (`updateTip`,
hit areas in `hits` from `render`) → `frame` → **poster mode** (`drawPoster`) → **intro** (`showIntro`).

## Systems
**Species.** 23 trees. First row (no `group`): coast redwood, giant sequoia, bald cypress, white pine,
mountain ash, English oak, sugar maple, paper birch, Lombardy poplar, weeping willow, coconut palm, apple,
bristlecone pine. Second row (`group: 'more'`, "from other countries"): Norway spruce, European beech,
Scots pine, teak, European larch, silver birch, black alder, European ash, kauri, Paraná pine.
Fields: `H` mature height, `CW` crown width, `D` d.b.h., `life` typical lifespan, `t50`/`c` height curve,
optional `dt50`/`dc` diameter curve, `form` (`broad`, `conifer`, `palm`), `bark`, and drawing params `P`.
`sp.seed` comes from the array index, so **reordering or inserting species changes other trees' shapes**:
replace in place or append.

**Growth.** Height = `H · curve(age, t50, c)` (Chapman-Richards: `(1 − e^(−k·age))^c`, `k` from `t50`).
`t50` and `c` are **fitted to published heights at known ages** (see DATA.md; fits were done with small
node scripts minimising relative error). Crown width uses the same kind of curve (shape fixed at 1.2), 10% slower (palms: full width
by ~year 6). Trunk: `dt50/dc` if given, else half-way at min(4·t50, 0.3·life); palms don't thicken.
Last 15% of life: foliage thins and some branches are lost, each with everything growing from it (decline). European trees' curves come from German yield tables
(ForestElementsR package); the yield-table site class chosen is the one heading for the EU atlas's
typical mature height.

**Death.** "Let trees die" checkbox (default on): at `life` the tree is bare and pale, stays standing
(no decay or falling: no snag data). Off: trees keep growing in full leaf past their lifespan, labelled
"† would have died at N". A run ends 20 years after the longest-lived selected tree dies.

**Run flow.** No trees are picked at first; Play and the year slider are disabled while none are. Pick 1–5 trees. Once a run starts (`playing || year > 0`), the picker is locked
(`pickerLocked`, `syncPickerLock`) so a newly picked tree can't appear fully grown and give things away.
Reset clears to 0 years, keeps the selection, unlocks the picker. Play at the end restarts. The year shows
as "N years". Space toggles play, unless the
keyboard focus is on a button or checkbox, which it presses instead (mouse clicks drop the focus: `dropFocus`).

**Phones** (`PHONE`: up to 700 px wide or 500 px high). During a run (`body.running`) the picker and the
subtitle are hidden and labels drop the Latin name, to give the drawing room; Reset brings them back. Before
a run the header scrolls if it's too tall, so Play stays on screen; on a small phone the
drawing may have no height at all until play (with too little to draw in, it's blank paper). Sideways (up to 500 px high), a run also hides the title and
fits the controls on one line. Upright, the two checkboxes sit side by side, and "speed:" is grouped
with its buttons (`.speed-group`). A change of width clears any history fact on screen. Upright, the ? sits beside the title, buttons are
big enough to tap (44 px; tree buttons 34) and the intro's captions are larger. The phone queries (`PHONE`,
`UPRIGHT`) are in both `main.js` and `index.html`: keep them the same.

**Labels.** Under each tree: name, Latin name, height, then status ("full size", "† died at N",
"reached N m", "† would have died at N"). No age per tree. Lines shrink, then wrap, to fit the column;
the space below the ground (`labelRoom`) is sized for the tallest possible label so the ground never moves.

**Drawing.** Broadleaves: a main axis with laterals shaped by an envelope, recursive sub-branches, leaf
clusters at tips (`cloud` scribbles, `tuft` needle bursts, `weep` hanging strands); x is spread outward
(|x|^0.8) so foliage fills the crown. Options: `sparse` (skip some clusters), `ink`
(lighter foliage), `tuftN`, `fruit` (apple), `flare` (buttressed base: bald cypress, teak). Conifers:
whorls of branches with needle ticks; old trees shed lower branches (`lift`) and branch length is scaled
over the living crown (`reach`) so they keep full width. Palm: curved ringed trunk, arching fronds (resting on the
ground when young), coconuts. It leans, so it's planted left of centre (`palmShift`) and `spanOf` gives the width it needs.

**Hover facts.** Pointing at a tree (its column, from the tree's current top down through its label) or
tapping it shows a pencil-style card with its name and a 2–3 sentence fact from `FACTS`. Facts never
mention height or lifespan or hint at which tree ends up biggest or oldest; each is sourced in DATA.md
("Tidbits"). The card is rechecked every frame, since trees grow under a still pointer.

**History timeline.** While playing, each time the run passes a marker (every 25 years to 400, then every
100 to 3,000; the dated ones up to 400 come up at their true age, so a year later each year after 2026) one of its 4 facts, picked at random, fades in (0.8 s), stays 4 s (3 s at 5×) and fades out (0.8 s): "25 years ago, ..." (counted from the
current year using each fact's real year) or "About 500 years ago, ...". It's placed in the top-most free
spot that no tree will reach before it fades (trees' size when it will have faded), shrinking or running as
one line along the sky if needed; if nothing fits it's skipped. Only the latest passed marker waits while
one is showing. Scrubbing and Reset clear it. The "Mute history facts" checkbox (under "Let trees die", default on) keeps it off until unticked. Facts were checked against Wikipedia (not in References).

**Information panel.** ? button (top right) or the `?` key opens "Information & guide" with three tabs:
Instructions (simple how-to, written in `index.html`; it must never hint at which tree grows
tallest or lives longest), About (the authors' note, written in `index.html`), References (generated). Esc, ?, ✕ or a click outside
closes it. While it's open the run is paused (and carries on when it closes) and the app behind is `inert`.

**Intro.** The page opens on the growth strip art (`drawPoster('strip', true)`, drawn live over
window-filling paper) with a Start button; Start (or Space/Enter) fades it out over 1.2 s to the app and
removes it. The app behind is `inert` and its keys are off (`introUp`) until then. When testing, click
`#start` first. It shows the oak full-grown, which the user chose: an exception to not revealing full sizes.

**Poster mode.** `index.html?poster=oak` or `?poster=strip` hides the app and draws 3:2 concept art
(3600×2400, laid out at 1500×1000 and drawn at 2.4×) with the app's own strokes: "Grow", a quiet 1 m/5 m
grid, the ground, and a full-grown English oak (300 years) or a growth strip (`POSTER_AGES` 20, 60, 100,
300 years) with labels and the subtitle "A tree growth simulator" (strip only). `drawPoster` swaps the global `ctx`/`dpr` to an offscreen canvas. A Save PNG
button sits under the art (not in it). Exports are in `art/`.

**Redrawing.** `frame` runs every frame but redraws the sheet only when `needsDraw` sees a change (year, trees,
scale, window, "Let trees die") or something still moving, and never behind the intro or information panel. Anything new that
changes the picture must be added there. Label measurements are kept in `fitted`.

## Running and testing
- Start the preview with `preview_start` name `trees-dev`, or open `index.html` in a browser
  (the pane shows `file://` pages as static snapshots without scripts, so use the server there).
- Useful page globals: `selected`, `refreshPicker()`, `buildTrees()`, `year`, `view.h = 0` (re-snap scale),
  `render(dt)`, `stateAt(sp, year)`, `skeleton(sp)`, `letDie`.
- **Screenshots:** don't stub `requestAnimationFrame`; the canvas then often doesn't reach the screen
  and screenshots come out blank. Set `selected`/`year` and let the loop draw, wait ~1 s, then screenshot.
  The first script run right after a page load sometimes doesn't stick; repeat it.
- A headless check: run `main.js` in node with a stubbed DOM/canvas to catch errors or slow frames.

## Open items
- Unverified values: apple lifespan (100), teak lifespan (200), bristlecone growth curve (no
  height-by-age data), most crown widths and many trunk diameters (○ in DATA.md). Beech looks slender
  because its 18 m crown width is an estimate.
- Considered and left out for lack of data: Japanese cedar/sugi (no typical lifespan), Japanese larch,
  deodar, baobab, cedar of Lebanon (no typical lifespan), cork oak (thin growth data).
- The yield-table curves are for trees grown in forest stands (a little taller and slimmer than
  open-grown trees, which the original 13 represent).
