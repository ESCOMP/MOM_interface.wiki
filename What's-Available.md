## What's available

### Grids:

- `tx0.66v1` (workhorse): tripolar, 0.66-degree grid developed for MOM6+CESM.
- `gx1v6` (testing only): dipole, 1-degree grid inherited from POP2.
- `tx0.25v1` (testing only): tripolar, 0.24-degree grid from the MOM6 community.

### Resolutions:

`[ATMGRID]_[OCNGRID]`

where
 `[ATMGRID]` is `T62`, `TL319`, or `f09`, for CORE2-forced, JRA-forced, or fully coupled compsets, respectively, and 
 `[OCNGRID]` is `t061`, `g16`, or `t025`, for `tx0.66v1`, `gx1v6`, or `tx0.25`, respectively. 

### Compsets:
| Compset | Active Components | Forcing | Compatible Resolutions |
|-|-|-|-|
| `CMOM` | ocean only | CORE2 NYF | ```T62_t061```, ```T62_g16```, ```T62_t025``` |
| `CMOM_IAF` | ocean only | CORE2 IAF | ```T62_t061```, ```T62_g16```, ```T62_t025``` |
| `CMOM_JRA` | ocean only | JRA-55  | ```TL319_t061```, ```TL319_g16```|
| `GMOM` | ocean and ice only | CORE2 NYF | ```T62_t061```, ```T62_g16```, ```T62_t025``` |
| `GMOM_IAF` | ocean and ice only | CORE2 IAF | ```T62_t061```, ```T62_g16```, ```T62_t025``` |
| `GMOM_JRA` | ocean and ice only | JRA-55 | ```TL319_t061```, ```TL319_g16```|
| `BMOM` | fully coupled | n/a | ```f09_t061```|

### Machines:
MOM6+CESM is routinely tested on following NCAR machines:
 - cheyenne (CISL)
 - hobart (CGD)
 - izumi (unified)

### Compilers:
MOM6+CESM is routinely tested for the following compilers:
 - Intel 19
 - GNU 8.3