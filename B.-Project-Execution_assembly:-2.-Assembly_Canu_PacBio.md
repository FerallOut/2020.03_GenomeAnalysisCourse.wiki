## Genome assembly with Canu on PacBio long reads

Canu is a _​de novo_ whole-genome shotgun (WGS) assembler especially designed for long-read reads.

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