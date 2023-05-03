**PES [word]**

Specifices the used potential energy surface. Central keyword for all calculations!

Possible options are:

* `de_evb`: The simple energy-gap dependent dE-coupling is used, two QMDFFFs are coupled.
* `dq_evb`: The coordinate-dependent dQ-coupling is used, two QMDFFs are coupled.
* `dg_evb`: The distributed Gaussian EVB is used, two QMDFFs are coupled.
* `treq`: The transition-region-corrected (TRC) reaction-path (RP) EVB-QMDFF (TREQ) nethod is used, two QMDFFs are connected along a parameterized reaction path.
* `water_spc`: The simple point charge (SPC) water model is used.
* `orca`: A call to the orca QM package is used.
* `external`: Your own PES routine can be coupled to Caracal, it must be callable as a script or program.
* `ana_h3`: H+H2 PES by Truhlar and Horowitz is used ([https://doi.org/10.1063/1.436019](https://doi.org/10.1063/1.436019)).
* `ana_brh2`: HBr+H PES by Clary is used ([https://doi.org/10.1016/0301-0104(82)87011-0](https://doi.org/10.1016/0301-0104(82)87011-0))
