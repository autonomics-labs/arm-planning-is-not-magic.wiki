# Challenges

**There is no monthly challenge, no leaderboard and no ranking.** Run the challenges on your own machine, then share your results and your approach in [Discussions → Show and tell](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/show-and-tell). The current course release is v2.1.0.

## Run them

Edit `exercises/my_challenges.py` and compare your entry with the course's reference ("par"):

```bash
python -m exercises challenge
python -m exercises challenge --json
python -m exercises challenge --scene-seed 0   # the public demo 00 scene only
python -m exercises challenge --scene-seed 17 42 91   # any other seeds
```

The three challenges (lower wins):

1. **`fewest-checks`:** collision-checker calls while planning the UR5 around three obstacles; returned edges are re-checked every 0.02 rad.
2. **`shortest-path`:** joint-space path length in radians on those scenes.
3. **`fastest-trajectory`:** duration of a trajectory within velocity/acceleration limits and 0.01 rad of the given path.

Default scoring uses scene seeds **1, 2 and 3**. The score is the median, and an entry that fails any variant is invalid. Try other seeds too: an entry tuned to the ones it practised on may not hold up on new ones. Compare entry and par in the same environment: macOS BLAS rounding can differ by a few checks.

Full rules are on the [Exercises page](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/exercises/) and in [`exercises/challenges.py`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/v2.1.0/exercises/challenges.py).

## Share your results

- **Post in [Show and tell](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/show-and-tell):** the JSON from `python -m exercises challenge --json` and a few lines on your approach; add your `my_challenges.py` if you like. The JSON's `entry_sha256`, `scene_seeds` and `course_version` say which file, seeds and release the scores came from.
- **Posted results are your own runs:** nobody re-scores, verifies or ranks them. Anyone can run your file on their own copy with the same seeds.
- **Fewest-checks is only fair** when the entry just calls `robot.in_collision()` or `state_space.is_valid()`: its count is measured inside the entry, so one that reaches into the scorer or the collision checker has no fair fewest-checks score. Sharing your code shows it.
- **Running someone else's entry?** It's untrusted code: read it first, and run it in the course's sandbox (`tools/sandbox.py`), as [MAINTAINING.md](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/MAINTAINING.md) (section 2) shows.

## A longer project

The released [capstone](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/capstone/) has its own seeded cup-transfer referee and no-spill badge. Run `python -m exercises capstone`; its scores are separate from these three challenges.
