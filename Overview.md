This page is intended to give an consice enumeration of the public methods of the FEM package. With this package 2D framework and trus problems can be solved. 
The problems are computed with the finite element method for slender beams. Deformations are determined only due to bending moment. Shear deformation is not taken into account. With slender beams shear deformation can be neglected. The results are linear elastic results. 

To start a calculation create a new object from the SystemElements class:

```python
import StructuralEngineering.FEM.system as se
system = se.SystemElements()
```

# 1. Coordinate system
The positive axes of the system are shown underneath. These axis should be taken into account when inputting the coordinates of the structure. These axis also show the direction of the nummerical results.

![](images/overview/axis.PNG)

# 2. Elements
There can be added two types of beams to the structure.
* A normal element:
    * This element has fixed nodes and can transfer:
        * normal force
        * shear force
        * bending moment
* A truss element:
    * This element has hinged nodes and can transfer:
        * normal force

```python
# Add a normal element to the structure.
system.add_element(location_list=[[0, 0], [3, -4]], EA=5000, EI=8000)
# Add a truss element to the structure
system.add_truss_element(location_list=[[0, 0], [0, -5]], EA=5000)
```

### Parameters
* __location_list:__ A list containing tuples with the coordinates of node 1 and node 2 of the element.
* __EA:__ Integer or float value of the Young's modulus * Area
* __EI:__ Integer or float value of the Young's modulus * Moment of Inertia
* __hinge:__ Integer. Default value is None. Optional values hinge=1 or hinge=2. This will result in an hinged node at the given node id.

# 3. Node and Element ID's
The ID's of the elements and the nodes are automatically generated. The first ID starts at 1. After adding all the elements to system, a visual result can be displayed.
```python
system.show_structure()
```

# 4. Supports
Supports are added to the nodes.
Type of supports:
* fixed:
    * Fixates translation in x- and z-direction and fixates rotation in y-direction.
* hinged:
    * Fixates translation in x- and z-direction.
* roll:
    * Fixates translation in x- or z-direction.
* spring
    * Adds a spring in one directions. Translation and/ or rotation in the other directions is fixed.

```python
system.add_support_fixed(nodeID=1)
system.add_support_hinged(nodeID=1)
system.add_support_roll(nodeID=1, direction=1)
system.add_support_spring(nodeID=4, translation=3, K=4000)
```

### Parameters
* __nodeID:__ Integer value representing the ID of the node
* __translation:__ Integer value representing the axis of the spring:
    * 1: x-axis
    * 2: z-axis
    * 3: y-axis
* __direction:__ Integer representing the direction that is fixed:
    * 1: x-axis
    * 2: z-axis

# 5. Loads
Three types of loads can be added. Point loads at the nodes, q-loads at the elements and torque/moment loads at the nodes. 
A point load and a torque load can't be added in the middle of an element, just add another node!

```python
system.point_load(Fx=10, nodeID=2)
system.moment_load(Ty=10, nodeID=3)
system.q_load(q=10, elementID=2)
```

### Parameters
* __Fx:__ Numerical value representing the force in the direction of the x-axis. For the opposite direction, use the minus sign.
* __Fz:__ Numerical value representing the force in the direction of the z-axis. 
* __nodeID:__ Integer value representing the ID of the node.
* __elementID:__ Integer value representing the ID of the element.
* __q:__ Numerical value representing the magnitude of the q-load.



# 6. Results
Before the results can be requested, the system matrix must be solved.

```python
system.solve()
```

A plot of the element forces can be requested with the following methods:

```python
system.show_reaction_force()
system.show_normal_force()
system.show_shear_force()
system.show_bending_moment()
```

A plot of the displacements due to bending and extension is requested by:
```python
system.show_displacement()
```

## Numerical results
Numerical results can be requested for nodes.

```python
system.get_node_results(nodeID=2)
```

### Parameters
* __nodeID:__ Integer value representing the ID of the node.

### Return value
The method _get_node_results()_ returns a tuple if _nodeID_ represents a node's ID:
* __returns:__ (  
nodeID,  
Fx,  
Fz,  
Ty,  
ux,  
uz,  
phi_y  
)  
  
* __Fx:__ Float value of the force in the direction of the x-axis.
* __Fz:__ Float value of the force in the direction of the z-axis.  
* __Ty:__ Float value of the moment in the direction of the y-axis.  
* __ux:__ Float value of the displacement in the direction of the x-axis.  
* __uz:__ Float value of the displacement in the direction of the z-axis.  
* __phi_y:__ Float value of the rotation in the direction of the y-axis.  

If the given value of _nodeID == 0_ the method returns a list containing tuples as described above, representing all nodes.




