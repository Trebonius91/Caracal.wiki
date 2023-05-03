**coul_cutoff [value]** _(optional)_

_default: half of smallest box dimension_

Sets the cutoff length for Coulomb interactions, in Angstrom. Currently, only the Zahn smooth cutoff method is implemented for periodic calculations ([coulomb](https://github.com/Trebonius91/Caracal/wiki/coulomb)), therefore, a cutoff must be set for them as well.

Needs to be part of the `nvt` or `npt` sections. 