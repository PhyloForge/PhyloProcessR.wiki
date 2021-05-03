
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

If used, the decontamination function will remove any read pairs that match to a database of possible contaminants from bacteria, parasites, human, and other common organisms found at sequencing facilities. A spreadsheet of reference genomes is provided "decontamination-genomes.csv" in the "setup-configuration_files" folder, and can be edited by including the organism and the GenBank accession number. PhyloCap will automatically download these genomes from GenBank and create a reference directory for them. 


## Directory structure

The beginning directory structure should be: 

```
     /Project_Name
      ├── target_markers.fa
      ├── file_rename.csv
      ├── decontamination_files.txt
      └── configuration-file.txt

*/ denotes directory

```

Where raw-reads can be located anywhere. If the file_rename.csv file is used, then the following will be generated: 

     /Project_Name
      ├── /organized-reads
      │   ├── Spinomantis_elegans_CRH111_R1.fastq.gz
      │   ├── Spinomantis_elegans_CRH111_R2.fastq.gz
      │   ├── Boophis_burgeri_CRH0481_R1.fastq.gz
      │   ├── Boophis_burgeri_CRH0481_R2.fastq.gz
      │   ├── Aglyptodactylus_securifer_CRH1644_R1.fastq.gz
      │   ├── Aglyptodactylus_securifer_CRH1644_R2.fastq.gz
      │   ├── Mantidactylus_femoralis_CRH2340_R1.fastq.gz
      │   └── Mantidactylus_femoralis_CRH2340_R2.fastq.gz
      ├── target_markers.fa
      ├── file_rename.csv
      ├── decontamination_files.txt
      └── configuration-file.txt


After the reads are organized, PhyloCap will create the "processed-reads" directory that contain the reads from different processing steps, where which sets of reads that are saved can be selected in the configuration file. 

     /Project_Name
      ├── /organized-reads
      │   ├── Spinomantis_elegans_CRH111_L001_READ1.fastq.gz
      │   ├── Spinomantis_elegans_CRH111_L001_READ2.fastq.gz
      │   ├── Boophis_burgeri_CRH0481_L001_READ1.fastq.gz
      │   ├── Boophis_burgeri_CRH0481_L001_READ2.fastq.gz
      │   ├── Aglyptodactylus_securifer_CRH1644_L001_READ1.fastq.gz
      │   ├── Aglyptodactylus_securifer_CRH1644_L001_READ2.fastq.gz
      │   ├── Mantidactylus_femoralis_CRH2340_L001_READ1.fastq.gz
      │   └── Mantidactylus_femoralis_CRH2340_L001_READ2.fastq.gz
      ├── /processed-reads
      │   ├── adaptor-removed-reads
      │   ├── decontaminated-reads
      │   ├── pe-merged-reads
      │   └── spades-assembly
      ├── target_markers.fa
      ├── file_rename.csv
      ├── decontamination_files.txt
      └── configuration-file.txt

After assembly, PhyloCap will create a "data-analysis" directory that contains the draft assemblies. The "data-analysis" folder will be the main products of the pipeline that include the raw assembled contigs ("draft-assemblies"), consensus assemblies ("consensus-assemblies"), iupac SNP called assembled ("iupac-assemblies") and haplocontig assemblies ("haplo-assemblies"). 

     /Project_Name
      ├── /organized-reads
      ├── /processed-reads
      │   ├── adaptor-removed-reads
      │   ├── decontaminated-reads
      │   ├── pe-merged-reads
      │   └── spades-assembly
      ├── /data-analysis
      │   └── draft-assemblies
      ├── target_markers.fa
      ├── file_rename.csv
      ├── decontamination_files.txt
      └── configuration-file.txt

