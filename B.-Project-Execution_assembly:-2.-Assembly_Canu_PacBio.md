## Genome assembly with Canu on PacBio long reads  
  
Canu is a _​de novo_ whole-genome shotgun (WGS) assembler especially designed for Nanopore or PacBio long-read reads. It operates in three phases:   
  * correction - to improve the accuracy of bases in reads   
  * trimming - removes adapters and low quality reads   
  * assembly - orders the reads into contigs, generate consensus sequences and create graphs of alternate paths  
(It is possible to separately run one of the tasks by using the -correct, -trim or -assemble options. These options can be useful if you want to correct reads once and try many different assemblies.)  
  

* Input: FASTA or FASTQ, uncompressed or compressed with gzip (.gz), bzip2 (.bz2) or xz (.xz)  
* Canu needs to know the approximate genome size (so it can determine coverage in the input reads) and the technology used to generate the reads.   
* For eukaryotic genomes, coverage more than 20x is enough to outperform current hybrid methods, however, between 30x and 60x coverage is the recommended minimum.   


* basic command:  
```canu [-correct | -trim | -assemble | -trim-assemble] \  
  [-s <assembly-specifications-file>] \  
   -p <assembly-prefix> \  
   -d <assembly-directory> \  
   genomeSize=<number>[g|m|k] \  
   [other-options] \  
   [-pacbio-raw | -pacbio-corrected | -nanopore-raw | -nanopore-corrected] *fastq  
```  
  

* code in file: '2_DNA_Canu_PacBio.sh'  
  
* you get the following files:   
  * <prefix>.report - most of the analysis   
      * the histogram of read lengths  
      * the histogram of k-mers in the raw and corrected reads  > to estimate heterozygosity, esp. if more than 1 peak present  
      * the summary of corrected data   
      * summary of overlaps  
      * the summary of contig lengths.  

  * <prefix>.contigs.fasta - assembled sequence where contigs are the primary output  
  * <prefix>.contigs.fasta - all reads which could be assembled and is the primary assembly, including both unique and repetitive elements.  
  * <prefix>.unitigs.fasta - Contigs, split at alternate paths in the graph  
  * <prefix>.unassembled.fasta - Reads and low-coverage contigs which could not be incorporated into the primary assembly   

* results for default parameters:  
![results_Canu_PacBio_default_parameters](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/2_canu_PacBio/2_canu_PacBio_output_default.png)  
* 'correction/layout' columns: around 79% of the reads had at least 1 overlap.  
* 'evidence' column: a total of 154.1x of raw bases are candidates for correction, which is very good since Canu selects only the longest 40x for correction. So it selects 42.2x for correction that will result in approximately 40x coverage (in the 'corrected' columns).  
* 'rescued' columns: data regarding reads that did not overlap with the rest and were not part of the selected 40x. Usually are part of short plasmids, mitochondria, etc.  
* 'uncorrected' columns, we get data regarding reads too short to be corrected.  
  
![The histograms from Canu PacBio](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/2_canu_PacBio/2_canu_PacBio_output_default_histo.png)  
* for each columns we get statistics, such as N50.  
* found 9 contigs  

Notes:
- Paper III: The software may detect that the quality of the PacBio reads
is not as high as it would be optimal, and stop the assembly. To avoid
that, you can use the option ‘ ​ stopOnReadQuality=false​ ’.

o think about:
- What information can you get from the plots and reports given by the assembler (if you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- What is the difference between a ‘contig’ and a ‘unitig’?
- What is the difference between a ‘contig’ and a ‘scaffold’?
- What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?
- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
- How different do different assemblers perform for the same data?
- Can you see any other letter appart from AGTC in your assembly? If so, what are
those?