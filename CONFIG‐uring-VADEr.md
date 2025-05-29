## The VADEr Config: Overview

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
 - `Data Augmentation`
 - `Other`

## `dataset`:

<p align="center"><img src="https://github.com/jvtalwar/DARTH_VADEr/blob/main/imgs/VADEr_Robots_In_Disguise.png" width = 300></p>
