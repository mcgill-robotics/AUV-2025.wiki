This page of the Wiki is meant for non-software members who wish to learn more about how all this agglomerate of files works. You are also welcome to read this if you are a software member. However, this explanation alone does not provide enough knowledge to contribute to solving software problems.

# Table of Contents
- [Docker](#docker)
- [ROS](#ros)
- [Simulation](#simulation)


# Docker
Docker is a tool that allows you to package an application with everything it needs to run—like its own mini-environment—into something called a container. This container can run consistently on any computer, regardless of the underlying system, so you don’t have to worry about compatibility issues. It’s a way to ensure that "it works on my machine" actually means it will work anywhere.

To create these containers, Docker uses images, which are like blueprints that define what the container should include—such as the operating system, application, and any necessary files or configurations. You can start with an existing image, run it as a container, make any changes you want (like installing software or tweaking settings), and then save those changes as a new image. This way, you can create and share customized environments that work the same way everywhere.

The benefits of using Docker include ensuring consistency across different environments, isolating applications to prevent interference, and making it easy to move applications between systems. Docker containers are also more resource-efficient compared to traditional virtual machines, allowing for faster startup times and better use of system resources.

The major downside with Docker, is the huge learning curve, especially if you’re new to concepts like images and containers.

# ROS
ROS, or Robot Operating System, is like the nervous system and communication network of a robot. Just like how your body has nerves that carry messages from your brain to your muscles and back, ROS connects different parts of a robot—its sensors, actuators, and control algorithms—so they can all communicate and work together.

Imagine ROS as a well-organized factory where different departments (like sensors, motors, and controllers) need to talk to each other to get things done. Each department (called a node in ROS) has its own job, like gathering data, processing information, or making decisions. The factory uses a messaging system (ROS topics) to send and receive updates, so every department knows what’s happening and can respond accordingly.

ROS also has a blueprint system (packages) where all the tools, libraries, and programs a robot might need are stored. If you want to teach a robot a new skill or give it new abilities, you can add or modify these packages.

# Simulation
To test our code, we developed a simulation using Unity, a popular game development platform. Just like in video games, we can create scripts and design 3D objects in Unity to behave the way we want. This allows us to model a virtual environment where we can test our robotic systems without needing to interact with the real world.

Unity has a specific tool for robotics that enables us to connect our simulation directly to the code we’ve written in ROS (Robot Operating System). This connection lets Unity and ROS exchange data in real-time. Using C# scripts in Unity, we can simulate a real-life environment, including all the sensors and actuators our robot might have.

For example, suppose we want our robot to move to a specific position. In the simulation, the robot's current position is sent from Unity to our ROS code. ROS then calculates how much effort the thrusters need to apply to move the robot towards the target position. This command is sent back to Unity, which updates the robot's position in the virtual environment accordingly.

This setup allows us to test whether our code behaves as expected in a controlled, simulated environment. However, it's important to note that our simulation isn’t perfectly realistic. Just because our robot behaves correctly in the simulation doesn’t guarantee it will work the same way in the real world. Still, it’s a valuable step in the development process, giving us confidence that our code is on the right track.
