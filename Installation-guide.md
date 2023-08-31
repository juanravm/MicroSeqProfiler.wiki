# QIIME2
QIIME2 is a compilation of bioinformatic Python based softwares that works on a `conda` enviroment. For this reason, it is necessary to [install Miniconda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) to provide this package manager and `conda` enviroment. Once Miniconda is successfully installed, QIIME2 requires a new enviroment for its own functioning. You can follow the installing [QIIME2 official guide](https://docs.qiime2.org/2023.7/install/) for more information.

It should be emphasised that QIIME2 conda enviroment must be activated before running the **importQC**, **OTU_classifier**, **OTU_decontam** and **diversity** scripts, as they use `qiime` commands implemented in this enviroment. For activating this enviroment use:

```
conda activate enviroment_name
```

# R packages
As this code depends on other R packages, installation process can be quite long and `devtools` and `BiocManager` packages are required for other packages installation.

```
Sys.setenv("R_REMOTES_NO_ERRORS_FROM_WARNINGS"=TRUE)

if (!requireNamespace(c("BiocManager", "devtools"), quietly = TRUE))
    install.packages(c("BiocManager", "devtools"))


# Install devtools packages
pkg <- c("cafferychen777/ggpicrust2", "pmartinezarbizu/pairwiseAdonis/pairwiseAdonis")
devtools::install_github(pkg)

# Install BiocManager packages
pkg <- c("lefser", "decontam")
BiocManager::install(pkg)

# Install CRAN packages
pkg <- c("ggplot2", "dplyr", "ape", "glue", "tidyr", "reshape2", "stringr", "tibble", "readr", "tidyverse", "ggprism" , "patchwork", "MicrobiomeStat", "Maaslin2", "ggh4x", "GGally")
install.packages(pkg)
```

In this case, before running **alpha_plot**, **beta_plot** and **lefse** R scripts, conda qiime2 enviroment has to be deactivated (you must be in the base enviroment) with the following command:
```
conda deactivate
```

# PICRUSt2
Similar to QIIME2 software, PICRUSt2 program requires a `conda` enviroment creation to run this software functions. PICRUSt2 installation process is fully explained in the [PICRUSt2 official installation gide](https://github.com/picrust/picrust2/wiki/Installation). 