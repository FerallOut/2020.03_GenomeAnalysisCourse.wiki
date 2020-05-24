## Project Execution

The outline of the approach can be found in the [Project Plan](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/wiki/A.-Project-Planning,-workflow-and-data-management#project-plan). Each of the analysis has a separate entry complete with the explanations, basic code structure, results and comments. The full scripts for the code can be found in the [Code](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/tree/master/code) folder. _The extra questions are answered within the description of each used method on each separate page_.

### Genome assembly on​ _E. faecium_  
The first of the three main analysis to be done is genome assembly on _E. faecium_. As detailed in the [Project Plan](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/wiki/A.-Project-Planning,-workflow-and-data-management#project-plan), there are 2 different approaches to doing this: 
1. Before starting, do [quality control](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/wiki/B.-Project-Execution_assembly%3A-1.-Quality-control_DNA) of the reads using **FastQC**, and if needed, trim the reads with **Trimmomatic**:
     1) QC for Illumina  
     2) Trimming Illumina?  
  
Since FastQC and Trimmomatic are not good for long reads, I will only do [QC on Illumina](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/wiki/B.-Project-Execution_assembly%3A-1.-Quality-control_DNA#qc-for-illumina) short reads.  
  
2. do assembly on long reads (PacBio, Nanopore) and include Illumina reads for polishing:    
   A) genome assembly with **Canu** using (cleaned) reads  
   B) assembly evaluation with **Quast** and **Mummerplot**  
   C) polish assembly with Illumina short reads by:  
            &emsp; a) mapping the short reads to the assembly using **BWA-MEM**  
            &emsp; b) correct the genome assembly using **Pilon**   
   D) assembly evaluation with **Quast** and **Mummerplot**  
  
3. do assembly on short Illumina reads and include long reads as well to assemble the contigs correctly:  
   A) genome assembly with **SPAdes**   
   B) assembly evaluation with **Quast** and **Mummerplot**  