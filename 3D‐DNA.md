
# Creating a new directory
```

mkdir 3D-DNA
cd 3D-DNA
```
# Running 3D DNA
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=hifiasm
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G
#SBATCH --time=4:00:00
#SBATCH --output=3D.out
#SBATCH --error=3D.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

ml 3D-DNA/201008-foss-2023a-Python-2.7.18

run-asm-pipeline.sh Hifiasm_output.bp.p_ctg.fasta merged_nodups.txt
```