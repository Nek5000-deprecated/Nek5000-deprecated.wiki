# Parameters
Name | Location | Description
---- | ---- | ----
p1 | rea | Density
p2 | rea | Viscosity
p7 | rea | Heat capacity (\rho * C_P)
p8 | rea | Thermal conductivity
p11 | rea | Number of timesteps
p30 | rea | USERVP switch: p30 < 0 tells nek to call USERVP

# Flags
Name | RTI | Description
---- | ---- | ----
 IFTRAN   | T | ? 
 IFFLOW   | T | ?
 IFHEAT   | T | ?
 IFSPLIT  | T | ?
 IFLOMACH | F | ?
 IFUSERVP | F | ?
 IFUSERMV | F | ?
 IFSTRS   | F | ?
 IFCHAR   | F | ?
 IFCYCLIC | F | ?
 IFAXIS   | F | ?
 IFMVBD   | F | ?
 IFMELT   | F | ?
 IFMODEL  | F | ?
 IFKEPS   | F | ?
 IFMOAB   | F | ?
 IFNEKNEK | F | ?
 IFSYNC   | T | ?
---- | ---- | ----
 IFVCOR   | T | ?
 IFINTQ   | F | ?
 IFCWUZ   | F | ?
 IFSWALL  | F | ?
 IFGEOM   | F | ?
 IFSURT   | F | ?
 IFWCNO   | F | ?

# Variables 
Name | Location | Default | Description 
---- | ---- | ---- | ----
temp | NEKUSE | | Temperature
ffx | NEKUSE | | Force (x direction)
ffy | NEKUSE | | Force (y direction)
ffz | NEKUSE | | Force (z direction)
utrans | NEKUSE | 1 | \rho and \rho c_P.  Whatever multiples D \phi / D t.  Analogous to p1 and p7
udiff | NEKUSE | 1 | \nu and \alpha. Analogous to p2 and p8
---- | ---- | ---- | ----
IFDFRM(E) | FASTMD | | if element is deformed

# Routines
usrdat called before everything except topology
userdat2 called after geometry and topology


## Helper math routines

Name | Location | Purpose
---- | ---- | ----
col2(a[],b[],n) | math.f | a <- a.*b
col2c(a[],b[],c,n) | math.f | a <- c*(a.*b)
cmult(a[], b, n) | math.f | a <- b * a
