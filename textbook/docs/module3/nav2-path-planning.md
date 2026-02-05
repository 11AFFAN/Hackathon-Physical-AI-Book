---
sidebar_position: 4
---

# Nav2: Path Planning for Bipedal Humanoid Movement

## Introduction to Navigation for Humanoids

Navigation for bipedal humanoid robots presents unique challenges compared to wheeled robots. While traditional navigation systems focus on wheels or tracks, humanoid navigation must account for balance, step planning, and complex kinematics. The Navigation2 (Nav2) stack provides a flexible framework that can be adapted for bipedal locomotion.

## Challenges of Humanoid Navigation

### Balance and Stability
- **Center of Mass**: Maintaining balance during movement
- **Zero Moment Point (ZMP)**: Ensuring stable foot placement
- **Dynamic Walking**: Managing transitions between steps
- **Terrain Adaptation**: Adjusting gait for different surfaces

### Kinematic Constraints
- **Degrees of Freedom**: Managing multiple joints for walking
- **Step Size Limits**: Physical constraints on stride length
- **Turning Radius**: Limited by leg configuration
- **Obstacle Clearance**: Need for sufficient step-over height

### Computational Complexity
- **Real-time Requirements**: Planning steps in real-time
- **Predictive Models**: Anticipating future states
- **Multi-objective Optimization**: Balancing speed, stability, and energy

## Nav2 Architecture Overview

Nav2 is designed as a modular system with pluggable components:

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Planner       │    │   Controller    │    │   Recovery      │
│                 │    │                 │    │                 │
│ • Global Planner│◄──►│ • Local Planner │◄──►│ • Spin, Backup  │
│ • A*, Dijkstra  │    │ • TEB, MPC      │    │ • Wall Follow   │
│ • Costmaps      │    │ • Footstep Plan │    │ • Dynamic Window│
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## Adapting Nav2 for Humanoid Robots

### Global Path Planning Considerations

For humanoid robots, the global planner needs to account for additional constraints:

```python
import rclpy
from rclpy.node import Node
from nav_msgs.msg import Path
from geometry_msgs.msg import PoseStamped, Point
from visualization_msgs.msg import Marker
import numpy as np
from scipy.spatial import KDTree

class HumanoidGlobalPlanner(Node):
    def __init__(self):
        super().__init__('humanoid_global_planner')

        # Publishers and subscribers
        self.path_pub = self.create_publisher(Path, 'global_plan', 1)
        self.marker_pub = self.create_publisher(Marker, 'footstep_markers', 1)

        # Humanoid-specific parameters
        self.step_length = 0.3  # meters
        self.step_width = 0.2   # meters
        self.turn_resolution = 0.2  # radians

        # Initialize costmap
        self.costmap = None

    def plan_footsteps(self, start_pose, goal_pose):
        """
        Plan footsteps for humanoid robot considering balance constraints
        """
        # Calculate straight-line path
        path = self.calculate_straight_path(start_pose, goal_pose)

        # Adapt path for humanoid constraints
        humanoid_path = self.adapt_path_for_humanoid(path)

        # Generate footstep plan
        footsteps = self.generate_footsteps(humanoid_path)

        return footsteps

    def calculate_straight_path(self, start, goal):
        """Calculate straight-line path between start and goal"""
        # Simple straight-line calculation
        dx = goal.pose.position.x - start.pose.position.x
        dy = goal.pose.position.y - start.pose.position.y
        distance = np.sqrt(dx*dx + dy*dy)

        # Create waypoints at regular intervals
        num_waypoints = int(distance / self.step_length) + 1
        waypoints = []

        for i in range(num_waypoints + 1):
            ratio = i / num_waypoints if num_waypoints > 0 else 0
            wp = PoseStamped()
            wp.pose.position.x = start.pose.position.x + ratio * dx
            wp.pose.position.y = start.pose.position.y + ratio * dy
            wp.pose.orientation = goal.pose.orientation  # Simplified
            waypoints.append(wp)

        return waypoints

    def adapt_path_for_humanoid(self, path):
        """Adapt path considering humanoid kinematic constraints"""
        adapted_path = []

        for i, waypoint in enumerate(path):
            # Check if waypoint is traversable for humanoid
            if self.is_humanoid_traversable(waypoint):
                adapted_path.append(waypoint)
            else:
                # Find alternative route around obstacle
                alternative = self.find_alternative_path(waypoint, path, i)
                adapted_path.extend(alternative)

        return adapted_path

    def generate_footsteps(self, path):
        """Generate specific footstep locations for the path"""
        footsteps = []

        # Alternate between left and right feet
        for i, pose in enumerate(path):
            foot_pose = PoseStamped()
            foot_pose.header = pose.header

            # Offset for alternating feet
            if i % 2 == 0:  # Right foot
                foot_pose.pose.position.x = pose.pose.position.x
                foot_pose.pose.position.y = pose.pose.position.y - self.step_width/2
            else:  # Left foot
                foot_pose.pose.position.x = pose.pose.position.x
                foot_pose.pose.position.y = pose.pose.position.y + self.step_width/2

            foot_pose.pose.position.z = 0.0  # Ground level
            footsteps.append(foot_pose)

        return footsteps

    def is_humanoid_traversable(self, pose):
        """Check if pose is traversable considering humanoid constraints"""
        # Check costmap for obstacles
        if self.costmap is not None:
            cost = self.get_cost_at_position(pose.pose.position.x, pose.pose.position.y)
            # Humanoid-specific clearance requirements
            return cost < 50  # Adjust threshold as needed
        return True

    def get_cost_at_position(self, x, y):
        """Get cost from costmap at specific position"""
        # Implementation would interface with actual costmap
        return 0

    def find_alternative_path(self, problematic_pose, original_path, index):
        """Find alternative path around obstacle"""
        # This would implement a local replanning algorithm
        # For now, return a simple detour
        alternatives = []

        # Create detour points
        detour_offset = 0.5  # meters
        for offset in [-detour_offset, detour_offset]:
            alt_pose = PoseStamped()
            alt_pose.header = problematic_pose.header
            alt_pose.pose.position.x = problematic_pose.pose.position.x + offset
            alt_pose.pose.position.y = problematic_pose.pose.position.y + offset
            alternatives.append(alt_pose)

        return alternatives
```

### Local Path Planning for Humanoid Steps

The local planner needs to consider immediate step planning and balance:

```python
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist, PoseStamped
from sensor_msgs.msg import LaserScan, PointCloud2
from builtin_interfaces.msg import Duration
from visualization_msgs.msg import MarkerArray
import numpy as np

class HumanoidLocalPlanner(Node):
    def __init__(self):
        super().__init__('humanoid_local_planner')

        # Publishers and subscribers
        self.cmd_vel_pub = self.create_publisher(Twist, 'cmd_vel', 1)
        self.footstep_pub = self.create_publisher(MarkerArray, 'local_footsteps', 1)

        # Subscribers for sensor data
        self.scan_sub = self.create_subscription(LaserScan, 'scan', self.scan_callback, 10)
        self.imu_sub = self.create_subscription(Imu, 'imu/data', self.imu_callback, 10)

        # Humanoid-specific parameters
        self.max_step_height = 0.1  # meters
        self.balance_margin = 0.05  # meters
        self.step_frequency = 1.0   # Hz

        # State variables
        self.current_balance = np.zeros(2)  # x, y balance point
        self.last_step_time = self.get_clock().now()
        self.obstacle_distances = None

    def scan_callback(self, msg):
        """Process laser scan for local obstacle detection"""
        # Convert scan to usable format
        angles = np.linspace(msg.angle_min, msg.angle_max, len(msg.ranges))
        ranges = np.array(msg.ranges)

        # Filter out invalid ranges
        valid_indices = np.isfinite(ranges)
        valid_angles = angles[valid_indices]
        valid_ranges = ranges[valid_indices]

        # Store obstacle information
        self.obstacle_distances = {
            'angles': valid_angles,
            'ranges': valid_ranges,
            'timestamp': msg.header.stamp
        }

    def imu_callback(self, msg):
        """Process IMU data for balance information"""
        # Extract orientation to monitor balance
        orientation = msg.orientation
        # Convert to roll, pitch, yaw for balance assessment
        roll, pitch, yaw = self.quaternion_to_euler(
            orientation.x, orientation.y, orientation.z, orientation.w
        )

        # Update balance state
        self.current_balance = np.array([roll, pitch])

    def compute_velocity_commands(self, global_plan, robot_pose):
        """
        Compute velocity commands considering humanoid balance and step constraints
        """
        if self.obstacle_distances is None:
            return Twist()  # No sensor data yet

        # Check if it's time for next step
        current_time = self.get_clock().now()
        time_since_last_step = (current_time - self.last_step_time).nanoseconds / 1e9

        if time_since_last_step < 1.0 / self.step_frequency:
            return Twist()  # Not time for next step yet

        # Assess immediate environment
        safe_direction = self.find_safe_step_direction()

        if safe_direction is None:
            # Emergency stop if no safe direction
            return Twist()  # Zero velocity

        # Calculate step parameters
        step_vector = self.calculate_step_vector(safe_direction, global_plan, robot_pose)

        # Convert to velocity commands
        cmd_vel = self.step_to_velocity(step_vector)

        # Update last step time
        self.last_step_time = current_time

        return cmd_vel

    def find_safe_step_direction(self):
        """Find safest direction for next step based on sensor data"""
        if self.obstacle_distances is None:
            return np.array([1.0, 0.0])  # Default forward

        angles = self.obstacle_distances['angles']
        ranges = self.obstacle_distances['ranges']

        # Define potential step directions (in robot frame)
        step_directions = [
            np.array([1.0, 0.0]),      # Forward
            np.array([0.7, 0.7]),      # Forward-left diagonal
            np.array([0.7, -0.7]),     # Forward-right diagonal
            np.array([0.0, 1.0]),      # Left
            np.array([0.0, -1.0]),     # Right
        ]

        best_direction = None
        best_score = -1

        for direction in step_directions:
            score = self.evaluate_step_direction(direction, angles, ranges)
            if score > best_score:
                best_score = score
                best_direction = direction

        return best_direction if best_score > 0 else None

    def evaluate_step_direction(self, direction, angles, ranges):
        """Evaluate safety of a potential step direction"""
        # Convert direction to closest laser beam
        direction_angle = np.arctan2(direction[1], direction[0])

        # Find closest laser reading to this direction
        angle_diffs = np.abs(angles - direction_angle)
        closest_idx = np.argmin(angle_diffs)

        # Check distance in this direction
        min_distance = ranges[closest_idx]

        # Score based on distance (higher is safer)
        # Penalize if too close to obstacles
        if min_distance < self.balance_margin:
            return -1  # Unsafe
        elif min_distance < 2 * self.balance_margin:
            return min_distance  # Marginal
        else:
            return min_distance * 2  # Safe with bonus

    def calculate_step_vector(self, direction, global_plan, robot_pose):
        """Calculate the vector for the next step"""
        # Normalize direction
        direction_norm = direction / np.linalg.norm(direction)

        # Scale by step length
        step_length = self.step_length
        step_vector = direction_norm * step_length

        # Adjust for balance constraints
        adjusted_vector = self.apply_balance_constraints(step_vector)

        return adjusted_vector

    def apply_balance_constraints(self, step_vector):
        """Apply balance constraints to step vector"""
        # Check current balance state
        current_roll, current_pitch = self.current_balance

        # Adjust step based on current balance
        # If leaning too far in one direction, step in that direction
        if abs(current_roll) > 0.1:  # Threshold for imbalance
            step_vector[1] = np.sign(current_roll) * abs(step_vector[1])  # Adjust y-component

        if abs(current_pitch) > 0.1:  # Threshold for imbalance
            step_vector[0] = np.sign(current_pitch) * abs(step_vector[0])  # Adjust x-component

        return step_vector

    def step_to_velocity(self, step_vector):
        """Convert step vector to velocity command"""
        cmd_vel = Twist()

        # Convert step displacement to velocity
        # This is simplified - in reality, would need to consider gait dynamics
        cmd_vel.linear.x = step_vector[0] * self.step_frequency
        cmd_vel.linear.y = step_vector[1] * self.step_frequency
        cmd_vel.angular.z = 0.0  # Simplified turning

        return cmd_vel

    def quaternion_to_euler(self, x, y, z, w):
        """Convert quaternion to Euler angles"""
        import math
        # Roll (x-axis rotation)
        sinr_cosp = 2 * (w * x + y * z)
        cosr_cosp = 1 - 2 * (x * x + y * y)
        roll = math.atan2(sinr_cosp, cosr_cosp)

        # Pitch (y-axis rotation)
        sinp = 2 * (w * y - z * x)
        pitch = math.asin(sinp)

        # Yaw (z-axis rotation)
        siny_cosp = 2 * (w * z + x * y)
        cosy_cosp = 1 - 2 * (y * y + z * z)
        yaw = math.atan2(siny_cosp, cosy_cosp)

        return roll, pitch, yaw
```

## Humanoid-Specific Recovery Behaviors

Traditional recovery behaviors may not work for humanoid robots. Specialized recovery is needed:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import Bool
from geometry_msgs.msg import Twist
from sensor_msgs.msg import Imu
import numpy as np

class HumanoidRecovery(Node):
    def __init__(self):
        super().__init__('humanoid_recovery')

        self.recovery_pub = self.create_publisher(Twist, 'cmd_vel', 1)
        self.imu_sub = self.create_subscription(Imu, 'imu/data', self.imu_callback, 10)
        self.emergency_stop_pub = self.create_publisher(Bool, 'emergency_stop', 1)

        self.balance_threshold = 0.3  # Radians
        self.in_recovery = False
        self.recovery_start_time = None
        self.max_recovery_time = 10.0  # seconds

    def imu_callback(self, msg):
        """Monitor balance and trigger recovery if needed"""
        orientation = msg.orientation
        roll, pitch, _ = self.quaternion_to_euler(
            orientation.x, orientation.y, orientation.z, orientation.w
        )

        # Check if robot is out of balance
        if abs(roll) > self.balance_threshold or abs(pitch) > self.balance_threshold:
            if not self.in_recovery:
                self.start_recovery(roll, pitch)
        else:
            if self.in_recovery:
                self.end_recovery()

    def start_recovery(self, roll, pitch):
        """Start recovery behavior"""
        self.get_logger().info(f'Humanoid balance recovery triggered: roll={roll:.2f}, pitch={pitch:.2f}')
        self.in_recovery = True
        self.recovery_start_time = self.get_clock().now()

        # Determine recovery action based on imbalance
        if abs(roll) > abs(pitch):
            # Roll imbalance - step in direction of lean
            self.execute_lateral_recovery(np.sign(roll))
        else:
            # Pitch imbalance - step forward/backward
            self.execute_forward_backward_recovery(np.sign(pitch))

    def execute_lateral_recovery(self, direction):
        """Execute lateral recovery step"""
        cmd_vel = Twist()
        # Small lateral movement to recover balance
        cmd_vel.linear.y = 0.1 * direction  # 0.1 m/s lateral
        cmd_vel.linear.x = 0.05  # Small forward movement

        self.recovery_pub.publish(cmd_vel)

    def execute_forward_backward_recovery(self, direction):
        """Execute forward/backward recovery step"""
        cmd_vel = Twist()
        # Forward or backward step to recover balance
        cmd_vel.linear.x = 0.1 * direction  # 0.1 m/s forward/backward
        cmd_vel.linear.y = 0.05  # Small lateral adjustment

        self.recovery_pub.publish(cmd_vel)

    def end_recovery(self):
        """End recovery behavior"""
        self.get_logger().info('Humanoid balance recovered')
        self.in_recovery = False
        self.recovery_start_time = None

        # Stop movement
        stop_cmd = Twist()
        self.recovery_pub.publish(stop_cmd)

    def quaternion_to_euler(self, x, y, z, w):
        """Convert quaternion to Euler angles"""
        import math
        sinr_cosp = 2 * (w * x + y * z)
        cosr_cosp = 1 - 2 * (x * x + y * y)
        roll = math.atan2(sinr_cosp, cosr_cosp)

        sinp = 2 * (w * y - z * x)
        pitch = math.asin(sinp)

        siny_cosp = 2 * (w * z + x * y)
        cosy_cosp = 1 - 2 * (y * y + z * z)
        yaw = math.atan2(siny_cosp, cosy_cosp)

        return roll, pitch, yaw
```

## Configuration for Humanoid Nav2

### Costmap Configuration

```yaml
# humanoid_costmap_params.yaml
global_costmap:
  global_frame: map
  robot_base_frame: base_link
  update_frequency: 5.0
  publish_frequency: 2.0
  transform_tolerance: 0.5
  width: 40.0
  height: 40.0
  resolution: 0.05  # Higher resolution for precise footstep planning
  origin_x: -20.0
  origin_y: -20.0

  plugins:
    - {name: static_layer, type: "nav2_costmap_2d::StaticLayer"}
    - {name: inflation_layer, type: "nav2_costmap_2d::InflationLayer"}

  static_layer:
    map_subscribe_transient_local: true

  inflation_layer:
    cost_scaling_factor: 3.0  # Adjust for humanoid step constraints
    inflation_radius: 0.5     # Account for humanoid base size

  always_send_full_costmap: true

local_costmap:
  global_frame: odom
  robot_base_frame: base_link
  update_frequency: 10.0
  publish_frequency: 5.0
  transform_tolerance: 0.5
  width: 5.0
  height: 5.0
  resolution: 0.025  # Very high resolution for precise local planning
  origin_x: -2.5
  origin_y: -2.5

  plugins:
    - {name: voxel_layer, type: "nav2_costmap_2d::VoxelLayer"}
    - {name: inflation_layer, type: "nav2_costmap_2d::InflationLayer"}

  voxel_layer:
    enabled: true
    voxel_size: 0.05
    max_obstacle_height: 2.0
    mark_threshold: 0
    observation_sources: scan
    scan:
      topic: /scan
      max_obstacle_height: 2.0
      clearing: true
      marking: true
      data_type: "LaserScan"

  inflation_layer:
    cost_scaling_factor: 5.0  # Higher for local safety
    inflation_radius: 0.4     # Account for step clearance
```

### Behavior Tree Configuration

```xml
<!-- humanoid_navigate_to_pose_w_replanning.xml -->
<root main_tree_to_execute="MainTree">
  <BehaviorTree ID="MainTree">
    <RecoveryNode number_of_retries="6" name="NavigateRecovery">
      <PipelineSequence name="NavigateWithReplanning">
        <RateController hz="1.0">
          <ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased"/>
        </RateController>
        <RecoveryNode number_of_retries="1" name="FollowPathRecovery">
          <FollowPath path="{path}" controller_id="HumanoidController"/>
          <ReactiveFallback name="FollowPathAndBackUp">
            <GoalUpdated/>
            <RecoveryNode number_of_retries="2" name="BackupRecovery">
              <BackUp distance="0.15" velocity="0.05"/>  <!-- Short backup for humanoid -->
              <Spin spin_dist="1.57"/>  <!-- 90-degree turn -->
            </RecoveryNode>
          </ReactiveFallback>
        </RecoveryNode>
      </PipelineSequence>
      <ReactiveFallback name="RecoveryFallback">
        <GoalUpdated/>
        <RoundRobin name="RecoveryActions">
          <ClearEntireCostmap name="ClearLocalCostmap" service_name="local_costmap/clear_entirely_local_costmap"/>
          <ClearEntireCostmap name="ClearGlobalCostmap" service_name="global_costmap/clear_entirely_global_costmap"/>
        </RoundRobin>
      </ReactiveFallback>
    </ReactiveFallback>
  </BehaviorTree>
</root>
```

## Performance Optimization for Humanoid Navigation

### Real-time Considerations

```python
class HumanoidNavigationOptimizer:
    def __init__(self):
        self.planning_frequency = 1.0  # Lower frequency for humanoid
        self.control_frequency = 10.0  # Higher for balance control
        self.prediction_horizon = 1.0  # Short horizon for reactivity

    def optimize_computation(self):
        """
        Optimize navigation computations for humanoid constraints
        """
        # Use simplified models for fast planning
        # Implement hierarchical planning (coarse-to-fine)
        # Cache previously computed paths when possible
        pass
```

## Best Practices for Humanoid Navigation

### Safety Considerations
1. **Balance Monitoring**: Continuously monitor COM and ZMP
2. **Emergency Procedures**: Implement immediate stop on instability
3. **Step Verification**: Validate each step before execution
4. **Terrain Assessment**: Analyze ground conditions before stepping

### Performance Tuning
1. **Frequency Management**: Balance planning and control frequencies
2. **Prediction Horizon**: Tune for responsiveness vs stability
3. **Cost Functions**: Weight stability, efficiency, and safety appropriately
4. **Step Size Optimization**: Balance speed and stability

### Integration Tips
1. **Sensor Fusion**: Combine multiple sensors for robust perception
2. **State Estimation**: Maintain accurate pose and balance estimates
3. **Communication**: Ensure low-latency between navigation and control
4. **Logging**: Comprehensive logging for debugging and improvement

## Troubleshooting Humanoid Navigation

### Common Issues
- **Frequent Falls**: Adjust balance thresholds and step parameters
- **Slow Progress**: Optimize planning frequency and step size
- **Path Oscillation**: Tune controller parameters for smoother motion
- **Sensor Noise**: Implement filtering for stable inputs

### Diagnostic Tools
```bash
# Monitor navigation performance
ros2 run plotjuggler plotjuggler

# Check TF tree
ros2 run tf2_tools view_frames

# Monitor topics
ros2 topic echo /humanoid_local_planner/status
```

## Summary

Navigation for bipedal humanoid robots requires specialized adaptation of traditional mobile robot navigation systems. By modifying Nav2 components to account for balance constraints, step planning, and kinematic limitations, we can create robust navigation systems for humanoid platforms. The combination of careful path planning, balance-aware local control, and specialized recovery behaviors enables humanoid robots to navigate complex environments safely and efficiently.

With this understanding of NVIDIA Isaac's navigation capabilities adapted for humanoid movement, you now have the foundation to implement sophisticated navigation systems for bipedal robots.