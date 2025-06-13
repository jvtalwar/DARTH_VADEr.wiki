## The VADEr Config: 

Rather than hard-coding architectural details and training procedures, we instead expose them through a human-readable [YAML](https://www.cloudbees.com/blog/yaml-tutorial-everything-you-need-get-started) config that effectively functions as an abstraction layer and acts as your personal API for model development and experimentation.

There are four primary components to every VADEr config and within each, you'll find subfields for required file paths and adjustable parameters, giving you full control over model setup and training behavior. These four primary components are:

 - `dataset`
 - `model_params`
 - `optimizer_params`
 - `train_and_checkpoint`

Below we provide a description of each primary component's encapsulation and subfields, along with functional bucket(s) to which each subfield maps within the VADEr training procedure. These conceptual categories are as follows:
 - `Dataloading`
 - `Training and Architecture` 
 - `Regularization`
 - `Checkpointing`
 - `Data Augmentation`
 - `Other`

<p align="center"><img src="https://github.com/jvtalwar/DARTH_VADEr/blob/main/imgs/VADEr_Robots_In_Disguise.png" width = 300></p>

## `dataset`:

The `dataset` component of the VADEr config is where dataset file path specifications are defined and further feature filtering (if desired) are enabled. All subfields within the `dataset` component fall under the conceptual category of `Dataloading`. An example of the `dataset` component within the VADEr config is as follows:

```yaml 
dataset:
  SNP_set: #<-- Replace this with path to subset of features for training
  age_train_stats: #<-- Replace this with path to joblib loadable object containing training set age statistics 
  cached_training_feather_path: #<-- (Optional) Replace this with directory to which individual TRAINING SET feather can be/are written 
  cached_val_feather_path: #<-- (Optional) Replace this with directory to which individual VALIDATION SET feather can be/are written
  complete_dataset_file_path: #<-- Replace this with file path to full-dataset (i.e. TRAIN and VAL) feather
  consistent_maf_SNPs: #<-- (Optional) Delete or replace with subset of SNP_set to further constrain feature space
  patch_mapping_path: #<-- Replace with file path to joblib loadable object containing a mapping of patches to SNPs
  patch_to_chrom_mapping: #<-- (Optional) Path to joblib loadable object containing mapping of patch identifiers to specific chromosome; needed only if employing chromosomal masking.   
  pheno_path: #<-- Replace with file path to full-dataset (i.e. TRAIN and VAL) phenotype information
  train_IDs: #<-- Replace with file path to TRAINING SET IDs 
  val_IDs: #<-- Replace with file path to Validation SET IDs 
  sparse_patch_threshold: 0 #<-- (Optional) omit patches with SNPs with a density at or below this threshold
```

Descriptions of the `dataset` subfields are provided below:
 - `SNP_set`: Here you should provide the file path to your [feature set](https://github.com/jvtalwar/DARTH_VADEr/wiki/Enabling-Dataloading:-Data-Processing-and-Expected-Formatting#defining-the-feature-set).  
   - **NOTE**: When training or running inference with VADEr, you can also provide a file named **InvalidSNPs.txt** in the same directory as your specified `SNP_set` (and it doesn't need to be specified in the VADEr config). In **InvalidSNPs.txt** you can include any features in your `SNP_set` for which you would like to omit (such as those that are constant throughout the training set or missing in a certain subset of individuals). The format of this file is the same as that of your `SNP_set`, with each feature to be omitted listed on a separate line. If you do not wish to omit any features, you do not need to define an **InvalidSNPs.txt** file (or you can create an empty file with the name **InvalidSNPs.txt**).
 - `age_train_stats`: Path to joblib loadable object containing TRAINING set age statistics. This object is required regardless of whether including AGE as a covariate with VADEr, though object values can be populated dummy values in instances when age inclusion is not required/desired. For more details about this object, its purpose, see the bullet point under `AGE` in [Formatting Phenotypes](https://github.com/jvtalwar/DARTH_VADEr/wiki/Enabling-Dataloading:-Data-Processing-and-Expected-Formatting#formatting-phenotypes).
 - `cached_training_feather_path` and `cached_val_feather_path`: Specifying these keys within the `dataset` component will direct VADEr to create (or utilize) individual-level feather files from a composite-level feather for improved memory efficiency during training (as we recommend - for more details see [here](https://github.com/jvtalwar/DARTH_VADEr/wiki/Enabling-Dataloading:-Data-Processing-and-Expected-Formatting#which-should-i-choose---composite-level-vs-individual-level-feathers-important-considerations)). The provided values for these keys should be a directory, to which individual-level training and validation set feather files will be written (from the composite-level feather specified by `complete_dataset_file_path`). **Note that this directory should be empty for each new feature set under investigation**, but can be reused for different trials/experiments within a feature set.
   - Specifying these paths is strongly recommended, but is optional if RAM is not a limiting factor.
 - `complete_dataset_file_path`: Path to the composite-level genotype feather file, containing genotype representations for all training and validation set individuals. 
 - `consistent_maf_SNPs`: This is an optional `dataset` key, for which one can provide a subset of the features defined in `SNP_set` to further reduce the feature space. This subset will then be used to filter the originally defined `SNP_set` to a constrained feature set (if desired). The value for this key, like for `SNP_set` should be a file path, and the format of this file should be the same as for `SNP_set`. 
 - `patch_mapping_path`: The value for this key defines the path to the patch-to-feature mapping generated for your given feature set. If you employed our [provided notebook](https://github.com/jvtalwar/DARTH_VADEr/blob/main/Preprocessing/Notebooks/Generate_VADEr_Patches.ipynb) for mapping variants to patches, the `patch_mapping_path` file will end with `DistanceClumps.joblib`. 
   - If you did not use our provided notebook to generate this patch mapping, be aware that the expectation of this file is a joblib loadable object (specifically a dictionary) for which patches are keys named "clump##" and corresponding features found in each patch are the values (contained in a list/tuple).  
 - `patch_to_chrom_mapping`: This is an optional `dataset` key, for which one can provide a path to a patch-to-chrom .tsv file, which maps each patch (for which the keys are named "clump##") to the chromosome on which it encapsulates (and its corresponding patch number on that chromosome, which is a function of your defined [`patch_window_length`](https://github.com/jvtalwar/DARTH_VADEr/blob/main/Preprocessing/Notebooks/Generate_VADEr_Patches.ipynb)). This key functions in conjunction with the optional `train_and_checkpoint` parameter `masking: chrom` to enable chromosomal masking. If `masking: chrom` is not set in your VADEr config, then providing a `patch_to_chrom_mapping` is not required and providing one will not affect training or inference.
 - `pheno_path`: The value provided for this key should be the path to your [phenotype file](https://github.com/jvtalwar/DARTH_VADEr/wiki/Enabling-Dataloading:-Data-Processing-and-Expected-Formatting#formatting-phenotypes), which at minimum should contain all phenotype information for all training set AND validation set individuals. 
 - `train_IDs`: Path to a file containing all TRAINING set IDs (which correspond to the training subset of individuals in your `index` in your composite-level genotype file and/or the file prefix names of individual-level genotype files in your defined `cached_training_feather_path`). The expected format of this file is line-delimited, with a single ID per line.
 - `val_IDs`: Path to a file containing all VALIDATION set IDs (which correspond to the validation subset of individuals in your `index` in your composite-level genotype file and/or the file prefix names of individual-level genotype files in your defined `cached_val_feather_path`). The expected format of this file is line-delimited, with a single ID per line.
 - `sparse_patch_threshold`: Optional key for which an integer numerical value can be provided. Specifically, for a value `v` specified here, only patches with a SNP density >= `v` will be included in VADEr. Default: 0.
   - For example if one were to set `sparse_patch_threshold: 3`, then only those patches for which 3 or more features are contained will be included in VADEr.

## `model_params`:

`model_params` allows you to customize VADEr's architectural hyperparameters. While all subfields within `model_params` fall under the conceptual category of `Training and Architecture`, some may also align with `Regularization` or `Other`, reflecting their broader functional role within VADEr. Parameters that fall into multiple conceptual categories are noted accordingly below.

```yaml 
model_params:
  age_inclusion: false #<-- (Boolean) Whether to include AGE as a covariate in VADEr. Default: False.
  aggregation: cls #<-- [CLS] vs. Mean pooling prior to classification head (Default: [CLS])
  attention: MHA-LT #<-- Type of attention in the VADEr Transformer 
  cls_representation: learnable #<-- (Optional) CLS token as a learnable parameter (learnable - Default) or a personalized genomic embedding (global).
  model_dim: 768 #<-- (Integer) Embedding/model dimension for VADEr 
  mlp_scale: 4 #<-- (Integer) MLP dimension scale of model_dim (i.e., MLP_hidden_dim == model_dim * mlp_scale, not accounting for SwiGLU parameter equivalence correction).
  mlp_method: SwiGLU #<-- (Optional) MLP/FFN activation function within the VADEr Transformer. Default: SwiGLU.
  model_dropout: 0.2 #<-- (Float) VADEr Transformer dropout
  non_linear_patch_projection: true #<-- (Boolean) Whether to employ GELU activation to VADEr genomic patch embeddings.
  num_attention_heads: 12 #<-- (Integer) Number of Transformer attention heads within each layer/block
  num_transformer_blocks: 12 #<-- (Integer) Number of Transformer layers/blocks within VADEr.
  patch_layer_norm: false #<-- (Optional; Boolean): Whether to employ layer-norm prior to genomic patch embedding/projection. 
  patch_projection_dropout: 0.2 #<-- (Float) Dropout for patch projections/genomic patch embeddings.
  num_registers: 8 #<-- (Integer) Number of register tokens to include in VADEr
  contrastive_projection_net_dim: 128 #<-- (Integer) Projection network dimension. Only needed if employing SupCon loss.
  load_pretrained: #<-- SupCon loss pretrained model path. Only needed for training linear classifier on top of frozen SupCon trained model. 
  prediction_dims:  
    disease: 1 #<-- VADEr final (disease) prediction dimension. This should remain unchanged (i.e., left as 1). 
    ancestry: #<-- (Optional; Integer) Number of ancestries for which exist in dataset distribution. This key-value pair should only be used if want to employ multi-task learning.
```

More detailed `model_params` subfield descriptions are provided below:
 - `age_inclusion`: Boolean in `{true, false}`. This parameter specifies whether to [include age](https://github.com/jvtalwar/DARTH_VADEr/wiki/Enabling-Dataloading:-Data-Processing-and-Expected-Formatting#formatting-phenotypes) as a covariate within VADEr. If set to `true`, VADEr will learn an AGE token embedding from provided AGE information that is pre-pended to genomic patch embeddings and passed to the VADEr Transformer. **Default**: `false`
   - Conceptual Categories: `Training and Architecture`; `Other`
 - `aggregation`: String in `{cls, mean}`. This corresponds to the pooling subsequent to the output of the VADEr Transformer and prior to the classification layer/head. **Default**: `cls` 
 - `attention`: String in `{MHA, MHA-LT, LSA, DA}`. This parameter corresponds to the type of attention for which one would like to employ within the VADEr Transformer. Specifically:
   - `MHA`: **M**ulti-**H**eaded **A**ttention
   - `MHA-LT`: **M**ulti-**H**eaded **A**ttention with **L**earnable **T**emperature (This is the attention employed in our paper). 
   - `LSA`: [**L**ocality **S**elf-**A**ttention](https://ieeexplore.ieee.org/document/9957006)
   - `DA`: [**D**ifferential **A**ttention](https://arxiv.org/pdf/2410.05258)
     - NOTE: Selecting Differential Attention as VADEr's attention mechanism yields an incompatibility with the DARTH score interpretability framework, as this attention type is the difference between two separate attention maps in each head (i.e., there is no longer a singular attention map per head, nor is the output constrained to sum to 1 for each token). 
 - `cls_representation`: String in `{learnable, global}`. This is an optional parameter for the [CLS] token representation. `learnable` initializes the [CLS] token as a learnable parameter. `global` trains a personalized global feature embedding, projecting all features down to `model_dim`. This affords the advantage of a personalized CLS token, but practically underperforms `learnable` [CLS] tokens (in terms of overfitting to the training distribution). **Default**: `learnable`
 - `model_dim`: Integer >= 1. This corresponds to VADEr's embedding/model dimension.
 - `mlp_scale`: Integer >= 1. `mlp_scale` is used to set the MLP/FFN hidden dimension within the VADEr Transformer. Specifically, given `model_dim`, VADEr will set the Transformer MLP/FFN hidden dimensions to `model_dim * mlp_scale`. If SwiGLU is employed as the MLP/FFN activation function, the number of parameters in the MLP/FFN will be corrected for parameter equivalence between SwiGLU and GELU activation. For further details on the need for dimension correction see [here](https://arxiv.org/pdf/2002.05202).
 - `mlp_method`: String in `{SwiGLU, GELU}`. Optional parameter specifying the VADEr's Transformer MLP/FFN activation function. **Default**: `SwiGLU`. 
 - `model_dropout`: Float that is bounded as follows: 0 < x < 1. This corresponds to the amount of dropout employed within the VADEr Transformer. 
    - Conceptual Categories: `Training and Architecture`; `Regularization`
 - `non_linear_patch_projection`: Boolean in `{true, false}`. This parameter specifies whether to employ linear (`false`; i.e., classic ViT patch embeddings) or non-linear (`true`) GELU activation of genomic patch representations. **Default**: `true`. 
 - `num_attention_heads`: Integer >=1. This parameter corresponds to the number of attention heads within each Transformer layer/block.  
 - `num_transformer_blocks`: Integer >= 1. This parameter specifies the number of Transformer layers/blocks within VADEr. 
 - `patch_layer_norm`: Boolean in `{true, false}`. Specifies whether to employ layer normalization prior to genomic patch embedding (as might be done if employing [Shifted Patch Tokenization](https://ieeexplore.ieee.org/document/9957006) with VADEr). **Default**: `false`.
 - `patch_projection_dropout`: Float that is bounded as follows: 0 < x < 1. This corresponds to the amount of dropout for patch projections/genomic patch embeddings.
    - Conceptual Categories: `Training and Architecture`; `Regularization`
 - `num_registers`: Integer >= 0. This parameter corresponds to number of [register tokens](https://arxiv.org/pdf/2309.16588) to include within VADEr. 
 - `contrastive_projection_net_dim`: Integer >=1. This parameter is only needed if the specified loss function in `train_and_checkpoint` is set to `sup_con` (corresponding to [Supervised Contrastive Loss](https://arxiv.org/pdf/2004.11362) - or SupCon loss). This parameter specifies the dimension of the projection network during SupCon training. If `loss` is set to either `st_cross_entropy` or `mt_cross_entropy`, `contrastive_projection_net_dim` can be omitted from your config.
   - Conceptual Categories: `Training and Architecture`; `Other`
 - `load_pretrained`: String corresponding to the path of a SupCon trained VADEr model. This parameter is only needed if the specified loss function in `train_and_checkpoint` is set to `sup_con` and if one has already trained a VADEr model with `sup_con`. When passed in VADEr will load and freeze the defined trained VADEr model parameters discard the projection network, and train a linear classifier on top of the VADEr backbone. If `loss` is set to either `st_cross_entropy` or `mt_cross_entropy`, or no VADEr models trained with SupCon loss have been saved, `load_pretrained` can be omitted from your config.   
   - Conceptual Categories: `Training and Architecture`; `Other`
 - `prediction_dims: disease`: Integer == 1. This corresponds to the VADEr prediction/PRS dimension and should remain as 1.
 - `prediction_dims: ancestry`: Integer >= 1. This is an optional parameter that should only be specified when one wants to employ (hard parameter sharing) [multitask learning](https://www.ruder.io/multi-task/) with VADEr, training VADEr to not only predict the phenotype of interest, but also the ancestry of the specified individual. If desired and selected, the number for `prediction_dims: ancestry` should match the total number of observed ancestries across all datasets of interest. For more details return to [Formatting Phenotypes: Ancestry](https://github.com/jvtalwar/DARTH_VADEr/wiki/Enabling-Dataloading:-Data-Processing-and-Expected-Formatting#formatting-phenotypes).
   - Conceptual Categories: `Training and Architecture`; `Regularization`

## `optimizer_params`:

`optimizer_params` allows you to define the optimizer and specify specific optimizer hyperparameters (e.g., betas, epsilon) for VADEr training. All subfields within the `optimizer_params` component fall under the conceptual category of `Training and Architecture`.

Specifically, there is only one required key for optimizer params: `optimizer`:

 - `optimizer`: Available options include: [AdamW](https://docs.pytorch.org/docs/stable/generated/torch.optim.AdamW.html), [Adam](https://docs.pytorch.org/docs/stable/generated/torch.optim.Adam.html), [RMSprop](https://docs.pytorch.org/docs/stable/generated/torch.optim.RMSprop.html), [SGD](https://docs.pytorch.org/docs/stable/generated/torch.optim.SGD.html). The `optimizer` key allows the user to specify one of four optimization algorithms for training. If `optimizer` is provided in isolation (i.e., as the sole key under `optimizer_params`), all associated optimizer hyperparameters, excepting learning rate, will default to their PyTorch initializations. 

To customize optimizer hyperparameters, one can specify the defined PyTorch optimizer hyperparameters (for which each is linked above) as key words and set their values accordingly (in the appropriate YAML format). For example, in our paper reported VADEr model we employ the following `optimizer_params`:

```yaml 
optimizer_params:
  betas:
  - 0.9
  - 0.99
  optimizer: AdamW
  weight_decay: 0.1
```
which setts the optimization algorithm to AdamW and sets the optimizer Betas to (0.9, 0.99) and the weight decay to 0.1. Note the specific usage of `betas` and `weight_decay`, as each matches PyTorch's [AdamW](https://docs.pytorch.org/docs/stable/generated/torch.optim.AdamW.html) parameters.

## `train_and_checkpoint`: 

The `train_and_checkpoint` component of the VADEr config is where you can set all remaining VADEr training hyperparameters (e.g., learning rate, batch size, loss) and define metrics, methods, and locations for model checkpointing. `train_and_checkpoint` subfields span the full range of conceptual categories, with some falling into multiple categories. The conceptual category (or categories) associated with each subfield are indicated below. A comprehensive example of the `train_and_checkpoint` component (encompassing all available/providable parameters) within the VADEr config is as follows:

```yaml 
train_and_checkpoint:
  batch_size: 4 #<-- (Integer) Device specific batch size (i.e., the number of elements in a batch on a given GPU). 
  gradient_accumulation: 256 #<-- (Optional; Integer) The number of training steps to accumulate before weight/parameter update.
  lr: 8.0e-05 #<-- (Float) Learning rate
  scheduler: cosine_with_warmup #<-- (String) Define the learning rate scheduler 
  scheduler_warmup_steps: 95 #<-- (Integer) The number of training STEPS over which the learning rate is warmed up to the defined lr (when applicable).
  num_restarts: 1 #<-- (Integer) The number of (hard) learning rate scheduler restarts to use for scheduler: cosine_with_hard_restarts_and_warmup
  loss: st_cross_entropy #<-- (String) Define the loss function for training. 
  gradient_clipping: 10 #<-- (Optional; Float) Specify the gradient norm threshold at which gradients are clipped. 
  k_checkpoint: 10 #<-- (Integer) The number of best (as defined by checkpoint_metric) VADEr models to save.
  checkpoint_metric: Val_AUC #<-- (String) The metric by which the best k_checkpoint VADEr models are evaluated and saved.
  checkpoint_freq_method: Epochs #<-- (String) Whether training should be abstracted according to epochs (recommended) or steps. 
  checkpoint_frequency: 1 #<-- (Integer) After how many training epochs or steps (as defined by checkpoint_freq_method) validation and checkpointing should be conducted.
  num_training_steps: 115 #<-- (Integer) The total number of epochs or steps (as defined by checkpoint_freq_method) 
  num_workers: 8 #<-- (Integer) The number of workers for dataloading (i.e., how many subprocesses to user for dataloading). 
  label_smoothing: 0.1 #<-- (Optional; Float) Label smoothing alpha. If set to 0 or not included no label smoothing is employed in training.
  enable_patch_dropout: false #<-- (Optional; Boolean) Whether to employ patch dropout (i.e., discard random patches during training).
  mixup_method: mixup #<-- (Optional; String) Define data augmentation (if desired). Valid options: {mixup, mix_and_match}.
  mixup_alpha: 1 #<-- (Optional; Float) Define the alpha for the mixup_method Beta distribution. Must > 0. 
  masking: null #<-- (Optional; String) Whether to employ chromosomal masking for VADEr attention.
  shift_patches: false #<-- (Boolean) Whether to employ Shifted Patch Tokenization to VADEr patches. 
  model_checkpoint_path: #<-- (String) Define an existing DIRECTORY to which the optimal k_checkpoint number of VADEr models will be saved. 
  training_summary_path: #<-- (String) Define a full FILE path (including extension), to which training and validation statistics will be written and updated after every checkpoint_frequency number of epochs/steps.
```

Detailed descriptions of each `train_and_checkpoint` subfield are provided below:

 - `batch_size`: Integer >= 1. This parameter specifies the local batch size. So for example above, `batch_size: 4` specifies that the batch size on EACH GPU employed in training == 4. So if training were conducted across 2 GPUs (without `gradient_accumultation`), then the total VADEr batch size would be 8 (`batch_size * WORLD_SIZE`). We recommend setting this value to the largest number of samples that can fit in GPU memory during training.
   - Conceptual Categories: `Training and Architecture`; `Dataloading`
 - `gradient_accumulation`: Integer >= 0. Optional parameter specifying the number of training steps after which VADEr model weights/parameters are updated. When combined with `batch_size` and your GPU WORLD_SIZE, this can be used to increase your effective training batch size. So for example, here with `batch_size = 4`, `gradient_accumulation = 256` and  `WORLD_SIZE = 2`, this would yield an effective batch size of 2048. 
   - Setting `gradient_accumulation` to 0 or 1 equates to the omission of specifying this parameter (i.e., effectively disables gradient accumulation). 
   - Conceptual Category: `Training and Architecture`
 - `lr`: Float > 0. This parameter specifies the learning rate for model parameter updates during training.
   - Conceptual Category: `Training and Architecture`
 - `scheduler`: String in `{cosine_with_warmup, linear_with_warmup, cosine_with_hard_restarts_and_warmup, None}`. This parameter allows one to define a learning rate scheduler (which we highly recommend). Details of the available schedulers [cosine_with_warmup](https://huggingface.co/docs/transformers/en/main_classes/optimizer_schedules#transformers.get_cosine_schedule_with_warmup), [linear_with_warmup](https://huggingface.co/docs/transformers/en/main_classes/optimizer_schedules#transformers.get_linear_schedule_with_warmup), [cosine_with_hard_restarts_and_warmup](https://huggingface.co/docs/transformers/en/main_classes/optimizer_schedules#transformers.get_cosine_with_hard_restarts_schedule_with_warmup) can be found at the provided hyperlinks. Setting `scheduler: None` opts out of using a learning rate schedule, which may lead to suboptimal training dynamics.
   - Conceptual Category: `Training and Architecture`
 - `scheduler_warmup_steps`: Integer >= 1. For all learning rate schedulers (excepting None), this parameter defines the number of training STEPS over which the learning rate is warmed up linearly between 0 and the defined `lr`. 
 - `num_restarts`: Integer >= 1. If `scheduler` is set to `cosine_with_hard_restarts_and_warmup`, then this parameter defines the number of hard restarts to use in the scheduler. For all other `scheduler` options, this key-value pair can be omitted (or if it is included, it will have no effect on VADEr training or inference). 
   - Conceptual Category: `Training and Architecture`
 - `loss`: String in `{st_cross_entropy, mt_cross_entropy, sup_con}`. This parameter defines the loss used for VADEr training. Details of each loss option are detailed below. 
   - `st_cross_entropy`: This option specifies single-task cross-entropy, and corresponds to training VADEr for binary phenotype classification only (employing binary cross-entropy). 
   - `mt_cross_entropy`: This option specifies multi-task cross-entropy, and corresponds to training VADEr with (hard parameter sharing) [multitask learning](https://www.ruder.io/multi-task/). Specifically, VADEr is trained to jointly predict an individuals binary phenotype (binary cross-entropy) and ancestry (categorical cross-entropy). This multitask training procedure affords a number of theoretical advantages (including in regularization), but empirically we observed comparable performance with `st_cross_entropy`. Loss weighting is currently equal across phenotype and ancestry categories.
   - `sup_con`: This option specifies the usage of [supervised contrastive](https://arxiv.org/pdf/2004.11362) (SupCon) loss, which is a fully-supervised batch contrastive approach. Training a SupCon VADEr model requires 2 stages of training: 1) SupCon training 2) Linear classifier training. For both stages of training `loss` should be set to `sup_con`. Stage 1 training requires the specification of `contrastive_projection_net_dim` (in `model_params`) which defines the dimension of the projection network for representation learning. Stage 2 training requires also requires the path to a Stage 1 `sup_con` trained VADEr model. In stage 2 SupCon training, all VADEr parameters are frozen and a linear classifier is trained on top of VADEr (and the projection network is discarded). For full details of the SupCon method, including optimizer selection for optimal performance (in the vision domain), we refer you to [original paper](https://arxiv.org/pdf/2004.11362). 
   - Conceptual Categories: `Training and Architecture`; `Regularization`; `Other`
 - `gradient_clipping`: Float > 0. This optional parameter specifies the max gradient (L2-)norm above which gradients will be rescaled, which ensures the gradient vector has a norm <= the defined `gradient_clipping` value. For more details on gradient clipping we recommend the following [article](https://neptune.ai/blog/understanding-gradient-clipping-and-how-it-can-fix-exploding-gradients-problem).
   - Conceptual Category: `Training and Architecture`
 - `k_checkpoint`: Integer >= 1. This VADEr config parameter specifies the number (k) of trained VADEr models that will be checkpointed/saved during VADEr training. For a specified `k`, the VADEr training procedure will auto-magically checkpoint the top performing trained VADEr models according to the user-specified `checkpoint_metric`.
   - Conceptual Category: `Checkpointing`
 - `checkpoint_metric`: String in `{Val_Disease_Accuracy, Val_Ancestry_Accuracy, Val_AUC, Val_Loss, Train_Disease_Accuracy,
 Train_Ancestry_Accuracy, Train_AUC, Train_Loss}`. This parameter specifies the metric by which the top `k_checkpoint` models will be stored. SupCon stage 1 VADEr models can only employ `{Val_Loss, Train_Loss}`. Only models employing `loss: mt_cross_entropy` can employ `Val_Ancestry_Accuracy` and `Train_Disease_Accuracy` as the specified `checkpoint_metric` (if desired).
   - Conceptual Category: `Checkpointing`
 - `checkpoint_freq_method`: String in `{Epochs, Steps}`. This parameter defines how training is abstracted by the user. `Epochs` (recommended) specifies the number of complete passes through the training dataset, while `Steps` equates to the number of optimizer and scheduler steps (which are defined by your effective batch size) taken during training. This parameter interacts with the `checkpoint_frequency` and `num_training_steps` parameters defined subsequently. 
   - Conceptual Categories: `Training and Architecture`; `Checkpointing`
 - `checkpoint_frequency`: Integer >= 1. This parameter corresponds to the frequency at which validation and checkpointing should be conducted. Frequency aligns with the specified `checkpoint_freq_method`. For example, if `checkpoint_freq_method: Epochs` and one sets `checkpoint_frequency: 1`, validation and checkpointing will occur after every epoch. Similarly, if `checkpoint_freq_method: Steps` and `checkpoint_frequency: 50`, then validation and checkpointing will occur after every 50 training steps. 
   - Conceptual Categories: `Training and Architecture`; `Checkpointing`
 - `num_training_steps`: Integer >= 1. This parameter equates to the number of training passes as defined by the specified `checkpoint_freq_method`. For example, if `checkpoint_freq_method: Epochs` and `num_training_steps: 100`, then VADEr will be trained for 100 EPOCHS. However if `checkpoint_freq_method: Steps` and `num_training_steps: 100`, then VADEr will only be trained for 100 STEPS.
   - Conceptual Categories: `Training and Architecture`; `Checkpointing`
 - `num_workers`: Integer >= 0. This parameter defines the number of subprocesses to use for training and validation set dataloading. Note this parameter specifies per GPU, so we recommend bounding num_workers to: $\lfloor(Total Number CPUs)/(WORLD SIZE * 2)\rfloor$
   - Conceptual Category: `Dataloading`
 - `label_smoothing`: Float that is bounded as follows: 0 < x < 1. Providing this optional `train_and_checkpoint` parameter enables [label smoothing](https://arxiv.org/pdf/1906.02629) on the binary phenotype label, with the provided `label_smoothing` value equating to the label smoothing parameter $\alpha$. 
   - Example: Providing `label_smoothing: 0.1` will initialize label smoothing with $\alpha = 0.1$ and result in smoothing binary phenotype labels from {0, 1} to {0.05, 0.95}.
   - Conceptual Category: `Regularization`
 - `enable_patch_dropout`: Boolean in `{true, false}`. Specifying `true` for this optional parameter will implement random keep rate [Patch Dropout](https://arxiv.org/pdf/2208.07220) on genomic patches during VADEr training. Omitting or specifying `false` for this parameter will prevent enabling Patch Dropout during VADEr training. **Default**: `false`. 
   - Random keep rate Patch Dropout functions by sampling a random number `rand`, which directly influences a batch's keep rate. Specifically, if `rand` < 0.5, all genomic patches are kept. If `rand` >= 0.5, then (1 - `rand`) genomic patches are kept during training, effectively randomizing the keep rate between 0.5 and 1. Enacting Patch Dropout during VADEr training yields improved training efficiency and acts as a form of regularization. 
     - In our experiments, we observed that applying random keep rate Patch Dropout during VADEr training resulted in performance comparable to runs without it. 
   - Conceptual Categories: `Regularization`; `Training and Architecture`
 - `mixup_method`: String in `{mixup, mix_and_match}`. Specifying this optional parameter implements data augmentation via VADEr's equivalence of [Mixup](https://arxiv.org/pdf/1710.09412) (`mixup`) or [CutMix](https://arxiv.org/pdf/1905.04899) (`mix_and_match`). Specifying a `mixup_method` also requires specifying a `mixup_alpha` which dictates the hyperparameter $\alpha$ for parameterizing the beta distribution from which the combination ratio $\lambda$ is sampled. 
   - `mix_and_match` can be conceptualized as a cross between Patch Dropout and CutMix. Specifically, it shifts labels according to an $\alpha$ parameterized Beta distribution (like mixup), but rather than linearly combine features, it instead replaces/swaps a number of genomic patches equating to the complement (i.e., $1-\lambda$) of the beta distribution value.
   - When `mixup` is specified, both binary phenotype labels and ancestry labels (if loss is specified to `mt_cross_entropy`) are corrected. `mix_and_match` only corrects binary phenotype labels regardless of whether loss is specified as `st_cross_entropy`, `mt_cross_entropy`, or `sup_con`. Note that specifying a `mixup_method` is incompatible with Stage 1 `sup_con` loss training, but can be used with Stage 2 `sup_con` training.       
   - Conceptual Category: `Data Augmentation`
 - `mixup_alpha`: Float > 0. This optional parameter sets the `mixup_method` $\alpha$ hyperparameter (which parameterizes the underlying beta distribution from which the combination ration $\lambda$ is sampled). This key-value pair is only required if a `mixup_method` is specified, otherwise it is ignored.  
   - Suggested value: `mixup_alpha: 1`
   - Conceptual Category: `Data Augmentation`
 - `masking`: String in `{chrom, null}`. This optional parameter allows the user to specify a chromosomal mask (with `masking: chrom`) within all VADEr Transformer attention layers. This effectively serves as a regularizer, constraining pairwise dependencies to (cis-) patches falling on the same chromosome. The [CLS] token is unaffected by chromosomal masking, allowing effective diffusion of information to propagate across each Transformer layer (i.e., essentially this allows the [CLS] token to function similar to a master node in GNNs which allow propagation of information to all graph nodes, even amongst disconnected components). Omission of this key-value pair, or providing `masking: null`, does not initialize/define a mask, and thus does not affect your defined `attention`. **Default**: `null`.  
   - Conceptual Category: `Regularization`
 - `shift_patches`: Boolean in `{true, false}`. This parameter specifies whether to enable VADEr's equivalence of [Shifted Patch Tokenization](https://ieeexplore.ieee.org/document/9957006) (SPT). To enact SPT with VADEr the user must generate *left* and *right* shifted patches in the same directory as the defined `patch_mapping_path` prior to VADEr training and inference. To ease the generation of these shifted patches (in the VADEr expected directory and naming format), we provide the following [Generating VADEr Shifted Patches Notebook](https://github.com/jvtalwar/DARTH_VADEr/blob/main/Preprocessing/Notebooks/Generate_VADEr_Left_Right_Shifts.ipynb). Setting `shift_patches: false` does not enact SPT and is the recommended value here.
   -  *Left* and *right* shifted patches are genomic patches shifted in each direction from a defined main VADEr patch by $patch_window/2$. When SPT is enabled, these shifted patches are concatenated with the main patch prior to patch projection/embedding. 
   - Conceptual Categories: `Other`; `Dataloading`
 - `model_checkpoint_path`: String defining the path to an existing DIRECTORY to which the best performing `k_checkpoint` VADEr models will be saved during training.
   - Conceptual Category: `Checkpointing`
 - `training_summary_path:` String defining a complete FILE path (including the desired file extension) to which VADEr training metrics will be written and updated after every defined `checkpoint_frequency` for your defined `checkpoint_freq_method`. Ensure the parent directory of the defined `training_summary_path` exists. VADEr's training summary file is formatted as a TSV file an example of which can be found [here](https://github.com/jvtalwar/DARTH_VADEr/blob/main/Data/Examples/VADEr_Training_Summary_Example.tsv).
   - Conceptual Category: `Checkpointing`
 
