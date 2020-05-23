## 1. Quality control with **FastQC**:

Low quality input data can lead to errors or artefacts later in the subsequent analysis steps. Therefore we need to check the quality of the data and if necessary, to remove parts of the reads or ever complete reads, if they are below the threshold we set. Other problems might be the presence of adapters in the reads. Recheck by doing another quality control.  

The software I use, **FastQC** has a variety of graphical depictions of read quality. It can take in 'BAM', 'SAM' or 'FastQ' files. In my case, I have '.fq' files that are structured like this:  
   * a sequence identifier with information about the sequencing run and the cluster (starts with **@**)
      * Instrument ID (FCC171FACXX)  
      * Flowcell Lane (2)  
      * tile number within the flowcell lane (1101)  
      * X-position (2120)
      * Y-position (2201)
      * #CTTCCTCC - index number for a multiplexed sample
      * /1 - shows the member of a pair in a pair-read
   * sequence
   * a separator
   * quality scores of base calling - in encoded as ASCII character; the character varies depending on what Phred quality score was used (e.g. Phred+33)  

To **check if the reads are single or paired end**, you can look at the number of files with reads and at the reads within the files:
  * If the reads are paired end, then you would have 2 de-interleaved files, one for each pair (e.g. R1.fastq and R2.fastq). 
  * Else, if you have just one file, parse through the data to make sure all the IDs are unique. If they are not unique, you have paired ends in an interleaved file.   
`module load bioinfo-tools`   
`module load samtools`  
`zcat E745-1.L500_SZAXPI015146-56_1_clean.fq.gz | head` # check the first few lines to get a sense of the IDs  
   * in my case, the first ID is: '@FCC171FACXX'  
   * so I use the next line to check if it is unique:  
`zgrep @FCC171FACXX E745-1.L500_SZAXPI015146-56_1_clean.fq.gz | head -100000  | sort | uniq -c | sort -rgk 1,1 | head`  
   * the results show that my IDs are unique in each file, therefore _I have paired end reads separated in 2 files_.  
  * also, check the number of reads in both my files:  
`zcat E745-1.L500_SZAXPI015146-56_1_clean.fq.gz | grep @ | wc -l`  
`zcat E745-1.L500_SZAXPI015146-56_2_clean.fq.gz | grep @ | wc -l`   # each file has 1666667 reads

What is the accepted minimal quality for a read? It varies on the overall quality of the sequencing and the amount of data you have. For the various modules, there are different pass/fail parameters. For example, per base quality raises an error if the median value is < 25.  

   * basic command:  
    'fastqc [-o output dir] [--(no)extract] [-f fastq|bam|sam] [-c contaminant file] seqfile1 .. seqfileN'  
***

     1) QC for Illumina
  * code in file: '1_DNA_fastqc_Illumina.sh'   
  * The quality of the reads in the 2 files:  
    * the reads have passed all the QC modules without triggering any warning or alert  
    * for file 1 (E745-1.L500_SZAXPI015146-56_1_clean.fq.gz), **base quality** varies between 28 and 41, showing that the reads have a high quality.  
    * for file 2 (E745-1.L500_SZAXPI015146-56_2_clean.fq.gz), base quality varies a lot more, the overall base quality being between 2 and 41. In both cases, there is an overall tendency for base quality to drop towards the end of the reads. The plot didn't trigger a warning because the lower quantile is not < 10 nor is the median < 25.  

[Report_Illumina_file1](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1_fastqc_DNA_Illumina/E745-1.L500_SZAXPI015146-56_1_clean_fastqc.pdf) &emsp;&emsp;&emsp; [Report_Illumina_file2](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1_fastqc_DNA_Illumina/E745-1.L500_SZAXPI015146-56_2_clean_fastqc.pdf)  

- overall: 
  - the **per sequence** quality score shows that most reads have a consistent high quality (the distribution is fairly tight in the upper range of the plot). Is is better for the first pair.
  - the **per tile sequence quality** shows that the quality scores are high and constant across all of the flowcell tile;  
  - the **per base sequence content** profile shows a uniform representation of each of the four bases with %A = %T and %G = %C, meaning that the library is diverse (no bias); 
  - normal **per sequence GC content**: normal distribution with the peak of the curve at the mean GC content for the organism sequenced (37% in this case);
  - uniform, very low **per base N content**;
  - all sequences have a length of 90 bp; 
  - no **overrepresented sequences** 
  - **sequence duplication levels** shows that most of the DNA sequences are unique (~83% and ~84% respectively);
  - no **adapter sequences** were identified in the reads.  

![New_dir_tree](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1fastqc_DNA_Illumina/images/fastqc_Illumina_DNA_2tile_qual.png)    

![New_dir_tree](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1fastqc_DNA_Illumina/images/fastqc_Illumina_DNA_3seq_qual.png)     

![New_dir_tree](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1fastqc_DNA_Illumina/images/fastqc_Illumina_DNA_4base_content.png)     

![New_dir_tree](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1fastqc_DNA_Illumina/images/fastqc_Illumina_DNA_5cg_content.png)      

![New_dir_tree](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1fastqc_DNA_Illumina/images/fastqc_Illumina_DNA_6base_n_content.png)     

![New_dir_tree](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1fastqc_DNA_Illumina/images/fastqc_Illumina_DNA_7length.png)      

![New_dir_tree](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1fastqc_DNA_Illumina/images/fastqc_Illumina_DNA_8duplication.png)     

![New_dir_tree](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/1fastqc_DNA_Illumina/images/fastqc_Illumina_DNA_9adapters.png)     
***

     1) QC for PacBio
  * code in file: '1a_DNA_trimmomatic_Illumina.sh' 
***

     1) QC for NanoBio
  * code in file: '1a_DNA_trimmomatic_Illumina.sh' 
***

Extra-questions to answer

- How is the quality of your data?
- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?
     1) QC for Illumina
     2) Trimming Illumina?
     3) QC for PacBio
     4) Trimming for PacBio
     5) QC for NanoPore
     4) Trimming for NanoPore

     