# Without HiC

## Hifiasm
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=hifiasm
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=hifiasm.out
#SBATCH --error=hifiasm.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

ml hifiasm/0.25.0
hifiasm -o Hifiasm_output --hg-size 50m -t 8 subset_SRR29286022.fastq
```


## Converting the .gfa file to FASTA file

```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=hifiasm
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=hifiasm.out
#SBATCH --error=hifiasm.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL


awk '/^S/{print ">"$2;print $3}' Hifiasm_output.bp.p_ctg.gfa > Hifiasm_output.bp.p_ctg.fasta

```

## Access the assembly statistics

```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=assemblystatistics
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=assemblystatistics.out
#SBATCH --error=assemlblystatistics.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL


ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output.bp.p_ctg.fasta > Hifiasm_output.bp.p_ctg.stats.txt
```


# With HiC

## Hifiasm
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=hifiasmHiC
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G
#SBATCH --time=4:00:00
#SBATCH --output=hifiasmHiC.out
#SBATCH --error=hifiasmHiC.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL



ml hifiasm/0.25.0
hifiasm -o Hifiasm_output_Hi-C --hg-size 50m --h1 subset_SRR29288224_1.fastq --h2 subset_SRR29288224_2.fastq subset_SRR29286022.fastq
```

## Convert the .gfa file to FASTA file

```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=gfa2fasta
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=gfa2fasta.out
#SBATCH --error=gfa2fasta.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL





awk '/^S/{print ">"$2;print $3}' Hifiasm_output_Hi-C.hic.p_ctg.gfa > Hifiasm_output_HiC.bp.p_ctg.fasta
```

## Access the assembly statistics
```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=hifiasmstatisticsHiC
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=hifiasmstatisticsHiC.out
#SBATCH --error=hifiasmstatisticsHiC.err
#SBATCH --mail-user=bs50635@uga.edu
#SBATCH --mail-type=ALL

ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output_HiC.bp.p_ctg.fasta > Hifiasm_output_HiC.bp.p_ctg.stats.txt
```

# Comparing assembly statistics analysis between with HiC and without HiC
