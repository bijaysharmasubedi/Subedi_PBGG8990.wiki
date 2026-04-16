# Downloading the sequence in SRA format

```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=download
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=download.out
#SBATCH --error=download.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL


module load SRA-Toolkit/3.2.0-gompi-2024a

prefetch SRR7774169
```

# Spliting the SRA data into two paired end fastq file

```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=split
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G
#SBATCH --time=4:00:00
#SBATCH --output=split.out
#SBATCH --error=split.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL


module load SRA-Toolkit/3.2.0-gompi-2024a

fasterq-dump --split-files SRR7774169.sra
```

# Running FASQC on paired end fastq file

```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=fastqc_SRR7774169
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=02:00:00
#SBATCH --output=fastqc.out
#SBATCH --error=fastqc.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

# Load FastQC module
module load FastQC/0.12.1-Java-11

# Create separate output directories
mkdir -p fastqc1 fastqc2

# Run FastQC separately
fastqc SRR7774169_1.fastq -t 2 -o fastqc1
fastqc SRR7774169_2.fastq -t 2 -o fastqc2

```
# Removing the adapter

```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=cutadapt
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G
#SBATCH --time=4:00:00
#SBATCH --output=cutadapt.out
#SBATCH --error=cutadapt.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL






module load cutadapt/4.9

cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT -q 10,10 -m 30 -o trimmed_R1.fastq -p trimmed_R2.fastq SRR7774169_1.fastq SRR7774169_2.fastq

```

# Copying the reference genome
```
cp Tcacao_523_v2.Chrom.0.fa /work/pbgg8900/instructor_data/Chocolate_Genome

```

# Index the reference genome
```
module load BWA/0.7.18-GCCcore-13.3.0
bwa index Tcacao_523_v2.Chrom.0.fa
```

# Read Alignment/Mapping
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=download
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=download.out
#SBATCH --error=download.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL


module load BWA/0.7.18-GCCcore-13.3.0

module load SAMtools/1.21-GCC-13.3.0





bwa mem Tcacao_523_v2.Chrom.0.fa trimmed_R1.fastq trimmed_R2.fastq | samtools view -bSh -o SRR7774156_sorted.bam
```
# Converting bam to sam

```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=Bam2Sam
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=bam2sam.out
#SBATCH --error=bam2sam.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL


module load SAMtools/1.21-GCC-13.3.0

samtools view -h SRR7774156_sorted.bam > SRR7774156_sorted.sam

```

# Finding the percentage of reads mapped
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=summarystatistics
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=summarystatistics.out
#SBATCH --error=summarystatistics.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL


module load SAMtools/1.21-GCC-13.3.0

samtools flagstat SRR7774156_sorted.bam > flagstat_output.txt

cat flagstat_output.txt
```
# Making GATK directory and copy mapped_SRR7774156_sorted.bam file into GATK

# Adding Read Groups
``````
head -n1 /SRR7774156-trimmed-pair1.fastq | cut -f 1 -d ' '
``````

# Running picard
``````
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=picard
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=picard.out
#SBATCH --error=picard.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

ml picard/3.3.0-Java-17
java -jar $EBROOTPICARD/picard.jar \
                AddOrReplaceReadGroups \
                I=mapped_SRR7774156_sorted.bam \
                O=Final_SRR7774156_sorted_read_groups.bam \
                RGSM=SRR7774156 \
                RGLB=SRR7774156 \
                RGPL=illumina \
                RGPU=@SRR7774156.1
``````
# Index the picard output
``````
samtools index Final_SRR7774156_sorted_read_groups.bam
``````
# Remove and Sort Duplicates
``````
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=removingduplicate
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=removingduplicate.out
#SBATCH --error=removingduplicate.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
gatk MarkDuplicatesSpark -I Final_SRR7774156_sorted_read_groups.bam -M Final_SRR7774156_metrics_dup.txt -O Final_SRR7774156_sorted_dup_reads.bam
``````
# Indexing bam file
```
samtools index Final_SRR7774156_sorted_dup_reads.bam
```

# Alignment Matrices using Picard
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=alignmentmetrices
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=alignmentmetrices.out
#SBATCH --error=alignmentmetrices.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module load picard/3.3.0-Java-17

java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics R=Tcacao_523_v2.Chrom.0.fa INPUT=Final_SRR7774156_sorted_dup_reads.bam OUTPUT=Final_SRR7774156_Alignment_metrics.txt
```

# Calling Variant
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=variantcalling
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=variantcalling.out
#SBATCH --error=variantcalling.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk CreateSequenceDictionary -R Tcacao_523_v2.Chrom.0.fa
samtools faidx Tcacao_523_v2.Chrom.0.fa

gatk HaplotypeCaller \
  -R Tcacao_523_v2.Chrom.0.fa \
  -I Final_SRR7774156_sorted_dup_reads.bam \
  -O Final_SRR7774156_Variant_raw.vcf
```
# Extracting SNPs and Indels
```
gatk SelectVariants \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_Variant_raw.vcf \
        -select-type SNP \
        -O Final_SRR7774156_SNP_raw.vcf


gatk SelectVariants \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_Variant_raw.vcf \
        -select-type INDEL \
        -O Final_SRR7774156_INDEL_raw.vcf
```

# Filter SNPs and Indels
```
gatk VariantFiltration \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_SNP_raw.vcf \
        -O Final_SRR7774156_SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0"


gatk VariantFiltration \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_INDEL_raw.vcf \
        -O Final_SRR7774156_INDEL_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
```

#  Remove Filtered Variants

```
 gatk SelectVariants \
        --exclude-filtered \
        -V Final_SRR7774156_SNP_filtered.vcf \
        -O Final_SRR7774156_BR_SNP_filtered.vcf

gatk SelectVariants \
        --exclude-filtered \
        -V Final_SRR7774156_INDEL_filtered.vcf \
        -O Final_SRR7774156_BR_INDEL_filtered.vcf
```
# Base Recalibration

```
gatk BaseRecalibrator \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774156_sorted_dup_reads.bam \
        --known-sites Final_SRR7774156_BR_SNP_filtered.vcf \
        --known-sites Final_SRR7774156_BR_INDEL_filtered.vcf \
        -O Final_SRR7774156_Recalibration_data.table
```

# Apply Base Recalibration
```
gatk ApplyBQSR \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774156_sorted_dup_reads.bam \
        -bqsr Final_SRR7774156_Recalibration_data.table \
        -O Final_SRR7774156_BR_reads.bam
```

# Variant Calling
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=variantcalling
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=6:00:00
#SBATCH --output=variantcalling.out
#SBATCH --error=variantcalling.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
module load SAMtools/1.21-GCC-13.3.0

gatk HaplotypeCaller \
    -R Tcacao_523_v2.Chrom.0.fa \
    -I Final_SRR7774156_BR_reads.bam \
    -O Final_SRR7774156_BR_Variant_raw.g.vcf \
    -ERC GVCF
```

# Joint Genotyping (Merge VCFs)
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=mergeVCF
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=mergeVCF.out
#SBATCH --error=mergeVCF.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk GenomicsDBImport \
         --genomicsdb-workspace-path my_database \
         --intervals Chromosome_1 \
         --intervals Chromosome_2 \
         --intervals Chromosome_3 \
         --intervals Chromosome_4 \
         --intervals Chromosome_5 \
         --intervals Chromosome_6 \
         --intervals Chromosome_7 \
         --intervals Chromosome_8 \
         --intervals Chromosome_9 \
         --intervals Chromosome_10 \
         --variant Final_SRR7774156_BR_Variant_raw.g.vcf
```
# Genotype GVCFs
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=GenotypeGVCFs
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=GenotypeGVCFs.out
#SBATCH --error=GenotypeGVCFs.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk GenotypeGVCFs \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V gendb://my_database \
        -O Final_All_sample.vcf
```
# Re-extract SNPs and Indels
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=ExtractSNPIndel
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=ExtractSNPIndel.out
#SBATCH --error=ExtractSNPIndel.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Extract SNPs
gatk SelectVariants \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V Final_All_sample.vcf \
    --select-type-to-include SNP \
    -O All_sample_final_SNP.vcf

# Extract INDELs
gatk SelectVariants \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V Final_All_sample.vcf \
    --select-type-to-include INDEL \
    -O All_sample_final_INDEL.vcf
```
# Re-filter SNPs and Indels
```
gatk VariantFiltration \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V All_sample_final_SNP.vcf \
    -O All_sample_final_SNP_filtered.vcf \
    -filter-name "QD_filter" -filter "QD < 2.0" \
    -filter-name "FS_filter" -filter "FS > 60.0" \
    -filter-name "MQ_filter" -filter "MQ < 40.0" \
    -filter-name "SOR_filter" -filter "SOR > 4.0"

gatk VariantFiltration \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V All_sample_final_INDEL.vcf \
    -O All_sample_final_INDEL_filtered.vcf \
    -filter-name "QD_filter" -filter "QD < 2.0" \
    -filter-name "FS_filter" -filter "FS > 200.0" \
    -filter-name "SOR_filter" -filter "SOR > 10.0"
```

# Filter VCF for Missing data and Minor Allele Frequency

```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=MinorAlleleFrequency
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=MinorAlleleFrequency.out
#SBATCH --error=MinorAlleleFrequency.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL




module purge
module load BCFtools/1.21-GCC-13.3.0


bcftools view -i 'F_MISSING<=0.5 && MAF>=0.05' All_sample_final_SNP.vcf -o All_Sample_50_MAF_filtered.vcf
```