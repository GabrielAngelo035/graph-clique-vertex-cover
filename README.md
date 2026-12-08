# Graph Problems: Maximum Clique and Vertex Cover

Java implementation of NP-hard graph problems, comparing an **exact (brute-force)** approach with a **greedy heuristic** and measuring execution time.

## What it does

- Generates a random undirected graph (adjacency matrix)
- Sorts the vertices by degree
- **Minimum vertex cover**: exact solution (tries every subset) vs. greedy heuristic
- **Maximum clique**: exhaustive search over all vertex subsets
- Prints the execution time of each approach

## Project structure

```
src/
├── Main.java    # runs the experiments and measures time
└── Grafo.java   # graph, clique and vertex cover algorithms
```

## Running

```bash
javac -d out src/*.java
java -cp out Main
```

The graph size is set in `Main.java` (`new Grafo(10)`). Keep it small: the exact algorithms are exponential.

---
Graph Theory coursework, Computer Science (IFSULDEMINAS).
