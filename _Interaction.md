## Interaction energy computation
* --inter
  * A simple way is applied in ParasoR to compute an interaction energy between two sequences. 
  * If the sequence contains more than three ns in the hard constraint with --inter option, ParasoR assumes that the right-hand and left-hand sequences are different molecules and computes the structures having a hairpin loop over the Ns without adding the energy of hairpin loops. 



***
    ParasoR --pre --inter --hard ..(((nnn))).. -f AACCCNNNGGGUU # Compute a specific interaction



![](https://sites.google.com/site/cawatchm/home/Screen%20Shot%202018-04-19%20at%204.36.58%20PM.png)

