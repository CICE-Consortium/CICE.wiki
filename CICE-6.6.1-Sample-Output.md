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

[cice.bldlog.250721-130403.txt](https://github.com/user-attachments/files/21354960/cice.bldlog.250721-130403.txt)
[cice.runlog.250721-131323.txt](https://github.com/user-attachments/files/21354961/cice.runlog.250721-131323.txt)

<img width="1991" height="1395" alt="total_ice_area_CICE6 6 1" src="https://github.com/user-attachments/assets/636e5b67-6cc5-4265-9c0c-fa2ad1848e5d" />
<img width="1991" height="1395" alt="total_ice_extent_CICE6 6 1" src="https://github.com/user-attachments/assets/0be18bc6-d083-4952-b930-3ede62e187f2" />
<img width="1991" height="1395" alt="total_ice_volume_CICE6 6 1" src="https://github.com/user-attachments/assets/7ffb8618-f1ce-4042-b8ed-cd4d0cb0d67e" />
<img width="1991" height="1395" alt="total_snw_volume_CICE6 6 1" src="https://github.com/user-attachments/assets/f6e3f734-d203-4844-bf47-7af1cac73097" />
<img width="1929" height="1388" alt="rms_ice_speed_CICE6 6 1" src="https://github.com/user-attachments/assets/69963f71-8b10-4e4f-96d4-df6c76482968" />
<img width="1920" height="1440" alt="aice_nh_Mar12" src="https://github.com/user-attachments/assets/89ebd22a-4fe9-40b9-a4d2-2320ae986174" />
<img width="1920" height="1440" alt="aice_nh_Sep12" src="https://github.com/user-attachments/assets/e5d5957b-b089-44c4-bc5c-377c47995365" />
<img width="1920" height="1440" alt="aice_sh_Mar12" src="https://github.com/user-attachments/assets/fd4e190c-cb5b-4745-b17e-897146ca4d26" />
<img width="1920" height="1440" alt="aice_sh_Sep12" src="https://github.com/user-attachments/assets/4f531f0d-3b94-486f-8525-064e378f9cb0" />
<img width="1920" height="1440" alt="hi_nh_Mar12" src="https://github.com/user-attachments/assets/7a56472b-41f2-4632-b6a3-976e5f5cfa0a" />
<img width="1920" height="1440" alt="hi_nh_Sep12" src="https://github.com/user-attachments/assets/d3855da9-25e3-4466-be15-69f81332e8cd" />
<img width="1920" height="1440" alt="hi_sh_Mar12" src="https://github.com/user-attachments/assets/35a7ea6f-ac18-49be-9ac1-48b9c58c23a4" />
<img width="1920" height="1440" alt="hi_sh_Sep12" src="https://github.com/user-attachments/assets/e3b5d04a-79f7-4a28-a332-997093586962" />
<img width="1920" height="1440" alt="hs_nh_Mar12" src="https://github.com/user-attachments/assets/72cc9ef0-0a48-47a7-9fea-5488f403bff2" />
<img width="1920" height="1440" alt="hs_nh_Sep12" src="https://github.com/user-attachments/assets/a065d35c-27a4-4663-b323-d18a2599b76c" />
<img width="1920" height="1440" alt="hs_sh_Mar12" src="https://github.com/user-attachments/assets/553ca3a0-d7d3-4fbd-97c7-defb6337a790" />
<img width="1920" height="1440" alt="hs_sh_Sep12" src="https://github.com/user-attachments/assets/3b02278d-d772-4d9f-ba9c-c942fe507d4d" />
