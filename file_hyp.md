
Input hyp file 
--------------

It is usual to label this file with the extension `\*.hyp`. 

It contains readings on a seismic record -- the times and amplitudes of the arrivals of individual phases of seismic waves.
One record is on one line. Number of records is limited to 180.

One entry contains the following items:

|attribute|field <br> no. | fortran <br> format | character <br> positions |  |
| :------- | ----: | :-------: | ---------: | :-----------: |
| sta     |   1  | a5      |  1 -  5   | station name       |
| phase   |   2  | a1      |  7 -  7   | seismic phase [PS] |
| ichan   |   3  | i2      |  9 - 10   | = 99               |
| year    |   4  | i2.2    | 12 - 13   | time of arrival    |
| month   |   5  | i2.2    | 15 - 16   |  "                 |
| day     |   6  | i2.2    | 18 - 19   |  "                 |
| hour    |   7  | i2.2    | 21 - 22   |  "                 |
| minute  |   8  | i2.2    | 24 - 25   |  "                 |
| isec    |   9  | i2.2    | 27 - 28   |  "                 |
| msec    |  10  | i3.3    | 30 - 32   |  "                 |
| micros  |  11  | i3.3    | 34 - 36   | = 000              |
| wx      |  12  | i1      | 38 - 38   | weight code 0 - 4  |
| amp_d   |  13  | 1pe12.6 | 40 - 51   | displacement [m]   |
| pol     |  14  | i1      | 54 - 54   | = 0                |
| amp_v   |  15  | 1pe12.6 | 56 - 67   | velocity [m/s]     |
| period  |  16  | 1pe12.6 | 69 - 80   | period [s]         |

The format is strict only for the station name. The first five characters
of the line are reserved for the station name. The other columns from the sixth
character onwards can be in a free format separated by spaces.

The second item is the phase name.
Program works only with the first character of the phase name,
but it is possible to use more characters (10 max.) for the phase name,
for example `Pn`, `Sg`, `Lg` etc.

These items are not used by the program: 
ichan (number of channel), micros (microseconds), pol (polarity) and
amp_d (displacement). But they must be present in the file,
otherwise the program will not read the file correctly.

The weight codes wx can be 0, 1, 2, 3, 4. Weighing is treated as follows:
1) Calculate weights to the formula
     w = ( 4 - wx ) / 4
2) Calculate the mean weight
   avwt = (sum of all weights w) / (number of arrivals with non-zero weights)
3) The weighting factor used for calculations of object function or rms is
   wt = w / avwt

Therefore, if there is an arrival weight code wx = 4, the residue of this arrival has no effect 
on the calculation of the position of the hypocentre (minimization of the object function). 
For such arrival, the propagation time is calculated only informally.

Example of a hyp file is shown below:
```
LUKC P  99 17 10 08 23 51 44 573 000 0 0.000000e+00  0 0.000000e+00 0.000000e+00
LOSC P  99 17 10 08 23 51 45 486 000 0 0.000000e+00  0 0.000000e+00 0.000000e+00
MUVC P  99 17 10 08 23 51 45 692 000 0 0.000000e+00  0 0.000000e+00 0.000000e+00
SUPC P  99 17 10 08 23 51 46 865 000 0 0.000000e+00  0 0.000000e+00 0.000000e+00
LUKC S  99 17 10 08 23 51 46 965 000 0 1.020000e-09  0 1.147511e-07 5.585000e-02
MORC P  99 17 10 08 23 51 47 542 000 0 0.000000e+00  0 0.000000e+00 0.000000e+00
LOSC S  99 17 10 08 23 51 48 514 000 0 4.600000e-10  0 3.537656e-08 8.170000e-02
MUVC S  99 17 10 08 23 51 48 712 000 0 6.600000e-10  0 6.334049e-08 6.547000e-02
VRAC P  99 17 10 08 23 51 50 530 000 0 0.000000e+00  0 0.000000e+00 0.000000e+00
SUPC S  99 17 10 08 23 51 50 757 000 0 4.000000e-10  0 2.159659e-08 1.163736e-01
MORC S  99 17 10 08 23 51 51 954 000 0 2.800000e-10  0 1.434283e-08 1.226600e-01
VRAC S  99 17 10 08 23 51 57 013 000 0 3.600000e-10  0 3.521636e-08 6.423000e-02
```
