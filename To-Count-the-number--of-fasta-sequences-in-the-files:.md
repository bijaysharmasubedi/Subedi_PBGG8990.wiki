```
# To count the number of fasta sequences in the files: 
``````
#!/bin/bash

for file in Fasta_1.txt.txt Fasta_2.txt.txt
do
  echo "$file"
  grep -c "^>" "$file"
done

```