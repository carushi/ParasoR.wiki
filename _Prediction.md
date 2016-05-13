### List:

### 1. Structure
### 2. Probability of base pair
### 3. Accessibility
### 4. Motif
### 5. Boundary probability


***

##<a name="head1"></a>Structure
ParasoR calculates two types of structure 1) γ-centroid structure and 2) structures with reliable base pairs.
Both of them has no incompatible base pairs but they are based on different measures.

* γ-centroid structure
* structures with reliable base pairs
 * bpp >= 1/(1+γ)

#### Default: (invalid, γ=1.0)
#### Samples:
    ParasoR --struct
    ParasoR --struct=0.5 

### Structure images
#### Samples:
    ParasoR --struct --image --prof

(Global)
Structure 

***

## Probability of base pair

* Stem probability
* Base pairing probability

####Default: (bpp)
####Sample:
    ParasoR --bpp ...
    ParasoR --bpp=0.5 ...
    ParasoR --stem ...

***

## Accessibility
####Default: (window=10)
####Sample:
    ParasoR --acc
    ParasoR --acc -w 20

## Motif
RNA profiles represent a loop probability of each loop type (Bulge, Outer=Exterior, Hairpin, Multi, Stem, and Interior).
A profile motif sequence shows the first letter of the loop name based on the highest RNA profiles at each position.
####Default:
####Sample:
    ParasoR --prof
    ParasoR --motif
## Boundary probability
A boundary probability corresponds to the probability that there is no base pair with its right side at each position.

####Default: 
####Sample:
    ParasoR --pre --boundary
