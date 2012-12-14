The following software packages are known to be compatible with PacBio&reg; data. They're all open source or freely available for non-commercial use. A separate page lists [commercial software](http://pacb.com/products/partner_products/).

### _De novo_ assembly
* [HGAp reference implementation](https://github.com/PacificBiosciences/DevNet/wiki/Hierarchical-Genome-Assembly-Process-(HGAp\)): hierarchical genome assembler for PacBio long reads only
* [PBJelly](http://sourceforge.net/projects/pb-jelly/): gap filling for large genomes
* [pacBioToCA + Celera Assembler](http://sourceforge.net/apps/mediawiki/wgs-assembler/index.php?title=PacBioToCA): scalable hybrid assembly to combine PacBio long reads with Illumina&reg;, 454, Sanger, Ion Torrent or CCS
* [MIRA](http://sourceforge.net/apps/mediawiki/mira-assembler/index.php?title=Main_Page): de novo assembler
* [ALLPATHS-LG](http://www.broadinstitute.org/software/allpaths-lg/blog/): hybrid assembler for PacBio long reads plus Illumina mate pairs plus Illumina jumping libraries

### Reference-based alignment
* [BLASR](https://github.com/PacificBiosciences/blasr)
* [bwa-sw](http://bio-bwa.sourceforge.net/)

### Consensus and variant calling
* Quiver
* GATK Haplotype Caller
* GATK Unified Genotyper

### Base modification and analysis
* MotifFinder
* R-kinetics

### Barcoding
* PBBarcode

### Run QC
* PacBioEDA
* FastQC
* stsPlots.R

### Frameworks and APIs
* PacBioFx
* pbh5tools
* R-pbh5
* bas.h5 Java API