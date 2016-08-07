ExoCross can be used with the standard HITRAN line list by adding the `HITRAN`keyword anywhere in the input file (outside any sections). This will also require the partition function (`pf`) and isotopologue number (`iso`) defined. 

Currently the HITRAN broadening parameters cannot be not used. The quantum numbers are also all ignored. The .states file is not required and ignored if given. The HITRAN total statistical weights are used directly.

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
    
    

HITRAN keyword can also also used for writing in the HITRAN output. In this case the broadening parameters are expected to be specified for air and self as part of the SPECIES section. To invoke HITRAN output use WRITE within the HITRAn section. The ID and ISO should be also specified inside this section.


    
    Temperature  1900.0
    Range 0.0  10000.0
    
    absorption
    stick
    threshold -1e-25
    
    hitran
      write
      id  12
      iso 1
    end
    
    pressure  1.0
    species 
         air   gamma 0.0155 n 0.41 t0 298.0  ratio 0.82 delta 0.000
         self  gamma 0.1070 n 0.77 t0 298.0  ratio 0.18 delta 0.000
    end
    
    mass 40.0
    
    output NO_1900K_HITRAN
    
    States 15N16O.states
    
    Transitions  NO_128_N15.trans.head
    
    

