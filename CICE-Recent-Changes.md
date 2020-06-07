# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  7 June 2020

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.1.1 (Mar 16, 2020)

## 

**Major changes:**

* Added water isotopes as diagnostic tracers in Icepack [#423](https://github.com/CICE-Consortium/CICE/pull/423)

**Bug fixes:**

* Set max_blocks=1 instead of 0, only problematic in some atypical decompositions [#431](https://github.com/CICE-Consortium/CICE/pull/431)
* Fix some general bugs in the IO implementation.  These were not causing problems in standard configurations, but were detected with extended IO testing [#444](https://github.com/CICE-Consortium/CICE/pull/444), [#447](https://github.com/CICE-Consortium/CICE/pull/447)

**Enhancements:**

* Update icepack to version 1.2.2 [#460](https://github.com/CICE-Consortium/CICE/pull/460)
* Update tx1 test forcing to JRA55 [#435](https://github.com/CICE-Consortium/CICE/pull/435)
* Add snow conductivity (ksno) into namelist [#433](https://github.com/CICE-Consortium/CICE/pull/433)
* Add precision namelist to control real and double precision history files [#446](https://github.com/CICE-Consortium/CICE/pull/446)
* Add conserv_check namelist to turn on internal conservation checks.  This results in an abort if the internal check does not verify [#450](https://github.com/CICE-Consortium/CICE/pull/450)
* Add ustar convergence control via a new atmiter_conv namelist variable [#452](https://github.com/CICE-Consortium/CICE/pull/452)
* Upgrades for data assimilation using JEDI [#427](https://github.com/CICE-Consortium/CICE/pull/427)
* Update HYCOM wind file forcing notation [#425](https://github.com/CICE-Consortium/CICE/pull/425)
* Add some additional namelist checks and modify namelist checks abort message [#459](https://github.com/CICE-Consortium/CICE/pull/459)

* Add ability to set compile cppdefs via ICE_CPPDEFS variable in the cice.settings file [#448](https://github.com/CICE-Consortium/CICE/pull/448), [#460](https://github.com/CICE-Consortium/CICE/pull/460)
* Improved test reporting for suites [#428](https://github.com/CICE-Consortium/CICE/pull/428)
* Add pio testing on cheyenne leveraging prebuilt pio libraries [#447](https://github.com/CICE-Consortium/CICE/pull/447)
* Remove old vector directives [#453](https://github.com/CICE-Consortium/CICE/pull/453) (Note that this changed answers for cray compilers)
* Add code coverage testing capability [#434](https://github.com/CICE-Consortium/CICE/pull/434), [#436](https://github.com/CICE-Consortium/CICE/pull/436)
* Update test suite to improve coverage [#447](https://github.com/CICE-Consortium/CICE/pull/447), [#450](https://github.com/CICE-Consortium/CICE/pull/450)
* Introduced a compiler problem workaround via the cpp INTEL20_WORKAROUND.  This was needed for the upgrade on izumi and will hopefully be removed again after some further investigation [#460](https://github.com/CICE-Consortium/CICE/pull/460)
* Migrate input data to zenodo [#424](https://github.com/CICE-Consortium/CICE/pull/424)
* Machine updates including ports to hera intel, orion intel, cheyenne pgi, and cheyenne gnu [#418](https://github.com/CICE-Consortium/CICE/pull/418), [#424](https://github.com/CICE-Consortium/CICE/pull/424), [#432](https://github.com/CICE-Consortium/CICE/pull/432), [#438](https://github.com/CICE-Consortium/CICE/pull/438), [#372](https://github.com/CICE-Consortium/CICE/pull/372), [#447](https://github.com/CICE-Consortium/CICE/pull/447), [#449](https://github.com/CICE-Consortium/CICE/pull/460), [#449](https://github.com/CICE-Consortium/CICE/pull/460)

**Documentation**

* Update namelist tables including documentation of internal code defaults [#459](https://github.com/CICE-Consortium/CICE/pull/459)
* Update documentation in general

