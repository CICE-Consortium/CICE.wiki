# Important changes to the code on the master branch since the last numbered release

##

Date of last update:  15 Nov 2022

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.4.0 (Aug 5, 2022)


## 

**Major Changes**


**Bug fixes**

* Update Icepack, with specific updates for dEdd.  Fix several bugs including missing g/w0/tau calculation after "aerosol in snow" and computation of modal aerosol taer/waer/gaer which was not multiplying by nilyr and nslyr properly. Refactor computation of g/w0/tau, get rid of use of puny.  Change some constants in dEdd to double precision.  Update aerosol tables to double precision in CICE.  **THIS CHANGES ANSWERS for tr_aero and modal aerosols and could change answers for other configurations** [#760](https://github.com/CICE-Consortium/CICE/pull/760)
* Update Icepack with snwgrain fixes [#xxx](https://github.com/CICE-Consortium/CICE/pull/xxx)
* Broadcast namelist variable default_season at initialization to all MPI tasks.  **THIS CHANGES ANSWERS for cases where default_season was not set to winter** [#766](https://github.com/CICE-Consortium/CICE/pull/766)
* Update computation of cdn_ocn in dynamics to use value appropriate to U, E, or N cell location **THIS CHANGES ANSWERS** but preserves climate [#771](https://github.com/CICE-Consortium/CICE/pull/771)

**Enhancements**

* Update grid averaging for tmass, aice, uvelT, and vvelT to improve results.  **THIS CHANGES ANSWERS** but preserves climate [#762](https://github.com/CICE-Consortium/CICE/pull/762)
* Move evp deformation calculation outside of subcycling loop for B grid, deformation now computed at end of subcyling loop, one subcycle later **THIS CHANGES ANSWERS** but preserves climate [#755](https://github.com/CICE-Consortium/CICE/pull/755)
* Refactor strocnxT and strocnyT implementation [#764](https://github.com/CICE-Consortium/CICE/pull/764)
* Refactor evp subcycling loop, move grid_ice check outside subcycling loop [#756](https://github.com/CICE-Consortium/CICE/pull/756)
* Update VP implementation to give bit-for-bit reproducibility with different decompositions.  VP now supports use of user selected global sum algorithm.  Several other minor fixes in VP to improve robustness.  **THIS CHANGES ANSWERS** but preserves climate [#774](https://github.com/CICE-Consortium/CICE/pull/774)
* Add time-varying wave forcing, add warning for FSD without waves, make FSD tendencies per second [#775](https://github.com/CICE-Consortium/CICE/pull/775)
* Refactor ice[T,U,N,E]mask variables, add ice_HaloUpdate2DL1 [#773](https://github.com/CICE-Consortium/CICE/pull/773)
* Add variable spacing rectangular grid box configurations [#746](https://github.com/CICE-Consortium/CICE/pull/746)
* Update gridbox_verts call to ensure arrays are always initialized [#749](https://github.com/CICE-Consortium/CICE/pull/749)
* Update debug_blocks output [#750](https://github.com/CICE-Consortium/CICE/pull/750)
* Add ability to set memory requirements for machine batch submissions settings [#750](https://github.com/CICE-Consortium/CICE/pull/750)
* Refactor computation of machine pe/task/thread values to new file, setup_mach_params.csh [#750](https://github.com/CICE-Consortium/CICE/pull/750)
* Update subroutine diagnostic_abort to print output for a failing point [#750](https://github.com/CICE-Consortium/CICE/pull/750)
* Update Kinetic Energy diagnostic, averaging U and V to T grid, changes diagnostic output but not model results [#784](https://github.com/CICE-Consortium/CICE/pull/784)
* Initialize ice_calendar nstreams variable to improve robustness [#752](https://github.com/CICE-Consortium/CICE/pull/752)
* Initialize l_readCenter for all grid types to improve robustness [#758](https://github.com/CICE-Consortium/CICE/pull/758)
* Remove history grids not used [#762](https://github.com/CICE-Consortium/CICE/pull/762)
* Correct FSD history field units [#769](https://github.com/CICE-Consortium/CICE/pull/769)
* Finalize deprecation of 0-layer thermo and cesm ponds [#787](https://github.com/CICE-Consortium/CICE/pull/787)
* Add modal aerosol tests [#760](https://github.com/CICE-Consortium/CICE/pull/760)
* Refactor box test options and box tests [#772](https://github.com/CICE-Consortium/CICE/pull/772)
* Updated the qc testing [#750](https://github.com/CICE-Consortium/CICE/pull/750)
* Updates for conformation with f2003 and f2008 [#750](https://github.com/CICE-Consortium/CICE/pull/750)
* Remove trailing blanks in many files [#750](https://github.com/CICE-Consortium/CICE/pull/750)
* Update cice.launch.csh script to improve robustness [#776](https://github.com/CICE-Consortium/CICE/pull/776)
* Update nuopc/cmeps driver, add wave-ice coupling [#782](https://github.com/CICE-Consortium/CICE/pull/782)
* Update ECCC machine files [#751](https://github.com/CICE-Consortium/CICE/pull/751)
* Update MacOSX conda implementation [#750](https://github.com/CICE-Consortium/CICE/pull/750)
* Update port to Narwhal [#776](https://github.com/CICE-Consortium/CICE/pull/776)
* Port to Gust [#781](https://github.com/CICE-Consortium/CICE/pull/781)



**Documentation**

* Update Pull Request Template [#754](https://github.com/CICE-Consortium/CICE/pull/754)
* Update Quick Start documentation [#765](https://github.com/CICE-Consortium/CICE/pull/765)
* Add rectangular grids section to documentation [#772](https://github.com/CICE-Consortium/CICE/pull/772)
