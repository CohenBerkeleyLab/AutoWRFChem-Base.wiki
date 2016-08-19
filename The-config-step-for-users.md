# The configuration step

This step is run from your top directory (the one containing the AutoWRFChem folder) with the command `./autowrfchem config`. This will do several things:

1. Set up your environmental variables. These will be placed in the `envvar_wrfchem.cfg` file in the AutoWRFChem folder, and that file will be sourced before each step to ensure the correct environmental variables are set.

2. Run the configuration scripts for WRF and WPS, with the proper environmental variables set.

3. Ask you to set the meteorology type and directory where the meteorology can be found.

4. Allow you to edit the namelists using an interactive Python program.

Each step is discussed in more detail below.

## Environmental variable setup

WRF and WRF-Chem use a number of environmental variables to determine how they should compile.  Normally, you have to set each of these either by adding them to a `.bashrc` file so that they are always defined in your shell, or by remembering to set them before you configure and compile WRF.  The list can get fairly long, as you have
- `EM_CORE/WRF_EM_CORE` and `NMM_CORE/WRF_NMM_CORE` which determine which meteorological dynamics core code WRF uses.
- `WRF_CHEM` which determines whether or not the chemistry code should be compiled.
- `WRF_KPP` which determines whether the kinetic pre-processor should be included in the chemistry code (this allows for more flexible customization of chemical mechanisms)
- `YACC` which needs to be set if the KPP is used to give the path to the "yet another compiler compiler" executable.
- `FLEX_LIB_DIR` which needs to be set if the KPP is used to give the path to the directory containing `libfl.a`, a library of lexical analysis functions used by the KPP.

The typical setup to 