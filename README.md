# The Abacus Medal

**Human Intuition and Mathematical Exploration in Information Sciences**

This repository contains the LaTeX source, chapter illustrations, and small C++23 demonstrations for a book about the ideas behind the Abacus Medal and its predecessor, the Rolf Nevanlinna Prize. The book follows the complete winner lineage from 1982 through 2026 and uses each chapter to show how a change in representation can make a difficult problem tractable.

The compiled book is available as [`abacus_awards.pdf`](abacus_awards.pdf).

## Learning objectives

Readers of the book and its companion examples will learn to:

- Recognize the problem or bottleneck behind a major result in mathematical information sciences.
- Understand how a useful representation, invariant, or algorithm changes the way that problem can be approached.
- Follow worked examples and mathematical explanations without assuming specialist background.
- Check assumptions, limitations, and modern implications rather than treating a theorem as a black box.
- Explore selected ideas through small, readable C++23 programs.

## Repository contents

- [`abacus_awards.tex`](abacus_awards.tex) — Main LaTeX source and bibliography.
- [`chapters/`](chapters/) — Twelve chapters, from Robert Endre Tarjan through Shayan Oveis Gharan.
- [`infographics/`](infographics/) — Chapter illustrations used in the book.
- [`examples/`](examples/) — Standalone C++23 chapter demonstrations and a detailed [User Guide](examples/UserGuide.tex).
- [`abacus_awards.pdf`](abacus_awards.pdf) — Compiled book.

Each book chapter follows a consistent path: an accessible opening, the problem and its context, the key idea, worked examples, a concise mathematical account, limitations, modern connections, and exercises with hints.

## Build the book

You need a LaTeX installation that includes `pdflatex`, `makeindex`, and the packages used by the source. From the repository root, run:

```sh
mkdir -p build
pdflatex -interaction=nonstopmode -output-directory=build abacus_awards.tex
makeindex build/abacus_awards
pdflatex -interaction=nonstopmode -output-directory=build abacus_awards.tex
pdflatex -interaction=nonstopmode -output-directory=build abacus_awards.tex
```

The finished PDF will be written to `build/abacus_awards.pdf`. Running LaTeX again after generating the index resolves the table of contents, references, and index entries.

## Build an example

Each program has its own `main()` and can be compiled independently with a C++23 compiler. From the repository root:

```sh
c++ -std=c++23 -O2 -Wall -Wextra examples/tarjan.cpp -o /tmp/tarjan
/tmp/tarjan
```

See [`examples/README.md`](examples/README.md) for the objective and scope of each program.

## Scope

The book and programs are educational materials. The C++ demonstrations use small inputs to expose selected mechanisms; they are not full implementations of the research results or substitutes for the cited papers. Historical and technical references are listed in the book's bibliography.
