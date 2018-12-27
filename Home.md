
The HYPO3D program is used  in Institute of Physics of the Earth, Masaryk University in Brno.
The program has been in use for 30 years and continues to be maintained for documentation purposes.

***

The original documentation of the program is in the report
[Firbas P., Werl M.: HYPO3D, rev. 9.00. Lokalizace ve 3D blokovém prostředí. Etapová zpráva. Geofyzika n.p., Brno 1988](https://github.com/firbas/hypo3d/blob/master/doc/hypo3d_Werl.pdf)

The interface of the program was somewhat modified in comparison to the original documentation in 1997 when the program was transferred from the HP minicomputer to the SUN workstation.
There were changes in the way the program was started and the format of the file that defines the velocity model.

Now the program compiles and runs under Linux.

## Starting the hypo3d program
The program starts with three arguments:
```
-i input file (hyp file)
-o output file (hy3 file)
-m file with model (mod file)
```
There must be no space between the option `-i`, `-o`, `-m` and the argument.
All files must be entered with the full path or with the relative path from the current directory.

Example of a program call:
```bash
hypo3d -ievent000.hyp -oevent000.hy3 -mmodelA.mod
```

The input [model file](file_model) is marked with the extension `\*.mod`.
It contains basic model parameters, a list of seismic stations and their coordinates, a reference to a [surface definition file](file_surface) and a velocity model.

The input [hyp file](file_hyp) is marked with the extension `\*.hyp`.
It contains readings on a seismic record -- the times and amplitudes of the arrivals of individual phases of seismic waves.

The output [hy3 file](file_hy3) is marked with the extension `\*.hy3`
and it lists the localization results.
