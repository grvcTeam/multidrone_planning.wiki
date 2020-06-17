**multidrone_planning** runs autonomous cinematography missions with a team of drones. The system allows media directors to design missions involving different types of shots with one or multiple cameras, running sequentially or concurrently.

# Simulation Environment

In our repository, we have launchers that allow the user to launch the complete system. The multidrone_simulator package allows launching several environments and a dynamic target that we can control. For instance, if you want to launch our experiment site environment with two drones and a human target, you can type:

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

If you want to run the full system for two drones, you can launch:

```
roslaunch multidrone_planning multidrone_full_system_2.launch 
```


# Dashboard Interface

Our system is ready to interface with a graphical tool for human-computer interaction between media end-users and the rest of the system. This component allows the director to design cinematography missions, including all shot descriptions and their triggering Events, when needed. This module is out of the scope of this repository, even so, we include a node that allows to run preconfigure missions. You can run our dashboard:

```
roslaunch multidrone_planning pydashboard_karting.launch
```
There are several options that you will have to choose in the following order in order to run a mission:

1. Event enrollment: there are several preconfigured events that you can enroll through this option. If you can configure your own event, you will have to add a xml configuration file to `dashboard_interface/xml/XMLs/events`. For instance, to enroll the START_RACE event, type `1-enter-4-enter`

2. Mission enrollment: there are several preconfigured missions in our repository that are available to choose through this option. If you can configure your own mission, you will have to add a XML configuration file to `dashboard_interface/xml/XMLs/missions`. For instance, to run a lateral shot and a chase with two drones, press `2-enter-17-enter`

3. Validate Mission: it is necessary to validate the mission as the next step. It simulates the supervisor action. Press `3-enter`to validate.

4. You will have to select the mission role, the mission id and the SAS role. For instance, type `4-enter-main-enter-17-enter-main-enter-enter`

5. Select the 5th option to send a safe to go service to the drones.

6. You can send events trough the 6th option. For instance, select `GET_READY`, wait for the drone to go to the starting pose and select `START_RACE`

