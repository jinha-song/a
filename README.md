# aa
# Architecture Reports & Drawings with AI

> Rethinking how an architect presents reports and produces drawings, using HTML and AI.

## About

I'm an architect, and I've recently changed the way I present reports to clients. I used to rely on PowerPoint and PDFs. Now I create and present my reports in HTML, which removes the need for so much paper. Whenever I need a fixed version of a report, I convert the HTML directly to PDF.

Building this system requires Claude.

Beyond HTML, I want to use AI to work with architectural drawings, a fundamental part of an architect's practice. I have an extensive archive of drawings spanning more than 30 years, and I'd like to explore how this archive could serve as the foundation for automating architectural drawing production.

---

## Goals

1. **HTML-first reporting**: build and present client reports as HTML, with PDF generated only when a fixed version is needed.
2. **Reusable report system**: shared templates, styles, and components so each new report starts from a consistent base.
3. **Drawing automation research**: explore how a 30-year drawing archive can support automated architectural drawing production.

---

## Workflow

```
Project data → HTML report (Claude-assisted) → Client presentation
                                  ↓
                          PDF export (when a fixed version is needed)
```

---

## Roadmap

### Phase 1: HTML report system
- [ ] Base report template (cover, summary, drawings, schedule)
- [ ] Shared stylesheet and typography
- [ ] Print styles for clean HTML-to-PDF conversion
- [ ] Example report for a past project

### Phase 2: Drawing archive
- [ ] Inventory the archive (formats, projects, years)
- [ ] Define a consistent naming and metadata scheme
- [ ] Select a small pilot set of drawings

### Phase 3: Drawing automation experiments
- [ ] Identify repeatable drawing types (plans, sections, details, schedules)
- [ ] Test what AI can extract from existing drawings
- [ ] Prototype assisted drafting from the pilot set
- [ ] Evaluate quality and define what still needs human review

---

## Repository structure

```
.
├── README.md
├── reports/        # HTML report templates and examples
├── assets/         # CSS, fonts, shared components
├── archive/        # Notes and metadata about the drawing archive
└── experiments/    # Drawing automation experiments
```

---

## Status

Early stage. This repository documents the process as the system is built and tested.

