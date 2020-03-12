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

![combined_dinglet_doublet_proportion](https://user-images.githubusercontent.com/44268007/76489283-fb69ee80-647b-11ea-9b81-bd643c3947db.png)

### Figure 1: Droplet Type Assignment Proportions for each software in each dataset.
* Each dataset demonstrates unique characteristics
* On average, vireo identifies more “unassigned” cells than the other softwares
* On average, scSplit identifies less less doublets than the other softwares
* The hashing data proportions of doublets, singlets and unassigned for the “Hashed PBMC” dataset is most similar to demuxlet and souporcell


## Concordance of Droplet Assignments
**.large[PBMCs; 22,387 Droplets, 14 Individuals]**
![ONEK1K_Heatmaps](https://user-images.githubusercontent.com/44268007/76489387-53a0f080-647c-11ea-8bad-b2f22ccba914.png)

