
Output file hy3
---------------

Output file `hy3` is a text file that contains the results of the hypocenter calculation performed by the program `hypo3d`.
Obviously, the output file is created with the same name as the input event file, but with the extension `\*.hy3`.

The output file format is designed to be human-readable and combines both tabular and textual information to provide an overview of the hypocenter calculation results.

The output file is structured in three main sections:
- The first part provides general information about the program, model, event, and the initial parameters used for the calculation.
- The second part is a tabular listing of the stations used in the calculation, along with observed and calculated arrival times, residuals, amplitudes, frequencies, and other relevant parameters for each station.
- The third part is a summary of the hypocenter calculation results, including the calculated origin time, location (x, y, z), magnitude, error estimates, and other relevant parameters such as the root mean square (rms) of time residuals, angular gap, number of iterations, and error ellipse parameters.

### Example output file:

#### first part:
general information about the program, model, event, etc.
```text
program       :hypo3d, rev. 2026-01 - v10.82    
model         :edu_grad.mod
model error   :0.000 s
reading error :0.050 s
create time   :26-03-01 11:57:08
event         :20171008_235144.hyp
start(x,y,z,t):   (   0.00,   0.00,   0.00,   0.00)
fixed coordinates:(       ,       ,       ,       )
```
If fixed coordinates are used in the calculation, they will be listed as fixX, fixY, fixZ, fixT flag in the "fixed coordinates" line. Then the fixed coordinates will be listed in the "start(x,y,z,t)" line, and the calculated coordinates will be listed in the "hypocenter data" section at the end of the file.
If no fixed coordinates are used, this line will be empty as shown above. 

#### second part:
list of stations, observed and calculated arrival times, residuals, amplitudes, frequencies, etc.
```text
reference time:17-10-08 23:51
-----------------------------------------------------------------------
 sta   |obs. t.|cal. t.|res. |amplitude|freq|w| epi |hypo |baz|toa|xmag
       |  [s]  |  [s]  | [s] |  [m/s]  |[Hz]| |[km] |[km] |[o]|[o]|    
-----------------------------------------------------------------------
LUKC  P|  44.57|  44.55|0.028| 0.00E+00|99.9|0|  9.9| 20.6| 89|150|
LOSC  P|  45.49|  45.49|-.002| 0.00E+00|99.9|0| 19.2| 26.3|281|130|
MUVC  P|  45.69|  45.62|0.069| 0.00E+00|99.9|0| 20.0| 27.1|217|129|
SUPC  P|  46.87|  46.78|0.082| 0.00E+00|99.9|0| 29.1| 34.1|351|117|
LUKC  S|  46.97|  46.94|0.023| 1.15E-07|17.9|0|  9.9| 20.6| 89|150|-0.4
MORC  P|  47.54|  47.52|0.023| 0.00E+00|99.9|0| 33.9| 38.5|247|113|
LOSC  S|  48.51|  48.54|-.030| 3.54E-08|12.2|0| 19.2| 26.3|281|130|-0.6
MUVC  S|  48.71|  48.77|-.061| 6.33E-08|15.3|0| 20.0| 27.1|217|129|-0.4
VRAC  P|  50.53|  50.53|0.001| 0.00E+00|99.9|0| 53.9| 56.9| 44| 99|
SUPC  S|  50.76|  50.75|0.011| 2.16E-08| 8.6|0| 29.1| 34.1|351|117|-0.5
MORC  S|  51.95|  52.00|-.042| 1.43E-08| 8.2|0| 33.9| 38.5|247|113|-0.6
VRAC  S|  57.01|  57.11|-.101| 3.52E-08|15.6|0| 53.9| 56.9| 44| 99|-0.2
```
Time values are in seconds relative to the reference time (here 2017-10-08 23:51).
The columns represent:
- `sta`: station name and phase (P or S)
- `obs. t.`: observed arrival time [s]
- `cal. t.`: calculated arrival time based on the hypocenter solution [s]
- `res.`: residual (obs. t. - cal. t.) [s]
- `amplitude`: observed amplitude of the seismic wave [m/s]
- `freq`: frequency of the observed wave [Hz]
- `w`: weight assigned to the observation (0 to 4 in hypo71 style)
- `epi`: epicentral distance from the epicenter to the station [km]
- `hypo`: hypocentral distance from the hypocenter to the station [km]
- `baz`: back azimuth from the station to the epicenter [degrees]
- `toa`: take-off angle of the seismic ray at the hypocenter [degrees]
- `xmag`: magnitude estimate based on the observed amplitude and distance for S waves (if available)

Take-off angle is measured from the vertical downward direction at the hypocenter, with 0 degrees being straight down and 90 degrees being horizontal. The back azimuth is measured clockwise from north to the direction of the station from the epicenter.

#### third part: summary of the results, including the hypocenter location, magnitude, error estimates, etc.
```text
hypocenter data:
----------------
origin time          t:  17-10-08  23:51:41.121 +-  0.044
x-coordinate         x:  1113.54 +-   0.19   km       (fi: 49.656365 deg)
y-coordinate         y:   556.50 +-   0.15   km   (lambda: 17.111366 deg)
depth                z:    17.60 +-   0.34   km
magnitude           ml:    -0.46 +-   0.12
rms of time residuals :          0.05        s
angular gap           :           128        deg
number of iterations  :             6
error ellipse axis l1 :          0.21        km
              axis l2 :          0.12        km
              theta   :   329.0 deg (to grid)    (azimuth: 143.2 deg)
```

The summary section provides the final results of the hypocenter calculation, including:
- `origin time`: the calculated origin time of the earthquake
- `x-coordinate`, `y-coordinate`, `depth`: the calculated location of the hypocenter in terms of x, y, and z coordinates Křová (in kilometers)
- `magnitude`: the calculated local magnitude (ml) of the earthquake
- `rms of time residuals`: the root mean square of the time residuals for all stations used in the calculation [s]
- `angular gap`: the largest azimuthal gap between stations used in the calculation [degrees]
- `number of iterations`: the number of iterations taken by the algorithm to converge to the final solution
- `error ellipse axis l1`, `axis l2`, `theta`: parameters of the error ellipse representing the uncertainty in the hypocenter location, where l1 and l2 are the lengths of the major and minor axes of the ellipse (in kilometers), theta is the orientation of the major axis (in degrees from coordinate x-axis) and the azimuth of the major axis (in degrees from north).
- `fi` and `lambda` are the latitude and longitude of the hypocenter, calculated from the Křovák x and y coordinates.

Uncertainties are given for the origin time, location, and magnitude to indicate the one-sigma confidence in the calculated parameters. One-sigma uncertainties represent the standard deviation of the parameter estimates.
The confidence levels associated with one-sigma uncertainties can be interpreted as follows:
- One-dimensional confidence intervals (for example, depth) with one-sigma uncertainties correspond to a confidence level of approximately 68%.
- A two-dimensional error ellipse (parameters l1, l2) corresponds to a confidence level of approximately 39%, meaning that there is a 39% probability that the true location of the hypocenter lies within the area defined by the error ellipse.
