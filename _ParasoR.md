#ParasoR model 
When you set parameters for parallel computation shown below, ParasoR does parallel computing.

* -i \[ id (0-(K-1)) \]
 * This option indicates a job id.
 * Each job can run independently in divide procedure.
* -k \[ total jobs (K) \]
 * K is a number of divided jobs.
 * The larger K decreases a size of required memory for each job.

Through parallel calculationhese procedures, ParasoR requires the same setting of file prefix, text or binary mode, energy parameters, maximal span, and so on.

### Procedure:

### 1. [Divide](#head1)
### 2. [Connect](#head2)
### 3. [Probability calculation](#head3)

### Information:
### 1. [Memory-saving mode](#head4)
### 2. [Recommended job number](#head5)


***

##<a name="head1"></a>Divide

* -i
* -k
(K is the number of computer nodes)

###Default:

###Sample:
    ParasoR -i 0 -k 2 ... # Run in cluster 1
    ParasoR -i 1 -k 2 ... # Run in cluster 2 

*** 

##<a name="head2"></a>Connect
ParasoR needs to run the connect procedure after finishing of all divide procedures.

* --connect
* -i K -k K

###Default:

###Sample:
    ParasoR -i 2 -k 2 ...
    ParasoR --connect ...

***

##<a name="head3"></a>Probability calculation

* -s 1 -e N
 *
* --stemdb
 * invalid for bpp.

###Default:

###Sample:
    ParasoR --stem -s 1 -e 10               # Print stem prob for a limited range.
    ParasoR --stemdb -i 0 -k 2 ...          # Construct stemd, accd, or profd files.
    ParasoR --stemdb -i 1 -k 2 ...          #
    ParasoR --stemdb -i 2 -k 2 ...          # Connect DB of stem, acc, or prof.
    ParasoR --stemdb --stdout -i 0 -k 2 ... # Output the result to stdout instead of construction of files.


***

##<a name="head4"></a>Memory-saving mode
ParasoR provides a memory-saving mode to reduce RAM and HD space.
In memory-saving mode, ParasoR does not construct large temporal douter files.
In addition, this option also inhibits reading of whole sequences and ParasoR partially stores sequences.
* --save_memory
 * ParasoR carries out each procedure with memory-saving mode.
 * Each divide and connect procedure should be done twice.
* --init_file
 * This option is only valid for the connect procedure with memory-saving mode.
 * With this option, ParasoR removes any intermediate file (shrunk, part, and whole, not including temp_douter).

###Sample:
    ParasoR --save_memory -i 0 -k 2 ...  # 1st cycle constructs shrunk files.
    ParasoR --save_memory -i 1 -k 2 ...  # 
    ParasoR --save_memory -i 2 -k 2 ...  # 1st connect constructs an inside and outside part file.

    ParasoR --save_memory -i 0 -k 2 ...  # 2nd cycle constructs whole files.
    ParasoR --save_memory -i 1 -k 2 ...  #
    ParasoR --save_memory -i 2 -k 2 ...  # 2nd connect constructs same douter files with those of not-memory-saving mode.

    ParasoR --save_memory -s 1 -e 10 ... #
    ParasoR --stemdb -i 0 -k 2 ...       # You can choose memory-saving mode or not for probability calculation independently.

***

##<a name="head5"></a>Recommended job number
To decrease a memory size and calculation time, use larger K or smaller W.

* Assume that ParasoR is compiled with MED precision.
* [Using HGC super computer](https://supcom.hgc.jp)
* K: a total number of job (-k)
* W: maximal span (--constraint)
* N: sequence length
* Memory size
 * Normal: O(N+N/K+W^2), Memory-saving: O(N/K+W^2)
* Calculation time
 * Normal: O(NW^2/K+NW), Memory-saving: O(NW^2/K+KW^2+N)



### Normal mode
* K=300, W=200, N=250Mb
* Memory ~ 4GB
* Time ~ 2days
* File size ~ 300 files of 600MB


![Normal mode](https://sites.google.com/site/cawatchm/software/parasor/chrome.png)


### Memory-saving mode
* K=3000, W=200, N=3Gb
* Memory ~ 3.3GB
* Time ~ 18hr
* File size ~ 3000 files of 0.6MB



![Memory-saving mode](https://sites.google.com/site/cawatchm/software/parasor/genome.png)

