## 1. Check out CESM2+MOM6:

### 1.1. Check out CESM (cesm2_2_alpha04b tag):
       git clone https://github.com/ESCOMP/CESM.git cesm2_2_alpha04b
       cd cesm2_2_alpha04b
       git checkout cesm2_2_alpha04b
       ./manage_externals/checkout_externals -o

### 1.2. Update CMEPS driver in cesm2_2_alpha04b. 
*This step is needed to work with the NUOPC caps.*

In a text editor, open the following file:

       Externals_cime.cfg

And, change the second line (```hash = 471ac52```) as follows:

       hash = 7aacca5

### 1.3. Check out all CESM components:

       ./manage_externals/checkout_externals -o
       
## 2. Create a new case:

Two choices of compsets are presented below, please choose one them. Regardless of your choice, make sure to add the appropriate project code when creating a new case.

 _C-compset_
   
       cd cime/scripts
       ./create_newcase --case cmom_test --compset CMOM --res T62_t061 --run-unsupported --walltime 00:30:00 --project NCGD0011

 _G-compset_
   
       cd cime/scripts
       ./create_newcase --case gmom_test --compset 2000_DATM%NYF_SLND_CICE_MOM6_DROF%NYF_SGLC_SWAV --res T62_t061 --run-unsupported --walltime 00:30:00 --project NCGD0011

By default, `create_newcase` uses the MCT driver. To use the NUOPC driver instead, add the following argument: `--driver nuopc`.
## 3. Set up, build, and run the case:       
 
       cd ?mom_test
       ./case.setup
       qcmd -- ./case.build
       ./xmlchange DOUT_S=False # turn off short term archive 
       ./case.submit

## 4. Understanding files located in the run directory:

The following table summarizes the main files associated with CESM/MOM6, which are located in the run directory (determined by xml variable RUNDIR). Files termed 'IN' are required input files, while files termed 'OUT' appear after the model has been run: 

| Input file | i/o |  Contents | POP's Equivalent |
| ---------- | --- | -------- | ---------- |
| input.nml | IN | Has the necessary fortran namelists for executing MOM6 and controlling non-MOM6 components of the code. This includes the list of MOM-style parameter files to read, usually "MOM_input" and "MOM_override". We **rarely** change this file in CESM/MOM6. | NA |
| MOM_input | IN | Contains all the necessary run-time parameters that define this experiment. | namelist_default  |
| MOM_override | IN | Is usually blank except in cases where there are several variants on an example (e.g. with different coordinates). | user_nml_pop |
| [diag_table](https://mom6.readthedocs.io/en/latest/api/generated/pages/Diagnostics.html) | IN | List of diagnostics, used by FMS's diagnostic manager.| tavg_contents, tavg_nml |
| MOM_parameter_doc.all | OUT | Records **all** the run-time parameters that are not associated with the parallelization. | pop_in |
| MOM_parameter_doc.short | OUT | Records all the **non-default** run-time parameters that are not associated with the parallelization. | NA |
| MOM_parameter_doc.layout | OUT | Records all the run-time parameters that are associated with the parallelization. These parameters are computational and do not affect the numerical solution. | NA |
| available_diags | OUT | a list of available diagnostics for this particular configuration. | NA |
| ocean.stats.* | OUT | are ascii and netCDF files with a few key statistics/metrics used for bitwise regression testing by the core-MOM6 team.| $CASENAME.pop.dd |
| MOM_IC.nc | OUT | file containing the ocean initial conditions.| NA |
| ocean_geometry.nc | OUT | file describing the topography, Coriolis parameter, grid locations and various other fixed fields from the ocean grid.| NA |
| Vertical_coordinate.nc | OUT | file describing the variables associated with the vertical coordinate| NA |
| *.mom6.static.nc | OUT | file describing static variables of the ocean model (e.g., geolon, area, wet, etc). These variables are defined in the diag_table.| NA |
| *.mom6.sfc_\*.nc | OUT | file showing daily means of surface variables of the ocean model (e.g., SST, SSS, SSU, etc). These variables are defined in the diag_table.| NA |
| *.mom6.frc_\*.nc | OUT | file showing daily means of forcing fields of the ocean model (e.g., taux, sensible, evap, etc). These variables are defined in the diag_table.| NA |
| *.mom6.hm_\*.nc | OUT | file showing monthly means of selected variables using the native grid. These variables are defined in the diag_table.| NA |
| *.mom6.h_\*.nc | OUT | this is the ocean model history file used by the CESM postprocessing tool. Variables are defined in the diag_table.| NA |
| *.mom6.r.\*.nc | OUT | ocean model restart file.| *.pop.r.\*.nc |

## 5. Modifying run-time parameters and adding new available diagnostics:

  Go to the CASEROOT and create file SourceMods/src.mom/MOM_override. Add the following line to this file:  

   `#override KH = 800.0 ! set background Laplacian horizontal viscosity to 800.0 m^2/s` 

 Copy diag_table from RUNDIR into SourceMods/src.mom/. Edit this file by adding the following line to the list of monthly mean variables outputted in the native grid (i.e., below line `# ocean_month, native grid`):

`"ocean_model","Khh","Khh","CASE.mom6.hm%4yr-%2mo","all","mean","none",2` Don't forget to replace CASE by your case name.

Rerun the model (./case.submit). Now go to RUNDIR and verify that the above changes have been made by visualizing the variable that you just added (Khh) from file *.mom6.hm_0001_01.nc

