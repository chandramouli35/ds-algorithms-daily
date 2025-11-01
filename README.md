# Data Structures and Algorithms Daily Practice

Welcome to the Data Structures and Algorithms Daily Practice repository! This project is designed to help you improve your coding skills by practicing various data structures and algorithms using Python.

## Project Structure

The project is organized as follows:

- **daily/**: Contains daily practice files.

  - **YYYY-MM-DD/**: Each folder corresponds to a specific day and contains:
    - `problem.md`: Description of the problem you are working on for that day.
    - `solution.py`: Your Python solution to the problem.
    - `test_solution.py`: Test cases to validate your solution. (python -m pytest -q daily\YYYY-MM-DD\test_solution.py)

- **problems/**: Contains problem descriptions categorized by type.

  - **arrays/**: Contains problems related to arrays.
    - `two_sum.md`: Description of the "Two Sum" problem.
  - **graphs/**: Contains problems related to graphs.
    - `bfs.md`: Description of the "Breadth-First Search" problem.
  - **dynamic_programming/**: Contains problems related to dynamic programming.
    - `knapsack.md`: Description of the "Knapsack" problem.

- **solutions/**: Contains Python solutions categorized by problem type.

  - **arrays/**: Contains solutions for array problems.
    - `two_sum.py`: Python solution for the "Two Sum" problem.
  - **graphs/**: Contains solutions for graph problems.
    - `bfs.py`: Python solution for the "Breadth-First Search" problem.
  - **dynamic_programming/**: Contains solutions for dynamic programming problems.
    - `knapsack.py`: Python solution for the "Knapsack" problem.

- **src/**: Contains utility functions and data structure implementations.

  - `utils.py`: Utility functions that can be used across different solutions.
  - **data_structures/**: Contains implementations of various data structures.
    - `linked_list.py`: Implementation of a linked list data structure.

- **tests/**: Contains test cases for various components of the project.

  - `test_utils.py`: Test cases for the utility functions defined in `src/utils.py`.

- **notebooks/**: Contains Jupyter notebooks for exploratory data analysis or experimentation with algorithms.

  - `exploration.ipynb`: A notebook for exploration.

- **.gitignore**: Specifies files and directories that should be ignored by Git.

- **requirements.txt**: Lists the Python packages required for the project.

- **pyproject.toml**: Used for configuring the project and its dependencies.

## Getting Started

1. Clone the repository to your local machine.
2. Navigate to the project directory.
3. Install the required packages using:
   ```
   pip install -r requirements.txt
   ```
4. Start practicing by creating a new folder under `daily/` for today's date and adding your problem, solution, and tests.

## Contributing

Feel free to contribute by adding new problems, solutions, or improving existing ones. Make sure to follow the project structure for consistency.

Happy coding!
