
### ParasoR
* C++11

We already tested ParasoR running with Apple LLVM version 6.0, GCC 4.5.3, and 4.8.1.
For standard compilation, GNU automake and autotool are required.

Because ** ParasoR does not depend on specific techniques for parallel computation ** (e.g. MPI, openMP) or multithreading, its parallel computation can be carried out as different jobs (although some dependency remains in the order of jobs).


### Visualization
* Probability: R language 

  * Tested by R.3.1.1

* Structure: Postscript visualization

  * If you require more flexibility, we recommend http://biojs.io/d/drawrnajs using our structure output.