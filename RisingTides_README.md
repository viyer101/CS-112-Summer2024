# Rising Tides: Flood Simulation

A Java program that simulates rising water on a 2D terrain grid. Given a water height, it determines which cells flood, how much land remains, how much land is lost between two water levels, and how many separate islands are left.

Rutgers CS 112 (Data Structures) assignment, Summer 2024 **[confirm term; individual or partner project]**. The assignment idea comes from Keith Schwarz's Nifty Stanford assignment, and the starter code (terrain loading, driver, `GridLocation`, `WeightedQuickUnionUF`) was provided by the course (Vian Miranda, Rutgers). I implemented the methods in `RisingTides.java`.

## What I implemented

| Method | What it does | Technique |
|---|---|---|
| `elevationExtrema()` | Returns the lowest and highest elevations in the terrain | Single pass over the 2D array; throws `IllegalArgumentException` on a null or empty terrain |
| `floodedRegionsIn(height)` | Returns a boolean grid marking every flooded cell | Flood fill using breadth-first search from the water sources, spreading through the 4 cardinal neighbors whose elevation is at or below the water height |
| `isFlooded(height, cell)` | Checks whether one cell is underwater | Looks the cell up in the flood-fill result |
| `heightAboveWater(height, cell)` | Gives how far a cell sits above or below the water | Cell elevation minus water height |
| `totalVisibleLand(height)` | Counts cells that are not underwater | Counts the `false` cells in the flood-fill result |
| `landLost(height, newHeight)` | Land lost (or gained) when the water moves from one height to another | Difference of the two visible-land counts |
| `numOfIslands(height)` | Counts separate islands of dry land | Weighted quick-union over unflooded cells, joining all 8 neighbors, then counting unique set roots |

## Design notes

- **Flooding uses 4 directions, islands use 8.** Water spreads only up, down, left and right. Land counts as one island if cells touch at a corner too, so island connectivity checks all 8 neighbors. Two landmasses joined by a single (even diagonal) cell are one island until the water rises enough to cut the link.
- **Water only reaches cells connected to a source.** A low-lying cell that no water path can reach stays dry, which is what makes this a flood fill and not a simple height comparison.
- **Islands use union-find.** Each dry cell is unioned with its dry neighbors, and the number of distinct roots (stored in a `HashSet`) is the island count.

## Running it

The program runs through the course-provided driver class in the `tides` package, which loads a terrain and calls the methods above.

```bash
# From the project root
javac tides/*.java
java tides.Driver
```

**[Confirm the driver class name and how a terrain is selected, and adjust.]**

## Example

```
[Paste a short sample run, for example a terrain, water height, and the output for
 visible land, land lost and number of islands.]
```

## What I learned

- Matching the structure to the question: BFS for "what can the water reach," and union-find for "how many separate groups."
- Working with 2D arrays, including bounds checks at the edges of the grid.
- Why connectivity rules matter: using 4 directions for water and 8 for land changes the answers.
- **[Add anything you struggled with or are proud of.]**

## Possible improvements

- The BFS queue is an `ArrayList` and uses `remove(0)`, which shifts the list on every dequeue. An `ArrayDeque` (or `LinkedList`) would make each dequeue constant time.
- `isFlooded`, `totalVisibleLand` and `numOfIslands` each recompute the full flood fill. Caching the result for a given height would avoid repeated work.

## Files

- `RisingTides.java`: my implementation
- Provided by the course: `Terrain`, `GridLocation`, `WeightedQuickUnionUF`, the driver, and the terrain data files **[confirm the list]**
