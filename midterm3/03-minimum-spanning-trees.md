# Minimum Spanning Trees

**What this file covers:** spanning trees and MSTs, why greedy works (cut and cycle properties), union-find, Kruskal and Prim traced on the lecture practice graph, running times, and the HW4 "fewest red edges" reweighting trick. The MST slides give only a one-line idea per algorithm, so the pseudocode is CLRS's (`MST-KRUSKAL`, `MST-PRIM`).

**Contents:** [Spanning trees and MSTs](#spanning-trees-and-msts) · [Practice graph](#the-lecture-practice-graph) · [Cut and cycle](#why-greedy-works-cut-and-cycle) · [Union-find](#union-find-disjoint-sets) · [Kruskal](#kruskals-algorithm) · [Prim](#prims-algorithm) · [Running times](#running-times-kruskal-vs-prim) · [HW4 fewest red edges](#hw4-fewest-red-edges-reweighting-trick) · [Check yourself](#check-yourself)

## Spanning trees and MSTs

**In plain words:** a spanning tree keeps just enough edges to hold every vertex together, with no loops. A minimum spanning tree does this as cheaply as possible.

- **Spanning tree** (slide: "a tree that connects all of the vertices"): a subgraph T of a connected undirected graph G that contains every vertex of G and is a tree (connected, no cycles).
- **Cost** of T: w(T) = the sum of w(e) over all edges e in T.
- **Minimum spanning tree (MST)**: a spanning tree of minimum total cost. The input is a connected, undirected, weighted graph G = (V, E) with w : E → ℝ.

**MST properties (slide 7):**

| Property | Why |
|---|---|
| It has n − 1 edges | Every tree on n vertices has n − 1 edges |
| It has no cycles | It is a tree |
| It might not be unique | Equal weights can give several trees with the same minimum cost. If all weights are distinct, the MST is unique. |

The intro slides (3-5) show this on a 9-vertex graph: spanning trees of cost 46 and 44, then the MST of cost 33. Slide 7 shows a *different* MST of cost 33, with A–H (8) used instead of B–C (8).

Three facts that come up in exam questions:
- **Only the order of the weights matters.** Negative weights are fine. Adding the same constant to every edge does not change which trees are MSTs, because every spanning tree has exactly n − 1 edges. Shortest paths do **not** behave this way (see the [common mistake in 04](04-shortest-paths.md#dijkstra-fails-with-a-negative-edge)).
- **An MST is not a shortest-path tree.** The path between two vertices inside the MST can be longer than the shortest path in G.
- If G is disconnected there is no spanning tree. Kruskal then returns a minimum spanning *forest*. Prim only spans the component that contains its start vertex.

## The lecture practice graph

Both traces below use the graph from slides 8, 9, 15 and 16 ("Practice… Use Kruskal's / Prim's Algorithm to find MST"). It has 8 vertices and 13 edges. The edge list was read from the slide file and matches the weights printed on the slide.

```
           8       4
       B ----- C ----- D
      /|      /|      /|\
   4 / |   7 / |   9 / | \ 9
    /  |    /  |    /  |  \
   A   |12 /   |11 /   |14 E
    \  |  /    |  /    |  /
   8 \ | /     | /     | / 3
      \|/      |/      |/
       H ----- G ----- F
           5       1
```

| Edge | w | Edge | w | Edge | w |
|---|---|---|---|---|---|
| A–B | 4 | C–D | 4 | D–G | 9 |
| A–H | 8 | C–G | 11 | E–F | 3 |
| B–C | 8 | C–H | 7 | F–G | 1 |
| B–H | 12 | D–E | 9 | G–H | 5 |
| | | D–F | 14 | | |

The diagonals are C–H (7) and D–G (9). The verticals are B–H (12), C–G (11) and D–F (14).

Adjacency lists (Prim scans these):
```
A: B 4, H 8                 E: D 9, F 3
B: A 4, C 8, H 12           F: D 14, E 3, G 1
C: B 8, D 4, G 11, H 7      G: C 11, D 9, F 1, H 5
D: C 4, E 9, F 14, G 9      H: A 8, B 12, C 7, G 5
```

Slide 9 ("One of the answers") gives the MST {A–B, B–C, C–D, C–H, G–H, F–G, E–F} with **cost 32**. Two edges tie at weight 8 (A–H and B–C), so there are two MSTs. **Ties in both traces are broken alphabetically.**

## Why greedy works: cut and cycle

**In plain words:** at every step, the cheapest edge that connects something new can never be a mistake, and the most expensive edge on a loop is never needed.

- A **cut** splits V into two groups, S and V − S. An edge **crosses** the cut if it has one endpoint on each side.
- **Cut property:** for any cut, a lightest edge crossing it belongs to some MST. CLRS calls it a *light edge* and proves it is *safe* to add.
- **Cycle property:** if one edge on a cycle is strictly heavier than all the others on that cycle, it is in no MST.
- **Prim** takes the lightest edge leaving the current tree. This is the cut property with S = the tree's vertices.
- **Kruskal** takes the lightest edge that joins two different components. This is the cut property with S = one of those components. An edge that Kruskal skips would close a cycle whose other edges all came earlier in sorted order, so it is a heaviest edge on that cycle.

Erickson uses different words for the same ideas. An edge is *useless* if both of its endpoints are already in the same component, and *safe* if it is the lightest edge leaving some component. He calls Prim's algorithm "Jarník's algorithm".

## Union-find (disjoint sets)

**In plain words:** union-find keeps track of which vertices are already connected to each other. It quickly answers "are u and v in the same piece?" and merges two pieces. Kruskal uses it to detect cycles.

| Operation | Meaning |
|---|---|
| MAKE-SET(x) | create the set {x} |
| FIND-SET(x) | return the *representative* (root) of x's set. Two elements are in the same set exactly when they have the same root. |
| UNION(x, y) | merge the set containing x with the set containing y |

Each set is stored as a rooted tree in which every element points to its parent, and the root is the representative. Slide 14 draws elements 0-9. All ten start as singletons. After a union, 2 hangs under 1. In the last picture there are 6 sets:

```
0    1    3      5  6  7        sets: {0} {1,2} {3,4,8,9} {5} {6} {7}
     |   / \                    FIND-SET(8): 8 -> 4 -> 3, returns 3
     2  4   9
        |
        8
```

```
MAKE-SET(x)
    x.parent = x
    x.size = 1

FIND-SET(x)
    if x.parent != x
        x.parent = FIND-SET(x.parent)      // path compression
    return x.parent

UNION(x, y)
    rx = FIND-SET(x);  ry = FIND-SET(y)
    if rx == ry: return
    if rx.size < ry.size: swap rx and ry
    ry.parent = rx                         // union by size: small tree goes under big root
    rx.size = rx.size + ry.size
```

| Implementation | Cost of FIND-SET |
|---|---|
| Parent pointers only | O(n) worst case (the tree can become a long chain) |
| Union by size (CLRS uses the equivalent "union by rank") | O(log n), because tree height stays at most log₂ n |
| Union by size + path compression | O(α(n)) amortized, which is effectively constant |

## Kruskal's algorithm

**In plain words** (slide 13): "Keep selecting the smallest edge of the graph". The caveat is to **skip any edge that would make a cycle**. Kruskal grows a forest of pieces that merge into one tree.

```
MST-KRUSKAL(G, w)
1  A = ∅
2  for each vertex v ∈ G.V
3      MAKE-SET(v)
4  sort the edges of G.E into nondecreasing order by weight w
5  for each edge (u, v) ∈ G.E, taken in nondecreasing order by weight
6      if FIND-SET(u) ≠ FIND-SET(v)        // different components, so no cycle
7          A = A ∪ {(u, v)}
8          UNION(u, v)
9  return A
```

**Trace on the practice graph.** Sorted order: F–G 1, E–F 3, A–B 4, C–D 4, G–H 5, C–H 7, A–H 8, B–C 8, D–E 9, D–G 9, C–G 11, B–H 12, D–F 14. Union uses the pseudocode above: the smaller tree goes under the bigger root, and on a tie the second root goes under the first.

| Step | Edge (w) | FIND(u) | FIND(v) | Action | Components after the step | Total |
|---|---|---|---|---|---|---|
| 0 | — | | | MAKE-SET for every vertex | {A} {B} {C} {D} {E} {F} {G} {H} | 0 |
| 1 | F–G (1) | F | G | add; G under F | {A} {B} {C} {D} {E} {F,G} {H} | 1 |
| 2 | E–F (3) | E | F | add; E under F | {A} {B} {C} {D} {E,F,G} {H} | 4 |
| 3 | A–B (4) | A | B | add; B under A | {A,B} {C} {D} {E,F,G} {H} | 8 |
| 4 | C–D (4) | C | D | add; D under C | {A,B} {C,D} {E,F,G} {H} | 12 |
| 5 | G–H (5) | F | H | add; H under F | {A,B} {C,D} {E,F,G,H} | 17 |
| 6 | C–H (7) | C | F | add; C under F | {A,B} {C,D,E,F,G,H} | 24 |
| 7 | A–H (8) | A | F | add; A under F | {A,B,C,D,E,F,G,H} | 32 |
| 8 | B–C (8) | F | F | **skip**: same set, it would close the cycle B–A–H–C–B | unchanged | 32 |
| 9-13 | D–E, D–G, C–G, B–H, D–F | F | F | skip (everything is in one set) | unchanged | 32 |

**Result:** {F–G, E–F, A–B, C–D, G–H, C–H, A–H}, which is 7 = n − 1 edges with **cost 32**. You may stop as soon as you have n − 1 edges. This differs from slide 9's answer only in the tie: here A–H came before B–C. Sorting B–C first would give exactly slide 9's tree.

> **Exam tip:** When asked to "run Kruskal", list the edges in the order you consider them, write *added* or *rejected (cycle)* next to each one, and give the final total. The grader wants to see that every rejection is justified.

## Prim's algorithm

**In plain words** (slide 13): "Start from a Vertex and choose the smallest connected edge". Prim grows **one** tree. At each step it adds the cheapest edge with exactly one endpoint in the tree.

Bookkeeping: v.key is the weight of the cheapest edge from v to the tree so far (∞ if there is none), and v.π is the tree vertex at the other end of that edge. The min-priority queue Q holds every vertex that is not yet in the tree, keyed by v.key.

```
MST-PRIM(G, w, r)
1   for each u ∈ G.V
2       u.key = ∞
3       u.π = NIL
4   r.key = 0
5   Q = G.V                                // min-priority queue on key
6   while Q ≠ ∅
7       u = EXTRACT-MIN(Q)                 // adds u (and edge u.π–u) to the tree
8       for each v ∈ G.Adj[u]
9           if v ∈ Q and w(u, v) < v.key
10              v.π = u
11              v.key = w(u, v)            // DECREASE-KEY
```

When Q is empty, the MST is {(v, v.π) : v ≠ r}.

**Trace on the practice graph from r = A.** The Q column shows `vertex key(π)` after the step, sorted by key.

| Step | EXTRACT-MIN (key) | Tree edge added | Keys lowered while scanning u's neighbours | Q after the step | Total |
|---|---|---|---|---|---|
| 0 | — | — | A.key = 0 | A 0, B ∞, C ∞, D ∞, E ∞, F ∞, G ∞, H ∞ | 0 |
| 1 | A (0) | none (root) | B ∞→4; H ∞→8 | B 4(A), H 8(A), C ∞, D ∞, E ∞, F ∞, G ∞ | 0 |
| 2 | B (4) | A–B 4 | C ∞→8; H stays 8 (12 is not < 8) | C 8(B), H 8(A), D ∞, E ∞, F ∞, G ∞ | 4 |
| 3 | C (8), alphabetical tie with H | B–C 8 | D ∞→4; G ∞→11; H 8→7 | D 4(C), H 7(C), G 11(C), E ∞, F ∞ | 12 |
| 4 | D (4) | C–D 4 | E ∞→9; F ∞→14; G 11→9 | H 7(C), E 9(D), G 9(D), F 14(D) | 16 |
| 5 | H (7) | C–H 7 | G 9→5 | G 5(H), E 9(D), F 14(D) | 23 |
| 6 | G (5) | G–H 5 | F 14→1 | F 1(G), E 9(D) | 28 |
| 7 | F (1) | F–G 1 | E 9→3 | E 3(F) | 29 |
| 8 | E (3) | E–F 3 | none (D and F have left Q) | empty | 32 |

**Result:** {A–B, B–C, C–D, C–H, G–H, F–G, E–F}, **cost 32**. This is exactly slide 9's answer. Prim added the edges in the order 4, 8, 4, 7, 5, 1, 3, which is not sorted order. Extracting H instead of C at step 3 would give Kruskal's tree.

> **Common mistake:** Setting `v.key = u.key + w(u, v)`. That is Dijkstra, which the Week 12 slides say "looks a lot like Prim's algorithm, but computing v.d, and using shortest-path weights as keys" ([Dijkstra](04-shortest-paths.md#dijkstras-algorithm)). Prim's key is the weight of **one** edge into the tree, w(u, v); Dijkstra's key is the whole path weight from s.

> **Common mistake:** Choosing the globally smallest unused edge while running Prim. That is Kruskal. Prim only looks at edges that touch the current tree.

## Running times: Kruskal vs Prim

**Kruskal:**

| Work | Cost |
|---|---|
| Sort the m edges | O(m log m) |
| n MAKE-SET, 2m FIND-SET, n − 1 UNION | O(m α(n)) with path compression, O(m log n) with union by size only |
| **Total** | **O(m log m) = O(m log n)** ([log m = O(log n)](01-graph-foundations.md#graph-size-complete-graphs-sparse-vs-dense)) |

**Prim:**

| Work | Binary heap | Fibonacci heap | Plain array (no heap) |
|---|---|---|---|
| n EXTRACT-MIN | O(n log n) | O(n log n) amortized | O(n²) (scan for the min) |
| ≤ 2m key checks / DECREASE-KEY (sum of degrees = 2m) | O(m log n) | O(m) amortized | O(m) |
| **Total** | **O((n + m) log n)** | O(m + n log n) | O(n²) |

The "v ∈ Q" test is O(1) with a boolean array `inQ[v]`. The HW4 solution quotes Prim as O((n + m) log n) and Kruskal as O(m log m).

| | Kruskal | Prim |
|---|---|---|
| Grows | a forest whose pieces merge | one tree from a start vertex r |
| Next edge | globally lightest edge joining two *different* components | lightest edge with exactly one endpoint in the tree |
| Data structure | sorted edge list + union-find | min-priority queue of vertices keyed by v.key |
| Cycle check | explicit: FIND-SET(u) ≠ FIND-SET(v) | implicit: only v ∈ Q is considered |
| Time | O(m log m) = O(m log n) | O((n + m) log n) binary heap; O(n²) array |
| Best when | sparse graph, edges given as a list, or you need a spanning forest | dense graph (m ≈ n²: the array version is O(n²)) |

## HW4: fewest red edges (reweighting trick)

**In plain words:** turn "use as few red edges as possible" into "minimise the total weight" by making red edges expensive, then run an ordinary MST algorithm.

> **HW4 Q3.** Let G be an undirected connected graph of n vertices and m edges. Suppose each edge of G has a color of either blue or red. Design an algorithm to find a spanning tree T of G such that T has as few red edges as possible. Your algorithm should run in O((n + m) log n) time.

**Official solution:** "Assign a weight of 2 for red edges, and weight of 1 for blue edges. With the weights of the edges defined, use Prim's algorithm (O((n + m) log n)) or Kruskal's algorithm (O(m log m))."

**Why it is correct.** Every spanning tree has exactly n − 1 edges. If T has r red edges, then

```
w(T) = 2r + 1·(n − 1 − r) = (n − 1) + r
```

The first term is the same for every spanning tree, so minimising w(T) is the same as minimising r. Kruskal's bound also fits the required time: m log m ≤ 2m log n = O((n + m) log n).

**Example.** Edges: A–B blue, C–D blue, A–C red, A–D red, B–C red (n = 4).

```
    A ---- blue ---- B
    | \              |
    |   \ red        |
red |     \          | red
    |       \        |
    D ---- blue ---- C
```

Kruskal adds A–B (1) and C–D (1), giving pieces {A,B} and {C,D}. All red edges weigh 2, and the first one in alphabetical order, A–C, joins the two pieces. T = {A–B, C–D, A–C}, so r = 1 and w(T) = 4 = (n − 1) + 1. Zero red edges is impossible, because the blue edges alone leave two pieces.

| Goal | Reweight | Then |
|---|---|---|
| Fewest red edges | red = 2, blue = 1 (red = 1, blue = 0 also works) | any MST algorithm |
| Most red edges (fewest blue) | red = 1, blue = 2 | any MST algorithm |
| Maximum-weight spanning tree | w'(e) = −w(e) (negative weights are fine for MST) | any MST algorithm |

> **Exam tip:** With only two distinct weights you do not need a comparison sort. Run Kruskal on all blue edges and then all red edges, which is O((n + m) α(n)). Faster than required is still full credit. Do state why the reweighting preserves the answer (the (n − 1) + r line). That justification is what the grader looks for. More reweighting and graph-modification tricks are in [graph reductions](05-graph-reductions.md).

## Check yourself

1. A connected graph has 10 vertices and 25 edges. How many edges does every spanning tree have? If Kruskal scans all edges, how many does it reject?
<details><summary>Answer</summary>

Every spanning tree has n − 1 = 9 edges. Kruskal rejects 25 − 9 = 16 edges.
</details>

2. What exactly does Kruskal check before adding edge (u, v), and what does the check prevent?
<details><summary>Answer</summary>

It checks FIND-SET(u) ≠ FIND-SET(v), meaning u and v are in different components. If they were in the same component, the edge would close a cycle.
</details>

3. Run Prim on the practice graph starting from E (ties broken alphabetically). Which three edges are added first, in order?
<details><summary>Answer</summary>

E–F (3), then F–G (1), then G–H (5). The rest are C–H (7), C–D (4), A–H (8) (A and B tie at 8, and A comes first) and A–B (4), for a total of 32. Note that 3 is added before 1: Prim does not add edges in sorted order.
</details>

4. Why does giving red edges weight 2 and blue edges weight 1 minimise the number of red edges?
<details><summary>Answer</summary>

Every spanning tree has n − 1 edges, so a tree with r red edges weighs 2r + (n − 1 − r) = (n − 1) + r. The minimum weight therefore means the minimum r.
</details>

5. Add 10 to every edge weight. Can the MST change? Can a shortest path change?
<details><summary>Answer</summary>

The MST cannot change, because every spanning tree gains exactly 10(n − 1). A shortest path can change, because paths with more edges gain more. Example: with A–B 1, B–C 1, A–C 3, the shortest A-to-C path is A–B–C (2). After adding 10 it costs 22, while A–C costs 13.
</details>

6. Triangle with A–B 2, B–C 2, A–C 3. What is the MST? Is the A-to-C path inside it a shortest path?
<details><summary>Answer</summary>

The MST is {A–B, B–C} with cost 4. The A-to-C path in the MST costs 4, but the shortest path is the edge A–C, which costs 3. An MST is not a shortest-path tree.
</details>

7. The graph is dense, with m = Θ(n²). Which MST implementation is fastest?
<details><summary>Answer</summary>

Prim with a plain array, at O(n²). Kruskal takes O(n² log n), and Prim with a binary heap takes O((n + m) log n) = O(n² log n).
</details>

8. Do Kruskal and Prim still work when some edge weights are negative?
<details><summary>Answer</summary>

Yes. Both only compare weights, so negative weights cause no problem. This is unlike Dijkstra. It is also why negating all weights gives a maximum spanning tree.
</details>
