# Filtering Chromosomes With Large Structural Variations

Structural variations, like translocations and chromothripsis, can cause issues with quantifying matrix covariance and thus compartment calls. We attempt to quantify the "amount" of structural variation by measuring relative hotspots of interactions off-diagonal. To that end, we created a z-score-type measure named "SVscore." dcHiC automatically filters samples from a particular chromosome with SVscore > 1 (although this threshold can easily be changed).

To get SVscores, use the svscore.r script. Before using it, be sure to have the _ice_ python file defined in the same directory or in your path with all necessary [dependencies](https://github.com/hiclib/iced). There are two arguments to the script. First, a tab-delimited input file of sparse matrices and bed files, like this (see [this page](https://github.com/ay-lab/dcHiC/wiki/Pre-Processing-Correlation-Matrices) for creation): 

```bash
file    name    prefix
/path/to/HMEC_Rep_1.matrix    /path/to/HMEC_Rep_1.bed    HMEC.1
/path/to/HMEC_Rep_2.matrix    /path/to/HMEC_Rep_2.bed    HMEC.2
/path/to/T47D_Rep_1.matrix    /path/to/T47D_Rep_1.bed    T47D.1
... 
```

Second, add a project name. Run it like so:
```bash
Rscript svscore.r inputfile.txt projname
... 
```

The final output will be a tab-delimited file with the SVscore for each chromosome of each experiment. 

## Examples of SVscore

In this example, large-scale rearrangements in chromosome 8 of NCC24 create issues in the correlation. The SVscore assigned to NCC24 is 20.354 whereas the SVscore assigned to HFE145 is 0.416; if the filter is employed, dcHiC would remove NCC24. 

![](https://dchicsvscore.imfast.io/sv2.png)

Even relatively small SV's can create downstream SV issues. Take, for instance, MKN1 and HFE145 in chromosome 9. In this case, the HFE145 score is 1.066, slightly above the threshold, while the MKN1 score is 3.779. 

![](https://dchicsvscore.imfast.io/sv3.png)

