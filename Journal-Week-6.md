## Understanding CartPole Policy Gradient
This week I figured out what the **responsible_outputs** meant in the in the loss function for the Policy Gradient approach.  The creator was using a round-a-bout way to slice the matrix of weights in the output variable in order to only select the weights that contributed to outputting the probability of choosing the chosen action.  This makes sense as these are the weights you want to either increase or decrease depending on the reward received.

Now I feel like I understand TensorFlow and the policy gradient method a lot better and made my own version of the program.

## Actor-Critic
I attempted to implement an Actor-Critic method this week. Actor-Critic is a method that combines both policy gradient and value functions.  It has a value function learns to predict the value of being in a state, which as a critic, and then uses those predictions to update the actor, similar to the policy gradient, but instead of waiting for batches of episodes to complete, we can use our critic predictions to bootstrap ourselves.

In my implementation, I built a critic that takes in the state, passes through a hidden layer, and outputs a single value, and built an actor that takes in a state, passes through a hidden layer, and produces a prob distribution for all actions.

The critic should be updating the actor in the direction of better values, but it doesn't seem to be working.  The values being predicted are way off and the actor is getting bad advice.