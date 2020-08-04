# Pre-Processing O/E Correlation Matrices

When performing compartment analysis on Hi-C datasets, the first step is to obtain O/E correlation matrices. dcHiC uses dense tab-delimited matrices as its input, like [this one](https://www.dropbox.com/s/phk7uk87izb5efu/mESC_Chr16.txt?dl=0). We offer a local processing pipeline to convert sparse matrices (and corresponding bed files) to O/E correlation matrices; dcHiC also accepts input from HOMER and Juicebox. See input options below: 

## Hi-C Pro

Within the "data" section of the Hi-C Pro "hic_results" folder, there are validPairs files containing filtered reads for each data replicate processed in the format below. Because dcHiC learns parameters from replicates, it needs these validPairs interactions (not the allValidPairs). 

```bash
read name / chr_reads1 / pos_reads1 / strand_reads1 / chr_reads2 / pos_reads2 / strand_reads2 
```

You will further see in the "matrix" section of the "hic_results" directory that there are sparse matrices and their corresponding bed files. 

### Option 1: Processing Through R (Sparse matrix + bed file) 

Using the "buildmatrix" function under the HiC-Pro utilities folder, first create the sparse matrix/bed files for each replicate's validPairs. 
After doing this, you will need to run createMatrix.R, which requires an input text file for specifications. 
It should be like the one below, with rows delimiting Hi-C profiles: the first column for matrices, the second for bed files, and the third for the file prefix.

```bash
/path/to/HMEC_Rep_1.matrix    /path/to/HMEC_Rep_1.bed    HMEC.1
/path/to/HMEC_Rep_2.matrix    /path/to/HMEC_Rep_2.bed    HMEC.2
/path/to/T47D_Rep_1.matrix    /path/to/T47D_Rep_1.bed    T47D.1
... 
```

From here, run createMatrix.R. The first argument is the input text file, and the second is the user-desired name for a directory containing results. 

```bash
Rscript createMatrix.R input.txt CorrelationMatrices
```

#### The resulting directory will contain a directory for each prefix (like "HMEC.1_mat") with ".matrix" files that are ready to use in dcHiC. Be sure to specify "-input 2" when running dchic.py.  

### Option 2: HOMER (Replicate validPairs) 

For those familiar with HOMER, it can also be used to pre-process data with the following steps:

1. Use the replicate validPairs and "makeTagDirectory" with the -HiCSummary option 
2. Run "analyzeHiC" with the -bgonly option to create a background model (this can also be omitted as Step 3 will do it automatically)
3. Run "runHiCpca.pl" with a few edits. If making a copy of the file, ensure that the functions "analyzeHiC" and "prepForR.pl" point to their original locations. If you want to save computational power, comment out the PCA step (as you will be performing MFA!) beyond the lines:
```bash
while ($id >= 0) {
        $id = wait();
}
```

Also remove "chrTmpFile2" in this line:
```bash
`rm -f "$rInputFile" "$chrTmpFile" "$chrTmpFile2"`;
``` 

The resulting files will have the extension "chr__.2.tmp." The complete command may look like this:
```bash
/path/to/makeTagDirectory heart_cardiac_myo.HiCPro -format HiCsummary /path/to/replicateValidPairs
/path/to/analyzeHiC heart_cardiac_myo.HiCPro -res 100000 -bgonly
/path/to/runHiCpca.pl heart_cardiac_myo.HiCPro heart_cardiac_myo.HiCPro -res 100000 -genome hg38 -pc 2
``` 

#### After HOMER processing, these files are ready to use in dcHiC. Be sure to specify "-input 1" in dchic.py program arguments. 

## _.hic_

To process _.hic_ files, dcHiC uses the native Pearsons function of the [Java JAR of Juicebox tools](https://github.com/aidenlab/juicer/wiki/Pearsons) to perform calculations and merely does some reformatting in preprocess.py, whose arguments are shown below: 

| Argument              | Meaning                 
| --------------------- | ----------------------- |
| **-input**            | The O/E contact matrix from Juicebox or the _.cool_ file (see below) 
| **-mode**             | A number to specify processing mode: 1 for Juicebox input and 2 for _.cool_ input
| **-genomeFile**       | Chromosome size files (two column tab-separated file with chromosomes and their sizes; see [this dropbox](https://www.dropbox.com/sh/b8arrl7tzl1nzc3/AABV-1kSy93dB32peZ0ocfd4a?dl=0) for examples)
| **-res**              | Resolution of processing (i,e. 100000)
| **-prefix**           | FOR OPTION 1: Enter chromosome of file (i,e, 'X' or '3'). FOR OPTION 2: Enter prefix of file you wish to run

To run, follow appropriate steps to run O/E correlation matrix processing (tip: using the JAR, add a -p for resolutions higher than 500kb). 

```bash
java -jar juicer_tools.jar pearsons NONE hicfile.hic 3 BP 100000 pearsons_100Kb.txt -p # pearsons_100Kb.txt is the O/E correlation of chr3
python preprocessing.py -input pearsons_100kb.txt -mode 1 -genomeFile hg38sizes.txt -res 100000 -prefix 3 
```

#### After preprocess.py, this matrix is ready to use in dcHiC. Be sure to specify "-input 2" in dchic.py arguments. 

## _.cool_

To process _.cool_ files, dcHiC uses the cooler _dump_ feature to obtain the sparse matrix and uses the provided -genomeFile to produce a corresponding bed index file. Accepts .mcool and .cool.

```bash
python preprocessing.py -input coolfile.mcool -mode 1 -genomeFile hg38sizes.txt -res 100000 -prefix coolfile
```

### NOTE: If your .cool/.mcool file only covers certain chromosome(s), change the -genomeFile so that it only specifies those.

#### After obtaining the sparse matrices, use createMatrix.R as specified above. 