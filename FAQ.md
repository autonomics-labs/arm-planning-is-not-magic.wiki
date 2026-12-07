# Frequently Asked Questions

## Where should I read the course?

Start on the **[course website](https://autonomics-labs.github.io/arm-planning-is-not-magic/)**. It renders the README home page, all chapters (`00` through `10` plus appendices), the executed notebooks, the [exercises guide](https://autonomics-labs.github.io/arm-planning-is-not-magic/exercises/), the [glossary](https://autonomics-labs.github.io/arm-planning-is-not-magic/glossary/), and the [teaching guide](https://autonomics-labs.github.io/arm-planning-is-not-magic/teaching_guide/), along with interactive browser widgets.

## Do I need ROS, a physical robot, or a GPU?

No. Everything runs in standard Python (3.10–3.13) with NumPy, SciPy, Matplotlib, TOPP-RA, Ruckig, OMPL, and Meshcat on a regular laptop CPU. You do not need ROS, Gazebo, MoveIt, a GPU, or robot hardware.

(If you want to connect what you learned to MoveIt 2 afterwards, an optional Appendix A4 MoveIt bridge is planned for v1.2—see the [Roadmap](Roadmap).)

## Can I try the course without installing anything locally?

Yes, in two ways:
1. **Read and play in your browser:** Chapters 01–06 and 08 on the [docs site](https://autonomics-labs.github.io/arm-planning-is-not-magic/) embed interactive widgets that run right in the page with zero setup.
2. **Run the notebooks in Google Colab:** Click the **Open in Colab** badge in the [course map](https://autonomics-labs.github.io/arm-planning-is-not-magic/#course-map) or at the top of a notebook. Each notebook's first cell installs the repo automatically (you just need a Google account).

A zero-install JupyterLite beta (running 8 of the 10 notebooks directly in your browser) is planned for v1.3—see the [Roadmap](Roadmap).

## Which operating systems and Python versions are supported?

- **Python:** 3.10, 3.11, 3.12, or 3.13 (OMPL does not yet publish wheels for Python 3.14).
- **OS:** Linux (`x86_64` and `aarch64`) and macOS 15+ work out of the box with `pip install -e ".[all]"`.
- **Windows / macOS < 15:** OMPL has no native Windows wheel and its macOS wheels require macOS 15+. Use **WSL2** (recommended on Windows) or **Docker**—see [Troubleshooting](Troubleshooting) and [00 Setup](https://autonomics-labs.github.io/arm-planning-is-not-magic/00_setup/).

## Why do my numbers differ slightly from the chapter?

Most examples are seeded and reproduce the quoted numbers, with a few known reasons for variation:
- **OMPL across platforms:** Even with the same seed, OMPL paths can differ across operating systems, CPUs, or OMPL versions, and OMPL honours its seed once per Python process. The from-scratch planners (`ScratchPlanner` in `planners/scratch.py`) are bit-for-bit deterministic.
- **Unseeded shortcutting:** `demos/00_start_here.py` and `shortcut_smoothing` pick random waypoint pairs unless `np.random.seed(...)` is set, so trajectory durations vary from run to run (this is taught intentionally in [00 Setup](https://autonomics-labs.github.io/arm-planning-is-not-magic/00_setup/)).
- **`--headless` flag:** Some demos (like `demos/05_compare_planners.py` and `demos/05_planners_meshcat.py`) reduce run counts and timeouts in `--headless` mode. Compare numbers using the same flags.
- **macOS vs Linux BLAS rounding:** On `python -m exercises challenge`, macOS BLAS rounding can shift collision-check counts by a few checks compared to Linux.

## Why are the exercise solutions public?

Reference solutions live in [`exercises/solutions/`](https://github.com/autonomics-labs/arm-planning-is-not-magic/tree/master/exercises/solutions) (`python -m exercises check NN --solutions`) so self-learners can get unstuck and CI can verify every check. If you are using the course in a class, see [For instructors](For-instructors) and the [Teaching guide](https://autonomics-labs.github.io/arm-planning-is-not-magic/teaching_guide/#suggested-graded-assignments).

## Does the docs site or Python package collect analytics or telemetry?

No. The docs site uses no cookies, no analytics, and no tracking scripts, and `pip install`, the demos, the notebooks, and `python -m exercises` send nothing anywhere.

## How do I cite the course?

Use GitHub's **Cite this repository** button in the sidebar of the [main repository](https://github.com/autonomics-labs/arm-planning-is-not-magic) (backed by [`CITATION.cff`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/CITATION.cff)) to copy APA or BibTeX. All course code and text are MIT licensed; the bundled UR5 meshes are BSD-3-Clause (Universal Robots).

## Where should I ask a question or report a mistake?

- **Stuck on a chapter:** Ask in [Discussions → Lessons](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/lessons) and put the chapter number in the title.
- **Install or tooling help:** Ask in [Discussions → Q&A](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/q-a).
- **Bug or wrong number in a chapter:** [Open an issue](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/new/choose). Teaching fixes are just as welcome as code fixes.
