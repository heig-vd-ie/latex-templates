# LaTeX Templates — HEIG-VD IE

Sober, institutionally-branded LaTeX templates for **reports, handouts, short documents and presentations** of the Institut d'Énergétique (IE) at HEIG-VD / HES-SO.

All templates share the same design philosophy: white background, hairline rules, one institutional accent color, and careful typography — no decorative noise.

---

## Repository structure

| Folder | Purpose |
|---|---|
| [`BeamerTemplate/`](BeamerTemplate) | Bachelor-level Beamer presentation (HEIG-VD red / HES-SO blue accents) |
| [`BeamerTemplate_MasterHES-SO/`](BeamerTemplate_MasterHES-SO) | Master-level Beamer presentation variant |
| [`HandOutTemplate/`](HandOutTemplate) | Multi-page report/handout (polycopiés, lab reports) |
| [`ShortDocTemplate/`](ShortDocTemplate) | Short documents: 1–10 pages (labs, project data, exams) |
| [`Figures/`](Figures) | Shared figures and logos referenced by `\graphicspath` |

Each template folder is **self-contained**: it compiles on its own and contains a commented, ready-to-edit example document.

## Requirements

- A full LaTeX distribution: **TeX Live ≥ 2022** or MiKTeX (packages: `beamer`, `tikz`/`pgfplots`/`circuitikz`, `siunitx`, `booktabs`, `hyperref`, `fancyhdr`, `titlesec`, `enumitem`, `xstring`, `comment`, …)
- Engine: `pdflatex` (recommended) or `lualatex`
- **Inkscape** on the system PATH (or at a standard install location) — required only if you use `\includeinkscape` figures from `.svg` sources
- Compile **twice** for corner logos and cross-references to settle

## Quick start

```bash
git clone https://github.com/heig-vd-ie/latex-templates.git
cd latex-templates/BeamerTemplate
pdflatex BeamerTemplate.tex && pdflatex BeamerTemplate.tex
```

Every template has a clearly-marked **`EDIT ME`** block near the top of the preamble: title, author, date, project name, logos, and flags. Edit that block only — the rest of the preamble is shared styling and rarely needs touching.

## Beamer templates (`BeamerTemplate`, `BeamerTemplate_MasterHES-SO`)

Sober, all-white slides following the HEIG-VD and HES-SO color codes.

Features:

- Institution corner logos (toggle with `\showcornerlogosfalse`), hairline-framed titles, discreet footline
- Native `pgfplots` charts, `booktabs` tables, TikZ examples and column layouts in the demo file
- `siunitx` configured per the course convention (`per-mode=symbol, locale=FR`)
- Light/dark mode switch: `\darkmodetrue` / `\darkmodefalse` — the whole deck (background, ink, charts, legends) adapts automatically; the official HEIG-VD red, HES-SO blue and warm grey are identical in both modes
- Page number pinned to the bottom-right corner

### Confidential presentations

For material under NDA or sensitive content, every `.tex` file carries a confidentiality flag that stamps the first page:

```latex
\newif\ifconfidential
\confidentialtrue   % set to \confidentialfalse or \confidentialtrue
```

### Notes for dark mode

- Use logos with a **transparent background** (white-matted logo files appear as white boxes on dark canvases)
- Keep dark palette colors (deep green, teal, ochre, HES-SO blue) for lines, fills and bold titles only

## Short document template (`ShortDocTemplate`)

For 2–10 page documents: laboratory sheets, project data, exercise sets and **exams**.

One source, three document kinds, selected in the preamble:

```latex
\newcommand{\DocKind}{simple}   % short document, no table of contents
\newcommand{\DocKind}{toc}      % short document with table of contents
\newcommand{\DocKind}{exam}     % exam (see below)
```

Exam mode adds an orthogonal corrections toggle — compile the **student version** or the **solution version** from the same source:

```latex
\correctionsfalse   % énoncé only: \begin{corrige}...\end{corrige} blocks are dropped
\correctionstrue    % full corrigé: solutions printed, title and footer tagged accordingly
```

Further conveniences:

- Automatic title suffix (« — Énoncé » / « — Corrigé ») and matching footer tag
- Point-allocation macros: `\pts{2}` / `\pt{1}` (text — never feed them to `siunitx`)
- `cleveref`-friendly; French typography via `babel`

## Handout template (`HandOutTemplate`)

For longer documents and polycopiés: title page, table of contents, sections, figures and references. Shares the institutional palette and footer style with the other templates.

## Color palette

Institutional colors (do **not** modify):

| Color | RGB | Usage |
|---|---|---|
| `accent` | 225, 37, 27 | HEIG-VD red — frame titles, alerts, emphasis |
| `accenthesso` | 0, 96, 156 | HES-SO blue — example blocks, links |
| `textgrey` | 150, 139, 131 | Warm grey — captions, footers |

Extended working palette for figures and diagrams: `accentgreen`, `accentpurple`, `accentorange`, `accentpink`, `accentteal`, `accentgold`. All shares are calibrated for comparable luminance (~40–50 %), keeping charts readable in grayscale print.

## Conventions

- Units: always `\qty{value}{unit}` (siunitx v3 syntax), decimal separator handled by `locale=FR`
- Displayed equations: `\[ ... \]`, never `$$ ... $$`
- Vector quantities: `\bm{u}` (`bm` package); textual subscripts upright (`u_{\text{rms}}`)

## Contributing

Issues and pull requests welcome — for internal use, contact the maintainers of the institute's teaching materials first.

## License

<!-- TODO: choose a license (e.g. CC BY-SA 4.0 for the templates) -->

---

*Maintained by tProf. Daniel Siemaszko, Institut des Énergies, HEIG-VD (HES-SO).*
