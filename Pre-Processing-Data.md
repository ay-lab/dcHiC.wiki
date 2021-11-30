dcHiC accepts sparse matrix/bed pairings as its default input, although other formats can be converted. See below for *.cool* support. 

## .cool

To process .cool files, dcHiC uses the cooler dump feature to obtain the sparse matrix and uses the provided -genomeFile to produce a corresponding bed index file. It accepts .mcool and .cool files. The -genomeFile should be a tab-separated list of chromosomes with their associated sizes. 

```
python preprocess.py -input coolfile.mcool -genomeFile mm10sizes.txt -res 100000 -prefix coolfile
```

**NOTE: If your .cool/.mcool file only covers certain chromosome(s), change the -genomeFile so that it only specifies those.**