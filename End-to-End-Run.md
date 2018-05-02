# Full-run
* Switch to `summa2` branch.
* `qsub pbs.sh` for submitting the run

# Notes
* `summa_ASMO.py` is the main wrapper script
* `summa_ASMO.py` calls `summa.py` 
* `summa.py` calls the `run_HHDW1_summa_parallel.csh` and `run_HHDW1_routing.csh`
