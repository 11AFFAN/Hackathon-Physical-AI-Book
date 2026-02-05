---
sidebar_position: 2
---

# ROS 2 Nodes, Topics, and Services

## Understanding ROS 2 Architecture

ROS 2 follows a distributed computing model where functionality is broken down into discrete nodes that communicate with each other through topics, services, and actions. This architecture enables modularity, reusability, and robustness in robotic applications.

## Nodes

A node is a process that performs computation. In ROS 2, nodes are the fundamental building blocks of a robotic application. Each node typically handles a specific task, such as sensor data processing, motion planning, or control.

### Creating a Simple Node

Let's create a basic ROS 2 node in Python:

```python
import rclpy
from rclpy.node import Node

class MinimalPublisher(Node):

    def __init__(self):
        super().__init__('minimal_publisher')
        self.publisher_ = self.create_publisher(String, 'topic', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0

    def timer_callback(self):
        msg = String()
        msg.data = 'Hello World: %d' % self.i
        self.publisher_.publish(msg)
        self.get_logger().info('Publishing: "%s"' % msg.data)
        self.i += 1
```

## Topics and Publishers/Subscribers

Topics enable asynchronous communication between nodes using a publish-subscribe pattern. Publishers send messages to a topic, and subscribers receive messages from a topic.

### Topic Communication Characteristics:
- **Asynchronous**: Publishers and subscribers don't need to run simultaneously
- **Many-to-many**: Multiple publishers can send to the same topic, and multiple subscribers can listen to the same topic
- **Typed**: Messages on a topic must be of a specific type

### Example: Publisher Node
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class Talker(Node):
    def __init__(self):
        super().__init__('talker')
        self.publisher = self.create_publisher(String, 'chatter', 10)
        timer_period = 0.5
        self.timer = self.create_timer(timer_period, self.timer_callback)

    def timer_callback(self):
        msg = String()
        msg.data = 'Hello from ROS 2 talker'
        self.publisher.publish(msg)
```

### Example: Subscriber Node
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class Listener(Node):
    def __init__(self):
        super().__init__('listener')
        self.subscription = self.create_subscription(
            String,
            'chatter',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info(f'I heard: {msg.data}')
```

## Services

Services provide synchronous request-response communication between nodes. A service client sends a request to a service server, which processes the request and sends back a response.

### Service Communication Characteristics:
- **Synchronous**: Client waits for response from server
- **One-to-one**: One client communicates with one server at a time
- **Request-Response**: Structured communication with defined inputs and outputs

### Example: Service Server
```python
from example_interfaces.srv import AddTwoInts
import rclpy
from rclpy.node import Node

class MinimalService(Node):

    def __init__(self):
        super().__init__('minimal_service')
        self.srv = self.create_service(AddTwoInts, 'add_two_ints', self.add_two_ints_callback)

    def add_two_ints_callback(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info('Incoming request\na: %d b: %d' % (request.a, request.b))
        return response
```

### Example: Service Client
```python
from example_interfaces.srv import AddTwoInts
import rclpy
from rclpy.node import Node

class MinimalClientAsync(Node):

    def __init__(self):
        super().__init__('minimal_client_async')
        self.cli = self.create_client(AddTwoInts, 'add_two_ints')
        while not self.cli.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('service not available, waiting again...')
        self.req = AddTwoInts.Request()

    def send_request(self):
        self.req.a = 41
        self.req.b = 1
        self.future = self.cli.call_async(self.req)
        rclpy.spin_until_future_complete(self, self.future)
        return self.future.result()
```

## Actions

Actions are used for long-running tasks that provide feedback during execution and can be canceled. They combine features of both topics and services.

## Quality of Service (QoS)

ROS 2 provides Quality of Service profiles to configure how messages are delivered:
- **Reliability**: Best effort or reliable delivery
- **Durability**: Volatile or transient local durability
- **History**: Keep-all or keep-last policies

## Practical Exercise

Create a simple publisher-subscriber pair that publishes temperature readings from a simulated sensor and calculates average temperature over time in the subscriber.

In the next lesson, we'll explore how to bridge AI agents with ROS 2 controllers using rclpy.