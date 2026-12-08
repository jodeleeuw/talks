# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repo shape

This repo is a collection of [Slidev](https://sli.dev) talks. Each talk is a self-contained directory, scaffolded from `template/`. Kept talks live under `talks/<bucket>/<name>/` (e.g. `talks/workshops/ursi-agentic-ai`, `talks/classes/…`); throwaway generations go in `tmp_talks/` (gitignored). Never scaffold at the repo root — the `pnpm new` picker starts there, so drill into `talks/` first. Talks own their dependencies — there is no shared/hoisted `node_modules`, every talk installs/builds independently:

```bash
cd <talk-dir>
pnpm install
pnpm dev       # dev server at :3030
pnpm build     # static SPA into dist/
pnpm export    # PDF (requires playwright-chromium)
```

**Package manager: pnpm, not npm.** Each talk still has its own `node_modules`, but pnpm hard-links every package from one global content-addressable store (`~/Library/pnpm/store` on this machine), so identical dependency versions across dozens of talks cost disk space only once. `npm install` would re-copy ~450 MB per talk and defeats this — always use `pnpm`. pnpm is provided by Corepack (`corepack enable pnpm`); the version is pinned in each `package.json`'s `packageManager` field. The Corepack/pnpm-11 loader needs Node 20+ (Node 24 in use here; nvm's default alias must point at it).

The root `package.json` exists only to expose `pnpm new` → `scripts/new-talk.mjs`, the interactive scaffolder. It presents a searchable, navigable folder picker (type to filter the current dir, ⏎ to drill in, "use this folder" to choose a parent) built on `@inquirer/prompts` — its one root `devDependency` — then prompts for a name, copies `template/`, patches the new `package.json` name, runs `pnpm install`, opens VS Code, and starts the dev server. `README.md` also documents the by-hand `cp -r template/ …` flow. The other common path right now is the `pptx-to-slidev` skill — see below.

## The tooling, not the talks

Much of the work is on the PPTX → Slidev pipeline. Its output lands in `tmp_talks/` unless the user asks for a kept talk under `talks/`. `*.pptx` source files are gitignored.

## Deploy (GitHub Pages)

`.github/workflows/deploy.yml` runs on push to `main`: it builds every directory under `talks/` that has a `package.json` (any nesting) with `pnpm build --base /<repo>/<path-under-talks>/` and publishes them with a generated index page. Only `talks/` is deployed — not the root, not `tmp_talks/`.

Because of the non-root base, relative `./images/foo.png` paths break in the deployed build. Put assets in the talk's `public/` dir and reference them via `import.meta.env.BASE_URL`: `<script setup>const base = import.meta.env.BASE_URL</script>` … `<img :src="base + 'images/foo.png'" />`.

## Shared components (`addons/cogsci-demos`)

Interactive demos used by more than one talk (`<TuringMachine>`, `<HodgkinHuxley>`, `<PerceptronPlayground>`, `<FlashTrial>`, `<InteractiveActivation>`, `<ActivationUnit>`, `<DeltaRule>`, `<BackpropChain>`, `<GradientDescent>`, `<TrainingBatches>`, `<OverfitPlayground>`, `<PolynomialFit>`, `<ThreeLevels>`) live in `addons/cogsci-demos/`, a local Slidev addon. A talk opts in with `addons: ['@/../../../../addons/cogsci-demos']` in its headmatter (`@/` = the talk's folder; one `../` per level up to the repo root). No install step and edits are live. It sits outside `talks/` so the deploy workflow doesn't try to build it as a talk. See its README for props. Most take `:step="$clicks"` for click-driven builds and `:controls="false"` to hide their buttons; shared logic lives in its `lib/` and the `.cd-*` control styles in its `styles/index.css`. Course-agnostic components that belong in every talk go in the theme instead; a talk's own one-off components stay in its `components/`.

## Skills

Three skills under `.claude/skills/` drive the workflow:

- **`google-slides-export`** — pulls a Google Slides deck (or a whole Drive folder) down to `.pptx` via browser OAuth. Run this first when the user only has a Slides URL.
- **`pptx-to-slidev`** — the main one. `prep.py` scaffolds a new talk dir from `template/`, extracts images, and emits `_analysis.json` + `_analysis.md`. Claude then reads the analysis and hand-writes `slides.md`. Read `.claude/skills/pptx-to-slidev/SKILL.md` end to end before invoking — it documents the click-mapping rules, the `<Diagram>` spec, and several non-obvious gotchas.
- **`slidev`** — general Slidev reference (layouts, components, Vue/Markdown interop).

`.claude/scripts/verify-talk.sh <talk-dir>` builds a talk and screenshots every slide; `cleanup-talk.sh` is its companion.

## The `slidev-theme-fenbrook` theme

The theme lives in its own GitHub repo: [jodeleeuw/slidev-theme-fenbrook](https://github.com/jodeleeuw/slidev-theme-fenbrook). Talks consume it as a dependency — `template/package.json` pins `"slidev-theme-fenbrook": "github:jodeleeuw/slidev-theme-fenbrook#main"` and `template/slides.md` headmatter uses `theme: fenbrook`. Nothing else is needed: no `vite.config.ts`, no relative paths, no per-talk wrapper for `<Diagram>` (Slidev auto-registers theme components globally). To pin a stable version, switch `#main` to a tag like `#v0.1.0`.

What the theme provides:

- **Layouts** — `default` (vertically centered), `cover`, `section`, `center`, `cover-day` (course-lecture opener: course/event mark, big question in the H1 slot, discussion prompt in the `::discussion::` named slot), `media` (text + dominant media — `::media::` slot accepts `<img>`, `<Youtube>`, `<iframe>`, `<video>`, etc.; props: `side`, `bleed`, `caption`, `captionSide: 'bottom' | 'right' | 'left'`), `aside` (main + sidebar definition; props: `side`, `asideStyle: 'rail' | 'card'` — `'card'` for rounded-border callouts), `quote` (decorative bigmark + ::attribution::), `outro` (closer with optional ::next:: housekeeping), `gallery` (2-6-image grid via named slots `::a::`–`::f::` plus optional `::overlay::` for a centered card; props: `cols`, `fit`, `gap`, `radius`, `bleed`), `image-bg` (full-bleed background image with overlaid text; props: `image`, `align`, `darken`, `position`, `tint`), `image` (full image with optional `caption` and `captionPosition: 'top' | 'bottom'`; use for naked thumbnails or oversized figures), `panel` (top-anchored title + flex body — use whenever a slide has a tall `<DataTable>`, `<Diagram>`, or chart that would push the H1 off-screen under `default`'s vertical-centering; props: `align: 'left' | 'center'`, `gap`), `fact` (impact-stat layout — big serif-italic number/phrase in the H1 slot, supporting caption as h2 or p; props: `source` for a small citation, `align: 'center' | 'left'`), `two-cols-header` (header in the default slot, two columns in `::left::` / `::right::` named slots; props: `cols: 'equal' | 'left-wide' | 'right-wide'`, `gap`).
- **Styles** — `styles/layout.css` + `code.css` define design tokens (`--fenbrook-bg`, `--fenbrook-fg`, `--fenbrook-accent`, etc.), the type scale, and base layout. `.slidev-layout` sets `display: flex; flex-direction: column; justify-content: center; height: 100%` so content centers vertically by default.
- **`<Hi>`** — inline keyword highlight: `<Hi>word</Hi>` (or `variant="solid|box"`).
- **`<Quiet>`** — companion to `<Hi>`. Mutes color + drops opacity so the surrounding sentence fades behind the highlighted keyword: `<Quiet>Environmental</Quiet> <Hi>science</Hi>`. `variant="strike"` adds a line-through.
- **`<DataTable>`** — styled table for truth tables and small data grids: `<DataTable :headers="['A','B']" :rows="[[0,1],[1,0]]" :highlight-row="1" :highlight-col="0" />`. Monospace by default (`mono="false"` to switch off). `header-rotate="vertical-up" | "vertical-down"` rotates column headers 90° (matches PPTX `vert=270` on co-occurrence-matrix headers).
- **`<Cropped>`** — wrapper for PPTX cropped pictures. `<Cropped src :crop="{ l, t, r, b }" :aspect="[w, h]" />` fills its parent (gallery cell, media slot) and applies the scale + offset math the analysis prints under `✂ crop l=…% t=…% r=…% b=…%`.
- **`<Sticker>`** — drag-positioned floating image. `<Sticker id="…" src="./image.png" />` paired with a `dragPos:` block in slide frontmatter (`dragPos: { <id>: "x,y,w,h" }` or `"x,y,w,h,rotation"`). Wraps Slidev's built-in `<v-drag>` in frontmatter-id mode so the markdown body stays clean even when a slide has 10+ images. Double-click any sticker in `pnpm dev` to drag/resize/rotate; the editor writes the new pos back to `dragPos[id]`. Props: `frame: 'none' | 'polaroid' | 'shadow'`, `rotate` (fixed decorative tilt). Use for slides with many irregularly-placed images where `gallery`/`media`/`image-bg` don't fit; `prep.py` emits a ready-to-paste `dragPos:` block + `<Sticker>` lines under a `🪧 Sticker candidate` annotation when it spots 2+ free-floating pictures.
- **`<AnnotatedImage>` + `<Box>` / `<Label>` / `<Layer>` / `<Mask>`** — overlay primitives for image-substrate slides. `<AnnotatedImage src :viewbox="[w, h]">` provides a source-pixel coord system via Vue provide/inject; the children position absolutely in that space. Sizes itself like an `<img object-fit:contain>` — fills the available parent space without overflowing on either axis; pass `width` / `max-width` / `max-height` (CSS length or px number) for explicit caps. `layout="container"` switches to "fill an externally-sized parent" mode. Each child takes the same reveal API as a Diagram item (`reveal-at`, `reveal: { from, to | until }`, `hide-at`). `<Mask>` is shown by default and primarily uses `hide-at` to lift on click (variants: `'solid'` opaque, `'dim'` translucent darken, `'blur'` frosted glass). Replaces the older `.stage`-div + Diagram-with-overlay recipe for annotated-photo / image-swap slides.
- **`<Diagram>`** — SVG-rendering component driven by a declarative spec. Spec reference: [docs/DIAGRAM.md in the theme repo](https://github.com/jodeleeuw/slidev-theme-fenbrook/blob/main/docs/DIAGRAM.md). Uses `revealAt: N` / `reveal: { from, to }` for click-driven build-ups (translated internally to `v-click`). Outside `<Diagram>`, you write raw `v-click` directives directly on Vue elements — the two have different conventions, including the half-open range trap noted in user memory. The SKILL.md "Direct `v-click` syntax gotchas" table is the authoritative reference. Also has a `startAt: Number` prop that rewrites every reveal directive on every spec item as if the first `startAt` clicks already happened — `revealAt: 5` with `startAt: 3` becomes effective `revealAt: 2`; `revealAt: 3` becomes always-visible. `textByClick` keys shift too; the most-recent past entry overwrites the click-0 state. Lets one spec be reused across multiple slides without duplicating it. The spec also supports an `axes: [...]` field — declarative `{ kind: 'vertical' | 'horizontal', x | y, from, to, label }` chart axes that skip the fiddle of declaring axes as free-endpoint connectors with `arrow: "none"`.
- **`global-top.vue`** — persistent footer (course/event left, page number + signature mark right).

Talks configure the footer via headmatter:

```yaml
themeConfig:
  initials: jdl
  course: PSYC 101
  event: Lecture 1
  date: Spring 2026
```

Per-slide `footer: false` (or `footer: "custom text"`) overrides; `cover`, `section`, `end`, `cover-day`, `outro`, `image-bg`, and `gallery` layouts auto-hide it (see the `HIDE_ON` set in `global-top.vue`). `panel` keeps the footer (it's a content layout).

Non-obvious gotchas (mostly relevant when editing the theme repo itself):

- **The footer lives in `global-top.vue`, not `global-bottom.vue`.** Slidev's `<GlobalBottom />` renders *before* `<SlidesShow>` in the DOM (stacking behind slides), so anything in `global-bottom.vue` gets covered when slides have an opaque background — you see it flash through during fade transitions, then disappear. `global-top.vue` renders after slides so it stacks on top. The name describes z-order, not screen position.
- **Always set `layout: cover` explicitly on slide 1.** Slidev's `currentLayout` composable falls back to `'cover'` for slide 1 when `meta.layout` is missing, but that fallback depends on `currentSlideNo` which races with `currentSlideRoute` during navigation. Explicit layout eliminates the race and the resulting footer flicker.
- **UnoCSS preflight strips `ol`/`ul` markers globally.** The `default`, `panel`, and `center` layouts each re-assert `list-style: decimal | disc; padding-left: 1.5rem` via scoped `:deep(ol)` / `:deep(ul)` rules so plain markdown numbered/bulleted lists render with visible markers. The `aside` and `outro` layouts deliberately use `list-style: none` with their own `::before` arrow markers and win at equal specificity inside their own components. If you add a new layout, copy the list-fix block from `default.vue`.
- **Don't read layout via `nav.currentLayout`** in components — use `nav.currentSlideRoute.value?.meta?.layout` directly, for the same race reason.
- **Iterating on the theme**: clone the theme repo, then in a consuming talk run `pnpm link <path-to-theme-repo>` for live edits. When happy, push + tag, and bump the `#main` / `#vX.Y.Z` ref in the talk's `package.json`.

## prep.py architecture

`prep.py` is stdlib-only and parses PPTX XML directly (no `python-pptx` dependency). Two things worth knowing before editing:

- **Group transforms**: shapes nested in `p:grpSp` need transform composition (`_group_transform` + `_compose_transform` + `_walk_shapes`) to map local coords to slide-absolute coords. All shape/connector geometry in the analysis is slide-absolute — never raw local.
- **Diff blocks**: each slide's `_analysis.md` entry ends with a `**Diff from slide N**` block listing what changed since the previous slide. The skill's click-collapsing logic depends on these diffs being accurate, so changes to shape comparison need to preserve diff fidelity.

## Commit style

Look at `git log --oneline` before writing a message. Recent commits use short imperative subjects (`Ignore __pycache__/`, `Snap PPTX connectors to shape edges and match source routing`) with optional one-paragraph bodies explaining *why*, not what. Add the `Co-Authored-By` trailer for Claude commits.
