# Frequently Asked Questions

## Where should I read the course?

Start on the **[course website](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/)**. It contains the main path (chapters 00–10 and 12), optional chapter 11, the capstone and appendices, executed notebooks, interactive widgets, the [exercises guide](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/exercises/), [glossary](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/glossary/) and [teaching guide](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/teaching_guide/). The current release is v2.1.0 (using Zensical's modern appearance, tested to WCAG 2.2 AA in light and dark). Returning from an earlier release? See [What's new since v1.0](Whats-new-since-v1.0).

## How do the docs versions and downloads work?

`/latest/` follows the newest release. The version selector offers the newest release of each major version, `/v2/` and `/v1/`, plus `/dev/` for development. Released pages pin their GitHub links, Colab links and notebook install cells to a release tag. A major-version folder updates when another release in that major ships.

The [v2.1.0 release](https://github.com/autonomics-labs/arm-planning-is-not-magic/releases/tag/v2.1.0) also includes the course as a PDF to read offline, and the lab handouts. From v1.5.0 a release carries those two; v1.4.x and earlier also have an offline site zip (extract it, serve it with `python3 -m http.server`, and follow its `OFFLINE.txt`). The browser-notebook app at `/lite/` is shared rather than archived per release.

## Do I need ROS, a physical robot, or a GPU?

No. The full course runs on a regular laptop CPU with Python 3.10–3.13. No ROS, Gazebo, MoveIt or hardware is required. [chapter 12](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/12_production_robot/), the last chapter, maps those concepts to MoveIt 2, ros2_control and a real robot's controller, without needing any of them.

## Can I try the course without installing anything locally?

Yes:

1. **Read and explore:** live widgets run in chapters 01–10 and appendix A2 on the [docs site](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/).
2. **Run Python in the browser:** use a **Run in your browser (beta)** button in the [course map](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#course-map). JupyterLite at `/lite/` runs notebooks **01–07 and 10**, with no account. Python and packages come from the course site; the first visit downloads about 55 MB. Edits stay in browser storage, so download work you want to keep.
3. **Use Colab:** every notebook has an **Open in Colab** button. A Google account is required.

The browser beta uses a disclosed NumPy `toppra_lite` implementation for the timing operations it supports. Notebook **08 needs the real TOPP-RA solver's internals**; notebook **09 needs Ruckig**. Use Colab or a local install for both. The browser beta does not replace the full local demos, capstone or instructor grader.

## Which operating systems and Python versions are supported?

- **Python:** 3.10–3.13. OMPL does not yet publish Python 3.14 wheels.
- **Linux and macOS 15+:** follow [00 Setup](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/00_setup/) and run `pip install -e ".[all]"`; add `notebooks` for local Jupyter.
- **TOPP-RA on macOS and ARM Linux:** use **toppra 0.6.3**, built from source with a C compiler, until newer compatible wheels exist. Linux x86_64 currently gets newer wheels; course CI covers the 0.6.3 source build too. This is the full native solver, separate from the browser-only fallback.
- **Windows / macOS below 15:** use WSL2 on Windows or Docker. OMPL has no native Windows wheel, and its Mac wheels require macOS 15+.

See [Troubleshooting](Troubleshooting) for compiler setup and alternatives. The separate **CI (macOS)** workflow is advisory; a run cancelled before it gets a hosted runner is not evidence of a test hang.

## Why do my numbers differ slightly from the chapter?

- **OMPL across platforms:** a fixed seed can still give different paths across OS, CPU or OMPL versions. OMPL honours its seed once per process.
- **Shortcutting:** demo 00's smoothing can vary unless NumPy's random generator is seeded.
- **Flags:** some `--headless` demos reduce the run count or planning timeout. Compare runs with the same flags.
- **BLAS rounding:** macOS can differ from Linux by a few collision checks. Challenge and capstone scores use the median across scene variants; public leaderboard verification uses one Linux environment for both entry and par.

## What is new after the main course?

Try optional [chapter 11](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/11_constrained_motion/) for Cartesian and constrained motion, [appendix A1](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/A1_ceres_and_trajectory_optimization/) for CHOMP, or the 2–3 hour [cup pick-and-place capstone](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/capstone/). Run `python -m exercises capstone` to check your work, with an optional no-spill badge.

## How do I check my progress across the course?

Run `python -m exercises progress` in your local checkout. It inspects your files and prints every chapter's check status, your challenge scores against par, the capstone helpers, and your next chapter without storing any state.

## Why are the exercise solutions public? How should I grade a class?

The [reference solutions](https://github.com/autonomics-labs/arm-planning-is-not-magic/tree/v2.1.0/exercises/solutions) help self-learners get unstuck and keep the checks verifiable. A passing exercise proves completion; weight it lightly (about 20 %) and assess predictions, explanations, oral checks and projects too.

The [instructor kit](For-instructors) provides a release-pinned class template, feedback workflows, deadline collection and sandboxed grading. Since v1.4.0, per-class exercise variants (`python -m exercises check NN --class-seed N`, `tools/grade_class.py --class-seed N`, and `CLASS_SEED=N instructor/classroom.sh collect`) rotate random inputs in chapters 01, 02, 04 and 05 (`seed 0` keeps public checks unchanged; class grading needs a course tag of `1.4.0+`). Its copy flags start a conversation; they are not proof of copying.

## Does the course collect analytics or telemetry?

There are no analytics, tracking scripts or cookies. In v1.4.0, all badges are self-hosted and the header no longer queries GitHub's API, so reading the docs site makes **zero third-party requests**; the browser notebooks also fetch their runtime and packages from the course site. Opening **Open in Colab** leaves the site for Google's service. See the [privacy page](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/privacy/) for the exact boundaries.

## How do I cite the course?

Use **Cite this repository** on the [main repository](https://github.com/autonomics-labs/arm-planning-is-not-magic), backed by [CITATION.cff](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/v2.1.0/CITATION.cff). Course code and text are MIT licensed; bundled Universal Robots meshes are BSD-3-Clause, and the bundled SO-101 model is Apache-2.0.

## Where should I ask a question or report a mistake?

- **Chapter help:** [Discussions → Lessons](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/lessons), with the chapter number.
- **Install or tooling help:** [Discussions → Q&A](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/q-a).
- **Bugs or incorrect numbers:** [open an issue](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/new/choose).
