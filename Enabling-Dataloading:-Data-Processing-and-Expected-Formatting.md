Alright let's start with the obvious... *I don't like SNPs. They're coarse, and rough, and irritating and they get everywhere* (but, here we are...). By the time we’re done, it's entirely possible you may develop your own complicated relationship with SNPs, but with some due diligence and adherence to the outlined standards and recommendations, this section will help you escape the problems they can (often surreptitiously) induce.

To enable dataloading (and thus training and inference) with VADEr, there are certain file expectations and standards to which must be adhered. Here we provide a detailed breakdown of all file and formatting expectations along with reasoning for these expectations when relevant. We’ll also walk you through how these components are passed to VADEr and the roles they play in the dataloading process, so you'll have everything needed to properly prepare your data for VADEr. 

Let's begin.

## What Do I Need?

Let's start with the obvious. To conduct training with VADEr there three key pieces of information one must have on hand:
 1) **Genotypes** spanning `n` number of independent datasets (with `n`≥ 1). File formats can include VCFs or PLINK2 binary file format, though for ease of guaranteeing data quality and consistency outlined in the subsequent subsection, we recommend the latter format. It is strongly recommended that all genotypes have undergone quality control procedures for GWAS/PRS (e.g., see [here](https://www.nature.com/articles/s41596-020-0353-1#Sec4)). 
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

If defining a set of candidate features (e.g., clumping + thresholding across a range of p-values), for which the intersection of any given candidate feature set `A` under investigation with the largest candidate feature set `B` always returns (or equals) `A` then one can use `B` (i.e., the largest candidate feature set) for feather file generation. If this is not the case, then feather files will need to be generated for each candidate feature set. Note that wherever your feature set is defined, come training and inference time, you can also provide (in the same directory) a file named [**InvalidSNPs.txt**](https://github.com/jvtalwar/DARTH_VADEr/wiki/CONFIG%E2%80%90uring-VADEr#dataset), for which you can include any features in your defined feature set for which you would like to omit (such as those constant in the training set or those missing in certain subset of individuals within a dataset). 

Finally, before proceeding to feather formulation, it is important to be cognizant of your hardware memory limits (both CPU and GPU) when selecting candidate feature sets (i.e., if select too many features, you may be unable to load features into memory and/or train VADEr).

You can find feature set examples (and the set of features investigated in our paper) [here](https://github.com/jvtalwar/DARTH_VADEr/tree/main/Data/Feature_Sets). 

### Formulating Feathers:

To support efficient dataloading and rapid access during training and inference, genotypes are passed to VADEr in the feather file format. Specifically, genotypes are converted from their VCF/PLINK(2) binary file format to feather files, either at the **composite-level** (i.e., a single feather file containing at least all TRAIN AND VALIDATION individuals; TEST set individuals can also be concatenated here, though for memory efficiency we highly recommend employing a separate feather) or **individual-level**, with directories for each desired dataset partition (e.g, TRAIN, VAL, TEST) containing individual feather files, one for each individual in the dataset.

Okay well how do we go about constructing these feathers? Well one way would be to pass our candidate feature set PLINK2 as an [extract](https://www.cog-genomics.org/plink/2.0/filter#variant) set, and if relevant (such as for TRAIN/VAL partitions) a subset of individual IDs as a [keep](https://www.cog-genomics.org/plink/2.0/filter#sample) file to generate [raw](https://www.cog-genomics.org/plink/2.0/data#export) files, which return the 0/1/2 feature encoding. Then with allele counts/representations in hand we can easily construct either composite or individual feathers by stacking these raw files across chromosomes and individuals.

A comprehensive example for converting [GRIEVOUS](https://github.com/jvtalwar/GRIEVOUS) `realign`-ed binary files to feather formats can be found in our preprocessing [here](https://github.com/jvtalwar/DARTH_VADEr/tree/main/Preprocessing/Feather_Generation). A few key points to note for these files:
 - Variants define axis 0 (i.e., the rows), while individuals define axis 1 (i.e., the columns)
 - Stored feathers are unindexed, but the variant/SNP IDs are stored under a separate column named `index`, so once loaded, files can be easily indexed by variant/SNP ID.

#### Which Should I Choose - Composite-Level vs. Individual-Level Feathers: Important Considerations

There are advantages and disadvantages to each approach. **Composite-level** ensures all your data is in one place (i.e., one file), but given the number of features and individuals in your dataset, likely will prove unwieldily in terms of RAM requirements, especially with distributed training. However, to resolve this, we provide custom-options in the [VADEr config](https://github.com/jvtalwar/DARTH_VADEr/wiki/CONFIG%E2%80%90uring-VADEr) which will convert a **composite-level** feather to **individual-level** feathers (along with generating other needed information for dataloading) and greatly reduce your memory requirements (i.e., the composite feather will only be read once, by one process, which will perform file conversion, before all processes employ the much more memory-efficient newly generated individual-level genotype records).  
 
Given the above, it might seem preferable to avoid generating a **composite-level** feather altogether, and instead proceed to generating 
**individual-level** feather files directly. However, this comes with tradeoffs, as required information (for dataloading, VADEr initialization, and full VADEr functionality) generated during the **composite-level** to **individual-level** conversion process, will need to be generated separately. 

Thus, given the above, **we highly recommend formulating composite-level feathers/genotype records and allowing VADEr to handle dataset-level memory efficiency** (unless system constraints limit you otherwise).
 - If system constraints force you to generate **individual-level** feathers, two additional joblib loadable objects will need to be written to the dataset-level (e.g., TRAIN/VAL/TEST) directories:

   1) `featurePatchSizes.joblib` – Maps patch names to the number of variants in a patch

   <p align="center"><img src="https://github.com/jvtalwar/DARTH_VADEr/blob/main/imgs/patch_sizes.png" width="300"></p>

   2) `featurePatchToSNPs.joblib` – Maps patch names to the variant IDs in that patch

   <p align="center"><img src="https://github.com/jvtalwar/DARTH_VADEr/blob/main/imgs/patch_To_SNPs.png" width="300"></p>


 - Moreover, if you take this (i.e., **individual-level**) direct approach and would like to experiment with Shifted Patch Tokenization (SPT) with VADEr, this will require a considerable amount of external effort to update feather and intermediary representations.

### Standardizing the Feature Set:

In our training procedure, to improve training convergence (for not only VADEr, but also all other ML baselines) we found it strongly advantageous to standardize feature representations to the training set distribution. That is we computed the mean and standard deviation of all variants in the training set and then [z-scored](https://en.wikipedia.org/wiki/Standard_score) all features according to these training set statistics. Thus **we strongly recommend standardizing all features across all datasets of interest according to training set** (i.e., converting raw allele count 0/1/2 feathers to z-scored allele feathers).

## Mapping Variants to Patches:

After having created your (hopefully z-scored) feather files for all datasets of interest, the next thing you'll need to do is generate feature-to-patch mappings (recall VADEr embeds/projects all variants in a given `patch_window_length`, for which patch density is variable, to a regional representation). To generate these mappings, you can use our provided [Generating VADEr Patch Mappings Notebook](https://github.com/jvtalwar/DARTH_VADEr/blob/main/Preprocessing/Notebooks/Generate_VADEr_Patches.ipynb).

## Formatting Phenotypes:

With genotype processing and the generation of required accessory files for VADEr compatibility complete, we can proceed to discussing how 
phenotypes should be formatted for input. 

Phenotypes should be stored in a tab-separated value (tsv) file containing at the minimum the following columns: {`#IID, AGE, PHENOTYPE, FAMILY_HISTORY, ANCESTRY`}. It is recommended that phenotypes for all `n` datasets under investigation in your study be compiled into a single file. However, if desired you may have as many phenotype files as desired, with the following exception: all TRAINING and VALIDATION set phenotypes should be represented in a single phenotype file. If you partition phenotypes across files and employ multitask training with both `PHENOTYPE` and `ANCESTRY` (i.e., by setting VADEr's `train_and_checkpoint` config parameter `loss` to `mt_cross_entropy`), there are certain additional QC steps you will need to follow to ensure training and inference works as expected. These details are elaborated below under `ANCESTRY` specifications. 

`#IID`: This represents the set of unique identifiers (or IDs) for individuals in your dataset. When defining training or validation set partitions, these should contain a subset of the unique identifiers found in this column.

`AGE`: As you can likely infer, this corresponds to the age of an individual in your dataset. This column can be filled with dummy values (or left empty) if you do not want to include or experiment with age as a covariate in your study. However, if you do, it is required that all values be observed (i.e., that there are no missing values) and ideally, for cases, this value corresponds to the age of onset (or barring that age of diagnosis). 
 - Regardless of whether you would like to include age as a covariate with VADEr, **you will also need to generate a joblib loadable object** (specifically a dictionary) which contains the following TRAINING set age statistics: {`mu`: mean TRAINING set age, `sigma`: TRAINING set age standard deviation, `maxAge`: the oldest age found in the TRAINING set, `minAge`: the youngest age found in the TRAINING set}. However, for those not intending to utilize age as a covariate, these values can be populated with dummy numerical values, with `mu` != `sigma` and `maxAge` > `minAge`. An example of this expected TRAINING set age statistic file can be found [here](https://github.com/jvtalwar/DARTH_VADEr/blob/main/Data/Examples/training_set_age_stats_example.joblib).

`PHENOTYPE`: This corresponds to the CASE/CONTROL status of an individual. **VADEr expects CONTROLS to be encoded as a 0 and CASES to be encoded as a 1.** However, any numerical assignment of values for CASES and CONTROLS can be handled by VADEr provided that the CASE encoding exceeds the CONTROL encoding by 1 (e.g., the [PLINK phenotype encoding](https://www.cog-genomics.org/plink/1.9/input) of 1 for CONTROLS and 2 for CASES if also fine). 

`ANCESTRY`: This value corresponds to the ancestry of an individual. This column can be filled with dummy values (or left empty) if you do not want to employ [multitask learning](https://www.ruder.io/multi-task/) in your training procedure (i.e., training VADEr to jointly predict disease status and ancestry). However, if you would like to experiment with this, `ANCESTRY` values should be encoded by a unique categorical assignment that is consistent across all individuals in all datasets of interest (e.g., encoding European ancestry consistently as `EUR`). 
 - NOTE: If you have multiple different phenotype files (as opposed to one composite phenotype file for all `n` datasets under investigation as we recommend), you will need to ensure all phenotype files have the full range of ancestries represented. For example if your TRAINING and VALIDATION phenotype file has only `EUR` and `AFR` ancestries and your TEST set phenotype file has only `EUR` and `SAS` ancestries, then each phenotype file will need a dummy row added containing the missing ancestry encoding for that dataset (e.g., `SAS` in the TRAINING and VALIDATION phenotype file in this example). Note this dummy value will not be used in any way by VADEr, it simply guarantees prediction consistency across datasets.

`FAMILY_HISTORY`: Though expected in the phenotype file, this column can be filled with dummy value or left empty as information here is not used by VADEr.

An example of a VADEr formatted phenotype file can be found [here](https://github.com/jvtalwar/DARTH_VADEr/blob/main/Data/Examples/SITH_Example_Phenotypes.tsv).