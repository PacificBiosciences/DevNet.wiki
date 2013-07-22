```
Instrument:  PacBio RS
Chemistry:  C2
Enzyme: C2
```

### Summary
This dataset consists of two SMRT cells with two movies each in bas.h5 format.  Each target amplicon in the EGFR-MET Fluidigm Array is barcoded with a different barcode pair from the standard PacBio 16bp barcode set (48 pairs).  

Validation for barcodes can be done by resequencing these data against the EGFR_MET reference dataset.  Each barcode should map to only a single target amplicon.  

### Related Topics
* [Detailed tutorial using the EGFR-MET dataset](https://github.com/PacificBiosciences/DevNet/wiki/EGFR-MET-amplicons)
* [General overview on Barcoding](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/Barcoding)

### Download Datasets

Secondary Analysis Data
* The data can be downloaded [here](https://s3.amazonaws.com/files.pacb.com/datasets/secondary-analysis/fluidigm-egfr/barcoded/egfr_met_xlc2_barcoded.tgz).