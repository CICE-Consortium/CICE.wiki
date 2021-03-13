# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  12 March 2021

By:  E. Hunke

[Last numbered release](https://github.com/CICE-Consortium/CICE/releases): CICE 6.1.4 (Dec 18, 2020)

## 

**Major changes:**
- Probabilistic grounding scheme for landfast ice [#565](https://github.com/CICE-Consortium/CICE/pull/565)
- 1D EVP kernel [#561](https://github.com/CICE-Consortium/CICE/pull/561) _[there will be another PR listed here]_

**Bug fixes:**
- Proper configuration of zsalinity parameterization [#549](https://github.com/CICE-Consortium/CICE/pull/549)
- Remove unused private variable for OpenMP [#561](https://github.com/CICE-Consortium/CICE/pull/561) 
- Correct input slices and time interpolation of JRA forcing for multi-year runs [#562](https://github.com/CICE-Consortium/CICE/pull/562)

**Enhancements:**
- Change landfast ice parameter value to published value [#574](https://github.com/CICE-Consortium/CICE/pull/574)
- Adjust emissivity to 0.985, set default NBGCLYR=1 [#553](https://github.com/CICE-Consortium/CICE/pull/553)
- Add test for zsalinity parameterization [#548](https://github.com/CICE-Consortium/CICE/pull/548)
- Add automated Github Actions testing on Pull Requests and Pushes to master and releases [#555](https://github.com/CICE-Consortium/CICE/pull/555)

**Documentation**
- Update landfast ice documentation [#574](https://github.com/CICE-Consortium/CICE/pull/574)
- Update readthedocs requirements for bibtex [#545](https://github.com/CICE-Consortium/CICE/pull/545)
- Update copyright year [#570](https://github.com/CICE-Consortium/CICE/pull/570)  [#571](https://github.com/CICE-Consortium/CICE/pull/571) 