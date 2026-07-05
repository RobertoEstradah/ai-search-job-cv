# Project: CVs tailored per job posting

This project generates versions of your CV in LaTeX tailored to specific job
postings, from a master fact bank and a base template. **Fill in `perfil.md`
with your own real information before using this system** — as shipped, it's
an empty skeleton template.

## Sources of truth

- `perfil.md` — Master fact bank with ALL your experience, projects, skills,
  and certifications. **Absolute rule: never invent, exaggerate, or extrapolate
  anything that isn't explicitly in this file.** If something seems missing,
  ask the user.
- `plantilla_cv/resume.tex` (+ `plantilla_cv/src/*.tex`) — classic black and
  white LaTeX CV, with a personal photo and an (optional) institution logo in
  the header. This is the structure/style/typography reference for the
  **default case**. Every tailored version must look visually identical to
  this one: same preamble, same commands (`\resumeSubheading`, `\resumeItem`,
  etc.), same design, **only black labels**. Only the content and section
  order change. Fixed structure always present: full name, photo, institution
  logo, contact info (phone, email, LinkedIn, GitHub, portfolio) with real
  links.
- `plantilla_cv_ats/resume_ats.tex` — **ATS-safe** variant: single column, no
  photo, no logo, no tables (uses `\hfill` directly in the paragraph instead
  of `tabular*`). Same content/writing rules as the default template, but
  without the elements that can break automated parsing or introduce bias
  (see "Template selection" below).

## Template selection (per job posting)

2025-2026 research on ATS systems: tables, columns, text boxes, and
graphics/logos can make the parser read text in the wrong order or drop it
entirely; many US companies also discourage photos due to non-discrimination
policies (EEOC). Because of this:

- **Job posting at a US company/process** (US-based role location, or clear
  signs of a US corporate ATS): use `plantilla_cv_ats/resume_ats.tex`.
- **Any other case** (LATAM, remote without a US location, or ambiguous): use
  `plantilla_cv/resume.tex` (with photo and logo).
- If it's ambiguous, ask the user before choosing — don't assume.

## ATS keyword methodology (2025-2026 research)

- Modern ATS systems use embeddings/semantic similarity (BERT, S-BERT), but
  many mid-size/small systems still rely on literal keyword matching or
  TF-IDF. Practical rule: **use the job posting's exact term** (spelling and
  capitalization as-is), not just a synonym or general category, e.g. if the
  posting says "PyTorch", saying "deep learning frameworks" isn't enough.
- Name specific architectures, datasets, and metrics instead of vague phrases
  ("built ML models" -> name the actual architecture and the real metric).
- Prioritize "production" evidence (pipelines, deployment, monitoring) over
  notebooks/experiments only, when the profile supports it.

## Flow when receiving a job posting

When the user pastes a job description or asks to "tailor my CV", use the
`adaptar-cv` skill, which orchestrates this flow:

1. Create the folder `vacantes/YYYY-MM_company_role/` (lowercase, hyphens
   instead of spaces).
2. Save the full job description in `vacante.md` inside that folder.
3. Launch the **analista-vacante** agent -> produces `analisis.md`, which
   includes a profile-to-posting similarity score (1-100%), verdict, and a
   summary of why.
4. Checkpoint based on the similarity score:
   - **< 60%** (weak match): report and explicitly ask whether the user wants
     to proceed anyway.
   - **60-80%** (partial match): report the verdict, summary, proposed
     strategy, and a clear message about **what's missing** (gaps). Ask for
     confirmation before drafting.
   - **> 80%** (strong match): report briefly and go straight to drafting
     without asking.
5. Launch the **redactor-latex** agent -> produces `cv.tex` using
   `analisis.md`, `perfil.md`, and the base template.
6. Compile: `pdflatex -interaction=nonstopmode cv.tex` (run twice). If it
   fails, read the `.log`, fix, and recompile until it compiles clean.
7. Launch the **revisor-calidad** agent -> acts as an HR committee (recruiter,
   ATS specialist, AI/ML hiring manager, personal branding), each with a 1-10
   score and actionable feedback, plus fidelity-to-profile checks and honest
   gaps.
8. Present a final summary: what was highlighted, reordered, or omitted and
   why, and the real gaps between the profile and the job posting.

## Writing rules

- CV language = job posting language.
- Free length (1 or 2 pages) depending on what the section structure below
  requires; never shrink font size or margins to force fewer pages.
- Format: only black labels (no color accents), same as `plantilla_cv/resume.tex`.
- **Em dashes ("—") are forbidden in CV content.** Use a comma, a period, or
  two separate sentences instead. Short dashes (LaTeX `--`, en dash "–") in
  date ranges are fine.
- Bullets follow action verb + what + result/metric when one exists.
- No empty adjectives ("passionate", "proactive") unless the job posting asks
  for them.
- Honesty about seniority: represent your real level. Don't position yourself
  as senior if you aren't.

### Section structure

Fixed elements (always present, regardless of the job posting):
- Header: full name, photo, institution logo.
- Contact info with real links: phone, email, LinkedIn, GitHub, portfolio.

Sections adapted per job posting:
- **About me:** max 4 lines, written for the specific role.
- **Skills:** only the most relevant ones for this job posting (don't dump
  the entire list from `perfil.md`).
- **Experience:** at least the 2 most relevant entries; add more only if they
  genuinely reinforce alignment with the posting, not for volume.
- **Featured Projects:** at least 3 projects, using the real GitHub link as
  it appears in `plantilla_cv/src/projects.tex` (or a direct link if a
  project has no GitHub repo documented).
- **Certifications:** all the ones related to the job posting, prioritizing
  impact and international recognition, grouped by category (see the example
  in `plantilla_cv/src/certificates.tex`).

Optional section (only if relevant to the job posting):
- **Achievements.**

## Technical rules

- Verify `pdflatex` (MiKTeX/TeX Live) is on PATH before compiling.
- Never modify `perfil.md`, `plantilla_cv/resume.tex` / `plantilla_cv/src/*.tex`,
  or `plantilla_cv_ats/resume_ats.tex` without being asked to.
- Compilation artifacts (`.aux`, `.log`, `.out`, `.synctex.gz`) can stay in
  the job posting's folder; they're in `.gitignore`.
- When done, add a line to `historial.md`:
  `| date | company | role | folder | status |`

## What NOT to do

- Never send, publish, or upload the CV anywhere; only generate local files.
- Never invent metrics, dates, employers, or technologies.
- Never "sugarcoat" gaps: if the job posting asks for something you don't
  have, say so directly.
