## 2. RNA mapping and RNA count  
  
  For RNA mapping I used BWA-MEM again (['10_RNA_BHI_BWA_on_CanuPacBio.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/10_RNA_BHI_BWA_on_CanuPacBio.sh) and ['10_RNA_serum_BWA_on_CanuPacBio.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/10_RNA_serum_BWA_on_CanuPacBio.sh)), and what was discussed in the DNA mapping is valid here as well. 
  
**Questions:**  

- What percentage of your reads map back to your contigs? Why do you think that is?
- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?
- What percentage of reads map to genes?  
- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?  
- What do you interpret from your read coverage differences across the genome?  
- Do you see big differences between replicates?  


## Read counting
In order to look at the gene expression, first you have to count how many reads map to different genomic features (i. e. genes) or to a specific contigs. HTSeq is a Python package that will be used for counting reads that map on genomic features. However, it took a while to get the program to work. It kept giving an error in which it said that a particular line in the .gff annotation file was giving problems. When I did grep and looked at that line and below, I realized it was the line where the FASTA part began, meaning that the .gff file contained nucleotides. I removed them by doing (the line was 3188):  
```
awk 'NR==3188' prokka_canu.gff                                 # to see the line
head -n 3190 prokka_canu.gff | tail -4                         # to see lines 3187 - 3190
cat prokka_canu.gff | head -3186 > prokka_canu_filtered.gff    # to get the useful lines and create my new .gff file
```
The code is here: ['11_RNA_htseq.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/11_RNA_htseq.sh)

**Questions:**
- What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?