Here are some sample test for user to get familiar with all the function of BADGERS

## Test1: marginal analysis with UK-biobank traits
This is the fundamental test for user to see whether user can use BADGERS successfully in his own computer. After downloading the software with database and covariance file for UK-biobank traits, user can use following command to see whether they can get the same result as file /sample_output/test1.csv

<pre>
python BADGERS.py \
--model_db_path /50_trait_filter_db \
--covariance /z/Comp/lu_group/Members/dyan/MetaXcan-master/software/data/UKbiobank_updated/cov \
--gwas_path /z/Comp/lu_group/GWAS/AD/Data/epad_subtypes_cc_gwas_meta_results/epad_lan_cc_metal_results.txt.gz \
--snp_column SNP \
--effect_allele_column Allele1 \
--non_effect_allele_column Allele2 \
--pvalue_column Pvalue \
--beta_column Effect \
--output_file /z/Comp/lu_group/Members/dyan/MetaXcan-master/software/data/UKbiobank_updated/endophenotype_filter/epad_lan_cc_metal_results.csv \
--db_name /z/Comp/lu_group/Members/dyan/MetaXcan-master/software/data/UKbiobank_updated/UKbiobank_48sig_inputlist.csv &
