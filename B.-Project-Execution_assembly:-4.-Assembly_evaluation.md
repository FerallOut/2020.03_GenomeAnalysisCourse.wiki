## Assembly evaluation

For this purpose, I will use 2 methods to assess the quality of my assemblies: **Quast** and **Mummerplot**. To evaluate my results, I will do a series of tests. I will compare:  
   * the final Canu assembly with the reference genome.  
   * the SPAdes assembly with the reference genome.  
  
I used NCBI Genome to find a reference genome for [_Enterococcus faecium DO_](https://www.ncbi.nlm.nih.gov/genome/?term=Enterococcus%20faecium[Organism]&cmd=DetailsSearch). The statistics and graphs are in 'report.txt' and 'report.pdf'.  
  
**Questions:**
1. What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)  
  *After sorting the contigs by size, the size of the contig that spans the 50% portion of the genome is N50. In the case of N90, is the contig that spans the 90% portion of the genome. The large the size, the better. Each of the statistics can tell a specific thing about the assembly they are describing, so each is usefull in different situations. But in general, I think N50 is the most informative about genome quality.  
  
2. How does your assembly compare with the reference assembly? What can have caused the differences?  
     
|Category|Reference|Canu_PacBio vs ref| Spades_Nano_Ill vs ref|  
|---|---|---|---|  
|# contigs|-|10|18|  
|Largest contig|-|2,775,618|986,763|  
|Total length|3,052,572|3,166,158|3,135,284|   
|CG %|37.87|37.73|37.67|   
|N50|-|2,775,618|840,748|  
|L50|-|1|2|     
|Genome fraction %|-|87.353|87.131|  
  
When comparing the results from the assembly obtained from Canu with PacBio sequences with the one from SPAdes with Nanopore and Illumina sequences, I can see that Canu produced less contigs, had the larger N50. So Canu in this case performed better. If I compare the overall results from these assemblers with the reference genome, I can see that the GC content is pretty similar, but my assemblies are longer than the reference genome.  
  
![Quast results DNA](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/3_6_quast.png)

3. Why do you think your assembly is better/worse than the public one?  
From the numbers alone, I can't say for sure that my assembly is worse than the public one and by how much. However if I look at the misassemblies table and plot above, I have some structural variation: relocations and translocations. So I think that my assembly is worse that the public one.     
  If I also take in consideration the **Mummerplot** (code [here](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/3_DNA_mummer_on_CanuPacBio_ref.sh)), I can clearly see the differences: the inversions are the smaller segments that are perpendicular to the main chromosomal assembly that matches. If I look at the Mummerplot that compares the 2 assemblies together (Canu_PacBio vs SPAdes_Nanopore_Illumina), you can see that the assemblies I have generated are in accordance with each other. So this is not a fault from one of the softwares.  
  
![Mummerplot of chromosome](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/3_6_mummer_b.png)
  
4. Does that mean your assembly is bad? Why?  
I can't say that either because the reference genome has been done some time ago with other softwares, other versions of the current algorithms. So I can't say if the structural variation I observe in my data is the real thing or an artefact, when compared to that reference. But if this was done with the same softwares and compared with the exact result of their assembly, comparatively this is a bad assembly. 