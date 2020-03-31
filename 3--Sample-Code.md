# Proposed Default Code # 
This is the proposed commands that would be used to run the default methods for each of the softwares. These will be built into a pipeline.

## Set up common variables ##
```
BAM=/path/to/bam.bam
BARCODES=/path/to/barcodes.tsv
FASTA=/path/to/reference_genome.fa
T=<number of available cores to parallelize to>
N=<number of individuals>
OUT=/path/to/out/directory
DONOR_GT_FILE=/path/to/donor_imputed_genotype_file.vcf.gz
BUCKLET=/path/to/singularity/bucket

SNVs_list=/path/to/locations_common_SNVs.txt
FASTA=/path/to/reference/hg38/genome.fa
FAI=/path/to/reference/hg38/genome.fa.fai
VCF=/path/to/reference/hg38/common_snps.vcf"
```

## demuxlet ##
```

singularity exec $BUCKET/AllSoftwares.sif popscle dsc-pileup --sam $BAM --vcf $DONOR_GT_FILE --group-list $BARCODES --out $OUT/dsc.pileup

singularity exec $BUCKET/AllSoftwares.sif popscle demuxlet --plp $PILEUP --vcf $DONOR_GT_FILE --field GP --group-list $BARCODES --geno-error-coeff 1.0 --geno-error-offset 0.05 --out $OUT/Imputed_demuxletOUT
```
## freemuxlet ##
```
singularity exec $BUCKET/AllSoftwares.sif popscle dsc-pileup --sam $BAM --vcf $VCF --group-list $BARCODES --out $OUT/dsc.pileup

PILEUP=$OUT/dsc.pileup
singularity exec $BUCKET/AllSoftwares.sif popscle freemuxlet --plp $PILEUP --out $OUT/freemuxletOUT --group-list $BARCODES --nsample $N
```

## scSplit ##
```

singularity exec $BUCKET/AllSoftwares.sif samtools view -@ $T -H $BAM > $OUT/SAM_header

## Filter alignments using filter.txt. Use LC_ALL=C to set C locale instead of UTF-8
singularity exec $BUCKET/AllSoftwares.sif samtools view -@ $T -S -q 10 -F 3844 $BAM | LC_ALL=C grep -F -f $BARCODES > $OUT/filtered_SAM_body

## Combine header and body and convert to bam
singularity exec $BUCKET/AllSoftwares.sif cat $OUT/SAM_header $OUT/filtered_SAM_body | singularity exec $BUCKET/AllSoftwares.sif samtools view -@ $T -b - > $OUT/filtered.bam

# ## Remove sam files (HUGE!!!)
singularity exec $BUCKET/AllSoftwares.sif rm $OUT/filtered_SAM_body
singularity exec $BUCKET/AllSoftwares.sif rm $OUT/SAM_header

## Remove duplicates
singularity exec $BUCKET/AllSoftwares.sif samtools rmdup $OUT/filtered.bam $OUT/dedup_filtered.bam

## Sort
singularity exec $BUCKET/AllSoftwares.sif samtools sort -@ $T -o $OUT/possort_dedup_filtered.bam $OUT/dedup_filtered.bam

## Generate index for BAM
singularity exec $BUCKET/AllSoftwares.sif samtools index $OUT/possort_dedup_filtered.bam

## Remove the extra bam files
singularity exec $BUCKET/AllSoftwares.sif rm $OUT/dedup_filtered.bam
singularity exec $BUCKET/AllSoftwares.sif rm $OUT/filtered.bam

BAM=$OUT/possort_dedup_filtered.bam

singularity exec $BUCKET/AllSoftwares.sif fasta_generate_regions.py $FAI 100000 > $OUT/regions_file
singularity exec $BUCKET/AllSoftwares.sif freebayes-parallel $OUT/regions_file 40 -f $FASTA -iXu -C 2 -q 1 $BAM > $OUT/var_test.vcf
        
VCF=$OUT/var_test.vcf
## Get just the high quality calls
singularity exec $BUCKET/AllSoftwares.sif vcftools --gzvcf $VCF --minQ 30 --recode --recode-INFO-all --out $OUT/var_qual30.vcf

## Pull just the SNPs with MAF between 0.1 and 0.9
singularity exec $BUCKET/AllSoftwares.sif bcftools filter --include 'AF<=0.9 && AF>=0.1' -O v --output $OUT/var_qual30_filtered.vcf $OUT/var_qual30.vcf.recode.vcf

## Run Allele pileup script ##
singularity exec $BUCKET/AllSoftwares.sif scSplit count -c $SNVs_list -v $OUT/var_qual30_filtered.vcf -i $BAM -b $BARCODES -r $OUT/ref_filtered.csv -a $OUT/alt_filtered.csv

## Demultiplexing ##
singularity exec $BUCKET/AllSoftwares.sif scSplit run -r $OUT/ref_filtered.csv -a $OUT/alt_filtered.csv -n $N -o $OUT

## Get Genotypes ##
singularity exec $BUCKET/AllSoftwares.sif scSplit genotype -r $OUT/ref_filtered.csv -a $OUT/alt_filtered.csv -p $OUT/scSplit_P_s_c.csv -o $OUT

```

## souporcell ##
```
singularity exec $BUCKET/AllSoftwares.sif souporcell_pipeline.py -i $BAM -b $BARCODES -f $FASTA -o $OUT -k $N -t 8
```

## vireo ##
```
singularity exec $BUCKLET/AllSoftwares.sif cellSNP -s $BAM -b $BARCODES -o $OUT/cellSNPpileup.vcf -R $VCF -p 20 --minMAF 0.1 --minCOUNT 20

PILEUP=$OUT/cellSNPpileup.vcf.gz
singularity exec $BUCKET/AllSoftwares.sif vireo -c $PILEUP -d $DONOR_GT_FILE -o $OUT/ -t GP -N $N

```


### scrublet
```
##### Set up variables #####
INPUTDIR=/path/to/10xoutput/filtered/matrices
VAR_PCTL=<variance percentile number [0,1] (default is 0.85)>

##### Run Scrublet #####
singularity exec $BUCKET/AllSoftwares.sif Scrublet.py $INPUTDIR $OUT/sample_name $VAR_PCTL
```



**** Note with scrublet: the automatically-selected limit for doublets is not always perfect so it is important to look at the figures to ensure it is correct. The $VAR_PCTL can be altered to try to get a better limit or the limit can be set manually in the Scrublet.py script. Here is an example of a figure with the doublet limit correctly set, it should be in the trough between a bimodal distributionwhere you have a larger peak to the right in the simulated doublets and a larger peak to the left in the observed transcriptomes

![](https://user-images.githubusercontent.com/44268007/76488094-89dc7100-6478-11ea-9d76-ca7b419e7469.png)
