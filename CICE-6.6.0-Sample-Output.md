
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

![total_ice_area_CICE6 6 0](https://github.com/user-attachments/assets/b8eed30f-ef03-44ba-a2b1-cac720dfa864)
![total_ice_extent_CICE6 6 0](https://github.com/user-attachments/assets/ce158488-cb56-4b85-8c26-f8414bb6dfcb)
![total_ice_volume_CICE6 6 0](https://github.com/user-attachments/assets/fc18cf6b-73aa-49f9-9260-1e28bbde9181)
![total_snw_volume_CICE6 6 0](https://github.com/user-attachments/assets/d713950a-8e63-40e6-9aa4-50662b40f999)
![rms_ice_speed_CICE6 6 0](https://github.com/user-attachments/assets/61d44a05-0a46-4fc9-8af1-c6bf62a49503)

![aice_nh_Mar12](https://github.com/user-attachments/assets/b01c0b14-abfb-41e5-81d5-59ee5c5a8b6d)
![aice_nh_Sep12](https://github.com/user-attachments/assets/f12e4129-24af-4ee0-a26f-572d9f821ea4)
![aice_sh_Mar12](https://github.com/user-attachments/assets/a12a254d-5f34-4a3b-ba11-4ba125c02397)
![aice_sh_Sep12](https://github.com/user-attachments/assets/14d3b32f-8c3b-4e49-aefd-5ca3e7e229fe)

![hi_nh_Mar12](https://github.com/user-attachments/assets/f24496f8-9463-4f15-bbdd-70a7332ad317)
![hi_nh_Sep12](https://github.com/user-attachments/assets/e3c60845-f26c-47c6-87f6-afee6f5acea1)
![hi_sh_Mar12](https://github.com/user-attachments/assets/aec8bb31-b21a-480c-b521-f71a1264b761)
![hi_sh_Sep12](https://github.com/user-attachments/assets/1e486af9-b3bc-4b74-b25d-32788a9395d2)

![hs_nh_Mar12](https://github.com/user-attachments/assets/7b4cd483-72d6-4508-8a9c-44636bd70cdc)
![hs_nh_Sep12](https://github.com/user-attachments/assets/0256ada4-3979-4b6f-8d6f-574054d832ba)
![hs_sh_Mar12](https://github.com/user-attachments/assets/ba19f38c-2658-4ee9-a903-d3cf5d1854f7)
![hs_sh_Sep12](https://github.com/user-attachments/assets/b2036a31-dd61-4716-9b02-811c490c1ac6)
