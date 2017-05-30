# ParasoR model 
When you set parameters for parallel computation shown below, ParasoR does parallel computing.

* -i \[ id (0-(K-1)) \]
  * This option indicates a job id.
  * Each job can run independently in divide procedure.
* -k \[ total jobs (K) \]
  * K is the number of divided jobs.
  * The larger K decreases the size of required memory for each job.

The way of parallelisation in ParasoR is based on SPMD technique (single program, multiple data), in which structure prediction of a long sequence is just distributed into multiple jobs.
This is very simple technique so that **ParasoR has no dependency on MPI, OpenMP, or multithreading libraries**.
ParasoR is, thus, suitable to be run on SGE (UGE) as well as personal computers.
However, there is still **some dependency on job orders** (Divide, Connect, and probability calculation procedures) to obtain a result of globally consistent folding.
It is also **necessary to use the same setting through these three procedures**, for example, file prefix, text or binary mode, energy parameters, and maximal span.

### Procedure:

### 1. [Divide](#head1)
### 2. [Connect](#head2)
### 3. [Probability calculation](#head3)

### Information:
### 1. [Memory-saving mode](#head4)
### 2. [Recommended job number](#head5)


***

## <a name="head1"></a>Divide
It is a default procedure when an option _i_ and _k_ has a value.
When you would like to divide a calculation into K jobs, you are able to run each job independently.
For example, if you have two clusters, job 0 can be run in cluster 1 and job 1 in cluster 2.
Then, they create files whose name are like "outer/[prefix]temp_douter_inside_[job id]_[total jobs]_[maximal span]" and "outer/[prefix]temp_douter_outside_[job id]_[total jobs]_[maximal span]".
* -i \[ id (0-(K-1)) \]
* -k \[ total jobs (K) \]

### Default:

### Sample:
    ParasoR -i 0 -k 2 ... # Run in cluster 1
    ParasoR -i 1 -k 2 ... # Run in cluster 2 

*** 

## <a name="head2"></a>Connect
ParasoR needs to run the connect procedure after finishing of all divide procedures.
ParasoR finally constructs two files; 1) [prefix]douter_inside_[maximal span] and 2) [prefix]douter_outside_[maximal span].

* --connect
* -i [ total jobs (K) ] -k K
* -t
 * Usually, intermediate files made in divide procedures would be removed after connect procedure.
 * This option prevents their removals.

### Default:

### Sample:
    ParasoR -i 2 -k 2 ...
    ParasoR --connect ...

***

## <a name="head3"></a>Probability calculation
Based on connected files, ParasoR calculates many structure features.
To select a feature, please refer [Secondary structure prediction](https://github.com/carushi/ParasoR/wiki/_Prediction).

* -s [start (1-N)] -e [end (s-N)]
 * ParasoR computes a selected feature from s to e position.
* --stemdb -i [job id] -k [ total jobs (K) ]
 * ParasoR computes stem prob instead of bpp with this option.
 * With this option, a sequence is automatically divided into K fragments and regional structures are computed.

### Default:

### Sample:
    ParasoR --stem -s 1 -e 10               # Print stem prob for a limited range.
    ParasoR --stemdb -i 0 -k 2 ...          # Construct stemd, accd, or profd files.
    ParasoR --stemdb -i 1 -k 2 ...          #
    ParasoR --stemdb -i 2 -k 2 ...          # Connect DB of stem, acc, or prof.
    ParasoR --stemdb --stdout -i 0 -k 2 ... # Output the result to stdout instead of construction of files.


***

## <a name="head4"></a>Memory-saving mode
ParasoR provides a memory-saving mode to reduce RAM and HD space.
In memory-saving mode, ParasoR does not construct large temporal douter files.
In addition, this option also inhibits reading of whole sequences and ParasoR partially stores sequences.
* --save_memory
 * ParasoR carries out each procedure with memory-saving mode.
 * Each divide and connect procedure should be done twice.
* --init_file
 * This option is only valid for the connect procedure with memory-saving mode.
 * With this option, ParasoR removes any intermediate file (shrunk, part, and whole, not including temp_douter).

### Sample:
    ParasoR --save_memory -i 0 -k 2 ...  # 1st cycle constructs shrunk files.
    ParasoR --save_memory -i 1 -k 2 ...  # 
    ParasoR --save_memory -i 2 -k 2 ...  # 1st connect constructs an inside and outside part file.

    ParasoR --save_memory -i 0 -k 2 ...  # 2nd cycle constructs whole files.
    ParasoR --save_memory -i 1 -k 2 ...  #
    ParasoR --save_memory -i 2 -k 2 ...  # 2nd connect constructs same douter files with those of not-memory-saving mode.

    ParasoR --save_memory -s 1 -e 10 ... #
    ParasoR --stemdb -i 0 -k 2 ...       # You can choose memory-saving mode or not for probability calculation independently.

***

## <a name="head5"></a>Recommended job number
To decrease a memory size and calculation time, use larger K or smaller W.

* Assume that ParasoR is compiled with MED precision.
* [Using HGC super computer](https://supcom.hgc.jp)
* K: total job number (-k)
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
* File size ~ 300 files of 1.3GB


![Normal mode](https://sites.google.com/site/cawatchm/software/parasor/chrome.png)


### Memory-saving mode
* K=3000, W=200, N=3Gb
* Memory ~ 3.3GB
* Time ~ 18hr
* File size ~ 3000 files of 0.6MB



![Memory-saving mode](https://sites.google.com/site/cawatchm/software/parasor/genome.png)