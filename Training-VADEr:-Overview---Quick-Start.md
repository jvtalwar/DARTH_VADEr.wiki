## Overview: 
*[The dark side of the Force is a pathway to many abilities some consider to be unnatural](https://www.youtube.com/watch?v=jIHF8Xe-O6Y)*, but I've never been one to shy away from flouting the so-called *"rules"* of conventional modeling, especially if pursuing such a path offers potential to glimpse the hidden horizon that is the latent structure of disease. But to peer beyond that veil (especially without access to a pre-trained **VADEr** model), one must start at the very beginning: training **VADEr** from scratch, parameter by parameter, as the dark magic of deep learning demands.

Of course, even dark magic has prerequisites. **VADEr** depends on fault-tolerant distributed training, which means there are a few **Requirements** which must be satisfied to enable model training:
 - Access to a *sufficiently large* GPU (ideally more than one) 
   - **Sufficiently large** here meaning enough GPU memory to handle forward and backward passes through VADEr when using Distributed Data Parallel (DDP)
 - Environment Configuration: All dependencies, including Python packages, CUDA drivers, and system libraries must be installed and compatible with VADEr’s training pipeline. 
 - [Enabling Dataloading: Data Processing and Expected Formatting](https://github.com/jvtalwar/DARTH_VADEr/wiki/Enabling-Dataloading:-Data-Processing-and-Expected-Formatting)

Assuming all requirements have been satisfied (**including, and especially, data formatting**), you are ready to not only begin your training journey, but also explore and unleash the full-power of the dark side, easily customizing VADEr with a wide-range of supported and available configuration parameters including but not limited to: regularization techniques, architectural adaptations, training procedures, and data augmentations. Curious what we’re talking about? Head over to the [CONFIG-uring VADEr]() page for an overview of the configuration file and how it lets you tweak everything from model architecture to training strategy.

## Quick Start: 

Eager to get started training your very own VADEr model (and indifferent to the full range of customizations available...*How rude*)? You can use the following (incomplete) config file to match our reported training procedure:

<pre> ```yaml 
dataset:
  SNP_set: ../../Data/snps/extract/PC/ellipse-ukb.5e-04.extract.txt
  age_train_stats: ../../Data/TrainingSetStatistics/ELLIPSE/TrainingSetAgeStats.pkl
  cached_training_feather_path: ../../Data/FeatherWritePath/PC/No_Sparsity_Threshold/5e-4/Train_Clumped
  cached_val_feather_path: ../../Data/FeatherWritePath/PC/No_Sparsity_Threshold/5e-4/Val_Clumped
  complete_dataset_file_path: ../../Data/ellipse/table/ellipse-ukb.5e-04.zscored.feather
  consistent_maf_SNPs: ../../Data/snps/extract/PC/QCed_SNP_Sets/LD_Clumped_r2_0.8.txt
  patch_mapping_path: ../../Data/Patches_To_Features/250kb/5e-04_250kb_DistanceClumps.pkl
  patch_to_chrom_mapping: ../../Data/Patch_To_Chrom_Mapping/250kb/5e-04_250kb_PositionalMaps.tsv
  pheno_path: ../../Data/PhenosAndIDs/PC/ellipse.pheno.tsv
  train_IDs: ../../Data/PhenosAndIDs/PC/ellipse_train_ids.txt
  val_IDs: ../../Data/PhenosAndIDs/PC/ellipse_val_ids.txt
model_params:
  age_inclusion: false
  aggregation: cls
  attention: MHA-LT
  cls_representation: learnable
  mlp_scale: 4
  mlp_method: SwiGLU
  model_dim: 768
  model_dropout: 0.2
  non_linear_patch_projection: true
  num_attention_heads: 12
  num_transformer_blocks: 12
  patch_layer_norm: false
  patch_projection_dropout: 0.2
  num_registers: 8
  prediction_dims:
    disease: 1
optimizer_params:
  betas:
  - 0.9
  - 0.99
  optimizer: AdamW
  weight_decay: 0.1
train_and_checkpoint:
  batch_size: 4
  checkpoint_freq_method: Epochs
  checkpoint_frequency: 1
  checkpoint_metric: Val_AUC
  gradient_accumulation: 256
  gradient_clipping: 10
  k_checkpoint: 10
  loss: st_cross_entropy
  lr: 8.0e-05
  masking: null
  model_checkpoint_path: ../../Models/PC/5e-4/67_VADEr_bs4096_lr8e-05_sc-cosine_with_warmup_wu95_clip10_dim768_mlp4_bl12_he12_pd0.2_md0.2_ag-cls_cls-learnable_act-True_at-MHA-LT_nr-8_ffAct-SwiGLU_mask-None_spt-False_pln-False_wd0.1_b2-0.99_nm-z_clumped
  num_training_steps: 115
  num_workers: 8
  scheduler: cosine_with_warmup
  scheduler_warmup_steps: 95
  shift_patches: false
  training_summary_path: ../../CSV_Output_Files/PC/5e-4/67_VADEr_bs4096_lr8e-05_sc-cosine_with_warmup_wu95_clip10_dim768_mlp4_bl12_he12_pd0.2_md0.2_ag-cls_cls-learnable_act-True_at-MHA-LT_nr-8_ffAct-SwiGLU_mask-None_spt-False_pln-False_wd0.1_b2-0.99_nm-z_clumped.tsv
``` </pre> 


This page contains an overview to everything needed to conduct, customize, and train VADEr models from scratch and shows the full capabilities.



Hopefully, given your attendance here, you feel similarly, but if not I hope at least to have piqued your curiosity. 

<p align="center"><img src="https://github.com/jvtalwar/DARTH_VADEr/blob/main/imgs/VADEr_Robots_In_Disguise.png" width = 300></p>
