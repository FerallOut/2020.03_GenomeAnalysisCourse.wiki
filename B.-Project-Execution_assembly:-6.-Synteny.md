## Synteny with Blast and Artemis ACT

In order to visualize synteny, I need a comparison file besides the files I want to compare. I can use one of three types of comparison files in ACT:  
   * BLAST (v 2.2.2): The 'blastall' command must be run with the -m 8 flag => one line of information per HSP.  
   * MegaBLAST  
   * MSPcrunch: MSPcrunch is program that post-processes BLAST v 1 output into an easier to read format (must have -d flag)  
    
If choosing BLAST, then first step is to make a BLAST database with local sequences out of the assemblies I have. Then query the database using 'blastall': for nucleotide sequence use 'blastn' or 'megablast', while for peptide sequence database with a peptide sequence use 'blastp'.

I have decided to compare my assemblies with [_E.faecium 745_](https://www.ncbi.nlm.nih.gov/genome/?term=Enterococcus%20faecium[Organism]&cmd=DetailsSearch) and with [_E.faecium VRE_](https://www.ncbi.nlm.nih.gov/genome/871?genome_assembly_id=744820). Here is the code for creating the '.crunch' files for [Canu_PacBio](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/8_DNA_synteny_on_CanuPacBio.sh) synteny and [SPAdes_Nanopore_Illumina](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/8a_DNA_synteny_on_SpadesNano.sh) synteny, with each of the 2 reference genomes I have chosen.    
  In the following synteny plots, red regions represent similar sequences with same orientation, while blue areas regions represent similar sequences but it represents an inversion compared to the reference file.     
  
![synteny_E475_Canu_VRE](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/synteny_artemis_canu.png)  
  