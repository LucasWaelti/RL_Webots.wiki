## Overview 
The goal of this repository is to show how **Reinforcement Learning (RL)** can be used within [Webots](https://cyberbotics.com/) to train agents to solve a given task. 

The code presented in this repository was adapted from a semester project at the [Distributed Intelligent Systems and Algorithms Laboratory (DISAL)](https://www.epfl.ch/labs/disal/). A summary of the project can be found [here](https://disalw3.epfl.ch/teaching/student_projects/ay_2019-20/ws/DISAL-SP133_summary.pdf). 

The part presented here is about **Deep Reinforcement Learning**, leveraging **Policy Gradient** to train a fully connected, feed forward neural network to solve a simple **obstacle avoidance task** on a **continuous action space** with a Khepera IV robot. 

The project was entirely implemented in C++ and relies on [libtorch](https://pytorch.org/cppdocs/), [PyTorch](https://pytorch.org/)'s C++ API. 

## Reinforcement Learning
The algorithm used here is [Vanilla Policy Gradient (VPG)](https://spinningup.openai.com/en/latest/algorithms/vpg.html). The implementation was inspired from [OpenAI's Spinning up website](https://spinningup.openai.com/en/latest/index.html), which provides comprehensive introductory material to the field of Deep Reinforcement Learning as well as numerous references to relevant papers. 

## Task
In this project, a [Khepera IV robot](https://cyberbotics.com/doc/guide/khepera4) is trained to learn obstacle avoidance. A neural network is given the state of the robot, namely the reading of the Infrared Sensors surrounding the robot as well as the current motor speeds, and provides direct speed commands to control the robot. 