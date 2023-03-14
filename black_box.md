## Introduction

**black_box** calculates a reaction rate constant of a reaction, where only the optimized reaction path is needed as initial input. All other steps -- calculating QM reference data with Gaussian or orca, setting up a TREQ potential energy surface and running umbrella sampling and recrossing calculations on the generated surface -- are done automatically: like in a black_box.

The program is able to determine the class of reaction mechanism from the given reaction path, and sets up the collective variables for the biased samplings in the next steps using this information. Further, two qualities of reference methods can be combined within the TREQ method, such that the path energies can be recalculated with a more expensive method like DLPNO-CCSD(T).

In order to get a reasonable accessment of the expectable accuracy and error of the results, several independent rate constant calculations are usually being done and their results are averaged (calculating their variance as well). Further, Arrhenius parameters can be fitted and the degree of Arrhenius behavior can be determined by combining ensembles of rate constant calculations at different temperatures.