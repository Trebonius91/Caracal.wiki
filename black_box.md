## Introduction

**black_box** calculates a reaction rate constant of a reaction, where only the optimized reaction path is needed as initial input. All other steps -- calculating QM reference data with Gaussian or orca, setting up a TREQ potential energy surface and running umbrella sampling and recrossing calculations on the generated surface -- are done automatically: like in a black_box.

The program is able to determine the class of reaction mechanism from the given reaction path, and sets up the collective variables for the biased samplings in the next steps using this information. Further, two qualities of reference methods can be combined within the TREQ method, such that the path energies can be recalculated with a more expensive method like DLPNO-CCSD(T).

In order to get a reasonable accessment of the expectable accuracy and error of the results, several independent rate constant calculations are usually being done and their results are averaged (calculating their variance as well). Further, if rate constant calculations are ordered to be made at different temperatures, Arrhenius parameters can be fitted and the degree of Arrhenius behavior can be determined (linear correlation).

The whole automated procedure might require a significant amount of calculation time for medium size systems (more than 6-8 atoms): Due to the exponential dependence of k(T) values on barrier heights, QM methods of high quality should be used (hybrid functionals or MP2 with TZ basis, ideally also energy corrections with, e.g., DPLNO-CCSD(T)). With them, the reference calculations are tedious, further, many rate constant calculations are needed if Arrhenius parameters shall be calculated from averaged k(T) values at different temperatures.

Therefore, only small systems are presented as examples, where the calculations can be completed after 2-3 hours on a usual desktop PC.
Larger systems, however, were also calculated with that method and gave good results (which will be published in the future).

 
