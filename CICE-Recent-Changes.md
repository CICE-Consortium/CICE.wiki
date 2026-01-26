# Important changes to the code on the master branch since the last numbered release

##

Date of last update:  29 Aug 2025

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.6.2 (Aug 29, 2025)

**Major Changes**
* [#1060](https://github.com/CICE-Consortium/CICE/pull/1060) Add a data assimilation capability for ice concentration at initialization.  Read an ice concentration field and update related fields at initialization after reading a restart file.

**Bug fixes**
* [bd30d63](https://github.com/CICE-Consortium/CICE/commit/bd30d63f3166b5dc1906cb31072ebb932fc9435a) Fix bug in ice restoring indices.  **Changes answers ONLY for ice restoring cases**

**Enhancements**
* [#1050](https://github.com/CICE-Consortium/CICE/pull/1050) Update Boreas port
* [#1052](https://github.com/CICE-Consortium/CICE/pull/1052) Update job completion checking script for automated testing
* [#1031](https://github.com/CICE-Consortium/CICE/pull/1031) Support restart pointer files with datestamps
* [#1062](https://github.com/CICE-Consortium/CICE/pull/1050) Update outer boundary condition implementation at step towards supporting open boundary conditions.  Update HaloUpdate, HaloExtrapolate, restart_ext implementation, namelist options, and unit tests as needed.  These changes are bit-for-bit.
* [#1054](https://github.com/CICE-Consortium/CICE/pull/1054), [#1066](https://github.com/CICE-Consortium/CICE/pull/1066) Update CMIP output, add several history variables, update calculation of several output variables, update control of CMIP history output.



**Documentation**


## 

**Important NOTES**

