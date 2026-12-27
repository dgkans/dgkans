<h1 align="center">Hi 👋 I'm Gaurav Desai</h1><p align="center">
  <strong>Robotics Software Engineer</strong><br>
  Perception · Motion planning · Robot learning · Multi-robot systems
</p><p align="center">
  <a href="https://robotics.gdrobot.workers.dev/"><strong>Robotics portfolio ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/gaurav-desai-9bb562289/">LinkedIn</a>
</p><p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,python,ros,pytorch,linux,cmake" height="42" alt="C++, Python, ROS, PyTorch, Linux and CMake">
</p>I build robotics software in C++ and Python. My favorite part is finding out where a good plan breaks down. What happens when a robot stalls halfway through an aisle, or a gripper closes a few centimeters short of a cube?

I use simulation and recorded sensor data to reproduce those failures and test what helps.
Robotics projects
FleetIQ · Coordinating warehouse robots
Two robots approach a narrow aisle from opposite ends. I built a coordinator that holds one robot outside until it can confirm the other has fully cleared the aisle. If a robot falls behind, the fleet can replan.

Across three Gazebo scenarios, the robots completed 39 of 70 jobs with coordination, compared with 10 of 70 using independent navigation.

C++17 ROS 2 Jazzy Nav2 Gazebo Space-time A* Conflict-Based Search
ManipulationAI · Learning to pick and place
I trained two policies on 200 demonstrations of a simulated Panda arm. One-step behavior cloning predicted individual commands more accurately offline, but Action Chunking with Transformers (ACT) completed more pick-and-place tasks.

ACT succeeded in 30/30 held-out scenes with familiar cube positions for each of two training seeds. When I moved the cube to an unseen region, those scores fell to 10/30 and 11/30.

Python PyTorch LeRobot MuJoCo Imitation learning ROS 2
RoboMotion · Planning and controlling a robot arm
I implemented forward and inverse kinematics, collision-aware motion planning and a 500 Hz torque controller for a simulated 7-DOF Franka Panda. RRT-Connect solved all 96 held-out planning problems. RRT solved 79.

C++17 Eigen MuJoCo RRT-Connect PD control Gravity compensation
FusionTrack3D · Tracking objects in 3D
I combined camera detections with LiDAR measurements to estimate where vehicles and pedestrians were and track them as the sensor platform moved. On two held-out scenes in nuScenes mini, I compared two ways of estimating object positions using the same set of detections. Mean absolute error fell from 2.23 m with a simple median baseline to 1.32 m with my object-center estimate.

Python YOLO11n ONNX Runtime Camera–LiDAR fusion Kalman filtering Hungarian assignment
Software engineering
My backend work includes trading pipelines handling 5M+ messages a day. I also built TradeGuard, a Python and FastAPI gateway that checks AI-generated orders against risk limits before execution.

Software portfolio · TradeGuard demo
🔭 Away from the keyboard, I love astronomy.
<details>
<summary>GitHub activity</summary><p align="center">
  <img src="https://streak-stats.demolab.com?user=dgkans&amp;theme=tokyonight&amp;hide_border=true" alt="Gaurav's GitHub contribution streak">
  <br>
  <img src="https://komarev.com/ghpvc/?username=dgkans&amp;label=Profile%20views&amp;color=0e75b6&amp;style=flat" alt="Profile views">
</p></details>
