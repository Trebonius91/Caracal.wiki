EVB-QMDFF is a program package for molecular dynamics simulations.
It can both perform classical MD and ring polymer molecular dynamics (RPMD) on
potential energy surfaces built upon the quantum mechanically derived force field (QMDFF)
by \textsc{Grimme} and the empirical valence bond method by \textsc{Warshel} and others.

QMDFF is able to generate a fully-fledged potential energy description for an arbitrary
chemical system, leading to a reasonable description of the accessible energy
landscape as well as of bond breakings. With this ability, one can
e.g. simulate mechanochemical reaction with a single QMDFF.
Two or three QMDFF can be coupled via EVB in order to simulate arbitrary chemical elementary
reactions. Based on this simple idea, a list of EVB coupling methods, including
the newly-developed transition path corrected reaction path EVB-QMDFF (TREQ)
was implemented into the program package.
Based upon umbrella samplings of the reaction path, a protocol for black-box
calculations of chemical reaction rate constants was implemented, serving as a simple
and powerful tool for the calculation of those values.

A second branch is the simulation of liquid phases via QMDFF. It is possible to generate
a force field for a liquid of arbitrary composition from QMDFFs of the single components.
The targeted optimization of noncovalent QMDFF parameters is now possible as well,
leading to force fields of high quality for the liquid of interest, which can be sampled
via NVT or NpT dynamics classically or with RPMD.

EVB-QMDFF consists of a number of independent programs, serving to fulfill a number of

* **qmdffgen**: Generates a QMDFF from given output of a QM calculation 
containing the bond orders, 
   charges and frequencies of the reference structure.
* **evbopt**: Optimizes the parameters of a chosen EVB coupling term (dE, dQ or DG coupling) 
for a chemical reaction based on two QMDFFs (reactand and product) and reference energies of the reaction path.
* **egrad**: Calculates energies and gradients for a given trajectory of structures
     with one of the given PES descriptions.
* **evb_qmdff**: Performs geometry optimizations, gradient and frequency calculations of 
   chemical systems with one of the given PES descriptions.
* **irc**: Optimizes the transition state and, starting from it, a reaction path with the
     IRC method.
* **dynamic**: Molecular dynamics simulations, both classical and RPMD, on QMDFF
    and EVB-QMDFF potential energy surfaces. Forces can be applied on different collective
    variables, for sampling of certain chemical processes.
* **rpmd**: Calculation of chemical reaction rate constants based on RPMD on EVB-QMDFF
     potential energy surfaces.
* **evb_kt_driver**: With a reaction path as input, reference calculations, PES setup
     with TREQ and RPMD samplings are done in black-box fashion, resulting in temperature-dependent
     reaction rate constants and Arrhenius parameters.
* **mult_qmdff**: The QMDFF of a solvent box is built from given QMDFFs of single
     solvent molecules.
* **qmdffopt**: After automatic builtup of a suited trainset, 
     noncovalent QMDFF parameters can
     be optimized for better solvent properties.

