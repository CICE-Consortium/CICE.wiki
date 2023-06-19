# Important changes to the code on the master branch since the last numbered release

##

Date of last update:  19 June 2023

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.4.1 (Dec 9, 2022)


## 

**Important NOTES**


**Major Changes**


**Bug fixes**
* Fix rare instability in probabilistic seabed stress, should not change answers. [#810](https://github.com/CICE-Consortium/CICE/pull/810)
* Add haloUpdate unit test and fix some errors in the haloUpdate code, **changes answers in serial (no MPI) tripole cases** [#820](https://github.com/CICE-Consortium/CICE/pull/820)
* Update VP solver to improve performance and fix bug in workspace_y calculation, **changes answers in VP solver** [#824](https://github.com/CICE-Consortium/CICE/pull/824)
* Fix bug in tripoleT global sum calculation, **changes answers in tripoleT configurations** [#824](https://github.com/CICE-Consortium/CICE/pull/824)

**Enhancements**
* Add time_period_freq attribute to history file variables [#816](https://github.com/CICE-Consortium/CICE/pull/816)
* Update filename and time information on CICE initial condition history file [#818](https://github.com/CICE-Consortium/CICE/pull/818)
* Update global reduction implementation to improve performance, expand sumchk unit test [#824](https://github.com/CICE-Consortium/CICE/pull/824)
* Add functionality to set hist_avg for each stream [#827](https://github.com/CICE-Consortium/CICE/pull/827)
* Add method to check namelist inputs more robustly, [#801](https://github.com/CICE-Consortium/CICE/pull/801)
* Update coupling interface, [#806](https://github.com/CICE-Consortium/CICE/pull/806), [#812](https://github.com/CICE-Consortium/CICE/pull/812)
* Refactor setmask option to meshnc, [#806](https://github.com/CICE-Consortium/CICE/pull/806)
* Update fsd calls to Icepack, add wlat argument [#813](https://github.com/CICE-Consortium/CICE/pull/813)
* Update Icepack [#821](https://github.com/CICE-Consortium/CICE/pull/821), [#823](https://github.com/CICE-Consortium/CICE/pull/823), [#813](https://github.com/CICE-Consortium/CICE/pull/813), [#829](https://github.com/CICE-Consortium/CICE/pull/829)


**Documentation**
* Update documentation [#817](https://github.com/CICE-Consortium/CICE/pull/817), [#822](https://github.com/CICE-Consortium/CICE/pull/822)

