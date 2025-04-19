Alright let's start with the obvious... *I don't like SNPs. They're coarse, and rough, and irritating and they get everywhere* (but, here we are...). By the time we’re done, it's entirely possible you may develop your own complicated relationship with SNPs, but with some due diligence and adherence to the outlined standards, this section will help you escape the problems they can (often surreptitiously) induce.

To enable dataloading (and thus training and inference) with VADEr, there are certain file expectations and standards to which must be adhered. Here we provide a detailed breakdown of all file and formatting expectations along with reasoning for these expectations when relevant. We’ll also walk you through how these components are passed to VADEr and the roles they play in the dataloading process, so you'll have everything needed to properly prepare your data for VADEr. 

Let's begin.

## What Do I Need?

Let's start with the obvious. To conduct training with VADEr there three key pieces of information one must have on hand:
 1) **Genotypes** spanning `n` number of independent datasets (with `n`≥ 1). File formats can include VCFs or PLINK2 binary file format, though for ease of guaranteeing data quality and consistency outlined in the subsequent subsection, we recommend the latter format.
 2) Corresponding **phenotype** information for the disease/condition for which you are investigating (for at least the subset of `n` datasets for which TRAINING and VALIDATION will be assessed). 
 3) **Summary statistics** for feature selection
   - These can be either dataset independent summary statistics (such as from a large GWAS meta-analysis), or summary statistics computed on your defined TRAINING set. 
   - To prevent overfitting attributable to feature selection, we highly recommend the former (i.e., using independent summary statistics) if available, unless your training set size ≥ the number of individuals used for the largest reported GWAS for which summary statistics are available.   
   
## Guaranteeing Feature (Variant) Indexing and Alignment Across All Datasets:

Okay, I can keep this section short. For however many genotyped datasets you might have



