```
Instrument:  PacBio RS II
Chemistry:  C2
Enzyme: P4
```

### Summary
This dataset contains the assembly results for Saccharomyces cerevisiae (W303 strain) using data generated using PacBio RS II System and P4-C2 chemistry.

```
Assembly statistics: 30 contigs
Total size: 12.3 Mb
Contig N50 = 777,787 bp
Max contig length = 1.54 Mb
```

[Quiver Polished Assembly] (http://datasets.pacb.com.s3.amazonaws.com/2013/Yeast/HGAP_Assembly/polished_assembly.fasta)

### Download Dataset

[Listing of files for data download] (https://gist.github.com/pb-jchin/6359919)

To download, you can use ``wget`` with the ``--force-directories`` option to go through the list of the data files and download in their proper directory structure. For example, to download every file with ``bash`` in a Linux system, save the list as file ``file_list`` and you can use a simple loop to download the files:

    for f in `cat file_list`; do wget --force-directories $f; done 


