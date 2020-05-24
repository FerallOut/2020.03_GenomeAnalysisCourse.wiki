## Genome assembly with SPAdes on Nanopore long reads and Illumina short reads
  
SPAdes can assemble both short and long reads at the same time resulting in hybrid assemblies. It can work with
paired-end reads, mate-pairs and unpaired reads. SPAdes performs trimming of the read data before assembling it. 
  
   * code in file: ['2a_DNA_Spades_Nano_Illumina.sh'](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/2a_DNA_Spades_Nano_Illumina.sh)  

   * output files:  
      * <output_dir>/corrected/ directory contains reads corrected by BayesHammer in *.fastq.gz files; if compression is disabled, reads are stored in uncompressed *.fastq files  
      * <output_dir>/scaffolds.fasta contains resulting scaffolds (recommended for use as resulting sequences)  
      * <output_dir>/contigs.fasta contains resulting contigs  
      * <output_dir>/assembly_graph.gfa contains SPAdes assembly graph and scaffolds paths in GFA 1.0 format  
      * <output_dir>/assembly_graph.fastg contains SPAdes assembly graph in FASTG format  
      * <output_dir>/contigs.paths contains paths in the assembly graph corresponding to contigs.fasta (see details below)  
      * <output_dir>/scaffolds.paths contains paths in the assembly graph corresponding to scaffolds.fasta (see details below)    
  
   * For downstream analysis and scaffold evaluation with Quast and Mummerplot, use 'scaffolds.fasta'  