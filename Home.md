
# MicroSeqProfiler
_MicroSeqProfiler_ is a compilation of bioinformatic platforms and softwares to perform a full microbiome analysis starting from raw reads obtained by 16S rRNA sequencing. For this analysis, we developed a comprehensive pipeline divided in 9 different bash and R scripts carrying out the following steps:

* **importQC**: This initial script imports raw sequencing reads to [QIIME2 software](https://qiime2.org/) artifact format and performs a quality control process to ensure the microbial characterization in the next steps. 

* **OTU_classifier**: Then, we group together reads with high sequence identity in clusters called OTUs (Operational Taxonomic Units). These OTUs are supposed to group reads coming from closely related species, depending on the identity threshold established for the study. Also, this script filter chimeric reads and classify this OTUs to species phylogenetic level, identifying microorganisms by training a _machine learning_ model with 16S rRNA reference sequences from [GreenGenes](http://ftp.microbio.me/greengenes_release/current/) or [Silva](https://www.arb-silva.de/download/archive/qiime) databases.

* **OTU_decontam**: Moreover, to remove posible contaminant microorganisms, we use [`decontam`](https://github.com/benjjneb/decontam) R package to identify and remove counts from microorganisms whose abundance is not significantly higher in samples compared to negative controls. This script returns the decontaminated table with OTU counts in QIIME2 artifact and .tsv format. 

* **diversity**, **alpha_plot** and **beta_plot**: Once we had performed all the quality control to the reads, it does a diversity analysis, comparing groups of samples shown in a metadata column. The diversity script calculates alpha and beta diversity metrics for each sample and alpha_plot and beta_plot scripts make graphical representations and statistical analysis for each metric comparing groups in this metadata column.

* **lefse**: This script carry out a differential abundance analysis of taxonomic data, trying to identify microorganisms whose differences in abundance are responsible for large effects on the differences between groups. To this purpose, we implement pairwise LEfSe analysis (Linear Discriminant Analysis Effect Size) to determine this differences in microorganisms, using [`lefser`](https://github.com/waldronlab/lefser) R package. 

* **picrust2** and **picrust2_plot**: Finally, we infer the metagenomic composition of the microbial community using PICRUSt2 python software (Phylogenetic Investigation of Communities by Reconstruction of Unobserved States). This program predicts microorganisms gene abundance based only on marker gene sequences, by using the KEGG Orthologs and MetaCyc databases. Then, the picrust2_plot script uses [`ggpicrust2`](https://github.com/cafferychen777/ggpicrust2) R package to make a microbial pathway differential abundance analysis and a graphical representation of the results

## Example data
For a better understanding of these functions, we prepared example data inputs for each script (a directory with example inputs for each function). You can obtain this example data through the following [link to exampleData in Google Drive.](https://drive.google.com/drive/folders/10HhEDj57BGYD3aDi5E_5vNvG5jb54V4Q?usp=drive_link)