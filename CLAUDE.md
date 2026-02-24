# CLAUDE.md — AI Assistant Guide for awesome-software-architecture

This file provides context, conventions, and workflows for AI assistants working with this repository.

## Repository Overview

**awesome-software-architecture** is a community-curated "awesome list" of high-quality resources on software architecture. It follows the [awesome list](https://github.com/sindresorhus/awesome) format — a single `readme.md` containing categorized, hand-picked links to articles, books, videos, and tools.

- **License:** CC0-1.0 (public domain)
- **Maintainer:** [simskij](https://github.com/simskij)
- **Upstream repo:** https://github.com/simskij/awesome-architecture

## Repository Structure

```
awesome-software-architecture/
├── readme.md          # The main list — all curated resources live here
├── contributing.md    # Contribution guidelines for pull requests
├── code_of_conduct.md # Contributor Covenant Code of Conduct v1.4
├── license.md         # CC0 public domain dedication
├── package.json       # Node.js project config; runs awesome-lint as the test suite
├── .travis.yml        # CI configuration: installs deps and runs npm test
└── .gitignore         # Ignores yarn.lock, node_modules, *.swp
```

There are no source code files, application logic, or build artifacts — the entire "product" is the curated `readme.md`.

## Content Categories in readme.md

The list is organized into the following sections:

| Section | Description |
|---|---|
| Design Patterns | Architecture and OO patterns (Ports & Adapters, Observer, CQRS, Event Sourcing, etc.) |
| Methodology | Books and talks on software craft (Clean Architecture, TDD, Technical Debt, etc.) |
| Documentation | Architectural Decision Records and documentation practices |
| Workshop Formats | Facilitation techniques (Event Storming, MoSCoW, Story Mapping, Impact Mapping, etc.) |
| Modeling | C4 Model, data modeling |
| Tools | Diagramming and modeling tools (Draw.io, PlantUML, Structurizr, etc.) |
| Frameworks | Agile, Lean, Extreme Programming, DevOps |

## Tooling and CI

### Linting

The project uses [`awesome-lint`](https://github.com/sindresorhus/awesome-lint) to enforce the formatting conventions of the awesome list standard.

```bash
npm install        # Install awesome-lint
npm test           # Run awesome-lint against readme.md
```

CI runs automatically via Travis CI (`.travis.yml`) on every push and pull request.

### Node Version

Travis is configured to use the current stable Node.js (`node` alias). No specific version is pinned.

## Contribution Conventions

When adding or editing resources in `readme.md`, follow these rules (from `contributing.md`):

1. **Format:** Use `- [Name](link) - Description` for each entry.
2. **Placement:** Add new entries to the **bottom** of their respective category section.
3. **Uniqueness:** Check the file with search before adding to avoid duplicates.
4. **Relevance:** Only add resources directly relevant to software architecture.
5. **First-hand experience:** Resources should be things the contributor has personally used.
6. **Grammar and spelling:** Proofread all additions.
7. **Trailing whitespace:** Ensure no trailing whitespace in edited lines.
8. **Category additions:** New categories must be generic enough to hold future links beyond the submitter's own.

### Resource Type Conventions

The list uses emoji suffixes to annotate resource types:

- `:orange_book:` (📙) — Book
- `🎥` — Video / conference talk

No emoji suffix = article, blog post, or website.

### Link Format

Entries follow this pattern:
```markdown
- [Resource Title](https://url.to/resource) - One-sentence description.
```

Note: The `readme.md` currently uses both `*` (asterisk) and `-` (dash) for list items in different places; `awesome-lint` prefers `-`. When adding entries, always use `-`.

## Working with This Repository

### Making Changes

1. Edit `readme.md` only — no other files should be modified in a normal contribution.
2. Run `npm test` locally before committing to catch lint errors early.
3. Keep commit messages descriptive (e.g. `Add "Strangler Fig Pattern" to Design Patterns`).

### Running Tests Locally

```bash
npm install
npm test
```

If `awesome-lint` reports errors, common issues include:
- Missing or incorrect section ordering in the Table of Contents
- Wrong list item format (use `-`, not `*`)
- Missing blank lines between sections
- Links that are not HTTPS

### Branch Strategy

- `master` — the main branch; all content lives here
- Feature/contribution branches should be opened as pull requests against `master`

## What AI Assistants Should Know

- **Do not add duplicate links.** Always search the file before proposing an addition.
- **Do not invent resources.** Only suggest real, publicly accessible URLs.
- **Respect category boundaries.** Place links in the most specific relevant category.
- **Do not restructure sections** unless explicitly asked; the ordering is intentional.
- **awesome-lint is the source of truth** for formatting correctness. When in doubt, run `npm test`.
- **No code changes are expected** in this repository. The only meaningful file to edit is `readme.md`.
- **License is CC0** — all contributions must be compatible with public domain dedication.
