
### Surface definition file ###

The surface definition file has the following structure: 
Surface is sampled in a rectangular network of Nx x Ny points. 
The network is parallel to the map coordinate system, the sampling step may not be regular.

- on the first line, the number of sampling nodes Nx, Ny in the X and Y axis direction is entered.
- rows with Nx coordinates X, S-JTSK [km]
- rows with Ny coordinate Y, S-JTSK [km] 
  The coordinates are 13F6.0. 
  I.e the line is a maximum of thirteen real numbers to zero decimal places occupying 6 characters. 
  If the number is shorter, it must be filled with spaces.
- followed by a line with the b-spline tension factor
- surface altitudes in [km], Ny lines, Nx values per line. 
  The above coordinates X are assigned from left to right and
  **! the Y coordinate from the bottom line to the top row!**.
  S-JTSK map coordinates are oriented X to the south and Y to the west.

[Example of a surface definition file](SURFACE_KRA.DAT)

