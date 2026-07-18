# PaletteForge v0

A universal color-scheme generator — Adobe-Color-style harmony wheel, but instead of
stopping at swatches it **mass-generates complete UI themes** (backgrounds, surfaces, text,
actions, warning states) with WCAG contrast auto-enforced.

**One file, zero dependencies.** Open `index.html` in any browser (double-click / `open index.html`).
Vanilla JS, no CDN, works from `file://`. Library persists in `localStorage`.

## Why

I run a real-estate operation and build my own internal tools — dashboards, admin
pages, small web apps. Every one of them needs a theme, and I kept doing the same
dance: pick colors in Adobe's wheel, hand-translate them into bg/surface/text/action
variables, then discover half the pairs fail contrast. PaletteForge collapses that:
seed a color, pick a harmony, and get whole batches of complete light+dark UI themes
that already pass WCAG, exportable as CSS variables ready to paste into a project.

**Status:** in-progress, shared to show the approach. v0 is deliberately a single
HTML file; the engine is written to port to Rust/WASM later (see below).

## What it does

1. **Color-theory engine** (HSL wheel for harmony + OKLCH for perceptual lightness surgery).
   From one seed color it derives palettes via the classic relationships:
   complementary, split-complementary, analogous, triadic, tetradic/square,
   monochromatic (tint/shade ramps), and **random jump** (re-seeds a hue well outside the
   current range). Palette sizes: 1 / 3 / 5 colors, like Adobe's tool.

2. **Theme generation** (the point). Every palette auto-expands into a full UI theme with a
   light **and** dark variant: `bg, surface, border, text, muted text, primary (+label),
   accent (+label), warning (+label)`. Each pair is WCAG-checked and **auto-adjusted in OKLCH
   lightness until it passes** — text 4.5:1 (targets 7:1/AAA), muted 4.5:1, UI components
   (primary/accent/warning vs bg) 3:1, button labels 4.5:1. Ratios are shown in a table with
   AA / AAA / AA-UI badges. The preview pane renders a mini mock UI (top bar, card, input,
   buttons, badges) with a light/dark toggle.

3. **Controls**: seed picker (color well + hex field), "seed acts as main or contrast" choice,
   relationship selector (incl. "mix" which cycles all), palette size, **Generate batch**
   (10/15/20 themes at once in a grid, each with mini light+dark preview and pass/worst-ratio
   readout), Shuffle (jitters unlocked swatches), Random jump, and **per-swatch locks** that
   survive Generate/Shuffle.

4. **Save / export**: localStorage theme library (save/load/delete), plus three exports per
   theme (copy-to-clipboard modal):
   - **CSS custom properties** — `--pf-*` vars, light in `:root`, dark under
     `@media (prefers-color-scheme: dark)`.
   - **JSON** — full theme object incl. contrast report.
   - **Mission Control snippet** — drop-in `:root` / `:root[data-theme="dark"]` / media-query
     block using the exact variable names of my **Mission Control** project's page
     (published alongside this repo)
     (`--bg --card --ink --muted --line --terra --terra-dk --teal --ok --ok-bg --err --err-bg
     --field-bg --hover --shadow`). `--terra`=primary, `--teal`=accent, `--err`=warning,
     `--ok` is a derived green checked to 3:1.

5. **Seed library** — five Adobe palettes I liked are preloaded and named (rename freely):
   Sage & Plum, Electric Pop, Signal Blue, Dark Umber, Rose Harbor. Click any swatch to use
   it as a seed, or "Use" to load all five directly as the working palette.

## Notes for hacking

- Everything lives in `index.html`. The engine is plain functions exposed on `window.PF`
  (`buildPalette`, `buildTheme`, `toCSS`, `toJSON`, `toMC`, `contrast`, `ensureContrast`),
  so it is scriptable from the console.
- Harmony math runs on the classic HSL wheel (matches Adobe's behavior); all
  lightness/contrast adjustment runs in OKLCH with gamut clamping, so hue and chroma are
  preserved while lightness moves.
- Contrast is WCAG 2.x relative-luminance ratio; the auto-fixer walks OKLCH L in 0.02 steps
  away from the background, falling back to chroma reduction at the extremes.

## Born-Rust rule: consciously deferred

Per my standing rule, new tooling should be born Rust. v0 ships as a single HTML file to get
the UI/UX and theme heuristics right fast. **The color-theory + theme engine (conversions,
harmony offsets, contrast auto-fix) is deliberately written as pure, dependency-free functions
so it ports 1:1 to a Rust/WASM crate once the tool stabilizes** — the JS engine block is marked
with a comment in `index.html`. Planned shape: `paletteforge-core` crate (hex/HSL/OKLCH,
harmony, WCAG fit) compiled to WASM, with this HTML as the thin UI on top.

## License

MIT — see [LICENSE](LICENSE).
