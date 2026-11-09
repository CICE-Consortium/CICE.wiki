# Important changes to the code on the master branch since the last numbered release

##

Date of last update:  9 Nov 2026

By:  E. Hunke

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.6.3 (Jan 30, 2026)

Since the last release, the directory structure of the communication infrastructure has been updated.  The cicecore/cicedyn/infrastructure comm/mpi and comm/serial directories have been merged into the comm directory.  A new CPP, NO_MPI, exists to support building CICE without MPI.  Build systems may need to modify their build filepaths, remove comm/mpi and comm/serial and just point to the comm directory.

There are also some significant changes to support regional grids via updates to boundary conditions, boundary restoring, and interior restoring.  Work on regional grid capabilities continue.

Configurations with C and CD grids have changed answers because the rheology term is now set to zero for very low ice concentrations, more closely approximating free drift. This is an optional setting for EVP on B-grids.

Direct ice-ocean coupling on cell faces is now available for C- and CD-grids.

Results with calc_Tsfc=.false. have changed with a new flux limiter in Icepack. Advanced snow physics and BGC configuration answers have changed due to enforcement of the minimum snow grain radius. Other bug fixes affect MOM supergrid, non-normal flow rule, and some regional-domain configurations. 

**Major Changes**
* Update halo and interior restoring capability.  This was a significant update to support regional grid features and to allow further testing and development.  [#1110](https://github.com/CICE-Consortium/CICE/pull/1110)
* Merge the infrastructure comm/mpi and comm/serial code, add CPP NO_MPI to support serial builds if MPI is not available, add gather/scatter unit tester.  [#1127](https://github.com/CICE-Consortium/CICE/pull/1127) [#1131](https://github.com/CICE-Consortium/CICE/pull/1131)
* Set rheology term to zero for the C-grid for low concentration values at the E and N points.  **This changes answers for C and CD grid configurations.** [#1105](https://github.com/CICE-Consortium/CICE/pull/1105)
* Option to turn off internal stress in free drift conditions for B-grid EVP [#1133](https://github.com/CICE-Consortium/CICE/pull/1133)
* Use face ice-ocean stress for coupling on C and CD grids [#1149](https://github.com/CICE-Consortium/CICE/pull/1149)

**Bug fixes**
* Updates and bug fixes for CMIP7 output [#1088](https://github.com/CICE-Consortium/CICE/pull/1088)
* Update Icepack to enforce minimum snow grain radius.  **Changes answers for snow and bgc configurations.** [#1089](https://github.com/CICE-Consortium/CICE/pull/1089)
* Initialize worka for the 'sifb' history output [#1092](https://github.com/CICE-Consortium/CICE/pull/1092)
* Update Icepack to add conductive flux limiting for vertical thermodynamics.  **Changes answers for calc_Tsfc=.false.** [#1130](https://github.com/CICE-Consortium/CICE/pull/1130)
* Fix the rotation angles in MOM supergrid. **Changes answers for MOM supergrid cases** [#1128](https://github.com/CICE-Consortium/CICE/pull/1128)
* Reduce number of icepack_warnings_flush calls, which were slowing down threaded cases. [#1137](https://github.com/CICE-Consortium/CICE/pull/1137)
* Fix inconsistent ridging and opening coefficients for (E)VP rheologies using non-normal flow rules  **Changes answers when the yield curve and plastic potential parameters differ** [#1138](https://github.com/CICE-Consortium/CICE/pull/1138) [#1153](https://github.com/CICE-Consortium/CICE/pull/1153)
* Set state to zero in corners where transport has removed all ice **Changes answers for some regional grids** [#1149](https://github.com/CICE-Consortium/CICE/pull/1149)
* Initialize C- and CD-grid corner velocities in upwind transport  **Changes answers for some C-/CD-grid cases**[#1154](https://github.com/CICE-Consortium/CICE/pull/1154)
* Update Icepack to fix melt pond, isotope and aerosol bugs.  **Changes answers for level-ice pond, isotope and some bgc configurations.** [#1156](https://github.com/CICE-Consortium/CICE/pull/1156)

**Enhancements**
* Update derecho shared batch job submission [#1091](https://github.com/CICE-Consortium/CICE/pull/1091)
* Add zero-gradient and linear_extrap boundary conditions [#1094](https://github.com/CICE-Consortium/CICE/pull/1094)
* Machine ports and updates to Betzy [#1098](https://github.com/CICE-Consortium/CICE/pull/1098) derecho intel and inteloneapi [#1107](https://github.com/CICE-Consortium/CICE/pull/1107) blueback [#1121](https://github.com/CICE-Consortium/CICE/pull/1121) carpenter [#1131](https://github.com/CICE-Consortium/CICE/pull/1131)
* Remove references to no-longer-used fields [#1101](https://github.com/CICE-Consortium/CICE/pull/1101)
* Fix datatypes in the haloUpdate code.  This does not impact results.  [#1104](https://github.com/CICE-Consortium/CICE/pull/1104)
* Add mpif08 unit test [#1107](https://github.com/CICE-Consortium/CICE/pull/1107)
* Add UFS tracing instrumentation to nuopc/cmeps driver [#1075](https://github.com/CICE-Consortium/CICE/pull/1075)
* Fixed several minor bugs in recent implementations, all changes are bit-for-bit.  Includes length of character string, removal of redundant code, setting the missing value when reading netcdf files, and uninitialized fill values [#1118](https://github.com/CICE-Consortium/CICE/pull/1118) [#1122](https://github.com/CICE-Consortium/CICE/pull/1122)
* Update the plotting scripts to support box testing [#1114](https://github.com/CICE-Consortium/CICE/pull/1114)
* Remove unused variables in source code [#1126](https://github.com/CICE-Consortium/CICE/pull/1126)
* Update csh interpreter path in many scripts for improved portability [#1116](https://github.com/CICE-Consortium/CICE/pull/1116)
* Expand halo rings for nghost>1, validate for nghost=2 [#1135](https://github.com/CICE-Consortium/CICE/pull/1135)
* Update github actions script [#1144](https://github.com/CICE-Consortium/CICE/pull/1144)
* Print location and state for Icepack aborts [#1137](https://github.com/CICE-Consortium/CICE/pull/1137)
* Update EVP1d for nghost>1, free drift, and initialization of indices [#1139](https://github.com/CICE-Consortium/CICE/pull/1139)
* Add standalone CICE test cases for MOM supergrid, and tripolar grids [#1132](https://github.com/CICE-Consortium/CICE/pull/1132)

**Documentation**
* Update .zenodo.json author list [#1090](https://github.com/CICE-Consortium/CICE/pull/1090)
* Update snwredist documentation [#1100](https://github.com/CICE-Consortium/CICE/pull/1100)
* Update forum links [#1130](https://github.com/CICE-Consortium/CICE/pull/1130)

## 

**Important NOTES**

