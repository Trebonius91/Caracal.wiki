**COUPLING [identifier]**

For a given EVB coupling method (dE-EVB or dQ-EVB, see keyword [pes](https://github.com/Trebonius91/Caracal/wiki/pes)), this keyword gives the exact mathematical structure of the coupling term to be used.

For dE-EVB, the following terms are available:

* `1g`, functional expression: a\*exp(-b\*deltaE^2)
* `2g`, functional expression: a\*exp(-b\*deltaE^2)+c\*exp(-d\*(deltaE+m)^2)
* `3g`, functional expression: a\*exp(-b\*deltaE^2)+c\*exp(-d\*(deltaE+m)^2)+d\*exp(-f\*(deltaE+n)^2)
* `sp`, functional expression: a\*exp(-b*deltaE^2)+c\*deltaE\*exp(-d\*deltaE^2)
* `sd`, functional expression: a\*exp(-b\*deltaE^2)+c\*deltaE^2\*exp(-d\*deltaE^2)
* `sd2`, functional expression: a\*exp(-b\*deltaE^2)+c\*deltaE^2\*exp(-d\*deltaE^2)+e\*deltaE^2\*exp(-f\*deltaE^2)
* `sp2d`, functional expression: a\*exp(-b\*deltaE^2)+c\*deltaE\*exp(-d\*deltaE^2)+e\*deltaE*exp(-f\*deltaE^2)+g\*deltaE^2\*exp(-h\*deltaE^2)
* `sp2d3`, functional expression: a\*exp(-b\*deltaE^2)+c\*deltaE\*exp(-d\*deltaE^2)+e\*deltaE\*exp(-f\*deltaE^2)+g\*deltaE^2\*exp(-h\*deltaE^2)+i\*deltaE^2\*exp(-j\*deltaE^2)+k\*deltaE^2\*exp(-l\*deltaE^2)