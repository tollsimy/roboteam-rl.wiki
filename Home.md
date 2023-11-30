Home page
Going of the following information as provided by: https://spinningup.openai.com/en/latest/_images/rl_algorithms_9_15.svg
![OpenAI algorithm overview](https://spinningup.openai.com/en/latest/_images/rl_algorithms_9_15.svg)

DDPG, TD3 and SAC falls under the Actor Critic RL approach, since they combine value-based and policy-based approach (using two NNs to create this combination).
This graph can also be useful to show distinction between approaches:
![photo_2023-11-29_15-14-50](https://github.com/tollsimy/roboteam-rl/assets/94357442/30b392ed-03df-4d2a-98ba-d0f1d9dcf2a2)

According to our project and scope we can state that the best way to approach the problem is using a model-free represenation, meaning the robot learns the environment and is not provided with an environmental model description the results of actions.
For example, taking action a results in b, note that in this application is this is dynamic and there for not feasible as the environment can not be deterministic in the sense of action a, always results in b.
This is because our environment is too complex to model and constantly changing, making it difficult to process it. Input space and action space are continuous.

To confirm this:

We have to look at Q-learning or a policy optimization algorithm.
After our initial discussion with Gwen, he noted that Q-learning is unsuitable for this application. The reason behind this is what is stated in previous paragraph.
*Note the "Learning Skills for Small Size League RoboCup" makes mention of using a network similar to a deep Q-network and uses a critic network to evaluate the player network by means of a Q-value estimation of the state-action input.

## some definitions:

[**Policy**](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html#action-spaces)

A policy is a rule used by an agent to decide what actions to take. It can be deterministic, in which case it is usually denoted by \mu:

a_t = \mu(s_t),

or it may be stochastic, in which case it is usually denoted by \pi:

a_t \sim \pi(\cdot | s_t).

Because the policy is essentially the agent’s brain, it’s not uncommon to substitute the word “policy” for “agent”, eg saying “The policy is trying to maximize reward.”

In deep RL, we deal with parameterized policies: policies whose outputs are computable functions that depend on a set of parameters (eg the weights and biases of a neural network) which we can adjust to change the behavior via some optimization algorithm.

We often denote the parameters of such a policy by \theta or \phi, and then write this as a subscript on the policy symbol to highlight the connection:

a_t &= \mu_{\theta}(s_t) \\ a_t &\sim \pi_{\theta}(\cdot | s_t).



[**Action Space**](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html#action-spaces)

Different environments allow different kinds of actions. The set of all valid actions in a given environment is often called the action space. Some environments, like Atari and Go, have discrete action spaces, where only a finite number of moves are available to the agent. Other environments, like where the agent controls a robot in a physical world, have continuous action spaces. In continuous spaces, actions are real-valued vectors.

This distinction has some quite-profound consequences for methods in deep RL. Some families of algorithms can only be directly applied in one case, and would have to be substantially reworked for the other.



Initial paper run: 

The paper [Learning Skills for Small Size League RoboCup](https://link.springer.com/chapter/10.1007/978-3-030-27544-0_7#ref-CR10) approaches a similair probelem with the use of Deep Deterministic Policy Gradient (DDPG) algorithm to train our skills. Mainly for the following properties: it is an actor critic, policy gradient algorithm that has been shown to work for continuous action spaces in complex control tasks.

*note: DDPG & PPO is apparently commonly applied to continues action spaces [sourcey - linkedin artical](https://www.linkedin.com/advice/1/how-do-you-handle-continuous-discrete-action-spaces)
and DDPG is mix between Q-learning and policy optimization. 
Hmmmmmm ddpg policy side does learn a deterministic policy?! meaning a rigid action output relation apparently?! hmmmmm is this totaly applicable? probably just an assumption to make the problem workable? sources: [deterministic policy](https://www.baeldung.com/cs/rl-deterministic-vs-stochastic-policies), [DDPG](https://spinningup.openai.com/en/latest/algorithms/ddpg.html#background)

[**Model-free vs Model-based**](https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html#model-free-vs-model-based-rl)
Looking at the openAI RL taxomony tree, the first and most important split is between model-free vs model-based. In a model based approach the AI predicts the effect of an action based on a model of the world (world model). This is mostly useful in a deterministic scenario like in Chess, Go but can also be used in simple deterministic games like for example Atari games or even Minecraft etc. The model based approach is known to be more complicated do to the need to first create a model and then utilize it in a useful namer, often resulting in more parameters that need to be manually initialized. However the DreamerV2 and V3 frameworks have improved on this front by learning to predict future states based on sequential images (think for example game play video) to learn a representation of the world. Even though DreamerV3 has made a lot of improvements in this area, it still suffers from more complexity and potential model bias.  
In contrast, model-free algorithms like PPO refine their policy based on the consequences of their actions, learning only through experience. These methods are generally easier to implement and tune, and as of September 2018, they were more popular and extensively developed than model-based methods. However, they forego the potential gains in sample efficiency that come with using a model​.

Lecture: 
Soft Actor-Critic & Twin Delayed DDPG is now the state of the art when i comes to deep learning reinforcement, both are applicable to model free problems.
(both have githubs for pytorch)
[SAC:](https://arxiv.org/pdf/1801.01290.pdf)

"In this paper, we propose soft actor-critic, an off-policy actor-critic deep RL algorithm based on the maximum entropy reinforcement learning framework. In this framework, the actor aims to maximize expected reward while also maximizing entropy. That is, to succeed at the task while acting as randomly as possible. "






