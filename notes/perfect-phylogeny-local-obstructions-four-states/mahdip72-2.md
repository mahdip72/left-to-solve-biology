# A 12-column reduction for five-state perfect phylogeny

*Supplementary research note for independent review. Prepared with AI assistance for the [Left to Solve phylogeny team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states).*

**Theorem.** If there is an incompatible family of complete characters with at most five states each in which every subfamily of at most seven characters is compatible, there is such a family with **8 to 12 characters and at most 36 taxa**. More precisely, minimize the number k of characters, then the number n of taxa, then the total number of states. The minimum satisfies

    8 ≤ k ≤ 12,     n ≤ 3k.

The proof uses no enumeration of small trees or matrices. It does not determine f(5). It bounds a *smallest* counterexample to seven-locality. Larger inclusion-minimal obstructions are a different question.

## Background and route

A character is a column partitioning the taxa into at most five nonempty states. A **block** is a nonsingleton state. A **gap** is a singleton state, also identified with its taxon. A **binary** column here means one with exactly two blocks, possibly also having gaps. A **display** is a tree with the taxa as distinct pendant leaves and the hulls of distinct states in each column vertex-disjoint. The hull of a set is its minimal connecting subtree. This is equivalent to a connected extension of every column to the tree. Grow the disjoint hulls through unassigned vertices one edge at a time. Conversely a connected extension contains the hulls. Attaching pendant labels and resolving vertices of high degree preserve disjointness. We can therefore take trees to be binary, meaning that each internal vertex has degree three.

Write F for the chosen minimum. Seven-locality means that every set of at most seven columns displays. Every proper subfamily of F displays, as does each proper restriction of the taxa. A column with at most one block is automatic and cannot occur. An **omission** means deleting one original column. When we count omissions admitting a property, existence of one witnessing display suffices. We count different omitted indices, never different trees for the same omission.

The starting points are [PR 1255, §2](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1255) and [greenpendulum, PR 1284, §6](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1284) on gaps, marked tables and mergers. The count of compatible, incompatible and blocked marked tables builds on mettavector's desk work described in [PR 1290, §2](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1290). The rigidity of binary columns, the selected edges and moving gaps use ideas of [Alex-Bouchet, PR 1359](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1359). The split, marker and partial-split arguments build on desk notes 22548, 22563, 22567 and 22577. We give all proofs needed here.

The main step in §1 is induction on the gaps in an arbitrary partial split. This rules out k ≥ 14. At k = 13 the same induction can replace an original column without changing the minimum. Sections 2 and 3 use this to exclude three and four blocks. Section 4 excludes five blocks by counting which omissions can expose an incompatible marked table. Section 5 treats the all-binary case by counting completions that occur in just one omission.

## 1. Witness sets for partial splits

**Singleton cover.** Every taxon t is a gap somewhere. To recall the argument, form a graph on the other taxa with a clique of color j on each state of column j avoiding t. Keep parallel edges of different colors. This graph is connected. Otherwise display each component with t by taxon minimality and join the old neighbors of t at a common fork with a new leaf t. Only the t-state in each column can extend between components.

If t were never a gap, every color j would be needed for connectivity. In a binary display omitting j, the two other branches at the neighbor of t would separate the graph without color j, since each retained t-state uses that neighbor. Contract color j. The resulting connected graph has (|D| − 1) + (r − 1) vertices, where D is the state of t in j and r its state count. A spanning tree has |D| + r − 3 edges and needs all k − 1 other colors. Thus |D| ≥ k − r + 2 ≥ 3. Delete a leaf of a spanning tree of the original graph. It stays connected and t remains nonsingleton in every column. The same branch argument now contradicts the display of this taxon restriction. In particular n ≤ 3k.

**Gap merger.** Merging a particular gap into a particular block of a column i is possible in at most six omissions retaining i. The change strengthens the constraint and reduces the number of states. Thus the modified table is incompatible and has a failure on at most seven columns by minimality. These must include the changed column and each admitting omission. This reasoning is only used for a singleton added to a block.

**Marked split.** Let P and Q partition all labels, with at least two in each part. A tree displaying P | Q has a separating edge. At most one state per column crosses this edge, meaning it meets both parts. To mark P, replace Q by one new leaf carrying the unique crossing state in each column, or a fresh singleton if none crosses. In the latter case a whole state has been discarded. Thus the marked table still has at most five states per column. Mark Q symmetrically. A display exposing this split supplies both marked displays by cutting at the edge. Conversely, connect the two neighbors of the removed markers by one edge. In each column only the crossing state needs that edge and the marked paths let it use the join.

At k ≥ 9, for every such split χ there is a set of at most six original columns incompatible together with χ. Call this a **witness** for χ. A column with two states crossing the split suffices alone. Otherwise one of the two marked tables fails, since F does not display. It has fewer taxa, hence a failure on at most seven columns. Those original columns and χ already fail by the cutting argument. There are at most eight columns, fewer than k. By minimality in k some at most seven already fail. These include χ by seven-locality, proving the claim. In particular an omission admitting χ must delete a member of its witness.

**Induction.** Consider any additional partial split χ = P | Q | g₁ | … | gₘ with both blocks of size at least two and 0 ≤ m ≤ 3 singleton gaps. At k ≥ 14 every such χ has a witness of at most six originals. The base m = 0 was just proved. For m positive, put one gap into P or into Q, leaving all other gaps unchanged. Any tree displaying χ displays at least one of the two resulting columns. Take an edge between the P and Q hulls and see on which side the gap lies. Each resulting column has a witness of at most six originals by induction. Their union together with χ already fails. There are at most thirteen columns, fewer than k. Hence again at most seven fail, including χ.

**Counting leaves.** In a display retaining a column i with b blocks, contract its disjoint block hulls. Every leaf of the minimal subtree joining these block vertices is one of them. For each such block P the display admits the partial split isolating P from the union of all other blocks, with all gaps of i left free. A leaf is separated by an edge from the hull of all the others. This gives at least two block identities per omission, counted separately even for b = 2.

At k ≥ 14 the induction bounds each such identity by six omissions, so 2(k − 1) ≤ 6b. A column with a gap exists by the singleton cover and has b ≤ 4, impossible.

## 2. Substitution at thirteen columns

Assume k = 13 from now on. We first show that every original column has at least four states. A full split is impossible by the witness bound, and a gapless three-block column would require 24 leaf occurrences with capacity only 18. It remains to exclude one gap in a binary column.

### A move with two markers

Suppose two distinguished leaves m,r in a display have the same state or at least one of the two is singleton in each column. Project the other labels to the path between m and r by taking their nearest points. If there are at most two projection points, merge m,r to a new leaf z, keeping the common state or whichever state is active. With two singletons use a singleton. Attach z between the two projection points or at the sole point. Common states only shrink on the old tree. For an m-only anchor reaching the farther point the new route is contained in its old hull. For one reaching just the nearer point the extension is safe. A competing hull using the open segment would span both points and already meet the anchor at the nearer one. Reverse for r. A merged display always expands by placing the two markers in a cherry, meaning two leaves at the same fork.

### A binary column with one gap

Suppose i = A | B | x. By the merger count the twelve omissions retaining i divide into six putting x on A and six putting it on B, with a unique choice in each omission. Thus each of the two full splits is allowed, meaning no original column has two crossing states. A state meeting both A and B must contain x or have x singleton in its column. Otherwise one choice would give two crossings.

On the A side consider the near table on A + x + r marking B and the far table on A + z marking B + x. Here and below + adjoins disjoint sets or labels. In each near column x,r agree or one of them is singleton, and merging them gives the far column. Use symmetric names on B. The column i adds no constraint to the marked tables.

Write S_A for the six indices omitted with x on B. Strengthening i to put x on B gives a failure on i strengthened and these six columns, by the merger argument. The near B table displays on S_A. Indeed an omission putting x on A retains all S_A and displays the far B table, which expands to near B. So the far A table fails on S_A. Every index there is essential, by its own omission. Reverse the names to define S_B. Thus S_A and S_B are disjoint and each has size six.

An A anchor is a column whose x-state meets A and misses B. Such a column occurs in S_A. Otherwise in the near A display on S_A one could drop x and rename r to obtain the far display. An A anchor in S_A has at least two states on A + x by essentiality in that far table. No other state in such a column can meet both A and B, by the two allowed splits. Similarly there is a B anchor β in S_B.

Take an omission putting x on A and retaining β. In the near A display x and r are together in β. Every A state of β avoids the x–r path, so projects to one point there. There are at most three such states, since β needs at least two states on B + x and none of those meets A. There must be at least three projections by the two-marker move and the failed far A test. Thus exactly three occur. Similarly, using any A anchor α in S_A in a reverse omission, α has at least three B states and hence exactly two states on A + x.

In the chosen near A display name the three projection groups U,V,W in order from x to r. Try the merged leaf on the open segment between V and W. An r-only anchor can extend safely. So can any x-only anchor reaching V or W, by the same path argument. Failure on S_A therefore requires an x-only anchor touching just U and a second state spanning V and W. The latter cannot also touch U. As this column has exactly two states on A + x, after merging it reads zU | VW, where juxtaposition denotes union. Now try the segment between U and V. Symmetrically an r-only anchor must touch W and have a different state touching U and V. After merging, one label from each of these three intersections together with z gives two conflicting quartets in these two columns. This contradicts the necessity of all six columns of S_A.

### One and two free gaps

Every one-gap partial split has a witness of at most six originals. The induction in §1 now uses at most thirteen columns. In the equality case it replaces one original by a three-state column, strictly reducing the total state count. Thus there is still a failure on at most seven. This also excludes a three-block column with one gap by the leaf count.

Suppose i = A | B | C | x | y with three blocks and two gaps. Write χ_A for the partial split A | BC | x | y, and similarly χ_B, χ_C. Some χ, say χ_A, occurs in at least seven of the twelve omissions retaining i, since the leaf total is at least 24. Thus it has no witness of at most six originals. Applying the induction step with the two one-gap witnesses gives two disjoint sets of six originals. Their union with χ_A is an incompatible thirteen-column family, necessarily seven-local. It replaces a four-state column by χ_A, since deleting a five-state one would reduce total states. We therefore have a minimum containing both i and χ_A. If χ_A was already present, the substitution can leave the family unchanged. The resulting family cannot have duplicate columns since deleting a duplicate would contradict minimality in k.

In this new minimum χ_B and χ_C together count at least thirteen leaf occurrences. Each of eleven omissions retaining both i and χ_A supplies at least one. The omission of χ_A supplies both, since no display of it can admit χ_A. Say χ_B counts at least seven times. Repeat the substitution using χ_B. The omitted column cannot be i since i has five states. It must be χ_A. Indeed, if both χ_A and χ_B remain then they already imply i, as each pair of the three block hulls is disjoint. Deleting i would leave a smaller seven-local failure. But a display of the minimum containing χ_A after omitting χ_A admits χ_B, so this last replacement actually displays. This contradiction excludes three blocks.

## 3. Four blocks

Suppose column i has four blocks, and optionally one gap x. Choose
one binary display for each of the twelve omissions retaining i.
Contract its four block hulls and take their connecting subtree.
Each leaf supplies the partial split isolating that block against
the other three, ignoring x when present. There are at least two such
leaves, and each fixed block can be a leaf in at most six omissions.
Thus every block is a leaf in exactly six omissions, and in each
omission **only those two blocks can be leaves in any display**.
The subtree is a path. Take cuts along its three connecting bridges.
This gives an order of the four blocks, up to reversal, and four pieces
with the gap, if present, assigned to one piece. Use these fixed
choices throughout.

There are three perfect matchings M on the four block names.
For M consisting of ab and cd, let m(M) count the paths whose two
endpoints are a,b. This equals the count for c,d, since a and b each
occur six times as an endpoint. Let r(M) count paths whose two outer
edges are the pairs of M. These paths expose the central split ab
versus cd, ignoring the gap. We have

    Σ m = 6,      Σ r = 12,      r(M) ≤ 6,      r(M) ≤ 12 − 2m(M).

The last inequality holds because neither pair of M can be the two
endpoints when the outer edges form M. Each of the two pairs of M
is adjacent on exactly r(M)+m(M) chosen paths, the second term
counting the internal edge. This is at most nine, by the two bounds
on r(M).

Call a state of another column spanning if it touches at least two
of the four blocks. Each other column has at most one spanning state.
Indeed, two such states meeting a common block would both use its
leaf cut in an omission retaining the column with that block a leaf.
If the two states touch disjoint pairs then both pairs must be
consecutive whenever the column is retained, since overlapping
intervals along the four-block path would make them share a bridge.
This would require eleven adjacencies for each pair.

### Two markers at an internal block

For an internal block h whose piece does not contain the gap, mark
its two cut edges by leaves. For each retained column each marker
belongs to the unique state crossing the corresponding cut, or is
singleton when no state crosses. The two markers may be joined to each
other by a state passing through the piece. The marked tree displays
by restriction at the cuts.

Call h exceptional if there is a column having a spanning state
touching h and a **different** state containing x and a label of h.
The latter state can contain only x and labels of h, by uniqueness of
the spanning state. With no gap there are no exceptional blocks.

If h is not exceptional then in each retained column the markers
agree or at least one is singleton. Otherwise the two different
states would both touch h and run to opposite exterior parts.
At most one is spanning, so the other must connect h to x alone.
This is precisely the exceptional pattern.

In this situation h has at least three projection points on the path
between the markers. If there were at most two, merge the markers to
one leaf, keeping the active state when only one is active. Attach it
between the two projection points, or at the sole point. A state
using both markers only shrinks on the old tree. For a one-marker
state any newly needed interior segment is safe because a competing
hull there would span both projections and already intersect that
state at the nearer one. This is the two-projection move.

Join the resulting h piece and the two unchanged exterior pieces
at a fork, removing the marker leaves. At most one state per column
connects different pieces. Indeed two states could only join h to
opposite exterior parts, since each original exterior cut has at
most one crossing. That case was excluded by the marker condition.
The unique state can use the fork and all other hulls stay local.
This displays the omission and makes h a third possible leaf, which
is impossible.

### A required spanning state

Consider an order a–h–e–g in which the two pieces a,h do not contain
the gap. There is always such an end, after reversal if needed.
Some retained column has a state F meeting exactly the blocks a,h,
meeting a nonempty proper part of h, and not containing x if present.

Otherwise, on the h piece simply discard the marker toward a and
use the marker toward eg as the new marker for both exterior pieces.
The only new marking requirement would come from a state joining h
to the a piece but not the opposite piece. Such a state must then
contain all h, so the marked column there is vacuous. Also there
cannot be two different states needing the new fork. As above they
would have to join h to opposite exterior parts, making the a-side
state partial on h. Thus the same fork construction is possible,
again impossible. This argument permits exceptional h.

Fix a column c furnishing F. There is a nonadjacency omission for a,h
retaining c, since the two blocks are adjacent at most nine times.
A block b between them needs at least two c states. If a single
one covered b, its hull would meet F on the route from a to h.
Besides F, the rest of h needs a state, and the fourth block d needs
a state. These states are distinct by uniqueness of F as a spanning
state. This uses all five states, so F contains all of a, b has exactly two
states, and d lies in a single state. In particular d can **never** intervene
between a and h with c retained.

When b intervenes in any omission retaining c, its two-marker path
is occupied by F. The two c states on b avoid that path, hence its
labels have at most two projections. Therefore

    b is exceptional, or its chosen piece contains x.

This already gives the gapless contradiction. We use it below also
when the gap is present.

### The two frequent orders

If r(M)>0, apply the preceding argument at the gap-free end a–h of
one of those orders. At most one omission has a and h as the two
endpoints, since otherwise d would intervene with c retained.
So m(M)≤1. The three m values total six, so at most two matchings
have positive r. They must both have r=6.

Write AB,CD for the pairs of the unused matching. Its m value is
at least four. For the active matching AC,BD at least four of its
six paths have endpoints AB or CD. The two orders in question are

    A–C–D–B       and       C–A–B–D.

The same argument for the other active matching AD,BC gives

    A–D–C–B       and       C–B–A–D.

In each row of this list one order occurs at most once. Indeed take
the spanning witness furnished by a path of the *other* matching.
Its pair of blocks has different intervening blocks in the two listed
orders of this row. One intervening block is forbidden except when
that witness is omitted. Hence in each row the other order occurs
at least three times. These two frequent orders must have different
endpoint pairs, since each of AB,CD occurs at least four times.
Relabel so the frequent orders are

    P = A–C–D–B,       Q = C–B–A–D.

Each implication below holds for all but at most one omission of
the indicated opposite order, the sole possible exception being
that of the fixed witness column.

* If in even one P the gap is in A or C, take the gap-free end B–D.
  In Q its intervening block A must be exceptional or contain x.
  If instead in some P the gap is in B or D, the end A–C requires
  the analogous conclusion for B in Q.
* If in even one Q the gap is in A or D, take the gap-free end C–B.
  In P its intervening block D must be exceptional or contain x.
  If instead in some Q the gap is in B or C, the end D–A gives the
  analogous conclusion for C in P.

Suppose no block is exceptional. Reversing P and Q by swapping A,B
and C,D together if needed, there are at least two P choices with
x in A or C. Thus in some Q the gap must be in A. The second rule
then puts x in D in all but at most one P, a contradiction.

### Exceptional blocks also contradict the orders

When an exceptional block is an endpoint and its exceptional column
is retained, its piece must contain x. Otherwise its two different
states would both cross the endpoint cut. In particular A and B
cannot both be exceptional, and neither can C and D, by the frequent
orders. Rotating the names by A→C→B→D→A exchanges P,Q up to reversal,
so we may suppose A is exceptional.

Taking any Q, the second rule forces C or D exceptional. Indeed
in at least two P choices the piece containing x is A, and the
required conclusion about C or D applies to at least one of them.

Suppose C is exceptional. Choose Q retaining the two exceptional
columns of A and C. Here x lies in the C piece. In the exceptional
column for A, the state G joining x to A occupies the marker path
of the intervening B piece. The different spanning state through A
must go to D, since a route to B or C would share the A-side cut
with G. Thus the B labels avoid both states. A further state is
needed for C, separate from B by uniqueness of the spanning state.
At most two states remain for B. They avoid its marker path, so B
has at most two projections. Since x is in C this forces B exceptional,
contradicting the simultaneous endpoints A and B.

If D is exceptional, take P retaining the exceptional columns of A
and D. Now x lies in the A piece. The state joining x to D occupies
the marker path of C, and the spanning state through D can go only
to B. A further state is needed for A. Thus C has at most two
projections and must be exceptional, contradicting the simultaneous
endpoints C and D.

This proves the exclusion with zero or one gap.

## 4. Five blocks

We have reduced the possible columns to binary columns or five blocks with no gaps.

### Possible leaves and the branching count

Suppose a column i has five blocks covering all taxa. For each other
column j let E_j be the set of blocks H of i whose split H versus its
complement occurs in **some** display omitting j. Put

    L_H = |{j : H belongs to E_j}|.

We have L_H ≤ 6. In any one such display, take the minimal tree on all
taxa and contract each of the five disjoint block hulls to a vertex.
Every leaf is a block vertex. A block is a leaf exactly when its split
is exposed in that display. In particular |E_j| ≥ 2. We use the union
over displays separately for each omission, without assuming all its
possible leaves occur simultaneously.

Classify each block H as follows.

* It is **blocked** if some column has two distinct states crossing
  H versus its complement. Then L_H ≤ 1 since that column must be omitted
  whenever the split is exposed.
* Otherwise form its marked table on H plus one new leaf. For each
  column the marker carries the unique crossing state, or is a fresh
  singleton when none crosses. Call H **clean** if this table displays
  and **costly** if it fails.

Suppose H is clean and has degree two in the contracted tree in a display
omitting j. We can expose H in this same omission. To see this, contract
just the hull of H to a point v. Its two incident edges go to the two
exterior components. Add a marker leaf at v for H, marked by the same
rule, now keeping the exterior taxa. This displays the exterior marked
table with j omitted.

Indeed, for any one retained column a state using v must either cross
the split or join the two exterior components. There is at most one
crossing state, and a state joining both components already used both
incident edges before contraction. It therefore excludes a different
state using either edge. Exterior states confined to one component do
not need v. This check is separate for each column. Several different
columns may have states passing through v.

Glue this exterior tree to a display of the marked table on H by
removing the two marker leaves and joining their neighbors. Within each
column only its crossing state can need the new edge, and both marked
trees already provide its paths to that edge. This works also for i.
The other block hulls are unchanged and all their previously exposed
splits remain exposed. In particular H belongs to E_j. The construction
uses the marked table on H for the whole family, so it is available
for any choice of j.

Write C for the set of clean blocks. In a chosen display omitting j,
every member of C outside E_j must therefore have degree at least three
in the contracted tree. The number of leaves of a tree equals two plus
the sum of degree minus two over its branching vertices. Hence

    |E_j| ≥ 2 + |C minus E_j|,
    24 + sum over H in C of (12 − L_H) ≤ sum over all H of L_H ≤ 30.

There is at most one clean block. If there is one, all five L_H equal
six and none is blocked. Even without a clean block there can be at
most one blocked block, since two would give a total at most 20.

### Counting binary omissions

If H is costly and belongs to E_j, deleting j from its marked table
gives a display by cutting at the exposed edge. Thus j is essential in
this table. In particular it has at least two nonsingleton states there,
since a column with at most one such state is automatic on any
pendant-leaf tree.

Now let j have two blocks P and Q and singleton gaps. If H is costly
and belongs to E_j, it must meet both P and Q. The marker can only join
a state already meeting H or form a singleton. At most one block of i
meets both P and Q. Indeed i and j display together, and in that tree
every path from P to Q uses the bridge between their disjoint hulls.
Two such blocks of i would have intersecting hulls. This argument
applies to the entire set E_j even when its leaves come from different
displays.

Each binary omission thus needs a clean or blocked leaf, since it has
at least two possible leaves. Let b count the binary columns. With n
taxa, the five blocks of i give n ≥ 10, and the singleton cover gives
n ≤ 3b. In particular b ≥ 4. With no clean block there could be at most one blocked block,
and it could serve at most one binary omission. Thus there is
exactly one clean block, no blocked block, and four costly blocks with
L_H = 6. Every binary omission must expose the clean block, so b ≤ 6
and n ≤ 18.

### The small marked tables

A table with six essential columns in an incompatibility has at least
six taxa. Indeed a display is equivalent to the quartet requirements
obtained from two labels in each of two distinct states in a column.
If two hulls meet, paths through their intersection give a violated
quartet. On at most five taxa, conflicting quartets on the same four
labels already give a failure on two columns. Without such a conflict,
there are at most five different quartets. Taking one column responsible
for each of them again leaves a failure on at most five columns.

Thus each of the four costly H has at least five labels, since H with
its marker has six essential columns. Together with the clean block
this gives n ≥ 22, contradicting n ≤ 18.

## 5. If all thirteen columns are binary

We finish without a lower bound on n from exhaustive search. Two ideas are useful. There can be no more independent quartet constraints in a compatible family than the codimension of its tree metrics. Also, every omission must force some other column to use a completion that it uses nowhere else.

### At least eight taxa

Fix an omission. The twelve retained columns form a compatible family. For each retained i choose a binary tree displaying F without i. It fails i, so two of its state hulls meet. Choose a path in each hull through a point of intersection. With endpoints a,b in one state and c,d in the other, this tree violates the quartet ab | cd. All trees displaying i satisfy that quartet.

On pairwise distances the quartet equation is

    d(a,c) + d(b,d) − d(a,d) − d(b,c) = 0.

It holds for every choice of edge lengths on a tree displaying the quartet, by summing the paths. With unit lengths on a binary tree violating the quartet the difference is nonzero, since it equals up to sign twice the length of the central path of the induced quartet. The twelve linear functionals so obtained are independent. For each one its chosen deletion tree makes just that functional nonzero.

They all vanish on the edge-length space of the same binary display of the twelve columns. Its dimension is 2n − 3. Indeed for an internal edge take one leaf in each of the four branches at its endpoints. Half the excess of a cross sum over the within-side sum recovers that edge length. For a pendant edge at a, choose b,c from the two other branches at its neighbor and use half of d(a,b) + d(a,c) − d(b,c). Therefore

    12 ≤ n(n−1)/2 − (2n−3) = (n−2)(n−3)/2,

so n ≥ 8.

### Unique placements and rare completions

Each binary column i has two or three gaps, by §2. In the twelve omissions retaining i, each gap must be on one side or the other of any edge separating its two block hulls. Its assignment permits merging it with that block. Each assignment has at most six omissions, hence exactly six. Within one omission every gap placement is fixed across all displays and separating edges. Call the full split obtained by this assignment a **completion** of i.

For each omitted column d, take a tree displaying F without d. Select one separating edge for each retained column. Some selected edge cuts both blocks of d, meaning that each meets both sides. Otherwise contract all unselected internal edges. The two d hulls now share no edge. If they meet at one vertex, split that vertex to separate the incident branches used by the two hulls. The selected splits are preserved, so this would display all columns.

The completion of i supplied by such an edge cannot occur in any other omission retaining i. It would cut two states of the retained d. Call a completion appearing in just one omission **rare**, and call its column a **source**. Each rare completion has just one possible target, namely its omitted index. Thus the targets of rare completions must cover the thirteen indices, including the sources.

### Obstruction to moving a solitary gap

Write A,B for the two blocks of i. Call a placement mixed if there are gaps on both sides. With at most three gaps, one side has just one gap, say x on A. Move x to a subdivision of the separating edge. If the display is preserved, choosing the edge on the A side of that subdivision puts x on B, impossible. Some retained binary column c must prevent the move.

The x-state of c must be xU with nonempty U contained in A. A singleton can move freely, and if the state reached the B side it would use the separating edge already, so its routes on the old tree would only shrink. The other block of c must meet A to block the extension to the edge. It cannot also meet B. Otherwise both c blocks would cross in any omission putting x on B and retaining c, of which there are at least five. Thus **all B labels are gaps of c**, giving |B| ≤ 3. Moreover if another gap y of i lies in the second block of c, the placement x,y both on B can occur only upon omitting c. Indeed both c blocks would cross.

### Counting patterns

A column with no mixed placements has no rare completion. If i has two gaps and a mixed placement occurs, the reversed placement also occurs by the six–six counts. Thus both |A|,|B| ≤ 3, giving n = 8 and both sizes three. In a placement with x alone on A the blocking c has already used all three gaps for B. The other gap y therefore lies in its second block. Hence the number of placements with x,y both on B is at most one. This equals the number with both on A, and the two mixed counts are five or six each. If i is a source, it has exactly two rare completions, the all-same placements.

Now let i have three gaps x,y,z. Let a_x count placements with x alone on A among the gaps, and b_x those with x alone on B. Define the other counts similarly, and use m_A,m_B for all three on A or all three on B. Balance gives

    a_x − b_x = a_y − b_y = a_z − b_z = m_A − m_B.

Indeed x is on A in m_A + a_x + b_y + b_z placements, and similarly for y,z. Each count is six, as is its reverse. Denote the common difference by δ.

**Balanced case.** Suppose δ = 0. Write the four equal complementary counts as t_x,t_y,t_z,t₀, with t₀ = m_A = m_B. They sum to six. A mixed placement again gives |A|,|B| ≤ 3 by reversal, so n is eight or nine. Choose the names so |A| = 3 and let t_x be positive. In a display with x alone on B, a blocker d has all three A labels as gaps. Both y and z therefore belong to its other block meeting B. It follows that

    t₀ + t_y ≤ 1,      t₀ + t_z ≤ 1.

Thus t_x ≥ 4. Neither t_y nor t_z can be positive since applying the same argument to either would give t₀ + t_x ≤ 1. Consequently a source has t_x = 5, t₀ = 1 and its only rare completions are again the all-same placements.

**Unbalanced case.** Suppose δ > 0, reversing A,B if necessary. Every a is positive. With x alone on A, the blocker c must have y or z in its second block. Its gaps already include all of B, so it cannot have both y,z as gaps. Say y lies in the second block. Then m_B + a_z ≤ 1 by the obstruction to moving x. Hence m_B = 0, δ = 1 and a_z = 1. Applying this to each solitary gap shows at least two a counts are one. Since m_A = 1 and the eight counts sum to twelve, the only possibility up to naming the gaps is

    (a_x,b_x) = (5,4),     (a_y,b_y) = (1,0),     (a_z,b_z) = (1,0).

Consider a blocker c_y with y alone on A. Its second block must contain x and cannot contain z, since putting z there would give m_B + a_x ≤ 1. Thus z is a gap, as are all B labels. This forces |B| = 2. The opposite placement with x alone on B gives |A| ≤ 3, so |A| = 3 by n ≥ 8. For nonempty proper subsets U,W of A the two blockers therefore read

    c_y = yU | x(A minus U) | z | b | b′,
    c_z = zW | x(A minus W) | y | b | b′,     B = {b,b′}.

The unique omission with z alone on A must omit c_y, since x and y are then both on B. Similarly c_z is omitted when y alone is on A.

In all eleven omissions retaining both i and c_y, the c_y cut separates two labels of A, so it cannot split B. Its two B gaps go together, also in the twelfth omission by balance. Consequently the complementary placement counts of c_y are balanced, since neither of these two gaps can ever be solitary. In each of the five omissions with x alone on A, the full B side, including y,z, stays together on the yU side of the c_y edge. Indeed this edge separates two A labels and so lies inside the A hull. Therefore c_y has at least five all-same placements. The balanced case proved above permits at most two if it has any mixed placement at all. Hence all its gaps always go together. The same holds for c_z.

Now choose an omission with x alone on B. The c_y and c_z edges put B with x, hence expose the parts yU and zW respectively. They miss B and neither contains the other. Edge splits of a tree are compatible, so these parts are disjoint. Thus U and W are disjoint. In an omission with x alone on A the two edges instead expose x(A minus U) and x(A minus W). These overlap in x, neither contains the other, and their union misses B. Such edge splits cannot coexist. This excludes the unbalanced case.

### The targets cannot cover the sources

Each source i has exactly two rare completions. At least one of them targets a column that is not a source. Indeed the blocker d found for x alone on B must be omitted in the all-A placement. In each case above A has three labels, and these are exactly the gaps of d. In all eleven common omissions the two blocks of d separate some B labels. They cannot also split A, by the display of i. Thus the three gaps of d go together. By balance they go together also when i is omitted. Such a column has no rare completion. The same argument holds for the other rare placement whenever |B| = 3.

If there are s sources, covering all thirteen indices requires 2s ≥ 13. Covering the s sources requires every source to target another source with its remaining completion. Thus no source can have both base blocks of size three. All sources must have three gaps at n = 8, with |A| = 3 and |B| = 2.

The map sending each such source i to its all-A target d is injective. Indeed write B = {p,q}. The blocking d has blocks xq and yzp, up to the naming of p,q, and its gaps are A. In the five omissions with x alone on A, its xq block crosses the cut Ax | Byz. Therefore in d the three gaps A all go with xq. To see this directly, y,z and p all lie on the B side. The path from x to q uses the separating edge. The hull of yzp avoids that path. An edge separating the two d blocks therefore leaves the entire A side with xq for some choice of the d edge. By uniqueness it does so for every choice. Conversely in the five omissions with x alone on B, yzp crosses the cut Bx | Ayz and xq lies entirely on the B side. The same argument puts A with yzp.

For two sources with the same target d, their A sets coincide. Their five occurrences of the first type are subsets of the same six omissions of d, so some omission has both. The two cuts with four labels on each side and the common triple A must coincide. In a tree, two different equal-sized sides sharing three labels and whose union misses other labels would cross, which is impossible for two edge splits. Thus x is the same for both sources. Their five occurrences of the other type also overlap. The two three-label sides Bx now contain the same pair xq of d, so again they coincide. This determines B and hence the whole source column.

Thus there are at least s distinct nonsources, so 2s ≤ 13. Together with 2s ≥ 13 this is impossible by parity. This completes the proof.

## Scope

The reduction leaves k = 8,9,10,11,12 for a smallest obstruction to seven-locality. The elementary bound n ≤ 3k gives at most 36 taxa to consider. No new lower-bound matrix or certified numerical interval is asserted.
