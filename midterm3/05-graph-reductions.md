# Graph Reductions: Solving a Problem by Building a New Graph G'

**What this file covers:** the Q3 skill (half the exam): turn a word problem into a graph G', run a standard algorithm on it, and give the running time in the original n and m. The five-step recipe, three worked problems in the style of the PrairieLearn GPS sets, a catalogue of reusable tricks, the answer template, where points are lost, and five practice problems.

**Contents:** [What a reduction is](#what-a-graph-reduction-is) · [Five-step recipe](#the-five-step-recipe) · [Number maze](#worked-problem-1-number-maze) · [French Flag Walk](#worked-problem-2-french-flag-walk) · [Three colours](#worked-problem-3-shortest-path-through-all-three-colours) · [Catalogue of tricks](#catalogue-of-reusable-tricks) · [Answer template](#full-credit-answer-template) · [How students lose points](#how-students-lose-points) · [Practice problems](#practice-problems) · [Check yourself](#check-yourself)

## What a graph reduction is

**In plain words:** you do not invent a new algorithm. You build a graph whose vertices and edges encode the problem, so that the answer becomes "run BFS (or DFS, Dijkstra, ...) on this graph, from this vertex, and read off this value". All the creativity goes into the graph. The algorithm comes off the shelf.

The course's rules for writing a reduction (slide "Graph Reductions for Homework & Exams", week 11 graph-searching deck):

- "If you are using a standard graph algorithm, give the graph construction method and say how you are running the algorithm (e.g. starting at what node, etc.). You do NOT need to write out all pseudocode."
- "Sometimes you aren't given a graph, you need to construct one."
- "Sometimes you will make a new graph with extra information, to answer a question about the original graph."
- "If you are using a modification of a standard graph algorithm, you can state how you are modifying it (e.g. 'Use a DFS, but also keep track of &lt;some information&gt; about each node'), or just write all pseudocode."

Those bullets describe three kinds of reduction:

| Kind | What you do | Course example |
|---|---|---|
| Build a graph from an input that is not a graph | vertices = positions/pixels/squares, edges = legal moves | [flood fill](02-graph-search.md#flood-fill-a-first-graph-reduction); number maze below |
| Build a new graph G' that carries extra information | vertex of G' = (vertex of G, extra state) | French Flag Walk; multi-colour shortest path |
| Keep the graph, change the algorithm's bookkeeping | extra arrays updated as the search runs | HW4 Q2: count shortest paths with `count[]` ([HW4 BFS modifications](02-graph-search.md#hw4-bfs-modifications)) |

## The five-step recipe

**In plain words:** imagine walking through the graph with a notebook. Ask what you must write in the notebook to know (a) which moves are legal next and (b) whether you are finished. Your current vertex plus one possible notebook page makes one vertex of G'.

The steps match the five-part PrairieLearn GPS problems (GPS5.1-5.5 "Maze Graph Construction", GPS5.6-5.10 "French Flag Walk").

| Step | GPS part | Question to ask | What you write |
|---|---|---|---|
| 1 | Information to Track | What must I remember as I walk, besides where I am? | "the vertex I am at, and ..." |
| 2 | Vertex Construction | One vertex per (position, memory) combination | V' = V × S, its meaning, and \|V'\| |
| 3 | Graph Creation | Which moves are legal, and how does each move change the memory? | one rule per kind of move, weights if any, \|E'\| |
| 4 | Solve the Problem | Which standard algorithm, started from which vertex of G', and which vertices of G' count as "done"? | "Run BFS on G' from (s, 0); answer = min over i of dist[(t, i)]" |
| 5 | Runtime Analysis | Cost of building G' plus cost of the algorithm on G', in the original n and m | "O(n + m)" |

Rules of thumb for each step:

1. **Information to track.** Keep it a small finite set: a counter 0..k, a remainder mod 3, one bit per colour, a "coupon used?" flag. If you are tempted to remember the whole set of visited vertices, stop. That is 2^n states, which is exponential.
2. **Vertices.** If the memory takes |S| values, then |V'| = |S| · n. Always write what a vertex *means*, for example "(v, i) = I am at v and have used i red edges". The grader checks your edges against that sentence.
3. **Edges.** For each edge u→v of G and each memory value x, add (u, x) → (v, x') when the move is legal, where x' is the updated memory. Each original edge gives at most |S| new edges, so |E'| ≤ |S| · m. Cover every case: green vertices, a red edge when the counter is already k (then there is no edge, so say so), sentinel edges.
4. **Algorithm.** Choose it by looking at G' (see below). Name the start vertex *in G'* and the full set of target vertices. The target is often several vertices (t, i).
5. **Running time.** Put |V'| and |E'| into the algorithm's bound, add the O(|V'| + |E'|) cost of building G', then simplify to n and m. Constants such as 3 or 8 disappear. A parameter such as k stays.

**Choosing the algorithm for G'.** Apply the [shortest-path decision rule](04-shortest-paths.md#which-algorithm-do-i-use) to G'. Two extra cases: if you only need "which vertices can be reached?", any whatever-first search (BFS or DFS) will do; for a cheapest spanning tree of an undirected G', use [Kruskal or Prim](03-minimum-spanning-trees.md#running-times-kruskal-vs-prim).

> **Exam tip:** If |V'| = c · n for a constant c, then log |V'| = log c + log n = O(log n). So Dijkstra on a two-layer graph is still O((n + m) log n).

## Worked problem 1: Number maze

**In plain words:** sometimes nobody hands you a graph. Each position of the puzzle becomes a vertex, and each legal move becomes an edge.

PrairieLearn GPS5.1-5.5 ("Maze Graph Construction") walks through the five steps on a maze. The text of that maze is not in these notes, so this section uses Erickson's number maze, which exercises exactly the same five steps.

**Problem.** A number maze is an n × n grid of positive integers. A token starts in the top-left square, and the goal is to move it to the bottom-right square. On each turn you move the token up, down, left or right by *exactly* the number written on its current square, and you may never move it off the board. Describe and analyze an algorithm that returns the minimum number of moves, or reports that the maze has no solution.

**Step 1: Information to track.** Only the token's square (i, j). The number on that square determines every legal move, so nothing else matters.

**Step 2: Vertices.** V' = {(i, j) : 1 ≤ i, j ≤ n}, one vertex per square, so |V'| = n².

**Step 3: Edges.** Let k = M[i, j] be the number on square (i, j). Add the directed edges (i, j) → (i − k, j), (i + k, j), (i, j − k), (i, j + k), keeping only those that stay on the board. The edges are directed because the destination square usually has a different number, so the reverse move is usually not legal. Each vertex has at most 4 out-edges, so |E'| ≤ 4n².

**Step 4: Solve.** Every move costs one turn, so G' is unweighted. Run BFS from (1, 1). If (n, n) is reached, return dist[(n, n)] and follow the parent pointers back to list the moves. Otherwise report "no solution".

**Step 5: Runtime.** Building G' takes O(1) per square, so O(n²). BFS takes O(|V'| + |E'|) = O(n² + 4n²) = O(n²). The total is O(n²), which is linear in the size of the input grid.

> **Common mistake:** Here n is the side length of the grid, not the number of vertices. Write "G' has n² vertices and at most 4n² edges, so BFS takes O(n²)". Writing "O(n + m)" without saying what n and m mean loses points.

**Tiny example** (`*` marks the goal; its number does not matter):

```
        col 1   col 2   col 3
       +-------+-------+-------+
row 1  |   1   |   2   |   1   |
       +-------+-------+-------+
row 2  |   1   |   1   |   2   |
       +-------+-------+-------+
row 3  |   2   |   1   |   *   |
       +-------+-------+-------+
```

The edges of G' (moves off the board are dropped). There are 18 edges in total:

| Square | Number | Out-edges |
|---|---|---|
| (1,1) | 1 | (2,1), (1,2) |
| (1,2) | 2 | (3,2) |
| (1,3) | 1 | (2,3), (1,2) |
| (2,1) | 1 | (1,1), (3,1), (2,2) |
| (2,2) | 1 | (1,2), (3,2), (2,1), (2,3) |
| (2,3) | 2 | (2,1) |
| (3,1) | 2 | (1,1), (3,3) |
| (3,2) | 1 | (2,2), (3,1), (3,3) |
| (3,3) | * | none (goal) |

BFS from (1,1), scanning neighbours in the order up, down, left, right:

| Step | Dequeue | Newly discovered (dist) | Queue after |
|---|---|---|---|
| 0 | none | (1,1): 0 | (1,1) |
| 1 | (1,1) | (2,1): 1, (1,2): 1 | (2,1), (1,2) |
| 2 | (2,1) | (3,1): 2, (2,2): 2 [(1,1) already marked] | (1,2), (3,1), (2,2) |
| 3 | (1,2) | (3,2): 2 | (3,1), (2,2), (3,2) |
| 4 | (3,1) | (3,3): 3, the goal | (2,2), (3,2), (3,3) |

Answer: **3 moves**. Following the parent pointers gives (3,3) ← (3,1) ← (2,1) ← (1,1): down 1, down 1, right 2. A second 3-move solution also exists: right 1, down 2, right 1. Square (1,3) is never reached because no square can jump onto it.

## Worked problem 2: French Flag Walk

**In plain words:** a vertex of G is not enough information when the rules depend on how far along the walk you are. You make copies of every vertex, one for each "phase" you could be in.

This is PrairieLearn GPS5.6-5.11. The statement below is Erickson's version. The PrairieLearn wording may differ slightly (for example, it may ask for a shortest such walk to a target t), but the construction is the same.

**Problem.** You are given a directed graph G = (V, E) in which every edge is red, white or blue, and a start vertex s. A walk is a *French flag walk* if its edge colours go red, white, blue, red, white, blue, and so on. More formally, the edge taken at step i (counting from 0) is red if i mod 3 = 0, white if i mod 3 = 1, and blue if i mod 3 = 2. Find all vertices reachable from s by a French flag walk.

**Step 1: Information to track.** Where I am, and which colour I must use next. That colour is the number of edges taken so far, mod 3. Two walks that reach the same vertex at different points of the colour cycle have different futures, so they must end at different vertices of G'.

**Step 2: Vertices.** V' = V × {0, 1, 2}, where (v, i) means "I am at v and the next edge must have colour i" (0 = red, 1 = white, 2 = blue). |V'| = 3n.

**Step 3: Edges.** For each edge u→v in E:

- if u→v is red: (u, 0) → (v, 1)
- if u→v is white: (u, 1) → (v, 2)
- if u→v is blue: (u, 2) → (v, 0)

Each edge of G produces exactly one edge of G', so |E'| = m. Picture G' as three layers: red edges go from layer 0 to layer 1, white edges from layer 1 to layer 2, and blue edges from layer 2 back to layer 0.

**Step 4: Solve.** Run whatever-first search (BFS or DFS) in G' from (s, 0). A vertex v of G is reachable by a French flag walk exactly when **at least one** of (v, 0), (v, 1), (v, 2) is marked, so output {v : (v, i) is marked for some i}. If the question instead asks for a shortest French flag walk from s to t, use BFS and output min over i of dist[(t, i)].

**Why it is correct.** A French flag walk s → ... → v of length k in G gives the walk (s, 0) → ... → (v, k mod 3) in G', because the layer counts the edges mod 3. In the other direction, dropping the second coordinate from any walk in G' that starts at (s, 0) gives a French flag walk in G.

**Step 5: Runtime.** Building G' takes one pass over the adjacency lists: O(n + m). Whatever-first search takes O(|V'| + |E'|) = O(3n + m). Collecting the answer takes O(3n). The total is **O(n + m)**.

**Tiny example.** G has 5 vertices:

```
   d <--W-- s --R--> a --W--> b
                     | ^      |
                   R | |      |
                     v +---B--+
                     c
```

Edges of G: s→a red, a→b white, b→a blue, a→c red, s→d white.

A plain search in G from s would report a, b, c and d. That is wrong. d needs a white first edge, and c can be reached only after going once around the cycle a → b → a.

G' has 15 vertices and 5 edges. Only the vertices that touch an edge are drawn:

```
layer 0 (next: red)     (s,0)                (a,0)
                          |                  ^   |
                          v                  |   v
layer 1 (next: white)   (a,1)                | (c,1)          (s,1)
                          |                  |                  |
                          v                  |                  v
layer 2 (next: blue)    (b,2) ---------------+                (d,2)
```

Edges of G': (s,0)→(a,1) [s→a red], (a,1)→(b,2) [a→b white], (b,2)→(a,0) [b→a blue], (a,0)→(c,1) [a→c red], (s,1)→(d,2) [s→d white].

BFS from (s, 0):

| Step | Dequeue | Newly discovered (dist) | Queue after |
|---|---|---|---|
| 0 | none | (s,0): 0 | (s,0) |
| 1 | (s,0) | (a,1): 1 | (a,1) |
| 2 | (a,1) | (b,2): 2 | (b,2) |
| 3 | (b,2) | (a,0): 3 | (a,0) |
| 4 | (a,0) | (c,1): 4 | (c,1) |
| 5 | (c,1) | none (c has no out-edges) | empty |

The marked vertices are (s,0), (a,1), (b,2), (a,0) and (c,1), so the answer is **{s, a, b, c}** (s counts by the empty walk). d is not reachable: its only incoming edge in G' starts at (s,1), which is never reached. Vertex a is marked twice, as (a,1) and as (a,0). That is exactly why a plain search in G fails: it marks a once, at a moment when the next colour must be white, and then never uses a→c (red).

**Model exam answer** (about the length to write on paper):

```
Build G' = (V', E') with V' = V x {0,1,2}; (v,i) means "at v, the next edge
must have colour i" (0 = red, 1 = white, 2 = blue).
For every edge u->v of G: if red, add (u,0)->(v,1); if white, add (u,1)->(v,2);
if blue, add (u,2)->(v,0).  So |V'| = 3n and |E'| = m.
Run whatever-first search (e.g. BFS) on G' starting at (s,0).
Return every v such that (v,0), (v,1) or (v,2) is marked.
Correct because walks in G' from (s,0) are exactly the French flag walks from s
in G (the second coordinate counts edges mod 3).
Time: build G' O(n + m); search O(|V'| + |E'|) = O(3n + m); total O(n + m).
```

## Worked problem 3: Shortest path through all three colours

**In plain words:** you remember which colours you have already seen (one bit per colour), and you add a fake start vertex so that one BFS tries every possible starting vertex at once.

This is PrairieLearn GPS6.3, "Multiple Vertex Color".

**Problem (verbatim).** "Suppose you are given a directed graph G = (V, E), each of whose vertices is either red, green, or blue. Edges in G do not have weights, and G is not necessarily a dag. Describe and analyze an algorithm to find a shortest path in G that contains at least one vertex of each color. (In particular, your algorithm must choose the best start and end vertices for the path.)"

**Step 1: Information to track.** Where I am, and which colours I have seen so far: one yes/no bit per colour, so 2³ = 8 possibilities. The order in which the colours were seen does not matter. The second difficulty is that no start vertex is given. The fix is a sentinel start s with an edge to every vertex (a super-source).

**Step 2: Vertices (the course's definition).** V' = (V ∪ {s}) × R × B × G, where R = B = G = {0, 1}. The vertex (v, r, b, g) means "I am at v; r = 1 iff I have seen a red vertex, b = 1 iff I have seen a blue one, g = 1 iff I have seen a green one". In this formula G is the set {0, 1} of green flags, not the graph. |V'| = 8(n + 1).

**Step 3: Edges (the accepted PrairieLearn answers).** PrairieLearn asked for the rules in a simplified two-colour version, V' = (V ∪ {s}) × R × B. All four of these answers were marked 100%:

| Rule | When | Edge of G' |
|---|---|---|
| sentinel to a red vertex | v is red | (s,0,0) → (v,1,0) |
| sentinel to a blue vertex | v is blue | (s,0,0) → (v,0,1) |
| move to a red vertex | u→v ∈ E, v red | (u,r,b) → (v,1,b) |
| move to a blue vertex | u→v ∈ E, v blue | (u,r,b) → (v,r,1) |

The letters r and b mean "for both values 0 and 1", so each rule stands for several edges. PrairieLearn noted that "the edge definitions for green vertices should be written as well in a real solution". The full three-colour edge set is:

- for every v ∈ V: (s,0,0,0) → (v, [v red], [v blue], [v green]), where [·] is 1 if the statement is true and 0 otherwise;
- for every u→v ∈ E and every r, b, g ∈ {0,1}: (u,r,b,g) → (v,1,b,g) if v is red, (v,r,1,g) if v is blue, and (v,r,b,1) if v is green.

That gives |E'| = n (sentinel edges) + 8m (eight copies of each edge) = O(n + m).

**Step 4: Solve.** Start at (s,0,0,0). The targets are every (v,1,1,1) with v ∈ V, so there are n possible targets and you take the closest. G' is unweighted, so run BFS on G' from (s,0,0,0) and let d* = min over v of dist[(v,1,1,1)]. If d* = ∞, no such path exists. Otherwise follow the parent pointers from the best (v,1,1,1) back to (s,0,0,0) and drop s and the bits. What remains is the path in G. It has d* vertices and **d* − 1 edges**, because the first edge in G' is a sentinel edge, not an edge of G.

**Step 5: Runtime.** Building G' takes O(n + m). BFS takes O(|V'| + |E'|) = O(8(n + 1) + n + 8m) = O(n + m). Taking the minimum over n targets takes O(n). The total is **O(n + m)**. Without the sentinel you would need one BFS per start vertex, which costs O(n(n + m)).

(With three colours, a shortest such walk never repeats a vertex. If it visited some v twice, cut it at the two visits. At least one of the three shorter walks you get, by dropping everything up to and including the first visit, the loop between the two visits, or everything from the second visit on, still contains all three colours (each of these keeps one copy of v, and v's own colour is one of the three). So BFS really returns a path. The course solution does not ask you to prove this.)

**Tiny example (the graph on the PrairieLearn page).** R1 and R2 are red and B is blue. s is the sentinel, so its edges to every vertex are part of the construction.

```
          s             (sentinel: an edge to every vertex)
        / |  \
       v  |   \
     R1   |    |
       \  v    |
        > R2   |
            \  v
             > B
```

Edges: s→R1, s→R2, s→B, R1→R2, R2→B.

Simplified G' (two bits, as on PrairieLearn). Only the part reachable from (s,0,0) is drawn:

```
                  (s,0,0)
                /    |     \
               v     |      \
          (R1,1,0)   |       v
            |        v     (B,0,1)
            +---> (R2,1,0)
                     |
                     v
                  (B,1,1)     <- target: red and blue both seen
```

Reachable edges: (s,0,0)→(R1,1,0), (s,0,0)→(R2,1,0), (s,0,0)→(B,0,1), (R1,1,0)→(R2,1,0), (R2,1,0)→(B,1,1). The rules also generate edges that cannot be reached from (s,0,0): (R1,0,0)→(R2,1,0), (R1,0,1)→(R2,1,1), (R1,1,1)→(R2,1,1), (R2,0,0)→(B,0,1), (R2,0,1)→(B,0,1), (R2,1,1)→(B,1,1). The picture PrairieLearn generated also shows states such as (s,1,0), because its generator treated s like an ordinary vertex. BFS from (s,0,0) never reaches those states, so they do not matter.

| Step | Dequeue | Newly discovered (dist) | Queue after |
|---|---|---|---|
| 0 | none | (s,0,0): 0 | (s,0,0) |
| 1 | (s,0,0) | (R1,1,0): 1, (R2,1,0): 1, (B,0,1): 1 | (R1,1,0), (R2,1,0), (B,0,1) |
| 2 | (R1,1,0) | none [(R2,1,0) already discovered] | (R2,1,0), (B,0,1) |
| 3 | (R2,1,0) | (B,1,1): 2 | (B,0,1), (B,1,1) |
| 4 | (B,0,1) | none (B has no out-edges) | (B,1,1) |
| 5 | (B,1,1) | none | empty |

d* = dist[(B,1,1)] = 2. The parent pointers are (B,1,1) ← (R2,1,0) ← (s,0,0). Dropping s leaves the path **R2 → B**: 2 vertices and 2 − 1 = 1 edge. This is correct, because R2 is red, B is blue, and no single vertex has both colours.

## Catalogue of reusable tricks

**In plain words:** almost every Q3 is one of these moves, or two of them combined.

| Trick | Clue in the problem | Construction | Size of the new graph |
|---|---|---|---|
| State (layered) graph | "at most k ...", "length mod 3", "at least one of each colour", "colours alternate" | V' = V × S; edges (u, x) → (v, x') | \|S\|·n vertices, at most \|S\|·m edges |
| Reverse the edges | "from every vertex to t", "which vertices can reach t" | G^R: each u→v becomes v→u; search from t | n, m |
| Super-source | "choose the best start", "starting from any of these" | new vertex s* with an edge to every allowed start (weight 0 if weighted) | n + 1, m + n |
| Several targets / super-sink | target has copies (t,0), (t,1), ...; "reach any exit" | min over the copies, or new t* with an edge from each copy | n + 1, m + n |
| Reweighting | "as few red edges as possible" | new weights that encode the quantity to minimise | n, m |
| Extra bookkeeping in BFS/DFS | "count the shortest paths", "recolour as you go" | same graph, extra arrays updated in O(1) per edge | n, m |
| Graph from a non-graph input | grids, mazes, pixels, puzzles | vertices = positions/configurations, edges = legal moves | depends, so state it |

**State graphs.** Worked problems 2 and 3 and all the practice problems use them. G' is guaranteed to be a DAG when every edge increases some counter (for example a time step), and then DAG-SHORTEST-PATHS applies. Otherwise G' can have cycles, which BFS, DFS and Dijkstra handle without trouble.

**Reversing edges (HW4 Q1(b)).** Paths v → ... → s in G are exactly paths s → ... → v in G^R, so one search from s in G^R answers "can every vertex reach s?" (built and traced in [HW4 1(b)](02-graph-search.md#hw4-bfs-modifications)). The same idea gives the shortest path from every vertex to t with one search from t in G^R instead of n separate searches.

**Super-source.** Worked problem 3 uses one, and so does the difference-constraints construction (vertex v_0 with weight-0 edges to every v_i, see [difference constraints](04-shortest-paths.md#difference-constraints)). With BFS a sentinel adds 1 to every distance, so subtract it. With Dijkstra, use weight-0 sentinel edges and nothing changes. Equivalently, you can run a multi-source search: put every source in the queue at distance 0.

**Several targets.** After one search, the answer is the minimum over all copies of the target. Alternatively, add a super-sink t* with an edge (t, i) → t* from every copy (weight 0 for Dijkstra; for BFS, subtract 1).

**Reweighting (HW4 Q3).** For a spanning tree with fewest red edges: red = 2, blue = 1, then any MST algorithm ([why it works](03-minimum-spanning-trees.md#hw4-fewest-red-edges-reweighting-trick)). For *paths*, use red = 1 and blue = 0 with Dijkstra instead. Paths have different numbers of edges, so the 2/1 weights would also count the blue edges.

**Extra bookkeeping (HW4 Q2, flood fill).** Same graph, extra arrays updated in O(1) per scanned edge: [counting shortest paths](02-graph-search.md#hw4-bfs-modifications) and [flood fill](02-graph-search.md#flood-fill-a-first-graph-reduction). Describe the change in one sentence, as the slide suggests: "Use a DFS, but also keep track of &lt;some information&gt; about each node".

**Small conversions** worth one line on the exam:

- An undirected edge becomes two directed edges.
- A cost c(v) on vertex v becomes the weight c(v) on every edge entering v.
- You do not have to store G' explicitly. The search can generate the neighbours of (v, x) on the fly from adj[v], and the time bound is the same.

## Full-credit answer template

**In plain words:** even though Q3 is a single part, write your answer in these five labelled pieces. A grader can then give partial credit for every piece you got right.

```
1. Construction.  Build G' = (V', E') from the adjacency lists of G.
   V' = ...                   a vertex (v, x) means: "I am at v and ..."
   E' = for every edge u->v of G and every x:  (u, x) -> (v, x')  if ...
        [weights: ...]        [sentinel / reversed edges, if used]
   |V'| = ... = O(...)        |E'| = ... = O(...)

2. Algorithm.  Run <WFS | BFS | Dijkstra | DAG-SP | Bellman-Ford> on G'
   starting from <start vertex of G'>, because <one phrase, e.g.
   "G' is unweighted" or "all weights in G' are >= 0">.

3. Answer.  <min over the target copies (t, x) of dist[(t, x)]>, or
   <every v with some (v, x) marked>.  If no target is reached, report that
   no valid walk exists.  To output the walk, follow the parent pointers
   back and drop the extra coordinates.

4. Correctness (1-2 sentences).  Walks in G' from <start> to <targets>
   correspond to valid walks in G, with the same length/weight.

5. Running time.  Build G': O(|V'| + |E'|).  <Algorithm> on G': O(...).
   Substitute |V'| and |E'|:  total O(... in n and m ...).
```

> **Exam tip:** Assume the input is given as adjacency lists (the HW4 convention) and say that you build G' from them: "you must compute the adjacency lists of G' using the adjacency lists of G". That one sentence covers the construction cost.

## How students lose points

**In plain words:** most lost points come from leaving out a detail that you knew but did not write down.

1. **Not bounding |V'| and |E'|.** "BFS runs in O(|V'| + |E'|)" is unfinished until you write |V'| = 3n and |E'| = m.
2. **Not saying where the search starts.** "Run BFS on G'" from where? Write (s, 0), not "s". Vertex s is not even a vertex of G'.
3. **Giving the running time only in G' sizes.** The final bound must use the original n and m, plus any parameter such as k.
4. **Not handling multiple targets.** The original target t has several copies (t, 0), (t, 1), (t, 2). Take the minimum over them (or "any copy is marked" for reachability). Use a single copy only when the problem forces it, as in "length divisible by 3", where only (t, 0) counts.
5. **Using the wrong algorithm for the weights.** BFS on a weighted G' is wrong, and so is Dijkstra with negative edges.
6. **Missing a case in E'.** Common gaps: forgetting green vertices (PrairieLearn warned about this), the red edge when the counter is already at k (say "no edge"), or the sentinel edges.
7. **Using exponential state.** A vertex like (v, set of visited vertices) gives n · 2^n vertices.
8. **Ignoring the cost of building G'.** Building G' takes O(|V'| + |E'|). Say so.
9. **Off-by-one errors with sentinels.** A BFS sentinel adds one edge. Subtract it.
10. **Confusing walk and path.** If a valid answer may revisit a vertex of G (French flag, length mod 3), say "walk". G' handles repeated vertices of G automatically, because the repeats are different vertices of G'.

## Practice problems

**In plain words:** the same family of problems, with the solution hidden. Try each one with the five-step recipe before you open the answer.

**P1. At most k red edges.** Every edge of a directed graph G is red or blue. Given vertices s and t and an integer k ≥ 0, find the fewest edges in an s-to-t walk that uses at most k red edges.

<details><summary>Answer</summary>

- **Track:** the current vertex and the number of red edges used so far (0..k).
- **V'** = V × {0, 1, ..., k}, where (v, j) means "at v, having used j red edges". |V'| = (k + 1)n.
- **E'**: for a blue edge u→v, add (u, j) → (v, j) for every 0 ≤ j ≤ k. For a red edge u→v, add (u, j) → (v, j + 1) for every 0 ≤ j < k. From (u, k) a red edge gives no edge. |E'| ≤ (k + 1)m.
- **Solve:** G' is unweighted, so run BFS from (s, 0). The answer is min over 0 ≤ j ≤ k of dist[(t, j)], which is k + 1 targets. If all of them are ∞, no such walk exists.
- **Time:** O(|V'| + |E'|) = O((k + 1)(n + m)) for building G' and for BFS. k stays in the bound.
- Note: a shortest such walk never repeats a vertex, because cutting out a loop removes edges and never adds red ones. So the answer is a real path.

</details>

**P2. Length divisible by 3.** Given a directed graph G and vertices s ≠ t, find the fewest edges in a walk from s to t whose number of edges is a multiple of 3.

<details><summary>Answer</summary>

- **Track:** the current vertex and (edges taken so far) mod 3.
- **V'** = V × {0, 1, 2}, |V'| = 3n.
- **E'**: for every u→v in E and every i ∈ {0, 1, 2}, add (u, i) → (v, (i + 1) mod 3). |E'| = 3m.
- **Solve:** BFS from (s, 0). The target is (t, 0) only, because that is the only copy whose length is divisible by 3. Answer dist[(t, 0)], or "none" if it is ∞.
- **Time:** O(3n + 3m) = O(n + m).
- Check: if G has only s→t and t→s, plain BFS gives 1, but the answer is 3 (s→t→s→t). BFS in G' reaches (t,1) at distance 1, (s,2) at 2 and (t,0) at 3. This is a *walk*, since it repeats vertices.

</details>

**P3. One free edge.** G is directed with edge weights w ≥ 0. You have one coupon that makes a single edge cost 0. Find the cheapest s-to-t walk if you may use the coupon on at most one edge.

<details><summary>Answer</summary>

- **Track:** the current vertex and whether the coupon has been used (0/1).
- **V'** = V × {0, 1}, |V'| = 2n.
- **E'**: for every u→v with weight w(u, v), add (u, 0) → (v, 0) with weight w(u, v), (u, 1) → (v, 1) with weight w(u, v), and (u, 0) → (v, 1) with weight 0 (this edge uses the coupon). |E'| = 3m.
- **Solve:** all weights are ≥ 0, so run Dijkstra from (s, 0). Answer min(d[(t, 0)], d[(t, 1)]). Since the weights are non-negative, using the coupon never hurts, so for s ≠ t this equals d[(t, 1)]. Taking the minimum is still the safe thing to write.
- **Time:** Dijkstra with a binary heap takes O((|V'| + |E'|) log |V'|) = O((2n + 3m) log 2n) = O((n + m) log n).
- Alternative without layers: run Dijkstra from s in G (giving d_s) and from t in G^R (giving d_t). The answer is the minimum of d_s(t) and, over all edges u→v, d_s(u) + d_t(v). Same time bound.

</details>

**P4. Alternating colours.** Every edge of a directed graph G is red or blue. Find the fewest edges in an s-to-t walk whose consecutive edges always have different colours. The first edge may be either colour.

<details><summary>Answer</summary>

- **Track:** the current vertex and the colour of the last edge used.
- **V'** = (V × {red, blue}) ∪ {s*}, where (v, c) means "at v, and the last edge was colour c". |V'| = 2n + 1.
- **E'**: for a red edge u→v, add (u, blue) → (v, red). For a blue edge u→v, add (u, red) → (v, blue). Super-source: s* → (s, red) and s* → (s, blue), which allows either colour first. |E'| = m + 2, since each edge appears exactly once.
- **Solve:** BFS from s*. The answer is min(dist[(t, red)], dist[(t, blue)]) − 1, where the −1 removes the sentinel edge. Instead of the sentinel, you can start BFS with both (s, red) and (s, blue) in the queue at distance 0.
- **Time:** O(n + m).

</details>

**P5. Through a gold vertex.** G is directed with weights w ≥ 0, and some vertices are gold (a set S ⊆ V). Find the cheapest s-to-t walk that visits at least one gold vertex.

<details><summary>Answer</summary>

- **Track:** the current vertex and whether a gold vertex has been visited yet (0/1).
- **V'** = V × {0, 1}, |V'| = 2n.
- **E'**: for every u→v with weight w(u, v) and every b ∈ {0, 1}, add (u, b) → (v, b') with weight w(u, v), where b' = 1 if v ∈ S and b' = b otherwise. |E'| = 2m.
- **Solve:** run Dijkstra from (s, 1) if s ∈ S, otherwise from (s, 0). The target is (t, 1). The walk may revisit vertices (for example, go out to a gold vertex and come back), and G' allows that.
- **Time:** O((n + m) log n) with a binary heap. If G is unweighted, use BFS for O(n + m).
- Alternative: run Dijkstra from s in G and from t in G^R. The answer is the minimum over g ∈ S of d_s(g) + d_t(g).

</details>

## Check yourself

1. You need the shortest walk from s to t with an even number of edges. What are V', E', the start and the target?

<details><summary>Answer</summary>

V' = V × {0, 1} (the parity of the number of edges so far). For each u→v, add (u, p) → (v, 1 − p). Run BFS from (s, 0) with target (t, 0). |V'| = 2n, |E'| = 2m, so the time is O(n + m).

</details>

2. G' = V × {0, ..., k}. How many vertices and edges can it have, and how long does BFS on it take, in terms of n, m and k?

<details><summary>Answer</summary>

(k + 1)n vertices and at most (k + 1)m edges, so BFS takes O((k + 1)(n + m)) = O(k(n + m)) for k ≥ 1.

</details>

3. In the multi-colour problem, why add the sentinel s, and why does the path have d* − 1 edges?

<details><summary>Answer</summary>

The problem does not fix the start vertex. The sentinel has an edge to every vertex, so a single BFS tries all starts at once (instead of n BFS runs). The first edge of every walk in G' is a sentinel edge, which is not an edge of G, so subtract 1.

</details>

4. Your G' has edges of weight 0 and 1. Can you run BFS? What should you run, and what does it cost?

<details><summary>Answer</summary>

No. BFS finds shortest paths only when all edges have the same weight. All weights are ≥ 0, so run Dijkstra: O((|V'| + |E'|) log |V'|), which becomes O((n + m) log n) when |V'| = O(n) and |E'| = O(m).

</details>

5. What is wrong with using the state (v, set of vertices visited so far)?

<details><summary>Answer</summary>

There are 2^n possible sets, so G' would have n · 2^n vertices, which is exponential. The state must have a constant number of values (or a small parameter such as k + 1) per vertex.

</details>

6. Why can't you solve the French Flag Walk by running BFS in G and checking edge colours as you go?

<details><summary>Answer</summary>

BFS in G marks each vertex once. A vertex may have to be visited at different points of the colour cycle. In the example, a is first reached when the next edge must be white, and the red edge a→c becomes usable only after the walk returns to a with red next. G' keeps (a, 1) and (a, 0) as separate vertices.

</details>

7. In the French Flag G', exactly how many edges are there, and why?

<details><summary>Answer</summary>

Exactly m. Each edge u→v of G has one colour c, so it creates exactly one edge of G': from (u, c) into the next layer.

</details>
