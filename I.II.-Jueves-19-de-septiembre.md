# Técnicas de diseño de algorítmos

## Algorítmos genéticos

* In the 50's and 60's computer scientists studied evolutionary systems with the idea of use them aas a tool to optimize engineering problems

* Developed by John Henry Holland (1970's)

* Inspired by biological evolution process

Based on concepts like:

* Natural Selection
* Genetic Inheritance
* Mutations

* Basado en el trabajo de Charles Darwin (1859)

* Genetic Algorithms (GAs) are adaptive heuristic search algortihm based on the evolutionary ideas of natural selection and genetics

* They represent an intelligent exploitation of a random search used to solve optimization problems

* No es totalmente random, they exploit historical information to direct the search

* This simulate the natural selection process

* Use techniques inspired by evolutionary biology such as inheritance, mutation, selection and recombination

### What have to be defined?

* Genetic representation of the solution domain
* Fitness function to evaluate the solution domain

### Evolution, some definitions:

* Cell: contains chromosomes (string DNA)
* Chromosome: set of genes (block DNA)
* Genotype: collection of genes of a responsible for a particular trait
* Reproduction: combination of genes of parents
* Mutation: errors during reproduction
* Fitness: how much it can reproduce before it dies
* Survival of the fittest

### How it works?

* Evolution starts with a random population, this is called first generation
* In each generation, fitness of every individual is calculated
* Several individuals are selected from the current population based on their fitness
* These indivituals are combined to obtain new individuals
* Some individuals are discarded from the new population (lowest fitness)
* We have a new population, the next generation, this generation is used in the next iteration of the algorithm

### When has it finished?

* Reach a maximum number of generations
* There is no change in the genetic material of the population
* A suitable solution may or may not have reached

### More definitions

* Individual: Any possible solution
* Population: Group of all the individuals
* Search Space: All the possible solutions for a problem
* Chromosome: Scheme/blueprint for an individual
* Trait: Aspect of an individual
* Genome: Collection of chromosomes for an individual

Representation of the solution:

* Typical representation of a solution is an array of bits
* Try to use a fixed length representation, this will facilitate the crossover
* For example in problem, we can represent the solution of our problem as an array of 16 bits

Bit Vectors

* Specialized type to work with bit arrays (boolean values)
* No waste of space
* There is not a type "bit" in some programming languages, we work with bigger types to represent a bit array (bytes)
* Save space when we are going to transfer data over the network
* Efficient use of resources
* Used to compress data and encryption algorithms
* You can represent a Bit Vector as follows:

int bit_vector = 0;

this gives you a bit vector of 32 positions (4 bytes)

Fitness Function

* Defined over the genetic representation
* Measures the quality of a given solution
* Defines which solutions have much more probabilities of a survive and reproduce
* We want to maximize the fullness sensation given a constraint of an amount of calories
* In our example:

fitness(solution) = fullness(solution)+calories(solution)

fullnes(solution) = sum(fullness of each item in the solution)/sum(fullness all the possible items)

calories(solution) = x = abs(sum(calories of each item in the solution)-2000)

if(x==0){
x=1
x = 2000/x
}

Flujo de un algorítmo genético
1) Crear población inicial
2) Calcular el fitness
3) Proceso de selección
4) Cruce entre los individuos
5) Algunos de los individuos resultantes se les pueden aplicar mutación o inversión
6) Esos individuos son introducidos en la población
7) ¿Terminó? Sí, fin. No, volver al paso 1.

Initial Population

* Randomly Generated, covering the entire search space
* Population size depends on the problem (usually has several hundreds or thousands)
* Solution may be seeded in areas where optimal solutions can be found
* An small population can give you a local maximum, a huge population requires too much computational resources.

## Selection

* During each generation you select a part of the population to create a new generation
* Individuals are selected based on their fitness (proportional to the fitness)
* There are other methods to select individuals for example, random

## Reproduction

* Crossover, mutation and inversion
* For each new solution, select a pair of parents (proportional to their fitness)

## Mutation and inversion

* Mutation (low probability) and inversion (very low probability)
* In the mutation we select a random bit and add 1, discard the overflow
* In the inversion select a random chain of bits and apply complement to this chain
