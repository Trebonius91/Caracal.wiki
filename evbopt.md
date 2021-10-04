## Introduction

This program generates and optimizes the parameters of EVB coupling terms.
The coupling smoothly connects two QMDFFs, therefore these need to be present (generated with
**qmdffgen**) when an EVB coupling term is optimized.
In addition, some reference data describing the reaction must be present, serving as the 
training set for the optimization routine. The xyz-coordinates of the structures and the 
respective reference energies in a linewise format must be present.
Usually, a reaction path, generated from a NEB or IRC calculation, would be used for this.
For the RP-EVB and the related TREQ method, a reaction path is mandatory.

## dE-EVB

Folder: [evbopt/dE-EVB](https://github.com/Trebonius91/EVB-QMDFF/tree/main/examples/evbopt/dE-EVB)

The simplest EVB coupling version is the energy-gap (dE)-EVB coupling.
Here, the off-diagonal coupling term depends only on the energetic distances of both
QMDFFs at the current coordinates 
<img src="https://render.githubusercontent.com/render/math?math=C(\Delta E)">
.
A bunch of different functions depending on <img src="https://render.githubusercontent.com/render/math?math=Delta E"> can be used, the easiest are
the constant coupling <img src="https://render.githubusercontent.com/render/math?math=C = a"> with no $\Delta E$-dependence at all and the `1g` 
coupling <img src="https://render.githubusercontent.com/render/math?math=C(\Delta E)=a \exp\left(-b (\Delta E)^2\right)"> with a Gaussian shape.
\begin{equation} frac{1}{2} \end{equation}
![\large x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}](https://latex.codecogs.com/svg.latex?\large&space;x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}) 

The main input file is the \texttt{evbopt\_de\_1g.key} file, where all essentially all
control parameters are listed:

<img src="https://render.githubusercontent.com/render/math?math=e^{i \pi} = -1">

<img src="https://render.githubusercontent.com/render/math?math=\Huge \begin{align*} x& = 1\\x+y&=2 \\ P&= \begin{bmatrix}p_1\\p_2 \end{bmatrix} \end{align*}">
