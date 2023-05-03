**max_step [number]** _(optional)_

_default: 100_

Maximum number of single steps within a local Levenberg-Marquardt optimization for EVB coupling terms.
Usually, the default value of 100 should work. It too many steps are needed, the optimization is canceled and the last point is given as result of the local optimization.

Needs to be part of the `opt_settings` section.