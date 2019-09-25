Design is a plan or drawing produced to show the look and functions of an object before it is built.

Pensar antes de actuar.

We will see some important techniques used in designing efficient algorithms:

* Divide-and-conquer
* Backtracking
* Dynamic programming
* Greedy algorithms
* Genetic algorithms
* Probabilistic algorithms

## Divide and Conquer

* Divide the given problem instance into subproblems.

* Conquer the subproblems by solving them recursively.

* Combine the solutions for the subproblems to a solution for the original problem.

* When the subproblems are large enough to solve recursively, we are at the recursive case.

* Once the problem becomes small enough that we no longer recurse, we are at the base case.

### Características:

* Recursive: solving the problem relies on successive calls to itself, each with a subproblem.

* Very efficient.

* Can be naturally parallelized.

Examples:

* Binary search
* Mergesort

## Backtracking

* Is a methodical way of trying out various sequences of decisions, until you find one that works.

* Systematicaly trying and eliminating possibilities.

* Find all or some solutions.

* Used extensively by languages like Prolog.

* You can see the possible solutions as a tree.

* Naturally backtracking is a recursive algorithm.

* Problem space consists of states (nodes) and actions (path that lead to new states). When in a node can only see paths to connected nodes.

* If a node only leads to failure go back to its "parent" node. Try other alternatives. If these all lead to failure then more backtracking may be necessary.

Ejemplo:

* Problema de las 8 reinas

## Dynamic programming
