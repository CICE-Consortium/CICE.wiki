# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  23 Nov 2020

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.1.3 (Aug 27, 2020)

## 

**Major changes:**

- Add an implicit solver for the VP rheology based on Picard iteration.  This is a significant new option for solving the dynamics.  It includes several new namelist variables and is triggered by setting kdyn=3 in the CICE namelist.  The implementation is documented in the user guide and in the Pull Request.  **This is an initial version and is still being fully validated**.  [#491](https://github.com/CICE-Consortium/CICE/pull/491)

**Bug fixes:**

- Fix an error in the masked halo update that was introduced in [#491](https://github.com/CICE-Consortium/CICE/pull/491).  This bug was on master only for 3 days, and it only affects padded decompositions.  [#517](https://github.com/CICE-Consortium/CICE/pull/517)
- Fix computation of stresses used in box2001 forcing by multiplying by ice concentrations correctly.  **This changes answers but only for box2001 forcing cases**.  [#525](https://github.com/CICE-Consortium/CICE/pull/525), [#526](https://github.com/CICE-Consortium/CICE/pull/526)

**Enhancements:**

- Fix undefined tmpstr2 in ice_init [#532](https://github.com/CICE-Consortium/CICE/pull/532)
- Check additional return codes in the bfbcomp testing tool to improve test reporting [#532](https://github.com/CICE-Consortium/CICE/pull/532)
- Remove keys_ CPPs.  These were being used to define the global MPI communicator inside CICE. The MPI communicator should be passed thru the init_communicate interface instead.  **This may affect Oasis, NEMO, and other applications**.  [#532](https://github.com/CICE-Consortium/CICE/pull/532)
- Add 4 new distinct shortwave variables in the call to scale_fluxes. [#515](https://github.com/CICE-Consortium/CICE/pull/515)
- Update machine ports.  Add -no-wrap-margin for ECCC machines compiling with intel ([#522](https://github.com/CICE-Consortium/CICE/pull/528).  Add machine freya [#517](https://github.com/CICE-Consortium/CICE/pull/528).  

**Documentation**

- Add porting links to the quickstart user guide [#532](https://github.com/CICE-Consortium/CICE/pull/532)
- Add aliases documentation to user guide [#532](https://github.com/CICE-Consortium/CICE/pull/532)
- Remove CPP keys_ documentation [#532](https://github.com/CICE-Consortium/CICE/pull/532)
- Add documentation for the implicit vp solver [#491](https://github.com/CICE-Consortium/CICE/pull/491)
- Fix ice strength documentation [#513](https://github.com/CICE-Consortium/CICE/pull/513)


