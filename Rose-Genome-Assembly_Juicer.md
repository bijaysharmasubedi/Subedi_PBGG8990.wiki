# Making new Directories under Juicer
```
mkdir references restriction_sites fastq
```
# Copying Hifiasm_output.bp.p_ctg.fasta into references directory

# Running indexing of Hifiasm_output.bp.p_ctg.fasta under references directory
```
ml BWA/0.7.18-GCCcore-13.3.0
bwa index Hifiasm_output.bp.p_ctg.fasta
```
# Generating 