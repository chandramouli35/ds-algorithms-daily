# Breadth-First Search (BFS) Problem

## Problem Description
Given a graph represented as an adjacency list, implement the Breadth-First Search (BFS) algorithm to traverse the graph. The BFS algorithm explores the neighbor nodes at the present depth prior to moving on to nodes at the next depth level.

## Requirements
- Implement a function `bfs(graph, start)` that takes in a graph and a starting node.
- The graph is represented as a dictionary where keys are node labels and values are lists of neighboring node labels.
- The function should return a list of nodes in the order they were visited.

## Constraints
- The graph may contain cycles.
- The graph may be disconnected.
- The starting node will always be a valid node in the graph.

## Example
```python
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B'],
    'E': ['B', 'F'],
    'F': ['C', 'E']
}

bfs(graph, 'A')  # Output: ['A', 'B', 'C', 'D', 'E', 'F']
```