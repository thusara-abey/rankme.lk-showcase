# RankMe.lk

**AI-assisted academic PDF analysis and deterministic cohort ranking**

[Live demo](https://rank-me-simj.vercel.app/) · Individual project

RankMe.lk is designed to help university students, school students, and organizations understand their standing when results are published as separate PDF sheets. It turns digital result tables into searchable rankings, subject comparisons, and cohort analytics, using grading rules and weights supplied by the user.

This repository is a project showcase. The application source code is private.

## Key features

- Upload and analyze multiple digital result PDFs, with background processing and column-mapping review.
- Configure grading scales, module credits, subject weights, and a student cohort before generating rankings.
- Explore individual and overall rankings, tie-aware percentiles, grade distributions, and performance analytics.
- Import a custom cohort and compare results across selected subjects.
- Ask questions about rankings and cohort statistics using Ask RankMe.
- Save analyses and revisit them as new result sheets become available.

## How it works

1. Upload digital result PDFs and review any ambiguous column mappings.
2. Group documents into modules, confirm the student cohort, and configure grading or marks rules.
3. Generate rankings and explore subject, student, and cohort views.

The pipeline uses **pdfplumber** to extract tables and deterministic rules to recognize straightforward layouts. For ambiguous layouts, **Google Gemini** can propose column roles from column profiles and synthetic sample rows; proposals are validated and can be reviewed by the user. GPA-style scores, rankings, tie-breaking, and statistics are calculated deterministically. Ask RankMe answers are built from the analysis data, with optional AI intent classification.

## Technology

**AI and document processing:** Google Gemini API, pdfplumber, Pydantic  
**Backend and data:** Python, FastAPI, PostgreSQL, SQLAlchemy, Supabase, Celery, Redis  
**Frontend:** React, TypeScript, Vite, Tailwind CSS, Recharts  
**Testing and deployment:** Pytest, Hypothesis, Vitest, Docker, Vercel

## Screenshots

### Discover the platform

![RankMe.lk landing page](screenshots/01-landing-page-1.png)

### Upload result sheets

![Upload one or more academic result PDFs](screenshots/11-rank-analyzer-4-pdf-upload-section.png)

### Configure the analysis

![Group result documents into modules](screenshots/16-academic-configuration-section-1.png)

![Choose a grading policy and ranking methodology](screenshots/20-academic-configuration-section-5.png)

### Explore rankings and cohort results

![Overall rankings overview and eligible student count](screenshots/30-ranking-generation-1.png)

![Subject and cohort overview](screenshots/36-subject-and-cohort-1.png)

![Cohort score distribution and analytics](screenshots/42-analysis.png)

### Revisit saved analyses

![Saved analyses in My Ranks](screenshots/47-my-ranks-1.png)

## Try it

Open the [live demo](https://rank-me-simj.vercel.app/) and create an account to analyze result sheets. Download and upload both synthetic sample PDFs:

- [Sample Module A](sample-data/sample-module-a.pdf) — 150 fictional records.
- [Sample Module B](sample-data/sample-module-b.pdf) — 300 fictional records, including the same 150 IDs plus 150 additional IDs.

Confirm the column mappings if prompted, group the PDFs as separate modules, and configure a grading policy and credits. Select Module A as the student group to compare the shared students across both modules. All registration numbers and results are generated for demonstration.

RankMe.lk processes digitally extractable PDF tables; scanned or image-only PDFs are not supported by the current extraction pipeline.

The current implementation focuses on university results. School document processing is disabled by default pending privacy and compliance verification, and other organization types are not yet supported.

## Notes

Displayed Academic Scores and rankings depend on the uploaded data and user-configured rules. They are not official university GPAs or institutional rankings.

Designed and developed as an individual project.
