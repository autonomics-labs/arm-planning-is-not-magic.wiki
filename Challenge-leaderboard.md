# Challenge Leaderboard

**Multi-seed scoring shipped in v1.2.0; sandboxed maintainer verification shipped in v1.2.2; hidden scoring seeds shipped in v1.4.0.** The current course release is v1.4.0. Check [Discussions → Show and tell](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/show-and-tell) for a monthly thread; this wiki is the guide, and the place where each month's final tables are kept.

## Practise locally

Edit `exercises/my_challenges.py` and compare your entry with the course's reference ("par"):

```bash
python -m exercises challenge
python -m exercises challenge --json
python -m exercises challenge --scene-seed 0   # public practice scene only
```

The three challenges (lower wins):

1. **`fewest-checks`:** collision-checker calls while planning the UR5 around three obstacles; returned edges are re-checked every 0.02 rad.
2. **`shortest-path`:** joint-space path length in radians on those scenes.
3. **`fastest-trajectory`:** duration of a trajectory within velocity/acceleration limits and 0.01 rad of the given path.

Default scoring uses scene seeds **1, 2 and 3**. The score is the median, and an entry that fails any variant is invalid. Compare entry and par in the same environment: macOS BLAS rounding can differ by a few checks. Public verification uses Linux.

Full rules are on the [Exercises page](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/exercises/) and in [`exercises/challenges.py`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/v1.4.0/exercises/challenges.py).

## Submit and verify

**From v1.5.0, a month's entries are re-scored by hand.** The leaderboard validator (`tools/validate_challenge.py`)
and its committed hidden seeds were removed until the challenge has regular entrants. The challenge itself is
unchanged.

- **Practise on the public seeds, then submit:** post the JSON from `python -m exercises challenge --json` (seeds 1, 2
  and 3) and a link to your `my_challenges.py` in the month's thread. The JSON's `entry_sha256` pins the file you
  entered, so don't change it after posting.
- **The scoring seeds are picked after the deadline:** the maintainer posts three new seeds in the thread once entries
  close, so nobody can tune an entry to them. An entry tuned to the practice scenes wins nothing: new seeds move the
  goal, the obstacles and the timing path.
- **A maintainer reads every entry, then re-scores it in the sandbox** (`tools/sandbox.py`: Docker, no network, a
  read-only copy of the course, limits on memory, CPUs, processes, output and time), with the stock command:
  `python -m exercises challenge --scene-seed S1 S2 S3 --json`. An entry that fails a seed is disqualified from that
  challenge.
- **Anyone can check the result:** run the same command on your own copy, with the posted seeds.
- **Fewest-checks needs reading:** its count is measured inside the entry, so an entry that reaches into the scorer or
  the collision checker beyond ordinary calls doesn't rank on fewest-checks. Its other scores still count.
- **Each month's tables** go on this page under the month's heading, with the seeds and the course version, so the
  ranking can be re-checked later.

The maintainer's steps live in
[MAINTAINING.md, section 2](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/MAINTAINING.md#2-every-month-the-challenge).

## A longer project

The released [capstone](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/capstone/) has its own seeded cup-transfer referee and no-spill badge. Run `python -m exercises capstone`; its scores are separate from these three challenges.
