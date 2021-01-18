Differential calling with dcHiC "learns" the amount that PC (compartment) values vary between biological replicate datasets and uses those parameters for significance thresholds. However, it is also possible to run dcHiC from start to finish without replicates (for users using HiC-Pro, this means using the allValidPairs file). 

In the input.txt file, put the same name for the "replicate" and "cell line" columns. 

```bash
HMEC  HMEC    /path/to/HMEC
MCF7  MCF7    /path/to/MCF7
MCF10 MCF10   /path/to/MCF10
```

When running the application, specify the replicate parameters (for differential calling) using the -repParams option. These parameters are pre-trained using gold-standard datasets and can be found under "files":

```bash
python dchic.py -res 100000 -inputFile input.txt -chrFile chr.txt -input 2 -parallel 4 -genome mm10 -alignData /path/to/mm10_goldenPathData -repParams miceparams.txt -blacklist mm10blacklist_sorted.bed 
```

