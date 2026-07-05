# AI CV Tailor (Claude Code)

A template system for generating LaTeX CVs tailored to specific job postings,
built around a master fact bank (`perfil.md`) and two real, ATS-researched
LaTeX templates: `plantilla_cv/` (default, with photo and institution logo)
and `plantilla_cv_ats/` (ATS-safe: single column, no photo, no tables, for
jobs at US companies).

This is a sanitized, generic template extracted from a real personal project.
Fill in `perfil.md` with your own information before using it.

## What does this do?

1. Takes a job posting description (text or URL).
2. Analyzes how compatible your profile is with the posting (similarity %,
   honest gaps).
3. If the match is good enough, drafts a tailored CV in LaTeX (content
   reordered, ATS keywords, job posting's language).
4. Compiles the CV to PDF and audits it against your master profile to avoid
   invented claims.

The whole flow is orchestrated by the `adaptar-cv` skill
(`.claude/skills/adaptar-cv/SKILL.md`) and three agents (`.claude/agents/`):
`analista-vacante` (analyzes the posting, computes match %, picks the
template), `redactor-latex` (drafts and compiles), `revisor-calidad` (acts as
an HR committee: recruiter, ATS specialist, AI/ML hiring manager, and
personal branding, each scoring 1-10).

## Structure

```
ai-cv-tailor-claude-code/
├── perfil.md              -> your master fact bank (fill this in first)
├── historial.md            -> log of processed job postings
├── plantilla_cv/            -> default LaTeX template (resume.tex + src/*.tex)
├── plantilla_cv_ats/         -> ATS-safe template (resume_ats.tex)
├── vacantes/                -> one folder per job posting: vacante.md, analisis.md, cv.tex, CV.pdf
├── .claude/
│   ├── skills/adaptar-cv/   -> full flow (SKILL.md)
│   └── agents/              -> analista-vacante, redactor-latex, revisor-calidad
├── CLAUDE.md                 -> project conventions and rules (source of truth for Claude Code)
├── REQUIREMENTS.md            -> technical requirements (LaTeX/pdflatex)
└── LICENSE                    -> MIT
```

## Getting started

1. Fill in `perfil.md` with your real background: contact info, education,
   experience, projects, skills, certifications. **Never let Claude invent
   anything not in this file.**
2. Add your own photo as `plantilla_cv/src/your-photo.jpg` and, optionally,
   an institution logo, or leave them out (the template gracefully falls
   back to a placeholder box).
3. Fill in your real contact links in `plantilla_cv/src/heading.tex` and
   `plantilla_cv_ats/resume_ats.tex`.
4. Paste a job posting into Claude Code (or ask "tailor my CV to this job")
   and the `adaptar-cv` skill handles the rest. See `CLAUDE.md` for the
   complete rules (language, format, section structure, what NOT to do).

## Requirements

See [REQUIREMENTS.md](REQUIREMENTS.md).

## Notes on the origin of this template

This system was built and refined over a real job search (analyzing
compatibility with real postings, writing real tailored CVs, and iterating on
LaTeX/ATS issues). This public version has all personal data removed:
photo, contact details, real work history, and real applications. What's
left is the reusable system: the skill, the agents, and the two LaTeX
templates.
