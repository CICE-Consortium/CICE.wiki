# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  7 July 2020

By:  E. Hunke

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.1.2 (June 10, 2020)

## 

**Major changes:**

**Bug fixes:**

* remove iblk from write statements; fix cpp NEMO_IN_CICE [#463](https://github.com/CICE-Consortium/CICE/pull/463)  
* OMP bug fixes. [#478](https://github.com/CICE-Consortium/CICE/pull/478)

**Enhancements:**

* add `Pstar` and `Cstar` to namelist [#475](https://github.com/CICE-Consortium/CICE/pull/475) [#477](https://github.com/CICE-Consortium/CICE/pull/477)
* verbose diagnostic output for model configuration [#468](https://github.com/CICE-Consortium/CICE/pull/468)
* Allow for read of tlat, tlon, anglet with popgrid [#463](https://github.com/CICE-Consortium/CICE/pull/463)
* Optionally rotate wind/stress from to computational grid (from true north) [#473](https://github.com/CICE-Consortium/CICE/pull/473)
* Allow for coupling to both nemo and hycom [#474](https://github.com/CICE-Consortium/CICE/pull/474)
* Changes to support NUOPC in CESM  [#478](https://github.com/CICE-Consortium/CICE/pull/478)  
* add MACHINFO and ENVINFO to env files [#466](https://github.com/CICE-Consortium/CICE/pull/466)
* Add lcov code coverage tool [#467](https://github.com/CICE-Consortium/CICE/pull/467) [#470](https://github.com/CICE-Consortium/CICE/pull/470)


**Documentation**

* Update lcov and env documentation [#476](https://github.com/CICE-Consortium/CICE/pull/476) 
* Update documentation in general

