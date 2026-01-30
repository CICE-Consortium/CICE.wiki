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

[cice.bldlog.260128-132251.txt](https://github.com/user-attachments/files/24973157/cice.bldlog.260128-132251.txt)<br>
[cice.runlog.260128-134906.txt](https://github.com/user-attachments/files/24973158/cice.runlog.260128-134906.txt)<br>

<img alt="total_ice_area_CICE6 6 3" src="https://github.com/user-attachments/assets/6923b55e-a9e2-4277-b06e-2a826f314515" />
<img alt="total_ice_extent_CICE6 6 3" src="https://github.com/user-attachments/assets/9e639abf-7120-4e73-a088-d924cf2fc1ca" />
<img alt="total_ice_volume_CICE6 6 3" src="https://github.com/user-attachments/assets/a5ccd079-c40d-4417-b499-ab77e86a9b98" />
<img alt="total_snw_volume_CICE6 6 3" src="https://github.com/user-attachments/assets/75dbdd83-4e0c-48b5-9a60-a6be7c06d458" />

<img alt="rms_ice_speed_CICE6 6 3" src="https://github.com/user-attachments/assets/dd3ff1ef-abe9-4d1c-9b93-3857b5559905" />
<img alt="aice_nh_Mar12" src="https://github.com/user-attachments/assets/d12d83a1-9c96-4161-a249-398659d7db7c" />
<img alt="aice_nh_Sep12" src="https://github.com/user-attachments/assets/274b7665-3c7c-4436-9876-bda85a4971aa" />
<img alt="aice_sh_Mar12" src="https://github.com/user-attachments/assets/36918307-8dfb-4c29-839f-702a3b805864" />
<img alt="aice_sh_Sep12" src="https://github.com/user-attachments/assets/b2ae2777-87c8-4676-a18c-c04d4fa51f2e" />
<img alt="hi_nh_Mar12" src="https://github.com/user-attachments/assets/434ed6ce-e2a4-45a9-a0a5-913b0c1e9cc7" />
<img alt="hi_nh_Sep12" src="https://github.com/user-attachments/assets/06127910-edab-4097-a709-e477afff290e" />
<img alt="hi_sh_Mar12" src="https://github.com/user-attachments/assets/baaa9529-414f-4a8b-a501-17a0e0eb85f0" />
<img alt="hi_sh_Sep12" src="https://github.com/user-attachments/assets/b33709fd-a07e-4b5b-8870-05ba45733925" />
<img alt="hs_nh_Mar12" src="https://github.com/user-attachments/assets/49af0df1-5a7d-414f-90bd-9beb3e281ec1" />
<img alt="hs_nh_Sep12" src="https://github.com/user-attachments/assets/46d4d36d-cf16-4905-850d-529b4b9f34cd" />
<img alt="hs_sh_Mar12" src="https://github.com/user-attachments/assets/7a327628-0793-47bb-90aa-10f1c0a03e20" />
<img alt="hs_sh_Sep12" src="https://github.com/user-attachments/assets/d1c702b1-a1f5-487b-849e-87598ef7b93e" />
