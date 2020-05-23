## Genome assembly with Canu on PacBio long reads

Canu is a _​de novo_ whole-genome shotgun (WGS) assembler especially designed for long-read reads.  
  



* basic command:  
```canu [-correct | -trim | -assemble | -trim-assemble] \  
  [-s <assembly-specifications-file>] \  
   -p <assembly-prefix> \  
   -d <assembly-directory> \  
   genomeSize=<number>[g|m|k] \  
   [other-options] \  
   [-pacbio-raw | -pacbio-corrected | -nanopore-raw | -nanopore-corrected] *fastq```  
  
* code in file: '2_DNA_Canu_PacBio.sh'  
  
* you get the following files:  
files:
  
  * <prefix>.report - status messages, execution logs, Most of the analysis   
      * the histogram of read lengths  
      * the histogram of k-mers in the raw and corrected reads  
      * the summary of corrected data   
      * summary of overlaps  
      * the summary of contig lengths.  
  
You can use the k-mer corrected read histograms with tools like GenomeScope to estimate heterozygosity and genome size. In particular, histograms with more than 1 peak likely indicate a heterozygous genome. See the Canu FAQ for some suggested parameters.  
  
* <prefix>.contigs.fasta - assembled sequence where contigs are the primary output  
~~~
Notes:
- Paper III: The software may detect that the quality of the PacBio reads
is not as high as it would be optimal, and stop the assembly. To avoid
that, you can use the option ‘ ​ stopOnReadQuality=false​ ’.
~~~
o think about:
- What information can you get from the plots and reports given by the assembler (if
you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- What is the difference between a ‘contig’ and a ‘unitig’?
- What is the difference between a ‘contig’ and a ‘scaffold’?
- What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?
- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
- How different do different assemblers perform for the same data?
- Can you see any other letter appart from AGTC in your assembly? If so, what are
those?