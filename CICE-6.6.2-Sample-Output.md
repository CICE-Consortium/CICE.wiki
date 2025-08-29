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
