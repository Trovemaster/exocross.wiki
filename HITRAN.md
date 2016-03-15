ExoCross can be used with the standard HITRAN line list by adding the `HITRAN`keyword anywhere in the input file (outside any sections). This will also require the partition function (`pf`) and isotopologue number (`iso`) defined. 

_Currently is not working for STICKS_

Currently the HITRAN broadening parameters cannot be not used, as well as the quantum numbers are all ignored. The .states file is not required and ignored if given. The HITRAN total statistical weights are used directly.

For example: 

    Temperature  296.0
    Range 0.0  10000.0
    
    Npoints 10001
    
    absorption
    gauss
    hwhm 0.5 (cm-1)
    
    hitran
    iso 261
    pf 1000.0
    
    output C2H2_ab_g0.5
    Transitions  26_hit12.par
    
    

