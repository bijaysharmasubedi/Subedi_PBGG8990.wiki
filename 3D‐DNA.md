# Running 3D DNA
```
mkdir 3D-DNA
```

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

# Running Busco
```
mkdir Busco
```
```

#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=busco
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G
#SBATCH --time=4:00:00
#SBATCH --output=busco.out
#SBATCH --error=busco.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL




ml BUSCO/5.8.3-foss-2023a

busco -i Hifiasm_output.bp.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_results
```

#  SyRi: Visualizing the genome

```
# making a new directory
mkdir Syri
```

```
#Copy the fasta files in the current directory
```

```
#make a text file to name Fasta files
nano genome.txt
```

```
# "Genome.txt" file format
hap1_subset_9.fa        Hap1_Chr09
hap2_subset_9.fa        Hap2_Chr09
```

```
# Run SyRi
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=Syri
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G
#SBATCH --time=4:00:00
#SBATCH --output=Syri.out
#SBATCH --error=Syri.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL


ml purge
ml minimap2/2.29-GCCcore-13.3.0
ml SAMtools/1.21-GCC-13.3.0
minimap2 --eqx -ax asm5 hap1_subset_9.fa hap2_subset_9.fa > hap1-vs-hap2.sam
samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam
rm hap1-vs-hap2.sam
ml purge
ml SyRI/1.7.1-foss-2023a
syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3
ml purge
ml plotsr/1.1.0
plotsr --sr syri.out --genomes genome.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300
```

```
Export the .png file to the local computer to view the alignment
```