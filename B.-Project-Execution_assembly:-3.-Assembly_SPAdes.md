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

