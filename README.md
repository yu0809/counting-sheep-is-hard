# Counting Sheep Is Hard

**The Complexity of *Sheep a Sheep* and Other Tile-Tray Puzzles**

Hongjie Yu

Paper: [`counting-sheep-is-hard.pdf`](counting-sheep-is-hard.pdf) (21 pages, version of 24 December 2026)

## Abstract

*Sheep a Sheep* (羊了个羊), a tile-matching game that went viral in 2022, asks the player to clear a heap of stacked tiles by moving uncovered tiles into a tray of seven slots; three equal tiles in the tray vanish, and the game is lost when the tray is full. We study the perfect-information version Tile-Tray(*k*) with a tray of *k* slots.

Our starting point is the observation that, after any prefix of a play, the content of the tray depends only on the set of tiles taken so far, through their counts modulo three. This puts the problem in NP and splits it into two tasks: *grouping* the tiles of each type into triples, and *sequencing* the triples.

- **Sequencing is tractable for every fixed tray.** If every type has exactly three tiles, the load of the tray is a submodular function of the set of taken tiles, and a commitment technique from the theory of linear layouts solves the problem in time *n*^O(*k*).
- **This is hard to improve.** For every digraph *D* there is such a level whose least winning tray is 2·dpw(*D*) + 3, where dpw denotes the directed pathwidth. Hence the problem is NP-complete when *k* is part of the input, and a fixed-parameter algorithm in *k* would show that directed pathwidth is fixed-parameter tractable, a long-standing open question.
- **Grouping makes the game hard already for the smallest trays.** If every type has exactly six tiles, Tile-Tray(*k*) is NP-complete for every fixed *k* ≥ 3, and under the Exponential Time Hypothesis it has no algorithm that is subexponential in the number of tiles. The same dichotomy holds for games in which *m* ≥ 2 equal tiles vanish, between *m* and 2*m* tiles per type.
- **Simple levels suffice.** Hardness persists for levels that consist of isolated stacks with three or six tiles per type: for the tray of the actual game, *k* = 7, stacks of height eight suffice, and so do three layers of tiles that overlap by half a tile.

## Files

| File | Content |
| --- | --- |
| `counting-sheep-is-hard.pdf` | the paper |
| `main.tex`, `refs.bib` | LaTeX source and bibliography |
| `lipics-v2021.cls`, `cc-by.pdf`, `lipics-logo-bw.pdf`, `orcid.pdf` | LIPIcs document class and its auxiliary files, needed to compile |

To compile:

```sh
pdflatex main && bibtex main && pdflatex main && pdflatex main
```

## Contact

Hongjie Yu, <hongjie.yu@duke.edu>
