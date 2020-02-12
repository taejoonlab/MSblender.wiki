# Run comet search.

See search/run-comet-search.sh

```bash
COMET_EXE="$HOME/src/comet/comet.2019014.linux.exe"

## Change this variable if you want to use your own params.
PARAM="comet.params"

## Path for the database, with decoy
DB="$HOME/MS/db/XENLA_XenBase20190115_prot.combined.fa"

## Extension of your raw file: mzXML, mzML, etc
RAW_TYPE="mzXML"

DBNAME=$(basename $DB)
DBNAME=${DBNAME/.fasta/}
DBNAME=${DBNAME/.fa/}

for RAW in $(ls ../mzXML/*$RAW_TYPE)
do
  OUT=$(basename $RAW)
  OUT=$PWD"/"${OUT/.$RAW_TYPE/}"."$DBNAME".comet"
  time $COMET_EXE -P$PARAM -N$OUT -D$DB $RAW
done
```

# comet.param
* You can create the default 'comet.param' by running 
```bash
$ comet -p
```
* Here's some differences I use in general:
< search_enzyme_number = 2               # choose from list at end of this params file
> search_enzyme_number = 1               # choose from list at end of this params file

< variable_mod02 = 79.966331 STY 0 3 -1 0 0 97.976896---
> variable_mod02 = 0.0 X 0 3 -1 0 0 0.0

< output_sqtfile = 1                     # 0=no, 1=yes  write sqt file
< output_txtfile = 1                     # 0=no, 1=yes  write tab-delimited txt file
< output_percolatorfile = 1              # 0=no, 1=yes  write Percolator tab-delimited input file

> output_sqtfile = 0                     # 0=no, 1=yes  write sqt file
> output_txtfile = 0                     # 0=no, 1=yes  write tab-delimited txt file
> output_percolatorfile = 0              # 0=no, 1=yes  write Percolator tab-delimited input file
