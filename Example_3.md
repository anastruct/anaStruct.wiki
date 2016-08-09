![](https://github.com/ritchie46/structural_engineering/blob/wiki/wiki/example_3/example_3.PNG?raw=true)
```python
# if using ipython notebook
%matplotlib inline

import StructuralEngineering.FEM.system as se

# Create a new system object.
system = se.SystemElements()

# Add beams to the system. Positive z-axis is down, positive x-axis is the right.
system.add_element(location_list=[[0, 0], [0, -5]], EA=15000, EI=5000)
system.add_element(location_list=[[0, -5], [5, -5]], EA=15000, EI=5000)
system.add_element(location_list=[[5, -5], [5, 0]], EA=15000, EI=5000)

# Add supports.
system.add_support_fixed(nodeID=1)
# Add a rotational spring at node 4.
system.add_support_spring(nodeID=4, translation=3, K=4000)

# Add loads.
system.point_load(Fx=30, nodeID=2)
system.q_load(q=10, elementID=2)

system.show_structure()
system.solve()
```
![](https://github.com/ritchie46/structural_engineering/blob/wiki/wiki/example_3/structure_3.png?raw=true)



```python
system.show_reaction_force()
```
![](images/example_3/reaction_3.png)



```python
system.show_normal_force()
```
![](https://github.com/ritchie46/structural_engineering/blob/wiki/wiki/example_3/normal_3.png?raw=true)


```python
system.show_shear_force()
```
![](https://github.com/ritchie46/structural_engineering/blob/wiki/wiki/example_3/shear_3.png?raw=true)


```python
system.show_bending_moment()
```
![](https://github.com/ritchie46/structural_engineering/blob/wiki/wiki/example_3/moment_3.png?raw=true)

```python
system.show_displacement()
```
![](wiki/images/example_3/displacement_3.png)