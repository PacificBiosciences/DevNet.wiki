_Base modification detection and motif analysis are included in SMRT&reg; Analysis v1.3.3 as fully automated data analysis workflows. The pre-release tools described on this page can still be used, but they are no longer necessary for standard analyses._

PacBio&reg; has developed some pre-release tools to look at DNA modification patterns. The initial tools support analysis of changes in single molecule kinetics between a case and a control:

Case-control resequencing: DNA from the same organism is resequenced in both methylated and unmethylated form. For example, native DNA from a genome could constitute the case sample, and a whole-genome amplified library could constitute the control sample. DNA polymerization kinetics are then compared directly between read positions aligned to the reference. See [Flusberg et al., 2010](http://www.nature.com/nmeth/journal/v7/n6/full/nmeth.1459.html) for a demonstration of results from this method.

GitHub project: [R-Kinetics](https://github.com/PacificBiosciences/R-kinetics)   
Documentation: [R-Kinetics](https://github.com/PacificBiosciences/R-kinetics/blob/master/analysis.pdf?raw=true)
