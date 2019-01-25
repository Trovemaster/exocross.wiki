# Task 1: CO cross sections  
1. In /scratch/dp114/<use-name> crete a directory CO. 
2. Copy the CO line list (.trans, .states and .pf files) from [http://exomol.com/data/molecules/CO/12C-16O/Li2015/](http://exomol.com/data/molecules/CO/12C-16O/Li2015/) to the directory CO using `wget`

`wget wget http://exomol.com/db/CO/12C-16O/Li2015/12C-16O__Li2015.trans.bz`

`wget wget http://exomol.com/db/CO/12C-16O/Li2015/12C-16O__Li2015.states.bz`

`wget wget http://exomol.com/db/CO/12C-16O/Li2015/12C-16O__Li2015.pf.bz` 

3. Create an input text file (text in brackets is for comments and can be omitted) as follows 

     temperature 2000.0 (K)
     Range 0 20000 (cm-1)
     
     absorption
     Doppler
     mass 28 (16+12 in Dalton)
     
     States 12C-16O__Li2015.states
     Transitions  12C-16O__Li2015.trans
     
     output CO_Doppler_2000K   (any name)
     



      