# Important changes to the code on the master branch since the last numbered release

##

Date of last update:  9 Oct 2024

By:  E. Hunke

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.5.1 (May 20, 2024)

**Major Changes**

* Update BGC and Icepack interfaces [#968](https://github.com/CICE-Consortium/CICE/pull/968)

**Bug fixes**

* Confirm backward compatibility for PIO reads on non-parallel files [#966](https://github.com/CICE-Consortium/CICE/pull/966)
* pio_errorhandling call was in the wrong location [#973](https://github.com/CICE-Consortium/CICE/pull/973)

**Enhancements**

* Access alternative congelation ice formulation in icepack [#965](https://github.com/CICE-Consortium/CICE/pull/965)
* Update CICE plotting tools, Update izumi_nag port, Update Icepack [#958](https://github.com/CICE-Consortium/CICE/pull/958)
* Changes shr_file to shr_log [#960](https://github.com/CICE-Consortium/CICE/pull/960)
* Enable prescribed ice for UFS [#964](https://github.com/CICE-Consortium/CICE/pull/964)
* Write restart at end of run via NUOPC component attribute & Initialize cpl_scalar field when created for UFS [#969](https://github.com/CICE-Consortium/CICE/pull/969)
* Machine port [#974](https://github.com/CICE-Consortium/CICE/pull/974)

**Documentation**

*

## 

**Important NOTES**

Describe BGC changes to interface etc in more detail