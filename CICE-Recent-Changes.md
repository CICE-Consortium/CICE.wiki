# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  28 Feb 2022

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.3.0 (Sept 3, 2021)

**Major Changes**

**Bug fixes**

* Fix multi-pe advection bug setting, advection=none was not working on multiple pes. [#664](https://github.com/CICE-Consortium/CICE/pull/664)

**Enhancements**

* Implementation of plastic potential for VP and EVP. [#649](https://github.com/CICE-Consortium/CICE/pull/649) 
* Refactor EVP and VP, express rheology term as a function of viscous coefficients, update documentation [#639](https://github.com/CICE-Consortium/CICE/pull/639), [#647](https://github.com/CICE-Consortium/CICE/pull/647).  **Note: This changes answers at roundoff level**.
* Update calls to seabed stress to improve efficiency [#673](https://github.com/CICE-Consortium/CICE/pull/673)
* Deprecate gx1 CORE forcing option [#643](https://github.com/CICE-Consortium/CICE/pull/643)
* Update OpenMP implementation to debug and improve performance. [#680](https://github.com/CICE-Consortium/CICE/pull/680), [#693](https://github.com/CICE-Consortium/CICE/pull/693).  **Note: May require setting "setenv OMP_STACKSIZE 64M" or similar in machine env file**
* Update PIO fill value on restart [#675](https://github.com/CICE-Consortium/CICE/pull/675)
* Update namelist reading to allow namelist groups to be read in any order [#671](https://github.com/CICE-Consortium/CICE/pull/671), [#677](https://github.com/CICE-Consortium/CICE/pull/677)
* Update Makefile to improve dependency logic [#667](https://github.com/CICE-Consortium/CICE/pull/667)
* Update Icepack [#658](https://github.com/CICE-Consortium/CICE/pull/658) [#691](https://github.com/CICE-Consortium/CICE/pull/691)  **Note: changes results when formdrag is applied and fbot_xfer_type) == 'Cdn_ocn'**
* Update testing scripts [#644](https://github.com/CICE-Consortium/CICE/pull/644), [#658](https://github.com/CICE-Consortium/CICE/pull/658), [#665](https://github.com/CICE-Consortium/CICE/pull/665), [#664](https://github.com/CICE-Consortium/CICE/pull/664), [#678](https://github.com/CICE-Consortium/CICE/pull/678)
* Update NUOPC/CMEPS coupling interface to add new snow features and more [#668](https://github.com/CICE-Consortium/CICE/pull/668), [#670](https://github.com/CICE-Consortium/CICE/pull/670)
* Update DMI coupling interface to add new snow features [#641](https://github.com/CICE-Consortium/CICE/pull/641)
* Refactor/reduce calls to calc_ffrac in eap solver [#638](https://github.com/CICE-Consortium/CICE/pull/638)
* Update atmbndy input to support similarity (aka default), constant, and mixed options, update documentation [#633](https://github.com/CICE-Consortium/CICE/pull/633).
* Zero out eap variables on land consistently [#632](https://github.com/CICE-Consortium/CICE/pull/632)
* Update history implementation allocation checks [#631](https://github.com/CICE-Consortium/CICE/pull/631)
* Port to Narwhal [#678](https://github.com/CICE-Consortium/CICE/pull/678)

**Documentation**

* Update version and copyright date [#691](https://github.com/CICE-Consortium/CICE/pull/691) 
* Update documentation [#644](https://github.com/CICE-Consortium/CICE/pull/644), [#652](https://github.com/CICE-Consortium/CICE/pull/652), [#657](https://github.com/CICE-Consortium/CICE/pull/657)
* Update README.md to reflect change of default branch name from master to main in Github repository.

## 

