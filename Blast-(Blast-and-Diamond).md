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

cd $SLURM_SUBMIT_DIR

module load BLAST+/2.14.1-gompi-2023a

# Create BLAST protein database
makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebrafish_db

# Run BLASTp
blastp \
-query mgProteome.fasta \
-db zebrafish_db \
-out mgProteome_vs_zebrafish.txt \
-evalue 1e-5 \
-outfmt 6
```