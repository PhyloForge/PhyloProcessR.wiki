
This tutorial will guide you through the processing of your raw data into assembled contigs for each of your samples. PhyloCap can be run either as a continuous SnakeMake pipeline that executes each R function and automatically allocates resources and generates job scripts from the command line. Alternatively, the functions can be run on their own in a normal R environment if you would like to construct your own pipeline or if only a few functions are needed. 

## Create configuration file

The configuration file is quite simple for PhyloCap to function properly, where the following settings can be modified and customized to run the entire pipeline in a single command. An example file is included in the setup-configuration_files from the main branch ("configuration-file.txt"), and can be edited to your projects specifications. 

INSERT PARAMETERS



## Create renaming file 

Often the case with multiplexed samples in sequence capture projects, you will find that the names of the reads often are not the desired final names for the sample. PhyloCap offers a function to rename and organize all your samples given a spreadsheet of the file name and desired sample name. To create the renaming file, a .csv file is needed with only two columns: "File" and "Sample". An example is included in the setup-configuration_files folder in the main branch ("file_rename.csv"). 

The "File" column: the unique string that is part of the file name for the two read pairs, while excluding read and lane information. Example:

> ``CRH111_AX1212_L001_R1.fastq.gz``

> ``CRH111_AX1212_L001_R2.fastq.gz``

Are the two sets of reads for a given sample. Your "File" column value would then be:

> ``CRH111 or CRH111_AX1212``


The "Sample" column: What you would like your sample name to be. This will be used up to alignments and trees. Ensure that your samples all have unique names and are not contained within each other (e.g. Genus_species_0, Genus_species_01). Also exclude special characters and replace spaces with underscores. Hyphens are also ok. 
In this example, the "Sample" Column would be: 
>
>Spinomantis_elegans_CRH111
>

All put together:


File | Sample
------|:--------:|
CRH111 | Spinomantis_elegans_CRH111
CRH1644 | Aglyptodactylus_securifer_CRH1644
CRH0481 | Boophis_burgeri_CRH0481
CRH2340 | Mantidactylus_femoralis_CRH2340


To include multiple sets of reads for a single sample that you would like to combine together, ensure that their file names are different (they can be named anything) and are included under the same sample name in the spreadsheet.  For example:

File | Sample
------|:--------:|
CRH111_L001 | Spinomantis_elegans_CRH111
CRH111_AX1212 | Spinomantis_elegans_CRH111
CRH111_LIB03 | Spinomantis_elegans_CRH111

Each Lane or set of reads pairs are processed separately for the entire pipeline and are only combined at the end for de novo assembly. 


## Create decontamination file 




## Directory structure



```
     /Project_Name
      ├── /raw_data
      │   ├── Spinomantis_elegans_CRH111_R1.fastq.gz
      │   ├── Spinomantis_elegans_CRH111_R2.fastq.gz
      │   ├── Boophis_burgeri_CRH0481_R1.fastq.gz
      │   ├── Boophis_burgeri_CRH0481_R2.fastq.gz
      │   ├── Aglyptodactylus_securifer_CRH1644_R1.fastq.gz
      │   ├── Aglyptodactylus_securifer_CRH1644_R2.fastq.gz
      │   ├── Mantidactylus_femoralis_CRH2340_R1.fastq.gz
      │   └── Mantidactylus_femoralis_CRH2340_R2.fastq.gz
      ├── file_rename.csv
      ├── decontamination_files.txt
      └── configuration-file.txt

*/ denotes directory

```





The directories contains reads filtered differently for different types of analyses:

* assembly-reads: these reads are for SPades to assemble. They have been cleaned, filtered, and merged. 

* cleaned-reads-snp: these reads are for downstream SNP calling analyses. They have only been cleaned. 

* raw-reads-symlink: these are symlinks (i.e. shortcuts) to your raw reads and don't use up much space. 

* QC-files: Summary files from processing steps, and other summary statistics will be placed here. 


## Assemble the processed reads [R script 02_Assemble_Spades.R]

After cleaning and filtering from the previous step, the second script will assemble the cleaned reads. The name of the script that will be used is "02_Assemble_Spades.R". Open this script in any text or R editor to edit the run parameters. 





# Assembly

This script can take up to 10 hours a sample, but averages around 2-3 (using the threads and memory from above). Its also possible to run multiple instances of the script on a subset of the samples to speed things along. When completed, it should create three new files and one new directory, as shown here:


```

     /Sample_Name_ID
      ├── /reports
      │   ├── assembly-reads_stats.csv *** NEW
      │   ├── read_merging_stats.csv
      │   ├── cleaned-reads-snp_stats.csv
      │   ├── Adapter_trimming_fastp.html
      │   └── Adapter_trimming_fastp.json
      ├── /assembled-contigs *** NEW
      │   ├── Sample_name_ID_contigs.fa *** NEW
      │   └── Sample_name_ID_dipcontigs.fa *** NEW
      ├── /assembly-reads
      │   ├── Sample_name_ID_READ1.fastq.gz
      │   ├── Sample_name_ID_READ2.fastq.gz
      │   └── Sample_name_ID_singletons.fastq.gz
      ├── /cleaned-reads-snp
      │   ├── Sample_name_ID_READ1.fastq.gz
      │   └── Sample_name_ID_READ2.fastq.gz
      └── /raw-reads-symlink
          ├── Sample_name_ID_READ1.fastq.gz
          └── Sample_name_ID_READ2.fastq.gz

*/ denotes directory

```

The Assembly run generated a statistics file in the "reports" folder and a new folder "assembled-contigs". This folder has two new files: the "_contigs.fa" file are the Spades assembled contigs while the "_dipcontigs.fa" file are the regular contigs where contigs from the same haplotype are merged together to create a "haplocontig". 


These two scripts can be run on any number of samples in any combination. However, when done with Tutorial 1, you will need to select your definitive sample set for alignment for Tutorial 2. 
