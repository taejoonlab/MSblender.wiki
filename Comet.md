* See http://comet-ms.sourceforge.net/ for more detail.

# Run comet for search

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

* See http://comet-ms.sourceforge.net/parameters/parameters_201901/ more details about each parameter. 

* Here's some differences I use in general. ('>' for original version, '<' for my revision)
```
> search_enzyme_number = 1               # Trypsin
< search_enzyme_number = 2               # Trypsin/P

> variable_mod02 = 0.0 X 0 3 -1 0 0 0.0
< variable_mod02 = 79.966331 STY 0 3 -1 0 0 97.976896---

> output_txtfile = 0                     # 0=no, 1=yes  write tab-delimited txt file
< output_txtfile = 1                     # 0=no, 1=yes  write tab-delimited txt file
```

# Run [[CruxPercolator]] after finishing comet runs (pep.xml is working as an input of percolator).
