When a series of runs is analyzed and e.g. time or a number of neutron pulses is used, it can happen that the source fails or operates at smaller flux than usually. Those files can be useless and should be filtered out. If the total number of counts is stored in the GSAS data file, like is the case at LANSCE, one can use the following block to catch those and avoid a failed refinement:
```bash
  # check for a weak run (T0s delivered, but too few neutrons to make a useful diffraction pattern)
  grep IntegratedAreaBank2 $1.gda | awk '{ printf "%10.4f > 50\n", $2  }' | sed "s/\r//" > temp.txt
  echo "Checking for <`cat temp.txt`> counts in $1.gda"
  if [ `bc < temp.txt` -eq 0 ]; then
    # there is NOT enough data to process this runs
    echo "$1.gda does NOT have enough counts for a meaningful refinement."
    echo "Skipping this run."
    if [ $debug -ne 0 ]; then
      read -p "Before skip..."
    fi
    exit
  fi
  if [ $debug -ne 0 ]; then
    read -p "After check of integrated counts..."
  fi
```
This assumes that the first parameter used when calling the script where this code is in, ```$1```, is the filename of the GSAS data file. This works for the LANSCE diffraction files created by smartsbin, which have lines such as
```bash
#IntegratedAreaBank1:   1.710882e+002
#IntegratedAreaBank2:   6.589304e+002
#IntegratedAreaBank3:   6.925836e+002
#IntegratedAreaBank4:   3.334813e+002
#IntegratedAreaBank5:   5.831526e+002
```
For your data format not from LANSCE that will of course vary (or you may not even have that in your data file) and you may have to adapt the awk and sed command. 
