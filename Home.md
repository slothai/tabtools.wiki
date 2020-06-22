# Introduction
This project provides a set of tools for delimited data manipulation in command line. Each tool heavily relies on the input data header and extracts column names and types from it. The high level functionality is implemented in python3 but the actual processing is delegated to command line utils such as `sort`, `join` and `awk`.

There are no dependencies for the project as it is build on top of common shell tools. In fact, to use it, you can just copy-paste files from `dist` to your local bin folder.

### Why?
The main reason is convenience: most of the command line tools are great but they are referring columns by index instead of name which makes it difficult to maintain scripts. Originally, this project just helped to "replace" column names by column numbers based on the header. Then it became something closer to "SQL in command line": based on command line parameters it generates `awk` program and executes it on the input file. No database or intermediate files required. Also, with awk comes the speed of execution.



##### Notes about CircleCI
- How to run it locally: https://github.com/CircleCI-Public/circleci-cli/issues/212
- CircleCI 2.1 config overview (with orbs): https://discuss.circleci.com/t/circleci-2-1-config-overview/26057
- Storing build artifacts: https://circleci.com/docs/2.0/artifacts/

##### Helpful bash Text Processing Commands
https://www.tldp.org/LDP/abs/html/textproc.html