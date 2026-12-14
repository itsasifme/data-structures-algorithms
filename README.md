<div align="center">

# data-structures-algorithms

Data structures and algorithms in Go, with runnable examples for linked lists, trees and sorting.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

</div>

---

Each Go file is a small `main` program you can run on its own. The `.txt` files hold short notes for each topic.

## Topics

| Topic | Examples |
|---|---|
| Stack | Fixed-size stack, slice stack, slice with a length counter |
| Queue | Simple queue and circular queues |
| Linked list | Singly, doubly (with and without tail) and circular |
| Hash map | Separate chaining, linear probing, quadratic probing, double hashing, Go's built-in map |
| Recursion | Tail, head and tree recursion |
| Binary tree | Full, perfect, complete and balanced trees, binary search tree |
| Heap | Min heap and max heap |
| Graph | Adjacency matrix, adjacency list, DFS and BFS |
| Searching | Linear search and binary search |
| Sorting | Selection, bubble, insertion, merge, quick and heap sort |

The `JavaScript` folder has my older solutions to HackerRank-style problems, such as sock merchant, migratory birds and anagram checks.

## Run an example

You need Go 1.18 or later.

```bash
git clone https://github.com/itsasifme/data-structures-algorithms.git
cd data-structures-algorithms/GoLang
go run "11 Sorting/04_mergeSort.go"
```

For a JavaScript file, use Node.js:

```bash
node JavaScript/binarySearch.js
```
