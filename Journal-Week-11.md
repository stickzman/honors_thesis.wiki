## Genetic Algorithm Information

This week was all about debugging the genetic algorithm from last week.

1. I gave each individual an ID which is a hash of its current genome.  This way we will be able to tell different individuals from each other and know if they are being duplicated or performing inconsistently.
2. I tracked the differences between generations, so each generation I can have a collection of all new agents
3. I stopped re-initializing agents that didn't mate or become children because in the effort of debugging the only new agents I wanna see are children.
4. For each generation, I print out the entire generation sorted from least to most fit, as well as just the new agents in a separate unsorted list.  When I print an individual it prints ID and fitness score.

This brought to light a bug where I was creating new children, but only ever injecting one back into the population.  I fixed that bug, but now I see that the children do awful. They regularly get scores of 9 to 11 out of 200.  I'm not sure if its a problem with the crossover, what I've selected as genes, the implementation, or if it's just a bad method for this problem.