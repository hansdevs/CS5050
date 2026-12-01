# Graph Foundations: Vocabulary and Representations

**What this file covers:** the exam vocabulary (vertex, edge, degree, walk, path, cycle, DAG, connectivity), the degree-sum facts, and adjacency matrix vs adjacency list with the cost of every operation.

**Contents:** [Glossary](#glossary) · [Degree](#degree-and-the-degree-sum-facts) · [Walks and paths](#walks-and-paths) · [Cycles and DAGs](#cycles-and-dags) · [Connectivity](#connectivity) · [Graph size](#graph-size-complete-graphs-sparse-vs-dense) · [Adjacency matrix](#adjacency-matrix) · [Adjacency list](#adjacency-list) · [Matrix vs list](#matrix-vs-list-cost-table-and-when-to-use-which) · [Check yourself](#check-yourself)

**Notation (all files):** n = |V| vertices and m = |E| edges; |V'| and |E'| are the sizes of a constructed graph G'. The slides write O(V + E) and O(VE); these are O(n + m) and O(nm).

## Glossary

The tiny examples in the table use these three graphs from the slides.

```
Graph A (airports, directed)    Graph U (undirected)     Graph D (directed)

        ORD                     1 ------ 2               1 ----> 2
      /  |  \                   |      / | \             ^ \
   CMI   |   MSP                |    /   |   3           |  \
      \  |                      |  /     |  /            |   v
        DFW                     5 ------ 4               4 <-- 3
```

- **Graph A** (Week 10 "Paths" slide). Each line is a pair of opposite arrows: ORD→CMI, CMI→ORD, ORD→MSP, MSP→ORD, ORD→DFW, DFW→ORD, CMI→DFW, DFW→CMI (8 directed edges).
- **Graph U** (CLRS example on the representations slides): 1–2, 1–5, 2–3, 2–4, 2–5, 3–4, 4–5 (7 undirected edges).
- **Graph D** ("What is Graph Theory?" slide): 1→2, 1→3, 3→4, 4→1 (4 directed edges).

| Term | In plain words | Precise definition (course wording where there is one) | Tiny example |
|---|---|---|---|
| Graph G = (V, E) | Dots and the lines between them | A set V of vertices and a set E of edges connecting them | U: n = 5, m = 7 |
| Vertex (node) | A dot | An element of V | ORD in A |
| Edge | A line between two dots | e = (u, v) connects u and v; it may have a weight/cost | (1, 2) in U |
| Directed graph | One-way streets | Each edge has a direction u → v, so (u, v) and (v, u) are different edges | D; Instagram "follows" |
| Undirected graph | Two-way streets | Edges have no direction; (u, v) and (v, u) are the same edge | U |
| Weighted graph | Every edge has a price | A weight function w : E → ℝ gives each edge a number | road lengths |
| Adjacent | Joined by an edge | u is adjacent to v if (u, v) is an edge | In U, 1 and 5 are adjacent; 1 and 3 are not |
| Incident | The edge touches the vertex | Edge e = (u, v) is incident to both u and v | 1–2 is incident to 1 and to 2 |
| Degree deg(v) | Number of edges touching v | The number of edges incident to v | In U, deg(2) = 4 |
| Indegree / outdegree | Arrows in / arrows out | The number of incoming / outgoing edges of v (directed graphs) | In D, indeg(1) = 1, outdeg(1) = 2 |
| Source / sink | Nothing comes in / nothing goes out | A vertex with indegree 0 / outdegree 0 | In D, 2 is a sink |
| Walk | Any route along the edges; repeats allowed | A sequence of vertices v1, ..., vk with an edge from each vi to vi+1 | DFW, ORD, CMI, DFW in A |
| Path | A walk that never revisits a vertex | A walk with no repeated vertex: "a walk may have cycles in it, a path must not" | MSP, ORD, DFW in A |
| Length of a path | Number of hops | The number of edges of the path | MSP, ORD, DFW has length 2 |
| Weight (cost) of a path | Total price | The sum of the weights of all edges of the path | edges of weight 3 and 4 give weight 7 |
| Reachable | You can get there | v is reachable from u if there is a path from u to v | In D, 2 is reachable from 4 (4, 1, 2) |
| Cycle | A round trip | A path that starts and ends at the same vertex (only first = last repeats) | DFW, ORD, CMI, DFW in A |
| Acyclic | No round trips | The graph has no cycle | a family tree |
| DAG | One-way graph with no round trips | A directed graph that has no cycles (directed acyclic graph) | 1→2, 2→3, 2→4, 3→5, 4→5 |
| Connected | All in one piece | An undirected graph with a path between every pair of vertices | U |
| Strongly connected | Everyone reaches everyone, following arrows | A directed graph with a path u to v and a path v to u for every pair u, v | A is; D is not |
| Complete graph | Every possible edge is there | Every pair of vertices has an edge | 4 vertices, 6 edges |
| Tree | Connected, no cycles | A connected, acyclic undirected graph; it always has n − 1 edges | 1–2, 2–3, 2–4, 4–5 |
| Spanning tree | A tree that reaches every vertex of G | A subgraph of G that is a tree containing all vertices of G ("a tree that connects all of the vertices") | that same tree inside U; see [MSTs](03-minimum-spanning-trees.md#spanning-trees-and-msts) |
| Sparse / dense | Few edges / close to the maximum | Informal: m = O(n) / m = Θ(n²) | a maze grid is sparse |

## Degree and the degree-sum facts

**In plain words:** the degree of a vertex counts the edges sticking out of it. Every edge has two ends, so adding up all the degrees counts every edge exactly twice.

| Fact (slides) | Value | Why |
|---|---|---|
| Sum of the degrees of all vertices (undirected) | 2m | each edge is incident to 2 vertices, so it is counted once at each end |
| Sum of the indegrees of all vertices (directed) | m | each edge has exactly one head (the vertex it points to) |
| Sum of the outdegrees of all vertices (directed) | m | each edge has exactly one tail (the vertex it leaves) |

Check on U and D:

| v in U | 1 | 2 | 3 | 4 | 5 | Sum |
|---|---|---|---|---|---|---|
| deg(v) | 2 | 4 | 2 | 3 | 3 | 14 = 2 · 7 |

| v in D | 1 | 2 | 3 | 4 | Sum |
|---|---|---|---|---|---|
| indeg(v) | 1 | 1 | 1 | 1 | 4 = m |
| outdeg(v) | 2 | 0 | 1 | 1 | 4 = m |

**Consequence (Handshaking Lemma, from the "Even Number of Odd Degree" proof-blocks slide):** every undirected graph has an even number of vertices of odd degree. The total is even (2m), and the even-degree vertices add up to an even number, so the odd-degree vertices must also add up to an even number, which needs an even count of them. In U the odd-degree vertices are 4 and 5: two of them.

> **Exam tip:** "Sum of degrees = 2m" is why BFS and DFS run in O(n + m). With adjacency lists, scanning every vertex's list touches 2m entries in total (m if directed), plus O(n) work for the vertices themselves.

> **Common mistake:** In a directed graph, plain "degree" is ambiguous, so say indegree or outdegree. If you mean the total, deg(v) = indeg(v) + outdeg(v), and those totals add up to 2m.

## Walks and paths

Week 12 slide "Path vs. Walk": **"A walk may have cycles in it, a path must not."** (Definitions in the [glossary](#glossary); in a directed graph each edge must point from vi to vi+1.)

> **Exam tip:** The Week 10 "Paths" slide defines a path as "a sequence of nodes v1, v2, ... vn, such that there is an edge between each consecutive node", and calls DFW, ORD, CMI, DFW a path. That is really the walk definition. The Week 12 deck (and Erickson) separate the two words, so use the Week 12 meaning on the exam. Some textbooks say "path" where we say walk, and "simple path" where we say path.

Examples on graph A:

| Sequence | Walk? | Path? | Why |
|---|---|---|---|
| MSP, ORD, DFW | yes | yes | edges MSP→ORD and ORD→DFW exist; no vertex repeats |
| CMI, ORD, MSP | yes | yes | the slide's "shortest path from CMI to MSP": length 2 |
| DFW, ORD, CMI, DFW | yes | no | DFW repeats (this is a cycle) |
| MSP, ORD, CMI, ORD, DFW | yes | no | ORD repeats |
| CMI, MSP | no | no | there is no edge CMI→MSP |

**Fact:** if there is a walk from u to v, there is also a path from u to v. Cut out the piece between two visits to the same vertex and repeat until nothing repeats. So "v is reachable from u" means the same thing with either word.

> **Exam tip:** When a problem says "walk" (for example the French Flag Walk), the answer may revisit vertices. Do not add a "no repeats" rule that the problem did not ask for.

### Length vs weight

**In plain words:** length counts edges, and weight adds up the numbers on the edges. "Shortest" means fewest edges in an unweighted graph and smallest total weight in a weighted graph.

```
s --1--> a --1--> b --1--> t
|                          ^
+------------10------------+
```

Edges: s→a (weight 1), a→b (1), b→t (1), s→t (10).

| Path | Length (number of edges) | Weight (sum of edge weights) |
|---|---|---|
| s, t | 1 | 10 |
| s, a, b, t | 3 | 1 + 1 + 1 = 3 |

BFS finds the path with the fewest edges (s, t). A weighted shortest-path algorithm finds the cheapest one (s, a, b, t). To choose the algorithm, see [Which algorithm do I use?](04-shortest-paths.md#which-algorithm-do-i-use).

## Cycles and DAGs

Precise (slide): **"In a graph, a cycle is a path that starts and ends at the same node."** Written out: v1, v2, ..., vk, v1, where v1, ..., vk are distinct and each consecutive pair is joined by an edge. Its length is k, the number of edges.

The slide's examples in graph A: DFW, ORD, CMI, DFW (length 3) and MSP, ORD, MSP (length 2).

> **Common mistake:** MSP, ORD, MSP is a cycle only because A is directed with arrows both ways, so MSP→ORD and ORD→MSP are two different edges. In an undirected graph, going out and back along the same edge is not a cycle, and an undirected cycle needs at least 3 distinct vertices. (This is the standard convention; the slides do not discuss it.)

### "How many cycles does this graph have?"

The slide's graph:

```
    1 <-----+
    |       |
    v       |
    2       |
   ^ |      |
   | v      |
    3 ------+
    |
    v
    4
```

Edges: 1→2, 2→3, 3→2, 3→1, 3→4.

| Cycle | Written once from each possible start vertex | Count |
|---|---|---|
| 2→3→2 | 2, 3, 2 and 3, 2, 3 | 2 |
| 1→2→3→1 | 1, 2, 3, 1 and 2, 3, 1, 2 and 3, 1, 2, 3 | 3 |

The slide's answer is **"either 2 or 5, depending on if you count the same cycle starting at a different node as a different cycle."** Vertex 4 is in no cycle because nothing leaves it. The closed walk 1, 2, 3, 2, 3, 1 is not a new cycle, because 2 and 3 repeat.

> **Exam tip:** If you are asked to count cycles, state your convention, for example: "Counting rotations of the same cycle as one cycle, there are 2."

### Acyclic graphs and DAGs

Precise (slide): **"A directed graph that has no cycles is called a directed acyclic graph."** The slides give two examples. One is a genealogical tree (Karen→Eric, Craig→Eric, Don→Jill, Barb→Jill, Eric→Seth, Jill→Seth). The other is the proof-blocks DAG:

```
      1
      |
      v
      2
     / \
    v   v
    3   4
     \ /
      v
      5
```

Edges: 1→2, 2→3, 2→4, 3→5, 4→5.

> **Common mistake:** The diamond 2, 3, 5, 4 looks like a loop on paper, but it is not a cycle, because no arrow leads from 5 back up. Direction matters: you must be able to follow the arrows all the way around.

Related facts (details in the linked files):

- Every DAG has at least one source and at least one sink. In the genealogy DAG the sources are Karen, Craig, Don and Barb, and the sink is Seth.
- A directed graph is a DAG exactly when it has a topological sort; see [topological sort](02-graph-search.md#topological-sort).
- DFS finds a cycle exactly when it finds a back edge; see [cycle detection](02-graph-search.md#cycle-detection).
- A DAG has no cycles, so it has no negative cycles either, and DAG shortest paths works even with negative edges; see [DAG shortest paths](04-shortest-paths.md#dag-shortest-paths).

## Connectivity

- **Connected** (slide): "An undirected graph is connected if there is a path between every pair of vertices."
- **Connected component:** a maximal connected piece. A graph that is not connected falls into 2 or more components, and you count them with a search ([DFSAll](02-graph-search.md#reachability-connected-components-and-dfsall)).
- **Strongly connected** (HW4): "a directed graph G is strongly connected if for every pair of vertices u and v, there exists a path from u to v and there also exists a path from v to u."

| Graph | Strongly connected? | Reason |
|---|---|---|
| A | yes | every edge has its reverse, and the picture is in one piece |
| D | no | 2 has outdegree 0, so there is no path from 2 to 1 |

> **Common mistake:** In a directed graph, reachability goes one way only. In D, 2 is reachable from 4 (4, 1, 2), but 4 is not reachable from 2.

Testing strong connectivity in O(n + m) (HW4 1(a) + 1(b)): see [HW4 BFS modifications](02-graph-search.md#hw4-bfs-modifications).

## Graph size, complete graphs, sparse vs dense

- The **size** of a graph is n + m (slides), so "linear time" on a graph means O(n + m).
- m "can be as small as 0 and as large as Θ(n²)" (slides). Exactly: at most n(n − 1)/2 edges if undirected and n(n − 1) if directed, with no self-loops or repeated edges.
- **Complete graph** (slide): "every pair of vertices have an edge". It has the maximum n(n − 1)/2 edges.

```
  a ---- b
  | \  / |
  |  \/  |
  |  /\  |
  | /  \ |
  c ---- d
```

Edges: a–b, a–c, a–d, b–c, b–d, c–d, which is 6 = 4 · 3 / 2.

Two facts that simplify running times:

| Fact | Why | Where it helps |
|---|---|---|
| O(log m) = O(log n) | m ≤ n², so log m ≤ 2 log n | O(m log m) and O(m log n) are the same bound ([Kruskal vs Prim](03-minimum-spanning-trees.md#running-times-kruskal-vs-prim)) |
| In a connected graph, O(n + m) = O(m) | a connected graph has a spanning tree, so m ≥ n − 1 | simplifying a final answer |

**Sparse vs dense** is informal. A grid or maze with n cells has at most 2n edges (count each edge at its left or upper cell; a cell is that end of at most 2 edges), so it is sparse. A complete graph is dense.

## Adjacency matrix

**In plain words:** an n × n table of 0s and 1s. The entry in row i, column j says whether there is an edge from i to j.

Precise (slides): V = {v1, ..., vn}, and M is an n × n matrix with M[i, j] = 1 if (vi, vj) is an edge and M[i, j] = 0 otherwise. It works for both directed and undirected graphs, and "M is symmetric for undirected graphs". **Space: Θ(n²).**

Matrix of U (slide):

```
    1 2 3 4 5
1   0 1 0 0 1
2   1 0 1 1 1
3   0 1 0 1 0
4   0 1 1 0 1
5   1 1 0 1 0
```

Directed example (the slide shows only the matrix; the drawing is reconstructed from it):

```
  1 -----> 2                1 2 3 4
  ^      ^ |            1   0 1 0 0
  |    /   |            2   0 0 0 1
  |  /     v            3   1 1 0 0
  3 <----- 4            4   0 0 1 1
       (plus the self-loop 4 -> 4)
```

Edges: 1→2, 2→4, 3→1, 3→2, 4→3, 4→4. The edge 4→4 is a self-loop, which shows up as a 1 on the diagonal.

How to read a matrix:

- **Row i** lists i's out-neighbours, so the row sum is outdeg(i), or deg(i) if the graph is undirected. Row 3 is 1 1 0 0, so outdeg(3) = 2.
- **Column j** lists j's in-neighbours, so the column sum is indeg(j). Column 4 is 0 1 0 1, so indeg(4) = 2 (from 2, and from 4 itself).
- **Weighted graphs:** "can store weights instead of bits" (slide). You then need a special value, such as ∞, to mean "no edge".

> **Common mistake:** The matrix takes Θ(n²) space even when the graph has almost no edges. An undirected graph with n = 100,000 and m = 200,000 needs 10^10 matrix entries, but only about n + 2m = 500,000 list entries.

## Adjacency list

**In plain words:** for every vertex, keep a list of its neighbours. Only edges that exist are stored.

Precise (slides): "for each vertex vi: create a list containing all its adjacent vertices; if (vi, vj) is an edge, vj is in the adjacency list of vi." It works for both directed and undirected graphs.

```
U (slide; "/" = end of list)        Directed example above
1: 2 -> 5 /                         1: 2 /
2: 1 -> 5 -> 3 -> 4 /               2: 4 /
3: 2 -> 4 /                         3: 1 -> 2 /
4: 2 -> 5 -> 3 /                    4: 3 -> 4 /
5: 4 -> 1 -> 2 /
```

| | Undirected | Directed |
|---|---|---|
| Total list entries (slides) | 2m: each edge is stored at both ends | m: each edge is stored only at its tail |
| Check on the examples | 2 + 4 + 2 + 3 + 3 = 14 = 2 · 7 | 1 + 1 + 2 + 2 = 6 = m |
| Space (slides) | Θ(n + m) | Θ(n + m) |

The n in Θ(n + m) is the array of n list heads: an isolated vertex still needs its own empty list. For weighted graphs, "put the weights in the lists" (slide) by storing each neighbour together with the edge weight.

The order inside each list is arbitrary, but it fixes every BFS/DFS trace; see the [tracing tip](02-graph-search.md#dfs-the-bag-is-a-stack-or-recursion).

## Matrix vs list: cost table and when to use which

Combined from the slides' "Comparisons of adj Matrix and adj Lists" and the Erickson table shown in the same lecture. Here deg(u) means the length of u's list.

| Operation | Adjacency matrix | Adjacency list (linked lists) | Fast adjacency list (hash tables) |
|---|---|---|---|
| Space | Θ(n²) | Θ(n + m) | Θ(n + m) |
| Is (u, v) an edge? | O(1) | O(deg(u)), "basically O(n)" | O(1) |
| List all neighbours of v | Θ(n) | Θ(deg(v)) | Θ(deg(v)) |
| List all edges | Θ(n²) | Θ(n + m) | Θ(n + m) |
| Add edge (u, v) | O(1) | O(1) | O(1)* |
| Delete edge (u, v) | O(1) | O(deg(u) + deg(v)) = O(n) | O(1)* |
| Whole BFS or DFS | O(n²) | O(n + m) | O(n + m) |

\* expected time, because of hashing.

Notes on the table:

- **Lists, edge test and delete** both scan for the edge. An undirected edge is stored in both lists, hence the slides' O(deg(u) + deg(v)) for delete; Erickson's edge test scans the shorter list, O(1 + min(deg(u), deg(v))). **Add in O(1)** means pushing onto the front of the list without checking for duplicates. (Erickson writes Θ(1 + deg(v)) where the slides write Θ(deg(v)), so the bound still makes sense when deg(v) = 0.)
- **The last row is not on the slides.** It follows from "list all neighbours" once per vertex: n · Θ(n) = Θ(n²) with a matrix, but the sum of Θ(1 + deg(v)) = Θ(n + m) with lists.

The slide's summary of strengths: the matrix has better cache locality and faster edge-existence lookup; the list needs less memory and is quicker to list all edges.

When to use which:

| Situation | Use | Reason |
|---|---|---|
| Default in this course (HW4: "we assume that all input graphs are represented by adjacency lists") | list | every O(n + m) bound (BFS, DFS, topological sort, DAG shortest paths) assumes lists |
| Sparse graph: roads, grids, mazes, social networks | list | Θ(n + m) space instead of Θ(n²) |
| Dense graph (m close to n²) | either; the matrix is fine | n + m = Θ(n²) anyway, and edge tests cost O(1) |
| Algorithm asks "is u→v an edge?" many times | matrix (or hash-table lists) | O(1) per test |

> **Exam tip:** If a problem gives the graph as an adjacency matrix, redo the running time: every search becomes O(n²). You can also convert the matrix into lists first, which costs Θ(n²).

**Building a new graph G'** from these lists, and why its cost counts: [answer template](05-graph-reductions.md#full-credit-answer-template); the reversed graph is traced in [HW4 1(b)](02-graph-search.md#hw4-bfs-modifications).

## Check yourself

1. Define a cycle in one sentence.
<details><summary>Answer</summary>

A cycle is a path that starts and ends at the same vertex: v1, ..., vk, v1 with v1, ..., vk distinct and an edge between each consecutive pair.
</details>

2. A directed graph has 12 edges. What is the sum of the indegrees? Of the outdegrees? Of indeg(v) + outdeg(v) over all v?
<details><summary>Answer</summary>

12, 12 and 24. Each edge adds 1 to exactly one indegree and 1 to exactly one outdegree.
</details>

3. Can an undirected graph have vertex degrees 3, 3, 2, 2, 1?
<details><summary>Answer</summary>

No. The degrees sum to 11, which is odd, but the sum of degrees is always 2m. Equivalently, the graph would have three odd-degree vertices, and the count of odd-degree vertices must be even.
</details>

4. How many cycles does the directed graph 1→2, 2→1, 2→3, 3→2 have?
<details><summary>Answer</summary>

2 cycles, (1, 2, 1) and (2, 3, 2), or 4 if the same cycle written from a different start vertex counts separately. 1, 2, 3, 2, 1 is not a cycle because 2 repeats.
</details>

5. What does BFS cost if the graph is stored as an adjacency matrix, and why?
<details><summary>Answer</summary>

O(n²). Finding a vertex's neighbours means scanning its whole row of n entries, and this happens for each of the n vertices.
</details>

6. Is D (1→2, 1→3, 3→4, 4→1) strongly connected? Is it a DAG?
<details><summary>Answer</summary>

It is not strongly connected: 2 has outdegree 0, so 2 cannot reach any other vertex. It is not a DAG either, because it contains the cycle 1, 3, 4, 1.
</details>

7. An undirected graph with n = 6 and m = 9 is stored as adjacency lists. How many list entries are there, and how much space is used?
<details><summary>Answer</summary>

2m = 18 entries, because each edge appears in both endpoints' lists. Space is Θ(n + m).
</details>
