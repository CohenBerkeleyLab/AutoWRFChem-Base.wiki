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
Finally, you will be given the opportunity to edit the WRF and WPS namelists.  This is done through a Python program that acts as an interface between you and the namelists.  This provides two advantages over editing the namelists manually:

1. Options that need to be synchronized between the WRF and WPS namelists are automatically synchronized

2. Groups of settings that should be changed together (particularly those affected by the choice of meteorology and chemistry) are modified through a single option, making it more convenient and less error prone.

There are several components to this program; we will describe each one below.  

This program is opened as the final step of the `config` step, but can be called at any time without doing all of the configuration with `./autowrfchem config namelist`.

### How namelists are stored
One important concept to understand is how this program stores the namelists. When told to save the namelist, it will always write the options to the `namelist.input` and `namelist.wps` files in the same directory as itself (`AutoWRFChem/CONFIG`).  These will be linked to the necessary directories to be read by WRF, WPS, and the NEI emiss program.  However, this program can also write what is called a "pickle," which is a way that Python can save variables and objects to be read later. Normally, both the written namelist files and the pickle file will have the same settings; however, if you wish to temporarily modify the namelists, this program will save the written namelist files but *not* the pickle file. The pickle file can then be loaded later to restore the previous settings. There is no way to load the temporary changes at present.

### Loading namelists
When the Python program launches, you are given several options for which namelists to load. 

1. **Load the template namelists:** these are files with the proper settings for a simple chemistry run using NEI and MEGAN emissions with MOZBC boundary conditions.  You can then modify them to fit your domain.

2. **Load a WPS domain:** The first time this Python program is run, it will create the folder `DOMAINS` in the same folder as itself (`AutoWRFChem/CONFIG`). The intended behavior is that you will place WPS namelists in this folder. When you choose "Load a WPS domain," it will then list the files in this folder. Choose one, and it will use that as the basis for the domain, and load the template WRF namelist, making sure to synchronize the domain options.

3. **Load and pair of WRF/WPS namelists:** Similarly to the `DOMAINS` folder, a `NAMELISTS` folder is created the first time this program is run. Here, both WRF and WPS namelists can be stored, either manually, or by choosing the appropriate option when saving the namelists. You can load any combination of a WPS and WRF namelist. This is useful to switch between set ups.

4. **Modify the current namelists:** This loads the last *permanent* namelists created. That means that it loads the pickle file, rather than reading the written namelists. As discussed in **How namelists are stored**, you can only load permanent namelist file changes, not temporary ones.

### Editing the namelists
In general, the options here fall into three categories:

1. **Special options** (start/end date, domain, meteorology, chemistry): these are options that need special handling, either because the must be synchronized between the WRF and WPS namelists (start/end date and domain) or a single choice affects multiple namelist items (meteorology/chemistry). Additionally, setting the start/end date will automatically edit the run time in the WRF namelist (no more counting days on your fingers).

2. **Other options** (WRF and WPS): This is where the remaining options can be set. For either namelist, you first choose the namelist section, and then the option to edit. There is no input validation here, although it will automatically add single quotes if needed to match whether the existing value had single quotes.  Some of the options managed by the first group of menus cannot be set through these menus (especially those relating to time period and domain).

3. **Utilities**: These are pretty self-explanatory and also somewhat varied.
    - *Check NEI compatibility* will ensure that the namelist options will work the the NEI emiss program, as it is very picky about how the domains are defined.
    - *Select MOZBC file* will allow you to choose which MOZBC input file will be used for the boundary conditions. The program will automatically bring up this menu if you change the domain or time period. Note that this *requires* that there be a `MOZBC` folder as a sibling to the `AutoWRFChem` folder and that that folder contain the directory `data` (either as a link or real folder) that contains the MOZBC files.
    - *Display WRF/WPS options* will allow you to print the current options for either a single namelist section or all sections.