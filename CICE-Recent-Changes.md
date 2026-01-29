# Important changes to the code on the master branch since the last numbered release

##

Date of last update:  28 Jan 2026

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.6.2 (Aug 29, 2025)

**Major Changes**
* [#1060](https://github.com/CICE-Consortium/CICE/pull/1060) Add a data assimilation capability for ice concentration at initialization.  Read an ice concentration field and update related fields at initialization after reading a restart file.
* [#1067](https://github.com/CICE-Consortium/CICE/pull/1067) Update removal of residual ice.  Add itd_area_min and itd_mass_min Icepack parameters to control residual ice thresholds.  Update Icepack.  **THIS CHANGES ANSWERS**


**Bug fixes**
* [#1089](https://github.com/CICE-Consortium/CICE/pull/1089) Update Icepack to #daa41638c6cef, enforce minimum snow grain radius. **THIS CHANGES ANSWERS for snow and bgc configurations**
* [bd30d63](https://github.com/CICE-Consortium/CICE/commit/bd30d63f3166b5dc1906cb31072ebb932fc9435a) Fix bug in ice restoring indices.  **THIS CHANGES ANSWERS for ice restoring configurations**

**Enhancements**
* [#1054](https://github.com/CICE-Consortium/CICE/pull/1054), [#1066](https://github.com/CICE-Consortium/CICE/pull/1066), [#1088](https://github.com/CICE-Consortium/CICE/pull/1088) Update CMIP output, add several history variables, update calculation of several output variables, update control of CMIP history output.  Update Icepack to fix Tsnice calculation.
* [#1071](https://github.com/CICE-Consortium/CICE/pull/1071) Add option to pass significant wave height into Icepack for FSD computation.  Update Icepack.
* [#1062](https://github.com/CICE-Consortium/CICE/pull/1050) Update outer boundary condition implementation at step towards supporting open boundary conditions.  Update HaloUpdate, HaloExtrapolate, restart_ext implementation, namelist options, and unit tests as needed.  These changes are bit-for-bit.
* [#1069](https://github.com/CICE-Consortium/CICE/pull/1069) Add history restart capability.
* [#1079](https://github.com/CICE-Consortium/CICE/pull/1079) Add ability to read an extended grid in support of regional modelling and open boundary conditions.
* [#1050](https://github.com/CICE-Consortium/CICE/pull/1050) Update Boreas port
* [#1076](https://github.com/CICE-Consortium/CICE/pull/1076) Update Carpenter port
* [#1052](https://github.com/CICE-Consortium/CICE/pull/1052) Update job completion checking script for automated testing
* [#1031](https://github.com/CICE-Consortium/CICE/pull/1031) Support restart pointer files with datestamps

**Documentation**
* [#1056](https://github.com/CICE-Consortium/CICE/pull/1056) Add significant documentation to describe the CICE averaging implementation.
* [#1086](https://github.com/CICE-Consortium/CICE/pull/1086) Update version number, Update Icepack to #0bcde255637a594

## 

**Important NOTES**

