# Enriched Gene Ontologies 

Significant differential compartment changes directly reflect biological changes. To utilize this, we provide a utility with a broad set of features to perform experiment and experiment-group specific GO enrichment. It extracts significant biological relationships from compartment changes alone. The core idea is a three step process:

1) Using MFA-normalized, comparable PC values, identify bins where specific cell line(s) have PC values that are comparatively greater/less than the others (different run modes explained below). 
2) Overlap these with significant differential bins (as identified by dcHiC) and find all genes.
3) Using ToppGene's web API, use these genes to perform GO enrichment. 

All of this can be run in one step using gofilter.py. Results will be output in a tab-delimited text file. There are a few user options: 

### Configuration

In a cohort of cell lines, you can examine biological processes based on compartment changes in one specific cell line or in a group of cell lines. Determining the comparison configuration—which cell line(s) to examine—is the first step.

This is done with a two-line configuration file, where the first line contains experiment(s) you specifically wish to examine and the second line contains all others (comma-separated). **These should be the same as those in the dcHiC -inputFile**. 

For instance, let's say you want to compare five different cell lines: A, B, C, D, and E. If you want to see A-specific biological processes, this is the configuration file:  

```bash
A
B,C,D,E
```

If A and B belong to one class of cells and C/D/E belong to another, you can examine A and B together (as a cell group) like this: 

```bash
A,B
C,D,E
```

### Orientation

Once you have decided which cell line/cell group to examine, you must choose whether you want to look for positively/negatively enriched biological processes. Specifically, there are two run orientations: "active to inactive" and "inactive to active." 

The first will take all bins where the specified cell line/cell group is positively enriched (see "Run Option" for more specifics). The second will take all bins where the specified cell line/cell group is negatively enriched. 

### Run Option

There are 3 run options: "direction," "sign," and "both." The combination of run option + orientation determines the analysis procedure.

**"Sign"** is the most general option. It only looks at the PC value sign of the specified cell line/group. For "active to inactive," it takes all bins where the cell line/group has positive PC values. For "inactive to active," it takes bins where the cell line/group has negative values.

**"Direction"** is more specific. For "active to inactive," it takes bins where PC values of the specified cell line/group are _greater_ than all others. For "inactive to active," it takes bins where PC values of the specified cell line/group are _less_ than all others. This is the typically-used run option. 

**"Both"** combines these. For "active to inactive," it takes bins where PC values of the specified cell line/group are _greater_ than all others _and_ positive. For "inactive to active," it takes bins where PC values of the specified cell line/group are _less_ than all others _and_ negative.

### Slack

With the configuration, orientation, and run option, dcHiC can identify all bins where a cell line/group is positively or negatively enriched. The final step is to overlap these with significant differential bins and perform GO enrichment on those genes. In the overlap process, however, some important genes may lay in bins just outside of significance thresholds or adjacent to very significant PC changes. As such, users can specify a "slack" in this overlap process (the default is 0). 

### Typical Run Mode

The number of options may seem intimidating. To save you some time, we offer a word of advice from our testing on the best run modes. For orientation, we typically used "active to inactive" is used to find biologically processes that are _positively_ enriched in a given cell line/group. In run option, "direction" and "both" provided more specificity than "sign," and we used a slack of 0. 

## Run Options  

| Argument              | Meaning                 
| --------------------- | ----------------------- |
| **-dir**                | Overarching run directory, with all chromosome ("chr_XX") directories 
| **-diffcompt**                | Differential compartment file (be sure not to use "full compartment details")
| **-config**                | Experiment configuration text file 
| **-outprefix**                | Prefix for output files
| **-genome**               | Genome: mm10/mm9/hg38/hg19
| **-geneBed**         | Bed file containing gene positions (hg38/mm10 examples available in "files"). 
| **-runOption**             | 1 for direction, 2 for sign, 3 for both 
| **-orientation**         | 1 for Active to Inactive, 2 for Inactive to Active 
| **-slack**               | Number of bins around a differential compartment to take genes from. Default = 0. 

## Example

Consider a scenario examining three cell lines: mESC (mouse embryonic stem cells), NPC (neural progenitors), and CN (cortical neurons). When examining the significant differential compartments called by dcHiC where mESC > NPC and mESC > CN, we expect to find important genes for mESC-specific processes. In this example, we would use -runOption 1 (direction). From there, identifying important mESC GO biological processes in these compartments is a two-step process. 

#1) Create the configuration file:
```bash
mESC
NPC,CN
```

#2) Run the script. 
```bash
python gofilter.py -config config.txt -genome mm10 -geneBed /path/to/mm10_gene_pos.bed -runOption 1 -outprefix mESC_direction -orientation 1 -dir /path/to/Directory -diffcompt /path/to/Differential_Compartments.bedGraph 
```

Look for a final file titled "GO_mESC_direction.txt" that will have GO results in a tab-delimited format.

If instead interested in neuronal-specific genes, you might want to look at genes in differential compartments where NPC and CN are both positive and have greater compartment values than mESC. In that case, the configuration file would look like this:
```bash
NPC,CN
mESC
```