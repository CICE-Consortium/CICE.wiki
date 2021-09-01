# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  23 August 2021

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.2.0 (April 7, 2021)

**Major Changes**
* advanced snow physics [#621](https://github.com/CICE-Consortium/CICE/pull/621)
* evp 1d solver is now validated and officially supported [#568](https://github.com/CICE-Consortium/CICE/pull/568)

**Bug fixes**
* fix single/double precision history issues in netcdf and pio2 [#628](https://github.com/CICE-Consortium/CICE/pull/628)
* history time axis, time_beg and time_end values [#624](https://github.com/CICE-Consortium/CICE/pull/624)
* error in QC runs related to cycling forcing data and consistency with leap years [#624](https://github.com/CICE-Consortium/CICE/pull/624)
* 1x1 and 2x2 blocksize error [#618](https://github.com/CICE-Consortium/CICE/pull/618)
* history and restart frequency [#610](https://github.com/CICE-Consortium/CICE/pull/610)
* array bounds and decomposition errors [#602](https://github.com/CICE-Consortium/CICE/pull/602)

**Enhancements**
* optionally compute dragio using under-ice roughness length [#612](https://github.com/CICE-Consortium/CICE/pull/612)
* support for staggered atmospheric levels [#603](https://github.com/CICE-Consortium/CICE/pull/603)
* extend averaging for histfreq='1' and begin to decouple histfreq='1', histfreq_n=1, and hist_avg [#624](https://github.com/CICE-Consortium/CICE/pull/624)
* update Icepack [#621](https://github.com/CICE-Consortium/CICE/pull/621), [#629](https://github.com/CICE-Consortium/CICE/pull/629)
* add iceruf to namelist [#600](https://github.com/CICE-Consortium/CICE/pull/600)
* update drivers [#593](https://github.com/CICE-Consortium/CICE/pull/593) [#598](https://github.com/CICE-Consortium/CICE/pull/598) [#605](https://github.com/CICE-Consortium/CICE/pull/605) [#607](https://github.com/CICE-Consortium/CICE/pull/607) [#611](https://github.com/CICE-Consortium/CICE/pull/611)
* improve unit testing [#606](https://github.com/CICE-Consortium/CICE/pull/606),  [#610](https://github.com/CICE-Consortium/CICE/pull/610), [#617](https://github.com/CICE-Consortium/CICE/pull/617)
* improve code coverage testing scripts [#604](https://github.com/CICE-Consortium/CICE/pull/604)
* update testing scripts [#610](https://github.com/CICE-Consortium/CICE/pull/610)
* improve debugging capabilities [#602](https://github.com/CICE-Consortium/CICE/pull/602)
* update HYCOM forcing for new calendar [#597](https://github.com/CICE-Consortium/CICE/pull/597)
* update calendar features, deprecate restart namelist [#610](https://github.com/CICE-Consortium/CICE/pull/610)
* update gx1prod and add gx1prod15 production setups [#629](https://github.com/CICE-Consortium/CICE/pull/629)
* machine ports [#596](https://github.com/CICE-Consortium/CICE/pull/596), [#617](https://github.com/CICE-Consortium/CICE/pull/617), [#620](https://github.com/CICE-Consortium/CICE/pull/620)


**Documentation**
* update version number to 6.3.0 [#629](https://github.com/CICE-Consortium/CICE/pull/629)
* update documentation [#616](https://github.com/CICE-Consortium/CICE/pull/616)

## 

