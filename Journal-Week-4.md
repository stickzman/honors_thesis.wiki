## Policy Gradient

Similar to Q-value, but some key differences.
* Q-value attempts to estimate the _value function_ (tries to learn how the environment gives out rewards)
  * If I am in state S and take action A, I predict I will receive a reward of 1 and have the possibility of receiving a reward of 2 from the new state.  --> Q(S, A) = 1 + 2*y
  * Updated each move with the actual reward and discounted future reward
* Policy Gradient tries to learn the best _policy_ to use within the environment, based on rewards received
  * Assigns each move made within a policy a value, based on rewards given, but not an estimate of expected immediate rewards.
  * Instead of updating each move, update at the end of each _x_ successive episodes. 
    * Keep track of all the moves made during the last x episodes and running tally of each episode's rewards, then go back through the move set and assign each move a value according to the discounted total rewards from that episode
* Also, Q-value is deterministic, while Policy Gradient is stochastic
  * Q-value outputs the estimated values of each move in a particular state
  * Policy Gradient produces a probability distribution for each available move, which is then sampled from

## Neural Networks

Just some clarity of my understanding of basic neural networks:
* The first layer is the input layer. It contains one or more nodes holding a matrix of n-dimensions filled with data, aka a tensor.
* Subsequent layers are hidden layers:
  1. Tensor data is taken from the output of the previous layer and multiplied by a weight W, represented by a line connecting nodes.
  2. A bias may be applied to the tensor once it reaches the new node.
  3. An activation function is applied and the output is passed to the next layer.
* Output layers apply a final weight/bias and optionally an activation function before being outputted by the network.
* Tensorflow adjusts weights and biases in order to minimize a loss function.
  1. The gradient is determined from the loss function (_how exactly?_)
  2. The algorithm _descend_ the gradient by taking a step in the opposite direction of the gradient, the size of which is determined by the **learning rate**
* Modern convention uses these activation functions primarily:
  * Rectified Linear Unit (ReLU): for x < 0, y = 0; for x >= 0, y = x
    * Introduces non-linearity without shrinking the data, avoiding vanishing gradient problem.
    * Leaky version allows for a very small slope for negative numbers.
    * Used for hidden layers
  * Softmax: reduces k-dimensional tensor to k-dimensional vector of values adding up to one
    * Squashes output data into a probability distribution.
    * Used in the final output layer, primarily in classifiers.