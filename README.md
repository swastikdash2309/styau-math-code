# Math 181 experiments

This is the code bundle for the experimental section of our Math 181 report. It contains the final experiment rows, the two displayed Iowa examples, and the scripts used to rebuild the tables and figures.

## Quick run

Python 3.11 was used for the final check.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python reproduce.py
```

The last command reruns the seeded attack, waveform, and prediction examples. It then writes seven figures, three tables, a summary, and a verification report to `results/`.

## Full rerun

The synthetic grids take longer than the quick run:

```bash
python reproduce.py --rerun-synthetic
```

The Iowa recordings are not stored in this repository. They are freely available from the University of Iowa Musical Instrument Samples site. To repeat the 72-note analysis from the source recordings:

```bash
python code/getdata.py
python reproduce.py --rerun-synthetic --rerun-real
```

`getdata.py` downloads the twelve official instrument archives, keeps the exact notes listed in `data/notes.csv`, converts them to WAV without resampling, and records the archive links and hashes in `raw/receipt.json`.

## What each file does

- `code/model.py` fits the coefficient model and reconstructs frames.
- `code/experiments.py` runs the synthetic tests and seeded examples.
- `code/real.py` processes the 72 Iowa recordings.
- `code/report.py` makes the three result tables and summary.
- `code/plots.py` makes the seven grayscale figures.
- `code/verify.py` checks inputs, outputs, values, style, and hashes.
- `data/` contains the final measurement rows and the exact Iowa note list.

The checked-in CSV files are experiment outputs, not hand-entered table values. They let the normal reproduction command finish without downloading several hundred megabytes of audio. Use the full rerun commands above when the source-level Iowa analysis is needed.

## Checks

Run this after reproduction:

```bash
python code/verify.py
```

The GitHub Actions workflow runs the same command on every push.
