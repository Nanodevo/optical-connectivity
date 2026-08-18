# optical-connectivity

Engineering study of fiber-to-PIC connectivity for co-packaged optics:
coupling physics, Monte Carlo tolerancing, and assembly capability.

**Read the full illustrated study:**
https://nanodevo.github.io/reports/optical-connectivity.html
(architecture, the ion-exchange waveguide process, packaging and test
included there; this repository holds the reproducible quantitative
core.)

## What's inside

| Piece | What it does |
|---|---|
| `coupling_tolerances.py` | Gaussian-mode coupling loss under lateral/angular/gap misalignment (Marcuse, SMF-28-like parameters); 200k-sample Monte Carlo tolerance stack-up against a 0.5 dB insertion-loss budget; assembly yield expressed as process capability (Cpk); 8-channel fiber-array analysis showing roll amplification |

Headline numbers: baseline tolerances give 94.4% yield at Cpk 0.62;
tightening lateral sigma from 0.7 to 0.5 um (lateral drives 95% of the
loss variance) reaches 99.6% and Cpk 1.43. For the 8-fiber array at
127 um pitch, a 0.10 deg roll drops edge-channel yield to 92.2% and
all-eight-pass array yield to 85.9%.

## Run it

```bash
pip install numpy matplotlib pandas statsmodels \
    "git+https://github.com/Nanodevo/plasma-process-toolkit"
python coupling_tolerances.py        # or run cells in VS Code / Jupyter
```

The capability calculation reuses `plasmafab.spc` from my
[plasma-process-toolkit](https://github.com/Nanodevo/plasma-process-toolkit),
because a connector line is a process like any other.

All tolerance distributions are assumed and labeled as such; no
proprietary data.
