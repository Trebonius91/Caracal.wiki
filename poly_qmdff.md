
## Introduction

This program can be used to set up force field descriptions of liquid or gaseous mixtures of one or several different molecular species.
The user must provide the QMDFF files of the different molecules (monomers). 
No keyfile is needed, the program works fully interactive.

List of examples:
* **1: Ethanol** (QMDFF for liquid ethanol from an ethanol molecule): [poly_qmdff/ethanol](https://github.com/Trebonius91/CARACAL/wiki/poly_qmdff#example-1-ethanol)
* **2: [EMIM][OTf]** (QMDFF for an ionic liquid from ions): [poly_qmdff/emim_otf](https://github.com/Trebonius91/CARACAL/wiki/dynamic#example-2-hh2-with-external-program)


## Example 1: Ethanol

Folder: [poly_qmdff/ethanol](https://github.com/Trebonius91/EVB-QMDFF/tree/main/examples/poly_qmdff/ethanol)

The only input file needed is the QMDFF of an ethanol molecule: `ethanol.qmdff`.
The polymerization is started by simply invoking:

    poly_qmdff.x

Then, a dialogue starts:

    Welcome to the program POLY_QMDFF.X!
    Here you can build up QMDFF of multi-molecule systems    
    by copying QMDFFs of different single molecules!
 
    How many different molecules (and their QMDFFs) are present?: 1
    Prefix of the first QMDFF (name.qmdff must be in this folder!): ethanol
    Give the size of the box! (number of mols per dimension): 5
    Give the distance between two mols. in the grid (def: 2 A): 2

    The system will contain the following randomly placed molecules:
    125 units from ethanol.qmdff                                     

    The molecular configuration of the system was written to 'box.xyz'...

    The size of the box (for periodic calculations) is      26.5699 Angstroms.

    The new QMDFF was generated successfully! It is named 'box.qmdff'

    The calculation needed a time of       0.012 seconds.

Here, the number of different molecules must be given first (`1`), then, the prefix of the available QMDFF file (`ethanol`).
After this, the setup of the periodic system is defined. Currently, only cubic crystalline cells can be setup. _The shape of the cell has of course no influence on the performance of the new polymerized QMDFF, since noncovalent interactions are defined independently of the minimum structure given in the QMDFF!_

Here, `5` ethanol molecules are placed per dimension, resulting in a total number of 125 molecules.
The minimum distance between the units is `2 Angstroms` (considering the maximum elongation of the molecule in the three coordinate directions).

Two output files are generated: `box.qmdff` and `box.xyz`.
 
In the following, a single ethanol molecule (the QMDFF reference local minimum) and the generated `box.xyz` structure are shown:


<img src="https://github.com/Trebonius91/EVB-QMDFF/blob/main/manual/figures/ethanol_mol.png" alt="drawing" width="350"/>

<img src="https://github.com/Trebonius91/EVB-QMDFF/blob/main/manual/figures/box_ethanol.png" alt="drawing" width="550"/>


## Example 2: [EMIM][OTf]

Folder: [poly_qmdff/emim_otf](https://github.com/Trebonius91/EVB-QMDFF/tree/main/examples/poly_qmdff/emim_otf)