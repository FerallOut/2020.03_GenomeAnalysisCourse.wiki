## Genome assembly with SPAdes on Illumina short reads

SPAdes can assemble both short and long reads at the same time resulting in hybrid assemblies. It can work with
paired-end reads, mate-pairs and unpaired reads.

~~~
Notes:
- Spades requires A LOT of memory and LONG running times. In order
to reduce the running time set just one kmer size (by default Spades
will use several) and never use the option --careful in this lab. You can
also skip the error correction part, but in those cases spades will use
even more memory.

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