<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="420" alt="data structures">
  </picture>
</h1>

<p align="center"><b>Learn how computers keep things in order.</b><br>Lists, trees and graphs, in C++ and Java.</p>


These are small programs that show one idea each. Read one, run it, change something, and see what happens.

## What you can learn

**To keep things in a line**

- A list where each item points to the next: [`LinkedList.cpp`](cpp/LinkedList.cpp)
- One you can walk both ways, with patients waiting for a vaccine: [`DoubleList.cpp`](cpp/DoubleList.cpp)
- One that never ends, with football players: [`CircularList.cpp`](cpp/CircularList.cpp)

**To solve a problem by solving a smaller one**

- Lists, tables and arrays with recursion: [`cpp/recursive`](cpp/recursive)

**To sort and search**

- Bubble, selection, quicksort and heapsort, and linear and binary search: [`java/vector`](java/vector)
- The same ideas with [cars](java/cars), [employees](java/employees) and [products](java/products)

**To keep things in a tree**

- What a binary tree is: [`arbin`](java/bintree/arbin) and [`intarbin`](java/bintree/intarbin)
- A tree that stays sorted, so searching is fast: [`sortedintarbin`](java/bintree/sortedintarbin)
- A music collection that uses one: [`songs`](java/bintree/songs)

**To connect things**

- Graphs, and two ways to explore them (BFS and DFS): [`java/graphs`](java/graphs)
- The shortest way from one place to the rest (Dijkstra), and between all of them (Floyd-Warshall)
- Neighbourhoods and the roads between them: [`neighbs`](java/graphs/src/neighbs)

## Where to start

If you're new, follow this order: `LinkedList.cpp`, `cpp/recursive`, `java/vector`, `sortedintarbin`, and then `java/graphs`.

## Get it

```sh
git clone https://github.com/dejesusbg/data-structures.git && cd data-structures
```

**For C++,** you need a compiler like `g++`. Pick a file and run it:

```sh
g++ cpp/LinkedList.cpp -o list && ./list
```

**For Java,** open one of the folders in `java` with [Apache NetBeans](https://netbeans.apache.org), and press **Run**.

## Questions

**Which language are they in?** The code is in English, and what you see on the screen is mostly in Spanish.

**Should I use these in a real project?** No. C++ and Java already come with better ones. These are for understanding how they work.

**Why do some folders have `build` and `dist`?** NetBeans creates them. You can ignore them.

## Want to help?

[Open an issue](https://github.com/dejesusbg/data-structures/issues) if you find a mistake, or if something isn't clear.

[MIT license](LICENSE)
