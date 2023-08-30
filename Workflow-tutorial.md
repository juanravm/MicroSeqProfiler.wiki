# Importing data and quality control (importQC.sh)

The first script to run in this pipeline workflow is importQC.sh, which makes easier the raw data management and quality control (QC) in QIIME2 software. Prior to the use of this script, it is necessary to activate QIIME2 enviroment with `conda activate enviroment_name` command, as it uses QIIME2 internal commands. You can run this script as shown below:

```
bash /file_path/importQC.sh \
--input_path /directory_path/to/Rawfastq \
--type SampleData[PairedEndSequencesWithQuality] \
--format CasavaOneEightSingleLanePerSampleDirFmt \
--metadata_fp /file_path/metadata.tsv \
--trim_left 0 \
--trunc_length 250 \
--cores 6
```
In this code you must specify the next input variables:
* `--input_path` - Path to the directory containing raw fastq.gz files
* `--type` - Type of the input sequences suitable with [QIIME2 importing types](https://docs.qiime2.org/2023.7/tutorials/importing/)
* `--type` - Format of the input sequences suitable with [QIIME2 importing formats](https://docs.qiime2.org/2023.7/tutorials/importing/)
* `--metadata_fp` - Metadata file path. It should have a first column called "Sample-id" that matches with fastq.gz files
* `--trim_left` - Number of nucleotides removed from the start of the read
* `--trunc_length` - Reads truncation length
* `--cores` - Number of processor available cores to run this program

This script returns: 
* `QC-seq.qza` - A file with QC unique sequences in QIIME2 artifact format
* `QC-table.qza` - A file with the counts of each unique sequence in QIIME2 artifact format
* `QC-stats.qza` - A file with QC statistics in QIIME2 artifact format


# OTU classification and chimera filtering (OTU_classifier.sh)

After importing and quality filtering this data, this script groups together reads with high sequence identity in clusters called OTUs (Operational Taxonomic Units). These OTUs are supposed to group reads coming from closely related species, depending on the identity threshold established for the study. It also eliminates chimeric reads and classify this OTUs to species phylogenetic level, identifying microorganisms by training a _machine learning_ model with 16S rRNA reference sequences.

```
bash /file_path/OTU_classifier.sh \
--QC_table file_path/QC-table.qza \
--QC_seqs file_path/QC-seq.qza \
--metadata_fp /file_path/metadata.tsv \
--perc_identity 0.99 \
--f_primer GTGYCAGCMGCCGCGGTAA \
--r_primer GGACTACNVGGGTWTCTAAT \
--class_seq /file_path/99_otus.fasta \
--class_tax /file_path/99_otu_taxonomy.txt 

```
In this code you must specify the next input variables:
* `--QC_table` - QC-table.qza file path
* `--QC_seqs` - QC-seq.qza file path
* `--metadata_fp` - Metadata file path
* `--perc_identity` - Identity percentage to cluster OTUs: From 0 to 1. In this example, 0.99 groups reads with a sequence identity higher than 99%
* `--f_primer` - Forward primer sequence in 5' -> 3' direction for 16S rRNA amplification
* `--r_primer` - Reverse primer sequence in 5' -> 3' direction for 16S rRNA amplification
* `--class_seq` - Reference sequences in .fasta format to train a Naive Bayes taxonomic classifier 
* `--class_tax` - Taxonomy associated to match taxa with these reference sequences

Usually, for this type of analysis, QIIME2 recommends the use of [GreenGenes](http://ftp.microbio.me/greengenes_release/current/) or [Silva](https://www.arb-silva.de/download/archive/qiime) databases references sequences and taxonomy for your specific identity percentage.

This script returns:
* `taxa_barplot.qzv` - A QIIME2 visualization with taxonomic composition of samples that can be displayed in [this link](https://view.qiime2.org/) or using `qiime tools view /file_path/taxa_barplot.qzv` command in terminal.
* `OTU_filtered_seqs.qza` - A file with the representative chimera-filtered sequence of each OTU in QIIME2 artifact format
* `OTU_filtered_table.qza` - A file with the filtered OTU counts in QIIME2 artifact format
* `OTU_filtered_table.tsv` - A file with the filtered OTU counts in .tsv format