How to create covariance file for traits

This page represent how to create covariance files for traits other than biobank traits

The code for generating database files would be:
<pre>
--python BADGERS_db.py
--input_file /trait_name.txt
--model_db_path /db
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
- *beta_path*:

    folder containing all db files for traits included in input_file

- *db_path*:

    location where generated covariance file will be saved

*Reminder*: input file and beta file should have same name, if in input_file we have a trait with name 50_raw, then in beta_path folder we should have a file with name 50_raw.txt





