# Main Goals #
1. Identify the SNP demultiplexing software(s) that are the most accurate at identifying singlets and doublets
2. Identify the combinations of SNP demultiplexing softwares that provide the most accuracy in identifying singlets and doublets
3. Design and provide software for running final selected method

# General Steps #
![Demultiplex_ONEK1K_Plan](https://user-images.githubusercontent.com/44268007/77714857-30567380-702e-11ea-8c0a-4ce5297ec568.png)

# Detailed Steps #
1. Preprocess per the recommendations of each of the softwares
2. Identify the SNP identification correlation of each software
   - Identify the proportion of SNPs that overlap in both softwares
   - Identify the genotype call correlations for the common SNPs across each of the softwares
   - Compare the SNP genotype calls to the genotyped calls
3. Use just the SNPs identified by all softwares for identifying singlets and doublets
4. Run all 78 pools with each SNP demultiplexing software using the SNPs identified in steps 1-3
5. Select just the droplets that were consistently identified as the same cell type and individual (if singlet) across all cell types
   - Consistent doublets will be used to build a null distribution of UMIs observed per doublet for simulating doublets
   - Droplets consistently identified as singlets by each of the softwares will be used for simulations
6. Use the droplets consistently identified as singlets (from the same individual) to simulate new pools of individuals
   - Aim for 100 simulations (to start and can expand as needed) 
      - Ranging from 8 to 16 individuals per pool
         - 50% to be 12 individuals
         - 35% to be 8 individuals
         - 15% to be 6 individuals
   - Simulate doublets by combining reads from two singlets at expected proportions
      - Assume a 50:50 distribution of reads from each individual for simplicity (long-term goal to investigate the impact of different ratios)
7. Run the preprocessing for each of the softwares
   - Compare the SNPs identified, and SNP genotype calls across the softwares
8. Run each of the softwares on each of the simulations
   - Use the recommended preprocessed input 
   - Also run with just the SNPs that were identified by all softwares
   - Long-term goal: convert the allele count pileup files into file formats that can be used by the other softwares
9. Identify the accuracy of each software by itself at identifying true singlets and doublets
10. Identify the accuracy of combinations of softwares at identifying true singlets and doublets

# Future Analysis Goals - Not Needed to Select Softwares for Consortium Work #

# Software and Dependency Versions #
* Singularity bucket built in Centos 7

## popscle (demuxlet and freemuxlet) ## 
- htslib v1.10.2
- popscle v1 (demuxlet v2 and freemuxlet v1)

## scSplit ## 
- python 3.6.8
- htslib v1.10.2
- samtools v1.10
- bcftools v1.10.2
- freebayes v1.3.1
- vcftools v0.1.16
- PyVCF v0.6.8
- scSplit v1.0.4

## souporcell ## 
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
   - pyfaidx v0.5.8
- freebayes v1.3.1
- vartrix v1.1.3
- souporcell v0.1.7

## vireo ## 
- python v3.6.8
   - pysam v0.15.4
   - scipy v1.4.1
   - matplotlib v 3.2.1
- cellSNP v0.1.7
- vireoSNP v0.3.1

