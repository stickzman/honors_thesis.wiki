Recreated Frozen Lake, removed possibility of slipping
* Same Q-Learning Algorithm solved it in <120 episodes (usually took 10-120 episodes to solve, leaning towards earlier episodes)
  * Becomes more consistent over time
  * Finding the goal once won't ensure it finds it the next episode
  * As time goes on it finds the best route (it can) and sticks to it

****Negative Feedback is important!!****
* When changing reward given for falling in a hole from 0 to -1, the agent finds the goal in **less than 10 episodes!**

OpenAI Gym site shut down, just Git repo now