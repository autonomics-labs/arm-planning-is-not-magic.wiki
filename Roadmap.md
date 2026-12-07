# Roadmap

**Current release: [v1.3.0](https://github.com/autonomics-labs/arm-planning-is-not-magic/releases/tag/v1.3.0), released 2026-12-07.** Chapters **00–10 (~6.5 hours)** remain the main path; allow extra time for exercises and notebooks. Chapter 11, the capstone and the appendices are optional.

## Released: v1.2.0 — Footing and bridges

- **Three ways in:** browser widgets, Colab notebooks or a full local install, explained on the [home page](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#three-ways-in).
- **Jacobian ellipse explorer:** see how damping bounds joint speed near a singularity in [chapter 02](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/02_forward_kinematics/).
- **More robots:** UR3e and UR10e models alongside the UR5, selectable in demos 00 and 07.
- **Fairer challenges:** median scores over three seeded scene variants, JSON results and a maintainer validator. See [Challenge leaderboard](Challenge-leaderboard).
- **Trajectory export:** `derivatives=True` returns the parameterizer's own velocities and accelerations, with ROS-shaped JSON and CSV export.
- **MoveIt 2 bridge:** the optional [appendix A4](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/A4_moveit_bridge/) maps course concepts to MoveIt and exports the demo scene without requiring ROS for the course.
- **Docs and community:** better search, accessibility and privacy documentation, triage and mentoring guidance, and links to the narrated videos and this wiki.

## Released: v1.2.1 — Zensical

The docs now build with **Zensical**. This release keeps the familiar light/dark appearance, improves search, and adds live preview and PDF export. Notebook pages remain available in the navigation but are excluded from search.

## Released: v1.2.2 — Sandboxed scoring and macOS CI

- **Leaderboard re-scoring is sandboxed:** `tools/validate_challenge.py` uses `tools/sandbox.py` and refuses to run submitted code without a Docker image. Entry and par run on Linux with no network, a read-only system/course and resource limits.
- **macOS CI is separate and advisory:** a shortage of hosted macOS runners no longer fails the release CI workflow. A job that never receives a runner has not run or hung a test; actual failures remain visible in **CI (macOS)**.

## Released: v1.3.0 — Depth and browser notebooks

- **Versioned docs:** `/latest/` points to the newest release; `/v1/` holds the newest 1.x release and `/dev/` tracks development. Release docs pin source links, Colab links and install cells to their tag. The selector changes versions; a major-version folder is not an immutable copy of every patch release.
- **Downloads:** the [release](https://github.com/autonomics-labs/arm-planning-is-not-magic/releases/tag/v1.3.0) includes a full PDF and offline site zip. Serve the extracted zip with `python3 -m http.server`.
- **JupyterLite beta:** eight notebooks (01–07 and 10) run in the browser at the shared `/lite/` app, reached from the [course map](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#course-map). A disclosed NumPy `toppra_lite` implementation stands in for the timing steps there. Notebook 08 needs TOPP-RA internals and 09 needs Ruckig; use Colab or a local install for those.
- **Optional [chapter 11](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/11_constrained_motion/):** Cartesian IK stepping and OMPL constrained planning.
- **[Capstone](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/capstone/):** a 2–3 hour cup pick-and-place project, checked through planning, attached-object collisions, timing and tracked execution, with an optional no-spill badge.
- **Runnable CHOMP:** [appendix A1](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/A1_ceres_and_trajectory_optimization/) compares a NumPy trajectory optimizer with sampling and sample-then-optimize.
- **Controller simulator:** the [chapter 10](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/10_controllers_and_execution/) widget exposes gains, feedforward, model error, spacing and latency.
- **Instructor kit:** release-pinned class templates, per-push feedback, deadline collection, sandboxed grading, Marp slides and printable A4 handouts. See [For instructors](For-instructors).
- **Mac/ARM coverage:** CI builds TOPP-RA 0.6.3 from source on macOS and Linux ARM, matching what learners can install until newer wheels exist. See [Troubleshooting](Troubleshooting).

## Coming: v1.4 — More ways to inspect and practise

These changes are being staged and are **not in v1.3.0**:

- a trajectory scrubber in chapter 07 comparing one smooth curve, stops at waypoints and uniform scaling;
- a chapter 09 Ruckig/TOPP-RA comparison with a jerk-limit slider and experiment presets;
- a grid view for appendix A2 and a progress command covering exercises, challenges and the capstone;
- per-class exercise variants for instructors, alongside the existing challenge scene seeds;
- a fairer monthly leaderboard: scoring seeds kept secret until the month closes, committed to by their SHA-256 when it opens, so an entry tuned to the practice seeds can't win;
- Zensical's modern appearance.

## Later: v2.0 and optional extras

- Remove helpers deprecated in v1.1.0 only in a major release, with a migration guide and the 1.x docs retained.
- Possible extensions include a 7-DOF arm lesson and an appendix A3 nearest-neighbour explorer; neither is part of the released course.

Follow [releases](https://github.com/autonomics-labs/arm-planning-is-not-magic/releases) for shipped versions and [Ideas](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/ideas) for proposals.
