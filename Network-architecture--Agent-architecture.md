Agent architecture
initial thoughts on Agent architecture

to following planning was presented in the proposal: 

 * Implement the selected DRL algorithms and identifying the reward function while successfully mapping the state and agent space representations.

* Validation of the resulting models on dynamic/random obstacles/challenges,and compare there perform aces

* Iterative hyper-parameter tuning for the reward function in order to achieve the correct behaviour and possibly good performances.

* Comparing the performance of the goalkeeper agent to the existing baseline algorithm on different scenarios and performance evaluation in a simulated match against current SSL champion team algorithm using the identified target metrics.

* Iterative hyper-parameter tuning for the reward function in order to achieve the correct behaviour and possibly good performance1.

this section should also answer the following research question: (maybe)

* What specific aspects of goalkeeper performance are effective cost/reward functions for reinforcement learning? 

* How can the model of the trained goalkeeper be validated?

* Between SAC, T3D which algorithm yield the best results, with the same resources and comparable neural-network size? 

# Hyper parameters

For the architecture of the agent the following elements where found. architecture: algorithms reviewed are T3D and SAC, and stuff we are looking for is network setup (hyper parameters), buffer implementation, and other relevant information on the setup of the agent for the rsoccer challenges. 

RLx2 shows the following hyperparameters for four MuJoCo environments: HalfCheetah-v3 (Hal.), Hopper-v3 (Hop.), Walker2d-v3 (Wal.), and
Ant-v3 (Ant.).

![hyperparameters RLx2](https://github.com/tollsimy/roboteam-rl/assets/148856216/7a582fe9-1760-4e5a-b774-d200e5a267ab)

## state and action space (input and output) 
Perhaps relevant for the revelation of these values the MuJoCo environments have the following state and action spaces: https://gymnasium.farama.org/environments/mujoco/

* HalfCheetah-v3 (Hal.): state - 17, action - 6
* Hopper-v3 (Hop.): state - 11, action - 3
* Walker2d-v3 (Wal.): state - 17, action - 6
* Ant-v3 (Ant.): state - 27, action - 8

To note the definitions of these elements are detailed and low level, actions are torque on motor 1 for example and for the state/observations its "z-coordinate of the torso (centre)" for example.

The Rsoccer paper defines their state space / observations as follows:
"Due to the differences of the leagues mentioned in Section 1, we propose a complete soccer game environment based on Latin American Robotics Competition
competition for the VSSS and simple skills learning environments for the SSL. A state is defined as the complete set of data returned by the simulator after a performed action and an observation as a subset or transformation of this state. On the following proposed environments, we described the state by positions (x, y), angles (θ), and velocity (vx, vy, vθ) of each object (ball, teammate, and opponent) in reference to the field center. On the SSL environments there is an additional Infrared sensor (IR) signal of each robot, indicating if the ball is in contact with the kicking device."

For our environment we could copy the Rsoccer state setup in a minimal fashion, for the action state definition:

* torque on motor 1
* torque on motor 2
* torque on motor 3
* torque on motor 4
* activate kicker solenoid

this would results in the following state and action space dimensions: **state - 12 (+ 6*amount of addition robots besides agent and ball), action - 5**.
This would mean that the dimensions are not that different from the test environments used in RLx2 paper (depending on number of additional robots).

# reward function 

