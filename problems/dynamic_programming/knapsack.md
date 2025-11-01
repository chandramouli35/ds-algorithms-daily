# Knapsack Problem

## Problem Description

The Knapsack Problem is a classic optimization problem that can be solved using dynamic programming. The problem can be stated as follows:

You are given a set of items, each with a weight and a value. You have a knapsack that can carry a maximum weight capacity. Your goal is to determine the maximum value you can carry in the knapsack without exceeding its weight capacity.

### Input

- A list of items, where each item is represented as a tuple (value, weight).
- An integer representing the maximum weight capacity of the knapsack.

### Output

- An integer representing the maximum value that can be carried in the knapsack.

### Constraints

- The number of items is at most 100.
- The weight of each item is a positive integer not exceeding 100.
- The maximum weight capacity of the knapsack is a positive integer not exceeding 1000.

### Example

#### Input

items = [(60, 10), (100, 20), (120, 30)]
capacity = 50

#### Output

220

### Explanation

In this example, the optimal solution is to take the second and third items, which have a total weight of 50 and a total value of 220.