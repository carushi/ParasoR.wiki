ParasoR includes many mutable variables.

### Sequence
ParasoR allows "ACGU(T)N" or "acgun" as a type of nucleotides.
Other ambiguous characters are automatically translated to N.

* -f \[seq\] (Direct input)
* --input \[filename\] (Fasta file)
 * ParasoR reads a fasta file and calculates secondary structure for each sequence using a header sequence (like ">hoge") as a file prefix.

#### Sample:
    ParasoR -f UCCCG ...
    ParasoR --input hoge.fasta ...

### Constraint
ParasoR requires a constraint (W) on the maximal span of base pairs.
A larger W allows ParasoR to find a larger space of structure.
But a previous study and our analyses suggest that around 200nt is enough for mRNA structure prediction.
* --constraint \[W\]

#### Sample:
    ParasoR --constraint 100 ...

### Start and end position
This 
For probability calculation of parallel computation,
Please refer [ParasoR model](https://github.com/carushi/ParasoR/wiki/_ParasoR) too.
#### Sample:
    ParasoR -s 1 -e 30

### Energy parameter

#### Sample:
    ParasoR --energy T
    ParasoR --energy /home/carushi/ParasoR/energy_param/rna_turner2004.par

### File prefix

#### Sample:
    ParasoR --name test
    ParasoR --name /home/carushi/other/test --cd

### Binary or text mode

#### Sample:
    ParasoR --text