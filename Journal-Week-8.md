# Mountain Car
In an attempt to try different game environments that potentially more complicated than Frozen Lake or CartPole, but still simple enough to use our existing techniques, I tried out the Mountain Car problem. The results weren't great.

### How the Environment Works
The agent needs to learn how to get itself out of a valley and up a hill to a goal. The car starts at a slightly random spot in the bottom of the hill. Each timestep it can go either right, left, or let the car roll.  The only way the car can reach the top is by rocking back and forth in the valley eventually using its momentum to push itself up to the top of the hill. 
 It gets an array of numbers as the environment state, a reward of 1 for reaching the goal and a reward of -1 at all other timesteps.

### What happened
First, I extracted the policy gradient agent code from pol_grad_cartpole.py, made it more general and saved it to policy_gradient_agent.py.  I then applied this generalized agent to the Mountain Car environment. No matter how long I ran it for it never reached the goal.

### Why
Because my Policy Gradient agent is literally just taking random actions for the first batch to explore the space, it is incredibly unlikely that it will reach the goal and instead just receives -1s the entire time.  Discounting those rewards just means that the agent will be less likely to take the actions it just took, resorting to essentially picking more random actions and never reaching the goal.  This also means a Q-value approach wouldn't work either, as it would just predict worse future reward over time growing to an unreasonably large negative number.

I'm not how an agent could solve this problem using any method that doesn't use prior knowledge of the solution because just sitting at the bottom of the hill and just barely missing the goal are equaling as unappealing to the agent based on the information it receives, and I'm not sure how it could learn from that.