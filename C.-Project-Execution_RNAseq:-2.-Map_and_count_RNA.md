## 2. RNA mapping and RNA count

  For RNA mapping I used BWA-MEM again (['10_RNA_BHI_BWA_on_CanuPacBio.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/10_RNA_BHI_BWA_on_CanuPacBio.sh) and ['10_RNA_serum_BWA_on_CanuPacBio.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/10_RNA_serum_BWA_on_CanuPacBio.sh)), and what was discussed in the DNA mapping is valid here as well. 

**Questions:**  

- What percentage of your reads map back to your contigs? Why do you think that is?

  |      | count_BHI_1      | count_BHI_2     | count_BHI_3      | count_ser_1      | count_ser_2 | count_ser_3      |
  | ---- | ---------------- | --------------- | ---------------- | ---------------- | ----------- | ---------------- |
  |      | 99.3513856660866 | 99.386001675059 | 99.3800350817099 | 99.2335759858261 | NA          | 99.2525399877401 |

  * the percentages are close enough for most of the files but in serum_2 none of the reads mapped. The difference can arise from the fact that there might be an error in the file.

- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?

  * Base/read quality, GC content, PCR amplification issues, 3’ and 5’ biases,  base distribution, insert size distribution, coverage distribution.  
  * Eukaryotic genes are made of introns and exons, also lots of many repetitive regions that might make mapping more difficult compared to mapping for bacteria. 

- What percentage of reads map to genes?  

  - roughly 10% of total reads map to genes

- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?  

  - The vast majority of reads do not map, can't be assigned to CDS. But there is not a big difference between the 2 experimental conditions.

- What do you interpret from your read coverage differences across the genome?  

  - Read coverage differences across the genome result from differential expression of different genes

- Do you see big differences between replicates?  

  - no big differences between replicates


## Read counting
In order to look at the gene expression, first you have to count how many reads map to different genomic features (i. e. genes) or to a specific contigs. HTSeq is a Python package that will be used for counting reads that map on genomic features. However, it took a while to get the program to work. It kept giving an error in which it said that a particular line in the .gff annotation file was giving problems. When I did grep and looked at that line and below, I realized it was the line where the FASTA part began, meaning that the .gff file contained nucleotides. I removed them by doing (the line was 3188):  
```
awk 'NR==3188' prokka_canu.gff                                 # to see the line
head -n 3190 prokka_canu.gff | tail -4                         # to see lines 3187 - 3190
cat prokka_canu.gff | head -3186 > prokka_canu_filtered.gff    # to get the useful lines and create my new .gff file
```
The code is here: ['11_RNA_htseq.sh'][11_RNA_htseq_second.sh](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/11_RNA_htseq_second.sh).

**Questions:**

- What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?
  - The distribution per gene across sample differ among different genes.  Some genes have large variance. Most genes are expressed, having counts  greater than 0. The counts indicating expression depend on the the  research objects are rare or common genes.
  - When doing the graphical representation of the reads, we get the following plots:
    - ![Distribution of log2-normalized RNA reads](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/11_RNA_htseq_ID_count/Distribution_of_RNA_reads_data.png)
    - ![Distribution of log2-normalized RNA reads data_boxplot](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/11_RNA_htseq_ID_count/Distribution_of_log2-normalized_RNA_reads_data.png)
    - ![Distribution of log2-normalized RNA reads](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/11_RNA_htseq_ID_count/Distribution_of_log2-normalized_RNA_reads_data_boxplot.png)
  - From the first plot of the mapped reads, we can see that the majority of them map to 0, which means there are no reads because those genes are not expressed. To account for this, the counts are normalized and presented as a log-2 graph. This allows us to see the distribution of the other counts. As I have said before, the mapping for Serum_2 was not successful.

### Post-mapping analyses

* What is the structure of a SAM file, and how does it relate to a BAM file?
  * SAM file has a format consisting of a header and an alignment  section with 11 mandatory fields. BAM file is its binary compressed  version.

* What is the structure of vcf and bcf files?
  * VCF file has a format contains a header and 8 mandatory columns in body. BCF is its binary version.

* What is the difference between the variant quality, the mapping quality and the fastq quality?
  * They are calculated in a similar way but based on different error probabilities.