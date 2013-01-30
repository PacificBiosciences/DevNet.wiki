## Summary
The hierarchical genome assembly process (HGAP) performs _de novo_ assembly using data from a single PacBio® long insert library, potentially achieving greater than 99.999% (Q50) finished accuracy. 

_An implementation of HGAP is included in SMRT(R) Analysis as of v1.4. See the [HGAP training](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/HGAP) page for details on how to use that version._

## Results
Table 1. Example results from assembling bacteria with HGAP and only PacBio long reads from a single library preparation. M. ruber and P. heparinus samples were provided by the Joint Genome Institute. All sequencing was performed at PacBio.

<table>
  <thead>
    <tr>
      <th>Organism&nbsp;</th>
      <th>SMRT Cells&nbsp;</th>
      <th>Expected <br />Contigs</th>
      <th>Actual <br />Contigs&nbsp;</th>
      <th>Genome&nbsp;<br />Size</th>
      <th>Assembled&nbsp;<br />Size</th>
      <th>&nbsp;&nbsp;N50&nbsp;</th>
      <th>Estimated <br />Accuracy</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><i>E. coli</i> K12 MG1655</td>
      <td>8</td>
      <td>1</td>
      <td>2</td>
      <td>4639675</td>
      <td>4656144</td>
      <td>4648564</td>
      <td>99.9995%</td>
    </tr>
    <tr>
      <td><i>M. ruber</i></td>
      <td>4</td>
      <td>1</td>
      <td>3</td>
      <td>3097457</td>
      <td>3122479</td>
      <td>3122479</td>
      <td>99.9996%</td>
    </tr>
    <tr>
      <td><i>P. heparinus DSM2366</i></td>
      <td>7</td>
      <td>1</td>
      <td>1</td>
      <td>5167383</td>
      <td>5170490</td>
      <td>5170490</td>
      <td>99.9995%</td>
    </tr>
  </tbody>
</table>

## Background
Previous approaches for pure PacBio de novo assembly, like pacBioToCA and RS_Allora_Assembly_EC, require two libraries: typically one 10 kb library for continuous long reads (CLR), and one 1 kb library for circular consensus sequencing (CCS) reads. The CCS reads are aligned against the long reads in order to take a consensus and generate very long, highly accurate reads. In addition to requiring two library preps, the CLR plus CCS approach can require many SMRT® Cells to generate sufficient coverage of CCS data.
 
HGAP simplifies the sample preparation process by requiring only a single library prep, which reduces by half the input DNA required. HGAP also reduces the number of SMRT Cells required by using single-pass reads rather than CCS. For example, assemblies using HGAP may use 1/4 to 1/2 as many SMRT Cells as assemblies using CCS. As a result, microbial genome assembly can be performed with less input DNA, with less sample preparation, at lower cost, and in less time. Larger genomes become more feasible because the useful throughput increases.
 
## Methods
HGAP consists of a series of well-defined steps:
* Generate at least 60x coverage (ideally at least 100x coverage) of your target genome using a long insert library with 90 or 120 minute movies
* Choose a subread length threshold such that subreads above the threshold provide about 20x coverage of the genome.
* Filter the base files using the subread length threshold. The file of long subreads constitutes the "seeding reads".
* Use BLASR to map all data against the seeding reads. Use BLASR's "-m 4" option. Set the "bestn" to allow multiple mapped locations; a value in the range of 5 to 12 seems to work well for 20x coverage.
* Process the mapped data, trimming to the boundaries of the seeding reads minus 100 bp.
* Take a consensus of the pre-assembled reads using a partial order alignment or other highly accurate method.
* Feed the pre-assembled reads into an overlap-layout-consensus assembler that can handle very long reads.
* Take the output of the assembler, and treat it as a reference genome. Map all raw data against it using BLASR. Trim at the contig boundaries and take the consensus using Quiver to "polish" the assembly and remove errors.

## Downloads
* [HGAP code and data](http://pacb.com/devnet/files/software/hgap/index.html)
* [HGAP_README.rst](http://pacb.com/devnet/files/software/hgap/HGAP_README.rst)
* [Starcluster_instruction.rst](http://pacb.com/devnet/files/software/hgap/Starcluster_instruction.rst)