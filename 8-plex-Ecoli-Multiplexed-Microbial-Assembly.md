## Summary
This dataset was generated for testing multiplexed microbial assembly applications.  

## Template Preparation
Template preparation for these samples followed the [procedure checklist found here](http://www.pacb.com/wp-content/uploads/Procedure-Checklist-Preparing-SMRTbell-Libraries-PacBio-Barcoded-Adapters-Multiplex-SMRT-Sequencing.pdf).

## Sequencing
* Sequel System
  * ICS v1.3.1 / SMRT Link v1.3.1
* Chemistry 1.2.1 / Polymerase 1.0
* Movie Time 6 hours

## Results of Sequel System Multiplexed _E.coli_ Assembly

### Sequencing Metrics
* Raw Data from 1 SMRT Cell
* Total Number of Reads 1,192,955
* Total Number of Bases 5.3 Gb
* Average Read Length 4,413 bp
* N50 Read Length 5,692 bp
* Mean Coverage for 8 samples 110X
* Coverage Range 95X - 135X

<img src="https://github.com/PacificBiosciences/Bioinformatics-Training/blob/master/images/demultiplexed_subreads.png" width="400px" height="400px" alt="Subread Distributions after Filtering and Demultiplexing"/>

### Assembly

Data were processed using HGAP4 from SMRT Analysis version 4.0 (per barcode) using default settings, including automatic seed size determination for preassembly, and an expected genome size of 4.6Mb.  Instructions on multiplex HGAP analysis can be found in the [apps-scripts repository.](https://github.com/PacificBiosciences/apps-scripts/blob/master/multiplexHGAP/README.md)  

<img src="https://github.com/PacificBiosciences/Bioinformatics-Training/blob/master/images/assembly_results.png" width="400px" height="400px" alt="Assembly Results"/>

# Raw Data
* [Subreads BAM (barcoded)](https://s3.amazonaws.com/files.pacb.com/datasets/secondary-analysis/e-coli-k12-8-plex/Ecoli_8plex_demo.barcoded.subreads.bam)
* [BAM pb index](https://s3.amazonaws.com/files.pacb.com/datasets/secondary-analysis/e-coli-k12-8-plex/Ecoli_8plex_demo.barcoded.subreads.bam.pbi)
* [Barcode FASTA](https://s3.amazonaws.com/files.pacb.com/datasets/secondary-analysis/e-coli-k12-8-plex/barcodes_8plex.fasta)
