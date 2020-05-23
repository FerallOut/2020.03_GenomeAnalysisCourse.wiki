## Genome assembly with SPAdes on Nanopore long reads and Illumina short reads
  
SPAdes can assemble both short and long reads at the same time resulting in hybrid assemblies. It can work with
paired-end reads, mate-pairs and unpaired reads.  
  
* code in file: '2a_DNA_Spades_Nano_Illumina.sh'  
* basic command: 'spades.py [options] -o <output_dir>'  
  
SPAdes performs a trimming of the read data.  

***********

Input data
Specifying single library (paired-end or single-read)
SPAdes added support for taking short and long reads as inputs in SPAdes 3.0
    
--12 <file_name>     File with interlaced forward and reverse paired-end reads.

-1 <file_name>     File with forward reads.

-2 <file_name>     File with reverse reads.

--merged <file_name>     File with merged paired reads. If the properties of the library permit, overlapping paired-end reads can be merged using special software. Non-empty files with (remaining) unmerged left/right reads (separate or interlaced) must be provided for the same library for SPAdes to correctly detect the original read length.

-s <file_name>     File with unpaired reads.    

*********

- SPAdes takes as input paired-end reads, mate-pairs and single (unpaired) reads in FASTA and FASTQ. 
- For IonTorrent data SPAdes also supports unpaired reads in unmapped BAM format (like the one produced by Torrent Server). However, in order to run read error correction, reads should be in FASTQ or BAM format. Sanger, Oxford Nanopore and PacBio CLR reads can be provided in both formats since SPAdes does not run error correction for these types of data.

-To run SPAdes 3.14.0 you need at least one library of the following types:

    Illumina paired-end/high-quality mate-pairs/unpaired reads
    IonTorrent paired-end/high-quality mate-pairs/unpaired reads
    PacBio CCS reads

- Illumina and IonTorrent libraries should not be assembled together. All other types of input data are compatible. SPAdes should not be used if only PacBio CLR, Oxford Nanopore, Sanger reads or additional contigs are available.

********************
<output_dir>/corrected/ directory contains reads corrected by BayesHammer in *.fastq.gz files; if compression is disabled, reads are stored in uncompressed *.fastq files
<output_dir>/scaffolds.fasta contains resulting scaffolds (recommended for use as resulting sequences)
<output_dir>/contigs.fasta contains resulting contigs
<output_dir>/assembly_graph.gfa contains SPAdes assembly graph and scaffolds paths in GFA 1.0 format
<output_dir>/assembly_graph.fastg contains SPAdes assembly graph in FASTG format
<output_dir>/contigs.paths contains paths in the assembly graph corresponding to contigs.fasta (see details below)
<output_dir>/scaffolds.paths contains paths in the assembly graph corresponding to scaffolds.fasta (see details below)  
A scaffold is a construct of multiple contigs bridged by poly N characters. For downstream analysis, use 'scaffolds.fasta'  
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