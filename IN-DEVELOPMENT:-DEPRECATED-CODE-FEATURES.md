
#
**The following code features are scheduled to be deprecated. They are no longer maintained and will be removed from the code in stages, first by disabling and removing the associated options from namelist but keeping the functionality internally, then removing the associated code completely.  These changes will be made in the first release following the dates given below.**

_**If you have concerns about these planned changes, please begin a conversation at the [CICE Community Forum](https://xenforo.cgd.ucar.edu/cesm/forums/cice-consortium.146/).**_


Deprecated functionality | Namelist removal date | Complete removal date | [Namelist](https://cice-consortium-cice.readthedocs.io/en/master/user_guide/ug_case_settings.html#table-of-namelist-options) | Namelist flag | Namelist value | Documentation | Reason | 
----|:---:|:---:|:---:|---|---|---|---|
| upwind advection | 1 July 2020 | 1 Oct 2020 | dynamics_nml | advection | upwind | [Documentation](https://cice-consortium-cice.readthedocs.io/en/master/science_guide/sg_horiztrans.html) | less accurate than the incremental remapping scheme |
| delta-function ITD | 1 July 2020 | 1 Oct 2020 | thermo_nml | kitd | 0 | [Documentation](https://cice-consortium-icepack.readthedocs.io/en/master/science_guide/sg_itd.html#ice-thickness-distribution) | less accurate than linear incremental remapping |
| old ridging participation, redistribution | 1 Sept 2020 | 1 Dec 2020 | dynamics_nml | krdg_partic <br> krdg_redist | 0 <br> 0 | [Documentation](https://cice-consortium-cice.readthedocs.io/en/master/user_guide/ug_implementation.html#choosing-an-appropriate-time-step) | can lead to instabilities |
| CESM melt ponds | 1 Sept 2020 | 1 Dec 2020 | tracer_nml | tr_pond_cesm | true | [Documentation](https://cice-consortium-cice.readthedocs.io/en/master/science_guide/sg_tracers.html#tracers) | based on simple, empirical relationships (from SHEBA); other options have more physically based parameterizations |
| NCAR bulk forcing | 1 Sept 2020 | 1 Dec 2020 | forcing_nml | atm_data_type | ncar | [Documentation](https://cice-consortium-cice.readthedocs.io/en/cice6.1.1/user_guide/ug_running.html?highlight=forcing#forcing-data) | updating Consortium tests to JRA-55 |
| COREII forcing | 1 Sept 2020 | 1 Dec 2020 | forcing_nml | atm_data_type | LYq | [Documentation](https://cice-consortium-cice.readthedocs.io/en/cice6.1.1/user_guide/ug_running.html?highlight=forcing#forcing-data) | updating Consortium tests to JRA-55 |

