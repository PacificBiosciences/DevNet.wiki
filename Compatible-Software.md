The following software packages are known to be compatible with PacBio&reg; data, in addition to PacBio's own SMRT&reg; Analysis suite. All packages are believed to be open source or freely available for non-commercial use. See the individual project sites for up-to-date license information. A separate page lists [commercial software](http://pacb.com/community/partner_program/current_partners/).

Know of any other open source software for PacBio data? [Email us](mailto:devnet@pacificbiosciences.com).

Software categories:
* [De novo assembly](#denovo)
* [Structural Variations Detection](#svdetection)
* [Reference-based alignment](#aligners)
* [Consensus and variant calling](#variants)
* [RNA analysis](#RNA)
* [Epigenetic base modifications and methylation](#basemods)
* [Barcoding](#barcoding)
* [Genome Browsers](#browsers)
* [Run QC](#qc)
* [Frameworks and APIs](#frameworks)


### <a name="denovo"></a> _De novo_ assembly
Detailed information on Large Genome Assembly with PacBio Long Reads is published [here]( https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/Large-Genome-Assembly-with-PacBio-Long-Reads)

* [Falcon](https://github.com/PacificBiosciences/falcon): An experimental diploid assembler, tested on ~100 Mb genomes
* [Canu]( https://github.com/marbl/canu): Canu is a fork of the Celera Assembler designed for high-noise single-molecule sequencing 
* [MHAP]( http://mhap.readthedocs.org/en/stable/): This is a reference implementation of a probabilistic sequence overlapping algorithm. Designed to efficiently detect all overlaps between noisy long-read sequence data. It efficiently estimates Jaccard similarity by compressing sequences to their representative fingerprints composed on min-mers (minimum k-mer).
* [HGAP](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/HGAP): hierarchical genome assembler for PacBio long reads only. Bundled in SMRT Analysis since v1.4
* [HBAR-DTK](https://github.com/PacificBiosciences/HBAR-DTK): Hierarchical-Based AssembleR Development ToolKit, recommended for advanced users only
* [ALLORA](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/ALLORA): a long read assembler for PacBio long reads alone. Available only in SMRT Analysis. Since v1.0.
* [Celera® Assembler](http://sourceforge.net/projects/wgs-assembler/): Celera® Assembler 8.1 now offers a way to directly assemble subreads
* [Sprai](http://zombie.cb.k.u-tokyo.ac.jp/sprai/index.html): A preassembly-based assembler that aims to generate longer contigs
* [PBcR self-correction]( http://sourceforge.net/projects/wgs-assembler/#Self-Correction_With_C2_Sequences_.28or_newer.29): A mode within PBcR (aka pacBioToCA) to do self-correction in the same style as HGAP. Celera® Assembler 8.2 uses the MHAP algorithm for faster overlap calculation during the self-correction phase.
* [pacBioToCA + Celera&reg; Assembler](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/pacBioToCA): A scalable hybrid assembly to combine PacBio long reads with Illumina&reg;, 454, Sanger, Ion Torrent or CCS. Bundled in SMRT Analysis from v1.3.3
* [ECTools]( https://github.com/jgurtowski/ectools): A set of tools for hybrid assembly. It that contigs instead of short reads for correction.
* [SPAdes](http://bioinf.spbau.ru/spades): True hybrid assembler, PacBio with Illumina or Ion Torrent; small(er) genomes only
* [Cerulean]( http://sourceforge.net/projects/ceruleanassembler/): Ceruleanis a hybrid assembly. It starts with an assembly graph from Abyss and extends contigs by resolving bubbles in the graph using PacBio long reads. Was successfully run on genomes <100 Mb.
* [dbg2olc]( https://sites.google.com/site/dbg2olc/): dbg2olc is a hybrid assembly which uses Illumina contigs as anchors to build an overlap graph with PacBio reads, allowing very fast performance
* [ALLPATHS-LG](http://www.broadinstitute.org/software/allpaths-lg/blog/): hybrid assembler for PacBio long reads plus Illumina mate pairs plus Illumina jumping libraries
* [AHA](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/AHA): A hybrid assembler to scaffold existing contigs and fill gaps. Available only in SMRT Analysis. Since v1.0
* [PBJelly 2](http://sourceforge.net/projects/pb-jelly/): Gap filling and scaffolding for large genomes
* [MIRA](http://sourceforge.net/apps/mediawiki/mira-assembler/index.php?title=Main_Page): _de novo_ assembler

### <a name="svdetection"></a> Structural Variations Calling

* [Sniffles](https://github.com/fritzsedlazeck/Sniffles/): Calls all types of structural variants using evidence from split-read alignments, high-mismatch regions, and coverage analysis.

* [SMRT-SV](https://github.com/EichlerLab/pacbio_variant_caller/): Calls insertions, deletions, and inversions using a local assembly approach.



### <a name="RNA"></a> RNA Analysis
* [Iso-Con](https://github.com/ksahlin/IsoCon): for targeted Iso-Seq only. IsoCon is a tool for deriving finished transcripts from Iso-Seq reads. Input is a set of full-length-non-chimeric reads in fasta format and the CCS base call values as a bam file. The output is a set of predicted transcripts.

* [Cupcake](https://github.com/Magdoll/cDNA_Cupcake): accompanying scripts for official Iso-Seq1, 2, and 3 output analysis.

* [TAMA](https://github.com/GenomeRIK/tama): suite of downstream analysis scripts, including collapsing and merging transcript data. See [TAMA wiki](https://github.com/GenomeRIK/tama/wiki) for more details.

* [SQANTI, a Iso-Seq QC and analysis software](https://bitbucket.org/ConesaLab/sqanti) that can take long read output from either Iso-Seq, IDP, TAPIS, etc, and combine with short read, reference genome, annotations, to give a comprehensive description of the dataset. [preprint](http://biorxiv.org/content/early/2017/03/18/118083)

* [TAPPAS for isoform analysis and visualization](http://www.tappas.org), to be used after data has been cleaned up with SQANTI.

* [lncRNA Discovery Pipeline](https://bitbucket.org/arrigonialberto/lncrnas-pipeline): Python scripts for using two ncRNA classifiers (CPAT and PLEK) for discovering long ncRNAs in Iso-Seq data.

* [ANGEL](https://github.com/PacificBiosciences/ANGEL): Python library for doing both error-free and error-tolerant Open Reading Frame prediction

* [Cogent](https://github.com/Magdoll/Cogent): Genome Reconstruction using Iso-Seq data only, without a reference genome.

* [SpliceMap-LSC-IDP pipeline](https://www.healthcare.uiowa.edu/labs/au/IDP/): developed by Kin Fai Au's lab, a hybrid (long + short read) error correction and quantification software for transcriptome data.

* [IDP-fusion](https://github.com/jason-weirather/IDP-fusion-release-1): a fusion detection finder using both long & short reads (hybrid).



### <a name="aligners"></a> Reference-based alignment
* [BLASR](https://github.com/PacificBiosciences/blasr): bundled in SMRT Analysis from v1.0
* [bwa-sw](http://bio-bwa.sourceforge.net/): Burrows-Wheeler aligner with Smith-Waterman 

### <a name="variants"></a> Consensus and variant calling
* [Quiver](https://github.com/PacificBiosciences/GenomicConsensus): bundled in SMRT Analysis from v1.4
* [GATK Haplotype Caller](http://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_sting_gatk_walkers_haplotypecaller_HaplotypeCaller.html): may require some parameter tweaking
* [GATK Unified Genotyper](http://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_sting_gatk_walkers_genotyper_UnifiedGenotyper.html): bundled in SMRT Analysis since v1.3.0
* [LoFreq](http://csb5.github.io/lofreq/): Low frequency variant caller. Recommended to switch off BAQ computation with -B. Calls all known mutations in
[the HBV amplicons data-set](https://github.com/PacificBiosciences/DevNet/wiki/HBV-amplicon-sequencing) without false positives starting from 1.15% AF.

### <a name="basemods"></a> Epigenetic base modifications and methylation
* [R-kinetics](https://github.com/PacificBiosciences/R-kinetics): R package for kinetic analysis
* [MotifMaker](https://github.com/PacificBiosciences/MotifMaker): bundled in SMRT Analysis since v1.3.3
* [motif-finding](https://github.com/PacificBiosciences/motif-finding): R code for motif analysis
* [kineticsTools](https://github.com/PacificBiosciences/kineticsTools): Python code for kinetic analysis

### <a name="barcoding"></a> Barcoding
* [PBBarcode](https://github.com/PacificBiosciences/DevNet/wiki/Find-Barcodes-in-CCS-Reads): Barcode sequences and Python scripts. Replaced by barcode scripts in SMRT Analysis v1.4.

### <a name="browsers"></a> Genome Browsers
* [SMRT View](SMRT-View): PacBio's Genome Browser for SMRT Sequencing data. Explore and interact with Resequencing, _De novo_, Base Modification and Identification, Motif Analysis, cDNA, Single Molecule and Barcoding experiment results
* [IGV](http://www.broadinstitute.org/igv/): Integrative Genome Viewer from the Broad Institute
* [Tablet](http://bioinf.scri.ac.uk/tablet/): Next Generation Sequence Assembly Visualization

### <a name="qc"></a> Run QC
* [PacBioEDA](https://github.com/TomSkelly/PacBioEDA): QC tools and scripts
* [FastQC](http://www.bioinformatics.bbsrc.ac.uk/projects/fastqc/): from the Celera Assembler team
* [stsPlots.R](https://github.com/PacificBiosciences/stsPlots): R package to generate plots for troubleshooting

### <a name="frameworks"></a> Frameworks and APIs
* [pbh5tools](https://github.com/PacificBiosciences/PacBioFx/tree/master/tools/pbh5tools): Python file APIs and scripts for accessing PacBio base files (bas.h5) and alignment files (cmp.h5)
* [R-pbh5](https://github.com/PacificBiosciences/R-pbh5): R API for accessing PacBio alignment files (cmp.h5)
* [bas.h5 Java API](http://pacificbiosciences.com/devnet/files/software/hdf-java-api/1.2.2.1/com.pacbio.hdf5api-1.2.2.1.zip) ([user guide](http://pacificbiosciences.com/devnet/files/software/hdf-java-api/1.2.2.1/HDF5%20Java%20API%20User%20Guide.pdf)): Java file API for accessing base files (bas.h5); not maintained recently