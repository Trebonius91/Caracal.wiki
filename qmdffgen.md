## qmdffgen

### Introduction

**qmdffgen** uses the output of an QM calculation for a molecule to generate a QMDFF for it.
This QMDFF is able to simulate the full configurational landscape of this molecule and further 
to describe bond breakings correctly.
A QMDFF needs a predefine set of information provided by the QM program:

* Optimized geometry
* Wiberg-Mayer bond orders
* Hirshfeld charges 
* Hessian matrix

Provided the correct settings, all those can be obtained from a single QM calculation (see below).
After doing the QM calculation, qmdffgen can be invoked:

    qmdffgen.x

The program is interative and asks you for the Software used for the reference calculation
(currently available: orca, Gaussian, Turbomole and CP2K), the number of QMDFFs to generate 
(one to three), and the prefix of the QM input files (name without file ending).
Then, the QMDFF is generated in a black-box procedure and directly usable for other calculations!

### Example 1: Octane with Orca

Folder: [qmdff/octane_orca](https://github.com/Trebonius91/EVB-QMDFF/tree/main/examples/qmdffgen/octane_orca)

The input as well as the output of the QM reference calculation with orca is placed here.
Basically, the keywords for the reference calculation with orca are always the same.
Open the file `octane.inp*:


    ! PBE0 D3 def2-SVP opt freq
    * xyz 0 1
    C         -8.36972        0.54078       -0.36595
    C         -6.84957        0.56234       -0.35222
    ...
    H         -0.30022        5.11409        2.54651
    H         -0.26113        4.29744        0.97442
    *
    %output
            Print[ P_Hirshfeld ] 1
    end

A geometry optimization of the octane molecule was done with the `PBE0` DFT functional
(with Grimme D3 dispersion correction) and the cheap `def2-SVP` basis set.
For useful output, a geometry optimization `opt` followed by a frequency calculation 
`freq` need to be done, further, the section


    %output
            Print[ P_Hirshfeld ] 1
    end

must be added for the calculation of Hirshfeld charges.
The `qmdffgen` program needs the `octane.hess` and `octane.out` files as reference. 

Since these are present, simply type 

    qmdffgen.x

and give the respective commands during the interactive input.
Then, the QMDFF `octane.qmdff` will be generated.

During the calculation, the central quality parameters are printed into the terminal:


    Zero point vibr. energy comparison (FF/true, kcal)  :     150.432     154.650
    Mean absolute deviation (MAD) of frequencies (cm-1) :      54.560


The MAD value in particular is a good indicator of the QMDFF-quality. It is calculated by 
performing frequency calculations for the QM reference and the QMDFF hessian and comparing 
them. Good QMDFFs achieve values between 20 and 50, if the value is above 100, something 
might went wrong during the QM reference calculation or the optimization.
If the error cannot be located, please let me know.
The QMDFF was written into `octane.qmdff`. This file is the entry-point for 
all the other programs included into EVB-QMDFF.

A number of additional output files was produced during the QMDFF optimization.
these are:


* `octane_qmdff.log`: Detailed information about the QMDFF generation (QMDFF internal
  coordinates, fragments, Levenberg-Marquardt fit of the force constants and QMDFF quality).
  See the  [QMDFF paper](https://pubs.acs.org/doi/abs/10.1021/ct500573f) for more details about the whole procedure.
* `octane_molden.out`: This file can be opened with the `molden` molecule 
      viewer in order to visualize the normal modes of the different frequencies of the 
      QMDFF hessian.
* `coord_def.inp`: List of internal coordinates used to construct the QMDFF (bonds, 
      angles, dihedrals) in the formate also used for several other programs inside QMDFF
      (**irc**, **rpmd**, ...).
* `coord_analysis.dat`: Values of all internal coordinates, of the Wilson matrix for 
      transformation of cartesian gradients into intenal coordinates and the Wilson matrix 
      derivative for the transformation of cartesian Hessians into internal coordinates. 
      These matrices are used for setup of the DG-EVB coupling term in **evbopt**.

