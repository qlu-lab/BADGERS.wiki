This page presents how to create db files for traits other than biobank traits

## Step 1: modify input file format
In order to create database file, the input summary stats file should hold following columns:
<pre>
rsid       cho weight   ref_allele eff_allele
rs7523690  1   0.312477 A          C
rs28569249 1   0.491725 G          A
</pre>
## Step2: create database files
The code for generating database files would be:
<pre>
python BADGERS_db.py \
--input_file trait_name.txt \
--beta_path beta \
--db_path db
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
- *beta_path*:

    path to the folder containing all summary stats files for traits included in trait_name.txt

- *db_path*:

    path to the folder where generated db file will be saved

**Reminder**: input file and beta file should have same file name, if in input_file we have a trait with name 50_raw, then in beta_path folder we should have a file with name 50_raw.txt





