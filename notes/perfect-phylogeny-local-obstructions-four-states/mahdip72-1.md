# Unseparated pairs in five-state perfect phylogeny

*Supplementary mathematical note for independent review by the [Left to Solve phylogeny team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states). Prepared with AI assistance. These are structural results. They leave the value of f(5) open.*

## Results

Suppose a complete family of partitions with at most five states per column is incompatible although every subfamily of at most seven columns displays. Choose such a family minimizing, in order, its number k of columns, its number n of taxa, and the sum of the numbers of states. All conclusions below concern this hypothetical minimum. No bound on n from a computer search is assumed.

A **gap** is a singleton state. Two taxa are **unseparated** when they agree in every column where neither has a gap. A taxon with only one gap is **private**. The results restrict how gaps can occur in an unseparated pair x,y.

| Gaps of the pair | Necessary condition |
| --- | --- |
| Each taxon is private | k ≤ 11 |
| Only x is required to be private | At k ≥ 13, forcing a cherry still permits a display after retaining the gap column of x, any one gap column of y, and all columns where both are in the same block |
| Each has exactly two gaps and one of those columns is shared | k ≤ 13 |

In particular, at k ≥ 14 an unseparated pair with two gaps each needs **four distinct gap columns**. If both gap positions coincided, one taxon could be deleted and then copied back next to the other. We also give a disconnection test for arbitrary numbers of gaps and a separate exclusion at k ≥ 9 for a column with two nonsingleton states and one singleton.

The starting points are [greenpendulum, PR 1284, §6](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1284) on minimality and mergers, [n8butcher-debug, PR 1319](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1319) and [the unseparated-pair theorem, PR 1368](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1368) for motivation. The two-block problem also appears in [PR 1359](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1359). See the desk contributions of ruben-deev (22224–22228) on the two anchors, incidence forests and six cells, and Tysxnj (22235, 22236, 22285) on the corrected gluing condition, the private-pair argument and its complementary witnesses at twelve columns. We use only single-marker gluing or explicit ordered joins. The proofs below do not require the unrestricted gluing assertion withdrawn in note 22235.

The new steps include a blocking-state argument and three terminal constructions in §2, a one-sided version of the six-cell reduction and ordered cuts in §3, and a split-count and projection argument for a common gap in §4. Section 1 gives elementary tools and the one-gap exclusion (desk 22548). Section 5 gives a linear bound on cuts.

## 1. Displays, cuts and mergers

A **block** is a nonsingleton state. Use trees with distinct labels on leaves. The hull of a set is its minimal spanning subtree. A display requires distinct state hulls of each column to be vertex-disjoint. This is equivalent to the connected-state definition, since disjoint hulls can be extended through unassigned vertices one edge at a time. Leaf attachment and binary refinement preserve the condition. A projection onto a path is its nearest point. A state whose hull avoids the path projects to one point. The bridge of two disjoint hulls is their unique connecting path, including its endpoints.

Every proper subfamily and every proper taxon restriction displays by minimality. A column with at most one block imposes no constraint, so every column has at least two blocks. An **omission** means deleting one column of the original family. When an event is possible in an omission, existence of a single display witnessing it suffices. Counts of omissions refer to distinct deleted indices.

A split is **exposed** if some edge separates its two parts. At most one state per displayed column can cross it. To mark one side, replace the opposite side by a leaf carrying that unique crossing state, or a new singleton if none crosses. If no state crosses, a state has been lost on the discarded side, so the number of states does not increase. A display with that edge gives two marked displays by cutting. Conversely, when no column has two crossing states, connect the two neighbors of the removed markers by an edge. Only the crossing state can use the join in each column, and its marked paths allow that. A related one-leaf operation joins several trees at a common marked taxon when all other states are private to the individual pieces. Attach the old marker neighbors at a common fork with a new marker leaf.

We use juxtaposition to denote union. A column written xU | y | … has the block consisting of x and the labels of U, a singleton y and the remaining states. In each section we specify the local letters for blocks and cells.

* Merging a gap with one particular block in its column is possible in at most six omissions that retain the column. This strengthens the constraint and decreases the number of states, so there is a bad subsystem of at most seven columns, containing the changed column and each admitting omission. In particular a column with two gaps at k ≥ 14 has exactly three blocks. Each gap can reach some block in every other omission, by extending the nearest block along the path to the gap.
* At k ≥ 9 a split into two sides of size at least two can occur in at most six omissions. If seven omissions expose it, no column has two states crossing it. Each side with a marker for the opposite side has fewer taxa and at most five states per column. The marker takes the unique crossing state, if present, and a new singleton otherwise. In the latter case at least one original state was entirely on the opposite side. If both marked tables displayed we could glue them. Thus some marked table has a bad set E of at most seven columns. The original columns E with the binary split added are incompatible, since a tree displaying the split restricts to a display with marker. These at most eight columns are fewer than k, so some at most seven already fail. They must include the split, by original 7-locality, and all exposing omissions, a contradiction.
* For k ≥ 9, fix unseparated taxa x,y. Every column is ordinary (an xy block), exclusive of type A (xU_i a block and y a gap), exclusive of type B (yV_j a block and x a gap), or joint (both gaps). A and B are nonempty, since otherwise one could delete one taxon and copy the other. Merging x,y into z with the occupied block or a singleton when both are gaps gives an incompatible table, since one can expand a cherry. Take an inclusion-minimal bad merged set S. Its size is at most seven by taxon minimality. If its size were seven, the original seven with the cherry split added would be an eight-column obstruction with all seven-subsets compatible, impossible at k ≥ 9. Indeed dropping the split uses original 7-locality and dropping any original column allows the merged display to expand. Thus |S| ≤ 6 and S meets both A and B, since without one direction we can copy the other endpoint in an original display. No display retaining S has an xy cherry.

Call S a **core**, meaning an inclusion-minimal obstruction after merging. In a display, a **cherry** consists of two leaves with the same parent in a binary tree. Merging an unseparated pair takes the common block when both are active and the sole active block when exactly one is active. In the case of two gaps the new label is a singleton.

### A move with two markers

Suppose each column has two distinguished leaves m,r in the same state or with at least one of the two singleton. If the other labels project to at most two points on the m–r path, merge the two leaves into a new label z, retaining whichever state is active. Attach z between the two projection sites or at the sole site, and remove the two old leaves. The common-state hulls only shrink on the old tree. For an m-only state, if it reaches the farther site the new route is contained in its old hull. If its other labels project only to the nearer site, extending past that site cannot reach another hull. A hull using the open segment would have to span both projection sites, already meeting the state at the nearer site. Reverse this argument for an r-only state. With no other labels the assertion is immediate. A merged display always expands into a near display by placing m and r in a cherry.

### Exclusion of a two-block column with one gap

**Claim.** If k ≥ 9, no column has the form i = A | B | x with |A|, |B| ≥ 2 and singleton x. There is no restriction on the number of blocks in the other columns.

**Two marked restrictions.** In any display retaining i, an edge separates its two blocks. The edge has x on the A side or on the B side. By the merger cap each choice occurs in at most six omissions of other columns, so each occurs in at least k − 7 ≥ 2. In particular each other column j occurs with i in a display of each choice. At most one j-state meets both A and B. If such a state exists, x belongs to it or is singleton in j. Otherwise one of the choices would put two states across the separating edge.

On the A side call the table on A + x + r obtained by marking B the **near table**. Call the table on A + z obtained by marking B + x the **far table**. Use symmetric names on the B side. The preceding crossing observation applies to all four tables. In each near column, x and r are in the same state or at least one is singleton. Its far column is obtained by merging them to z, keeping whichever state is nonsingleton when only one is. Thus a far display gives a near display by expanding z into a cherry. A split with x on B is possible exactly when far A and near B both display.

**Witnesses.** Strengthen i by putting x on B. This has a bad test of at most seven columns by state minimality. It contains the changed column. On the remaining at most six columns, the near B table displays. Indeed, the original test displays by seven-locality, necessarily with x on A, giving a far B display. Thus the far A table fails. Choose a minimal failing set S_A in that table, with |S_A| ≤ 6. Symmetrically obtain S_B. Their union contains all k − 1 remaining columns, since retaining both sets and i prevents either placement of x.

Call a column an A anchor if its x-state meets A and misses B. There is an A anchor in S_A. Indeed its near table displays with i by seven-locality. If no A anchor occurred, the far table would be obtained just by dropping x and renaming r. Each A anchor in S_A has at least two states on A + x, or its far column would be vacuous. The corresponding facts hold for B anchors in S_B.

**Three projections.** For each B anchor β in S_B, display i, S_A and β together, possible since there are at most eight columns and k ≥ 9. Necessarily x is on A. Take the marked A display and resolve it to be binary. Project each leaf of A onto the path from x to r at the attachment of its off-path branch. In β the state containing x also contains r. All A states of β therefore avoid that path, so each projects to a single point. There are at most three such states because β has at least two states on B + x and none of the latter meets A.

There must be at least three projection points. Otherwise reattach x and r as a merged marker z between the two points, or at the only point if there is one. Shared states only shrink on the old tree. For an x-only anchor touching the farther point the new route to z lies in the old route. For one touching only the nearer point the added segment is safe because any other hull using its interior would have to span both points, hitting the nearer point already occupied by the anchor. The same argument works from r. Singleton markings are harmless. This gives the impossible far A display. Thus exactly three projection points occur. By the same argument on B with any A anchor α in S_A, that α must have at least three B states and therefore exactly two states on A + x.

**The two conflicting columns.** In the chosen marked A display let U, V, W partition A by the three projection points in order from x toward r. Try to merge the markers at a new vertex strictly between the points of V and W. An r-only anchor cannot obstruct the move, by the same nearest-point argument. An x-only anchor reaching V or W cannot obstruct it either. If it reaches V but not W, any other hull using the added segment would already meet it at V. Hence failure requires an A anchor α in S_A meeting only U and a different state spanning V and W. The latter cannot meet U. Since there are only two states on A + x, its far column is exactly zU | VW.

Try instead strictly between the points of U and V. The symmetric move forces a column γ in S_A whose r-only anchor meets W and whose other state meets U and V. After merging to z this conflicts with α. Choosing one taxon from each of the three indicated intersections gives two different quartets on the same four leaves. Thus |S_A| ≤ 2. Symmetry gives |S_B| ≤ 2, contradicting |S_A ∪ S_B| = k − 1.

This excludes this column type even when its singleton is also a gap in other columns. The private-gap lemma of PR 1284 §6 alone does not cover that case.

## 2. A private unseparated pair forces k ≤ 11

**Theorem.** In the minimum family, if two private taxa are unseparated then k ≤ 11.

The intersection graph of the state hulls of two displayed columns is a forest. Root the tree. On a putative cycle take the hull whose vertex nearest to the root is deepest. Both neighbors on the cycle must contain that vertex, contradicting disjointness within one column.

Suppose for a contradiction that k≥12. Let x,y be private and unseparated. Their singleton columns
must be distinct, since otherwise after deleting one **taxon** one could
copy the other. Write

    A = xU | A residuals | y,      B = yV | B residuals | x.

Here U,V are nonempty. Every ordinary (other) column has an xy state.
Put R = taxa other than x,y. A residual avoids x,y. Write A0=xU,
B0=yV, and use A0,B0 also for their hulls and their versions after
merging x,y into z. The literal graph has A,B states meeting R as
vertices, with an edge for each nonempty intersection on R, called a
cell. Let a,b≤3 count the residuals of A,B, including singletons.

### Reduction to the forced case

Here are details of the earlier desk reductions to specify exactly what
is used. A fixed merger of a singleton into a nonsingleton state of its
column is possible in at most six omissions of other columns. The
strengthening is incompatible and has fewer states, so an incompatible
subset of size ≤7 must include the changed column and every admitting
omission. This is PR 1284 §6.

Merge x,y to z taking both anchors and the ordinary shared states. A
minimal incompatible subset S exists since a display expands to a cherry.
It contains A,B (in the absence of either the free taxon can copy its
partner) and has size ≤7 by minimality. Equality would give a smaller
8-column example consisting of the seven originals and the binary split
xy versus R. Dropping the split permits the original restriction and
dropping any of the seven permits a cherry. Thus |S|≤6.

In any original display retaining S the anchors are disjoint, since at
an intersection on the oriented x–y axis we could place a cherry. Let p
be the last A0 point and q the first B0 point. Then p<q and U,V are
disjoint. Every ordinary residual avoids the axis, so all its labels
have the same projection onto it. The residual cliques of S give a
U–V path on R. Otherwise each component plus x,y displays and admits a
cherry since at least one anchor is absent there. Merge and glue at the
single leaf z, with each residual confined to its own component.

Along each such path the first step going from projection ≤p to >p
is a B residual meeting p and changing A state. In particular its
literal degree is at least two. An additional contact within the
literal component of A0 would create a cycle, so the crossing B vertex
must be adjacent to A0 or outside its component. Call a B step with
these properties eligible. Interchange A,B and reverse the orientation
for the analogous test at q. Any B residual hitting p permits moving x
to a new pendant at p and including it in that B residual. On the old
tree the A0 and ordinary shared hulls can only shrink.

The anchors are literally disconnected. Otherwise the first B neighbour
of A0 on their literal path must meet p in every display retaining A,B
with disjoint anchors, by the forest property. If the anchors intersect,
the literal path and that intersection would form a cycle (literal direct
contact was already excluded). Thus this merger is possible in all k−2
other omissions, impossible.

For clarity, here is the six-cell argument of desk notes 22227–22228 and 22236. For S contained in D, if k−|D|≥7, every residual U–V path in D
must use at least two distinct eligible B residuals and two distinct
eligible A residuals, by the merger bound. Suppose first that every
path in S has this property, regardless of k−|S|. Counting literal
degrees gives at least a+3 and b+3 edges but at most a+b. Equality
forces a=b=3 and two paths with the anchors at ends. Both have length
three. Indeed, a component of length one or two has no degree-two
vertex of its anchor's colour. Both such vertices then lie in the
opposite component, where only one can be eligible for the opposite
anchor. The six cells in order may now be written

    A = xU | PQ | T | NV | y,      B = yV | NT | Q | UP | x.

The components break between Q,T. The path test permits only Q–T as
an ordinary intercell edge in S. Any other bridge, or a same-side
shortcut in conjunction with this bridge, saves one of the four
required eligible steps. Within-cell travel is ineligible. A bridging
column c must contain another label in its xy state since U,P,N,V
otherwise require four more residuals besides the bridge. After merging,
A,B,c already fail. At the least common ancestor of R rooted at z all
three z states are present, while the connected residual cliques cover R.
Therefore |S|≤3. Apply the same path test to S plus each ordinary d.
All ordinary residuals lie within U, P, Q∪T, N, V.

For completeness the reduction of desk note 22228 now gives a contradiction.
On x,y,Q,T keep the ordinary restrictions and replace A,B by
xQ | T | y and yT | Q | x. Every seven columns display by retaining
the original A,B and the requested ordinary columns. The hull xQ lies
inside the union of xU,UP,PQ, all avoiding T. The reverse statement
holds for yT and Q. By fewer taxa this smaller table displays. Insert
U then P moving inward along the pendant x edge, and V then N along
the y edge. Each inserted piece uses the ordinary restrictions with
one x or y marker. Ordinary residuals stay in their pieces. The PQ
route inside the old tree follows xQ and NT follows yT, while UP and
NV remain in the new outer portions. This displays F.

Thus some path in S has exactly one distinct eligible state on one
side, say B residual β. Consequently k−|S|≤6, so k=12 and |S|=6.
In every original display retaining S, β meets p. Put E=F minus S,
six ordinary columns. The only possible ≤7 incompatible witness for
moving x into β in B is the modified B and E, since all six outside
omissions admit this merger. Call this seven-column witness W.

We will use two kinds of displays.

* **Type I.** Omit any one member of E in the original family. These
  displays retain S and have β at p.
* **Type II.** In the merged family keep A,B,E and all but one ordinary
  helper of S. Such a display exists with any prescribed single ordinary
  column retained. To see this, compress the single-eligible path by
  contracting A states on R. Use a simple path among the resulting ≤4
  states from U to one meeting V, with links taken from the original
  path. Lift by internal A-residual steps, choosing the initial U label
  freely. At least one of the ≤3 links must be B by the crossing test.
  Hence at most two ordinary helpers are needed, and β is the only
  eligible B state. Omit one of the four helpers outside these and the
  prescribed column. Disjoint anchors would now force the merger into
  β, contradicting W since E is retained. Thus the anchors meet, and
  we may merge at their overlap on the axis.

### A complementary witness forces a blocking state

The following steps are the new argument. First W stays incompatible
after deleting y. Take a taxon-minimal incompatible restriction of W.
All seven columns remain essential. Every taxon in that restriction
must be a singleton somewhere by the gap lemma of PR 1284 §6. Its
proof works here with seven columns. For a taxon having no gap, the
cliques of all states avoiding it are connected, by gluing at that
taxon. Every colour is essential to connectivity by examining the two
branches at the taxon's neighbour in a binary display omitting that
colour. Contracting one colour's cliques leaves at least seven vertices,
so its state at the taxon has size at least four. Deleting a leaf of a
spanning tree keeps connectivity and all those states nonsingleton,
contrary to the same branch test.

If both x,y survived this restriction, one would be a singleton in
the changed B because every other column contains them together. That
singleton could copy the other after deletion. Deleting x always permits
a display, since the changed B then agrees with the original. Thus the
restriction excludes y. Relabel x to z. The resulting incompatible
family has the six ordinary columns of E with marker z, and B with
z added to β and V now a residual.

On R put cliques on the B states (including V) and **all** ordinary
residuals, including the helpers of S. The component C of β misses V.
Indeed a path between B states needs at most three ordinary links after
contracting the ≤4 B states. Retain it in a type I display. Starting
from a β label, projections belong to the interval of β on the axis.
An ordinary step preserves projection. No other B state can change it
from such a point, since its hull would meet β. Reaching V is impossible.
The same argument gives an additional fact. For any other B state γ
in C, there is a type I display in which γ misses the axis entirely.
Retain a short path from β to γ. The entry projection in γ lies in
the β interval, so even a single axis contact by γ would intersect β.

The incompatible marked family just obtained already fails on C plus z.
Every other component plus z displays by the original restriction
without y, since its B state at z is a singleton. If C also displayed,
gluing at z would work because residuals stay private. Consequently
in **each** type II display the path from z to the original β hull
must encounter another B residual γ in C. Otherwise extend β to z
after restricting to C plus z, obtaining the forbidden display. Call
γ a blocker. Its hull separates z from every label of β.

### Both sides are forced, with a unique residual of degree at least two

Let h count the A residuals of literal degree ≥2. At q we need h≥1.
In a type II display the intersection forest includes the literal
graph and the additional edge A0–B0. Counting on the A side gives

    a + h + 2 ≤ a + b + 1,     hence h ≤ b − 1.

Equality is impossible. It would force the intersection graph to be
a tree with exactly the literal edges and A0–B0, A0 of literal degree
one, and every A residual of degree ≤2. If β met U the blocker would
also meet A0 along the route z to β, contradicting the degree of A0.
Otherwise β lies outside A0's literal component because it contacts A0
in type I. Thus it is in B0's literal component.

The path from z to β in the type II display lies in the union of the
hulls on the literal path B0 to β. Its blocker γ must intersect an
interior A hull there. As every such A vertex has degree two with
no extra contacts, γ is itself an interior vertex of this literal
path. Choose the type I display in which γ misses the axis, as above.
Both ends of the literal path hit the axis, and the path is induced
in the hull intersection forest. Every interior hull must therefore
meet the axis. Indeed the axis segment between the two end contacts
lies in their connected chain, and skipping an interior hull would
disconnect the chain. This is a contradiction.

It follows that 1≤h≤b−2, hence b=3 and h=1. The sole A residual α of
degree ≥2 is forced at q in every display retaining S. Repeat the
complementary witness and blocker argument with A,B exchanged. We
obtain a=3 and β is the only B residual of degree ≥2. Thus both
blockers are available in every type II display. The A blocker belongs
to the α component of the graph of A states and all ordinary residuals,
which misses U.

### Cells and ordinary links

Each of the two B residuals different from β is contained in a single
A state, and symmetrically for A. At least one such B residual is
contained in U. This is immediate if U misses β. Otherwise the blocker
of β meets A0 on the path from z to a label of U∩β. Since the blocker
is contained in one A state, that state must be A0. Likewise at least
one A residual different from α is contained in V.

Form a graph J on literal cells with an edge if an ordinary residual
of **any** column connects the two cells. There are at most six cells,
so any simple path can be retained in a type I display, using at most
five of the six outside columns. A path starting at a U cell cannot
reach an α cell or a V cell. Ordinary links preserve projection, and
travel within a cell cannot cross from ≤p to >p. Every α label
projects strictly after p since α meets q and avoids A0. The reversed
test forbids a path from V to any β cell.

We now give the complete list of possibilities. Capital letters for
cells denote nonempty sets of taxa. Juxtaposition denotes union.
The states below are written **after** merging, so the two separate
singletons are omitted.

#### Case 1. No cell α∩β

Since at least one A leaf residual lies in V, β can meet at most
one A leaf residual. Degree ≥2 forces β to meet U and one such leaf.
Symmetrically α meets V and one B leaf residual. Thus exactly

    A = zXG | QY | P | H,       B = zYH | XP | G | Q.

Here U=XG, V=YH, β=XP, α=QY. The blockers are G and H respectively,
by the preceding containment argument. The U–V path in S must connect
P to Q by an ordinary link. Indeed β,α are the only residuals of A,B
changing cells. The cell graph restrictions leave no other intermediate cell
between them. Thus all ordinary residuals stay in XG, YH, or PQ.

Every ordinary column c of S having a P–Q link has xy as its entire
shared state, and just one linking residual. To prove this, use a
type II display retaining c. The hulls β and α are disjoint, since
β–A0–B0–α is a path in the intersection forest. Take labels in P,Q
of the linking residual and let w be their median with z, the common
point of the three pairwise paths. The route from z to P lies in
A0∪β, the route to Q in B0∪α. Hence w lies outside both β and α,
and the route from z to **each** β or α label passes w. G blocks
the route to β and avoids B0∪α (it is contained in A0). Similarly
H blocks the route to α and avoids A0∪β. Thus every z-to-label route
passes w. The linking residual contains w, so c's state at z can
contain no other label. Two linking residuals would both span the
bridge of β and α.

We construct a merged display of S. In a type I display a P–Q link
has common projection t in the intervals of β and α, so p<t<q.
The whole P hull lies off-axis at t since it avoids α, and the
whole Q hull similarly avoids β. Each forms a pendant part.
For instance the route from Q to the axis lies in α, avoiding P,
and all other labels project outside t. Thus an edge separates P
from the rest, and likewise Q. Keep the two corresponding marked
trees, with a marker for each outside attachment. The marker carries
the unique crossing state in each column if one exists, otherwise
a singleton. These marked trees display by cutting the exhibiting tree.

Use separate marked pieces for XG and YH by restriction, placing
their attachment leaves at p and q respectively. At p the leaf can
mark A0, β and every ordinary shared state, since these all contain p.
At q it marks B0, α and the shared states. Put these pieces on the
following skeleton (letters for pieces indicate their attachment).

    XG       YH
      \     /
       u-v-w
      /  |  \
     P   z   Q

Thus A0 follows z to XG and α joins Q to YH. The B routes are the
reverse. Within-piece residuals remain private. The only ordinary
residuals joining pieces are P–Q links, at most one per column and
only when the shared state is just z. All other interpiece routes
of an ordinary column belong to its shared state. This displays S
after merging, impossible.

#### Case 2. The cell Z=α∩β exists and one anchor has literal contact

Both anchors cannot have the contacts U∩β and V∩α since they are
literally disconnected. Suppose U meets β and V misses α. In a type
II display the blocker of α meets the route from z to Z contained
in A0∪β. It avoids A0, so is an A leaf residual contained in β.
Another A leaf is in V. Since α has degree ≥2 and misses V, one B
leaf is in α and the other in U. We get

    A = zXG | ZQ | P | H,       B = zH | XZP | G | Q.

The blockers are G for β and P for α. The latter belongs to the
α component of the A-state graph with ordinary links, so it cannot
connect in J to U. The cell graph tests now leave only XG, ZP, QH as possible
parts for ordinary residuals. The U–V path in S requires a Q–H link.

Every such linking column c of S is again pure at xy with just one
linking residual. Retain c in a type II display. For linked labels
in Q and H let w be their median with z. The z–H route lies in B0,
while the z–Q route lies in A0∪β∪α. The latter union misses H,
and B0 misses β and α. The z–Q route must pass β since A0 and α
are disjoint. Hence w is before the connected union β∪α on that
route and before H on the other. G blocks the route to β and avoids
B0. Thus again every z-to-label route passes w. Two linking
residuals would span the same bridge between Q and H.

In a type I display a Q–H link projects to t in α and B0, so t≥q.
Q avoids B0 and H avoids α. As all other R labels project strictly
before q, Q and H are pendant parts by the same argument as in case 1.
Use their marked trees. Attach XG with a marker at p and ZP with one
at a common axis point of β and α, available by projecting a Z label.
The latter marker carries β, α and the ordinary shared states.
Use the skeleton

    z   XG   ZP
     \  |   /
      v-u-w
     /     \
    H       Q

The A routes are z to XG and ZP to Q, the B routes z to H and XG
to ZP. Ordinary crossings are safe exactly as in case 1. Again the
merged S displays. The reversed case is symmetric.

#### Case 3. Z=α∩β exists and neither anchor has literal contact

Degree and containment now force

    A = zG | ZQ | P | H,        B = zH | ZP | G | Q.

The U–V path in S and the cell graph tests require G–P and Q–H ordinary
links. Thus Q is in the component of V in the B-state graph with
ordinary links, so cannot block β. Similarly P cannot block α.
The two blockers in a type II display must be G,H. Both meet the
path from z to a Z label. G cannot occur first since B0=zH avoids
G, nor H first since A0=zG avoids H. This is impossible.

All cases contradict k≥12. The bound concerns private unseparated
pairs only.

## 3. Repeated gaps on one side

Suppose k ≥ 13, x is a singleton only in B, and y is a singleton in one or more other columns A_i. Suppose x,y agree everywhere else. Write

* B = yV | x | …,
* A_i = xU_i | y | …,
* an ordinary column has a shared xy state.

Juxtaposition means union. All U_i,V are nonempty. Merge x,y to z, taking each nonsingleton state. As before, a core is a minimal incompatible subset after this merger.

**Theorem.** Every core contains B and at least two of the A_i. Equivalently, for each i, the subfamily consisting of B, A_i and all ordinary columns admits a cherry x,y.

**Corollary for exactly two singleton columns of y.** Every core contains B and both of these columns. In particular, after omitting either singleton column of y the whole remaining family admits a cherry x,y.

This does not rule out a family in which every core uses multiple A_i.

Suppose for a contradiction that a core uses just one A_i. Write A = A_i and U = U_i. We first force a partition of the remaining taxa into six nonempty sets with

    A = xU | PQ | T | RV | y
    B = yV | RT | Q | UP | x.

Every ordinary state avoiding x,y will be contained in one of U, P, QT, R, V. Some ordinary column c bridges Q and T by such a state, and A,B,c already form the core. Every further A_j has at most one state crossing each of the four cuts with sides

    xU,   xUP,   yVR,   yV.

The key is that every omission outside the core admitting x joined to TR also admits x joined to UP. This contradicts the merger cap.

### Incidence graph

Orient the axis from x to y in each original display. Denote the last point of xU_i by p_i and the first point of yV by q. A projection is the attachment point of a leaf on the axis. Ordinary residual states (those avoiding x,y) have constant projection. In any display with A_i,B, if p_i ≥ q, one may move y to a new pendant at q and merge it into xU_i. Indeed the old yV and ordinary shared hulls only shrink on the old tree, while all further A_j have y singleton. The same move works for any A_i residual whose hull contains q.

For each A_i the literal incidence graph of the A_i and B states meeting the remaining taxa has the two anchors xU_i and yV in distinct components. To see this, the bipartite hull intersection graph in any display is a forest. Root the tree and on a hypothetical cycle pick a hull whose nearest vertex to the root is deepest. Both neighboring hulls contain that vertex, contradicting disjointness. A direct literal anchor edge therefore forces the same anchor merger in every omission retaining A_i,B. A longer literal path forces the anchors disjoint by the forest property, so p_i < q. The union of its intermediate hulls connects the two anchors and contains their bridge, in particular q. Only the fixed A_i neighbor of yV on the path can contain q by the forest property. Either case contradicts the merger cap.

### One-sided path argument

Fix a core S with just A among the A_i. Write p = p_i. In every original display retaining S one has p < q. Otherwise the two anchors intersect on the axis and a cherry can be attached there after restricting to S.

For any set D of at most six columns containing S and no further A_j, put cliques on all residual states of D on the remaining taxa. This graph has a U–V path. Otherwise on each component plus x,y the original restricted columns display and admit a cherry since one of U,V is absent there. Merge and glue at z. Only the states of z extend between components, contradicting S.

Label each step of a U–V path by its witnessing residual. Count as eligible at q an A step changing B state, whose A vertex in the literal graph is adjacent to yV or outside its component. Every path must use at least two distinct eligible A states. In any omission outside D the path must go from projection < q to ≥ q. An ordinary step cannot do this. A B residual avoids q. A crossing A step changes B state since two labels of one B residual would force it through q. Its hull contacts yV and so satisfies the literal forest condition. A unique eligible state would therefore receive y by the move to q in at least k − |D| ≥ 7 omissions. Further A_j are harmless for this move.

Let a,b ≤ 3 be the residual state counts in A,B, including singletons. The literal forest has at most a+b edges since the anchors are disconnected. Summing degrees on the A side gives at least a+3 edges. Consequently b = 3, the forest has two components, xU has degree one, two A residuals have degree two, and all other A vertices have degree one.

Contract each B state on the remaining taxa, including V, and keep links furnished by A residuals and ordinary residuals. All U lies in a single B residual β1. Take a simple path from β1 to V and lift it back using internal B steps, starting with a U label. It must use two eligible A links and at least one ordinary link by literal disconnection. There are just four B vertices, so it uses all four, with exactly these three links. Its first link must be A. Otherwise the first of two consecutive final A links is in the component of yV but is not adjacent to yV (its degree is two). This contradicts eligibility.

At p, crossing from projection ≤ p to > p requires a B residual changing A state and adjacent to xU or outside its literal component. Call such a step eligible at p. The lifted path starts with an eligible β1 step, from U to a label in the first A residual. If β1 is its only eligible B state, this first step crosses p. No further step can cross back, since β1 is never used again. Both remaining B residuals have labels strictly after p on the path and their hulls avoid p, so all their labels project strictly after p. The same holds for yV. **Extend β1 to x along the axis without moving x.** This preserves every further A_j. The fixed merger in all omissions outside D is impossible.

The link order A,A,ordinary would put both other B residuals in the component of xU without adjacency to xU, leaving only β1 eligible. Hence the order is A,ordinary,A. List the B vertices as β1,β2,β3,yV. The first A link joins β1,β2 and the second joins β3,yV. Only β3 can supply the required second eligible B step. Its label at the ordinary link must be in a different A state from the second A link. This requires the third A residual, of degree one at β3. This exhausts all vertices and edges and gives exactly the six cells in the statement, with β1 = UP, β2 = Q, β3 = TR. The ordinary link runs from Q to T.

### Shortcuts and the small core

In cell order U,P,Q,T,R,V, the four literal intercell steps are UP, PQ, TR, RV. An ordinary link across the middle other than Q–T or Q–R would give a path saving at least one A step, impossible. A Q–R link instead gives the path U–P–Q–R–V. It still visits every B vertex, but β3 no longer has a step changing A state since its incoming R label already belongs to RV. Thus β1 is the only eligible B state at p, giving the forbidden merger by extension to x. With the Q–T link, ordinary shortcuts on either side skipping PQ or RV are excluded by the two-A-step requirement. Travel inside a cell never crosses p or q since both literal states are shared.

An ordinary U–P link would put a P label at projection ≤ p. All of PQ would then project ≤ p as its hull avoids p. Only RV could cross q on the path via the Q–T bridge, forcing the fixed y merger. An ordinary T–R link would leave just β1 eligible at p on the path using it and the Q–T bridge. The same extension of β1 to x works, since both other B residuals meet the tail after this first step. This excludes all remaining shortcuts.

Choose the bridging column c in S. Its xy state contains another label. Otherwise c needs four distinct residuals for U,P,R,V in addition to the bridge and the xy state. After merging, A,B,c alone fail. Indeed root at z and take the lowest common ancestor of all remaining leaves. Each z-state has another leaf, so its hull uses this ancestor. All residual states must stay in single child branches, impossible since the four literal residual steps and the bridge connect all remaining labels. Thus S = {A,B,c}. Applying the argument with D = S plus any ordinary column extends the shortcut exclusions to every ordinary column.

### Two extreme displays

In any omission outside S, x can join only UP or TR in B. Joining yV would allow a cherry on S, and joining Q creates a literal cycle through xU, UP, PQ, Q. Similarly y can join only PQ or RV in A. Joining xU permits a cherry on S and joining T creates a cycle through yV, RV, TR, T. Each of the two alternatives on either side works in at most six omissions. Hence k − 3 ≤ 12 and each alternative occurs in at least k − 9 ≥ 4 omissions outside S.

In a display with y joined to PQ, all U,P project strictly before q since UP avoids yV and U projects at or before p. The enlarged PQ hull therefore contains q. All R,V project at or after q since RV avoids q. The same is true of T by TR avoiding q, and of Q by the ordinary Q–T link and the Q hull avoiding q. This exposes the split xUP | rest. Within that side the split xU | rest is also exposed, since the hull of xU avoids PQ, which connects P to a leaf outside xUP.

Interchanging x,y and A,B and reversing the cell order gives both splits yVR and yV in a display with x joined to TR. This symmetry only concerns A,B,c and the displayed tree. It makes no assumption about the extra gaps. Each further A_j is present in some display of each kind. Two states crossing the same exposed split are impossible, proving the crossing bound.

### Additional columns and their left-side states

Write Z = UP. In any of the extreme displays outside S with x joined to TR, the following stronger projection facts hold.

* R and V project strictly after p. The enlarged TR hull contains the entire axis from x to p.
* All Z projects to the single point p. Indeed UP avoids the enlarged TR and contains U with last projection p. Any different projection would force the connecting path through p.
* All Q projects to p since PQ contains P and avoids the xU hull at p. The ordinary bridge gives a T label with that projection. All T then projects to p since the T hull avoids xU.
* Each retained A_j anchor contains p. Its non-x part is nonempty and disjoint from V by literal disconnection. Hence it has a label in Z,Q,T or R, with projection at least p. No A_j residual can join a label in Z,Q,T to one in R,V.

These conclusions hold for any particular A_j in at least one such display since there are at least four distinct admitting omissions outside S.

Consider an extra A_j with a residual crossing the cut xZ. Its anchor is xH with H a nonempty proper subset of Z, since at most one state crosses the cut. In its literal graph with B, the component of UP cannot contain yV by anchor disconnection. Nor can it contain TR. Otherwise a display merging x into TR while retaining A_j would add an edge from xH to TR and make a cycle, as xH is adjacent only to UP before that merger. Thus the crossing residual joins Z to Q, and their literal component is separate from TR and V. That component needs at least two A_j states. Since no residual can join T to R or V by the projection facts, at least two more states are needed for T,R,V. With the singleton y this exhausts the budget. The column therefore has the form

    G_H = xH | (Z minus H) Q | T | RV | y.

Include A itself as G_U. All these H sets are nested by inclusion. Otherwise the literal incidence graph of two such columns has a four-cycle witnessed by x, Q and the two differences. Let M be the largest of them. In particular M is a proper subset of Z.

For any G_H the triple G_H,B,c fails after merging, by exactly the lowest-common-ancestor argument above. Its four literal residual steps and the Q–T link connect all remaining labels, and each merged anchor contains another label. In particular p_H, the last projection of H, is strictly before q in every original display retaining that triple. Also the two extreme-display arguments apply to this triple. For clarity, in omissions outside the triple the only possibilities for y in G_H are its second block and RV by the same literal cycle and cherry exclusions. At least four omissions allow the second block, yielding the exposed cut xH. In particular there are at least four omissions exposing xM.

Now consider every remaining A_j whose anchor xH satisfies H ⊆ M. It has no state crossing xZ, by the classification just made. It needs at least two states on xZ and at least two more on Q,T,R,V by the projection facts. Hence it has the form

    E_H = xH | (Z minus H) | QT | RV | y.

The sets H from all G_H and E_H columns together form a chain. Each is contained in M, and each second state contains the nonempty set Z minus M. Two incomparable H sets would give a four-cycle witnessed by x, a label of Z minus M and the two differences.

All other A_j have anchors reaching outside xM. In each of them only the anchor can cross xZ, if any state does. Furthermore **only its anchor can cross xH for every H in the chain**. For G_H this follows from the exposed xH cut in an omission retaining A_j. For E_H with H = M the same argument uses G_M. For E_H with H strictly smaller than M, take a display exposing xM and retaining both E_H and A_j, possible by the four omissions. The second E_H state Z minus H and the A_j anchor both cross this cut, so their hulls meet. If an A_j residual also crossed xH, it would meet H and Z minus H, since it cannot leave Z. Its two contacts, the contact just established and the common label x give a forbidden four-cycle in the hull intersection graph.

### Ordinary residuals respect the entire chain

No ordinary residual can join H to Z minus H for any H in the chain. Suppose an ordinary column d furnished such a link. In a display retaining B,c, G_M, the column G_H or E_H defining H, and d, write p_M and p_H for the last projections of M and H. Then

    p_H ≤ p_M < q.

The ordinary link puts a label of Z minus H at projection at most p_H. The second state of the column defining H contains all of Z minus H and avoids the xH hull. Hence all of Z minus M projects at or before p_M. The second G_M state contains this nonempty set and Q, and avoids xM. Thus Q projects at or before p_M as well. By the Q–T link in c some T label projects strictly before q. The TR hull avoids q, so R also projects strictly before q. The RV hull of G_M therefore contains q. Moving y to q allows its merger into RV in G_M for every omission outside the listed set of at most five columns, contradicting the cap.

### The left marked display

The cut with left side xZ has at most one crossing state per column. A marker represents all leaves on the opposite side. In each column assign the marker its unique crossing state or a fresh singleton if none crosses. Two compatible marked pieces can be joined by removing the two markers and connecting their former neighbors. Only the crossing state can extend across the new edge in each column. The same construction along a sequence of pieces is valid when each successive cut has this property. A spanning state uses both markers in each intervening piece, so no unrecorded residual intervals are identified.

On xZ and a right marker, strengthen B by joining x to Z. This marked left piece displays even with every column retained. Indeed the distinct sets in the chain are

    H_1 ⊊ H_2 ⊊ … ⊊ H_s = M.

Decompose xZ into the ordered pieces

    x H_1  /  H_2 minus H_1  /  …  /  M minus H_(s−1)  /  Z minus M,

using just xM and Z minus M if s = 1. The final piece keeps the original right marker as well as its left marker. Mark each intervening cut xH_i by the rule above. Ordinary residuals stay inside single pieces by the preceding argument, so all their markers belong to the shared state. Each G_H or E_H has just one block at most on any piece after marking. Its left block xH and its opposite block occupy disjoint consecutive groups of pieces. The strengthened B is trivial on this side.

For any other A_j, at every internal cut only its anchor crosses, and at the final right marker the anchor crosses or the marker is singleton. Display the first piece by taking its original restriction and adjoining an ordinary twin of x, copying x also in these A_j. On every later piece start with the restriction to its labels plus x as left marker, and adjoin a twin of that marker for the right one. In each such A_j the new twin copies x or takes a singleton as prescribed. These restrictions display by fewer taxa. All remaining columns on these pieces have at most one block and impose no constraint. Joining the marked pieces gives the claimed left display.

### The same omissions admit the other merger

Take any omission outside S admitting x joined to TR and fix such an extreme display. On the right side of the cut xZ, keep Q,T,R,V,y and use x as the marker. In B return x to a singleton, as required for the right side of the strengthened block xZ on the left. All ordinary columns and all columns other than G_H have exactly their original right restriction, since any crossing of xZ in them uses the x-state. For each retained G_H the required right column is

    xQ | T | RV | y.

The hull of xQ lies in the connected union of the original hulls of xH, Z and (Z minus H) Q. This union avoids T by G_H, B and G_H respectively. It avoids RV as well. The first and third hulls avoid RV by G_H, and the Z hull projects to p whereas RV projects strictly after p in the extreme display. Thus the marked right side displays. These arguments also cover A = G_U.

Joining to the left display, with the omitted column discarded, gives a display of this very omission with x joined to UP. Every omission outside S admits one of UP and TR, and we have just shown that all of them admit UP. There are k − 3 ≥ 10 such omissions, contradicting the merger cap of six. This proves the theorem.

## 4. Two opposite exclusives and a joint column

In this section let R initially denote all labels except x,y. Assume k ≥ 14 and one exclusive column in each direction, denoted

    A = xU | y | ...       B = yV | x | ... .

Joint columns other than the specified J are allowed in the following bridge lemma. Fix a joint J, whose three blocks partition R. In every display retaining S the anchor hulls xU and yV are disjoint. Otherwise reattach x,y as a cherry where their initial and terminal portions overlap on the x–y path. Ordinary xy hulls only shrink, and all joint x,y states are singletons. Thus U,V are disjoint. On the oriented path write p for the last point of xU and q for the first point of yV, so p precedes q. Projections of U are at or before p and projections of V at or after q.

Whenever a fixed J block contains p in all displays retaining a set D containing S,J, the merger of x into that block is available in every omission outside D. Indeed slide x up to p by attaching a new pendant there and pruning its old leaf. The A and ordinary hulls can only shrink on the old tree, x is a gap in B and all joints, and the chosen J block can extend to the new leaf. The analogous statement holds at q. Thus when k−|D| ≥ 7 neither fixed contact is possible.

No J block meets both U and V, by applying this observation with D = S ∪ {J}. A state of A cannot join a J block meeting U to a J block meeting V. To see this, call the two blocks I and T and the state W. It is a residual state, since xU misses T. The hull intersection graph of A and J is a forest in any common display. Indeed on a putative cycle, root the tree anywhere and choose a hull whose point nearest the root is deepest. Both its neighbors contain that point, impossible. The literal path xU–I–W–T prevents T from contacting xU. The connected union of I,W,T joins a U label to a V label and must contain p. Only I can contain p, since W misses xU. This contradicts the contact count. The symmetric argument excludes such a state of B.

**Bridge lemma.** Let J have blocks I,T,K where I meets U and T meets V. Suppose an ordinary column c has a residual state C meeting both I and T, with C missing K. This is impossible whenever

    k − |S ∪ {J,c}| ≥ 7.

The statement allows K to meet neither U nor V.

Set D = S ∪ {J,c}. In any display retaining D, C avoids the x–y path because the ordinary xy block uses it. Hence all its labels have the same projection t. If t ≤ p, the T hull spans [p,q], using its C label and a V label. If t ≥ q, the I hull spans [p,q]. The remaining possibility p < t < q makes both hulls contain t and is impossible. Both orientations must occur among the omissions outside D, since otherwise one fixed J merger occurs in at least seven omissions. In particular C misses U and V, since its labels can project to both sides in different displays.

Move x and y up to p and q in each display, which preserves the columns as above. The two new attachment points now belong to the spanning J hull. Let F be the xy block of c. In the orientation where I spans, F cannot meet T, since a path from its x attachment in I to a T label uses the bridge between the disjoint hulls I,T, already used by C. The opposite orientation shows F cannot meet I.

Suppose in any such display the K hull intersects the bridge between I and T. The path from either spanning hull to K includes a nonempty portion of that same bridge. Hence F also misses K, so F consists just of x,y. Every state of c other than C must now have its R labels inside one J block. Any path linking two J blocks would traverse a portion of the I–T bridge occupied by C. Besides C and F there are at most three states. They have to cover a U label in I, a V label in T and all of K. Thus K lies in one of those states. Its hull would meet C, a contradiction.

Consequently in every such display K is disjoint from the hull of I ∪ T. The moved endpoints attach inside that hull, so an edge separates K from every other taxon. Both sides have size at least two. This split is exposed in at least seven omissions, contradicting the split cap.

**Corollary.** If J is the only joint column, one of its blocks misses both U and V.

Otherwise, after exchanging x,y if needed, I,K meet U and T meets V. The residual states of S contain a path from U to V, where residual means avoiding x,y. Indeed, if no such path exists, on each component together with x,y the original S displays and permits a cherry. If U is absent x can copy y, and if V is absent y can copy x. Merge and glue at z, since all residual states are component-local. This would display the merged S.

Along the path some residual crosses from I or K into T. It cannot belong to A,B by the forest argument, nor to J. Rename I,K so it is an ordinary residual C of a column c in S joining I to T. If C also meets K, a projection t ≥ q forces both I and K to span [p,q], impossible. Thus T spans in all displays and the fixed merger contradicts the count. So C misses K, and the bridge lemma applies with |S ∪ {J,c}| ≤ 7.

### Extension when C also meets K

The same result holds if C also meets K while U is confined to I and V to T. Here K is neutral, meaning it meets neither U nor V. Keep the hypothesis k − |S ∪ {J,c}| ≥ 7.

As before the two orientations occur, and C misses U,V. In the T-spanning orientation the A anchor touches I (at U) and T (at p). The labels in C ∩ T and in V require two distinct A residual states, because their projections are at or before p and at or after q respectively. A path joining such labels would hit p. A label in C ∩ I requires a third A residual by the prohibition of an A state linking I to T. If the K hull met the I–T bridge, no A residual could run between distinct J cells, because the A anchor uses the entire bridge. No fourth residual is available for K. The reverse orientation gives the same contradiction using B. Thus K splits off as before.

### An exclusive column cannot forbid a placement

From here to the end of §4 assume J has a neutral block N, one avoiding both U and V. Reuse L,R for the other two J blocks, where U⊆L and V⊆R. No A residual can meet both L and N. The symmetric conclusion holds for B, R and N. This assertion allows any number of other joint columns.

Suppose for a contradiction that such an A residual exists. Say that x reaches a block of J when its hull can be extended to x without meeting another block hull of J. Reaching any block in any display counts that omission towards the merger cap of six. A path to the nearest hull shows at least one block is reached. Reaching N is impossible whenever A is present, as the strengthened J would have two separate A states connecting L and the enlarged N. Thus at most 6+6+1 omissions are possible. We have k=14, and each omission retaining J allows exactly one choice for x across all displays. Six allow R, six allow L, and only omission A allows N.

In each of the six R omissions, the R hull separates x from the L and N hulls. Indeed a path from x to the union of the three hulls must first meet R. Thus xU joins R to L. The residual joins L to N. The two bridges are disjoint, forcing L to meet the route between R and N. Call a block central if it meets the bridge between the other two. A block disjoint from their connecting hull is a leaf block. It can be separated by an edge when the gaps are ignored.

In these displays y reaches only R too. If y reached L or N, extend that block to y along an unobstructed path. Then x could be moved along x–y within xU to reach L. In detail, take the first point h of the L hull on the route from x to L. For y reaching N, the x–y path goes through h, since L separates R and N and the extension to y misses L. For y reaching L the x–y path either reaches h or branches off the x–h path before h. In the latter case the branch point lies on the unobstructed route from y to L, so itself has a free route to L. Moving x to the indicated point preserves all ordinary states by shrinking their common xy hulls, and preserves A and the gap columns. This contradicts the unique choice for x. Hence the six R omissions use all of y's R allowance as well. They expose N, which is disjoint from the route between R and L and from the attachments of the two leaves on the R side. They exhaust the split allowance of N.

In each of the six L omissions for x, the R split must be exposed. If y reaches L, then N cannot be a leaf block since the split for N has been exhausted. Hence N meets the L–R route, leaving R a leaf block. If y reaches N, R cannot meet the L–N route. Otherwise y could move along y–x within yV to R, as V⊆R, contrary to its exhausted R allowance. In either case the extensions to x and y avoid R and the R split is exposed. This exhausts its split allowance.

Finally omit A. We can copy x next to y. For the resulting cherry, both leaves reach only N, as otherwise x would have a second choice. Since R cannot be exposed, R must meet the L–N route. The unique reach of N makes every route from either gap to the exterior pass through N. Since N is a leaf block, an edge splits N+x+y from the rest.

Collapse the cherry to z and mark its side of this edge by r, with the unique crossing state in each column or a new singleton if none crosses. Column B has z,r in its marked yV state and has at least one other state on the exterior, since L misses V. The exterior state on L cannot also meet N because the yV state already crosses the split. In the original B the singleton x is separate. This leaves at most two B states on N. They avoid the z–r path and give at most two projection points for the N leaves. In each ordinary column the near marks z and r are equal or at least one is singleton. Otherwise its xy state meets N but not the exterior, while another state crosses N to L or R. This would forbid merging x in J into that exterior block whenever this ordinary column is present, contradicting its six admissions. Other joint columns have z singleton.

By the two-marker move of §1, merge z,r to one marker on the N side. Re-expand the joined leaf into the marker and the cherry. Glue back the unchanged exterior. To check the expansion when the marker and z were distinct, a singleton mark only has its own new pendant edge, and the sole nonsingleton marked state extends along the new branch. If neither was active the new leaves are unconstrained. The original J is displayed because its N labels are now separated from the exterior and both gaps are free. Now x lies on the connecting branch outside the N hull, so it reaches a nearest exterior block. This contradicts the unique N placement in this omission.

### A single joint column is impossible for k≥14

Assume J is the only joint column. The preceding bridge argument shows that J has a neutral block N. Write L,R for the other two, with U⊆L and V⊆R. No residual of any column joins L to R. For A,B this is the forest argument. For an ordinary column c the bridge argument needs |S∪{J,c}|≤k−7. This is automatic if J belongs to S. If not, S consists of A,B and ordinary columns. The two-plus-two path test and the six-cell argument of the private-pair proof through the least common ancestor step give |S|≤3. Indeed in this step the omitted-family displays may also contain J, which does not restrict moving the two endpoints. The residual paths tested here use only S.

A useful consequence is that at most five omissions retaining J admit a cherry. Such omissions all belong to S. If J∈S there are at most five of them, and otherwise |S|≤3.

### No ordinary obstruction to a placement

Suppose a state of an ordinary column c containing x,y meets a block H of J while another state joins H and D, a second block. Call the last block K. Merging either gap into D in J is impossible with c retained. Each gap separately must now have six H placements, six K placements and one D placement (omission c). We have k=14, and these choices are unique for each gap across all displays in each omission.

Whenever x reaches K, its only choice, K lies between x and H. The shared xy state thus joins K to H, disjointly from the second state joining H to D. Therefore H is central, in the sense that its hull meets the bridge between K and D. Both gaps are on the H or K side, so D is exposed. Indeed neither gap can reach D, so neither can lie on its side of the separating edge. The same holds when y reaches K. By the split cap of six the two sets of K placements coincide. In the six H placements both gaps are on the H side, D cannot be exposed again, so D is central and K exposed. Finally in omission c both reach only D, so K must be central and the enlarged D+x+y is a leaf part.

In every placement the block receiving both gaps, together with the gaps, is thus separated by an edge. If N were H or K, the corresponding six omissions would all permit cherries. Indeed the two anchors, if both present, must both cross the edge leaving N+x+y, and if one is absent the free endpoint can copy the other. This contradicts the five-omission bound. Hence D=N.

In omission c both anchors cross the edge leaving N+x+y. Collapse their cherry to z and mark the N side by r. As in the last paragraph of the exclusive obstruction proof, B has z,r in the marked yV state and a separate exterior state on L, plus the original gap x, so at most two B states meet N. In every other ordinary column the marks are shared or at least one is singleton, by the six placements on each exterior block. The same is true of both anchors, which join z to the marker. Merge by the two-projection move and re-expand to place the cherry on the exterior branch, contradicting its unique N placement.

### No A residual joins N and R

Along with the preceding results this will put every A residual inside a single J block. Suppose instead that an A residual joins N and R. Consider omissions retaining J that do not permit x to reach L. There are at least k−7≥7. In any of them retaining A as well, L cannot be central. The path from x to U would pass through N or R on its way to L and would then meet the bridge from N to R already used by that A residual. Consequently L is disjoint from the hull of N∪R. It can be exposed. Indeed x must be on the exterior side. If y is on the L side, slide y along y–x up to the separating edge, which is also on its route to V⊆R. This preserves the ordinary states and the B anchor if present, with y free in A and J.

The split cap now forces equality throughout. We have k=14 and exactly six omissions exposing L, all retaining A,J and not allowing x to reach L. The only other omission retaining J but not allowing x to reach L is the omission of A, and it cannot expose L.

In this last omission make an xy cherry by copying x and collapse it to z. As before, z cannot reach L. Thus one of N,R shields z from L. Also L must be central, or its split would be exposed. We can regard the tree as a central L subtree with two exterior parts. One part is N or N+z, the other R or R+z. Both are separated from the middle by edges because L meets the N–R bridge and z lies behind one of the two exterior hulls.

Every column has at most one state crossing the L split, since that split is exposed in six omissions. In the family without A, at least one of the two sides with the opposite side marked must fail, else gluing would expose L. The exterior marked side displays. Indeed contract the L hull to the place for its marker and then remove L leaves. Besides states meeting L, only a state connecting the two exterior parts could have met that hull. It traverses their entire bridge, so no different state from the same column can reach L from either exterior part. Hence at most one state requiring a route in the marked exterior uses that contraction in each column. If no state crosses, add the new singleton on a pendant edge. These operations can be done with a single common marker leaf, at the contracted vertex.

Consequently the marked L side fails. If z lies with N, this is already impossible. Every state crossing L then reaches the N side. For a residual this follows from the exclusion of L–R links. For a shared state it follows from z being there. Thus marking L at the cut toward N gives precisely the required marked table, with fresh singleton markers where necessary. We have proved that z lies with R.

Mark the central part by two leaves at its N and R+z cuts. The L labels must have at least three projections on the path between these markers. Otherwise merge the markers by the two-projection move. Each column has at most one state crossing L, so the two markers agree in state or at least one is singleton, and the merger gives the required marked L table. A crossing from L reaches one or both sides. When no state crosses L, the two markers can be shared or separate, and their merger is a singleton. A state operating only between the outside parts cannot coexist with a different crossing state as both would use their bridge.

Now any ordinary residual joining N and R occupies the entire bridge, so no other state in its column can reach L from outside. All L states in the column are confined to L and avoid the bridge. They require at least three states by the projection count. The remaining two are the N–R residual and the xy state. The latter cannot touch N or R by the ordinary obstruction argument above. Thus this column has exactly the form

    xy | NR | L₁ | L₂ | L₃.

There is no B residual joining R and N, by the symmetric exclusive obstruction proof. No residual joins L and R.

Return to the edge separating R+z and mark that side by r. In any column in the displayed form the only active state there is R+r, and z is singleton. In every other column, a state crossing the cut must contain z, since no residual goes from R to the exterior. The B state zV is confined to this side and has no competing crossing. In J both marks are singletons. We may therefore place z next to the marker. In detail, in the latter columns the marker is either singleton or shares the state of z, so after deleting r we can copy it at z. In a column of the displayed form the R+r hull is disjoint from a single pendant z whatever its position. Glue back the exterior and expand z to the xy cherry. It now lies on the branch between R and the central L hull, where x can reach L, the final contradiction.

By symmetry there is no B residual joining L and N. Along with the preceding exclusions this proves that every A and B residual stays inside a J block.

### The three possible orientations

The residual graph of S contains a U–V path. With all the previous exclusions this requires an ordinary residual joining L to N and one joining N to R in S. In a display retaining S,J let their respective projections on the x–y path be t,s. The ordinary shared states ensure that each residual has a single projection. As before, U projects at or before p, V at or after q, with p<q.

If t>p the L hull contains [p,t]. If s≠t the N hull contains t as well, impossible. Hence s=t, and s≥q since otherwise the R hull would also contain t. Thus L spans [p,q]. Reversing this shows that if s<q, R spans [p,q]. In the remaining case t≤p and s≥q, N spans [p,q].

In the L orientation, its U labels and its labels at t≥q must occupy different B residuals, because any one joining them meets the B anchor at q. At least one B residual is needed for N, and all are confined to individual blocks. Hence R=V. In the R orientation, symmetrically, L=U. In the N orientation its labels at t and s require two A residuals and two B residuals, because their paths cross p and q. This gives both L=U and R=V.

No two orientations can occur. If L=U its projections are all at or before p, excluding the L orientation, and similarly R=V excludes the R orientation. Thus a single fixed J block contains p in every display retaining S,J. Moving x to p gives the same merger in at least seven omissions, impossible.

This excludes an unseparated pair with exactly one exclusive in either direction and exactly one common gap column for k≥14. No restriction on the other taxa's gaps was used.

## 5. A disconnection test for any number of gaps

Assume k ≥ 9. Use A and B for the sets of exclusive columns of the two types, written xU_i | y | … and yV_j | x | … respectively. Let S be any core and R all taxa except x,y. For each column in which x is in a block, put a clique of that column's color on each state avoiding x,y, with vertices in R. Denote the resulting graph by G. Write a = |A| and let r_i count all states of column i. If G is connected then

    k − |S| ≤ ∑_{i in A} (r_i − 2) ≤ 3a.

Thus G is disconnected for k ≥ 13 and a ≤ 2. This conclusion uses no assumption on the number of gaps of x.

For each omission d admitting no cherry of x,y (in particular every d outside S), choose a binary display minimizing the number of R labels on the y side of the fork next to x. Write Q_d for those labels. The opposite branch is nonempty and so is Q_d, since otherwise we have a cherry. Some retained U_i for i in A misses Q_d. Otherwise move x to a subdivision immediately after the next internal vertex toward y. Every retained xU_i has a path from x through that vertex to a label in Q_d. The ordinary xy hulls use the same initial path. Attaching at the vertex and resolving toward y preserves disjointness, while the branch left behind there strictly decreases Q_d. This argument also covers the last vertex before y. Moreover Q_d contains all of V_j for some retained j in B, since otherwise every retained y anchor reaches the fork and y can move next to x.

All cliques of G retained in this omission stay on one side of Q_d. Indeed their hulls avoid the fork, which is used by the x-block of their column. Thus Q_d is a union of whole residual states of the retained i just chosen. Every indicator of Q_d lies in the vector space W spanned by indicators on R of the residual states of all i in A. There are at most ∑(r_i − 2) generators.

If G is connected, the indicators of the Q_d are linearly independent. For each d there is an edge crossing Q_d. Its color must be d and it cannot cross Q_e for e different from d. Subtracting the values of a linear relation at its endpoints isolates the coefficient of Q_d. This proves the bound.

More generally let h be the dimension of the part of W consisting of functions constant on each component of G. The same argument modulo this subspace shows that among omissions admitting no cherry at most dim(W)−h have Q_d crossed by any G edge. For every other such omission Q_d is a union of whole G components and the split with side Q_d ∪ {y} is exposed.

For example, if h = 1 there is at most one nonzero indicator in the subspace. Then the latter omissions all expose the same split and number at most six.

## Appendix. A finite check of the terminal cell list

The following Python 3 code checks just the incidence graphs in §2. The arguments about paths and gluing are mathematical. No search over taxa or bound on the size of the taxon set is needed.

Root the two sides at the anchors, numbered 0, and give the unique forced vertices number 1. The two unused numbers on each side can be permuted. The degree conditions require at least five edges. Disconnected anchors in a forest allow at most six. There must be a leaf residual contained in each opposite anchor. When the two forced vertices meet and one touches the opposite anchor, the blocker argument at the start of Case 2 gives the additional leaf incidence checked below.

~~~python
from collections import Counter
from itertools import product

# Vertices 0,1,2,3 on each side are the anchor, the forced state,
# and the two remaining residuals, respectively.
def arrangements():
    pairs = [e for e in product(range(4), repeat=2) if e != (0, 0)]
    for mask in range(1 << len(pairs)):
        if mask.bit_count() not in (5, 6):
            continue
        edges = {e for i, e in enumerate(pairs) if mask & (1 << i)}
        parent = list(range(8))
        def root(v):
            while v != parent[v]:
                v = parent[v]
            return v
        for a, b in edges:
            u, v = root(a), root(b + 4)
            if u == v:
                break
            parent[u] = v
        else:
            if root(0) == root(4):
                continue
            for oriented in (edges, {(b,a) for a,b in edges}):
                d = [sum(u == i for u,v in oriented) for i in range(4)]
                if min(d) == 0 or d[1] < 2 or d[2:] != [1,1]:
                    break
                if not any((0,i) in oriented for i in (2,3)):
                    break
                if (1,1) in oriented and (0,1) in oriented:
                    if not any((i,1) in oriented for i in (2,3)):
                        break
            else:
                yield edges

counts = Counter()
for g in arrangements():
    # Relabel the two leaves on each side to canonical order.
    def sw(i, flip):
        return 5-i if i >= 2 and flip else i
    canon = min(tuple(sorted((sw(a,f), sw(b,h)) for a,b in g))
                for f,h in product(range(2), repeat=2))
    counts[canon] += 1
for shape, count in sorted(counts.items()):
    print(" ".join(str(a)+str(b) for a,b in shape), count)
~~~

The output gives the edge pairs followed by the number of labellings with the leaves distinguished.

~~~text
01 02 10 13 20 31 4
01 02 11 13 20 31 4
02 10 11 13 20 31 4
02 11 13 20 31 4
~~~

The middle two lines exchange the roles of the anchors. This gives the three cases treated in §2.

## Scope

The proofs constrain a smallest counterexample to seven-locality. For example, two gaps on each side with all four gap positions distinct still require further work. The arguments give neither an explicit obstruction larger than seven for five states nor a proof that none exists. They make no claim about inference from clinical data.
