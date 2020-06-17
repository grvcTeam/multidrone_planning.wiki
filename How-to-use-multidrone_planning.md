**multidrone_planning** runs autonomous cinematography missions with a team of drones. The system allows media directors to design missions involving different types of shots with one or multiple cameras, running sequentially or concurrently.

# Simulation Environment

In our repository, we have launchers that allow the user to launch the complete system. The multidrone_simulator package allows launching several environments and a dynamic target that we can control. For instance, if you want to launch our experiment site environment with two drones and a human target:

`roslaunch multidrone_planning simulator_karting_2.launch`

## Target Control

The target has two modes that allow controlling his/her trajectory. You can select the mode through the `keyboard` parameter in `target_node.launch`:

### Keyboard = true

This mode allows to move the target through the keyboard.

* W -> forward
* S -> Backward
* A -> Left
* D -> Right
* Use J-K to move the orientation of the target
* Press b to quit"

### Keyboard = false 

This mode allows to move the target through a trajectory file. You can modify `multidrone_simulator/models/target/trajectory/trajectory.txt`

Each column allows to set: x_pose y_pose z_pose roll pitch yaw velocity


# Multidrone System

TODO

# Dashboard Interface

TODO
