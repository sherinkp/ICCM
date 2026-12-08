# ICCM full process: 5-dataset vaccination experiments

Notebook: `5_datasets_ICCM_full_process.ipynb`. Data (SNAP, unmodified) is in `data/`:
CA-GrQc, soc-sign-bitcoinalpha, CollegeMsg, email-Eu-core, facebook_combined.

Only change from the original Colab notebook: data paths `/content/<file>` -> `data/<file>`.

## Quick start: one dataset per Linux computer

There are 5 datasets, so use up to 5 computers (more will sit idle: the elimination loop is
sequential within a dataset). Each job is single-threaded, so ONE machine with 5+ cores can also
run all five at once.

### 1. Get the repo onto each computer
```bash
git clone https://github.com/<USER>/<REPO>.git && cd <REPO>
```
(Private repo: use a token or SSH key. Or just unzip the zip on each machine.)

### 2. Set up Python (once per computer)
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```
On Debian/Ubuntu, if venv fails: `sudo apt install python3-venv`.
Conda alternative: `conda env create -f environment.yml && conda activate iccm`

### 3. Test drive (about 1 minute)
```bash
python split/test_drive.py
```
It checks packages, that Jupyter can execute a notebook, the data files, the per-dataset split,
loads each dataset, times one closeness iteration, and runs a few trials of the notebook's own
`sir_simulation`. It should end with `ALL CHECKS PASSED`. It also prints a rough time guide
(an upper bound, not a prediction).

### 4. Run ONE dataset per computer (use nohup so it survives closing the terminal)
| Computer | Command |
|---|---|
| 1 | `nohup python split/run_part.py CA-GrQc.txt > run.log 2>&1 &` |
| 2 | `nohup python split/run_part.py soc-sign-bitcoinalpha.csv > run.log 2>&1 &` |
| 3 | `nohup python split/run_part.py CollegeMsg.txt > run.log 2>&1 &` |
| 4 | `nohup python split/run_part.py email-Eu-core.txt > run.log 2>&1 &` |
| 5 | `nohup python split/run_part.py facebook_combined.txt > run.log 2>&1 &` |

Watch progress with `tail -f run.log` (the notebook only prints output when a cell finishes, so the
log can stay quiet for a long time). Check it is alive with `ps aux | grep run_part`.
One machine running all five: launch the five commands above in the same terminal,
with different log names (`run1.log` ... `run5.log`).

### 5. Collect results
Each machine produces, in `output/`:
`<dataset>.executed.ipynb` (all printed output and plots) and `<dataset>.executed.html`.
Copy them into one folder, e.g. `scp user@machine:~/<REPO>/output/* results/`.

## How the split works
`split/run_part.py` leaves the notebook code untouched. It writes a copy under `parts/` in which only
the hard-coded dataset lists (`files = [...]` and `datasets = {...}`) are narrowed to one dataset,
executes it with `jupyter nbconvert --execute` (no per-cell timeout), and exports HTML.
`python split/run_part.py --list` shows dataset names; add `--dry-run` to generate without running.

## Caveats
- **Run time is unknown.** The notebook recomputes closeness centrality after every node removal and
  repeats the whole elimination in cells 3, 5 and 18, so it can take many hours per dataset.
  The test drive prints an upper bound only.
- **Numbers differ slightly from a single full run.** Each simulation cell calls `random.seed(42)`
  once and then loops over datasets, so in a full run dataset 4's random draws follow those used for
  datasets 1-3. Split runs cannot reproduce that stream (statistically equivalent, not identical).
- **The cross-dataset figure (cell 19) shows one panel per part**, not all five together.
- If a machine is shut off mid-run, that dataset's run must restart from the beginning.

## Other ways to run
- Whole notebook on one machine:
  `jupyter nbconvert --to notebook --execute 5_datasets_ICCM_full_process.ipynb --output executed.ipynb --ExecutePreprocessor.timeout=-1`
- GitHub Actions (`.github/workflows/run-notebook.yml`, manual trigger): runners stop after 6 hours,
  so this will probably time out. Prefer your own machines.
- Colab: open the notebook from GitHub, then first run
  `!git clone https://github.com/<USER>/<REPO>.git` and `%cd <REPO>`.
