## What's available

### Grids:
| Grid Name | Purpose | NI x NJ | Description |
|-|-|-|-|
| `tx2_3v2` | Workhorse (**latest**) | 540 x 480 | tripolar, 0.66-degree workhorse grid v.2 developed for MOM6+CESM. |
| `tx0.66v1` | Workhorse (**old**) | 540 x 458 | tripolar, 0.66-degree workhorse grid v.1 developed for MOM6+CESM. |
| `gx1v6` | **Not Supported!** | 320 x 384 | dipole, 1-degree grid inherited from POP2. Not Supported! |
| `tx0.25v1` | **Not Supported!** | 1440 x 1080 | tripolar, 0.25-degree grid from the MOM6 community. Not Supported! |

**Note:** The `tx2_3v2` grid is our main workhorse grid and will be scientifically supported in the upcoming CESM 3.0 release. All of the remaining grids above are used for basic software testing purposes only and therefore the users should use them at their own risk.

### Resolutions:

- `[ATMGRID]_[OCNGRID]`

  where
   `[ATMGRID]` is `T62`, `TL319`, or `f09` for CORE2-forced, JRA-forced, or fully coupled compsets, respectively, 
  and 
   `[OCNGRID]` is `t232`, `t061`, `g16`, or `t025` for `tx2_3v2`,  `tx0.66v1`, `gx1v6`, or `tx0.25`, respectively. 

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
