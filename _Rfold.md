## Rfold model (not parallel calculation)

Command: ParasoR --pre

In this mode, ParasoR computes a partition function and features shown below.

### 1. [Bpp](#head1)
### 2. [Stem prob](#head2)
### 3. [Acc](#head3)
### 4. [RNA profile](#head4)
### 5. [Centroid structure](#head5)

### <a href="head1"></a>Bpp

    ParasoR --pre
    ParasoR --pre --bpp=0.1 # Output only Bpp >= 0.1

    #Format: * {tab} Left position (1-N) {tab} Right position {tab} Bpp
    *       1       5       6.491984539e-08

### <a href="head2"></a>Stem prob

    ParasoR --pre --stem

    #Format: * {tab} Base (ACGU) {tab} : {tab} Stem prob
    *       A       :       0.002837564766

### <a href="head3"></a>Acc

    ParasoR --pre --acc
    ParasoR --pre --acc -w 20

    #Format: Range (Left-Right) {tab} : {tab} Acc (kcal/mol)
    *       1-11    :       7.115570499

### RNA profile

    ParasoR --pre --prof
    
    #Format: pos {tab} : {tab} Bulge,Outer,Hairpin,Multi,Stem,Interior,
    *       1       :       0,0.9971624352,0,0,0.002837564766,0,

    ParasoR --pre --motif

    #Format: motif sequence fasta file
    >File prefix
    OSSSSSSSMSSSSHHHHHHHHHHSSSSMMMMMSSISSSBSSSSSISSSHHHHHHHHHSSS....


### Centroid structure

    ParasoR --pre --struct 
    ParasoR --pre --struct=0.5 --image # Output images (*.ps file) for global or local centroid structures (γ=0.5)
    ParasoR --pre --struct --image --prof # Output images coloured by RNA profile information

    #Format: bracket style secondary structure
    #structure .(((((((.((((..........))))........(((.(((((.(((.........))).)))))))).......((((((....))))))....((((...........))))..))))))).(((((....((......((((...(((......)))..))))...))...)))))...............................((((..................))))...........................((((((((.(((((....((......(((((.....)))))......))....))))).)))...)))))..(.....((((((...(................(((.........))).........((.((((..((.................((((((((.(((.....)))...))).))))).........))..)))).))........).))))))...)...(((((((.((((((....)).))))..((......))...(((((((((..........))).))))))...((.(((.(((((....((((((((......(((((((...............))).))))......))))))))...)))))))).))))))))).......(((((((...((((.............((((...))))..............((((((((.(((((..........))))).)))...)))))..(((((((.((.............................))..))))))).........)))).)))))))...............(((((............((.(((.........))).))..........)))))...............................(((......((..((((((.............((((............................................................................)))).............))))))..))........))).................................((((..............................................................................((((((((......))))))))..(((((.(((..(.(((......))).)..))).)))))...................................)))).............(((((.((....................)).))))).............................................................(((((.((((.(((((........(((.....)))...)))))...)))).))))).............................................((....)).........................(((((.((((((((..................((((((((.(((.((((...................(((((..............)))))............................))))))))))).))))..(((........)))...............((........))...))....))))))..)))))....

### Sample output (Bpp)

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
