## Introduction

**calc_rate** calculates the rate constant (k(T)) of an elementary reaction via combined umbrella sampling and recrossing trajectory calculations. This can be done for a variety of different reaction types, which are represented via collective variables during the biased samplings. Different number of RPMD beads can be used.
All calculations can be done with all potential energy surfaces available in the program package.
Since this program is so far the most complex one within the EVB-QMDFF program package, several examples treating numerous different reactions and situations will be covered with a large amount of detail.

## Example 1: H+H_2 on an analytical PES

Folder: [calc_rate/h+h2](https://github.com/Trebonius91/EVB-QMDFF/tree/main/examples/calc_rate/h+h2)

The first example is the simplest one to think of: The bimolecular H+H2 exchange reaction. 
Within EVB-QMDFF, a number of analytical potential energy surfaces were added as benchmark cases for general tests or comparisons. One of those is the H+H2 surface by Truhlar and Horowitz ([link](https://aip.scitation.org/doi/abs/10.1063/1.436019)). 
