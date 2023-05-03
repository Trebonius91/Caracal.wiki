**points_ref [filename]** _(optional)_

For DG-EVB or TREQ, specify the file from which energy, gradient and Hessian information for a relevant set of structures shall be read in.
If this keyword is not given, the reference data will be read in from `grad_hess.dat`.

The file must have the following structure:

    NPOINTS [number of reference points]

    NATOM  [number of atoms in the system]
  
    *POINT  1

    ENERGY   -132.2972840000

    GEOMETRY
      -0.2328984E+01  -0.1922438E+00   0.1650611E-01  -0.2575031E+01   0.1623349E+01
      ...
       0.2318128E+01   0.1771029E+01   0.4820641E+00
    END

    GRADIENT
       0.8510806E-03   0.5751916E-04  -0.2021422E-03   0.1926967E-04   0.1199643E-04
       ...
       0.4408791E-04  -0.2731592E-04   0.8097041E-04
    END

    HESSIAN
       0.4277712E-01  -0.6056440E-01  -0.1018517E-01  -0.1844696E-01   0.6595815E-01
       0.9147366E-02  -0.2552212E-01  -0.4908285E-02  -0.6961397E-02  -0.1059507E-02
       ... 
      -0.6332503E-02   0.1908895E-01   0.1185107E+00   0.8854112E-01
    END

For a given set of points and obtained QM reference data, this file can be generated with the program `gen_dg_ref`, included into the [scripts folder](https://github.com/Trebonius91/Caracal/tree/main/scripts).
The utility script is a Fortran90 program, which must be compiled by 

    gfortran -o gen_grad_hess gen_grad_hess.f90
    
The initial process of calculating the QM reference data for a number of points along a given reaction path (or arbitrary collection of structures) can be automatized with the `dg_evb_ref.sh` script.
There, a trajectory file `struc.xyz` is needed as well a list of structure numbers in the file `struc_num.txt` and a file with the header for the QM calculations: `orca.inp` for Orca, `gauss.com` for Gaussian or `run.inp` for CP2K.
