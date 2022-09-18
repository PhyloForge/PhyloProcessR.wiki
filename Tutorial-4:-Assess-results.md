This tutorial is a guide to calculating various summary statistics for 1) the cleaned reads; 2) finished assemblies; 3) sample specificity and 4) sample sensitivity.  


# Sample read statistics

This function will calculate some basic statistics of your cleaned reads (e.g., total nucleotides, total gig abases, total read pairs). This function can be run on any folder of reads and the same statistics will be calculated. For the cleaned reads, run the pipeline workflow-1 to completion to obtain directories named for each sample that contain the cleaned reads. You will want to use the "cleaned-reads" directory as these will be free of adaptors, low quality bases/reads, duplicates, and other organism contamination, but not merged or reduced in any other way. If you used another pipeline, what you will need is a main directory that contains sub-directories named for your samples, with the reads in each sub-directory.

Everything is now ready to run the function, which you can do as follows: 

```r

readStats(read.directory = NULL,
          output.name = "read-stats",
          overwrite = FALSE,
          quiet = FALSE)

```

Where the parameters for the function are: 

```
read.directory: your main directory of reads, organized by sub-directories named for each sample containing reads (read1 and read2) within the main directory. 
output.directory: output directory name for raw statistics for each sample and the summary table.
overwrite = TRUE to overwrite output directories
quiet = TRUE to display verbose output

```


# Sample assembly statistics



# Sample Specificity

This function will calculate the specificity for each sample. The specificity is defined as the percent of cleaned reads that map to the target markers from probe capture. 


What is needed to get started: 

1) Run the pipeline workflow-1 to completion to obtain the assembled contigs and folders containing cleaned reads. You will want to use the "cleaned-reads" directory as these will be free of adaptors, low quality bases/reads, duplicates, and other organism contamination, but not merged or reduced in any other way. If you used another pipeline, what you will need is a main directory that contains sub-directories named for your samples, with the reads in each sub-directory.

EXAMPLE

2) The second folder necessary is the "draft-assemblies" sub-directory found in the "data-analysis" main directory. These are assembled contigs from sPades from the PhyloCap pipeline or they can be assembled contigs from any other source. The assembled contig files are named after each sample that should correspond exactly in name to the sub-directories of cleaned reads from above (i.e. no "Sample-Name_contigs.fa", should be "Sample-Name.fa". The PhyloCap pipeline names them in this fashion, ready to use for this function. 

Everything is now ready to run the function, which you can do as follows: 

```r

summary.sampleSpecificity(read.directory = NULL,
                          sub.directory = NULL,
                          target.fasta = NULL,
                          output.name = "sample-specificity",
                          sample.groups = NULL,
                          threads = 1,
                          memory = 1,
                          overwrite = FALSE,
                          quiet = FALSE,
                          bwa.path = NULL,
                          picard.path = NULL,
                          samtools.path = NULL)

```

Where the parameters for the function are: 

```
alignment.directory: directory of your sequence capture alignments 
alignment.format: "phylip" or "fasta"
output.directory: output directory name for your final alignments that include all sequence capture and legacy data
output.format: "phylip" or "fasta"
legacy.directory: directory of your legacy/GenBank alignments 
legacy.format: "phylip"
target.markers: path to the target marker file used for sequence capture. Not the probe file. 
combine.same.sample: TRUE to combine samples with the same name present in both sequence capture and legacy datasets
include.uncaptured.legacy = TRUE to include legacy alignments that have no sequence capture data (default: FALSE)
include.all.together = TRUE to combine the new legacy+sequence capture alignments with the sequence capture only alignments (default: FALSE)
threads = number of threads
memory = amount of memory in GigaBytes
overwrite = TRUE to overwrite output directories
quiet = TRUE to display verbose output
mafft.path = path to mafft
blast.path = path to blast

```

The default output is one directory named "output.directory"-only, which is your chosen output directory with only the legacy markers. IF you set "include.all.together" as TRUE, then you will have a directory named "output.directory"-all, which will contain all the legacy alignments and the sequence capture alignments, replacing the old sequence capture alignments without the added taxa. 

And with that, everything should be ready for downstream trimming and analyses! 


