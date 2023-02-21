# Instructions for Shift Takers
 NOTE: In the instructions below, the pound sign, `# `, denotes comments, 
 and the `$` denotes the user terminal command-line input

Please refer to the following useful link:
[https://hallcweb.jlab.org/wiki/images/2/27/Deut\_run\_lifecycle.pdf](https://hallcweb.jlab.org/wiki/images/2/27/Deut_run_lifecycle.pdf)

### General Instructions:
Go to the main `deut_online_replay` directory on the cdaq cluster: <br>

```sh
# Assuming you are on a desktop [hcdesk] machine in the Counting House, open a terminal and login to cdaql[1,2]
$ ssh cdaql1

# the following command will automatically setup the environment and take the used to the deuteron online analysis directory
$ go_analysis_deut
```

### How-TO: Access cdaq machines remotely:
If you want to access cdaq machines remotely to monitor online live data-taking, please follow the instructions below.
Before trying to access computers beyond the hall gateway, please make sure you have a 6-digit pin + MobilePASSS
(if not sure, please contact JLab IT to verify) 

```sh
# to access machine remotely
$ ssh -Y user@hallgw.jlab.org

# you will be prompted to enter your password (1st Authentication)
$ (user@hallgw.jlab.org) Password: personal 6-digit + MobilePASS pseudorandomly-generated 6-digit pin

# you will be prompted to enter Hall C cdaq machines password (2nd Authentication) --contact me for this password
$ [user@hallgw4]~%  ssh -Y cdaq@cdaql1
$ cdaq@cdaql1's password: 

```

### How-TO: Update standard.kinematics (**IMPORTANT!**):
For every kinematic change during the experiment (i.e., beam energy, target, spectrometer angle/momentum), it is 
crucial that the `DBASE/COIN/STD/standard.kinematics` file be updated accordingly before doing data analysis replay. 
The file has the following structure (as an example):

```sh
# Standard Kinematics File for Deuteron Spring-2023
#
# Loop 1: 10 cm Liquid Deuterium (LD2)
# Loop 2: 10 cm Liquid Hydrogen (LH2)
#
# Need to set htheta_lab to a NEGATIVE value
# Need to set ptheta_lab to a POSITIVE value
#
# TARGET MASS (amu) 
# 1H   gtargmass_amu = 1.00794
# 2H   gtargmass_amu = 2.014101
# Be9  gtargmass_amu = 9.012182 
# B10  gtargmass_amu = 10.0129370
# B11  gtargmass_amu = 11.009306
# 12C  gtargmass_amu = 12.0107
# Ca40 gtargmass_amu = 39.962590863
# Ca48 gtargmass_amu = 47.95252276
# Ti48 gtargmass_amu = 47.9479463
# Fe54 gtargmass_amu = 53.9396147
#
# for dummy runs, we want to analyze as if it were LH2 (or LD2), so keep the mass as is (either for 1H or 2H)
# 27Al gtargmass_amu = 26.98153  (Dummy target should be analyzed as 1H, since it is the background underneath)

# Carbon Hole Run
3242
gpbeam = 10.600
gtargmass_amu = 12.0107
htheta_lab = -37.2900
ptheta_lab = 12.200
hpcentral = 2.93814
ppcentral = 8.5342488
ppartmass = 0.0005109
hpartmass = 0.93827231

# H(e,e'p) Elastic Check
3243 - 999999
gpbeam = 10.600
gtargmass_amu = 1.00794
htheta_lab = -37.2900
ptheta_lab = 12.200
hpcentral = 2.93814
ppcentral = 8.5342488
ppartmass = 0.0005109
hpartmass = 0.93827231

# and so on . . .
```

For each kinematic change, the user must set the run range to be from the initial run to some large number, (i.e., 999999)
if the last run in the range has not yet been determined. Once the last run of the specified kinematic setting is set, 
copy/paste the entire block specifying the kinematics and change the run range, as well as update with the new kinematic setting.
It is also encouraged to put comments at the beginning of each block to indicate what type of study is being undertaken.

### HMS/SHMS 50k Replay:
To monitor the detector response in both spectrometers, a sample of 50,000 event
replay is done on the HMS and SHMS separately. This monitoring is done on the most recent on-going run and its purpose is to access the quality of the detectors and quickly determine whether there are any issues that might need to be resolved. 
The 50k replay can be done simultaneously, provided the user has multiple tabs opened on the terminal.

```sh
# execute 50k HMS replay script
$ ./run_coin_hms.sh

# execute 50k SHMS replay script
$ ./run_coin_shms.sh
```

The script will automatically replay the most recent on-going run for up to 50,000 events. However, if the user wants to replay a different run with a particular number of events:

```sh
# execute 50k HMS replay script for specific run
$ ./run_coin_hms.sh <run_number> <event_number>

# execute 50k SHMS replay script for specific run
$ ./run_coin_shms.sh <run_number> <event_number> 
```

There is an additional option which is used to set a run as a **golden run**, and that can simply be done via:

```sh
# execute 50k HMS replay script for specific run
$ ./run_coin_hms.sh <run_number> <event_number> set-golden

# execute 50k SHMS replay script for specific run
$ ./run_coin_shms.sh <run_number> <event_number> set-golden

# numerical example: ./run_coin_shms 3288 75000 set-golden
```
If the `set-golden` option is used, then it will make a copy of the output ROOTfile and rename it with the '_golden.root' suffix in the name. The first production run will need to be set as the **golden run** so that subsequent runs can be compared to the golden one. <br>

The purpose of the **golden run** is that it be used as a benchmark to compare the detector pedestal values of the golden run with the present run. That way, a monitoring of the pedestals can be done for each detector, and one can assess the stability of the pedestals.

After 	50k replay event finishes, an onlineGUI will appear with the monitorin plots, and once the user cycles through all the histograms (and click Exit GUI in red square) the data will be ouputted to the following directories:

* `ROOTfiles/(s)hms50k/` : raw (not analyzed) ROOTfiles with the leaf-branch information
* `REPORT_OUTPUT/(s)hms50k/` : general run information, i.e., kinematics, scaler counts/rates, efficiencies, live time, etc. 
* `HISTOGRAMS/(s)hms50k/PDF/` : same plots from the onlineGUI, but saved in .pdf format

### Deuteron Sample Replay:
If 50k replay monitoring is OK, (run will most likely still be on-going) analysis of a small sample can be done 
to get realistic estimates of the beam-on-target physics event rates, and extrapolate how long the data-taking should take.

```sh
# execute deuteron sample replay script
./run_deut_sample.sh <ana_cut> <run_number> <event_number>
```  

### Deuteron Full Production Replay:
The full production replay is similar to the sample replay, but now all events are replayed and many more variables will be
written to the output ROOTTree, making the process slower. Most importantly, the full replay REPORT information will be written to a .csv file automatically, where the user will be prompted to write a comment (or not) regarding any incident or observation regarding the run.

```sh
# execute deuteron full replay script
./run_deut_prod.sh <ana_cut> <run_number>
```
The `<ana_cut>` specifies the analysis type cut to be done and can be one of the following: <br>

* `<heep_singles>` : reserved for H(e,e') elastic singles (using ONLY SHMS singles trigger)
* `<heep_coin>`    : reserved for H(e,e'p) elastic coincidence runs (using SHMS+HMS coincidence trigger)
* `<deep>`         : reserved for d(e,e'p) deuteron break-up via direct proton knock-out

Each of these `<ana_cut>` arguments triggers very specific analysis/cuts to be done which can be modified via external input parameter files: `UTILS_DEUT/inp/set_basic_cuts_deut.inp` (changes are reserved for experts)

#### Technical Note on Deuteron Sample/Production Replays:
The Deuteron sample/production replays consist of multiple steps outlined as follows:

* `step1` raw data (.dat) file analyzed via Hall C (hcana) analyzer to generate .root file
  * during this stage, external calibration parameter / map files defined in the standard.database are read in by analyzer
  * raw output .root and .report files are placed under: <br>
    `ROOTfiles/sample/` or `ROOTfiles/prod/`  <br>
    `REPORT_OUTPUT/sample/` or `REPORT_OUTPUT/prod/` <br>

* `step2` The Deuteron analysis code, `baseAnalyzer.cpp(.h)` reads the `ROOTfile` and `REPORT_OUTPUT` and does the following: 
  * a full detailed analysis with proper `<ana_cut>`-dependent event-selection cuts
  * after full analysis replay, a report file will automatically be opened for evaluation by the shift crew
  * after shift crew closes report file, a .pdf file containing analysis plots will be opened for evaluation
  * the analyzed .root (histogram object) and .report (really a .txt file) files are placed under: <br>
    `DEUT_OUTPUT/ROOT/` <br>
    `DEUT_OUTPUT/REPORT/` <br>
    `DEUT_OUTPUT/PDF/` <br>

* `step3`(ONLY Production Replay) After a full analysis is completed and output written to the relevant directories, the 
information from `DEUT_OUTPUT/REPORT/` will be written to a .csv file, and the user will be prompted on-terminal to write a brief comment 
(or skip comment) relevant to the run in question. Then, the run information/user comment will be stored in a .csv file under: 
`UTILS_DEUT/runlist`, 
which the user may open to keep track of the runs being stored (but please **DO NOT** modify unless indicated otherwise)


### Setting up virtual environment for installing python modules (for experts)
Please refer to the following link:
[https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/)


### Installing python packages on cdaq (for experts)
```sh
# to install python packages on Hall C cdaq cluster, please use the following:
import sys
import subprocess
subprocess.check_call([sys.executable, '-m', 'pip', 'install', '--user', '<python_packages>'])

# where python packages, for example, can be: plotly_express, chart_studio, and any other exotic 
# python modules not commonly found installed in standard machines
```

### Permanently authenticating with git repositories (for experts)
This is useful, to automatically push a self-updating runlist to GitHub repository
so that it may be updated online and monitored live. In this particular example,
it this feature can be used to save the `deut-2023_runlist.csv`, link it to 
`cyero.github.io/deuteron_2023/`, run the `plot_live.py` code to update the `index.html` file, 
commit it, and push it to GitHub .io remotely so that the interactive live monitoring plots 
may be updated automatically each time a new run is added to the list