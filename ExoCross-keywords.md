> The position of the keywords is not important. The input is not key-sensitive.

* GNS: Nuclear statistical weight
`gns 2.0`


* Temperature:  Temperature (K):

`Temperature  3000.0`
> Aliases: Temp, Temperature

* PF: input value of the partition function.

`PF  1000.0`

* Range:  Wavenumber range (cm-1) , from to:

`Range 0.0 2000.000` 

> Aliases: Window, Frequencies, Wavenumbers, Range

* Npoints: Number of grid points (usually an odd number) 

`Npoints 100001` 

> Aliases: Npoints, Number-of-points

* Absorption: type of spectra 

`Absorption`

* Emission: type of spectra`  

`Emission`

Only one of these two types is needed, it can appear outside any sections anywhere in the program. 'Absorption' is default. 

* Partfunc or Partition-function: To compute the partition function and its contributions for a set of temperature; it also starts  a section defining the corresponding parameters

- Ntemps: Number of temperature steps
- TempMax, maxtemps: Maximal temperature 
- Moment: Moment to compute
- CP: the same as Moment 3 

* output: File name for crosssections, stick-spectra etc. 
* States, StatesFile, ,StateFiile, States_file, States-File: The name of the .states file
* Transitions, TransitionFiles: The name of the .trans file or the section name for the list of the .trans files. 
* Threshold: Intensity threshold
* Enermax: Energy Threshold
* Gaussian, Gauss, Gauss0, Doppler, Doppl, Doppl0, Box, Bin, Rect,  Sticks, Stick: The type of the line profile. 
* HWHM, HalfWidth: Half width at the half maximum, used for Gauss, Lorenz.
* Mass, Masses: Effective molecular mass (u0), used for Doppl.
* Verbose: verbose level, defines the amount of data to be printed out in the output 

`Verbose 3`
 
        


