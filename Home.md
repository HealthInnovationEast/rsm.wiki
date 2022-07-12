The wiki is used for user documentation purposes to mitigate the need for releases when adding clarification to documentation.

## Walkthrough

Assumes use case is Windows with running commands in vscode terminal using bash (from git install).

1. Download and install the most recent [tag][rsm-tags]:

   ```bash
   $ export TAG=2022.07.01 # update as required
   $ curl -sSL https://github.com/cynapse-ccri/rsm/archive/refs/tags/$TAG.tar.gz | tar zx
   $ cd rsm-$TAG
   $ python -m venv .venv
   $ . .venv/Scripts/activate
   $ pip install .[mysql]
   ```

1. Create a configuration file and add your Database connection details

   ```bash
   $ rsm template-config > my_config.yaml
   $ code my_config.yaml
   # edit the last 4 lines if you want to use `rsm to-db`
   ```

1. Validate the Excel input file, simplest to put file into current directory:

   ```bash
   $ rsm validate-xlsx -c my_config.yaml -i PATH_TO.xlsx
   # evaluate any issues, may require additional assistance
   ```
   
   **_Do not continue until issues are resolved, downstream steps will re-validate and fail if not._**

1. Convert or write directly to the DB (requires VPN to be active)

   ```bash
   # generate CSV for manual import to DB
   $ rsm to-csv -c my_config.yaml -i PATH_TO.xlsx -o last_month.csv
       ### OR ###
   # generate the csv file, AND send data directly to db
   $ rsm to-db -c my_config.yaml -i PATH_TO.xlsx -o last_month.csv
   ```

<!-- refs -->
[rsm-tags]: https://github.com/cynapse-ccri/rsm/tags
