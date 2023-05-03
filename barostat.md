**barostat [identifier]**

For NPT simulations with `dynamic` set the algorithm how the pressure shall be applied to the periodic system.
The current choices are:

* `nose-hoover`: Sets the Nose-Hoover chain barostat, the damping of the external variable might be changed with ([baro_damp](https://github.com/Trebonius91/Caracal/wiki/baro_damp)).
* `Berendsen`: Sets the simple Berendsen barostat.

Needs to be part of the `npt` section.