Here are some sample test for user to get familiar with all the function of BADGERS

## Test1: marginal analysis with UK-biobank traits
This is the fundamental test for user to see whether user can use BADGERS successfully in his own computer. After downloading the software with database and covariance file for UK-biobank traits, user can use following command to see whether they can get the same result as file /sample_output/test1.csv

<pre>
python BADGERS.py \
--model_db_path /weight_db \
--covariance /cov \
--gwas_path /IGAP_Data_Complete.txt \
--snp_column MarkerName \
--effect_allele_column Effect_allele \
--non_effect_allele_column Non_Effect_allele \
--pvalue_column Pvalue \
--beta_column Beta \
--output_file /test_result/test1.csv \
--db_name /sample_output/test1.csv
</pre>
