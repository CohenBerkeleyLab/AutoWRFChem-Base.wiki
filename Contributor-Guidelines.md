# Contributor guidelines
Please read the following page if you intend to contribute to the code base.  While these are not strict rules, we would like to maintain a cohesive structure as best we can.

## Git style
* Commit messages should begin with a single line (< 80 characters if possible) summarizing the changes in that commit.
* The rest of the commit message should follow one of two formats:
    - Subsections NEW FILES, MODIFIED FILES, DELETED FILES, MOVED FILES as appropriate containing lists of individual files. Within NEW FILES, describe the overall purpose of each new file. Within MODIFIED FILES, describe the changes to each file. DELETED FILES and MOVED FILES can simply list the relevant files. This format is preferred if a large number of files have been modified.
    - When only a few files have been modified, a paragraph or list explaining the change in more detail than the summary line is acceptable.
* Try to keep each commit focused on one specific goal, as much as practical.

## Programmatical style
### General:
* Languages used in this repository are Python (2.x) and Bash. Programming in additional languages is discouraged.
* All features should be accessible by executing `autowrfchem_main` with various options. Any changes to those options *must* be documented in the help text in `autowrfchem_main`.
* Any interactive features must be able to occur through the command line. 
    - GUIs should be optional - if you include one, it must have a command line fallback.
    - GUIs must be able to be forwarded over X11.

### Bash:
* Bash scripts should, as much as possible, be backwards compatible with the older `sh` shell.  
    - This primarily includes:
        + Use of backticks instead of `$()` for command evaluation
        + Use of single bracket test alias `[ ]` rather than the newer `[[ ]]`  
    - However, modern Bash-isms such as the regular expression match can be used if no equivalent exists in the older shell.
* Bash scripts should try to avoid using utilities such as `date` or `realpath` which may be different versions or unavailable on some platforms.
* Bash variables should be lower case for regular variables, upper case for environmental variables.
* Care should be taken that any Bash script will function properly, no matter where it is called from.
    - Relative paths can break if the script is executed from different locations.
    - This can be addressed by switching to the directory of the script at the beginning using ``cd `dirname $0` ``. 

### Python:
* Python 2.x syntax should be used with the exception of `print`: the print function should be used instead (with `from __future__ import print_function`). This should simplify any future port to Python 3 somewhat.
* Do not use `from module import *`
