RUn run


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
