# Arm Planning Is Not Magic — Wiki

Welcome to the practical companion wiki for **[Arm Planning Is Not Magic](https://github.com/autonomics-labs/arm-planning-is-not-magic)**.

> **Current release: v1.3.0 (2026-12-07).** Read the chapters, notebooks, figures, widgets, glossary and teaching guide on the **[course site](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/)**. This wiki holds practical help and community guides that point back to that material.

## Start here

- **Read and explore:** start with [chapter 01](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/01_configuration_space/) and its live configuration-space widget.
- **Run Python without an install:** use the **Run in your browser (beta)** buttons in the [course map](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#course-map). The shared JupyterLite app at `/lite/` runs notebooks 01–07 and 10 without an account. Notebooks 08 and 09 need Colab or a local install.
- **Install the full course:** follow [00 Setup](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/00_setup/). On macOS and ARM Linux, install a C compiler for TOPP-RA; see [Troubleshooting](Troubleshooting).
- **Watch:** [8 narrated videos with captions and transcripts](https://autonomics-labs.github.io/arm-planning-videos/) cover chapters 00–06 and 08. Chapters 07, 09, 10 and 11, plus the capstone, have no video yet.

## What shipped today

**v1.2.0** added the Jacobian ellipse explorer, UR3e/UR10e models, multi-seed challenge scoring, trajectory export and the MoveIt 2 bridge. **v1.2.1** moved the docs to Zensical. **v1.2.2** sandboxed leaderboard re-scoring and separated the advisory macOS CI workflow from release CI.

**v1.3.0** adds versioned docs and PDF/offline-site downloads, browser notebooks, optional [chapter 11](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/11_constrained_motion/), the [pick-and-place capstone](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/capstone/), a runnable CHOMP optimizer, the chapter 10 controller widget, and an [instructor kit with sandboxed grading](For-instructors). Chapters 00–10 remain the main learning path. **v1.4 is coming**; see the [Roadmap](Roadmap).

## Wiki pages

| Page | What's inside |
|---|---|
| **[FAQ](FAQ)** | Prerequisites, browser notebooks, versioned docs, platforms, public solutions and citations |
| **[Troubleshooting](Troubleshooting)** | Install fixes, TOPP-RA on Mac/ARM, browser notebooks, Meshcat and sandbox setup |
| **[Roadmap](Roadmap)** | Released v1.2.0–v1.3.0 work and what is coming in v1.4 |
| **[For instructors](For-instructors)** | Teaching guide, release-pinned classes, sandboxed grading, slides and handouts |
| **[Contributing paths](Contributing-paths)** | Teaching fixes, issues, new material and the release workflow |
| **[Challenge leaderboard](Challenge-leaderboard)** | Multi-seed scoring, submissions and sandboxed verification |

## Key links

- **Course:** [latest released docs](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/), [course map](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#course-map), [glossary](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/glossary/), [privacy](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/privacy/)
- **Downloads:** [v1.3.0 release](https://github.com/autonomics-labs/arm-planning-is-not-magic/releases/tag/v1.3.0), including the course PDF and offline site zip. Serve the extracted site with `python3 -m http.server`, as its `OFFLINE.txt` explains.
- **Repository:** [course source](https://github.com/autonomics-labs/arm-planning-is-not-magic) and [videos source](https://github.com/autonomics-labs/arm-planning-videos)
- **Discussions:** [Lessons](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/lessons), [Q&A](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/q-a), [Show and tell](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/show-and-tell), [Ideas](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/ideas)
- **Bugs and lesson feedback:** [open an issue](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/new/choose)
