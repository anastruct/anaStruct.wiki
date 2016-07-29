# 2D Framework examples

## Example 1

![](https://github.com/ritchie46/structural_engineering/blob/791d739ad86a4a4470764588fca6561deec13cac/wiki/example_1.PNG?raw=true)

```python
# if using ipython notebook
%matplotlib inline

import StructuralEngineering.FEM.system as se

# create a new system object
system = se.SystemElements()

# get a visual of the element ID's and the node ID's
system.show_structure()
```

image

```python
# add loads to the element ID 2
system.q_load(elementID=2, q=10, direction=1)

# solve
system.solve()

# show the bending moment
#system.show_bending_moment()
```

image

```python
# show the shear force
system.show_shear_force()
```

```python
# show the shear force
system.show_shear_force()
```

```python
# show the normal force
system.show_normal_force()
```