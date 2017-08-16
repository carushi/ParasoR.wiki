## Run non-parallel computation


### Tutorial 1
* Sequence: ACCCU

```

ParasoR --pre -f ACCCU --stem
ParasoR --pre -f ACCCU --energy A # Andronescu energy parameters
ParasoR --pre -f ACCCU --acc 0    # Energy of accessibility for each base
ParasoR --pre -f ACCCU --acc 4    # Set a max window size to 5 bases
ParasoR --pre -f ACCCU --bpp=0.1  # bpp>=0.1
ParasoR --pre -f ACCCU --prof
ParasoR --pre -f ACCCU --motif
ParasoR --pre -f ACCCU --struct --centroid

```

### Tutorial 2
* Sequence: fasta file

```

ParasoR --pre --input <fasta> --stem
ParasoR --pre --input <fasta> --stem -s 10 -e 20 # Output stem probability from 10th to 20th

```



## Run parallel computation

### Tutorial 3

* Sequence: default p53 sequence

```
ParasoR -i 0 -k 2
ParasoR -i 1 -k 2
ParasoR -i 2 -k 2
ParasoR --stem -s 20 -e 30 --stdout
ParasoR --stemdb -i 0 -k 2 --stdout

```