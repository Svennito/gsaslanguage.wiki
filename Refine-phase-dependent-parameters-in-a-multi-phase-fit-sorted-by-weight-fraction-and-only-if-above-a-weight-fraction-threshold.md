A guiding principle of a Rietveld refinement strategy could be to refine the parameters in a sequence that refines the parameter next which contributes most to the difference curve. In a refinement with multiple phases where the lattice parameters are roughly right and the phase scales were refined, the following code will fit the lattice parameters in order of the highest phase fraction to the lowest phase fraction:
```bash
  rm sort.txt
  for (( phase=1; phase<=$n_phase; phase++ )); do
    wtfrac=`gsas_get_current_wtfrac $phase`
    echo "Weight fraction for phase <$phase> is <$wtfrac>"
    echo "$wtfrac $phase" >> sort.txt
  done  
  sort -r sort.txt > sorted.txt
  if [ $debug -ne 0 ]; then
    read -p "Weight fractions before lattice parameter fit"
  fi

  #   for (( phase=1; phase<=$n_phase; phase++ )); do
  for phase in `cat sorted.txt | awk '{ print $2 }'`; do
    wtfrac=`gsas_get_current_wtfrac $phase`
    echo "$wtfrac>$wtfrac_thresh_lattice">temp.txt
    if [ `bc < temp.txt` -eq 0 ]; then
      # weight fraction is NOT greater than 0.1
      echo "Weight fraction of phase $phase is $wtfrac, too small to refine lattice parameter..."
    else
      gsas_vary_lattice $phase y 
      gsas_refine 10 #noplot
      gsas_refine 10 #noplot
    fi
    if [ $debug -ne 0 ]; then
      read -p "wait after lattice phase $phase"
    fi
  done
```
The first block prints the weight fractions on the console and into a file. My scripts tend to have a debug flag that I can set to 1 (wait when something worthy to inspect happens) or 0 (keep going when everything works). That is used in the ```if ``` blocks with the ```$debug``` variable. The bash ```sort``` command is used to sort the weight fractions. The second block reads that file and does the lattice parameter refinement for each phase. It also uses the ```bc``` calculator to compare the weight fraction of a phase against a threshold that I can set previously. Only when the weight fraction of the phase is greater than the threshold will the refinement of the lattice parameters occur.

You can do the same for atomic positions, Uisos, peak width parameters etc.