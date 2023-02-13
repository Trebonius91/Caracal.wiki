## Introduction

**calc_rate** calculates the rate constant (k(T)) of an elementary reaction via combined umbrella sampling and recrossing trajectory calculations. This can be done for a variety of different reaction types, which are represented via collective variables during the biased samplings. Different number of RPMD beads can be used.
All calculations can be done with all potential energy surfaces available in the program package.
Since this program is so far the most complex one within the EVB-QMDFF program package, several examples treating numerous different reactions and situations will be covered with a large amount of detail.

A rate constant calculation with calc_rate consists of five steps:
1. Generation of initial structures for the umbrella sampling. The system is sampled successively along the predefined reaction path and structures with the &xi; of the current segment are stored. All this is done classically, i.e., with one RPMD bead.
2. Equilibration and sampling on all segments of the reaction path. Bias potentials are located on the current &xi; values of the reaction coordinate, for each value, an ensemble of combined equilibration/sampling trajectories are calculated. This step is the most time-consuming one.
3. Calculation of the potential of mean force (PMF) profile along the reaction path. The results of all umbrella samplings are plugged together either via umbrella integration or via the weighted histogram analysis method (WHAM). 
4. Determination of the recrossing factor. A constrained is placed on the &Xi value with the largest PMF and a trajectory is calculated from which child trajectories are started. The fraction of those reaching the product side determines the resulting recrossing coefficient.
5. Calculation of the rate constant by plugging PMF difference and recrossing factor into the suitable formula.


## Example 1: H+H_2 on an analytical PES

Folder: [calc_rate/h+h2](https://github.com/Trebonius91/EVB-QMDFF/tree/main/examples/calc_rate/h+h2)

The first example is the simplest one to think of: The bimolecular H+H2 exchange reaction. 
Within EVB-QMDFF, a number of analytical potential energy surfaces were added as benchmark cases for general tests or comparisons. One of those is the H+H2 surface by Truhlar and Horowitz ([link](https://aip.scitation.org/doi/abs/10.1063/1.436019)). 

Only two input files are needed to run this calculation: The `rate.key` file containing all keywords to control the calculation and `ts.xyz` containing the initial structure of the system, which usually should be the TS.

The `rate.key` file looks as follows:

    pes ana_h3 
    ts_struc ts.xyz
    bead_number 8
    deltat 0.1

    print_polymer 1.0
    tdump 1.0

    nvt {
      temp 300
      thermostat andersen
      andersen_step 80
    }

    mecha {
      type bimolec
      educt1 1 2
      educt2 3
      r_inf 16
      bond_form 2-3
      bond_break 1-2
      n_paths 2
    }

    umbrella {
      bias 0.05 
      bonds -0.05  1.05
      dist  0.01
      gen_steps 10000
      equi_steps 10000
      sample_steps 20000
      sample_trajs 10
    }

    pmf {
      xi_range -0.05 1.05
      bins 5000
      method integration
    }

    recross {
      equi_steps 50000
      child_total 2000
      child_interval 1000
      child_perpoint 100
      child_steps 500
    }

This file contains some general keywords, which are similar to those of the [dynamic](https://github.com/Trebonius91/EVB-QMDFF/wiki/dynamic) program. 
`pes ana_h3` defines the potential energy surface (PES) to use. In this case, it is the preimplemented analytical H3 surface. `ts_struc` reads in the name of the xyz file containing the transition state (TS) of the reaction. 
The number of RPMD beads is defined with `bead_number`, in this case, 8 beads are used. The time step `deltat` is given as 0.1 fs, which is quite short (since only light hydrogen atoms are present) and might be set to slightly larger values in order to make the calculation cheaper.
The keywords `print polymer 1.0` orders the program to print the xyz trajectory of one umbrella sampling trajectory at a certain value of the reaction coordinate &xi; to file. Trajectories are not printed by `calc_rate` by default since those are directly evaluated internally and would result in giant files, due to the huge amount of sampled structures. The &xi;=1 value is by default the TS dividing surface, therefore, structures resulting from the sampling trajectory with the bias potential located at the transition state (with respect to the reaction coordinate) are printed to the file. `tdump 1.0` results in one time frame written every 1 fs simulation time, e.g., every tenth structure in this case. 

Next comes the **NVT section**, where the thermodynamical ensemble is defined. 

    nvt {
      temp 300
      thermostat andersen
      andersen_step 80
    }

Currently, `calc_rate` can only do nonperiodic calculations with the NVT ensemble (assuming an infinite volume of vacuum around the reactive system). The desired temperature `temp 300` is given as well as the Andersen thermostat it apply it (`thermostat andersen`). The probabilistic Andersen thermostat is usually a realiable choice for rate constant calculations of small systems. 

The **MECHA section** is of central importance, since the mechanism of the reaction to study is defined here. 

    mecha {
      type bimolec
      educt1 1 2
      educt2 3
      r_inf 16
      bond_form 2-3
      bond_break 1-2
      n_paths 2
    }

All following settings depend on the keyword `type`, which selects one of the reaction types predefined by `calc_rate`. Please inform me if you want to calculate a reaction which is currently not covered by the list of types! In this case, a simple hydrogen exchange shall be studied, which is covered by the `bimolec` type. A bimolecular reaction starts with two separated reactants. Those must be defined here by the indices of the atoms belonging to them. In this case, the initial H2 molecule contains atoms 1 and 2 (`educt1 1 2`), and the single hydrogen atom attacking is number three (`educt2 3`).
The asymptotic starting point of the reaction is defined as both reactants being infinitely separated. In reality, a distance should be chosen where the interaction between the reactants can be neglected (but also not too large, since the complete reaction path must be covered with neighbored umbrella samplings; building a longer path raises the needed number of samplings). Usually, 10 to 20 Angstroms are a good choice, 16 in this case: `r_inf 16`.
The type `bimolec` requires one bond to form and one to break. Those are defined by the `bond_form` and `bond_break` keywords, after which each bond is described by the indices of the involved atoms, connected with a minus sign: `bond_form 2-3`.
Finally, the symmetry of the reaction, i.e., the number of equivalent reaction paths, must be given with `n_paths`. In the case of H+H2, the hydrogen atom can attack both atoms of the hydrogen molecule, therefore leading to a twofold symmetry (`n_paths 2`). This number does not affect the cost of the overall rate constant calculation, since it is only a multiplicative constant in the final rate constant formula.

The **UMBRELLA section** defines all settings of the first and second part in the `calc_rate` procedure, i.e., the generation of starting structures and the umbrella equilibrations/samplings. 

    umbrella {
      bias 0.05 
      bonds -0.05  1.05
      dist  0.01
      gen_steps 10000
      equi_steps 10000
      sample_steps 20000
      sample_trajs 10
    }

A sensitive parameter is the strength of the umbrella force constant (`bias 0.05`). Its value in atomic units is multiplied by the temperature of the current simulation. If the force constant is too weak, windows on regions of the PES with large slopes will be sampled insufficiently. The program will detect this and throw error messages: `ERROR! The actual xi value [number] of the structure is too much away from the ideal value [number]!` The calculation will not terminate at this point but try to start a new trajectory. Only if the maximum number of allowed errors during the current `calc_rate` calculation (1000 as default) is reached, the program is terminated. If the force constant is too strong, where will be gaps between the distributions resulting from single samplings and the PMF curve will look noisy (if the value is absurdly large, the whole system might break during the dynamics, resulting in errors as well).
Values between `0.02` and `0.1` usually prooved to be reasonable.

