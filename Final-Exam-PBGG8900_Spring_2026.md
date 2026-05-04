American Sweetgum (Liquidambar styraciflua) is a deciduous tree native to eastern North America, known for its ornamental, ecological, and medicinal significance. Variant calling and principal component analysis (PCA) was performed on genotyping-by-sequencing (GBS) single end data from 76 sweetgum samples using the Georgia Advanced Computing Resource Center (GACRC) teaching cluster at the University of Georgia. The chromosome-level reference genome assembly of L. styraciflua (Accession: GCA_963556555.1; 662 Mb; 16 chromosomes), published by Ma, Ding & Qiu (2024) in Scientific Data, was used as a reference genome. The analytical pipeline included quality control, read alignment, duplicate removal, recalibration of base quality scores, joint genotyping, and variant filtering. Principal component analysis (PCA) was then performed to evaluate population structure.

# 1. FastQC of Raw Data
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=fastqc
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=fastqc.out
#SBATCH --error=fastqc.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL


module load Perl/5.40.2-GCCcore-14.3.0

module load FastQC/0.12.1-Java-11


fastqc /scratch/bs50635/Final_Exam_PBGG8900/Analysis/1.FastQC/*.fq \
-t 8 \
-o /scratch/bs50635/Final_Exam_PBGG8900/Results/1.FastQC
```

# 2. Trimming the reads using CutAdapt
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


module purge
module load cutadapt/4.9


for file in /scratch/bs50635/Final_Exam_PBGG8900/Analysis/1.FastQC/*.fq
do
    base=$(basename $file .fq)

    cutadapt \
    -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
    -q 20 \
    -m 30 \
    -o /scratch/bs50635/Final_Exam_PBGG8900/Results/2.Trimmed/${base}_trimmed.fq \
    $file
done
```

# 3. FastQC of trimmed data
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=trimmedfastqc
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=trimmedfastqc.out
#SBATCH --error=trimmedfastqc.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load Perl/5.40.2-GCCcore-14.3.0

module load FastQC/0.12.1-Java-11


fastqc /scratch/bs50635/Final_Exam_PBGG8900/Analysis/3.Trimmed_FastQC/*.fq \
-t 8 \
-o /scratch/bs50635/Final_Exam_PBGG8900/Results/3.Trimmed_FastQC
```
# 4. Downloading the reference genome

# 5. Indexing reference genome

# 6. Read Alignment/ mapping

```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=readalignmentmapping
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=10:00:00
#SBATCH --output=readalignmentmapping.out
#SBATCH --error=readalignmentmapping.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load BWA/0.7.18-GCCcore-13.3.0

module load SAMtools/1.21-GCC-13.3.0

REF=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/6.Read_alignment_mapping/Lst.genome.fasta

INPUT=/scratch/bs50635/Final_Exam_PBGG8900/Results/2.Trimmed
OUTPUT=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/7.GATK

mkdir -p $OUTPUT

for file in $INPUT/*_trimmed.fq
do
    base=$(basename $file _trimmed.fq)

    bwa mem -t 8 $REF $file | \
    samtools view -Sb | \
    samtools sort -o $OUTPUT/${base}.sorted.bam

    samtools index $OUTPUT/${base}.sorted.bam
done
```

# 7. GATK/Flagstat: Looking at the percentage of mapped reads
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=flagstat_76
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=8G
#SBATCH --time=02:00:00
#SBATCH --output=flagstat_%j.out
#SBATCH --error=flagstat_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load SAMtools/1.21-GCC-13.3.0

for bam in *.sorted.bam
do
    base=$(basename $bam .sorted.bam)

    samtools flagstat $bam > ${base}.stats
done

```

# 8. Running Picard
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=Picard_RG
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=08:00:00
#SBATCH --output=picard_%j.out
#SBATCH --error=picard_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
ml picard/3.3.0-Java-17
ml SAMtools/1.21-GCC-13.3.0

for bam in /scratch/bs50635/Final_Exam_PBGG8900/Analysis/7.GATK/*.sorted.bam
do
    base=$(basename $bam .sorted.bam)

    java -jar $EBROOTPICARD/picard.jar \
        AddOrReplaceReadGroups \
        I=$bam \
        O=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/8.Picard/${base}_RG.bam \
        RGSM=$base \
        RGLB=$base \
        RGPL=illumina \
        RGPU=$base

    samtools index /scratch/bs50635/Final_Exam_PBGG8900/Analysis/8.Picard/${base}_RG.bam
done
```
# 9. Removing and sorting Duplicates
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=MarkDup_76
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=12:00:00
#SBATCH --output=markdup_%j.out
#SBATCH --error=markdup_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
module load SAMtools/1.21-GCC-13.3.0

for bam in /scratch/bs50635/Final_Exam_PBGG8900/Analysis/8.Picard/*_RG.bam
do
    base=$(basename $bam _RG.bam)

    gatk MarkDuplicatesSpark \
        -I $bam \
        -M /scratch/bs50635/Final_Exam_PBGG8900/Analysis/9.MarkDuplicates/${base}_metrics_dup.txt \
        -O /scratch/bs50635/Final_Exam_PBGG8900/Analysis/9.MarkDuplicates/${base}_dup.bam

    samtools index /scratch/bs50635/Final_Exam_PBGG8900/Analysis/9.MarkDuplicates/${base}_dup.bam
done
```
# 10. Alignment Matrices using Picard
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=AlignMetrics_76
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=12:00:00
#SBATCH --output=alignmetrics_%j.out
#SBATCH --error=alignmetrics_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load picard/3.3.0-Java-17

for bam in /scratch/bs50635/Final_Exam_PBGG8900/Analysis/9.MarkDuplicates/*_dup.bam
do
    base=$(basename $bam _dup.bam)

    java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics \
        R=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/6.Read_alignment_mapping/Lst.genome.fasta \
        INPUT=$bam \
        OUTPUT=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/10.AlignmentMetrics/${base}_Alignment_metrics.txt
done
```

# 11. Variant Calling (Haplotype)
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=Haplotype_76
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=24:00:00
#SBATCH --output=haplotype_%j.out
#SBATCH --error=haplotype_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

REF=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/6.Read_alignment_mapping/Lst.genome.fasta

# Create once if not already present
gatk CreateSequenceDictionary -R $REF
samtools faidx $REF

for bam in /scratch/bs50635/Final_Exam_PBGG8900/Analysis/9.MarkDuplicates/*_dup.bam
do
    base=$(basename $bam _dup.bam)

    gatk HaplotypeCaller \
        -R $REF \
        -I $bam \
        -O /scratch/bs50635/Final_Exam_PBGG8900/Analysis/11.VariantCalling/${base}_Variant_raw.vcf
done

```

# 12. Selecting the variants (Extracting SNPs and Indels)
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=SelectVar_76
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=24:00:00
#SBATCH --output=selectvar_%j.out
#SBATCH --error=selectvar_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

REF=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/6.Read_alignment_mapping/Lst.genome.fasta

for vcf in /scratch/bs50635/Final_Exam_PBGG8900/Analysis/11.VariantCalling/*_Variant_raw.vcf
do
    base=$(basename $vcf _Variant_raw.vcf)

    gatk SelectVariants \
        -R $REF \
        -V $vcf \
        --select-type-to-include SNP \
        -O /scratch/bs50635/Final_Exam_PBGG8900/Analysis/12.SelectVariants/${base}_SNP_raw.vcf

    gatk SelectVariants \
        -R $REF \
        -V $vcf \
        --select-type-to-include INDEL \
        -O /scratch/bs50635/Final_Exam_PBGG8900/Analysis/12.SelectVariants/${base}_INDEL_raw.vcf
done

```

# 13. Filtering the variants (Filter SNPs and Indels)
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=FilterVar_76
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=24:00:00
#SBATCH --output=filtervar_%j.out
#SBATCH --error=filtervar_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

REF=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/6.Read_alignment_mapping/Lst.genome.fasta

for snp in /scratch/bs50635/Final_Exam_PBGG8900/Analysis/12.SelectVariants/*_SNP_raw.vcf
do
    base=$(basename $snp _SNP_raw.vcf)

    gatk VariantFiltration \
        -R $REF \
        -V $snp \
        -O /scratch/bs50635/Final_Exam_PBGG8900/Analysis/13.FilterVariants/${base}_SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0"

    gatk VariantFiltration \
        -R $REF \
        -V /scratch/bs50635/Final_Exam_PBGG8900/Analysis/12.SelectVariants/${base}_INDEL_raw.vcf \
        -O /scratch/bs50635/Final_Exam_PBGG8900/Analysis/13.FilterVariants/${base}_INDEL_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
done
```

# 14. Removing the filtered variants
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=removefiltered
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=08:00:00
#SBATCH --output=removefiltered_%j.out
#SBATCH --error=removefiltered_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

INPUT_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/13.FilterVariants
OUTPUT_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/14.RemoveFiltered

mkdir -p $OUTPUT_DIR

for snp in $INPUT_DIR/*_SNP_filtered.vcf
do
    base=$(basename $snp _SNP_filtered.vcf)

    gatk SelectVariants \
        --exclude-filtered \
        -V $INPUT_DIR/${base}_SNP_filtered.vcf \
        -O $OUTPUT_DIR/${base}_BR_SNP_filtered.vcf

    gatk SelectVariants \
        --exclude-filtered \
        -V $INPUT_DIR/${base}_INDEL_filtered.vcf \
        -O $OUTPUT_DIR/${base}_BR_INDEL_filtered.vcf
done

```

# 15. Base Recalibration
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=baserecal
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=12:00:00
#SBATCH --output=baserecal_%j.out
#SBATCH --error=baserecal_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

REF=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/6.Read_alignment_mapping/Lst.genome.fasta
BAM_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/9.MarkDuplicates
VCF_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/14.RemoveFiltered
OUT_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/15.BaseRecalibration

mkdir -p $OUT_DIR

for bam in $BAM_DIR/*_dup.bam
do
    base=$(basename $bam _dup.bam)

    gatk BaseRecalibrator \
        -R $REF \
        -I $bam \
        --known-sites $VCF_DIR/${base}_BR_SNP_filtered.vcf \
        --known-sites $VCF_DIR/${base}_BR_INDEL_filtered.vcf \
        -O $OUT_DIR/${base}_Recalibration_data.table
done
```

# 16. Apply Base Recalibration
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=applybqsr
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=12:00:00
#SBATCH --output=applybqsr_%j.out
#SBATCH --error=applybqsr_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
module load SAMtools/1.21-GCC-13.3.0

REF=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/6.Read_alignment_mapping/Lst.genome.fasta
BAM_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/9.MarkDuplicates
TABLE_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/15.BaseRecalibration
OUT_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/16.ApplyBQSR

mkdir -p $OUT_DIR

for bam in $BAM_DIR/*_dup.bam
do
    base=$(basename $bam _dup.bam)

    gatk ApplyBQSR \
        -R $REF \
        -I $bam \
        -bqsr $TABLE_DIR/${base}_Recalibration_data.table \
        -O $OUT_DIR/${base}_BR_reads.bam

    samtools index $OUT_DIR/${base}_BR_reads.bam
done
```

# 17. Variant Calling BQSR
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=varcallbqsr
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=32:00:00
#SBATCH --output=varcallbqsr_%j.out
#SBATCH --error=varcallbqsr_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
module load SAMtools/1.21-GCC-13.3.0

REF=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/6.Read_alignment_mapping/Lst.genome.fasta
BAM_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/16.ApplyBQSR
OUT_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/17.VariantCalling_BQSR

mkdir -p $OUT_DIR

for bam in $BAM_DIR/*_BR_reads.bam
do
    base=$(basename $bam _BR_reads.bam)

    gatk HaplotypeCaller \
        -R $REF \
        -I $bam \
        -O $OUT_DIR/${base}_BR_Variant_raw.g.vcf \
        -ERC GVCF
done
```
# 18. Joint Genotyping
````
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=GenotypeGVCFs
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G
#SBATCH --time=24:00:00
#SBATCH --output=GenotypeGVCFs_%j.out
#SBATCH --error=GenotypeGVCFs_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

REF=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/6.Read_alignment_mapping/Lst.genome.fasta

gatk GenotypeGVCFs \
    -R $REF \
    -V gendb://sweetgum_database \
    -O Final_All_76samples.vcf
````
# 19. Re-Extracting SNP and Indel
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=ExtractSNPIndel
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=6:00:00
#SBATCH --output=ExtractSNPIndel_%j.out
#SBATCH --error=ExtractSNPIndel_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

REF=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/6.Read_alignment_mapping/Lst.genome.fasta
VCF=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/18.JointGenotyping/Final_All_76samples.vcf
OUT_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/19.ExtractSNPIndel

mkdir -p $OUT_DIR

# Extract SNPs
gatk SelectVariants \
    -R $REF \
    -V $VCF \
    --select-type-to-include SNP \
    -O $OUT_DIR/Final_All_76samples_SNP_raw.vcf

# Extract INDELs
gatk SelectVariants \
    -R $REF \
    -V $VCF \
    --select-type-to-include INDEL \
    -O $OUT_DIR/Final_All_76samples_INDEL_raw.vcf
```
# 20. Refiltering the variants (SNPs and Indel)
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=refilter
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=8:00:00
#SBATCH --output=refilter_%j.out
#SBATCH --error=refilter_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

REF=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/6.Read_alignment_mapping/Lst.genome.fasta
IN_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/19.ExtractSNPIndel
OUT_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/20.ReFilterVariants

mkdir -p $OUT_DIR

# Filter SNPs
gatk VariantFiltration \
    -R $REF \
    -V $IN_DIR/Final_All_76samples_SNP_raw.vcf \
    -O $OUT_DIR/Final_All_76samples_SNP_filtered.vcf \
    -filter-name "QD_filter" -filter "QD < 2.0" \
    -filter-name "FS_filter" -filter "FS > 60.0" \
    -filter-name "MQ_filter" -filter "MQ < 40.0" \
    -filter-name "SOR_filter" -filter "SOR > 4.0"

# Filter INDELs
gatk VariantFiltration \
    -R $REF \
    -V $IN_DIR/Final_All_76samples_INDEL_raw.vcf \
    -O $OUT_DIR/Final_All_76samples_INDEL_filtered.vcf \
    -filter-name "QD_filter" -filter "QD < 2.0" \
    -filter-name "FS_filter" -filter "FS > 200.0" \
    -filter-name "SOR_filter" -filter "SOR > 10.0"

```
# 21. MAF_Filter (Filter VCF for Missing data and Minor Allele Frequency)
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=MAFfilter
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=24:00:00
#SBATCH --output=MAFfilter_%j.out
#SBATCH --error=MAFfilter_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load BCFtools/1.21-GCC-13.3.0

IN_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/20.ReFilterVariants
OUT_DIR=/scratch/bs50635/Final_Exam_PBGG8900/Analysis/21.MAF_Filter

mkdir -p $OUT_DIR

bcftools view \
    -i 'F_MISSING<=0.5 && MAF>=0.05' \
    $IN_DIR/Final_All_76samples_SNP_filtered.vcf \
    -o $OUT_DIR/Final_All_76samples_50miss_05maf_filtered.vcf

```
# 22. PCA
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=runpca
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=4:00:00
#SBATCH --output=runpca_%j.out
#SBATCH --error=runpca_%j.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

module purge
module load PLINK/2.0.0-a.6.20-gfbf-2024a

plink --bfile sweetgum \
      --pca 10 \
      --allow-extra-chr \
      --out sweetgum_pca
```
# 23 PCA in R
```
pca <- read.table("sweetgum_pca.eigenvec", header=FALSE)
eig <- read.table("sweetgum_pca.eigenval", header=FALSE)

head(pca)
eig

var_exp <- eig$V1 / sum(eig$V1) * 100
var_exp


pc1 <- round(var_exp[1], 2)
pc2 <- round(var_exp[2], 2)

plot(pca$V3, pca$V4,
     xlab=paste0("PC1 (", pc1, "%)"),
     ylab=paste0("PC2 (", pc2, "%)"),
     pch=19)


text(pca$V3, pca$V4, labels=pca$V2, pos=3, cex=0.6)
library(ggplot2)


df <- data.frame(
  Sample = pca$V2,
  PC1 = pca$V3,
  PC2 = pca$V4
)


ggplot(df, aes(x=PC1, y=PC2, label=Sample)) +
  geom_point(size=3) +
  geom_text(size=2.5, vjust=-0.5) +
  xlab(paste0("PC1 (", pc1, "%)")) +
  ylab(paste0("PC2 (", pc2, "%)")) +
  theme_bw()

```