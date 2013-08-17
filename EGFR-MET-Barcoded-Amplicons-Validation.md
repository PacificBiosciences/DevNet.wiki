```
Instrument:  PacBio RS/RSII
Chemistry:  C2
Enzyme: C2 & P4
```

### Summary
This dataset consists of two SMRT Cells with two movies each in bas.h5 format (C2C2) or two SMRT Cells with 3 bax.h5 movies each (P4C2).  Each target amplicon in the EGFR-MET Fluidigm Array is barcoded with a different barcode pair from the standard PacBio 16bp barcode set (48 pairs).  

Validation for barcodes can be done by resequencing these data against the EGFR_MET reference dataset.  Each barcode should map to only a single target amplicon.  

### Related Topics
* [Detailed tutorial using the EGFR-MET dataset](https://github.com/PacificBiosciences/DevNet/wiki/EGFR-MET-amplicons)
* [General overview on Barcoding](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/Barcoding)

### Download Datasets

Secondary Analysis Data
* [RS C2C2 SMRT Cells](https://s3.amazonaws.com/files.pacb.com/datasets/secondary-analysis/fluidigm-egfr/barcoded/egfr_met_c2c2_barcoded.tgz).
* [RSII P4C2 SMRT Cell1](https://s3.amazonaws.com/files.pacb.com/datasets/secondary-analysis/fluidigm-egfr/barcoded/EGFR_MET_Barcode_P4C2_0007.tar.gz).
* [RSII P4C2 SMRT Cell2](https://s3.amazonaws.com/files.pacb.com/datasets/secondary-analysis/fluidigm-egfr/barcoded/EGFR_MET_Barcode_P4C2_0008.tar.gz).