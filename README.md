# Uninformed Search Algorithms

This project implements several **Uninformed Search Strategies** using the classic **Missionaries and Cannibals Problem**.

---

# Author

**Samik (SE24UCSE184)**

---

# Problem Description

There are:

* **3 Missionaries**
* **3 Cannibals**
* **1 Boat** (capacity = 2)

## Rules

* If **cannibals outnumber missionaries** on any side, the missionaries will be eaten.
* The **boat can carry at most 2 people** at a time.
* The boat cannot cross the river empty.

## Goal

Move **all missionaries and cannibals safely from the left bank to the right bank** without violating the rules.

---

# Implemented Algorithms

The following **Uninformed Search Algorithms** are implemented:

* **Breadth First Search (BFS)**
* **Depth First Search (DFS)**
* **Depth-Limited Search (DLS)**
* **Iterative Deepening Search (IDS)**

Each algorithm outputs:

* Intermediate explored states
* Final solution path
* Number of nodes explored
* Execution time

---

# Running the Program

Run the following command:

```bash
python search_algorithms.py
```

---

# Example Output

```
BFS Expansion Order:
(M=3, C=3, Boat=Left)
(M=3, C=1, Boat=Right)
(M=3, C=2, Boat=Left)
...

Solution Path:
(3,3,L) → (3,1,R) → (3,2,L) → ...

Nodes Explored: 15
Execution Time: 0.002 seconds
```

---

# Comparison of Algorithms

| Algorithm | Optimal Solution | Memory Usage |
| --------- | ---------------- | ------------ |
| BFS       | Yes              | High         |
| DFS       | No               | Low          |
| DLS       | Depends on Limit | Low          |
| IDS       | Yes              | Moderate     |

---

# Concepts Demonstrated

This project demonstrates key **Artificial Intelligence search concepts**:

* State Space Representation
* Uninformed Search Strategies
* Search Tree Exploration
* Problem Solving in AI

---

# Project Structure

```
Uninformed-Search/
│
├── search_algorithms.py
└── README.md
```

---

# Technologies Used

* Python
* Basic Data Structures
* AI Search Algorithms
