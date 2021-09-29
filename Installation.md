EVB-QMDFF consists of pure Fortran code and thus is quite easy to install.

## Prerequisites

All you need is:


* A Fortran compiler (`gfortran` or `ifort`)
*  `BLAS` and `LAPACK` linear algebra libraries
*  `FFTW3` Fourier transform libraries 
*  Some of the programs (**evbopt** and **rpmd**) can be run in parallel using MPI. 
 If you want to compile and run them in parallel, MPI must be installed.


## Settings

After downloading EVB-QMDFF, go into the `EVB-QMDFF` main folder and open 
the `Makefile` located there.
In its header, the Fortran compilers (GNU or Intel) can be chosen:

    \#  Fortran compiler for serial version:
    FC = gfortran  \# GNU Fortran   
    \# FC = ifort   \# Intel Fortran compiler 
    \#  Fortran compiler for MPI version   
    \# FC = mpif90  \# GNU Fortran
    \# FC = mpifort \# Intel Fortran compiler

