---
sidebar_position: 4
---

# Understanding URDF (Unified Robot Description Format) for Humanoids

## Introduction to URDF

URDF (Unified Robot Description Format) is an XML format used in ROS to describe robot models. It defines the physical and visual properties of a robot, including its links (rigid parts), joints (connections between links), inertial properties, visual meshes, and collision geometries. For humanoid robots, URDF is essential for simulation, visualization, and control.

## Why URDF is Critical for Humanoid Robotics

Humanoid robots have complex kinematic structures with multiple degrees of freedom. URDF provides:

- **Kinematic Description**: Defines how different body parts connect and move relative to each other
- **Dynamic Properties**: Specifies mass, center of mass, and inertia tensors for accurate simulation
- **Visualization**: Provides visual representations for RViz and simulators like Gazebo
- **Collision Detection**: Defines collision geometries for physics simulation
- **Interface Standard**: Enables use of standard ROS tools for robot control and planning

## URDF Structure

A URDF file is composed of two main elements:
1. **Links**: Represent rigid bodies (e.g., torso, upper arm, lower leg)
2. **Joints**: Define how links connect and move relative to each other

### Basic URDF Template

```xml
<?xml version="1.0"?>
<robot name="my_humanoid_robot">
  <!-- Base Link -->
  <link name="base_link">
    <visual>
      <geometry>
        <box size="0.5 0.2 0.2"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 1 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <box size="0.5 0.2 0.2"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="1.0"/>
      <inertia ixx="0.1" ixy="0.0" ixz="0.0" iyy="0.1" iyz="0.0" izz="0.1"/>
    </inertial>
  </link>

  <!-- Additional links and joints would follow -->
</robot>
```

## Links in URDF

Each link describes a rigid body part of the robot:

### Visual Element
Defines how the link looks in visualization tools:
- **Geometry**: Shape (box, cylinder, sphere, mesh)
- **Material**: Color and texture
- **Origin**: Position and orientation relative to the link frame

### Collision Element
Defines the shape used for collision detection:
- **Geometry**: Similar to visual, but often simplified for performance
- **Origin**: Position and orientation relative to the link frame

### Inertial Element
Defines physical properties for simulation:
- **Mass**: Mass of the link in kg
- **Inertia**: Inertia tensor values (ixx, ixy, ixz, iyy, iyz, izz)

## Joints in URDF

Joints define how links connect and move:

### Joint Types
1. **Fixed**: No movement (weld joint)
2. **Revolute**: Rotational movement (hinge)
3. **Continuous**: Revolute without limits
4. **Prismatic**: Linear sliding movement
5. **Floating**: 6 DOF movement
6. **Planar**: Movement in a plane

### Joint Properties
- **Parent**: Parent link name
- **Child**: Child link name
- **Axis**: Rotation/translational axis
- **Limits**: Range of motion (for revolute/prismatic joints)
- **Origin**: Transformation from parent to child

### Example Joint Definition
```xml
<joint name="torso_head_joint" type="revolute">
  <parent link="torso"/>
  <child link="head"/>
  <origin xyz="0 0 0.3" rpy="0 0 0"/>
  <axis xyz="0 1 0"/>
  <limit lower="-1.57" upper="1.57" effort="100" velocity="1"/>
</joint>
```

## Humanoid-Specific Considerations

Humanoid robots have unique structural requirements:

### Kinematic Chains
- **Torso**: Central body with connections to head, arms, and legs
- **Arms**: Shoulder → Elbow → Wrist chains
- **Legs**: Hip → Knee → Ankle chains
- **Head**: Neck joint for gaze control

### Degrees of Freedom
Humanoids typically have 20-30+ DOF:
- Head: 2-3 DOF (pitch, yaw, roll)
- Arms: 6-7 DOF each (shoulder: 3, elbow: 1, wrist: 2-3)
- Legs: 6 DOF each (hip: 3, knee: 1, ankle: 2)

### Balance Considerations
- Center of mass positioning
- Foot contact areas for stability
- Weight distribution for locomotion

## Example Humanoid URDF Snippet

```xml
<?xml version="1.0"?>
<robot name="simple_humanoid">
  <!-- Torso -->
  <link name="torso">
    <visual>
      <geometry>
        <box size="0.2 0.1 0.4"/>
      </geometry>
      <material name="gray">
        <color rgba="0.5 0.5 0.5 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <box size="0.2 0.1 0.4"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="5.0"/>
      <inertia ixx="0.2" ixy="0.0" ixz="0.0" iyy="0.3" iyz="0.0" izz="0.2"/>
    </inertial>
  </link>

  <!-- Head -->
  <link name="head">
    <visual>
      <geometry>
        <sphere radius="0.1"/>
      </geometry>
      <material name="skin">
        <color rgba="1 0.8 0.6 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <sphere radius="0.1"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="1.0"/>
      <inertia ixx="0.01" ixy="0.0" ixz="0.0" iyy="0.01" iyz="0.0" izz="0.01"/>
    </inertial>
  </link>

  <!-- Neck Joint -->
  <joint name="neck_joint" type="revolute">
    <parent link="torso"/>
    <child link="head"/>
    <origin xyz="0 0 0.25" rpy="0 0 0"/>
    <axis xyz="0 1 0"/>
    <limit lower="-0.785" upper="0.785" effort="10" velocity="1"/>
  </joint>

  <!-- Left Arm -->
  <link name="left_upper_arm">
    <visual>
      <geometry>
        <cylinder length="0.3" radius="0.05"/>
      </geometry>
      <origin rpy="1.5708 0 0"/>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.3" radius="0.05"/>
      </geometry>
      <origin rpy="1.5708 0 0"/>
    </collision>
    <inertial>
      <mass value="0.8"/>
      <inertia ixx="0.01" ixy="0.0" ixz="0.0" iyy="0.01" iyz="0.0" izz="0.001"/>
    </inertial>
  </link>

  <!-- Shoulder Joint -->
  <joint name="left_shoulder_joint" type="revolute">
    <parent link="torso"/>
    <child link="left_upper_arm"/>
    <origin xyz="0.15 0 0.1" rpy="0 0 0"/>
    <axis xyz="0 0 1"/>
    <limit lower="-1.57" upper="1.57" effort="10" velocity="1"/>
  </joint>
</robot>
```

## Working with URDF in ROS

### URDF Tools
- **xacro**: Macro language to simplify complex URDF files
- **check_urdf**: Validate URDF structure
- **urdf_tutorial**: Learning resources for URDF

### Loading URDF in ROS
```python
import rclpy
from rclpy.node import Node
from urdf_parser_py.urdf import URDF

class URDFAnalyzer(Node):
    def __init__(self):
        super().__init__('urdf_analyzer')

        # Load URDF from parameter server
        robot_desc = self.get_parameter('robot_description').value

        # Parse the URDF
        robot = URDF.from_xml_string(robot_desc)

        # Analyze the robot structure
        self.get_logger().info(f'Robot name: {robot.name}')
        self.get_logger().info(f'Number of joints: {len(robot.joints)}')
        self.get_logger().info(f'Number of links: {len(robot.links)}')
```

## URDF and Simulation

URDF integrates with physics engines for realistic simulation:
- **Gazebo**: Uses URDF for robot models in dynamic simulation
- **RViz**: Visualizes URDF models in 3D
- **MoveIt!**: Uses URDF for motion planning

## Best Practices for Humanoid URDF

1. **Start Simple**: Begin with basic shapes and add complexity gradually
2. **Check Units**: Ensure all measurements use consistent units (usually meters and kilograms)
3. **Validate**: Use `check_urdf` to verify your URDF is well-formed
4. **Consider Physics**: Accurate inertial properties are crucial for stable simulation
5. **Modular Design**: Organize URDF with xacro macros for maintainability
6. **Realistic Limits**: Set joint limits based on actual hardware capabilities

## Troubleshooting Common Issues

1. **Invalid URDF**: Use `check_urdf robot.urdf` to validate
2. **Missing Materials**: Define materials separately or inline
3. **Joint Direction**: Verify joint axes align with intended movement
4. **Collision Issues**: Ensure collision geometries are properly defined

## Summary

URDF is the foundation for representing humanoid robots in ROS ecosystems. Understanding URDF is essential for simulation, visualization, and control of complex humanoid robots. Properly structured URDF files enable realistic simulation and facilitate the development of sophisticated humanoid behaviors.

With this knowledge, you can now create detailed robot descriptions for simulation and control in your Physical AI projects.