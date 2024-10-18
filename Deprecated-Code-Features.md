
#
The following code features are scheduled to be deprecated. They are no longer maintained and will be removed from the code in two stages:
1. disable and remove the associated options from namelist and documentation (Doc) but keeping the functionality internally
2. remove the associated code completely.  

**These changes will be made in the first release following the dates given below.**

_**If you have concerns about these planned changes, please begin a conversation at the [CICE Community Forum](https://xenforo.cgd.ucar.edu/cesm/forums/cice-consortium.146/).**_


Deprecated functionality | Namelist removal date | Complete removal date | [Namelist flag](https://cice-consortium-cice.readthedocs.io/en/main/user_guide/ug_case_settings.html#table-of-namelist-options) | Namelist value | Doc | Reason / Comments | 
----|:---:|:---:|---|:---:|:---:|---|
| upwind advection | 1 July 2020 | NA | advection | upwind | [Doc](https://cice-consortium-cice.readthedocs.io/en/main/science_guide/sg_horiztrans.html) | - less accurate than the incremental remapping scheme <br> - **user request to retain code for idealized experiments** |
| delta-function ITD | TBD | TBD | kitd | 0 | [Doc](https://cice-consortium-icepack.readthedocs.io/en/main/science_guide/sg_itd.html#ice-thickness-distribution) | - less accurate than linear incremental remapping <br> - **on hold pending better understanding of ncat=1** |
| NCAR bulk forcing | 1 Sept 2020 | NA | atm_data_type | ncar | [Doc](https://cice-consortium-cice.readthedocs.io/en/cice6.1.1/user_guide/ug_running.html?highlight=forcing#forcing-data) | updated Consortium tests to JRA-55 <br> **deprecated except for gx3 binary forcing tests**  |
| COREII forcing | 1 Sept 2020 | 28 Feb 2022 | atm_data_type | LYq | [Doc](https://cice-consortium-cice.readthedocs.io/en/cice6.1.1/user_guide/ug_running.html?highlight=forcing#forcing-data) | updated Consortium tests to JRA-55 <br> **gx1 CORE forcing option deprecated in [#643](https://github.com/CICE-Consortium/CICE/pull/643), CICE version 6.3.1 release** |
| restart namelist | 1 July 2021 | 3 Sep 2021 | restart | anything | [Doc](https://cice-consortium-cice.readthedocs.io/en/cice6.2.0/user_guide/ug_case_settings.html#setup-nml) | restart is being set internally depending on runtype and ice_ic <br> - **deprecated in [#610](https://github.com/CICE-Consortium/CICE/pull/610), CICE version 6.3.0 release** |
| CCSM shortwave | TBD | TBD | shortwave | ccsm3 | [Doc](https://cice-consortium-icepack.readthedocs.io/en/main/science_guide/sg_thermo.html?highlight=0-layer#shortwave-radiation-ccsm3) | based on simple, empirical relationships (from SHEBA); other options have more physically based parameterizations <br> - **deprecation postponed indefinitely because several operational centers are still using it**|
| old ridging participation, redistribution | 15 July 2022 | TBD | krdg_partic <br> krdg_redist | 0 <br> 0 | [Doc](https://cice-consortium-cice.readthedocs.io/en/main/user_guide/ug_implementation.html#choosing-an-appropriate-time-step) | can lead to instabilities <br> - **deprecation postponed, to be considered during upcoming ridging parameterization development and testing** |
| CESM melt ponds | 15 July 2022 | 1 Sept 2022 | tr_pond_cesm | true | [Doc](https://cice-consortium-cice.readthedocs.io/en/main/science_guide/sg_tracers.html#tracers) | based on simple, empirical relationships (from SHEBA); other options have more physically based parameterizations  <br> - **deprecated in [#787](https://github.com/CICE-Consortium/CICE/pull/787), CICE version 6.4.1 release** |
| 0-layer thermodynamics | 15 July 2022 | 1 Sept 2022 | ktherm | 0 | [Doc](https://cice-consortium-icepack.readthedocs.io/en/main/science_guide/sg_thermo.html?highlight=0-layer#zero-layer-thermodynamics-ktherm-0) | based on simple, empirical relationships (from SHEBA); other options have more physically based parameterizations <br> - **deprecated in [#787](https://github.com/CICE-Consortium/CICE/pull/787), CICE version 6.4.1 release** |
| zsalinity | 1 Dec 2022 | 1 Jan 2022 | solve_zsal | true | [Doc](https://cice-consortium-icepack.readthedocs.io/en/main/science_guide/sg_bgc.html#vertical-bgc-zbgc) | prognostic salinity scheme for use with BL99 and BGC; use mushy thermo instead <br> - **deprecated in [#851](https://github.com/CICE-Consortium/CICE/pull/851), CICE version 6.4.2 release** |
| **Plans** |  |  |  |  |  |  |
| CPOM / ORCA grid | 15 Nov 2024 | 1 Feb 2025 | grid_type <br> orca_halogrid | cpom_grid <br> true | [Doc](https://cice-consortium-cice.readthedocs.io/en/main/user_guide/ug_case_settings.html) | not used in v6 <br> - See [#983](https://github.com/CICE-Consortium/CICE/issues/983) |
| hadgem forcing, DA, driver | 15 Nov 2024 | 1 Feb 2025 | ocn_data_type <br><br> ICE_DA | hadgem_sst <br> hadgem_sst_uvocn | [Doc](https://cice-consortium-cice.readthedocs.io/en/main/user_guide/ug_case_settings.html) | search repo for 'hadgem' |

