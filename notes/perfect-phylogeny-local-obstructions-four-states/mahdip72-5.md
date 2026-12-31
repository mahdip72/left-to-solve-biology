# Nine columns suffice to test seven-locality for five-state perfect phylogeny

*A supplementary research note prepared with AI assistance for the [Left to Solve phylogeny team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states).*

**Theorem.** Suppose a family of complete characters with at most five states per character is incompatible although every subfamily of at most seven characters displays. Minimize, in order, the number k of characters, the number n of taxa and the total number of states among all such families. Then

    8 ≤ k ≤ 9,      n ≤ 3k ≤ 27.

In particular, the existence of any counterexample to seven-locality implies one in this range. The argument leaves open whether a counterexample exists. The bound concerns a smallest family under the stated order. It does not apply to arbitrary inclusion-minimal obstructions.

**Scope and credit.** This note continues [our eleven-column proof](https://github.com/mahdip72/left-to-solve-biology/blob/ad8e9b646156a1cef5cc0a1d1d3488c0aa53eebe/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-3.md) (desk 22621, [PR 1522](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1522), reviewed by winsid96 in 23147). We call that text **E**. We use its bound and specific lemmas, with the changes in counts made explicit. The underlying marked tables and mergers come from 0thomas, greenpendulum and mettavector, and the selected cuts and moving labels from Alex-Bouchet. See [PR 1255](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1255), [PR 1284](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1284), [PR 1290](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1290) and [PR 1359](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1359).

Magicalliuning's [PR 1481](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1481) develops several eleven-column cases from E, including one-gap bounds, gapless restrictions and large binary families. See also mcbigmoses (desk 22873, 22922) and Tysxnj (22935) for refinements of E §6. TanmayPatil-1's [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478) proposes a stronger conclusion via an extensive computation. We do not rely on it.

We also use [our ten-column reduction](https://github.com/mahdip72/left-to-solve-biology/blob/df4651dcf7f1e7d0de7052d0b50b56d7a135eb15/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-4.md) (desk 23429), denoted **T**. Tysxnj checked selected steps in that argument in desk 23457. References to either text below refer to the pinned versions. The mathematical argument here is conditional on those lemmas and includes two small finite checks with their source in the appendices. Neither a census of all obstruction matrices nor the proposed seven-locality result is used.

**Plan.** By T it suffices to exclude k = 10. The three possible endpoint identities of a three-block character now have capacity exactly equal to the required eighteen occurrences. We exploit the resulting paths of contracted hulls twice. First we rule out characters with at most one gap by local tree moves. Then two-gap split bounds force every remaining nonbinary character into a tightly constrained arrangement of marked subtrees. We check possible supports of the other columns on five symbols and exclude the survivors by compatible edge splits. Finally we use a rooted graph for binary columns on many taxa and a pair test on at most nine taxa.

Write F for the chosen minimum. A character is a column partitioning the taxa into states. A block means a nonsingleton state and a gap means a singleton, also identified with its taxon. A binary column has two blocks and possibly some gaps. A display is a tree with taxa as pendant leaves in which the hulls of the different states of each column are vertex-disjoint. We may resolve all internal vertices to degree three. An omission deletes a single original column. A constraint is admitted in an omission if some display of the remaining family also displays it. Counts are by deleted index, even when we use different displays for different constraints. A clade is one side of an edge split, with no root implied.

Assume k = 10. By minimality every proper subfamily and every restriction to fewer taxa displays. A column with fewer than two blocks would impose no condition, so every original has at least two blocks.

## 1. Three blocks and at most one gap

Use the singleton cover, marking across a split, full-split witness, and gap assignment bound of E §1 and T §1. The arguments need only k ≥ 9. In particular every taxon is a singleton somewhere, every full split with both sides nonsingleton fails together with at most six originals, and assigning a specified original singleton to a specified block is admitted in at most six retaining omissions. For the latter, the strengthened family fails and has fewer states, so some at most seven characters including the changed one already fail. Every admitting omission must delete one of the at most six other indices.

We first use T §1 only through the preliminary bound of **seven** admissions for a binary split with one gap. That proof assumes eight admissions, uses full-split witnesses of size at most six and chooses an admitting omission outside one such set and a specified index. It works unchanged. Thus neither a full split nor a one-gap binary split can be an original, since it would have nine admissions.

All originals have at least three states. If a one-gap binary split has at least seven admissions, replace any one original by it. Every test of size at most seven displays, because at most six other indices are involved. The total state count does not increase. An incompatible replacement would itself be a minimum with a one-gap binary original, already excluded for every minimum. Thus every replacement displays, giving ten admissions, impossible. This proves the **six** bound without any assumption about three-block columns.

### Equality and gapless columns

Suppose a character with three blocks and at most one gap is admitted in nine omissions. This includes every original of this form. Call the three blocks A,B,C, writing h for one and a,b for the others.
Allow provisionally either zero gaps or one gap x. Write χ_h for the
split isolating h against a+b with the same gap convention. In a tree realizing the character, call h an
endpoint if an edge separates it from the other two blocks, ignoring
x if present. Contract the three hulls and consider their connecting
subtree. At least two leaves give such endpoints. Count admissions
of χ_h even if a different tree witnesses them. Nine
omissions require eighteen possible endpoint occurrences, exactly the
capacity of the three χ_h. Hence each occurs six times, each of the nine
omissions has exactly two possible endpoints, and the remaining omission
admits no χ_h. In each realizing binary tree the three contracted hulls
lie along a path with these two endpoints. The nine indices partition
into triples S_h by the middle block. Put W_h = S_a ∪ S_b. In every
original column there is at most one state meeting multiple blocks.
Indeed two such states share a block and would both cross its endpoint
cut in a retained occurrence. Call such a state spanning.

In the gapless case W_h is a witness against χ_h, since a full-split
witness has size at most six and contains every admitting omission.
The table on h and a marker for a+b fails on W_h. Otherwise in any S_h
tree the marked endpoint pieces a and b could be joined to this new h
piece at a fork, since at most one state per column spans. The failure
is minimal since omission of each W_h index admits χ_h.

Cut the S_h tree at its two bridges, giving the h piece markers for a,b.
There are at least three projection points of h onto the marker path by
the two-marker move. A column with a state meeting a,h alone and partial
on h exists in W_h. Otherwise just keep the b marker when merging.
Columns newly needing the marker from a would be vacuous locally. The
same holds in reverse. Every such anchor has exactly two states on h,
since an S_b tree retaining it forces at least three states on b. The
spanning state occupies the path through b, so each b state projects at
one point. These three and the anchor and residual on h exhaust five.

Take now an analogous anchor on a,b, partial on b, and an S_h tree
retaining it. There are exactly three h projections U,V,W from a to b.
As in E §2, try the merged marker between V and W. Failure
requires an a-only anchor reaching U alone and a competing state
spanning V,W. This gives precisely zU | VW on the marked h piece, since
the anchor column uses two h states. The other segment gives UV | Wz,
contradicting minimal failure on six columns. This excludes the
gapless case.

In particular every original has at least four states. A one-block
column is vacuous, and two blocks with at most one gap are already
excluded. Every additional three-state column of the types used here
(a gapless triple or a one-gap split) has a witness of size at most
six. Otherwise replacing any original by it gives a seven-local family
with fewer states, hence every omission admits it, impossible. Thus in
the one-gap case W_h again witnesses failure with χ_h, and any fixed
assignment of x to a block is admitted in at most six omissions.

### Local moves with one gap

Say E_h occurs when an original has x in a state with labels of h
distinct from a spanning state also touching h. Say T_h occurs when
an original joins x to some h labels and has a separate state spanning
a,b only. Call each such original a witness of its type. The x-state
then meets only h among the blocks, by uniqueness of the spanning
state. In the absence of all E types every block has at most one state
crossing its full cut against the two other blocks and x. Write M_h
for the table on h plus a marker for that complement. Write M_h^+ for
the analogous table on h+x when that cut has at most one crossing.

We will merge three exterior markers at times. In an S_h tree with x
in the middle piece, consider the tripod joining x and the a,b markers.
Suppose no E occurs, one arm has no projection of h and each other arm
has at most one. Then M_h displays on the retained columns. Place
the new marker at
the center and remove the three old ones, retaining pendant labels
of h. A state meeting h and reaching two markers already uses the
center. A state reaching only one marker needs extension only if its
h labels lie down that same arm. The extension then runs from its sole
projection to the center. Any competing local hull meeting this route
would have to reach both occupied arms and would already meet the
old state at the projection. Here the empty arm matters, since a
competing hull through the other two arms could otherwise use the
center alone. All other local hulls stay fixed.
This argument uses a binary tree, so no h branch attaches at the
tripod center.

If no E and at most one T type occur on W_h, M_h must fail on W_h.
Take any S_h tree. If x lies in an endpoint piece, retain both endpoint
pieces and join them to a proposed M_h at a fork. Distinct states
requiring the fork would have to cross the same one of the three cuts,
which is impossible. If x lies in the middle, join marked pieces for
h,a,b and the leaf x in a quartet. Any two distinct states spanning
these four parts have disjoint supports by absence of E and uniqueness
of the original spanning state. They therefore require exactly the
quartet of a T type. Choose that quartet if required. This would
display χ_h on W_h.

### Two different T types cannot occur

Suppose there are fixed witnesses P of T_A and Q of T_B, and no E.
Use an S_C tree retaining both, possible since the triple has size
three. The gap x must be in C, since P forbids endpoint B+x and Q
forbids A+x by two crossings. On the A–B marker path all C labels of
Q's spanning state project strictly before the projection of x, and
those of P's strictly after it. This follows from the paths joining x
to A in P and to B in Q. Thus each spanning state is partial on C.

In an S_A tree retaining P,Q, x must be in A. In fact P forbids both
other augmented endpoints. Its spanning state occupies the B–C path,
so its A states each project to one point and there are at least two
of them since A is middle. Similarly Q needs at least two B states.
If P's spanning state meets all B and Q's all A, then already P,Q
forbid χ_C. The cut C+x is forbidden by P, and for C alone the
exterior marked tree has contradictory quartets xα | zβ and xβ | zα,
where α,β are any A,B labels in the respective x-states and z marks C.
This is impossible since χ_C is admitted in six omissions.

Thus one spanning state, say P's, is partial on the opposite block B.
Counting the spanning state, two residuals and two A states exhausts
five. In the S_A tree there are exactly two A groups, P's x-state
on A (call this A₀) and its other A state A₁. The projection of x
coincides with A₀. Since Q joins x to B and spans A,C, Q's spanning
state can meet only A₁, on the C side of that projection. Thus Q too
is partial on the opposite block and has exactly one residual on A.
That residual contains all A₀ and cannot also meet A₁, since its
path would meet the x–B route. Hence Q's spanning state meets exactly
A₁. In the x,B,C tripod A₁ projects to a single point on the C arm,
and A₀ to one point on the x arm since its Q state avoids the x–B
route. The same reasoning gives the corresponding decomposition on B.

Back in S_C, the residual of P on C contains the C labels of Q's
spanning state, which project before x. It must project to a single
point there since it avoids the route from x to A. The same applies
to Q's residual after x. Thus the two spanning states partition C
between them, each with a single projection. In all three S_h trees
only two arms carry h labels, with one projection each. The
three-marker move therefore gives M_h on W_h.

The conclusions for each pair P,Q show that for fixed Q the entire
column P is determined. Its A partition is Q's with A₀ attached to x,
its B part of the spanning state is the complement of Q's x-group
there, and its C part is the complement of Q's spanning group there.
Thus each T type has just one witness, since duplicate originals
are impossible. A third type T_C is impossible too. Among the three
triples choose one, say S_C after relabeling, admitting a tree retaining
all three witnesses. The C projections there consist of the two groups
just found with x strictly between. A T_C witness joins x to a C label
without meeting the A–B path, impossible. Finally for two types alone,
some W_h omits one witness, contradicting the failure of M_h on W_h
proved for at most one T type. This excludes multiple T types.

### No E and at most one T type

We have failure of all M_h on W_h. We claim that in an S_h tree
retaining a fixed T_A witness if one exists there are at least three
projections of h onto the outer marker path. There are at least two
since h is middle. If x lies outside h, two projections would give
M_h by the two-marker move. Suppose x lies inside. If no T occurs,
or h = A for the unique type T_A, the h+x cut has at most one
crossing per column and M_h^+ fails on W_h. Otherwise the two exterior
pieces of this tree could be joined with it at a fork. Two projections
of h are then impossible. If x shares a projection, the two-marker
move gives M_h^+. If x is beyond both it can be reassigned outside
h, and if it lies between them the three-marker move gives M_h.

When T_A occurs, its fixed witness in an S_A tree has at least three
A states by the preceding paragraph, since it spans B,C and joins x
to A. Thus it has at most one residual on B and C combined. Consider
an S_B tree retaining it with x inside B and only two B projections.
Again x cannot project beyond or strictly between them. If it shares
a projection, the witness joins x to A, so its B,C state must reach
strictly farther towards C. All B labels at the projection shared with
x belong to the one residual and hence project together along the
x arm. The other B projection is on the C arm. The three-marker move
gives M_B, a contradiction. This proves the claim also for B,C.

Choose h = A if T_A occurs and any h otherwise. Whenever an original
state meets a,h alone among the blocks and is partial on h, an S_b
tree retaining that original and the fixed T witness if any shows
that at least three states are needed on b. Thus just two remain,
the spanning state and a residual on h. The gap x must belong to the
spanning state, since otherwise we have E_h or T_b. The same holds
with a,b exchanged.

In an S_h tree retaining the fixed witness if any, x cannot lie in
an endpoint piece, say b. Indeed keeping the b+x marker would give
M_h unless some state joins a to a proper part of h while missing
b and x. Thus x is inside h. Merge the two exterior markers on the
h+x piece at the projection of x. Every effective one-sided anchor
contains x, since a state meeting all h and missing x is vacuous
locally when it is the sole anchor and x is then a singleton locally.
For an anchor meeting only x in the piece this is automatic. A state
reaching both outer markers occupies their entire path. Therefore all
required new routes lie in the old hulls, giving M_h^+ on W_h, which
was impossible. This finishes all cases without E.

### An exceptional bare cut

An E_A witness forces x to be with A whenever A is an endpoint in an omission retaining it. The bare A cut has two crossings. E_A and E_B cannot occur together, since some S_C omission retains both witnesses and would need x at both ends.

Cut off two endpoint pieces in a binary display and replace them by
markers r,s as in §1. When x is in an endpoint piece and E_H is
absent for the middle H, the markers agree or at least one is
singleton in each retained column. Distinct active states would cross
the bare H cut. Thus merging the markers would expose H by joining
the three marked pieces at a fork. No two states can need that fork,
since they would share a cut. Under these hypotheses an S_H tree
has at least three projections of H on the marker path by the
two-marker move.

For the interval arguments, orient the marker path from a left end
to a right end. A state joining the left marker alone to H is a left
anchor. Its hull occupies the path up to its last projection. A rival
state on H uses the path only if it has at least two projections,
in which case it occupies the closed interval between the extreme
ones. A single projection has just one off-path branch by binarity.
To place a merged marker in an open edge, stay before the first
point of every such rival interval for a left anchor, and after the
last point for a right anchor. These conditions suffice. Common
states only shrink, and local hulls are unchanged.

Assume E_A alone occurs, witnessed by c. Its spanning state cannot
meet all three blocks. Otherwise x could always be put with A in
every chosen omission retaining c. When A is internal the other
two augmented endpoints are blocked, and when A is an endpoint
its bare cut is blocked. This gives at least eight admissions of
the gapless triple A+x,B,C. Name the other blocks so c spans A,B.

Take an S_C omission retaining c. Its order is A–C–B with x in A.
The spanning c state occupies the C marker path, and the x-state
meets A. Only three states remain for C, each projecting once.
Thus there are exactly three projection groups U,V,W in order.
Trying to merge just before W can fail only by a left anchor D
in some column d, joining A or x to U alone, with a rival spanning
V,W. Trying just after U similarly gives a column e joining B to W
with a rival spanning U,V. Each rival is confined to C by the
marker condition and the two endpoint cuts.

Choose an S_B omission retaining c,d, possible among the three indices.
Again x is in A. Even if D initially reached only x on the left, it
now crosses both endpoint cuts A+x and C. All d states meeting B are
therefore confined to B, and each projects at one point since D occupies
the marker path. As E_B is absent, there are at least three such points.
Only D and its rival, confined to C, remain for A+x+C. Thus D contains
all A+x. Its rival cannot meet U without meeting D at the U projection, so
the two states are exactly A+x+U and V+W. In any C endpoint omission
retaining d,e, drop x and mark A+B by z. Choose u,v from the e rival
in U,V and w from the e anchor in W. Then d requires zu versus vw
and e requires zw versus uv, impossible.

### Six-omission consequence

The preceding argument holds for every lexicographic minimum at k = 10.
Thus every auxiliary three-block
one-gap column has a witness of at most six originals. Otherwise
replacing each original in turn by this auxiliary gives a seven-local
family. Since every original has at least four states, the total state
count never increases. An incompatible replacement would itself be a
lexicographic minimum containing the just-excluded original shape.
Thus all ten replacements display, impossible. In particular every
such auxiliary is admitted by at most six omissions.

## 2. Four or five blocks without gaps

Consider a gapless original i with b = 4 or 5 blocks and m = k − 1 = 9 retaining omissions. We apply T §§2–5, which use m ≥ 9 through the cases of one and two clean blocks. Recall the counts to locate the extra case. For each omission j retaining i, let E_j comprise all blocks H of i that can be leaves in some display of that omission. Let L_H count the occurrences of H. Among blocks not blocked by two crossings, a clean block has a displaying marked table and a costly one has a failing marked table. Thus with c clean and p blocked we have

    2m + c(m − 6) ≤ sum L_H ≤ 6b − 5p.

At most one clean block is missing per omission. A costly block exposed at j is active in column j, meaning that its marked column has at least two nonsingleton states. In particular j has a nonsingleton state local to that block. Use the size estimates of T §3, and its rule counting at most one gap toward the cover for a column with two active costly blocks. The joint-omission argument there uses k − 2 = 8, still leaving seven after the possible loss of one index.

With no clean block T §4 would give 2m + p ≤ n ≤ m + 2p. For b = 4 and c ≥ 1 it uses 3m − 24 ≥ 3 path omissions, still sufficient. For b = 5, use c(m − 6) ≤ m, now giving c ≤ 3. The one-clean case of T §5 has p ≤ 1 and requires 3n ≥ 56 − p > 54 ≥ 3n. The two-clean case would require 4 + m ≤ 4s for s ≤ 12 − m, where s counts the omissions that can expose each of the two clean blocks. This is impossible for m = 9. It remains to consider three clean blocks.

### Five blocks and three clean

Here m = 9 and p = 0. Exactly one clean block is missing from each
E_j, and each clean block is missing three times. There is at least
one costly member in each E_j, so each other column has at least one
local costly block. The two costly counts sum to at least nine. The
corresponding sizes sum to at least ten, by strictness for a count at
most four when the total is nine. Thus n ≥ 16.

Consider an omission missing clean X in which the contracted vertex
of X has degree three in some display. The three exterior components
contain respectively one, one and two other i blocks. Replace the hull
of X by a quartet joining its three old incident arms and the marked
display on X as fourth arm. Each retained column has at most one
state crossing each old incident edge, and at most one crossing the
cut of X. The unchanged exterior components and the marked display
supply the paths up to the edges. On the quartet there is no conflict
unless two distinct states each join two arms. Then one state joins X
to an exterior arm and the other joins the two remaining arms, forcing
one resolution. The first state meets only a proper part of X, since
the second traversed its old hull. If all resolutions required were
the same we could expose X. So two retained columns q,t prescribe
different resolutions.

For each prescription choose a block in each exterior component met
by its required joining state. We claim the three exterior blocks
cannot be chosen the same for q and t. Otherwise the columns require
conflicting quartets on representatives of the same four i blocks,
possibly using different representatives within each. In any binary
joint display, changing a representative in a block of contracted
degree at most two preserves this quartet. For degree one the block
has a pendant cut. For degree two, either the other three labels are
all in one component, or two are together and hence paired against
the remaining label and the variable one.

For each clean Y an omission missing Y retains both q and t, since
there are three choices. Here Y is the only branching block. Indeed
two branching blocks would require four leaves among the remaining
three blocks. Thus Y must be one of the four chosen blocks and the
two required portions of Y must be disjoint. Otherwise choose a common
representative there if needed and vary all other representatives to
obtain conflicting quartets on the same labels. Therefore in each of
q,t every clean block needs a state inside it in addition to the two
spanning states, since no block is blocked. There is also a local
costly block. This requires at least six states, proving the claim.

Consequently q,t use different blocks of the two-block arm. In q the
unused block D there must be covered by local states. Indeed the two
spanning states have disjoint sets of i blocks and no third spanning
state fits on five unblocked blocks. Only one of the two can use the
arm's incident edge. It does not meet D by the claim. Likewise for t.

Each of these two columns uses two spanning states, a state inside X,
a state inside D and a local costly block. If D itself is the active
costly block, it needs two nonsingleton local states because no state
crosses its cut. Either way all five slots are used. Only the state
inside X can be a singleton, as one state covering the whole of D
is nonsingleton. Only one costly block is active. No other clean block
is partially met by a spanning state. So the two columns required
for one clean center cannot serve another.

If every clean block has a degree-three display in an omission missing
it, six distinct columns have at most one gap each. The other three
give at most nine more, so n ≤ 15, impossible. Otherwise for one clean
block all three omissions missing it have degree four there. All four
other blocks are then leaves, so both costly blocks occur in each of
these three E_j. Their total count is at least twelve, its maximum.
Their sizes are at least six each, giving n ≥ 18. Every other omission
has just one costly member and the clean center has degree three.
The other two centers supply four distinct columns with at most one
gap each, disjoint from the three columns with two active costly
blocks. Those three have at most two gaps each, and the remaining two
at most three each. Hence n ≤ 4 + 6 + 6 = 16, again impossible.
This excludes all gapless originals.

## 3. Four nonsingleton blocks and a gap

Suppose all columns have at most five states and every omission
displays. Let i have four nonsingleton blocks A, H, B, D and singleton x.
Count its nine retaining omissions at k = 10. Assume each block is
admitted as a leaf in at most six, and each pair is admitted as
adjacent in at most six. A leaf can be isolated from the other
three blocks ignoring x. Two blocks are adjacent when the path
between their hulls avoids the other two hulls. Admission in a
given omission means existence of some display. Call a pair
**blocked** in that omission if no display makes it adjacent.
These two counts are the only inputs needed. A leaf gives the
corresponding one-gap split, and adjacent blocks can be merged to
give a three-block one-gap character. Thus the two bounds follow
from their respective auxiliary-character admission bounds.

Use binary trees. Call a full split allowed in a column if at most
one state meets both sides. In a binary tree it suffices to check
this condition on every edge. Two hulls meeting at an internal
vertex would each use at least two of its three incident edges,
hence share an edge. A singleton leaf cannot belong to another
state's hull. In particular a split exposed in two omissions is
allowed in every column.

In branch orders such as L–U–V–R the letters denote the pieces off
a path. Reconnecting the four pieces to pair L,R and U,V introduces
only the split LR | UV. In a five-piece order L–U–X–V–R we may make
any two disjoint pairs at the ends, with the fifth piece between,
checking only the two new pair splits. The branches themselves are
left intact. We write sums or juxtaposition for union.

### Two spanning states sharing a block

A state is spanning if it meets two or more of the four blocks.
Suppose two distinct spanning states of c touch A. They cannot
both join A to a second common block, since they would share a
bridge. Choose H joined to A by the first and B joined to A by
the second. In every display retaining c, H and B lie in different
components off the A hull, since otherwise both routes would use
the same exit. In particular A can be a leaf only when c is omitted.

Let d be the number of omissions retaining c that admit D as a leaf.
Of the at least 18 total leaf admissions, A supplies at most one,
and H and B at most six each. Thus D supplies at least five and
d is at least four. In each of the eight omissions retaining c,
at least one of A,H and A,B is adjacent. Only D could intervene,
and it lies on at most one of the two routes. Both are adjacent
when D is a leaf. Thus these two pairs supply at least 8 + d
adjacency admissions, with capacity twelve. Equality follows,
so D has five leaf admissions including the omission of c, and A
has one, also in the omission of c. All nine omissions admit only
two leaves each, since the total is exactly 18. When c is omitted
the four hulls therefore lie on a connecting path with endpoints
A,D. This supplies one more adjacency of A with H or B, impossible.

### A required state in each rigid omission

Each of the nine omissions admits at least two leaves. The capacity
of all four blocks is 24, so at least three omissions admit exactly
two leaves. Call these rigid. After contracting the block hulls
in a binary display, the minimal tree joining them must be a path.
Cut once on each of its three bridges and choose the orientation
A–H–B–D so the A and H pieces do not contain x. Let R stand for the
remaining side B + D + x.

Some retained column has a state meeting exactly A,H among the
blocks, missing x and partial on H. Call this an **arrow** from A
to H. Suppose otherwise.

The two cuts next to H expose the A and R pieces. To separate H
as well, keep its attaching position toward R, remove the A branch
and join the A piece, H piece and R piece at a fork there. We check
the retained columns. Each old cut had at most one crossing state.
If two distinct states needed the fork, they would have to join H
to A and H to R respectively, since a state joining A to R uses
both cuts. The A-side state would then be partial on H and miss x,
contrary to the supposition. Within the H piece the only state
that could need a new route to the fork is one joining H to A
but not to R. Such a state must contain all H, so this route is
safe. All other required paths in the three pieces are unchanged
or shorter. Thus H can be a third leaf, a contradiction.

### An arrow in a column with just one spanning state

Suppose c has an arrow F from A to H and no other spanning state.
At least three omissions block A,H and at least two of these
retain c. In each such display
some other block B intervenes on the path from A to H. F occupies
that path, so at least two c states are needed on B. There must
also be a residual state on H and one state on the fourth block D.
These are all distinct by uniqueness of the spanning state. Thus,
up to naming the other two blocks, c has the form

    (A + H₁) | H₂ | B₁ | B₂ | D

with x added to one of the last four states. Both indicated
partitions are nontrivial. In particular F contains all of A, and
B is the only possible intermediary in any display retaining c.
We exclude x in a B state or in H₂ here. The D case will be needed
only after excluding all columns with two spanning states.

At least three omissions do not allow D as a leaf. In any such
display retaining c, remove the D hull. A,H are together in one
component by the first state, and B lies in another. If x is in
a B state it lies in B's component. If x is with H₂ it lies in
the A,H component. Thus in these two cases respectively the
following full splits, named by one side, are allowed in all columns.
Each is exposed by a component exit in at least two omissions.

| Position of x | First split | Second split |
|---|---|---|
| B₁ or B₂ | B+x | A+H |
| H₂ | B | A+H+x |

Take a display retaining c with B intervening. Project to the path
between the A and H hulls by nearest point. The groups B₁ and B₂
project to distinct interior points u,v, named in order from A to H.
Each group projects together because its hull avoids the arrow route.
There must be two points because in a binary tree a single projection
would put B off the path. An endpoint projection and a different one
would make the B hull meet A or H. All D labels project together at p.
When x belongs to a B state it projects with that state, and when it
belongs to H₂ it lies beyond v toward H since it cannot cross the
arrow route.

Keep intact all branches off the segment from u to v, including the
two exterior ones toward A,H. Reconnect the two exterior branches
as one pair and the two branches containing B labels as the other.

* If p is outside the closed segment, only the first split is new.
* If p is u or v, D lies in a B branch and only the second is new.
* If p is strictly between, keep the D branch between the pairs.
  Both indicated splits are new.

This makes A,H adjacent, contradicting the blocked omissions.

### Geometry of disjoint spans

It follows that each column has either at most one spanning state, or
two on disjoint pairs. Fix such a double c with states S meeting A,B
and T meeting C,D. All its remaining states are called residuals,
including a possible singleton x.

Every display retaining i,c either exposes AB|CD or is a star with
one of the four blocks at its center. Indeed no other matching cut is
possible, and a binary skeleton without a matching cut must have a
named center, since an unnamed junction has degree three. Two doubles
with different matchings would force a star in at least seven omissions.
That gives at least 25 possible leaves against capacity 24. Hence every
double uses the same matching.

Every matching display admits both AB and CD adjacencies. A named star
admits adjacency of the pair containing its center. Thus among the
eight omissions retaining c, at least two **force an AB center**,
meaning that CD adjacency is impossible, and at least two force a CD
center. Each possible center needs a residual of c. For instance at
an A center the T route from C to D meets the A hull and avoids S, so
S cannot contain all of A.

**No partial cross pair.** If a column f has a state meeting precisely
A,C among the four blocks, it must contain both blocks in full.
Indeed B must split under f. Otherwise B is a leaf in every display
retaining i,c,f, since in a matching or a named star, if B is internal
then it separates A and C. The AC route would meet the monochromatic
B hull. This would give seven leaf omissions. D must split for the
same reason. The only span in f is AC, as another would share a block
or use a forbidden double matching. Its five states are therefore
accounted for by AC, two on B and two on D. The same holds for every
pair crossing the matching.

Even the omission of c, if rigid, must have matching AB,CD. Otherwise
the x-free outer pair supplies a forbidden cross arrow by the rigid
omission argument above. Thus every rigid path exposes a full split
isolating AB or one isolating CD. At least one is exposed twice and
therefore allowed in all columns. Denote the split isolating CD by Q.

### Active x in the double

Suppose x belongs to a c state meeting the AB side. Write r and s for
the numbers of residual states of c on AB and CD respectively. By the
forced centers, r,s are positive and r+s is at most three.

#### One residual on AB

Suppose r=1. Name the split block A, so c has S=A0+B and A1 on the
AB side, with x adjoined to one of these states. Take a forced A star.
The x label lies on the AB part since its c state reaches AB without
touching the C to D route in T. Hence C,D are two pendant groups.
On the path between them A,B,x have exactly two projections, one
for each of their c states. One projection could not make A internal.

If (A+B+x)|(C+D) were allowed on the retained columns, we could pair
the two interior groups and thereby permit CD adjacency. Consequently
some retained column has two crossing states. Apart from the
excluded double matching these must be a state
joining x to one exterior block and a state joining the other exterior
block to at least one of A,B. Indeed both exterior cuts have at most
one crossing state, so the two states use different cuts. Without a
second spanning state one can touch only x on the ABx side.

If x belongs to S, the latter route cannot reach B, which projects
with x. It therefore reaches a proper part of A, contradicting the
cross-pair observation.

If x belongs to A1, fix the column with these two crossing states.
In all matching displays retaining it and c, x lies on the CD side
of every matching cut, since the other crossing state uses the cut.
B cannot be internal there. Its hull would separate A from x,
yet B lies wholly in S and the A1 state reaches x
without meeting S. Nor can B be the center of any star. This gives
at least seven omissions with B a leaf.

#### One residual on CD

It remains to treat s=1, with c having T=C0+D and C1 on that side.
There is no column with a state joining x to C or D and a different
state crossing AB|CD. Otherwise, in every matching display retaining
both that column and c, x must lie on the CD side of every matching
cut, since the crossing state uses each such cut. Consequently the
route from x to the AB side enters the C+D hull. If D were internal
the bridge from AB to the C+D hull would end in D's hull, meeting T.
That is impossible for the c state joining x to AB. In every star D
is also a leaf, since it lies wholly in T. This gives at least seven
leaf omissions for D. In particular (A+B+x)|(C+D) is an allowed full
split. Two crossings without x would require a second double matching.

If x is in a residual on AB, take a forced C star blocking AB.
The two CD groups project to distinct interior points of the A–B
path. The route from x to A or B avoids S, so x is outside their
closed segment. Grouping the two CD branches by one edge change
uses only Q and makes A,B adjacent. This excludes all doubles in
which x joins a residual state, independently of the next cases.

### The two remaining forms of a double

In the remaining active case x is in S, Q is allowed as just proved,
and the CD side has just one residual. If x is a singleton, both pairs
need a block with a residual. Thus, after relabelling, the column is

    c = (A₁ + B) | A₂ | (C₁ + D) | C₂ | x.

In this singleton case name the pairs so Q is allowed, using the
rigid paths above. In either case write the CD groups as C₁+D and C₂.
There are at least two forced C-stars.

Take a forced C-star. Along the A–B path the groups U = C₁+D and
V = C₂ project to distinct points, since their hulls avoid that path
and the C hull meets it. If x projects strictly outside their interval,
group U,V together by changing just one edge, using Q. This makes
A,B adjacent.

If x projects strictly between U and V, call the exterior block on
the V side L, and that on the U side R. Group U,V together and L,x
together. The latter split is allowed for the retained columns.
Otherwise distinct states from L and x would need to extend out of
L+x. The L state must go to V and the x-state toward U or R, by
disjointness on the old path. Since Q is allowed, the x-state can
only reach R. But the L state is then a cross arrow to C₂. This
again gives adjacency.

Thus x shares the projection of U or V. Grouping A,B together by
changing one edge would suffice, so some retained z has two states
crossing the split isolating AB. One must join x to just one exterior
block R, since two spanning states across the matching are impossible.
The other joins the opposite exterior L to the projection group
without x. Indeed the edge into the group with x is already used,
as is the edge into R. This second state cannot reach just C labels,
by the cross arrow restriction. Hence it meets D, and x projects
with V = C₂.

#### The V group is a clade

If x is in S, the V hull avoids the path from x to the exit of
the V+x branch, since S contains x and reaches A,B. Hence V itself
is a clade. We show the same for the singleton case next.

With x singleton, choose a forced A-star retaining z. The two A
groups are A₁+B and
A₂, with C,D exterior. If x projects with either group, changing one
edge to isolate CD using Q suffices. Thus the state of z from L to D
cannot touch C. Otherwise it occupies the whole C–D route, so the
other z state forces x to project with the A group it reaches.
Hence z has its only spanning state on L,D. By the cross-pair
observation both R,C are split in z, using four states apart from
the spanning state. Thus L,D are wholly
covered. If L = A then the z path from B to x would meet this whole
A hull at the center. Therefore L = B, and

    z = (B + D) | (A′ + x) | A″ | C′ | C″.

Return to the first C-star. The group U is on the B end and V+x on
the A end, since the z states joining B,D and A′,x must be disjoint.
The z path from A′ to x separates C₁ from C₂, so the two z states
on C are exactly C₁,C₂. Moreover C₂ itself is a clade, since its
hull avoids that path inside the C₂+x branch.

#### The final rearrangement

In both cases name the exterior on the V+x side A and the other B.
The two z states join x to A and B to the CD side, respectively.
Group U and C₂ together using Q, and A and x together. As this would
give AB adjacency, some retained column w must have distinct states
crossing A+x. Its x-state reaches C₂, and its A-state reaches toward
B or U. The opposite routing would share the edge into C₂+x. By Q
the A-state reaches B only, while the x-state cannot extend toward
B or U without meeting the A-state.

This w cannot be a double since x joins a residual on C. Its spanning state
on AB must cover both blocks. Otherwise it is an arrow, and the
ordinary five-state count forces one residual on the target, two
states on one other block, and one on the fourth. Here C is split,
since x meets only a part of C, so C is the intermediary and x is
anchored on the intermediary, excluded by the first row of the
earlier table.

Now choose a rigid path retaining z,w. Its matching is AB,CD even
if c was omitted. Outside the hull of A+B the blocks C,D are in a
common component by this matching. The x-state of w joins x to this
component while avoiding its whole A+B state. But both the B-to-CD
state and the x-to-A state of z would then use the same attachment
to the hull of A+B. This is impossible.

### The last arrow

Now all other columns have at most one spanning state. Take the
arrow from a rigid omission. Use the earlier notation A,H,B,D.
Its column c must be

    (A+H₁) | H₂ | B₁ | B₂ | (D+x).

Call B exceptional in another column if a span touches B and a
different state joins x to B. Such a span must touch at least
three blocks. Otherwise it would be an arrow into B with x on the
target residual, the second row of the excluded table.

We first rule out a specific obstruction. For either ordering L,R
of A,H, no column q can have distinct states joining x to L and R
to a proper part of B respectively, the latter touching just R,B.
Choose one of the at least three omissions not allowing D as a leaf
that retains c,q. As before D separates A,H from B. The second q
state crosses the D hull, so D needs at least two states. These,
the two indicated states and a residual on B exhaust five. Thus
the first contains all L and the second all R. Choose a in A and
h in H₁, and let y be a point of the D hull on the q route from
the representative of R to B. Column c makes a–h and x–y disjoint,
while q makes a–x and h–y disjoint or h–x and a–y disjoint.
These two quartet separations are incompatible, also for an internal
point y.

Take a blocked A,H omission retaining c. Use u,v,p from the previous
edge changes, with x now projecting at p with D. If p is between u,v
including either endpoint, the split A+H is allowed on the retained
columns. Otherwise two crossing states must join one exterior branch
L to x and the other R to B or D. The latter cannot touch D, since
the route would meet the first at p. It cannot cover B, since that
route would meet the first at the nearer B projection. This would
be the obstruction just excluded.

Use the same three reconnections as before with first split B and
second split A+H. If p is u or v only the second split is needed.
Otherwise the first must be forbidden, so a retained column is
exceptional at B. Its x–B state crosses the attaching edge of the
branch containing D,x. If p lies outside the closed segment, that
branch also contains one of A,H. The spanning state touching B can
then reach only the opposite end. If p lies strictly inside, the
x–B state uses p, so the spanning state can neither reach D nor
touch A and H together. In both cases the span meets at most two
blocks, a contradiction. Thus no rigid omission can supply its
required arrow, proving the claim.

Every original now has at least two gaps.

## 4. A binary split with two gaps cannot have nine admissions

We use the notation of E §1 and T §§1,7. Suppose F is incompatible,
each original has at most five states including at least two gaps, and
every full or one-gap split with both blocks nonsingleton is admitted
in at most six omissions. Then every binary split
i = A | B | x | y with |A|,|B| ≥ 2 has at most eight admissions.
It need not be an original.

By T §7 it suffices to exclude nine. Choose a binary display and an
edge separating A from B in each of nine omissions. Count AA, AB, BA,
BB by a,b,c,d, the letters indicating the sides of x and y. Minimize
b+c, so a selected mixed omission admits neither same-side placement.
Each marginal is between three and six. A placement is unblocked if
no original has two crossing states. Two admissions suffice. Use
marked sides and the two-point move of T §1. To change one gap to
an unblocked placement only the losing side must merge the gap with
its exterior marker. The other marker expands to a cherry.

### Opposite mixed choices

Suppose b,c > 0. The argument for both AA and BB unblocked in T §7
uses only positivity of b,c. Indeed an AB omission needs two
obstructions, one to each same-side move. Each must be deleted
in every selected BA omission, since otherwise it either blocks BA
or permits a same-side move by the two-point rule. Their coincidence
would require four nonsingleton states. Thus assume AA is blocked.
Then a ≤ 1 and b,c ≥ 2, so both mixed placements are unblocked.

As in T, the blockers of AA are exactly the B separators, joining x,y
in separate states to labels of B alone. Fix one β. The blockers of
BB are the A separators. If one exists, at least seven selections
retain both and are mixed, with at least four of one orientation.
These are precisely the counts needed in T §7, “Both separators”.
The five-label argument gives a base of size at least four. Its
opposite separator has just one nonsingleton state there, which
the two possible enlargements force to be a clade in all seven,
a contradiction.

Hence BB is unblocked. Each mixed orientation has at least two
choices retaining β, since if its count is two then a = 1 and
the AA omission deletes β. Name the exterior marker in a mixed
tree after the removed gap. In every mixed tree retaining β the
A side has exactly three projection groups along x–y. Fewer would
permit BB, and β pairs the terminals there. Thus the groups are
the three A states of β, at least two singleton. Its remaining
states are xU,yV with U,V partitioning B.

Choose AB retaining β and name its A groups X,Y,Z from x toward y.
Merging between Y and Z fails. As in T §1, some column P anchors x
to the first group only, with a residual spanning Y and Z. It misses
B in the x state, y is singleton by BA and BB, and there is no other
A–B crossing by BA. Thus P has at most two B states. A BA retaining
β,P exists. In its marked B tree P pairs x with the marker, so each
B state projects singly. No group meets both U,V by β. Thus the B
states of P are exactly U,V, leaving just two states on A+x. Hence

    P = xX | YZ | y | U | V.

Merging between X and Y in the same AB display requires a marker
anchor touching Z and a residual meeting X,Y. Together with P these
give conflicting quartets on the merged A table. Consequently d ≤ 2,
and if d = 2 one BB choice deletes P. Reversing the mixed choices
gives Q with y anchored to one A group, the other two as its residual,
x singleton and B states U,V. If d = 2 the two BB omissions delete P,Q
respectively.

Every selection retaining β,Q exposes U or U+x as a clade. In AB,
Q pairs y with the B-side marker so U,V are projection groups. In BA,
β alone gives xU since y is the marker. In BB mark B by r. An edge
separates xU from yV. If r is with yV we have xU. Otherwise that edge
lies on y–r, avoided by U by Q. Thus U lies in a single branch off
that path on the xU side, with no possible extra label except x.
At least seven omissions retain β,Q, so U is singleton. Likewise V is singleton.

If d ≤ 1, at least seven mixed choices retain β and its A groups
are all singleton by the cap. If d = 2, at least six mixed choices
retain β and all retain P,Q. In these P forces X first from x, and
Q forces its group last toward y, hence Q reads yZ | XY | x | U | V.
The BB choices deleting Q and P expose YZ and XY respectively.
Any nonsingleton A group is unique and belongs to one of these
unions with just one extra label. This gives a seventh admission
with that label free. Thus |A| = 3 also here.

At least six choices are mixed, so at least three retain β,P,Q.
Two of those have the same orientation. Their A order is fixed
by P,Q and their B quartet by β. Since all groups are singleton
the trees coincide, giving a global display. Thus bc = 0 and
a,d ≥ 3.

### Direct blockers

Use T §7's three types. Type 1 anchors x to A and y to B separately,
type 2 reverses them, and type 3 has the state xy and a fixed A–B
crossing. On the near A tripod of AA, with terminals x,y,r where r
marks B, each type joins one distinguished terminal to A and pairs
the other two. The distinguished terminals are x,y,r respectively.
On near B interchange x and y.

If P,Q represent two types, **at least seven** choices retain both and
are same-side, since each mixed placement deletes one of them. Both
orientations occur by the marginal cap. On A let X,Y be the sets
joined to their respective distinguished terminals p,q. They lie
on different arms. The residual argument of T §7 uses only these
seven choices. Each P residual meeting Y is singleton, since otherwise
it is a clade with at most the same optional singleton added in all
seven near and far trees. Likewise for Q. Hence |X|,|Y| ≤ 2. If either
has size two it exhausts the other column's residual slots, giving
A = X + Y. Otherwise both are singleton and any nonempty remainder
is one state in each column. Its hull avoids the tripod and both
anchor routes in near A, and both marker routes in far A. It is a
clade in all seven trees and thus singleton. The same holds on B.

At least four of the seven choices have one orientation, say AA.
Far B has at most five labels so displays globally by T §7's
three-column witness bound. On near A any failure relative to P,Q
needs at most two further columns. Indeed if X,Y cover A the branches
p+X and q+Y each have at most three leaves. A quartet either has a
fixed value or prescribes one resolution of a single three-leaf branch.
If a label remains, deleting it leaves the fixed five-leaf tree with
cherries pX,qY. Each quartet involving the remaining label prescribes
attachment toward one of three labels from their median. These sets
of edges have the Helly property. Subdivide the edges, remove the
median, and take the component in the required direction. Pairwise
intersecting subtrees have a common vertex, and if it is an old vertex
all its incident midpoints are common too. Thus a fixed violation or
two inconsistent requirements suffice. One of the four omissions
retains them, impossible. Both marked sides therefore display and glue.

### The three-marker argument

Call a chosen AA or BB omission stable if it does not admit the
opposite same-side placement. There are at least three stable choices
in each orientation, since at most 6−d−b−c AA choices also admit BB
by counting the gap assigned to B in the sole mixed orientation.
Reverse sides for BB. Moreover at least 3−c chosen AA omissions
admit neither AB nor BB, by counting y on B. Likewise at least
3−c BB choices admit neither AB nor AA, by counting x on A.

If only type 1 occurs then AB is unblocked and c ≤ 1. Thus one
choice of each orientation failing AB retains a fixed representative.
In AA the x arm is occupied, so A has as many projections on y–r as
A+x, at least three by the two-point move. The representative pairs
y,r and therefore needs at least three A states. In BB it similarly
needs three B states, impossible. Type 2 is symmetric.

Only type 3 can remain. The geometric argument in T §7, “Merging
three markers”, now applies with three stable choices each way.
Here are the needed counts. A stable choice has at least three
occupied tripod points, since otherwise the near markers can merge
and the opposite far marker expands with x,y a cherry.

For a lone x anchor on A with another A state and y singleton,
there are at most two B states. If type 3 occurs choose a stable BB
omission retaining this anchor and a fixed representative C. If
type 3 is absent then c ≤ 1, since a selected BA retaining the
anchor would pair x with the marker on B and allow AA by the
two-point move. Thus the count 3−c supplies a BB choice retaining
the anchor and admitting neither AA nor AB. In that choice at most
two B projections on x–r force at least two points on the y arm.
Without C we could obtain AB. With C there is just one r-arm point
and none on x, forcing three B states in C. Failure of the center
merge forces a reverse lone anchor, as in T. A stable AA retaining
it and C exists and gives three A states in C, impossible.

The final move in T §7 needs just one retained joint anchor and
then a retained pair. Indeed failure to merge at r forces a joint
xy anchor on the near side with a residual. A stable choice of
the other orientation retaining it forces three states on that
other side, leaving just two on the first. Use a stable AA retaining
one such joint B anchor. Its A states give exactly three groups.
The joint A obstruction and the reverse r obstruction give the two
conflicting quartets of T on the merged A table. Some BB omission
retains both since d ≥ 3. This finishes the proof.

In the lexicographic minimum at k = 10 under these hypotheses, a binary
original with two gaps would have nine admissions and so cannot occur.
Since each original has at least two blocks, every original now has five
states. An additional split of this form admitted seven times could
replace any original, preserving seven-locality
and reducing the state count. All replacements would display,
giving ten admissions. Hence the two-gap cap is six as well.

## 5. Three blocks and two gaps

The last nonbinary case uses the standard-library check in Appendix A. It does not require a bound on the number of taxa.

Assume F has ten characters, each with at least two gaps, and any
binary partial split with zero, one or two gaps is admitted in at most
six omissions. Then **every character has two blocks and three gaps**.
The assumptions are inputs to this argument. They leave only this
shape and the shape with three blocks and two gaps. A single block is
vacuous, fewer gaps in the binary case violate the assumed split
bound, and there are at most five states.

Adding a specified gap to a specified block of its character is possible
in at most six omissions retaining that character. This strengthens the
character and reduces its state count. The changed table fails, so
there is a failing test on at most seven characters. It must contain
the change and every index whose omission admitted it. In particular
for a binary character each gap can be on each side of a separating
edge in at least three omissions. The nine omissions retaining it
all admit an edge, and the other side accounts for at most six.

### Forced paths and six-character witnesses

Suppose there is a ternary column i with blocks A,B,C and gaps x,y. Call the remaining nine columns helpers. For each block h, the leaf condition is the split isolating h from the union of the other two blocks, ignoring x,y. At least two blocks have this property in any display retaining i. Contract the three block hulls and take the leaves of their connecting subtree. Since the three leaf conditions have at most six admissions each and there are nine omissions, each has exactly six, and each omission has exactly two possible leaves, even over different trees. The third block is the middle. Its hull meets the path between the two exterior hulls. All these assertions hold for any other ternary column as well. Here an endpoint is a block satisfying its leaf condition.

Write J_h for the three omitted indices forcing h in the middle. Let W_h consist of the other six helpers. The split isolating h is incompatible with W_h. Indeed, replacing i by this split reduces total states, and the omission of i cannot admit the split since six other omissions already do. By minimality some at most seven columns fail. They must include the split and all six admitting omission indices, proving the assertion.

For each of the nine omissions choose a binary display and cut the two bridges to obtain pieces for the three blocks. Choose the display and cuts to minimize the number of gaps in the middle piece, separately for each omission. The path from each interior gap must meet the middle hull on its way to either endpoint. Otherwise the branch leading to the gap attaches on an open bridge, so a cut can be shifted, possibly sending both gaps out together. The host of a gap is its piece. The chosen host assignments are mergers, so each gap takes each host at most six times.

### Incidences and forced counts

The support of a state is the subset of the five symbols A,B,C,x,y that it meets. In the script these are bits 1,2,4,8,16 respectively. A,B,C are called cores. The support row of a helper is the multiset of block supports followed by the multiset of gap supports. We use two restrictions.

1. At most one block per helper spans, meaning that it meets at least two cores. Two spanning blocks would share a core symbol h, so both would cross the same endpoint cut in a retained h-leaf omission.
2. In a ternary helper with blocks F,E,H, if F spans and F,E both touch h, then H cannot touch another core symbol. Otherwise in at least five retained h-leaf omissions the endpoint cut separates an E label from an H label and F crosses it. Thus F is middle at least five times in that helper, impossible.

The function `helpers` enumerates all multisets satisfying these restrictions, the gap counts, coverage of each core by at least one block or two gaps, and exactly one occurrence each of x,y. A singleton support for a block is necessarily a core symbol. The three size classes for a core are two, three and at least four. For an exact size, every state touching that core uses at least one label, and a block supported only there uses at least two. A core covered solely by gaps has size exactly their count.

A placement is encoded as 9m+3u+v where m is the middle and u,v the hosts of x,y, using 0,1,2 for A,B,C. A profile has three sorted placements per middle. The function `profiles` uses the six-admission host counts and takes a lexicographically least profile under permuting A,B,C and exchanging x,y. The permutations are the six maps sending a given symbol to zero and reading the other two in either cyclic order. Equal placements in one class are interchangeable, though they still have distinct omission indices.

The function `exposure` tests a support row against a placement where it is retained.

* Each endpoint cut can have at most one crossing block. A block linking an interior gap to the exterior without touching the middle core prevents a second block from covering that entire core, by the minimal choice of interior gaps. A block linking both exteriors while missing that core has the same effect.
* Assign the helper gaps to its blocks and choose its middle if ternary. This gives one full separating cut for a binary helper or two endpoint cuts for a ternary one. Every retained display supplies such a choice by cutting its bridges. Reject choices where a cut crosses either placement cut, meaning all four intersections are occupied. Reject a helper cut exposing the middle of i, or a placement cut exposing the helper middle. Every intersection used here is exact from supports because one cut in each comparison groups whole symbols of i. An empty choice set is impossible.
* Count a forced helper middle, forced leaf or forced gap assignment when all remaining choices imply it. Also count a possible merger of helper gap g into helper block E if a route from g to a label of E is certified to miss every competing block. On the three-piece line the route interval must miss the interval spanned by each competing block. This sufficient test needs no simultaneous choice of these mergers.

For each index j the domain of possible support rows is restricted by all eight placements retaining j. A forced middle has cap three. Forced leaves and mergers have cap six. `Strong.over` counts each event on all nine placements, subtracting one when the event occurs in the omission of j. Its bit planes count units, twos, fours and eights in parallel, with separate lanes for the events of each support row. Every candidate helper has at least one feasible retained placement for each middle.

`Strong` also checks a necessary condition for a full endpoint cut from omission j. The cut must be blocked by j or have a nontrivial marked j column on at least one side. Marking keeps the labels on that side, replacing the opposite side by a single leaf carrying the crossing state or a singleton if none crosses. Nontrivial means that at least two helper blocks touch the side. Vacuous marked j columns on both sides would allow j to be restored. If a cut occurs in at least two omissions, it is unblocked on all columns. At least one marked side must fail globally, since joining two marked displays restores the whole table. Every omitted index admitting this cut must then be nontrivial on that same failing side. To join, remove the markers and connect their former neighbors by one edge. Within any column only its crossing state needs that edge, and the marked paths already allow it to use the join.

### Marker tests

The middle piece has leaves L,R marking the exteriors. Each carries the corresponding crossing state per column, or a singleton if none crosses. A block reaching from one exterior to the other, even if it misses the middle piece, is represented at both markers. For a pair of terminals under consideration call an active state one having at least two leaves in this marked piece. In one column a **double** consists of the two terminals in distinct active states. A **left anchor** is an active state touching the first terminal alone of the pair. A right anchor is defined symmetrically. A competitor is an active state touching neither. A projection onto a terminal path is the first point reached on that path from a label. Labels having the same projection form a single group off that path in a binary tree.

First consider the pair L,R on W_h. A merger to a single leaf keeps their active state, if any. Distinct active states would be a double. If the merger works, attach the two marked exteriors and merged middle piece at a common fork. At most one state in each column can join parts since the old exterior cuts were allowed and there is no double. This displays W_h with h a leaf, impossible.

If no double is present, there must be a left anchor with a competitor and also a right anchor with a competitor. Otherwise merge at the opposite terminal. For instance, merging at R can only fail through an L-only anchor meeting a competing state while extending to R. Common states and R-only anchors can only shrink. Further, the middle labels have at least three distinct projections onto the L–R path. With at most two projections place the merged leaf between them or at the sole point, as in E §2. A competitor on an added segment would span both projections and already meet the anchor at the nearer one. A group at a single projection has its hull off the path. For an active state using both terminals the new route is contained in its old one on the path.

The projection bound is geometric, so it applies to every helper retained in the display, including those outside W_h. If a retained state covers L–R and misses h, each other state projects to a single point. Each interior gap in the covering state may contribute one more. Thus `exposure` gives an upper bound, truncated only in the sense that the sentinel 5 means no bound needed. `Probe.filter` applies this test whenever no double is possible on W_h.

#### Complete anchors

`Cover.feasible` uses one additional consequence when no L,R double is possible. Call a potential anchor with a competitor complete if its two states cover all labels of the middle piece other than L,R. If all such potential anchors are complete, a ternary helper must be possible in each direction.

To prove this, order the projection groups from L to R. Consider a left anchor. A competitor confined to one group cannot obstruct a new attachment on an open segment between consecutive projections. Its hull misses the marker path. A competitor spanning two or more groups has its first projection strictly beyond the anchor's last. Indeed it occupies that first projection, and the anchor uses the path from L to its own last projection. By completeness the anchor occupies an entire prefix of the groups, and the competitor the rest. Merging on any segment through the end of that prefix, including the segment just after it, is safe in this column. Right anchors impose suffix bounds.

Since a merger is impossible, the shortest such prefix and shortest such suffix must leave a nonempty group interval between them. Otherwise a segment satisfying both limiting bounds works for every column. Thus for some helpers p and q the marked patterns are

    p   L U | V W
    q   U V | W R

where U,V,W are nonempty sets of middle labels, in order. If q is binary, every label in the left exterior is a q gap since both q blocks avoid it. Take one such label belonging to p's L-anchor. In some omission retaining both helpers it can merge with the right block of q. Indeed the binary helper allows each assignment in at least three omissions because the other assignment has at most six. This exterior label and one label each from U,V,W then occupy all four intersections of the two displayed pairs of blocks, impossible. The argument allows p to be ternary. Interchange the two sides for the reverse conclusion.

#### Moving an interior gap

For a pair consisting of an interior gap and either marker, the same tests for doubles, opposite anchors and projections apply on **all retained helpers**. A successful merger attaches the gap to the exterior, reducing the chosen number of interior gaps. To see this, expand the merged leaf as a cherry with the gap and the old marker, then glue the old exterior at that marker. States using both terminals have had their paths shortened on the middle tree. If just one terminal was active, the other was locally singleton. The old crossing state of the exterior still has its required path. This operation preserves the two endpoint cuts with the indicated change in gap location, hence still displays i. Even if h becomes a leaf the resulting display is forbidden.

`Move.analyze` treats all unmerged terminals as individual leaves. Its active states are exactly the helper blocks represented by at least two local leaves. If a block pairs the two terminals and misses h, all states touching h project singly on their terminal path. Each other terminal adds at most one projection, and none if joined to an h label in an active state. This supplies the upper bound used in `Move.moving`. For repeated placements, any one helper is present in at least one occurrence. The projection test is used only when no possible double is found, using the union of all potentially retained domains in those occurrences.

### Marked branches and a tree on at most five symbols

`Glue` considers all sixteen ways of attaching x and y to the three cores or leaving them separate. Each gives three branches and zero, one or two further leaves. For a fixed h we seek such a display for W_h, since it would make h a leaf. The check only uses templates in which each branch has appeared as an actual endpoint cut in some chosen omission.

A branch fails on W_h if its cut is blocked by a helper in W_h or if the marked table on that branch fails. Any occurrence of the branch in an omission belonging to J_h precludes both failures. Otherwise all occurrences omit members of W_h. Blocking requires a unique occurrence and the omitted helper itself must block the cut. A marked failure requires every occurrence to omit a helper with a nontrivial marked column on this branch. Moreover, branches of sizes two, three and four permit at most zero, two and three such occurrences respectively in case of marked failure.

These last bounds include the marker as one extra leaf. Three labels impose nothing, and failure on four labels has two conflicting quartet demands. On five labels any failure has a witness of at most three columns, as in E §5. For clarity, replace columns by their quartet demands. Two conflicting quartets on the same four labels already suffice. Otherwise two demands on different four-sets with no pair in common determine a unique tree. Of the five edges where the fifth leaf can be inserted, three keep the common available pair and one gives each other possibility. A third demand excluding that tree suffices. If every two demands share a pair they have a common pair, since the only alternative is a triangle of three label pairs which would have to be disjoint as sets of labels, needing six labels. A common cherry satisfies all such demands.

When no branch fails, consider a skeleton tree whose leaves are the branches and any separate gaps. A helper state meeting at least two different parts needs its paths between those parts. Two such states have disjoint part sets by allowance of all branch cuts. Their hulls must be disjoint on the skeleton. These are all the conditions needed, since the marked branch displays allow the corresponding crossing states to use the attachments. Thus a simultaneous skeleton allows gluing. On four or five leaves enumerate all binary trees by choosing the two disjoint cherries. A quartet is displayed exactly when one of its pairs is such a cherry. The test in `Glue` takes both states in every pair and uses every quartet selecting two parts from each. If one helper support would block a cut, that possibility is already handled by branch failure.

For any W_h, if even the union of its possible demands admits a common skeleton, some branch must fail. With no candidate failing branch we discard the case. With just one candidate branch we restrict the helper domains at its occurrences to those that could cause that failure. Each domain contains the actual support if the profile comes from F. These unions can include spurious demands, so failure to find a common skeleton only leaves the case open.

The **pure skeleton** has the five leaves A,B,C,x,y. The script separately tests the hypothesis that all actual helpers have compatible pure skeleton demands. Under that hypothesis each W_h also has compatible pure demands, so `Glue` can require some branch failure for this template regardless of the union of possible demands. This extra run is applied only after each pure branch is known to have appeared at least twice.

### Final finite checks

Run `python -I -B pathproof.py` without optimization. The completed
replay gives

```text
Support rows 902
Initial profiles 342101
Before marking 24 422
After marking 19 309
('AB|Cxy / A,B,C', 'AC|Bxy / A,B,C') 108
('AB|Cxy / A,B,C', 'BC|Axy / A,B,C') 55
('AC|Bxy / A,B,C', 'BC|Axy / A,B,C') 108
All checks passed.
```

The two numbers on each marking line count profiles and combinations
of a profile with three core size classes. These are relaxations.
A surviving combination does not assert the existence of any family.
The last three counts are occurrences of candidate pairs after
excluding conflicts on a four-set containing both gaps. The letters
on either side of `|` record block supports, and the letters after
`/` record the three singleton supports.

In detail, `certify` checks the following assertions separately for
each surviving combination.

1. No placement has both gaps on the same exterior. Each core appears
   as an exterior with neither gap in at least two omissions, so
   its pure branch cut is unblocked on all helpers.
2. Imposing compatible pure skeleton demands gives no survivor.
   Thus the actual nine helpers must give incompatible demands.
3. A failing set of demands on five leaves has a failing subset of at
   most three by the five-leaf argument above. The script groups
   demands by their two disjoint sets of parts. Each group can be
   satisfied separately. It checks every pair and triple of groups
   drawn from the union of the remaining helper domains, and finds
   no minimal failing triple. There must be a conflicting pair. For
   every such pair and every possible choice of its two sources,
   either the sources impose different quartets on the same four
   symbols including both gaps, or both have the indicated binary
   form with different two-core sides. A single actual helper
   cannot be both sources since its pure cuts are allowed and at
   most two disjoint sets of size at least two fit among five parts.

### Exclusion of the surviving pairs

A pair making two different quartet demands on the same four symbols
including x and y is impossible. Write those symbols as A,B,x,y.
Choose a C-middle omission retaining both helpers, possible among the
three choices. Neither exterior piece contains both gaps, by the
finite check. If either exterior contains one gap, its cut already
pairs that core with that gap against the other core and gap, for
every choice of the core representatives. If neither does, contract
the two pure exteriors. Both helpers then impose their demands on the
same four leaves. Either way the conflicting demands are impossible.

Thus by the check, after renaming cores the two helpers must have
the following form. Primes below need not indicate different labels.

    p    (A minus a) + x + y     |   (B minus b) + (C minus c)
    q    (B minus b') + x + y    |   (A minus a') + (C minus c')

Each has exactly one singleton from each core. In every common
omission retaining i,p,q both gaps belong to the middle piece.
For an A exterior this follows from q, since otherwise its two
states would both cross that cut. For a B exterior use p and for
a C exterior either helper.

In an A-middle omission contract the pure B,C pieces. If a label u
of A survived in both helpers, p would require xu against BC and q
would require xB against uC, impossible. Thus A has exactly two labels
and the chosen representatives differ. The B-middle case gives the
same conclusion for B. In a C-middle omission a common representative
v of C would give xA against Bv and xB against Av, so C too consists of
two different representatives. We have proved, with subscripts chosen
for convenience,

    A = a0 a1,      B = b0 b1,       C = c0 c1,
    p    a0 x y    |   b1 c0,
    q    b0 x y    |   a1 c1.

Among the seven omissions retaining i,p,q at least three have the
same middle. For a fixed middle all possible binary trees in these
omissions differ only by the resolution of one degree-four vertex.

* For middle A, contract the B,C pairs. On the path from B to C the
  three labels a0,x,y project together by p. The projection of a1
  lies strictly closer to C than this common point by q, since the
  B-to-x path avoids the a1-to-C path. Thus a0+x+y and a1+C are
  clades in addition to the two exterior pairs. Middle B is symmetric.
* For middle C, contract the A,B pairs. On their joining path the
  projection of c1 is strictly nearer A than either gap projection
  by q. Similarly c0 projects strictly nearer B than either gap by p.
  Hence A+c1 and B+c0 are clades in addition to the exterior pairs.

In either case four fixed nontrivial edge splits on eight leaves leave
one internal edge unspecified. Contracting it gives the same tree in
each case of that fixed middle, since the remaining splits determine
the tree. Equivalently, collapse the fixed clades in the description
above and only a four-way choice of incident branches remains.

There are just three binary resolutions. If two omissions gave the
same tree it would already display F. So three omissions with that
middle must supply all three resolutions. Each character is displayed
in at least two. Its quartet requirements therefore hold in all three,
since a quartet either stays unchanged or uses four different arms
of the unresolved vertex, in which case each resolution gives a
different pairing. Disjointness of every two within-character state
hulls is equivalent to these quartet requirements, by choosing two
leaf paths through any point of intersection. All three trees would
then display F. This contradiction excludes the ternary character.

## 6. Large binary tables

For clarity we specify the thresholds in applying E §6. Each gap occurs on each side in at least nine minus six, or three, different retaining omissions. This still lets us retain any one further specified column. Accordingly the three-cell rule holds. If exactly three cells in the two-by-two intersection table of the blocks of two columns are occupied, then each of the two blocks at the empty cell lies inside the opposite block of the other column. Otherwise assigning a gap there while retaining both columns would fill the fourth cell, impossible for two edge splits.

The selected-edge argument of E §6 through the small-block conclusion uses this rule, at most three gaps and the gap merger in the k − 2 = 8 joint omissions of two columns. Thus each column has a block A of size at most three. For n ≥ 10 the argument there on root regions and the move at n = 10 use the same rule and the ability to retain one other column for a prescribed assignment. Every proper subfamily can therefore be rooted to display all triples aa′|b, for distinct a,a′ in the small block and b in its mate B. The rooted graph criterion in E §6 then gives a connected graph on a label subset Y, with each spanning tree needing all k colors. Thus n ≥ |Y| ≥ k + 1 = 11.

Every original B_i now has size at least n − 6 ≥ 5.
Delete any taxon t and take an unrooted display. Ignore columns
with only one A label remaining. Write primes for restricted
blocks. Each B_i′ has size at least four.
As in E §6, the root regions for
i,j intersect if B_i′ meets B_j′, or A_i′ is contained in B_j′, or
conversely. Otherwise the disjoint B_i′, B_j′ each meet the opposite
small block, since there are at most three gaps.

If the original large blocks shared t, those two cross cells and
the large-large cell invoke the original three-cell rule, forcing
A_i ⊆ B_j and A_j ⊆ B_i. This suffices after restriction. If the
original large blocks were disjoint, the small blocks were also
disjoint, since a third occupied cell would force a large block
inside an opposite small block. At most one label lay outside the
two original large blocks, since for n ≥ 11 their sizes sum to at
least 2n − 12. Deletion cannot increase
this number. Hence one restricted small block is entirely in the
opposite large block. In all cases the root regions meet pairwise,
so they have a common point by subtree Helly.

Deleting a taxon outside Y would preserve the connected graph on Y,
contradicting the rootability just proved. Hence Y is the whole taxon
set. Now delete a leaf of a spanning tree. Each
remaining edge still has a large-block witness and the tree stays
connected, contradicting rootability after that deletion.

## 7. At most nine taxa

A column has two blocks and three gaps, hence n ≥ 7. The following pair computation also covers the variant allowing two gaps. We need only the three-gap rows. Its source is in Appendix B.

### Two pair tests

For each gap of a binary column both assignments occur in at least
k − 7 omissions, since the other choice is possible at most six times.
A particular assignment therefore occurs with any other specified
column present.

1. Use the three-cell rule of PR #1359. The two-by-two table of
   block intersections cannot have all four cells occupied, since
   two separating edges would have to give crossing splits. If it
   has three occupied cells and the empty cell corresponds to U,V,
   then U lies in the block opposite V and V lies in the block
   opposite U. Indeed a member of U which was a gap of the other
   column could be placed with V in a joint display, filling the
   fourth cell. Reverse the roles for V.
2. Suppose U,V are the blocks of one column and U′,V′ those of
   another, with U contained in U′ and V meeting V′. Then V′ must
   be contained in V. In every joint display the V and V′ hulls
   meet and both avoid the U hull. Their connected union contains
   the hull of V together with V′. Thus any member of V′ outside V,
   necessarily a gap in the first column, could be merged into V
   in all k − 2 joint omissions. This exceeds six.

Test both conditions in either ordering of both blocks and columns.
Construct the graph of possible binary columns, joining distinct
columns that pass both tests. The original family gives a clique,
since minimality forbids duplicates.

### Exact clique numbers

Run `python -I pair12.py`. The script uses only standard Python.
Represent blocks by their nonzero integer bit masks, in increasing
numerical order within each column. Generate every disjoint pair of
masks of size at least two with the prescribed number of uncovered
labels. For each possible pair of block sizes a ≤ b, fix the first
column to have the first a labels in one block and the next b in
the other. This is exhaustive up to renaming taxa.

For each fixed column search just its neighbors, keeping a bit mask
of the earlier neighbors of each candidate. A recursive call either
includes the highest-index candidate, intersecting with its earlier
neighbors, or excludes it. The initial clique consists of the fixed
column. A branch stops when even including all remaining candidates
cannot improve the best size already attained. The resulting clique
is checked directly. These sizes include the fixed column.

| n | Allowed gaps | Columns | First sizes | Neighbors | Maximum |
|---:|:---|---:|:---|---:|---:|
| 7 | 3 | 105 | 2,2 | 66 | 7 |
| 8 | 3 | 560 | 2,3 | 205 | 8 |
| 9 | 3 | 2,100 | 2,4 | 477 | 8 |
| 9 | 3 | 2,100 | 3,3 | 353 | 8 |
| 7 | 2 or 3 | 315 | 2,2 | 138 | 7 |
| 7 | 2 or 3 | 315 | 2,3 | 76 | 5 |
| 8 | 2 or 3 | 1,260 | 2,3 | 335 | 8 |
| 8 | 2 or 3 | 1,260 | 2,4 | 227 | 7 |
| 8 | 2 or 3 | 1,260 | 3,3 | 125 | 7 |
| 9 | 2 or 3 | 4,116 | 2,4 | 739 | 8 |
| 9 | 2 or 3 | 4,116 | 2,5 | 656 | 8 |
| 9 | 2 or 3 | 4,116 | 3,3 | 521 | 8 |
| 9 | 2 or 3 | 4,116 | 3,4 | 245 | 7 |

Even allowing both gap counts the clique numbers are 7,8,8 on seven, eight and nine taxa. None reaches ten. This excludes every remaining possibility for k = 10. Thus 8 ≤ k ≤ 9. The singleton cover of T §1 (also valid at k = 8) and at most three gaps per character give n ≤ 3k ≤ 27.

## Appendix A. Checking ternary supports (pathproof.py)

```python
"""Abstract support filter for a rigid ternary column. Run single-threaded."""
from itertools import product, combinations_with_replacement, permutations
from itertools import combinations
from collections import Counter
import time
start = time.monotonic()

def log(*xs):
    print(round(time.monotonic() - start, 2), *xs, flush=True)
abc = range(3)
masks = range(1, 32)
core = [1, 2, 4]

def sec(p):
    """Read a placement as middle index, host of x, host of y."""
    return (p // 9, p // 3 % 3, p % 3)

def incid(p):
    """Masks for the three pieces, in A,B,C order."""
    m, x, y = sec(p)
    return [s | (8 if x == k else 0) | (16 if y == k else 0) for k, s in enumerate(core)]
P = range(27)

def helpers():
    """Enumerate multisets of block supports and singleton supports."""
    for b in [2, 3]:
        for bl in combinations_with_replacement([s for s in masks if s & 7 or s == 24], b):
            if sum(((s & 7).bit_count() > 1 for s in bl)) > 1:
                continue
            if any((sum((bool(s & e) for s in bl)) > 1 for e in (8, 16))):
                continue
            if b == 3:
                bad = False
                for F, E, H in permutations(bl):
                    for k in core:
                        if k & F & E and F & 7 - k and H & 7 - k:
                            bad = True
                if bad:
                    continue
            for gaps in combinations_with_replacement(core + [8, 16], 5 - b):
                c = bl + gaps
                if any((sum((bool(s & e) for s in c)) != 1 for e in (8, 16))):
                    continue
                if any((not any((e & s for s in bl)) and gaps.count(e) < 2 for e in core)):
                    continue
                yield (bl, gaps)

def exposure(b, g, p):
    """Test one retained helper in a placed omission. Return projection bound, two anchor flags, double flag and forced events."""
    m, x, y = sec(p)
    d = incid(p)
    U = d[m]
    A = d[(m + 1) % 3]
    B = d[(m + 2) % 3]
    if any((sum((bool(s & Z and s & 31 - Z) for s in b)) > 1 for Z in (A, B))):
        return
    h = core[m]
    if sum((bool(s & h) for s in b + g)) == 1 and any((s & U and s & (A | B) and (not s & h) for s in b)):
        return
    through = any((s & A and s & B for s in b))
    proj = 5
    if through:
        f = next((s for s in b if s & A and s & B))
        if not f & h:
            if sum((bool(s & h) for s in b + g)) < 2:
                return
            proj = sum((bool(s & U) for s in b + g)) - bool(f & U) + (f & U).bit_count()
    D = any((s & A and s & U and (not s & B) for s in b)) and any((s & B and s & U and (not s & A) for s in b))
    comp = any((not s & (A | B) for s in b))
    anchor = lambda L, R: D or (comp and any((s & L and s & U and (not s & R) for s in b)))

    def resolve():
        """Retain all helper resolutions not excluded by either column or the endpoint cuts."""
        for w in product(range(len(b)), repeat=len(g)):
            bb = list(b)
            for a, t in zip(w, g):
                bb[a] |= t
            for l in abc if len(b) == 3 else (0,):
                cuts = [(bb[r], sum_or(bb[:r] + bb[r + 1:])) for r in range(len(bb)) if r != l]
                if any((S & A and S & (U | B) and T & A and T & (U | B) or (S & B and S & (U | A) and T & B and T & (U | A)) for S, T in cuts)):
                    continue
                if any((not S & h and (not T & 7 - h) or (not T & h and (not S & 7 - h)) for S, T in cuts)):
                    continue
                if len(b) == 3:
                    s = b[l]
                    t = sum_or(b[:l] + b[l + 1:])
                    if any((not s & Z and (not t & 31 - Z) or (not t & Z and (not s & 31 - Z)) for Z in (A, B))):
                        continue
                yield ((l,) + w)
    r = list(resolve())
    if not r:
        return
    forced = set()
    if len(b) == 3:
        if len(set((a[0] for a in r))) == 1:
            forced.add(('m', r[0][0]))
        for i in abc:
            if all((a[0] != i for a in r)):
                forced.add(('leaf', i))
    for j, s in enumerate(g):
        if len(set((a[j + 1] for a in r))) == 1:
            forced.add((j, r[0][j + 1]))
        for t in range(len(b)):

            def interval(f):
                u = {k for k, z in enumerate(d) if z & f}
                if len(u) > 1:
                    u.add(m)
                return u
            if any((all((interval(s | z).isdisjoint(interval(F)) for i, F in enumerate(b) if i != t)) for z in core + [8, 16] if z & b[t])):
                forced.add((j, t))
    return (proj, anchor(A, B), anchor(B, A), D, frozenset(forced))

def sum_or(xs):
    r = 0
    for x in xs:
        r |= x
    return r

def read(b, g):

    def mask(x):
        return ''.join(('ABCxy'[k] for k in range(5) if x & 1 << k))
    return '|'.join(map(mask, b)) + ' / ' + ','.join(map(mask, g))

def supports():
    """One row per support, with a tuple for each feasible placement."""
    for b, g in helpers():
        t = [exposure(b, g, p) for p in P]
        if all((any((t[p] for p in range(m * 9, m * 9 + 9))) for m in abc)):
            yield ((b, g), t)

def profiles():
    """Quotient three sorted triples by permuting A,B,C and optionally transposing x,y."""
    triples = list(combinations_with_replacement(range(9), 3))

    def tr(t, swap, flip, i):
        return tuple(sorted(((-1 if flip else 1) * ((p % 3 if swap else p // 3) - i) % 3 * 3 + (-1 if flip else 1) * ((p // 3 if swap else p % 3) - i) % 3 for p in t)))
    meta = {(t, s, f, i): tr(t, s, f, i) for t in triples for s in (0, 1) for f in (0, 1) for i in abc}
    score = {(t, i): min((meta[t, s, f, i] for s in (0, 1) for f in (0, 1))) for i in abc for t in triples}

    def count(p):
        return [sum(((q // 3, q % 3)[k] == i for q in p)) for k in range(2) for i in abc]
    ct = {t: count(t) for t in triples}
    for a in triples:
        if score[a, 0] != a:
            continue
        bt = [b for b in triples if score[b, 1] >= a]
        cc = [c for c in triples if score[c, 2] >= a]
        for b in bt:
            ab = tuple((6 - x - y for x, y in zip(ct[a], ct[b])))
            for c in cc:
                if any((x > y for x, y in zip(ct[c], ab))):
                    continue
                t = (a, b, c)
                if any(((meta[t[(i + (-1 if f else 1)) % 3], s, f, i], meta[t[(i + (-2 if f else 2)) % 3], s, f, i]) < (b, c) for i in abc if score[t[i], i] == a for s in (0, 1) for f in (0, 1) if meta[t[i], s, f, i] == a)):
                    continue
                yield (a + tuple((9 + p for p in b)) + tuple((18 + p for p in c)))

class Probe:
    """Each domain is a bit set of rows. Intersect with requirements of every omission retaining the helper."""

    def __init__(self, C):
        self.C = C
        self.all = (1 << len(C)) - 1

        def bit(p, k):
            return sum((1 << j for j, (_, t) in enumerate(C) if t[p] and (not k or t[p][k])))
        self.y = [bit(p, 0) for p in P]
        self.ok = [sum((1 << j for j, (_, t) in enumerate(C) if t[p] and t[p][0] > 2)) for p in P]
        self.need = [(bit(p, 1), bit(p, 2)) for p in P]
        self.double = [bit(p, 3) for p in P]

    def filter(self, U, initial=None):
        """Iterate the W_h requirements on the left and right exterior markers."""
        Y = self.y
        if initial is None:
            initial = [self.all] * 9
        while True:
            a, b, c, d, e, f, g, h, i = [Y[p] for p in U]
            A = a & b & c
            B = d & e & f
            T = g & h & i
            V = [z & w for z, w in zip(initial, [b & c & B & T, a & c & B & T, a & b & B & T, A & e & f & T, A & d & f & T, A & d & e & T, A & B & h & i, A & B & g & i, A & B & g & h])]
            if not all(V):
                return
            ab = V[0] | V[1] | V[2]
            bc = V[3] | V[4] | V[5]
            ca = V[6] | V[7] | V[8]
            W = (bc | ca, ab | ca, ab | bc)
            new = None
            for p in U:
                w = W[p // 9]
                l, r = self.need[p]
                if not w & l or not w & r:
                    return
                if not self.double[p] & w and Y[p] != self.ok[p]:
                    if new is None:
                        new = Y[:]
                    new[p] = self.ok[p]
            if new is None:
                return V
            Y = new

class Strong(Probe):
    """Register forced events and eliminate overcounts."""

    def __init__(self, C):
        super().__init__(C)
        n = self.all.bit_length()
        self.bn = n
        self.caps = [0] * 27
        self.tri = [0] * 27
        self.ncap = 0
        for j, (c, t) in enumerate(C):
            tags = sorted(set.union(*(set(z[4]) for z in t if z)), key=str)
            for k, e in enumerate([e for e in tags if e[0] != 'm']):
                self.ncap = max(self.ncap, k + 1)
                for p in P:
                    if t[p] and e in t[p][4]:
                        self.caps[p] |= 1 << j + k * n
            for k, e in enumerate([e for e in tags if e[0] == 'm']):
                for p in P:
                    if t[p] and e in t[p][4]:
                        self.tri[p] |= 1 << j + k * n

        def support(c, p, side):
            b, g = c
            A = incid(p)[side]
            if sum((bool(s & A and s & 31 - A) for s in b)) > 1:
                return 3
            return int(sum((bool(s & A) for s in b)) >= 2) + 2 * int(sum((bool(s & 31 - A) for s in b)) >= 2)
        self.sides = [[tuple((sum((1 << j for j, (c, t) in enumerate(C) if support(c, p, k) & w)) for w in (1, 2))) for k in abc] for p in P]
        self.unsat = []
        for p in P:
            m = p // 9
            l, r = (self.sides[p][(m + 1) % 3], self.sides[p][(m + 2) % 3])
            self.unsat.append((l[0] | l[1]) & (r[0] | r[1]))

    def fold(self, s, k):
        """OR together k adjacent bit sets, each of width self.bn, for k up to nine."""
        if k >= 5:
            s |= s >> self.bn * 4
        if k >= 9:
            s |= s >> self.bn * 8
        s |= s >> self.bn * 2
        return (s | s >> self.bn) & self.all

    def over(self, U, arr, high, k):
        """Bit-sliced binary counts in planes a,b,c,d. Reject overcounts after subtracting the omitted event, if present."""
        a = b = c = d = 0
        for p in U:
            x = arr[p]
            e = x & a
            a ^= x
            x = e & b
            b ^= e
            d |= x & c
            c ^= x
        if high:
            wide = d
            narrow = c & b & a
        else:
            wide = c & (a | b) | d
            narrow = c & ~(a | b)
        deny = self.fold(wide, k)
        return {p: deny | self.fold(narrow & ~arr[p], k) for p in set(U)}

    def clipped(self, U, V):
        """Apply forced-event caps, then align the possible failing sides of repeated full cuts."""
        dis = self.over(U, self.caps, True, self.ncap)
        tri = self.over(U, self.tri, False, 3)
        V = [v & ~(dis[p] | tri[p]) for p, v in zip(U, V)]
        for k in abc:
            for D in {incid(p)[k] for p in U if p // 9 != k}:
                I = [i for i, p in enumerate(U) if p // 9 != k and incid(p)[k] == D]
                if len(I) < 2:
                    continue
                l, r = self.sides[U[I[0]]][k]
                if not all((V[i] & l for i in I)):
                    for i in I:
                        V[i] &= r
                if not all((V[i] & r for i in I)):
                    for i in I:
                        V[i] &= l
        return self.filter(U, V)

class Cover(Strong):
    """Restrict sizes and test completeness of the anchor columns."""

    def __init__(self, C):
        super().__init__(C)
        self.incomplete = []
        self.ternary = sum((1 << j for j, ((b, g), t) in enumerate(C) if len(b) == 3))
        for p in P:
            H = incid(p)[p // 9]
            self.incomplete.append(sum((1 << j for j, ((b, g), t) in enumerate(C) if any((s & H for s in g)) or sum((bool(s & H) for s in b)) > 2)))
        self.sizes = []
        for k in core:
            line = []
            for n in (2, 3, 4):

                def fits(b, g):
                    low = sum((1 + (s == k) for s in b if s & k)) + g.count(k)
                    return (n == 4 or n >= low) and (any((s & k for s in b)) or n == g.count(k))
                line.append(sum((1 << j for j, ((b, g), t) in enumerate(C) if fits(b, g))))
            self.sizes.append(line)
        self.shapes = [(s, self.sizes[0][s[0]] & self.sizes[1][s[1]] & self.sizes[2][s[2]]) for s in product(range(3), repeat=3)]

    def feasible(self, U, V, sizes=(2, 2, 2)):
        if V is None:
            return False
        ab = V[0] | V[1] | V[2]
        bc = V[3] | V[4] | V[5]
        ca = V[6] | V[7] | V[8]
        W = (bc | ca, ab | ca, ab | bc)
        for p in set(U):
            h, x, y = sec(p)
            w = W[h]
            if w & self.double[p]:
                continue
            if sizes[h] == 0 and x != h and (y != h):
                return False
            l, r = self.need[p]
            if not w & (l | r) & self.incomplete[p] and (not w & l & self.ternary or not w & r & self.ternary):
                return False
        return True

    def sized(self, U, V):
        """Size class 0 is two labels, 1 is three, 2 is at least four."""
        for s, h in self.shapes:
            W = [v & h for v in V]
            if not all(W):
                continue
            if not self.feasible(U, W, s):
                continue
            W = self.filter(U, W)
            if self.feasible(U, W, s):
                yield (s, W)

class Move(Cover):
    """Minimal interior placements forbid merging an internal gap with an exterior marker."""

    def __init__(self, C):
        super().__init__(C)
        self.moves = []
        for p in P:
            h, x, y = sec(p)
            self.moves.append([])
            for u in (8, 16):
                if incid(p)[h] & u:
                    for z in abc:
                        if z == h:
                            continue
                        self.moves[-1].append(self.analyze(p, incid(p)[z], u))

    def analyze(self, p, A, B):
        """For merger of A with B, compute double, left and right anchor, and at-most-two projection masks."""
        h = core[p // 9]
        T = [incid(p)[k] for k in abc if k != p // 9 and incid(p)[k] != A]
        T += [g for g in (8, 16) if g != B and incid(p)[p // 9] & g]
        D = L = R = cap = 0
        for j, ((b, g), t) in enumerate(self.C):
            if not t[p]:
                continue
            f = 1 << j

            def size(s):
                return sum((bool(s & z) for z in T)) + int(s & A != 0) + int(s & B != 0) + int(s & h != 0) + (s == h)
            live = [s for s in b if size(s) >= 2]
            left = any((s & A and (not s & B) for s in live))
            right = any((s & B and (not s & A) for s in live))
            comp = any((not s & (A | B) for s in live))
            if left and right:
                D |= f
            if left and comp:
                L |= f
            if right and comp:
                R |= f
            for s in b:
                if s & A and s & B and (not s & h):
                    bound = sum((bool(w & h) for w in b + g)) + sum((not any((w & z and w & h for w in live)) for z in T))
                    if bound <= 2:
                        cap |= f
        return (D, L, R, cap)

    def moving(self, U, V, s=(2, 2, 2)):
        """Use retained helpers, including the two in the same middle class as the omission."""
        if not self.feasible(U, V, s):
            return
        while True:
            bad = [0] * 9
            for p in set(U):
                mask = sum_or([v for q, v in zip(U, V) if q != p]) if U.count(p) == 1 else sum_or(V)
                for d, l, r, cap in self.moves[p]:
                    if mask & d:
                        continue
                    if not mask & l or not mask & r:
                        return
                    for i, q in enumerate(U):
                        if q != p or U.count(p) > 1:
                            bad[i] |= cap
            if not any((b & v for b, v in zip(bad, V))):
                return V
            V = self.filter(U, [v & ~b for b, v in zip(bad, V)])
            if not self.feasible(U, V, s):
                return

    def survivors(self):
        self.profile_count = 0
        for U in profiles():
            self.profile_count += 1
            V = self.filter(U, [self.unsat[p] for p in U])
            if V:
                V = self.clipped(U, V)
                if not self.feasible(U, V):
                    continue
                V = self.moving(U, V)
                if V:
                    for s, W in self.sized(U, V):
                        Z = self.moving(U, W, s)
                        if Z:
                            yield (U, s, Z)

class Glue(Move):
    """Test all sixteen placements of gaps on three branches or as separate leaves."""

    def __init__(self, C):
        super().__init__(C)
        self.glue = []
        self.mark = {}
        for k in core:
            for u in [0, 8, 16, 24]:
                z = k | u
                self.mark[z] = (sum((1 << j for j, ((b, g), t) in enumerate(C) if sum((bool(s & z and s & 31 - z) for s in b)) > 1)), sum((1 << j for j, ((b, g), t) in enumerate(C) if sum((bool(s & z) for s in b)) > 1)))
        for x, y in product(range(4), repeat=2):
            P = [e | (8 if x == k else 0) | (16 if y == k else 0) for k, e in enumerate(core)]
            if x == 3:
                P.append(8)
            if y == 3:
                P.append(16)
            dt = {}
            if len(P) >= 4:
                for i, ((b, g), t) in enumerate(C):
                    for a, c in permutations(b, 2):
                        L = [s for s in P if a & s]
                        R = [s for s in P if c & s]
                        if len(L) >= 2 and len(R) >= 2 and set(L).isdisjoint(R):
                            key = tuple(sorted((tuple(L), tuple(R))))
                            dt[key] = dt.get(key, 0) | 1 << i

            def good(A, B, p):
                cherries = [set(p[:2]), set(p[2:4])]
                return all(({u, v} in cherries or {r, s} in cherries for u, v in permutations(A, 2) for r, s in permutations(B, 2)))
            self.glue.append((P[:3], [(dt[key], sum((1 << i for i, p in enumerate(permutations(P)) if good(*key, p)))) for key in dt]))

    def glam(self, U, V, s, compatible=False):
        """If no skeleton conflict can occur on W_h, some marked branch must fail. The compatible branch forces this for the pure template."""
        seen = {k: [i for i, p in enumerate(U) if p // 9 != h and incid(p)[h] == k] for h, e in enumerate(core) for k in (e, e | 8, e | 16, e | 24)}
        while True:
            old = V[:]
            for h in abc:
                W = sum_or([v for i, v in enumerate(V) if i // 3 != h])
                for parts, dt in self.glue:
                    if any((not seen[z] for z in parts)):
                        continue
                    tree = -1
                    for supports, m in dt:
                        if W & supports:
                            tree &= m
                        if not tree:
                            break
                    if not tree and (not (compatible and parts == core)):
                        continue
                    options = []
                    for k, z in enumerate(parts):
                        S = seen[z]
                        if any((i // 3 == h for i in S)):
                            continue
                        c, a = self.mark[z]
                        num = 2 + s[k] + (z & 24).bit_count()
                        if len(S) >= 2:
                            c = 0
                        if s[k] != 2 and (num < 3 or (num == 3 and len(S) > 2) or (num == 4 and len(S) > 3)):
                            a = 0
                        if all((V[i] & (a | c) for i in S)):
                            options.append((S, a | c))
                    if not options:
                        return
                    if len(options) == 1:
                        S, A = options[0]
                        for i in S:
                            V[i] &= A
            if old == V:
                return V
            V = self.moving(U, self.filter(U, V), s)
            if not V:
                return

def quartets(c):
    """Quartets imposed on A,B,C,x,y by one support."""
    b, g = c
    return {tuple(sorted((sum(a), sum(d)))) for z, w in permutations(b, 2) for a in combinations([e for e in (1, 2, 4, 8, 16) if e & z], 2) for d in combinations([e for e in (1, 2, 4, 8, 16) if e & w], 2) if not sum(a) & sum(d)}

def residual_class(c):
    """One state on two cores, the other on the third core and both gaps. One omitted label per core."""
    b, g = c
    return g == (1, 2, 4) and any((s in (3, 5, 6) and 31 - s in b for s in b))

def certify(Q):
    """For every surviving profile, classify all possible minimal pure-skeleton conflicts."""
    qs = [quartets(c) for c, t in Q.C]
    stats = Counter()
    prior = Counter()
    final = Counter()

    def show(key):
        return tuple((read(*Q.C[i][0]) for i in key))
    for U, s, V in Q.survivors():
        prior[U] += 1
        Z = Q.glam(U, V[:], s)
        if Z is None:
            continue
        final[U] += 1
        assert all((not (h != x and h != y and (x == y)) for h, x, y in map(sec, U)))
        assert all((sum((k not in sec(p) for p in U)) >= 2 for k in abc))
        assert Q.glam(U, Z[:], s, compatible=True) is None
        W = sum_or(Z)
        parts, demands = Q.glue[-1]
        assert parts == core
        keys = [(a & W, b) for a, b in demands if a & W]
        for num in (2, 3):
            for c in combinations(keys, num):
                w = -1
                for a, b in c:
                    w &= b
                if w:
                    continue
                if num == 3 and any((not u[1] & v[1] for u, v in combinations(c, 2))):
                    continue
                assert num == 2
                for i, j in product(*(indices(a) for a, b in c)):
                    if any((x != y and sum(x) == sum(y) and (sum(x) & 24 == 24) for x in qs[i] for y in qs[j])):
                        continue
                    assert all((residual_class(Q.C[n][0]) for n in (i, j))), show((i, j))
                    stats[show((i, j))] += 1
    print('Support rows', len(Q.C))
    print('Initial profiles', Q.profile_count)
    print('Before marking', len(prior), sum(prior.values()))
    print('After marking', len(final), sum(final.values()))
    for pair, n in sorted(stats.items()):
        print(pair, n)
    print('All checks passed.')

def indices(a):
    while a:
        yield ((a & -a).bit_length() - 1)
        a &= a - 1
if __name__ == '__main__':
    if not __debug__:
        raise RuntimeError('Run without -O.')
    certify(Glue(list(supports())))
```

## Appendix B. Binary clique search (pair12.py)

```python
"""Binary column pairs for k >= 9, n <= 9. Python 3.10+, standard library."""

from itertools import combinations


def allowed(c, d):
    """Necessary conditions for co-occurrence in the hypothetical minimum."""
    a, b = c
    x, y = d
    cells = (a & x, a & y, b & x, b & y)
    occupied = sum(bool(v) for v in cells)
    if occupied == 4:
        return False
    if occupied == 3:
        i, j = divmod(cells.index(0), 2)
        if c[i] & ~d[1-j] or d[j] & ~c[1-i]:
            return False
    for i in (0, 1):
        for j in (0, 1):
            if c[1-i] & d[1-j]:
                if not c[i] & ~d[j] and d[1-j] & ~c[1-i]:
                    return False
                if not d[j] & ~c[i] and c[1-i] & ~d[1-j]:
                    return False
    return True


def columns(n, gaps):
    return [(a, b) for a in range(1, 1 << n) for b in range(a+1, 1 << n)
            if not a & b and min(a.bit_count(), b.bit_count()) >= 2
            and n - a.bit_count() - b.bit_count() in gaps]


def maximum(rows, seed):
    # Each entry of back is the bitmask of earlier neighbors.
    neighbors = [c for c in rows if c != seed and allowed(c, seed)]
    back = []
    for i, c in enumerate(neighbors):
        mask = 0
        for j in range(i):
            if allowed(c, neighbors[j]):
                mask |= 1 << j
        back.append(mask)

    best = [seed]

    def visit(mask, chosen):
        nonlocal best
        if len(chosen) > len(best):
            best = chosen
        while len(chosen) + mask.bit_count() > len(best):
            i = mask.bit_length() - 1
            mask ^= 1 << i
            visit(mask & back[i], chosen + [neighbors[i]])

    visit((1 << len(neighbors))-1, [seed])
    if len(set(best)) != len(best) or not all(allowed(c, d) for c, d in combinations(best, 2)):
        raise ValueError("Invalid clique", best)
    return len(neighbors), len(best)


# (label count, allowed gaps): (candidate count, {(block sizes): (neighbors, maximum)})
expected = {
    (7, (3,)): (105, {(2, 2): (66, 7)}),
    (8, (3,)): (560, {(2, 3): (205, 8)}),
    (9, (3,)): (2100, {(2, 4): (477, 8), (3, 3): (353, 8)}),
    (7, (2, 3)): (315, {(2, 3): (76, 5), (2, 2): (138, 7)}),
    (8, (2, 3)): (1260, {(2, 4): (227, 7), (3, 3): (125, 7), (2, 3): (335, 8)}),
    (9, (2, 3)): (4116, {(2, 5): (656, 8), (3, 4): (245, 7),
                         (2, 4): (739, 8), (3, 3): (521, 8)}),
}


def run():
    for (n, gaps), target in expected.items():
        rows = columns(n, gaps)
        shapes = {tuple(sorted((a.bit_count(), b.bit_count()))) for a, b in rows}
        results = {}
        for a, b in sorted(shapes):
            seed = ((1 << a)-1, ((1 << b)-1) << a)
            if seed not in rows:
                raise ValueError("Missing first column", seed)
            results[a, b] = maximum(rows, seed)
        if (len(rows), results) != target:
            raise ValueError("Unexpected result", n, gaps, len(rows), results)
        print(n, gaps, len(rows), results)


if __name__ == "__main__":
    run()
```
