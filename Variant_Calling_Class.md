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