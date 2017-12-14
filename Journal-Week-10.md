### Genetic Algorithm
This week I learned about genetic algorithms and tried to apply the method to CartPole.

Genetic Algorithms mimic the natural process of evolution and natural selection.  The key difference is in the way my implementation of this works from the other methods I used is that no individual agent is ever "learning", and instead is following its instincts.

## How it works
I create a genome out of the randomly created weights that make up all variables in the neural network (the same neural network I used for Policy Gradient, minus the minimize loss portion).  Each weight is a gene and I create several individuals with random weights run through a few episodes.  I then average the scores they received for that generation and that becomes their fitness score.  I take the fittest individuals and pair them off, then crossover their genes to produce a child.  I flip a coin for each gene in the child to find out if it should come from the mother or the father.  There is also a small chance for a mutation, which means a gene in the child is re-randomized.  I then replace the weakest individuals (worst fitness scores) with the children and run the next generation.

This runs, however, it does not yield excellent results.  The best individuals in each generation do not look like they have kids that surpass them, and often the "best" fitness score gets worse over time.  I'm not sure if this is just a bad method to use, or if there is a bug in the implementation.