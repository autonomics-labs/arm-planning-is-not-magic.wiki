# Challenge Leaderboard *(Coming in v1.2)*

> **Placeholder notice:** The public monthly leaderboard is **on hold until v1.2**, when the challenge scorer update (`--scene-seed` variant scenes and median-of-3 scoring in `exercises/challenges.py`) lands.

---

## Try the challenges locally today

Edit `exercises/my_challenges.py` and score your planners and trajectory timer against the repo's reference ("par"):

```bash
python -m exercises challenge
```

The three challenges (lower wins):
1. **`fewest-checks`** — fewest collision-checker calls to plan a UR5 around three obstacles (every returned edge is re-verified at `0.02 rad`).
2. **`shortest-path`** — shortest joint-space path length (`rad`) on the same obstacle scene.
3. **`fastest-trajectory`** — shortest trajectory duration (`s`) along a 12-waypoint path within velocity/acceleration limits and `0.01 rad` deviation.

Full rules and par details live in **[`exercises/README.md`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/exercises/README.md)** (and on the [docs site Exercises page](https://autonomics-labs.github.io/arm-planning-is-not-magic/exercises/)).

---

## How the monthly leaderboard will work (v1.2)

- **Submit:** Once the monthly thread opens in **[Discussions → Show and tell](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/show-and-tell)**, post a link to your `my_challenges.py`.
- **Fair scoring:** Entries will be evaluated on freshly picked scene variants (`--scene-seed` moving both the obstacles and the goal so pre-recorded paths cannot win). A maintainer re-scores your `my_challenges.py` with `tools/validate_challenge.py`, which runs it in the course's sandbox (`tools/sandbox.py`): a Linux Docker container with no network, a read-only copy of the course and of your entry, one writable folder, and limits on memory, CPUs, processes and time. Code that tries more than planning (writing elsewhere, reaching the network, editing the scorer) simply fails there. The steps are in [CONTRIBUTING.md](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/CONTRIBUTING.md#running-the-monthly-challenge-maintainers).
- **Ranking:** Median score across 3 runs; ties are broken by the earlier post.

*Watch [Discussions](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions) and the [Roadmap](Roadmap) for the month-1 announcement.*
