If you followed the advise to have the temperature in your run title, you can extract it with code such as
```bash
 filename=$1
 temperature=${filename:0:4}
``` 
That assumes your filename are something like "0600C_xxx..." or so, temperature is in the first four digits. If not, adapt the 0 and the 4 in the substring command. Now you can enable and disable certain phases that come and go, e.g. during a phase transformation, and adapt lattice parameters from the template file (room temperature run) to make it easier for GSAS to converge:
```bash
  if [ $temperature -gt 600 ]; then
    for (( bank=1; bank<=$n_bank; bank++ )); do
      gsas_change_phase_flag $bank "n y y y n"
    done
    gsas_change_lattice 2 2.93 5.83 5.08
    gsas_change_lattice 4 3.25 5.19
 
    if [ $debug -ne 0 ]; then
      read -p "Disabled phase 1 for run at T>600C and changed lattice parameters"
    fi
  fi
```
The variable ```n_bank``` is the number of histograms in the refinement and needs to be set before. I usually add all possible phases in the template file and disable them if the don't occur in the first run. That way I can enable them when they occur. Of course this means that one should try this first without such conditional flags to see when a phase is actually present or not. I suggest to enable a phase a few runs before it is detected in a measurable amount and disable the phase that disappears a few runs after. Typically during a phase transition if the weight fractions plummet, they will not remain at a few percent, the phase will go. After seeing those few percents for a few runs, which most likely will be noise, the phase can be disabled. That depends of course on the experiment and the sample.

GSAS is smart enough that if phase dependent parameters, such as the lattice parameters or atomic positions, are refined with the phase disabled, it will report zero matrix elements but not diverge.
