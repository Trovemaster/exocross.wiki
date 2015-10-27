## Doppler 

Example 

     temperature 2000.0 
     absorption
     Doppler



## Gaussian

Example 

     temperature 2000.0 
     absorption
     gaussian
     hwhm .321

## Voigt

Example 

     temperature 2000.0 
     absorption
     voigt
     hwhm .321
     mass 16.0313
     offset 25 (cm-1)



## Lorentzian 
Example 

     temperature 2000.0 
     absorption
     lorentzian
     hwhm .321
     offset 25 (cm-1)

## Pseudo-Voigt 

(see [https://en.wikipedia.org/wiki/Voigt_profile](https://en.wikipedia.org/wiki/Voigt_profile))

The Pseudo-Voigt Profile (or Pseudo-Voigt Function) is an approximation of the Voigt Profile V(x), using a linear combination of a Gaussian curve G(x) and a Lorentzian curve L(x) instead of their convolution.

The Pseudo-Voigt Function is often used for calculations of experimental Spectral line shape profiles.

The mathematical definition of the normalized Pseudo-Voigt profile is given by:
V_p(x)= \eta \cdot L(x) + (1-\eta) \cdot G(x) 
 with  0 < \eta < 1 
There is several possible choices for the  \eta  parameter. A simple formula, accurate to 1%, is:
\eta = 1.36603 (f_L/f) - 0.47719 (f_L/f)^2 + 0.11116(f_L/f)^3
where
f = [f_G^5 + 2.69269 f_G^4 f_L + 2.42843 f_G^3 f_L^2 + 4.47163 f_G^2 f_L^3 + 0.07842 f_G f_L^4 + f_L^5]^{1/5}

Example 

     absorption
     pseudo
     hwhm .321
     mass 16.0313
     offset 25 (cm-1)

## Pseudo-Liu 

Liu_Lin_JOptSocAmB_2001

Example 

     absorption
     pseudo-Liu
     hwhm .321
     mass 16.0313
     offset 25 (cm-1)

## Pseudo-Rocco

Rocco_Cruzado_ActaPhysPol_2012

Example 

     absorption
     pseudo-Rocco
     hwhm .321
     mass 16.0313
     offset 25 (cm-1)


## Voigt-parameters 

`Species` or  `Broadener` starts a section to define the Voigt-type broadening parameters 

     gamma(Voigt) = \sum_i gamma_i (T0_i/T)^n P/P0_i ratio_i 

The keywords are: 
`gamma`, `n`, `T0`, `P0`, `ratio`

The name of the species should be the first thing on the line. 


Example 

     Species
       H2  gamma 0.05 n 0.4 t0 298.0 ratio 0.9
       He  gamma 0.05 n 0.4 t0 298.0 ratio 0.1
     end