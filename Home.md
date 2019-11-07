Welcome to the `TITANS` wiki. `TITANS` is a trio-based transcriptome-wide association study which addresses transmission disequilibrium of transcripts via pseudo-sibling simulation. We used TITANS to analyze trio-based data for autism spectrum disorder (ASD) but `TITANS` can be applied to any trio genotyped data.

### Method Overview
We used phased trios genotyping data with two disease-free parents and a diseased offspring. We generated pseudo-sibling genotypes by recombining the phased parental strands. We will obtain 3 pseudo-siblings in a family.

![](https://github.com/qlu-lab/TITANS/blob/master/Fig/TWAS_workflow_A.png)

Next, we imputed the gene expression (GE) for probands and pseudo-siblings using `UTMOST` and `FUSION` on 12 brain tissues. After imputing GE for the gene, we fit a conditional logistic regression for probands and pseudo-siblings.

![](https://github.com/qlu-lab/TITANS/blob/master/Fig/TWAS_workflow_B.png)

### Contents of Wiki

[Installation](https://github.com/qlu-lab/TITANS/wiki/Installation) of **TITANS**

[Prepare](https://github.com/qlu-lab/TITANS/wiki/2.-Prepare-data) data

[Tutorials](https://github.com/qlu-lab/TITANS/wiki/3.-Tutorials)

[Interpretation]
