This page represent how to create covariance files for traits other than biobank traits

The code for generating covariance files would be:
<pre>
--python BADGERS_cov.py
--input_file /trait_name.txt
--model_db_path /db
--input_folder /1KG_phase3
--covariance /covariance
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

    folder containing all db files for traits included in input_file

- *input_folder*:

    folder containing 1kg genotype data (provided with folder name 1KG_phase3)

- *covariance*:

    location where generated covariance file will be saved

**Reminder**: input file and beta file should have same name, if in input_file we have a trait with name 50_raw, then in db folder we should have a file with name 50_raw.db





