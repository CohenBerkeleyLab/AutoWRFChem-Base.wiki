# AutoWRFChem-Base repository and RUNME 

The AutoWRFChem-Base repository only contains the necessary Bash and Python scripts to automate running WRF-Chem; it does not directly contain any component of WRF-Chem or the necessary utilities to prepare emissions or meteorology data. 

However, because it does rely both on a specific directory structure and a modified version of the NEI "emiss" utility, we provide a script, RUNME, that will clone WPS, the NEI emiss utility, the MEGAN model, and the MOZBC utility in the proper locations. 

Running this script should be the first thing you do after you clone this repository. Note that it will create the folders WPS, NEI, MEGAN, and MOZBC in the same directory as the AutoWRFChem-Base folder, so make sure those folders do not already exist. It is a good idea to put the AutoWRFChem-Base repo in a folder dedicated to all the various utilities WRF requires.

To execute the RUNME script, change into the AutoWRFChem-Base direction an execute `./RUNME`