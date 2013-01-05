The following software packages are known to be compatible with PacBio&reg; data. They're all open source or freely available for non-commercial use. A separate page lists [commercial software](http://pacb.com/products/partner_products/).

### _De novo_ assembly
* [HGAP reference implementation](https://github.com/PacificBiosciences/DevNet/wiki/Hierarchical-Genome-Assembly-Process-(HGAP\)): hierarchical genome assembler for PacBio long reads only
* [PBJelly](http://sourceforge.net/projects/pb-jelly/): gap filling for large genomes
* [pacBioToCA + Celera Assembler](http://sourceforge.net/apps/mediawiki/wgs-assembler/index.php?title=PacBioToCA): scalable hybrid assembly to combine PacBio long reads with Illumina&reg;, 454, Sanger, Ion Torrent or CCS. Bundled in SMRT Analysis from v1.3.3
* [MIRA](http://sourceforge.net/apps/mediawiki/mira-assembler/index.php?title=Main_Page): _de novo_ assembler
* [ALLPATHS-LG](http://www.broadinstitute.org/software/allpaths-lg/blog/): hybrid assembler for PacBio long reads plus Illumina mate pairs plus Illumina jumping libraries

### Reference-based alignment
* [BLASR](https://github.com/PacificBiosciences/blasr): bundled in SMRT Analysis from v1.0
* [bwa-sw](http://bio-bwa.sourceforge.net/)

### Consensus and variant calling
* [Quiver](https://github.com/PacificBiosciences/GenomicConsensus): bundled in SMRT Analysis from v1.4
* [GATK Haplotype Caller](http://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_sting_gatk_walkers_haplotypecaller_HaplotypeCaller.html)
* [GATK Unified Genotyper](http://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_sting_gatk_walkers_genotyper_UnifiedGenotyper.html): bundled in SMRT Analysis since v1.3.0

### Epigenetic base modifications and methylation
* [R-kinetics](https://github.com/PacificBiosciences/R-kinetics): R package for kinetic analysis
* [MotifMaker](https://github.com/PacificBiosciences/MotifMaker): bundled in SMRT Analysis since v1.3.3
* [motif-finding](https://github.com/PacificBiosciences/motif-finding): R code for motif analysis
* [kineticsTools](https://github.com/PacificBiosciences/kineticsTools)

### Barcoding
* [PBBarcode](https://github.com/PacificBiosciences/DevNet/wiki/Find-Barcodes-in-CCS-Reads): Barcode sequences and scripts. Replaced by barcode scripts in SMRT Analysis v1.4.

### Run QC
* [PacBioEDA](https://github.com/TomSkelly/PacBioEDA)
* [FastQC](http://www.bioinformatics.bbsrc.ac.uk/projects/fastqc/): from the Celera Assembler team
* [stsPlots.R](http://www.smrtcommunity.com/Share/Code?id=a1q70000000GrODAA0&strRecordTypeName=Code)

### Frameworks and APIs
* [pbh5tools](https://github.com/PacificBiosciences/PacBioFx/tree/master/tools/pbh5tools)
* [R-pbh5](https://github.com/PacificBiosciences/R-pbh5)
* [bas.h5 Java API](http://pacificbiosciences.com/devnet/files/software/hdf-java-api/1.2.2.1/com.pacbio.hdf5api-1.2.2.1.zip) ([user guide](http://pacificbiosciences.com/devnet/files/software/hdf-java-api/1.2.2.1/HDF5%20Java%20API%20User%20Guide.pdf))