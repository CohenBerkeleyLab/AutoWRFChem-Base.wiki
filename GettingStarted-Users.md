# Getting Started for Users
This page will describe how to use the AutoWRFChem program. If you are interested in contributing, see the [[Contributor Guidelines|Contributor-Guidelines]] and Getting Started (Contributors).

**Note:** the instructions on this page are focused on the stand-alone version of AutoWRFChem. If you are using it as a submodule in a fully integrated WRF-Chem repository, you should check that repository's wiki for more specific instructions.  We actually recommend using one of those, since *everything* will be ready to use; if you use just the core code, you'll have to ensure your version of WRF-Chem is compatible with NEI 2011.

## Quickstart
Just want to run WRF-Chem? Let's go.

1. Clone this repo with `git clone https://github.com/CohenBerkeleyLab/AutoWRFChem-Base.git BUILD`
2. `cd` into BUILD, then run `./RUNME` to clone WPS, NEI, MEGAN and MOZBC. You'll need to choose which version of WPS to use. That should match the WRF version you intend to use.
3. Obtain WRF-Chem from [NCAR](http://www2.mmm.ucar.edu/wrf/users/download/get_source.html); place the WRFV3 folder in the same directory as BUILD.
4. Obtain meteorology data for the time period you want; place it in a central location you can remember. (Currently only North American Regional Reanalysis met data is supported by AutoWRFChem.)
5. Obtain NEI 2011 data (from ftp://aftp.fsl.noaa.gov/) and place it in a "2011" folder within the NEI directory. 
6. Obtain MEGAN data from [here](http://www.acom.ucar.edu/wrf-chem/download.shtml) and place it inside a "data" folder within the MEGAN directory.
7. Obtain a MOZART file covering the time and domain (plus about 10 degrees padding on each side) you wish to run  from [here](http://www.acom.ucar.edu/wrf-chem/download.shtml) and place it in a "data" folder within the "MOZBC" directory.
8. From the directory containing the BUILD, WRFV3, WPS, etc. directories, run `./autowrfchem config` and follow the prompts.
9. From the same place, run or submit as a job `./autowrfchem compile`.  Verify that it completed with exit code 0.
0. From the same place, run or submit as a job `./autowrfchem prepinpt`. Verify that "met_em" files, "wrfchemi_00z_d01", "wrfchemi_12z_d01", and "wrfbiochemi_d01" are present in WRFV3/run, and that the chemical species in "wrfinput_d01" are non-zero.
1. From the same place, submit your run job with the command `./autowrfchem run --ntasks=xx`, replacing `xx` with the number of threads available to WRF.

## More detailed instructions
If you are looking for more in-depth information on each component, see the following pages.
* [[The AutoWRFChem-Base repo and RUNME|Base Repo and RUNME]]
* WRF-Chem and adapting it for NEI 2011
* Expected directory structure
    - Obtaining data
* The config step
    - Python namelist management program
* The compilation step
* The prepinpt step
* The run step

## Extending AutoWRFChem
We have done our best to make it possible for you to extend AutoWRFChem to cover your use cases.
* Adding new WPS versions
* Adding new chemistry option sets