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

[cice.bldlog.250829-033935.txt](https://github.com/user-attachments/files/22048692/cice.bldlog.250829-033935.txt)<br>
[cice.runlog.250829-034152.txt](https://github.com/user-attachments/files/22048693/cice.runlog.250829-034152.txt)<br>

<img width="1991" height="1395" alt="total_ice_area_CICE6 6 2" src="https://github.com/user-attachments/assets/cb012f12-5a32-4689-9082-4b9b1d075f44" />
<img width="1991" height="1395" alt="total_ice_extent_CICE6 6 2" src="https://github.com/user-attachments/assets/781a67f9-3b3b-4f3b-b137-32fe188f0cee" />
<img width="1991" height="1395" alt="total_ice_volume_CICE6 6 2" src="https://github.com/user-attachments/assets/f01cb14b-d860-482d-8dff-2e4137bd0e93" />
<img width="1991" height="1395" alt="total_snw_volume_CICE6 6 2" src="https://github.com/user-attachments/assets/df4c7e20-f7ec-46a2-af07-dc186189ba56" />
<img width="1929" height="1388" alt="rms_ice_speed_CICE6 6 2" src="https://github.com/user-attachments/assets/e3bbc921-daac-4a0c-9e9d-4d9136bd3f30" />
<img width="1920" height="1440" alt="aice_nh_Mar12" src="https://github.com/user-attachments/assets/5f67c9c1-c48a-4b84-85d5-19148ec1e28e" />
<img width="1920" height="1440" alt="aice_nh_Sep12" src="https://github.com/user-attachments/assets/dd1689ae-16c3-4236-b945-e5f43c6a1dbf" />
<img width="1920" height="1440" alt="aice_sh_Mar12" src="https://github.com/user-attachments/assets/29bf413b-1793-4e7e-a38e-6e9f93e77993" />
<img width="1920" height="1440" alt="aice_sh_Sep12" src="https://github.com/user-attachments/assets/51464acc-9efd-4432-8bd0-962f9259af61" />
<img width="1920" height="1440" alt="hi_nh_Mar12" src="https://github.com/user-attachments/assets/3862fd87-b1c6-4f17-917d-185004eed025" />
<img width="1920" height="1440" alt="hi_nh_Sep12" src="https://github.com/user-attachments/assets/f05ba4f6-3990-4b61-a563-11f475f0b14a" />
<img width="1920" height="1440" alt="hi_sh_Mar12" src="https://github.com/user-attachments/assets/00340db8-627e-4c15-9fe3-b62a5b8bcb5e" />
<img width="1920" height="1440" alt="hi_sh_Sep12" src="https://github.com/user-attachments/assets/1fc3791a-dd1d-4b88-aa43-3888e70d2bfc" />
<img width="1920" height="1440" alt="hs_nh_Mar12" src="https://github.com/user-attachments/assets/4c94e5e3-74d7-492e-93db-109855e2fad8" />
<img width="1920" height="1440" alt="hs_nh_Sep12" src="https://github.com/user-attachments/assets/977e7ce0-9dd4-486e-99fe-e230339fcfcd" />
<img width="1920" height="1440" alt="hs_sh_Mar12" src="https://github.com/user-attachments/assets/930b45e7-c134-4285-a94d-e01dfa428e2f" />
<img width="1920" height="1440" alt="hs_sh_Sep12" src="https://github.com/user-attachments/assets/273790d5-f78e-48c2-82c4-a7ffe7d92b7b" />
