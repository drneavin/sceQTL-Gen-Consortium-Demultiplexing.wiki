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



# Proposed Code
souporcell

#!/bin/bash

##### Set up variables #####
BAM=/path/to/bam.bam
BARCODES=/path/to/barcodes.tsv
FASTA=/path/to/reference_genome.fa
T=<number of available cores to parallelize to>
N=<number of individuals>
OUT=/path/to/out/directory

##### Change to a parent directory for all files to be run due to singularity requirements #####
cd /path/to/parent/directory/for/all/files

##### Run the souporcell pipeline #####
singularity exec /path/to/souporcell.sif souporcell_pipeline.py -i $BAM -b $BARCODES -f $FASTA -t $T -o $OUT -k $N



demuxlet

#!/bin/bash

##### Set up variables #####
BAM=/path/to/bam.bam
BARCODES=/path/to/barcodes.tsv
OUT=/path/to/out/directory
SNP_IMPUTED=/path/to/imputed_SNP_genotype.vcf

##### Run the popscle pileup of reference SNP locations #####
popscle dsc-pileup --sam $BAM --vcf $SNP_IMPUTED --group-list $BARCODES --out $OUT/pileup
popscle demuxlet --plp $OUT/pileup --vcf $SNP_IMPUTED --field GP --group-list $BARCODES --out $OUT/Imputed_demuxlet


scrublet
#!/bin/bash

##### Set up variables #####
SAMPLE=“sample_name”
INPUTDIR=/path/to/10xoutput/filtered/matrices
OUTPUT=/path/to/outdir/$SAMPLE
VAR_PCTL=<variance percentile number [0,1] (default should be 0.85)>

mkdir -p $OUTPUT

##### Run Scrublet #####
python /path/to/Scrublet.py $INPUTDIR $OUTPUT $VAR_PCTL




**** Note with scrublet: the automatically-selected limit for doublets is not always perfect so it is important to look at the figures to ensure it is correct. The $VAR_PCTL can be altered to try to get a better limit or the limit can be set manually. Here is an example of a figure with a correctly set doublet limit, it should be in the trough between a bimodal distributionwhere you have a larger peak to the right in the simulated doublets and a larger peak to the left in the observed transcriptomes
