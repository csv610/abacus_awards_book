# C++23 Chapter Demonstrations

This directory contains small, self-contained C++23 programs that make selected ideas from the book's chapters concrete. Each example has a focused learning objective and a runnable demonstration. The programs use the C++ standard library and are designed for study; they are not full implementations of the associated research results.

## Learning objectives

After working through these examples, readers should be able to:

- Connect a mathematical or theoretical idea to a compact, executable model.
- Trace how an algorithm transforms a small input and interpret its output.
- Identify which parts of a research result the example illustrates and which parts it leaves out.
- Modify a small program to explore a related case or algorithmic choice.

## Build and run

Use a C++23 compiler from the repository root. For example:

```sh
c++ -std=c++23 -O2 -Wall -Wextra examples/tarjan.cpp -o /tmp/tarjan
/tmp/tarjan
```

Replace `tarjan.cpp` with any other source file in this directory. Each program has its own `main()` and can be compiled independently. The compiler must support C++23, including the C++20 standard library features used by the examples.

For a chapter-by-chapter walkthrough, see the [C++23 Chapter Demonstrations User Guide](UserGuide.tex).

## Programs and objectives

| Program | Learning objective |
|---|---|
| [`tarjan.cpp`](tarjan.cpp) | Use disjoint-set union to track components, detect bridges in an undirected graph, and find strongly connected components in a directed graph. |
| [`valiant.cpp`](valiant.cpp) | Represent a bipartite graph as a zero-one matrix, count perfect matchings by enumeration, and compare the result with Ryser's formula for the permanent. |
| [`razborov.cpp`](razborov.cpp) | Test monotonicity on a complete truth table and identify a parity input pair that violates monotonicity. |
| [`wigderson.cpp`](wigderson.cpp) | Relabel a graph, compare degree sequences, and test graph isomorphism by checking vertex permutations. |
| [`shor.cpp`](shor.cpp) | Find a multiplicative order modulo 15 and use the classical order-to-factors reduction. |
| [`sudan.cpp`](sudan.cpp) | Build a list of degree-one polynomial candidates that agree with a received word at enough positions. |
| [`kleinberg.cpp`](kleinberg.cpp) | Iterate HITS hub and authority scores and trace greedy routing on a small grid with shortcuts. |
| [`spielman.cpp`](spielman.cpp) | Relate graph Laplacian energy to a quadratic form and solve a small pinned system with conjugate gradient. |
| [`khot.cpp`](khot.cpp) | Round vector labels into a cut with random hyperplanes and examine the Goemans–Williamson ratio. |
| [`daskalakis.cpp`](daskalakis.cpp) | Inspect the mixed equilibrium of matching pennies and follow a small explicitly represented path. |
| [`braverman.cpp`](braverman.cpp) | Calculate binary entropy and mutual information, then evaluate a simple toy information-cost expression. |
| [`shayan_oveis_gharan.cpp`](shayan_oveis_gharan.cpp) | Enumerate the spanning trees of a triangle, calculate edge marginals, and check the count with a matrix-tree determinant. |
| [`all_winners.cpp`](all_winners.cpp) | Store award-history records and search them by year. |

## Scope and limitations

The examples favor small inputs so readers can inspect the implementation and output. They preserve the chapter demonstrations while exposing selected mechanisms as reusable functions. They do not establish theorems or reproduce the scale, guarantees, or machinery of the original research.

In particular, the Razborov example shows a simple monotonicity obstruction, not an asymptotic circuit lower bound; the Wigderson example uses tiny graphs and brute-force isomorphism checks, not a general graph-isomorphism solver or interactive proof. The Shor example finds order classically and does not simulate quantum computation. The Khot, Spielman, and Oveis Gharan examples illustrate small components and omit the associated hardness, nearly-linear-time, sampling, and TSP results. See each source file and the [User Guide](UserGuide.tex) for further limitations and suggested extensions.
