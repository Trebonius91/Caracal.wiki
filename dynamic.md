
## Introduction

**dynamic** is able to perform molecular dynamics simulations using a number of different potential energy surfaces.
NVE, NVT and NpT ensembles can be simulated, both periodic and nonperiodic calculations are possible.


## Example 1: Glutathione Dihedral Angle 

Folder: [dynamic/glutathione](https://github.com/Trebonius91/EVB-QMDFF/tree/main/examples/dynamic/glutathione)

In this calculation, a single glutathione molecule is sampled in vacuum and its dihedral angle is monitored, such that the rotation between the two stable configurations can be seen as a rare event.

The main input file is `glutatione.key`, where all needed commands for the calculation are listed:

    pes qmdff
    qmdffname glutathione.qmdff
    eshift -1403.0282384116763
    xyzstart start.xyz
    bead_number 1
    ensemble nvt 
    steps 1000000
    tdump 500
    deltat 1.0

    nvt {
       temp 500
       thermostat nose-hoover
       eval_coord 500
    }

