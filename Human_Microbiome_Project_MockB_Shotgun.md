```
Instrument:  PacBio RS II
Chemistry:  C2 & C3
Enzyme: P4 & P5
P4-C2 and P5-C3 both collected as indicated below.
```

Just as the de novo assembly of individual genomes is dramatically improved by applying the long read lengths of SMRT® Sequencing, the assembly of metagenomes should also benefit from these advances with significant improvements to delineate between members of the community. As a proof of concept to study this hypothesis, Pacific Biosciences has sequenced a mock community from the Human Microbiome Project and assembled the data using the same algorithm used to assemble single microbial genomes, [HGAP](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/HGAP).

Posted here is shotgun sequencing data from the Mock Community B sample from the Human Microbiome Project. These files contain the sequencing read data only, not an assembly. The data has been broken into several sets to keep the file size somewhat reasonable. Some preliminary example results of the assembly are also shown at the bottom of the page.

The mock community was obtained through BEI Resources, NIAID, NIH as part of the Human Microbiome Project: Genomic DNA from Microbial Mock Community B (Even, High Concentration), v5.1H, for Whole Genome Shotgun Sequencing, HM-276D.  http://www.beiresources.org/Catalog/otherProducts/HM-276D.aspx

### Data files:
* [Set 1 (7 SMRT Cells using P4-C2)](https://s3.amazonaws.com/datasets.pacb.com/Human_microbiome_mockB/hmp_set1.tar.gz) (43 Gb tar.gz)
* [Set 2 (7 SMRT Cells using P4-C2)](https://s3.amazonaws.com/datasets.pacb.com/Human_microbiome_mockB/hmp_set2.tar.gz/hmp_set2.tar.gz) (30 Gb tar.gz)
* [Set 3 (7 SMRT Cells using P4-C2)](https://s3.amazonaws.com/datasets.pacb.com/Human_microbiome_mockB/hmp_set3.tar.gz/hmp_set3.tar.gz) (28 Gb tar.gz)
* [Set 4 (6 SMRT Cells using P4-C2)](https://s3.amazonaws.com/datasets.pacb.com/Human_microbiome_mockB/hmp_set4.tar.gz/hmp_set4.tar.gz) (25 Gb tar.gz)
* [Set 5 (8 SMRT Cells using P5-C3)](https://s3.amazonaws.com/datasets.pacb.com/Human_microbiome_mockB/hmp_set5.tar.gz/hmp_set5.tar.gz) (35 Gb tar.gz)
* [Set 6 (7 SMRT Cells using P5-C3)](https://s3.amazonaws.com/datasets.pacb.com/Human_microbiome_mockB/hmp_set6.tar.gz/hmp_set6.tar.gz) (29 Gb tar.gz)
* [Set 7 (7 SMRT Cells using P5-C3)](https://s3.amazonaws.com/datasets.pacb.com/Human_microbiome_mockB/hmp_set7.tar.gz/hmp_set7.tar.gz) (20 Gb tar.gz)

### SMRT Cell summary statistics:
<table>
<tr><th>Data file</th><th>Sample Name</th><th>Binding Tube</th><th>Polymerase</th><th>Chemistry</th><th>Acq Time</th><th>Post-Filter  # Subreads</th><th>Post-Filter # Bases</th></tr>
 <tr><td>hmp_set1</td><td>BEI high even metagenomic_50 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>86148</td><td>379137670</td></tr>
 <tr><td>hmp_set1</td><td>BEI high even metagenomic_50 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>81868</td><td>360470933</td></tr>
 <tr><td>hmp_set1</td><td>BEI high even metagenomic_50 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>74202</td><td>325257630</td></tr>
 <tr><td>hmp_set1</td><td>BEI high even metagenomic_50 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>56766</td><td>239910920</td></tr>
 <tr><td>hmp_set1</td><td>BEI high even metagenomic_75 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>77952</td><td>334252160</td></tr>
 <tr><td>hmp_set1</td><td>BEI high even metagenomic_75 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>84656</td><td>403816210</td></tr>
 <tr><td>hmp_set1</td><td>BEI high even metagenomic_75 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>96587</td><td>478724129</td></tr>
 <tr><td>hmp_set2</td><td>BEI high even metagenomic_75 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>88561</td><td>426776736</td></tr>
 <tr><td>hmp_set2</td><td>BEI high even metagenomic_25 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>60997</td><td>277183852</td></tr>
 <tr><td>hmp_set2</td><td>BEI high even metagenomic_25 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>53994</td><td>236239138</td></tr>
 <tr><td>hmp_set2</td><td>BEI high even metagenomic_25 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>37144</td><td>153559945</td></tr>
 <tr><td>hmp_set2</td><td>BEI high even metagenomic_25 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>16972</td><td>71041660</td></tr>
 <tr><td>hmp_set2</td><td>BEI high even metagenomic_50nM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>82662</td><td>330381041</td></tr>
 <tr><td>hmp_set2</td><td>BEI high even metagenomic_50nM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>68918</td><td>252186962</td></tr>
 <tr><td>hpm_set3</td><td>BEI high even metagenomic_50nM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>72172</td><td>263299931</td></tr>
 <tr><td>hmp_set3</td><td>BEI high even metagenomic_50nM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>82525</td><td>326780667</td></tr>
 <tr><td>hmp_set3</td><td>BEI high even metagenomic_50nM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>71059</td><td>268035345</td></tr>
 <tr><td>hmp_set3</td><td>BEI high even metagenomic_50nM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>64942</td><td>261233340</td></tr>
 <tr><td>hmp_set3</td><td>BEI high even metagenomic_50nM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>180</td><td>45375</td><td>176070055</td></tr>
 <tr><td>hmp_set3</td><td>BEI high even metagenomic_50 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>120</td><td>57429</td><td>197140754</td></tr>
 <tr><td>hmp_set3</td><td>BEI high even metagenomic_50 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>120</td><td>36045</td><td>124101501</td></tr>
 <tr><td>hmp_set4</td><td>BEI high even metagenomic_50 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>120</td><td>54251</td><td>216380686</td></tr>
 <tr><td>hmp_set4</td><td>BEI high even metagenomic_50 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>120</td><td>79171</td><td>308755441</td></tr>
 <tr><td>hmp_set4</td><td>BEI high even metagenomic_50 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>120</td><td>60845</td><td>237953531</td></tr>
 <tr><td>hmp_set4</td><td>BEI high even metagenomic_50 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>120</td><td>82003</td><td>317202529</td></tr>
 <tr><td>hmp_set4</td><td>BEI high even metagenomic_50 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>120</td><td>79972</td><td>316034059</td></tr>
 <tr><td>hmp_set4</td><td>BEI high even metagenomic_50 pM</td><td>BEI high even metagenomic_bt_1</td><td>P4</td><td>C2</td><td>120</td><td>72257</td><td>274021988</td></tr>
 <tr><td>hmp_set5</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>71388</td><td>383313431</td></tr>
 <tr><td>hmp_set5</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>71115</td><td>373244879</td></tr>
 <tr><td>hmp_set5</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>70456</td><td>366785650</td></tr>
 <tr><td>hmp_set5</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>69065</td><td>357261288</td></tr>
 <tr><td>hmp_set5</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>66999</td><td>346936491</td></tr>
 <tr><td>hmp_set5</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>70243</td><td>349011680</td></tr>
 <tr><td>hmp_set5</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>68937</td><td>337872541</td></tr>
 <tr><td>hmp_set5</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>65010</td><td>320675096</td></tr>
 <tr><td>hmp_set6</td><td>BEI high even metagenomic_50pM</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>80562</td><td>381691078</td></tr>
 <tr><td>hmp_set6</td><td>BEI high even metagenomic_50pM</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>66540</td><td>324761102</td></tr>
 <tr><td>hmp_set6</td><td>BEI high even metagenomic_50pM</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>78035</td><td>371404939</td></tr>
 <tr><td>hmp_set6</td><td>BEI high even metagenomic_50pM</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>73278</td><td>349280176</td></tr>
 <tr><td>hmp_set6</td><td>BEI high even metagenomic_50pM</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>61150</td><td>289192246</td></tr>
 <tr><td>hmp_set6</td><td>BEI high even metagenomic_50pM</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>66913</td><td>314699834</td></tr>
 <tr><td>hmp_set6</td><td>BEI high even metagenomic_50pM</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>63319</td><td>291515819</td></tr>
 <tr><td>hmp_set7</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>58617</td><td>262376178</td></tr>
 <tr><td>hmp_set7</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>59557</td><td>266423085</td></tr>
 <tr><td>hmp_set7</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>43703</td><td>196536274</td></tr>
 <tr><td>hmp_set7</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>49685</td><td>224514646</td></tr>
 <tr><td>hmp_set7</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>44409</td><td>209207825</td></tr>
 <tr><td>hmp_set7</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>40569</td><td>181415565</td></tr>
 <tr><td>hmp_set7</td><td>BEI high even metagenomic_</td><td>BEI high even metagenomic_bt_2</td><td>P5</td><td>C3</td><td>150</td><td>35858</td><td>162613189</td></tr>
</table>

The preliminary results of this analysis are promising, and the assemblies produced generally display improved contiguity as compared to publicly available, short-read data sets and assemblies. Additionally, the use of epigenetic information to make associations between contigs may make it possible to further improve the shotgun metagenome assembly. This approach would serve as a novel validation method provided only with PacBio sequencing, which can detect epigenetic modifications during single-molecule sequencing. We expect that using methylation data to make associations between contigs will prove more reliable than other strategies, such as binning by GC content, since the methylation profiles of different species within the community should follow a fundamental biological principle to be consistent across the genome. .

Some example results of the shotgun metagenome assembly are represented in the figures below, comparing PacBio preliminary results to MetaVelvet assemblies using Illumina&reg; data. (Illumina benchmark from [Treangen and Koren et al. MetAMOS: a modular and open source metagenomic assembly and analysis pipeline](http://genomebiology.com/2013/14/1/R2/). MetaVelvet used for comparison because it produced the fewest contigs for the example genomes shown below -- i.e., the best short-read assemblies are used as a comparison below.)

![Assembly comparisons](https://f.cloud.github.com/assets/1156193/2103225/142c5a78-8f69-11e3-9300-6635143de0f3.png)