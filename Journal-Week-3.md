
New Stats: Added percentage of successful episodes, first successful episode, and last failed episode.

Learning Rate and Discount need to be adjusted in different scenarios!
* A lower learning rate is more successful in slipping environment because it will be less likely to mess up q-table by assuming a slip into a hole will happen every time it tries that action. (like forgetting conflicting information?)
* Would a lower Learning Rate help overall? (not really)

Successfully implemented Tensorflow solution into Frozen Lake and Unfrozen Lake problems.
* Frozen Lake: Completes 2000 episodes, less than 50% successful. (Occasionally it does **abysmally**)
  * When it fails a batch, it appears to be dropping the random action selection before the Q-network is mature enough to be relied on.
    * If I choose a random value with a percentage that descends linearly, I get a success rate ~46%
* Unfrozen Lake: 2000 eps, 97%+ successful
  * Solves the maze, but less reliable.
    * Can fail an episode well into the _700s_, while the Q-table approach takes <20 episodes to consistently win.
  * Doesn't work unless the state is one-hot encoded. Why??
    * _Because_: each weight represents a different state, so one-hot encoding ensures only the correct weight is selected (the current state's weight * 1, all else * 0).

If we store successful episodes in a list, we can plot them with matplotlib.pyplot

OpenAI Gym Environments page is still up actually, not sure if the performance visualizer is working though.