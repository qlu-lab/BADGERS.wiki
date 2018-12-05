This page shows how to create covariance files for traits other than biobank traits

In order to do this, user needs to first have 1000 Genomic project phase 3 data. User can use following command to get these data:
```
$ wget ftp://ftp.biostat.wisc.edu/pub/lu_group/Projects/BADGERS/Data/1KG_phase3.tar.gz
$ tar xf 1KG_phase3.tar.gz
```
The code for generating covariance file would be:
<pre>
python BADGERS_cov.py \
--input_file trait_name.txt \
--model_db_path db \
--input_folder 1KG_phase3 \
--covariance covariance
</pre>
where:
- *input_file*:

    file containing name of all traits, like:
<pre>
  50_raw
  50_irnt
  20007_raw
  ...
</pre>
- *model_db_path*:

    path to the folder containing all db files for traits included in input_file

- *input_folder*:

    path to the folder containing 1kg genotype data (provided with folder name 1KG_phase3)

- *covariance*:

    path to the folder where generated covariance files will be saved

**Reminder**: input file and beta file should have same file name, if in input_file we have a trait with name 50_raw, then in db folder we should have a file with name 50_raw.db





