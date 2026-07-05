---
name: adaptar-cv
description: Generates a version of the CV in LaTeX tailored to a specific job posting, orchestrating job analysis, drafting, compilation, and quality review. Use always when the user pastes a job description, mentions a job posting, says "tailor my CV", "make me a CV for...", "apply to...", or shares a link/text of a job, even if they don't explicitly ask for a CV.
---

# Tailor CV to job posting

Full flow to produce `cv.tex` + `CV - YOUR NAME.pdf` tailored to a job
posting, keeping the base template and with zero invented claims.

## Prerequisites (verify before starting)

1. `perfil.md` exists at the root. If not, stop and ask for it.
2. `plantilla_cv/resume.tex` (+ `plantilla_cv/src/*.tex`) and
   `plantilla_cv_ats/resume_ats.tex` exist. If either is missing, stop and
   ask for it.
3. `pdflatex` is available (`pdflatex --version`). If not, tell the user the
   `.tex` will still be generated but they'll need to compile it on Overleaf.

## Flow

### Step 1 — Register the job posting
- Derive the folder name: `vacantes/YYYY-MM_company_role/` (lowercase,
  hyphens). Example: `vacantes/2026-07_acme_ai-engineer/`.
- If the user pasted text: save it in full in `vacante.md`.
- If they gave a URL: try to fetch the text; if that's not possible, ask them
  to paste it.
- If essential info is missing (company name or role), ask before continuing.

### Step 2 — Analysis
Launch the `analista-vacante` subagent, pointing it at the job posting's
folder. Wait for `analisis.md` to exist (includes similarity %, verdict,
gaps, and the **recommended template** — `plantilla_cv/` or
`plantilla_cv_ats/` — depending on whether the posting is US-based). If the
template choice was flagged as ambiguous, ask the user which one to use
before continuing.

### Step 3 — Checkpoint with the user (based on similarity %)
Always show the result from `analisis.md`: similarity %, verdict, summary,
and detected gaps. Then, based on the percentage:

- **Below 60% (weak match):** Do NOT continue automatically. Report the
  verdict and summary, and explicitly ask whether the user wants to proceed
  anyway despite the weak match.
- **60% to 80% (partial match):** Report the verdict, summary, proposed
  strategy, and a clear message about **what's missing** (gaps). Ask the
  user for confirmation before drafting.
- **Above 80% (strong match):** Report the verdict and summary briefly, and
  go straight to Step 4 without asking for confirmation.

(This checkpoint avoids drafting twice and avoids generating CVs for weak-match
postings without the user explicitly deciding to.)

### Step 4 — Drafting and compilation
Launch the `redactor-latex` subagent, pointing it at the folder. Wait for
`cv.tex` to compile without errors and the final PDF to be renamed to
`CV - YOUR NAME.pdf`.

### Step 5 — Audit (HR committee)
Launch the `revisor-calidad` subagent, which evaluates as a committee
(recruiter, ATS specialist, AI/ML hiring manager, personal branding) with a
1-10 score per perspective. If the verdict is APPROVED WITH CHANGES or
REJECTED, apply the fidelity fixes (🔴 and 🟠) via `redactor-latex`, recompile,
and audit again. Max 2 cycles; if issues persist, report them to the user and
let them decide.

### Step 6 — Wrap-up
1. Add a line to the root `historial.md`:
   `| YYYY-MM-DD | company | role | folder | generated |`
   (create it with a table header if it doesn't exist).
2. Present to the user:
   - Path to `cv.tex` and to `CV - YOUR NAME.pdf`
   - What was highlighted / reordered / omitted and why
   - ATS keyword coverage
   - Committee score (4 perspectives)
   - **Honest gaps** — don't soften them

## Cross-cutting rules

- `perfil.md` is the only source of facts. Nothing goes into the CV without
  evidence there.
- `plantilla_cv/resume.tex` + `plantilla_cv/src/*.tex` (default, with
  photo/logo) or `plantilla_cv_ats/resume_ats.tex` (US job postings, no
  photo/tables) define the style. Neither has its preamble, font, or margins
  altered.
- Free length (1-2 pages) based on the section structure defined in
  `CLAUDE.md`; never shrink font/margins to force fewer pages.
- Em dashes ("—") are forbidden in CV content.
- Verify by default via `.log` (text: pages, Overfull/Underfull hbox, errors)
  on every adjustment; render to an image and look at it only once at the
  end (or if the `.log` shows warning signs). Saves vision tokens without
  losing coverage of compile errors or page count.
- Never modify `perfil.md` or the templates; never send/upload anything.
