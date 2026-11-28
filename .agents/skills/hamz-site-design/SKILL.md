---
name: hamz-site-design
description: Use when building, redesigning, reviewing, or publishing any page in the hamz.ai-pages repo (hamz.ai/lab, lab field notes and studies, the designing-agentic-ai field guide, work/ case studies, case-playtesting, clara, builder) - a new post or field note, "make it match the lab", "match the lunch-and-learn post", text that "doesn't go left to right", diagrams or screenshots for a post, adding a post to the lab dashboard or ledger, or promoting a draft.html to live. Holds the page anatomy, reading column, colour tokens, figure system, and the draft-to-publish checklist. For how the words sound, use hamza-voice; for app and product screens, use product-ui-principles.
---

# hamz.ai site design

The site is a set of single-file HTML pages (inline CSS and JS, Google Fonts the only external request) served by GitHub Pages from `main` of `HamzaYM/hamz.ai-pages`. A push to `main` is live in about a minute. The homepage at www.hamz.ai is Framer and is not in this repo.

**The reference page is `lab/harness/index.html`.** When this file and that page disagree, the page wins. Copy its `<head>`, nav, theme toggle, figure CSS, and footer instead of rebuilding them.

## The standard

Linear and Apple Notes restraint: one clear purpose per page, simple structure. A page carries no taglines, slogans, marquee pills, "hover or tap" helper text, secondary labels, numbered section eyebrows, or repeated badges. When something needs explaining, the layout changes before any copy is added. Definitions and provenance go in tooltips (an element with class `hot`, `tabindex="0"`, `data-tt` for the title and `data-tip` for the text), never in extra visible lines.

## Page anatomy

- **Nav and footer:** a 1080px container (`.nav-inner`, `.foot`), 24px side padding, 16px under 560px. The nav is sticky above 640px. Brand `hamz.ai` with the `.ai` in teal, then `/ lab` in faint mono. Links: Lattice, Agent topologies, Skills, Learn. Then the three-way theme toggle (auto, light, dark).
- **Reading column:** every article body sits in `.wrap{max-width:760px;margin:0 auto;padding:0 24px}`. The hero, headings, prose, figures, tables and closing link all share its left edge, and the column is centered on the page. The text runs the full column width; no element sets a narrower `max-width` (no 68ch or 640px paragraphs). Index pages (`lab/index.html`, `builder/`) keep the wider 1080px grid.
- **Hero:** `header.hero` holds an optional mono eyebrow, the `h1` (Space Grotesk 600, `clamp(28px,5vw,44px)`, `max-width:20ch`), and one mono meta line. The meta line differs by page type:
  - Field notes: eyebrow `The lab / field note`, meta `Field note · <Month YYYY>`.
  - Long lab pages and guides: `By Hamza Malik · <date or context>`.
  - Client case studies: `Anonymized case study · <sector> · Details generalized`.
- **Body:** system-sans 16px, line-height 1.7, `--dim` text. `h2` is Space Grotesk 24px (21px on phones) with 56px above it. JetBrains Mono appears only in the nav, eyebrows, meta lines, small caps labels and code.
- **Close:** a `.back` link row, then the footer: `hamz.ai · Hamza Malik · <section>` on the left (The Lab, or Anonymized case study), and GitHub, LinkedIn, Builder, hamz.ai → on the right. Every page uses the same four footer links.
- **Corners and depth:** square corners everywhere (`border-radius:0`), hairline `--line` borders, no shadows.

## Theme and tokens

Dark is the default. Each theme sets the same tokens three times: in `:root` (dark), in a guarded light block `@media (prefers-color-scheme:light){:root:not([data-theme="dark"]){…}}`, and under `:root[data-theme="dark"]` and `:root[data-theme="light"]`. The toggle stores its choice in `localStorage` under the key `hamz-theme`, and every read and write of it is wrapped in try/catch.

| Token | Dark | Light |
|---|---|---|
| `--bg` | #0F0F0F | #F7F5F2 |
| `--raised` | #161616 | #FFFFFF |
| `--line` / `--line-strong` | #262626 / #333333 | #E4E0D9 / #D2CCC2 |
| `--ink` / `--dim` / `--faint` | #F2F2F0 / #9A9A94 / #85857F | #191C1B / #555C58 / #646B67 |
| `--teal` | #2BD7AF | #05705B |

Fonts: `--display` Space Grotesk, `--sans` system-ui, `--mono` JetBrains Mono. Links are teal with no underline until hover. Focus is a 2px teal outline.

## Figures

Each figure is one of three kinds:

1. **Redrawn diagram (inline SVG).** Use this when the argument hangs on the picture: boxes, arrows, loops, sequences, before and after. Text stays real SVG text in the system sans, with short caps labels in mono. Each SVG has `role="img"` and an `aria-label` that states what the figure shows, as a sentence. It comes as a pair: `.fig.wide`, plus a stacked `.fig.narrow` that replaces it at `max-width:760px` (narrow is capped at 420px wide). Text inside a figure never renders below about 10px at phone width.
2. **Framed screenshot.** Use this when the look is the content: charts, slides, mockups, dense tables. Wrap it in `figure.shot`, give it a 1px `--line` border on the cream `--slide` background, and make it a JPEG (quality 85, 1600px wide, via `sips`) with `width`, `height`, `loading="lazy"` and real alt text.
3. **HTML rows or a table.** Use these when a reader may want to copy the text (`.rows`, `.r`, `.k`, `.v`).

**Colour roles** stay the same on every page and in every figure:

| Role | Dark fill / stroke | Light fill / stroke |
|---|---|---|
| Model or agent (`--mod-f`/`--mod-s`) | #122B26 / #2BD7AF | #E2F2EE / #05705B |
| Person or context (`--ctx-f`/`--ctx-s`) | #261F17 / #D49B54 | #F4ECE1 / #96692E |
| Tool or system (`--tool-f`/`--tool-s`) | #1B1E2E / #8B98D6 | #EAEBF4 / #4F5B93 |

One more role exists for figures where the blocker or failure IS the point (hold-ups, struck-out manual work, an action that isn't allowed): `--risk-s`, a restrained red stroke, #E07A6E dark and #B0342A light, used as a stroke or strike-through rather than a fill. Elsewhere it stays out.

Arrows use the neutral `--edge` (#5C5C58 dark, #8C857A light). Harness and container outlines use the dashed `--shell`. **Solid teal marks the one key loop or path in a figure, and nothing else.** Legends use the role names in the table above.

Some slides come from Hamza's talks, and those decks use Anthropic's brand kit. Redraws use none of it: no Poppins, Lora, or clay #CC785C. Screenshots of the slides are fine.

**Build-on-scroll** is used only where the build order teaches something. The figure gets the `pre` class (its steps hidden) only if it starts below the fold. It renders complete when it's already in view at load, when JS is off, when reduced motion is set, and in print. A `↻ Replay` button sits in the figcaption.

## Drafts and publishing

1. A rewrite lives as `<page>/draft.html` next to the live `index.html`, with `<meta name="robots" content="noindex">` as its only draft marker.
2. Before publishing, copy the live `index.html` files to `~/Documents/hamz.ai-pages-archive/<YYYY-MM-DD>-<reason>/`, mirroring the repo paths. Also compare old against new for lost substance (claims, examples, reasons, sources, caveats) and put back anything important.
3. To publish, move `draft.html` over `index.html`, delete the noindex line, and set `dateModified` in the JSON-LD and the visible "Updated" line.
4. Register a new post in three places:
   - **The lab dashboard:** a `.note` entry in the field-notes ledger in `lab/index.html`, which sits directly under the hero. Posts in a series go in their series group (`#series`) in part order. Other posts go under "Earlier notes", newest first. Each entry has a date, a title link and a one-sentence summary in his voice. A published entry gets no chip and no side link that repeats the title link. Only a Drafting entry carries a `Drafting` chip, and it has no link.
   - **`llms.txt`:** one line.
   - **`sitemap.xml`:** one `<url>`.
5. Check every changed page at 1440px and 390px, in both themes:
   - nothing overflows (`document.documentElement.scrollWidth <= innerWidth`)
   - every inline script passes `node --check`
   - every link and in-page anchor resolves
6. Commit only the files the work touched. The repo often holds Hamza's own uncommitted edits, so stage paths explicitly, never `git add -A`. Commit messages carry no AI attribution or co-author trailers.

**The site is one connected thing.** Hamza expects a change in one place to show up everywhere the page is described, so a change isn't finished until all of these agree with the page:

- **Title:** the page's `h1`, `<title>`, `og:title` and JSON-LD headline.
- **Lab dashboard:** its ledger entry, and any card that names the page.
- **Learn page:** its links and glossary.
- **Other pages:** the builder page's links, and the next- and previous-post links in a series.
- **Machine-readable files:** `llms.txt` and `sitemap.xml`.
- **Descriptions and dates:** the meta and og descriptions, and `dateModified`.

Before committing, grep the repo for the page's slug and its old title.

**Anchors other pages link to** (keep their ids):
- Field guide: `designing-agentic-ai/#not-every-step`, `#why-multi`, `#the-shapes`, `#parallel`, `#caching`
- Lab pages: `lab/learn/#what-is-a-skill`, `lab/learn/#how-agents-work`, `lab/harness/#model`, `#harness`, `#context`, `#tools`, `#mcp`, `lab/#notes`, `lab/#series`, `lab/#note-feasibility-engine`
- Series: `lab/harness/` (part 1), `lab/first-principles/` (part 2) and `lab/redesign/` (part 3). Each one links to the next, and parts 2 and 3 open with "In the previous post…".

## Words

All copy is in Hamza's voice: use the `hamza-voice` skill. Two of its rules matter most on these pages: use digits for exact counts in prose, and keep his own phrasing over smoother rewrites. His long-form pages carry his reasoning, so a rewrite that drops an example he chose has lost something, even if it reads cleaner.
