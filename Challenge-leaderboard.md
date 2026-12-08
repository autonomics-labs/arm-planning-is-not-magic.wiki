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

- **Practise on the public seeds, then submit:** post the JSON from `python -m exercises challenge --json` (seeds 1, 2 and 3) and a link to your `my_challenges.py` in the month's thread. The JSON's `entry_sha256` pins the file you entered, so don't change it after posting.
- **The scoring seeds stay secret until the month closes (from v1.4.0):** when the thread opens, the maintainer posts only a SHA-256 **commitment** to three fresh seeds, made with a secret salt so nobody can find the seeds by hashing guesses. At the close the maintainer reveals the seeds and the salt, and every entry is scored on those seeds. An entry tuned to the practice scenes (paths recorded for them, say) wins nothing: the hidden seeds move the goal, the obstacles and the timing path.
- **Anyone can check the result:** `python tools/validate_challenge.py comment.md --entry my_challenges.py --scoring-seeds S1 S2 S3 --salt SALT --commitment HEX` refuses seeds that don't match the commitment, and otherwise re-scores the entry and par on them. Add `--sandbox-image` (or set `SANDBOX_IMAGE`) to run someone else's entry in the sandbox.
- **A maintainer re-scores the code at the close:** `tools/validate_challenge.py` checks the entry hash, runs the entry and par on the revealed seeds through `tools/sandbox.py`, and independently verifies returned paths and trajectories. An entry that fails a scoring seed is disqualified from that challenge.
- **The sandbox is required by default:** set `SANDBOX_IMAGE` or pass `--sandbox-image`. Both entries run in Linux Docker containers with no network, a read-only system/course, temporary writable space and limits on memory, CPUs, processes, output and time. The validator refuses to run submitted code without an image. `--unsafe-host` is an explicit escape for code you trust; `--schema-only` checks format without executing submitted code.
- **Rank verified results only:** a fewest-checks score is **HELD** for review if an entry reaches into the scorer or collision checker beyond ordinary calls. A container contains the code; it does not prove that its reported check count is honest.
- **Each month's tables** go on this page under the month's heading, with the revealed seeds, the salt, the commitment and the course version, so the ranking can be re-checked later.

The exact image-build and verification commands live in [CONTRIBUTING — Running the monthly challenge](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/v1.4.0/CONTRIBUTING.md#running-the-monthly-challenge-maintainers).

## A longer project

The released [capstone](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/capstone/) has its own seeded cup-transfer referee and no-spill badge. Run `python -m exercises capstone`; its scores are separate from these three challenges.
