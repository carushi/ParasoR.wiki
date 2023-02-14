
### ParasoR
* C++11

We tested ParasoR running with 
* Apple LLVM: 6.0 and 14.0.0
* GCC: 4.5.3 and 4.8.1

Before compiling the sources, GNU automake and autotool are required.

Because **ParasoR utilizes simple parallel processes rather than specific techniques (e.g. MPI, openMP, and multithreading) for parallel computation, just running multiple jobs with setting different index numbers in the option is enough for its parallelization (although some dependency remains in the order of jobs).


### Visualization
* (Optional) R language 

  * R.3.1.1 is tested

* Postscript visualization

  * If it is necessary to have more flexibility, http://biojs.io/d/drawrnajs and http://rna.tbi.univie.ac.at/forna/ are recommended.