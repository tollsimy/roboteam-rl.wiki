Home page
Starting assumtions:
The application is model free, meaning the robot learns the enviroment and is not provided with an enviromental model describiton the results of actions. 
For example, taking action a results in b, note that in this application is this is dynamic and there for not feasible as the enviroment can not be determenistic in the sense of action a, always results in b. 

Going of the following information as provided by: https://spinningup.openai.com/en/latest/_images/rl_algorithms_9_15.svg
![OpenAI algorithm overview](https://spinningup.openai.com/en/latest/_images/rl_algorithms_9_15.svg)

We have to look at Q-learning or a policy optimazation algorithm.
After our enitial discussion with Gwen, he noted that Q-learning is unsuitable for this application (unclear why tbh)