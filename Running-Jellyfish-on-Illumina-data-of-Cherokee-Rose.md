```
#!/bin/bash
#SBATCH --job-name=j_Jelly
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=Jelly.%j.out
#SBATCH --error=Jelly.%j.err


ml Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf
jellyfish histo reads.jf > reads.histo
```