The goal of this repository is to compare the accuracy of different SNP-based demultiplexing softwares and to identify the best software(s) to use for demultiplexing PBMCs for the sceQTL-Gen Consortium.

# Introduction #
SNP-based demultiplexing enables cells from multiple (unrelated) individuals to be mixed together before droplet-based single cell RNA-seq (scRNA-seq) experiments without the need for additional steps and reagents that are required by hashing methods. The cells from multiple individuals are combined (step 1) prior to capturing single cells with droplet-based methods followed by library preparation and sequencing (step 2). Following sequencing, the reads are aligned to the genome (step 3). Finally, SNP-based demultiplexing methods leverage the genetic differences between each of the individuals included in the pools to identify which cells came from which individual (step 4).

![Demultiplexing_Diagram](https://user-images.githubusercontent.com/44268007/77846171-e6bd8280-71ff-11ea-8998-aff6e652caeb.png)
