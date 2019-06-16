**Note**: the documentation covers versions `>= 0.2`. Older releases are not in any way compatible with updated APIs, and I prefer to pretend they have never existed at all (I hope you haven't had the opportunity to use them).


As the name might suggest, `genetic` is a package for evolutionary optimisation. In a nutshell, genetic algorithms (genalgs) are quite simple:
![Genetic algorithms in a nutshell](https://github.com/skoblov-lab/genetic/blob/0.2.dev1/figures/genetic.png)

1. start with a population of individuals, 
2. select a subset of them for mating, 
3. recombine genomes within selected mating groups, 
4. introduce mutations to recombined genomes, 
5. apply selective pressure to end up with an updated population,
6. rinse and repeat

The devil, as it often happens, is in the details. Each one of these steps (along with several unmentioned others) corresponds to a set of rules. Consider step 5, for example. We can decide to replace the entire parent-generation with offsprings before applying selection or we can add newcomers to a joint selection pool. In the second case we can make it even more interesting by putting a deterministic/stochastic limit on the number of generations someone can survive regardless of fitness. Furthermore, our personal experience (or the sense of social justice) might guide us to condition an old parent's survival chance on the wealth (i.e. fitness) of its offsprings. In other words, we can come up with a seemingly endless set of possible rule combinations. The question is, how do we make a framework that is flexible enough to make our wildest (well, maybe not the wildest) dreams come true without rewriting the entire algorithm from scratch. This package tries to answer the question as best as my chicken brain allows. The main goal is to achieve simplicity without sacrificing flexibility. In this respect, the package is heavily inspired by the functional programming paradigm and tries to provide typed APIs so as to make all interfaces clean and explicit. 