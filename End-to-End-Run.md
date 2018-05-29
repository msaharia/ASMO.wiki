# Data flow
* `pbs.sh` calls `/glade/u/home/manab/fcast/ASMO/summa/summa_ASMO.py`
* `summa_ASMO.py` calls `ASMO.optimization` routine in `/glade/u/home/manab/fcast/ASMO/src/ASMO.py`
    * This creates (params*10, params) size of Ninit. E.g., for 7 parameters, it will be (70,7)
    * Xinit creates the initial lattice of (70, 7) size using `GoodLatticePointsDesign (sampling.glp`


# Full-run
* Switch to `summa2` branch.
* `qsub pbs.sh` for submitting the run



# Notes
* `summa_ASMO.py` is the main wrapper script
* `summa_ASMO.py` calls `summa.py` 
* `summa.py` calls the `run_HHDW1_summa_parallel.csh` and `run_HHDW1_routing.csh`

