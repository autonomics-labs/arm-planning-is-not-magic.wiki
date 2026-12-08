# Contributing Paths

Teaching fixes, bug reports, tests, figures, and code are all welcome. Full setup commands, style rules, and detailed recipes live in **[`CONTRIBUTING.md`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/CONTRIBUTING.md)**. Everyone taking part follows the **[`CODE_OF_CONDUCT.md`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/CODE_OF_CONDUCT.md)**.

## Quick dev setup

```bash
pip install -e ".[dev]"
pre-commit install
```

Run tests with `pytest tests/` (or `pytest tests/ -m "not ompl"` if OMPL isn't installed) and lint with `pre-commit run --all-files`. See [`CONTRIBUTING.md`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/CONTRIBUTING.md#setup) for details.

---

## 1. Pick up a `good first issue`

Browse open issues labelled **[`good first issue`](https://github.com/autonomics-labs/arm-planning-is-not-magic/labels/good%20first%20issue)** (for example `#68`–`#77`, covering a new capsule obstacle shape, extra OMPL planners, a new challenge, demo CLI flags, chapter figures, and tests).

- Each issue lists exact file paths, numbered steps, acceptance criteria, and test commands.
- Leave a comment asking to take it; a maintainer will assign it to you.
- **Mentoring guidance shipped in v1.2:** look for the `mentor-available` label and follow the maintainer guidance in CONTRIBUTING. See the [Roadmap](Roadmap) for released and upcoming work.

## 2. Report a mistake or confusing explanation

Spotted a wrong claim, broken link, or a sentence that lost you?
- Use the **[Lesson / docs feedback](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/new/choose)** issue form or post in **[Discussions → Lessons](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/lessons)**.
- Every number quoted in a chapter, *"Break it"* box, or quiz answer must come from running the repo's code—never hand-estimated.

## 3. Propose a new chapter, exercise, or interactive widget

Before building something large, open a thread in **[Discussions → Ideas](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/ideas)** or a **[Feature / content suggestion](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/new/choose)** issue to agree on scope (the main `00`–`10` path stays compact; new topics usually land as optional chapters, appendices, or widgets).

- **New chapter:** Follows the numbered structure (`docs/NN_<topic>.md`, `notebooks/NN_*.ipynb`, `demos/NN_*.py`, `exercises/chNN_*.py`, deterministic figures in `tools/make_figures.py`, and an entry in `mkdocs.yml`). See [`CONTRIBUTING.md` — A chapter](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/CONTRIBUTING.md#a-chapter).
- **New exercise:** Add a stub in `exercises/chNN_*.py`, a reference solution in `exercises/solutions/`, and checks with learner-friendly hints in `exercises/checks/`. Verify with `python -m exercises check NN --solutions`. See [`CONTRIBUTING.md` — How to Add an Exercise](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/CONTRIBUTING.md#how-to-add-an-exercise).
- **New interactive widget:** Framework-free TypeScript custom elements in `web/src/widgets/` with Shadow DOM, light-DOM `<img>` fallbacks, golden JSON fixtures exported from Python by `tools/export_fixtures.py` (never hand-written), and full keyboard/dark-mode/screen-reader accessibility checks. See [`CONTRIBUTING.md` — An interactive widget](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/CONTRIBUTING.md#an-interactive-widget).
- **New planner or collision shape:** Short, self-contained recipes in [`CONTRIBUTING.md`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/CONTRIBUTING.md#how-to-add-a-new-planner).

---

## Release process (summary)

Releases travel inside pull requests—CI never pushes directly to `master`:

1. **Changelog & PR box:** Every PR adds a bullet under `## [Unreleased]` in `CHANGELOG.md` and ticks one box under **Release** in the PR description (`none`, `patch`, `minor`, or `major`).
2. **Version bump (for release PRs):** Running `python .github/scripts/release.py bump <patch|minor|major>` updates `pyproject.toml`, `CITATION.cff`, and `CHANGELOG.md` together. The `release-check` CI job verifies that the PR box, versions, and changelog agree.
3. **Automatic tag & GitHub Release:** After the PR merges and CI passes on `master`, the Post-Merge workflow creates the `vX.Y.Z` tag and publishes the GitHub Release (sdist, wheel, release notes, a course PDF and, from v1.5.0, the lab handouts; v1.3.0–v1.4.x also had an offline site zip).

Full details: [`CONTRIBUTING.md` — Changelog and Releases](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/CONTRIBUTING.md#changelog-and-releases).

## Preview the docs

The docs have used **Zensical** since v1.2.1 (with the modern theme since v1.4.0). Follow CONTRIBUTING for site preparation and `zensical serve`; maintainer routines live in [`MAINTAINING.md`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/MAINTAINING.md). The main path is chapters 00–10 and 12. See the [Roadmap](Roadmap) for shipped releases and what's next.
