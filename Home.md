Home page
Starting assumtions:
The application is model free, meaning the robot learns the environment and is not provided with an environmental model description the results of actions. 
For example, taking action a results in b, note that in this application is this is dynamic and there for not feasible as the environment can not be deterministic in the sense of action a, always results in b. 

Going of the following information as provided by: https://spinningup.openai.com/en/latest/_images/rl_algorithms_9_15.svg
![OpenAI algorithm overview](https://spinningup.openai.com/en/latest/_images/rl_algorithms_9_15.svg)

We have to look at Q-learning or a policy optimization algorithm.
After our initial discussion with Gwen, he noted that Q-learning is unsuitable for this application (unclear why tbh)

Initial paper run: 
The paper [https://link.springer.com/chapter/10.1007/978-3-030-27544-0_7#ref-CR10](Learning skills for small size league robocup) approaches a similair probelem with the use of Deep Deterministic Policy Gradient (DDPG) algorithm to train our skills. Mainly for the following properties: it is an actor critic, policy gradient algorithm that has been shown to work for continuous action spaces in complex control tasks.




