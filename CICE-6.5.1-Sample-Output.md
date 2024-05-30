
These results are from an 8 year gx1 CICE production run setup.  The forcing is JRA55 2005-2008 cycled twice, so the "2012" two-dimensional model output is actually 2008 forcing from the second cycle.  The case was generated and the plots were made as follows:

```
./cice.setup -m derecho -e intel -g gx1 -p 128x2 -s gx1prod,long,run8year --case cice8yr
cd cice8yr
./cice.build
./cice.submit
   (wait for completion)
conda activate cice
   (edit ciceplots.csh to point to the run directory, etc)
./ciceplots.csh
```

![total_ice_area_CICE6 5 1](https://github.com/CICE-Consortium/CICE/assets/8182814/1b1b6af5-173b-482d-b224-9216ff1a3e59)
![total_ice_extent_CICE6 5 1](https://github.com/CICE-Consortium/CICE/assets/8182814/a885e94a-7b33-480d-9f47-b4d75d2ff88b)
![total_ice_volume_CICE6 5 1](https://github.com/CICE-Consortium/CICE/assets/8182814/7a8e3ca6-43d2-42e9-aced-b45f0e2e9ae3)
![total_snw_volume_CICE6 5 1](https://github.com/CICE-Consortium/CICE/assets/8182814/e29ba649-7f03-44e4-b28d-e6a5f6090cb9)
![rms_ice_speed_CICE6 5 1](https://github.com/CICE-Consortium/CICE/assets/8182814/e1e708c0-1f30-407c-80e6-94be15843329)

![aice_nh_Mar12](https://github.com/CICE-Consortium/CICE/assets/8182814/86824683-8376-4200-afa3-4e039e892ec3)
![aice_nh_Sep12](https://github.com/CICE-Consortium/CICE/assets/8182814/7e517952-4b40-4a16-911a-a4b4940208c1)
![aice_sh_Mar12](https://github.com/CICE-Consortium/CICE/assets/8182814/b7a1cebf-ba04-4565-af20-02238fc3f91c)
![aice_sh_Sep12](https://github.com/CICE-Consortium/CICE/assets/8182814/7b5eb2ed-581b-4bf5-a657-a5f1121581f0)

![hi_nh_Mar12](https://github.com/CICE-Consortium/CICE/assets/8182814/66366411-4aea-44a5-adcc-bccef8563c42)
![hi_nh_Sep12](https://github.com/CICE-Consortium/CICE/assets/8182814/0a8af263-1cfc-404a-adbc-980b549cb132)
![hi_sh_Mar12](https://github.com/CICE-Consortium/CICE/assets/8182814/18eafcb8-bcc9-425b-bdd5-84d76cadf758)
![hi_sh_Sep12](https://github.com/CICE-Consortium/CICE/assets/8182814/3fa8e18a-be9a-4037-b64f-1e05acf5ef6d)

![hs_nh_Mar12](https://github.com/CICE-Consortium/CICE/assets/8182814/79db10b8-7283-4bbc-ab50-677576f007f4)
![hs_nh_Sep12](https://github.com/CICE-Consortium/CICE/assets/8182814/d9fa8c53-8c4a-48dd-9f10-a37a673e2e95)
![hs_sh_Mar12](https://github.com/CICE-Consortium/CICE/assets/8182814/c522c982-9399-428a-bee9-5dd24ded9973)
![hs_sh_Sep12](https://github.com/CICE-Consortium/CICE/assets/8182814/1b319817-d296-4cc1-a9e9-e420e52d8c6a)

