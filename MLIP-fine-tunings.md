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

    max_error    1000
    rpmd_en_tol  4000.0000000
    print_gen 625
    print_train mace
