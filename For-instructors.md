# For Instructors

The full instructor guide lives once on the docs site:

👉 **[Teaching with Arm Planning Is Not Magic (Teaching Guide)](https://autonomics-labs.github.io/arm-planning-is-not-magic/teaching_guide/)**
*(also in the repo at [`docs/teaching_guide.md`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/docs/teaching_guide.md))*

---

## What is already ready to use

- **Ready-made syllabi:** A **4-week intensive module** and a **10-week elective** with week-by-week readings, labs, demos, and assignments in the [Teaching Guide](https://autonomics-labs.github.io/arm-planning-is-not-magic/teaching_guide/).
- **Lecture & lab material:**
  - Interactive browser widgets on the [docs site](https://autonomics-labs.github.io/arm-planning-is-not-magic/) (chapters 01–06 and 08) work well on a lecture projector with no install.
  - 3–6 *"Check your understanding"* questions with hidden answers at the end of each chapter work as warm-up or clicker questions.
  - *"Break it"* callouts in every chapter provide deterministic prediction experiments for labs.
  - Auto-checked exercises (`python -m exercises check NN`) and three challenges (`python -m exercises challenge`).
- **Lab setup routes:** Run locally via `pip install -e ".[all,notebooks]"`, in [Docker](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/docker/README.md) (see [Troubleshooting](Troubleshooting#2-meshcat-viewer-and-port-issues) for Meshcat port `7001`), or zero-install via Google Colab badges.
- **Public solutions & grading:** `exercises/solutions/` is intentionally public for self-learners. The [Teaching Guide](https://autonomics-labs.github.io/arm-planning-is-not-magic/teaching_guide/#suggested-graded-assignments) outlines how to weight auto-checked completion lightly (~20%) and grade prediction journals, oral checks, challenges, and final projects instead. (Tip: grade with `python -m exercises check NN`, or require `failures="0"` **and** `skipped="0"` with pytest JUnit XML so untouched stubs do not pass.)

## Coming in v1.3: The Instructor Kit (`instructor/`)

Because GitHub Classroom closed in August 2026, **v1.3** adds a self-contained `instructor/` kit (see the [Roadmap](Roadmap)):
- **Plain-GitHub class setup (`instructor/classroom.sh`):** Create a class template pinned to a release tag, provision one private repo per student from a roster CSV, give per-push feedback via Actions, and collect submissions at the deadline using GitHub's run timestamps.
- **Batch grader (`tools/grade_class.py`):** Evaluates student `exercises/chNN_*.py` files inside a clean, sandboxed copy of the course (`grades.csv` + Markdown table), flagging copied/imported reference solutions without relying on student-editable workflows.
- **Lecture slides & printable handouts (`tools/teaching_materials.py`):** Generates draft Marp slide decks (with live interactive widgets in HTML export) and 2-page A4 lab handouts with prediction tables and ruled quiz space (no answers printed).
- **Variant challenge scenes (`--scene-seed`):** Generate grading-time scene variations so memorized paths cannot bypass planning.

## Share how your class went

- Questions about running a course or a chapter: **[Discussions → Lessons](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/lessons)**
- Share your syllabus, adapted assignments, or class leaderboard ideas: **[Discussions → Show and tell](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/show-and-tell)**
- How to cite the course in slides or handouts: [`CITATION.cff`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/CITATION.cff) and [Teaching Guide — How to cite](https://autonomics-labs.github.io/arm-planning-is-not-magic/teaching_guide/#how-to-cite)
