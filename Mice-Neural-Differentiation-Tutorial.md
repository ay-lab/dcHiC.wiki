# Mice Neural Differentiation Tutorial
This is a quick tutorial on running dcHiC with neural differentiation data from "Multiscale 3D Genome Rewiring During Mice Neural Development," a [2017 paper](https://www.cell.com/cell/pdf/S0092-8674(17)31137-6.pdf) from _Bonev, et al._ It will cover all steps, including HMFA, differential calling and visualization. 

First, download some sample pre-processed data from [this Dropbox link](https://www.dropbox.com/sh/jq5jrnx0kkyerm6/AACogCsAzlxaqh6LoIsn4D2fa?dl=0). This contains 100kb data for two replicates for chromosomes 16 and 17, the gene position bed file, and LaminB data for mESC/NPC. Also download the blacklist from "files" in this GitHub repository and the goldenPath GC/TSS data for eigenvector alignment [here](https://www.dropbox.com/sh/48rjs73sou8c0kv/AACR9n3JwKoFRS4LH4u2O473a?dl=0). 

## Initial Steps
First, make sure your environment contains all of the necessary pre-requisite packages, and that you've cloned the code repository to a directory. Create a separate repository to run everything. In there: 

Create the tab-delimited input.txt file:

```bash
mESC.Rep1    mESC    /path/to/mESC_Rep1_Data
mESC.Rep2    mESC    /path/to/mESC_Rep2_Data
NPC.Rep1     NPC     /path/to/NPC_Rep1_Data
NPC.Rep2     NPC     /path/to/NPC_Rep2_Data
CN.Rep1      CN      /path/to/CN_Rep1_Data
CN.Rep2      CN      /path/to/CN_Rep2_Data
```

Create the chr.txt file:

```bash
16
17
```

## Running dcHiC and Visualization

From there, we run dcHiC with the two chromosomes in sequence (will require 4+ GB of RAM). Be sure to change the paths to dchic.py and the mm10_goldenpathData. Also be sure to have the blacklist from our repository. You can download goldenpathData for both mice and human genomes [here](https://www.dropbox.com/sh/b9fh8mvkgbcugee/AABfzDQcF_Lt27TjfgrPswrta?dl=0).
 
```bash
python /path/to/dchic.py -res 100000 -inputFile input.txt -chrFile chr.txt -input 2 -alignData /path/to/mm10_goldenpathData -genome mm10 -blacklist mm10blacklist_sorted.bed
```

This will produce all results specified in the documentation.

To visualize pairwise comparisons, create a tab-delimited visualization.txt file.

```bash
NPC_vs_mESC_full_compartment_details.bedGraph      NPC_vs_mESC    compartment
CN_vs_NPC_full_compartment_details.bedGraph        CN_vs_NPC      compartment
CN_vs_meSC_full_compartment_details.bedGraph       CN_vs_mESC     compartment
MultiComparison_full_compartment_details.bedGraph  MultiComp      compartment
mESC_LaminB1_mm10.10Kb.bedGraph                    mESC_LaminB1   lamin
NPC_LaminB1_mm10.10Kb.bedGraph                     NPC_LaminB1    lamin
```

Using this, run:

```bash
Rscript /path/to/igvtrack.r mm10 visualization.txt
```
## Results

For a quick check, your visualization results should match [the chr16/chr17 results here](https://dchic-viz.imfast.io/mice_multiComparison.html). This web file also has RNA-Seq TPM values.  

You may also check the ~45-50 mb region of mESC to NPC/CN, where there is a [well-documented](https://www.cell.com/cell/pdf/S0092-8674(18)31561-7.pdf) compartment change of the Dppa4 gene domain. This gene, one associated with STEM-cell pluripotency, should be in the A compartment in mESC's and in the B compartment elsewhere. 