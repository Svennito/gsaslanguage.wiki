When working with a series of runs, like during a parametric study, typically a template run, like the room temperature run in heating experiment, is analyzed first and then used as a template. When fitting one of the subsequent runs, it's typically a good idea to only vary background and histogram scale parameters first. Here is the code to fix all phase dependent parameters in most cases (you may have more, then you have to add lines):
```bash

  let n_phase=`gsas_get_number_of_phases`

  # fix all parameters
  for (( phase=1; phase<=$n_phase; phase++ )); do
    gsas_vary_lattice $phase n
    gsas_vary_phase $phase n 
    for (( bank=1; bank<=$n_bank; bank++ )); do
      gsas_vary_sigma1 $bank $phase n
    done
    gsas_vary_atom $phase 1:99 -u
    gsas_vary_atom $phase 1:99 -x
    gsas_vary_atom $phase 1:99 -f
  done
```  
The variable ```n_bank``` needs to be set before, that's the number of histograms in the fit. You know that from your first run, like the room temperature run or so.