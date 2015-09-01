
### Step:


### 1. [Move to src directory in the downloaded folder](#head1)
### 2. [Make an executable file](#head2)
### 3. [Test](#head3)

***

## <a name="head1"></a>Move to src directory in the downloaded folder 


Type cd (UNIX or Linux) or dir (Windows) command.

    cd (target directory)
    dir (target directory)

For example, if ParasoR folder is at /home/carushi/Downloads/ParasoR/,

    cd /home/carushi/Downloads/ParasoR/src


***

## <a name="head2"></a>Make an executable file
Type make (and make install) command

    make
    make install    


A variable **VAR** alternates a float precision.

Also c++0x is allowed to be used for ParasoR compilation as follows.

    make C++11=c++0x VAR=LONG
    # use c++0x and long double.
    make C++11=c++11 VAR=SHORT
    # use c++11 and float.

During this compilation, ParasoR determines a home directory.

If you would like to change the location of ParasoR folder, please recompile ParasoR.


***

## <a name="head3"></a>Test
Run a test script.

    make test

Or

    sh check.sh


Then, ParasoR creates test outputs to the doc folder.

* doc/pre.txt

 * stem probability 

* doc/pre_r.txt

 * stem probability for an anti-sense sequence

* doc/stem.txt

 * stem probability for an anti-sense sequence by parallel calculation

* doc/stem_mem.txt

 * stem probability for an anti-sense sequence by parallel calculation with memory-saving mode

* doc/struct.txt

 * centroid structure with a reliability of base pairing probability

In prob folder, you can find sample structure images.

* prob/Sample0__stem_0_se=0_1748_gamma=1.ps
* prob/Sample0__prof_0_se=0_1748_gamma=1.ps
