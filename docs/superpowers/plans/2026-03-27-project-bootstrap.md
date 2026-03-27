# Project Bootstrap Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create the first public-ready repository bootstrap for `conicpose`, including project skeleton, copied `AGENTS.md`, preserved theory reference, core documentation, and initial Git publication.

**Architecture:** This change is documentation-first and scaffold-only. It sets the repository structure for a Python experiment workspace while explicitly deferring all pose and conic algorithm implementation to later iterations.

**Tech Stack:** Python 3.11+, uv, Ruff, Pytest, Git

---

### Task 1: Create repository skeleton and base config

**Files:**
- Create: `.gitignore`
- Create: `pyproject.toml`
- Create: `pyrightconfig.json`
- Create: `src/conicpose/__init__.py`
- Create: `tests/.gitkeep`
- Create: `scripts/.gitkeep`
- Create: `configs/.gitkeep`

- [ ] **Step 1: Create the directory skeleton and config files**

Write the project layout and base Python metadata for a future implementation workspace.

- [ ] **Step 2: Verify the structure exists**

Run: `find . -maxdepth 3 -type f | sort`
Expected: the scaffold files appear under the expected paths.

### Task 2: Preserve source materials and document intent

**Files:**
- Create: `AGENTS.md`
- Create: `README.md`
- Create: `docs/superpowers/specs/2026-03-27-project-bootstrap-design.md`
- Create: `docs/superpowers/plans/2026-03-27-project-bootstrap.md`
- Keep: `reference/pose.md`

- [ ] **Step 1: Copy repository instructions and write repository documentation**

Copy the source `AGENTS.md` into the repo root and write the public `README.md` plus workflow artifacts.

- [ ] **Step 2: Verify documentation coverage**

Run: `sed -n '1,220p' README.md`
Expected: the README describes purpose, current status, layout, setup, and next steps without placeholders.

### Task 3: Initialize and publish the repository

**Files:**
- Modify: `.git/` metadata created by Git

- [ ] **Step 1: Initialize Git and create the first commit**

Run: `git init`, then stage the bootstrap files and commit them with a repository bootstrap message.

- [ ] **Step 2: Configure remote and push**

Run: `git remote add origin https://github.com/Mastereet/conicpose.git`
Run: `git push -u origin <default-branch>`
Expected: the first bootstrap commit exists on the configured GitHub remote.

- [ ] **Step 3: Record verification**

Run: `git status --short --branch`
Run: `git remote -v`
Run: `git log --oneline -1`
Expected: clean working tree, correct remote, and the bootstrap commit at `HEAD`.

