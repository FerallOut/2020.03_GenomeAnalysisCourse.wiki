## 3. Differential analysis:

  * After mapping and counting the reads I found for each gene, the next step is to actually see how the expression of the genes changes between the 2 experimental conditions. Using ['DESeq2.sh'][14_DESeq.R](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/code/14_DESeq.R) I have managed to discover which genes have the largest expression variation out of all the ones that were sequenced.

  * ![Heatmap for top 50 genes](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/heatmap_50genes.png) 

  * When I 'zoom in' on the 10 most interesting genes, I get genes with a variety of functions:

  * ![Heatmap for top 50 genes](https://github.com/FerallOut/2020.03_GenomeAnalysisCourse/blob/master/results/reports/heatmap_10genes.png)

      * | Gene symbol    | Name   | Role                                                         |
        | -------------- | ------ | ------------------------------------------------------------ |
        | NBCAEPAK_01192 | fabG_1 | Essential gene encoding a type II fatty acid synthase > micolic acid that form the cell wall |
        | NBCAEPAK_01198 | accA   | Component of the acetyl coenzyme A carboxylase (ACC) complex that is involved in malonyl-CoA biosynthesis, meaning it is part of the lipid metabolism. |
        | NBCAEPAK_01193 | fabF   | Catalyzes the condensation reaction of fatty acid synthesis and is part of the fatty acid biosynthesis |
        | NBCAEPAK_01196 | cfiB_1 | Component of the acetyl coenzyme A carboxylase complex and is part of the malonyl-CoA biosynthesis pathway |
        | NBCAEPAK_01826 | lacC_2 | D-tagatose 6-phosphate degradation pathway                   |
        | NBCAEPAK_01191 | fabD   | involved in  the pathway fatty acid biosynthesis, part of Lipid metabolism |
        | NBCAEPAK_01447 | purD   | IMP biosynthesis via de novo pathway, part of Purine metabolism |
        | NBCAEPAK_01439 | purC   | IMP biosynthesis via de novo pathway, part of Purine metabolism |
        | NBCAEPAK_01443 | purF   | IMP biosynthesis via de novo pathway, part of Purine metabolism |

  * 
***

### Conclusions

Just like in the paper, my analysis found that some of the genes that had some of the biggest difference in expression between growth in serum and in rich medium belonged to a gene cluster with a role in purine biosynthesis (*pur D, purC, purF*). 

* 