# Full-run
* Switch to `summa2` branch.
* `qsub pbs.sh` for submitting the run

# Parameters
aquiferBaseflowRate ABFRTEMP   0.0      0.1.  
aquiferScaleFactor ASFTEMP    0.1      100.0
summerLAI  SLAITEMP   0.01     10.0
KSoil KSOILTEMP  0.0000001 0.00001
Field Capacity FCTEMP     0.0      1.0
Soil Storage SSTEMP     0.00001 0.0000001
canopyWettingFactor CWFTEMP    0.0      1.0


# Notes
* `summa_ASMO.py` is the main wrapper script
* `summa_ASMO.py` calls `summa.py` 
* `summa.py` calls the `run_HHDW1_summa_parallel.csh` and `run_HHDW1_routing.csh`

