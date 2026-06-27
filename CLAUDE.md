# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

> **Status: New / empty repository.** As of the last update to this file, the
> `GITMUN` repository contained no source code, build configuration, or
> application files. The sections below are a scaffold to be filled in as the
> project takes shape. Anything marked **TBD** has not been established yet —
> do **not** invent conventions to fill these gaps. When you add real code,
> update the corresponding section here so this file always reflects the
> actual state of the codebase.

## 1. Project Overview

- **Name:** GITMUN
- **Purpose:** _TBD — describe what this project does and who it is for._
- **Status:** Pre-initial-commit. No application code yet.

## 2. Tech Stack

_TBD._ Record the language(s), framework(s), runtime, and package manager once
chosen. Examples of what to capture here:

- Language / runtime and version (e.g. Node 20, Python 3.12, Go 1.22)
- Framework(s)
- Package manager (npm / pnpm / yarn / pip / poetry / cargo / go mod …)
- Database / external services

## 3. Repository Structure

_TBD._ There are no source directories yet. As the layout emerges, document the
top-level directories and what each contains, for example:

```
.
├── src/          # application source
├── tests/        # automated tests
└── ...
```

## 4. Development Workflow

### Setup

_TBD._ Document how to install dependencies and bootstrap a local environment
(e.g. `npm install`, `pip install -e .`, `make setup`).

### Common commands

Fill these in once the toolchain exists:

| Task   | Command  |
| ------ | -------- |
| Install dependencies | _TBD_ |
| Run the app / dev server | _TBD_ |
| Run tests | _TBD_ |
| Lint | _TBD_ |
| Format | _TBD_ |
| Build | _TBD_ |

### Git conventions

- **Default branch:** _TBD_ (no branches exist on the remote yet).
- **Feature branches:** create a branch for each change; do not commit directly
  to the default branch.
- **Commits:** write clear, imperative-mood messages describing the change.
- Run tests and linters before committing once they exist.

## 5. Code Conventions

_TBD._ Record naming conventions, formatting rules, import ordering, error
handling patterns, and any project-specific idioms once the codebase is
established. Prefer encoding these as automated tooling (linter/formatter
config) and reference that config here rather than restating rules by hand.

## 6. Testing

_TBD._ Document the test framework, how to run the full suite vs. a single
test, and the expectation for test coverage on new code.

## 7. Notes for AI Assistants

- This repository is currently empty. Before acting on any assumption about the
  stack or structure, verify it against the actual files present.
- Keep this file accurate: when you add code, tooling, or conventions, update
  the relevant section in the same change rather than leaving it stale.
- Do not fabricate build/test commands — only document commands that actually
  work in the repo.
