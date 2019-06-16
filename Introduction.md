As the name might suggest, `genetic` is a package for evolutionary optimisation. In a nutshell, genetic algorithms (genalgs) are quite simple:
![Genetic algorithms in a nutshell](https://github.com/skoblov-lab/genetic/blob/0.2.dev1/figures/genetic.pdf)

1. start with a population of individuals, 
2. select a subset of them for mating, 
3. recombine genomes within selected mating groups, 
4. introduce mutations to recombined genomes, 
5. add these newcomers to the selection pool,
6. apply selective pressure to end up with an updated population,
7. rinse and repeat

The devil, as it often happens, is in the details.

Its main goal is to achieve simplicity without sacrificing flexibility. In this respect, the package is heavily inspired by the functional programming paradigm and tries to provide typed APIs so as to make all interfaces clean and explicit. 

**Disclaimer**: the documentation covers versions >= 0.2. Older releases are not in any way compatible with  updated APIs. I prefer to pretend version 0.1.* have never existed.