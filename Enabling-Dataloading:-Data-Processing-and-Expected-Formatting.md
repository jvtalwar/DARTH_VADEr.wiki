Alright let's start with the obvious... *I don't like SNPs. They're coarse, and rough, and irritating and they get everywhere* (but, here we are...). By the time we’re done, it's entirely possible you may develop your own complicated relationship with SNPs, but with some due diligence and adherence to the outlined standards, this section will help you escape the problems they can (often surreptitiously) induce.

To enable dataloading (and thus training and inference) with VADEr, there are certain file expectations and standards to which must be adhered. Here we provide a detailed breakdown of all file and formatting expectations along with reasoning for these expectations when relevant. We’ll also walk you through how these components are passed to VADEr and the roles they play in the dataloading process, so you'll have everything needed to properly prepare your data for VADEr. 

Let's begin.

## What Do I Need?

Let's start with the obvious. To conduct training with VADEr there three key pieces of information one must have on hand:
 1) Genotypes spanning `n` number of independent datasets (with `n \geq{1}`)
 2) Phenotypes for the disease/condition for which you are investigating
 3) Summary statistics 
- Genotype Files
- Phenotype Files
- Summary Statistics for Feature Selection


## Guaranteeing Feature (Variant) Indexing and Alignment Across All Datasets:

Okay, I can keep this section short. For however many genotyped datasets you might have



