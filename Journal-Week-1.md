
Spent most time implementing q-table, trying to get it to work.

Learned Definitions:
* Learning Rate - how heavily new information (calculated q-value) affects existing q-table [0-1]
* Discount Value - how much we consider the possibility of future rewards (a value of 1 weights it the same as the immediate reward) [0-1]
* Number of Eps
-Learning Rate and Discount Value are very touchy, a change of 0.2 can make or break them.

Q-tables work best with Discrete states (observations)
* How do we handle continious data?
* How do we handle n-dimensional (tensors?) observations?
* How do we handle randomness? Couldn't do it this week.

How do we choose what action to take?
* ε-greedy: pick random action ε% of the time, pick action expected to yield the highest reward otherwise.
* Pick randomly at first, then phase out randomness as time goes one. Chance of random action is 1/currentEpisode

Can a neural net replace Q-table?  Can it take input of n-dimensions (like Box type from Gym) and output Q-values for actions?

Can we have the machine learn its own hyperparameters?


OpenAI Gym is good for us.
* Rewards built-in
* Preset available actions
* Observations as data points (like states)
* Visualizer
* General enough structure to build a general algorithm 