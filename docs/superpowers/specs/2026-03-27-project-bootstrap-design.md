# ConicPose Project Bootstrap Design

## Goal

Initialize `conicpose` as a clean Python experiment repository for the theory implementation described in `reference/pose.md`, with a public-facing `README.md`, preserved source reference material, and a GitHub-connected first commit.

## Constraints

- Keep the first push limited to repository bootstrap work.
- Do not claim algorithmic implementation is complete.
- Preserve `reference/pose.md` as the current theory source.
- Copy `/home/master/codes/conicfront/AGENTS.md` into this repository root as `AGENTS.md`.
- Prefer a Python experiment layout aligned with the copied repository instructions.

## Non-Goals

- No implementation of conic invariants, center recovery, homography estimation, or pose solving yet.
- No experiment outputs, datasets, or notebook workflows yet.
- No dependency installation as part of this bootstrap.

## Options Considered

### Option 1: Minimal doc-only bootstrap

Create only `README.md`, `.gitignore`, `AGENTS.md`, and keep `reference/pose.md`.

Trade-off:
- Fastest path.
- Too little structure for the next implementation stage.

### Option 2: Python-ready experiment skeleton

Create the repository layout, minimal Python package metadata, development config, `README.md`, and workflow docs while preserving the theory reference.

Trade-off:
- Slightly more setup work now.
- Best balance between public cleanliness and immediate readiness for implementation.

### Option 3: Bootstrap plus theory spec extraction

Add a full implementation-facing theory spec from `reference/pose.md` during the first push.

Trade-off:
- More planning value.
- Push scope becomes heavier than the requested first submission.

## Decision

Choose Option 2.

The first push should create a stable starting point without pretending the theory has already been implemented. It should also make the next phase predictable by establishing the Python project shape and documenting how `reference/pose.md` will drive later work.

## Repository Shape

- `src/conicpose/` for reusable implementation modules.
- `tests/` for unit and integration checks.
- `scripts/` for future reproducible experiment entrypoints.
- `configs/` for future configuration files.
- `reference/` for theory sources supplied to the project.
- `docs/superpowers/specs/` and `docs/superpowers/plans/` for workflow artifacts.

## Acceptance Checks

- `AGENTS.md` exists in the repository root and matches the source file.
- `reference/pose.md` remains present.
- `README.md` explains the project goal, current status, layout, and next steps.
- The repository contains minimal Python project metadata and ignore rules.
- Git is initialized, the first commit is created, the GitHub remote is configured, and the first push succeeds.

## Reproducibility Path

The canonical starting point for any future implementation work is:

1. Read `reference/pose.md`.
2. Read `README.md`.
3. Create a local Python environment with `uv`.
4. Implement reusable modules under `src/conicpose/`.
5. Add matching tests under `tests/`.

## Risks And Rollback

- Risk: the bootstrap may imply implementation maturity that does not exist.
  Mitigation: state the current status explicitly in `README.md`.
- Risk: empty directories would not be tracked by Git.
  Mitigation: add package files or `.gitkeep` placeholders where needed.
- Rollback: because the first push is repository scaffolding only, any mistaken structure can be revised cleanly in follow-up commits without algorithmic breakage.

