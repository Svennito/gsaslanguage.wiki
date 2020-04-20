For a series of runs, typically the first run (e.g. room temperature for a heating experiment, unloaded for a loading experiment etc.) is analyzed. That run can then be used as a template after "calibration" parameters such as the DIFCs or absorption are fixed that should remain constant for the subsequent runs. The code to copy a file and replace the references to the data from the first run is
```bash
  # process subsequent runs by copying the first run over
  echo "Copying EXP file from $first_run"

  gsas_copy_expfile $first_run $1 "$1"
  echo "Copying from run $first_run EXP file..."
  gsas_replace_histogram $first_run.gda $1.gda
```
This assume that the variable ```first run``` contains the filename of the first run and the first parameter of the script where this code is in was the filename of the current data file. 