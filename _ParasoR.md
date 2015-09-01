#ParasoR model 

parallel computation.

### Procedure:

### 1. [Divide](#head1)
### 2. [Connect](#head2)
### 3. [Probability calculation](#head3)
### ?. [Memory-saving mode](#head4)

***

##<a name="head1"></a>Divide

* -i
* -k
(K is the number of computer nodes)

###Default:

###Sample:
    ParasoR -i 0 -k 2 ...
    ParasoR -i 1 -k 2 ...

*** 

##<a name="head2"></a>Connect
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
    ParasoR --stem -s 1 -e 10
    ParasoR --stemdb -i 0 -k 2 ...
    ParasoR --stemdb -i 1 -k 2 ...
    ParasoR --stemdb -i 2 -k 2 ... # Connect DB
    ParasoR --stemdb -i 0 -k 2 ... --stdout # Output to stdout


***

##<a name="head4"></a>Memory-saving mode

* --memory

###Sample:
    ParasoR --memory -i 0 -k 2 ...  # 1st cycle constructs shrunk files.
    ParasoR --memory -i 1 -k 2 ...  # 
    ParasoR --memory -i 2 -k 2 ...  # 1st connect constructs an inside and outside part file.
    ParasoR --memory -i 0 -k 2 ...  # 2nd cycle constructs whole files.
    ParasoR --memory -i 1 -k 2 ...  #
    ParasoR --memory -i 2 -k 2 ...  # 2nd connect constructs same douter files with those of not-memory-saving mode.
    ParasoR --memory -s 1 -e 10 ... #
    ParasoR --stemdb -i 0 -k 2 ...  # You can choose memory-saving mode or not for probability calculation independently.