# Graph Search: Whatever-First Search, BFS, DFS, Clocks and Topological Sort

**What this file covers:** whatever-first search and its cost, BFS and DFS as special cases, DFS pre/post clocks and what they tell you (edge types, cycles, topological order), and the HW4 BFS modifications. Vocabulary and notation: [01](01-graph-foundations.md). "Slide N" means the Week 11 *Graph Searching* deck unless it says Week 10.

**Contents:** [Running example](#running-example) · [Whatever-first search](#whatever-first-search) · [BFS](#bfs-the-bag-is-a-queue) · [DFS](#dfs-the-bag-is-a-stack-or-recursion) · [BFS vs DFS trees](#bfs-vs-dfs-spanning-trees) · [Components and DFSAll](#reachability-connected-components-and-dfsall) · [Flood fill](#flood-fill-a-first-graph-reduction) · [DFS with clocks](#dfs-with-clocks) · [Pre/postorder](#preorder-and-postorder) · [Edge classification](#edge-classification) · [Cycle detection](#cycle-detection) · [Topological sort](#topological-sort) · [HW4 BFS modifications](#hw4-bfs-modifications) · [Check yourself](#check-yourself)

## Running example

**In plain words:** every trace in this file uses this one small directed graph, so you can compare BFS, DFS, the clocks and the edge types on the same picture.

**G1**: 7 vertices a to g, 10 directed edges. Every trace scans the adjacency lists in the order below (alphabetical).

```
    +---------------------+
    |                     v
    |   +---------------- a ----------------+
    |   |                 |                 |
    |   v                 v                 v
    |   b --------------> d <-------------- e -------> f
    |   |                 |                 ^
    |   v                 |                 |
    +-- c <---------------+                 g
```

Edges: a→b, a→d, a→e, b→c, b→d, **c→a** (the long line on the left), d→c, e→d, e→f, g→e.

| Vertex | a | b | c | d | e | f | g |
|---|---|---|---|---|---|---|---|
| Adjacency list | b, d, e | c, d | a | c | d, f | (empty) | e |

What to expect: from a you can reach everything except g. The edge c→a closes the cycle a→b→c→a. Deleting c→a gives a DAG, called **G1-DAG** below, which is used for topological sort.

## Whatever-first search

**In plain words:** keep a "bag" of vertices you have heard about but not yet processed. Repeatedly take one out. If it is new, mark it and throw all its neighbours into the bag. The kind of bag decides the visiting order (queue gives BFS, stack gives DFS), but every kind of bag marks exactly the vertices reachable from s.

Course pseudocode (slide 2, from Erickson):

```
WhateverFirstSearch(s):
    put s into the bag
    while the bag is not empty
        take v from the bag
        if v is unmarked
            mark v
            for each edge vw
                put w into the bag
```

- **What it computes:** WFS(s) marks exactly the vertices reachable from s.
- **Search tree:** to get the tree, remember who put each vertex in the bag. Erickson's book puts the pair (v, w) in the bag and sets parent(w) ← v when w is marked. The parent edges form a spanning tree of the vertices reachable from s.

**Running time (slide 3): O(n + m·T)**, where T is the time for one put or take on the bag.
1. Each vertex is marked at most once, so its `for each edge` loop runs at most once. A directed edge is therefore scanned once, and an undirected edge twice (once from each end).
2. So the bag receives at most m + 1 items (2m + 1 if undirected) over the whole run. Each item is taken out once, which gives O(m) bag operations at T each.
3. Initialising the marks costs O(n).

| Bag | Search you get | T | Total |
|---|---|---|---|
| Queue | BFS | O(1) | O(n + m) |
| Stack | DFS | O(1) | O(n + m) |
| Priority queue (binary heap) | "best-first": the idea behind Prim and Dijkstra ([03](03-minimum-spanning-trees.md), [04](04-shortest-paths.md)) | O(log m) = O(log n) | O(n + m log n) |

These bounds assume adjacency lists; with an adjacency matrix every search costs Θ(n²) ([matrix vs list](01-graph-foundations.md#matrix-vs-list-cost-table-and-when-to-use-which)).

> **Common mistake:** Dropping the `if v is unmarked` test. The same vertex can be in the bag several times (see trace 1 below). Without the test, the search loops forever on any cycle.

## BFS: the bag is a queue

**In plain words:** BFS explores in waves. First it visits every vertex 1 edge from s, then every vertex 2 edges away, and so on. So the first time BFS reaches a vertex, it has used the fewest possible edges.

Slide 4: bag = **queue**, O(n + m).

**Trace 1: the slide's version** (WFS with a queue; a vertex is marked when it is *taken out*). G1, start a. The front of the queue is on the left.

| Step | Take | Unmarked? | Action | Queue after |
|---|---|---|---|---|
| 0 | | | put a | [a] |
| 1 | a | yes | mark a; put b, d, e | [b, d, e] |
| 2 | b | yes | mark b; put c, d | [d, e, c, d] |
| 3 | d | yes | mark d; put c | [e, c, d, c] |
| 4 | e | yes | mark e; put d, f | [c, d, c, d, f] |
| 5 | c | yes | mark c; put a | [d, c, d, f, a] |
| 6 | d | no | skip | [c, d, f, a] |
| 7 | c | no | skip | [d, f, a] |
| 8 | d | no | skip | [f, a] |
| 9 | f | yes | mark f; no edges | [a] |
| 10 | a | no | skip | [] |

Marking order: **a, b, d, e, c, f**. g is never marked because it is unreachable from a. There are 10 takes: 1 for the start plus 9 edges scanned out of marked vertices, which matches the O(n + m) analysis.

**The usual way to write BFS** marks a vertex when it is put *into* the queue, so each vertex enters the queue at most once. It also records the level d[]. The official HW4 solution writes BFS this way. Below is its code without the count[] array; parent[] is added so we can draw the tree:

```
for each vertex u in G:
    d[u] = infinity
    visited[u] = False
visited[s] = True
d[s] = 0
enqueue(Q, s)
while Q is not empty:
    u = dequeue(Q)
    for each vertex v in adj[u]:
        if not visited[v]:
            d[v] = d[u] + 1
            parent[v] = u
            visited[v] = True
            enqueue(Q, v)
```

**Trace 2: HW4/CLRS-style BFS** on G1 from a.

| Step | Dequeue u | Scan adj[u] | New d[], parent | Queue after |
|---|---|---|---|---|
| 0 | | | d[a] = 0 | [a] |
| 1 | a | b new, d new, e new | d[b] = d[d] = d[e] = 1, parent a | [b, d, e] |
| 2 | b | c new, d seen | d[c] = 2, parent b | [d, e, c] |
| 3 | d | c seen | | [e, c] |
| 4 | e | d seen, f new | d[f] = 2, parent e | [c, f] |
| 5 | c | a seen | | [f] |
| 6 | f | (none) | | [] |

Result: d = (a 0, b 1, c 2, d 1, e 1, f 2, g ∞). The order is the same as trace 1: a, b, d, e, c, f. **d[v] is the number of edges on a shortest s-to-v path**, and d[v] = ∞ means v is unreachable. Weighted shortest paths are in [04-shortest-paths.md](04-shortest-paths.md).

> **Exam tip:** BFS takes every vertex at distance k out of the queue before any vertex at distance k + 1. The HW4 counting trick relies on this ([below](#hw4-bfs-modifications)).

## DFS: the bag is a stack (or recursion)

**In plain words:** DFS follows one path as deep as it can and backs up only when it gets stuck.

Slide 5: bag = **stack**, O(n + m). Slide 6, "Alternatives for DFS":

```
RecursiveDFS(v):                    IterativeDFS(s):
    if v is unmarked                    Push(s)
        mark v                          while the stack is not empty
        for each edge vw                    v ← Pop
            RecursiveDFS(w)                 if v is unmarked
                                                mark v
                                                for each edge vw
                                                    Push(w)
```

The recursive version uses the call stack as its bag. Both run in O(n + m).

On G1 from a:
- **RecursiveDFS** marks **a, b, c, d, e, f** (it follows each list in order).
- **IterativeDFS** pushes b, d, e, so e is popped first. It marks **a, e, f, d, c, b**, which is the recursive order with every adjacency list reversed.

Both are valid DFS orders.

> **Exam tip:** Trace by hand with the recursive version (the one the clock slides use) and visit neighbours in the order given, usually alphabetical or numerical. The order inside the adjacency lists (and of the DFSAll outer loop) decides the whole trace: pre/post numbers, the tree, even edge types. Write the tie-breaking rule you used at the top of every trace; a grader can accept any trace that is consistent with a stated order.

The versions of DFS used for clocks, edge types and topological sort add hooks to the recursive version. See [DFS with clocks](#dfs-with-clocks).

## BFS vs DFS spanning trees

**In plain words:** the parent edges of a search form a tree. BFS trees are short and bushy; DFS trees are long and skinny.

Slide 7 runs both searches on a 5×5 grid, starting at the centre. The DFS tree is one long winding path through all 25 vertices. In the BFS tree every vertex's depth equals its grid (Manhattan) distance from the centre, at most 4.

On G1 from a:

```
BFS tree from a            DFS tree from a
        a                         a
      / | \                     /   \
     b  d  e                   b     e
     |     |                  / \    |
     c     f                 c   d   f
```

BFS tree edges: a→b, a→d, a→e, b→c, e→f. DFS tree edges: a→b, b→c, b→d, a→e, e→f (all point downward).

| Vertex | a | b | c | d | e | f |
|---|---|---|---|---|---|---|
| BFS parent / depth | none / 0 | a / 1 | b / 2 | **a / 1** | a / 1 | e / 2 |
| DFS parent / depth | none / 0 | a / 1 | b / 2 | **b / 2** | a / 1 | e / 2 |

The trees differ only at d. Its BFS depth (1) is its true distance from a; its DFS depth (2) is not.

**Which search do I use?**

| Need | Use |
|---|---|
| Reachability, components, flood fill | Either one (whatever-first) |
| Fewest-edges path in an unweighted graph | BFS |
| pre/post clocks, edge types, cycle detection, topological sort | DFS |
| Printing nested structure (HTML tags, folders) | DFS (see [preorder and postorder](#preorder-and-postorder)) |
| Weighted shortest paths or MST | Priority-queue searches: [03](03-minimum-spanning-trees.md), [04](04-shortest-paths.md) |

## Reachability, connected components and DFSAll

**In plain words:** one search from s finds everything reachable from s. To reach every vertex of a graph that is not connected, start a new search from each vertex that is still unmarked.

**Reachability:** WFS(s), with any bag, marks exactly the vertices reachable from s, in O(n + m).

**DFSAll** (slide 16, "Making sure to get everything"):

```
DFSAll(G):
    Preprocess(G)
    for all vertices v
        unmark v
    for all vertices v
        if v is unmarked
            DFS(v)
```

DFSAll still runs in **O(n + m)** even though it calls DFS many times, because each vertex is marked once and each edge is scanned once over the whole run.

**Connected components (undirected):** each DFS(v) call made by DFSAll's outer loop marks exactly one component. Count those calls to get the number of components. To label the components, set comp[w] ← k for every vertex marked during the k-th call.

Example: vertices 1 to 6, edges 1–2, 1–3, 4–5.

```
1 --- 2      4 --- 5      6
|
3
```

The outer loop calls DFS(1), which marks {1, 2, 3}; then DFS(4), which marks {4, 5}; then DFS(6), which marks {6}. It skips 2, 3 and 5 because they are already marked. Answer: 3 components.

> **Common mistake:** In a *directed* graph, DFSAll's trees are not "components". DFSAll on G1 gives the trees {a, b, c, d, e, f} and {g}, yet f cannot reach a. To test strong connectivity, use HW4 1(a) plus 1(b) ([below](#hw4-bfs-modifications)).

## Flood fill: a first graph reduction

**In plain words:** the paint-bucket tool recolours a whole region of same-coloured pixels. Make each pixel a vertex and join neighbouring pixels of the same colour. The region to recolour is then exactly the set of vertices reachable from the clicked pixel.

Slide 12: "Define an undirected graph G = (V, E), whose vertices are the individual pixels, and whose edges connect neighboring pixels with the same color. We can solve this reachability problem using whatever-first search in G, starting at the given pixel (i, j), with one minor modification; whenever we mark a vertex, we immediately change its color."

**BFS or DFS?** (slide 11) Either one works: this is plain reachability, so any bag will do.

Example: fill from pixel (row 0, col 0), recolouring W (white) to G (green). Neighbours are up, down, left and right.

```
before            after
  0 1 2 3 4         0 1 2 3 4
0 W W B W W       0 G G B W W
1 W B B W W       1 G B B W W
2 W W B B W       2 G G B B W
3 B W W B W       3 B G G B W
```

The 7 pixels reachable from (0,0) through white neighbours turn green. The right-hand white region is walled off by B pixels and is not reachable, so it stays white.

**Running time:** an image with N pixels has V = N, and each pixel has at most 4 neighbours, so E ≤ 2N. The total is O(N). You never build G explicitly: compute a pixel's same-colour neighbours when you need them. Because "marked" means "already recoloured", the new colour doubles as the mark.

How to write up a reduction (slide 13) and the full recipe: [graph reductions](05-graph-reductions.md#what-a-graph-reduction-is).

## DFS with clocks

**In plain words:** give DFS a stopwatch. When DFS starts a vertex it ticks the clock and writes the time in v.pre. When it finishes a vertex (all of its edges are done) it ticks again and writes v.post. The pair [v.pre, v.post] is v's **active interval**: the time v spends on the recursion stack.

The slides build this in two steps. Slide 15 adds hooks to DFS, and slide 17 fills the hooks with a clock:

```
DFS(v):                          Preprocess(G):
    mark v                           clock ← 0
    PreVisit(v)
    for each edge vw             PreVisit(v):
        if w is unmarked             clock ← clock + 1
            parent(w) ← v            v.pre ← clock
            DFS(w)
    PostVisit(v)                 PostVisit(v):
                                     clock ← clock + 1
                                     v.post ← clock
```

Slide 19, "Putting it all together", the exact course pseudocode:

```
DFSAll(G):                           DFS(v, clock):
    clock ← 0                            mark v
    for all vertices v                   clock ← clock + 1;  v.pre ← clock
        unmark v                         for each edge v→w
    for all vertices v                       if w is unmarked
        if v is unmarked                         w.parent ← v
            clock ← DFS(v, clock)                clock ← DFS(w, clock)
                                         clock ← clock + 1;  v.post ← clock
                                         return clock
```

Vocabulary (slide 22): **v.pre** is the starting time, **v.post** is the finishing time, and the time between them is the **active interval**. Running time: still O(n + m), because each hook costs O(1).

CLRS writes v.d (discovery time) and v.f (finish time) and colours the vertices: white = unmarked, gray = active (on the recursion stack), black = finished. It is the same algorithm.

**Full trace on G1** (DFSAll visits vertices alphabetically; each vertex scans its list in order). The stack column lists the active vertices, bottom first.

| # | What happens | clock | Recursion stack | Edge found |
|---|---|---|---|---|
| 1 | a unmarked → DFS(a); a.pre = 1 | 1 | a | |
| 2 | a scans a→b: b unmarked → DFS(b); b.pre = 2 | 2 | a b | a→b tree |
| 3 | b scans b→c: c unmarked → DFS(c); c.pre = 3 | 3 | a b c | b→c tree |
| 4 | c scans c→a: a is marked **and still on the stack** | 3 | a b c | c→a **back** |
| 5 | c has no more edges: c.post = 4 | 4 | a b | |
| 6 | b scans b→d: d unmarked → DFS(d); d.pre = 5 | 5 | a b d | b→d tree |
| 7 | d scans d→c: c is **finished** | 5 | a b d | d→c **cross** |
| 8 | d.post = 6 | 6 | a b | |
| 9 | b.post = 7 | 7 | a | |
| 10 | a scans a→d: d finished, and d.pre 5 > a.pre 1 (d is a descendant of a) | 7 | a | a→d **forward** |
| 11 | a scans a→e: e unmarked → DFS(e); e.pre = 8 | 8 | a e | a→e tree |
| 12 | e scans e→d: d finished, and d.pre 5 < e.pre 8 | 8 | a e | e→d **cross** |
| 13 | e scans e→f: f unmarked → DFS(f); f.pre = 9 | 9 | a e f | e→f tree |
| 14 | f has no edges: f.post = 10 | 10 | a e | |
| 15 | e.post = 11 | 11 | a | |
| 16 | a.post = 12 | 12 | (empty) | |
| 17 | outer loop skips b to f (already marked); g unmarked → DFS(g); g.pre = 13 | 13 | g | |
| 18 | g scans g→e: e finished, and e.pre 8 < g.pre 13 | 13 | g | g→e **cross** |
| 19 | g.post = 14 | 14 | (empty) | |

| v | a | b | c | d | e | f | g |
|---|---|---|---|---|---|---|---|
| pre | 1 | 2 | 3 | 5 | 8 | 9 | 13 |
| post | 12 | 7 | 4 | 6 | 11 | 10 | 14 |
| parent | none (root) | a | b | b | a | e | none (root) |

```
time  1  2  3  4  5  6  7  8  9  10 11 12 13 14
a     [--------------------------------]
b        [--------------]
c           [--]
d                 [--]
e                          [--------]
f                             [--]
g                                         [--]
```

**Facts you can read off the intervals:**
- The clock values 1 to 2n are each used exactly once (here 1 to 14).
- **Any two active intervals are either nested or disjoint; they never partly overlap.** CLRS calls this the parenthesis theorem.
- The interval of v lies inside the interval of u **if and only if** v is a descendant of u in the DFS forest. Example: d[5,6] lies inside a[1,12], so d is a descendant of a. c[3,4] and d[5,6] are disjoint, so neither is an ancestor of the other (they are siblings).

## Preorder and postorder

**In plain words:** preorder lists the vertices in the order DFS *starts* them; postorder lists them in the order DFS *finishes* them.

Slide 23: "**Preorder:** sort by start time. **Postorder:** sort by finishing time. (not necessarily unique! depends on which order you visit all of a node's neighbors)"

- **G1:** preorder a, b, c, d, e, f, g; postorder c, d, b, f, e, a, g.
- **Lecture s-to-w example** (slide 25): preorder s, t, u, v, w; postorder v, w, u, t, s. Other orders are possible, for example if w was visited before v.
- **Lecture 5-vertex DAG** (slides 26–28). Edges 1→2, 2→3, 2→4, 3→5, 4→5:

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

The two possible DFS runs from 1 differ only in whether 2 visits 3 or 4 first:

| | Run A (2 visits 3 first) | Run B (2 visits 4 first) |
|---|---|---|
| Intervals | 1[1,10] 2[2,9] 3[3,6] 5[4,5] 4[7,8] | 1[1,10] 2[2,9] 4[3,6] 5[4,5] 3[7,8] |
| Preorder | 1, 2, 3, 5, 4 | 1, 2, 4, 5, 3 |
| Postorder | 5, 3, 4, 2, 1 | 5, 4, 3, 2, 1 |

**Augmenting DFS: the HTML example** (slides 8, 9, 15). "To render this correctly: BFS or DFS?" The DOM tree is html→{head, body}, head→title, body→{div, p}, div→{p, p}. Use **DFS**: print the opening tag in PreVisit and the closing tag in PostVisit.

```
PreVisit(v):   print "<" + v.tag + ">"
PostVisit(v):  print "</" + v.tag + ">"
```

DFS from html prints `<html><head><title></title></head><body><div><p></p><p></p></div><p></p></body></html>`, which is correctly nested. BFS would print body before title, which is wrong. (The slide does not print the answer; slide 15 presents it as the "printing stuff" use of an augmented DFS.)

## Edge classification

**In plain words:** after a DFS, every edge u→v gets one of four types depending on where v sits relative to u in the DFS forest. v can be u's child (tree edge), a deeper descendant (forward edge), an ancestor (back edge), or in an unrelated part of the forest that is already finished (cross edge).

Course definitions (slide 30):
- **Tree edge:** u→v is a tree edge if it is the first time v is visited.
- **Forward edge:** u.pre < v.pre, but DFS(u) does not directly call DFS(v). In other words, v is a descendant of u in the tree.
- **Back edge:** v is already on the recursion stack when DFS(u) is called. In other words, v is an ancestor of u in the tree.
- **Cross edge:** v is already completely finished when DFS(u) is called. In other words, v and u are siblings or cousins in the tree.

**The interval test** for an edge u→v, once you know all pre/post values:

| Type | Interval relationship | Picture (time →) | v's status when u scans u→v |
|---|---|---|---|
| Tree | u.pre < v.pre < v.post < u.post **and** v.parent = u | `[u  [v  v]  u]` | unmarked (white): DFS(u) calls DFS(v) |
| Forward | u.pre < v.pre < v.post < u.post, v.parent ≠ u | `[u  [v  v]  u]` | finished (black), started after u |
| Back | v.pre ≤ u.pre < u.post ≤ v.post | `[v  [u  u]  v]` | active (gray), on the recursion stack |
| Cross | v.pre < v.post < u.pre < u.post | `[v  v]  [u  u]` | finished (black), started before u |
| Impossible | u.post < v.pre | `[u  u]  [v  v]` | cannot happen: v would have been visited inside DFS(u) |

(The ≤ in the back row covers a self-loop u→u, which counts as a back edge.)

**Two-question shortcut:** compare the posts first. If u.post < v.post, the edge is back. Otherwise compare the pres: u.pre < v.pre means tree or forward (tree if v.parent = u), and u.pre > v.pre means cross.

**Every edge of G1** (intervals from the trace above):

| Edge u→v | u interval | v interval | Relationship | Type |
|---|---|---|---|---|
| a→b | [1,12] | [2,7] | v inside u; parent(b) = a | tree |
| a→d | [1,12] | [5,6] | v inside u; parent(d) = b, not a | **forward** |
| a→e | [1,12] | [8,11] | v inside u; parent(e) = a | tree |
| b→c | [2,7] | [3,4] | v inside u; parent(c) = b | tree |
| b→d | [2,7] | [5,6] | v inside u; parent(d) = b | tree |
| c→a | [3,4] | [1,12] | u inside v | **back** |
| d→c | [5,6] | [3,4] | v entirely before u | **cross** |
| e→d | [8,11] | [5,6] | v entirely before u | **cross** |
| e→f | [8,11] | [9,10] | v inside u; parent(f) = e | tree |
| g→e | [13,14] | [8,11] | v entirely before u (different DFS tree) | **cross** |

Totals: 5 tree (n − 2 = 5, because the forest has 2 trees), 1 forward, 1 back, 3 cross.

**Lecture examples, as given on the slides:**

```
 --> (s) <------- (u) -------> (w)
      |           ^ |           :
      v          /  v           :
     (t) -------'  (v) <........:
      |             ^
      +-------------+
```

Edges: s→t, t→u, u→v, u→w (tree); u→s (back); t→v (forward); w→v (cross). Intervals: s[1,10], t[2,9], u[3,8], v[4,5], w[6,7]. Check: w→v is cross because v[4,5] ends before w[6,7] starts.

For the 5-vertex DAG (slide 34): Run A gives tree (1,2), (2,3), (2,4), (3,5) with cross (4,5). Run B gives tree (1,2), (2,3), (2,4), (4,5) with cross (3,5).

> **Common mistake:** Classifying edges from the drawing. The type depends on the traversal order (see the two answers for the 5-vertex DAG). Run the DFS, or use the given pre/post numbers, before classifying.

> **Exam tip:** In an *undirected* graph, DFS produces only tree and back edges (a CLRS fact; not stated on the slides). Forward and cross edges only occur in directed graphs.

## Cycle detection

**In plain words:** a directed graph has a cycle exactly when DFS finds an edge pointing back up to a vertex that is still on the recursion stack.

Slide 36: "If a graph doesn't have any back edges in a DFS, then it doesn't have any cycles!" The converse also holds, so the test is exact.

**G has a cycle ⇔ DFSAll finds a back edge.**
- **Back edge ⇒ cycle:** if u→v is a back edge, v is an ancestor of u. The tree path v ⇝ u plus the edge u→v is a cycle.
- **Cycle ⇒ back edge:** let v be the first vertex of the cycle that DFS marks, and let u be the vertex just before v on the cycle. Everything on the cycle is still unmarked and reachable from v, so DFS(v) visits u before v finishes. That makes u a descendant of v, so u→v is a back edge.

A check-as-you-go version, written in Erickson's style (the slides describe it but give no code), runs in O(n + m):

```
IsAcyclic(G):
    for all vertices v
        v.status ← New
    for all vertices v
        if v.status = New
            if IsAcyclicDFS(v) = False
                return False
    return True

IsAcyclicDFS(v):
    v.status ← Active
    for each edge v→w
        if w.status = Active                ⟨⟨back edge⟩⟩
            return False
        else if w.status = New
            if IsAcyclicDFS(w) = False
                return False
    v.status ← Finished
    return True
```

**After-the-fact test with clocks:** an edge u→v (with u ≠ v) is a back edge **if and only if u.post < v.post**. So G is a DAG exactly when every edge goes from a larger post to a smaller post.

On G1, c→a has c.post = 4 < a.post = 12, so it is a back edge. Together with the tree path a→b→c it gives the cycle a→b→c→a. In G1-DAG (c→a deleted) every edge goes from a larger post to a smaller post: a→b 12>7, a→d 12>6, a→e 12>11, b→c 7>4, b→d 7>6, d→c 6>4, e→d 11>6, e→f 11>10, g→e 14>11. So G1-DAG has no cycle.

> **Common mistake:** Forward and cross edges do not indicate a cycle. G1-DAG has the forward edge a→d and the cross edges d→c, e→d and g→e, and it is acyclic.

## Topological sort

**In plain words:** put all the vertices in a row so that every edge points left to right. For example, order tasks so every prerequisite comes first, or order proof blocks so every step comes after the steps it depends on. (The lecture's PrairieLearn proof blocks are graded exactly this way.)

**Definition (slides):** "A linear ordering of all nodes in a graph is a topological sort if for all edges (u, v) in the graph, u comes before v in the ordering."

A topological sort exists **if and only if the graph is a DAG**: on a cycle, the first vertex would have to come before itself.

**Lecture 5-vertex DAG** (edges 1→2, 2→3, 2→4, 3→5, 4→5; drawn [above](#preorder-and-postorder)):
- Topological sorts: **1, 2, 3, 4, 5** and **1, 2, 4, 3, 5**. There are exactly 2.
- Not topological sorts: 2, 3, 4, 5 (vertex 1 is missing, but the order must contain *all* nodes) and 2, 1, 3, 4, 5 (it breaks the edge 1→2).

### Counting topological sorts

Build the order left to right. At each step, any vertex whose in-neighbours have all been placed may go next. Count the branches. A useful shortcut: two independent chains of lengths p and q can be interleaved in C(p + q, p) ways.

| Graph (slide) | Edges | Count | Why |
|---|---|---|---|
| 5-vertex DAG (Week 10, slide 16) | 1→2, 2→3, 2→4, 3→5, 4→5 | **2** | 1 and 2 are forced; then 3 and 4 in either order; 5 is last |
| Week 10, slide 22 | 1→2, 1→3, 2→4, 4→5 | **4** | 1 is first; 3 can go in any of 4 places relative to the chain 2, 4, 5: C(4,1) = 4 |
| Week 10, slide 23 | 1→6, 2→6, 3→6, 4→6, 5→6 | **120** | 1 to 5 in any order (5! = 120), then 6 |

The slide 22 graph is the chain 1→2→4→5 plus the branch 1→3. Its 4 sorts are 1,3,2,4,5 / 1,2,3,4,5 / 1,2,4,3,5 / 1,2,4,5,3. Week 10, slide 23: "A graph with n vertices can have up to n! topological sorts!" (a graph with no edges reaches this).

**Checking a proposed order** (Week 10, slides 27–28, the proof-block grader):

```python
def check_topological_sorting(submission: list, graph: nx.DiGraph):
    if len(list) != len(graph): return False
    seen = set()
    for node in submission:
        if not all(u in seen for (u, v) in graph.in_edges(node)):
            return False
        seen.add(node)
    return True
```

The slide's code says `len(list)`; it means `len(submission)`. The marked answer for the worst-case time, with O(1) set operations and n vertices, is **O(n²)**: each of the n vertices checks up to n − 1 in-edges.

### Algorithm: reverse postorder

Slide 28: "**Any postorder backwards is a topological sort!**"

**Why it works:** a DAG has no back edges. For tree, forward and cross edges u→v, the interval table shows that **u.post > v.post**. So listing the vertices by decreasing post puts u before v for every edge.

```
TopologicalSort(G):
    run DFSAll(G) with these two hooks:
        Preprocess(G):  L ← empty list
        PostVisit(v):   add v to the FRONT of L
    return L
```

Running time: **O(n + m)** (DFSAll plus O(1) per vertex). Adding at the front avoids an O(n log n) sort by post. If DFS meets a back edge, report "not a DAG": there is no topological sort.

**Lecture DAG:** Run A has postorder 5, 3, 4, 2, 1, whose reverse is **1, 2, 4, 3, 5**. Run B has postorder 5, 4, 3, 2, 1, whose reverse is **1, 2, 3, 4, 5**. These are exactly the two topological sorts.

> **Common mistake:** Using preorder. Run A's preorder 1, 2, 3, 5, 4 puts 5 before 4, but 4→5 is an edge.

**G1-DAG** (G1 without c→a): DFS gives the same intervals as G1, because the deleted edge was a back edge and never started a call. The postorder is c(4), d(6), b(7), f(10), e(11), a(12), g(14). Reversed, the topological order is:

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Vertex | g | a | e | f | b | d | c |

Check that every edge points to a later position: g→e (1→3), a→b (2→5), a→d (2→6), a→e (2→3), e→d (3→6), e→f (3→4), b→c (5→7), b→d (5→6), d→c (6→7). All 9 edges pass.

Slide 29 (Erickson's larger 16-vertex DAG) gives the reverse postorder j, m, f, g, e, i, n, o, k, l, p, h, d, c, a, b. Topological order is also the first step of DAG shortest paths ([04-shortest-paths.md](04-shortest-paths.md)).

## HW4 BFS modifications

HW4 assumes adjacency lists; any G' must be built from them, with the cost counted ([answer template](05-graph-reductions.md#full-credit-answer-template)).

### 1(a) Can s reach every vertex? (directed, O(n + m))

Official solution: "Run breadth-first-search (BFS) from s. After that, check whether every vertex v was visited." Example: BFS on G1 from a never visits g, so the answer is **no**.

### 1(b) Can every vertex reach s? (directed, O(n + m))

Official solution: let G' be G with every edge (u, v) reversed to (v, u). Run BFS from s in G' and check whether every vertex was visited. **Why it works:** a path v ⇝ s in G, read backwards, is a path s ⇝ v in G'.

Building G' from G's adjacency lists takes O(n + m): the first loop is O(n), and the double loop reads each of the m list entries once.

```
for each vertex v:  adjRev[v] ← empty list
for each vertex u
    for each v in adj[u]
        append u to adjRev[v]
```

G1 reversed: adjRev = a: c | b: a | c: b, d | d: a, b, e | e: a, g | f: e | g: (empty). BFS from a in G' visits a, c, b, d, e, g but **not f**, so the answer is **no**: f has no outgoing edges in G, so it cannot reach a.

**Strongly connected:** G is strongly connected ⇔ both 1(a) and 1(b) hold for one fixed s. Total time: O(n + m).

### 2. Number of shortest s–t paths (undirected, O(n + m))

The HW figure (Figure 1) has 3 shortest s–t paths: (s,a,b,t), (s,c,b,t), (s,c,e,t).

```
          c --------- e
         / \           \
        /   \           \
       s     b --------- t
        \   /
         \ /
          a
```

Edges: s–a, s–c, a–b, b–c, c–e, b–t, e–t. Adjacency lists (alphabetical): s: a, c | a: b, s | b: a, c, t | c: b, e, s | e: c, t | t: b, e.

Official idea: modify BFS to keep d[1..n] (shortest distance) and count[1..n] (number of shortest paths). Start with count[s] = 1 and d[s] = 0. When u scans a neighbour v:
- If v is **unvisited**: set d[v] = d[u] + 1 and count[v] = count[u].
- If v was **already visited and d[v] == d[u] + 1**: set count[v] = count[v] + count[u].

Official code:

```
for each vertex u in G:
    d[u] = infinity
    count[u] = 0
    visited[u] = False
visited[s] = True
d[s] = 0
count[s] = 1
enqueue(Q, s)
while Q is not empty:
    u = dequeue(Q)
    for each vertex v in adj[u]:
        if not visited[v]:
            d[v] = d[u] + 1
            count[v] = count[u]
            visited[v] = True
            enqueue(Q, v)
        else if d[v] == d[u] + 1:
            count[v] = count[v] + count[u]
return count[t]
```

**Trace on Figure 1:**

| Step | Dequeue u | Scan adj[u] | Updates | Queue after |
|---|---|---|---|---|
| 0 | | | d[s] = 0, count[s] = 1 | [s] |
| 1 | s (d 0) | a new; c new | d[a] = 1, count[a] = 1; d[c] = 1, count[c] = 1 | [a, c] |
| 2 | a (d 1) | b new; s: d[s] = 0 ≠ 2, skip | d[b] = 2, count[b] = 1 | [c, b] |
| 3 | c (d 1) | b: d[b] = 2 = 1 + 1, add; e new; s skip | count[b] = 1 + 1 = 2; d[e] = 2, count[e] = 1 | [b, e] |
| 4 | b (d 2) | a, c: d = 1 ≠ 3, skip; t new | d[t] = 3, count[t] = count[b] = 2 | [e, t] |
| 5 | e (d 2) | c skip; t: d[t] = 3 = 2 + 1, add | count[t] = 2 + 1 = 3 | [t] |
| 6 | t (d 3) | b, e: d = 2 ≠ 4, skip | | [] |

The algorithm returns count[t] = **3**, which matches the figure.

**Why count[u] is already final when u is dequeued:** every contribution to count[u] comes from a neighbour at distance d[u] − 1. BFS dequeues all vertices at distance d[u] − 1 before any vertex at distance d[u], so all of them have already added their share. **Running time:** the changes add only O(1) work per edge scan, so the total stays O(n + m).

> **Exam tip:** This is the template for "modify BFS/DFS" answers. State (1) what extra value you store per vertex, (2) how it is initialised, (3) how it is updated when an edge is scanned, and (4) why the running time is unchanged. HW4 Q3 (spanning tree with fewest red edges) is in [03-minimum-spanning-trees.md](03-minimum-spanning-trees.md).

## Check yourself

1. Which bag turns whatever-first search into BFS, and which into DFS? What is the running time of each, and of a binary-heap priority queue?
<details><summary>Answer</summary>

Queue gives BFS and stack gives DFS, both O(n + m). The general bound is O(n + m·T). A binary heap has T = O(log n), giving O(n + m log n).
</details>

2. A DFS gives x[3,4] and y[1,10]. Classify the edge x→y. If y→x is also an edge but not a tree edge, classify it too.
<details><summary>Answer</summary>

x→y: x's interval lies inside y's, so y is an ancestor of x and x→y is a **back** edge (so the graph has a cycle). y→x: x lies inside y and the edge is not a tree edge, so it is a **forward** edge.
</details>

3. Can a DFS of a directed graph produce an edge u→v with u.post < v.pre?
<details><summary>Answer</summary>

No. While u is active it scans u→v. If v is still unmarked, DFS(v) starts and finishes inside u's interval; otherwise v has already started. Either way v.pre < u.post.
</details>

4. True or false: a DFS of a DAG produces no forward edges and no cross edges.
<details><summary>Answer</summary>

False. A DAG rules out only **back** edges. G1-DAG has the forward edge a→d and the cross edges d→c, e→d and g→e.
</details>

5. Why is preorder not a topological sort in general, while reverse postorder is?
<details><summary>Answer</summary>

On the lecture DAG, preorder 1, 2, 3, 5, 4 puts 5 before 4, but 4→5 is an edge. In a DAG every edge u→v satisfies u.post > v.post (tree, forward and cross edges all do), so decreasing post order puts u before v.
</details>

6. How many topological sorts does the DAG with edges 1→2, 1→3, 2→4, 4→5 have?
<details><summary>Answer</summary>

**4.** Vertex 1 is first, and 3 can go in any of the 4 places relative to the chain 2, 4, 5: 1,3,2,4,5 / 1,2,3,4,5 / 1,2,4,3,5 / 1,2,4,5,3.
</details>

7. Give an O(n + m) algorithm that decides whether every vertex of a directed graph can reach s.
<details><summary>Answer</summary>

Build the reversed graph from the adjacency lists in O(n + m). Run BFS from s in it and check that every vertex was visited. A path v ⇝ s in G is a path s ⇝ v in the reversed graph.
</details>

8. In the HW4 shortest-path counting algorithm, why is it safe to use count[u] when u is dequeued?
<details><summary>Answer</summary>

All contributions to count[u] come from vertices at distance d[u] − 1. BFS dequeues every vertex at distance k before any vertex at distance k + 1, so all of those vertices have already been dequeued and have added their counts.
</details>
