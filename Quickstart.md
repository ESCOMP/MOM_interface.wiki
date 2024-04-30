

***Downloading CESM with MOM6:*** Clone the CESM Github repository and check out the components, including MOM6, as follows. 
```
git clone -b cesm2_3_alpha17d https://github.com/ESCOMP/CESM.git
(cd CESM/; ./manage_externals/checkout_externals -o)
```

***Creating and running a MOM6 case:*** 
Below is an example of how to run an ocean-only MOM6 case within the CESM framework.
```
CESM/cime/scripts/create_newcase --run-unsupported --res TL319_t232 --compset CMOM_JRA --case c.TL319_t232.001
cd c.TL319_t232.001
./case.setup
./case.build
./case.submit
```
- More information on working with MOM6 in CESM: [Detailed Instructions](Detailed-Instructions)
- All available component sets and grids: [What's Available](What's-Available)