## Contents:

[1. Downloading CESM with MOM6](1-downloading-cesm-with-mom6)

[2. Creating a MOM6 case](2-creating-a-mom6-case)

[3. Running a MOM6 case](3-running-a-mom6-case)

[4. Customizing MOM6 cases](3-customizing-mom6-cases)

---

# 1. Downloading CESM with MOM6

*Prerequisite:* Make sure that CESM 2.0+ is already ported to your machine.

MOM6 is an *optional* ocean component in CESM 2.2, along with the primary ocean component POP2. The following instructions describe how to download CESM2.2 with MOM6.

- Clone the CESM Github repository as follows. The specified tag below (```cesm2_2_alpha04d_mom6```) includes MOM6 as an optional component.
  ```
  git clone -b cesm2_2_alpha04d_mom6 https://github.com/ESCOMP/CESM.git
  ```

- After having cloned CESM, run the ```checkout_externals``` script to download all the individual components. Note that `-o` flag instructs ```checkout_externals``` to download also the optional components including MOM6.
  ```
  (cd CESM/; ./manage_externals/checkout_externals -o)
  ```

See the following instructions for more information on how to download CESM: https://escomp.github.io/CESM/release-cesm2/downloading_cesm.html

# 2. Creating and running a MOM6 case in CESM:

- Run CESM's ```create_newcase``` script to create a MOM6 case instance. The script expects the following three required arguments: `--compset`, `--res`, and `--case`. As the names suggest, `--compset` and `--res` arguments are to specify the component set and the model resolution, respectively. (See [Table: Available compsets and resolutions](table-available-compsets-and-resolutions) below for a full list of available MOM6 compsets and resolutions.) The third argument, `--case`, specifies the name of the case to be created. In the below example, we happen to name our case `c.e22.CMOM.T62_t061.001`, Although any case name is acceptable, users are advised to adhere to [CESM naming conventions](http://www.cesm.ucar.edu/models/cesm2/naming_conventions.html#casenames).  Additionally, for MOM6 cases, users need to provide the `--run-unsupported` flag since MOM6 compsets are currently experimental.

  ```
  CESM/cime/scripts/create_newcase --res T62_t061 --compset CMOM --case c.e22.CMOM.T62_t061.001 --run-unsupported
  ```

  Some of the other useful ```create_newcase``` options when creating a MOM6 case:
  - `--walltime`: Set the wallclock limit, e.g.,  `--walltime 01:00:00`
  - `--driver`: e.g., `--driver mct` or `--driver nuopc`
  - `--project`: Specify a project id for the case
  - `--compiler`, e.g., `--compiler gnu`

  ### Table: Available compsets and resolutions
  | Compset | Active Components | Forcing | Compatible Resolutions |
  |-|-|-|-|
  | `CMOM` | MOM6 only | CORE2 NYF | ```T62_t061```, ```T62_g16```, ```T62_t025``` |
  | `CMOM_IAF` | MOM6 only | CORE2 IAF | ```T62_t061```, ```T62_g16```, ```T62_t025``` |
  | `CMOM_JRA` | MOM6 only | JRA-55  | ```TL319_t061```, ```TL319_g16```|
  | `GMOM` | MOM6 and CICE only | CORE2 NYF | ```T62_t061```, ```T62_g16```, ```T62_t025``` |
  | `GMOM_IAF` | MOM6 and CICE only | CORE2 IAF | ```T62_t061```, ```T62_g16```, ```T62_t025``` |
  | `GMOM_JRA` | MOM6 and CICE only | JRA-55 | ```TL319_t061```, ```TL319_g16```|
  | `BMOM` | Fully Coupled | n/a | ```f09_t061```|

# 3. Running MOM6 cases:

- After having initialized the case, `cd` into the case root and run `./case.setup` to prepare the case for the compilation: (The above command will create `user_nl_mom` text file, which is to be used for customizing the case. More on that later...)

  ```
  c.e22.CMOM.T62_t061.001
  ./case.setup
  ```

- Within the case root, run ```/case.build``` to compile MOM6+CESM executable. Depending on the compset and the compiler of your choice, this step may take 5 to 10 minutes.

  ```
  ./case.build
  ```

  Note: cheyenne users need to run this command on a compute node, as follows:

  ```
  qcmd -- ./case.build
  ```
- Finally, submit the job to the batch queue using the `case.submit` script: 

  ```
  ./case.submit
  ```

# 4. Customizing MOM6 cases:

[TODO]

# Understanding files located in the run directory:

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

# Modifying run-time parameters and adding new available diagnostics:

  Go to the CASEROOT and create file SourceMods/src.mom/MOM_override. Add the following line to this file:  

   `#override KH = 800.0 ! set background Laplacian horizontal viscosity to 800.0 m^2/s` 

 Copy diag_table from RUNDIR into SourceMods/src.mom/. Edit this file by adding the following line to the list of monthly mean variables outputted in the native grid (i.e., below line `# ocean_month, native grid`):

`"ocean_model","Khh","Khh","CASE.mom6.hm%4yr-%2mo","all","mean","none",2` Don't forget to replace CASE by your case name.

Rerun the model (./case.submit). Now go to RUNDIR and verify that the above changes have been made by visualizing the variable that you just added (Khh) from file *.mom6.hm_0001_01.nc

