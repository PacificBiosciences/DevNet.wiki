Genotypic testing of chronic viral infections is an important part of patient therapy and requires assays capable of detecting the entire spectrum of viral mutations. Most genotypic assays are CE-based and offered as CLIA-validated Lab Developed Tests (LDTs). Single Molecule, Real-Time (SMRT®) sequencing offers several advantages to CE, including superior resolution of mixed populations and long read lengths capable of spanning entire viral protein coding regions.

We examined detection sensitivity of SMRT sequencing to detect very low level mixtures of known resistance-associated mutations in the Polymerase Gene (P) of HBV. Three mutations were introduced into HBV plasmids by site-directed mutagenesis. Two amplicons (575 bp and 1,389bp) were generated for both wildtype and mutant plasmids, which were purified, normalized, and mixed by serial dilution at 20%, 10%, 5%, 2.5%, 1.25%, 0.62%, 0.31%, 0.16%, and 0.08% frequencies.  SMRTbell™ libraries were constructed and sequenced using standard Pacific Biosciences® C2 chemistry and protocols.

This data set includes the alignment files in SAM format for both amplicons:

* [HBV 575bp Amplicon](http://files.pacb.com/datasets/secondary-analysis/hbv_amplicon/hbv_575bp_sam_files.tar.gz) (125 MB) includes one SAM file for each mix
* [HBV 1389bp Amplicon](http://files.pacb.com/datasets/secondary-analysis/hbv_amplicon/hbv_1389bp_sam_files.tar.gz) (93 MB) includes one SAM file for each mix

Sample abbreviations table:
===========================
Abbreviations have been used in all the file names to identify the sample mix and the following table shows the mix code:

   =====================================
   Source  Species Mix     1389bp  575bp
   =====================================
   NCGM    HBV     0%      1L      1S
   NCGM    HBV     0.08%   2L      2S
   NCGM    HBV     0.16%   3L      3S
   NCGM    HBV     0.31%   4L      4S
   NCGM    HBV     0.63%   5L      5S
   NCGM    HBV     1.25%   6L      6S
   NCGM    HBV     2.50%   7L      7S
   NCGM    HBV     5%      8L      8S
   NCGM    HBV     10%     9L      9S
   NCGM    HBV     20%     10L     10S
   NCGM    HBV     100%    11L     11S
  =====================================

For example:
m45min_575bp_11s_aligned_reads.sam  ===> 2 * 45 min movie, 575bp amplicon, 11S (100% mutant mix sample)
m90min_1389bp_9l_aligned_reads.sam  ===> 1 * 90 min movie, 1389bp amplicon, 9L (10% mutant mix sample)
