## 1. Quality control with **FastQC**:  

The same concepts discussed for [DNA QC](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/wiki/B.-Project-Execution_assembly%3A-1.-Quality-control_DNA) apply here as well. 
  
What is the accepted minimal quality for a read? It varies on the overall quality of the sequencing and the amount of data you have. For the various modules, there are different pass/fail parameters. For example, per base quality raises an error if the median value is < 25.  
  
***  

### QC for RNA 
  * The quality control for all the reads, both BHI and serum, are in the file ['9_RNA_fastqc.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/9_RNA_fastqc.sh)   
  * The quality of the reads in the RNA BHI files:
  * The quality of the reads in the RNA serum files:



  
    * the reads have passed all the QC modules without triggering any warning or alert  
    * for file 1 (E745-1.L500_SZAXPI015146-56_1_clean.fq.gz), **base quality** varies between 28 and 41, showing that the reads have a high quality.  
    * for file 2 (E745-1.L500_SZAXPI015146-56_2_clean.fq.gz), base quality varies a lot more, the overall base quality being between 2 and 41. In both cases, there is an overall tendency for base quality to drop towards the end of the reads. The plot didn't trigger a warning because the lower quantile is not < 10 nor is the median < 25.  
  
**Overall**: 
  - the **per sequence** quality score shows that most reads have a consistent high quality (the distribution is fairly tight in the upper range of the plot). Is is better for the first pair.  
  - the **per tile sequence quality** shows that the quality scores are high and constant across all of the flowcell tile;    
  - the **per base sequence content** profile shows a uniform representation of each of the four bases with %A = %T and %G = %C, meaning that the library is diverse (no bias);  
  - normal **per sequence GC content**: normal distribution with the peak of the curve at the mean GC content for the organism sequenced (37% in this case);  
  - uniform, very low **per base N content**;  
  - all sequences have a length of 90 bp;   
  - no **overrepresented sequences**   
  - **sequence duplication levels** shows that most of the DNA sequences are unique (~83% and ~84% respectively);  
  - no **adapter sequences** were identified in the reads.    
    
**Full reports:**   
&emsp; &emsp; [Report_Illumina_file1](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1_fastqc_DNA_Illumina/E745-1.L500_SZAXPI015146-56_1_clean_fastqc.pdf) &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; [Report_Illumina_file2](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1_fastqc_DNA_Illumina/E745-1.L500_SZAXPI015146-56_2_clean_fastqc.pdf)  
  
**The main figures:**  
  
![Report_Illumina](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1_fastqc_DNA_Illumina/report_inkscape1.png) 
  
* since the quality of the Illumina reads is very good, **I will not trim the reads at all**.  