# Single-Source Shortest Paths

**What this file covers:** the shortest-path problem, negative edges and cycles, the relax / "tense edge" idea every algorithm shares, the four Week 12 algorithms (BFS, Bellman-Ford, DAG shortest paths, Dijkstra) with CLRS pseudocode and traces, difference constraints, and the rule for choosing an algorithm.

**Contents:** [The problem](#the-shortest-path-problem) · [Negative edges and cycles](#negative-edges-and-negative-cycles) · [Optimal substructure](#optimal-substructure) · [Relax and tense edges](#initialize-relax-and-tense-edges) · [BFS](#unweighted-graphs-bfs) · [Bellman-Ford](#bellman-ford) · [DAG shortest paths](#dag-shortest-paths) · [Dijkstra](#dijkstras-algorithm) · [Difference constraints](#difference-constraints) · [Which algorithm?](#which-algorithm-do-i-use) · [Check yourself](#check-yourself)

## The shortest-path problem

**In plain words:** you pick one start vertex s. For **every** vertex v you want the cheapest way to get from s to v, where cheapest means the smallest total of the edge weights along the way.

**As the slides state it (CLRS):**

- Input: a directed graph G = (V, E) and a weight function w : E → ℝ.
- The weight of a path p = ⟨v_0, v_1, ..., v_k⟩ is w(p) = w(v_0, v_1) + w(v_1, v_2) + ... + w(v_{k−1}, v_k).
- **Shortest-path weight** from u to v:

```
δ(u, v) = min{ w(p) : p is a path from u to v }   if a path from u to v exists
δ(u, v) = ∞                                        otherwise
```

- A **shortest path** from u to v is any path p with w(p) = δ(u, v).
- **Single-source**: one fixed source s, and we want δ(s, v) for all v at once.

Vocabulary: [walk vs path](01-graph-foundations.md#walks-and-paths) and [length vs weight](01-graph-foundations.md#length-vs-weight) (in a weighted graph, "shortest" means least total weight, not fewest edges).

**What the algorithms output** (Erickson writes dist(v) and pred(v) for v.d and v.π). For each vertex v:

| Field | Meaning |
|---|---|
| v.d | the **shortest-path estimate**. It starts at ∞, only ever goes down, and always stays ≥ δ(s, v). When the algorithm finishes, v.d = δ(s, v). |
| v.π | the predecessor of v on a shortest path from s (NIL if there is none). The π pointers form the **shortest-path tree**. |

**Example.** Edges: s→a (1), s→b (4), a→b (2), a→c (6), b→c (3).

```
    s ---1---> a ---6---> c
    |          |          ^
    4          2          3
    |          v          |
    +--------> b ---------+
```

| v | δ(s, v) | shortest path | v.π |
|---|---|---|---|
| s | 0 | s | NIL |
| a | 1 | s→a | s |
| b | 3 | s→a→b (beats s→b = 4) | a |
| c | 6 | s→a→b→c (beats s→a→c = 7 and s→b→c = 7) | b |

To read off the path to c, follow π backwards (c ← b ← a ← s) and reverse it. Notice that the path to c with the fewest edges (2 edges, weight 7) is **not** the lightest one (3 edges, weight 6).

Shortest paths need not be unique. In the slide example (CLRS Fig. 24.2), y can be reached by s→y (weight 5) or by s→t→y (3 + 2 = 5). Because of ties like this, the slide shows **two** different valid shortest-path trees.

## Negative edges and negative cycles

**In plain words:** a negative edge is fine. A cycle whose weights add up to a negative number is a problem, because you could go around it forever and the cost keeps dropping, so there is no "cheapest".

**Slides:** negative-weight edges are "OK, as long as no negative-weight cycles are reachable from the source." If there is one, "we can just keep going around it, and get w(s, v) = −∞ for all v on the cycle". Here the slide's w(s, v) means δ(s, v). The same is true for every vertex reachable from the cycle. A negative cycle that is **not** reachable from s does no harm.

Slide figure. The four cycle vertices have no labels on the slide, so here they are called L, T, R and B.

```
                     T
                   ^   \
                2 /     \ -8
                 /       v
    s ---5---> L           R ---3---> t
                 ^       /
                4 \     / 1
                   \   v
                     B
```

Edges: s→L (5), L→T (2), T→R (−8), R→t (3), R→B (1), B→L (4).
The cycle L→T→R→B→L weighs 2 − 8 + 1 + 4 = **−1**, so δ(s, v) = −∞ for L, T, R, B, and also for t.

**Shortest paths never contain cycles** (slide "CYCLES"):

- A negative-weight cycle has already been ruled out.
- A positive-weight cycle can be cut out to get a shorter path.
- A 0-weight cycle is never needed, so assume solutions do not use one.

So a shortest path is a simple path with **at most n − 1 edges**. Bellman-Ford depends on this fact. Bellman-Ford and DAG shortest paths allow negative edges, and only Bellman-Ford detects a negative cycle. Dijkstra does **not** allow negative edges. See the [summary table](#which-algorithm-do-i-use).

> **Common mistake:** In an **undirected** graph, one negative edge {u, v} already forms a negative cycle u→v→u. Treat an undirected edge as two directed edges. That is safe only when the weights are non-negative.

## Optimal substructure

**In plain words:** if the best route from u to v goes through x and y, then the part between x and y must itself be the best route from x to y. Otherwise you could swap in the better piece and beat the "best" route.

**Lemma (slides):** Any subpath of a shortest path is a shortest path.

**Proof (cut-and-paste):** Split a shortest path p from u to v into u ~p_ux~> x ~p_xy~> y ~p_yv~> v. Suppose some path p'_xy from x to y were shorter: w(p'_xy) < w(p_xy). Paste it in to get p' = u ~p_ux~> x ~p'_xy~> y ~p_yv~> v. Then w(p') < w(p). This contradicts p being a shortest path. (The slide stops just before this last sentence.)

**Example:** In the graph above, s→a→b→c is a shortest path to c. So s→a→b must be a shortest path to b, and a→b→c must be a shortest path from a to c. Both are true. This lemma is why we can build shortest paths **one edge at a time**: if u = v.π, then δ(s, v) = δ(s, u) + w(u, v). That is exactly what relaxation computes.

## Initialize, relax, and tense edges

**In plain words:** every shortest-path algorithm starts by setting all distances to ∞ except the source, which gets 0. Then it repeatedly finds an edge that offers a shortcut and takes it. The algorithms differ only in **which edge they check next**.

**The generic algorithm (slide "Every SSSP Algorithm"):**

```
Initialize all nodes to infinite distance (except the start)

While there is a tense edge

    Relax a tense edge
```

**Tense edge** (Erickson's word): an edge (u, v) is **tense** if v.d > u.d + w(u, v). That is, going through u and then taking (u, v) is cheaper than the current best estimate for v. **Relaxing** it means setting v.d = u.d + w(u, v) and v.π = u. When no tense edge is left, every v.d equals δ(s, v), provided there is no negative cycle.

```
INITIALIZE-SINGLE-SOURCE(G, s)
1  for each vertex v ∈ G.V
2      v.d = ∞
3      v.π = NIL
4  s.d = 0
```

Time: O(n).

```
RELAX(u, v, w)
1  if v.d > u.d + w(u, v)
2      v.d = u.d + w(u, v)
3      v.π = u
```

Time: O(1). Line 1 is the "is this edge tense?" test. Lines 2 and 3 are the relaxation.

**Example (from the slide):** take the edge u→v with weight 2.

| | u.d | v.d before | tense? (v.d > u.d + 2) | v.d after |
|---|---|---|---|---|
| (a) | 5 | 9 | 9 > 7, yes | 7 (and v.π = u) |
| (b) | 5 | 6 | 6 > 7, no | 6 (unchanged) |

If u.d = ∞, then u.d + w = ∞ and the edge is never tense. A vertex that has not been reached yet cannot improve anyone else. Slide: "start by calling INITIALIZE-SINGLE-SOURCE, then relax edges. The algorithms differ in the **order** and **how many times** they relax each edge."

**Shortest-paths properties.** These hold after one INITIALIZE-SINGLE-SOURCE followed by any sequence of RELAX calls. They are the building blocks of every correctness argument below.

| Property | Statement | In plain words |
|---|---|---|
| Triangle inequality | δ(s, v) ≤ δ(s, u) + w(u, v) for every edge (u, v) | going through u can't beat the true best |
| Upper-bound | v.d ≥ δ(s, v) always. Once v.d = δ(s, v), it never changes | estimates are never too small |
| No-path | if δ(s, v) = ∞ then v.d = ∞ always | unreachable stays ∞ |
| Convergence | if s ~> u → v is a shortest path, u.d = δ(s, u), and (u, v) is then relaxed, then v.d = δ(s, v) | one correct relax extends a correct prefix |
| Path-relaxation | if p = ⟨v_0 = s, v_1, ..., v_k⟩ is a shortest path and its edges are relaxed **in order** (other relaxations may come in between), then v_k.d = δ(s, v_k) | relax the edges of the path left to right and you are done |

## Unweighted graphs: BFS

**In plain words:** if every edge costs the same, the cheapest path is the one with the fewest edges, and breadth-first search finds those layer by layer.

Slide: "For an unweighted graph, just breadth-first search! Keep track of how many steps it takes to get to each node." When BFS discovers v from u, it sets d[v] = d[u] + 1. Time O(n + m). For the BFS pseudocode, see [BFS: the bag is a queue](02-graph-search.md#bfs-the-bag-is-a-queue). For the HW4 variants (reachability, the reversed graph, counting shortest paths), see [HW4 BFS modifications](02-graph-search.md#hw4-bfs-modifications).

BFS gives the wrong answer when weights differ. In the example graph from the first section, BFS reaches c in 2 steps (s→a→c or s→b→c, both weight 7), but the true shortest weight is 6 (s→a→b→c).

## Bellman-Ford

**In plain words:** relax **every** edge, and repeat that n − 1 times. Then do one more check: if some edge can still be relaxed, there must be a negative cycle.

**Slides:** "Allows negative-weight edges. Computes v.d and v.π for all v ∈ V. Returns TRUE if no negative-weight cycles reachable from s, FALSE otherwise."

```
BELLMAN-FORD(G, w, s)
1  INITIALIZE-SINGLE-SOURCE(G, s)
2  for i = 1 to |G.V| − 1
3      for each edge (u, v) ∈ G.E
4          RELAX(u, v, w)
5  for each edge (u, v) ∈ G.E
6      if v.d > u.d + w(u, v)
7          return FALSE
8  return TRUE
```

| Part | Time (slide) |
|---|---|
| Initialization | O(n) |
| First for loop (n − 1 passes, each over all m edges) | O(nm) |
| Second for loop (the check) | O(m) |
| **Overall** | **O(nm)** |

**Why n − 1 passes are enough.** A shortest path s = v_0, v_1, ..., v_k has k ≤ n − 1 edges, because it has no cycles. Pass 1 relaxes every edge, including (v_0, v_1). Pass 2 relaxes (v_1, v_2), and so on. So after pass k, the edges of the path have been relaxed in order, and v_k.d = δ(s, v_k) by the path-relaxation property.

**Why the check finds negative cycles.** With no negative cycle, all values are final after n − 1 passes and no edge is tense, so it returns TRUE. Now suppose a reachable cycle has negative weight. If none of its edges were tense, then v.d ≤ u.d + w(u, v) would hold for every edge on it. Adding these inequalities around the cycle makes the d-values cancel and gives 0 ≤ (cycle weight) < 0, which is impossible. So some edge is still tense, and it returns FALSE.

### Trace 1: a graph that needs more than one pass

The slide activity asks for "a graph that takes more than one iteration of relaxing all edges".

```
    s ---4---> a ---2---> c
    |          ^
    5          -3
    |          |
    +--------> b
```

Edges: s→a (4), s→b (5), b→a (−3), a→c (2). n = 4, so there are 3 passes. Every pass loops over the edges in this fixed order: **(a,c), (b,a), (s,a), (s,b)**.

| Pass | Edge | Tense? (v.d > u.d + w) | Update | d[s] | d[a] | d[b] | d[c] |
|---|---|---|---|---|---|---|---|
| init | | | | 0 | ∞ | ∞ | ∞ |
| 1 | (a,c), (b,a) | no: d[a] = d[b] = ∞ | | 0 | ∞ | ∞ | ∞ |
| 1 | (s,a) | ∞ > 0 + 4, yes | d[a] = 4, π[a] = s | 0 | 4 | ∞ | ∞ |
| 1 | (s,b) | ∞ > 0 + 5, yes | d[b] = 5, π[b] = s | 0 | 4 | 5 | ∞ |
| 2 | (a,c) | ∞ > 4 + 2, yes | d[c] = 6, π[c] = a | 0 | 4 | 5 | 6 |
| 2 | (b,a) | 4 > 5 − 3, yes | d[a] = 2, π[a] = b | 0 | 2 | 5 | 6 |
| 2 | (s,a), (s,b) | no: 2 ≤ 0 + 4 and 5 ≤ 0 + 5 | | 0 | 2 | 5 | 6 |
| 3 | (a,c) | 6 > 2 + 2, yes | d[c] = 4 | 0 | 2 | 5 | **4** |
| 3 | (b,a) | 2 > 5 − 3, no | | 0 | 2 | 5 | 4 |
| 3 | (s,a), (s,b) | no | | 0 | 2 | 5 | 4 |
| check | all 4 edges | none tense | **return TRUE** | 0 | 2 | 5 | 4 |

The shortest path to c is s→b→a→c (5 − 3 + 2 = 4). It has 3 edges, and with this bad edge order each pass fixes only one more edge of it. c first got the wrong estimate 6, which was corrected in pass 3. With the order (s,a), (s,b), (b,a), (a,c), a single pass would already give the final answer.

### Trace 2: a negative cycle, so it returns FALSE

```
    s ---1---> a ---2---> b
               ^          |
               +---(-3)---+
```

Edges: s→a (1), a→b (2), b→a (−3). The cycle a→b→a weighs 2 − 3 = −1. n = 3, so there are 2 passes. Edge order: **(s,a), (a,b), (b,a)**.

| Pass | Edge | Tense? | Update | d[s] | d[a] | d[b] |
|---|---|---|---|---|---|---|
| init | | | | 0 | ∞ | ∞ |
| 1 | (s,a) | ∞ > 0 + 1, yes | d[a] = 1 | 0 | 1 | ∞ |
| 1 | (a,b) | ∞ > 1 + 2, yes | d[b] = 3 | 0 | 1 | 3 |
| 1 | (b,a) | 1 > 3 − 3, yes | d[a] = 0 | 0 | 0 | 3 |
| 2 | (s,a) | 0 > 0 + 1, no | | 0 | 0 | 3 |
| 2 | (a,b) | 3 > 0 + 2, yes | d[b] = 2 | 0 | 0 | 2 |
| 2 | (b,a) | 0 > 2 − 3, yes | d[a] = −1 | 0 | −1 | 2 |
| check | (s,a) | −1 > 0 + 1, no | | | | |
| check | (a,b) | 2 > −1 + 2 = 1, **yes** | **return FALSE** | | | |

Every trip around the cycle lowers the values by 1, so they would never settle.

> **Exam tip:** The edge order changes how quickly the values become correct, but never the final answer or the O(nm) bound. If a whole pass changes nothing you could stop early. That is a common optimisation, but it is not in the slide pseudocode, so trace the full n − 1 passes unless told otherwise. On visualgo.net, edges are processed "sorted by outgoing edges from the node with the lowest number".

## DAG shortest paths

**In plain words:** in a DAG you can line the vertices up so that every edge points forward. If you relax edges in that left-to-right order, each vertex is already final before you leave it, so a single sweep is enough, and negative edges are fine.

Slide: "Since a DAG, we're guaranteed no negative-weight cycles." How to get the order: [topological sort](02-graph-search.md#topological-sort), done by [reverse postorder](02-graph-search.md#algorithm-reverse-postorder).

```
DAG-SHORTEST-PATHS(G, w, s)
1  topologically sort the vertices of G
2  INITIALIZE-SINGLE-SOURCE(G, s)
3  for each vertex u ∈ G.V, taken in topologically sorted order
4      for each vertex v in G.Adj[u]
5          RELAX(u, v, w)
```

| Part | Time (slide) |
|---|---|
| Topologically sorting | O(n + m) |
| For loop (each vertex once, each edge relaxed once) | O(n + m) |
| **Overall** | **O(n + m)**, written Θ(V + E) on the example slide |

**Correctness (slide):** "Because vertices are processed in topologically sorted order, edges of *any* path must be relaxed in order of appearance in the path. ⇒ Edges on any shortest path are relaxed in order. ⇒ By path-relaxation property, correct."

### Trace (the slide's example DAG)

```
    +--------6--------++----------1-----------+
    |                 v|                      v
    s --2--> t --7--> x --(-1)--> y --(-2)--> z
             |                    ^           ^
             +---------4----------+           |
             |                                |
             +---------------2----------------+
```

Edges: s→t (2), s→x (6), t→x (7), t→y (4), t→z (2), x→y (−1), x→z (1), y→z (−2).
Topological order: **s, t, x, y, z**. The vertices are already drawn left to right in this order.

| Step | u | Relaxations out of u | d[s] | d[t] | d[x] | d[y] | d[z] |
|---|---|---|---|---|---|---|---|
| init | | | 0 | ∞ | ∞ | ∞ | ∞ |
| 1 | s | t: ∞ > 0 + 2, so 2. x: ∞ > 0 + 6, so 6 | 0 | 2 | 6 | ∞ | ∞ |
| 2 | t | x: 6 > 2 + 7? no. y: ∞, so 2 + 4 = 6. z: ∞, so 2 + 2 = 4 | 0 | 2 | 6 | 6 | 4 |
| 3 | x | y: 6 > 6 − 1, so 5. z: 4 > 6 + 1? no | 0 | 2 | 6 | 5 | 4 |
| 4 | y | z: 4 > 5 − 2, so 3 | 0 | 2 | 6 | 5 | 3 |
| 5 | z | (no outgoing edges) | 0 | 2 | 6 | 5 | **3** |

The final values match the slide (0, 2, 6, 5, 3). Shortest-path tree (the bold edges on the slide): s→t, s→x, x→y, y→z. So π[t] = s, π[x] = s, π[y] = x, π[z] = y.

> **Exam tip:** **Longest** path in a DAG: negate every weight and run DAG-SHORTEST-PATHS. Negative edges are fine in a DAG. This is a standard trick that is not on the slides. It only works in a DAG. In a general graph, negating creates negative cycles.

## Dijkstra's algorithm

**In plain words:** Dijkstra is BFS with a priority queue instead of a FIFO queue. It always processes next the unfinished vertex that is closest to s. Because no edge is negative, that vertex's distance can never get better later, so it is final.

**Slides:** "No negative-weight *edges*. Essentially a weighted version of breadth-first search."

- The priority-queue keys are the shortest-path estimates v.d.
- "Can think of waves, like BFS": the first time a wave reaches a vertex, a new wave starts from it.
- It keeps two sets. **S** holds the vertices whose final shortest-path weights are known. **Q** is the priority queue, holding V − S.

```
DIJKSTRA(G, w, s)
 1  INITIALIZE-SINGLE-SOURCE(G, s)
 2  S = ∅
 3  Q = ∅
 4  for each vertex u ∈ G.V
 5      INSERT(Q, u)
 6  while Q ≠ ∅
 7      u = EXTRACT-MIN(Q)
 8      S = S ∪ {u}
 9      for each vertex v in G.Adj[u]
10          RELAX(u, v, w)
11          if the call of RELAX decreased v.d
12              DECREASE-KEY(Q, v, v.d)
```

### Trace (the slide's example)

```
    s ---10--> x <---2--- z
    |         ^ |         ^
    5         4 3         1
    |         | v         |
    +--------> y ---------+
```

Edges: s→x (10), s→y (5), x→y (3), y→x (4), y→z (1), z→x (2). The two vertical lines between x and y are y→x (left, weight 4) and x→y (right, weight 3).

| Step | EXTRACT-MIN | S after | Relaxations out of u | d[s] | d[x] | d[y] | d[z] | Q after (key) |
|---|---|---|---|---|---|---|---|---|
| init | | ∅ | | 0 | ∞ | ∞ | ∞ | s:0, x:∞, y:∞, z:∞ |
| 1 | s (0) | {s} | x: ∞ > 0 + 10, so 10. y: ∞ > 0 + 5, so 5 | 0 | 10 | 5 | ∞ | y:5, x:10, z:∞ |
| 2 | y (5) | {s, y} | x: 10 > 5 + 4, so 9. z: ∞ > 5 + 1, so 6 | 0 | 9 | 5 | 6 | z:6, x:9 |
| 3 | z (6) | {s, y, z} | x: 9 > 6 + 2, so 8 | 0 | 8 | 5 | 6 | x:8 |
| 4 | x (8) | {s, y, z, x} | y: 5 > 8 + 3? no | 0 | **8** | **5** | **6** | empty |

The order of adding to S is **s, y, z, x**, as on the slide. Final π: π[y] = s, π[z] = y, π[x] = z. So the shortest path to x is s→y→z→x = 5 + 1 + 2 = 8. Notice that d[x] dropped three times (10, then 9, then 8) before x was extracted. Each drop was a DECREASE-KEY.

**Correctness (slide):** "The algorithm extracts vertices from the heap in order of shortest distance from the source. Inductively, if the algorithm has found the shortest paths to some set S, the shortest path to the closest vertex in V−S can be found by appending a single edge to a path to some vertex in S."

Why this needs w ≥ 0: let u be the vertex with the smallest key in Q. Take any route from s to u, and let y be the first vertex on it that is outside S. The part of the route up to y weighs at least y.d, because its last edge was relaxed when its tail entered S. Also y.d ≥ u.d, because u has the smallest key. The rest of the route, from y to u, can only **add** weight. So no route beats u.d, and u is final when it is extracted. A negative edge breaks the "can only add" step.

**Running time.** There are n INSERT and n EXTRACT-MIN operations, and at most m DECREASE-KEY operations. So the time depends on the priority queue:

| Priority queue | Total time |
|---|---|
| Binary heap (every operation O(log n)) | **O(m log n)** (CLRS: O((n + m) log n), which equals O(m log n) when every vertex is reachable) |
| Fibonacci heap | **O(m + n log n)**, the slide's "Best known is O(E + V log V)" |
| Plain array (not on the slides) | O(n²), which is good for very dense graphs |

The Fibonacci-heap reason: DECREASE-KEY is O(1) amortized and EXTRACT-MIN is O(log n) amortized. The slide's bullet says "Each EXTRACT-MIN takes O(1)", but that appears to be a typo for DECREASE-KEY. The slide's total, O(V lg V + E), is correct.

Dijkstra vs Prim (same greedy shape, different key): see the [common mistake under Prim](03-minimum-spanning-trees.md#prims-algorithm).

### Dijkstra fails with a negative edge

```
    s ---2---> a ---2---> c
    |          ^
    3          -2
    |          |
    +--------> b
```

Edges: s→a (2), s→b (3), b→a (−2), a→c (2). The true distances are δ(s, a) = 1 (via s→b→a) and δ(s, c) = 3 (via s→b→a→c).

| Step | EXTRACT-MIN | Relaxations | d[s] | d[a] | d[b] | d[c] |
|---|---|---|---|---|---|---|
| init | | | 0 | ∞ | ∞ | ∞ |
| 1 | s (0) | a = 2, b = 3 | 0 | 2 | 3 | ∞ |
| 2 | a (2), declared final | c = 2 + 2 = 4 | 0 | 2 | 3 | 4 |
| 3 | b (3) | a: 2 > 3 − 2, so d[a] = 1, but a is already in S | 0 | 1 | 3 | 4 |
| 4 | c (4) | (no outgoing edges) | 0 | 1 | 3 | **4 (wrong, should be 3)** |

a was finalised too early, at d = 2. When a later improved to 1, its outgoing edge a→c was never relaxed again, so c is stuck at 4. Bellman-Ford gets this graph right: compare Trace 1, which has the same shape.

> **Common mistake:** Saying "just add a big constant to every edge to make them non-negative, then run Dijkstra." This changes which path is shortest. A path with more edges gets penalised more. Use Bellman-Ford, or DAG shortest paths if the graph is a DAG.

## Difference constraints

**In plain words:** you have unknowns x_1, ..., x_n and rules of the form "x_j is at most b more than x_i". Turn each rule into a weighted edge. Then shortest distances from an extra source give values that satisfy every rule. If there is a negative cycle, the rules contradict each other.

**Definition (slides):** a special case of linear programming. You are given m inequalities of the form

```
x_j − x_i ≤ b_k        (x's are variables, 1 ≤ i, j ≤ n;  b's are constants, 1 ≤ k ≤ m)
```

The goal is to find values for the x's that satisfy all m inequalities (a **feasible solution**), or to determine that no such values exist.

**Example (slide):**

```
x1 − x2 ≤  5
x1 − x3 ≤  6
x2 − x4 ≤ −1
x3 − x4 ≤ −2
x4 − x1 ≤ −3
```

The solution is x = (0, −4, −5, −3). x = (5, 1, 0, 2), the same solution with 5 added to every value, also works. Adding the same constant to every x never changes a difference, so one solution always gives infinitely many.

**Rewriting other constraints into ≤ form (slide "EXAMPLE APPLICATION",** where the x's are event times):

| Requirement | Written as | Becomes |
|---|---|---|
| x_j happens after x_i | x_j − x_i ≥ 0 | x_i − x_j ≤ 0 |
| x_j at most b after x_i | x_j − x_i ≤ b | (already in ≤ form) |
| x_j at least b after x_i | x_j − x_i ≥ b | x_i − x_j ≤ −b |
| x_j exactly b after x_i (not on the slides) | x_j − x_i = b | both x_j − x_i ≤ b and x_i − x_j ≤ −b |

**Constraint graph (slides):** a weighted, directed graph G = (V, E) with

- V = {v_0, v_1, ..., v_n}, one vertex per variable plus an extra source v_0.
- E = {(v_i, v_j) : x_j − x_i ≤ b_k is a constraint} ∪ {(v_0, v_1), ..., (v_0, v_n)}.
- w(v_0, v_j) = 0 for all j, and w(v_i, v_j) = b_k if x_j − x_i ≤ b_k.

**Why it works:** the constraint x_j − x_i ≤ b_k is the same as **x_j ≤ x_i + b_k**. That has exactly the form of the triangle inequality δ(v_0, v_j) ≤ δ(v_0, v_i) + w(v_i, v_j). So shortest-path distances automatically satisfy every constraint. The source v_0, with its 0-weight edges, makes every vertex reachable. Those edges also keep every distance ≤ 0, which is why the slide's solution has only values ≤ 0.

Constraint graph for the example (v_0's four edges of weight 0, to v1, v2, v3 and v4, are not drawn):

```
        v2 ---5---> v1 <---6--- v3
        ^           |           ^
        |           -3          |
        -1          |           -2
        |           v           |
        +---------- v4 ---------+
```

| Edge | Weight | From constraint |
|---|---|---|
| v0→v1, v0→v2, v0→v3, v0→v4 | 0 | (source edges) |
| v2→v1 | 5 | x1 − x2 ≤ 5 |
| v3→v1 | 6 | x1 − x3 ≤ 6 |
| v4→v2 | −1 | x2 − x4 ≤ −1 |
| v4→v3 | −2 | x3 − x4 ≤ −2 |
| v1→v4 | −3 | x4 − x1 ≤ −3 |

**Bellman-Ford from v_0** returns TRUE. The shortest paths it finds are:

| v | shortest path from v_0 | δ(v_0, v) = x |
|---|---|---|
| v1 | v0→v1 (v2→v1 and v3→v1 both give 1, which is worse) | 0 |
| v4 | v0→v1→v4 | 0 − 3 = −3 |
| v2 | v0→v1→v4→v2 | −3 − 1 = −4 |
| v3 | v0→v1→v4→v3 | −3 − 2 = −5 |

So x = (0, −4, −5, −3), which matches the slide's solution and the numbers drawn inside the vertices. Check one constraint: x2 − x4 = −4 − (−3) = −1 ≤ −1.

**Theorem (slides):** let G be the constraint graph.

1. If G has no negative-weight cycle, then x = (δ(v_0, v_1), ..., δ(v_0, v_n)) is a feasible solution.
2. If G has a negative-weight cycle, then there is no feasible solution.

Example of case 2: x1 − x2 ≤ −1 and x2 − x1 ≤ −1 give the cycle v2→v1→v2 with weight −2. Adding the two constraints gives 0 ≤ −2, which is impossible.

**How to find a feasible solution (slides):**

1. Form the constraint graph: n + 1 vertices and m + n edges, in Θ(m + n) time.
2. Run BELLMAN-FORD from v_0: O((n + 1)(m + n)) = O(n² + nm) time.
3. If BELLMAN-FORD returns FALSE, there is no feasible solution. If it returns TRUE, set x_i = δ(v_0, v_i) for all i.

> **Common mistake:** Getting the edge direction backwards. For x_j − x_i ≤ b, the edge goes **from the variable being subtracted (v_i) to the other one (v_j)**, with weight b. Check it by reading the constraint as x_j ≤ x_i + b, which says "v_j is reached from v_i".

> **Exam tip:** Here n is the number of **variables** and m is the number of **constraints**, not the n and m of some other graph. Use Bellman-Ford, not Dijkstra: the weights b_k are often negative, and you need the negative-cycle check to report "no feasible solution".

## Which algorithm do I use?

| Situation | Algorithm | Time | Negative edges? | Notes |
|---|---|---|---|---|
| Unweighted, or all weights equal | BFS | O(n + m) | n/a | counts edges |
| DAG, any weights | DAG-SHORTEST-PATHS | O(n + m) | yes | topological sort first. Longest path: negate weights |
| General digraph, all weights ≥ 0 | Dijkstra | O(m log n) binary heap. O(m + n log n) Fibonacci heap | **no** | the usual choice for weighted G' |
| General digraph, some weights < 0 | Bellman-Ford | O(nm) | yes | returns FALSE if a negative cycle is reachable from s |
| System of x_j − x_i ≤ b | constraint graph + Bellman-Ford from v_0 | O(n² + nm) | yes | n = variables, m = constraints |

**Decision order:**

1. Are all edges unweighted, or all the same weight? Use **BFS**.
2. Is the graph a DAG? Use **DAG shortest paths**. This works even with negative edges, and it is the fastest weighted option.
3. Is any edge negative, or do you need to detect a negative cycle? Use **Bellman-Ford**.
4. Otherwise (weighted, all ≥ 0, may have cycles): use **Dijkstra**.

**Variations:** for a single target t, run from s and read t.d. Reversed edges ("from every vertex to t"), super-sources (several starts, like v_0 above) and state graphs are in the [catalogue of reusable tricks](05-graph-reductions.md#catalogue-of-reusable-tricks): build G' first, then choose from this table for G'.

## Check yourself

1. Define a **tense** edge, and say what RELAX does to it.

<details><summary>Answer</summary>

(u, v) is tense if v.d > u.d + w(u, v). RELAX sets v.d = u.d + w(u, v) and v.π = u, in O(1) time. If (u, v) is not tense, RELAX changes nothing.

</details>

2. Why does Bellman-Ford run exactly n − 1 passes, and what does the extra loop at the end check?

<details><summary>Answer</summary>

A shortest path has no cycles, so it has at most n − 1 edges. Pass i relaxes the i-th edge of every shortest path, so by the path-relaxation property all values are correct after n − 1 passes. The final loop checks whether any edge is still tense. If one is, a negative-weight cycle is reachable from s, and the algorithm returns FALSE.

</details>

3. A graph has a negative-weight cycle that cannot be reached from s. What does BELLMAN-FORD return?

<details><summary>Answer</summary>

TRUE. The vertices on that cycle keep d = ∞ (no-path property), and ∞ > ∞ + w is false, so none of their edges are ever tense. Only negative cycles **reachable from s** cause FALSE.

</details>

4. What is the running time of DAG-SHORTEST-PATHS, and why is it allowed to have negative edges when Dijkstra is not?

<details><summary>Answer</summary>

O(n + m): topological sort is O(n + m), and each vertex and edge is handled once. A DAG has no cycles, so it has no negative cycles. In topological order, a vertex's d is final before any of its outgoing edges are relaxed, whatever the signs of the weights. Dijkstra instead assumes that the closest vertex in Q can never improve, and that fails when a later negative edge can lower it.

</details>

5. Which edge does the constraint x2 − x5 ≥ 4 produce in the constraint graph?

<details><summary>Answer</summary>

First rewrite it in ≤ form: x5 − x2 ≤ −4. The form x_j − x_i ≤ b gives the edge v_i → v_j with weight b, so here the edge is **v2 → v5 with weight −4**.

</details>

6. Run Dijkstra from s on the edges s→a (1), s→b (4), a→b (2), b→c (1), a→c (5). In what order are the vertices extracted, and what are the final d-values?

<details><summary>Answer</summary>

Extract s (0): a = 1, b = 4. Extract a (1): b = min(4, 1 + 2) = 3, c = 1 + 5 = 6. Extract b (3): c = min(6, 3 + 1) = 4. Extract c (4). The order is **s, a, b, c**, with d = (0, 1, 3, 4).

</details>

7. You built an unweighted graph G' with 4n vertices and 4m edges for a Q3 problem. Which algorithm do you run, and how fast is it in terms of the original graph?

<details><summary>Answer</summary>

BFS on G', in O(|V'| + |E'|) = O(4n + 4m) = O(n + m). Dijkstra would also be correct, but it is slower (O(m log n)) for no benefit.

</details>
