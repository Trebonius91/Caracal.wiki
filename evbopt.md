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

Folder: 