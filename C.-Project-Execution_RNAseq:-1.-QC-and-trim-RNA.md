## 1. Quality control with **FastQC**:  

The same concepts discussed for [DNA QC](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/wiki/B.-Project-Execution_assembly%3A-1.-Quality-control_DNA) apply here as well. 
  
What is the accepted minimal quality for a read? It varies on the overall quality of the sequencing and the amount of data you have. For the various modules, there are different pass/fail parameters. For example, per base quality raises an error if the median value is < 25.  
  
***  

### QC for RNA 
  * The code for running FastQC on trimmed BHI reads is in ['9_RNA_fastqc_BHI_pre.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/9_RNA_fastqc_BHI_pre.sh). As you can see bellow, there are several issues with these reads: there are **warnings regarding the sequence length** (which varies up to 100 bp) and regarding the fact that **we have overrepresented sequences**, which likely are adaptor sequences. While all have passed quality control for sequence quality scores, the **report fails for per base sequence content** and **sequence duplication levels**, that reaches 22.8%. Meaning we might have a library prep or sequencing bias, with duplicated sequences.
  
![Overall QC for trimmed BHI](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/report_RNA_fastQC_trim_BHI.png)
   * The code for running FastQC on trimmed serum reads is in ['9_RNA_fastqc_serum.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/9_RNA_fastqc_serum.sh). In this case, the **report fails again on per base sequence content**,**sequence duplication levels** and **per sequence GC content**.  
  
 ![Overall QC for trimmed serum](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/report_RNA_fastQC_serum.png)
   * we got a few untrimmed BHI RNA paired reads. To trim them I wrote this code: [9_RNA_trimmomatic_serum.sh](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/9_RNA_trimmomatic_serum.sh). Since I have paired end RNA reads, the basic command needs two input files, and 4 output files: 2 for the 'paired' output where both reads survived the processing, and 2 for corresponding 'unpaired' output where a read survived, but the partner read did not. Trimmomatic will perform the different filtering steps in the same order as specified on the command line. **In this case the order of the settings is important!**

**Questions:**  
1. How many reads have been discarded after trimming?  
I have performed several trims, and depending on the parameters, the amount of sequences discarded naturally varies. For example, for: `LEADING:20 TRAILING:20 SLIDINGWINDOW:4:15 MINLEN:50`:  
  
|repeat (sequence)|both surviving (%)|dropped (%)|  
|---|---|---|  
|ERR1797969|51.21|11.45|  
|ERR1797970|55.16|11.46|  
|ERR1797971|50.85|13.77%|   

2. How can this affect your future analyses and results?  
   * The quality is good so that is not the problem. However with so many reads being dropped, this might lead to loss of rare RNA, or depending on how the trimming process was done, might skew the RNA expression profile.  
  
3. How is the quality of your data after trimming?  
   * the quality is the same since it was good from the beginning. The trim only affected the per base sequence content by making it more uniform, the per sequence GC content by bringing it closer to a normal distribution, and decreasing almost completely the adapter content:  
   
 ![fastqc before and after trim](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/FastQC_after_trim.png)  
4. What do the LEADING, TRAILING and SLIDINGWINDOW options do?  
   * 'leading' - cut bases off the start of a read, if below a threshold quality Q.  
   * 'trailing' - cut bases off the end of a read, if below a threshold quality Q.  
   * 'sliding window' is a sliding window trimming approach. It starts scanning at the 5's-end of the read and clips the read once the average quality within the window falls below quality threshold Q.   