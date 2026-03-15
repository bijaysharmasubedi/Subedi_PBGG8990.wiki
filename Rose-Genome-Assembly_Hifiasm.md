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

## Statistical Result from Without HiC
```
A	C	G	T	N	IUPAC	Other	GC	GC_stdev
0.2999	0.1994	0.1987	0.3020	0.0000	0.0000	0.0000	0.3981	0.0331

Main genome scaffold total:         	36
Main genome contig total:           	36
Main genome scaffold sequence total:	1.935 Mb
Main genome contig sequence total:  	1.935 Mb  	0.000% gap
Main genome scaffold N/L50:         	12/49.088 Kbp
Main genome contig N/L50:           	12/49.088 Kbp
Main genome scaffold N/L90:         	30/35.916 Kbp
Main genome contig N/L90:           	30/35.916 Kbp
Max scaffold length:                	299.379 Kbp
Max contig length:                  	299.379 Kbp
Number of scaffolds > 50 KB:        	11
% main genome in scaffolds > 50 KB: 	49.78%


Minimum 	Number        	Number        	Total         	Total         	Scaffold
Scaffold	of            	of            	Scaffold      	Contig        	Contig  
Length  	Scaffolds     	Contigs       	Length        	Length        	Coverage
--------	--------------	--------------	--------------	--------------	--------
    All 	            36	            36	     1,934,956	     1,934,956	 100.00%
 25 Kbp 	            36	            36	     1,934,956	     1,934,956	 100.00%
 50 Kbp 	            11	            11	       963,231	       963,231	 100.00%
100 Kbp 	             2	             2	       432,666	       432,666	 100.00%
250 Kbp 	             1	             1	       299,379	       299,379	 100.00%
```

## Statistical Result with HiC
```
A	C	G	T	N	IUPAC	Other	GC	GC_stdev
0.2966	0.2013	0.2021	0.2999	0.0000	0.0000	0.0000	0.4034	0.0374

Main genome scaffold total:         	19
Main genome contig total:           	19
Main genome scaffold sequence total:	1.192 Mb
Main genome contig sequence total:  	1.192 Mb  	0.000% gap
Main genome scaffold N/L50:         	5/63.808 Kbp
Main genome contig N/L50:           	5/63.808 Kbp
Main genome scaffold N/L90:         	16/35.65 Kbp
Main genome contig N/L90:           	16/35.65 Kbp
Max scaffold length:                	299.379 Kbp
Max contig length:                  	299.379 Kbp
Number of scaffolds > 50 KB:        	7
% main genome in scaffolds > 50 KB: 	61.73%


Minimum 	Number        	Number        	Total         	Total         	Scaffold
Scaffold	of            	of            	Scaffold      	Contig        	Contig  
Length  	Scaffolds     	Contigs       	Length        	Length        	Coverage
--------	--------------	--------------	--------------	--------------	--------
    All 	            19	            19	     1,192,259	     1,192,259	 100.00%
 25 Kbp 	            19	            19	     1,192,259	     1,192,259	 100.00%
 50 Kbp 	             7	             7	       736,014	       736,014	 100.00%
100 Kbp 	             2	             2	       432,666	       432,666	 100.00%
250 Kbp 	             1	             1	       299,379	       299,379	 100.00%
```

## Conclusion: 
The genome assembly generated alongside HiC data shows greater contiguity than the assembly generated without HiC. The number of scaffolds dropped from 36 to 19, which indicates stronger sequence connectivity after Hi C based scaffolding. The N50 length increased from 49.088 Kbp to 63.808 Kbp. This increase shows longer continuous assembled sequences in the Hi C supported assembly. In addition, the proportion of the genome contained in scaffolds larger than 50 Kbp increased from 49.78 percent to 61.73 percent. This result shows a greater fraction of the assembly placed in longer scaffolds. The GC content remained similar between both assemblies, with values near 40 percent, which indicates consistent base composition. The maximum scaffold length stayed the same at 299.379 Kbp in both assemblies. Overall, Hi C data improved scaffold connectivity and assembly continuity, while base composition and maximum scaffold size remained stable.
