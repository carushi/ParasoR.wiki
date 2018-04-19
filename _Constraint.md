## Hard constraint
* --hard "[.*()]"
  * ., \*, and () represents loop, any, and stem, respectively, at each nucleotide position.
  * The length must be same with that of a given sequence.
  * Caution: ( and ) are considered as the same motif indicating being base-paired.


-----

    ParasoR --pre -f AAACCCUUUGGGAAA --hard ...(((***)))...



* --mfe
  * compute a minimum free energy structure


-----

    ParasoR --pre --mfe -f AAACCCUUUGGGAAA --struct
