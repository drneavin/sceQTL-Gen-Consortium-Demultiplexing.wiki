# Main Goals
Identify which demultiplexing and doublet detection methods should be used for the sc-eQTL Gen Consortium data

# Dataset Statistics
 |	|PBMCs|	PBMC - MoST|	Hashed PBMCs|	iPSC|
|----|--------|--------------|---------------|--------|
|Cell Type	|PBMCs|	PBMCs|	PBMCs	|Induced Pluripotent Stem Cells|
|Number of Unrelated  Individuals|	14	|6	|8	|3|
|Number of Lanes	|1	|1|	1|	6|
|Number Droplets	|22,287	|20,000	|17,044|	120,000|
|SNP Genotype Data?	|Imputed	|Imputed|	Imputed	|Imputed|
|Souporcell ambient estimation|	5.96%	|3.93%|5.51%|	1.67%|
|10x Chemistry	|V2|	V3|	V2	|V3|


# Methods

All softwares were run per their suggested defaults as described by the developers:
* Demuxlet
* Freemuxlet
* scSplit
* Souporcell
* Vireo
* Scrublet

~12-15% doublet expected for each dataset based on number of cells loaded


# Results
## General Software Identification Characteristics 
<img src="https://user-images.githubusercontent.com/44268007/76488400-71b92180-6479-11ea-810b-062ee0925658.png" width="100">

