Constraints are some of the most powerful tools in Rietveld refinement. For example, the UZr2 phase in the U-Zr system has two sites that can have different site occupation with uranium and Zr atoms. If there are 1/3 of the 2d site filled with U atoms (2/3 of all U atoms) and the rest of the U atoms on 1a (the remaining 1/3 of all U atoms), it's called the omega phase. If 1/2 of the 2d sites are occupied by U, leaving no U atoms for the 1a site, it's called the delta phase. GSAS can find what the site occupation is because the diffraction pattern is sensitive to this. The site for the Wyckoff positon 1a has a multiplicity of 1, the 2d site has multiplicity 2. For a phase file that looks like this
```bash
CRS1    PNAM  UZr2                                                              
CRS1   NATOM    4                                                               
CRS1  ABC     5.028000  5.028000  3.090000    N    0                            
CRS1  ANGLES   90.0000   90.0000  120.0000                                      
CRS1  AT  1A  ZR        0.333333  0.666667  0.500000  0.600000M1         2 000  
CRS1  AT  1B  0.000317                                                    I     
CRS1  AT  2A  U         0.333333  0.666667  0.500000  0.400000M2         2 000  
CRS1  AT  2B  0.000317                                                    I     
CRS1  AT  3A  ZR        0.000000  0.000000  0.000000  0.800000Zr         1 000  
CRS1  AT  3B  0.000317                                                    I     
CRS1  AT  4A  U         0.000000  0.000000  0.000000  0.200000U          1 000  
CRS1  AT  4B  0.000317                                                    I     
CRS1  CELVOL         67.652                                                     
CRS1  SG SYM  P6/mmm                
```
to constrain the atoms to keep an overall stoichiometry of UZr2 would look like this

```bash
  # both 1a and 2d sites are forced to be 1 in total (no voids)
  # uranium atoms on site 1a and 2d are constrained accommodating the multiplicity
  gsas_constrain_atom multi "1 FRAC 1 -1" "1 FRAC 2 1" "1 FRAC 3 2" "1 FRAC 4 -2" 
  # set the SOFs starting values to x_U_2a=5/12 between x_U_2a=0.33333=1/3=4/12 (omega) and x_U_2a=0.5=1/2=6/12 (delta)
  gsas_change_atom 1 1 FRAC 0.583333
  gsas_change_atom 1 2 FRAC 0.416666
  gsas_change_atom 1 3 FRAC 0.833333
  gsas_change_atom 1 4 FRAC 0.166666
``` 
The ```gsas_change_atom``` lines initialize the site occupation factors at a value that fulfills the UZr2 stoichiometry and is between the delta and omega configurations to avoid any bias.