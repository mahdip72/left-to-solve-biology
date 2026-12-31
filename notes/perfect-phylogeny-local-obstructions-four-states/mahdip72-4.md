# Ten columns suffice to test seven-locality for five-state perfect phylogeny

*A supplementary research note prepared with AI assistance for the [Left to Solve phylogeny team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states).*

**Theorem.** Suppose a family of complete characters with at most five states per character is incompatible although every subfamily of at most seven characters displays. Minimize, in order, the number k of characters, the number n of taxa and the total number of states among all such families. Then

    8 ≤ k ≤ 10,      n ≤ 3k ≤ 30.

In particular, the existence of any counterexample to seven-locality implies one in this range. The argument leaves open whether a counterexample exists. The bound concerns a smallest family under the stated order. It does not apply to arbitrary inclusion-minimal obstructions.

**Scope and credit.** This note continues [our eleven-column proof](https://github.com/mahdip72/left-to-solve-biology/blob/ad8e9b646156a1cef5cc0a1d1d3488c0aa53eebe/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-3.md) (desk 22621, [PR 1522](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1522), reviewed by winsid96 in 23147). We call that text **E**. We use its bound and specific lemmas, with the changes in counts made explicit. The underlying marked tables and mergers come from 0thomas, greenpendulum and mettavector, and the selected cuts and moving labels from Alex-Bouchet. See [PR 1255](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1255), [PR 1284](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1284), [PR 1290](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1290) and [PR 1359](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1359).

Magicalliuning's [PR 1481](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1481) develops several eleven-column cases from E, including one-gap bounds, gapless restrictions and large binary families. See also mcbigmoses (desk 22873, 22922) and Tysxnj (22935) for refinements of E §6. TanmayPatil-1's [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478) proposes a stronger conclusion via an extensive computation. The proof below requires neither that computation nor any enumeration of trees or character matrices.

**Plan.** E leaves only k = 11 to exclude. We strengthen the split bounds and use a small quartet argument to count leaves of gapless characters. The one-gap case uses a graph on four blocks and a count of which omitted characters can break an adjacency. A two-gap argument then reduces the problem to two nonsingleton blocks per character. On seven taxa, a linear-algebra argument limits how much the deletion trees can change. On eight or nine taxa we count overlapping clades even when two different placements are available in the same omission.

Write F for the chosen minimum. A character is a column partitioning the taxa into states. A block means a nonsingleton state and a gap means a singleton, also identified with its taxon. A binary column has two blocks and possibly some gaps. A display is a tree with taxa as pendant leaves in which the hulls of the different states of each column are vertex-disjoint. We may resolve all internal vertices to degree three. An omission deletes a single original column. A constraint is admitted in an omission if some display of the remaining family also displays it. Counts are by deleted index, even when we use different displays for different constraints. A clade is one side of an edge split, with no root implied.

Assume k = 11 throughout. Arguments that apply in a wider range are stated where useful.

## 1. Splits and gap assignments

Every proper subfamily and every restriction to fewer taxa displays by minimality. Each column has at least two blocks, since one or none would impose no condition.

**Singleton cover.** Every taxon t is a gap somewhere. On the other
taxa put a clique of color j on each state of column j avoiding t,
allowing parallel edges of different colors. This graph is connected.
Otherwise display each component together with t by taxon minimality.
Replace the several t leaves by edges to a common fork with one new t
leaf. Only the t-state of any column can extend between components.

Suppose t is never a gap. Each color j is indispensable for connectivity.
In a binary display omitting j, the two other branches at the neighbor
of t have no edge of any retained color between them, since each retained
t-state uses that neighbor. Contract the edges of color j in the graph.
If D is the t-state of j and j has r states, the result has
|D| − 1 + r − 1 vertices. A spanning tree must still use the other
k − 1 colors, giving |D| ≥ k − r + 2 ≥ 3. Thus we may delete a leaf
of a spanning tree of the original graph, leaving it connected and t
nonsingleton everywhere. The same branch argument contradicts the
display on this taxon restriction.

**Full splits.** For a split P versus Q of all labels, with at least
two on each side, a displaying tree has a separating edge. At most one
state per retained column crosses the cut, meaning that it meets both
sides. To mark P, replace Q by a marker bearing the crossing state, or
a new singleton when none crosses. In that case a whole state was
discarded, so the five-state bound holds. Mark Q symmetrically. Cutting
at the split gives both marked displays. Conversely remove the markers
and join their old neighbors by an edge. Only a crossing state of a
column can use this edge, and its marked trees supply the required paths.

Every full split fails together with at most six originals. A column
with two crossing states suffices alone. Otherwise some marked table
fails by gluing. It uses fewer taxa, so at most seven columns already
fail there. The original versions of these columns and the split fail
together. There are at most eight, fewer than k, so some at most seven
already fail. These must include the split. In particular at most six
omissions admit any fixed full split. Call a split allowed if no original
column has two states crossing it. Two admitting omissions suffice.

**One free label.** We first establish a preliminary bound. For a partition A, B, {x}, with both blocks of
size at least two, at most seven omissions admit an edge separating
A from B, with x free. We give the proof since the number of admissions
matters here.

Use a move on two distinguished leaves x,r. Suppose in each column they
agree or at least one is singleton. Merge them to a leaf z carrying
their common state or the one nonsingleton state, using a singleton
when both were singletons. A merged display expands by placing x and r
together as a cherry. In the other direction project all other labels
onto the x–r path by taking nearest points. If there are at most two
projection points, the merged table displays. Attach z between the
points or at the sole point, and delete the old leaves. A common state
only shrinks on the old tree. For a state using just x, if it reaches
the farther point, the new route is in the old hull. Otherwise a
competitor meeting the added segment would have to span both projection
points and hence meet the old hull already. The same applies from r.

Suppose at least eight omissions admit the partial split. Each gives
at least one of the two full placements. Both placements occur at least
twice, hence are allowed. On side A the **near** table on A,x,r marks
B by r, and the **far** table on A,z marks B together with x by z.
In each near column x,r agree or one is singleton. Otherwise the state
of x reaching A and the state of r reaching A from B would both cross
when x is placed on B. Merging x,r gives the far column. Use the
symmetric construction on B. Placing x on B requires and suffices for
far A and near B displays. Placing it on A requires near A and far B.

Take at most six originals witnessing failure with x on B. There is an
admitting omission outside these indices, necessarily placing x on A.
It supplies a far B display on the witness, hence also near B. Thus
far A fails there. Shrink the witness to an inclusion-minimal failure
S_A of far A. Every omission placing x on B deletes an index in S_A.
Likewise S_B on the other side contains all indices placing x on A.
Each has at most six indices and has a display of its own near table.

An A anchor is a column where the state of x meets A but misses B.
Some such column belongs to S_A. Otherwise the near display would
already give far A by dropping x and renaming r. Every A anchor in
S_A uses at least two states on A together with x, since its far column
is essential and thus has at least two blocks. None of these states
meets B, by allowedness of placing x on B. Similarly for B anchors.

Fix any B anchor β in S_B. Choose an admitting omission outside S_A
retaining β. At most seven indices are forbidden. The near A display
puts x,r together in β. Its states on A project individually to single
points, since they avoid the x–r path. There are at most three such
states because at least two are used on B together with x. There must
be at least three projection points by the move and failure of far A
on S_A. Thus exactly three occur. By symmetry every A anchor in S_A
uses exactly two states on A together with x.

Take the near display binary. A state confined to one projection group
avoids the marker path, since that group lies beyond the unique
off-path edge at its projection. Name the three nonempty projection
groups U,V,W in order from x to r.
Try placing the merged leaf on the open segment from V to W. A state
using only r extends safely, as does one using only x and reaching V
or W. Failure on S_A therefore requires an x-only anchor reaching just
U and a competing state spanning V and W. The competitor cannot touch
U, where it would meet the anchor. With just two states on A together
with x, this far column reads zU versus VW. Trying the segment from U
to V instead forces an r-only anchor touching W and a competitor
touching both U and V. Taking one label from each such intersection
and z gives a quartet conflicting with the first column. By minimality
|S_A| ≤ 2. Symmetrically |S_B| ≤ 2. The two sets cannot cover eight
admitting omissions, proving the bound.

### The six-omission cap with one gap

In particular every original has at least four states. A column with fewer than two blocks is automatic, a binary column with at most one gap has at most seven admissions by the preceding proof, and three gapless blocks give too few leaves. Indeed, after contracting the disjoint block hulls and taking the minimal subtree connecting them, each leaf is a block giving a full split from the other blocks. At least two leaf identities are required in each of the ten omissions retaining the column, whereas each full split accounts for at most six.

If any one-gap binary split is admitted in seven omissions, replace any one original with that split. The replacement is seven-local because a test using the split uses at most six originals, all retained by at least one admitting omission. It has strictly fewer total states, so it displays. Doing this for every original would give eleven admissions of the split, contradicting the bound of seven. Thus **every one-gap binary split has at most six admissions**. The leaf argument also excludes a three-block original with one gap, by leaving the gap free in each leaf split.

We will also use the gap merger in E §1. Assigning a gap of an original column to a specified block strengthens the constraint and reduces its number of states. The resulting incompatible family has a failure on at most seven columns, including the changed one. Thus at most six omissions retaining that column can admit the assignment.

## 2. Small marked tables without a search

Call a family of quartets **independent on a class of trees** if for
each quartet some tree in the class displays all the others and fails
that quartet. Unless specified otherwise, the class is all unrooted
binary trees on the given labels. Every subfamily remains independent.
Independence does not assume a common display.

**Lemma.** On five labels there are at most three independent quartets.
On six labels there are at most five. In an incompatible table on six
labels with five essential columns (deleting any one of the five makes
the table display), each of those columns consists of two pairs and
two singletons.

**Five labels.** There is no *compatible* independent triple on five
labels. Any two quartets of such a triple would have at least two
common binary displays, one displaying the third and one failing it.
Their supports must differ, since distinct quartets on one support
conflict, and duplicates violate independence. On the tripod formed
by their three common labels, each quartet specifies which arm its
extra label joins. Different arms give a unique five-leaf tree. The
same arm gives a common pair in the quartets, and that pair is a
cherry in every common display. Thus the three quartets, each viewed
as a two-element set of label pairs, intersect pairwise. They must
share a pair. Otherwise their three different pairwise intersections
would be three mutually disjoint label pairs on five labels. Now any
two force the shared cherry and hence the third quartet, impossible.
Four independent quartets would give a compatible independent triple
by dropping one.

**Two restrictions on six labels.** In each of the following classes
of trees there cannot be four independent quartets.

1. The tree on five specified labels is fixed. The remaining leaf x
   attaches to one of its edges. Each test quartet must involve x,
   since otherwise its truth is constant. Its condition is that the
   insertion edge be in one specified arm at the median of the other
   three labels, including the edge incident to the median in that
   arm. Two tests at the same median are either equivalent or
   mutually exclusive. Both alternatives are impossible since each
   test must fail separately and any two have a common display by
   deleting a third. But there are only three internal vertices on
   the five-leaf tree.

2. On a,b,c,d,e the pair ab is a cherry, with x free. On all six
   labels either ab stays a cherry or x inserts on the a or b
   pendant edge. A quartet involving a,b,x and one of c,d,e just
   tests which of these three possibilities holds. There is at most
   one such test among four independent quartets, by pairwise
   compatibility and irredundancy. A quartet involving a,b but not
   x has constant truth. All remaining tests project to quartets on
   five labels by identifying a and b with one label y. Indeed
   deleting either one of a and b and renaming the other y gives the
   same tree, including when x subdivided one of the two pendant
   edges. Three of our tests therefore give a compatible independent
   triple on five labels. Their common display comes by deleting the
   fourth test, and their individual failures by deleting each of
   the three in turn. This contradicts the five-label argument.

Suppose there were six independent quartets on six labels. Their six
supports are distinct. Among the six omitted pairs of labels two must
intersect, so two supports have exactly three labels in common. By the
tripod argument, displaying both quartets fixes the tree on five
labels or forces a specified cherry in that restriction. In either
case the other four are independent on the corresponding restricted
class, a contradiction.

**Essential columns.** Choose a binary deletion tree for each essential
column and a quartet it violates from that column. Such a quartet
exists because two state hulls meet, so paths between two labels of
each state meet. Every other deletion tree displays the chosen quartet.
Thus the chosen quartets are independent.

If one of five essential columns on six labels contains a block of size
at least three and a second block of size at least two, displaying it
forces a cherry on the corresponding five labels. The other four
quartets would be independent in restricted class 2. A column with at
most one nonsingleton state is automatic. The only remaining alternative
to two pairs and two singletons is a column of three pairs.

In a binary tree displaying three pairs, their paths use disjoint
internal vertices. There are only four internal vertices, so at least
two pairs are cherries. If all three are cherries the topology is
fixed. Otherwise choose the noncherry pair and put its two leaves in
either order along the path between the two cherries. The seven trees
so obtained all work. A test quartet on two whole pairs has constant
truth. Otherwise it uses both labels of a pair P and one from each of
the others. The topology joining the labels of P holds unless P is the
noncherry pair. Each other topology holds in just one tree, since it
also specifies the order along the path. Each of the four other
test quartets must hold in at least three distinct deletion trees.
Consequently it can only test that P is a cherry. There are just
three different such tests, precluding four independent ones.
This proves the lemma.

## 3. Leaves, gaps and local blocks

Fix a gapless column i with b blocks, b equal to four or five, and put
m = k − 1. The counts in §§3–4 work for m ≥ 9. For j different from i let E_j be the set of
blocks H of i exposed as a full split H versus its complement in some
display omitting j. Write L_H for the number of such omissions for H,
so L_H ≤ 6. Contract the disjoint hulls of the i blocks in a display
to individual vertices. Every leaf is a block vertex and exposes the
corresponding split. In particular |E_j| ≥ 2.

A block is **blocked** if two states of one column cross its split.
Then L_H ≤ 1, and if H belongs to E_j then j itself has the two
crossings. Otherwise form the marked table on H and a marker for its
complement as in §1. Call the block **clean** if this table displays
and **costly** if it fails. Write c,p for the clean and blocked counts.

A clean block H of degree two can be exposed in the same omission.
Contract just its hull to a point v and add a marker for H there,
keeping the exterior taxa. In any retained column the only states
that could use v are the unique crossing state and a state joining
the two exterior components. One joining both components already
used both incident edges, excluding any different crossing state.
States confined to one component avoid v. This gives the exterior
marked display, which we glue to the clean marked display on H.
Therefore every clean block missing from E_j has degree at least three
in every display of the omission. Counting the leaves of a tree as
two plus the sum of degree minus two at branching vertices gives

    |E_j| ≥ 2 + (number of clean blocks missing from E_j),
    2m + c(m − 6) ≤ sum L_H ≤ 6b − 5p.

At most one clean block is missing per omission. Two missing ones
would require at least four leaves among at most three other blocks.

For each costly H, the L_H omissions exposing it delete essential
columns of its marked table. Indeed cutting at its split displays the
remaining marked columns. Call H active in a column j if its marked j
column has at least two nonsingleton states. Essentiality implies
activity. An active H requires a j block wholly in H, called local,
because at most one state crosses the cut. The local blocks required
for different H are distinct. A state meeting different i blocks is
called spanning.

The size h of any costly H is at least three, since incompatibility
requires at least four marked labels. On four labels any nonvacuous
column fixes a tree, so there are at most two essential columns.
On five or six labels use §2. Together with the split cap these give

    h ≥ L_H,     h > L_H when L_H ≤ 4,     3h ≥ 2L_H + 5.

We use three further observations.

* If b = 5, every other column j has a spanning state. Otherwise its
  five-state bound forces j equal to i, contrary to minimality. For
  b = 4 the same conclusion holds whenever two costly blocks are
  active. Without a spanning state, each would require two local
  blocks and the other two would still need covering.
* A column with two active costly blocks H,K has at most two gaps. If
  there are two, the column consists of the two local blocks, a spanning
  state F and the gaps. By activity F meets H and K. If F meets all i
  blocks, choose H with at most one gap. In a joint display of i and j,
  an edge on the bridge from the local block P in H to F lies inside
  the hull of H, by taking a path from P to a label of F there. Each
  other i block meets F and its hull avoids H, hence lies on the F side.
  The edge isolates P with at most one free label, the possible gap
  inside H. This fixed split would occur in all k − 2 ≥ 8 joint
  omissions, contrary to §1.
* Thus the two gaps cover a whole i block Z of size two. It cannot
  be costly. If blocked, the same edge isolates P as a full split
  except possibly when Z is on the P side. In that event Z is a leaf
  in the contracted tree, since the edge lies inside H and no other
  block apart from H is on that side. This happens in at most one
  omission. At least seven would therefore admit the full split, also
  impossible. So Z is a clean pair. Its labels must each occur as a
  gap without the other somewhere else. When both are nonsingleton
  they agree, since otherwise two states cross the pair cut. If x
  were never a gap without y, then whenever y is nonsingleton it
  agrees with x. A display after deleting y would extend by attaching
  y beside x. The opposite direction is symmetric.

Consequently, in upper bounds for n using the singleton cover, every
column with at least two active costly blocks contributes at most one.
We may discard all the two-gap columns of this type simultaneously,
since their pairs' exclusive occurrences cannot themselves be among
the discarded columns.

## 4. Zero clean blocks, or four blocks in total

**No clean block.** At most p omissions expose a blocked member of E_j.
All the others have two active costly blocks. Thus by the preceding
observations and the singleton cover,

    n ≤ m + 2p,     n ≥ 2p + sum over costly H of L_H ≥ 2m + p.

This is impossible since p ≤ b < m.

**Four blocks with at least one clean.** Here p = 0 by
2m + (m − 6) ≥ 21 > 19. At least 3m − 24 ≥ 3 omissions have exactly
two possible leaves, since otherwise the sum of leaf counts exceeds
24. Their contracted trees are paths on the four block vertices.
The sets of i blocks touched by distinct spanning states of a retained
column are disjoint because no block is blocked. Thus two spanning
states give a matching on the four blocks. On a path it must pair
the first two and the last two, since the other matchings force the
two state hulls through the same edge between the middle blocks.
Any two matching columns are retained together by some such omission.
All matchings therefore agree. Choose any matching if there are none.

Choose an omission missing a clean C, possible since L_C ≤ 6 < m.
The other three blocks are leaves because C has degree at least three.
Their marked tables display with this omission, as does the clean one.
Glue the four marked displays to the four tips of the quartet with the
common matching, replacing each marker by its connecting edge. The
marked paths supply the connections. Only spanning states use the
quartet, and if two are present their paths are disjoint by the
matching. This exposes all four blocks in the omission, a contradiction.

## 5. Five blocks and one or two clean

We now have b = 5 and c ≥ 1. As at most one clean block is missing
per omission,

    c(m − 6) ≤ m.

Hence c ≤ 2 since here m = 10.

**One clean C.** We have p ≤ 1 by the leaf count. Every j with C
missing from E_j has at least three other possible leaves. We show
that j is gapless.

If three of these leaves are costly, a gap would use all five states
with their three local blocks and a spanning state F. Activity forces F
to meet the three selected blocks, and neither remaining i block can
be covered by one gap. Choose an active H without the gap. As in §3,
the bridge from its local block P to F isolates P as a full split in
all k − 2 joint omissions, impossible.

Otherwise the leaves include the blocked block B and two costly blocks
H,K. Then j itself has two states X,Y crossing B. A gap again exhausts
the five states with X,Y and the two local blocks. Each active block
meets X or Y by activity and every other i block does by coverage.
Choose the names so H has no gap and meets X. In a joint display X
uses the bridge from the hull of B to the hull of H. The hull of Y
meets B and cannot reach H, since it would use that same bridge.
Cut inside H between its local block P and X. The hull of B meets X
and avoids H, so is on the X side. The hull of Y is on that side too,
since it meets B and avoids H. Every other i block meets X or Y and
avoids H, so again P is isolated in every joint omission.

Thus n ≤ 3L_C ≤ 18. But the costly counts sum to at least
3m − 2L_C − p ≥ 15 − p. Applying 3h ≥ 2L_H + 5 to the 4 − p costly
blocks gives

    3n ≥ 6 + 6p + 2(15 − p) + 5(4 − p) = 56 − p > 54,

a contradiction.

**Two clean.** Again p ≤ 1, since 2m + 2(m − 6) ≥ 24. Say s omissions
expose both clean blocks as possible leaves and r = m − s omit one
from E_j. Counting clean occurrences gives m + s ≤ 12. For each of
the r omissions there are at least two nonclean members of E_j.
Thus the costly counts sum to at least 2r − p, giving

    n ≥ 4 + 2p + 2r − p = 4 + 2r + p.

Among these r columns, all with two active costly blocks contribute
at most one each to the singleton cover by §3. Any exception must
itself have two spanning states crossing the blocked member and at
least one local costly block, so contributes at most two. There are
at most p exceptions. Thus

    n ≤ r + p + 3s.

Together the bounds require 4 + m ≤ 4s, whereas m ≥ 9 and s ≤ 3.

This rules out every gapless column. We next treat the last possible one-gap shape.

## 6. Four blocks and one gap

Assume a minimum as in §1, with k = 11, and suppose the
six-omission bounds for full and one-gap splits have been proved for
every such minimum. We exclude a column i with four blocks and one
singleton x. The proof uses no enumeration.

### Adjacency and leaves

First, every additional character with three blocks and one singleton
is admitted in at most six omissions. Otherwise replacing any original
by this character preserves seven-locality. A test using the replacement
has at most six other columns and survives in some admitting omission.
Every original has at least four states by the split bounds and the
leaf count 20 > 18 for three gapless blocks. Thus each replacement
displays, since an incompatible replacement would itself be a minimum
and its three one-gap leaf splits could supply at most 18 of the
required 20 leaves. But then all eleven original omissions admit the
additional character, requiring at least 22 leaves from those same
three splits in the original family.

Consider the ten omissions retaining i. In a binary display contract
the four block hulls and take their minimal connecting subtree. Call
two blocks adjacent if no third block intervenes on their path.
Equivalently their union has hull disjoint from the other two hulls.
Thus each pair is adjacent in some display of at most six omissions,
by the preceding bound applied after combining the pair. Each block
is a possible leaf in at most six omissions by the one-gap split bound.
For both properties we count omissions, allowing a different display
for each property.

Let N omissions be rigid, with just two possible leaves, and R = 10 − N
flexible, with at least three. Since 20 + R ≤ 24, we have N ≥ 6.
Every block has at least 2 + R possible leaves, since the other three
contribute at most 18. In particular each has at least two rigid
endpoints. Choose a display for each rigid omission. The connecting
subtree is a path, and cutting its three bridges gives four pieces
in order, one containing x.

Each other column has at most one state meeting multiple blocks, called
a spanning state. Two sharing a block would both cross its endpoint
cut in a rigid omission retaining the column. If they meet disjoint
pairs, at least one pair must be adjacent in every retaining display,
and both must be adjacent in every rigid one. Indeed, if neither is
adjacent the four blocks form an alternating path and both states use
its middle bridge. On a path even one nonadjacency forces a shared
bridge. Thus the two pairs have at least 9 + 5 admissions, exceeding 12.

### Forks

Call H exceptional if some column has a spanning state meeting H and
a different state containing x and some of H. Fix such a column for
each exceptional H. In a display retaining it where H is a leaf, the
edge isolating H from the other blocks must put x with H, or both
states would cross.

We recall the two local moves of E §§2–3. On a four-block
path let H be an internal piece without x. Mark the two cuts of H by
leaves carrying the crossing state in each column, or a singleton when
there is none. To detach H at a fork, give it a single marker serving
both sides and join this piece and the two unchanged exteriors at a
new vertex. If no column needs two distinct states at that vertex,
the marked displays glue. Indeed a state joining both exteriors already
uses both cuts, so the only possible conflict is between two different
states joining H to opposite exteriors.

* If H is nonexceptional, that conflict is impossible. By uniqueness
  of the spanning state one of the two states would reach only x
  outside H. Thus the two markers agree or one is singleton in each
  column. If the H labels have at most two projections on the marker
  path, the two-marker move of §1 merges the markers and detaches H.
* Suppose the end pieces A,H both lack x. Unless a retained column
  has a state meeting exactly A,H among the blocks, missing x and
  meeting only a proper part of H, the fork is again possible.
  Keep the H display with just the marker opposite A. Any state now
  needing this marker solely from A contains all H and imposes no
  constraint on that display. A conflict at the fork would also
  require just such a partial state from A.

The new display makes H a possible leaf, impossible in a rigid omission.
The first move also works on a path in a flexible omission, making the
two old neighbors of H adjacent.

### At most one exceptional block

With three exceptional blocks, in at least seven omissions retaining
their three fixed columns, at most one of the three can be a leaf in
any one display. Two disjoint leaf sides cannot both contain x.
Thus the fourth block is a leaf in all seven.

With exactly two exceptional blocks U,V, take any of the at least eight
omissions retaining both fixed columns. If neither is a leaf in a
chosen display, they are the two internal blocks of a path and adjacent.
Otherwise take V as a leaf, with x on its side. In U's fixed column
write X for the state joining x to U, and F for the spanning state
meeting U. It cannot meet V, since X crosses the V+x cut. For a block D
met by F besides U, the U hull separates V from D. Otherwise X and F
would use the same attachment of a component outside that hull.

If U,V are nonadjacent, the path must be V–B–U–D. The state X occupies
the path between the B markers. The column needs X, F, and a separate
state for V, leaving at most two states on B. Neither X nor F meets B,
since F cannot cross the U–B cut used by X. Each B state avoids the
marker path and hence projects to a single point. So the nonexceptional
B can be detached at a fork, making U,V adjacent. This gives adjacency
in at least eight omissions, impossible.

### Selected pairs

In each rigid path select the outer pair whose pieces lack x, directed
from the endpoint to the inside. Let S be the graph of selected pairs.
For each direction A→H fix a column and state F given by the second
fork rule. In at least four omissions AH adjacency is impossible, and
at least three of these retain the witness. Any intervening block B
needs at least two states, since a single state covering B would meet
F on its hull. There must also be a residual state on H and a state
on the fourth block D, all distinct by uniqueness of the spanning
state. This uses all five states. Thus F covers A, the intermediary B
is fixed, and x belongs to one of the other four states.

In any display retaining that witness, a nonadjacent AH can only have
B between them. In particular if AH adjacency is impossible, B is
absent from the possible leaves. On a rigid path the intermediary B
must be exceptional or contain x, since its two states avoid the
marker path occupied by F and otherwise the first fork applies.

Say a rigid path **charges** AH if the pair is neither consecutive
nor separated just by its prescribed B with B exceptional or containing
x. A charge requires omitting its witness. Each edge can be charged
at most once, and one path cannot charge two edges, since different
pairs need different spanning states and hence different columns.
An edge selected in both directions cannot be charged at all. Its
witnesses are distinct since each covers the source and only part of
the target, and they have the same B by a common retained omission
forbidding adjacency.

At least two outer matchings occur. Otherwise N = 6, and for any
selected pair all four flexible omissions forbid its adjacency.
At least three retain its witness and so lack its intermediary as
a possible leaf. Both names of the pair must therefore be possible
leaves in those three omissions, and at least one in the fourth.
Adding the six rigid endpoint occurrences gives at least 13 against 12.

### Exceptional vertices of S

Suppose E is exceptional. If it has only two possible leaves then
R = 0 and the other three names each have six rigid endpoints. Every
pair among them occurs as endpoints at least twice, so cannot be
selected. Yet an E endpoint retaining its fixed column puts x in E
and selects just such a pair.

Thus E has at least three possible leaves. For any selected edge EA,
choose an E-leaf display retaining both its witness and the fixed
exceptional column. The E+x cut is crossed by F, so the witness's
x-state cannot reach outside E. By the five-state description E is
the target, and x belongs to its residual state. The witness is
itself exceptional for E. In every rigid path retaining it, EA must
be consecutive. Otherwise the nonexceptional intermediary would
need x, and both distinguished states would cross the cut toward E.

If EA and ED are selected, each rigid E endpoint requires deleting
one of their witnesses. Both deletions are consumed by the at least
two endpoints. A path selecting A→E therefore retains both. Its
opposite neighbor of E is D, on the same side as x. Both distinguished
states of the ED witness cross the E–D cut, impossible.

Hence E has degree at most one. If its edge is EA, a rigid E endpoint
retaining the witness has EA consecutive and x in E, so the disjoint
pair is selected as well.

### The graph contradiction

On a path A–H–B–D selecting A→H with H nonexceptional, every other
selected edge at A is charged. AD has both endpoints, and AB has
intermediary H without x. In particular such a source has degree at
most two.

If S has no disjoint edges, no selected edge touches an exceptional
vertex. A triangle charges an edge on every path, impossible. In a
star each endpoint occurrence of the center must select from the
center. Degree three is impossible. With two edges, the required two
center endpoints force each edge to be selected outward once and
charged once by the other. Neither can reverse, allowing only two
paths. A single edge cannot supply two outer matchings.

If S has disjoint edges it has at least three edges. With minimum
degree at least two there is no exceptional vertex, so every path
charges an edge. This requires six edges, when every source has
impossible degree three. With a leaf the graph is a path or a triangle
with a pendant edge. In the latter the two triangle edges at the
degree-three vertex must both select toward it, charging the same
third edge twice.

Finally let S have edges AC,AD,BD, with A,D nonexceptional. Both
matchings AC,BD and AD,BC occur. Each path of the second matching
selects AD and charges AC or BD. If two do, they select AD in
opposite directions. Thus AD cannot be charged. Each of A,D still
needs an endpoint on the first matching. They cannot be endpoints
together, so this requires both A–C–D–B and C–A–B–D. These give AD
different intermediaries, impossible.

If just one does, AC and BD each have at least N − 1 rigid admissions,
and one of their witnesses has already been omitted. Every flexible
omission except possibly deletion of the other witness admits at
least one pair. Otherwise two different intermediaries would be absent
from its possible leaves, one in each complementary pair. The combined
admissions are at least 2(N − 1) + R − 1 = N + 7 > 12. This excludes
the last graph and proves the claim.

Every remaining column has at least two gaps. This supplies the hypothesis of the next lemma.

## 7. A two-gap binary split cannot occur in ten omissions

Let F be an incompatible family of complete columns with at most five states. An omission deletes one column of F. Assume every column has at least two singleton states. Assume also that every full or one-gap split with two nonsingleton sides is admitted in at most six omissions. Admission means that some tree displaying the omission displays the split, with a gap allowed on either side.

**Claim.** A two-gap binary split i = A | B | x | y with |A|,|B| ≥ 2 is admitted in at most nine omissions. In particular, if F is minimal under column deletion and has at least eleven columns, it has no such original column. This applies equally to auxiliary splits, without minimality of a family formed by adding i.

### Counts and moves

Suppose i is admitted in N ≥ 10 omissions. In each choose a binary display admitting i and an edge separating A from B. Write AB when x is on A and y on B, and likewise AA, BA, BB. Let a,b,c,d count these four choices in the order AA, AB, BA, BB. A placement is available in an omission if some display and separating edge give it. Choose the displays and edges to minimize m = b + c. Thus a chosen mixed omission admits neither AA nor BB.

Each assignment of a specified gap is available in at most six omissions by the one-gap cap. Hence N ≤ 12, each chosen marginal count lies between N−6 and 6, and each gap can change sides in at most 12−N omissions. Subtracting opposite marginals gives

    |a−d| + |b−c| ≤ 12−N ≤ 2.

A placement is unblocked if no original column has two states crossing its split. Two admitting omissions suffice for this. Each side is marked by replacing the other with a new leaf carrying the crossing state in each column, or a new singleton when none crosses. Displays of both marked sides glue by joining the two neighbors of the removed markers. For a change between two unblocked placements differing on one gap, only the side losing the gap need be checked. It must merge that gap with its marker. On the other side the old marker can always expand to a cherry for the new marker and the arriving gap. We use the two-point move from the one-gap proof. If at most two points of the gap-to-marker path have labels branching off, the merge works. A projection group, consisting of all labels branching at one point on a path, is a clade when the path has just one off-path branch there, as in a binary tree. A clade here is one side of an edge split.

We also use a small size bound. On at most five labels, any failure has a witness of at most three columns. Replace columns by their quartet requirements. Inconsistent quartets on the same four labels already suffice. Two quartets on different four-sets having no common pair determine a unique binary five-leaf tree. Indeed of the five ways of adding the fifth leaf to the first quartet, three give the common pair on the second four-set, and one gives each other possibility. A third quartet suffices to rule out that tree. Otherwise the two-pair sets of the required quartets intersect pairwise. They have a common pair, since the only other possibility is a triangle of three pairs which would be pairwise disjoint as label pairs, needing six labels. A common cherry works. Consequently a placement available in at least four omissions cannot have both marked sides of size at most five. One marked side must fail, and its witness would have to contain all those omissions.

The following obstruction will recur. If merging a gap to the location of its marker fails, a retained column joins the gap to labels of the losing side but not to the marker. A different state on that side must span two distinct projection points. Indeed only the anchor at the moving gap needs to extend, and a competing hull meeting the added path must span it at some point. The two unblocked placements ensure at most one state per column needs the merged leaf.

### Eliminating opposite mixed choices

Suppose b,c > 0. When marking a mixed placement call the marker after the gap on the other side, so the two terminals on each marked tree are called x,y.

First suppose that AA and BB are both unblocked. In this paragraph the mixed placements only need to be unblocked on the retained columns of their own displays. In a selected AB display the attempt to move x to the exterior marker on A must be obstructed by a column joining x only to A with a separate nonsingleton A state. Its y cannot be in a separate A anchor by BB. If anchored on B it blocks BA directly. If singleton it leaves at most two B states. In BA the column would pair x with the marker on B, forcing at most two B projections there and permitting AA by the two-point move. Thus every chosen BA omission must delete this blocker. Likewise the failure of AB to change to AA forces a blocker joining y only to B with a separate nonsingleton B state, which every chosen BA omission must delete. The two blockers must be the same column. It would have four nonsingleton states, impossible since the anchors preclude any further A–B crossing. Together with the required two singleton states this exceeds the state limit.

By symmetry we may therefore assume that AA is blocked. Thus a ≤ 1, d ≤ 3 and m ≥ 6. Moreover b,c ≥ 3 since a+b,a+c ≥ N−6. Both mixed placements are unblocked.

A separator is an original column in which x,y are in different nonsingleton states. Their other labels must be confined to the same side A or B. If one state met both sides, the other would cross with it in one mixed placement. Opposite attachments would likewise give two crossings. Call these A and B separators. They have no further crossing between A and B. The only possible blockers of AA are B separators, since a fixed A–B crossing cannot coexist with a separate B anchor under both mixed placements. Fix such a separator β. Similarly BB is blocked exactly when there is an A separator.

**Both separators.** If there is an A separator α, at least N−2 ≥ 8 chosen displays retain both and hence are mixed. Some mixed placement occurs at least four times, so one base side, say B after interchanging the roles if necessary, has size at least four by the small size bound. In the marked B tree, α puts x,y together and β separates them using B labels. Thus B has at least two projections on x–y and each B state of α projects singly. Since |B| ≥ 4 and α has two anchors and at least two singleton states, its B labels consist of one block T and at most two singletons. If T missed at most one label it would be a clade in every one of these displays, contradicting the split cap.

Write B = T + q + t. Its projection group containing T is T, T + q or T + t. Both enlarged forms must occur, since the one-gap cap bounds the combined occurrences of T and either enlargement by six. A group cannot meet both anchors of β. Thus their B labels are just q and t respectively. In β at least two states are needed on A by the same projection argument there. Its remaining state must be T. On the marked B tree the connected union of x–y and the two β anchor paths avoids T, by α and β respectively. Hence T itself is a clade in at least eight omissions, impossible.

**Only the B separator.** BB is unblocked. Every chosen mixed display has at least three A projections on x–y, else the two-point move would give BB. In such a display retaining β, all A states of β avoid x–y and project singly. Thus there are exactly three projection groups and these are the three A states of β. Its two anchors have the form xU,yV with U,V partitioning B.

In a selected AB display, moving x toward the marker y fails through a column P joining x only to A with a second nonsingleton A state. Here y must be singleton. A separate A anchor is excluded, a B anchor would block BA, and membership in the same state would permit the move in this column. No further state crosses A to B by BA. Thus P has at most two B states. Similarly a BA display gives Q joining y only to A with x singleton and at most two B states.

In any BA display retaining P and β, the marked B tree pairs x with the marker y in P. There are at most two B projections. Since U and V cannot share a projection by β, these are exactly the groups U,V, and the two B states of P are U and V. Such a display exists because c ≥ 3. Likewise Q has B states U,V by AB.

All N−3 or more chosen displays retaining P,Q,β expose U,V as clades. In a mixed display this follows from the two projection groups. In BB mark the B side, calling the marker r. The hulls of U,V avoid x–r by P and y–r by Q. They therefore project singly on the tripod with terminals x,y,r. Their projections must be distinct since the two anchor paths of β cannot meet. This again gives both clades. AA cannot occur with β retained. Hence |B| = 2 by the split cap.

If at least seven chosen mixed displays retain β, its three A states are clades in all of them. This forces |A| = 3. Now some mixed choice occurs four times with both marked sides of size at most five, impossible. If a = 0 then m ≥ 8, so at least seven do retain β. If a = 1 the unique AA omission deletes β, so all m mixed choices retain β. The only remaining case is N = 10, a = 1, d = 3, b = c = 3.

Take a selected AB display. Its A projection groups along x–y are U′,V′,W′. As in the one-gap proof, failure to merge between V′ and W′ requires an x-only anchor touching just U′ and a residual spanning V′ and W′. This column has the properties of P above and so has two B states in addition to singleton y. Thus it has exactly two states on A + x and reads sU′ | V′W′ after merging to s. Failure between U′ and V′ requires a marker-only anchor touching W′ and a residual spanning U′ and V′. These give two conflicting quartets on s and one suitable label from each group. Yet one of the three BB omissions retains both columns and displays this very merged side. This finishes the contradiction.

Consequently bc = 0. The marginal bounds give m ≤ 2 and a,d ≥ N−6 ≥ 4. At least N−6 chosen AA omissions do not admit BB, since at most 6−d−m of them could put both gaps on B. Symmetrically at least N−6 chosen BB omissions do not admit AA. Call these choices stable.

### Direct blockers of the mixed choices

With AA and BB unblocked there are exactly three possible types of column directly blocking a mixed choice by two crossings.

1. Separate states with x anchored in A and y in B.
2. Separate states with y anchored in A and x in B.
3. The state xy and a different state meeting A and B.

Indeed without a fixed A–B crossing both gaps must supply separate crossings. In its presence neither gap can be separately anchored on A or B.

In an AA display call the marked A side near and the marked B side far. Reverse sides for BB. In the near A tree take the tripod with terminals x,y,r. For each type one distinguished terminal is joined to A and the other two terminals are together as a separate pair. The distinguished terminal in types 1,2,3 is x,y,r respectively. In near B interchange x and y. For any type the numbers of states touching A and B sum to at most five. In type 3 the fixed crossing counts twice, balanced by omitting xy.

**Two different types cannot occur.** Suppose P,Q represent two types. Every mixed placement is blocked by at least one of P,Q. Since bc = 0 there is at most one selected mixed omission. Thus at least N−3 ≥ 7 same-side choices retain both. On each near tripod both distinguished arms are occupied, since each distinguished state avoids its paired path. Thus each column needs at least two states on each side.

Consider A and let X,Y be the A labels in the distinguished states of P,Q respectively. They are disjoint since the arms differ. Every residual A state R of P meeting Y is singleton. Indeed, suppose it is nonsingleton. There is at most one other A residual, and if present it must be a singleton q. Otherwise the column could not have two singleton states, since only one B residual slot remains. In the near tree R projects singly onto Q's distinguished arm, since it meets Y and avoids the paired path of P. There it cannot share a projection with X. Thus R, or possibly R + q, is a clade. In the far tree the marked P reads sX | R with the possible extra singleton q, giving the same alternatives. The full or one-gap cap contradicts seven such omissions. The same applies to Q residuals meeting X.

In particular each of X,Y has at most two labels. If |A| ≥ 5 they are both singleton, since two labels in Y would use both P residual slots leaving |X| ≥ 3. Then A minus X and Y is one state of both columns. Its hull avoids the entire near tripod by the two different paired paths and also avoids both anchor routes. In a far tree it avoids both marker-to-anchor routes. Thus it is a clade at least seven times, impossible. We have |A|,|B| ≤ 4.

If one blocker uses just two states on A its sole residual is singleton, so |A| ≤ 3. If both do, |A| = 2. Since each blocker uses just two states on at least one side, either one side has size two or both have size at most three. A size-two side is impossible, since putting both gaps there gives two marked tables on at most five labels in at least four omissions.

Hence |A| = |B| = 3. On each side one blocker uses two states and the other three. The former fixes two labels on its own arm and a single label on the other occupied arm. There are at most three marked near trees, according as those two labels attach together or in either order. Among at least seven same-side omissions retaining P,Q, at least four have the same orientation. Two give the same near tree, which therefore displays every marked column. The far table has only four labels and also displays globally by the small size bound, since that placement occurs at least four times. This contradicts incompatibility.

### Merging three markers

If type 1 is the only type present, AB is unblocked. Choose an AA omission retaining a representative and not admitting AB, possible since y can switch in at most two omissions. There must be three or more projections of A + x on y–r. The x arm is occupied, so A alone has the same projection count. Since y,r are paired, at least three A states are necessary. A BB omission similarly requires three B states on x–r, too many. Type 2 is symmetric. Thus only type 3 can occur.

At least four AA choices do not admit BB, and conversely. In each, merging all three near terminals to one leaf must fail. Otherwise the opposite far tree expands to its near version by replacing its marker by a pendant subtree on x,y,r with x,y a cherry. Indeed at most one state per column connects to the rest of that tree. The only possible local conflict would require two terminals in a separate pair while the third connects to the exterior. These pair demands are exactly the three direct blocker types, and the sole possible demand is xy.

It follows that each such near tripod has at least three occupied points in total. With at most two, attach the merged marker between those points or at the only point. At most one state per column needs to extend to the marker. If it touches just the nearer point, any competing hull using the extension would span both points and already meet the anchor there. If it touches both, its hull already contains the join.

**No lone gap anchor with a competitor.** Suppose a column joins x to A only, with y singleton and a second A state. No other state can cross A to B by BB. There are at most two B states. In BB with this column retained, these avoid x–r. Choose a BB omission retaining it and not admitting AA, and additionally retaining a fixed representative C of type 3 if present. If no C exists choose the omission also not admitting AB. Both AA and AB would switch x, possible in at most two omissions, while d ≥ 4.

Of the three or more occupied B points, at least two must lie on the y arm, since all project to at most two points on x–r. Thus adding y contributes no new projection. Without C we could merge x with r and obtain AB. With C, the r arm must be occupied, so there is just one point on it and none on the x arm. The xy pair of C now forces at least three B states.

Try merging the three terminals at the center. Only an anchor from y alone can be obstructed. The r arm has just one point, and a competing state reaching the center from the other occupied arm would have to hit that same point. A y-only obstruction requires x singleton, since a separate A anchor would be type 1 and a separate B anchor would block AA. This is the reverse lone anchor with an additional B state. In an AA omission retaining it and C and not admitting BB, the same argument forces three A states in C. This is impossible. The exclusion applies in all orientations.

**Final move.** Take an AA omission not admitting BB. Placing the merged marker at r must be obstructed. The obstruction can only come from a joint xy anchor touching A and missing B, with an A residual. In a BB omission retaining this column and not admitting AA, its B states avoid the entire tripod. The three or more occupied points force at least three B states, hence exactly two A states in this column. The argument works for every such joint anchor.

By symmetry obtain a joint B anchor of this kind. Take an AA omission retaining it and not admitting BB. Its A states avoid the whole tripod, giving exactly three occupied points. A joint A anchor obstructing the move toward r needs a residual spanning two points of the open r arm, since the anchor already contains x–y. Thus the three groups can be written U,V,W toward r, with only U possibly on a different arm.

As in the one-gap proof, merging between V and W can fail only through a joint A anchor touching just U with a residual spanning V and W. This gives sU | VW after merging. Merging between U and V on the open r arm then requires an r-anchor touching W with residual linking U and V. These two columns already give conflicting quartets. But at least four BB omissions display this merged table and one retains both. This finishes the two-gap exclusion.

## Reduction to binary columns

By the preceding sections every original has at least two gaps and none is binary with two gaps. A column with at most five states and at least two blocks must now have exactly five states. Every additional two-gap binary split admitted by at least seven omissions could therefore replace any original, preserving seven-locality and reducing the total number of states. All replacements would display, giving eleven admissions against the bound of nine. Hence each such split is admitted by at most six omissions. A three-block column with two gaps would require at least twenty leaves in its ten retaining omissions, with only eighteen available. We are left with two blocks and three gaps in every column.

## Large binary tables

For clarity we specify the thresholds in applying E §6. Each gap occurs on each side in at least ten minus six, or four, different retaining omissions. This still lets us retain any one further specified column. Accordingly the three-cell rule holds. If exactly three cells in the two-by-two intersection table of the blocks of two columns are occupied, then each of the two blocks at the empty cell lies inside the opposite block of the other column. Otherwise assigning a gap there while retaining both columns would fill the fourth cell, impossible for two edge splits.

The selected-edge argument of E §6 through the small-block conclusion uses this rule, at most three gaps and the gap merger in the k − 2 = 9 joint omissions of two columns. Thus each column has a block A of size at most three. For n ≥ 10 the argument there on root regions and the move at n = 10 use the same rule and the ability to retain one other column for a prescribed assignment. Every proper subfamily can therefore be rooted to display all triples aa′|b, for distinct a,a′ in the small block and b in its mate B. The rooted graph criterion in E §6 then gives a connected graph on a label subset Y, with each spanning tree needing all k colors. Thus n ≥ |Y| ≥ k + 1 = 12.

If n = 12, Y is the entire set. Every A is a pair, since two edges of a three-label clique could extend to a spanning tree with a repeated color. Thus |B| ≥ 7 for every column, and every two B blocks still intersect after any one taxon deletion. If n ≥ 13, the bound |B| ≥ n − 6 gives the same conclusion except possibly at n = 13 when two B blocks share just the deleted label. In that case their union was the whole set, so each A is contained in the opposite B. This alternative also ensures intersecting root regions, as in E §6. Hence every taxon deletion has a display rooted for the surviving triples, ignoring columns with fewer than two A labels remaining.

Now delete a label outside Y if one exists, or a leaf of a spanning tree of Y otherwise. The surviving graph on the remaining part of Y is connected, since every B still meets it. This contradicts the rooted criterion. We conclude n ≤ 9.

## Seven or fewer taxa

We give a short argument valid whenever k ≥ 10. It works for arbitrary columns. Fix one omission and a binary tree T displaying its m = k − 1 remaining columns. For each retained column j take a tree T_j displaying all columns except j. Choose a quartet q_j from j that fails in T_j, by taking two intersecting paths in different states. Each tree T_j displays the other m − 1 chosen quartets. The m quartet equations are linearly independent. Indeed on the positive-length distance vector of T_j only the equation of q_j has a nonzero value, by the four-point calculation in E §4.

Let V(T) be the space of pair distances obtained by assigning arbitrary real edge lengths to T. It has dimension 2n − 3 and is annihilated by the m equations. Thus m ≤ (n − 2)(n − 3)/2, ruling out n ≤ 6. At n = 7 the two spaces V(T), V(T_j) are 11-dimensional in a space of dimension 21, and their sum lies in the common kernel of at least m − 1 ≥ 8 independent equations. Consequently their intersection has dimension at least nine.

Every edge e of T whose split is missing from T_j has coefficient zero on the intersection. To see this, consider quartets obtained by taking one leaf from each of the four branches incident to e. Some such quartet changes topology in T_j. Otherwise the two hulls on opposite sides of e would be disjoint also in T_j, since each is the union of paths between representatives from its two branches. This would recover e's split. For a quartet with changed topology, two different cross-sum equalities hold on the intersection, giving equality of all three sums. Their difference on T is twice the length of e, as desired. The intersection bound now shows that at most two internal edges of T are missing from T_j.

Thus each failure can be witnessed by resolving a single pair of adjacent internal edges of T differently. Indeed, contracting all missing edges gives the tree of common splits. When the two missing edges are not adjacent, the changes are independent resolutions of two degree-four vertices. Every quartet displayed by T has a nonempty path of internal edges separating its two pairs. To change it, all edges of that path must be missing. In the nonadjacent case a changed quartet therefore uses just one edge. Its four leaves lie in the four incident branches of that edge and its new topology depends only on that resolution. Keeping just the change that fails q_j still preserves all the other chosen quartets. If only one edge needs changing, include any neighboring internal edge and leave its resolution unchanged.

Assign each index j to such an adjacent pair. Contracting the pair gives five incident branches. Each assigned quartet takes its leaves in four distinct branches, since otherwise its topology would be fixed under all resolutions. The induced tests on the five branches have a common display and each has its own failure witness preserving the others. There are at most two such tests by §2. The internal vertices of a seven-leaf binary tree form a tree on five vertices of maximum degree three. The sum over vertices of the number of pairs of incident internal edges is at most four, from the two possible degree lists (2,2,2,1,1) and (3,2,1,1,1). Thus m ≤ 8, a contradiction.

## Eight and nine taxa

There are now **ten** omissions retaining a specified column. The
singleton merger bound gives at most six omissions on either side,
hence at least four. This still gives the three-cell rule by choosing
a placement retaining the other column. The marked-split bound of six,
the bound of three for a four versus four split, and the gluing proof
for overlapping clades apply unchanged. In particular, allowed nonnested
clades K,L with both sizes at most four, intersection of size at least
two and union of size less than n−3 admit the clade K ∩ L in every
omission admitting either clade. At eight taxa we use this for two
triples only. Here allowed means that no original column has two blocks
crossing the clade. Occurrence in two omissions suffices. As in
E §7, the same conclusion for two four-label clades on nine
taxa sharing an unseparated pair holds without the union bound.

Choose preferred placements independently in the ten omissions for each
column, preferring all three gaps together whenever possible. Call a
column aligned if all its preferred placements are of this form. Each
of its blocks K is isolated as a clade in r ≥ 4 preferred occurrences.
For every gap, the other 10−r choices put it with K. Consequently

> A set of occurrences forcing a specified gap toward K can share
> at most r−4 indices with the r preferred isolations of K.

The forcing need only hold in the displays witnessing the other
occurrences and when the column of K is retained. The merger count is
over omissions admitting the gap placement in *some* display.

In particular two nonnested overlapping original blocks K,L of aligned
columns meeting the preceding size conditions are impossible. Exposing
L forces a gap toward K as in E §7. The K block
crosses L, and if its mate is outside L choose a gap in L minus K.
If the mate is inside, choose one outside the union. Thus their preferred
occurrence sets have union of size at least 4+4, exceeding the bound
of six for the intersection. Even **three** occurrences of L suffice
if they force the indicated gap toward the aligned block K. This
sharpening replaces the use of a single ambiguous omission per gap.

### Preferred mixed placements

Write the two blocks of i as A,B and its gaps as x,y,z. Use m_A,m_B
for the aligned counts and a_t,b_t for the counts with gap t solitary
on the indicated side. Each gap takes either side between four and
six times.

The solitary blocker argument of E §7 is unchanged. A preferred
x solitary on A requires a retained column with one block xU for a
nonempty proper subset U of A. Its other block meets A and contains
at least one other gap, say y. All of B consists of singleton gaps
of this column. Thus m_B + a_z ≤ 1, since when x and y are both on B
the column must be omitted. If |B| = 3 the second block contains both
y,z, hence m_B + a_y + a_z ≤ 1 and b_x ≥ 3. The same statements hold
with A and B exchanged.

### When no gap can be solitary on B

Let |B| = 2. Suppose all b counts are zero, but a_x is positive.
Every m_A + a_t is between four and six. The blocker test gives
m_B + a_z ≤ 1 for some other z. Thus m_A ≥ 3.

* At m_A = 3, every a is positive and m_B = 0. Applying the test to
  every gap shows that at least two a counts equal one. The remaining
  one is at most three, too few to reach ten placements.
* At m_A = 4, all a counts are at most two. If m_B = 0, all must be
  two to reach ten, contradicting the test. If m_B = 1, one must
  vanish and again there are too few.
* For m_A ≥ 5 the total is at most m_A + 3(6−m_A) + 1 ≤ 9.

This covers the four versus two block sizes at nine taxa, since a
solitary gap on B would need at least four singleton gaps in its
blocker.

### Eight taxa

Let |A| = 3 and |B| = 2. It remains to consider b_x > 0. Its blocker
gives m_A + b_y + b_z ≤ 1. As x is on A at least four times,
a_x ≥ 3. But a_x exposes a four versus four split, giving equality
and m_A + b_y + b_z = 1.

No second b count is positive. Otherwise, say b_y > 0, we similarly
get a_y = 3 and m_A + b_x + b_z = 1. Thus b_x = b_y = 1,
m_A = b_z = 0, leaving m_B + a_z = 2. A blocker for x alone on A
would need m_B + a_z ≤ 1 or m_B + a_y ≤ 1. Both fail.

Therefore m_A = 1. Take the blocker for x alone on B. Its two blocks
have the form xp and yzq with B = {p,q}, all A labels being gaps.
It is omitted exactly at the unique all-A index, so is retained in
all three x-alone-on-A displays. Take also a blocker for x alone on A,
say with y in the opposite block. There is at least one placement with
x,y both on B. Of the at least four placements putting y on B, at most
the three x-alone-on-A placements can put x on A, since all other b
counts vanish. This blocker is therefore also omitted outside the
three selected indices.

Cut the three displays at the common split

    A ∪ {x}   |   B ∪ {y,z}.

It is allowed. On the marked B side with marker r the first blocker
requires rp versus yzq. On the marked A side the second blocker likewise
requires at least one quartet. Its block xU has two or three labels and
its other block contains the marker and at least one A label.

On **five labels with a fixed quartet**, pairwise compatibility of the
other requirements conditional on that quartet suffices. Indeed, fix
ab|cd. A distinct compatible quartet either shares a pair and forces
that cherry, or shares none and determines a unique tree together with
the fixed quartet. In the latter case every other requirement must hold
on this unique tree. If no such pair of requirements occurs, the tree
with cherries ab and cd works for everything.

Apply this to each marked side, using one fixed quartet from the
corresponding blocker. Each two other requirements occur together with
it in at least one of the three marked displays. Thus both marked tables
display on the whole family. Gluing gives the contradiction.

### Nine taxa, both blocks triples

Suppose there is a preferred mixed placement with x solitary. Then
a_x,b_x ≥ 3. The two blocker tests show that no other gap can be
solitary, since a solitary gap would require its reverse count to be
at least three. Also m_A,m_B ≤ 1. The clades

    K = A ∪ {x},     K′ = B ∪ {x}

each occur at least three times. Choose blockers

    c = xu | yzV | B gaps,     h = xp | yzQ | A gaps,

where initially u,V partition A and p,Q partition B, with u,p allowed
to denote sets. Each is aligned since its three gaps stay together in
every joint omission with i. Indeed the edge of c cuts A, so all of B lies on one side. Likewise the edge of h cuts B. This gives at least nine aligned choices each, whereas a column with any preferred mixed choice has at most two aligned choices, by the previous cases and the inequalities above. Their blocks R = yzV, R′ = yzQ share the pair y,z.
The sets of omissions with their preferred isolations have union of size at least eight by the sharpened count. Indeed each crosses the other, with its opposite block outside.
Hence |R ∪ R′| ≥ 6 and some column separates y,z, by the pair-merging
observation. Thus V,Q are pairs and u,p single labels.

Exactly as in E §7 the separating column must be

    e = Vy | Qz | x,u,p as gaps

up to exchanging y,z. Its blocks cannot reach outside the union, since then the mate would fit inside the pair y,z, which the column separates. Thus it uses exactly the six labels in the union. Neither block can meet both V and Q by the same two allowed cuts. It cannot itself have a preferred mixed placement.
Indeed if its frequent solitary gap is t = x or u then the clade Vy+t
cuts both blocks of c. If t = p then Qz+t cuts both blocks of h.
Each would occur in at least three omissions.

Thus e is aligned. Its isolated block Vy overlaps K on the pair V with
union of size five. Exposing K puts x with Vy whenever e is retained,
since Vy crosses the cut while Qz lies outside. The sharpened count
gives at least 3+4 omissions admitting their intersection, impossible.

### Simultaneous repair

Each original block is now an allowed clade in at least four preferred occurrences. In the simultaneous repair of E §7, distinct triples sharing two labels and distinct four-label blocks sharing three labels are excluded by the sharpened overlap bound above, as are a triple and a four-label block with intersection two on nine taxa. The equal-block argument now has nine joint omissions, still more than six. These are the only frequency inputs to the repair.

Take a display omitting d minimizing the number of distinct selected cuts crossing both blocks of d. At an offending cut, treat **all** retained columns separated there, including any that originally selected a different cut. By E §7 at most one solitary gap label on each side needs moving to the cut. Use the resulting allowed isolations for all these columns. For every other column its original nested side still separates its blocks after removing any moved label there, by the allowed-cut argument of E §7. No new offending cut is needed. This contradicts minimality, since zero offending cuts would display d as well by contracting unselected edges and resolving a possible single-vertex contact.

All cases at k = 11 are excluded. By E we have 8 ≤ k ≤ 10. The singleton cover and the bound of three gaps per column give n ≤ 3k ≤ 30.
