# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Every project gets the `grade` skill (github.com/raymonepping/project_grading)
  in `.claude/skills/grade` and `.agents/skills/grade`, copied from
  `~/.claude/skills/grade` or `GENERATE_PROJECT_GRADE_SKILL`. A project-owned
  copy is never replaced; a missing install is a notice, not an error.

## [2.5.0] - 2026-11-27

### Added

- Add Bob support: new projects get `.bob/mcp.json` and `.bob/custom_modes.yaml`
  from the bundled `tpl/bob` template (or `~/.config/generate_project/bob`).
  Bob already reads the root `AGENTS.md` and `.agents/skills/`, so nothing is
  duplicated under `.bob`.
- Add `--no-bob`, `--bob-template <dir>`, `--bob-only [<dir>]` and the
  `GENERATE_PROJECT_BOB_TEMPLATE` override. Retrofit never overwrites files.

### Changed

- Treat `.bob/` as local AI tooling: it is ignored in `.gitignore`,
  `.dockerignore`, `.containerignore` and `~/.gitignore_global`, skipped by
  `sanity_check`, and refused by the first-commit guard.
- Formula: describe Bob, add `--bob-only` to the caveats, and test the version,
  `project-context` and Bob output.

## [2.4.0] - 2026-11-11

### Added

- Allow `--type` to add missing starter files to an existing nonempty project
  without replacing files or initializing/committing/publishing a repository.

## [2.3.0] - 2026-11-11

### Added

- Add a Podman project type with a native `Containerfile`, Make targets for
  check/build/run/clean, a project-scoped default resource prefix, and
  `.containerignore`.

## [2.2.0] - 2026-11-11

### Changed

- normalize Homebrew formula for v2.1.3

## [2.2.0] - 2026-11-11

### Added

- Bundle the `frontend-design` and `stop-slop` Codex skills in the default
  template so generated and retrofitted projects receive them.
- Document the third-party skills and their MIT licenses.

### Changed

- Bump the generator and Homebrew formula to 2.2.0.

## [2.1.3] - 2026-11-11

### Added

- add version reporting and project context

### Changed

- ground generator article in all four earlier Medium posts

## [2.1.2] - 2026-11-03

### Fixed
- Record a resource prefix in existing instructions without a `- Stack:` line,
  using the Operate section or appending one without replacing user guidance.
- Record prefixes in existing root `CLAUDE.md` files as well as `.claude/CLAUDE.md`.

### Added
- Full project analysis and a Medium-ready article covering the generator's
  architecture, assistant integration, testing and current limitations.
- Regression coverage for custom instruction layouts and root Claude guidance.

## [2.1.1] - 2026-11-03

### Fixed
- Honor `--project <dir>` in Codex and Claude retrofit modes instead of silently
  modifying the current directory. Reject ambiguous or missing targets before
  changing any files.
- Correct the Homebrew formula to install generate_project and its bundled Codex
  templates from the verified v2.1.0 archive, instead of tfc_controller.

## [2.1.0] - 2026-11-03

### Added
- Local Codex workspaces with root instructions, discoverable skills, optional
  project config, custom templates, opt-out and idempotent retrofit options.
- Project validation and prefix-scoped resource skills, plus migration guidance.
- Offline integration coverage for every scaffold type and retrofit behavior.
- Claude workspace templates, retrofit support and resource prefix instructions.

### Changed
- Keep Codex instruction files out of generated commits and container builds.
