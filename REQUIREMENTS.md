# Technical requirements

This project doesn't use Python/conda — the equivalent of an `environment.yml`
here is having LaTeX installed with the packages used by
`plantilla_cv/resume.tex` and `plantilla_cv_ats/resume_ats.tex`.

## LaTeX

- Distribution: MiKTeX (Windows) or TeX Live (Linux/Mac), with `pdflatex` on
  your PATH.
- Verify before compiling: `pdflatex --version`.

### Packages used by the templates

| Package | Use |
|---|---|
| `inputenc` (utf8) | Character encoding |
| `fontenc` (T1) | Font encoding |
| `lmodern` | Fonts with correct Unicode mapping (copy/paste text from the PDF without corruption) |
| `babel` (spanish) | Spanish typography (swap for your own language if needed) |
| `latexsym` | Extra symbols |
| `fullpage` | Reduced margins |
| `titlesec` | Section heading format |
| `enumitem` | Custom lists |
| `hyperref` | Links (email, LinkedIn, GitHub, portfolio) |
| `fancyhdr` | Header/footer |
| `tabularx` | Tables for aligning title/date in experience entries (default template only) |
| `graphicx` | Photo and institution logo (default template only) |
| `fontawesome5` | Icons (phone, email, LinkedIn, GitHub, portfolio) |
| `color` (usenames, dvipsnames) | Color definitions (black only, by project rule) |

With MiKTeX, these packages install automatically on first compile
(on-the-fly installation). With TeX Live, you may need to install the full
scheme or the individual packages via `tlmgr`.

## Compiling

Each tailored CV compiles inside its own job posting folder
(`vacantes/YYYY-MM_company_role/`):

```bash
pdflatex -interaction=nonstopmode cv.tex
pdflatex -interaction=nonstopmode cv.tex   # second pass, for references/links
```

Verify the result by reading `cv.log` (page count, `Overfull`/`Underfull
\hbox` warnings, errors) before rendering to an image — see
`.claude/agents/redactor-latex.md` for the full verification workflow.

## Claude Code

- Skill: `.claude/skills/adaptar-cv/SKILL.md`
- Agents: `.claude/agents/analista-vacante.md`, `redactor-latex.md`,
  `revisor-calidad.md`
