
Input hyp file 
--------------

It is usual to label this file with the extension `\*.hyp`. 

It contains readings on a seismic record -- the times and amplitudes of the arrivals of individual phases of seismic waves.
One record is on one line. One entry contains the following items:

|attribute|field <br> no. | fortran <br> format | character <br> positions |  |
| :------- | ----: | :-------: | ---------: | :-----------: |
| sta     |   1  | a4      |  1 -  4   | station name       |
| phase   |   2  | a1      |  6 -  6   | seismic phase [PS] |
| ichan   |   3  | i2      |  9 - 10   | = 99               |
| year    |   4  | i2.2    | 12 - 13   | time of arrival    |
| month   |   5  | i2.2    | 15 - 16   |  "                 |
| day     |   6  | i2.2    | 18 - 19   |  "                 |
| hour    |   7  | i2.2    | 21 - 22   |  "                 |
| minute  |   8  | i2.2    | 24 - 25   |  "                 |
| isec    |   9  | i2.2    | 27 - 28   |  "                 |
| msec    |  10  | i3.3    | 30 - 32   |  "                 |
| micros  |  11  | i3.3    | 34 - 36   | = 000              |
| wt      |  12  | i1      | 38 - 38   | weight code 0 - 4  |
| amp_d   |  13  | 1pe12.6 | 40 - 51   | displacement [m]   |
| pol     |  14  | i1      | 54 - 54   | = 0                |
| amp_v   |  15  | 1pe12.6 | 56 - 67   | velocity [m/s]     |
| period  |  16  | 1pe12.6 | 69 - 80   | period [s]         |

The format is strict for the first two columns `'(a4, 1x, a1)'`, 
other columns may be in free format separated by a space.

These items are not used by the program: 
ichan (number of channel), micros (microseconds), pol (polarity) and
amp_d (displacement).


The weight codes wx can be 0, 1, 2, 3, 4. Weighing is treated as follows:
1) Calculate weights to the formula
   - linearly up to hypo3d version 10.65
     w = ( 4 - wx ) / 4
   - quadratically from hypo3d version 10.66
     w = [( 4 - wx ) / 4]^2
2) Calculate the mean weight
   avwt = (sum of all weights w) / (number of arrivals with non-zero weights)
3) The weighting factor used for calculations of object function or rms is
   wt = w / avwt

Therefore, if there is an arrival weight code wx = 4, the residue of this arrival has no effect 
on the calculation of the position of the hypocentre (minimization of the object function). 
For such arrival, the propagation time is calculated only informally.



