You can list many options by running unimport --help

```bash
usage: unimport [-h] [-c PATH] [--include include] [--exclude exclude]
                [--include-star-import] [--show-error] [-d] [-r | -p]
                [--check] [-v]
                [sources [sources ...]]

A linter, formatter for finding and removing unused import statements.

positional arguments:
  sources               files and folders to find the unused imports.

optional arguments:
  -h, --help            show this help message and exit
  -c PATH, --config PATH
                        read configuration from PATH.
  --include include     file include pattern.
  --exclude exclude     file exclude pattern.
  --include-star-import
                        Include star imports during scanning and refactor.
  --show-error          Show or don't show errors captured during static
                        analysis.
  -d, --diff            Prints a diff of all the changes unimport would make
                        to a file.
  -r, --remove          remove unused imports automatically.
  -p, --permission      Refactor permission after see diff.
  --check               Prints which file the unused imports are in.
  -v, --version         Prints version of unimport

Get rid of all unused imports 🥳
```