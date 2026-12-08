# Roadmap

**Current release: [v2.1.0](https://github.com/autonomics-labs/arm-planning-is-not-magic/releases/tag/v2.1.0).** Chapters **00–10 and 12 (~7 hours)** are the main path, [chapter 12](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/12_production_robot/) being its last chapter; allow extra time for exercises and notebooks. Chapter 11, the capstone and the appendices are optional. For returning readers, see [What's new since v1.0](Whats-new-since-v1.0).

## Released: v2.1.0 — Shorter paths, honestly measured

- **Point shortcuts (opt-in):** `smooth_path(..., shortcuts="points")` joins random points anywhere along the path, not only waypoints, and checks everything new 5× more finely. On the README animation's RRT\* path it drops from 6.05 to 2.88 rad; [chapter 06](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/06_path_smoothing/#when-no-two-waypoints-can-see-each-other) explains it.
- **Per-corner rounding (opt-in):** `round_corners=True` rounds each corner on its own when the curve through all of them hits something, instead of falling back to the sharp polyline.
- **Both are off by default,** so every published number is unchanged. Chapter 06 also shows [why the shortest path is not the fastest](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/06_path_smoothing/#shortest-is-not-fastest).
- **An honest RRT\* caption:** the README's animation says RRT\* stops 50 iterations after its first path, that its 6.65 rad is the best of four on one seed rather than near-optimal (the shortest path found is about 1.9 rad), and that lengths are in joint space while the drawn line is the tool's path. [Chapter 05](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/05_sampling_based_planning/#8-rrt-and-asymptotic-optimality) measures how far from optimal this repo's and OMPL's planners get on demo 00.
- **Support window:** a class pins the newest `v2.1.x`; 2.0 keeps getting fixes for six months, so a class already on it can finish its term.

## Released: v2.0.0 — The viser 3D viewer

- **Meshcat is replaced by [viser](https://github.com/viser-project/viser):** the `[viser]` extra (in `[all]`) replaces `[meshcat]`, and `visualization.viser_visualizer.ViserVisualizer` replaces `MeshcatVisualizer`, with the same methods. The viewer runs inside the demo's process at `http://localhost:8080`, on this machine only unless `VISER_HOST` says otherwise; Docker publishes it on `127.0.0.1:8080` (it was 7000, and 7001 in Docker). It shows the tool's frame and its distance from the goal.
- **Renamed demos:** `03_ik_goal_meshcat.py` and `05_planners_meshcat.py` are now `03_ik_goal_3d.py` and `05_planners_3d.py`.
- **Removed:** the names deprecated since 1.1.0 (listed in the [CHANGELOG](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/v2.0.0/CHANGELOG.md)). The chapters, notebooks, exercises, checks and challenges are unchanged.
- **Docs:** `/v2/` holds the newest 2.x release and is what `/latest/` opens; `/v1/` keeps the newest 1.x docs. A class pins the newest `v2.0.x`.

## Released: v1.5.0 — To a production robot, and your own arm

- **Chapter 12, from this course to a production robot** ([read it](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/12_production_robot/)): where each piece you wrote lives in MoveIt 2, ros2_control and an industrial controller, and what differs there. It ends the main path and takes in the MoveIt 2 bridge.
- **The SO-101 desktop arm:** `robot_model("so101")`, a general URDF loader, numerical IK and `fit_capsules --tip`. Plans assume the gripper closed.
- **Smaller to maintain:** challenge entries re-scored by hand, no benchmarks job, no offline site zip, the widgets listed once, and CONTRIBUTING's "What a change may touch".

## Released: v1.2.0 — Footing and bridges

- **Three ways in:** browser widgets, Colab notebooks or a full local install, explained on the [home page](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#three-ways-in).
- **Jacobian ellipse explorer:** see how damping bounds joint speed near a singularity in [chapter 02](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/02_forward_kinematics/).
- **More robots:** UR3e and UR10e models alongside the UR5, selectable in demos 00 and 07.
- **Fairer challenges:** median scores over three seeded scene variants, JSON results and a maintainer validator. See [Challenge leaderboard](Challenge-leaderboard).
- **Trajectory export:** `derivatives=True` returns the parameterizer's own velocities and accelerations, with ROS-shaped JSON and CSV export.
- **MoveIt 2 bridge:** the optional appendix A4 (from v1.5.0, part of [chapter 12](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/12_production_robot/)) maps course concepts to MoveIt and exports the demo scene without requiring ROS for the course.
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

## Released: v1.3.1 — Deep links, root 404, and tag-triggered Pages

- **Stable deep links:** `/latest/<page>/` and old unversioned `/<page>/` URLs redirect to `/v1/<page>/` (preserving queries and anchors), missing paths show the styled course `404.html`, release PDF links point to `/v1/`, offline zip navigation fixes, and Pages rebuilds automatically after a release is tagged.

## Released: v1.4.0 — Timing explorers, progress view, and modern look

- **Chapter 07 trajectory scrubber:** `<trajectory-scrubber>` plays one path timed three ways (one smooth TOPP-RA curve at `2.20 s`, stopping at every waypoint at `5.07 / 7.39 / 15.09 s`, and uniform speed scaling at `2.58 s`) across 10, 20, or 80 waypoints.
- **Chapter 09 Ruckig vs TOPP-RA:** `<ruckig-vs-toppra>` splits Ruckig's extra duration into the middle-waypoint stop (`0.47 s`) and the jerk limit (`0.94 s` at `5 rad/s³`) across `1–1000 rad/s³`, replacing the jerk panel on chapter 08's phase-plane widget (`data-j-max` is ignored).
- **Appendix A2 LP grid view:** `<toppra-phase-plane>` shows TOPP-RA's collocation dots and joint accelerations between gridpoints (up to `96 %` over `a_max` at 8 intervals, `12 %` at 64), with a matching static figure for the PDF and readers without JavaScript.
- **Progress overview:** `python -m exercises progress` prints every chapter's check status, challenge scores vs par, capstone progress, and the next chapter in one table without storing state.
- **Per-class check variants:** `--class-seed N` / `CLASS_SEED=N` rotates the random check inputs in chapters 01, 02, 04, and 05 for classes (`seed 0` keeps public checks unchanged; class grading requires course tag `1.4.0+`).
- **Fairer monthly leaderboard:** scoring seeds stay secret until close; the thread publishes a salted SHA-256 commitment (`--new-seeds`) and reveals seeds and salt at close (`--scoring-seeds --salt --commitment`) so entries tuned to practice scenes can't win. See [Challenge leaderboard](Challenge-leaderboard).
- **Modern look, zero third-party requests, and lighter pages:** Zensical's modern theme (white header, WCAG 2.2 AA contrast in light/dark at `320/375/1280 px`), self-hosted badges, no GitHub API header calls, pre-rendered KaTeX (omitted on formula-free pages), reserved widget/figure space, same-origin notebook downloads, and unit-bearing `aria-valuetext` on sliders.
- **Docs and CI:** contributor setup fixes in `CONTRIBUTING.md`, a new `MAINTAINING.md` runbook, and parallel CI checks.

## What's next

- **Persona testing:** simulated-persona usability, accessibility, and multi-platform testing across the live site, repository, wiki, and companion videos.
- **Launch:** public course launch and community announcement once live post-release verification settles.
- **Optional extras:** possible future additions such as a 7-DOF arm lesson or an appendix A3 nearest-neighbour explorer (neither is part of the released course).

Follow [releases](https://github.com/autonomics-labs/arm-planning-is-not-magic/releases) for shipped versions and [Ideas](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/ideas) for proposals.
