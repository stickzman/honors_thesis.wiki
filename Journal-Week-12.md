# Gene Type Selection

This week I tried out different genes.  My and Prof. Matthews talked about different ways of slicing the variables and what each type of gene would theoretically represent.  In the default implementation, I used each weight as a separate gene to create a genome with 60 genes.  We thought this might be causing trouble as it was too random. A gene from a father might only be useful if the child also gets another related gene to balance it out, and with this method, we could do that. We narrowed down our list of alternatives to a top two and I implemented both.

## 14 Genes
This approach makes each gene a horizontal slice of each variable.  This means 4 1x10 slices and 10 1x2 slices = 14 Genes.  In theory, each gene should represent a single node's (or number's) total effect on the next layer.  What's attractive about this theory is that it's easily scalable. If it works, you could apply this method on an arbitrary number of layers and nodes and it would still remain the same process.

## 10 Genes
This approach is hidden-layer-centric.  For each node in the hidden layer, it takes a 4x1 slice of the input variable, and a 1x2 slice of the output variable.  In theory, this should mean each gene represents what information a single hidden layer node sees and its complete effect on the outcome.  It creates 10 4x1/1x2 combined slices for 10 total genes.  This is a bit small for a total number of genes, but it should avoid the problem of getting good genes from dad on the right side, then equally good but unrelated genes from mom on the right side.

## Outcome
Unfortunately, both of these methods suffer from the same problem as the original 60 gene method: the kids suck. They get 9 to 11 out of 200 consistently. Both methods usually start off better than the 60 gene model but do not appear to learn.  Also, they can handle negative starting weights better, while the 60 gene model almost always craps out with that.

Either neither of these methods work or there is a bug in the implementation.  At a minimum, there is probably a bug in how I initialize the weights because they should all start out equally as I'm always picking random weights at the beginning.