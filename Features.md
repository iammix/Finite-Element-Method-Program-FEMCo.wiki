Welcome to the Finite Element Method Program FEMCo wiki.
# Features that FEMCo use:
***
## For elements:
1. 2D quadratic isoparametric element 4-8 nodes
2. 3D isoparametric brick-type element 8-20 nodes.
## For Materials:
1. Constitutive relations for elastic material
#### Flow of Defining Elastic Material:
* Hooke's Law: increment of stress due to increment of strain.
* Class of Computing 2D Elasticity Matrix _emat [4x4]_
* Class of Computing 3D Elasticity 3D matrix _emat [6x6]_
2.Constitutive relations for elastoplastic material
#### Flow of Defining Elastoplastic Material:
* Elastic stress increment _dsig_ due to _deps_
* Equivalent plastic strain
* Elastic Point
* Elastoplastic Point
* Number of subincrements (nsub=1 for Midpoint method)
* Compute Elastic-Plastic increment by tangent method/Update stresses _sig_ and equivalent plastic strain _epi_
* Defining Yield Function/Compute the Derivatives of yield function
* Use Midpoint Method for Integration of Constitutive relations for the von Mises hardening Model Material
* Compute Elastoplastic Stress increment by midpoint method/Update Stress _sig_ and equivalent plastic strain _epi_
## For Model Loads 
1. Element FaceLoad Workflow:
* Rearrange face load to _faceNodes[] and ForcesAtNodes[]_ according to order in element faces
## For Solver:
1. Use LDU Symmetric Solver:
* Upper symmetric part of the global stiffness matrix is stored by columns of variable height/Creates a profile of storage.
* Calculate the profile of the Global System Matrix
* Transform hypercolumn lengths to column addresses
* Assemble Element Matrix to the Global Stiffness Matrix
* Use LDU Decomposition for Symmetric Matrix/UtDU decomposition
2. Use PCG Solver:
* Preconditioned conjugate gradient (PCG) solver in Sparse-Row Format
* Set Sparse-Row Structure for Storage of nonzero Coefficients of the Global Stiffness Matrix
* Transform to Degrees of Freedom