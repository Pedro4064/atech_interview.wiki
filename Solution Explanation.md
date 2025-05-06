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
    - **If we walk to the edge of the map:** Another possibility is that we "walk of the map", that is, we reach the last values (either the last row, and we cannot search down any further or the last column, and we cannot search right any further). In this cases, the same idea of limiting is applied.
    - **After the search is done:** After the search of the bottom returns its two edges, the search is then initialized on the cell to the right, which in turn also returns two furthest edges it can reach. Now we have a total of 4 possible edges, but we want to have only the one that generates the largest area rectangle from each pair. To filter out we use the same logic as explained in the previous step: The maximum allowed x coordinate is the max between the x coordinates of the two edges resulted from the right search; and the maximum allowed y coordinate is the max between the y coordinates of the two edges resulted from the dow search. After limiting, we choose the limited edges that result in the largest area from each pair, and in turn we choose the largest one from them to be the opposite edge of our rectangle (and therefore we have the largest area considering the current cell as the first corner).
    - **Continue the walk:** Now we have the largest are considering the already "walked" cells, but we still need to walk the rest (and repeat the process).

Algorithms in general can get abstract really quickly, specially if we are dealing with recursing. So to get a better idea we will go trough a simple example.

## Simple Example

![](./diagrams/matriz.png)

For this simple example, let us start with the matrix above.

The first thing we do is "walk" until we find a `1`:

![](./diagrams/walk.png)

Since we found a `1`, we can start our search. All the searches start by analyzing the down direction:

![](./diagrams/1_analysis.png)

Since the node on the "down" direction is zero, the result of the analysis is the coordinates of the previous cell itself (in our case the cell `(0,1)`).

![](./diagrams/2_analysis.png)

Since the search of the bottom cell is done, we move on to the search starting on the right cell. Repeating the process, we analyze the bottom of the cell `(1,1)`, that is the cell `(1,2)`, which in turn is the edge of the map and therefore returns the coordinates to itself in both fields.

![](./diagrams/3_analysis.png)

Again, since the bottom search is done (from the cell `(1,2)`) we move on to the analysis of the cell to its right `(2,2)`, which in turn is both on the edge of the map (in the bottom direction) as well has a zero as on its right (receiving, therefore, itself from both analysis).

![](./diagrams/n_analysis.png)

Following the same logic described previously, we propagate the result back to the root node `(1,1)`.

![](./diagrams/result_1.png)

Since the bottom search resulted in `{x:0, y:1}, {x:0, y:1}`, the maximum allowed y coordinate is `1`, therefore we limit the result of the right search to be `{x:2, y:1}, {x:2, y:1}` rather than `{x:2, y:2}, {x:2, y:1}`. 

Between each pair, we calculate the coordinate that results in the largest area and from those the edge that results in the overall largest rectangle (in this case being `{x:2, y:1}` with the root corner as `{x:0, y:1}`).

![](./diagrams/result_2.png)
Continuing the walk until the next cell with a `1` to be considered the root we finally end up with the rectangle shown above (which has an area larger than the previous).

# Improvements

The biggest improvement that can be done is to keep record of the largest edge from both the `down` and `right` searches for all the nodes, and as soon as we find a cell with a `1` in our walk we first check to see if it was already searched, avoiding re-computing (much like a dynamic programming problem).