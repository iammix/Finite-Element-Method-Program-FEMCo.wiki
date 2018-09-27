Welcome to the Finite Element Method Program FEMCo wiki.
# Features that FEMCo use:
***
## For elements:
1. 2D quadratic isoparametric element 4-8 nodes
2. 3D isoparametric brick-type element 8-20 nodes.
## For Materials:
1. Constitutive relations for elastic material
### Flow of Defining Elastic Material:
* Hooke's Law: increment of stress due to increment of strain.
* Class of Computing 2D Elasticity Matrix _emat_
* Class of Computing 3D Elasticity 3D matrix _emat (6x6)_
