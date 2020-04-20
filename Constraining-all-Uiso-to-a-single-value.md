The weight fraction of a phase depends on the Uiso parameter of the atoms for that phase. If the Uisos "run away", this can lead to bogus phase fractions besides the bogus Uisos. Especially for weaker phases, forcing all Uiso in a refinement to be the same can prevent that. Of course it is more accurate to have them each independently, but with this approach one avoids totally bogus values. The command to constrain all Uisos of all atoms for several phases with gsaslanguage is
```bash
gsas_constrain_atom multi "1 UISO 1:99 1" "2 UISO 1:99 1" "3 UISO 1:99 1" "4 UISO 1:99 1" "5 UISO 1:99 1" "6 UISO 1:99 1" "7 UISO 1:99 1"  "8 UISO 1:99 1"   "9 UISO 1:99 1"  
```
GSAS supports up to 9 phases with 99 atoms each. This command will constrain them all together. If less than 9 phases are defined or phases have less than 99 atoms, GSAS is clever enough to ignore the extra phases or atoms. Of course this works only if all atoms have the same value to begin with, otherwise this command will just keep the ratios the same. To set all atoms of all phases to the same value, use
```bash
  for (( phase=1; phase<=$n_phase; phase++ )); do
    gsas_change_atom $phase 1:99 UISO 0.01
  done
  if [ $debug -ne 0 ]; then
    read -p "after constraining atoms..."
  fi
```
Again GSAS will only set those atoms to 0.01 that exist, if a phase has less than 99 atoms, it will be applied only to those. The variable ```n_phase``` needs to be set to the number of phases, either during reading the phases or with the gsaslanguage command
```bash
  let n_phase=`gsas_get_number_of_phases`
```
