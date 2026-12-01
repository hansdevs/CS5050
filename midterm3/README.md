# CS5050 Midterm 3 Study Guide: Graph Algorithms

This guide covers everything on Midterm 3 of CS5050 Advanced Algorithms (USU): graph vocabulary and representations, whatever-first search, BFS and DFS with pre/post clocks, edge classification, cycle detection and topological sort, minimum spanning trees (Kruskal, Prim, union-find), single-source shortest paths (relaxation, BFS, Bellman-Ford, DAG shortest paths, Dijkstra, difference constraints), and solving problems by building a new graph G'. It follows the course's vocabulary: Erickson's "whatever-first search", "pre/post" clocks and "tense" edges, and CLRS pseudocode for MSTs and shortest paths. Each topic is explained once, in the file that owns it, and the other files link to it. Files 01 to 05 end with "Check yourself" questions with hidden answers. Notation throughout: n = |V|, m = |E|.

## Exam format and where to spend your time

The exam usually has 3 questions. **Q1 and Q2** are multi-part and together worth **50%**: mostly mechanical work (DFS clocks and edge types, topological orders, MST and shortest-path traces, representation costs) plus short justified answers. **Q3** is a single part worth the other **50%**. It is the hardest question, and it is almost certainly a "design an algorithm by building a new graph G'" problem like the written homework and the PrairieLearn graph-construction problems.

What that means for studying:

- **Spend about half your time on Q3 skills:** [05-graph-reductions.md](05-graph-reductions.md) plus the three mock Q3s in [06-practice-exams.md](06-practice-exams.md). Practise writing complete answers with the [answer template](05-graph-reductions.md#full-credit-answer-template). Points are lost on missing details, not on the idea ([how students lose points](05-graph-reductions.md#how-students-lose-points)).
- **Q3 sits on BFS and Dijkstra.** Before 05 you need BFS (02), the shortest-path decision rule (04) and the walk/path vocabulary (01).
- **Spend the other half on Q1/Q2 traces:** DFS clocks, edge classes and topological sort (02) carry the most points, then shortest paths (04), then MST (03). Accuracy matters more than speed here, so always state your tie-breaking order.
- On the exam itself: Q1 15 min, Q2 20 min, Q3 35 min, 5 min to check (for 75 minutes). Start Q3 by minute 35.

## Files

| File | What it covers | When to read it | Approx. time |
|---|---|---|---|
| [cheat-sheet.md](cheat-sheet.md) | every algorithm in one table, key definitions, the edge-classification table, the shortest-path decision rule, the reduction recipe and template, top mistakes | at the end of each study session, and in the last 10 minutes before the exam | 10 min |
| [01-graph-foundations.md](01-graph-foundations.md) | glossary (walk, path, cycle, DAG, connectivity), degree-sum facts, adjacency matrix vs list and the cost of every operation | first, as a quick skim; come back when a word is unclear | 30 min |
| [02-graph-search.md](02-graph-search.md) | whatever-first search, BFS, DFS, DFSAll and components, flood fill, DFS clocks, pre/postorder, edge classification, cycle detection, topological sort, HW4 BFS modifications | before 04 and 05: everything else builds on it | 75 min |
| [03-minimum-spanning-trees.md](03-minimum-spanning-trees.md) | spanning trees, cut and cycle properties, union-find, Kruskal and Prim traces, running times, HW4 fewest-red-edges reweighting | after 02 | 40 min |
| [04-shortest-paths.md](04-shortest-paths.md) | δ(s, v), negative cycles, relaxation and tense edges, BFS, Bellman-Ford, DAG shortest paths, Dijkstra, difference constraints, which algorithm to use | after 02; the decision rule before 05 | 75 min |
| [05-graph-reductions.md](05-graph-reductions.md) | the five-step recipe for building G', three worked problems (number maze, French Flag Walk, three-colour path), catalogue of tricks, answer template, lost-point list, five practice problems | as soon as BFS and the decision rule are clear; reread before every mock | 90 min + 60 min practice |
| [06-practice-exams.md](06-practice-exams.md) | three timed mock exams (warm-up, exam level, harder), worked solutions, Q3 rubrics | at the end of each study block, closed-book and timed | 75 min each + 20 min marking |

## Study plan

Both plans put the 50% question first and then the Q1/Q2 topics in order of how many points they usually carry.

### Two days

**Day 1: Q3 (50%)**

1. [01](01-graph-foundations.md): skim the glossary, [walks and paths](01-graph-foundations.md#walks-and-paths) and the [matrix vs list table](01-graph-foundations.md#matrix-vs-list-cost-table-and-when-to-use-which). (20 min)
2. [02](02-graph-search.md): [whatever-first search](02-graph-search.md#whatever-first-search), [BFS](02-graph-search.md#bfs-the-bag-is-a-queue) and the [HW4 BFS modifications](02-graph-search.md#hw4-bfs-modifications). (40 min)
3. [04](04-shortest-paths.md): [relax and tense edges](04-shortest-paths.md#initialize-relax-and-tense-edges), [Dijkstra](04-shortest-paths.md#dijkstras-algorithm) and the [decision rule](04-shortest-paths.md#which-algorithm-do-i-use). (40 min)
4. [05](05-graph-reductions.md), all of it except the practice problems. (90 min)
5. [05 practice problems](05-graph-reductions.md#practice-problems) P1-P5: write each answer in the template before opening the solution. (60 min)
6. [06](06-practice-exams.md): the three Q3s, 35 minutes each, closed-book, then mark against the rubrics. (2 h 15 min)

**Day 2: Q1 and Q2 (50%)**

1. [02](02-graph-search.md): [DFS with clocks](02-graph-search.md#dfs-with-clocks) through [topological sort](02-graph-search.md#topological-sort). Redo the G1 trace by hand and check it against the tables. (75 min)
2. [04](04-shortest-paths.md): [Bellman-Ford](04-shortest-paths.md#bellman-ford), [DAG shortest paths](04-shortest-paths.md#dag-shortest-paths) and [difference constraints](04-shortest-paths.md#difference-constraints). (60 min)
3. [03](03-minimum-spanning-trees.md): all of it, tracing Kruskal and Prim yourself before reading the tables. (40 min)
4. The "Check yourself" questions in 01 to 05; redo every one you miss. (45 min)
5. [06](06-practice-exams.md): Mock 2 in full, timed (75 min), and mark it; then Q1 and Q2 of Mock 3. (2 h 15 min)
6. [cheat-sheet.md](cheat-sheet.md) and every item in the checklist below that you cannot yet do. (20 min)

### Three-hour cram

| Time | Do this |
|---|---|
| 0:00-0:10 | Read [cheat-sheet.md](cheat-sheet.md) once, end to end. |
| 0:10-0:55 | [05](05-graph-reductions.md): the [recipe](05-graph-reductions.md#the-five-step-recipe), [French Flag Walk](05-graph-reductions.md#worked-problem-2-french-flag-walk), [three-colour path](05-graph-reductions.md#worked-problem-3-shortest-path-through-all-three-colours), [catalogue](05-graph-reductions.md#catalogue-of-reusable-tricks), [template](05-graph-reductions.md#full-credit-answer-template), [lost points](05-graph-reductions.md#how-students-lose-points). |
| 0:55-1:30 | [06](06-practice-exams.md): attempt Mock 2 Q3 for 20 minutes and mark it with its rubric; read the Mock 1 and Mock 3 Q3 solutions. |
| 1:30-2:10 | [02](02-graph-search.md): [DFS with clocks](02-graph-search.md#dfs-with-clocks), [edge classification](02-graph-search.md#edge-classification), [cycle detection](02-graph-search.md#cycle-detection), [topological sort](02-graph-search.md#topological-sort). |
| 2:10-2:40 | [04](04-shortest-paths.md): [decision rule](04-shortest-paths.md#which-algorithm-do-i-use), the Dijkstra and Bellman-Ford traces, the [constraint graph](04-shortest-paths.md#difference-constraints). |
| 2:40-2:55 | [03](03-minimum-spanning-trees.md): the Kruskal and Prim traces and the [HW4 reweighting](03-minimum-spanning-trees.md#hw4-fewest-red-edges-reweighting-trick). |
| 2:55-3:00 | The "Top mistakes" list in [cheat-sheet.md](cheat-sheet.md#top-mistakes). |

## Self-assessment checklist

Each item links to the section that teaches it. If you cannot do an item without looking, study that section next.

**Q3: building a new graph**

- [ ] I can apply the [five-step recipe](05-graph-reductions.md#the-five-step-recipe) and state V', E', what a vertex of G' means, |V'| and |E'|.
- [ ] I can build a layered state graph for a "mod 3" or "at most k" rule and choose the right target copies ([French Flag Walk](05-graph-reductions.md#worked-problem-2-french-flag-walk), [practice problems](05-graph-reductions.md#practice-problems)).
- [ ] I can add a super-source so that one BFS chooses the best start, and correct the sentinel off-by-one ([three-colour path](05-graph-reductions.md#worked-problem-3-shortest-path-through-all-three-colours)).
- [ ] I can answer "from every vertex to t" with one search in the reversed graph, built from the adjacency lists in O(n + m) ([HW4 1(b)](02-graph-search.md#hw4-bfs-modifications)).
- [ ] I can pick the algorithm to run on G' and justify it in one phrase ([decision rule](04-shortest-paths.md#which-algorithm-do-i-use)).
- [ ] I can write a full-credit answer in the five labelled parts, with the final time in n and m including the cost of building G' ([template](05-graph-reductions.md#full-credit-answer-template)).
- [ ] I can turn "fewest red edges" into an MST problem and prove the reweighting is correct ([HW4 Q3](03-minimum-spanning-trees.md#hw4-fewest-red-edges-reweighting-trick)).

**Graph search (02)**

- [ ] I can trace BFS in both styles (mark on dequeue, mark on enqueue) and give d[] and the parents ([BFS](02-graph-search.md#bfs-the-bag-is-a-queue)).
- [ ] I can run DFSAll with clocks and give pre, post and parent for every vertex ([DFS with clocks](02-graph-search.md#dfs-with-clocks)).
- [ ] I can classify every edge as tree, forward, back or cross from the pre/post numbers alone, and spot an impossible edge ([edge classification](02-graph-search.md#edge-classification)).
- [ ] I can decide whether a directed graph has a cycle and name the cycle from a back edge ([cycle detection](02-graph-search.md#cycle-detection)).
- [ ] I can produce a topological order by reverse postorder and count all topological orders of a small DAG ([topological sort](02-graph-search.md#topological-sort)).
- [ ] I can count components with DFSAll and explain why its trees are not components in a directed graph ([DFSAll](02-graph-search.md#reachability-connected-components-and-dfsall)).
- [ ] I can modify BFS to count shortest paths and explain why count[u] is final when u is dequeued ([HW4 2](02-graph-search.md#hw4-bfs-modifications)).

**Shortest paths (04)**

- [ ] I can say whether an edge is tense and what RELAX does to it ([relaxation](04-shortest-paths.md#initialize-relax-and-tense-edges)).
- [ ] I can trace Bellman-Ford pass by pass with a given edge order and detect a negative cycle ([Bellman-Ford](04-shortest-paths.md#bellman-ford)).
- [ ] I can run DAG shortest paths, and get a longest path by negating weights ([DAG shortest paths](04-shortest-paths.md#dag-shortest-paths)).
- [ ] I can trace Dijkstra and show a graph where a negative edge breaks it ([Dijkstra](04-shortest-paths.md#dijkstras-algorithm), [failure example](04-shortest-paths.md#dijkstra-fails-with-a-negative-edge)).
- [ ] I can turn difference constraints into a constraint graph, read off a solution, or show infeasibility from a negative cycle ([difference constraints](04-shortest-paths.md#difference-constraints)).
- [ ] I can explain why a negative cycle makes δ = −∞ and why an undirected negative edge is already one ([negative cycles](04-shortest-paths.md#negative-edges-and-negative-cycles)).

**Minimum spanning trees (03)**

- [ ] I can run Kruskal with union-find, marking every edge added or rejected ([Kruskal](03-minimum-spanning-trees.md#kruskals-algorithm)).
- [ ] I can run Prim, showing key and π for every vertex left in the queue ([Prim](03-minimum-spanning-trees.md#prims-algorithm)).
- [ ] I can do UNION by size and FIND with path compression by hand ([union-find](03-minimum-spanning-trees.md#union-find-disjoint-sets)).
- [ ] I can state the cut and cycle properties and use them to justify a true/false answer ([cut and cycle](03-minimum-spanning-trees.md#why-greedy-works-cut-and-cycle)).
- [ ] I can explain why adding a constant to every weight never changes the MST but can change a shortest path ([MST facts](03-minimum-spanning-trees.md#spanning-trees-and-msts)).
- [ ] I can compare Kruskal and Prim running times and say which to use on a dense graph ([running times](03-minimum-spanning-trees.md#running-times-kruskal-vs-prim)).

**Foundations (01)**

- [ ] I can define walk, path, cycle, DAG and strongly connected precisely ([glossary](01-graph-foundations.md#glossary), [walks and paths](01-graph-foundations.md#walks-and-paths)).
- [ ] I can use the degree-sum facts to check a graph or rule one out ([degree facts](01-graph-foundations.md#degree-and-the-degree-sum-facts)).
- [ ] I can give the cost of each operation for an adjacency matrix and for adjacency lists, and redo a running time when the input is a matrix ([matrix vs list](01-graph-foundations.md#matrix-vs-list-cost-table-and-when-to-use-which)).
