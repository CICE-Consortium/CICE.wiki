# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  7 April 2021

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.1.4 (Dec 18, 2020)

## 

**Major changes:**
- Update the Time Manager [#566](https://github.com/CICE-Consortium/CICE/pull/566), [#586](https://github.com/CICE-Consortium/CICE/pull/586)
- Add probabilistic grounding scheme for landfast ice [#565](https://github.com/CICE-Consortium/CICE/pull/565) and update landice tests [#586](https://github.com/CICE-Consortium/CICE/pull/586)
- Update 1D EVP kernel [#561](https://github.com/CICE-Consortium/CICE/pull/561) _[there will be another PR listed here]_
- Update the gx1 initial condition file based on the JRA55 spinup to Jan 1, 2005 and update the gx1prod namelist setup [#586](https://github.com/CICE-Consortium/CICE/pull/586)

**Bug fixes:**
- Fix hmix minimum value [#586](https://github.com/CICE-Consortium/CICE/pull/586)
- Fix halo fill for padded blocks, fix some uninitialized data [#579](https://github.com/CICE-Consortium/CICE/pull/579)
- Fix reading of mixed layer ocean model dataset [#578](https://github.com/CICE-Consortium/CICE/pull/578) and update gx1 SOM dataset [#586](https://github.com/CICE-Consortium/CICE/pull/586)
- Use cell-centered ice velocity for high frequency wind stress calculation [#576](https://github.com/CICE-Consortium/CICE/pull/576)
- Proper configuration of zsalinity parameterization [#549](https://github.com/CICE-Consortium/CICE/pull/549)
- Remove unused private variable for OpenMP [#561](https://github.com/CICE-Consortium/CICE/pull/561) 
- Correct input slices and time interpolation of JRA forcing for multi-year runs [#562](https://github.com/CICE-Consortium/CICE/pull/562)

**Enhancements:**
- Improve maxblocks internal computation and add some additional debugging checks as well as a namelist flag [#587](https://github.com/CICE-Consortium/CICE/pull/587)
- Add JRA55 dataset generation tool and add documentation [#582](https://github.com/CICE-Consortium/CICE/pull/582)
- Update Icepack to newer version [#580](https://github.com/CICE-Consortium/CICE/pull/580), [#590](https://github.com/CICE-Consortium/CICE/pull/590)
- Change landfast ice parameter value to published value [#574](https://github.com/CICE-Consortium/CICE/pull/574)
- Adjust emissivity to 0.985, set default NBGCLYR=1 [#553](https://github.com/CICE-Consortium/CICE/pull/553)
- Add test for zsalinity parameterization [#548](https://github.com/CICE-Consortium/CICE/pull/548)
- Add automated Github Actions testing on Pull Requests and Pushes to master and releases [#555](https://github.com/CICE-Consortium/CICE/pull/555), Update github Actions automated testing script [#586](https://github.com/CICE-Consortium/CICE/pull/586)
- Update color labels in test reporting script [#586](https://github.com/CICE-Consortium/CICE/pull/586)
- Update conda macos port [#590](https://github.com/CICE-Consortium/CICE/pull/590)
- Port to Compy [#581](https://github.com/CICE-Consortium/CICE/pull/581)

**Documentation**
- Add documentation for the JRA55 dataset generation tool [#582](https://github.com/CICE-Consortium/CICE/pull/582)
- Update landfast ice documentation [#574](https://github.com/CICE-Consortium/CICE/pull/574)
- Update readthedocs requirements for bibtex [#545](https://github.com/CICE-Consortium/CICE/pull/545)
- Update copyright year [#570](https://github.com/CICE-Consortium/CICE/pull/570)  [#571](https://github.com/CICE-Consortium/CICE/pull/571) 