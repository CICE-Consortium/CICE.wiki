# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  28 July 2020

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.1.2 (June 10, 2020)

## 

**Major changes:**

**Bug fixes:**

* Remove iblk from write statements; fix cpp NEMO_IN_CICE [#463](https://github.com/CICE-Consortium/CICE/pull/463).  This does not affect answers.
* OMP bug fixes. [#478](https://github.com/CICE-Consortium/CICE/pull/478).  This fixes some failing BGC tests with a PGI compiler, but does not change answers.

**Enhancements:**

* Add restart_coszen namelist to write extra field to restart files [#480](https://github.com/CICE-Consortium/CICE/pull/480)
* Addition of fswthru by components [#479](https://github.com/CICE-Consortium/CICE/pull/479)
* Add `Pstar` and `Cstar` to namelist [#475](https://github.com/CICE-Consortium/CICE/pull/475) [#477](https://github.com/CICE-Consortium/CICE/pull/477)
* Verbose diagnostic output for model configuration [#468](https://github.com/CICE-Consortium/CICE/pull/468) [#488](https://github.com/CICE-Consortium/CICE/pull/488)
* Allow for read of tlat, tlon, anglet with popgrid [#463](https://github.com/CICE-Consortium/CICE/pull/463)
* Optionally rotate wind/stress from to computational grid (from true north) [#473](https://github.com/CICE-Consortium/CICE/pull/473).  Set via new namelist, rotate_wind, with default set to true.  This default is consistent with prior implementation.
* Changes to the nuopc/dmi driver.  Allow for coupling to both nemo and hycom in the nuopc/dmi driver [#474](https://github.com/CICE-Consortium/CICE/pull/474).  
* Changes to the nuopc/cmeps driver  [#478](https://github.com/CICE-Consortium/CICE/pull/478) [#480](https://github.com/CICE-Consortium/CICE/pull/480)
* Update the Makefile to support compilation of CICE into a library, use of external ESMF, and DEPFILE [#478](https://github.com/CICE-Consortium/CICE/pull/478)
* Add MACHINFO and ENVINFO to env files [#466](https://github.com/CICE-Consortium/CICE/pull/466)
* Add lcov code coverage tool [#467](https://github.com/CICE-Consortium/CICE/pull/467) [#470](https://github.com/CICE-Consortium/CICE/pull/470)


**Documentation**

* Update citation info [#487](https://github.com/CICE-Consortium/CICE/pull/487)
* Update lcov and env documentation [#476](https://github.com/CICE-Consortium/CICE/pull/476) 
* Update documentation in general

