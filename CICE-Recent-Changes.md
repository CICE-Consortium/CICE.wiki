# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  11 Oct 2021

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.3.0 (Sept 3, 2021)

**Major Changes**

**Bug fixes**

**Enhancements**

* Refactor EVP, express rheology term as a function of viscous coefficients, update documentation (https://github.com/CICE-Consortium/CICE/pull/639).  **Note that this changes answers at roundoff level**.
* Update DMI coupling interface to add new snow features (https://github.com/CICE-Consortium/CICE/pull/641)
* Refactor/educe calls to calc_ffrac in eap solver (https://github.com/CICE-Consortium/CICE/pull/638)
* Update atmbndy input to support similarity (aka default), constant, and mixed options, update documentation (https://github.com/CICE-Consortium/CICE/pull/633).
* Zero out eap variables on land consistently (https://github.com/CICE-Consortium/CICE/pull/632)
* Update history implementation allocation checks (https://github.com/CICE-Consortium/CICE/pull/631)

**Documentation**

* Update README.md to reflect change of default branch name from master to main in Github repository.

## 

