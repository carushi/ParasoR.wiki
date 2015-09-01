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

Stem probability
Base pairing probability
Boundary probability
Accessibility

RNA profile
Profile motif sequence