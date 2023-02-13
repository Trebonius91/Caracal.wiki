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
