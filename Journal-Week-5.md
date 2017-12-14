# Cart Pole
When researching how to implement Policy Gradient in Tensorflow, I found [this tutorial](https://medium.com/@awjuliani/super-simple-reinforcement-learning-tutorial-part-2-ded33892c724) using the CartPole environment from OpenAI Gym.

The environment works like this:
* Goal is to balance a pole on a stick for 200 timesteps
* Cart starts in the middle with the stick vertical on it
* Every timestep you must move left or right
* Each timestep the pole is balanced and the cart is onscreen you get a reward of 1
* If the pole tilts too much in either direction or the cart moves off screen you get a reward of 0 and the game ends

The example neural network takes the environment state as input, runs it through a hidden layer, and outputs a probability distribution of going left or right.  The agent runs through several episodes, discounting the rewards or each episode, building up an experience buffer and using the whole batch to update the neural network.

The example network graph has a part that handles learning, taking in a history of environment states, actions, and (discounted) rewards then updates the weights towards in the direction of the rewards using the Adam Optimizer.  I'm not sure exactly how it accomplishes that (what does the **responsible_outputs** mean in the loss function??).

## Discounted Rewards
Discounted Rewards in Policy Gradient are different than discounted future rewards in q-value.  We wait for the episode to finish then work backward through the received rewards adding and discounting them along the way.  This way, the longer the episode, the larger the initial rewards getting smaller over the episode length for this particular environment.
> For each reward: running_add = running_add * discount_rate + reward

## UnFrozenLake
I pointed my policy gradient agent at the unFrozenLake environment, my own version of the Frozen Lake environment where I can set/remove the chance of slippage.  It wasn't able to learn to complete the game.  I don't think this method is a good fit for the problem as each move from beginning to the end in Frozen Lake is just as important unlike Cart Pole, and policy gradient puts more emphasis on earlier actions (usually)