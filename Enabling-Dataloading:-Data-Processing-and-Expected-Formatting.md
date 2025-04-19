Alright let's start with the obvious... *I don't like SNPs. They're coarse, and rough, and irritating and they get everywhere* (but, here we are...). By the time we’re done, it's entirely possible you may develop your own complicated relationship with SNPs, but with some due diligence and adherence to the outlined standards, this section will help you escape the problems they can (often surreptitiously) induce.

To enable dataloading (and thus training and inference) with VADEr, there are certain file expectations and standards to which must be adhered. Here we provide a detailed breakdown of all file and formatting expectations along with reasoning for these expectations when relevant. We’ll also walk you through how these components are passed to VADEr and the roles they play in the dataloading process, so you'll have everything needed to properly prepare your data for VADEr. 

Let's begin.

## What Do I Need?

Let's start with the obvious. To conduct training with VADEr there three key pieces of information one must have on hand:
 1) **Genotypes** spanning `n` number of independent datasets (with `n`≥ 1). File formats can include VCFs or PLINK2 binary file format, though for ease of guaranteeing data quality and consistency outlined in the subsequent subsection, we recommend the latter format. It is strongly recommended that all genotypes have undergone quality control procedures for GWAS/PRS (e.g., see [here](https://www.nature.com/articles/s41596-020-0353-1#Sec4). 
 2) Corresponding **phenotype** information for the disease/condition for which you are investigating (for at least the subset of `n` datasets for which TRAINING and VALIDATION will be assessed). 
 3) **Summary statistics** for feature selection
   - These can be either dataset independent summary statistics (such as from a large GWAS meta-analysis), or summary statistics computed on your defined TRAINING set. 
   - To prevent overfitting attributable to feature selection, we highly recommend the former (i.e., using independent summary statistics) if available, unless your training set size ≥ the number of individuals used for the largest reported GWAS for which summary statistics are available.   
   
## Guaranteeing Feature (Variant) Indexing and Alignment Across All Datasets:

Okay, I can keep this section short. For however many genotyped datasets you might have (comprising the basis of your TRAINING, VALIDATION, and TEST sets), it is ESSENTIAL that all variants selected/designated/employed as your feature set for training and inference are consistently defined (i.e., all variants are indexed consistently for maximal recovery, and variant representations refer to/count the same alleles across all datasets). 

Manually guaranteeing feature indexing and alignment across both your summary statistics and all `n` genotype datasets of interest is a herculean task, capable of overwhelming even the most proficient genomics Jedi. Fortunately, the dark side has a solution and there's a (SNP lord) tool for that: [GRIEVOUS](https://github.com/jvtalwar/GRIEVOUS).

After guaranteeing feature consistency with [GRIEVOUS](https://github.com/jvtalwar/GRIEVOUS) (across your summary statistics and all genotyped datasets - **including your TEST set**), you can proceed to file conversion, converting given genotype file formats to the expected VADEr format (feathers).

## Creating Genotype Records: From VCFs/PLINK(2) Files to Feathers

### Defining The Feature Set:

After enacting feature consistency, it is up to you to define a candidate feature set (or a set of candidate features). For example, you might, as we did, employ clumping and (p-value) thresholding to define a range of candidate feature sets on which to assess model performance.  

If defining a set of candidate features (e.g., clumping + thresholding across a range of p-values), for which the intersection of any given candidate feature set `A` under investigation with the largest candidate feature set `B` always returns (or equals) `A` then one can use `B` (i.e., the largest candidate feature set) for feather file generation. If this is not the case, then feather files will need to be generated for each candidate feature set. 

Finally, before proceeding to feather formulation, it is important to be cognizant of your hardware memory limits (both CPU and GPU) when selecting candidate feature sets (i.e., if select too many features, you may be unable to load features into memory and/or train VADEr).

### Formulating Feathers:

To support efficient dataloading and rapid access during training and inference, genotypes are passed to VADEr in the feather file format. Specifically, genotypes are converted from their VCF/PLINK(2) binary file format to feather files, either at the **composite-level** (i.e., a single feather file containing at least all TRAIN AND VALIDATION individuals; TEST set individuals can also be concatenated here, though for memory efficiency we highly recommend employing a separate feather) or **individual-level**, with directories for each desired dataset partition (e.g, TRAIN, VAL, TEST) containing individual feather files, one for each individual in the dataset.

Okay well how do we go about constructing these feathers? Well one way would be to pass our candidate feature set PLINK2 as an [extract]https://www.cog-genomics.org/plink/2.0/filter#variant) set, and if relevant (such as for TRAIN/VAL partitions) a subset of individual IDs as a [keep](https://www.cog-genomics.org/plink/2.0/filter#sample) file to generate [raw](https://www.cog-genomics.org/plink/2.0/data#export) files, which return the 0/1/2 feature encoding. Then with allele counts/representations in hand we can easily construct either composite or individual feathers by stacking these raw files across chromosomes and individuals.

A comprehensive example for converting [GRIEVOUS](https://github.com/jvtalwar/GRIEVOUS) `realign`-ed binary files to feather formats can be found in our preprocessing here.

#### Important Considerations:

While  

    



- z-score

