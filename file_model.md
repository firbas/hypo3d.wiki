
Structure of a model
--------------------
The file with the model is marked with the extension \*.mod
and consists of four parts:
1. The first 7 lines contain basic model parameters
2. List of seismic stations and their coordinates
3. Reference to the surface definition file
4. Velocity model

### Basic Model Parameters ###
1. line: Parameters of $v_S(v_P)$ function - Vp/Vs ratio, [vA, vB]
2. line: The angle of rotation of model coordinates to map coordinates
3. line: Xo [km] - The origin of model (local) coordinates in the map coordinates (Křovák)
4. line: Yo [km] - origin of model coordinates
5. line: model error, [reading error]
6. line: The angle of model coordinates to North (-azimut)
7. line: Number of stations

#### Parameters of the $v_S(v_P)$ relationship

When S-wave velocities $v_S$ are not explicitly provided, we define a function
that computes them based on the P-wave velocities $v_P$
We assume a linear dependency, governed by the mandatory parameter $v_P/v_S$ ratio ``Rps``.
This relationship can be refined with two linear segments.
The first segment pertains to weathered layers and sedimentary rocks
(referred to as mud-rock in Castagna (1985) framework),
while the second segment applies to consolidated rocks.
Additionally, we introduce two optional parameters, ``vA`` and ``vB``.
The first segment applies to velocities where
$v_P > \mathrm{vA}$ and $v_P <= \mathrm{vB}$
and is defined by the section (A,B) (refer to the figure).
Here, point A denotes the x-intercept $vA \equiv v_P(v_S=0)$,
and point B marks the intersection of the first and second segments.
The second segment applies to velocities where $v_P > vB$
and follows a straightforward proportionality $v_S = v_P / \mathrm{Rps}$.

[[/images/vs_vp.png|vs_vp]]


### Stations list and their coordinates

The following are the records of station data.
Number of records is given on line 7 of this file with the model.
The maximum number of stations is limited to 180.
Each record is on one line and contains the following items separated by a space:

* Station name (must be in apostrophes)
* Position coordinates X, Y and altitude. Coordinate system S-JTSK (Křovák) but in units of [km].
* Station correction. The correction is added to the calculated propagation time.
   The correction is given in seconds and can be positive or negative.
   One or two values can be given, the first one is for P-waves and the second one for S-waves.

### Surface definition file

The model file contains only a reference to [the surface definition file](file_surface).
The row with the name of the surface definition file follows the list of stations.
The file name is listed with the whole path enclosed in the apostrophes.

### Velocity model

Geometry of the velocity model is described in local (model) coordinates, whose relation to map
coordinates is determined by the coordinates of the origin and the angle of rotation shown on the 2nd to 4th line of the file with the model
(see above [Basic Model Parameters](#Basic-Model-Parameters))

The space of the model is divided into voxels by parallel planes with irregular spacings,
perpendicular to the axes of the model coordinates Xm, Ym, Zm
and velocities of longitudinal seismic waves in units of [km/s]
are assigned to these voxels.
The model file contains the data:

* the number of layers Nx, Ny, Nz in the direction Xm, Ym, Zm, in terms of number of cutting planes per axis + 1
* Nx-1 coordinates in which the cutting planes cross the Xm axis, the units [km]
* Ny-1 coordinates in which the cutting planes intersect the Ym axis
* Nz-1 coordinates in which the cutting planes intersect the Zm axis.
  The Zm axis is oriented upward, so the depths are given as negative numbers.
* Values of velocities are given in units of [km/s] in vertical profiles,
   for blocks defined by the same coordinates Xm, Ym, in order from the deepmost layer towards the surface.
   Velocities are written along the Zm axis (items), followed by the Xm axis (lines),
   finally on Ym axis (paragraphs).
   The rows of individual vertical velocity profiles are interlaced with comment lines,
   when changing the coordinate Xm one, changing both coordinates Xm, Ym two comment lines.
   Notation is evident from the example [velocity model entry](webnet.mod)

If we enter the S-wave velocity model explicitly, we enter it after the P-wave velocity model.
At the beginning of the line we put the keyword

``wave S``

and then enter the $v_S$ velocity values in the same structure as for the P-waves.

### Literature

Castagna J. P., Batzle M. L., Eastwood R. L. (1985):
Relationships between compressional-wave and shear-wave velocities
in clastic silicate rocks.
Geophysics, vol. 50, no.4 (APRIL 1985). p. 571-581.
