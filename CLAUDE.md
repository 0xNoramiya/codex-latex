# CLAUDE.md

Guidance for AI assistants (Claude Code, Codex, etc.) working in this repository.

## What This Repo Is

`codex-latex` is a packaged **AI agent skill** for research-grade LaTeX authoring,
editing, and diagnostics. It is **not** a LaTeX application — it is a bundle of
templates, reference guides, and deterministic Bash scripts that an agent loads to
handle paper workflows consistently (scaffold, compile, lint, fix references).

Originally authored as a Codex skill (`$codex-latex`), the same assets and scripts
are usable directly from a shell, so the skill works equally well when driven by
Claude.

## Repository Layout

```text
.
├── LICENSE                       # MIT
├── README.md                     # Human-facing docs (install + script usage)
├── CLAUDE.md                     # This file
└── codex-latex/                  # The skill package
    ├── SKILL.md                  # Skill manifest: workflow decision tree + rules
    ├── agents/openai.yaml        # Codex interface metadata (display name, icons, color)
    ├── assets/
    │   ├── banner-large.svg
    │   ├── banner-small.svg
    │   ├── templates/            # Project scaffolds copied by new_paper.sh
    │   │   ├── article/          #   main.tex + references.bib
    │   │   ├── ieeetran/
    │   │   └── acmart/
    │   ├── snippets/             # Reusable .tex fragments (figure, table, theorem, ...)
    │   └── samples/              # Generated example manuscripts (with compiled main.pdf)
    │       ├── article-sample/
    │       ├── ieee-sample/
    │       └── acm-sample/
    ├── references/               # Progressive-disclosure writing guides (Markdown)
    │   ├── structure.md          #   section ordering + writing constraints
    │   ├── citations.md
    │   ├── figures_tables.md
    │   └── template_matrix.md    #   template selection + migration guidance
    └── scripts/                  # Deterministic Bash utilities (the executable core)
        ├── new_paper.sh
        ├── compile.sh
        ├── tex_to_pdf.sh
        ├── lint.sh
        └── fixrefs.sh
```

## The Scripts (Source of Truth for Workflows)

All scripts are `bash` with `set -euo pipefail`, accept `-h`/`--help`, and print a
usage block on bad input. Run them from the repo root as
`./codex-latex/scripts/<name>.sh ...` (or as `scripts/<name>.sh` from inside an
installed skill dir).

| Script | Purpose | Key flags | Requires |
| --- | --- | --- | --- |
| `new_paper.sh <out-dir>` | Scaffold a new project from a template | `--template article\|ieeetran\|acmart`, `--title`, `--author`, `--date` | bash |
| `compile.sh <project-dir>` | Compile a project via `latexmk`, capture deterministic logs | `--main main.tex`, `--engine pdflatex\|xelatex\|lualatex` | `latexmk` |
| `tex_to_pdf.sh <file.tex>` | Convert a single `.tex` to PDF | `--engine ...`, `--output-dir DIR`, `--clean` | `latexmk` |
| `lint.sh <project-dir>` | Style/structure checks | `--main main.tex` | `rg`; `chktex` optional |
| `fixrefs.sh <project-dir>` | Find unresolved refs + missing cite keys | (none) | `rg` |

Behavioral details worth knowing before editing:

- **`new_paper.sh`** copies `assets/templates/<template>/` into the output dir, then
  `sed`-replaces `__TITLE__`, `__AUTHOR__`, `__DATE__` placeholders in `main.tex`.
  It **refuses to write into a non-empty output directory**. Defaults: template
  `article`, title `Untitled Paper`, author `Anonymous`, date `\today`.
- **`compile.sh`** / **`tex_to_pdf.sh`** build into a `build/` dir, tee output to a
  log (`build/compile.log` / `build/tex_to_pdf.log`), and on failure print the first
  40 lines matching error/warning patterns. They run `latexmk` with
  `-interaction=nonstopmode -file-line-error -halt-on-error`. Both **fail fast** if
  `latexmk` is absent.
- **`lint.sh`** runs `chktex` (skipped with a notice if not installed — non-blocking),
  flags duplicate `\label{}` keys, and reports `TODO`/`FIXME` markers. Exit non-zero
  on chktex findings or duplicate labels.
- **`fixrefs.sh`** cross-references every `\label{}` against
  `\ref|\eqref|\autoref|\cref|\Cref|\pageref`, and every `\cite*{}` key against keys
  found in `*.bib` files. Exit non-zero if anything is unresolved.

## Templates

Three scaffolds live under `assets/templates/`. Each contains `main.tex` (with
`__TITLE__`/`__AUTHOR__`/`__DATE__` placeholders) and a `references.bib`.

- `article` — general manuscripts, drafts, arXiv-style preprints. Minimal deps.
- `ieeetran` — IEEE conference/journal submissions.
- `acmart` — ACM conference/journal submissions (more metadata fields required).

See `references/template_matrix.md` for the selection matrix and migration notes.

## Standard Workflows

Follow the decision tree in `codex-latex/SKILL.md`. In short:

1. **Start a paper** → `new_paper.sh` with the right `--template`.
2. **Edit an existing paper** → preserve the existing class/package choices; patch the
   smallest viable region; never do broad rewrites.
3. **Convert one `.tex` → PDF** → `tex_to_pdf.sh`.
4. **Build failures** → run `compile.sh` first to get deterministic diagnostics, then
   patch only the affected lines.
5. **Citation/reference issues** → run `fixrefs.sh`, then fix the `.tex`/`.bib`.

**Before declaring a task done**, run the verification trio against the project:

```bash
./codex-latex/scripts/compile.sh <project-dir>
./codex-latex/scripts/lint.sh <project-dir>
./codex-latex/scripts/fixrefs.sh <project-dir>
```

Done criteria (from `SKILL.md`): the project compiles (or has explicit blocking
diagnostics with file/line pointers), `fixrefs.sh` reports no unresolved refs/cites,
and requested changes are reflected in source — not only in generated output.

## Authoring & Editing Conventions

These apply when the skill edits user manuscripts (not just this repo):

- **Preserve** existing document class and package choices unless the user explicitly
  asks to migrate templates.
- **Patch minimally** — favor small, local edits over large rewrites.
- **Keep labels and cite keys stable.** Never rename a `\label` or cite key unless all
  references are updated atomically.
- **Bibliography keys** are human-readable: `lastnameYYYYtopic`.
- **Every figure/table** needs caption + label + in-text reference.
- **Comments** only where logic is non-obvious (custom macros, float constraints).
- One idea per paragraph in methods/results-heavy sections; consistent notation.

## Conventions for Changes to *This Repo*

- **Scripts**: keep `set -euo pipefail`, the `usage()` + `-h/--help` pattern, and
  fail-fast guards on missing dirs/files/tools. Match the existing argument-parsing
  `while/case` style. Keep them dependency-light (bash + `rg`; `latexmk`/`chktex`
  only where already required).
- **Templates**: keep the `__TITLE__` / `__AUTHOR__` / `__DATE__` placeholders intact
  — `new_paper.sh` depends on them. Each template needs `main.tex` + `references.bib`.
- **Docs stay in sync**: `README.md` (human-facing) and `SKILL.md` (agent-facing) both
  document the scripts. If you change a script's flags or behavior, update **both**,
  plus the relevant `references/*.md` and this file.
- **Samples** under `assets/samples/` are generated artifacts that pass `lint.sh` and
  `fixrefs.sh` cleanly; regenerate them rather than hand-editing if templates change.

## Requirements

- Required: `bash`, `rg` (ripgrep).
- Recommended: a TeX distribution with `latexmk` (compile/convert), `chktex` (deeper
  linting). `lint.sh` runs without `chktex`; `compile.sh`/`tex_to_pdf.sh` fail without
  `latexmk`.

## Git Workflow

- This is a public skill repo (`0xNoramiya/codex-latex`); the default branch is `main`.
- Do work on the designated feature branch, commit with clear messages, and push only
  when changes are complete. Do not open a pull request unless explicitly asked.
