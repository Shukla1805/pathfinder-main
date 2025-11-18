# Pathfinder in a Maze

## Overview

This project implements a backtracking-based pathfinding algorithm that identifies all possible routes from the starting cell (0,0) to the destination cell (n−1,n−1) in a binary maze. The maze is represented as a 2D grid where:

- 1 indicates a traversable cell
- 0 indicates a blocked cell

The algorithm explores the maze using four possible movements: Down, Left, Right, and Up. It ensures that each path is discovered without revisiting cells within the same traversal.

---

## Key Features

- Recursive backtracking approach for maze traversal
- Prevention of revisiting nodes through in-place marking
- Generates all valid paths in lexical order
- Works for any square maze of size N×N
- Clean and modular C++ implementation

---

## Sample Output

maze:
1 1 0 0
1 1 0 1
1 1 0 0
0 1 1 1

Paths found:
D:down U:up L:left R:right
DDRURR DRDRUR DRRDRU ...

If no path exists:

-1

---

## Logical Flow (Text Description)

1. Start the process only if both the starting and ending cells are open.
2. Initiate a recursive search from (0,0).
3. At each cell, attempt all four possible moves in order.
4. Record the path if the destination is reached.
5. Apply backtracking to explore alternative routes.
6. Return all valid paths upon completion.

---

## Concepts Demonstrated

- Recursion
- Backtracking
- Grid-based traversal
- Boundary and validity checks
- Efficient path generation
