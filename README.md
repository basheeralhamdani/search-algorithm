# Search Algorithm Implementation

A comprehensive implementation of various search algorithms for maze solving, including uninformed and informed search strategies. This project demonstrates the practical application of AI search algorithms with visual maze solving capabilities.

## 🔍 Algorithms Implemented

### Uninformed Search
- **Depth-First Search (DFS)** - Explores as far as possible along each branch before backtracking
- **Breadth-First Search (BFS)** - Explores all neighbors at the current depth before moving to the next depth level

### Informed Search
- **Best-First Search (Greedy)** - Uses heuristic function to guide search toward the goal
- **A* Search** - Combines actual cost and heuristic for optimal pathfinding

## 📁 Project Structure

```
search-algorithm/
├── full_search_proj.ipynb    # Complete implementation with all 4 algorithms
├── maze.ipynb               # Basic implementation (DFS & BFS only)
├── maze.txt                 # Small test maze
├── maze1.txt               # Large complex maze
├── README.md               # Project documentation
└── .gitignore             # Git ignore file
```

## 🚀 Features

- **Interactive Algorithm Selection** - Choose between DFS, BFS, Best-First, or A*
- **Visual Maze Representation** - ASCII art display of mazes and solutions
- **Performance Metrics** - Track number of states explored for algorithm comparison
- **Image Generation** - Create visual PNG outputs of solved mazes
- **Multiple Maze Support** - Test with different maze configurations
- **Solution Path Visualization** - Clear marking of optimal paths found

## 🛠️ Requirements

```python
# Core dependencies
PIL (Pillow)  # For image generation
sys           # System operations
heapq         # Priority queue for A* and Best-First
```

## 📖 Usage

### Full Implementation (Recommended)

Run `full_search_proj.ipynb` for access to all algorithms:

```python
# The notebook will prompt for:
# 1. Algorithm choice: DFS, BFS, BEST, ASTAR
# 2. Maze file: maze.txt or maze1.txt (or custom)

# Example interaction:
Algorithms: DFS, BFS, BEST, ASTAR
Enter search algorithm: ASTAR
Enter maze filename: maze1.txt
```

### Basic Implementation

Run `maze.ipynb` for DFS and BFS only:

```python
# Prompts for:
# 1. Search type: DFS or BFS
# 2. Maze filename

# Example:
inter the type of search: BFS
inter file name: maze.txt
```

## 🗺️ Maze Format

Mazes use the following character encoding:
- `A` - Start position
- `B` - Goal position  
- `#` or `█` - Walls
- ` ` (space) - Open paths

### Example Maze:
```
#############################
#A                 #       ##
#####   ######### ##### #####
#       #       #     #    ##
# ##### #####   ##### #######
# #         #   #           #
# ######### #   # ####### ###
#       #   #####       #   #
### ### # ########### ### ###
#   #   #                   #
# ##### ######### ######### #
#     # #         #   #     #
# ### # # ######### # ##### #
#   # #   #       # #       #
##### ##### ##### # #########
#         #     # #         #
##### ######### ### #########
#     #         #     #     #
### ##### ####### ##### #####
#         #                 #
###########################B#
```

## 📊 Algorithm Comparison

| Algorithm | Completeness | Optimality | Time Complexity | Space Complexity |
|-----------|-------------|------------|-----------------|------------------|
| DFS       | No*         | No         | O(b^m)          | O(bm)           |
| BFS       | Yes         | Yes**      | O(b^d)          | O(b^d)          |
| Best-First| No          | No         | O(b^m)          | O(b^m)          |
| A*        | Yes***      | Yes***     | O(b^d)          | O(b^d)          |

*Complete in finite spaces  
**Optimal when step costs are equal  
***With admissible heuristic

## 🎯 Output Features

### Console Output
- Original maze display
- Algorithm performance metrics
- Solution path visualization with `*` markers
- Explored states marked with `.`

### Image Output
- High-quality PNG generation
- Color-coded visualization:
  - 🔴 Red: Start position
  - 🟢 Green: Goal position
  - 🟡 Yellow: Solution path
  - 🔴 Light Red: Explored states
  - ⚫ Dark Gray: Walls
  - ⚪ Light Gray: Open spaces

## 🧮 Heuristic Function

The informed search algorithms use **Manhattan Distance** as the heuristic:

```python
def heuristic(self, state):
    row, col = state
    goal_row, goal_col = self.goal
    return abs(row - goal_row) + abs(col - goal_col)
```

This heuristic is:
- **Admissible** - Never overestimates the actual cost
- **Consistent** - Satisfies the triangle inequality
- **Efficient** - O(1) computation time

## 🔧 Customization

### Creating Custom Mazes
1. Create a text file with your maze layout
2. Use `A` for start, `B` for goal, `#` for walls, spaces for paths
3. Ensure exactly one start and one goal position
4. Run the algorithm with your custom filename

### Modifying Algorithms
The modular design allows easy extension:
- Add new frontier types for different search strategies
- Modify heuristic functions for different distance metrics
- Extend visualization options

## 📈 Performance Analysis

Test results on `maze1.txt` (29x21 maze):

| Algorithm | States Explored | Solution Quality |
|-----------|----------------|------------------|
| DFS       | ~106           | Suboptimal       |
| BFS       | ~251           | Optimal          |
| Best-First| ~98-228        | Suboptimal       |
| A*        | ~216-228       | Optimal          |

## 🤝 Contributing

Feel free to contribute by:
- Adding new search algorithms
- Improving visualization features
- Creating more complex maze examples
- Optimizing performance
- Adding unit tests

## 📝 License

This project is open source and available under the MIT License.

## 🎓 Educational Value

This implementation serves as an excellent educational resource for:
- Understanding fundamental AI search algorithms
- Comparing algorithm performance and characteristics
- Visualizing search behavior and solution quality
- Learning about heuristic design and admissibility

Perfect for computer science students studying artificial intelligence, algorithms, and data structures.
