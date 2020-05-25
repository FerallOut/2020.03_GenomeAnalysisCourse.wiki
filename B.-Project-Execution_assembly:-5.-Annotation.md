## Structural and functional annotation of the assemblies

For the functional annotation of my assemblies, I will use both **Prokka** (code [for Canu_assembly](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/7_DNA_Prokka_on_CanuPacBio.sh) and [for SPAdes_assembly](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/7a_DNA_Prokka_on_SpadesNano.sh)) and **EggNOGmapper**. Prokka is specifically designed for annotation of prokaryotic genomes. It predicts genetic elements. EggNOGmapper is a website-based tool for fast functional annotation of already predicted sequences using precomputed eggNOG-based orthology entries. 
  
Prokka saves the results in the following files:
   * .gff - contains both sequences and annotations. It can be viewed directly in Artemis or IGV  
   * .gbk - standard Genbank file derived from the master .gff.  
   * .fna - nucleotide FASTA file of the input contig sequences  
   * .faa - protein FASTA file of the translated CDS sequences
  
**Questions:**
1. What types of features are detected by the software? Which ones are more reliable a priori?
2. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?   
These are the numbers recovered by looking at the Overview file with Artemis (Ctrl+O) or from the output text file.  
  
|Feature|Canu_PacBio|SPAdes_Nano_Illumina|Paper|
|---|---|---|---|
|contigs|10|54||
|bases| 2691129|2668911||
|tRNA| 70|51||
|CDS| 3086|3051||
|rRNA| 18|13||
|tmRNA| 1|1||

3. Why is it more difficult to do the functional annotation in eukaryotic genomes?
4. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?
5. How can you evaluate the quality of the obtained functional annotation?
6. How comparable are the results obtained from two different structural annotation softwares?

To visualize the annotation, I used **Artemis ART**.

