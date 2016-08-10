# Welcome to the AutoWRFChem wiki!

The goal of the AutoWRFChem project is to automate running the Weather Research Forecasting Chemistry (WRF-Chem) model using what we consider the most common set of inputs for real cases

## For users
This repository contains the base code used to automate WRF-Chem. It does not include WRF-Chem itself or the various utilities needed to prepare the emissions and meteorology. The emissions and meteorology utilities can be downloaded automatically as separate repositories, which is the recommended method as this code expects a certain directory structure and relies on some custom versions of the utilities. You can then supply your own version of WRF-Chem (and WPS if necessary). 

For more information on how to use this program, see the Getting Started (Users) page.

## For contributors
If you have an idea to improve this program, we welcome your input!  Feel free to involve us in the discussion - see the Contact page for how to reach us.  When you are ready to begin development, please create a fork for your group and send us a pull request when you believe the code is functioning properly.

Before getting too deep in the development, please read the Contributor Guidelines.

Below is more documentation on each section:
* Configuration (WRF, WPS, namelists)
* Compilation
* Input preparation
* Run