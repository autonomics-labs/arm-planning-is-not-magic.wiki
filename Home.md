# Arm Planning Is Not Magic — Wiki

Welcome to the practical companion wiki for **[Arm Planning Is Not Magic](https://github.com/autonomics-labs/arm-planning-is-not-magic)**.

> **Current release: v2.1.0.** Read the chapters, notebooks, figures, widgets, glossary and teaching guide on the **[course site](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/)**. This wiki holds practical help and community guides that point back to that material. Returning from an earlier version? See [What's new since v1.0](Whats-new-since-v1.0).

## Start here

- **Read and explore:** start with [chapter 01](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/01_configuration_space/) and its live configuration-space widget. Interactive widgets cover chapters 01–10 and appendix A2.
- **Run Python without an install:** use the **Run in your browser (beta)** buttons in the [course map](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#course-map). The shared JupyterLite app at `/lite/` runs notebooks 01–07 and 10 without an account. Notebooks 08 and 09 need Colab or a local install.
- **Install the full course & track progress:** follow [00 Setup](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/00_setup/) and run `python -m exercises progress` to see chapter checks, challenge scores vs par, and capstone status. On macOS and ARM Linux, install a C compiler for TOPP-RA; see [Troubleshooting](Troubleshooting).
- **Watch:** [narrated companion videos with captions and transcripts](https://autonomics-labs.github.io/arm-planning-videos/) cover course demos and interactive widgets.

## Recent releases

**v1.2.0–v1.3.1** added the Jacobian ellipse explorer, UR3e/UR10e models, Zensical docs, versioned docs (`/v1/`, `/latest/`, `/dev/`) with PDF and offline zip downloads, browser notebooks, optional [chapter 11](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/11_constrained_motion/), the [pick-and-place capstone](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/capstone/), runnable CHOMP, the chapter 10 controller widget, and the [instructor kit](For-instructors).

**v1.4.0** gives the site Zensical's modern look with self-hosted badges and zero third-party requests while reading, adds interactive timing widgets in [chapter 07](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/07_path_vs_trajectory/) (`<trajectory-scrubber>`) and [chapter 09](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/09_ruckig_vs_toppra/) (`<ruckig-vs-toppra>`, replacing chapter 08's jerk panel) plus [appendix A2](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/A2_seidel_and_linear_programming/)'s LP grid view, adds `python -m exercises progress`, adds per-class check variants (`--class-seed` / `CLASS_SEED`) for instructors, moves monthly challenge scoring to hidden committed seeds, and adds `MAINTAINING.md`.

**v1.5.0** ends the main path with [chapter 12](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/12_production_robot/), *From this course to a production robot*: where each piece you wrote lives in MoveIt 2, ros2_control and an industrial controller, and demo 00's plan traced to the controller's input. It takes in the MoveIt 2 bridge (appendix A4). The main path is now chapters 00–10 and 12, about 7 hours. v1.5.0 also adds the SO-101 desktop arm, with numerical IK, and makes the course smaller to maintain; see the [Roadmap](Roadmap).

**v2.0.0** replaces the Meshcat 3D viewer with [viser](https://github.com/viser-project/viser): install it with the `[viser]` extra (`[all]` includes it), and open `http://localhost:8080`, which the demos print. The viewer listens on this machine only unless `VISER_HOST` says otherwise, and Docker publishes it on `127.0.0.1:8080`. Demos 03 and 05's 3D versions are now `03_ik_goal_3d.py` and `05_planners_3d.py`, and the names deprecated since 1.1.0 are removed. The chapters, notebooks, exercises, checks and challenges are unchanged. The docs for 2.x are at `/v2/` (what `/latest/` opens), and `/v1/` keeps the newest 1.x docs.

**v2.1.0** adds two opt-in smoothing steps: `smooth_path(..., shortcuts="points")` shortcuts between any two points on the path, not only waypoints, and `round_corners=True` rounds each corner on its own. Both are off by default, so every published number is unchanged; [chapter 06](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/06_path_smoothing/#when-no-two-waypoints-can-see-each-other) explains them, and [why the shortest path is not the fastest](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/06_path_smoothing/#shortest-is-not-fastest). The README's animation caption now says honestly how far its RRT\* is from optimal (it stops 50 iterations after its first path; 6.65 rad is the best of four on one seed, while the shortest path found is about 1.9 rad), and [chapter 05](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/05_sampling_based_planning/#8-rrt-and-asymptotic-optimality) measures how far from optimal this repo's and OMPL's planners get on demo 00. A class pins the newest `v2.1.x`; 2.0 keeps getting fixes for six months.

## Wiki pages

| Page | What's inside |
|---|---|
| **[What's new since v1.0](Whats-new-since-v1.0)** | Version-by-version catch-up from v1.1 through v2.1 for returning learners |
| **[FAQ](FAQ)** | Prerequisites, browser notebooks, versioned docs, progress view, platforms, public solutions and privacy |
| **[Troubleshooting](Troubleshooting)** | Install fixes, TOPP-RA on Mac/ARM, browser notebooks, the 3D viewer (viser) and sandbox setup |
| **[Roadmap](Roadmap)** | Released v1.2.0–v2.1.0 work and what's next |
| **[For instructors](For-instructors)** | Teaching guide, release-pinned classes, class variants, sandboxed grading, slides and handouts |
| **[Contributing paths](Contributing-paths)** | Teaching fixes, issues, new material and the release workflow |
| **[Challenge leaderboard](Challenge-leaderboard)** | Public practice, submissions, and each month's entries re-scored by hand in the sandbox |

## Key links

- **Course:** [latest released docs](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/), [course map](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#course-map), [glossary](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/glossary/), [privacy](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/privacy/)
- **Downloads:** [v2.1.0 release](https://github.com/autonomics-labs/arm-planning-is-not-magic/releases/tag/v2.1.0), with the course PDF and the lab handouts (releases up to v1.4.x also had an offline site zip).
- **Repository:** [course source](https://github.com/autonomics-labs/arm-planning-is-not-magic) and [videos source](https://github.com/autonomics-labs/arm-planning-videos)
- **Discussions:** [Lessons](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/lessons), [Q&A](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/q-a), [Show and tell](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/show-and-tell), [Ideas](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/ideas)
- **Bugs and lesson feedback:** [open an issue](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/new/choose)
