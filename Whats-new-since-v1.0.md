# What's new since v1.0

If you read the course at **v1.0.0** and are coming back, the main path (**[chapters 00–10](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#course-map)**) is still in the same order, and from v1.5 it ends with chapter 12. **v2.0 removed the names deprecated since 1.1.0 and replaced the Meshcat 3D viewer with viser**; the chapters, notebooks, exercises, checks and challenges are unchanged. **v2.1 adds opt-in smoothing steps** and says how far from optimal the README's RRT\* is. Here is what changed across v1.1–v2.1 and where to jump in.

## Quick catch-up by version

### v2.1 — Shorter paths, honestly measured
- **Smoothing (opt-in):** `smooth_path(..., shortcuts="points")` shortcuts between any two points on the path, and `round_corners=True` rounds corners one by one. Both are off by default, so every published number is unchanged. See [chapter 06](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/06_path_smoothing/#when-no-two-waypoints-can-see-each-other) and [why the shortest path is not the fastest](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/06_path_smoothing/#shortest-is-not-fastest).
- **How far from optimal:** the README's RRT\* caption says it stops 50 iterations after its first path and is the best of four on one seed, not near-optimal; [chapter 05](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/05_sampling_based_planning/#8-rrt-and-asymptotic-optimality) measures this repo's and OMPL's planners against the shortest path found on demo 00.

### v2.0 — The viser 3D viewer
- **New 3D viewer:** demos 00, 03 and 05_planners_3d draw the arm in [viser](https://github.com/viser-project/viser), with the tool's frame and its distance from the goal. Install it with the `[viser]` extra (`[all]` includes it; `[meshcat]` is gone) and open `http://localhost:8080`, which the demo prints. It listens on this machine only unless `VISER_HOST` says otherwise; in Docker it is on `127.0.0.1:8080` (no longer 7001).
- **Renamed demos:** `demos/03_ik_goal_3d.py` and `demos/05_planners_3d.py` (were `03_ik_goal_meshcat.py` and `05_planners_meshcat.py`).
- **Removed:** `MeshcatVisualizer` (use `ViserVisualizer`, same methods) and the names deprecated in 1.1.0; the [CHANGELOG](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/v2.0.0/CHANGELOG.md) lists them with their replacements.

### v1.5 — To a production robot
- **Chapter 12:** [chapter 12](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/12_production_robot/) maps what you built to MoveIt 2, ros2_control and an industrial controller, traces demo 00's plan to the controller's input, and says what the course simplified on purpose. It takes in appendix A4. The main path is now chapters 00–10 and 12, about 7 hours.
- **Your own arm:** the SO-101 desktop arm, with numerical IK; the closed-form solver stays for the UR arms.

### v1.4 — Timing explorers, progress view, and modern look
- **Interactive timing widgets:** scrub one path timed three ways in [chapter 07](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/07_path_vs_trajectory/), compare Ruckig vs TOPP-RA across jerk limits in [chapter 09](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/09_ruckig_vs_toppra/) (replacing chapter 08's jerk panel), and inspect TOPP-RA's collocation grid in [appendix A2](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/A2_seidel_and_linear_programming/).
- **Progress overview:** run `python -m exercises progress` to see your chapter checks, challenge scores vs par, and capstone status together.
- **Instructor variants:** `--class-seed` / `CLASS_SEED` rotates the random check inputs in chapters 01, 02, 04, and 05 for classes.
- **Updated site theme:** modern Zensical layout with self-hosted badges and zero third-party requests while reading ([privacy](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/privacy/)).

### v1.3 — Browser notebooks, capstone, constrained motion, and downloads
- **Browser notebooks (beta):** run notebooks 01–07 and 10 directly in your browser without an account via [JupyterLite](https://autonomics-labs.github.io/arm-planning-is-not-magic/lite/lab/index.html?path=notebooks/01_configuration_space.ipynb) (08 and 09 keep Colab and local install).
- **Optional advanced material:** [chapter 11](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/11_constrained_motion/) (straight-line IK and constrained planning), the [pick-and-place capstone](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/capstone/), and runnable CHOMP in [appendix A1](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/A1_ceres_and_trajectory_optimization/).
- **Controller widget & classroom kit:** live feedback/feedforward/latency widget in [chapter 10](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/10_controllers_and_execution/), plus release-pinned templates, slides, handouts, and sandboxed grading in the [teaching guide](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/teaching_guide/).
- **Versioned docs & offline downloads:** `/latest/` links, downloadable full-course PDF and offline site zip on each release, and WCAG 2.2 AA contrast checks.

### v1.2 — More robots, MoveIt 2 bridge, and fairer challenges
- **New explorer & models:** live `<jacobian-ellipse>` singularity widget in [chapter 02](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/02_forward_kinematics/), UR3e and UR10e robot models (`--robot` in demos 00 and 07), and exact trajectory derivatives + ROS-shaped export.
- **MoveIt 2 bridge:** [appendix A4](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/A4_moveit_bridge/) maps course concepts to MoveIt 2 and exports the demo scene.
- **Fairer challenges & videos:** 3-seed median [challenge scoring](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/exercises/#challenges-beat-par) with sandboxed Linux re-scoring, plus [narrated companion videos](https://autonomics-labs.github.io/arm-planning-videos/).

### v1.1 — Tighter collision model and 2.0 deprecations
- **Accurate UR5 capsules & finer OMPL edges:** capsules now enclose the UR5 meshes (demo 00's slab shifted 50 mm; [chapter 04](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/04_collision_checking/) numbers updated) and OMPL checks edges every `0.05` rad.
- **2.0 deprecation warnings:** APIs slated for removal in v2.0 emit `FutureWarning` with links to [Upgrading to 2.0](https://autonomics-labs.github.io/arm-planning-is-not-magic/v1/migration-2.0/) (in the 1.x docs; v2.0 removed them).

## Where to pick up

- **Just browsing?** Start on the [latest course site](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/) and try the new widgets in chapters 02, 07, 09, and 10.
- **Returning to a local clone?** Pull, update (`pip install -e ".[all]"`, which now installs viser), and run `python -m exercises progress` to see what's new in your checkout.
- **Finished chapter 10?** Try [chapter 11](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/11_constrained_motion/), the [capstone](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/capstone/), or the [challenges](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/exercises/#challenges-beat-par).
