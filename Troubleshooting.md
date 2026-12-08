# Troubleshooting

For standard setup instructions, start with **[00 Setup](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/00_setup/)** on the docs site. This page covers OS-specific install notes, the 3D viewer (viser), OMPL, and common errors.

---

## 1. Install by OS and environment

### Linux (`x86_64` and `aarch64`)
- **Python:** Needs **3.10–3.13** (`ompl` has no wheels for 3.14 yet).
- **Install:**
  ```bash
  git clone https://github.com/autonomics-labs/arm-planning-is-not-magic.git
  cd arm-planning-is-not-magic
  python3 -m venv .venv && source .venv/bin/activate
  pip install -e ".[all]"
  ```
- **ARM Linux (`aarch64`):** use **toppra 0.6.3** until newer compatible wheels exist. It builds a small C extension from source, so install a C compiler first (e.g. `build-essential` on Ubuntu/Debian). Linux x86_64 currently gets newer prebuilt wheels.
- **Local notebooks:** Add the `notebooks` extra if you run Jupyter locally: `pip install -e ".[all,notebooks]"`.

### macOS 15+ (Apple Silicon or Intel)
- **Python version:** Stock macOS `python3` can be 3.9, which is too old. Install Python 3.12 (or 3.10–3.13), e.g. `brew install python@3.12`.
- **C compiler for `toppra`:** use **toppra 0.6.3** until newer compatible Mac wheels exist. Run `xcode-select --install` once first if you don't already have Command Line Tools; `pip` builds the solver from source.
- Then create a venv and run `pip install -e ".[all]"` (or `".[all,notebooks]"`).
- If you explicitly requested a newer TOPP-RA release and pip reports no matching distribution, install `pip install "toppra==0.6.3"`, then repeat the course install. Newer releases currently lack Mac/ARM wheels and a usable source distribution. v1.3.0 adds source-build CI for 0.6.3 on macOS and Linux ARM; the native solver is separate from the browser's `toppra_lite` fallback.

### macOS older than 15
- OMPL's prebuilt macOS `pip` wheels require **macOS 15 or newer**.
- **Recommended workaround:** Use **Docker** (see below).
- **No-Docker partial install:** You can still run kinematics, collision checking, from-scratch NumPy planners (`planners/scratch.py`), smoothing, TOPP-RA, Ruckig, and the non-OMPL tests without OMPL:
  ```bash
  pip install -e ".[viser,test]"
  pytest tests/ -m "not ompl"
  ```
- **Last resort:** Build OMPL from source with `-DOMPL_BUILD_PYBINDINGS=ON` ([OMPL installation guide](https://ompl.kavrakilab.org/installation.html)).

### Windows
- OMPL publishes no native Windows wheels. Pick one of:
  1. **WSL2 (recommended):** Install [WSL2](https://learn.microsoft.com/windows/wsl/install) with Ubuntu, then follow the Linux steps above inside your WSL terminal.
  2. **Docker:** See below.

### Docker
Use Docker on Windows without WSL2, on macOS older than 15, or when you want an isolated environment. Full details are in [`docker/README.md`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/master/docker/README.md).

```bash
cd docker
make build   # or: docker compose build
make up      # or: docker compose up -d
make shell   # or: docker compose exec arm-planning bash
```

- `make demo` and `make test` run in a throwaway container (`make up` is not needed).
- **Permission issues on mounted Linux volumes:**
  ```bash
  docker compose down
  sudo chown -R $USER:$USER ..
  docker compose up -d
  ```

### Browser notebooks (JupyterLite beta, released in v1.3.0)

- Use **Run in your browser** in the [course map](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#course-map). The shared app is at `/lite/`; it is not inside a docs-version folder.
- **Supported:** notebooks **01–07 and 10**, without an account. The first visit downloads about **55 MB** of Python and packages from the course site. Let the kernel finish starting before running a cell.
- **Notebooks 08 and 09:** use Colab or a local install. The disclosed NumPy `toppra_lite` fallback does not provide 08's real-solver internals or 09's Ruckig.
- **Work disappears after clearing browser storage:** edits live on that device. Download notebooks you want to keep, especially on shared lab machines.
- **Blank page or kernel not starting:** reload in a current browser, check that site storage is allowed and the course site is reachable, and allow the first download to complete. Use Colab or a local install if the browser cannot keep the runtime.

### Google Colab
- Open any notebook via its **Open in Colab** badge in the [course map](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/#course-map).
- The first code cell detects Colab and installs the course automatically. In released docs, Colab links and install cells are pinned to that release tag. Allow the install cell to finish before running the rest.
- **Note:** The 3D viewer demos (`demos/00_start_here.py`, `demos/03_ik_goal_3d.py`, `demos/05_planners_3d.py`) are built for local installs; run them with `--headless` if you want terminal-only output without a browser viewer.

---

## 2. 3D viewer (viser) and port issues

From v2.0.0 the 3D viewer is [viser](https://github.com/viser-project/viser); Meshcat and its `[meshcat]` extra are gone. The viewer comes with the `[viser]` extra, which `[all]` includes.

- **Which URL to open:** the 3D demos (`00_start_here.py`, `03_ik_goal_3d.py`, `05_planners_3d.py`) run the viewer inside the demo's own process on port `8080` and print `==> Open in browser: http://localhost:8080`. If `8080` is busy, viser takes the next free port, and the printed URL says which.
- **Viewer inside Docker:** [`docker/docker-compose.yml`](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/v2.0.0/docker/docker-compose.yml) sets `VISER_HOST=0.0.0.0` inside the container and publishes port `8080` on your host's `127.0.0.1:8080` only. Open the URL the demo prints, **`http://localhost:8080`**. If the demo moved to another port because `8080` was busy, that port isn't published: stop whatever holds `8080` and run it again.
- **Remote lab machine (SSH):** Forward the printed port from your local machine, then open the printed URL locally:
  ```bash
  ssh -L 8080:localhost:8080 user@host
  ```
- **JupyterHub or headless machine:** Run demos with `--headless`, or use the notebooks and the [docs site widgets](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/) instead.
- **Shared or public Wi-Fi:** the viewer listens on `127.0.0.1` (this machine only) by default, and its page loads nothing from any other server. Set `VISER_HOST=0.0.0.0` to reach it from another machine only on a network you trust: anyone on that network could then view it.

---

## 3. OMPL issues

- **Verify OMPL is available:**
  ```bash
  python -c "from planners import OMPL_AVAILABLE; print('OMPL available:', OMPL_AVAILABLE)"
  ```
  If this prints `False`, make sure your virtual environment is active and re-run `pip install -e ".[all]"` (requires Linux or macOS 15+, Python 3.10–3.13).
- **`import ompl` fails inside Docker:** Rebuild the image without cache: `cd docker && make rebuild`.
- **`RRT*` shows `0/1` or times out in `demos/05_planners_3d.py --execute --headless`:** In `--headless` mode, `base_timeout` is clamped to `1.0 s` (`2.0 s` for `RRT*`), which can be tight for single-tree `RRT*`. Run without `--headless` to give it the full interactive budget.

---

## 4. Common errors and fixes

| Symptom / Error | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'pytest'` (or `The exercise checks need pytest`) when running `python -m exercises check NN` | `pytest` wasn't installed (e.g. an older clone before `pytest` moved into `[all]`, or missing extra) | Run `pip install -e ".[all]"` (or `pip install -e ".[all,test]"` on older clones) inside your venv |
| `jupyter: command not found` when running `jupyter notebook notebooks/...` | `[all]` does not install Jupyter | Run `pip install -e ".[all,notebooks]"` inside your venv (re-run after `git pull` on older clones) |
| First demo or Python run appears to hang for 20–30 s | Matplotlib is building its font cache for the first time (`Matplotlib is building the font cache; this may take a moment.`) | Wait 20–30 s once; every run after that takes 1–2 s |
| `AssertionError: BUG: start in collision` (or `goal in collision`) | The start or goal joint configuration is inside an obstacle | Move `Q_START` or `Q_GOAL` out of collision (see [00 Setup](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/00_setup/)) |
| `python -m exercises check NN` prints `waiting` | The stub in `exercises/chNN_*.py` is untouched and still raises `NotImplementedError` | Replace `raise NotImplementedError(...)` with your implementation |
| `pytest exercises/checks/test_chNN.py --junitxml=...` exits 0 on a blank submission | Untouched `NotImplementedError` stubs are reported as **skipped** by pytest (`failures="0"`, `skipped="N"`) | Grade with `python -m exercises check NN` (exits 0 only when all checks pass), or require `failures="0"` **and** `skipped="0"` with `-rs` |
| `demos/07_plan_and_time.py --shortcut-iterations` fails | `--shortcut-iterations` expects an integer value | Pass a number, e.g. `--shortcut-iterations 0` |
| Matplotlib error in local notebooks | Incompatible Matplotlib / `matplotlib-inline` version | Reinstall `pip install -e ".[notebooks]"` (pins `matplotlib>=3.10,<3.12` and `matplotlib-inline==0.2.2`) |

---

## 5. Docs versions, search and offline reading

- **Docs links:** use the [latest released course](https://autonomics-labs.github.io/arm-planning-is-not-magic/latest/). The selector offers the latest release per major version and development docs; the browser app at `/lite/` is shared.
- **Notebook missing from search:** since the v1.2.1 Zensical switch, notebooks are excluded from search so chapter explanations rank first. Open the notebook from its chapter or the navigation.
- **Reading offline:** download the course PDF from the [latest release](https://github.com/autonomics-labs/arm-planning-is-not-magic/releases/latest). Releases up to v1.4.x also have an offline site zip: serve the extracted folder with `python3 -m http.server`, as its `OFFLINE.txt` explains (pages opened straight from disk don't run the widgets or the search). From v1.5.0 there is no site zip.

## 6. Sandboxed grading and macOS CI

- **"Refusing to grade" / missing sandbox image:** `instructor/classroom.sh collect` needs `SANDBOX_IMAGE` (since v1.3.0); a maintainer's by-hand re-score of a challenge entry uses the same image (`python tools/sandbox.py --image ...`). Build the course image with `cd docker && docker compose build`, then set `SANDBOX_IMAGE=arm-planning-is-not-magic:latest`. Follow the [instructor kit](https://github.com/autonomics-labs/arm-planning-is-not-magic/blob/v1.4.0/instructor/README.md) or [leaderboard guide](Challenge-leaderboard). The explicit `--unsafe-host` escape runs code on your machine; use it only for code you trust.
- **macOS CI waits about 15 minutes and runs no steps:** GitHub may not have a hosted macOS runner available. This is a runner-assignment failure, not a test hang. Since v1.2.2, macOS runs in a separate advisory **CI (macOS)** workflow so capacity outages do not fail release CI. Actual test failures still appear there and need investigation.

## Still stuck?

Ask in **[Discussions → Q&A](https://github.com/autonomics-labs/arm-planning-is-not-magic/discussions/categories/q-a)** or **[open an issue](https://github.com/autonomics-labs/arm-planning-is-not-magic/issues/new/choose)** with:
1. The exact command you ran
2. The full terminal output
3. The output of:
   ```bash
   python -c "import sys, numpy; print(sys.version, numpy.__version__)"
   ```
   (plus `from planners import OMPL_AVAILABLE; print(OMPL_AVAILABLE)` if it involves planning).
