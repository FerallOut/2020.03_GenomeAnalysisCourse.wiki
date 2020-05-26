## 1. Quality control with **FastQC**:  

The same concepts discussed for [DNA QC](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/wiki/B.-Project-Execution_assembly%3A-1.-Quality-control_DNA) apply here as well. 
  
What is the accepted minimal quality for a read? It varies on the overall quality of the sequencing and the amount of data you have. For the various modules, there are different pass/fail parameters. For example, per base quality raises an error if the median value is < 25.  
  
***  

### QC for RNA 
  * The code for running FastQC on trimmed BHI reads is in ['9_RNA_fastqc_BHI_pre.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/9_RNA_fastqc_BHI_pre.sh). As you can see bellow, there are several issues with these reads: there are **warnings regarding the sequence length** (which varies up to 100 bp) and regarding the fact that **we have overrepresented sequences**, which likely are adaptor sequences. While all have passed quality control for sequence quality scores, the **report fails for per base sequence content** and **sequence duplication levels**, that reaches 22.8%. Meaning we might have a library prep or sequencing bias, with duplicated sequences.
![Overall QC for trimmed BHI](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/report_RNA_fastQC_trim_BHI.png)
   * The code for running FastQC on trimmed serum reads is in ['9_RNA_fastqc_serum.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/9_RNA_fastqc_serum.sh). In this case, the **report fails again on per base sequence content**,**sequence duplication levels** and **per sequence GC content**.  
 ![Overall QC for trimmed serum](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/report_RNA_fastQC_serum.png)
   * we got a few untrimmed BHI RNA paired reads. To trim them I wrote this code: [9_RNA_trimmomatic_serum.sh](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/9_RNA_trimmomatic_serum.sh). Since I have paired end RNA reads, the basic command needs two input files, and 4 output files: 2 for the 'paired' output where both reads survived the processing, and 2 for corresponding 'unpaired' output where a read survived, but the partner read did not. Also to note that unlike other softwares,Trimmomatic will perform the different filtering steps in the same order as specified on the command line. In this case the order of the settings is important!

**Questions:**  
1. How many reads have been discarded after trimming?  
2. How can this affect your future analyses and results?  
3. How is the quality of your data after trimming?  
4. What do the LEADING, TRAILING and SLIDINGWINDOW options do?    
  


  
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
  
