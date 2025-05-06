# Problem Overview
Given an M by N matrix comprised only of ones and zeros, find the rectangle with largest area containing only 1 and return the value of its area.

For example: 
```c
{
    {1, 0, 1, 0, 0},
    {1, 0, 1, 1, 1},
    {1, 1, 1, 1, 1},
    {1, 0, 0, 1, 0},
};

```
For the matrix above the program must return `6`.

# Solution Explanation

## Inspiration
The basis of the solution was inspired from problems involving searching and traversing data-structures 
like trees to search for elements, commonly done in university classes like MC202 - Data Structures at UNICAMP.

## General Idea
The general idea of the algorithm is to:

1. "Walk" the matrix, from left-to-right, top-to-bottom.
2. If you find a zero, just continue to walk.
3. If you find a one, you initialize a search.
    - **What is a search?** A search is a process in which the cell (also called a node) bellow and the cell to the right
    of the current one was is analyzed. Each analysis returns 2 things (called edges), which represent the edges furthest that 
    cell can reach made up of ones in the down direction and right direction. These edges, in turn, are found by *also* doing a search 
    on its adjacent cells. This type of algorithm is called a **RECURSIVE** algorithm, were you call the same function on a new cell until you find an edge case, which represents the furthest you can go, and only then return the coordinates of it. But what are the possible edge cases that represent the end of the path? 
    - **If the Cell is Zero:** If the cell is zero, that the previous cell is the end of that path in that direction (either down or right). This is then used to determine the limit of a possible rectangle. For example, if the search to the right (coordinates {x1, y1}) resulted in a cell with a zero, even if the search to the bottom returns a position with a greater coordinate in the x direction (e.g {x1+3, y1+2}), the maximum width of the rectangle will be limited by x1. The other way around is also true, the search in the down direction will also limit, but the max y value to the rectangle.
    - **If we walk to the edge of the map:** Another possibility is that we "walk of the map", that is, we reach the last values (either the last row, and we cannot search down any further or the las column, and we cannot search right any further). In this cases, the same idea of limiting is applied.

# Improvements