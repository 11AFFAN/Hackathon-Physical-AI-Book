---
sidebar_position: 3
---

# Bridging Python Agents to ROS Controllers using rclpy

## Introduction to rclpy

rclpy is the Python client library for ROS 2, providing Python bindings for the ROS 2 ecosystem. It allows Python developers to create ROS 2 nodes, publish and subscribe to topics, and provide and use services and actions. This is particularly important for connecting AI agents written in Python to physical robot controllers.

## Why Bridge AI to ROS?

Modern robotics increasingly relies on AI for perception, planning, and decision-making. However, AI algorithms need to interact with the physical world through robot hardware. The bridge between AI and ROS enables:

- AI-driven perception to influence robot behavior
- Machine learning models to control robot movements
- Natural language processing to interpret commands
- Computer vision to guide navigation and manipulation

## Setting Up the Bridge

To create a bridge between AI agents and ROS controllers, you'll need to:

1. Initialize an rclpy node within your AI application
2. Create publishers/subscribers to communicate with robot controllers
3. Implement the logic to translate AI decisions into ROS messages
4. Handle incoming sensor data and feed it to your AI algorithms

## Example: AI-Powered Navigation Controller

Here's an example of how to create a bridge between an AI agent and a ROS 2 navigation controller:

```python
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist
from sensor_msgs.msg import LaserScan
import numpy as np
import tensorflow as tf  # Example AI library

class AINavigationController(Node):
    def __init__(self):
        super().__init__('ai_navigation_controller')

        # Publisher for sending velocity commands to the robot
        self.cmd_vel_publisher = self.create_publisher(Twist, '/cmd_vel', 10)

        # Subscriber for laser scan data
        self.scan_subscriber = self.create_subscription(
            LaserScan,
            '/scan',
            self.scan_callback,
            10
        )

        # Timer for AI decision making
        self.timer = self.create_timer(0.1, self.ai_decision_callback)

        # Load your AI model
        self.model = self.load_model()

        # Store sensor data for AI processing
        self.latest_scan_data = None

    def load_model(self):
        """Load the pre-trained AI model"""
        # Example: Load a TensorFlow model
        # Replace with your actual model loading code
        return tf.keras.models.load_model('path/to/navigation_model.h5')

    def scan_callback(self, msg):
        """Process incoming laser scan data"""
        self.latest_scan_data = np.array(msg.ranges)

    def ai_decision_callback(self):
        """Main AI decision-making loop"""
        if self.latest_scan_data is not None:
            # Preprocess sensor data for the AI model
            processed_data = self.preprocess_sensor_data(self.latest_scan_data)

            # Get AI decision (velocity commands)
            velocity_commands = self.model.predict(processed_data)

            # Send commands to robot
            self.send_velocity_command(velocity_commands)

    def preprocess_sensor_data(self, scan_data):
        """Preprocess raw sensor data for AI model"""
        # Example preprocessing
        # Normalize distances
        normalized_data = np.clip(scan_data / 10.0, 0, 1.0)
        # Reshape for model input
        reshaped_data = normalized_data.reshape(1, -1)
        return reshaped_data

    def send_velocity_command(self, velocity_output):
        """Send velocity commands to the robot"""
        cmd_msg = Twist()
        # Assuming the AI model outputs [linear_x, angular_z]
        cmd_msg.linear.x = float(velocity_output[0][0])
        cmd_msg.angular.z = float(velocity_output[0][1])

        self.cmd_vel_publisher.publish(cmd_msg)
```

## Example: AI-Powered Object Recognition Bridge

Another common use case is connecting computer vision AI models to ROS:

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
from geometry_msgs.msg import Point
import cv2
import torch  # PyTorch for AI model

class AIObjectRecognitionBridge(Node):
    def __init__(self):
        super().__init__('ai_object_recognition_bridge')

        # Bridge between ROS and OpenCV
        self.bridge = CvBridge()

        # Subscribe to camera image
        self.image_sub = self.create_subscription(
            Image,
            '/camera/image_raw',
            self.image_callback,
            10
        )

        # Publish object positions
        self.object_pub = self.create_publisher(Point, '/detected_object', 10)

        # Load AI model (example: YOLOv5)
        self.model = torch.hub.load('ultralytics/yolov5', 'yolov5s', pretrained=True)
        self.model.eval()

    def image_callback(self, msg):
        """Process incoming image and detect objects"""
        try:
            # Convert ROS image to OpenCV format
            cv_image = self.bridge.imgmsg_to_cv2(msg, "bgr8")

            # Run object detection
            results = self.model(cv_image)

            # Process results
            detections = results.pandas().xyxy[0]

            # Find specific object (e.g., person) and publish position
            for _, detection in detections.iterrows():
                if detection['name'] == 'person':
                    center_x = (detection['xmin'] + detection['xmax']) / 2
                    center_y = (detection['ymin'] + detection['ymax']) / 2

                    # Create point message
                    point_msg = Point()
                    point_msg.x = center_x
                    point_msg.y = center_y
                    point_msg.z = 0.0  # Depth would come from stereo or depth camera

                    self.object_pub.publish(point_msg)

        except Exception as e:
            self.get_logger().error(f'Error processing image: {str(e)}')
```

## Best Practices for AI-ROS Bridges

1. **Error Handling**: Always implement robust error handling for both AI model inference and ROS communication.

2. **Threading**: Consider using separate threads for AI inference and ROS communication to prevent blocking.

3. **Performance**: Optimize AI models for real-time performance when needed.

4. **Safety**: Implement safety checks to prevent dangerous robot behaviors based on AI decisions.

5. **Logging**: Log both AI decisions and robot actions for debugging and monitoring.

## Advanced Topic: Using ROS Actions for AI Tasks

For complex AI tasks that take time to complete, use ROS actions:

```python
from rclpy.action import ActionServer
from nav2_msgs.action import NavigateToPose
import threading

class AIPlanningActionServer(Node):
    def __init__(self):
        super().__init__('ai_planning_action_server')
        self._action_server = ActionServer(
            self,
            NavigateToPose,
            'navigate_to_pose',
            self.execute_callback
        )
        self.ai_planner = self.initialize_ai_planner()

    def execute_callback(self, goal_handle):
        """Execute navigation goal using AI planner"""
        goal = goal_handle.request.pose

        # Run AI planning in a separate thread
        result = NavigateToPose.Result()

        try:
            # Use AI to plan path
            plan = self.ai_planner.plan_path(goal)

            # Execute the plan
            success = self.execute_plan(plan, goal_handle)

            if success:
                result.result = True
                goal_handle.succeed()
            else:
                goal_handle.abort()

        except Exception as e:
            self.get_logger().error(f'Planning failed: {str(e)}')
            goal_handle.abort()

        return result
```

## Summary

Bridging AI agents to ROS controllers is a critical skill for modern robotics development. With rclpy, you can seamlessly integrate sophisticated AI algorithms with ROS 2's robust communication infrastructure, enabling intelligent robots that can perceive, reason, and act in the physical world.

In the next lesson, we'll explore URDF (Unified Robot Description Format) for describing humanoid robots.