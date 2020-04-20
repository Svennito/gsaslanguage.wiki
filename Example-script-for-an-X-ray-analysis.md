This script is an example on how to have a reasonably flexible analysis of X-ray data with the phases to be included given as parameters (the EXP files with the phases) after the RAW data file as the first parameter. The "usage" help lines assume this script is saved as "gsas_analyze_xray". While specific to X-rays, it provides hopefully a useful example on how to write scripts, including conditional refinements depending on weight fractions of phases, to automate GSAS analysis for other instruments. For example, to adapt this to a multi-bank instrument, one should just have to change the ```n_bank``` value and add more ```gsas_add_histogram``` lines with the proper parameters for bank to read and probably a different instrument parameter file than good ol' inst_xry.prm. Setting ```debug``` to 1 will pause after most steps so the user can see if everything works - or not...

Enjoy!

```bash
#!/bin/bash
let n_bank=1
let debug=0

#
# script for analysis of X-ray data, following fluoroapatite example in GSAS manual
#
# The more phases there are, the more "noise" is generated and these thresholds have to be higher/more conservative
#
wtfrac_thresh_lattice="0.05"
wtfrac_thresh_uiso="0.25"
wtfrac_thresh_sigma="0.25"

echo -e "\n\n\n\nCalled: $0 $1 $2 $3 $4 $5 $6 $7 $8"

if [ "$1" == "" ];then
  echo "Please call with data file and phases to be analyzed, e.g."
  echo ""
  echo "./gsas_analyze_xray SRM640c_2h_04SS__SiSRM640c1_4deg.RAW Si.exp Cu.exp"
  echo ""
  echo "Modify gsas_add_histogram line in this script for instrument parameter"
  echo "other than inst_xry.prm and different d-spacing range"
  exit
fi

echo "Thresholds for refinement of"
echo "- lattice parameters is <$wtfrac_thresh_lattice>."
echo "- Uisos/atom positions is <$wtfrac_thresh_uiso>."
echo "- peak widht parameters is <$wtfrac_thresh_sigma>."
if [ $debug -ne 0 ]; then
  read -p "Thresholds..."
fi

# do we have at least one phase?
if [ "$2" == "" ];then
  echo "Please call with data file and phases to be analyzed, e.g."
  echo ""
  echo "./gsas_analyze_xray SRM640c_2h_04SS__SiSRM640c1_4deg.RAW Si.exp Cu.exp"
  echo ""
  echo "Modify gsas_add_histogram line in this script for instrument parameter"
  echo "other than inst_xry.prm and different d-spacing range"
  exit
fi

gsas_initialize $1 "$1"

gsas_read_phase $2 1
let n_phase=1

if [ "$3" != "" ];then
  gsas_read_phase $3 1
  let n_phase=2
fi

if [ "$4" != "" ];then
  gsas_read_phase $4 1
  let n_phase=3
fi

if [ "$5" != "" ];then
  gsas_read_phase $5 1
  let n_phase=4
fi

if [ "$6" != "" ];then
  gsas_read_phase $6 1
  let n_phase=5
fi

if [ "$7" != "" ];then
  gsas_read_phase $7 1
  let n_phase=6
fi

if [ "$8" != "" ];then
  echo "Script is not prepared for 7 phases! Please modify script!"
  exit
fi

if [ $debug -ne 0 ]; then
  read -p "after reading $n_phase phases..."
fi

gsas_add_histogram $1 inst_xry.prm 1 0.4 4.0
  
if [ $debug -ne 0 ]; then
  read -p "after histograms..."
fi

# change to better default Uiso
for (( phase=1; phase<=$n_phase; phase++ )); do
  gsas_change_atom $phase 1:99 UISO 0.01
done
if [ $debug -ne 0 ]; then
  read -p "after changing atoms..."
fi

gsas_refine 5 #noplot
if [ $debug -ne 0 ]; then
  read -p "after initial refinement"
fi

# change profile cut-off from 1% to 0.1%
for (( phase=1; phase<=$n_phase; phase++ )); do
  gsas_change_profile_cutoff 1 $phase 0.1
done

for (( bank=1; bank<=$n_bank; bank++ )); do
  gsas_change_background $bank 5 3
  gsas_vary_background $bank y 
done
gsas_refine 5 #noplot
if [ $debug -ne 0 ]; then
  read -p "after background"
fi

for (( phase=2; phase<=$n_phase; phase++ )); do
  gsas_constrain_phase $phase
  gsas_vary_phase $phase y 
done
gsas_refine 20 #noplot
if [ $debug -ne 0 ]; then
  read -p "After phase scales"
fi

if [ $n_phase -gt 1 ]; then
  for (( phase=1; phase<=$n_phase; phase++ )); do
    wtfrac=`gsas_get_current_wtfrac $phase`
    echo "$wtfrac>$wtfrac_thresh_lattice">temp.txt
    if [ `bc < temp.txt` -eq 0 ]; then
      # weight fraction is NOT greater than 0.1
      echo "Weight fraction of phase $phase is $wtfrac, threshold is <$wtfrac_thresh_lattice>, too small to refine lattice parameter..."
    else
      gsas_vary_lattice $phase y
      gsas_refine 20 #noplot
      echo "Weight fraction of phase $phase is $wtfrac, refined lattice parameter..."
    fi
    if [ $debug -ne 0 ]; then
      read -p "wait after lattice phase $phase"
    fi
  done
else
  # single phase fit
  gsas_vary_lattice 1 y
  gsas_refine 20 #noplot
fi
if [ $debug -ne 0 ]; then
  read -p "wait after lattice parameters"
fi

# vary profile parameters GU, GP, GW
# if [ $n_phase -gt 1 ]; then
#   for (( phase=1; phase<=$n_phase; phase++ )); do
#     wtfrac=`gsas_get_current_wtfrac $phase`
#     echo "$wtfrac>$wtfrac_thresh_sigma">temp.txt
#     if [ `bc < temp.txt` -eq 0 ]; then
#       # weight fraction is NOT greater than 0.1
#       echo "Weight fraction of phase $phase is $wtfrac, threshold is <$wtfrac_thresh_sigma>, too small to refine lattice parameter..."
#     else
#       gsas_vary_UVW 1 $phase "n n y" 9 
#       gsas_refine 40 #noplot
#       gsas_vary_UVW 1 $phase "n y y" 9
#       gsas_refine 40 #noplot
#       gsas_vary_UVW 1 $phase "y y y" 9
#       gsas_refine 40 #noplot
#       echo "Weight fraction of phase $phase is $wtfrac, refined GU, GV, GW..."
#     fi
#     if [ $debug -ne 0 ]; then
#       read -p "wait after Gu, GV, GW phase $phase"
#     fi
#   done
# else
#   gsas_vary_UVW 1 1 "n n y" 9
#   gsas_refine 40 #noplot 
#   gsas_vary_UVW 1 1 "n y y" 9
#   gsas_refine 40 #noplot
#   gsas_vary_UVW 1 1 "y y y" 9
#   gsas_refine 40 #noplot
# fi
# if [ $debug -ne 0 ]; then
#   read -p "wait after GU, GV, GW"
# fi

# vary profile parameters LX, LY, shft
if [ $n_phase -gt 1 ]; then
  for (( phase=1; phase<=$n_phase; phase++ )); do
    wtfrac=`gsas_get_current_wtfrac $phase`
    echo "$wtfrac>$wtfrac_thresh_sigma">temp.txt
    if [ `bc < temp.txt` -eq 0 ]; then
      # weight fraction is NOT greater than 0.1
      echo "Weight fraction of phase $phase is $wtfrac, threshold is <$wtfrac_thresh_sigma>, too small to refine lattice parameter..."
    else
      gsas_vary_LX_LY_trns 1 $phase "y y n" 9
      if [ $phase -eq 1 ]; then
	# fit shift only for first phase
	gsas_vary_asym_shft_GP 1 $phase "n y n" 9 
      fi
      gsas_refine 40 #noplot
      echo "Weight fraction of phase $phase is $wtfrac, refined LX, LY, shft..."
    fi
    if [ $debug -ne 0 ]; then
      read -p "wait after LX, LY, shft phase $phase"
    fi
  done
else
  gsas_vary_LX_LY_trns 1 1 "y y n" 9
  gsas_vary_asym_shft_GP 1 1 "n y n" 9 
  gsas_refine 40 #noplot
fi
if [ $debug -ne 0 ]; then
  read -p "wait after LX, LY, shft "
fi

# vary profile parameter asym
if [ $n_phase -gt 1 ]; then
  for (( phase=1; phase<=$n_phase; phase++ )); do
    wtfrac=`gsas_get_current_wtfrac $phase`
    echo "$wtfrac>$wtfrac_thresh_sigma">temp.txt
    if [ `bc < temp.txt` -eq 0 ]; then
      # weight fraction is NOT greater than 0.1
      echo "Weight fraction of phase $phase is $wtfrac, threshold is <$wtfrac_thresh_sigma>, too small to refine lattice parameter..."
    else
      gsas_vary_LX_LY_trns 1 $phase "y y n" 9
      if [ $phase -eq 1 ]; then
	gsas_vary_asym_shft_GP 1 $phase "y y n" 9 
      else
	gsas_vary_asym_shft_GP 1 $phase "y n n" 9 
      fi
      gsas_refine 40 #noplot
      echo "Weight fraction of phase $phase is $wtfrac, refined asym, LX, LY, shft..."
    fi
    if [ $debug -ne 0 ]; then
      read -p "wait after asym phase $phase"
    fi
  done
else
  gsas_vary_LX_LY_trns 1 1 "y y n" 9
  gsas_vary_asym_shft_GP 1 1 "y y n" 9 
  gsas_refine 40 #noplot
fi
if [ $debug -ne 0 ]; then
  read -p "wait after asym profile parameter"
fi

# # vary profile parameter stec, ptec
# if [ $n_phase -gt 1 ]; then
#   for (( phase=1; phase<=$n_phase; phase++ )); do
#     wtfrac=`gsas_get_current_wtfrac $phase`
#     echo "$wtfrac>$wtfrac_thresh_sigma">temp.txt
#     if [ `bc < temp.txt` -eq 0 ]; then
#       # weight fraction is NOT greater than 0.1
#       echo "Weight fraction of phase $phase is $wtfrac, threshold is <$wtfrac_thresh_sigma>, too small to refine lattice parameter..."
#     else
#       gsas_vary_stec_ptec_sfec 1 1 "y y n" 9
#       gsas_refine 40 #noplot
#       echo "Weight fraction of phase $phase is $wtfrac, refined stec, ptec..."
#     fi
#     if [ $debug -ne 0 ]; then
#       read -p "wait after stec, ptec phase $phase"
#     fi
#   done
# else
#   gsas_vary_stec_ptec_sfec 1 1 "y y n" 9
#   gsas_refine 40 #noplot
# fi
# if [ $debug -ne 0 ]; then
#   read -p "wait after stec, ptec "
# fi


if [ $n_phase -gt 1 ]; then
  for (( phase=1; phase<=$n_phase; phase++ )); do
    wtfrac=`gsas_get_current_wtfrac $phase`
    echo "$wtfrac>$wtfrac_thresh_uiso">temp.txt
    if [ `bc < temp.txt` -eq 0 ]; then
      # weight fraction is NOT greater than 0.1
      echo "Weight fraction of phase $phase is $wtfrac, threshold is <$wtfrac_thresh_uiso>, too small to refine Uiso and positions..."
    else
      gsas_vary_atom $phase 1:99 u 9
      gsas_vary_atom $phase 1:99 x 9
      gsas_refine 60 #noplot	
      echo "Weight fraction of phase $phase is $wtfrac, refined Uiso and atom positions..."
    fi
    if [ $debug -ne 0 ]; then
      read -p "After UIsos and atomic position phase $phase"
    fi
  done
else
  gsas_vary_atom $phase 1:99 u 9
  gsas_vary_atom $phase 1:99 x 9
  gsas_refine 60 #noplot	
fi
if [ $debug -ne 0 ]; then
  read -p "After UIsos and atomic position"
fi

gsas_refine 40


# output bond lengths for phases for which atom positions were refined.
# for (( phase=1; phase<=$n_phase; phase++ )); do
#   wtfrac=`gsas_get_current_wtfrac $phase`
#   echo "$wtfrac>$wtfrac_thresh_uiso">temp.txt
#   if [ `bc < temp.txt` -eq 0 ]; then
#     echo "Weight fraction of phase $phase is $wtfrac, too small to compute bond lengths..."
#   else
#     echo "Weight fraction of phase $phase is $wtfrac, computing bond lengths..."
#     gsas_calc_bond_length $phase
#   fi
# done  

gsas_done

```