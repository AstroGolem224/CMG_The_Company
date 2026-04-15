# CLAUDE.md - CMG UG (haftungsbeschraenkt)

## Project Overview

This repository contains the founding documents, business templates, and AI tooling for **CMG UG (haftungsbeschraenkt)**, a German limited liability startup company (Unternehmergesellschaft) currently in the founding phase.

This is **not** a software application repository. It is a business operations and documentation repository with custom Claude Code skills.

## Repository Structure

```
CMG_The_Company/
├── CLAUDE.md                  # This file
├── pitchdeck.md               # Investor pitch deck template
├── projects.md                # Project tracking and backlog
├── gruendung/                 # UG founding legal documents (German)
│   ├── README.md              # Master checklist (8 founding phases)
│   ├── gesellschaftsvertrag.md
│   ├── gesellschafterliste.md
│   ├── geschaeftsfuehrerbestellung.md
│   ├── handelsregisteranmeldung.md
│   ├── steuerliche_erfassung.md
│   ├── gewerbeanmeldung.md
│   ├── transparenzregister.md
│   ├── eroeffnungsbilanz.md
│   └── impressumspflicht.md
└── .claude/
    └── skills/
        └── ownfab/            # Custom fabric patterns skill
            ├── SKILL.md
            └── patterns/
                ├── create_design_document/system.md
                ├── create_coding_project/system.md
                ├── extract_wisdom_agents/system.md
                └── improve_prompt/system.md
```

## Content & Language

- All business documents are written in **German**.
- Use **ASCII-safe German** (no umlauts): `ae` for `ä`, `oe` for `ö`, `ue` for `ü`, `ss` for `ß`. This convention is used consistently throughout the repository.
- Template placeholder fields use HTML comments: `<!-- description -->`.
- Documents use standard Markdown formatting.

## Key Areas

### gruendung/ - Company Founding Documents

Legal document templates for the 8 phases of founding a German UG:

1. Vorbereitung (preparation)
2. Notarielle Beurkundung (notarial certification)
3. Geschaeftskonto & Stammkapital (business account & share capital)
4. Handelsregistereintragung (commercial register entry)
5. Steuerliche Anmeldung (tax registration)
6. Gewerbeanmeldung (business registration)
7. Weitere Pflichten (additional obligations)
8. Laufende Pflichten (ongoing obligations)

These documents are templates with placeholder fields to be filled in with actual company data.

### pitchdeck.md - Pitch Deck

Investor-facing template covering: Problem, Solution, Market, Business Model, Competition, Traction, Team, Finances, and Vision.

### projects.md - Project Tracking

Internal project management template with:
- Active project tracking (status, dates, progress checklists)
- Backlog with priority levels (P0-P3)
- Completed project archive
- Workflow guidelines (6-step process from idea to monitoring)

## Custom Skill: /ownfab

The repository includes a custom Claude Code skill implementing Daniel Miessler's **fabric** patterns. It is invoked with:

```
/ownfab <pattern> <input>
```

Input can be a file path, URL, or inline text.

### Available Patterns

| Pattern | Purpose |
|---------|---------|
| `create_design_document` | Generate C4-model software architecture design documents |
| `create_coding_project` | Generate complete project scaffolding with code |
| `extract_wisdom_agents` | Multi-agent extraction of insights, ideas, quotes from content |
| `improve_prompt` | Enhance LLM prompts using best practices |

## Development Conventions

### Git

- Commit messages: use descriptive messages; German is acceptable for German-language content changes.
- Branch naming: `claude/<task-description>-<id>` pattern is used for Claude-generated branches.

### File Naming

- All filenames use **lowercase**.
- Words are separated by **underscores** (`_`), not hyphens.
- File extension is `.md` for all documents.

### Document Style

- Use `#` headings hierarchically (`#` for title, `##` for sections, `###` for subsections).
- Use Markdown tables for structured data comparisons.
- Use `- [ ]` checklists for actionable items and progress tracking.
- Use `---` horizontal rules to separate major sections.
- Do not use bold/italic formatting with asterisks in fabric pattern output (per pattern instructions).

## Tech Stack

- **Content format:** Markdown only
- **AI tooling:** Claude Code with custom skills
- **No build system, no dependencies, no CI/CD, no test suite**
