## PlasmidFinder  
  
Besider blasting the contigs to figure out to which plasmids they mapped to, I used [PlasmidFinder](https://cge.cbs.dtu.dk/services/PlasmidFinder/) to find the plasmids directly from my assemblies. I used the preset settings of the website and, since _E. faecium_ is a Gram-positive bacteria, I used the corresponding database.
  
For the assembly with Canu, I got this data: ['PlasmidFinder_Canu.txt'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/PlasmidFinder_Canu.txt)  
  
![plasmidfinder1](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/PlasmidFinder1_canu.png)   
  
![plasmidfinder2](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/PlasmidFinder2_canu.png)  
  
![plasmidfinder3](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/PlasmidFinder3_canu.png)

For the assembly with SPAdes, I got this data: ['PlasmidFinder_Spades.txt'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/PlasmidFinder_Spades.txt)   
  
![plasmidfinder1](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/PlasmidFinder1_spades.png)   
  
![plasmidfinder2](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/PlasmidFinder2_spades.png)  
  
![plasmidfinder3](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/PlasmidFinder3_spades.png)
    
Basically, PlasmidFinder detected the same plasmids in both assemblies, just that in Canu assembly the plasmids are found as duplicates as well.  