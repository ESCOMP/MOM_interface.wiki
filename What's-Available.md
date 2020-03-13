## What's available

### Grids:
| Grid Name | Purpose | NI x NJ | Description |
|-|-|-|-|
| `tx0.66v1` | workhorse | 540 x 458 | tripolar, 0.66-degree grid developed for MOM6+CESM. |
| `gx1v6` | testing only | 320 x 384 | dipole, 1-degree grid inherited from POP2. |
| `tx0.25v1` | testing only | 1440 x 1080 | tripolar, 0.25-degree grid from the MOM6 community. |

### Resolutions:

- `[ATMGRID]_[OCNGRID]`

  where
   `[ATMGRID]` is `T62`, `TL319`, or `f09` for CORE2-forced, JRA-forced, or fully coupled compsets, respectively, 
  and 
   `[OCNGRID]` is `t061`, `g16`, or `t025` for `tx0.66v1`, `gx1v6`, or `tx0.25`, respectively. 

### Component sets:
| Compset | Active Components | Forcing | Compatible Resolutions |
|-|-|-|-|
| `CMOM` | MOM6 only | CORE2 NYF | ```T62_t061```, ```T62_g16```, ```T62_t025``` |
| `CMOM_IAF` | MOM6 only | CORE2 IAF | ```T62_t061```, ```T62_g16```, ```T62_t025``` |
| `CMOM_JRA` | MOM6 only | JRA-55  | ```TL319_t061```, ```TL319_g16```|
| `GMOM` | MOM6 and CICE only | CORE2 NYF | ```T62_t061```, ```T62_g16```, ```T62_t025``` |
| `GMOM_IAF` | MOM6 and CICE only | CORE2 IAF | ```T62_t061```, ```T62_g16```, ```T62_t025``` |
| `GMOM_JRA` | MOM6 and CICE only | JRA-55 | ```TL319_t061```, ```TL319_g16```|
| `BMOM` | Fully Coupled | n/a | ```f09_t061```|

### Drivers:
 - MCT: The legacy CESM driver. Supports all available MOM6 compsets.
 - NUOPC: The future CESM driver. Currently supports all MOM6 compsets, except BMOM.

### Machines:
Within the CESM framework, MOM6 is routinely tested on following NCAR machines:
 - cheyenne (CISL)
 - hobart (CGD)
 - izumi (unified)

### Compilers:
Within the CESM framework, MOM6 is routinely tested with the following compilers:
 - Intel 19
 - GNU 8.3