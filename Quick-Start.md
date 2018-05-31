## 1. Check out CESM2+MOM6:

       git clone https://github.com/alperaltuntas/cesm.git cesm2.mom6
       cd cesm2.mom6
       git checkout mom6
       ./manage_externals/checkout_externals
       
## 2. Run CESM2+MOM6:
       
 _Create a new case_
   
       cd cime/scripts
       ./create_newcase --case cmom_test --compset CMOM --res T62_g16 --walltime 00:30
       
 _Set up, build, and run the case:_
   
       cd cmom_test
       ./case.setup
       ./case.build
       ./case.submit