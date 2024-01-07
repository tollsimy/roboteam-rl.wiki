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

# Hyper parameters RLx2 paper 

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

for "go to ball" the state variable can be formulated as follows:

S(X<sub>b</sub> , Y<sub>b</sub> , V<sub>xb</sub> , V<sub>yb</sub> , $\omega$<sub>b</sub> , X<sub>r</sub> , Y<sub>r</sub> , V<sub>xr</sub> , V<sub>yr</sub> , $\omega$<sub>r</sub> , $\theta$<sub>r-b</sub>, D<sub>r-b</sub>)

where: \
X<sub>b</sub> : as the x location of the ball \
Y<sub>b</sub> : as the y location of the ball \
V<sub>xb</sub> : as the speed of the ball in x direction \
V<sub>yb</sub> : as the speed of the ball in y direction \
$\omega$<sub>b</sub> : orientation of the ball \
X<sub>r</sub> : as the x location of the robot\
Y<sub>r</sub> : as the y location of the robot\
V<sub>xr</sub> : as the speed of the robot in x direction  \
V<sub>yr</sub> : as the speed of the robot in y direction \
$\omega$<sub>b</sub> : orientation of the robot\
$\theta$<sub>r-b</sub> : as the angle between the direction of the robot and the ball \
D<sub>r-b</sub> : as the distance from the robot to the ball 

this makes 12 state variables.




## Hyper parameters stable baseline sac & TD3

unclear what their parameters are 

# reward function 
https://www.linkedin.com/advice/0/what-best-practices-designing-reward-functions
outline of a good reward function according to article 
## exploration vs exploitation
"a reward function that gives a positive reward for reaching a goal state, but also a small penalty for each step taken, can motivate the agent to find the shortest path to the goal, while also exploring other possible paths."



## avoid sparse & delayed rewards
"Sparse rewards mean that the agent only receives feedback after completing a long sequence of actions, such as reaching the end of a maze.Delayed rewards mean that the agent receives feedback after a time lag, such as learning from a human teacher. Sparse and delayed rewards can make it hard for the agent to associate its actions with the outcomes, and to learn from trial and error. A good reward function should provide frequent and immediate rewards, or use techniques such as shaping, curriculum learning, or hindsight experience replay, to guide the agent's learning." 

Reward Shaping could fall under this: https://gibberblot.github.io/rl-notes/single-agent/reward-shaping.html
"Reward shaping: If rewards are sparse, we can modify/augment our reward function to reward behaviour that we think moves us closer to the solution."
"What is reward shaping? The basic idea is to give small intermediate rewards to the algorithm that help it converge more quickly." 




## align rewards with objectives
"Sometimes, the reward function may not capture the true intention of the task, or may induce unwanted side effects or behaviors.....A good reward function should reflect the true purpose and constraints of the task, and avoid rewarding or punishing irrelevant or harmful actions."

##use domain knowledge and human feedback
"Domain knowledge means using prior information or assumptions about the environment, the agent, or the task, to simplify or improve the reward function." 
"Human feedback means using direct or indirect signals from a human teacher, evaluator, or partner, to modify or supplement the reward function. "


## Reward definitions for the skills, based on previous papers 
Note might be interesting to define the reward continuously 

*Rsoccer sim runs the reward calculation per step, as defined in the base environment* 
*note, units used in the sim as of yet not defined*
