## Example 2: Truss framework

![](https://github.com/ritchie46/structural_engineering/blob/wiki/wiki/example_2.PNG?raw=true)

```python
# if using ipython notebook
%matplotlib inline

import StructuralEngineering.FEM.system as se

# Create a new system object.
system = se.SystemElements()

# Add beams to the system. Positive z-axis is down, positive x-axis is the right.
system.add_truss_element(location_list=[[0, 0], [0, -5]], EA=5000)
system.add_truss_element(location_list=[[0, -5], [5, -5]], EA=5000)
system.add_truss_element(location_list=[[5, -5], [5, 0]], EA=5000)
system.add_truss_element(location_list=[[0, 0], [5, -5]], EA=5000 * math.sqrt(2))

# get a visual of the element ID's and the node ID's
system.show_structure()
```
![](https://github.com/ritchie46/structural_engineering/blob/wiki/wiki/structure_2.png?raw=true)

```python
# add hinged supports at node ID 1 and node ID 2
system.add_support_hinged(nodeID=1)
system.add_support_hinged(nodeID=4)

# add point load at node ID 2
system.point_load(Fx=10, nodeID=2)

# show the structure
system.show_structure()
```
![](https://github.com/ritchie46/structural_engineering/blob/wiki/wiki/structure_wi_supp_2.png?raw=true)

```python
# solve
system.solve()


# show the reaction forces
system.show_reaction_force()
```
![](images/example_2/reaction_2.png)


```python
# show the normal force
system.show_normal_force()
```
![](https://github.com/ritchie46/structural_engineering/blob/wiki/wiki/normal2.png?raw=true)

```python
system.show_displacement()
```
![](wiki/images/example_2/displacement_2.png)