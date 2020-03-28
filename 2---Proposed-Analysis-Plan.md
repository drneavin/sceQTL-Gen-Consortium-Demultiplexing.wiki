# Main Goals #
1. Identify the SNP demultiplexing software(s) that are the most accurate at identifying singlets and doublets
2. Identify the combinations of SNP demultiplexing softwares that provide the most accuracy in identifying singlets and doublets
3. Design and provide software for running final selected method r
# General Steps #
![Demultiplex_ONEK1K_Plan](https://user-images.githubusercontent.com/44268007/77714857-30567380-702e-11ea-8c0a-4ce5297ec568.png)

# Software and Dependency Versions #
* Singularity bucket built in Centos 7

## popscle (demuxlet and freemuxlet) ## 
- popscle v1 (demuxlet v2 and freemuxlet v1)
- htslib v1.10.2


## scSplit ## 
- scSplit v1.0.4
- python 3.6.8
- htslib v1.10.2
- samtools v1.10
- bcftools v1.10.2
- freebayes v1.3.1
- vcftools v0.1.16
- PyVCF v0.6.8


## souporcell ## 
- souporcell v2
- minimap2 v2.7
- bedtools v2.29.2
- htslib v1.10.2
- samtools v1.10
- bcftools v1.10.2
- rustc v1.35.0 
- python v3.6.8
   - pysam v0.15.4
   - PyVCF v0.6.8
   - numpy v1.18.2
   - scipy v1.4.1
   - pystan v2.17.1.0
   - pyfaidx
- freebayes v1.3.1
- vartrix v1.1.3

## vireo ## 
- vireoSNP v0.3.1

# Detailed Steps #