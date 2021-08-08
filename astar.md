# Table of Contents

* [astar](#astar)
	* [getPath](#getPath)
	* [getTraversable](#getTraversable)

&nbsp;

# `astar`

A library providing providing functions to finds a shortest path from A to B in an efficient way.

&nbsp;

## `getPath`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | astar itself |
| `p1` | Point | start tile of path |
| `p2` | Point | goal tile of path |
| `isValidTile` | function | (optional) traversability of tile. Defaults to tile not blocked |
| `gScore` | function | (optional) cost of traversing from one node to another. Defaults to `1` |
| `fScore` | function | (optional) estimated cost of traversing from a node to the goal |

&nbsp;

Returns the shortest possible path from A to B.

bool `isValidTile(p)` - A custom `isValidTile` function can be provided. If the function returns `true` for a tile `p`, the tile can be added to the path; if `false`, it cannot.

number `gScore(p2, p1)` - A custom `gScore` function can be provided. The `number` it returns is the cost of traversing from tile `p1` to tile `p2`.

number `fScore(p, goal)` - A custom `fScore` function can be provided. The `number` it returns is the estimated cost of traversing from tile `p` to `goal`.

gScore is the true cost of traversing tiles, and is the score that is used to determine which path is taken.

fScore is the guide that determines which direction is preferred to test first in order to try to find the fastest route to the goal.

&nbsp;

## `getTraversable`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | astar itself |
| `p1` | Point | starting tile |
| `isValidTile` | function | (optional) traversability of tile. Defaults to tile not blocked |
| `gScore` | function | (optional) cost of traversing from one node to another. Defaults to `1` |

&nbsp;

Returns a list of all `nodes` that are reachable from point `p1` when accounting for `isValidTile`. Returned `nodes` have the following fields:

| Field name | Type | Description |
|------------|------|-------------|
| `loc` | Point | the node's tile |
| `links` | table | a table of all adjacent nodes |
| `gScore` | function | total cost of reaching this tile |

&nbsp;

bool `isValidTile(p, gScore)` - A custom `isValidTile` function can be provided. If the function returns `true` for a tile `p`, the tile can be added to the path; if `false`, it cannot. The second argument `gScore` is the total cost it has taken to get to this tile. It can be used to limit the allowed travel distance.

number `gScore(p2, p1)` - A custom `gScore` function can be provided. The `number` it returns is the cost of traversing from tile `p1` to tile `p2`.

&nbsp;
