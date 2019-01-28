Q: Our PRS model has ~1 million SNPs in it. How much memory does BADGERS require to perform association analysis using such 
    a big model?

A: Based on the test we did on our local server at UW-Madison, BADGERS uses approximately 17 GB of memory to prepare files 
    for a PRS model with one million SNPs. If the number of SNPs is even bigger, the required memory increases accordingly 
    in a linear fashion. Of note, although we understand that it may be of interest not to apply a p-value cutoff when 
    developing PRS, it is still a common practice to LD-clump your GWAS summary statistics. This will substantially reduce 
    the number of SNPs and maintain reasonable predictive performance.
