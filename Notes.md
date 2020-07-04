# Project release
There are two ways to install tabtools: via python module or via copy-pasting built scripts.

Some scripts are written in python and some are written in bash, make sure
1. CircleCI has both available as build artifacts
  * Copy bash scripts from "bin/" to "dist/", there is no build process.
  * "Build" python scripts: concatenate python source files using build shell script (python or bash are not available on alpine container used for the build).
2.  Make sure python package has both python scripts (source code is not "concatenated") and shell scripts (include via [scripts](https://docs.python.org/3/distutils/setupscript.html#installing-scripts) and entry_points)
  * [Python project packaging](https://packaging.python.org/tutorials/packaging-projects/) (use setuptools)
  * Scripts and entry points: https://python-packaging.readthedocs.io/en/latest/command-line-scripts.html


Test python scripts in development:
* The final version should be available via `pip install tabtools` (python3 -m pip install --user tabtools)
* Install package locally to your .env: `pip install -e .` ([Development mode](https://packaging.python.org/guides/distributing-packages-using-setuptools/#working-in-development-mode))
* Package project: `python setup.py sdist bdist_wheel` (see: [Packaging](https://packaging.python.org/guides/distributing-packages-using-setuptools/#packaging-your-project))

AWK:
* String multiplication in awk: https://stackoverflow.com/questions/37295695/how-to-use-printf-to-print-a-character-multiple-times#answer-37297195
* AWK format modifiers: https://www.gnu.org/software/gawk/manual/html_node/Format-Modifiers.html
* AWK built-in variables: https://www.gnu.org/software/gawk/manual/html_node/User_002dmodified.html
* stdout to multiple commands: https://unix.stackexchange.com/questions/28503/how-can-i-send-stdout-to-multiple-commands