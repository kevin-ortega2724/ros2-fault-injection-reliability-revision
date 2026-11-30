# Revision data and code — "Redundant Links Are Not Series Elements" (ROS 2 fault injection)

Version 1.1 adds the material produced during peer review to version 1.0.0 (original code, frozen protocols and raw data of the pilot and studies E1–E3, which are unchanged). It contains no manuscript text.

* Version 1.0.0 (original studies): Zenodo, https://doi.org/10.5281/zenodo.23857810, and GitHub, https://github.com/kevin-ortega2724/ros2-fault-injection-reliability.
* This repository holds only the revision material; the experiment code in `code/experiments_revision/` imports modules of version 1.0.0.

## Contents

* `data/results/` — exploratory revision studies run under a separate protocol frozen on 2026-11-29 (see `code/experiments_revision/PROTOCOL_REV.md` and `freeze_rev.json`):
  * `AUD_*.csv` — mechanism audit, six architectures plus the composite `d_dual`, n = 100 each. `logs/AUD_*/` holds one log per process with every message received (`R <monotonic time> <input> <sequence number> <accepted>`) and `events.csv` with every kill and restart of the injector.
  * `MM_*.csv` — independent failures at matched marginal rates; `CC40_*.csv` — common-cause factor 0.4; `HZ_*.csv` — 100 Hz source, p = 0.3; `REL_*.csv` — Reliable QoS, p = 0.3.
  * `latency.json` — restart-latency calibration during these studies; `run_rev.log` — task log with host memory and load.
  * Columns of the trial files: `t_obs` time to signal loss at the monitor, `t_logical` time to logical loss according to the injector tracker (empty = spurious loss), `t0` monotonic start time, `mem_avail_mb`, `swap_free_mb`, `load1` host state at the start of the trial.
* `data/results_cell/` — study E1b-R: three new production replicates; controller logs with absolute monotonic time, injector events, cell restarts and process states at incidents. `logs/<attempt>/` holds one log per process with every message received and every start (`S <monotonic time>`). The tables `results/j_incidentes.csv`, `j_emparejamientos.csv` (each pair of coexisting process instances and whether any message was received) and `j_recuperacion.csv` (each recovery: restart → signal at the monitor → controller resumption) are produced by `code/analysis/j_celda_rev.py`.
* `data/literature_search/` — OpenAlex query log, 972 candidate records with abstracts, screening script and output (Appendix C of the article).
* `code/experiments_revision/` — protocol, hashes, frozen predictions and the experiment code (requires ROS 2 Humble and version 1.0.0 of this record).
* `code/analysis/` — scripts that produce every new number of the revised article; `results/` — their output tables.

Random seeds are fixed in every script. Faults are emulated process crashes at accelerated rates; the data do not describe hardware failure rates.
