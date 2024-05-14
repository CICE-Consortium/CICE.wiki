# Important changes to the code on the master branch since the last numbered release

##

Date of last update:  30 Oct 2023

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.5.0 (Oct 30, 2023)


## 

**Important NOTES**

**Major Changes**

- Update the 1D evp solver.  This solver compresses the CICE dynamics data to 1D and uses OpenMP to parallelize the dynamics solver.  [#895](https://github.com/CICE-Consortium/CICE/pull/895)

**Bug fixes**

**Enhancements**

- Add missing logical variable timer_states in DMI nuopc driver.  [#910](https://github.com/CICE-Consortium/CICE/pull/910)
- Update dealloc_grid in cmeps nuopc driver. [#911](https://github.com/CICE-Consortium/CICE/pull/911)
- Refactor CMIP history variables, add avg_ice_present and mask_ice_free_points as history field attributes to improve code reuse.  [#906](https://github.com/CICE-Consortium/CICE/pull/906)
- Update Icepack version.  [#913](https://github.com/CICE-Consortium/CICE/pull/913)
- Update opticep unit tests to use latest main code [#913](https://github.com/CICE-Consortium/CICE/pull/913)
- Allow per stream suffix for history filenames.  [#912](https://github.com/CICE-Consortium/CICE/pull/912)

**Documentation**

- Split the infrastructure and dynamics developer guide documentation, add coding standard section. [#913](https://github.com/CICE-Consortium/CICE/pull/913)

