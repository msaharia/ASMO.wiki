# Data flow
* `pbs.sh` calls `/glade/u/home/manab/fcast/ASMO/summa/summa_ASMO.py`
* `summa_ASMO.py` calls `ASMO.optimization` routine in `/glade/u/home/manab/fcast/ASMO/src/ASMO.py`
    * This creates (params*10, params) size of Ninit. E.g., for 7 parameters, it will be (70,7)
    * Xinit creates the initial lattice of (70, 7) size using `GoodLatticePointsDesign (sampling.glp`
* Calls `model.evaluate` in `summa.py`
    * 


# Full-run
* Switch to `summa2` branch.
* `qsub pbs.sh` for submitting the run

# Parameters
* aquiferBaseflowExp        |     ABFETEMP |       1.0000 |      10.0000
* aquiferBaseflowRate       |     ABFRTEMP |       0.0000 |       0.1000
* winterSAI                 |     WLAITEMP |       0.0100 |       3.0000
* summerLAI                 |     SLAITEMP |       0.0100 |      10.0000
* k_soil                    |    KSOILTEMP |       1.d-07 |     100.d-07
* specificStorage           |       SSTEMP |       1.d-05 |       1.d-07
* canopyWettingFactor       |      CWFTEMP |       0.0000 |       1.0000




# Notes
* `summa_ASMO.py` is the main wrapper script
* `summa_ASMO.py` calls `summa.py` 
* `summa.py` calls the `run_HHDW1_summa_parallel.csh` and `run_HHDW1_routing.csh`

