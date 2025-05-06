# Important changes to the code on the master branch since the last numbered release

##

Date of last update:  5 May 2025

By:  E. Hunke

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.6.0 (Nov 19, 2024)

**Major Changes**


**Bug fixes**
* [#999](https://github.com/CICE-Consortium/CICE/pull/999) Fix outgoing lw for history and coupling
* [#1002](https://github.com/CICE-Consortium/CICE/pull/1002) Update Icepack to fix hocn and flushing velocity issue - **changes answers**
* [#1015](https://github.com/CICE-Consortium/CICE/pull/1015) Update Icepack to fix surface flux arguments and BGC bug - **changes answers for BGC**
* [#1018](https://github.com/CICE-Consortium/CICE/pull/1018) Remove 1:len specification in MPI boundary calls for the nvhpc compiler

**Enhancements**
* [#993](https://github.com/CICE-Consortium/CICE/pull/993) Add support for mom (supergrid) grid format
* [#1000](https://github.com/CICE-Consortium/CICE/pull/1000) Update Perlmutter Port, update Icepack
* [#1001](https://github.com/CICE-Consortium/CICE/pull/1001) Enable triggering restart writes at any forecast time (UFS configuration)
* [#1003](https://github.com/CICE-Consortium/CICE/pull/1003) Update derecho gnu to add coverage capability with lcov
* [#1005](https://github.com/CICE-Consortium/CICE/pull/1005) Add ability to write out one-time grid history file
* [#1006](https://github.com/CICE-Consortium/CICE/pull/1006) Update rectangular (box) configurations - **changes answers for some box tests**
* [#1016](https://github.com/CICE-Consortium/CICE/pull/1016) Migrate dynamics thresholds to namelist and rename 
* [#1017](https://github.com/CICE-Consortium/CICE/pull/1017) Deprecate zsalinity 
* [#1019](https://github.com/CICE-Consortium/CICE/pull/1019) Port to blueback 
* [#1021](https://github.com/CICE-Consortium/CICE/pull/1021) Update blueback for automated testing 

**Documentation**
* [#1007](https://github.com/CICE-Consortium/CICE/pull/1007) Update copyright to 2025
* [#1015](https://github.com/CICE-Consortium/CICE/pull/1015) Update history units and conversion factors, sphinx-bibtex version 

## 

**Important NOTES**

