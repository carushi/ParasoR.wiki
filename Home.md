

_Try genome-wide RNA structure prediction on your own PC using ParasoR!_
***

For any short RNA sequence,

you can instantly perform a ParasoR analysis by command lines shown below.

```
    ParasoR --pre -f UCCCG
    ParasoR --pre --input foo.fasta
```

**Here is a [tutorial](https://github.com/carushi/ParasoR/wiki/_Tutorial).**

About parallel computation for long sequences, please refer [ParasoR model](https://github.com/carushi/ParasoR/wiki/_ParasoR).


For detailed analyses, check [Secondary structure prediction](https://github.com/carushi/ParasoR/wiki/_Prediction) and [Basic parameter setting](https://github.com/carushi/ParasoR/wiki/_Parameter).


----


## Change log:
* 20.12.28 -- Add a tutorial for simulation with a single point mutation.
* 18.03.05 -- Fix BLstar parameter reading process. Please use the latest source codes to do in a correct way.
* 17.07.05 -- MFE structure prediction and interaction energy computation were implemented in the latest version (prototype version).
* 16.06.21 -- Calculation of too short sequences (shorter than the length of maximal span) was reported to be not finished in ParasoR mode v1.0.0 due to the file name inconsistency.**[Fix]**
* 16.05.06 -- v1.0 Released.

## External link
* [https://omictools.com/parasor-tool](https://omictools.com/parasor-tool)