---
sidebar_position: 3
---

# Cognitive Planning: Using LLMs to Translate Natural Language into ROS 2 Actions

## Introduction to Cognitive Planning

Cognitive planning bridges the gap between high-level natural language commands and low-level robot actions. It involves using Large Language Models (LLMs) to understand user intentions, reason about the environment, and generate appropriate sequences of ROS 2 actions. This enables robots to perform complex tasks based on natural language instructions without explicit programming for each scenario.

## The Cognitive Planning Pipeline

The cognitive planning process involves several interconnected stages:

```
Natural Language Command → LLM Interpretation → Task Decomposition → Action Sequencing → ROS 2 Execution
```

Each stage contributes to transforming high-level goals into executable robot behaviors.

## Architecture of Cognitive Planning Systems

### System Components

A cognitive planning system typically includes:

1. **Natural Language Interface**: Accepts and parses natural language commands
2. **World Model**: Maintains knowledge about the environment and robot capabilities
3. **LLM Reasoning Engine**: Performs cognitive reasoning and task decomposition
4. **Action Planner**: Generates sequences of primitive actions
5. **Execution Manager**: Coordinates action execution and monitors progress
6. **Feedback Loop**: Incorporates execution results back into the planning process

### Knowledge Representation

Effective cognitive planning requires structured knowledge about:

- **Robot Capabilities**: What actions the robot can perform
- **Environment State**: Current state of the world
- **Task Constraints**: Physical and logical limitations
- **Object Properties**: Information about objects in the environment

## Implementing Cognitive Planning with LLMs

### Basic Cognitive Planning Node

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
from geometry_msgs.msg import Pose
from moveit_msgs.msg import MoveGroupAction
from action_msgs.msg import GoalStatus
import openai  # Or use an alternative like Hugging Face models
import json
import re

class CognitivePlanningNode(Node):
    def __init__(self):
        super().__init__('cognitive_planning_node')

        # Publishers and subscribers
        self.command_sub = self.create_subscription(
            String,
            'natural_language_command',
            self.command_callback,
            10
        )

        self.status_pub = self.create_publisher(
            String,
            'planning_status',
            10
        )

        # Action clients for different robot capabilities
        self.move_group_client = None  # For manipulation
        self.nav_client = None         # For navigation

        # Knowledge base
        self.robot_capabilities = {
            'navigation': {
                'actions': ['move_to', 'go_to', 'navigate_to'],
                'constraints': ['reachable', 'collision_free']
            },
            'manipulation': {
                'actions': ['pick', 'place', 'grasp', 'release'],
                'constraints': ['reachable', 'graspable', 'stable']
            },
            'perception': {
                'actions': ['detect', 'recognize', 'find'],
                'constraints': ['observable', 'identifiable']
            }
        }

        # Environment knowledge
        self.known_locations = {
            'kitchen': {'x': 1.0, 'y': 2.0, 'theta': 0.0},
            'living_room': {'x': 3.0, 'y': 1.0, 'theta': 1.57},
            'bedroom': {'x': 0.5, 'y': 4.0, 'theta': 3.14},
            'office': {'x': 4.0, 'y': 3.5, 'theta': -1.57}
        }

        self.known_objects = {
            'coffee_table': {'type': 'furniture', 'locations': ['living_room']},
            'kitchen_counter': {'type': 'furniture', 'locations': ['kitchen']},
            'mug': {'type': 'container', 'locations': ['kitchen']},
            'book': {'type': 'item', 'locations': ['office', 'bedroom']}
        }

        self.get_logger().info('Cognitive Planning Node initialized')

    def command_callback(self, msg):
        """Process natural language command"""
        command = msg.data
        self.get_logger().info(f'Received command: {command}')

        try:
            # Parse and plan the command
            plan = self.generate_plan(command)

            if plan:
                self.get_logger().info(f'Generated plan: {plan}')
                self.execute_plan(plan)
            else:
                self.get_logger().error('Failed to generate plan')

        except Exception as e:
            self.get_logger().error(f'Error processing command: {str(e)}')

    def generate_plan(self, command):
        """Generate a plan using LLM reasoning"""
        # Create a prompt for the LLM
        prompt = self.create_planning_prompt(command)

        try:
            # Use LLM to generate the plan
            # Note: In practice, you'd use your preferred LLM (OpenAI, Gemini, etc.)
            plan_json = self.llm_call(prompt)

            # Parse the plan from JSON
            plan = json.loads(plan_json)
            return plan

        except Exception as e:
            self.get_logger().error(f'Error generating plan: {str(e)}')
            return None

    def create_planning_prompt(self, command):
        """Create a structured prompt for cognitive planning"""
        prompt = f"""
        You are a cognitive planning system for a robot. Given the following command and context,
        generate a JSON plan that breaks down the task into executable actions.

        Command: "{command}"

        Robot Capabilities:
        {json.dumps(self.robot_capabilities, indent=2)}

        Known Locations:
        {json.dumps(list(self.known_locations.keys()), indent=2)}

        Known Objects:
        {json.dumps(list(self.known_objects.keys()), indent=2)}

        Environment Constraints:
        - The robot can navigate between rooms
        - The robot can pick up and place objects
        - The robot can detect and recognize objects

        Generate a JSON plan with the following structure:
        {{
            "command": "original command",
            "interpretation": "what the command means",
            "subtasks": [
                {{
                    "action": "action_name",
                    "parameters": {{"key": "value"}},
                    "description": "what this action does"
                }}
            ],
            "estimated_steps": number_of_actions
        }}

        Respond with ONLY the JSON, no other text.
        """

        return prompt

    def llm_call(self, prompt):
        """Make a call to the LLM (using OpenAI as an example)"""
        # This is a placeholder - in practice you'd use your preferred LLM
        # For this example, we'll simulate the response

        # In a real implementation, you might use:
        # response = openai.ChatCompletion.create(
        #     model="gpt-3.5-turbo",
        #     messages=[{"role": "user", "content": prompt}],
        #     temperature=0.1
        # )
        # return response.choices[0].message.content

        # For demonstration, return a simulated response
        return self.simulate_llm_response(prompt)

    def simulate_llm_response(self, prompt):
        """Simulate LLM response for demonstration purposes"""
        command = ""
        if "go to" in prompt or "navigate" in prompt:
            command = "go to kitchen"
            return json.dumps({
                "command": command,
                "interpretation": "Navigate to the kitchen location",
                "subtasks": [
                    {
                        "action": "navigate_to_pose",
                        "parameters": {"location": "kitchen"},
                        "description": "Move robot to kitchen"
                    }
                ],
                "estimated_steps": 1
            })
        elif "pick up" in prompt or "grab" in prompt:
            command = "pick up mug from kitchen"
            return json.dumps({
                "command": command,
                "interpretation": "Go to kitchen, find mug, and pick it up",
                "subtasks": [
                    {
                        "action": "navigate_to_pose",
                        "parameters": {"location": "kitchen"},
                        "description": "Move robot to kitchen"
                    },
                    {
                        "action": "detect_object",
                        "parameters": {"object_type": "mug"},
                        "description": "Locate mug in kitchen"
                    },
                    {
                        "action": "grasp_object",
                        "parameters": {"object_id": "mug_1"},
                        "description": "Grasp the detected mug"
                    }
                ],
                "estimated_steps": 3
            })
        else:
            return json.dumps({
                "command": "unknown command",
                "interpretation": "Unable to interpret command",
                "subtasks": [],
                "estimated_steps": 0
            })

    def execute_plan(self, plan):
        """Execute the generated plan step by step"""
        self.get_logger().info(f'Executing plan with {len(plan["subtasks"])} steps')

        for i, subtask in enumerate(plan['subtasks']):
            self.get_logger().info(f'Executing step {i+1}: {subtask["description"]}')

            success = self.execute_subtask(subtask)

            if not success:
                self.get_logger().error(f'Subtask failed: {subtask["description"]}')
                # Handle failure - maybe retry or abort
                break

        self.get_logger().info('Plan execution completed')

    def execute_subtask(self, subtask):
        """Execute a single subtask"""
        action = subtask['action']
        params = subtask['parameters']

        if action == 'navigate_to_pose':
            return self.execute_navigation(params)
        elif action == 'detect_object':
            return self.execute_detection(params)
        elif action == 'grasp_object':
            return self.execute_grasp(params)
        elif action == 'place_object':
            return self.execute_placement(params)
        else:
            self.get_logger().error(f'Unknown action: {action}')
            return False

    def execute_navigation(self, params):
        """Execute navigation action"""
        location_name = params.get('location')

        if location_name in self.known_locations:
            location = self.known_locations[location_name]

            # Create navigation goal
            goal = Pose()
            goal.position.x = location['x']
            goal.position.y = location['y']
            goal.position.z = 0.0

            # Set orientation (simplified)
            # In practice, you'd use quaternions
            self.get_logger().info(f'Navigating to {location_name} at ({location["x"]}, {location["y"]})')

            # Here you would actually call navigation services/actions
            # For simulation, we'll just return success
            return True
        else:
            self.get_logger().error(f'Unknown location: {location_name}')
            return False

    def execute_detection(self, params):
        """Execute object detection action"""
        object_type = params.get('object_type')

        self.get_logger().info(f'Detecting {object_type} in environment')

        # In practice, you'd call perception services
        # For simulation, return success if object exists
        if object_type in self.known_objects:
            self.get_logger().info(f'{object_type} detected successfully')
            return True
        else:
            self.get_logger().error(f'{object_type} not found')
            return False

    def execute_grasp(self, params):
        """Execute grasping action"""
        object_id = params.get('object_id')

        self.get_logger().info(f'Attempting to grasp {object_id}')

        # In practice, you'd call manipulation services
        # For simulation, return success
        self.get_logger().info(f'{object_id} grasped successfully')
        return True

    def execute_placement(self, params):
        """Execute placement action"""
        location = params.get('location', 'default')

        self.get_logger().info(f'Placing object at {location}')

        # In practice, you'd call manipulation services
        # For simulation, return success
        self.get_logger().info('Object placed successfully')
        return True

def main(args=None):
    rclpy.init(args=args)
    cognitive_planner = CognitivePlanningNode()

    try:
        rclpy.spin(cognitive_planner)
    except KeyboardInterrupt:
        pass
    finally:
        cognitive_planner.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Advanced Cognitive Planning with Context Awareness

### Context-Aware Planning

```python
class ContextAwarePlanner(CognitivePlanningNode):
    def __init__(self):
        super().__init__()

        # Initialize context tracking
        self.current_context = {
            'robot_state': 'idle',
            'last_known_position': {'x': 0, 'y': 0, 'theta': 0},
            'held_object': None,
            'visited_locations': [],
            'time_of_day': 'day'  # Could be determined from sensors
        }

        # Subscribe to robot state updates
        self.robot_state_sub = self.create_subscription(
            String,
            'robot_state',
            self.state_callback,
            10
        )

    def state_callback(self, msg):
        """Update internal state based on robot state messages"""
        try:
            state_data = json.loads(msg.data)
            self.current_context.update(state_data)
        except json.JSONDecodeError:
            self.get_logger().error('Invalid robot state message')

    def create_context_aware_prompt(self, command):
        """Create a prompt that includes current context"""
        prompt = f"""
        You are a cognitive planning system for a robot. Given the following command and current context,
        generate a detailed JSON plan that accounts for the robot's current state and environment.

        Command: "{command}"

        Current Context:
        {json.dumps(self.current_context, indent=2)}

        Robot Capabilities:
        {json.dumps(self.robot_capabilities, indent=2)}

        Known Locations:
        {json.dumps(self.known_locations, indent=2)}

        Known Objects:
        {json.dumps(self.known_objects, indent=2)}

        Environmental Factors:
        - Time of day: {self.current_context.get('time_of_day', 'unknown')}
        - Previously visited locations: {self.current_context.get('visited_locations', [])}

        Generate a JSON plan with the following structure:
        {{
            "command": "original command",
            "interpretation": "what the command means in current context",
            "context_considerations": ["factor1", "factor2"],
            "subtasks": [
                {{
                    "action": "action_name",
                    "parameters": {{"key": "value"}},
                    "description": "what this action does",
                    "context_dependency": "how this relates to current context"
                }}
            ],
            "estimated_steps": number_of_actions,
            "expected_outcomes": ["outcome1", "outcome2"]
        }}

        Respond with ONLY the JSON, no other text.
        """

        return prompt

    def generate_adaptive_plan(self, command):
        """Generate a plan that adapts to current context"""
        prompt = self.create_context_aware_prompt(command)

        try:
            plan_json = self.llm_call(prompt)
            plan = json.loads(plan_json)

            # Validate the plan against current context
            validated_plan = self.validate_plan_against_context(plan)

            return validated_plan

        except Exception as e:
            self.get_logger().error(f'Error generating adaptive plan: {str(e)}')
            return None

    def validate_plan_against_context(self, plan):
        """Validate plan against current context and adjust if necessary"""
        # Check if robot can execute the plan given current state
        if self.current_context.get('held_object') and any(
            task['action'] == 'grasp_object' for task in plan.get('subtasks', [])
        ):
            # Robot is already holding an object, can't grasp another
            self.get_logger().warn('Robot already holding object, adjusting plan')
            # Modify plan to place current object first
            new_subtasks = []
            # Add task to place held object
            new_subtasks.append({
                "action": "place_object",
                "parameters": {"location": "default"},
                "description": "Place currently held object",
                "context_dependency": "free gripper for new object"
            })
            # Add original tasks
            new_subtasks.extend(plan['subtasks'])
            plan['subtasks'] = new_subtasks

        return plan
```

## Handling Ambiguity and Clarification

### Interactive Planning with Clarification

```python
class InteractivePlanner(ContextAwarePlanner):
    def __init__(self):
        super().__init__()

        # Publisher for requesting clarification
        self.clarification_pub = self.create_publisher(
            String,
            'clarification_request',
            10
        )

    def generate_plan_with_clarification(self, command):
        """Generate plan and handle ambiguous commands with clarification"""
        prompt = self.create_ambiguity_check_prompt(command)

        try:
            response = self.llm_call(prompt)
            analysis = json.loads(response)

            if analysis.get('is_ambiguous', False):
                # Request clarification from user
                clarification_needed = analysis.get('clarification_questions', [])
                self.request_clarification(clarification_needed)

                # Wait for user response (in practice, you'd implement a callback mechanism)
                # For now, return None to indicate clarification is needed
                return None
            else:
                # Generate the actual plan
                return self.generate_adaptive_plan(command)

        except Exception as e:
            self.get_logger().error(f'Error in ambiguity handling: {str(e)}')
            return None

    def create_ambiguity_check_prompt(self, command):
        """Create a prompt to check for ambiguities in the command"""
        prompt = f"""
        Analyze the following command for potential ambiguities:

        Command: "{command}"

        Known Context:
        {json.dumps(self.current_context, indent=2)}

        Known Locations:
        {json.dumps(list(self.known_locations.keys()), indent=2)}

        Known Objects:
        {json.dumps(list(self.known_objects.keys()), indent=2)}

        Identify if the command has any of these issues:
        1. Unclear location reference
        2. Ambiguous object reference
        3. Missing critical information
        4. Conflicting with current context

        Respond with a JSON containing:
        {{
            "is_ambiguous": boolean,
            "clarification_questions": ["question1", "question2"],
            "potential_interpretations": ["interp1", "interp2"]
        }}

        Respond with ONLY the JSON, no other text.
        """

        return prompt

    def request_clarification(self, questions):
        """Request clarification from user"""
        for question in questions:
            self.get_logger().info(f'Clarification needed: {question}')

            # Publish clarification request
            clarification_msg = String()
            clarification_msg.data = f'Clarification needed: {question}'
            self.clarification_pub.publish(clarification_msg)
```

## Plan Execution Monitoring and Adaptation

### Execution Monitoring System

```python
class ExecutionMonitoringPlanner(InteractivePlanner):
    def __init__(self):
        super().__init__()

        # Plan execution tracking
        self.current_plan = None
        self.execution_progress = 0
        self.execution_log = []

        # Subscription to action feedback
        self.feedback_sub = self.create_subscription(
            String,
            'action_feedback',
            self.feedback_callback,
            10
        )

    def execute_plan_with_monitoring(self, plan):
        """Execute plan with real-time monitoring and adaptation"""
        self.current_plan = plan
        self.execution_progress = 0
        self.execution_log = []

        self.get_logger().info(f'Starting execution of plan with {len(plan["subtasks"])} tasks')

        for i, subtask in enumerate(plan['subtasks']):
            self.get_logger().info(f'Executing step {i+1}/{len(plan["subtasks"])}: {subtask["description"]}')

            # Log execution start
            self.execution_log.append({
                'step': i,
                'action': subtask['action'],
                'status': 'started',
                'timestamp': self.get_clock().now().seconds_nanoseconds()
            })

            success = self.execute_monitored_subtask(subtask)

            if success:
                self.execution_log[-1]['status'] = 'completed'
                self.execution_progress = (i + 1) / len(plan['subtasks'])
            else:
                self.execution_log[-1]['status'] = 'failed'
                self.get_logger().error(f'Step {i+1} failed: {subtask["description"]}')

                # Attempt recovery
                if self.attempt_recovery(subtask, i, plan):
                    continue
                else:
                    self.get_logger().error('Recovery failed, aborting plan')
                    break

        self.get_logger().info('Plan execution completed or aborted')

    def execute_monitored_subtask(self, subtask):
        """Execute subtask with monitoring"""
        # In a real implementation, you'd have timeouts and detailed feedback
        # For simulation, we'll just call the original method
        return self.execute_subtask(subtask)

    def feedback_callback(self, msg):
        """Handle feedback from action execution"""
        try:
            feedback_data = json.loads(msg.data)

            # Update execution log with feedback
            if self.execution_log:
                latest_entry = self.execution_log[-1]
                latest_entry.update(feedback_data)

                # Check if this indicates completion or failure
                if feedback_data.get('status') == 'completed':
                    self.get_logger().info(f'Task completed: {latest_entry["action"]}')
                elif feedback_data.get('status') == 'failed':
                    self.get_logger().error(f'Task failed: {latest_entry["action"]}')

        except json.JSONDecodeError:
            self.get_logger().error('Invalid feedback message format')

    def attempt_recovery(self, failed_subtask, step_index, plan):
        """Attempt to recover from subtask failure"""
        self.get_logger().info(f'Attempting recovery for failed task: {failed_subtask["description"]}')

        # Strategies for recovery:
        # 1. Retry with different parameters
        # 2. Skip and continue (if not critical)
        # 3. Abort and report failure
        # 4. Modify plan and restart

        recovery_strategy = self.select_recovery_strategy(failed_subtask, step_index, plan)

        if recovery_strategy == 'retry':
            # Modify parameters and retry
            modified_task = self.modify_task_for_retry(failed_subtask)
            return self.execute_monitored_subtask(modified_task)
        elif recovery_strategy == 'skip':
            # Skip this task and continue
            self.get_logger().info('Skipping failed task and continuing')
            return True
        elif recovery_strategy == 'modify_plan':
            # Regenerate plan excluding the problematic part
            remaining_tasks = plan['subtasks'][step_index+1:]
            if remaining_tasks:
                new_plan = {
                    'command': plan['command'],
                    'interpretation': plan['interpretation'],
                    'subtasks': remaining_tasks
                }
                self.get_logger().info('Regenerating plan for remaining tasks')
                self.execute_plan_with_monitoring(new_plan)
                return True
            else:
                return False
        else:
            # Abort
            return False

    def select_recovery_strategy(self, failed_subtask, step_index, plan):
        """Select appropriate recovery strategy based on failure type"""
        # This would analyze the type of failure and select best strategy
        # For now, return a default strategy
        return 'retry'  # Default to retry

    def modify_task_for_retry(self, subtask):
        """Modify task parameters for retry attempt"""
        # Add some variation to parameters
        modified_task = subtask.copy()

        if 'parameters' in modified_task:
            # For navigation tasks, might try a slightly different position
            if modified_task['action'] == 'navigate_to_pose':
                params = modified_task['parameters']
                if 'location' in params and params['location'] in self.known_locations:
                    original_loc = self.known_locations[params['location']]
                    # Add small offset
                    modified_task['parameters'] = {
                        'x': original_loc['x'] + 0.1,
                        'y': original_loc['y'] + 0.1,
                        'theta': original_loc['theta']
                    }

        return modified_task
```

## Performance Optimization and Caching

### Plan Caching and Reuse

```python
import hashlib
from functools import lru_cache

class OptimizedCognitivePlanner(ExecutionMonitoringPlanner):
    def __init__(self):
        super().__init__()

        # Plan cache to avoid regenerating similar plans
        self.plan_cache = {}
        self.cache_size_limit = 100

    @lru_cache(maxsize=50)
    def cached_llm_call(self, prompt_hash, prompt):
        """Cached LLM calls to avoid repeated processing of similar prompts"""
        return self.llm_call(prompt)

    def generate_plan_optimized(self, command):
        """Generate plan with caching and optimization"""
        # Create a hash of the command and relevant context
        context_key = self.get_context_signature()
        cache_key = hashlib.md5(f"{command}_{context_key}".encode()).hexdigest()

        # Check if plan exists in cache
        if cache_key in self.plan_cache:
            self.get_logger().info('Retrieved plan from cache')
            return self.plan_cache[cache_key]

        # Generate new plan
        plan = self.generate_adaptive_plan(command)

        # Cache the plan if successful
        if plan and len(self.plan_cache) < self.cache_size_limit:
            self.plan_cache[cache_key] = plan

        return plan

    def get_context_signature(self):
        """Get a signature of the current context for caching"""
        # Include relevant context elements that affect planning
        relevant_context = {
            'robot_state': self.current_context.get('robot_state'),
            'held_object': self.current_context.get('held_object'),
            'last_known_position': self.current_context.get('last_known_position')
        }
        return hashlib.md5(str(relevant_context).encode()).hexdigest()

    def cleanup_cache(self):
        """Periodically clean up the cache"""
        if len(self.plan_cache) > self.cache_size_limit * 0.8:
            # Remove oldest entries (in a real system, you'd track access times)
            keys_to_remove = list(self.plan_cache.keys())[:len(self.plan_cache)//4]
            for key in keys_to_remove:
                del self.plan_cache[key]
```

## Best Practices for Cognitive Planning

### Robustness Considerations
1. **Fail-Safe Mechanisms**: Always have fallback plans
2. **Context Validation**: Verify plans against current state
3. **Resource Constraints**: Consider computational and physical limitations
4. **Safety Checks**: Ensure all actions are safe to execute

### Performance Optimization
1. **Caching**: Cache frequently used plans and responses
2. **Parallel Execution**: Execute independent tasks in parallel when possible
3. **Early Termination**: Stop execution when goal is achieved early
4. **Adaptive Resolution**: Adjust planning detail based on task complexity

### Human-Robot Interaction
1. **Explainability**: Provide explanations for robot actions
2. **Feedback Mechanisms**: Allow users to correct robot behavior
3. **Confidence Indicators**: Show robot's confidence in its decisions
4. **Graceful Degradation**: Handle failures gracefully

## Troubleshooting Cognitive Planning

### Common Issues
- **Misinterpretation**: LLM misinterprets commands
- **Context Drift**: Plan becomes invalid due to changing context
- **Execution Failures**: Actions fail during execution
- **Performance**: Planning takes too long for real-time applications

### Debugging Strategies
- **Log Analysis**: Comprehensive logging of planning and execution
- **Plan Visualization**: Visualize generated plans for debugging
- **Context Monitoring**: Track context changes that affect plans
- **A/B Testing**: Compare different planning approaches

## Summary

Cognitive planning using LLMs represents a powerful approach to creating flexible, adaptable robot systems that can interpret natural language commands and execute complex tasks. By combining LLM reasoning with ROS 2 action execution, robots can perform tasks that weren't explicitly programmed, adapting to new situations and environments.

The key to successful cognitive planning lies in proper context awareness, robust execution monitoring, and graceful handling of ambiguities and failures. As LLMs continue to improve, cognitive planning systems will become increasingly sophisticated, enabling more natural and capable human-robot interaction.

In the next lesson, we'll build a complete capstone project featuring an autonomous humanoid robot that responds to voice commands using the techniques we've learned.