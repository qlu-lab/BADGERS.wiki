Here are some sample tests for user to get familiar with all the function of BADGERS. User needs to download the software before testing.

## Test1: marginal analysis with UK-biobank traits
This is the fundamental test for user to see whether BADGERS perform correctly in user's own computer. User can use the following command to see whether they can get the same result as file sample_output/test1/test1.csv

<pre>
python BADGERS.py \
--model_db_path UK_Biobank_Round2/weight_db \
--covariance UK_Biobank_Round2/cov \
--gwas_path UK_Biobank_Round2/GWAS.txt \
--snp_column MarkerName \
--effect_allele_column Effect_allele \
--non_effect_allele_column Non_Effect_allele \
--pvalue_column Pvalue \
--beta_column Beta \
--output_file test_result/test1.csv \
--db_name sample_input/test1.csv
</pre>

## Test2: multi-variate analysis with UK-biobank traits
This is the test for user to see whether user can use BADGERS to perform multi-variate analysis. User can use the following command to see whether they can get the same result as file sample_output/test2/test2.csv

<pre>
python BADGERS_mult.py \
--model_db_path UK_Biobank_Round2/weight_db \
--covariance UK_Biobank_Round2/cov \
--gwas_path UK_Biobank_Round2/GWAS.txt \
--snp_column MarkerName \
--effect_allele_column Effect_allele \
--non_effect_allele_column Non_Effect_allele \
--pvalue_column Pvalue \
--beta_column Beta \
--output_file test_result/test2.csv \
--db_name sample_input/test2.csv
</pre>

## Test3: create db files for traits
This is the test for user to see whether user can create the database file for later analysis. User can use the following command to see whether they can get the same result as files in folder sample_output/test3

<pre>
python BADGERS_db.py \
--input_file sample_input/test3/trait_name.txt \
--beta_path sample_input/test3/beta_input \
--db_path test_result/test3
</pre>

## Test4: create covariance files for traits
This is the test for user to see whether user can create covariance file for traits for later analysis. This step needs 1000 Genomic project phase 3 data. User can download these data through:
```
$ wget ftp://ftp.biostat.wisc.edu/pub/lu_group/BADGERS/1KG_phase3.tar.gz
$ tar xf 1KG_phase3.tar.gz
```
After getting these data, user can use the following command to see whether they can get the same result as files in folder /sample_output/test4

<pre>
python BADGERS_cov.py \
--input_file sample_input/test4/trait_name.txt \
--model_db_path sample_input/test4/db \
--input_folder 1KG_phase3 \
--covariance test_result/test4
</pre>

## Test5: marginal analysis with non-UK-biobank traits.
This is the test for user to see whether user can perform analysis with non-UK-biobank traits. User can use db file and covariance file generated in test3 and test4 for this test. User can use the following command to see whether they can get the same result as file /sample_output/test5/test5.csv

<pre>
python BADGERS.py \
--model_db_path test_result/test3 \
--covariance test_result/test4 \
--gwas_path UK_Biobank_Round2/GWAS.txt \
--snp_column MarkerName \
--effect_allele_column Effect_allele \
--non_effect_allele_column Non_Effect_allele \
--pvalue_column Pvalue \
--beta_column Beta \
--output_file test_result/test5.csv \
--db_name sample_input/test5/test5.csv
</pre>
