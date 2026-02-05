---
sidebar_position: 2
---

# Voice-to-Action: Using OpenAI Whisper for Voice Commands

## Introduction to Voice-to-Action Systems

Voice-to-action systems bridge the gap between natural language understanding and robotic action execution. By integrating speech recognition with robot control systems, we can create intuitive interfaces that allow users to command robots using natural language. OpenAI Whisper provides state-of-the-art speech recognition capabilities that can be leveraged for robotics applications.

## Architecture of Voice-to-Action Systems

The voice-to-action pipeline consists of several interconnected components:

```
Audio Input → Speech Recognition → Natural Language Processing → Action Planning → Robot Execution
```

Each component plays a crucial role in transforming spoken commands into physical robot actions.

## OpenAI Whisper for Robotics

### Why Whisper for Robotics?

OpenAI Whisper offers several advantages for robotics applications:

- **Multilingual Support**: Understand commands in multiple languages
- **Robustness**: Performs well in noisy environments
- **Accuracy**: State-of-the-art transcription accuracy
- **Open Source**: Access to various model sizes and configurations
- **Real-time Capability**: Can be optimized for real-time applications

### Whisper Model Variants

Whisper comes in several sizes optimized for different use cases:

- **tiny**: 39M parameters, fastest inference
- **base**: 74M parameters, good balance of speed and accuracy
- **small**: 244M parameters, improved accuracy
- **medium**: 769M parameters, high accuracy
- **large**: 1550M parameters, highest accuracy

For robotics applications, the choice depends on computational resources and real-time requirements.

## Implementing Whisper Integration

### Basic Whisper Integration

```python
import whisper
import torch
import numpy as np
import rospy
from std_msgs.msg import String
from geometry_msgs.msg import Twist

class VoiceToActionNode:
    def __init__(self):
        # Initialize Whisper model
        self.model = whisper.load_model("base")  # Choose appropriate size

        # ROS initialization
        rospy.init_node('voice_to_action')

        # Publishers and subscribers
        self.audio_sub = rospy.Subscriber('/audio_input', AudioData, self.audio_callback)
        self.command_pub = rospy.Publisher('/robot_command', String, queue_size=10)
        self.velocity_pub = rospy.Publisher('/cmd_vel', Twist, queue_size=10)

        # Voice activity detection
        self.vad_threshold = 0.01
        self.is_listening = False

        rospy.loginfo("Voice-to-Action node initialized")

    def audio_callback(self, audio_data):
        """Process incoming audio data"""
        # Convert audio data to numpy array
        audio_np = np.frombuffer(audio_data.data, dtype=np.int16).astype(np.float32)
        audio_np /= 32768.0  # Normalize to [-1, 1]

        # Check for voice activity
        if self.detect_voice_activity(audio_np):
            rospy.loginfo("Voice activity detected, processing...")

            # Transcribe audio using Whisper
            result = self.model.transcribe(audio_np, fp16=torch.cuda.is_available())
            transcription = result['text'].strip()

            if transcription:
                rospy.loginfo(f"Transcribed: {transcription}")
                self.process_command(transcription)

    def detect_voice_activity(self, audio_data):
        """Simple voice activity detection based on energy threshold"""
        energy = np.mean(np.abs(audio_data))
        return energy > self.vad_threshold

    def process_command(self, transcription):
        """Process transcribed text and generate robot actions"""
        # Normalize transcription
        command = transcription.lower().strip()

        # Map natural language to robot actions
        action = self.parse_natural_language(command)

        if action:
            self.execute_action(action)
            self.command_pub.publish(command)

    def parse_natural_language(self, text):
        """Parse natural language commands into structured actions"""
        # Dictionary of command patterns
        command_patterns = {
            'move_forward': ['go forward', 'move ahead', 'go straight', 'move forward'],
            'move_backward': ['go back', 'move backward', 'go backwards'],
            'turn_left': ['turn left', 'rotate left', 'spin left'],
            'turn_right': ['turn right', 'rotate right', 'spin right'],
            'stop': ['stop', 'halt', 'cease', 'pause'],
            'pick_object': ['pick', 'grab', 'take', 'lift', 'collect'],
            'place_object': ['place', 'put', 'drop', 'release', 'set down'],
            'navigate_to': ['go to', 'move to', 'navigate to', 'travel to']
        }

        # Find matching command
        for action, patterns in command_patterns.items():
            for pattern in patterns:
                if pattern in text:
                    # Extract additional parameters if available
                    params = self.extract_parameters(text, pattern)
                    return {'action': action, 'params': params}

        # If no pattern matches, return None
        rospy.logwarn(f"Unknown command: {text}")
        return None

    def extract_parameters(self, text, matched_pattern):
        """Extract additional parameters from the command"""
        params = {}

        # Extract location targets
        if 'to' in text:
            # Example: "go to kitchen" -> location: kitchen
            target_location = text.split(matched_pattern)[-1].strip()
            if target_location:
                params['target_location'] = target_location.strip()

        # Extract object targets
        if any(obj_word in text for obj_word in ['red', 'blue', 'green', 'big', 'small']):
            # Example: "pick red cup" -> object: red cup
            params['target_object'] = text.replace(matched_pattern, '').strip()

        return params

    def execute_action(self, action_dict):
        """Execute the parsed action on the robot"""
        action = action_dict['action']
        params = action_dict.get('params', {})

        rospy.loginfo(f"Executing action: {action} with params: {params}")

        if action == 'move_forward':
            self.move_robot(linear_x=0.5, angular_z=0.0)
        elif action == 'move_backward':
            self.move_robot(linear_x=-0.5, angular_z=0.0)
        elif action == 'turn_left':
            self.move_robot(linear_x=0.0, angular_z=0.5)
        elif action == 'turn_right':
            self.move_robot(linear_x=0.0, angular_z=-0.5)
        elif action == 'stop':
            self.stop_robot()
        elif action == 'navigate_to':
            if 'target_location' in params:
                self.navigate_to_location(params['target_location'])
        # Additional actions can be implemented here

    def move_robot(self, linear_x=0.0, angular_z=0.0):
        """Send velocity commands to robot"""
        cmd_vel = Twist()
        cmd_vel.linear.x = linear_x
        cmd_vel.angular.z = angular_z
        self.velocity_pub.publish(cmd_vel)

    def stop_robot(self):
        """Stop robot movement"""
        cmd_vel = Twist()
        cmd_vel.linear.x = 0.0
        cmd_vel.angular.z = 0.0
        self.velocity_pub.publish(cmd_vel)

    def navigate_to_location(self, location):
        """Navigate to a specific location"""
        # This would typically interface with navigation stack
        rospy.loginfo(f"Navigating to {location}")
        # Implementation would depend on navigation system used
```

## Advanced Voice Command Processing

### Intent Recognition with Context

```python
import spacy
from transformers import pipeline

class AdvancedVoiceProcessor:
    def __init__(self):
        # Load spaCy model for natural language processing
        try:
            self.nlp = spacy.load("en_core_web_sm")
        except OSError:
            rospy.logwarn("spaCy English model not found. Install with: python -m spacy download en_core_web_sm")
            self.nlp = None

        # Initialize Hugging Face pipeline for question answering
        self.qa_pipeline = pipeline("question-answering")

        # Define robot capabilities
        self.robot_capabilities = {
            'navigation': ['move', 'go', 'navigate', 'travel', 'walk', 'drive'],
            'manipulation': ['pick', 'grab', 'take', 'place', 'put', 'drop'],
            'interaction': ['greet', 'hello', 'hi', 'speak', 'talk'],
            'monitoring': ['see', 'look', 'find', 'detect', 'recognize']
        }

    def advanced_parse_command(self, text):
        """Advanced command parsing using NLP techniques"""
        if not self.nlp:
            return self.basic_parse_command(text)

        doc = self.nlp(text)

        # Extract entities and dependencies
        entities = [(ent.text, ent.label_) for ent in doc.ents]
        tokens = [(token.text, token.pos_, token.dep_) for token in doc]

        # Determine intent based on verb patterns
        intent = self.identify_intent(doc)

        # Extract action parameters
        params = self.extract_advanced_parameters(doc, entities)

        return {
            'intent': intent,
            'entities': entities,
            'tokens': tokens,
            'parameters': params
        }

    def identify_intent(self, doc):
        """Identify the main intent of the command"""
        # Look for main verbs that indicate robot actions
        for token in doc:
            if token.pos_ == "VERB":
                for capability, verbs in self.robot_capabilities.items():
                    if token.lemma_ in verbs:
                        return capability

        # Default to navigation if no specific capability found
        return 'navigation'

    def extract_advanced_parameters(self, doc, entities):
        """Extract detailed parameters from command"""
        params = {}

        # Extract locations from entities
        for entity_text, entity_label in entities:
            if entity_label in ['LOC', 'GPE']:  # Location or geopolitical entity
                params['target_location'] = entity_text

        # Extract objects from noun chunks
        for chunk in doc.noun_chunks:
            if any(word.pos_ in ['NOUN', 'PROPN'] for word in chunk):
                # Check if this is a target object
                if any(token.text in ['the', 'a', 'an', 'red', 'blue', 'green'] for token in chunk):
                    params['target_object'] = chunk.text

        # Extract numerical values
        for token in doc:
            if token.pos_ == 'NUM':
                try:
                    params['numeric_value'] = float(token.text)
                except ValueError:
                    pass

        return params
```

## Real-time Voice Processing Pipeline

### Streaming Audio Processing

```python
import pyaudio
import wave
import threading
import queue
import time

class StreamingVoiceProcessor:
    def __init__(self):
        # Audio parameters
        self.format = pyaudio.paInt16
        self.channels = 1
        self.rate = 16000  # Whisper expects 16kHz
        self.chunk = 1024
        self.audio_queue = queue.Queue()

        # Initialize Whisper model
        self.model = whisper.load_model("base")

        # Voice activity detection parameters
        self.energy_threshold = 0.01
        self.silence_threshold = 0.5  # seconds of silence to trigger processing
        self.recording_timeout = 5.0   # maximum recording time

        # Initialize PyAudio
        self.audio = pyaudio.PyAudio()

        # Start audio stream
        self.stream = self.audio.open(
            format=self.format,
            channels=self.channels,
            rate=self.rate,
            input=True,
            frames_per_buffer=self.chunk
        )

        # Start processing thread
        self.processing_thread = threading.Thread(target=self.process_audio_stream)
        self.processing_thread.daemon = True
        self.processing_thread.start()

    def process_audio_stream(self):
        """Continuously process audio stream"""
        recording = []
        silence_count = 0
        recording_active = False

        while True:
            # Read audio chunk
            data = self.stream.read(self.chunk, exception_on_overflow=False)
            audio_chunk = np.frombuffer(data, dtype=np.int16).astype(np.float32) / 32768.0

            # Calculate energy
            energy = np.mean(np.abs(audio_chunk))

            if energy > self.energy_threshold:
                # Voice activity detected
                recording.append(audio_chunk)
                silence_count = 0
                recording_active = True
                rospy.logdebug("Recording...")
            elif recording_active:
                # In a potential silence period
                silence_count += self.chunk / self.rate  # Add time in seconds
                recording.append(audio_chunk)  # Continue recording briefly

                if silence_count > self.silence_threshold or len(recording) > self.rate * self.recording_timeout:
                    # End of speech detected or timeout reached
                    if len(recording) > self.rate * 0.5:  # Minimum 0.5 seconds of audio
                        # Process the recorded audio
                        full_audio = np.concatenate(recording)
                        self.process_recording(full_audio)

                    # Reset for next recording
                    recording = []
                    silence_count = 0
                    recording_active = False
                    rospy.logdebug("Finished recording")

    def process_recording(self, audio_data):
        """Process a complete audio recording"""
        try:
            # Transcribe with Whisper
            result = self.model.transcribe(audio_data, fp16=torch.cuda.is_available())
            transcription = result['text'].strip()

            if transcription:
                rospy.loginfo(f"Transcribed: {transcription}")

                # Process the command
                self.process_command(transcription)

        except Exception as e:
            rospy.logerr(f"Error processing recording: {e}")

    def process_command(self, transcription):
        """Process the transcribed command (implement based on your needs)"""
        # This would call your command parsing and execution logic
        pass

    def shutdown(self):
        """Clean shutdown of audio processing"""
        self.stream.stop_stream()
        self.stream.close()
        self.audio.terminate()
```

## Integration with ROS 2

### Complete ROS 2 Node Implementation

```python
import rclpy
from rclpy.node import Node
from rclpy.qos import QoSProfile
from std_msgs.msg import String
from geometry_msgs.msg import Twist
from sensor_msgs.msg import AudioData
import whisper
import torch
import numpy as np

class WhisperVoiceController(Node):
    def __init__(self):
        super().__init__('whisper_voice_controller')

        # Initialize Whisper model
        self.model = whisper.load_model("base")

        # Create publishers
        self.cmd_vel_publisher = self.create_publisher(Twist, 'cmd_vel', 10)
        self.response_publisher = self.create_publisher(String, 'voice_response', 10)

        # Create subscriber for audio (or implement audio capture)
        self.audio_subscription = self.create_subscription(
            AudioData,
            'audio_input',
            self.audio_callback,
            QoSProfile(depth=10)
        )

        # Voice activity detection
        self.energy_threshold = 0.01
        self.consecutive_silent_chunks = 0
        self.max_silent_chunks = 10  # Adjust based on sample rate and chunk size

        self.get_logger().info('Whisper Voice Controller initialized')

    def audio_callback(self, msg):
        """Process audio input from microphone"""
        try:
            # Convert audio data to numpy array
            audio_np = np.frombuffer(msg.data, dtype=np.int16).astype(np.float32)
            audio_np /= 32768.0  # Normalize to [-1, 1]

            # Perform voice activity detection
            energy = np.mean(np.abs(audio_np))

            if energy > self.energy_threshold:
                # Voice detected, accumulate audio for processing
                self.process_audio_segment(audio_np)
            else:
                self.consecutive_silent_chunks += 1

        except Exception as e:
            self.get_logger().error(f'Error processing audio: {e}')

    def process_audio_segment(self, audio_segment):
        """Process a segment of audio and recognize speech"""
        try:
            # For simplicity, we'll process this segment immediately
            # In a real implementation, you might buffer segments until
            # a complete utterance is detected

            # Transcribe audio using Whisper
            result = self.model.transcribe(audio_segment, fp16=torch.cuda.is_available())
            transcription = result['text'].strip()

            if transcription:
                self.get_logger().info(f'Recognized: "{transcription}"')

                # Process the recognized command
                self.process_voice_command(transcription)

        except Exception as e:
            self.get_logger().error(f'Error in speech recognition: {e}')

    def process_voice_command(self, command):
        """Process the recognized voice command"""
        # Normalize the command
        command_lower = command.lower()

        # Define command mappings
        if any(move_cmd in command_lower for move_cmd in ['forward', 'ahead', 'straight']):
            self.move_forward()
        elif any(move_cmd in command_lower for move_cmd in ['backward', 'back', 'reverse']):
            self.move_backward()
        elif any(turn_cmd in command_lower for turn_cmd in ['left', 'port']):
            self.turn_left()
        elif any(turn_cmd in command_lower for turn_cmd in ['right', 'starboard']):
            self.turn_right()
        elif 'stop' in command_lower or 'halt' in command_lower:
            self.stop_robot()
        elif 'hello' in command_lower or 'hi' in command_lower:
            self.greet_user()
        else:
            self.get_logger().info(f'Command not recognized: {command}')
            response_msg = String()
            response_msg.data = f"I didn't understand: {command}"
            self.response_publisher.publish(response_msg)

    def move_forward(self):
        """Move robot forward"""
        twist = Twist()
        twist.linear.x = 0.5  # Adjust speed as needed
        self.cmd_vel_publisher.publish(twist)
        self.get_logger().info('Moving forward')

    def move_backward(self):
        """Move robot backward"""
        twist = Twist()
        twist.linear.x = -0.5  # Adjust speed as needed
        self.cmd_vel_publisher.publish(twist)
        self.get_logger().info('Moving backward')

    def turn_left(self):
        """Turn robot left"""
        twist = Twist()
        twist.angular.z = 0.5  # Adjust speed as needed
        self.cmd_vel_publisher.publish(twist)
        self.get_logger().info('Turning left')

    def turn_right(self):
        """Turn robot right"""
        twist = Twist()
        twist.angular.z = -0.5  # Adjust speed as needed
        self.cmd_vel_publisher.publish(twist)
        self.get_logger().info('Turning right')

    def stop_robot(self):
        """Stop robot movement"""
        twist = Twist()
        twist.linear.x = 0.0
        twist.angular.z = 0.0
        self.cmd_vel_publisher.publish(twist)
        self.get_logger().info('Robot stopped')

    def greet_user(self):
        """Greet the user"""
        response_msg = String()
        response_msg.data = "Hello! How can I assist you today?"
        self.response_publisher.publish(response_msg)
        self.get_logger().info('Greeting user')

def main(args=None):
    rclpy.init(args=args)

    voice_controller = WhisperVoiceController()

    try:
        rclpy.spin(voice_controller)
    except KeyboardInterrupt:
        pass
    finally:
        voice_controller.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Performance Optimization

### Optimizing Whisper for Real-time Applications

```python
class OptimizedWhisperProcessor:
    def __init__(self, model_size="base"):
        # Use CPU if GPU not available
        self.device = "cuda" if torch.cuda.is_available() else "cpu"

        # Load model onto appropriate device
        self.model = whisper.load_model(model_size).to(self.device)

        # Set model to evaluation mode
        self.model.eval()

        # Warm up the model
        self.warmup()

    def warmup(self):
        """Warm up the model with dummy input"""
        dummy_audio = np.zeros(int(16000 * 2))  # 2 seconds of silence
        try:
            self.model.transcribe(dummy_audio)
        except:
            pass  # Expected to produce empty result

    def transcribe_optimized(self, audio_data):
        """Optimized transcription with performance considerations"""
        with torch.no_grad():  # Disable gradient computation
            result = self.model.transcribe(
                audio_data,
                fp16=(self.device == "cuda"),  # Use fp16 on GPU
                language="en",  # Specify language if known
                task="transcribe"
            )
        return result
```

## Best Practices for Voice-to-Action Systems

### Accuracy Improvements
1. **Microphone Quality**: Use high-quality microphones for better audio input
2. **Noise Reduction**: Implement noise reduction algorithms
3. **Context Awareness**: Use contextual information to disambiguate commands
4. **Confirmation**: Ask for confirmation on critical commands

### Performance Considerations
1. **Model Selection**: Choose appropriate model size for your hardware
2. **Batch Processing**: Process audio in chunks when possible
3. **Caching**: Cache frequent command interpretations
4. **Fallback Mechanisms**: Have fallback options when recognition fails

### Privacy and Security
1. **Local Processing**: Process sensitive commands locally when possible
2. **Data Encryption**: Encrypt audio data in transit
3. **Access Control**: Implement proper authentication for voice commands
4. **Audit Logging**: Log voice command execution for security review

## Troubleshooting Common Issues

### Audio Quality Problems
- **Background Noise**: Implement noise suppression filters
- **Echo Cancellation**: Use acoustic echo cancellation for speaker feedback
- **Clipping**: Monitor audio levels to prevent clipping

### Recognition Accuracy
- **Model Selection**: Choose appropriate model size for accuracy needs
- **Audio Preprocessing**: Apply proper normalization and filtering
- **Language Mismatch**: Ensure model language matches user language

### Real-time Performance
- **Hardware Acceleration**: Utilize GPU acceleration when available
- **Model Quantization**: Consider quantized models for faster inference
- **Streaming Processing**: Implement streaming for reduced latency

## Summary

Voice-to-action systems using OpenAI Whisper enable natural human-robot interaction by converting spoken commands into robot actions. The integration requires careful consideration of audio processing, speech recognition, natural language understanding, and robot control. With proper implementation, these systems can provide intuitive interfaces that make robots accessible to non-technical users.

In the next lesson, we'll explore cognitive planning using LLMs to translate natural language commands into sequences of ROS 2 actions.