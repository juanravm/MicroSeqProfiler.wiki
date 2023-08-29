# QIIME2
QIIME2 is a compilation of bioinformatic Python based softwares that works on a `conda` enviroment. For this reason, it is necessary to [install Miniconda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) to provide this package manager and `conda` enviroment. Once Miniconda is successfully installed, QIIME2 requires a new enviroment for its own functioning. You can follow the installing [QIIME2 official guide](https://docs.qiime2.org/2023.7/install/) for more information.

It should be emphasised that QIIME2 conda enviroment must be activated before running the **importQC**, **OTU_classifier**, **OTU_decontam** and **diversity** scripts, as they use `qiime` commands implemented in this enviroment. For activating this enviroment use:

```
conda activate enviroment_name
```

# R packages

