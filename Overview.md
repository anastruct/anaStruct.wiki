This page is intended to give an consice enumeration of the public methods of the FEM package. With this package 2D framework and trus problems can be solved. The problems are computed with the finite element method for slender beams. Deformations are determined only due to bending moment. Shear deformation is not taken into account. With slender beams shear deformation can be neglected. The results are linear elastic results. 

To start a calculation create a new object from the SystemElements class:

```python
import StructuralEngineering.FEM.system as se
system = se.SystemElements()
```