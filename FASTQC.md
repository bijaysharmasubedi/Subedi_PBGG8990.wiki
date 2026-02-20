```
#!/bin/bash
#SBATCH --job-name=j_BLASTp
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=BLASTp.%j.out
#SBATCH --error=BLASTp.%j.err

module load FastQC/0.12.1-Java-11

fastqc –o results SRR7774156_2.fastq
```