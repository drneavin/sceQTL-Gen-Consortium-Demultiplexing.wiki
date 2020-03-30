# Main Goals
Identify which demultiplexing and doublet detection methods should be used for the sc-eQTL Gen Consortium data

# Dataset Statistics
 |	|PBMCs|	PBMC - MoST|	Hashed PBMCs|	iPSC|
|----|:--------:|:--------------:|:---------------:|:--------:|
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

#### Figure 1: Droplet Type Assignment Proportions for each software in each dataset.
* Each dataset demonstrates unique characteristics
* On average, vireo identifies more “unassigned” cells than the other softwares
* On average, scSplit identifies less less doublets than the other softwares
* The hashing data proportions of doublets, singlets and unassigned for the “Hashed PBMC” dataset is most similar to demuxlet and souporcell


## Concordance of Droplet Assignments
### PBMCs: 22,387 Droplets, 14 Individuals

![ONEK1K_Heatmaps](https://user-images.githubusercontent.com/44268007/76489387-53a0f080-647c-11ea-8bad-b2f22ccba914.png)

#### Figure 2: Droplet Concordance between softwares in the PBMC dataset.
* Souporcell, demuxlet and vireo are highly concordant across all datasets
* scSplit failed to identify some cell clusters for individuals in this dataset that were consistent with all other softwares resulting in low concordance in this dataset

### PBMCs - MoST: 20,000 Droplets, 6 Individuals
![MoST_Heatmaps](https://user-images.githubusercontent.com/44268007/76490150-7502dc00-647e-11ea-9f20-92ac1b09a3fc.png)

#### Figure 3: Droplet Concordance between softwares in the PBMC – MoST dataset.
* High concordance for most softwares for all droplets
* Singlets and doublets from souporcell, freemuxlet, vireo and demuxlet are highly concordant with all softwares
* scSplit identified more singlets resulting in a slightly lower concordance between scSplit droplet assignments with the droplet assignments of the other softwares
* Although the concordance is high between the softwares, there are still some differences which could introduce noise into the downstream analyses

### Hashed PBMCs: 17,044 Droplets, 8 Individuals

![Satija_Heatmaps](https://user-images.githubusercontent.com/44268007/76490291-d75bdc80-647e-11ea-8117-588e98a27978.png)

#### Figure 4: Droplet Concordance between softwares in the Hashed PBMC dataset.
* The cell assignments from hashing results are most concordant with freemuxlet and souporcell but vireo, demuxlet and souporcell assignments were most concordant with the hashing results
* Vireo is the least concordant here because it labels many cells as “unassigned”
* You can see that the vireo singlet and doublet assignments were highly concordant with the other softwares indicating that it is consistent with the other softwares but just identifies less

### iPSC: 120,000 Droplets, 3 Individuals

![iPSC_Heatmaps](https://user-images.githubusercontent.com/44268007/76490354-0d995c00-647f-11ea-9c57-c6410c24c578.png)

#### Figure 5: Droplet Concordance between softwares in the iPSC dataset.
* The iPSC dataset had highly variable amounts of unassigned cells identified by each software
* souporcell and vireo are the most highly concordant between all droplets
* Again, vireo identifies more unassigned cells but for the ones that it does assign, they are highly consistent with the droplet assignments of the other softwares
* Again, scSplit identifies less doublets so across all droplets, has the lowest concordance but the assignments of the other softwares are relatively consistent with scSplit assignments

## Number of Concordant Calls per Droplet

![combined_singlet_proportion](https://user-images.githubusercontent.com/44268007/76490450-489b8f80-647f-11ea-8523-93b03a4ae84b.png)

#### Figure 6: The number of softwares where the singlet assignments match.
* The main reason for the PBMCs to be significantly different is because scSplit incorrectly assigned two individual clusters
* Using more softwares increases the ability to remove noise
* With these datasets, we used all singlets that were concordantly called across at least 3 of the 5 softwares for our downstream analysis

### Increase in Cell Assignment Accuracy with Multiple Softwares

![combined_singlet_proportion_sequential](https://user-images.githubusercontent.com/44268007/76491967-19871d00-6483-11ea-9c29-0ccbc9824e6c.png)

#### Figure 7: The number of additional cells removed with using additional softwares.
* The proportion of the cells that would be removed when adding additional software information in a sequential order starting with souporcell >> demuxlet >> freemuxlet >> vireo >> scSplit
* Between ~4-12% accuracy in singlet calling is achieved when adding demuxlet to souporcell
* Not much increased accuracy in singlet calling for freemuxlet when added onto souporcell and demuxlet assigned cells

### Increase in Cell Assignment Accuracy with Multiple Softwares and Scrublet
![combined_singlet_proportion_sequential_scrublet](https://user-images.githubusercontent.com/44268007/76492074-64a13000-6483-11ea-9922-0f5db11b0141.png)


#### Figure 8: The number of additional cells removed with using additional softwares including scrublet.
* Scrublet adds about 5% accuracy for doublet removal

# Conclusions
* Each data set is unique and has its own characteristics
* scSplit failed to identify some cell clusters for individuals in one of the datasets that had 14 unrelated individuals
* While we have not shown this data here, vireo has also failed to identify one individual in a different dataset that we have previously worked with when all other softwares were able to consistently identify cells belonging to that individual
* While we have not seen any issues with lack of identifying individuals for the other softwares, there is a possibility that this could happen with the other softwares as well. Therefore, using multiple softwares will help increase confidence in singlet calling and individual assignment 
<!---
# Final Recommendation
## souporcell + demuxlet + scrublet
* Use the intersection of the assignments for souporcell, demuxlet and scrublet for final cell assignments
* Currently, we use R and identify those that are concordant between the softwares and identified as singlets by scrublet but are in the process of writing a wrapper that would be able to do this automatically

## Rational for using souporcell + demuxlet + scrublet
* Scrublet will identify doublets of different cell types between the same individual which will not be identified with the SNP-based methods
* Using at least two demultiplexing methods enhances the confidence in individual calling
* Demuxlet and souporcell use very different cell assignment methods so convergence of these two methods will provide enhanced confidence in singlet and individual calling
   * Souporcell uses a cluster-based method
   * Demuxlet calculates the probability of doublet and singlet for each droplet 
* Demuxlet will assign individual labels each cell and provides an easy way to assign individuals to cells/cell clusters
* Higher confidence in individual and singlet assignments will decrease noise for downstream applications
   * Cell type prediction
   * Cell type-specific eQTLs
--->


