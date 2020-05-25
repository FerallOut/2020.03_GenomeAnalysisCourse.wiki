## Project Execution

The outline of the approach can be found in the [Project Plan](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/wiki/A.-Project-Planning,-workflow-and-data-management#project-plan). Each of the analysis has a separate entry complete with the explanations, basic code structure, results and comments. The full scripts for the code can be found in the [Code](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/tree/master/code) folder. _The extra questions are answered within the description of each used method on each separate page_.

### Differential gene expression of _E. faecium_ on human serum against rich medium using RNA-Seq data 

The second of the three main analysis to be done is to look at the differential gene expression of _E. faecium_ grown in 2 different conditions: either a rich medium or a depleted medium, such as the one found in human serum.   
  
1. Before starting, do [quality control](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/wiki/B.-Project-Execution_assembly%3A-1.-Quality-control_DNA) of the reads using **FastQC**, and if needed, trim the reads with **Trimmomatic**:
     1) QC for RNA reads  
     2) Trimming RNA reads  
     3) QC for RNA reads again   
  
2. map the corrected RNA reads to the assembly:    
   A) map separately serum RNA reads and BHI RNA reads, using **BWA-MEM**  
   B) count separately the RNA reads with **HTseq-count**  
   C) plot the differential expression with **DEseq2**  