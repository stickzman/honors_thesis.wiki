# Policy Gradient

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
  * Policy Gradient produces a percentage distribution for each available move, which is then sampled from