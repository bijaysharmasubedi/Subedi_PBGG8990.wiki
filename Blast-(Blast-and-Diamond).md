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


# 1. Create BLAST protein database (only needs to be done once)
makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebrafish_db

# 2. Run BLASTp with custom summary columns
blastp \
-query mgProteome.fasta \
-db zebrafish_db \
-out mgProteome_vs_zebrafish_summary.txt \
-evalue 1e-5 \
-outfmt "7 qseqid sseqid pident qcovs length mismatch gapopen qstart qend sstart send evalue bitscore"
```






```
#!/bin/bash
#SBATCH --job-name=j_DIAMOND
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=username@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=DIAMOND.%j.out
#SBATCH --error=DIAMOND.%j.err

cd $SLURM_SUBMIT_DIR

module load DIAMOND/2.1.8-GCC-12.3.0

# Create DIAMOND database
diamond makedb \
--in zebrafish.1.protein.faa \
-d zebrafish_db

# Run DIAMOND blastp
diamond blastp \
-d zebrafish_db \
-q mgProteome.fasta \
-o mgProteome_vs_zebrafish_diamond.tsv \
-e 1e-5 \
-f 6

```