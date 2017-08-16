## List:
### 1. [Sequence](#head1)
### 2. [Maximal span](#head2)
### 3. [Start and end position](#head3)
### 4. [Energy parameter](#head4)
### 5. [File prefix](#head5)
### 6. [Text mode](#head6)
### 7. [Hard constraint](#head7)

***

## <a name="head1"></a>Sequence
ParasoR allows [A, C, G, U, T, N, a, c, g, u, t, n] as a type of nucleotides.
Other ambiguous characters are automatically translated to N.
Without any setting, ParasoR computes structures for the human p53 mRNA sequence as a default.

* -f \[seq\] (Direct input)
* --input \[filename\] (Fasta file)
  * ParasoR reads a fasta file and calculates secondary structure for each sequence using a header sequence (like ">hoge") as a file prefix.
* -r
  * This option indicates a calculation of reverse complementary sequences (always invalid during memory-saving mode).


#### Default: (human p53 mRNA sequence)

#### Sample:
    ParasoR -f UCCCG 
    ParasoR --input hoge.fasta
    ParasoR -r -f UCCCG

***

## <a name="head2"></a>Maximal span
ParasoR requires a constraint (W) on the maximal span of base pairs.


A larger W allows ParasoR to find a larger space of structure.
But our previous study suggests that 200 nt is enough for mRNA structure prediction compared to 1000 nt.
* --constraint \[W\]

#### Default: 200

#### Sample:
    ParasoR --constraint 100
* Warning:
 * All possible structures are covered when W=N-1.
 * A base pair closing <b>a hairpin loop of 3-nt long</b> can be considered when <b>W=4</b>. 

***

## <a name="head3"></a>Start and end position
ParasoR computes RNA secondary structure for a limited range by this option during probability calculation procedure of parallel computation.
Please refer [ParasoR model](https://github.com/carushi/ParasoR/wiki/_ParasoR) too.
* -s \[ start position (1-N) \]
* -e \[ end position (s-N) \]

(N: sequence length)

#### Default: (s=1,e=N)

#### Sample:
    ParasoR -s 1 -e 30

***

## <a name="head4"></a>Energy parameter
ParasoR can parse energy files which follow RNAfold parameter file format (v1 and v2).
Or you can choose a type of energy parameter set from T (Turner2004) and A (Andronescu2007).

Setting of the temperature can scale Boltzmann factors of free energies.
But <b>unfortunately, scaling of energy parameters according to the temperature is not implemented yet.</b>

* --energy [file path]
* -T [temperature]

#### Default: (energy=Turner2004, T=37)

#### Sample:
    ParasoR --energy T
    ParasoR --energy /home/carushi/ParasoR/energy_param/rna_turner2004_new.par

***

## <a name="head5"></a>File prefix
ParasoR constructs intermediate output files with a designated file prefix.
Until cd option is invalid, any slash (//) is automatically removed from the prefix to avoid a risk of accidental file disappearance.

If you would like to use other locations, please confirm that they have a same directory structure (containing an outer and prob directory).

In addition, ParasoR appends name specifiers when reading multi FASTA format.
(If the first line is ">align1" with an option "--name test" and "-r", a file prefix will be "testalign1_rev_".)

* --name [prefix]
* --cd

#### Default:

#### Sample:
    ParasoR --name test
    ParasoR --name /home/carushi/other/test --cd

***

## <a name="head6"></a>Text mode
ParasoR constructs intermediate output files in binary format to save file space.
With this option, they are stored in a readable format (but a precision of floating points may decrease).
* --text

#### Default: (off)

#### Sample:
    ParasoR --text


***

## <a name="head7"></a>Hard constraint
ParasoR accepts a hard constraint for a single sequence during non-parallel computation.
If you set n characters within the sequence, ParasoR computes a pseudo interaction energy (only structures having hairpin loop exactly on the n characters without hairpin energies).
* --hard [sequence]

#### Default: (off)

#### Sample:
    ParasoR --hard **.(((nnn)))..* -f AAACCCNNNGGGAUU
