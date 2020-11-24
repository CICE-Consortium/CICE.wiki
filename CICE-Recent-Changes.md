# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  27 Aug 2020

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.1.3 (Aug 27, 2020)

## 

**Major changes:**

- Add an implicit solver for the VP rheology based on Picard iteration.  This is a significant new option for solving the dynamics.  It includes several new namelist variables and is triggered by setting kdyn=3 in the CICE namelist.  The implementation is documented in the user guide and in the Pull Request.  **This is an initial version and is still being fully validated**.  [#491](https://github.com/CICE-Consortium/CICE/pull/491)

**Bug fixes:**

- Fix an error in the masked halo update that was introduced in [#491](https://github.com/CICE-Consortium/CICE/pull/491).  This bug was on master only for 3 days, and it only affects padded decompositions.  [#517](https://github.com/CICE-Consortium/CICE/pull/517)
- Fix computation of stresses used in box2001 forcing by multiplying by ice concentrations correctly.  **This changes answers but only for box2001 forcing cases**.  [#525](https://github.com/CICE-Consortium/CICE/pull/525), [#526](https://github.com/CICE-Consortium/CICE/pull/526)

**Enhancements:**

- Add 4 new distinct shortwave variables in the call to scale_fluxes. [#515](https://github.com/CICE-Consortium/CICE/pull/515)
- Update machine ports.  Add -no-wrap-margin for ECCC machines compiling with intel ([#522](https://github.com/CICE-Consortium/CICE/pull/528).  Add machine freya [#517](https://github.com/CICE-Consortium/CICE/pull/528).  

**Documentation**

- Add documentation for the implicit vp solver [#491](https://github.com/CICE-Consortium/CICE/pull/491)
- Fix ice strength documentation [#513](https://github.com/CICE-Consortium/CICE/pull/513)


