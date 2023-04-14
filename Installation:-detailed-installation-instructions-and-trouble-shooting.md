# Step 1. Installation of Miniconda

Miniconda is recommended for PhyloCap as it is a smaller version of anaconda that takes up less space and uses fewer files. This is especially important for clusters that have a limit on the number of files. 

First, you will need to go here and download the installation file. 

https://docs.conda.io/en/latest/miniconda.html

Second, you will install miniconda as follows (follow and answer all the prompts in the installation). Replace the Xs with the specific version name downloaded.  

```

bash Miniconda3-pyXX_XXX-Linux-x86_64.sh

```


# Step 2: Installation of R package

PHYLOCAP is an R package that has been tested on R version 4 or greater. To install PhyloCap, you can use the R package devtools. Here are step-by-step instructions for installation:

1) Install devtools by typing in your R console: install.packages("devtools")

2) Install PhyloCap by typing in your R console: devtools::install_github("chutter/PhyloCap", update = "never")

3) Devtools will ask you to install the package dependecies, select "Yes". If devtools asks you to update packages, you may choose to do so. I would recommend not to install packages from source if devtools asks you and to include the update parameter set to "never" in install_github. 

4) Devtools should finish and say the package loaded properly. Load the package with library(PhyloCap). 

And installation should be done! 


# Step 3. Installation of prerequisites 

PhyloCap uses several R packages and other outside programs for certain functions. 

1. R packages

From CRAN: devtools, ape, stringr, data.table, seqinr, foreach, doparallel, rdrop2, biomartr

From BioConductor: rsamtools, genomicranges, biostrings

2. Outside programs

- fastp: adaptor trimming and paired-end read merging
- bwa: read mapping
- spades: assembly
- BLAST: matching assembled contigs to targets, other utilities
- mafft: creating alignments
- trimal: trimming alignments
- IqTree: gene tree and concatenation trees
- GATK4: variant calling functions
- SamTools: variant calling and read mapping tools

The R packages and outside programs can be installed manually. The easiest and quickest way is to use the Anaconda package manager. Anaconda can be downloaded and installed for different operating systems from https://anaconda.org. Miniconda is recommended because it has a smaller footprint and fewer files. Once a version of Anaconda is installed or loaded, a new clean environment should be created for PhyloCap. Anaconda can be configured through the following steps: 

1. Create new environment:

```bash
conda create -n PhyloCap python=3.9

conda activate PhyloCap
```

Or to create a new blank environment in a specific location

```bash
conda env create -p /PLACE/YOUR/DIRECTORY/HERE/PhyloCap

conda activate /PLACE/YOUR/DIRECTORY/HERE/PhyloCap
```


2. Next, you should configure anaconda by adding and ordering channels as follows:

```
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority flexible
```


3. Finally, the required programs can be installed with these commands. The programs should be installed together so that the correct package dependency versions can be sorted out. 

```
conda install -c bioconda spades=3.15.5

conda install -c bioconda -c conda-forge -c defaults samtools=1.17

conda install -c conda-forge r-base r-devtools r-ape r-stringr r-data.table r-seqinr r-foreach r-doparallel r-rdrop2 r-biomartr

conda install -c bioconda bioconductor-rsamtools bioconductor-genomicranges bioconductor-biostrings fastp spades mafft bwa gatk4=4.4.0.0 trimal iqtree blast hisat2 orna


```

PhyloCap should be ready to go, see the main tutorial to continue! 


# Troubleshooting 

Issue 1. You are on a cluster and anaconda is throwing errors regarding write permissions (the "NotWriteableError"). 

Here’s the fix:

1. Log into your cluster 
2. module load anaconda (don’t install PhyloCap yet) or install new anaconda in home directory (depends on what your cluster prefers)
3. nano into the “.condarc" file, which is usually an invisible file in your home directory (typing nano <period> and hitting tab usually brings up all the temp files).  It could be in other locations, but its usually user specific in one of your dirrectories. 
4. Copy and paste these 2 lines into the file, which will specify a new location for packages to go:

```
pkgs_dirs:
  - $WORK/conda/pkgs
```

Where $WORK is any directory you have write permissions for. It is best to use a permanent location that doesn't erase files and also doesn't have number of file limits, as anaconda (even Miniconda) generates many many files. The "NonWriteableError" error occurs because anaconda is trying to write somewhere else that has restricted access requiring sudo, which is not allowed on research HPC clusters.

Issue 2. You want to permanently change your environment folder so you don't have to manually type the path in every time you activate the environment. 

1. Log into your cluster 
2. module load anaconda (don’t install PhyloCap yet) or install new anaconda in home directory (depends on what your cluster prefers)
3. nano into the “.condarc" file, which is usually an invisible file in your home directory (typing nano <period> and hitting tab usually brings up all the temp files).  It could be in other locations, but its usually user specific in one of your dirrectories. 
4. Copy and paste these 2 lines into the file, which will specify a new location for environments to go:

```
envs_dirs:
  - $WORK/conda/envs
```