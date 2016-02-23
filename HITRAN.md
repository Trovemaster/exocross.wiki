ExoCross can be used with the standard HITRAN line list by adding the `HITRAN`keyword anywhere in the input file (outside any sections). This will also require the partition function (`pf`) and isotopologue number (`iso`) defined. 

For example: 

    Temperature  296.0
    Range 0.0  10000.0
    
    Npoints 10001
    
    absorption
    gauss
    hwhm 0.5 (cm-1)
    ioffset 25
    
    hitran
    iso 261
    pf 1000.0
    
    output C2H2_ab_g0.5
    Transitions  26_hit12.par
    
    

