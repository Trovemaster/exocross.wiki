Cross-sections using Gaussian profile where only the states labelled A2Pi (upper) and X2Pi (lower) are selected. 

    (PS cross-sections)
    
    Temperature 2000.0
    Range 0.  45000.0
    
    Npoints 45001
    
    filter
     upper 7 A2Pi
     lower 7 X2Pi
    end
    
    emission
    gaussian
    hwhm 1.0
    
    output PS_emis_2000_AX
    
    States      PS.states
    Transitions  PS.trans
    

The filter command has the following structure

    upper col Label 
    lower col Label 

where `upper` and `lower` refer to the upper and lower states, respectively; `label` is the reference label (number or string) which appear in the `col` -column  (integer, 1,2,3...) . 

>Filters are case-sensitive.




