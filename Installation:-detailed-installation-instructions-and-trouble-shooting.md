# Step 1. Installation of Miniconda

Miniconda is recommended for PhyloProcessR as it is a smaller version of anaconda that takes up less space and uses fewer files. This is especially important for clusters that have a limit on the number of files. 

First, go to this website and download the installation file. 

https://docs.conda.io/en/latest/miniconda.html

Second, install miniconda as follows (follow and answer all the prompts in the installation). Replace the Xs with the specific version name downloaded.  

```

bash Miniconda3-pyXX_XXX-Linux-x86_64.sh

```


# Step 2. Installation of prerequisites 

PhyloProcessR uses several R packages and other outside programs for certain functions. 

1. R packages (R version 4.2.2)
- From CRAN: devtools, ape, stringr, data.table, seqinr, foreach, doparallel, rdrop2, biomartr
- From BioConductor: rsamtools, genomicranges, biostrings

2. Stand alone programs
- fastp: adaptor trimming and paired-end read merging
- ORNA: read normalization
- bwa: read mapping
- hisat2: read mapping
- spades: assembly
- BLAST: matching assembled contigs to targets, other utilities
- mafft: creating alignments
- trimal: trimming alignments
- IqTree: gene tree and concatenation trees
- GATK4: variant calling functions
- SamTools: variant calling and read mapping tools

To begin, clone the repository to obtain the setup files. Or alternatively go to the green "Code" button in top right of this repository and select "download ZIP".

```bash
git clone https://github.com/chutter/PhyloProcessR.git
```

Second, change the working directory in the terminal to the downloaded repository. The key file here is the "environment.yml" anaconda environment file, which must be present in the working directory being used. 

```bash
cd /PhyloProcessR/setup-configuration_files/
```

The R packages and outside programs can be installed manually (see next section) or more easily through the anaconda environment file provided (version numbers are provided in environment file if manual installation is desired). To install with the environment file, the easiest and quickest way is to first install the Anaconda package manager. Anaconda can be downloaded and installed for different operating systems from https://anaconda.org. Miniconda is recommended. Once installed, create a new environment for PhyloProcessR by: 

```bash
conda env create -f environment.yml -n PhyloProcessR
```

**** WARNING: It is possible that the environment file may fail, however, it has been tested on Linux and MacOS on April 3 2023 and installed fine. For MacOS, use the X84 (not M1) version of anaconda as most packages are not available for M1 but can be emulated through X84. Occasionally things break and there are manual installation methods in the Wiki (the first tutorial). 

And finally, the cloned GitHub directory may be deleted after installing the prerequisites through the conda env file that manually installs the anaconda environment. There are some useful example files (also in the tutorial here), which could be saved.   

To use the environment, it must first be activated in the current terminal session or placed in the cluster job script. 

```bash
conda activate PhyloProcessR
```


# Step 3: Installation of R package

The main functions of PhyloProcessR are contained in an R package that has been tested on R version 4.2.2 and use the listed programs above along with custom scripts. To install PhyloProcessR from GitHub, use the R package devtools included in the environment above. When running in a cluster environment, the code for installation here should be included at the top of the R script when using a custom pipeline of selected PhyloProcessR functions, otherwise it is included by default. Here are step-by-step instructions for installation:

1) Install PhyloProcessR by typing in the R console: 

```R
devtools::install_github("chutter/PhyloProcessR", upgrade = "never", dependencies = FALSE)
```

The update = "never" flag ensures that packages already installed via the anaconda environment are not changed, which will often break things. Additionally, dependencies = FALSE is set for the same reason. 


2) Devtools should finish and say the package loaded properly with no errors. Load the package in the R script with:

```R
library(PhyloProcessR)
```

And installation should be done! All the functions for PhyloProcessR should be ready to go! It is recommended to keep the install line above in the R script as the package is frequently updated for bugs and other features. 


# Manual installation of prerequisites 

The R packages and outside programs can be installed manually via anaconda or even without, which might be desired in certain situations, such as when the OS or HPC does not allow anaconda or the environment file fails installation. To install manually via anaconda:

1. Create new environment:

```bash
conda create -n PhyloProcessR

conda activate PhyloProcessR
```


2. Next, configure anaconda by adding and ordering channels as follows:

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

conda install -c conda-forge r-essentials r-devtools r-ape r-stringr r-data.table r-seqinr r-foreach r-doparallel r-rdrop2 r-biomartr

conda install -c bioconda bioconductor-rsamtools bioconductor-genomicranges bioconductor-biostrings fastp spades mafft bwa gatk4=4.4.0.0 trimal iqtree blast hisat2 orna

conda install -c conda-forge r-stringi

```

PhyloProcessR should be ready to go, see the main tutorial to continue! 


# Troubleshooting 

Issue 1. On a cluster anaconda is throwing errors regarding write permissions (the "NotWriteableError"). 

Here’s the fix:

1. Log into cluster 
2. module load anaconda (don’t install PhyloProcessR yet) or install new anaconda in home directory (depends on what the cluster prefers)
3. nano into the “.condarc" file, which is usually an invisible file in the home directory (typing nano <period> and hitting tab usually brings up all the temp files).  It could be in other locations, but its usually user specific in a home directory. 
4. Copy and paste these 2 lines into the file, which will specify a new location for packages to go:

```
pkgs_dirs:
  - $WORK/conda/pkgs
```

Where $WORK is any directory with write permissions. It is best to use a permanent location that doesn't erase files and also doesn't have number of file limits, as anaconda (even Miniconda) generates many many files. The "NonWriteableError" error occurs because anaconda is trying to write somewhere else that has restricted access requiring sudo, which is not allowed on research HPC clusters.


Issue 2. An error about writing the environment to an unwritable location. The solution is to permanently change the environment directory location to a new directory. 

1. Log into cluster 
2. nano into the “.condarc" file, which is usually an invisible file in the home directory (typing nano <period> and hitting tab usually brings up all the temp files). If it doesn't exist it will be created. It could be in other locations, but it is usually user specific in one of the user or home directories. 
3. Copy and paste these 2 lines into the file, which will specify a new location for environments to go:

```
envs_dirs:
  - $WORK/conda/envs
```


Issue 3. An error message upon activating the environment. Something like "Error in dyn.load(file, DLLpath = DLLpath, ...)" or "Calls: loadNamespace ... namespaceImport -> loadNamespace -> library.dynam -> dyn.load". or "  libicui18n.so.58: cannot open shared object file: No such file or directory".

To fix this, usually deleting the conda installation, environments, and packages and reinstalling fixes it. When trying to install things through trial and error, this will happen where files delete each other and/or go missing. 


Issue 4. Even with manual installation, there are errors and the packages will not install. In this situation, the anaconda package "mamba" can be installed, which can more easily install a set of packages when there are conflicts. Mamba loosens some of the strict anaconda requirements for package dependencies. 

```
conda install -c conda-forge mamba
```

Next, replace "conda" with "mamba" whenever running "conda install" such that it becomes "mamba install". 