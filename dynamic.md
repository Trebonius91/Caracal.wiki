
## Introduction

**dynamic** is able to perform molecular dynamics simulations using a number of different potential energy surfaces.
NVE, NVT and NpT ensembles can be simulated, both periodic and nonperiodic calculations are possible.


## Example 1: Glutathione Dihedral Angle 

Folder: [dynamic/glutathione](https://github.com/Trebonius91/EVB-QMDFF/tree/main/examples/dynamic/glutathione)

In this calculation, a single glutathione molecule is sampled in vacuum and its central peptide dihedral angle is monitored, such that the rotation between the two stable configurations can be seen as a rare event. The molecule is shown below, with the atoms along the monitored peptide angle marked by circles.


<img src="https://github.com/Trebonius91/EVB-QMDFF/blob/main/manual/figures/glutathione.png" alt="glutathione" width="550"/>

The main input file is `glutatione.key`, where all needed commands for the calculation are listed:

    pes qmdff
    qmdffname glutathione.qmdff
    eshift -1403.0282384116763
    xyzstart start.xyz
    bead_number 1
    ensemble nvt 
    steps 1000000
    deltat 1.0
    tdump 500

    nvt {
       temp 500
       thermostat nose-hoover
    }

    eval_coord 500

The `pes qmdff` keyword states that a single QMDFF is used to describe the molecule. It was generated from a PBE calculation using orca (see section [qmdffgen](https://github.com/Trebonius91/EVB-QMDFF/wiki/qmdffgen)). During the QMDFF generation, the torsional force constant of the molecule are optimized using simple EHT scans of the coordinates. Therefore, the torsional landscape of glutathione can be sampled qualitatively.  `qmdffname` gives the name of the QMDFF file present in the folder, `eshift` has no direct influence on the results, since it only results in a global shift in total energy. With this, the total energy is one the same scale as for the PBE reference. 

The start structure `start.xyz` invoked by `xyzstart` must be present as well and contains the inital structure of the sampled molecule, in the simple xyz format. 
Here a classical calculation is ordered via `bead_number 1`, you can do the calculations also with larger number of RPMD beads.
The `nvt` ensemble is used as standard case for nonperiodic calculations (assuming infinite volume).

Since the torsional rotation barrier around the peptide bonds is quite large, roughly 1,000,000 MD steps are needed to see some of them, ordered with `steps 1000000`. The time step is 1 fs (`deltat 1.0`). Each 500 fs, a structure is written out (`tdump 500`). 

In the section `nvt`, the settings for the NVT ensemble are defined: A temperature of 500 Kelvin (`temp 500`), and the deterministic Nose-Hoover chain thermostat for sampling of the system at the desired temperature (`thermostat nose-hoover`).

Finally, the keyword `eval_coord 500` states that the values of certain coordinates shall be calculated and printed out every 500 fs. 
Which coordinates are selected for this analysis can be listed in the file `coord_eval.inp`, which has the following entries in this example:

    8 15
    2 15 8 27

This means that the bond between the atoms `8` and `15` and the peptide angle along the atoms `2`, `15`, `8` and `27` shall be calculated. If the position (x,y and z coordinates) of a single atom shall be printed, only one number (its index) should be given, three numbers indicate the bond between three atoms. 

The calculation can be invoked by calling:

    dynamic.x glutathione.key 

If everything works as it should, a long list of lines will be printed to the terminal (every 500 fs, i.e., 500 MD steps), at the end, the following lines will appear:
   
    ...
    Step:   998500  --  pot. energy:  -1403.02274 Hartree  --  temperature:   427.4313 K
    Step:   999000  --  pot. energy:  -1403.04119 Hartree  --  temperature:   482.8053 K
    Step:   999500  --  pot. energy:  -1403.01065 Hartree  --  temperature:   574.1100 K
    Step:  1000000  --  pot. energy:  -1402.99316 Hartree  --  temperature:   475.2845 K
    The averaged measured temperature was:   500.48480 K.

    The calculation needed a time of      60.186 seconds.
     Trajectory written to 'trajectory.xyz', temperatures to 'temperature.dat'.

    .. .----. -- -.. --- -. . 
    Dynamic calculation successfully finished!

Note that the exact values will differ for each run, since the initial velocities are set by a random number generator obeying the Maxwell-Boltzmann velocity distribution of the desired temperature. 
In this case, the desired temperature was 500 K, which was archived quite will (average temperature: 500.48480 K).

As can be seen, the trajectory of the system is stored in `trajectory.xyz` and might be openened with `vmd` or a similar program. 
The actual temperature of the system is stored in `temperature.dat`, it fluctuates around the desired average of 500 K. The fluctuations are quite large, which is due to the small system. A large box of molecules would show much smaller fluctuations.

The peptide dihedral angle was written to the file `coord_eval.dat`. Since it was defined in the second line of the `coord_eval.inp` file, it is printed here in the third column (first column: MD step).
It is plotted in the figured below (in your case, the angle will probably switch on other times, or maybe not at all, depending on the Maxwell-Boltzmann initialization).

<img src="https://github.com/Trebonius91/EVB-QMDFF/blob/main/manual/figures/peptide.png" alt="peptide_angle" width="550"/>
 

## Example 2: Hydrogen diffusion on Cu-surface 

Folder: [dynamic/hydrogen-shift](https://github.com/Trebonius91/EVB-QMDFF/tree/main/examples/dynamic/hydrogen-shift)
  
This example covers the calculation of a larger system: A cutout of a copper surface, on which a hydrogen atom is placed, containing 81 atoms in total. A simple dE-EVB-QMDFF was set up, where the two QMDFFs each describe the hydrogen being adsorbed on a hollow position on the surface. The EVB is parametrized to enable a correct description of the transition between those to (neighbored) hollow positions. 
This subdivided description is shown in the figure below. (QMDFF1: left minimum, QMDFF2: right minimum, dE-EVB: transition region)

<img src="https://github.com/Trebonius91/EVB-QMDFF/blob/main/manual/figures/surface_cu_top.png" alt="hydrogen_shift_cu" width="450"/>

As usual, the main input file is the .key file, `shift.key`in this example:


    pes de_evb
    qmdffnames min1.qmdff min2.qmdff
    2evb  -3850.13597864118219    -3850.13586849674994

    de_evb {
       function 1g
    }

    xyzstart ts.xyz
    bead_number 64
    ensemble nvt
    steps 2000
    deltat 0.5
    tdump 10.0

    nvt {
       temp 50
       thermostat nose-hoover
    }

    fix_atoms fix_atoms.dat
    eval_coord 10

In the first section, the potential energy description is set up. A preoptimized dE-EVB is the model (`pes de_evb`), with the QMDFFs `min1.qmdff` and `min2.qmdff` building the diabatic surfaces to be coupled. The absolute reference energies (resulting from a CP2K calculation) of both QMDFFs are given with the `2evb ` keyword, and are now of central importance (at least their relative values).

More details concerning the dE-EVB coupling term are given in the `de_evb {` section, which here only contains the definition of the simple 1g coupling function (`function 1g`) (a Gaussian function, dependent on the local energy difference of both QMDFFs). The parameters defining the coupling term are stored in the file `evb_pars.dat`, which was generated from evbobt.
It contains just two parameters: the prefactor of the Gaussian (a) and the exponential prefactor of the Gaussian (b).

     ** This file contains parameters for a EVB-dE-calculation **
       2.4754341517693738E-002
       512.90654128480833  

The following keywords are the usual `dynamic` keywords, similar to the first example. 
The main difference is that now 64 RPMD beads are used (`bead_number 64`). This allows for the description of dynamic quantum effects, since especially the hydrogen atom will be modeled not as a single point particle, but as a somewhat spatially smeared entity. A low temperature of just 50 K was chosen in order to make the quantum effects visible (more delocalization at low temperatures).

Since we model a surface slab, which is thought to be attached to a metal bulk beneath it, it makes sense to somehow fix the lower metal atoms. This is done via the `fix_atoms` keyword, which freezes the copper atoms of the lower two layers. 
For this, the numbers of all atoms to be fixed must be stored into a separate file: `fix_atoms.dat`.
This file contains one atom index per line (no ascending order required):

    1
    2 
    3
    4
    5
    6
    ... 
    36
    37
    38
    39
    40

For the purpose of subsequent analysis, the keyword `eval_coord` is added again. The respective `coord_eval.inp` file now contains only one single number:

    81

With this, the position of the hydrogen atom (being the last one) is monitored, x-, y- and z-coordinates are written to the file `coord_eval.dat` every 10 fs. It should be noted, that only the position of the centroid, i.e., the average value of all RPMD beads is monitored by `eval_coord`, since only the centroid has a direct connection to experimental observables.

If we look at a snapshot of the trajectory during the dynamics, it will be seen that the hydrogen atom is delocalized significantly, probably even over the barrier into both minima at once, whereas the 64 RPMD beads of the much heavier Cu atoms still cover almost the same positions:

<img src="https://github.com/Trebonius91/EVB-QMDFF/blob/main/manual/figures/hydrogen_cu_rpmd.png" alt="hydrogen_cu_rpmd" width="450"/>

We can further inspect the position of the hydrogen centroid over the whole trajectory. This can be done by plotting the cartesian positions in `coord_eval.dat` in a 3D plot, with x and y as independent coordinates:

<img src="https://github.com/Trebonius91/EVB-QMDFF/blob/main/manual/figures/hydrogen_cu_xyz.png" alt="hydrogen_cu_xyz" width="600"/>

The area in the top left has a slightly higher z coordinate, corresponding to the valley betweeen the hollow positions, where the hydrogen atom is located at the beginning (`ts.xyz`). Probably due to the smearing of its position into both valleys at a time, it remains some 100 fs in the TS region, until it finally falls into the minimum in the bottom right, described by QMDFF2.
