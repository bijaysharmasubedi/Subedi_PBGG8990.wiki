American Sweetgum (Liquidambar styraciflua) is a deciduous tree native to eastern North America, known for its ornamental, ecological, and medicinal significance. Variant calling and principal component analysis (PCA) was performed on genotyping-by-sequencing (GBS) single end data from 76 sweetgum samples using the Georgia Advanced Computing Resource Center (GACRC) teaching cluster at the University of Georgia. The chromosome-level reference genome assembly of L. styraciflua (Accession: GCA_963556555.1; 662 Mb; 16 chromosomes), published by Ma, Ding & Qiu (2024) in Scientific Data, was used as a reference genome. The analytical pipeline included quality control, read alignment, duplicate removal, recalibration of base quality scores, joint genotyping, and variant filtering. Principal component analysis (PCA) was then performed to evaluate population structure.

# 1. FastQC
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

# 2. CutAdapt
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

# 3. Trimming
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

# 6. Read Alignment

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

# 7. GATK/Flagstat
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

# 8. Picard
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
# 9. Marking Duplicates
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
# 10. Matrices Alignment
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