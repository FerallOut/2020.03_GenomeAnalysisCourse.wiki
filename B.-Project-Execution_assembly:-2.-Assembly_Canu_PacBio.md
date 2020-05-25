## Genome assembly with Canu on PacBio long reads and assembly polishing

### Genome assembly with Canu 
Canu is a _​de novo_ whole-genome shotgun (WGS) assembler especially designed for Nanopore or PacBio long-read reads.  

* code in file: ['2_DNA_Canu_PacBio.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/2_DNA_Canu_PacBio.sh)  
  
**Questions:** 
1. What information can you get from the plots and reports given by the assembler (if you get any)?  
   * Most informative is '<prefix>.report' because it contains most of the analysis:   
      * the histogram of read lengths  
      * the histogram of k-mers in the raw and corrected reads  
      * the summary of corrected data   
      * summary of overlaps  
      * the summary of contig lengths 
      * statistics such as N50.  
 
   * In this case I got the following results for default parameters:  
![results_Canu_PacBio_default_parameters](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/2_canu_PacBio/2_canu_PacBio_output_default.png)  
      * 'correction/layout' columns: around 79% of the reads had at least 1 overlap.  
      * 'evidence' column: a total of 154.1x of raw bases are candidates for correction, which is very good since Canu selects only the longest 40x for correction. So it selects 42.2x for correction that will result in approximately 40x coverage (in the 'corrected' columns).
      * 'rescued' columns: data regarding reads that did not overlap with the rest and were not part of the selected 40x. Usually are part of short plasmids, mitochondria, etc.  
      * 'uncorrected' columns, we get data regarding reads too short to be corrected. 
  
   * The sequences are saved in various fasta files, depending on what canu did with them:
      * <prefix>.contigs.fasta - all reads which could be assembled and is the primary assembly, including both unique and repetitive elements.  
      * <prefix>.unitigs.fasta - contigs, split at alternate paths in the graph  
      * <prefix>.unassembled.fasta - reads and low-coverage contigs which could not be incorporated into the primary assembly   
  
2. What intermediate steps generate informative output about the assembly?  
   * Canu operates in 3 stages: correction, trimming and assembly. The results from each of the stages can be analysed and see what happened given the parameters. This helps if the final results are not what you expected because you can pinpoint at which level you can improve the parameters.  
  
3. How many contigs do you expect? How many do you obtain?  
    * Canu found 9 contigs, which is a better result than the 15 contigs found by the paper.   
  
4. What is the difference between a ‘contig’ and a ‘unitig’?  
   * a 'contig' is made by a multiple sequence alignment of reads. The consensus can have short gaps. They can be seen as a contiguous join of unitigs. Contigs can contain zones with short gaps (e.g. from inserts in some of the reads) and zones where consensus has not been reached.  
   * a 'unitig' can be defined as a 'high-confidence contig'. They end where the data consensus is lost, where there is more than one possible assembly.  
  
5. What is the difference between a ‘contig’ and a ‘scaffold’?  
   * a 'scaffold' is set of contigs in a layout that are connected together by mate pairs. A scaffold defines the order and orientation (DNA strand) for each component contig.  
   
6. What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?  
   * A 'k-mer' is a contiguous sequence of k bases. The reads are split into k-mers to be used in a De Bruijn graph. 
   * The smaller the k-mer seed, the more likely it is to make 'k-1' overlaps to create vertexes in a De Bruijn graph and it also decreases the amount of space required to store DNA sequence. On the other hand, smaller k-mers can make the reconstruction of the sequence more difficult and slower because it increases path ambiguity. By chunking down the DNA, information is lost because longer pieces of DNA are more likely to be unique and thus help reconstruct the DNA better.  
   * Choosing a bigger k-mer increase the amount of memory needed to store the DNA sequence but it decreases the speed of the process because there is less ambiguity. But since finding a 'k-1' overlap is decreased, you can have more disjoints in the reads, which might mean more smaller contigs. However it is a better approach in areas with repeats.  
  
7. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?  
   * The read correction task will replace the original noisy read sequences with consensus sequences computed from overlapping reads. Meaning that Canu builds overlaps between reads. The created consensus is used to correct the reads.   
  
8. How different do different assemblers perform for the same data?  
   * I will answer this question after running SPAdes in the next part of the project execution.  

9. Can you see any other letter appart from AGTC in your assembly? If so, what are those?  
   * using the next line of code, I found no other letter appart from the 4 that symbolize the 4 nucleotides:  
```
   cat canu_pacbio.contigs.fasta | grep -i '[^ATCG]
   ```

  * going back to the results I got from Canu, the histograms show a nice unimodal distribution of the reads.    
![The histograms from Canu PacBio](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/2_canu_PacBio/2_canu_PacBio_output_default_histo.png)  
  
  * I know that I obtained 9 contigs and that one is close to the size of the bacterial chromosome (2.77 Mbp). To get more information about it, I can look in the 'canu_pacbio.contigs.layout.tigInfo' file.  
```
cat canu_pacbio.contigs.layout.tigInfo | tr "\\t" "|" 
# used '|' to facilitate making a Markdown table  
```  
|Blasted|#tigID|tigLen|coverage|tigClass|sugRept|sugBubb|sugCirc|numChildren|
|---|---|---|---|---|---|---|---|---|
|chr|1|2775618|33.11|contig|no|no|yes|10913|
|?|3|211340|23.57|contig|no|no|no|592|
|plasmid5|4|46711|10.61|contig|no|no|no|72|
|plasmid1|6|13390|3.42|contig|no|no|no|7|
|plasmid2|7|40016|25.48|contig|no|no|yes|126|
|plasmid3|8|15608|8.41|contig|no|no|yes|21|
|plasmid4|9|17106|4.27|contig|no|no|yes|9|
|plasmid6|10|27295|6.81|contig|no|no|no|32|
|plasmid6|13|9287|3.05|contig|no|no|no|8|  

** Blasted contigs 4 to 13 and the hit was a perfect match to various plasmids of _E. faecium_, strain E745

   * from the table it looks as if only 3 other contigs can be circularized, while the paper found 5 circularized. If 
  
|Plasmid name	|Size (bp) - from paper| My contigs|Size (bp)|Circularized?|
|---|---|---|---|---|
|Chromosome	|2,765,010|tig 1|2,775,618|yes|
|pE745-1	|223,688|tig 3|211,340|no|
|||tig 6|13,390|no|
|pE745-2	|32,423|tig 7|40,016|yes|
|pE745-3	|9,310|tig 8| 15,608|yes|
|pE745-4	|17,254|tig 9| 17,106|yes|
|pE745-5	|55,167|tig 4| 46,711|no|
|pE745-6	|65,558|tig 10|27,295|no|
|||tig 13|9,287|no|
***
One advantage of the long read technology is that it decreases substantially the difficulties related to the order in which the reads have to be assembled in. However, these reads are more prone to errors compared to short reads. In order to improve the assembly, we can polish the assembly by first mapping the short Illumina reads to the assembly using **BWA-MEM** and then correcting the errors with **Pilon**.

### Mapping of Illumina short reads to the assembly  
   * code in file: ['4_DNA_BWA_on_CanuPacBio.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/4_DNA_BWA_on_CanuPacBio.sh)
   * BWA first needs to construct the FM-index for the contigs resulted from Canu on PacBio sequences. Then the alignment algorithms are invoked with sub-command 'mem' for the BWA-MEM algorithm and it works by seeding alignments with maximal exact matches (MEMs) and then extending seeds with the affine-gap Smith-Waterman algorithm (SW).'samtools sort' outputs directly to 'bam' (no need for separate 'sam' to 'bam' conversion).  
  
***
### Assembly correction with Pilon
   * code in file: ['5_DNA_Pilon_on_CanuPacBio.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/5_DNA_Pilon_on_CanuPacBio.sh)  
   * Pilon takes in the assembly made with Canu and the alignment made by mapping the short Illumina reads against the reference file. By comparing the 2 alignments, Pilon detects inconsistencies and tries to solve them. The result is a corrected assembly in fasta format that will be assessed in the next stage.  