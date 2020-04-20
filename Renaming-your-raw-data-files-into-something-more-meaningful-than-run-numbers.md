# Preparation of the raw data file
As always, save all the runs belonging to an experiment in a single folder. It's a good idea to name the filenames of the raw data files, e.g. the gda files, in a better way than just run numbers. If you collected data of a sample during heating and cooling, something like

```bash
UP_0600C_003.gda
```

tells you immediately that this is the run taken during heating at 600C and it's the first of several runs at that temperature (you did catch the kinetics while holding, good job...). To rename a lot of runs, let's assume your instrument recorded the temperature in the run title. On HIPPO, that would look something like

```bash
Run# 64133; Adi, YH1.92, T=100C 
```
To create a bash script that renames all your runs, issue

```bash
grep "Run#" *.gda > titles.csv
```

on the command line. That will list all run titles, identified by the string "Run#", in a file called titles.csv. Open that file in Excel or LibreOffice Calc, it should read because we added the extension .csv:

```bash
soffice titles.csv
```
The spreadsheet program should ask for import options. If you choose " " (a space) as a separator, you already should get a bunch of columns with the run number separated, the sample title, the "T=..." string and so on. You should see something like this

```bash
64130.gda:Run# 64130; Adi, YH1.92, T=RT                                                   
64131.gda:Run# 64131; Adi, YH1.92, T=100C T=100 deg C                                     
64132.gda:Run# 64132; Adi, YH1.92, T=100C T=100 deg C                                     
64133.gda:Run# 64133; Adi, YH1.92, T=100C T=100 deg C                                     
64134.gda:Run# 64134; Adi, YH1.92, T=100C T=100 deg C                                     
64135.gda:Run# 64135; Adi, YH1.92, T=100C T=100 deg C                                     
64136.gda:Run# 64136; Adi, YH1.92, T=100C T=100 deg C                                     
64137.gda:Run# 64137; Adi, YH1.92, T=100C T=100 deg C                                     
64138.gda:Run# 64138; Adi, YH1.92, T=100C T=100 deg C                                     
64139.gda:Run# 64139; Adi, YH1.92, T=200C T=200 deg C                                     
64140.gda:Run# 64140; Adi, YH1.92, T=200C T=200 deg C                                     
64141.gda:Run# 64141; Adi, YH1.92, T=200C T=200 deg C                                     
64142.gda:Run# 64142; Adi, YH1.92, T=200C T=200 deg C                                     
...
```
If you have multiple runs at a temperature dwell point, use something like
```bash
=IF(G2=G1,K1+1,1)
```
where the G column has the temperatures. That will enumerate your runs at constant T. Now you can use the formulas in the spreadsheet program to make copy commands:

```bash
=CONCATENATE("cp ",MID(A2,1,9)," UP_",MID(G2,3,3),"C_00",TEXT(K2,"#"),".gda")
```
The commands are slightly different between LibreOffice Calc and Excel, this is for LibreOffice Calc. The result would be a single column with lines like

```bash
cp 64131.gda UP_100C_001.gda
cp 64132.gda UP_100C_002.gda
cp 64133.gda UP_100C_003.gda
cp 64134.gda UP_100C_004.gda
cp 64135.gda UP_100C_005.gda
cp 64136.gda UP_100C_006.gda
cp 64137.gda UP_100C_007.gda
cp 64138.gda UP_100C_008.gda
cp 64139.gda UP_200C_001.gda
cp 64140.gda UP_200C_002.gda
cp 64141.gda UP_200C_003.gda
cp 64142.gda UP_200C_004.gda
cp 64143.gda UP_200C_005.gda
cp 64144.gda UP_200C_006.gda
cp 64145.gda UP_200C_007.gda
cp 64146.gda UP_200C_008.gda
cp 64147.gda UP_200C_009.gda
cp 64148.gda UP_250C_001.gda
...
```
Paste that column into a new file, either in your spreadsheet program or paste it into a text editor. Save it as something like "rename.sh" and run it. Then move the files with the run numbers into a different folder, you won't need them anymore.

Once this is done and you created a master script that analyses all of the runs, you can use code such as
```bash
  filename=$1
  temperature=${filename:0:4}
  prepost=${filename:5:3}
  
  if [ "$prepost"=="pos" ]; then
    let run=`echo "${filename:10:3}" | bc`
  else
    let run=`echo "${filename:9:3}" | bc`
  fi
  
  echo "Working with <$n_phase> phases at temperature <$temperature>C, prepost: <$prepost>, run: <$run>..."
  if [ $debug -ne 0 ]; then
    read -p "After copying..."
  fi
```
to separate out the filename (given as the first parameter of the analysis script). In this case the filenames look like "0600_pre_001.gda" etc. so slightly different than the previous example. The ```$debug``` variable let's you check if your logic works.