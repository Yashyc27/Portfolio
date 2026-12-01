# OpenSim-Coder Portfolio Integration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add **OpenSim-Coder** (`https://github.com/Yashyc27/Opensim_Coder`) as a featured gallery project, dedicated case study page, and resume entry while preserving the site's dark editorial design system.

**Architecture:** Extend the existing zero-build static HTML/CSS site using `assets/css/tokens.css`, `assets/css/components.css`, and `assets/css/site.css`. Stage a custom dark-mode SVG thumbnail (`project-opensim.svg`) plus four clean UI screenshots from `Opensim_Coder/docs/`, add minimal scoped CSS for the screenshot grid and benchmark comparison table, author `projects/opensim-coder/index.html`, and wire it into `projects/index.html`, `resume/index.html`, `sitemap.xml`, and neighboring `case-next` navigation.

**Architecture Diagram:**

```mermaid
graph TD
    A["assets/img/project-opensim.svg & 4 PNGs"] --> B["projects/index.html (Gallery Card #1)"]
    A --> C["projects/opensim-coder/index.html (Case Study)"]
    D["assets/css/site.css (.case-screens, .case-table)"] --> C
    C <-->|"case-next links"| E["projects/elpcare/index.html & projects/bedrock-rag/index.html"]
    F["resume/index.html (Selected Projects)"] --> C
    G["sitemap.xml"] --> C
```

**Tech Stack:** Semantic HTML5, modular CSS (`tokens.css` + `components.css` + `site.css`), vanilla JS (`assets/js/site.js`), SVG, static PNG assets.

**Spec:** [opensim-coder-design.md](file:///C:/Users/ychau/.gemini/antigravity/brain/15356733-5da0-4a95-ba2b-835d1a6a80e6/opensim-coder-design.md)

## Global Constraints

- Static HTML5, modular CSS, and vanilla JS only; no frameworks, package managers, or build tools (`PRODUCT.md`).
- Canvas `#090B12`, raised surfaces `#10131C` / `#171B27`, primary blue `#6EA4FF`, secondary violet `#A58AFF`, typography `Space Grotesk` + `IBM Plex Mono`, max width `72.5rem` (`DESIGN.md`, `assets/css/tokens.css`).
- Mobile breakpoints at `760px` and `540px` / `420px` with zero horizontal overflow; numeric table data uses `tabular-nums` (`craft-floor.md`).
- All `.section` blocks preserve at least `56px` top padding at mobile (`<=760px`) per `.impeccable/config.json`.
- Copy strictly matches verified `Opensim_Coder` source code: static `lxml` + `ast.parse` checks do **not** execute OpenSim C++ simulations, and benchmark numbers are explicitly scoped to the `5` unseen held-out Colab T4 cases (`opensim_benchmark_5.jsonl`, merged `fp16`).
- Use `<code>` tags instead of literal backticks in HTML prose.
- Do not modify `index.html`, `DESIGN.md`, `tokens.css`, or `assets/pdf/yash-chaudhary-resume.pdf`.

## Review Focus

- **Table overflow on 375px mobile:** The 7-column Colab benchmark table could overflow the viewport horizontally unless wrapped in an `overflow-x: auto` container (`min-width` scoped inside `.case-table-wrap`).
- **Light-mode screenshots on `#090B12` canvas:** The 4 `Opensim_Coder` UI PNGs are light-themed; without a restrained `1px solid var(--color-border)` frame and clear `<figcaption>` separation, they look harsh against `#090B12`.
- **Broken `case-next` loop or relative paths:** Adding `projects/opensim-coder/index.html` at depth 2 requires `../../assets/...` asset paths and synchronized `Prev`/`Next` links with `elpcare/index.html` and `bedrock-rag/index.html`.
- **Design detector findings (`impeccable detect`):** Missing `width`/`height` on `<img>`, `cramped-padding` on sections, unstyled focus rings, or banned eyebrow/accent borders would trigger detector errors.
- **Unverified or inflated claims:** Omitting the static-only caveat or claiming OpenSim runtime execution would violate `PRODUCT.md` evidence rules.

---

### Task 1: Stage OpenSim-Coder SVG Card Visual and UI Screenshots

**Files:**
- Create: `assets/img/project-opensim.svg`
- Create: `assets/img/opensim-dashboard.png`
- Create: `assets/img/opensim-xml-studio.png`
- Create: `assets/img/opensim-python-studio.png`
- Create: `assets/img/opensim-evaluation.png`

**Interfaces:**
- Produces: Five image files under `assets/img/` referenced by `projects/index.html` and `projects/opensim-coder/index.html`.

- [ ] **Step 1: Author `assets/img/project-opensim.svg`**

Create a `600x380` (`viewBox="0 0 600 380"`) dark SVG diagram matching the layout rhythm of `assets/img/project-bedrock.svg` and `assets/img/project-mlops.svg`, using `#090B12` / `#10131C` / `#171B27` surfaces and `#6EA4FF` / `#A58AFF` accents to depict `Prompt + OpenSim 4.6 Rules` -> `Qwen2.5-Coder-3B (QLoRA)` -> `lxml + AST Guardrails` -> `Repair / Output`, plus a bottom card bar titled `OpenSim-Coder` and pills (`Qwen2.5-Coder-3B`, `4-bit QLoRA`, `FastAPI`, `React`, `lxml`).

- [ ] **Step 2: Copy the 4 clean UI screenshots from the inspected `Opensim_Coder` clone**

Copy from `C:\Users\ychau\.gemini\antigravity\brain\15356733-5da0-4a95-ba2b-835d1a6a80e6\scratch\Opensim_Coder\docs\` into `assets/img/`:
- `dashboard.png` -> `assets/img/opensim-dashboard.png`
- `xml-studio.png` -> `assets/img/opensim-xml-studio.png`
- `python-studio.png` -> `assets/img/opensim-python-studio.png`
- `evaluation.png` -> `assets/img/opensim-evaluation.png`

(Exclude `settings.png` because its form inputs display a local filesystem path.)

- [ ] **Step 3: Verify staged image dimensions and files**

Run PowerShell check to confirm all 5 files exist, are non-empty, and inspect PNG pixel dimensions for accurate `width`/`height` HTML attributes.
Expected: All 5 files present; exact pixel `width` and `height` printed for the 4 PNGs.

---

### Task 2: Add Case-Study Screenshot Grid and Benchmark Table Styles

**Files:**
- Modify: `assets/css/site.css:152-164` and `assets/css/site.css:624-656`

**Interfaces:**
- Consumes: CSS custom properties in `assets/css/tokens.css` (`--color-surface`, `--color-border`, `--color-border-strong`, `--color-text`, `--color-text-secondary`, `--color-text-muted`, `--color-primary`, `--font-mono`).
- Produces: `.case-screens`, `.case-screen`, `.case-table-wrap`, `.case-table`, and `.case-note` classes used by `projects/opensim-coder/index.html`.

- [ ] **Step 1: Add `.case-screens` and `.case-table` rules in `assets/css/site.css`**

Inside `.case-body__content` styling:
- `.case-screens`: `display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; margin-block: 24px 36px;`
- `.case-screen`: `margin: 0; overflow: hidden; border: 1px solid var(--color-border); border-radius: 10px; background: var(--color-surface);`
- `.case-screen img`: `display: block; width: 100%; height: auto; border-bottom: 1px solid var(--color-border);`
- `.case-screen figcaption`: `padding: 10px 14px; color: var(--color-text-secondary); font: 12px/1.5 var(--font-mono);`
- `.case-table-wrap`: `margin-block: 24px 14px; overflow-x: auto; border: 1px solid var(--color-border); border-radius: 10px; background: var(--color-surface);`
- `.case-table`: `width: 100%; min-width: 540px; border-collapse: collapse; font-size: 13px;` with `th`/`td` padding `12px 14px`, bottom borders `1px solid var(--color-border)`, right-aligned numeric columns with `font-variant-numeric: tabular-nums;`, and highlighted `th` mono labels.
- `.case-note`: `margin-top: 0; font-size: 13px; color: var(--color-text-muted);`

- [ ] **Step 2: Add responsive collapse in `@media (max-width: 760px)`**

Collapse `.case-screens` to `grid-template-columns: 1fr;` below `760px` so mobile views display stacked full-width screenshots without squeezing captions.

- [ ] **Step 3: Verify CSS parses cleanly and leaves existing pages untouched**

Run `impeccable.cmd detect --json assets/css/site.css` (or inspect computed styling in Task 5) and confirm no syntax issues or unintended overrides.

---

### Task 3: Author `projects/opensim-coder/index.html` Case Study

**Files:**
- Create: `projects/opensim-coder/index.html`

**Interfaces:**
- Consumes: `../../assets/css/site.css`, `../../assets/js/site.js`, `../../assets/img/opensim-*.png`, classes from Task 2 (`.case-screens`, `.case-screen`, `.case-table-wrap`, `.case-table`, `.case-note`) and existing classes (`.case-hero`, `.case-meta`, `.case-body`, `.system-diagram`, `.case-next`, `.contact-band`).
- Produces: Route `/projects/opensim-coder/` linked from `projects/index.html`, `resume/index.html`, `sitemap.xml`, and `case-next` neighbors.

- [ ] **Step 1: Create `projects/opensim-coder/index.html` matching site shell**

Include identical `<head>` structure (meta description, `#090b12` theme-color, Open Graph + Twitter tags, canonical URL `https://yashyc27.github.io/yash-portfolio/projects/opensim-coder/`, Google Fonts `IBM Plex Mono` + `Space Grotesk`, `../../assets/css/site.css`), sticky `.site-header` with `Projects` marked `aria-current="page"`, and `.site-footer` + `../../assets/js/site.js`.

- [ ] **Step 2: Populate verified engineering content, screenshots, and benchmark table**

Write each section using verified source details from `Opensim_Coder`:
- **Hero & Aside:** Title `OpenSim-Coder`, summary covering `Qwen2.5-Coder-3B-Instruct`, 4-bit QLoRA, OpenSim 4.6 `.osim` XML & Python API synthesis, and hardened static validation; aside label `PROJECT STUDY / YASH CHAUDHARY / FINE-TUNED WORKBENCH · NO LIVE DEMO` + external link to `https://github.com/Yashyc27/Opensim_Coder`.
- **Meta Bar (`.case-meta`):** Project area (`LLM Fine-Tuning · Domain Codegen · Full-Stack AI`), Technical focus (`4-bit QLoRA tuning, deterministic lxml/AST guardrails, and FastAPI + React workbench`), Stack (`Python · Qwen2.5-Coder-3B · PEFT/QLoRA · FastAPI · React 19 · TypeScript · lxml`).
- **Sticky Lead & Workflow Diagram (`.system-diagram`):**
  1. `Task + Domain Rules` (`OPENSIM 4.6 PROMPT`) -> `Qwen2.5-Coder-3B` (`BASE / QLORA ADAPTER`) -> `Static Guardrails` (`LXML · AST · API CHECK`) -> `Workbench UI` (`SINGLE-RETRY REPAIR`).
- **Implementation list (using `<code>` tags, no literal backticks):**
  - Supervised 4-bit NF4 QLoRA fine-tuning on `50` curated examples (`opensim_train_50.jsonl`), configured in `OpenSim_Coder_Colab.ipynb` (`r=8, alpha=16`) for T4 GPU and `src/opensim_coder/finetuning.py` (`r=16, alpha=32`) for local CUDA runs.
  - FastAPI backend (`src/opensim_coder/api.py`) paired with a React 19, TypeScript, Vite, and GSAP workspace (`web/`) offering Dashboard, XML Studio, Python Studio, Model Comparison, Evaluation Bench, and Settings.
  - Hardened static verification (`validation.py`, `xml_validation.py`): `lxml` parsing with `resolve_entities=False`, `no_network=True`, `load_dtd=False`, and `huge_tree=False`; OpenSim 4.6 checks for `OpenSimDocument` version `40600`, anatomical `BodySet`/`JointSet`/`MarkerSet`/`ForceSet` sockets, muscle `GeometryPath` (`>= 2` path points), and degree/radian unit heuristics.
  - Static Python inspection via `ast.parse` and detection of non-existent OpenSim 4.6 calls (`osim.Motion`, `osim.Trajectory`, `.setPathPoints(`) without importing or executing untrusted LLM output, plus single-retry diagnostic repair (`generate_with_repair()`).
  - Adapter security boundaries (`settings.py`): Zip-Slip path-traversal rejection, `250 MB` uncompressed archive cap, and directory allowlisting for LoRA loading; verified by `15` offline unit/FastAPI tests and GitHub Actions CI.
- **Workbench Interface (`.case-screens`):** 4 screenshots with explicit `width`/`height` attributes, descriptive `alt` text, and concise `<figcaption>` labels (`Dashboard`, `XML Studio`, `Python Studio`, `Evaluation Bench`).
- **Colab T4 Benchmark (`.case-table-wrap` / `.case-table`):** Exact 5-case unseen held-out comparison (`opensim_benchmark_5.jsonl`, zero overlap with the 50 training examples, merged `fp16` weights on Colab Free Tier 15 GB T4 GPU):
  - Base Model (`Qwen2.5-Coder-3B`): `5` cases, `0.0%` Exact-Match, `40.0%` First-Try Pass, `0.0%` XML Pass, `100.0%` Python Syntax, `2` Repairs Used, `12.05 s` Mean Latency.
  - Fine-Tuned (`50`-ex QLoRA, merged `fp16`): `5` cases, `100.0%` Exact-Match, `100.0%` First-Try Pass, `100.0%` XML Pass, `100.0%` Python Syntax, `0` Repairs Used, `6.38 s` Mean Latency.
  - Follow with `.case-note` stating that exact-match is whitespace-normalized and static checks confirm XML structure/units and Python syntax only—not runtime execution inside OpenSim's C++ engine.
- **Limitations:** Static validation does not execute `.osim` models or Python scripts inside the OpenSim simulation engine; held-out benchmark covers `5` tasks; 3B CPU inference is slow without a CUDA GPU; no hosted public live demo is deployed.
- **Next/Prev (`.case-next`):** Previous `../elpcare/index.html` (`ElpCare Elder Healthcare Platform`), `All projects`, Next `../bedrock-rag/index.html` (`Enterprise Knowledge Base Q&A System`).

- [ ] **Step 3: Verify HTML syntax and `<code>` formatting**

Check `projects/opensim-coder/index.html` contains zero literal backticks in visible text and all relative paths (`../../assets/...`, `../elpcare/index.html`, `../bedrock-rag/index.html`) resolve.

---

### Task 4: Wire OpenSim-Coder into Projects Gallery, Resume, Sitemap, and Neighboring Studies

**Files:**
- Modify: `projects/index.html:66-71`
- Modify: `projects/elpcare/index.html:19`
- Modify: `projects/bedrock-rag/index.html:19`
- Modify: `resume/index.html:76-83`
- Modify: `sitemap.xml:6-15`

**Interfaces:**
- Consumes: `projects/opensim-coder/index.html`, `assets/img/project-opensim.svg`.

- [ ] **Step 1: Add OpenSim-Coder `.project-card` first in `.project-gallery` inside `projects/index.html`**

Insert an `<article class="project-card">` before `Enterprise Knowledge Base Q&A`:
- Visual: `<a class="project-card__image project-card__image--blue" href="opensim-coder/index.html" aria-label="Open OpenSim-Coder case study"><img src="../assets/img/project-opensim.svg" alt="" loading="lazy" width="600" height="380"><span>LLM · QLORA · VALIDATION</span></a>`
- Body: `<h3><a href="opensim-coder/index.html">OpenSim-Coder</a></h3>`, description summarizing Qwen2.5-Coder-3B QLoRA fine-tuning and static XML/AST validation for OpenSim 4.6, stack `Python · Qwen2.5-Coder-3B · QLoRA · FastAPI · React · lxml`, and links to `opensim-coder/index.html` (`Case study`) + `https://github.com/Yashyc27/Opensim_Coder` (`GitHub repository`).

- [ ] **Step 2: Update `.case-next` ring in `projects/elpcare/index.html` and `projects/bedrock-rag/index.html`**

```diff
--- projects/elpcare/index.html
- ...<a href="../bedrock-rag/index.html"><span class="case-next__label">Next study</span><span class="case-next__title">Enterprise Knowledge Base Q&amp;A System</span></a>
+ ...<a href="../opensim-coder/index.html"><span class="case-next__label">Next study</span><span class="case-next__title">OpenSim-Coder</span></a>
```

```diff
--- projects/bedrock-rag/index.html
-<section class="wrap case-next"><a href="../elpcare/index.html"><span class="case-next__label">Previous study</span><span class="case-next__title">ElpCare Elder Healthcare Platform</span></a>...
+<section class="wrap case-next"><a href="../opensim-coder/index.html"><span class="case-next__label">Previous study</span><span class="case-next__title">OpenSim-Coder</span></a>...
```

- [ ] **Step 3: Add OpenSim-Coder to `Selected projects` in `resume/index.html`**

Insert a `.resume-item` at the top of `Selected projects` in `resume/index.html` with title `OpenSim-Coder`, org/stack line `Qwen2.5-Coder-3B · QLoRA · FastAPI · React · TypeScript · lxml`, summary of 4-bit QLoRA tuning and hardened static validation for OpenSim 4.6 XML and Python synthesis, and `<a class="resume-item__link" href="../projects/opensim-coder/index.html">Case study ↗</a>`.

- [ ] **Step 4: Register URL in `sitemap.xml`**

Add `<url><loc>https://yashyc27.github.io/yash-portfolio/projects/opensim-coder/</loc></url>` in alphabetical order inside `sitemap.xml`.

---

### Task 5: End-to-End Verification (Links, Impeccable Detector, and Visual Browser Check)

**Files:**
- Inspect only: all 14 site HTML files, `assets/css/site.css`, `sitemap.xml`

- [ ] **Step 1: Verify all internal HTML links, image dimensions, and sitemap URLs**

Run PowerShell link-resolution check across all site `.html` files (expected: 0 missing relative paths or assets) and confirm `sitemap.xml` lists all 14 routes.

- [ ] **Step 2: Run Impeccable design detector on all changed UI targets**

Run:
```powershell
& "C:\Users\ychau\.gemini\config\skills\impeccable\scripts\impeccable.cmd" detect --json "projects/opensim-coder/index.html" "projects/index.html" "resume/index.html" "assets/css/site.css"
```
Fix any real findings (no unreviewed suppressions) and re-run once if fixes are made.

- [ ] **Step 3: Visually inspect rendered pages in a headless/live browser**

Start a local static HTTP server (`python -m http.server`) and inspect `projects/index.html`, `projects/opensim-coder/index.html`, and `resume/index.html` via the browser subagent at desktop (`1280px`+) and mobile (`375px`) widths to verify dark contrast, screenshot framing, table scrolling, SVG legibility, and zero horizontal overflow.
