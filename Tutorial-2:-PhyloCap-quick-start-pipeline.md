After PhyloCap and its dependencies are install, you can either use one of R scripts set up with the functions pre-filled (and SnakeMake in the future to manage job submissions), called "workflows", or create your own pipeline by selecting different combinations of functions (see Tutorial 3 for the advances usage). 

1) For the quick-start R script, you first need to follow Tutorial 1 in setting up your working directory and configuration files. Initially, you should have the following files before you begin: 


```
     /Project_Name
      ├── workflows/
      ├── your_target_markers.fa
      ├── file_rename.csv
      └── decontamination_database.csv
```

2) Some things that should be done before running the workflows is making sure your files downloaded properly and completely from the sequencing center. This should be done quickly to ensure the center still has your data in case something goes wrong in the file transfer. PhyloCap provides two functions for this check: checkMD5() and checkFileSize(). 

First, checkMD5() will compare the MD5 hash sequence (a unique sequence of characters your file will have) provided by the sequencing center (most should do this) with the actual hash sequence calculated from the file. The function here will use the "md5" program that included with all Unix-based operating systems, and if not it can be installed separately for any OS. To run the function: 

```R
checkMD5(read.directory = NULL,
         md5.file.name = NULL,
         md5.type = c("single-file", "many-files"),
         output.name = "md5-check",
         overwrite = FALSE) 
```





utility.checkFileSize = function(read.directory = NULL,
                                check.file = NULL,
                                output.name = "read-fileSize",
                                overwrite = FALSE)


# Workflow 1

2) Once everything is ready, you can run the pipeline with the command line "Rscript" function after activating the PhyloCap anaconda environment, which is especially necessary for cluster environments that lack a GUI. This command can be placed in a job script along with the PhyloCap anaconda environment activation. 

```bash

conda activate PhyloCap

Rscript workflow-1_preprocess.R
```

Alternatively, you can open "workflow-1_preprocess.R" and the subsequent workflows and run the R script function-by-function in your favorite R IDE (e.g. stock R, RStudio). 

3) Snake make pipeline with job management coming soon. 


4) The results you should expect are as follows: 

If "organize.reads" is set to TRUE in the configuration file, and the file_rename.csv file is provided, PhyloCap will create the "processed-reads" directory that contain the reads from different processing steps, where which sets of reads that are saved can be selected in the configuration file. The following will be generated in the first step of the pipeline: 

```
     /Project_Name
      ├── /processed-reads
      ├───── /organized-reads
      │          ├── Spinomantis_elegans_CRH111_R1.fastq.gz
      │          ├── Spinomantis_elegans_CRH111_R2.fastq.gz
      │          ├── Boophis_burgeri_CRH0481_R1.fastq.gz
      │          ├── Boophis_burgeri_CRH0481_R2.fastq.gz
      │          ├── Aglyptodactylus_securifer_CRH1644_R1.fastq.gz
      │          ├── Aglyptodactylus_securifer_CRH1644_R2.fastq.gz
      │          ├── Mantidactylus_femoralis_CRH2340_R1.fastq.gz
      │          └── Mantidactylus_femoralis_CRH2340_R2.fastq.gz
      ├── target_markers.fa
      ├── file_rename.csv
      ├── decontamination_files.txt
      └── configuration-file.txt
```

Next, if the decontamination function is used, PhyloCap will download the relevant contaminations to the "contaminant-references" folder in the main directory. 

```
     /Project_Name
      ├── /contaminant-references
      ├── /processed-reads
      ├───── /organized-reads
      ├── target_markers.fa
      ├── file_rename.csv
      ├── decontamination_files.txt
      └── configuration-file.txt
```

After the reads are organized and decontamination genomes are downloaded, PhyloCap will create additional analysis folders in "processed-reads" directory that contain the reads from different processing steps, where which sets of reads that are saved can be selected in the configuration file. 

```
     /Project_Name
      ├── /contaminant-references
      ├── /processed-reads
      │   ├── /organized-reads
      │   ├── /adaptor-removed-reads
      │   ├── /decontaminated-reads
      │   ├── /pe-merged-reads
      │   └── /spades-assembly
      ├── target_markers.fa
      ├── file_rename.csv
      ├── decontamination_files.txt
      └── configuration-file.txt
```

After assembly, PhyloCap will create a "data-analysis" directory that contains the draft assemblies. The "data-analysis" folder will be the main products of the pipeline that include the raw assembled contigs ("draft-assemblies"), consensus assemblies ("consensus-assemblies"), iupac SNP called assembled ("iupac-assemblies") and haplocontig assemblies ("haplo-assemblies"). 


```
     /Project_Name
      ├── /contaminant-references
      ├── /processed-reads
      │   ├── /organized-reads
      │   ├── /adaptor-removed-reads
      │   ├── /decontaminated-reads
      │   ├── /pe-merged-reads
      │   └── /spades-assembly
      ├── /data-analysis
      │   └── /draft-assemblies
      ├── target_markers.fa
      ├── file_rename.csv
      ├── decontamination_files.txt
      └── configuration-file.txt
```

The final steps of the pipeline will match your sequence capture targets to your chosen directory of assembled contigs. With the matched targets, PhyloCap will align and trim alignments of the targets and finally run gene trees. The directory structure should have the following:


```
     /Project_Name
      ├── /contaminant-references
      ├── /processed-reads
      ├── /data-analysis
      │   ├── /matched-targets
      │   ├── /alignments
      │   ├── /trimmed-alignments
      │   ├── /gene-trees
      │   └── /concatenation-trees
      ├── target_markers.fa
      ├── file_rename.csv
      ├── decontamination_files.txt
      └── configuration-file.txt
```
