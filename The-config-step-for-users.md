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

The typical setup to run WRF-Chem is to use the ARW core (`EM_CORE=1`, `WRF_EM_CORE=1`, `NMM_CORE=0`, and `WRF_NMM_CORE=0`) and of course `WRF_CHEM=1` to turn on the chemistry code.

AutoWRFChem takes a conservative approach to setting these environmental variables. It requires that `EM_CORE`, `WRF_EM_CORE`, `NMM_CORE`, `WRF_NMM_CORE`, and `WRF_CHEM` be set correctly. If they are already set in your shell, then AutoWRFChem will check if they are correct. If not, it will alert you to this fact and stop configuration.  If you wish to override this check and allow it to use the correct values for these variables, you can add the `override` option to your call to `autowrfchem config`:

`./autowrfchem config override`

The program is configured this way to ensure that the correct environmental variables are used, but that you are aware of any difference between that and your existing setup.

The remaining three (`WRF_KPP`, `YACC`, and `FLEX_LIB_DIR`) are more involved. It will ask if you wish to use the KPP, and if so, both set `WRF_KPP=1` and check existing values for `YACC` and `FLEX_LIB_DIR`. If they are not already set in your shell, it will try to find the `yacc` executable and the location of `libfl.a`. As long as it finds both, it will set the `YACC` and `FLEX_LIB_DIR` variables appropriately. If not, you will need to still set these in your shell.

If these are present in your shell, it will check their validity. `YACC` must contain the path to a valid file (though it does not test that it is in fact `yacc`). `FLEX_LIB_DIR` must point to a directory containing `libfl.a`. As with the first set of environmental variables, passing the `override` flag will use the usual method of automatically finding `yacc` and `libfl.a` whether or not you already have these variables set.


## WRF and WPS configuration
The `configure` scripts in `WRFV3` and `WPS` are also called.  You will still need to select the proper architecture for each. Note that it is *strongly recommended* that you choose one of the *dmpar* options for WRF, as WRF-Chem really needs to have a distributed memory architecture.

For WPS, it is usually fine to select a serial option. In most cases, you will also want to choose a *NO_GRIB2* option.

## Meteorology type and directory
After configuring WRF and WPS, it will ask you to choose a meteorology type (NARR, or North American Regional Reanalysis is the only option currently) and give the directory where the raw met data is located.  The prepinput step uses the meteorology type to link the proper variable table for WPS, and the directory to link the raw met files to the WPS directory for WPS to read.


## Edit namelists