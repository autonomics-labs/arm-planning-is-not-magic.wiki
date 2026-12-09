# For Instructors

**The instructor kit first shipped in v1.3.0; per-class exercise variants shipped in v1.4.0.** The teaching guide (the 4-week module, 10-week elective and assignment plans) is shared with instructors on request: the [For instructors](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/teaching_guide/) page links the access form. The [instructor kit README](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/v2.2.0/instructor/README.md) is the source for setup and grading commands.

## Pin the class to one release

Use `instructor/classroom.sh template v2.2.0 my-class-template` (or the newest `v2.2.x` tag) to prepare a release-pinned template, then the kit's `repos` command to provision student repositories from a roster. Review its dry run before applying it.

Keep the template and `COURSE_REF` on the same tag for the term. **2.2 is supported for a term:** only fixes ship as `v2.2.x`, none of them changes a check, an exercise's answer or a challenge's par, and from 2.0 on a minor release keeps getting fixes for six months after the next one, so moving to the newest `v2.2.x` mid-term is safe, and a class already on `v2.1.x` can finish its term there ([the support window](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/MAINTAINING.md#the-support-window)). The [latest docs](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/) follow new releases, and `/v2/` holds the newest 2.x docs rather than a fixed patch (`/v1/` keeps the newest 1.x). Use the [v2.2.0 PDF and lab handouts](https://github.com/autonomics-labs/arm-planning-is-not-magic/releases/tag/v2.2.0) when you need a fixed reading copy. Released docs pin source and Colab links to their tag; the shared `/lite/` browser app is not version-pinned.

## Material ready for class

- **Widgets and quizzes:** the [course map](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#course-map) links the chapters and notebooks, including the Jacobian ellipse and controller simulator. Use the "Break it" predictions before running experiments.
- **Slides and handouts:** `tools/teaching_materials.py` generates draft Marp decks with speaker notes and live widgets in HTML, plus printable two-page A4 lab handouts.
- **Exercises and challenges:** `python -m exercises check NN` gives feedback; `python -m exercises challenge` scores three scene variants against par. Pick fresh `--scene-seed` values for a class challenge and use the same Linux scoring environment for everyone.
- **Final project:** the optional [capstone](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/capstone/) joins IK, collision checking, planning, timing and tracked execution in a cup transfer. The no-spill badge adds a constrained-motion goal; [chapter 11](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/11_constrained_motion/) supplies the optional background.

## Feedback and deadline grading

The template installs `instructor/exercise-checks.yml` for feedback on each push. Students can edit their repositories, so those workflow results are feedback rather than the final grade.

`instructor/classroom.sh collect` selects each student's last push before the deadline using GitHub's feedback-run timestamps. If no run exists, it falls back to commit dates and records that limitation. It grades against a fresh copy of the course at `COURSE_REF`, producing `grades.csv` and `grades.md`.

**Collection grades in a Docker sandbox and refuses to run without `SANDBOX_IMAGE`.** Build the course image as the kit describes. The shared `tools/sandbox.py` gives each student a container with no network, a read-only system/course/submission, temporary writable space and resource/time limits. Each chapter is checked in a fresh copy. The explicit `--unsafe-host` escape runs submitted code on your machine and is only for code you trust. Running `tools/grade_class.py` directly does not itself create a container.

Full points require all checks to pass; untouched stubs and failures get 0. A pytest exit code alone is insufficient because waiting stubs are skipped. Copied/imported-reference and checker-access flags prompt an oral check. The checks run in the same process as the student's code, so the grader is not a proof of understanding or tamper-proof assessment.

The teaching guide (on request, see [For instructors](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/teaching_guide/)) has a grading plan that weights the auto-checked part lightly and grades understanding through prediction journals, challenges and a final project.

## Choose a lab route

- **Browser beta:** notebooks 01–07 and 10 run through **Run in your browser** buttons at the [course map](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#course-map), using the shared `/lite/` app without accounts. Allow about 55 MB for the first visit and have students download their work. The disclosed `toppra_lite` timing fallback does not support notebook 08's solver internals or notebook 09's Ruckig.
- **Colab:** all ten notebooks have badges in the course map; use it for 08–09 when local installation is unavailable.
- **Local:** follow [00 Setup](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/00_setup/) with `pip install -e ".[all,notebooks]"`. Mac/ARM learners need a compiler and TOPP-RA 0.6.3 until compatible newer wheels exist.
- **Docker:** use the [Docker guide](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/v2.2.0/docker/README.md), including for macOS below 15. The 3D viewer is at `http://localhost:8080`, published on the host's `127.0.0.1` only; see [Troubleshooting](Troubleshooting#2-3d-viewer-viser-and-port-issues).

## Class variants and progress (v1.4.0)

`python -m exercises check NN --class-seed N`, `tools/grade_class.py --class-seed N`, and `CLASS_SEED=N instructor/classroom.sh collect` rotate random check inputs in chapters 01, 02, 04 and 05 (`seed 0` keeps public checks unchanged; class grading needs `1.4.0+`). Learners can inspect their status with `python -m exercises progress`, and chapters 07 and 09 include live comparison widgets. See the [Roadmap](Roadmap).

## Share how your class went

Ask in [Lessons](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/lessons), share adaptations in [Show and tell](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/show-and-tell), and cite the course in slides and handouts with its [`CITATION.cff`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/CITATION.cff) (GitHub's "Cite this repository" button).
