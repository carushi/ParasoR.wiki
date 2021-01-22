# Simulation of conformational changes caused by SNV
Radiam is a novel algorithm to simulate RNA secondary structure with a single point mutation such as substitution, deletion, and insertion. Radiam applies the framework of ParasoR to efficiently compute base pairing probability of a subsequence of long RNAs.

## Options used for the simulation mode of single point mutation
```
-m [S|I|D] # type of mutation
--mout or --mout=[output file name] # write the output to the stdout or specified file
```

## Procedure:

### 1. Preprocessing
Radiam algorithm requires the database of DP matrix and stem probability which is constructed by ParasoR.
Here is an easy example of preprocessing using two computer nodes.
```
ParasoR -i 0 -k 2 # run using the first node
ParasoR -i 1 -k 2 # run using the second node
ParasoR -i 2 -k 2 # connect the ratios of inside and outside variables

ParasoR -i 0 -k 2 --stemdb # compute the stem probability for the first half of the sequence.
ParasoR -i 1 -k 2 --stemdb # compute the stem probability for the last half of the sequence. 
ParasoR -i 2 -k 2 --stemdb # connect the stem probability files
```

### 2. Assessment of conformational change by mutation

After the process of database construction, the simulation can be carried out with an "m" option.

```
ParasoR -i 0 -k 2 --mout=[output file name] -m S --stem # substitution
ParasoR -i 0 -k 2 --mout=[output file name] -m I --stem # insertion
ParasoR -i 0 -k 2 --mout=[output file name] -m D --stem # deletion
```

The below is an example output of substitution simulation for the test sequence,
```
# Base type: 0 (deletion), 1 (A), 2 (C), 3 (G), 4 (U)
# correlation(win): correlation for a part of vector, window size=10
pos	type	max_diff	correlation	correlation(win)
1	2	0.049896	0.999856	0.998630
1	3	0.989273	0.971163	0.988951
1	4	0.063712	0.999636	0.998632
2	1	0.814961	0.943222	0.763569
2	2	0.804554	0.899807	0.953104
2	3	0.810627	0.962410	0.888790
...
```
where max_diff, correlation, and correlation(win) represents the maximum difference of stem probability, Pearson's correlation coefficient for the vector of stem probabilities for the range of maximal span and specified window size size around the mutation.
The start and end of the region where a mutation is induced can be set in a different way as shown below.
```
ParasoR -s 1 -e 100 --mout=[output file name] -m S --stem # substitution
```
