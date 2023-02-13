## Introduction

**calc_rate** calculates the rate constant (k(T)) of an elementary reaction via combined umbrella sampling and recrossing trajectory calculations. This can be done for a variety of different reaction types, which are represented via collective variables during the biased samplings. Different number of RPMD beads can be used.
All calculations can be done with all potential energy surfaces available in the program package.
Since this program is so far the most complex one within the EVB-QMDFF program package, several examples treating numerous different reactions and situations will be covered with a large amount of detail.

A rate constant calculation with calc_rate consists of five steps:
1. Generation of initial structures for the umbrella sampling. The system is sampled successively along the predefined reaction path and structures with the &Xi of the current segment are stored. All this is done classically, i.e., with one RPMD bead.
2. Equilibration and sampling on all segments of the reaction path. Bias potentials are located on the current &Xi values of the reaction coordinate, for each value, an ensemble of combined equilibration/sampling trajectories are calculated. This step is the most time-consuming one.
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