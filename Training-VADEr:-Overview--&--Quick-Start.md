## Overview: 
*The dark side of the Force is a pathway to many abilities some consider to be unnatural*, but I've never been one to shy away from flouting the so-called *"rules"* of conventional modeling, especially if pursuing such a path offers potential to glimpse the hidden horizon that is the latent structure of disease. But to peer beyond that veil (especially without access to a pre-trained **VADEr** model), one must start at the very beginning: training **VADEr** from scratch, parameter by parameter, as the dark magic of deep learning demands.

Of course, even dark magic has prerequisites. **VADEr** employs fault-tolerant distributed training, which means there are a few **Requirements** which must be satisfied to enable model training.

### Requirements: 

 - Access to a *sufficiently large* GPU (ideally more than one) 
   - **Sufficiently large** here meaning enough GPU memory to handle forward and backward passes through VADEr when using Distributed Data Parallel (DDP)
 - Environment Configuration: All dependencies, including Python packages, CUDA drivers, and system libraries must be installed and compatible with VADEr’s training pipeline. 
 - [Enabling Dataloading: Data Processing and Expected Formatting](https://github.com/jvtalwar/DARTH_VADEr/wiki/Enabling-Dataloading:-Data-Processing-and-Expected-Formatting)

### CONFIG-uring and Customizing VADEr: 

Assuming all requirements have been satisfied (**including, and especially, [data formatting](https://github.com/jvtalwar/DARTH_VADEr/wiki/Enabling-Dataloading:-Data-Processing-and-Expected-Formatting)**), you are ready to not only begin your training journey, but also explore and unleash the full-power of the dark side, easily customizing VADEr with a wide-range of supported and available configuration parameters including but not limited to: regularization techniques, architectural adaptations, training procedures, and data augmentations. Curious what we’re talking about? Head over to the [CONFIG-uring VADEr](https://github.com/jvtalwar/DARTH_VADEr/wiki/CONFIG%E2%80%90uring-VADEr) page for an overview of the configuration file, how it lets you tweak everything from model architecture to training strategy, and detailed descriptions of all supported parameters and available customization options.

### Training 

After you have finalized your VADEr config, distributed (single-node) training of VADEr can be conducted by using `torchrun`:

```bash
torchrun --standalone --nproc_per_node=gpu VADEr/src/MakeItTrain.py --config_path PATH_TO_CONFIG 
```
 - Multi-node distributed training can be conducted with minimal modifications to the linked [training](https://github.com/jvtalwar/DARTH_VADEr/blob/main/VADEr/src/MakeItTrain.py) and [trainer](https://github.com/jvtalwar/DARTH_VADEr/blob/main/VADEr/src/YuriTheTrainerWhoTrains.py) scripts (and the `torchrun` command above). 
    - For those unfamiliar with implementing distributed training (with PyTorch DDP), the following [video](https://www.youtube.com/watch?v=KaAJtI1T2x4&list=PL_lsbAsL_o2CSuhUhJIiW0IkdT5C2wGWj&index=5) walks through all the changes that are needed. 
 - An example of how to train VADEr in a SLURM-based HPC environment is provided [here](https://github.com/jvtalwar/DARTH_VADEr/blob/main/VADEr/scripts/RiseAsMyApprentice.sh).

## Quick Start: 

Eager to get started training your very own VADEr model (and indifferent to the full range of customizations available...*How rude*)? You can use the following (incomplete) config file paired with the above training command to match our reported training procedure:

### Config:

```yaml 
dataset:
  SNP_set: #<-- Replace this with path to subset of features for training
  age_train_stats: #<-- Replace this with path to joblib loadable object containing training set age statistics 
  cached_training_feather_path: #<-- Replace this with directory to which individual TRAINING SET feather can be/are written 
  cached_val_feather_path: #<-- Replace this with directory to which individual VALIDATION SET feather can be/are written
  complete_dataset_file_path: #<-- Replace this with file path to full-dataset (i.e. TRAIN and VAL) feather
  consistent_maf_SNPs: #<-- (Optional) Delete or replace with subset of SNP_set to further constrain feature space
  patch_mapping_path: #<-- Replace with file path to joblib loadable object containing a mapping of patches to SNPs
  pheno_path: #<-- Replace with file path to full-dataset (i.e. TRAIN and VAL) phenotype information
  train_IDs: #<-- Replace with file path to TRAINING SET IDs 
  val_IDs: #<-- Replace with file path to Validation SET IDs 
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
  model_checkpoint_path: #<-- Replace with directory to which want k-best training snapshots saved
  num_training_steps: 115
  num_workers: 8
  scheduler: cosine_with_warmup
  scheduler_warmup_steps: 95
  shift_patches: false
  training_summary_path: #<-- Replace with file path (ensure parent directory exists)
```
 - Confused about what is supposed to go in each of the missing `dataset` parameters (and the expected formatting)? You'll probably want to return to [Enabling Dataloading: Data Processing and Expected Formatting](https://github.com/jvtalwar/DARTH_VADEr/wiki/Enabling-Dataloading:-Data-Processing-and-Expected-Formatting) which documents, not only expected data formatting, but also the role, expectation, and formatting, of files/paths for each of these keys. 
 - **Nota Bene**: Here the effective batch size (`batch_size` x `gradient_accumulation`) is PER GPU. So when conducting training across 4 GPUs the total effective batch size is 4096. If training with a different number of GPUs (i.e., you have more or less than 4 GPUs) or GPUs with more/less memory, scale `batch_size` and `gradient_accumulation` accordingly. 
 - `model_checkpoint_path` is a directory to which the k-best (by specified checkpoint metric, here `k = 10` and `metric = Val_AUC`) training snapshots will be saved. These are used for both fault-tolerant distributed training and saving the best performing VADEr model.
- `training_summary_path`: This is a file path containing a summary of all VADEr training statistics (e.g., Train and Val losses, Accuracy, AUC). Ensure the parent directory exists. 
  - For example below, the parent directory `../../CSV_Output_Files/PC/5e-4/` exists and am creating a training summary file name with all relevant model hyperparameters (`VADEr_bs4096_lr8e-05_sc-cosine_with_warmup_wu95_clip10_dim768_mlp4_bl12_he12_pd0.2_md0.2_ag-cls_cls-learnable_act-True_at-MHA-LT_nr-8_ffAct-SwiGLU_mask-None_spt-False_pln-False_wd0.1_b2-0.99_nm-z_clumped.tsv`): 
```yaml
training_summary_path: ../../CSV_Output_Files/PC/5e-4/VADEr_bs4096_lr8e-05_sc-cosine_with_warmup_wu95_clip10_dim768_mlp4_bl12_he12_pd0.2_md0.2_ag-cls_cls-learnable_act-True_at-MHA-LT_nr-8_ffAct-SwiGLU_mask-None_spt-False_pln-False_wd0.1_b2-0.99_nm-z_clumped.tsv
```

- A completed config example can be found [here](https://github.com/jvtalwar/DARTH_VADEr/blob/main/VADEr/Configs/VADEr_Best.yaml).

<p align="center"><img src="https://github.com/jvtalwar/DARTH_VADEr/blob/main/imgs/Space_VADEr.png" width = 300></p>