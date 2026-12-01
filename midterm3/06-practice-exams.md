# Practice Midterms: Three Mock Exams

**What this file covers:** three full mock Midterm 3s in the real format (Q1 and Q2 multi-part, 25% each; Q3 one design problem, 50%), getting harder from 1 to 3, with worked solutions and a point-by-point Q3 rubric.

**Contents:** [How to use these mocks](#how-to-use-these-mocks) · [Mock 1](#mock-midterm-1-warm-up) · [Mock 2](#mock-midterm-2-exam-level) · [Mock 3](#mock-midterm-3-harder-than-the-real-thing) · [Q3 techniques at a glance](#q3-techniques-at-a-glance)

## How to use these mocks

**In plain words:** do each mock closed-book with a timer running, then mark it yourself against the solutions. The Q3 rubrics show how the points are typically split, so you can see which written pieces earn credit.

Conventions in every mock: n = |V| and m = |E|. Graphs are stored as adjacency lists (the HW4 convention) unless a question says otherwise. "Alphabetical" or "numerical" order fixes both the DFSAll outer loop and the order inside every adjacency list. Write your tie-breaking rule at the top of every trace ([why](02-graph-search.md#dfs-the-bag-is-a-stack-or-recursion)).

| Part | Weight | Suggested time (75-minute exam) | What to aim for |
|---|---|---|---|
| Q1 | 25% | 15 min | mechanical work: clocks, edge types, topological order, representation costs |
| Q2 | 25% | 20 min | weighted traces and short justified answers |
| Q3 | 50% | 35 min | one design problem, with all five pieces of the [answer template](05-graph-reductions.md#full-credit-answer-template) |
| Check | — | 5 min | re-check one trace and re-read Q3's running time |

If your exam is a different length, keep the same proportions. Start Q3 by minute 35 even if Q2 is not finished, because half the points are in Q3.

## Mock Midterm 1 (warm-up)

**In plain words:** slightly easier than the real exam. Each part applies one algorithm directly, and Q3 combines two standard tricks.

### Mock 1, Q1 (25 points): DFS on a directed graph

Graph M1 (directed, 7 vertices, 11 edges):

```
    +-----------------------+
    |                       |
    |                       v
    1 --------> 3 --------> 6 <-------- 7
    |           |           |
    v           v           |
    2 --------> 4           |
    ^ \         |           |
    |  \        v           |
    |   +-----> 5 <---------+
    |           |
    +-----------+
```

Edges: 1→2, 1→3, 1→6, 2→4, 2→5, 3→4, 3→6, 4→5, 5→2, 6→5, 7→6.

Run DFSAll with clocks ([course pseudocode](02-graph-search.md#dfs-with-clocks)). The outer loop and every adjacency list go in numerical order.

- **(a)** (6 pts) Give v.pre, v.post and the DFS parent of every vertex.
- **(b)** (6 pts) Classify every edge as tree, forward, back or cross.
- **(c)** (4 pts) Does M1 have a cycle? Justify your answer using (b), and name one cycle.
- **(d)** (5 pts) Delete edge 5→2. Without re-running DFS, give a topological order of the new graph, and explain why the DFS from (a) is still valid for it.
- **(e)** (4 pts) (i) Give a walk from 1 to 5 that is not a path, and say why it is not a path. (ii) Suppose M1 is stored as an adjacency matrix, and separately as adjacency lists. For each representation, give: the number of stored edge entries, the cost of listing the out-neighbours of vertex 1, the cost of testing whether 6→5 is an edge, and the cost of the whole DFS in (a), in terms of n and m.

### Mock 1, Q2 (25 points): weighted graphs

Undirected graph W1 (6 vertices, 9 edges):

```
    A ----5---- B ----3---- C
    |         / |         / |
    4      2    6      4    8
    |   /       |   /       |
    D ----7---- E ----1---- F
```

Edges: A–B 5, A–D 4, B–C 3, B–D 2, B–E 6, C–E 4, C–F 8, D–E 7, E–F 1. The diagonals are B–D (2) and C–E (4).

- **(a)** (6 pts) Run Kruskal. List the edges in the order they are considered, mark each one added or rejected, and give the MST weight. Break ties alphabetically by edge name.
- **(b)** (6 pts) Run Prim from A. After each EXTRACT-MIN, give the tree edge added, plus the key and π of every vertex still in Q. Break key ties alphabetically.

Directed graph D1 (6 vertices, 9 edges):

```
    s ----4----> a ----5----> c
    |          ^ |          ^ |
    1       / 2  1       / 1  1
    |    /       |    /       |
    v /          v /          v
    b ----6----> d ----7----> t
```

Edges: s→a 4, s→b 1, b→a 2, a→c 5, a→d 1, b→d 6, d→c 1, d→t 7, c→t 1.

- **(c)** (7 pts) Run Dijkstra from s. Give the EXTRACT-MIN order and d[] after each extraction (break ties alphabetically), and give the shortest path to t.
- **(d)** (6 pts) True or false? Justify each answer in one or two sentences.
  1. W1 has two edges of weight 4, so W1 has more than one MST.
  2. Adding 10 to every edge weight of D1 does not change the shortest path from s to t.
  3. On W1, Prim from A and Dijkstra from A build the same tree.

### Mock 1, Q3 (50 points): evacuation routes

A building is a directed graph G = (V, E) with n rooms and m one-way doors: an edge u→v means you can walk through a door from room u into room v. Some rooms form a set X ⊆ V of exits. For every room v, compute esc(v), the fewest doors you must pass through to get from v to some exit. Here esc(v) = 0 if v ∈ X, and esc(v) = ∞ if no exit can be reached from v. Also report, for every room, which exit it should head for. Describe and analyze an algorithm that runs in O(n + m) time.

### Solutions to Mock 1

<details><summary>Solution: Q1</summary>

**(a)** Trace (stack listed bottom first):

| # | Event | Stack after |
|---|---|---|
| 1 | DFS(1): 1.pre = 1 | 1 |
| 2 | 1→2, 2→4, 4→5 all tree; 2.pre = 2, 4.pre = 3, 5.pre = 4 | 1 2 4 5 |
| 3 | 5→2: 2 is still on the stack, so **back** | 1 2 4 5 |
| 4 | 5.post = 5; 4.post = 6 | 1 2 |
| 5 | 2→5: 5 is finished and 5.pre 4 > 2.pre 2, so **forward**; 2.post = 7 | 1 |
| 6 | 1→3 tree; 3.pre = 8 | 1 3 |
| 7 | 3→4: 4 is finished and 4.pre 3 < 3.pre 8, so **cross** | 1 3 |
| 8 | 3→6 tree; 6.pre = 9 | 1 3 6 |
| 9 | 6→5: finished earlier, so **cross**; 6.post = 10; 3.post = 11 | 1 |
| 10 | 1→6: finished and 6.pre 9 > 1.pre 1, so **forward**; 1.post = 12 | (empty) |
| 11 | outer loop skips 2–6; DFS(7): 7.pre = 13; 7→6 **cross**; 7.post = 14 | (empty) |

| v | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| pre | 1 | 2 | 8 | 3 | 4 | 9 | 13 |
| post | 12 | 7 | 11 | 6 | 5 | 10 | 14 |
| parent | root | 1 | 1 | 2 | 4 | 3 | root |

**(b)**

| Type | Edges | Why |
|---|---|---|
| Tree | 1→2, 2→4, 4→5, 1→3, 3→6 | DFS(u) called DFS(v) |
| Forward | 2→5, 1→6 | v's interval is inside u's, but parent(v) ≠ u: 5[4,5] in 2[2,7]; 6[9,10] in 1[1,12] |
| Back | 5→2 | u's interval is inside v's: 5[4,5] in 2[2,7] |
| Cross | 3→4, 6→5, 7→6 | v finished before u started |

Check: 5 + 2 + 1 + 3 = 11 = m. There are 5 tree edges = n − (number of DFS trees) = 7 − 2.

**(c)** Yes. A directed graph has a cycle exactly when DFS finds a back edge ([cycle detection](02-graph-search.md#cycle-detection)), and 5→2 is a back edge. The tree path 2→4→5 plus the edge 5→2 gives the cycle 2, 4, 5, 2. (2, 5, 2 is also a cycle.)

**(d)** **7, 1, 3, 6, 2, 4, 5**, which is reverse postorder (posts 14, 12, 11, 10, 7, 6, 5). The DFS is still valid because 5→2 was a back edge. Scanning it never started a call, so deleting it changes no pre or post number. Every remaining edge goes from a larger post to a smaller one (1→2: 12>7, 1→3: 12>11, 1→6: 12>10, 2→4: 7>6, 2→5: 7>5, 3→4: 11>6, 3→6: 11>10, 4→5: 6>5, 6→5: 10>5, 7→6: 14>10). So there is no back edge, and the new graph is a DAG.

**(e)** (i) The walk 1, 2, 4, 5, 2, 5 uses the edges 1→2, 2→4, 4→5, 5→2, 2→5. It repeats 2 and 5, so it is a walk but not a path ("a walk may have cycles in it, a path must not"). A path from 1 to 5: 1, 2, 5. (ii) See the table:

| | Adjacency matrix | Adjacency lists |
|---|---|---|
| Edge entries stored | 11 ones in n² = 49 cells: Θ(n²) space | 11 list entries (m, since directed): Θ(n + m) space |
| Out-neighbours of 1 | scan row 1: Θ(n) | Θ(outdeg(1)) = 3 entries |
| Is 6→5 an edge? | O(1): read M[6,5] | O(outdeg(6)): scan 6's list |
| Whole DFS | Θ(n²) | Θ(n + m) |

</details>

<details><summary>Solution: Q2</summary>

**(a)** Kruskal. Sorted order: E–F 1, B–D 2, B–C 3, A–D 4, C–E 4, A–B 5, B–E 6, D–E 7, C–F 8.

| # | Edge (w) | Action | Components after |
|---|---|---|---|
| 1 | E–F (1) | add | {E,F} |
| 2 | B–D (2) | add | {B,D} {E,F} |
| 3 | B–C (3) | add | {B,C,D} {E,F} |
| 4 | A–D (4) | add | {A,B,C,D} {E,F} |
| 5 | C–E (4) | add | {A,B,C,D,E,F} |
| 6–9 | A–B, B–E, D–E, C–F | reject: both ends already in one component (it would close a cycle) | unchanged |

MST = {E–F, B–D, B–C, A–D, C–E}, **weight 14**. That is n − 1 = 5 edges, so you may stop after step 5.

**(b)** Prim from A:

| Step | EXTRACT-MIN (key) | Tree edge | Keys lowered | Q after: key(π) |
|---|---|---|---|---|
| 0 | — | — | A.key = 0 | A 0, all others ∞ |
| 1 | A (0) | root | B ∞→5, D ∞→4 | D 4(A), B 5(A), C ∞, E ∞, F ∞ |
| 2 | D (4) | A–D | B 5→2, E ∞→7 | B 2(D), E 7(D), C ∞, F ∞ |
| 3 | B (2) | D–B | C ∞→3, E 7→6 | C 3(B), E 6(B), F ∞ |
| 4 | C (3) | B–C | E 6→4, F ∞→8 | E 4(C), F 8(C) |
| 5 | E (4) | C–E | F 8→1 | F 1(E) |
| 6 | F (1) | E–F | none | empty |

Weight 4 + 2 + 3 + 4 + 1 = **14**, the same tree as Kruskal. No key ties came up.

**(c)** Dijkstra from s. An edge is tense when d[v] > d[u] + w; RELAX lowers d[v].

| Step | EXTRACT-MIN | Relaxations | d[s] | d[a] | d[b] | d[c] | d[d] | d[t] |
|---|---|---|---|---|---|---|---|---|
| init | | | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | s (0) | a = 4; b = 1 | 0 | 4 | 1 | ∞ | ∞ | ∞ |
| 2 | b (1) | a: 4 > 1 + 2, so 3; d = 1 + 6 = 7 | 0 | 3 | 1 | ∞ | 7 | ∞ |
| 3 | a (3) | c = 3 + 5 = 8; d: 7 > 3 + 1, so 4 | 0 | 3 | 1 | 8 | 4 | ∞ |
| 4 | d (4) | c: 8 > 4 + 1, so 5; t = 4 + 7 = 11 | 0 | 3 | 1 | 5 | 4 | 11 |
| 5 | c (5) | t: 11 > 5 + 1, so 6 | 0 | 3 | 1 | 5 | 4 | 6 |
| 6 | t (6) | none | 0 | 3 | 1 | 5 | 4 | **6** |

Order: s, b, a, d, c, t. π: b←s, a←b, d←a, c←d, t←c. Shortest path: **s→b→a→d→c→t = 1 + 2 + 1 + 1 + 1 = 6**.

**(d)**
1. **False.** Kruskal adds both weight-4 edges (A–D and C–E) whichever comes first, so every tie order gives the same tree. Every MST is the output of Kruskal for some tie order, so this MST is unique. Equal weights make several MSTs *possible*, not certain.
2. **False.** After adding 10, s→a→c→t costs 14 + 15 + 11 = 40, while the old shortest path s→b→a→d→c→t costs 6 + 5·10 = 56. Paths with more edges are penalised more. (MSTs are not affected this way, because every spanning tree has exactly n − 1 edges.)
3. **False.** Dijkstra from A sets d[D] = 4 and d[B] = 5 (directly from A, since 4 + 2 = 6 > 5), so π[B] = A. Prim instead made D–B a tree edge. Dijkstra's tree is {A–B, A–D, B–C, D–E, E–F}, with weight 20. Prim's key is a single edge weight; Dijkstra's key is the weight of a whole path.

</details>

<details><summary>Solution: Q3</summary>

**Idea in plain words:** running a separate search from every room is too slow. Turn the problem around and walk *backwards* from all the exits at once: reverse every door, add one fake start vertex joined to every exit, and run a single BFS.

1. **Construction.** G' = (V', E') with V' = V ∪ {x*}, where x* is a new super-source, and E' = {v→u : u→v ∈ E} ∪ {x*→x : x ∈ X}. Build the reversed lists from G's lists (for each u and each v in adj[u], append u to adj'[v]), then set adj'[x*] = X. |V'| = n + 1 and |E'| = m + |X| ≤ m + n.
2. **Algorithm.** Run BFS in G' from x*, keeping parent[] and a label exit[]. When x* discovers an exit x, set exit[x] = x. When u ≠ x* discovers v, set exit[v] = exit[u]. (Equivalently, run a multi-source BFS: start with every exit in the queue at distance 0, and skip the −1 below. See the [catalogue](05-graph-reductions.md#catalogue-of-reusable-tricks).)
3. **Answer.** esc(v) = dist(v) − 1, where the −1 removes the x* edge. If BFS never reaches v, esc(v) = ∞. The exit to head for is exit[v]. As a bonus, parent[v] is the next room to walk to: the G'-edge parent[v]→v is the door v→parent[v] in G.
4. **Correctness.** A door sequence v = v0→v1→…→vk = x with x ∈ X corresponds exactly to the G'-path x*→vk→…→v0 of length k + 1. So dist(v) − 1 is the minimum, over all exits, of the door distance from v. BFS finds fewest-edge paths because G' is unweighted.
5. **Running time.** Building G' takes O(n + m). BFS takes O(|V'| + |E'|) = O(n + 1 + m + |X|) = **O(n + m)**.

**Check on a small building.** Exits X = {5, 6}:

```
    5 <---- 2 <---- 1 <---------+
  (exit)            |           |
                    v           |
            7 <---- 3 --------> 4 ----> 6
                                      (exit)
```

G edges: 1→2, 1→3, 2→5, 3→4, 3→7, 4→1, 4→6. Reversed lists: 1: 4 | 2: 1 | 3: 1 | 4: 3 | 5: 2 | 6: 4 | 7: 3, plus x*: 5, 6.

| Dequeue | Newly discovered: dist (exit label) | Queue after |
|---|---|---|
| x* | 5: 1 (5), 6: 1 (6) | 5, 6 |
| 5 | 2: 2 (5) | 6, 2 |
| 6 | 4: 2 (6) | 2, 4 |
| 2 | 1: 3 (5) | 4, 1 |
| 4 | 3: 3 (6) | 1, 3 |
| 1 | none (4 already seen) | 3 |
| 3 | none (1 already seen) | empty |

Subtracting 1 gives esc = 5: 0, 6: 0, 2: 1, 4: 1, 1: 2 (head for exit 5), 3: 2 (head for exit 6), and 7: ∞. Room 7 is a dead end: it has no outgoing door, so nothing in G' points to it.

**Rubric (50 points)**

| Piece | Points | Earns credit when |
|---|---|---|
| Reverse the edges | 10 | every u→v becomes v→u, built from the adjacency lists |
| Super-source | 10 | x* with an edge to every exit (or all exits start in the queue at distance 0), so there is **one** search |
| Algorithm | 10 | BFS from x* (unweighted); esc = dist − 1; ∞ when unreached |
| Nearest exit | 6 | label copied from the BFS parent (or traced back through parent pointers) |
| Correctness | 6 | a path v ⇝ exit in G corresponds to x* → exit ⇝ v in G' |
| Running time | 8 | \|V'\| = n + 1, \|E'\| = m + \|X\|, building cost included, final O(n + m) |

> **Common mistake:** BFS from every room costs O(n(n + m)). BFS from each exit in the reversed graph costs O(|X|(n + m)), which is just as bad when many rooms are exits. Both are correct but miss the bound, so expect about half credit. Forgetting to reverse the edges computes distances *from* the exits, which is wrong when the doors are one-way.

</details>

## Mock Midterm 2 (exam level)

**In plain words:** about as hard as the real exam. Q1 hands you an adjacency matrix and pre-computed intervals instead of letting you run DFS. Q2 adds negative edges. Q3 needs a layered state graph with weights.

### Mock 2, Q1 (25 points): matrix, BFS, intervals, topological sorts

Directed graph M2, given as an adjacency matrix (row = tail, column = head):

```
       A  B  C  D  E  F
  A    0  1  1  0  0  0
  B    0  0  0  1  0  1
  C    0  0  0  1  1  0
  D    0  0  0  0  0  1
  E    0  0  0  0  0  1
  F    0  0  0  0  0  0
```

- **(a)** (5 pts) Write the adjacency lists (alphabetical), draw M2, and give indeg and outdeg for every vertex. Check both sums against m.
- **(b)** (5 pts) Run BFS from A in the HW4 style (mark a vertex when it is enqueued), scanning lists alphabetically. Give the queue after each dequeue, and the final d[] and parent[].
- **(c)** (6 pts) A DFS that did *not* use alphabetical order produced these intervals: A[9,12], B[10,11], C[1,8], D[6,7], E[2,5], F[3,4]. Using only these numbers, classify every edge of M2. Does M2 have a cycle?
- **(d)** (5 pts) How many topological orders does M2 have? List them. Which one is the reverse postorder of the DFS in (c)?
- **(e)** (4 pts) (i) Define source and sink, and name them in M2. (ii) Is M2 strongly connected? Justify from the definition. (iii) What does it cost to list all in-neighbours of F using the matrix? Using adjacency lists?

### Mock 2, Q2 (25 points): negative edges and choosing algorithms

Graph B2 (directed, 5 vertices, 7 edges):

```
    +----------8----------+
    |                     v
    s ---3---> a ---4---> b
               | ^        |
             6 | | 1      | -5
               v |        v
               d  <--2--- c
```

Edges: s→a 3, s→b 8, a→b 4, a→d 6, b→c −5, c→d 2, d→a 1. Between a and d, the left line is a→d (6) and the right line is d→a (1).

**(a)** (8 pts) Run BELLMAN-FORD from s. In every pass, relax the edges in this order: (c,d), (b,c), (d,a), (a,b), (a,d), (s,a), (s,b). Give d[] after each pass, list the tense edges relaxed in each pass, and give the return value.

DAG T2 (6 vertices, 9 edges):

```
    +---------4---------+         +---------4---------+
    |                   v         |                   v
    s ---2--> u ---3--> v -(-4)-> w ---1--> x ---2--> t
    |         |                   ^         ^
    |         +---------6---------+         |
    +-------------------3-------------------+
```

Edges: s→u 2, s→v 4, s→x 3, u→v 3, u→w 6, v→w −4, w→x 1, w→t 4, x→t 2.

- **(b)** (7 pts) Give a topological order of T2. Then run DAG-SHORTEST-PATHS from s, showing d[] after each vertex is processed, and give the shortest-path tree.
- **(c)** (5 pts) For each scenario, name the algorithm and its running time, with a one-phrase justification.
  1. Ski trails and lifts with travel times ≥ 0 and many cycles: the fastest route from the lodge to every lift.
  2. Build tasks form a DAG, and an edge u→v of weight d(u) means v may start only after u has run for d(u) minutes. Find the earliest start time of every task, when everything starts from task s.
  3. A board game in which some moves earn points (negative cost). Find the cheapest cost from the start square to every square, and detect whether some loop can be repeated for unlimited points.
- **(d)** (5 pts) True or false, with justification.
  1. With a better edge order, pass 1 of (a) would already have produced the final d values.
  2. Dijkstra always returns wrong distances on a graph that has a negative edge.
  3. T2 has exactly one topological order.

### Mock 2, Q3 (50 points): driving on a fuel budget

A road network is a directed graph G = (V, E) with n vertices and m roads. Each road e has a driving time t(e) > 0, and driving any road uses exactly one unit of fuel. The tank holds at most k units (1 ≤ k ≤ n), and you start at s with a full tank. Some vertices form a set F ⊆ V of gas stations. At a station g you may fill the tank to full, which takes r(g) ≥ 0 minutes. You may never drive a road with an empty tank. Describe and analyze an algorithm that finds the minimum total time (driving plus refuelling) to get from s to t, or reports that t cannot be reached. Your algorithm should run in O(k(n + m) log n) time.

### Solutions to Mock 2

<details><summary>Solution: Q1</summary>

**(a)** Lists: A: B, C | B: D, F | C: D, E | D: F | E: F | F: (empty).

```
              B ---------+
            ^   \         \
           /     v         v
         A        D -----> F
           \     ^         ^
            v   /         /
              C ---> E --+
```

| v | A | B | C | D | E | F | Sum |
|---|---|---|---|---|---|---|---|
| outdeg (row sum) | 2 | 2 | 2 | 1 | 1 | 0 | 8 = m |
| indeg (column sum) | 0 | 1 | 1 | 2 | 1 | 3 | 8 = m |

**(b)** BFS from A:

| Dequeue u | Scan adj[u] | New d, parent | Queue after |
|---|---|---|---|
| (start) | | d[A] = 0 | A |
| A | B new, C new | B: 1, A; C: 1, A | B, C |
| B | D new, F new | D: 2, B; F: 2, B | C, D, F |
| C | D seen, E new | E: 2, C | D, F, E |
| D | F seen | | F, E |
| F | (none) | | E |
| E | F seen | | empty |

d = (A 0, B 1, C 1, D 2, E 2, F 2). parent: B←A, C←A, D←B, E←C, F←B.

**(c)** The rule for an edge u→v, read straight from the [interval table](02-graph-search.md#edge-classification): if v's interval is inside u's, the edge is **tree** when u's interval is the tightest one around v's (u is v's parent) and **forward** otherwise. If u's interval is inside v's, it is **back**. If v's interval lies entirely before u's, it is **cross**. If u's lies entirely before v's, the edge is **impossible**.

| Edge | u interval | v interval | Type |
|---|---|---|---|
| A→B | [9,12] | [10,11] | tree (A is the tightest interval around B) |
| A→C | [9,12] | [1,8] | cross |
| B→D | [10,11] | [6,7] | cross |
| B→F | [10,11] | [3,4] | cross |
| C→D | [1,8] | [6,7] | tree (E[2,5] does not contain D, so the tightest is C) |
| C→E | [1,8] | [2,5] | tree |
| D→F | [6,7] | [3,4] | cross |
| E→F | [2,5] | [3,4] | tree |

There is no back edge, so there is **no cycle**. The 4 tree edges = 6 − 2 DFS trees (roots C and A). (This DFS ran the outer loop from C first and scanned neighbours in reverse alphabetical order.)

**(d)** **5 orders.** A must be first and F last (F needs D, E and B). After A: if B comes next, C is forced, then D and E in either order (2 orders). If C comes next, then either E, B, D (1 order) or B followed by D and E in either order (2 orders). The five orders are: A B C D E F · A B C E D F · A C B D E F · A C B E D F · A C E B D F. The posts in (c) are F 4, E 5, D 7, C 8, B 11, A 12, so the reverse postorder is **A, B, C, D, E, F**.

**(e)** (i) A source has indegree 0, and a sink has outdegree 0. Source: A. Sink: F. (ii) **No.** Strongly connected requires a path from u to v for every ordered pair u, v. Nothing can reach A, because its indegree is 0; for example, there is no path from F to A. No DAG with 2 or more vertices is strongly connected. (iii) With the matrix, scan column F: Θ(n). With lists, which store only out-neighbours, you must scan every list: Θ(n + m). (You could also build the reversed graph once, which costs Θ(n + m).)

</details>

<details><summary>Solution: Q2</summary>

**(a)** Bellman-Ford. |V| = 5, so there are 4 passes.

| Pass | Tense edges relaxed, in order | d[s] | d[a] | d[b] | d[c] | d[d] |
|---|---|---|---|---|---|---|
| init | | 0 | ∞ | ∞ | ∞ | ∞ |
| 1 | (s,a): a = 3; (s,b): b = 8. The first five edges are not tense, because their tails still have d = ∞ | 0 | 3 | 8 | ∞ | ∞ |
| 2 | (b,c): c = 8 − 5 = 3; (a,b): 8 > 3 + 4, so b = 7; (a,d): d = 3 + 6 = 9 | 0 | 3 | 7 | 3 | 9 |
| 3 | (c,d): 9 > 3 + 2, so d = 5; (b,c): 3 > 7 − 5, so c = 2 | 0 | 3 | 7 | 2 | 5 |
| 4 | (c,d): 5 > 2 + 2, so d = 4 | 0 | 3 | 7 | 2 | **4** |
| check | no edge is tense: (c,d) 4 ≤ 4, (b,c) 2 ≤ 2, (d,a) 3 ≤ 5, (a,b) 7 ≤ 7, (a,d) 4 ≤ 9, (s,a) 3 ≤ 3, (s,b) 7 ≤ 8 | | | | | |

The algorithm **returns TRUE**. π: a←s, b←a, c←b, d←c. The shortest path to d is s→a→b→c→d = 3 + 4 − 5 + 2 = 4. It has 4 edges, which is why this edge order needed all |V| − 1 = 4 passes. Both cycles (a→d→a = 7 and a→b→c→d→a = 2) are positive, which is consistent with TRUE.

**(b)** The topological order is **s, u, v, w, x, t** (the only one; see (d)).

| Process | Relaxations | d[s] | d[u] | d[v] | d[w] | d[x] | d[t] |
|---|---|---|---|---|---|---|---|
| init | | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |
| s | u = 2; v = 4; x = 3 | 0 | 2 | 4 | ∞ | 3 | ∞ |
| u | v: 4 > 2 + 3? no; w = 2 + 6 = 8 | 0 | 2 | 4 | 8 | 3 | ∞ |
| v | w: 8 > 4 − 4, so 0 | 0 | 2 | 4 | 0 | 3 | ∞ |
| w | x: 3 > 0 + 1, so 1; t = 0 + 4 = 4 | 0 | 2 | 4 | 0 | 1 | 4 |
| x | t: 4 > 1 + 2, so 3 | 0 | 2 | 4 | 0 | 1 | 3 |
| t | (no outgoing edges) | 0 | 2 | 4 | 0 | 1 | **3** |

Shortest-path tree: s→u, s→v, v→w, w→x, x→t. The path to t is s→v→w→x→t = 4 − 4 + 1 + 2 = 3.

**(c)**

| # | Algorithm | Time | Why |
|---|---|---|---|
| 1 | Dijkstra | O(m log n) with a binary heap | weighted, all weights ≥ 0, cycles allowed |
| 2 | Negate every weight and run DAG-SHORTEST-PATHS from s; earliest start(v) = −d[v] | O(n + m) | longest paths are easy only in a DAG, and negative weights are fine there |
| 3 | Bellman-Ford | O(nm) | it handles negative edges and returns FALSE exactly when a negative cycle (a loop with unlimited points) is reachable from s |

**(d)**
1. **True.** Put (s,a), (a,b), (b,c), (c,d) first. Then pass 1 relaxes the edges of every shortest path in order, which gives (0, 3, 7, 2, 4) right away by the path-relaxation property. BELLMAN-FORD as written still runs all |V| − 1 passes; only the speed of convergence changes.
2. **False.** A negative edge removes Dijkstra's *guarantee*; it does not make every answer wrong. On B2, Dijkstra extracts s (0), a (3), b (7), c (2), d (4) and ends with the correct (0, 3, 7, 2, 4). For a graph where it really does fail, see [Dijkstra fails with a negative edge](04-shortest-paths.md#dijkstra-fails-with-a-negative-edge).
3. **True.** The path s→u→v→w→x→t visits every vertex, so in any topological order each vertex must come after the one before it on that path. A DAG has a unique topological order exactly when it has such a path through all its vertices.

</details>

<details><summary>Solution: Q3</summary>

**Idea in plain words:** where you are is not enough information, because how much fuel you have decides which roads you can still drive. Make one copy of the road map for every fuel level, so that driving moves you down one level and refuelling jumps you back to the top level.

1. **Construction.**
   - V' = V × {0, 1, …, k}. The vertex (v, f) means "at v with f units in the tank". |V'| = (k + 1)n.
   - Drive edges: for every road u→v and every f ∈ {1, …, k}, add (u, f) → (v, f − 1) with weight t(u, v). There is no drive edge out of (u, 0).
   - Refuel edges: for every station g ∈ F and every f ∈ {0, …, k − 1}, add (g, f) → (g, k) with weight r(g).
   - |E'| ≤ k·m + k·|F| ≤ k(m + n). Build G' from G's adjacency lists in O(|V'| + |E'|).
2. **Algorithm.** All weights are ≥ 0, so run **Dijkstra** on G' from **(s, k)**. BFS is wrong here because the edges have different weights.
3. **Answer.** The minimum over f of d[(t, f)]: you may arrive with any amount of fuel. If all of these are ∞, report that t is unreachable. The π pointers give the route, and refuel edges on it mark the stops.
4. **Correctness.** Legal trips correspond exactly to walks in G' from (s, k) with the same total time, because the second coordinate always equals the fuel left, and it can never drop below 0 since (u, 0) has no drive edges. Filling up all the way loses nothing: the refuelling time does not depend on the amount, and more fuel never hurts.
5. **Running time.** Dijkstra with a binary heap takes O((|V'| + |E'|) log |V'|) = O(k(n + m) log(kn)). Since k ≤ n, log(kn) ≤ log n² = 2 log n, so the total is **O(k(n + m) log n)**, including the O(k(n + m)) to build G'.

**Check on a small map**, with k = 2, stations g (r = 5) and b (r = 10):

```
    s --1--> a --1--> b --1--> t
             |        ^
             1        1
             v        |
             g -------+
```

Roads: s→a 1, a→b 1, b→t 1, a→g 1, g→b 1. The shortest route s→a→b→t needs 3 units, but the tank holds only 2. Dijkstra from (s, 2), with ties broken alphabetically (states that can never be reached are left out):

| Order | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Extracted (state, d) | (s,2) 0 | (a,1) 1 | (b,0) 2 | (g,0) 2 | (g,2) 7 | (b,1) 8 | (t,0) 9 | (b,2) 12 | (t,1) 13 |

The answer is min(d[(t,0)], d[(t,1)]) = **9**, via s→a→g, refuel (5), g→b→t. Notice that b is reached twice: as (b,0) at time 2 and as (b,1) at time 8. The fast arrival with an empty tank leads to 2 + 10 + 1 = 13, while the slower arrival with fuel leads to 9. This is why Dijkstra on G with a side array fuel[v] fails: it would finalise b once, at time 2.

**Rubric (50 points)**

| Piece | Points | Earns credit when |
|---|---|---|
| Information to track | 6 | current vertex and fuel left, 0..k |
| V' | 8 | V × {0, …, k}, the meaning of (v, f), \|V'\| = (k + 1)n |
| Drive edges | 8 | (u, f)→(v, f − 1) for f ≥ 1 with weight t(u, v); none out of fuel 0 |
| Refuel edges | 6 | (g, f)→(g, k) with weight r(g), only for g ∈ F |
| Algorithm and start | 8 | Dijkstra (justified by non-negative weights) from (s, k) |
| Answer | 5 | minimum over every copy (t, f); "unreachable" if all are ∞ |
| Running time | 9 | \|E'\| ≤ k(n + m); the Dijkstra bound on G'; log(kn) = O(log n); building cost included |

</details>

## Mock Midterm 3 (harder than the real thing)

**In plain words:** harder than the real exam on purpose. Q1 asks you to reason about intervals without a graph, Q2 brings in difference constraints and union-find, and Q3 needs a graph whose vertices are *pairs* of vertices.

### Mock 3, Q1 (25 points): reasoning with DFS

Undirected graph U3 (8 vertices, 8 edges):

```
    A ------- B ------- C        G
    |       /           |        |
    |    /              |        |
    | /                 |        |
    D ------- E ------- F        H
```

Edges: A–B, A–D, B–C, B–D, C–F, D–E, E–F, G–H.

DAG K3 (5 edges), used in part (c):

```
    p ---> q ---> r ---+
                       v
                       z
                       ^
    x ---> y ----------+
```

Edges: p→q, q→r, r→z, x→y, y→z.

- **(a)** (7 pts) Run DFSAll with clocks on U3 (alphabetical outer loop and alphabetical lists). Give pre and post for every vertex, the tree edges, every non-tree edge with its type, and the number of connected components.
- **(b)** (6 pts) A DFS of some *directed* graph produced r[1,10], x[2,9], y[3,4], z[5,8], w[6,7], q[11,12]. For each edge, say what type it would be, or "impossible": z→y, w→x, r→w, y→w, q→x, z→w. Which vertices are on the recursion stack at time 6?
- **(c)** (5 pts) How many topological orders does K3 have? Name one edge you could add, keeping it a DAG, so that exactly one topological order remains.
- **(d)** (3 pts) What does it cost to compute the indegree of every vertex with an adjacency matrix? With adjacency lists? Which representation is better for a sparse graph?
- **(e)** (4 pts) Explain why DFS on an undirected graph never produces a cross edge.

### Mock 3, Q2 (25 points): constraints, union-find, traps

Four events happen at unknown times x1, x2, x3, x4, subject to these rules:

| Rule | Meaning |
|---|---|
| R1 | event 2 is at least 2 after event 1: x2 ≥ x1 + 2 |
| R2 | event 3 is at most 5 after event 1: x3 ≤ x1 + 5 |
| R3 | event 3 is at least 1 after event 2: x3 ≥ x2 + 1 |
| R4 | event 4 is at most 1 after event 3: x4 ≤ x3 + 1 |
| R5 | event 4 is at least 3 after event 2: x4 ≥ x2 + 3 |

- **(a)** (9 pts) Rewrite each rule in the form x_j − x_i ≤ b and build the [constraint graph](04-shortest-paths.md#difference-constraints), listing every edge and its weight. Run BELLMAN-FORD from v0, relaxing v0's four edges first and then (v1,v3), (v2,v1), (v3,v2), (v3,v4), (v4,v2), and give d[] after each pass. State a feasible schedule and check it against every rule.
- **(b)** (4 pts) Add rule R6: event 4 is at most 4 after event 1. Show that no schedule exists by finding a negative cycle, and explain the contradiction in words.
- **(c)** (6 pts) Run union-find on the elements 1 to 8, using union by size and path compression as in [03's pseudocode](03-minimum-spanning-trees.md#union-find-disjoint-sets) (on a size tie, the second root goes under the first). Perform UNION(1,2), UNION(3,4), UNION(1,3), UNION(5,6), UNION(7,8), UNION(5,7), UNION(2,6). Draw the final forest. Then call FIND-SET(8): which parent pointers change?
- **(d)** (6 pts) True or false, with justification.
  1. If all edge weights are distinct, the shortest-path tree from s is unique.
  2. G is undirected and connected, and all its weights are positive except for one edge of weight −1. BELLMAN-FORD from any s, with each undirected edge replaced by two directed edges, returns FALSE.
  3. The heaviest edge of a connected weighted graph is never in an MST.

### Mock 3, Q3 (50 points): two robots, no collisions

A warehouse floor is a directed graph G = (V, E) with n vertices and m edges. Robot A starts at vertex a and must end at vertex a*. Robot B starts at b and must end at b* (with a ≠ b and a* ≠ b*). In each time step, exactly one robot moves along one outgoing edge of its current vertex while the other waits. The two robots must never be on the same vertex at the same time. Describe and analyze an algorithm that computes the minimum number of steps until A is at a* and B is at b* at the same time, or reports that this is impossible. Your algorithm should run in O(n(n + m)) time.

### Solutions to Mock 3

<details><summary>Solution: Q1</summary>

**(a)** In an undirected graph, every edge is seen from both ends. The edge back to your own parent is the tree edge seen again, so it is skipped, and each edge is classified the first time it is scanned.

| # | Event | Stack after |
|---|---|---|
| 1 | DFS(A): A.pre = 1 | A |
| 2 | A–B, B–C, C–F, F–E, E–D all tree (each of B, C, F first scans its parent and skips it); B.pre = 2, C.pre = 3, F.pre = 4, E.pre = 5, D.pre = 6 | A B C F E D |
| 3 | D scans A: on the stack and not D's parent, so **back**. D scans B: **back**. D scans E (parent). D.post = 7 | A B C F E |
| 4 | E scans F (parent). E.post = 8; F.post = 9; C.post = 10 | A B |
| 5 | B scans D: finished, and B–D is already classified. B.post = 11 | A |
| 6 | A scans D: already classified. A.post = 12 | (empty) |
| 7 | DFS(G): G.pre = 13; G–H tree, H.pre = 14; H.post = 15; G.post = 16 | (empty) |

| v | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| pre | 1 | 2 | 3 | 6 | 5 | 4 | 13 | 14 |
| post | 12 | 11 | 10 | 7 | 8 | 9 | 16 | 15 |

Tree edges: A–B, B–C, C–F, F–E, E–D, G–H. That is 6 = n − 2, one tree per component. Back edges: A–D and B–D. There are **2 components**, because DFSAll's outer loop started 2 searches (at A and at G).

**(b)**

| Edge | Reasoning | Type |
|---|---|---|
| z→y | y[3,4] ends before z[5,8] starts | cross |
| w→x | w[6,7] lies inside x[2,9], so x is an ancestor of w | back (so the graph has a cycle) |
| r→w | w lies inside r, but the tightest interval around w is z[5,8], so parent(w) = z | forward |
| y→w | y[3,4] ends before w[6,7] starts: u.post < v.pre | **impossible** |
| q→x | x[2,9] ends before q[11,12] starts | cross |
| z→w | z[5,8] is the tightest interval around w[6,7] | tree |

On the stack at time 6: the vertices whose intervals contain 6, which are **r, x, z, w**.

**(c)** z must come last, because it needs r and y, the last vertices of the two chains. The rest of the order interleaves the chain p, q, r with the chain x, y, which can be done in C(5, 2) = **10** ways ([counting topological sorts](02-graph-search.md#counting-topological-sorts)). Add **r→x** (or y→p): the chain p→q→r→x→y→z then passes through every vertex, so exactly 1 order remains, and the graph is still acyclic.

**(d)** Matrix: Θ(n²), since you add up every column. Lists: Θ(n + m), in one pass (for each u and each v in adj[u], do indeg[v]++). Lists are better for sparse graphs. When m = Θ(n²), both take Θ(n²).

**(e)** Suppose u–v were a cross edge, so v finished before u started. While v was active, it scanned every edge at v, including v–u. At that time u was still unmarked, because u starts only after v finishes. So DFS(v) would have called DFS(u), which makes u a descendant of v. That contradicts the assumption. So every non-tree edge joins a vertex to one of its ancestors, which makes it a back edge.

</details>

<details><summary>Solution: Q2</summary>

**(a)** For the constraint x_j − x_i ≤ b, the edge goes from v_i to v_j with weight b.

| Rule | ≤ form | Edge (weight) |
|---|---|---|
| R1: x2 ≥ x1 + 2 | x1 − x2 ≤ −2 | v2→v1 (−2) |
| R2: x3 ≤ x1 + 5 | x3 − x1 ≤ 5 | v1→v3 (5) |
| R3: x3 ≥ x2 + 1 | x2 − x3 ≤ −1 | v3→v2 (−1) |
| R4: x4 ≤ x3 + 1 | x4 − x3 ≤ 1 | v3→v4 (1) |
| R5: x4 ≥ x2 + 3 | x2 − x4 ≤ −3 | v4→v2 (−3) |
| source | | v0→v1, v0→v2, v0→v3, v0→v4 (0 each) |

```
    v1 ----5----> v3 ----1----> v4
    ^             |             |
    | -2          | -1          |
    |             v             |
    +------------ v2 <---(-3)---+
```

(The v0 edges are not drawn.) There are 5 vertices, so BELLMAN-FORD runs 4 passes, with d[v0] = 0 throughout:

| Pass | Tense edges relaxed | d[v1] | d[v2] | d[v3] | d[v4] |
|---|---|---|---|---|---|
| init | | ∞ | ∞ | ∞ | ∞ |
| 1 | v0's edges set all four to 0; (v2,v1): −2; (v3,v2): −1; (v4,v2): −1 > 0 − 3, so −3 | −2 | −3 | 0 | 0 |
| 2 | (v2,v1): −2 > −3 − 2, so −5 | −5 | −3 | 0 | 0 |
| 3, 4 | none | −5 | −3 | 0 | 0 |
| check | none tense, so **TRUE** | | | | |

Feasible: x = (−5, −3, 0, 0). Adding 5 to everything gives the nicer **(0, 2, 5, 5)**. Check, all five hold: R1 2 ≥ 0 + 2, R2 5 ≤ 0 + 5, R3 5 ≥ 2 + 1, R4 5 ≤ 5 + 1, R5 5 ≥ 2 + 3. R1, R2 and R5 hold with equality.

**(b)** R6 is x4 − x1 ≤ 4, which gives the edge v1→v4 (4). The cycle v1→v4→v2→v1 has weight 4 − 3 − 2 = **−1**, so BELLMAN-FORD returns FALSE and no schedule exists. In words: R1 and R5 force event 4 to be at least 2 + 3 = 5 after event 1, but R6 allows at most 4. Adding the three inequalities gives 0 ≤ −1.

**(c)**

| Operation | Roots found | Sizes | Result |
|---|---|---|---|
| UNION(1,2) | 1, 2 | 1 vs 1 (tie) | 2 under 1 |
| UNION(3,4) | 3, 4 | tie | 4 under 3 |
| UNION(1,3) | 1, 3 | 2 vs 2 (tie) | 3 under 1 |
| UNION(5,6) | 5, 6 | tie | 6 under 5 |
| UNION(7,8) | 7, 8 | tie | 8 under 7 |
| UNION(5,7) | 5, 7 | 2 vs 2 (tie) | 7 under 5 |
| UNION(2,6) | FIND(2) = 1, FIND(6) = 5 | 4 vs 4 (tie) | 5 under 1 |

```
          1
        / | \
       2  3  5
          |  | \
          4  6  7
                |
                8
```

Path compression changed nothing during the unions, because every FIND started at a root or at a child of a root. The height is 3 = log₂ 8, which is the union-by-size bound. FIND-SET(8) follows 8 → 7 → 5 → 1, and path compression then sets **8.parent = 1 and 7.parent = 1**. (5.parent is already 1.)

**(d)**
1. **False.** Take s→a 1, a→t 4, s→b 2, b→t 3. The weights are distinct, but s→a→t and s→b→t both weigh 5, so there are two shortest-path trees. (Distinct weights do make the *MST* unique. Do not mix the two up.)
2. **True.** The edge {u, v} of weight −1 becomes u→v and v→u, a cycle of weight −2. G is connected, so this cycle is reachable from every s, and BELLMAN-FORD returns FALSE whenever a negative cycle is reachable ([negative edges](04-shortest-paths.md#negative-edges-and-negative-cycles)).
3. **False.** If the heaviest edge is a bridge, for example the only edge to a degree-1 vertex, every spanning tree contains it. The true statement is the [cycle property](03-minimum-spanning-trees.md#why-greedy-works-cut-and-cycle): an edge that is strictly heaviest on some cycle is in no MST.

</details>

<details><summary>Solution: Q3</summary>

**Idea in plain words:** neither robot's position alone tells you which moves are legal next, because each robot blocks the other. So the state is the *pair* of positions. Each vertex of G' is a snapshot of the whole warehouse (a configuration graph), and each edge is one robot's move.

1. **Construction.**
   - V' = {(x, y) ∈ V × V : x ≠ y}. The vertex (x, y) means "A is at x, B is at y". Collision states are simply left out. |V'| = n(n − 1) ≤ n².
   - E' (unweighted): for every (x, y) ∈ V', add the A-moves (x, y) → (x', y) for every edge x→x' ∈ E with x' ≠ y, and the B-moves (x, y) → (x, y') for every edge y→y' ∈ E with y' ≠ x.
   - Size: (x, y) has at most outdeg(x) + outdeg(y) out-edges, so |E'| ≤ Σ_x Σ_y (outdeg(x) + outdeg(y)) = n·m + n·m = 2nm.
2. **Algorithm.** Every move is one step, so run **BFS** on G' from **(a, b)**.
3. **Answer.** dist[(a*, b*)]. This is a single target, because both robots must be in place at the same moment. If it is ∞, report that it is impossible. Follow the parent pointers to list the moves.
4. **Correctness.** Sequences of legal moves correspond exactly to walks in G' from (a, b), one edge per step. Collision states are not vertices of G', so no walk ever passes through one.
5. **Running time.** Build G' by scanning adj[x] and adj[y] for each of the at most n² pairs: O(n² + nm). BFS takes O(|V'| + |E'|) = O(n² + 2nm). The total is **O(n² + nm) = O(n(n + m))**. You can also generate the neighbours of (x, y) on the fly, with the same bound.

**Check on a corridor with a side pocket.** The edges 1↔2, 2↔3, 2↔4 each go both ways. A goes from 1 to 3, and B goes from 3 to 1.

```
    1 ---- 2 ---- 3
           |
           4
```

| dist | States (A, B) discovered by BFS on G' |
|---|---|
| 0 | (1,3) |
| 1 | (2,3), (1,2) |
| 2 | (4,3), (1,4) |
| 3 | (4,2), (2,4) |
| 4 | (4,1), (3,4) |
| 5 | (2,1), (3,2) |
| 6 | **(3,1)**, the target |

The answer is **6**: (1,3)→(2,3)→(4,3)→(4,2)→(4,1)→(2,1)→(3,1). A ducks into pocket 4, B walks past to 1, then A comes out and goes to 3. Two separate BFSs would give 2 + 2 = 4, but the robots would collide at 2.

**Rubric (50 points)**

| Piece | Points | Earns credit when |
|---|---|---|
| State | 8 | both positions; recognises that one position alone is not enough |
| V' | 8 | pairs with x ≠ y, with the meaning stated, \|V'\| ≤ n² |
| E' | 10 | exactly one robot moves; the destination is not occupied; both A-moves and B-moves given |
| Algorithm, start, target | 8 | BFS from (a, b); answer dist[(a*, b*)]; "impossible" if ∞ |
| Correctness | 4 | move sequences correspond to walks in G'; collisions excluded |
| Size of E' | 6 | outdeg(x) + outdeg(y) per state, summing to ≤ 2nm |
| Running time | 6 | O(n² + nm) = O(n(n + m)), building cost included |

> **Common mistake:** Running two separate BFSs and adding the results ignores the interaction between the robots, and it gives 4 on the corridor above. Expect at most about 10/50 for that. A state that also records "whose turn it is" is unnecessary, but it is not wrong.

</details>

## Q3 techniques at a glance

| Mock | Q3 problem | Technique | Algorithm on G' | Time |
|---|---|---|---|---|
| 1 | nearest exit from every room | reverse every edge + super-source (multi-source BFS) | BFS | O(n + m) |
| 2 | fastest drive with a k-unit tank | resource-state layers V × {0, …, k}, with a counter that resets, weighted | Dijkstra | O(k(n + m) log n) |
| 3 | two robots that must not collide | product (configuration) graph on pairs V × V | BFS | O(n(n + m)) |

The other Q3 techniques you should be able to write from memory are the colour-phase layers of the French Flag Walk, colour bits with a sentinel, parity and mod-k counters, reweighting, and extra BFS bookkeeping. All of them are in [graph reductions](05-graph-reductions.md#catalogue-of-reusable-tricks).
