## Structural and functional annotation of the assemblies

  Annotation refers to finding the location (which sequence, where on the sequence and on which strand) of features (such as coding genes) and link them with the attributes that are known for them (e.g. for the gene product: what it is, is it known, does it have a function, where is it located?).   
For the functional annotation of my assemblies, I will use both **Prokka** (code [for Canu_assembly](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/7_DNA_Prokka_on_CanuPacBio.sh) and [for SPAdes_assembly](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/7a_DNA_Prokka_on_SpadesNano.sh)) and **EggNOGmapper**. Prokka is specifically designed for annotation of prokaryotic genomes. It predicts genetic elements. EggNOGmapper is a website-based tool for fast functional annotation of already predicted sequences using precomputed eggNOG-based orthology entries. 
  
Prokka saves the results in the following files:
   * .gff - contains both sequences and annotations. It can be viewed directly in Artemis or IGV  
   * .gbk - standard Genbank file derived from the master .gff.  
   * .fna - nucleotide FASTA file of the input contig sequences  
   * .faa - protein FASTA file of the translated CDS sequences
  
EggNOGmapper gives you access to the annotation files online: for [Canu](http://eggnog-mapper.embl.de/job_status?jobname=MM_7vqi76pe) and [SPAdes](http://eggnog-mapper.embl.de/job_status?jobname=MM_1k_46z6w).  
  
**Questions:**
1. What types of features are detected by the software? Which ones are more reliable a priori?
The features that Prokka finds are:  
   * for protein coding genes:  
      * promoter  
      * ribosome binding site  
      * coding sequence (signal peptide, protein domains, structure)  
      * terminator
   * for non-coding genes:  
      * tRNA  
      * rRNA  
      * ncRNA  
   * other:  
      * repeat patterns  
      * operons  
      * ORI  
  
I think it is easy to find start and stop codons of the CDS since they are only a few, tRNA (because of anti-codon structure), rRNA (a few: 5s, 16s, 23s).   
  
2. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?   
These are the numbers recovered by looking at the Overview file with Artemis (Ctrl+O) or from the output text file.  
  
|Feature|Canu_PacBio|SPAdes_Nano_Illumina|Paper|
|---|---|---|---|
|contigs|10|54||
|bases| 2691129|2668911||
|tRNA| 70|51||
|CDS| 3086|3051|3095|
|rRNA| 18|13||
|tmRNA| 1|1||  
|'hypothetical genes'|1327|1306||  
|queries in EggNOG|0|3||
  
   * to find the number of 'hypothetical genes' I used the following code:  
```
grep 'hypothetical protein' *.faa | wc -l
```  
![Artemis_example](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/Artemis_act_Canu.png)   
  
 ![DNAplotter_prokka](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/prokka_dnaplotter_total.png)  
  
3. Why is it more difficult to do the functional annotation in eukaryotic genomes?  
The increased difficulty in annotating eukaryotic genomes comes from the more complex structure of the genome, where there is a much lower number of coding genes proportional to the length of the genome. Also the regulatory elements of the genes can be placed much further away from the CDS but still functional due to the 3D compaction of the DNA strands. On top of that, there are vast areas of DNA with yet unknown function. Also, repetitive sequences need to be masked for the annotation to proceed.  
  
    
4. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?  
'Hypothetical proteins' are protein sequences that have no similarity to known protein sequences. These proteins could be due to the low quality of the assembly, which would also lead to low quality annotation. It could also be that those proteins have not been studied before and so there is no function that could be assigned to them. In order to compensate for the lack of experimental information, one way to tackle this would be to combine information from a variety of sources, such as:   
  
   * from **protein family databases** you might find distantly related proteins  
   * can check if there are any **protein motifs** in the structure of the hypothetical protein, then assign the functions of those motifs to the protein  
   * an even more basic step would be to start from the **intrinsic features of the amino acid sequence**, and see what kind of folding the new protein might have (_de novo_ structure prediction). Then use the fold to search in **protein folding databases**, etc  
  
5. How can you evaluate the quality of the obtained functional annotation?  
In a bacteria belonging to a certain family, there are certain genes that they are supposed to have. The quality of the annotation can be verified by checking if the genes specific to the family it belongs to exist in your annotation. Another way is to annotate in the same way a reference genome of the closest bacteria you can find and then compare the number and types of genes they have.  
  
6. How comparable are the results obtained from two different structural annotation softwares?  
The 2 annotation softwares function in different ways. Basically EggNOGmapper doesn't do any _ab initio_ prediction, it just looks up genes and proteins that it has been provided with from a software, for example like Prokka. However, the extra annotations from EggNOGmapper helps you do further analysis of the genes, such as categorizing them. 