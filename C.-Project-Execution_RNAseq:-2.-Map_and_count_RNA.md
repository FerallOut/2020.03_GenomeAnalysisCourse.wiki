## 2. RNA mapping and RNA count  
  
**Questions:**  

- What percentage of your reads map back to your contigs? Why do you think that is?
- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?
- What percentage of reads map to genes?
- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?
- What do you interpret from your read coverage differences across the genome?
- Do you see big differences between replicates?


## Read counting
After mapping RNA reads to a reference, you might want to know how many reads map to
different genomic features (i. e. genes) or to a specific contigs, for example. That’s an
essential step for looking at the expression of particular genes and doing a differential
expression analysis.
●
HTSeq is a Python package that will be used for counting reads that map on genomic
features.
Notes:
- BAM alignment files must be previously sorted by position
- The features file (.gff) must not contain nucleotide sequences. You might
need to manually remove them to use this tool.
To think about:
- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?
- In the metagenomics project, ​ the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data only
from the read counts?