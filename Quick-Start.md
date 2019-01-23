## 1. Check out CESM2+MOM6:

       git clone https://github.com/alperaltuntas/cesm.git cesm2.mom6
       cd cesm2.mom6
       git checkout mom6
       ./manage_externals/checkout_externals
       
## 2. Create a new case:
       
 _C-compset_
   
       cd cime/scripts
       ./create_newcase --case cmom_test --compset CMOM --res T62_g16 --walltime 00:30

 _G-compset_
   
       cd cime/scripts
       ./create_newcase --case gmom_test --compset 2000_DATM%NYF_SLND_CICE_MOM6_DROF%NYF_SGLC_SWAV --res T62_t061 --run-unsupported --walltime 00:30

## 3. Set up, build, and run the case:       
 
       cd ?mom_test
       ./case.setup
       qcmd -- ./case.build
       ./case.submit