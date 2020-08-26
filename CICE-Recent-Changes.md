# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  26 Aug 2020

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.1.2 (June 10, 2020)

## 

**Major changes:**

**Bug fixes:**

* Update Icepack which includes a snow melt bug fix (https://github.com/CICE-Consortium/Icepack/pull/328) and a fix to aerosols (https://github.com/CICE-Consortium/Icepack/pull/330). **These fixes will probably change answers but not science.** [#499](https://github.com/CICE-Consortium/CICE/pull/499) [#511](https://github.com/CICE-Consortium/CICE/pull/511)
* Remove iblk from write statements; fix cpp NEMO_IN_CICE.  This does not affect answers.  [#463](https://github.com/CICE-Consortium/CICE/pull/463)
* OMP bug fixes. This fixes some failing BGC tests with a PGI compiler, but does not change answers.  [#478](https://github.com/CICE-Consortium/CICE/pull/478)

**Enhancements:**

* Deprecate upwind advection option [#508](https://github.com/CICE-Consortium/CICE/pull/508)
* Fix bug in bgc initialization when starting from ice state but no bgc [#507](https://github.com/CICE-Consortium/CICE/pull/507)
* Generalize sw_redist implementation in Icepack (https://github.com/CICE-Consortium/Icepack/pull/326), so it can be turned on with both ktherm=1 (Bitz/Lipscomb) and ktherm=2 (mushy-layer).  By default, the sw_redist is now off.  In the prior implementation, it was on with ktherm=1 and off with ktherm=2.  **This change is bit-for-bit with prior results if the namelist are set consistently.** [#497](https://github.com/CICE-Consortium/CICE/pull/497)
* Compute and add ability to send shortwave penetration by radiation category [#495](https://github.com/CICE-Consortium/CICE/pull/495), [#500](https://github.com/CICE-Consortium/CICE/pull/500)
* Update plots to use scientific notation [#506](https://github.com/CICE-Consortium/CICE/pull/506)
* Add ability to define some cice options by default using .cice_set and add some warning messages when multiple cice_setup options conflict.  Change results reporting and code coverage so it clones with --depth=1 only [#494](https://github.com/CICE-Consortium/CICE/pull/494)
* Clean up and document C Preprocessor (CPP) flags [#490](https://github.com/CICE-Consortium/CICE/pull/490), [#496](https://github.com/CICE-Consortium/CICE/pull/496)
* Add restart_coszen namelist to write extra field to restart files [#480](https://github.com/CICE-Consortium/CICE/pull/480)
* Addition of fswthru by components [#479](https://github.com/CICE-Consortium/CICE/pull/479)
* Add `Pstar` and `Cstar` to namelist [#475](https://github.com/CICE-Consortium/CICE/pull/475) [#477](https://github.com/CICE-Consortium/CICE/pull/477)
* Verbose diagnostic output for model configuration [#468](https://github.com/CICE-Consortium/CICE/pull/468) [#488](https://github.com/CICE-Consortium/CICE/pull/488), [#494](https://github.com/CICE-Consortium/CICE/pull/494)
* Allow for read of tlat, tlon, anglet with popgrid [#463](https://github.com/CICE-Consortium/CICE/pull/463)
* Optionally rotate wind/stress from to computational grid (from true north). Set via new namelist, rotate_wind, with default set to true.  This default is consistent with prior implementation.  [#473](https://github.com/CICE-Consortium/CICE/pull/473)
* Changes to the nuopc/dmi driver.  Allow for coupling to both nemo and hycom in the nuopc/dmi driver [#474](https://github.com/CICE-Consortium/CICE/pull/474).  
* Changes to the nuopc/cmeps driver  [#478](https://github.com/CICE-Consortium/CICE/pull/478), [#480](https://github.com/CICE-Consortium/CICE/pull/480), [#500](https://github.com/CICE-Consortium/CICE/pull/500)
* Update the Makefile to support compilation of CICE into a library, use of external ESMF, and DEPFILE [#478](https://github.com/CICE-Consortium/CICE/pull/478)
* Add MACHINFO and ENVINFO to env files [#466](https://github.com/CICE-Consortium/CICE/pull/466)
* Add lcov code coverage tool [#467](https://github.com/CICE-Consortium/CICE/pull/467) [#470](https://github.com/CICE-Consortium/CICE/pull/470)


**Documentation**

* Update version number [#511](https://github.com/CICE-Consortium/CICE/pull/511)
* Update documentation of box2001 test [#510](https://github.com/CICE-Consortium/CICE/pull/510)
* Update citation info [#487](https://github.com/CICE-Consortium/CICE/pull/487)
* Update lcov and env documentation [#476](https://github.com/CICE-Consortium/CICE/pull/476) 
* Update documentation in general

