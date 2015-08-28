## Rfold model (not parallel calculation)

Command: ParasoR --pre

In this mode, ParasoR computes a partition function and features shown below.

### Bpp

    ParasoR --pre
    ParasoR --pre --bpp=0.1 # Output only Bpp >= 0.1

    * {tab} Left position (1-N) {tab} Right position {tab} Bpp
    *       1       5       6.491984539e-08

### Stem prob

    ParasoR --pre --stem

    * {tab} Base (ACGU) {tab} : {tab} Stem prob
    *       A       :       0.002837564766

### Acc

    ParasoR --pre --acc

    Range (Left-Right) {tab} : {tab} Acc (kcal/mol)
    *       1-11    :       7.115570499

* Structure

### Sample output

    #-Check working directory: /home/carushi/ParasoR
    #-Temperature 37 616.321
    #-Read Energy  -> /home/carushi/ParasoR/energy_param/rna_turner2004.par
    #-Test with an example sequence: atgttgtacctggaaaacaatgcccagtcccagtatagcgagccgcagtacac...
    #-Check file prefix: Sample0_
    # Not parallel, Rfold computing
    # AUGUUGUACCUGGAAAACAAUGCCCAGUCCCAGUAUAGCGAGCCGCAGUA...
    #--Z: 842.6108594
    *       1       5       6.491984539e-08
    *       2       6       3.664824311e-07
    *       1       6       0
    *       3       7       1.888145784e-07    

### Bpp

   ParasoR --pre

### Stem probability
ParasoR --pre --stem