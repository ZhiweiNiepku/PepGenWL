# PepGenWL

The official code repository of "A unified peptide generative framework via weakly order-dependent autoregressive language model and lifelong learning".



# Overview

Bioactive peptides have become strong candidates for a variety of clinical therapies due to their diverse advantages, which promotes the development of deep generative models for peptide generation.
Considering that existing methods cannot effectively deal with the conformational flexibility of peptides and are difficult to capture accurate residue-to-residue interaction dependencies, we propose a unified peptide generative framework, PepGenWL, via weakly order-dependent autoregressive language model and lifelong learning.
PepGenWL introduces tolerance for out-of-order input as an inductive bias into the autoregressive language model, coupled with Mixture-of-Experts-style plugins to maintain the optimal trade-off between memory stability and learning plasticity across multiple rounds of fine-tuning.
The superiority of PepGenWL was demonstrated by generating three classes of therapeutic peptides, including antimicrobial peptides, anticancer peptides, and peptide binders.
Under performance evaluation on raw and permuted peptide sequences, PepGenWL not only surpassed state-of-the-art baseline models across the board, but also exhibited a significant propensity to incorporate specific residues that are beneficial for antimicrobial or anticancer bioactivity.
Furthermore, the property-guided peptide binder generation, screening, and in vitro experimental validation pipeline was presented, achieving a target binding rate of 28.6% with binding specificity.
More importantly, the applicability of PepGenWL can be broadened to encompass the peptide SMILES chemical space, thereby facilitating the generation of chemically modified peptides as well as cyclic peptides.
Overall, PepGenWL is a unified framework for general-purpose peptide generation that can be flexibly customized for different task requirements.

# Requirements

[mindspore](https://www.mindspore.cn/en) >=1.5.

**!! NOTE: Pretraining and fine-tuning of our generative protein language model, and peptide generation are conducted on **Ascend-910 (32GB)** with MindSpore. If you use a GPU, please follow the instructions on [MindSpore's official website](https://www.mindspore.cn/en) to install the GPU-adapted version.**



#  Instructions for Use


## Data Preparation


The antimicrobial peptide and anticancer peptide dataset is publicly available from [a previous study](https://ojs.aaai.org/index.php/AAAI/article/view/27749).
The pretraining dataset for peptide binder generation can be obtained from [BFD](https://bfd.mmseqs.com/), [Pfam](http://pfam.xfam.org/) and [UniProt](https://www.uniprot.org/).
The miniprotein scaffold dataset for fine-tuning is also publicly available from [a previous study](https://files.ipd.uw.edu/pub/robust_de_novo_design_minibinders_2021/supplemental_files/scaffolds.tar.gz).

After data filtering and processing is completed, convert it to a txt format in which a line means a sequence.

Structure your data directory as follows:

```plaintext
your_data_dir/
  ├─01.txt
  ...
  └─09.txt
```

Convert the dataset to MindRecord format using:

```shell
python prepare_data.py --data_url your_data_dir --save_dir your_save_dir
```

## Model Pretraining

Initiate pretraining with:

```shell
python train.py --train_url your_data_dir
```

**Note:** This code is tested on Pengcheng CloudBrain II (Ascend-910). Modifications may be needed for other environments.



## Finetuning on Your Data

To finetune the pretrained model on your dataset:

```shell
python train.py --train_url your_data_dir --load_ckpt_path pretrained_ckpt_path --finetune
```

## Peptide Generation

Generate peptides by specifying the checkpoint path:

```shell
python generate_peptide.py --head_txt your_template_peptide --load_ckpt_path pretrained_ckpt_path
```


## Visualization of the Synthetic Sequence Space


To demonstrate whether static structure-based virtual screening directionally shrinks the synthetic sequence space, we visualize the synthetic space of the remained candidates in different screening stages with sequence-based protein descriptors and factor analysis.
Considering that combining multiple protein descriptors allows us to gain a more comprehensive representation of the underlying patterns of peptide binder sequences, we employ multiple length-independent descriptors ($k$-mer spectra, Normalized Moreau-Broto Autocorrelation descriptor, Quasi-sequence-order descriptor, Composition, Transition, and Distribution descriptor) to ensure that sequences of different lengths have equal-length descriptor vectors.
All the descriptors are finally concatenated together for factor analysis.


  - get_descriptor.py                # Script to extract descriptors from protein sequences
  -  vis.py                           # Script for visualizing descriptors
  -  example.sh                       # Example shell script to demonstrate descriptor extraction and visualization


