# Midterm 3 Cheat Sheet

The page to reread ten minutes before the exam. Everything here is compressed from files 01-06; follow the links for the explanation and the traces. n = |V|, m = |E|, adjacency lists unless stated.

**Pacing (75 min):** Q1 15 min · Q2 20 min · Q3 35 min · check 5 min. Start Q3 by minute 35 even if Q2 is unfinished: it is half the points ([06](06-practice-exams.md#how-to-use-these-mocks)).

## Every algorithm

| Algorithm | Solves | Input restrictions | Data structure | Time | One-line idea |
|---|---|---|---|---|---|
| [Whatever-first search](02-graph-search.md#whatever-first-search) | which vertices are reachable from s | any graph | a bag (any kind) + marks | O(n + m·T), T = one bag operation | take v from the bag; if unmarked, mark it and put all its neighbours in |
| [BFS](02-graph-search.md#bfs-the-bag-is-a-queue) | fewest-edge path from s to every v (d[v]) | unweighted, or all weights equal | queue | O(n + m) | waves: every vertex at distance k leaves the queue before any at k + 1 |
| [DFS / DFSAll](02-graph-search.md#dfs-with-clocks) | reachability, pre/post clocks, every vertex | any graph | stack or recursion | O(n + m) | go deep, back up when stuck; the outer loop restarts at each unmarked vertex |
| [Connected components](02-graph-search.md#reachability-connected-components-and-dfsall) | count / label components | undirected | DFSAll | O(n + m) | each DFS call from the outer loop marks exactly one component |
| [Cycle detection](02-graph-search.md#cycle-detection) | does G have a cycle? | directed | DFS with New/Active/Finished (or clocks) | O(n + m) | cycle ⇔ DFS finds a back edge |
| [Topological sort](02-graph-search.md#topological-sort) | order with every edge pointing left to right | DAG only | DFSAll; PostVisit adds v to the front of a list | O(n + m) | reverse postorder |
| [Reverse graph (HW4 1b)](02-graph-search.md#hw4-bfs-modifications) | can every vertex reach s? strongly connected? | directed | build adjRev from adj | O(n + m) | v ⇝ s in G is s ⇝ v in G^R; strongly connected ⇔ BFS from s reaches all in G and in G^R |
| [Count shortest paths (HW4 2)](02-graph-search.md#hw4-bfs-modifications) | number of shortest s–t paths | unweighted | BFS + d[], count[] | O(n + m) | new v: count[v] = count[u]; seen v with d[v] = d[u] + 1: count[v] += count[u] |
| [Flood fill](02-graph-search.md#flood-fill-a-first-graph-reduction) | recolour a same-colour region | pixels; edges join same-colour neighbours | whatever-first search, graph never built | O(N) for N pixels | the new colour doubles as the mark |
| [Union-find](03-minimum-spanning-trees.md#union-find-disjoint-sets) | same set? merge two sets | — | parent-pointer trees | FIND O(α(n)) amortized (size + path compression); O(log n) by size only | two elements share a set exactly when they share a root |
| [Kruskal](03-minimum-spanning-trees.md#kruskals-algorithm) | MST (spanning forest if disconnected) | undirected, weighted; negative weights fine | sorted edges + union-find | O(m log m) = O(m log n) | lightest edge whose ends are in different components |
| [Prim](03-minimum-spanning-trees.md#prims-algorithm) | MST | connected, undirected, weighted; negative fine | min-priority queue on v.key | O((n + m) log n) heap; O(n²) array | lightest edge with exactly one end in the tree; key = **one** edge weight |
| [Bellman-Ford](04-shortest-paths.md#bellman-ford) | SSSP + detects reachable negative cycle | any weights | d[], π[]; loops over all edges | O(nm) | relax every edge n − 1 times; anything still tense ⇒ return FALSE |
| [DAG shortest paths](04-shortest-paths.md#dag-shortest-paths) | SSSP (longest path: negate weights) | DAG, any weights | topological order + d[], π[] | O(n + m) | relax each vertex's out-edges in topological order: one sweep |
| [Dijkstra](04-shortest-paths.md#dijkstras-algorithm) | SSSP | all weights ≥ 0 | min-priority queue on v.d | O(m log n) binary heap; O(m + n log n) Fibonacci; O(n²) array | extract the closest unfinished vertex, it is final, relax its edges |
| [Difference constraints](04-shortest-paths.md#difference-constraints) | x with all x_j − x_i ≤ b, or "infeasible" | n variables, m constraints | constraint graph + Bellman-Ford from v_0 | O(n² + nm) | edge v_i → v_j weight b, v_0 → every v_i weight 0; x_i = δ(v_0, v_i); negative cycle ⇒ no solution |

**Representations** ([01](01-graph-foundations.md#matrix-vs-list-cost-table-and-when-to-use-which)): matrix Θ(n²) space, edge test O(1), neighbours of v Θ(n), whole BFS/DFS O(n²). Lists Θ(n + m) space, edge test O(deg(u)), neighbours Θ(deg(v)), BFS/DFS O(n + m); 2m list entries if undirected, m if directed. Building any G' from the lists counts toward the running time.

## Definitions most likely to be asked

Full list: [glossary](01-graph-foundations.md#glossary).

- **Walk:** a sequence of vertices with an edge from each to the next; repeats allowed.
- **Path:** a walk with no repeated vertex ("a walk may have cycles in it, a path must not").
- **Cycle:** a path that starts and ends at the same vertex (only first = last repeats).
- **DAG:** a directed graph with no cycles. Every DAG has a source (indegree 0) and a sink (outdegree 0).
- **Degree facts:** Σ deg(v) = 2m (undirected); Σ indeg = Σ outdeg = m (directed); every undirected graph has an even number of odd-degree vertices.
- **Strongly connected:** for every pair u, v there is a path u to v and a path v to u.
- **Tree:** connected and acyclic, so n − 1 edges. **Spanning tree:** a tree in G containing every vertex. **MST:** a spanning tree of minimum total weight.
- **Topological sort:** a linear ordering of all vertices such that u comes before v for every edge (u, v); it exists exactly when G is a DAG. Up to n! of them; two independent chains of lengths p and q interleave in C(p + q, p) ways.
- **Active interval:** [v.pre, v.post], the time v is on the recursion stack. **Preorder / postorder:** vertices sorted by pre / by post.
- **δ(s, v):** the minimum weight of a path from s to v (∞ if none). **Tense edge:** v.d > u.d + w(u, v). **Relax:** set v.d = u.d + w(u, v) and v.π = u.
- **Cut property:** a lightest edge crossing any cut belongs to some MST. **Cycle property:** an edge strictly heaviest on some cycle is in no MST.

## DFS edge classification ([02](02-graph-search.md#edge-classification))

| Type | Intervals (time →) | v's state when u scans u→v |
|---|---|---|
| Tree | `[u [v v] u]` and v.parent = u | unmarked: DFS(u) calls DFS(v) |
| Forward | `[u [v v] u]`, v.parent ≠ u | finished, started after u |
| Back | `[v [u u] v]` (self-loop counts) | active, on the recursion stack |
| Cross | `[v v] [u u]` | finished, started before u |
| Impossible | `[u u] [v v]` | v would have been visited inside DFS(u) |

- Shortcut: u.post < v.post ⇒ back. Otherwise u.pre < v.pre ⇒ tree or forward (tree if v.parent = u); u.pre > v.pre ⇒ cross.
- Two intervals are nested or disjoint, never partly overlapping; nested ⇔ ancestor/descendant.
- **Cycle ⇔ back edge.** Forward and cross edges do not mean a cycle. Undirected DFS gives only tree and back edges.
- **Topological sort = reverse postorder**, because every tree, forward and cross edge has u.post > v.post. Preorder is not a topological sort.

**Writing traces:** state the tie-breaking order first (it fixes pre/post numbers, trees and edge types). Kruskal: list every edge in the order considered, mark it added or rejected (cycle), give the total. Prim: after each EXTRACT-MIN, the tree edge plus key(π) of everything left in Q. Dijkstra / Bellman-Ford / DAG-SP: d[] after each extraction / pass / vertex, then the π pointers.

## Which shortest-path algorithm ([04](04-shortest-paths.md#which-algorithm-do-i-use))

1. Unweighted (or all weights equal)? **BFS**, O(n + m).
2. A DAG? **DAG shortest paths**, O(n + m), negative edges fine.
3. Any negative edge, or must detect a negative cycle? **Bellman-Ford**, O(nm).
4. Otherwise (weights ≥ 0, cycles allowed): **Dijkstra**, O(m log n).

Never "add a constant to make weights non-negative": paths with more edges gain more. An undirected negative edge is already a negative cycle u→v→u. **MSTs are different** ([03](03-minimum-spanning-trees.md#spanning-trees-and-msts)): only the order of weights matters, so adding a constant or using negative weights is fine; negate all weights for a maximum spanning tree; for fewest red edges set red = 2, blue = 1, since w(T) = (n − 1) + r ([HW4 Q3](03-minimum-spanning-trees.md#hw4-fewest-red-edges-reweighting-trick)). An MST is not a shortest-path tree.

## Why it works (one line each)

- **BFS** gives fewest edges because it dequeues every vertex at distance k before any at distance k + 1 ([02](02-graph-search.md#bfs-the-bag-is-a-queue)).
- **Cycle ⇔ back edge:** a back edge u→v plus the tree path v ⇝ u is a cycle; conversely the first cycle vertex DFS marks is an ancestor of its cycle predecessor ([02](02-graph-search.md#cycle-detection)).
- **Bellman-Ford needs n − 1 passes:** a shortest path has at most n − 1 edges, and pass i fixes its i-th edge (path-relaxation property) ([04](04-shortest-paths.md#bellman-ford)).
- **DAG-SP:** in topological order, the edges of every path are relaxed in path order ([04](04-shortest-paths.md#dag-shortest-paths)).
- **Dijkstra needs w ≥ 0:** the closest vertex in Q cannot be improved later because the rest of any route can only add weight ([04](04-shortest-paths.md#dijkstras-algorithm)).
- **Difference constraints:** x_j − x_i ≤ b is x_j ≤ x_i + b, the triangle inequality for shortest paths ([04](04-shortest-paths.md#difference-constraints)).
- **Kruskal and Prim:** each added edge is a lightest edge across some cut (cut property) ([03](03-minimum-spanning-trees.md#why-greedy-works-cut-and-cycle)).
- **Modified BFS/DFS answers** state: the extra value per vertex, its initial value, its update when an edge is scanned, and why the time is unchanged ([02](02-graph-search.md#hw4-bfs-modifications)).

## Q3: the five-step reduction recipe ([05](05-graph-reductions.md#the-five-step-recipe))

1. **Track:** what must I remember besides where I am? Keep it small: a counter 0..k, a value mod 3, one bit per colour, a used/unused flag. Never the set of visited vertices (2^n states).
2. **Vertices:** V' = V × S, say what (v, x) *means*, and give |V'| = |S|·n.
3. **Edges:** for each u→v and each x, add (u, x) → (v, x') when legal; cover every case (including "no edge"), weights, sentinel edges; |E'| ≤ |S|·m.
4. **Solve:** pick the algorithm by looking at G' (rule above; reachability only → any whatever-first search). Name the start vertex *in G'* and every target copy.
5. **Time:** O(|V'| + |E'|) to build G' plus the algorithm's bound on G', rewritten in n and m (constants vanish, k stays). If |V'| = c·n then log |V'| = O(log n).

Tricks ([catalogue](05-graph-reductions.md#catalogue-of-reusable-tricks)): state/layered graph V × S · reverse edges ("from every vertex to t") · super-source s* to every allowed start ("choose the best start"; with BFS subtract 1) · min over target copies or a super-sink · reweighting · extra arrays in BFS/DFS · vertices = positions for grids and puzzles · pairs V × V when two agents interact.

**Full-credit answer template** ([05](05-graph-reductions.md#full-credit-answer-template)):

```
1. Construction.  Build G' = (V', E') from the adjacency lists of G.
   V' = ...                   a vertex (v, x) means: "I am at v and ..."
   E' = for every edge u->v of G and every x:  (u, x) -> (v, x')  if ...
        [weights: ...]        [sentinel / reversed edges, if used]
   |V'| = ... = O(...)        |E'| = ... = O(...)
2. Algorithm.  Run <WFS | BFS | Dijkstra | DAG-SP | Bellman-Ford> on G'
   starting from <start vertex of G'>, because <"G' is unweighted" / ...>.
3. Answer.  <min over the target copies (t, x) of dist[(t, x)]>, or
   <every v with some (v, x) marked>; "none" if no target is reached.
   Walk: follow parent pointers back, drop the extra coordinates.
4. Correctness.  Walks in G' from <start> to <targets> correspond to
   valid walks in G, with the same length/weight.
5. Running time.  Build G': O(|V'| + |E'|).  <Algorithm> on G': O(...).
   Substitute |V'| and |E'|:  total O(... in n and m ...).
```

## Top mistakes

1. Leaving |V'| and |E'| unbounded, or giving the final time only in G' sizes instead of n, m (and k) ([05](05-graph-reductions.md#how-students-lose-points)).
2. "Run BFS from s": the start must be a vertex of G', such as (s, 0).
3. Reading only one copy of the target when you need the minimum over all (t, x), or forgetting the −1 after a BFS sentinel.
4. BFS on a weighted G', or Dijkstra with a negative edge.
5. Omitting the cost of building G', or a case of E' (green vertices, counter already at k, sentinel edges).
6. Classifying edges from the drawing instead of from the DFS, or tracing without stating the tie-breaking order ([02](02-graph-search.md#dfs-the-bag-is-a-stack-or-recursion)).
7. Using preorder as a topological order; calling forward or cross edges evidence of a cycle; calling DFSAll trees of a directed graph "components".
8. Prim with key = u.key + w(u, v) (that is Dijkstra), or Prim taking the globally smallest edge (that is Kruskal) ([03](03-minimum-spanning-trees.md#prims-algorithm)).
9. Difference constraints with the edge reversed: x_j − x_i ≤ b gives v_i → v_j with weight b ([04](04-shortest-paths.md#difference-constraints)).
10. Quoting O(n + m) for a graph given as an adjacency matrix: every search is Θ(n²) ([01](01-graph-foundations.md#matrix-vs-list-cost-table-and-when-to-use-which)).
11. Stopping a Bellman-Ford trace early: the slide pseudocode runs all n − 1 passes, then the check, so trace them all unless told otherwise.
12. Adding "no repeated vertices" when the problem says *walk* ([01](01-graph-foundations.md#walks-and-paths)).
