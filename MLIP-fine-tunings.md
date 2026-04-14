This page contains a tutorial on how to perform a self-consistent biased fine-tuning with MACE for a reference potential energy surface with Caracal.
In this example, a MACE MLIP will be fine-tuned on the fly for the intermolecular proton transfer in malonaldehyde. It is a benchmark example, where not an _ab initio_ method is learned, but the analytical PES for the system by 

All relevant input files for the treated example system can also be found on a [Zenodo archive](https://zenodo.org/records/19541386).

## A. Perform MACE foundation model calculations

First, the umbrella structure generation phase needs to be sampled by the selected MACE foundation model to obtain a representative set of structures along the reaction path.
For this, a usual calc_rate.x keyfile can be used:

    pes mace

    mace {
      mlip_file mace-mp-0b3-medium.model
      coord_file ts.xyz
      device gpu
    }

    ts_struc ts.xyz

    rpmd_beads 4
    deltat 0.2
    tdump 10
    nvt {
      temp 500
      thermostat andersen
      andersen_step 80
    }

    mecha {
      type rearrange
      reactant1  1 2 3 4 5 6 7 8 9
      bond_form 3-7
      bond_break 5-7
      dist_inf 10
      reactants_struc reactant.xyz
      n_paths 1
    }
   
    umbrella {
      bias 0.015
      bonds -0.10  1.30
      dist 0.02
      gen_steps 10000
      equi_steps 2000
      sample_steps 5000
      sample_trajs 20   
    }
   
    pmf {
      xi_range -0.08  1.28
      bins 5000
      method integration
      minloc pmf_min
    }

    recross {
      equi_steps 4000
      child_total 4260
      child_interval 1000
      child_perpoint 142
      child_steps 1000
      recross_nocheck
      recross_mpi
    }

    print_gen 625
    print_train mace

With the keyword `print_gen 625` it is ordered that only the umbrella structure equilibration along the reaction path with one RPMD bead is done and each 625th structure is printed out. This counter starts again for each single umbrella trajectory. In this case, 100000 MD steps are done per umbrella structure generation trajectory (`gen_steps 10000`) and thus 16 frames are written per trajectory, which equals to 1136 structures in total (71 umbrella windows between -0.10 and 1.30). The keyword `print_train mace` ordered the print to be done in the MACE training set format, which is a usual xyz trajectory with more information at the right side. The shown input file does the MD samplings at 500 K. If a MLIP with the ability to describe the system at various different temperatures shall be optimized, the calculation should be redone at a couple of different temperatures.
The selected MD frames are then written to `traj_gen.xyz`.

For unimolecular reactions like the H exchange in malonaldehyde, it is important to also include information about recrossing trajectories to the training set. For this, the same input file as above can be used, now only with a different `recross` section:

     ...
     recross {
       equi_steps 4000
       child_total 50
       child_interval 1000
       child_perpoint 10
       child_steps 1000
       manual_pos 1.0
       recross_nocheck
       recross_mpi
     }

     print_cross 50
     print_train mace

With these keywords, only the umbrella structure generation phase and the recrossing calculation is done, skipping the actual umbrella samplings. The location of the TS dividing surface, usually determined by the umbrella samplings, must therefore be set manually (`manual_pos 1.0`), usually 1.0, i.e., the potential energy TS, should be good enough, since we are not interested in the exact transmission coefficient but only in sufficient samplings on both side of the TS well.
The number of written structures is determined with the `print_cross` keyword, here is each 50th frame of the recrossing trajectories written out, which corresponds to 1000 structures (20 frames per trajectory, 50 trajectories in total). For the 50 trajectories, I set `child_total 50` and `child_perpoint 10` such that 10 trajectories are started from another parent trajectory frame with 1000 MD steps distance to each other, respectively.
The selected MD frames are then written to `traj_cross.xyz`.

## B Recalculate energies and forces with reference method

For an efficient MACE fine-tuning, the energies of the isolated atoms should be given. For the analytical reference potential, this is not possible, I therefore just took the energies of the foundation model, calculated with the following python file:
 
     from ase.io import read
     from mace.calculators import MACECalculator

     model_file = "mace-mp-0b3-medium.model"

     calc = MACECalculator(model_path=model_file)

     atoms_list = read("atoms.xyz", index=":")  # read all frames

     for atom in atoms_list:
         energy = calc.get_potential_energy(atom)
         print(f"{energy:.6f} eV")

together with the structure file `atoms.xyz`:

     1
     H atom  
     H 0 0 0
     1
     C atom
     C 0 0 0
     1
     O atom
     O 0 0 0

For _ab initio_ calculations, you can just calculate the atomic energies with the reference method.
The energies then need to be placed of the header of the actual training set file, like:

     1
     Properties=species:S:1:pos:R:3:REF_forces:R:3 config_type=IsolatedAtom REF_energy=      -1.117340  pbc="F F F"
     H 0.0 0.0 0.0 0.0 0.0 0.0


Next, the training set itself needs to be calculated with the reference method. For this, combine all `traj_gen.xyz` and `traj_cross.xyz` files frames into a file named `trajectory.xyz` and write the following `egrad.key` file:

     pes ana_malon

     xyzstart trajectory.xyz

     job egrad

Just execute 

     explore.x egrad.key

and the energies and forces of the structures are written to files `energies.dat` and `gradients.dat`, respectively. 

To convert the results back into the MACE training set format, compile the Fortran program

