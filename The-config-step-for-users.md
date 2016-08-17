# The configuration step

This step is run from your top directory (the one containing the AutoWRFChem folder) with the command `./autowrfchem config`. This will do several things:

1. Set up your environmental variables. These will be placed in the `envvar_wrfchem.cfg` file in the AutoWRFChem folder, and that file will be sourced before each step to ensure the correct environmental variables are set.