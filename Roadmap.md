# Roadmap

The core **00–10 learning path (~7½ hours)** stays fixed so learners have one clear, finished path. New topics ship as optional chapters, appendices, CLI flags, widgets, and instructor tooling.

> **Current release:** **v1.1.1** — tightens the UR5 collision capsules with 6 housing capsules so no mesh vertex sticks out (`#86`), re-baselines par numbers and figures, and sets OMPL's edge-checking resolution to `0.05 rad` to match the rest of the course.

---

## Coming in v1.2 (Target: January 2027) — Footing and Bridges

The features below are coming in v1.2; the current release is v1.1.1. The first seven course videos are already live, as noted below.

- **Challenge scorer fix & first monthly leaderboard:** Update `exercises/challenges.py` to score entries on `--scene-seed` variants (median of 3 seeds, moving both obstacles and goal so recorded paths cannot skip collision checks), then launch the sandboxed monthly [Challenge leaderboard](Challenge-leaderboard). ([#99](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/99))
- **Community workflow (coming in v1.2):** Add daily triage scripts and guidelines for the `needs-triage`, `needs-info`, `confirmed`, and `mentor-available` labels, plus mentored [`good first issue`](https://github.com/autonomics-labs/arm-planning-is-not-magic/labels/good%20first%20issue) guidelines. ([#100](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/100))
- **Docs site upgrades:** Decouple Markdown pre-processing (`site_prep.py`) from MkDocs hooks, improve search ranking (so chapters rank above notebook code outputs), add a privacy page and per-chapter *"Was this chapter clear?"* links, fix screen-reader issues, and trial [Zensical](https://zensical.org/) ahead of Material for MkDocs's May 2027 end of life (`#66`). ([#101](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/101))
- **Three ways in (home page) & lazy Ruckig import:** Surface the three entry paths (browser widgets / Colab notebooks / local install) right at the top of the home page, and defer importing Ruckig until used. ([#102](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/102))
- **New widget — Jacobian ellipse explorer:** Interactive velocity/manipulability ellipse and singularity explorer for Chapter 02 (Forward kinematics & the Jacobian). ([#103](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/103))
- **TOPP-RA `derivatives=True` & trajectory export:** Expose TOPP-RA's own joint velocities and accelerations directly, plus JSON/YAML (`trajectory_msgs/JointTrajectory` format) and CSV trajectory export. ([#104](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/104))
- **Appendix A4 — MoveIt 2 bridge:** A 14-row concept map linking course concepts to MoveIt 2 configs, a `moveit_export.py` exporter, and an optional ROS 2 walkthrough (keeping the course and CI ROS-free). ([#105](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/105))
- **More robots — Phase 1:** Robot-agnostic URDF chain reader and `--robot ur3e` / `--robot ur10e` flags on demos (using BSD-licensed meshes). ([#106](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/106))
- **Course videos (already live):** [Watch 7 narrated videos with timed captions](https://autonomics-labs.github.io/arm-planning-videos/) for chapters 00, 01, 03–06, and 08, recorded for v1.1.1. Chapters 02, 07, 09, and 10, plus the capstone, have no video yet. [Videos repository](https://github.com/autonomics-labs/arm-planning-videos). ([#107](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/107))

---

## v1.3 (Target: February–March 2027) — Depth and Zero-Install Notebooks

- **Docs engine switch, versioned docs & offline PDF/zip:** Switch to Zensical by 2027-02-28 if the v1.2 trial passes (otherwise pin Material 9 with `pip-audit` in CI), publish versioned docs (`v1` alongside `dev`), and attach a full printable PDF and offline HTML zip to each GitHub Release. ([#66](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/66), [#108](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/108))
- **Browser-first JupyterLite beta:** Run 8 of the 10 notebooks (`01`–`07` and `10`) completely in the browser with Pyodide and a lightweight `toppra-lite` fallback—no local install or Google account needed (chapters 08 and 09 still use Colab or a local install for Ruckig). Also add widget presets for chapter 09 and Appendix A2. ([#109](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/109))
- **Chapter 11 (optional advanced): Constrained & Cartesian motion:** Straight-line IK stepping (`cartesian_line`), OMPL constrained planning, and why unconstrained path smoothing breaks task-space constraints. ([#110](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/110))
- **Capstone project (`python -m exercises capstone`):** A 2–3 hour end-to-end pick-and-place task (pick up a cup from a shelf and place it on a table) combining FK/IK, attached-object collision capsules, planning, smoothing, timing, and tracking—plus a "no-spill" tier using chapter 11. ([#111](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/111))
- **Appendix A1 rewrite (CHOMP):** Replace the 2-D toy with a runnable NumPy CHOMP trajectory optimizer using analytic Jacobian gradients and an honest comparison against RRT-Connect. ([#112](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/112))
- **New widget — tracking controller simulator:** Interactive PD + feedforward + latency simulator for Chapter 10. ([#113](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/113))
- **Instructor kit (`instructor/`):** Plain-GitHub class setup (`classroom.sh`, replacing the retired GitHub Classroom), a batch gradebook script (`tools/grade_class.py`), generated Marp slide decks (with live widgets in HTML), printable 2-page A4 lab handouts, and `--scene-seed` variant challenge scenes. ([#114](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/114))

---

## v2.0 (Target: Q2 2027) — Clean-up and Optional Extras

- **Breaking removals only** (only after versioned docs pin a `v1` snapshot of the site): Remove helpers deprecated in v1.1.0 (`core/pose_utils` quaternion/Euler helpers, legacy `visualization` re-exports, and 3 unused Meshcat methods).
- **More robots — Phase 2 (optional):** Add a 7-DOF Franka Panda example with damped least-squares IK and a redundancy lesson.
- **New widget — nearest-neighbour search explorer (if time):** Interactive nearest-neighbour scaling explorer for Appendix A3.
