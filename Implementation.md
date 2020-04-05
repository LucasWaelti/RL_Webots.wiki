The controller can be run in two modes: 
* *"training"* mode
* *"eval"* mode

This is defined by the argument provided to the controller. The controller will load the model if available or create a new randomly initialized one otherwise. 

In *eval* mode, the controller starts and uses the model to control the robot indefinitely. 

In *training* mode, the whole training pipeline is activated. In this case, the robot will achieve a series of trials (referred to as "rollouts" in the code) during which experiences will be stored in the form of "episodes" at each time step and used at the end of each trial to train the policy network as well as the value function estimator's network. 
At each time step, following actions are taken:
1. The state of the robot is measured.
2. The associated reward is computed. 
3. The policy is fed the current state and produces an action.
4. The generated action is sent to the motors. 
5. The state and action are stored in an "episode". 
6. If the timeout is reached or if a collision is detected, the trial is terminated, the last pieces of information are stored and the network is trained on the collected data during the trial. 
7. If point 6 was true, the simulation is then reset and the robot is moved to a predefined location in the arena and a new trial is restarted. 

The training will last for as many trials defined in `vpg_parameters.hpp`. 