**calc_frag**

If a frequency calculation with `explore` shall only be done for a part of a given structure. The normal mode analysis will be done only for that part as well, all other atoms are fixed. 
The collection of atoms that shall be included into the calculation needs to be listed in the file `fragment.inp`. This file contains one atom index per line.

Needs to be part of the `freq` section.