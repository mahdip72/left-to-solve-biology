# Testing seven-locality of five-state characters at eight columns

*A supplementary research note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

**Claim.** If some incompatible family of complete characters on a common finite taxon set uses at most five states per character and every seven or fewer characters display, there is such a family with **exactly eight characters** and **between 11 and 18 taxa**, inclusive.

The claim concerns existence of a smallest counterexample. It neither exhibits a counterexample nor bounds the size of every inclusion-minimal incompatible family. Consequently the eight-character case on that finite range of taxon counts suffices for seven-locality.

## Scope and dependencies

This note continues [our eleven-column proof](https://github.com/mahdip72/left-to-solve-biology/blob/ad8e9b646156a1cef5cc0a1d1d3488c0aa53eebe/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-3.md) (desk 22621, [PR 1522](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1522), reviewed by winsid96 in 23147). We call that text **E**. We use its bound and specific lemmas, with the changes in counts made explicit. The underlying marked tables and mergers come from 0thomas, greenpendulum and mettavector, and the selected cuts and moving labels from Alex-Bouchet. See [PR 1255](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1255), [PR 1284](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1284), [PR 1290](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1290) and [PR 1359](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1359).

Magicalliuning's [PR 1481](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1481) develops several eleven-column cases from E, including one-gap bounds, gapless restrictions and large binary families. See also mcbigmoses (desk 22873, 22922) and Tysxnj (22935) for refinements of E §6. TanmayPatil-1's [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478) proposes a stronger conclusion via an extensive computation.

Write **T** for the [ten-column reduction](https://github.com/mahdip72/left-to-solve-biology/blob/df4651dcf7f1e7d0de7052d0b50b56d7a135eb15/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-4.md) (desk 23429) and **N** for the [nine-column reduction](https://github.com/mahdip72/left-to-solve-biology/blob/eed1d10b80d42228021883ba03e23b99c15016c5/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-5.md) (desk 23483). We use the results and local lemmas at those pinned versions. Tysxnj checked specific steps of T in 23457. This note is conditional on the cited lemmas and does not require the large computations proposed in PR 1478.

## Road map

N leaves the case k = 9 to exclude. The parts use local notation and restart the section numbering. Unless prefixed by E, T, N or a named part, section references are local.

| Part | Conclusion |
| --- | --- |
| A | A gapless three-block column cannot occur. |
| B | A three-block column with one gap has at most six admissions. |
| C | No original is gapless. |
| D | Every original has at least two gaps. |
| E | Every original has five states and every binary split with at most two gaps has at most six admissions. |
| F | Two blocks and three gaps in every column are impossible. |
| G | The small-taxon search gives n ≥ 11. |
| H | Ternary endpoint splits do not conflict on their common core labels. |
| I | Every allowed pure core has a compatible marked branch. |
| J, K | No pure core is blocked. |
| L | There is no ternary original, contradicting F. |
| M | At eight columns, private singleton counts and rooted conflicts imply n ≤ 18. |

## Setup

Write F for the chosen minimum. A character is a column partitioning the taxa into states. A block means a nonsingleton state and a gap means a singleton, also identified with its taxon. A binary column has two blocks and possibly some gaps. A display is a tree with taxa as pendant leaves in which the hulls of the different states of each column are vertex-disjoint. We may resolve all internal vertices to degree three. An omission deletes a single original column. A constraint is admitted in an omission if some display of the remaining family also displays it. Counts are by deleted index, even when we use different displays for different constraints. A clade is one side of an edge split, with no root implied.

Minimize the number k of characters, then the number n of taxa, then the total number of states among all counterexamples. Assume k = 9. Every proper subfamily and every proper taxon restriction now displays. Every original has at least two blocks, since a character with one block imposes no constraint.

We use the singleton cover of T §1, the marked displays and witnesses of E §1, and the two-marker move in T §1. Every taxon is a gap somewhere. A full split with two nonsingleton sides fails together with at most six originals, as in E §1. If no original blocks the split, one marked table must fail. It fails on at most seven columns by taxon minimality, so these and the split already fail. This uses at most eight columns, fewer than nine. By column minimality at most seven of these fail. They must include the split. Any original gap may be merged into a particular block in at most six retaining omissions. Indeed strengthening this column decreases total states, so some at most seven columns already fail. The indices of the other columns of this failure include every admitting deletion.

The first argument of N §1 applies unchanged at nine columns. The preliminary one-gap binary bound in T uses eight admissions and full-split witnesses of size at most six. Thus no binary original has zero or one gap, since each original occurs in eight omissions. A binary split with one gap admitted seven times could replace any original in a seven-local family with no increase in total states. An incompatible replacement would be a minimum with this forbidden original. Hence every replacement would display, contradicting the preliminary bound. Thus the one-gap cap is six.

## A. Three blocks without gaps

We exclude even eight admissions of an auxiliary gapless triple for k ≥ 9. We give the argument also for a gapless triple that is itself an original at k = 8. The short supplement for that case follows the main argument.

Write i for the column with blocks A,B,C. At k = 8 let J consist
of the seven omissions retaining this original. At k ≥ 9 let J
consist of eight omissions admitting i, which may be auxiliary.
For a block H let W_H consist of the omissions in J admitting
a display with i in which H is an endpoint, meaning the full
split isolating H is exposed. Put S_H = J minus W_H.

We have |W_H| ≤ 6. At k ≥ 9 this is the full-split bound.
At k = 8, suppose all seven omissions retaining i admitted the
split. Replace i by the split. This is seven-local since any
six other columns occur together in one of those omissions.
The replacement decreases the total state count, so it displays.
Now all eight omissions admit the split. Hence it is allowed
and both marked tables are seven-local on fewer taxa. They
display by minimality, giving a display of the full family,
a contradiction.

Throughout, displays for indices in J are chosen to realize i.
We have |S_H| ≥ |J| − 6. The three S_H are disjoint,
since in every display at least two blocks are endpoints. In an
S_H omission all displays have the two other blocks as endpoints
with H in the middle. In particular each W_H contains at least
two indices at k = 8 and at least four at k ≥ 9. Every original
column has at most one spanning state, meaning a state meeting
multiple i blocks. Two such states would share a block and both
cross its endpoint cut in some omission retaining the column.

### The marked tables

Mark H by a single leaf for its complement. This marked table
fails after any omission j in S_H. Indeed in a display omitting
j we could keep the two exterior pieces, joining them to any
proposed marked display of H at a fork. Only the spanning state
of each column can need the fork. This would expose H, a
contradiction. The fork also displays i since each block lies
in its own piece. Every omission in W_H supplies a marked display,
so its omitted column is essential in the failure with j omitted.
Consequently each column indexed by W_H has at least two
nonsingleton marked states, including a block wholly in H.
In particular every H has at least three labels.

In an S_H display let the order be a–H–b. Mark the two cuts
of H by leaves. In each retained column the two markers agree
or at least one is singleton, by uniqueness of the spanning
state. The labels of H have at least three projections onto
the marker path, since otherwise the two-marker move would
give the impossible marked display of H.

An anchor from a to H means a state meeting just a,H among
the three blocks, and meeting only a proper part of H. There
is such an anchor in a retained column. To see this, try to
merge the markers by placing their replacement on the last
edge between successive projection groups toward b. States
using both markers shrink. A b-only state either shrinks or
reaches just the last group, where a competing state crossing
that edge would already meet it. Thus failure requires an
a-only state reaching H, with a different state spanning
at least two H groups. This is the required anchor.

### An anchor cannot be retained with the third block in the middle

Suppose d has an anchor from a to H and some omission in S_b
retains d. The anchor occupies the marker path through b, so
each d state on b is confined to b and projects to a single
point. There must be at least three. Only the anchor and one
residual on H remain. Thus d has form

    a+P | H minus P | b₁ | b₂ | b₃

with P a proper nonempty part of H. This is vacuous on the
marked a table, so d lies outside W_a. At k = 8 this puts d
in S_a, since i itself cannot supply any anchor.

In the chosen S_b tree the three b states give exactly three
projection groups U,V,W from a toward H. In merging its two
markers, trying the segment between V and W requires a column f
with an a-only anchor touching U alone and a rival touching V,W.
Trying the segment between U and V requires a column e with
an H-only anchor touching W alone and a rival touching U,V.
Indeed in each direction an anchor reaching the middle group
would already contain the proposed route or could extend
without meeting a competitor. Neither column is d, since their
spanning pairs differ from its pair.

Choose an S_a display retaining e. At k = 8 omit d, and at
k ≥ 9 use |S_a| ≥ 2. The H–b anchor of e occupies
the path through a. At least three e states are confined to a,
leaving just the anchor and its rival on b. In the preceding
S_b tree that rival cannot meet W, since it would meet the
anchor at W's projection. Thus the anchor contains all W and
its rival is U+V.

Take a b endpoint display retaining e,f. At k = 8 the same
display omitting d suffices, and at k ≥ 9 use |W_b| ≥ 4.
Mark its exterior by z. Take u in U belonging
to the anchor of f, and v in V and w in W belonging to its
rival. Then f requires zu versus vw while e requires zw versus
uv. This contradiction proves the claim.

For every b there is an anchor between the other two blocks,
by choosing one of them as middle. Its column must be omitted
in every S_b display by the claim just proved. Thus each S_b
is a singleton. This already contradicts |S_b| ≥ 2 at k ≥ 9.

### Singleton cover at k = 8

The sole column indexed by S_b has a spanning block on the
other two blocks, and a local block on each by essentiality.
At most two states remain to cover b. Since b has size at
least three, at least one of these is a block. Thus each of
the three indicated columns has at most one gap.

The other four omissions retaining i belong to every W_H.
Each of their columns needs a local block on each of A,B,C
and a spanning block. Without a spanning block, essentiality
would require two local blocks per H, exceeding five states.
So each of these four columns also has at most one gap. Since
i has none, singleton cover gives n ≤ 7, whereas the three
blocks have at least nine labels in total. This contradiction
excludes i.

### The six-omission cap, including k = 9

At k ≥ 9, every original has at least three states, since a two-state
original would be a full split with at least eight admissions. For
any gapless triple choose an omission not admitting it, which exists
by the eight-admission exclusion. Replacing that omitted original
by the triple fails and does not increase the total state count.
If seven-local, the replacement would itself be a minimizer with a
gapless triple, already excluded. Therefore at most seven columns
of the replacement fail. They include the triple and at most six
originals. Every admitting omission must delete one of these originals.

Thus at k = 9 each original has at least four states.

## B. Three blocks and one gap

Use the six-omission bounds just proved for full splits, one-gap binary columns and gapless triples. Every original has at least four states.

**Claim.** No original column has three blocks and one singleton.
Every auxiliary column of this form has a witness of at most six
originals and is admitted by at most six omissions.

### The middle omissions

First we exclude originals and rule out nine admissions of an auxiliary.
Write I for the column, A,B,C for its blocks, x for its singleton.
Choose nine admitting omissions if possible. Otherwise, for an original,
the only case to consider is k = 9 and the eight omissions retaining I.
Write m for the number chosen. For these chosen indices we consider
only displays realizing I as well as the retained originals.

A block H is an endpoint when it can be separated by an edge from the
other two blocks, leaving x free. Let S_H be the chosen omissions in
which H is never an endpoint. Each S_H has at least m − 6 ≥ 2 members.
They are pairwise disjoint since every display has at least two
endpoints. In an S_H display the contracted block hulls form a path
with H in the middle. Its hull meets the path between the two outer
pieces. Every block is an endpoint in at least four chosen omissions.
If |S_H| = 2, then m = 8 and the other six indices W_H witness failure
with the partial split χ_H isolating H. Indeed the unchosen omission
of I cannot admit χ_H by the cap. Replacing I by χ_H thus fails and
decreases the total number of states. The resulting failure on at most
seven columns must contain χ_H and all six indices of W_H. Similarly
six admissions of a full split identify its exact witness.

At most one state per column meets more than one block. Two such
**spanning** states would share a block and cross its endpoint cut
in an omission retaining the column. Say E_H occurs if a state joins
x to H and a distinct spanning state also meets H. Say T_H occurs
if a state joins x to H and a distinct state spans the other two
blocks alone. In both cases the x-state meets only H among the
blocks. A bare H cut (H against all other labels) is blocked by two
crossings exactly in case E_H. An E_H witness puts x in H whenever
H is an endpoint and the witness is retained. A T_H witness forbids
both other augmented endpoints, where an augmented endpoint includes
x in its piece. If no E occurs these are the only obstructions to
an augmented cut. Indeed two crossings would need a span from the
block and a different state joining x to another block.

### Moves on a middle piece

Cut off two endpoint pieces in a binary display and replace them by
markers r,s as in E §1. When x is in an endpoint piece and E_H is
absent for the middle H, the markers agree or at least one is
singleton in each retained column. Distinct active states would cross
the bare H cut. Thus merging the markers would expose H by joining
the three marked pieces at a fork. No two states can need that fork,
since they would share a cut. Under these hypotheses an S_H tree
has at least three projections of H on the marker path by the
two-marker move.

Write M_H for the bare H table, marking the exterior by z, whenever
this cut is allowed. If x is in the middle piece, we also use the
tripod joining r,s,x. If one arm is empty and each other open arm has at most one projection of
H, we obtain M_H by merging all three leaves at the center. A state
meeting H and reaching two of the leaves already uses the center.
For a state reaching only one leaf, an extension is needed only if
all its H labels project down that arm. The extension from the sole
projection to the center is safe. A competing local hull meeting it
would have to span the two occupied arms, already meeting the old state at
the projection. The binary center has no further branch and at most
one state can cross the bare H cut.

When all bare cuts are allowed and at most one T type is present,
M_H cannot display on the retained columns of an S_H omission. With
x outside H this is the fork argument. With x inside, join the three
marked block pieces and x by a quartet. Two states each using multiple
pieces must use disjoint pairs, by the bare cuts. They can require
only the quartet of the sole T type, so choose it. If the augmented
cut H+x is allowed and x inside, its marked table likewise cannot
display, by the ordinary three-piece fork. The same arguments work
on an exact witness W_H whenever they would display χ_H on W_H.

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

### Exactly one blocked bare cut

Assume E_A alone occurs, witnessed by c. Its spanning state cannot
meet all three blocks. Otherwise x could always be put with A in
every chosen omission retaining c. When A is internal the other
two augmented endpoints are blocked, and when A is an endpoint
its bare cut is blocked. This gives at least seven admissions of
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

If an S_B omission retains c,d, then x is again in A. The state D
occupies the B marker path. At least three d states are confined to
B, leaving just D and its rival for A+x+C. Thus D contains all A+x.
Its rival cannot meet U without meeting D at the U projection, so
the two states are exactly A+x+U and V+W. In any C endpoint omission
retaining d,e, drop x and mark A+B by z. Choose u,v from the e rival
in U,V and w from the e anchor in W. Then d requires zu versus vw
and e requires zw versus uv, impossible.

Otherwise m = 8 and S_B = {c,d}. All six B endpoints are bare
since c blocks B+x. The bare B table fails with d omitted, since
the order there is A–B–C with x in A and a fork is impossible.
All six endpoint omissions supply marked displays. In particular e
is essential in this failure, being distinct from c,d,I. It needs
a local nonsingleton B state besides its B–C anchor. In an S_A
omission retaining e that anchor occupies the path through A,
requiring at least two e states meeting A, unable to reach B or C.
Counting five permits just two states on C. They have parts W and
U+V respectively. Also x is in an A state, since the original
two cuts in the S_C tree exclude x from the anchor, rival and local
B state. Consequently e forbids C+x. In any C endpoint omission
retaining d,e the bare marker z now includes x. Choose u from D
on U, and v,w from its rival on V,W. The same conflicting quartets
result, even if D reaches only x outside C.

### A two-omission interval argument

We give one argument used twice below. Suppose S_C consists of
two indices. Its complement W among the eight chosen omissions
exposes bare C. Assume the following conditions.

* W has no E or T witness. The table M_C fails on W.
* In each S_A omission the x-to-C route meets the A hull, and
  symmetrically for B in S_B.
* The two S_C displays have order A–C–B. In the first, x is in
  A's piece or projects on the C marker path at a point X with
  at most one distinct C projection at or before X. In the second,
  x is in B's piece or there is at most one distinct C projection
  at or after its point X′.

Every proper subset of M_C on W displays by a bare endpoint
omission. Thus each W column is nonvacuous there. A crossing state
cannot join C to x alone outside C. With no E or T on W, all A and
B states would then be local. At least two are needed on each by
using S_A and S_B omissions retaining the column. The crossing and
its C competitor would give six states.

In the two S_C displays mark off the endpoint pieces, dropping x
if it is in the middle. This still gives the required marked C
constraints upon merging the two markers, since every crossing
meets A or B. Call the trees D and D′. In D failure to merge on W
gives a right anchor p and a left anchor q with rival intervals
such that the right end of the p interval is at least the left
end of the q interval. Indeed otherwise the largest lower bound
and the smallest upper bound permit a merge. In D′ likewise take
a left anchor r with a nontrivial rival interval.

The p anchor joins B to C. It misses x if x is in A. If x is
internal, containing x would require the rival interval to have
two projections strictly before X. Thus x is singleton in p by
absence of E,T. In an S_A omission retaining p the anchor occupies
the path through A, requiring at least two A states. Just two
states remain for B,C. Hence p reads zU versus L on the marked
table, with L its rival and U = C minus L. All projections of L
are strictly before all of U in D. Symmetrically r reads zV versus
R with x singleton and R projecting strictly after V in D′. Both
p,r therefore keep their respective anchor directions in both trees.

The sets L,R are nested or disjoint, since the two marked columns
display together rooted at z. If L is contained in R, then V is
contained in U. In D the r anchor from A to V would cross the
interval of L, used by its rival R. Reverse containment fails in
D′. Thus R is contained in U.

In D the q anchor reaches only L on C, and its rival meets L by
the order of the intervals. That rival cannot meet U too. One
label from each of the anchor, the rival in L and the rival in U
would give conflicting quartets with z in p and q. Hence q has at
least three C states. Its anchor joins A to C, requiring at least
two local B states in an S_B omission retaining q. This exhausts
five, so x belongs to the anchor by absence of E,T, and a single
residual covers U. In D′ this residual projects just once. If x is
in B the anchor occupies the whole path. Otherwise its A-to-x
path forces any two distinct residual projections to be strictly
after X′. This is impossible since R inside U spans at least two
projections there. The three conditions are contradictory.

#### Two or more blocked bare cuts

Suppose E_A,E_B with witnesses c,d. The two endpoints of an S_C
tree cannot both contain x, so S_C = {c,d}. In particular m = 8.
These witnesses are unique by the same argument with any pair.
A third exceptional block is impossible since the middle sets
are disjoint. In S_A, x is in B by d, and in S_B, x is in A by c.
Thus both augmented cuts A+x and B+x are allowed, excluding every
T type. Also c must span A,C and d must span B,C, since a span A,B
would block the opposite augmented cut. In particular C+x is
blocked. The six other omissions W expose bare C and W has no E,T.

In the omission of d we have x in A and can mark off A+x and B.
A marked C display on W could be joined to them at a fork,
contradicting the exact bare C witness. Thus M_C fails on W. The
omission of c has x in B. In S_A the path from x in B to C meets
the A hull, and symmetrically for S_B. We have all three conditions
of the interval argument, excluding this case.

### All bare cuts allowed, at most one T type

Suppose only T_A can occur, with possibly several witnesses or none.
We first show that every S_H tree has at least three H projections
on the path between the exterior markers. Two are necessary since
H is middle. With just two, x outside H gives a two-marker merge.
With x inside strictly between them the tripod merge gives M_H.
If x projects beyond them it can be assigned to an endpoint.
If x shares a projection and H+x is allowed on the retained columns,
the two-marker move gives the augmented table, again impossible.

The remaining possibility is H = B or C, say B, with x sharing a
projection and some retained T_A witness t blocking B+x. This t
has at least three A states. Indeed an S_A omission retaining t
already has three projections by the preceding cases, since A+x
is allowed. Its B,C span covers the path, so each A state projects
once. Thus t has at most one residual on B,C. In the original S_B
tree the x-to-A route forces t's spanning labels in B to project
strictly farther toward C. All B labels at the shared projection
belong to the one residual, whose hull avoids the x-to-A route.
They project together on the x arm of the tripod. The other B
projection is on the C arm. The tripod merge gives M_B. This proves
the claim even for omissions deleting the only T witness.

Any state spanning A,B alone and partial on A uses a column with
at least three states on C, by an S_C omission retaining it. The
span covers the C path. Just the spanning state and an A residual
remain, so x belongs to that span. Every other choice gives E_A
or T_C. Likewise for a state spanning A,C and partial on A.

Now take an S_A tree. With x in B, keeping the B+x marker would
give M_A. An effective anchor from C would need to reach a proper
part of A while missing B and x, just ruled out. Similarly x
cannot be in C. With x in A, merge the two exterior markers at x's
projection. Every state using both already occupies the path.
Every effective one-sided anchor contains x, hence reaches that
projection. An anchor covering all A and missing x is vacuous
locally, since x must then be a singleton on the piece. This gives
the marked A+x display, impossible.

### All bare cuts allowed, multiple T types

Choose P of type T_A and Q of type T_B. Write their two specified
states in each as

    P       x + A_P         B_P + C_P
    Q       x + B_Q         A_Q + C_Q.

Call such a pair regular if each S_H contains an omission retaining
both. Otherwise S_H = {P,Q} for some H. First suppose P,Q regular.

In any display retaining I,P,Q all augmented endpoints are blocked.
Thus any endpoint H is a bare clade. Three such clades would give a
binary quartet on A,B,C,x and therefore an augmented cut, impossible.
There are exactly two endpoints. In the middle H piece, consider
the tripod joining their markers and x. The P state meeting H_P
joins it to one terminal. The other specified P state joins the
other two terminals and uses the center. Consequently all of H_P
lies in the arm leading to the first terminal. Likewise for Q.

| Middle H | Arm of H_P | Arm of H_Q |
|---|---|---|
| A | x | C |
| B | C | x |
| C | B | A |

By regularity, H_P and H_Q are disjoint in every block. P needs a
local state in each H to contain H_Q. The five states permit just
one such state, covering all of H outside H_P. Similarly for Q.
In an H-middle display the local P state avoids the center, so all
of H outside H_P is in the H_Q arm, and conversely. No label can
lie in both arms. Hence H = H_P ⊔ H_Q for each H.

In that tripod the local Q state H_P avoids the path to its terminal,
since the other specified Q state uses that path. Thus H_P projects
to a single point on its arm, and likewise H_Q on its own. This
both identifies the two projection groups and permits the tripod
move to give M_H on the retained columns.

#### A regular pair is impossible

Call the six parts and x the seven atoms. In every chosen omission
retaining P,Q each atom is a clade. For an endpoint H, the P state
joining H_P to the exterior and the local state H_Q separate H_Q
from everything else in the marked H tree. Q gives the other clade.
For the middle block the two occupied arms have one projection
each as shown above, giving both clades.

Collapsing these atoms gives a unique binary tree for each middle.
The outer blocks give two sibling pairs and each middle atom sits
on its specified arm. Since at least four chosen omissions retain
P,Q, two such omissions use the same collapsed tree. That tree
displays every original column projected to the atoms. An atom
carries the unique state crossing it, or a fresh singleton if none
crosses. Every original occurs in at least one of these two displays.

Now take any chosen omission retaining P,Q. Its own six marked part
displays can be attached to the common collapsed tree. The marking
rule is unchanged since each part has the same labels. Only the
unique crossing state can need each joining edge. This also
preserves I, which is constant on each atom. Thus every such
omission permits the same middle, contradicting regularity. Indeed
take an omission retaining P,Q in S_H for one of the other two
blocks. It cannot expose H as an endpoint.

#### No regular pair

Suppose now no regular pair exists. Thus S_H = {P,Q} for one H.
There is no further T witness. Pairing it with P or Q of a different
type would give a regular pair since the middle sets are disjoint.

If H = A, both columns occur in every S_B and S_C display. The
tripod arms in those displays are as in the table, so P is partial
on B and C. In the S_A omission of Q, x lies in A since P forbids
both augmented endpoints. The B,C spanning state occupies the path
through A, requiring at least two A states. With the two residuals
on B,C this exhausts five. Each of the two A states projects once,
including x with its own A group. Since only T_A remains, A+x is
allowed. Merging the two markers gives the augmented table, impossible.
The case H = B is symmetric.

It remains that S_C = {P,Q}. Both witnesses occur throughout S_A
and S_B. Their different arms there show P partial on B and Q
partial on A. Each has at least two states on its own block since
the opposite span occupies that middle path. Thus P has at most
one residual on C besides its B,C span, and Q has the symmetric
bound. In S_A the label x is strictly inside A, since P forbids
both other augmented endpoints. The x-to-C route therefore meets
the A hull, and symmetrically for S_B.

All six other chosen omissions W expose bare C since both P,Q
block C+x. There are no E,T witnesses in W. In the omission of Q
either x lies in A or it is inside C. A display of M_C on W would
then permit the fork or quartet gluing, contrary to the exact bare
C witness. In the internal case let X be x's projection on the
A-to-B marker path. P joins x to A, so its B,C span can touch
only C labels projecting strictly after X. All C labels projecting
at or before X lie in the sole possible C residual. Its hull also
avoids the x-to-A route, so at most one such projection occurs.
The opposite omission has the reversed property. These are exactly
the conditions of the two-omission interval argument, a contradiction.

### The six-omission bound

We have excluded the indicated original column in every minimizer
and ruled out nine admissions for any such auxiliary I. Since k ≥ 9,
choose an omission not admitting I and replace that omitted original
by I. This fails and does not increase the total state count. If
seven-local, the new table would itself be a minimizer by the same
lexicographic criterion, contradicting the original-column exclusion.
Thus some at most seven columns fail, necessarily including I. The
remaining at most six originals witness failure with I. Every
admitting omission deletes a member of this witness.

## C. Four or five blocks without gaps

**Proposition.** At k = 9 no original column has four or five nonsingleton states and no gaps. We use the definitions of blocked, clean and costly blocks in T §3. A block is blocked by two crossings, clean if it admits a marked display with a single marker for its complement, and costly if neither condition holds. In the clean case the cut must also be unblocked. We use only the preliminary counts from T §§1–3 with the adjustments below, and the three-arm construction in N §2.

### 1. The counts at nine

Suppose i is such a column, with m = 8 omissions retaining it. Keep
the notation E_j for possible leaf blocks, L_H for the number of
occurrences of H and p for the number of blocked blocks. The full-split
cap six, the one-free-label cap seven, singleton cover, small marked-table
lemma, and branching count hold unchanged. For the full-split witness
the crucial inequality is 8 < k. A binary column has two blocks and
at most three gaps. All other columns have at most two gaps.

* A gap x of an original j can be merged into a specified block of j
  in at most six omissions retaining j. This change strengthens j and
  reduces the total number of states. Thus it leaves the family
  incompatible and has a failure on at most seven columns. These must
  include the changed column and all admitting omission indices.
* A split with one free label cannot occur in all seven omissions
  retaining i and a fixed j. Otherwise replace i by that split. Every
  seven-column test involving it uses at most six original columns,
  retained by at least one of the seven omissions. The replacement is
  seven-local and has fewer states, so displays. This gives an eighth
  admission, omitting i, contrary to T §1.

A column with two active costly blocks has at most two gaps. With two
gaps they cover an entire i block of size two by the bridge argument
in T §3. At nine columns this pair might be blocked.
A clean pair still needs both exclusive singleton occurrences elsewhere.
A column with two active costly blocks therefore supplies at most one
gap on the costly labels.

For a costly H put g(H) equal to the number of singleton occurrences
on its labels, counting repetitions. We shall use

| L_H | 0, 1, 2 | 3 | 4 | 5, 6 |
| --- | ---: | ---: | ---: | ---: |
| Lower bound on g(H) | 3 | 4 | 5 | 6 |

The size bounds and singleton cover give this except possibly when
|H| = L_H = 5. Then the five essential columns are single quartets on
the six marked labels. Their ten singleton occurrences must repeat an
original label. Otherwise all five quartets omit the marker and give
five independent quartets on the same five labels. A singleton of H
in the marked piece was a singleton originally since a crossing state
would have received the marker.

**No clean block.** An omission with a blocked member of E_j must
delete a column having two spanning states. If a costly member is
present as well, that column needs a local block and has at most two
gaps. Every omission without a blocked member also has at most two
gaps, by the two active costly blocks. Thus only omissions with two
blocked members can have three gaps. Writing G for the total gap
count gives

    16 + p ≤ n ≤ G ≤ 16 + floor(p/2).

The lower bound counts two labels per blocked block and at least
L_H per costly block. This forces p = 0 and two gaps per column other
than i. But their gaps would have to cover whole pairs while every
costly block has size at least three.

### 2. Four blocks with a clean block

Suppose there is a clean block C. It is outside E_j for at
least m − 6 ≥ 2 omissions. In every such display C has degree at
least three. The other three blocks must all be leaves. Call this
a display centered on C. In particular no other block can be
blocked, since a blocked block is a possible leaf at most once.

Call a state spanning if it meets two or more blocks of i. In
any other column the block sets met by its spanning states are
disjoint, since otherwise a block would be blocked. Thus a column
with two spanning states pairs the four blocks in a perfect matching.

Choose an omission j with C ∉ E_j. The other three blocks
are leaves in a display centered on C, so their marked tables
display with j deleted. The marked table of C does too, by
cleanness.

If the retained matching columns all gave the same matching, we
could attach those four marked trees to the four tips of the quartet for
the common matching, replacing each tip by its tree with the marker
removed. Use any matching if there are none. In a retained column
only spanning states use the joining edges. Within each piece the
marker paths provide their connections
and keep local states disjoint. A sole spanning state can use the
whole connecting subtree it needs. Two spanning states use the two
disjoint paths for the matched pairs. This also displays i, all
of whose states stay local. The result exposes all four blocks,
contradicting C ∉ E_j.

Thus there are two columns h,g with different matchings. Any
display retaining i,h,g must be centered on a block. Indeed if
the contracted tree has an edge separating two blocks from two,
at least one of h,g would traverse that edge with two distinct
states. With no such edge the tree
is a star up to subdivisions. Its center cannot be outside the
four block hulls, since then the two states of even one matching
would intersect at that center.

Each matching column, in particular h, covers some entire block
U by one of its spanning states. There are at most three residual
states, each local to one of the four blocks. A display retaining
i,h cannot be centered on U, because the opposite spanning state
would traverse the hull of U. Thus the m − 2 omissions retaining
i,h,g all expose U. Here m = 8, exhausting the six admissions.

We have L_U = 6 and U ∉ E_h ∪ E_g.
In the omission of g the retained
h prevents U being the center, so U has degree two. Hence
U is costly. Also h has no rival besides g. A third column
with a different matching from h would force U to be a leaf
even in the omission of g. Applying the same argument to a
block wholly covered by g shows g has no rival besides h.
Thus the six remaining columns D other than i,h,g each have
at most one spanning state.

We record two useful consequences.

1. If q ∈ D has a spanning state missing a clean block X, it
   needs at least two further states to cover X. A single local
   state containing all of X would prevent every display centered
   on X that retains q. At least two omissions require that
   center, so at least one retains q.
2. Let Y be the mate of U in h, with opposite pair Z,W.
   Some q ∈ D is nonvacuous on the marked table of U and
   has a state spanning precisely U,Y.

For the second assertion, a witness for the full split of U has
size at most six by T §1. Each of the six omissions in D admits
that split, so the witness is exactly D. In a display omitting
g, the two exterior components at the hull of U have blocks
Y and Z,W respectively. Indeed Z,W cannot be separated there
because their joining state in h avoids that hull.

The marked exterior of U displays on D. Contract its hull and
attach a marker. For each column of D there is at most one
spanning state. Every other surviving state lies in a single
exterior block, hence avoids the contraction point. Now take the
U piece with a marker just on its Z,W side. This displays every
marked column of D whose crossing state reaches Z or W, since
the required paths already go through that side. It also displays
columns without a crossing state, and all vacuous columns. Unless
the asserted q exists, we can glue these two marked displays and
expose the split on D, contradicting its witness.

**Three clean blocks.** In assertion 2 the other two blocks Z,W
are clean. The column q requires its spanning state and a local
block on U by nonvacuity. Assertion 1 requires two more states
on each of Z,W, exceeding five.

**Two clean blocks.** Write V for the other costly block.
The same count rules out Y = V. Thus Y is clean, and q must
use its spanning state, a local block on U, two states on the
remaining clean block, and a single state consisting of all of
V. Its marked column on V is vacuous. Therefore V cannot
be a leaf when q is omitted, as this would solve its incompatible
marked table. That omission retains h,g, so it must be centered
on V.

Both h,g now require a residual state in V, or they would
prevent that center. They also each need a residual state in each
of the two clean blocks, which are centers in some omissions
retaining them. Hence both cover all of U by their spanning
states. Apply assertion 2 with g,h interchanged. The different
mate of U requires a different column q' in D. The same
argument forces a center at V when q' is omitted. But q
is retained, and its state spanning U,Y cannot traverse the
hull of its other state V. This is a contradiction.

**One clean block.** The six omissions in D each have at least
three leaves and the other two at least two. Thus the leaf counts sum
to at least 22, of which at least sixteen are costly. Hence n ≥ 18.
At least two omissions miss the clean block, exposing all three costly
ones. The corresponding column has no gap. Indeed a gap would exhaust
its five states together with the three local blocks and a spanning
state. By activity and coverage the spanning state meets every i block.
Inside an active block without a gap the usual bridge exposes a full
split in seven joint omissions. Only the two omissions outside D can
be binary, since two costly leaves require two local blocks and a
spanning state. Thus n ≤ 2 · 0 + 2 · 3 + 4 · 2 = 14.

### 3. Five blocks with one clean block

For the remainder i has five blocks. Suppose first that exactly one
is clean, called C. Write c = L_C and t for the sum of the blocked
counts, so c ≤ 6 and t ≤ p. The branching count gives

    24 − c ≤ sum L_H ≤ 30 − 5p,

so p ≤ 2 and the costly counts total at least 24 − 2c − t.

If p = 2, every E_j missing C needs at least one blocked member, since
it needs at least three members and there are only two costly blocks.
There are at least m − 6 = 2 such omissions and at most two blocked
occurrences. Thus exactly two omissions lack C. Each has exactly one
blocked and both costly members, and no other E_j has a blocked member.

#### Columns j for which C is outside E_j

We claim j has no gap and C lies in a single j state. Suppose there
is a gap or C is split among several states. In the latter case there
must be a j state contained in C, since at most one crosses C. In
either event we have an extra state, a singleton or a block in C.

If E_j contains three costly blocks, this leaves room for exactly
their three local blocks and one spanning state F. A spanning state
is necessary since otherwise j would equal i. Activity forces F to
meet the three costly blocks. It meets the other two too, since neither
can be covered by one gap and an extra local block in C was assumed
to cover only part of C. Choose one of the active blocks H free of any
gap. The bridge between its local block P and F lies in the hull of H,
as witnessed by a path between labels of P and F in H. All other i
blocks meet F and avoid H, so a bridge edge exposes P in all k − 2 ≥ 7
omissions retaining i,j. This exceeds the cap of six.

Otherwise E_j contains a blocked block B and two costly blocks H,K.
Because B can be exposed on omitting j, j itself has two different
states X,Y crossing B. The extra state again exhausts the five states,
this time together with X,Y and the two local blocks. By activity H,K
each meet a spanning state. Every other i block meets one too, by the
same coverage argument as above. Choose H,K in the order making H
free of gaps and name the state meeting H as X.

In any joint display, X uses the bridge between the disjoint hulls of
B and H. Thus the hull of Y misses the hull of H, since Y meets B and
cannot use that bridge. Inside H cut a bridge edge between its local
block P and X. The hull of B is on the X side since it meets X and
avoids H. The hull of Y is there as well since it meets B and avoids
H. All the other i blocks meet X or Y and avoid H, so the cut again
isolates P in all joint omissions. This proves the claim.

#### At least two nonbinary columns among omissions exposing C

Suppose C belongs to E_j and j is binary. Some other member D of E_j
meets both binary sides. Indeed a costly D is active, and a blocked
D must have both sides crossing it since j itself blocks D.

Every i block other than D lies in a single binary side or consists
entirely of j gaps. It cannot meet both sides since then a separating
edge would cut two i blocks. If it met one side and contained a gap,
placing that gap on the opposite side would again cut two i blocks.
Thus all k − 2 joint omissions would allow merging that gap with the
first side, contradicting the cap of six. In particular C lies in one
side or consists entirely of gaps.

There must be at least two columns in which C neither lies in one
state nor consists entirely of gaps. Otherwise one label y in C can
copy another x. In the sole exceptional column, if present, choose
y to be a gap if possible, with any other x in C. If there is no gap
in C, two labels x,y agree there since at most one state crosses C
and every state confined to C is nonsingleton. Thus whenever y is
nonsingleton it agrees with x. After deleting y one could reattach it
beside x in a cherry, contradicting minimality.

Both exceptional columns must therefore be nonbinary and have C in
their E_j. Counting all singleton occurrences G gives

    n ≤ G ≤ 3c − 2 ≤ 16.

For each costly H the small marked-table bound gives
3|H| ≥ 2L_H + 5. Consequently

    3n ≥ 6 + 6p + 2(12 − p) + 5(4 − p) = 50 − p.

This forces p = 2 and n = G = 16. The two costly counts total at least
ten. By the table in §1 their gap counts total at least eleven, since
the possibilities at total ten are 4,6 or 5,5. Adding two gaps for
each of the three other blocks contradicts G = 16.

### 4. Five blocks with at least two clean and one blocked

Each missing clean block, called the center of its omission, has
contracted degree at least three. There is at most one per omission.
Since any clean block is missing at least twice, there are at most
four clean blocks. If there were two or more blocked blocks, their
upper bound 20 for total leaves would first force exactly two clean,
by the branching count. At least four centered omissions would then
need two nonclean members of E_j each. Only one costly block remains,
so every such omission requires a blocked member. This exceeds the
available two. Here we also used that three blocked blocks permit at
most fifteen leaves.

Write B for the sole blocked block and b for one column with two
states F,G crossing B. There are r ≥ 4 centered omissions. In any
centered omission retaining b the center has degree three and B has
degree two, since B cannot be a leaf. There are two single-leaf arms
and one arm containing B followed by a leaf. The two spanning states
F,G have to use opposite exits of B. No third state crosses B.
Thus one of F,G reaches just one exterior block, the terminal leaf on
B's arm. Each clean center has at least one such omission.

#### The two contact sets

Suppose only F reaches a single exterior block. That block is the
terminal leaf in every centered omission retaining b. It cannot be
clean since each clean center occurs while b is retained, so call it H.
If G reaches all three other blocks they lie with B in one component
outside H. Indeed F already uses the bridge between B and H, so G
cannot enter H. This would expose H in all seven joint omissions.
Thus G reaches exactly two blocks U,V outside B, leaving D untouched.

Choose j retaining i,b with H absent from E_j, possible since L_H ≤ 6.
Again B,U,V lie in one component outside H, so H has degree two with D
alone on the other side. There is a retained t active on H with state
P meeting precisely H,D. Otherwise attaching a marker at the exit
toward B,U,V would display the marked H table with j deleted, since
all active crossing states already use this exit. The degree-two
gluing argument would expose H, impossible. This t differs from b
and requires a local H block.

Choose a centered omission retaining b,t, possible since r ≥ 4. The
double arm ends in H, so P crosses both exits of B but uses no B label.
All states on B are therefore local and at least two are needed.
Besides P, the local H block and these states there is at most one
state left for U,V, which must therefore share a state. If the center
is U or V, P traverses its fully covered hull. If the center is D,
then U,V lie in separate arms and their shared state traverses D,
which is covered wholly by P. Both cases are impossible.

Thus F,G each reach a single exterior block. These are distinct since
all other i blocks are unblocked.

#### Three or four clean blocks

The remaining two blocks are untouched by F,G. If both untouched
blocks are clean, each has to be split among b states. In a centered
display for either one retaining
b, one of F,G passes through its hull to reach the leaf on a different
arm. A state containing the whole block would prevent that. Two local
states for each untouched block exceed the budget of five. The only
alternative uses a third spanning state joining them, with at least one
more state inside each. But one of the two blocks reached by F,G is
clean, and at that center the third spanning state passes through its
hull. Splitting this center as well exceeds five states. This rules out
four clean blocks altogether.

With three clean blocks call them A,C,D. Write H for the costly
block. Up to names F reaches A alone and G reaches C alone, since the
untouched blocks cannot both be clean. D must split among b states
as just proved. A spanning
state joining D,H would pass through A and through C in the respective
centered omissions retaining b, requiring both A and C split as well.
This is impossible. Thus b spends its other three states on two local
states inside D and a state equal to H. In particular b covers all of
A in F and all of C in G.

Choose an omission j retaining i,b with H outside E_j, possible since
L_H ≤ 6. The blocks B,A,C lie in one component outside H because F,G
meet B and avoid H. Since H is not a leaf it has degree two, with D alone
in the other component.

There is a retained column t active on H with a state P meeting just
H,D among the i blocks. Indeed attach the marker for H's exterior
at the exit toward B,A,C. If every active crossing state reached one
of those three blocks this would display the marked H table with j
omitted. Each such state already uses that exit, and the other
columns either have a singleton marker or are vacuous. The degree-two
gluing argument in T §3 would now expose H in this
omission, impossible. This proves the assertion. The column t also
has a local block inside H and differs from b.

If a center A or C has an omission retaining b,t, then
P passes through that center. The arm containing B then ends in the
other one of A,C, while H,D are separate leaves. Thus t must split
the center. But t cannot split both A and C. With just three slots
left after P and the H-local block, this would require a state shared
by A and C, one state local to each and B also covered by the shared
state. Then D lies wholly in P. In an omission centered at D retaining
t, the shared state reaches three other blocks and must pass through D,
since at most two exterior blocks fit in any arm. This is impossible.

Choose names so t does not split A. The only possible omissions with
center A are therefore b and t, and both are required. In a display
omitting b, the state P joins H,D while avoiding A, so H,D are in one
arm at A, leaving B and C in separate arms. For any representatives
of H,D,C and of either A or B, the quartet pairs H with D.

Finally take an omission centered at C, necessarily retaining b,t.
Here H,D are separate arms and B,A form the double arm. The
degree-three rerouting argument in N §2 needs only
cleanness of the center and the existing three incident edges.
It forces two retained columns prescribing different resolutions on
the center and the three arms. Neither can be b, since C lies wholly
in G, precluding a different state through its hull. Each prescription
is witnessed by a quartet on representatives of H,D,C and one of
B,A. Both must hold in the display omitting b, yet every such quartet
there pairs H with D. This is the final contradiction.

#### Two clean blocks

Write X,Y for the clean blocks and H,K for the costly blocks.
In particular both H,K are leaves in every centered omission
retaining b. First we rule out |E_j| = 2 in any omission retaining b.

Suppose an omission j retaining b has |E_j| = 2. Its endpoints must
be X,Y, since neither clean block can be missing. Every contracted
display is a path with B,H,K internal.

First suppose F,G reach H,K. The clean blocks X,Y each have to split
among b states. In a centered display for either one retaining b, one
of F,G traverses its hull to reach the leaf in a different arm. The
only way to split both with three further states is a spanning state
joining X,Y and an extra local state in each. Thus H and K are wholly
covered in F,G, yet the X,Y state traverses both in the path.

If F,G reach X,Y, their paths from B to the endpoints traverse H and
K. In either such costly block, say H, the b states on its labels
must number at least three. To see this, cut at the two exits from H
and mark them individually, using the state on the edge, or a singleton
if unused. The markers agree or one is singleton in each column,
since H is unblocked. Merging them gives the usual marked H table.
Each b state on H projects to one point on the marker path since
it avoids the traversing state. Two or fewer projections would allow
merging by the two-marker move in T §1, then gluing to
expose H in this omission. Thus H,K each meet at least three of the
remaining three b states, making both blocked, impossible.

Finally suppose F reaches X and G reaches H. The clean block Y must
split among b states by the same centered-display argument. If a
state joins Y,K, then in an X-centered display retaining b it
traverses X, so X must split as well. This leaves H and K each wholly
in one state. Without such a joining state, Y needs two local states
and K one, again leaving H,K wholly covered. In particular b is
inactive on both, so cannot itself index a centered omission, which
would require at least one costly leaf.

In the path X and B are adjacent, since F cannot traverse H or K,
and B and H are adjacent, since G cannot traverse K. The order is
X,B,H,K,Y. The marker argument at H now supplies a retained anchor
t with a state meeting H and reaching only K or Y or both, and a
local H block. Otherwise a marker toward B,X would display the marked
H table with j deleted. Degree-two gluing would then expose H, contrary
to E_j consisting of X and Y. Take an X-centered omission retaining
b,t. There are
at least two X-centered omissions and b is not one of them. Its
double arm ends in H. The anchor state traverses both B and X.
Hence B needs at least two local t states, and X needs two further
states besides these and the anchor and local H block, exceeding five.

#### Counting the omissions

Every centered omission retaining b contributes both costly leaves.
By the preceding result every other omission retaining b contributes
at least one, since B cannot be exposed and there are only two clean
blocks. If the omission b itself is centered it contributes at least
one costly leaf. Thus

    L_H + L_K ≥ 7 + r ≥ 11.

Both counts are at least five, since neither exceeds six. Each costly
block consequently needs at least six singleton occurrences. For size
five, the five essential columns are quartets on six marked labels by
T §2. Their ten singleton occurrences include a repeated
original label, since otherwise all five quartets omit the marker,
contradicting the five-label bound. For larger sizes use singleton
cover. Thus the two costly blocks together with X,Y,B need at least
18 occurrences, counting only one per taxon in X,Y,B.

Each centered omission retaining b contributes at most one useful gap,
except that one column can supply the two labels of B simultaneously.
Indeed two gaps must form a whole pair by §1 and the
bridge argument of T §3. A clean pair already
has its two exclusive occurrences elsewhere. Further uses of the B pair
are redundant. If b itself is centered it also contributes at most one
gap. In the cases where F,G together reach H,K or one of them the
state counts above showed b inactive on H,K, without using the path.
Therefore if b is centered, F,G must reach X,Y. Activity on at least
one costly block then requires two further nonsingleton states.

The resulting upper bound is r + 1 + 3(8 − r) ≤ 17, a contradiction.

### 5. Demands on five labels when there is no blocked block

It remains to treat two, three or four clean blocks and no blocked
block. As before, call an omission centered when a clean block X is
missing from E_j. There is at most one such center in an omission and
every clean block is the center of at least two omissions. Contracted
degree at a center is three or four and all other block vertices have
degree at most two. In the degree-three case one arm contains two
block vertices and the other two arms have one apiece. Call the
two-block arm the doubled arm. Its blocks need not be in succession,
since a fork can lie outside the block hulls.

No block is blocked. A column with two spanning states therefore meets
disjoint sets of i blocks in these two states. There are no columns
with more spanning states. Record a demand on the five block names
for every such column. It is either a full two-versus-three split or
a quartet on four names. Keep indices even for identical demands.
Write R for this collection. A demand **partially meets** a clean
block if its spanning state meets a proper nonempty portion of the
block. Every such partial meeting costs a further state dedicated to
that block. A full split has at most three partial meetings and a
quartet at most two, since the fifth block in that case also needs a
dedicated state.

Suppose some demands of R are incompatible. In every centered omission retaining
them, at least two of those demands partially meet its center X.
Otherwise pick a representative in the sole partial meeting at X,
or any X label if there is none. Representatives in all other blocks
can be changed freely in quartets by the degree-at-most-two argument
in N §2. Thus one obtains a common display on five representatives, a
contradiction. Here and below a full split is equivalent to all its
quartets, by disjointness of the two hulls.

If all costly blocks are exposed in a centered omission, the retained
demands must fail. Otherwise inflate a reduced display by the clean
marked displays and the other marked displays obtained by cutting at
the exposed splits. At each new
edge at most one state per column crosses. The only competing paths
on the reduced part come from two spanning states, exactly the recorded
demands. This would expose every clean block, impossible. In particular
a display with degree four at its center requires failure of the
retained demands.

For degree three use the three-arm test of N §2. In a conflicting pair of
prescriptions, both columns partially meet the center. If the four
names can be chosen the same, their reduced demands conflict. If a
full split participates it covers both blocks of the doubled arm, so
the four names can indeed be chosen the same. Thus in the absence
of a failing pair, degree three requires two quartet demands with
different supports, each partially meeting the center.

#### Elementary facts on five labels

Fix a quartet on four labels. A binary tree displaying it is specified
by inserting the fifth label on one of its five edges. Each other
quartet on a different support allows one pendant edge or three
edges including the middle edge. This follows by projecting the
insertion onto the tripod of the three shared labels. On an identical
support the allowed set is empty or unrestricted. A full split is an
intersection of these tests. The resulting nonempty sets are singletons
or contain the middle edge, so pairwise intersection implies a common
edge. Thus a failing R has a failing pair or triple. Moreover, if
there is a failing triple and no failing pair, any additional quartet
demand forms a failing triple with two of the earlier three. Apply the
edge test fixing the additional quartet. For the existence of a small
failure when there is no quartet demand, pairwise compatible full
splits display together, by grouping disjoint two-label sides.

If there is no failing pair but R fails, there is at most one distinct
full split. Two distinct compatible full splits give disjoint cherries
on five names. Every quartet includes both members of at least one
cherry, and compatibility with that split forces its resolution in
the tree with these two cherries.

### 6. Four clean blocks and no blocked block

Here the fifth block H is costly. Each of the four clean blocks is
absent from exactly two E sets and each E set misses exactly one of
them.

#### A failing pair

Suppose q,r fail together. Each center except possibly one has an
omission retaining both, forcing three partial meetings in each
column. Thus q,r are full splits and their indices are precisely the
two omissions of one exceptional center Y. Their three partial
meetings exhaust the five states in each column. In particular H is
inactive in each and cannot be exposed in their omissions.

The two small sides of the failing full splits intersect in one name.
The four intersections of sides consist of three singleton cells and
one double cell. By choosing either name in the double cell we get a
conflicting quartet on four names. Every clean block other than Y
must belong to both choices, by changing representatives in a display
centered at that block as in the three-arm argument. Thus the three
singletons are precisely the three other clean blocks and the double
cell is H,Y. There is no other failing pair. Indeed such a pair would
be indexed by both omissions of a different center and be compatible
individually with q and r. The only small side compatible with both
is the pair H,Y, which cannot give two different splits.

In the omission of q, Y has degree three and H is internal, so the
doubled arm contains H and one clean leaf. A conflicting prescription
pair cannot use common names, since q is gone. Different choices
require one quartet demand on all four clean names. This too is
impossible. The restrictions of q and r to the four clean names
conflict, so such a quartet would form a further failing pair with
one of them.

#### A failing triple and no failing pair

First suppose three quartet demands fail together. At least three
centers have omissions retaining all three. They require at least six
partial meetings, exhausting capacity. Thus the remaining center Y
is not partially met by any of the three. Every other quartet demand
forms a failing triple with two of those three. Again Y cannot be
among the centers requiring two partial meetings in this triple, so
the new quartet also does not partially meet Y.

At center Y this precludes a degree-three display. Degree four is
also impossible. In such a display each exterior arm is a single
i block. Every two-spanning column reaching Y does so partially, since
the other spanning state passes through the hull of Y. Hence the
retained demands consist only of copies of one full split and
quartets omitting Y. These quartets agree, and are compatible with
the split by the no-failing-pair assumption, contrary to the required
failure.

It remains that a failing triple consists of a full split P with
small side A,B and two quartets Q,S. A quartet including A,B is
forced by P, so Q and S omit respectively A and B. They cannot omit
the same name because of pairwise compatibility. There is no further
quartet type. On the two listed supports it must agree with Q or S.
On any other support it is forced by P. By the additional-quartet
test it would then fail with Q and S, a case already excluded.

In every omission both Q and S must remain. For degree three the
three-arm test requires both supports, and for degree four the
retained demands must fail. Each type thus has at least two indices.
Choose one index of P. Among Q and S choose indices whose centers
are both different from its center and from each other. Indeed at
most one further index has the first center, leaving at least three
indices of Q,S from at least two centers with both types available.
The selected failing triple has three different centers of omission.
Each of the four centers therefore has an omission retaining all three
demands, requiring eight partial meetings. The triple supplies at most
three plus two plus two, impossible.

#### A compatible reduced family

Now H is never exposed. Each omission has degree three at the center,
with H internal and a clean leaf D beyond it on the doubled arm.
Select a conflicting prescription pair. Its different supports require
a quartet Q on all four clean names, and another S on H and the three
clean names other than D. Write t for the partner of H in S. The
partner of D in Q is different from t by the conflict on the arms.
In any fixed display of R the only way to insert H into Q and satisfy
S is along the pendant edge of t. Thus all such S selected across
all omissions have the same t, by fixing one binary display of R.

In an actual omission with doubled arm H,D every retained selected S
must omit D or have t = D. Indeed if it includes H,D the arm cut
pairs them in that quartet. The latter possibility is excluded by
that omission's own selected S, which omits D. Any two selected S
are retained together in some omission and therefore omit the same
clean name D. This forces the same D beyond H in all omissions, though
D must itself be a center twice. This completes the case.

### 7. Three clean blocks and no blocked block

Write X,Y,Z for the clean blocks and H,K for the costly ones. Call
an omission A if E_j misses a clean block, its center, and B otherwise.
There are at least six A omissions, at least two for each center.
Every A omission has a costly member of E_j. Thus

    L_H + L_K ≥ 6,        g(H) + g(K) ≥ 8.

In what follows a costly gap means a singleton occurrence on H or K.
At least ten costly leaf occurrences require at least eleven costly
gaps, by the same table. Any column with two active costly blocks
contributes at most one costly gap by the local split argument, since
any pair of gaps in that case must cover a clean block.

Keep R for the reduced demands. A column of type A has at least one active costly
block and this lowers its capacity for partial meetings. For a full
split the capacity is two clean blocks, and for a quartet it is one.
Indeed the active block takes a local nonsingleton. If this block is
the name omitted from the quartet, it needs two local nonsingletons
for activity, since the marker there is a singleton. A quartet of
type A partially meeting a clean block therefore has only one active
costly block.

In a centered display of degree three, call the pair of blocks in
the doubled arm the arm pair. The arm cut has two useful consequences.

* Any retained reduced full split puts the arm pair on the same side.
  Otherwise each of its two spanning states would cross the arm cut.
  A retained quartet including both arm names must pair them, by the
  same argument.
* A retained quartet omitting a name of the arm pair uses the center
  and each of the three arms. It must partially meet the center, since
  its spanning state not meeting the center passes through that hull.
  Likewise at a degree-four center every retained quartet involving
  the center partially meets it.

#### Compatible R

Fix a binary display of R with two cherries and one middle leaf. No
centered display can expose both costly blocks. Otherwise inflate the
reduced display by the five compatible marked pieces in that omission
as before. Thus the center has degree three. At least one costly block
is internal and belongs to the arm pair.

By the three-arm test there are conflicting prescriptions from two
quartets omitting respectively the two names of the arm pair. In the
fixed reduced display these names belong to opposite cherries. Indeed
if they belong to one cherry or one is the middle leaf, the other
cherry stays paired in both quartets, giving the same resolution after
identification of the two arm names.

Every quartet of the fixed reduced display including both these names
separates them, and so does each full split. The arm cut consequently
requires every retained reduced demand to be a quartet omitting one
of the arm names. A quartet omitting a clean block cannot occur at all.
It would be retained in some omission centered at that very block.
The two conflicting demands thus omit H and K, so every arm pair is
H,K. Now every quartet demand partially meets each of the three clean
blocks, by retaining it in an omission at each center. This exceeds
its capacity of two.

#### No failing pair, but R fails

Suppose first that three quartets fail together. Their combined
capacity for partial meetings is at most five, since there are at
most two columns of type B. As before, each center with an omission
retaining the triple needs two partial meetings. Thus all omissions
of one center Y belong to the triple. It contains at least two A
columns of center Y and needs four partial meetings at the other two
centers. This forces exactly two such A columns and one B column,
with all four partial meetings used away from Y.

Each further quartet forms a failing triple with two of these three.
The new triple contains at least one of those A columns, so its two
A indices must again be the two omissions centered at Y. Thus no
quartet partially meets Y. A display centered at Y cannot have degree
three by the three-arm test, since there is no failing pair. It cannot
have degree four either, since its deleted A column is a quartet
with a partial meeting and thus has only one active costly block.

Otherwise R consists of copies of a full split P with small side U,V
and two quartet types Q,S omitting respectively U and V. This follows
from the five-label argument above. In every degree-three centered
display the three-arm conflict requires Q,S and the arm pair U,V.
At degree four both costly blocks are exposed, so the retained reduced
demands must fail, and in particular Q,S both occur. Every Q column
therefore partially meets each clean block other than U, by retaining
it in some omission centered at that block. Likewise each S column
partially meets every clean block other than V.

It follows that U,V are both clean and Q,S are both of type B. They
consume all five states with two spanning states, one dedicated state
for the omitted clean block and two partial meetings. Thus neither
has a costly gap. At least four A omissions are centered at U or V.
They must have degree four, since the center cannot belong to the arm
pair. Their deleted columns have two active costly blocks, and the
costly counts total at least ten. But these four columns and the two
remaining A columns can supply at most four plus six costly gaps,
less than eleven.

#### A failing pair

Let q,r fail together. If every center has an omission retaining both,
each column partially meets all three clean blocks. Thus both are B
columns and full splits. Otherwise q,r are the two A indices of one
center Z and partially meet X,Y. This again requires full splits.

As in the four-clean-block argument, the two small sides intersect
in one name. Their cells have sizes one, one, one and two. Every
center with an omission retaining both is one of the three singleton
cells, by the conflict on four representatives with either choice
from the double cell. There is no other failing pair. Indeed a second
pair would be disjoint in indices from the first, since each pair
uses both indices of one center or the two B indices. Its two full
splits would have to be individually compatible with both q and r.
Only the split with small side the double cell can do this.

##### Two A indices

Here q,r use two spanning states, two partial clean meetings and a
single local costly block. Neither partially meets Z. In either
omission at Z only one costly leaf is possible, so the center has
degree three and one costly block is internal. The other full split
is retained and its state containing Z contains all of Z. Its opposite
state cannot connect different arms, so it fills the two-name arm
pair. This means both small sides omit Z and each includes a costly
name. The three singleton cells include X,Y. Hence after relabeling
the small sides are K,X and K,Y, with double cell Z,H.

At either Z omission a conflict on the arms cannot come from a
failing pair. Its two quartet supports must omit the two arm names,
one of which is K. The quartet s omitting K separates Z,H. Indeed
the other quartet includes K and the other small-side clean name,
which the corresponding original full split requires to be paired,
since there is no further failing pair. Thus its other pair is Z,H
and s must disagree with it. In particular s partially meets Z.

At each of X and Y choose an omission retaining q,r,s. A degree-three
center would force the arm pair Z,H by the two full splits, contrary
to s. At degree four s partially meets that center. This would make
three partial meetings for the quartet s.

##### Two B indices

The double cell is H,K. Write the small sides X,Y and X,Z. Both q,r
are vacuous on each costly marked table, since their spanning states
cover all of H and K. They have no costly gaps. The other six columns
are of type A, with two indices per center. In every centered display
of degree three the arm pair is H,K.

Every other demand includes and pairs H,K, meaning that a full split
has small side H,K and a quartet has them as one of its pairs. Indeed
a full split follows from compatibility with both q,r. A quartet
omitting H or K conflicts with one of the differing restrictions of
q,r. A quartet separating H,K would force degree four whenever it is
retained at a center. It would then partially meet both clean names
in its support, exceeding its capacity as an A column.

We give an elementary observation about a costly block L internal
with degree two in a display. Suppose no display of that omission
exposes L. For each of its two exterior sides there must be a retained
column active on L whose crossing state reaches only that side outside
L. Otherwise place a marker toward the opposite side of L. For every
active column with a crossing state this gives a valid marked path by
restriction along the path to an exterior label in that direction.
For an active column with no crossing, the marker is a singleton.
Inactive columns impose no constraint. As L is unblocked, the old
exterior sides can be joined at a fork with the resulting marked piece,
just as for a clean block of degree two. This would expose L. We call
the required columns anchors.

Consider each of the two B omissions. Neither H nor K can be exposed,
since deleting a vacuous column leaves its marked incompatibility
unchanged. No clean block can branch, since then at least three
leaves would be needed among just two other clean blocks. Expose all
clean blocks by the degree-two move. In the omission of q the retained
r pairs X,Z against H,K,Y. In the omission of r the retained q pairs
X,Y against H,K,Z. Choose a separating edge between the two spanning
states of the retained column. It lies outside the five hulls. The
three clean hulls are pendant, each meeting one spanning state, and
the H,K hulls lie entirely in the larger state. On the side containing
only one clean leaf the two costly blocks therefore form a chain from
that edge to the leaf, since there is no other leaf on that side. The
two chains end at Y and Z respectively.

On each chain the outer costly block, adjacent to the terminal clean
leaf, requires an active anchor reaching only that leaf outside the
block. It has a single spanning state, since every two-spanning
column pairs H,K. The anchor spends one state on this spanning state,
one local to its active costly block and three on the three remaining
whole blocks. It is gapless. The two anchors are distinct.

**Different outer blocks.** Say H is outer at Z and K outer at Y.
In the first anchor H is partitioned into a local block and a
nonempty portion U sharing a state with Z. In the second K similarly
has a portion V sharing a state with Y. Take a display deleting i.
The first anchor splits only H among the five i blocks, keeping the
four others in distinct states. The second splits only K. Hence
all i hulls are pairwise disjoint except possibly H,K.

If these last two hulls meet, take a path from a label of U to one
of V. It has a vertex w common to the two hulls by connectedness.
The first anchor keeps U and Z together away from the K hull, and
the second keeps V and Y together away from the H hull. Thus Z and Y
are in different components after removing w. Yet the small states
of q,r connect parts of X to Y and Z respectively while avoiding w,
since both large states include H and K. The hull of X also avoids w,
so this is impossible. Thus the display also displays i.

**The same outer block.** Suppose H is outer on both chains. The two
gapless anchors just obtained are active only on H. If all six A
omissions allow H as a leaf, then at least two A columns are active
on both H and K. Indeed K has an incompatible marked table and hence
needs at least two active columns. These two supply at most one
costly gap each. The total costly gap count is then at most eight
whereas L_H = 6 requires at least six and K requires at least three.

Otherwise some A omission does not expose H, and in the omissions of
the two gapless anchors K cannot be exposed. In these displays the
internal costly block has degree two on the H,K arm. Hence for each
of H,K there is an active anchor reaching only the other costly block.
If it has one spanning state it is gapless by the same five-state
count. With two spanning states it supplies at most two costly gaps,
or at most one if it serves both costly blocks. The two required
anchors therefore cost at least two gaps compared with an allowance
of three per column, even if supplied by one column.

Finally the inner K on the two B chains requires an anchor reaching
only a nonempty subset of X,Y on one chain and of X,Z on the other.
These anchors are distinct from all the preceding ones. They have
only one spanning state and each supplies at most one costly gap.
Indeed besides the spanning state and a local K block they must cover
H and at least one unused clean block locally. Since H has size at
least three, it takes at least one nonsingleton state. If one anchor serves
both chains it reaches only X and is gapless. These anchors thus cost
at least three further gaps from the same allowance. After the two
gapless outer anchors the remaining four A columns supply at most
twelve minus two minus three, or seven costly gaps. At least eight
are required. This completes the exclusion.

### 8. Two clean blocks and no blocked block

Keep the notation A for omissions missing a clean center and B for the
others. Write X,Y for the clean blocks. There are a ≥ 4 omissions of
type A, each having at least two of the three costly blocks in E_j.
The costly counts total at least 2a. We use the following immediate
consequences of the gap table for three costly blocks.

| Lower bound for total leaf occurrences | 8 | 9 | 10 | 12 |
| --- | ---: | ---: | ---: | ---: |
| Lower bound for total costly gaps | 11 | 12 | 12 | 14 |

For example if no count reaches six, add one to each count. For
one count at six apply the table to the other two, using at least
three even for a count of zero or one. Two counts of six already
give at least fifteen.

Weight a clean gap by one half and a costly gap by one. Each A column
has weight at most one by the local split argument, and every B column
has weight at most three. For a ≥ 5 the upper bound 24 − 2a is at most
fourteen, while twelve costly gaps and the clean labels require at
least fourteen. Equality forces clean gaps to occur only as entire
clean pairs. This contradicts the exclusive occurrences required for a clean pair. Thus
a = 4, with two indices for each center.

An A column has at least two active costly blocks. A full split in
such a column can partially meet at most one clean block, and a reduced
quartet cannot partially meet any. This follows by counting the two
spanning states and the two local costly blocks. A quartet further
requires a state for the omitted name, additional even if that name
is active since it then needs two local nonsingletons. A column with
three active costly blocks is gapless. Indeed one gap would leave
three local blocks and one spanning state meeting all five names,
forcing a local full split by the bridge argument.

Any quartet demand partially meeting one clean block can supply at
most one costly gap. The two spans, the partial meeting and the omitted
name take four states. If the omitted name is costly, covering its
three or more labels in at most two states requires a nonsingleton.
If the quartet partially meets both clean blocks there is no costly
gap at all.

#### No failing pair

Whenever a center admits a degree-three display, the three-arm test
requires two distinct B quartets partially meeting it. If both centers
do, either at least three B columns supply at most one costly gap each
or the same two B columns partially meet both centers and supply none.
In either case the four A and four B columns supply at most ten costly
gaps in total, short of eleven.

If just one center admits degree three, both A indices of the other
center have three active costly blocks and are gapless. With the two
required B quartets this again gives at most ten costly gaps. If both
centers always have degree four, all A columns are gapless and twelve
costly leaf occurrences require fourteen costly gaps, exceeding the
twelve available.

#### A failing pair

Each failing pair has one of two forms. It either consists of the two
A indices of one center, both full splits partially meeting the other
center, or consists of two B indices partially meeting both centers.
Indeed each center with an omission retaining both demands requires a
partial meeting in each column, as before.

Suppose q,r are an A pair at X. They have two spanning states, two
local costly blocks and a partial meeting at Y, so neither supplies a
costly gap. In the omission of q the center has degree three, since
only two costly leaves are possible. Two conflicting prescriptions
partially meeting X are required. If they come from a failing pair of
A indices at Y, all four A columns have no costly gaps. If they come
from a failing B pair, each supplies at most one costly gap by the two
partial meetings. Otherwise they are two quartets partially meeting X,
hence B columns with at most one costly gap each.

In the first alternative all four A columns are full splits with two
partial meetings in total per failing pair. The two failing pairs
would be compatible across pairs, since indices from different centers
cannot be a failing pair. But the only full split compatible with two
conflicting full splits is the split with small side their double cell.
Thus another pair of mutually conflicting full splits is impossible.
The other alternatives give at most two costly gaps from A columns
and eight from B, also impossible.

It remains that q,r are B indices partially meeting both clean blocks.
Each supplies at most one costly gap, since two states are spanning
and the two partial meetings take two further states. The remaining
columns supply at most ten costly gaps, so at least one of q,r has
a costly gap x. Say it is q, and x lies in the costly block L.
Then q is a full split, with no local costly block. Its spanning state
P meeting L contains all of L except x.

In at least one of the seven omissions retaining i,q the gap x cannot
join P, by the six-omission merger bound. In any corresponding display
the other spanning state must traverse the hull of L. Otherwise x can
be joined to P within that hull. It uses two incident edges and P
uses another, so L must branch. This omission is of type B, because
two i blocks cannot both branch. Its three or more leaves include a
costly one. Thus there are at least nine costly leaf occurrences in
total, requiring twelve costly gaps. Both q and r must therefore have
one costly gap each, and neither can be active on a costly block.

The omission with L branching cannot delete r, since its E set
contains a costly member. It retains the conflicting full splits q,r.
All blocks other than L have degree at most two. In L the two
spanning portions have a common label, since each misses at most one
label and |L| ≥ 3. Using that label and changing representatives in
the remaining blocks would display both conflicting splits on five
names. This final contradiction excludes two clean blocks as well.

No gapless original remains.

## D. Four blocks and one gap

The hypotheses below follow from Parts A and B and the setup. In particular joining adjacent blocks yields a three-block, one-gap character and Part B bounds the admissions.

**Local lemma.** Let each of nine characters have at most five states.
Take a character i with four nonsingleton blocks and one singleton x.
In each of the eight omissions retaining i suppose there is a display.
Count an admission of a property for an omitted index when at least
one display has that property. Different properties may use different
displays of the same omission.

Assume at most six admissions for each of the following constraints.

* A binary character on all labels but one, with two nonsingleton
  states and the remaining label free.
* The character obtained from i by merging any fixed pair of its
  nonsingleton blocks.
* The character obtained from i by assigning x to any specified block.

Suppose also that every original character has at least two
nonsingleton states and that each label is a singleton somewhere.
Then such an i is impossible.

Only the no-span or single-span argument needs either of the last two
conditions. T §2 gives the small marked-table bounds used there. The argument applies without a lower bound on n and allows
gapless characters.

A span means a state meeting two or more of the four blocks. We
first exclude two spans sharing a block. Thus any column with more
than one span is a **double**, with the two spans on disjoint pairs.
Sections 3–8 exclude doubles, and §9 handles the single-span case.
A prime or subscript on a block denotes a nonempty part of it.
Juxtaposition and addition of sets denote union. We use column
and character interchangeably.

### 1. Conventions and moves

Contract the four block hulls and take the minimal connecting tree,
ignoring x. Call a block a leaf when the other three lie in one
component off its hull. This is exactly the admission of the one-gap
binary constraint separating it from the other three. Two blocks are
adjacent when neither other hull meets the route between them.
This is equivalent to permitting their merger. Assigning x to a
block requires only that its route to that hull avoid the other
three hulls. A property is blocked for an omitted index if no display
of that omission has it.

A full split is allowed in a character if at most one state crosses
it. A split exposed twice is allowed in every character. For a binary
tree, checking this condition at every edge suffices for display.
Indeed two state hulls meeting at an internal vertex would each use
at least two of its three incident edges. We can therefore reconnect
intact branches by checking only new splits. Projecting to a path
means taking nearest points. In a binary tree, labels off the path
with one interior projection lie in its single off-path branch.

**Selected-end rule.** Name the four blocks L,H,Y,Z. Suppose one
edge isolates L and another isolates Y+Z+x.
When H cannot be made a leaf, some retained state meets just L
and H among the blocks, misses x and is partial on H. Otherwise
fork the L branch and the far branch together at the old attachment
toward the far branch in the H piece. Each former branch edge had
at most one crossing state. A conflict at the fork needs separate
states from L and from the far branch to H, which makes the former
partial. Within H only a state reaching L and missing the far branch
could need a new route, and it covers H. This proves the rule.
It also makes L adjacent to each block accessible at the near end
of the far branch.

**Markers.** At an allowed split mark each side by one leaf for
the other side, carrying the crossing state in each character or
a singleton where none crosses. The marked displays glue at the
markers. We sometimes need the same argument when the split is
allowed but not present. If all labels of one side have just one or
two projections on the other hull, its marked table displays. Put
its marker at the sole point or between the two points. A competing
hull using a newly traversed segment would span both points and
already meet the old anchor route.

Here is the corresponding obstruction with three projections.
Suppose the projection groups on one side are L,M,R in that
order on a path of the opposite hull, with a single branch off
the path at each projection. If the marked table fails, putting
the marker between M and R must fail. The obstruction has a
crossing state touching only L among these groups and a different
state spanning M,R. Indeed any rival using the open M to R segment
already contains both projections and would meet the old route
from M or R. A route from L cannot newly collide before M either,
since a state using the open L to M segment already reaches L.
Only a state spanning M,R can obstruct the extension from L. The
reverse argument gives a second end witness at R.

### 2. Shared spans

We exclude two spans of one column meeting the same block.

#### Four forced paths

Suppose c has distinct states meeting A,B and A,C respectively. Two
states meeting the same two blocks would use the same bridge, so this
labelling is general. In the seven omissions retaining i,c the B and C
hulls lie in different components off the A hull. Otherwise both states
use the same attachment to A.

Each property in the middle column below must be impossible in at
least one of those seven omissions. In any such omission the path in
the last column is forced.

| Type | Impossible property | Path |
|---|---|---|
| I | AB adjacency | B–D–A–C |
| II | AC adjacency | B–A–D–C |
| III | B leaf | D–B–A–C |
| IV | C leaf | B–A–C–D |

Indeed only D can intervene on either side of A, and only D can lie
beyond B or C. These are four distinct omissions. The two states in c
miss D, since in I and II the bridge between D and A is already used
by the state reaching B and the state reaching C respectively.

No column can have two spans sharing a block other than A. If such a
column differs from c, the six common omissions force both shared
blocks to be internal. This exhausts the leaf allowances of the other
two blocks. Deleting c would then leave only A available as a leaf.
If c itself had both shared blocks, the other two would be leaves in
all seven omissions.

Nor can another shared pair at A use different neighbors, say B,D
after interchanging B,C. An additional span from A to D in c itself
would conflict on the A–D bridge in I. For a different column,
in the six common omissions B would have to
be both a leaf and adjacent to A, since A separates B from both C,D.
Deleting that other column would then forbid both properties together,
which I and III show is impossible. Two spans on disjoint pairs would
have to be the two outer pairs on every retained path, since any other
pairing uses the middle bridge twice. Each of the two different outer
pairings occurs in at least two of I–IV. Thus every column with more
than one span uses the same shared pair as c. In particular a column
with a span meeting exactly D,B or exactly D,C has just one span.

#### Partial spans

Call a span on precisely D,B **partial** if it misses some labels of
at least one of them, allowing either placement of x. Such a column
must be deleted in every IV omission. Its span would pass through both
A and C there, so each needs at least two separate states, besides the
span and a residual on D or B. In II this column is therefore retained.
Its span passes through A, requiring two A states. Together with the
span, one residual and one C state, this accounts for all five states.
In particular it is partial at only one end and monochromatic on C.
The symmetric claims hold for a partial DC span, interchanging I with
II and III with IV.

Partial DB and DC spans cannot coexist. Otherwise every III omission
must delete the DC column and every IV omission the DB column. Thus B
and C each use six leaf admissions among the seven omissions retaining
c. When c is deleted neither can be a leaf, leaving A–B–C–D or
A–C–B–D. The DB span cannot pass through monochromatic C in the first
order, nor the DC span through monochromatic B in the second.

Interchange B,C if necessary so there is no partial DB span.

#### Two local observations

On a path Y–Z–A–W write w for the vertex of the Z hull where the edge
toward A leaves it. If Z cannot be made a leaf with Y adjacent to A,
some retained state meets a nonempty proper part of Z, reaches outside
Z, and misses the entire A side of that edge. Its only possible labels
outside Z are in Y and, if on the Z side, x.

Indeed, in the absence of such a state every state crossing from Z to
its exterior either uses the edge toward A or contains all Z. Hence in
each column at most one crosses, and its hull contains w. For the
exterior display replace Z by a marker at w carrying the crossing state
or a singleton if none crosses. For the Z display keep the marker on
the edge toward A and restrict the remaining labels to Z. A crossing
state not already using that marker contains all Z, so assigning the
marker to it creates no conflict. Joining the two marked displays at
their markers detaches Z and leaves Y adjacent to A.

Write X_B for a state consisting of x and a nonempty proper part of B.
On either path B–A–Y–Z with such a state retained, one can put x on
the BA side of the middle cut. Take the cut immediately before the Y
hull. If x were beyond it, X_B would pass through A and use the middle
cut. Its column would need a separate B residual and at least two A
states, all distinct since X_B also uses the B–A bridge. Only one state
would remain for Y,Z together. But then the entire Y hull would be
occupied by that state, blocking X_B at the cut. The same observation
holds with B,C exchanged.

#### Contradiction

Apply the first observation in III. Detaching B is impossible, and
there is no partial DB span. Thus some retained column g has X_B.
At least one of II and IV retains g. By the second observation x is on
the BA side there. Detaching the internal block on the DC end would
give AC adjacency in II or a C leaf in IV. Thus the first observation
gives a partial DC span missing x. Call its column q. It is unique,
since every such column must be deleted in III.

Only the deletion of q can be of type III, so B has six leaf
admissions among the seven omissions retaining c.
In the omission of c, B must be internal. In q the entire B hull is
monochromatic and separate from the DC span, so C,D lie in one
component off B. Therefore A is in another and AB is adjacent. At
least two omissions retaining c must consequently be of type I.

There is no state X_C consisting of x and a nonempty proper part of C.
It would be retained in at least one I omission. There it would put x
on the CA side by the second observation. The first would then force
a partial DB span, impossible.

In IV, detaching C is impossible, so the absence of X_C forces q to
be partial at C. Its states, before assigning x, are therefore D plus
part of C, the rest of C, two states on A, and all B. In I, x must
lie on the BD side of the edge leaving the D hull toward A, since
otherwise the first observation would force a partial DB span. Thus
x cannot belong to either A state of q, since the DC span already
uses that edge. It belongs neither to the span, which misses x, nor
to the residual C state, which would give X_C. Hence q has B+x.

Finally in II that B+x state cannot enter the D hull, which belongs
entirely to the DC span. Thus x lies on the BA side of the edge
entering D. The first observation forces a partial DC span at D.
The unique such column q is partial only at C, a contradiction.

### 3. Doubles with different matchings

Suppose two doubles c,d pair the four blocks in different ways.

#### The common stars

Take binary displays. Contract the four block hulls and look at their
minimal connecting tree, ignoring x. Any edge separating two pairs
must respect the matching of each retained double, since otherwise
its two spans use the same edge. Without a pair separation the tree
is a star centered at a block, as unnamed vertices have degree at most
three. Thus the six common omissions retaining c,d have only stars.
Call the other two omissions special, naming each by the double it
retains.

No five common omissions can admit stars at the same center. Indeed
the three other blocks then have five leaf admissions each. Two of
these three are leaves in the sixth common omission as well, so both
must be internal in both special omissions. These require at least two
leaves each, giving the remaining one of the three at least seven
admissions.

Select one star per common omission. Each selected center K must be
split in both doubles. The span on the other two arms passes through
its hull and avoids the span touching K. Neither double has a further
span, since two spans touching the same block would prevent it from
being a leaf in every common omission, forcing six identical centers.
Thus the two spans leave at most three residual states in each double,
each meeting at most one block. There are either two or three selected
centers.

With **three centers**, each double has one residual on each center
and covers the remaining block in full in a span. This remaining
block has six common leaf admissions and is internal in both special
omissions.

With **two centers**, the other two blocks have six leaf admissions
each. Both special trees are therefore paths with the two centers as
endpoints, each path using its retained matching for the outer pairs.
Each center occurs at least twice among the selected stars, since it
is a leaf in both special omissions. Any further column f has at most
one span. Two sharing a block would prevent it from being a leaf in
all five common omissions retaining f, and disjoint spans would have
to respect both special paths.

Write one special path K–J–P–Q, orienting it so an edge separates
K+J from P+Q+x. The other special path is K–P–J–Q. Some retained
state must meet K and a nonempty proper part of J, missing P,Q,x.
Indeed this is the selected-end rule at K–J.

No further f can supply that state. It would be f's unique span, and
P must be split since the span traverses P in the other special path.
Likewise Q must be split by a common Q-star retaining f. Together
with the span and a residual on J this requires six states. Thus the
retained double itself supplies the state. Besides residuals on both
centers, it has a residual on J, and P is wholly covered by the
opposite span. This holds in each special path.

#### Locating x

In both cases each double uses three residuals on blocks, so x
belongs to a nonsingleton state.
If x belongs to a residual on K in c, it can be merged into K in
every selected common star and in the special display retaining c.
Indeed when K is a leaf its span and its x-state must exit its hull
in different directions. When K is internal, the route from x to K
cannot pass through a leaf block, since that leaf's exit toward K
already carries a span of c. Any other internal block in the special
display is wholly covered by a span of c, by the preceding counts.
Thus this route misses all other block hulls. Seven admissions are
impossible, and likewise for d.

Consequently x belongs to a span in each double. Their block pairs
intersect in one block H. It cannot be a selected center. At such a
star let m be the median of the three leaf blocks. In each double
the opposite span passes through m. The span containing x would
place x in the arm of its own leaf block, different in the two
doubles. With three centers H is therefore the fully covered block.
With two centers the span on K,J above misses x, so the x-span
contains the fully covered internal block P. In either case H is
covered in full by both x-spans.

Write the matchings as HU,VW in c and HV,UW in d. Both U,V are
selected centers. With two centers this follows from the special
paths, and with three centers W is also selected.

#### Fixed pieces in the stars

For any selected center K let its mates in c,d be L,M respectively,
and denote the fourth block by N. In a K-star let m be the median
of L,M,N. The K labels in the c span are on the L arm off m, since
the other c span joins M,N. Similarly the K labels in the d span
are on the M arm. The residual of c on K contains these latter
labels and avoids m, so all of it lies in the M arm. Likewise the
d residual lies in the L arm. Thus the two span parts partition K.

Ignoring x, each part is a clade, and the three branches at m consist
of L with its K part, M with its K part, and N. Indeed the part on
the L arm is a residual of d avoiding the L–N route and therefore
lies in a single branch off that route. Its attachment is strictly
before the L hull, since the K hull cannot meet L. The same holds
on the M arm. In a star where K is a leaf, the same two parts are
again clades ignoring x. Each is a residual avoiding the route from
the complementary part to the exterior. Each part remains a clade
in the full tree, without x. Indeed x cannot be inserted inside
the part, since its residual hull avoids the route from x to H
in the corresponding double.

Name the parts so the spans, apart from x, are

    c     H + U₀       V₁ + W₁
    d     H + V₀       U₁ + W₂ .

If W never centers, W₁,W₂ just denote the parts met by the indicated
spans, and we use W intact throughout. We obtain the following
branch descriptions.

* At U the three arms are H+U₀+x, W+U₁, V. Indeed the c state
  containing x avoids the V–W route, forcing x onto the H arm.
  At V the arms are H+V₀+x, W+V₁, U.
* At W the groups U+W₂ and V+W₁ are clades even with x present.
  Inserting x inside either group would make its route to H cross
  the fork joining that group's two parts, occupied by the opposite
  span in d or c respectively. Thus we have four branches
  U+W₂, V+W₁, H, x, unless H+x already forms a clade.

#### Reusing a connecting tree

An edge split is allowed in a column if at most one state crosses it.
On a binary tree this test on all edges suffices for display, since
two hulls meeting at an internal vertex would share an edge. A split
seen in two different omissions is allowed in every column.
Consequently, when displays have the same partition into pendant
pieces, a connecting tree on the pieces occurring twice can replace
any of the other connecting trees. Keep the insides of the pieces
unchanged. Every new split is then allowed. When the pieces split
the center into its two parts and group each other block on one
arm, the center is determined by this connecting tree. Its hull
joins its two parts across the median of those arms.

First suppose some column f has two states crossing the split
isolating H+x. Neither double nor i does this. In the five selected
stars retaining f, H+x cannot be a clade, so H alone is a clade.
The common pieces are H, x, U₀, U₁, V₀, V₁ and either W₁,W₂ or
the single piece W. For a fixed center their connecting tree is
unique. In a U-star the only choice is whether H or x pairs with
U₀. The two f states must go separately from H and x to U₀ and
the exterior, forcing this choice. The same applies at V. In a
W-star they must go separately to the two other branches, again
forcing the pairing. Some center occurs twice among the five, so
its connecting tree can be used in all five, a contradiction.

Thus the split isolating H+x is allowed. In every common display
make H+x a clade if needed. At U or V change the pairing within
the three-piece arm, and at W pair H with x among the four branches.
The only new split isolates H+x. Now take H+x itself as one piece,
keeping the remaining pieces as above. The connecting tree is again
fixed by the center alone. Reusing a repeated one makes all six
common stars have the same center, the final contradiction.

### 4. The common matching

Take a double c with spans S on AB and T on CD. By §3 all doubles
use this matching. Call the additional states of a double residuals.
A display retaining c either exposes a matching cut separating AB
from CD, ignoring x, or is a star centered at one of the blocks.
In a matching display each pair is adjacent. In a star exactly the
pair containing the center is adjacent among AB and CD.

Write P for the full split isolating AB, and Q for the one isolating
CD. A violation of P consists of a state joining x to one of A,B
and a different state spanning the matched sides. Otherwise two
spans would cross the matching. A violation of Q has the reverse
description. These violations cannot occur in the same character.

At least one omission retaining c forces a star centered in AB,
since CD adjacency must be blocked twice. Similarly at least one
forces a center in CD. A center needs a residual state on its block,
since the opposite span traverses its hull. No five omissions can
all force the same center. The other three blocks would each have
to be forced internal at least twice in the remaining three omissions.
Thus all three would require two internal blocks, leaving no room
for the opposite forced star.

**Saturation.** When a block is a possible leaf in all six omissions
retaining c and f, we say that c,f saturate it. It is forced internal
in both remaining omissions. In particular two distinct columns
cannot each saturate the same block jointly with c.

A span on precisely one block of each matched side, say A,C, is
called a cross pair. It is partial if either block is not covered
in full. This definition allows the span to contain x. If its column
f is monochromatic on B, then c,f saturate B. An internal B in
a matching display or star retaining both would separate A and C.
Likewise a monochromatic D is saturated. Both cannot be monochromatic,
since omitting c would force both internal, traversed by the AC span.
A partial cross pair is the sole span of its column. By the five-state
count it is proper at exactly one end with a single residual there,
one unused block is split and the other monochromatic. Assume the
latter is B. Omitting c then puts A,C together off B and D in a
different component, exposing AC|BD. Thus c is the only double.
If c and another character z saturate two blocks, any partial cross
pair must itself be in z. Both possible internal positions when c
is omitted are already taken, and no saturation can be repeated.

### 5. Doubles with x in a nonsingleton state

By symmetry x belongs to a c state on the AB side. Let r and s
count the residual states on AB and CD. Both are positive and
their sum is at most three.

#### The gap in a residual

Name the x-bearing block A. When A is a leaf retaining c, its
exposed side must include x, since S and the residual would both
cross a bare A cut.

The forced star on a side with one residual produces a column z
violating the split isolating CD. If r=1, the star must be at A,
with C,D exterior and x on the AB part because its state avoids T.
The two interior groups S and the residual including x project to
two points on the C–D path. Pairing these groups would give CD
adjacency using only that split. If s=1, say T contains all D, use
the forced C star with A+x and B exterior and the two CD groups
interior. Pairing the latter again uses only the same split.

Thus z has a state X joining x to CD and another F joining AB to
CD. All matching displays retaining c,z put x on the CD side of
every matching cut. Then A cannot be a leaf so B is one. For r=1,
B cannot be a star center either, so is saturated. For s=1 the
block wholly in T is saturated instead. Indeed if internal in a
matching, the edge entering that block from AB is a matching cut.
The route from x to A would enter its hull, contrary to T. It
cannot be a star center either. In either case omitting z has an
internal block wholly in a c span, so must give a matching display.

Both forced star types therefore occur retaining c,z. In an AB
star C,D are pendant without x, so X meets just one of them and
F meets only the other. In a CD star the A+x cut prevents F from
meeting A. Rename C,D so X joins x to C and F joins B to D.

If F contains all B, then B is saturated. We have already seen this
for matchings, and at a B center X would traverse the B hull from
the A+x branch to C. If F contains all D, then D is saturated.
Indeed an internal D separates C from AB, X puts x with C off D,
and the c paths joining x to A and C to D would share that exit.

If F is partial on B, then D and one of A,C are saturated. Omitting
z retains c, so the latter must be A, since both C,D cannot be
internal. Omitting c gives B–D–A–C by monochromatic A, with x
toward C by X. The selected end B–D needs a partial D, unavailable
in z. If F is partial on D, the saturated blocks are similarly B,C.
Omitting c gives D–B–C–A with x on the CA side, since X avoids
the whole B hull. The selected end D–B needs a partial B, again
impossible.

Thus F contains both B and D in full, and their two saturations
exclude every partial cross pair. The omissions of z and c thus
have B,D internal and A,C as endpoints.
Omitting z gives A–B–D–C by c, with A+x pendant. Omitting c puts x
with C since X avoids the full B,D hulls. This gives C+x pendant.
The path cannot be A–D–B–C since the selected-end rule would require
a partial cross pair from A to D. Thus both paths are A–B–D–C.

Omitting c, the selected-end rule at A gives a column g with an AB
span missing x and partial on B. It differs from z. The A+x cut in
the omission of z forces the x-state of g to lie in A+x since its
AB span already crosses this cut. The bare A cut when c is omitted
then forces x singleton. The column g must be a double. Otherwise a
display retaining g with AB blocked needs two states on an intervening
block, a state on the fourth block, the AB span, a B residual and x.
In the double each side needs a residual, so g covers A entirely in
its AB span.

Both paths admit CD adjacency. The at least two omissions blocking
it therefore retain c,z and force an A center, since B is saturated.
At least one retains g. Its CD span cannot traverse the A hull,
a contradiction.

#### The gap in S

We first show Q is allowed. Suppose z violates Q by a state X
joining x to CD and a span F crossing the matching. We can choose
such z so some forced AB center retains it and c.

* If r=1, the forced center is the block split by S. Along the
  C–D path the only two interior groups are S and the residual,
  since each avoids T. Pairing the groups by Q gives CD adjacency
  unless a retained z violates it.
* Otherwise s=1. One of C,D is wholly covered by T. Any z violating
  Q saturates that block with c. It cannot be a center, and if
  internal in a matching, the edge entering it from AB is a
  matching cut. This puts x on the CD side by z, forcing S to
  meet that block's hull in T. Thus omitting z gives a matching,
  so every forced AB center retains it.

In this star C,D are pendant without x since S avoids T. Thus X
reaches just one exterior E and F reaches only the other exterior G.
All S projects together on the C–D path. So does the noncentral
member of AB at that same point, since its hull misses the path
and meets S. Hence F cannot reach anything in that group, as X
uses its projection. It reaches a proper part of the center, say A,
and contains all G.

The block G is saturated by c,z. If internal it separates E from
AB, X puts x with E off G, and S and T would share the exit toward
E. Since E,G cannot both be internal when z is omitted, it is B
that is monochromatic in z and saturated as well. Omitting c now
gives A–G–B–E with x toward E. The selected-end rule requires a
partial G on the A–G end. Only z could supply this, but G is wholly
covered. Thus Q is allowed.

This also excludes r=1. Now s=1, so write U=T=C₀+D with residual
V=C₁. Neither C nor D can be a leaf with x on its side, since both
S and T would cross this cut.

#### Five branches in a forced C star

Take an omission retaining c and blocking AB. Its center must be
C. The groups U,V project to distinct interior points of the A–B
path. Each projects together by disjointness from S, and a common
projection would put C off the path. If x projects outside their
closed interval, pairing the groups using Q suffices. Otherwise
the five pieces A,B,x,U,V are intact branches. In particular when
x shares the projection of U or V, that group itself is a clade,
since its c hull avoids the route from x into S.

Write their order as (U,L)–M–(R,V), with L,M,R a permutation of
A,B,x. An allowed pairing of any two of L,M,R would, together
with Q, give AB adjacency, so all three are forbidden here.
The obstruction to pairing M,R must connect R to V and M to L
by distinct states. Indeed the paths must be disjoint in the old
order, and Q prohibits the M state from reaching U as well.
Likewise pairing L,M is obstructed in the opposite direction.
Thus two distinct retained columns have the following connections,
each state confined to its indicated branches.

    z       R to V       M to L
    w       L to U       M to R

The old order and Q give the confinement, since no other branch
can be reached without using a cut already used by the other state
or violating Q.

#### If R is x

Name L=A and M=B. Then z joins x to part of C₁
and spans AB. It cannot be a double, by the residual case already
proved. If D were monochromatic in z, an internal D retaining z
would put A,B together off its hull and C,x together. This is
impossible with c, since S and T would share the exit toward C.
It also exposes P, forbidden by w. Since every omission retains
c or w, D would have seven leaf admissions. Thus z splits D and C,
leaving one state for all A+B.

No matching display retains c,z,w. Off the A+B hull, C,D are
together and the z state reaching C from x puts x in this same
component. Both w states, joining A to U and B to x, would use
its exit. In an AB star C,D instead lie in distinct components
off this hull. Again x is with C, so S and T would share its exit.
Thus all five common omissions force C stars, impossible.

#### If R is a block

Write R=B. Then z joins B to a proper part of C and x to A.
It contains all B in its spanning state and exactly one of A,D
is monochromatic. The two w states either join A to U and x to B,
or x to U and A to B.

In all five common omissions B is a leaf. Otherwise B separates
A from CD, the x–A state of z avoids all B, and the resulting
A+x cut has both w states crossing. If A is also a leaf, the
display is a C star. Indeed in a matching the x–A and B–C states
put x on the AB side. The cuts A+x and B+x are forbidden by w
and z respectively, so A,B are bare branches, and the quartet
on A,B,x,CD would have to give the different pairings of z and w.
Thus in some common display A is internal, or all five force C
stars. In particular D is the monochromatic block of z, saturated
by c,z.

In this common display with A internal, x lies off A separately
from B and the CD blocks. The B+x cut is forbidden by z. In a
matching x cannot lie with CD off A since both z states would
cross that exit. In an A star neither C+x nor D+x is possible
by c. Thus one w route from x passes through A and avoids the
other w state touching A. In particular w splits A.

Omitting c, the internal D separates the B,C component from the
A,x component, by z. Here B can be a leaf. If it were internal
and could not be detached, the selected end C–B would need a
partial B. Its column would saturate either A, already a leaf
here, or D, already saturated by c,z. Neither is possible, since
z contains all B in its span. This gives B six leaf admissions,
so omitting z forces both B,D internal, in order A–B–D–C.

If w joins A to U and x to B, its first state passes through B
when z is omitted and its second through D when c is omitted.
Thus w splits B and D as well as A. The first state cannot touch
just one of C,D, since it would be partial at both ends, as U
misses C₁. If it touches both, C is split too, requiring at least
six states, the span and residuals on A,C,D plus two B states.

If w joins x to U and A to B, its AB span passes through D when
c is omitted and through C in the original forced C star. Thus w
needs two states on each of C,D, which cannot be shared since c
is the only double. Together with the span and an A residual
this is again six. This completes the active case.

### 6. A partial cross pair saturating a split block

By §5 each remaining double has x singleton. Each matched side
needs a residual, giving the form

    c = (A₁+B) | A₂ | (C₁+D) | C₂ | x.

Call A,C the split blocks and B,D the whole blocks. In this and
the following section we assume there is a partial cross pair,
so by §4 this is the only double.

Suppose a partial cross pair in f saturates A, a block split by c.
Thus f has a span on B,J, where J,H are C,D in some order. This
span is partial on just one end. In addition to its one residual,
there are two f states on H and the whole A state. The label x
belongs to one of these five states, counting the span.

When c is omitted, A separates B,J from H. This gives the
nonmatching cut BJ|AH. Any additional partial cross pair has to
be on A,H. Indeed a partial cross pair forces its own matching
when c is omitted. Another column with a partial B,J pair would
saturate A again or saturate H, a leaf here. There is at most one
additional partial cross column g, since it would have to saturate
a second internal block in this omission.

The omission of f is a forced A star, meaning that CD adjacency
is blocked. Indeed there must be such an omission retaining c, and
A can be internal only when c or f is omitted. All omissions
blocking AB adjacency and retaining c force C stars and retain f.
In a star at either center the two groups on its side in c project
at distinct interior points of the path joining the opposite pair.
For example, at a C star these groups are U=C₁+D and V=C₂.
Each projects together since its hull avoids the AB route, and
a single projection would put C off the path.

#### A marked table

If x is outside the A state of f, all six omissions retaining c,f
expose the bare A clade. Indeed A is a leaf and x reaches a different
block while avoiding all A. This split is therefore allowed in all
columns. Mark either side by replacing the other with one label
carrying the crossing state, or a singleton if none crosses.

In the omission of c the marked complement of A displays. There
are just two components off A, since the x-state in f places x with
B,J or with H. Join the two exterior branches with the marker at a
fork. Each branch cut and the A cut carry at most one crossing state,
so distinct states cannot conflict there. Consequently the marked
table on A and one marker fails even omitting c. Otherwise gluing
would give A as a leaf. It displays omitting any one of the six
columns other than i,c,f by the bare clade argument.

Two consequences will be useful. Each of those six columns splits
A since a monochromatic A imposes no marked condition. Moreover in
the omission of f it is impossible to have both A₁ and A₂ as bare
clades. Joining them with a marker at a fork would display the
marked A table, since f itself is vacuous there.

#### Both P and Q forbidden

Choose p,q violating P,Q respectively. If either is f, all five
omissions retaining c,p,q would force C stars, since no matching is
possible and A is a leaf. Thus f violates neither, so x is in its
span. In particular the marked table argument applies.

The five omissions retaining c,p,q are stars at A or C. B and D
must each be forced internal at least twice among the omissions of
c,p,q. As A is internal omitting c, at least one of B,D is forced
internal omitting both p and q. This cannot be B. Omitting p would
give a matching display with x on the CD side by q, and a forced
internal B at the x-free A–B end. The selected-end rule requires
a state on A,B missing x and proper on B. Its column is distinct
from c,f and has just one span. In an AB-blocking omission retaining
it, two states are needed on an intervening block. These, the span,
a B residual and a state on the fourth block require five states.
Thus A is monochromatic, contradicting the marked table argument.

Hence D is forced internal omitting p and q. When q is omitted,
x is on the AB side by p. The selected-end rule at C–D and the
same state count give a column h of form

    (C+D₀) | D₁ | A′ | A″ | B,

with x on one of the last four states. It is A that splits, since
the A star omitting f retains h. If x joins D₁ or an A state,
any display retaining h with B internal exposes P or Q respectively.
Indeed B then separates C,D from A and x belongs on the indicated
side. Thus B is saturated by h and p or q, impossible since the
omission of h retains c,p,q. This leaves B+x in h.

In the A star omitting f, the B+x state of h avoids the C–D route
and puts x at the projection of A₁+B. Thus q must join one of C,D to
x and the other to a proper part of A within A₂, since the x-state
uses the first projection. This is the second partial cross pair,
so q spans H and part of A, contains all H there and joins x to J.

In a C star retaining c,p,q,f,h the state B+x in h puts x with B
off the C hull, which is wholly in the h span. So H cannot be C.
Otherwise the q state joining x to D would traverse this same
C hull, wholly in the q span. Thus H=D, J=C. When p is omitted
D is forced internal, hence separates C from AB by c. The q state
from x to C avoids all D, giving the clade C+x. Both the span and
the B+x state of h cross it, a contradiction.

#### When Q is allowed

First, x belongs to A+x in f. The only other possibilities consistent
with Q are membership in a B residual or in the span B,J. A B
residual would force B+x pendant in every C star retaining f, as
two states of f would cross a bare B cut. Pairing U,V by Q would
give AB adjacency, impossible in a forced C star.

If x belongs to the span, then in the omission of c it lies with
B,J off A. Detaching A at the x-free H end must fail, so g exists
with span on H and a proper part of A, missing x. It covers all H.
Its x-state cannot reach J by Q or A by the bare A cut in the common
omissions. Thus it reaches B. In the forced A star omitting f,
x cannot project with either A group, since pairing C,D by Q would
suffice. Therefore the g route from B to x uses the projection of
A₁+B, so the g span can meet only A₂ on the A side. It covers all
A₂ since the residual A state cannot meet both groups. A₂ is a
clade and so is the g residual A₁, which avoids the exit from B
toward x within the A₁+B branch. This contradicts the marked table
argument.

Thus f has A+x and violates P. At least one further column violates
P. In the A star omitting f, x cannot project with either A group
by Q. If x is exterior, pairing the two groups by P would suffice.
If strictly between, write the order E–A₂–x–(A₁+B)–G with E,G
the ends C,D. Pair E,G by Q and pair A₂,x. A retained obstruction
to this last split must join A₂ to E and x toward A₁+B or G,
by disjointness in the old order. By Q the x-state cannot reach
G. Thus the obstruction violates P.

##### Where x projects in a forced C star

Take any forced C star retaining c. It retains f. If x projects
strictly outside the interval of U,V, pairing U,V by Q suffices.
We show that x cannot project strictly between them or with V.

**Strictly between.** Pair U,V by Q and B,x together. Some retained
column must obstruct the latter pairing. Its two disjoint routes
must join B to the nearer group and x toward A, with no further
extent by Q. Similarly an obstruction for A+x joins A to the nearer
group and x toward B. Here f already plays the first role since its
span reaches the group nearer B and its x-state reaches A. Name the
second obstruction z. Its x-state and span reach B and A respectively.

If B is wholly in the f span, B is a leaf in all five omissions
retaining c,f,z. Otherwise it would separate A from CD by c, and
A+x would lie in one component off B by f, contradicting z.

Suppose instead that the f span misses part of B. It reaches D,
since reaching just V would also be partial in C. Hence it covers
D and z joins A to a proper part of C in V. This partial cross
pair saturates B or D. The latter is impossible. Omitting c would
give C–A–D–B by f, but A and B both reach x while avoiding all D,
by f and the monochromatic D in z. Thus B is again a leaf in the
five common omissions.

Now A and B are both leaves in all five. In a matching, CD must be
a clade by f, and A,B are bare since A+x and B+x are forbidden.
The four branches A,B,CD,x would need opposite quartets from f and
z. Thus all five force C stars, impossible.

**With V.** The order has to be A–(V+x)–U–B, since f reaches from
A to x and from B to a group of C,D. The f states on C cannot
span the two projections, which are occupied by these respective
routes. There are just two states meeting C, whether J is C or D.
Thus V itself is one f state, since the f span misses V. Its hull
avoids the x route out of the V+x branch, so V is a clade.

Pair U,V by Q and pair A,x. Some retained w must obstruct this
last split. Its x-state must meet V and the other crossing state
must join A toward B or U. The opposite routing would use the
V+x exit twice. By Q the second state cannot meet U, so it joins
A to B, and the x-state reaches only a nonempty part of V.

If D is monochromatic in w, an internal D in a w display separates
AB from C,x. This exposes P, forbidden by at least two columns.
Thus D would be a leaf in seven omissions. Hence w splits D as well
as C, leaving the entire A+B state. In a matching with w, C,D and
x would be in a common component off the hull of A+B. Both indicated
states of f would then use its exit. Therefore all five omissions
retaining c,f,w must force a C star, impossible.

##### The last projection

Thus x projects with U and the order is A–(U+x)–V–B. Any retained
violation of P must join A to x and B to V, since its two routes
must use distinct exterior branches and the route to x already uses
the U+x branch. This is a partial cross pair on B,C, so it can
only be f. In particular J=C, H=D. There must be just one other
violation p of P and the only forced C star retaining c is the
omission of p.

Now AB must also be blocked when c is omitted. Here A separates
B,C from D. Blocking AB requires the path D–A–C–B. Thus B,D are
leaves in all three omissions of c,f,p. Each must be forced internal
at least twice in the remaining five omissions, all retaining c,f,p.

In an omission forcing D internal, c requires a matching and f puts
x on the AB side. At the x-free C–D end the selected-end rule gives
a state missing x and partial on D. Its column k is distinct from
c,f,p. In the forced A star omitting f, its C–D route traverses A.
Thus k has exactly the five states

    (C+D₀) | D₁ | A′ | A″ | B

before placing x, which is outside the span. In the C star omitting
p, x lies in the U branch. Its k state cannot reach A or B, since
that route would meet the entire C hull at the U projection. Hence
x joins D₁. Finally take an omission forcing B internal and retaining
k among the five, possible since there are at least two choices.
Off B, C,D,x are in one component by k and A is in another. This
exposes P despite f, the last contradiction.

#### When P is allowed

It remains to suppose P allowed. In f, x belongs to the span, a J
residual, or an H state. In particular it is outside A, so the marked
table argument applies.

In all seven displays retaining c, A₂ is a clade ignoring x. At an
A leaf its hull avoids the route from A₁ to the exterior. At the
A-star the two groups U = A₁+B and A₂ each project singly to the
C–D path, since they avoid the opposite span. The points are distinct,
as A is internal, so A₂ is again a clade. By the one-gap bound write
A₂ = {a}.

The columns i,c,f are now vacuous on marked A. In c the residual a
is a singleton. Thus every other column has at least two nonsingleton
states on marked A, and **A₁ cannot be a clade when f is omitted**.
We write U for A₁+B in the remainder of this case.

Work in the omission of f. Ignoring x, the branches along the C–D
path are in order

    L – U – a – R ,

where L,R are C,D in some order. If x projects outside the closed
interval from U to a, grouping U,a by the single split P gives CD
adjacency. In each of the following cases CD adjacency must still
be impossible in this omission.

##### x projects strictly between U and a

Pair U,a by P. Either additional pairing x,L or x,R would suffice.
In the old order L–U–x–a–R, a column blocking x,R must join R
to a and x toward U or L by distinct states. Any other routing
would share an edge. By P the latter state reaches L alone.
The first is a partial cross pair, hence R=H and L=J. Its column
is g, with states a+H and x joined to a part of J.

Likewise a column p blocking x,J joins J to U and x to H. Again P
confines the second state to x and H. In the omission of c, x must
be on the B,J side off A. Otherwise both g states would use the
H exit from A. The x–H state of p uses the B,J exit, so its J–U
state cannot reach A. It therefore covers B+J, since f is the only
possible partial on that pair and was omitted in the A-star.

Now retain c,f,g,p. A matching puts x on the CD side by g. Replacing
AB by one marker m, and choosing j,h in the J and H parts of the
two x-states, gives conflicting quartets mh|xj and mj|xh. Nor can
there be a C-star. Whichever of g,p has the span covering C in full
puts x with D off the C hull by its other state. Both states of the
other column would then cross D+x.

##### x projects with a

Here a+x is a clade. First f violates Q. Otherwise x is in the B,J
span of f. When c is omitted, the edge from A to the B,J component
thus puts x on that side. Some state must join H to a proper part
of A, missing x and B,J. Otherwise fork H off at the attachment of
the B,J,x branch to A. Two states needing the fork would require
such a partial from H, and a state needing a new route from H
alone contains all A. This would make A a leaf.

The required column is g. It covers all H, and x must join a J
state since it misses the span and P is allowed. Return to the
A-star. Its span cannot contain a, as both g states would then
cross a+x. It reaches into A₁, so the residual containing a cannot
touch A₁ as well, since both would use the U exit. A singleton a
as sole residual makes g vacuous on marked A, impossible.

Thus f violates Q. Pairing U,a by P and x,R would suffice. A
retained w must block the latter pairing, with one state x+a and
the other joining R to L. Indeed x and a share a branch, and P
prevents the R state from reaching U.

If B is monochromatic in w it is a leaf in every common omission
retaining w. In a matching, f puts x on the CD side, so an internal
B would meet the route from a to x. B is also a leaf in the A-star
and when c is omitted, since on J–B–A–H the w span would pass
through B. These are seven admissions. Thus w splits B, leaving
only one state for all C+D since A also needs two states. No
matching can now retain c,f,w. The edge entering the CD hull from
AB is a matching cut, placing x on the CD side by f. The route
from a to x meets that whole CD hull in w. This forces five common
C-stars, already excluded.

##### x projects with U

Now U+x is a clade. If Q were allowed on the retained columns,
grouping C,D by one edge change would suffice. The obstruction must
join R to a and L to x. Indeed the exterior branches must connect
separately to a and U+x in their old order, and two spans in this
column are impossible. Thus again R=H, L=J, and the obstruction
is g with states a+H and x joined to part of J. Its remaining A
state is all A₁.

In fact U itself is a clade. The g residual A₁ avoids the x–J path,
so it lies in one branch off that path within U+x. As A₁ cannot
be a clade, this branch also contains B labels. It must contain
them all, or both A and B would use its exit.

Pair U,a by P and x,J. A retained w must prevent the latter pairing.
In the old order with pairs U,x and a,H and middle branch J, its
states must join x to U and J to H. Indeed to avoid the J route
the x-state must stay in U+x, and P prevents the J state reaching
a. Thus a is singleton in w. It cannot reach U, J or H, since
their exits are occupied. Marked A needs at least two more states
on A. Hence B is monochromatic in w and one state covers all CD.
Here the x-state touches either A or B, never both by uniqueness
of the span.

Omitting c, B cannot be internal as the CD span of w would pass
through it. Thus the monochromatic block of g among B,J is J.
Retain c,f,g,w in a common omission. A matching is impossible as
g violates Q, while the w state from x to U must avoid all CD.
In a C-star, if J=C then the g span a+H would pass through
monochromatic C. If H=C then the g span covers C and its other
state puts x with D off that hull. The w route from x to U would
pass through C. This excludes the last case.

### 7. Partial cross pairs saturating only whole blocks

Only A and C can be centers, and each is forced in some omission.
Here we assume separately that no partial cross pair saturates A
or C. Thus its monochromatic unused block is B or D. Omitting
that partial pair's column forces this block internal and hence
a matching display. In particular both kinds of forced star retain
every partial cross pair.

Write P,Q for the full splits isolating AB,CD respectively.
An arrow into H on a pair L,H, meaning a state missing x and
partial on H, must in any column other than c have the form

    L+H' | H'' | J' | J'' | K

with x in one of the last four states. Indeed some omission blocking
L,H retains the arrow, so an intervening block J needs two states.
The sole-span condition and five-state bound give the rest. Thus
the cut L+x is forbidden by this arrow column. This applies in
particular to arrows into B or D, since c contains all of these
blocks in its spans.

#### If one matching split is allowed

By symmetry assume Q is allowed. In a forced C star the groups
U=C₁+D and V=C₂ project to distinct interior points on the A–B
path. The projection of x belongs to their closed interval. Otherwise
grouping U,V by Q would give AB adjacency. Thus A,B are bare
branches and a route from x to either uses the C hull. In a forced
A star, x cannot project together with either A₁+B or A₂ along
the C–D path. Otherwise pairing C,D by Q gives CD adjacency.

##### A partial pair saturating B

Its column f joins A to one member E of CD. Write G for the other.
In the omission of c, B separates A,E together from G. If x joins
any A or E labels in f, it too lies with A,E off B. Detaching B
toward A,E would leave it a leaf, so the selected-end rule on
G–B requires an arrow into B. This rule also applies when the
A,E component forks, since the two cuts at B suffice. The arrow
saturates one of A,E, so E must be D. This new column has

    C+B' | B'' | A' | A'' | D

with x in one of the last four states. The forced C star retains
it. Putting x in B'' violates the bare B cut, and putting it in
an A state would traverse the entire C hull in the arrow. Putting
it in D violates Q. Thus this case is impossible.

Putting x with G also violates Q. Consequently f contains B+x.
If f covers A in its span, in the forced A star x must stay with
B off A, putting its projection with A₁+B, impossible. Thus f is
partial on A and full on E. In the forced C star x reaching B
passes through C, so E cannot be C. We have

    f = (A'+D) | A'' | (B+x) | C' | C''.

D can be a leaf in the omission of c. Otherwise the order would
be A–D–B–C, with x toward B by the whole D in the f span. The
selected A–D end would require a partial D, whose column could
saturate only B or C. The former is already saturated by c,f, and
f contains all D.

In the forced C star the state from A to D and the one from B to
x require the order from A to B to start with U then V. The x
projection cannot be strictly between them. In that event group
U,V and pair B,x. An obstruction to B+x must join B to V and x
to A, by disjointness and Q. Its span would be partial on C, so
its column would saturate A or D. The former is excluded by
hypothesis and the latter by the possible D leaf just proved.

Thus x projects with V. The B–x route separates C₁ and C₂, so
the two f states on C are exactly these two groups. V is itself
a clade since its hull avoids the x route within V+x. Group U,V
and pair B,x. This requires a column w violating B+x. Its states
join x to V and B to A. Indeed the opposite routing would share
the edge into the V+x branch, and Q prevents the B route from
reaching U.

If D is monochromatic in w, any internal D retaining w separates
A,B together from C,x together, exposing P. This is forbidden by
f. Thus D is a leaf in all six omissions retaining i,f,w and must
be internal in the omissions of f and w. Omitting f then exposes
C+x. Omitting w puts x toward AB off D, by the B+x state in f
avoiding the whole D hull. The selected C–D end requires an arrow
into D. Neither c nor f can supply it, and any other such arrow
would forbid C+x in the omission of f.

If D is split in w, then C,D each need two states and w contains
all A+B. No matching display retains c,f,w. Off the A+B hull,
C,D and x would lie together by w, so both f states would need
the same exit. Thus the five common omissions force stars, some
of each type. B and D are leaves in all five, and D can be a
leaf when c is omitted. Thus D is internal in the omissions of
f and w. Omitting f gives A–B–D–C with x toward CD off B, by
w. Omitting w gives an internal D with x toward AB, by f.
The two selected ends therefore require arrows A to B and C to D,
say in g,h respectively. They are distinct and different from
c,f,w.

Every common A star puts x with C off the A+B hull by w, exposing
C+x. Hence it must omit h, and at least four common omissions
force C stars. In one of these g is retained, so g splits C,
since the AB span traverses C. Thus g consists of A+B', B'',
two C states and D, with x assigned outside the span. The common
A star omits h and retains g. Here putting x in B'' or D would
traverse the whole A hull in g. So x joins a C state. Whenever D
is internal retaining g, A,B are together off it and C,x together,
exposing P. That is impossible when w is omitted, since f is
retained. This excludes saturation of B.

##### A partial pair saturating D

Now its column f joins C to one of A,B. If x joins either endpoint's
labels, omitting c requires an arrow into D from the remaining
block just as above. This would require a different saturation,
already excluded. Putting x in D violates Q. Thus x joins the
remaining block of AB, and in the forced C star this route passes
through C. Consequently the span is partial on C and full on the
other endpoint. The latter cannot be A, since in the forced A
star x would project with A₁+B. Thus f joins all B to a proper
part of C, and x to a proper part of A.

Omitting c, the internal D separates B,C together from A,x,
exposing A+x. B is a possible leaf there, since otherwise the
selected C–B end would need a partial B. It would saturate A or
D, and D is already saturated by c,f.

Take a forced C star. The x projection belongs to the closed
interval of the two central groups U,V. If it is strictly between,
call the group on the A side W. The order and Q force a column
w with states joining A to W and x to B, since otherwise one
could pair A,x and group U,V. In the five omissions retaining
c,f,w the argument for R=B in the active case again makes B a
leaf. If A too is a leaf, only a C star is possible, since the
two quartets conflict in a matching. Hence A is internal somewhere.
The x–B route traverses A there, as B+x is forbidden by f. Thus w
splits A. Omitting f forces B,D internal, since B can be a leaf
when c is omitted. The w state from A passes through B there, and
the x–B state passes through D when c is omitted. Thus w also
splits B,D. As in the active case the state from A cannot reach
only one of C,D since it would be partial at both ends, nor both
since six states would be needed.

It remains that x projects with one of U,V, say W, and f reaches
the other group from B. We claim there is a retained column w
joining x to CD and A to B by different states. If W is itself
a clade, pair U,V and A,x. The obstruction to A+x has to join
x to W and A to B, by the old order and Q. Here the order is
(x,W)–A–(B,other group). If W=V then V is a clade because all
of V is in the residual C state of f, avoiding the route from x.

Suppose W=U is not a clade. The D labels and the C₁ labels each
project together onto the path out of U+x from x, since f has all
D together and all C₁ in the same residual, avoiding that route.
They project separately since U is not a clade. Thus the six
pieces lie in order

    (x,E)–F–A–(V,B),      {E,F} = {D,C₁}.

Use the three-projection observation of §1 for Q. The marked CD
table displays. Otherwise its three projections E,F,V along the
exterior hull would require a crossing state from V alone and
a competing state spanning E,F. This latter state meets C,D.
The former cannot reach x as the route would use the E,F path.
Reaching A or B gives two spans sharing C, impossible. Thus the
marked AB+x table must fail, or gluing gives AB adjacency. Its
projections along the CD hull are x,A,B. The end witness at x
joins x to CD and spans A,B in another state, giving w as desired.

This w splits C in the star and splits D in the omission of c
since there D separates A from B. Hence w contains all A+B.
In the five common omissions B is a leaf. Otherwise B separates
A from CD, f puts x with A, and the A+x cut contradicts w.
Since B is also a possible leaf when c is omitted, omitting f
forces A–B–D–C with x toward CD by w. The selected A–B end needs
an arrow into B, impossible since A+x is exposed omitting c,
and neither c nor f is such an arrow.

#### If both matching splits are forbidden

By symmetry take a partial cross pair f saturating B, with a span
on A,J where J is one of C,D. Write Y for the other. Omitting f
has a matching cut since B is internal. Thus f is the sole violator
of one of P,Q. It cannot violate both, as it has just one span.
Choose a violator g of the other split. Its two relevant states
are a span across the matching and a state joining x to one block
on the side of the violated split. This follows from absence of
shared spans and uniqueness of the double.

The five omissions retaining i,c,f,g have no matching display,
so all displays are stars with center A or C. Both centers must
occur by the five-star count.

First x cannot join the residual on A or J in f. Otherwise in the
omission of c, x is with A,J off B, leaving Y–B as an x-free end.
The selected-end rule gives another partial pair, an arrow from Y
into B. It must saturate J, since A is a split center. Hence J=D,
Y=C, and the new column has span C+B'. Its omission requires a
matching by saturation of D, so it must be the sole violator of
the other matching split. Thus it is g.

In a common C star, the leaf A or D with this f residual must
include x, since both f states would cross the bare cut. If the
residual is on A, then g violates Q and joins x to D. If it is
on D, then g violates P and joins x to A or B. Either way this
route would traverse C, wholly in the other g state.

We now show that

    J=D,     the span of f is A'+D,     f splits C.

##### If f violates Q

Its x-state reaches Y. Omitting c the internal B separates A,J
from Y,x, exposing A+J and Y+x. Also the bare B split is allowed
in every column. In the six omissions retaining i,c,f, B is a
leaf and the state joining x to Y avoids its whole hull. Even
if x lies in a B leaf piece this route keeps B itself a clade.

The x-state of g reaches A or B. Its span cannot touch Y by the
cut Y+x. If the x-state reaches A the span cannot touch B by the
cut A+J. If the x-state reaches B the span cannot touch B by the
bare B cut. Hence the span joins A to J. It cannot be partial
since that would saturate either B again or Y, a leaf omitting c.
Thus g contains all A+J, and its x-state reaches B.

In a common A star x then lies with B off A by g. The x–Y route
in f traverses A, so f is partial on A and full on J. If J=C, in
a common C star the x–Y route of f would put x with D off C while
g puts x with B. Thus J=D as claimed.

##### If f violates P

Its x-state is B+x. Write W for the block of CD reached by the
x-state of g. If the span of g touches B then the cut B+x is
forbidden in a common display. Thus in the common A star the
route from B to x passes through A, so f is partial on A and full
on J. In a common C star J cannot be C for the same reason.

Suppose instead the span of g misses B. In the common A star,
x lies with W off A. Indeed if the span touches W, the W leaf
must include x, since two states of g would cross a bare W cut.
Otherwise the span joins A to the other CD block and must be
full. To see this, a partial span would saturate B again or W.
In the latter case W must be D and J=D, since C is excluded by
hypothesis and Y is a leaf in the omission of c. But the path
there would be C–B–D–A, and the A–C span of g would traverse
monochromatic D. Thus in this alternative the x–W route avoids
all A as claimed.

Consequently the B+x state in f crosses A and f is partial on A,
full on J. Moreover W is Y, since reaching J from A in f would
also cross a J+x cut. If J=C the common C star requires x with B
off C by f. Yet W=D would require x with D, either by the two
g states meeting D or by its whole A+C span. This proves J=D
in all cases.

##### The two omissions with D internal

D can be a leaf omitting c. Otherwise the order is A–D–B–C,
with x toward B since its f state reaches B or C and avoids
the whole D hull. The selected end A–D would need a partial D,
which can only saturate B or C, impossible. Since D is also a
leaf in all five common omissions, it must be internal both
omitting f and omitting g. The former order is A–B–D–C. In the
latter, D separates C from AB.

If f violates Q, omitting g puts x with C off D by f and exposes
C+x. Omitting f puts x on the AB side by g. The selected C–D
end requires an arrow into D, which forbids C+x when g is
omitted. The arrow cannot be in g as its span crosses the matching.

Thus f violates P. Omitting f puts x on the CD side by g, and
omitting g puts x toward AB off D by the B+x state of f. The
two selected ends require arrows A to B and C to D in columns
h and j respectively, distinct from one another and from c,f,g.
In particular omitting f cannot expose C+x. This rules out the
case where the g span misses B. Indeed we showed there that W=C
and either both g states reach C, or the g span contains all
A+D. Either puts x with C when D is internal and C is a leaf
on the path A–B–D–C. Hence the g span touches B and forbids B+x.

Omitting c exposes A+D. Otherwise x would join the A,D component
off B, requiring a selected arrow C to B. That would saturate A
or D, impossible since D can be a leaf here. In h the x-state
therefore cannot reach D as the AB span already crosses A+D.
Nor can it be the B residual, since a common star retaining h
would then have B+x. Hence x is in a C state of h.

If h is monochromatic on D, the internal D when g is omitted
separates A,B together from C,x together by h, exposing P against
f. So h splits D and is monochromatic on C. All common stars
retaining h must then have center A, since its AB span cannot
traverse the C hull. Choose one retaining j as well. The C+x
state of h avoids all A, putting x with C. This gives the cut
C+x forbidden by j, a contradiction.

### 8. Doubles without a partial cross pair

Every remaining cross pair is full on both blocks. Keep the form
of c from §6, allowing other doubles on the same matching.

#### At least one matching split is allowed

We show that at least one full split P isolating AB or Q isolating
CD is allowed in every column. Suppose p violates P and q violates
Q. Each has one state spanning the two matched sides and one joining
x to just the side isolated by the violated split. Indeed two spans
across the matching are impossible. So p,q are distinct.

In every omission retaining c,p,q there is no matching cut. The
double then forces a star with center A or C, since the opposite
span cannot traverse either whole block B or D. Thus both B and D
are leaves in five omissions. Each must be internal in every display
of at least two among the omissions of c,p,q.

When c is omitted they cannot both be forced internal. The only
possible path would be A–D–B–C, since the matching cut is still
forbidden. At the end free of x the inner block could be forked
off by the selected-end rule, since no partial cross pair exists.
Interchange the two sides if necessary so B is forced internal in
both the p and q omissions. Both then expose the matching cut by c,
and A is a leaf.

##### The selected arrow

Omitting p leaves q, so x is on the CD side. The x-free A–B end
requires a retained column f with a state meeting A and a proper
part of B, missing x and both C,D. This differs from p,q,c.

If f is a double, its AB span covers A. Indeed in any double with
x singleton each matched side needs a residual, since it must supply
a star center when the opposite pair is blocked. This uses all five
states. Now every omission retaining p,q,f has a star and its center
cannot be A. These five leaf admissions for A and the p and q
omissions are too many.

Otherwise f has only one span. Some AB-blocking omission retains
f, and its intervening block needs at least two states. Along with
the span, a B residual and a state on the last block, this uses
five states. In particular the span is A+B₀ and x joins either the
remaining B state B₁ or a state on C or D. Thus f forbids the full
split isolating A+x.

##### No common star

Take an omission retaining c,p,q,f. It must be a star.

First suppose it is centered at A. On the C–D path the groups
U=A₁+B and V=A₂ project at two distinct interior points, since
their hulls avoid the CD span and A is internal.

* If x joins B₁ in f, it projects with U. Indeed the route to
  B₁ avoids the whole A hull in the f span. The two states in q
  violating Q must then reach from C and D separately, one to x
  and the other to the AB side. The second cannot touch U since
  the first uses its projection. This gives a partial cross pair
  to V.
* Otherwise x is on the exterior side of the A hull with one of
  C,D, say E, since its f state avoids that hull. Write G for the
  other exterior. In p the state joining x to AB uses the exit
  from that E side. The other crossing state must reach G and
  avoid the projection used by the first. It cannot reach just
  V on the AB side, by the partial-cross-pair restriction. Thus
  it reaches U and the x-state reaches A at V.

  Now omit q. As B is internal, A is pendant without x by the
  A+x prohibition in f. The x-state in p crosses this pendant
  cut, so the other crossing state does not touch A. It therefore
  spans precisely B,G and covers both. The x-state consequently
  places A,x together off B, which separates A from CD. This gives
  the forbidden A+x cut.

It remains to consider a C center. The f span joining A and B
requires C split and D monochromatic. The groups C₁+D and C₂
project to distinct points of the A–B path. If x joins D in f,
it projects with C₁+D. The two states of p violating P would give
a partial cross pair reaching C₂, as in the first bullet above.

If x joins B₁ or one of the C states, consider any display retaining
f with D internal. All of AB are in one component off D by the f
span, and C in another. The x-state puts x with AB in the first
case and with C in the second. Thus the display exposes Q or P
respectively. It follows that D is a leaf in all six omissions
retaining f and q or f and p, respectively. It must be internal
when f is omitted. But that omission retains c,p,q and thus has
an A or C star. This is the final contradiction.

#### A common violation of the opposite split

Suppose Q, the full split isolating CD, is allowed in all columns.
Exchanging the two pairs covers the case of P allowed instead.

No omission can block both AB and CD adjacency. In such an omission
each path between one pair meets a hull of the opposite pair, so
there must be two internal blocks. The four-block path alternates
between the two pairs. Orient it with x off the first two pieces.
The first internal block can be forked off since a partial cross
pair is excluded. The first and third blocks become adjacent.

**A common violation of P.** At least one omission retaining c
forces an A star (CD blocked), and at least one forces a C star
(AB blocked). At least one of these two kinds occurs twice retaining
c, since the omission of c cannot block both pairs. Every forced
star of either kind needs a retained violation of P.

* In a forced C star write U=C₁+D and V=C₂. If x projects outside
  the closed interval of these groups, pairing U,V by Q suffices.
  If it projects strictly between, write the order L–V–x–U–R.
  Pair U,V and L,x. An obstruction to the latter would join L to
  V and x toward U or R. By Q the x-state reaches only R, giving
  a partial cross pair to V. Thus x projects with U or V, and the
  split P alone would suffice. A retained violation of P must join
  one exterior to x and the other to the group without x. Since
  a partial cross pair is impossible, this second group contains
  D. Hence the order is L–(C₂+x)–(C₁+D)–R, with L,R the blocks
  A,B in some order.
* In a forced A star, the two groups A₁+B and A₂ project separately
  on the C–D path. If x projects with either group, pairing C,D by
  Q suffices. If x projects strictly between them, pair C,D and
  pair A₂,x. In an obstruction to the latter split a state from A₂
  would go to the nearer exterior block, while the x-state goes
  toward the other A group or its exterior. The former route can
  reach only that nearer exterior, a partial cross pair. Thus x
  is exterior, with C or D. Pairing the two A groups by P would
  give CD adjacency.

Choose a forced star of the kind for which the opposite kind occurs
at least twice retaining c. Fix a retained violation z of P and
then a forced star of the opposite kind retaining both c,z. This
choice avoids any assumption about which omissions retain a
particular obstruction.

In the C star, z joins x to L and R to D, possibly also to part of
C₁. In the A star the x-state crosses the cut of the exterior block
with x. Hence the other state cannot reach that block, so x is with
C and the span meets only R,D. Thus it is the whole R+D by the
no-partial-cross-pair assumption. If R=A the route from x to B
would traverse the A hull. Consequently L=A, R=B. The B+D route
traverses A in one star and C in the other, requiring both blocks
to split in z. The five states are therefore

    z = (B + D) | (A′ + x) | A″ | C′ | C″.

In the C star no C state in z crosses the C₂+x cut, already used by
the x-state. Thus the C states are exactly C₁,C₂, and C₂ is a clade
since its hull avoids the route from x to the branch exit. Pairing
C₁+D with C₂ and pairing A with x requires a column w blocking A+x. Its
x-state must reach C₂ and its other crossing state reaches from A
toward B or C₁+D. By Q it can reach only B. There is no second span
by the exclusion of residual doubles.

**An arrow with x singleton.** We use the following consequence
twice. If a state meets precisely the two blocks of a matching pair,
misses x and is partial on the second block, then cuts isolating
the first block with and without x in two displays retaining this
column force x singleton. Indeed its span already crosses both cuts.
As above, an omission blocking adjacency of this pair and retaining
the column then forces a double by the state count. The first block
is entirely in its span since each pair needs a residual.

**D monochromatic in w.** If D is internal in a w display, then
A,B are together off its hull and C,x are together, so P is exposed.
Thus z,w saturate D. The omissions of z and w retain c with D
internal, hence are matching. Omitting z gives C+x pendant by w.
Omitting w puts x on the AB side by z, so C is pendant without x.
In the latter display D is forced internal, and the selected-end
rule gives a column g with a CD span missing x and partial on D.
It differs from z and w. Comparing the two C cuts shows that g is
a double covering all C.

Every omission blocking AB adjacency and retaining g now requires
a D center. This is impossible with w retained since its AB route
avoids the entire D hull. The omission of w is matching, leaving
only the omission of g to block AB adjacency.

**D split in w.** By the state count w then has the full A+B state.
Whenever z,w are retained, A,C,x lie in a single component off B,
since both routes from x to A and C avoid the entire B hull. If B
is internal, D is alone in the other component. One can fork B off
by absence of a partial cross pair from D. Thus B is admitted as a
leaf in all six omissions retaining z,w, and is forced internal
when z or w is omitted.

Both these omissions retain c and are therefore matching. Omitting
w gives A+x pendant by z. Omitting z puts x outside the hull of A+B
in the component toward C by w, so A is pendant without x. Here
the selected-end rule at A gives a column h with an AB span missing
x and partial on B. The two A cuts show h is a double covering A.

Every omission blocking CD adjacency and retaining h requires a B
center, impossible with c retained. Omitting c retains z,w, which
put A and C together off B, also impossible for a B center. Again
only one omission could block the pair, a contradiction.

### 9. At most one span per character

By the preceding sections, every character other than i has at most
one state meeting more than one of the four blocks. A pure clade in
this section means the indicated labels alone, excluding x. We
return to names A,H,B,D and will specify the two cuts called P,Q
locally in each case.

Call a state an arrow into H if it meets precisely H and one other
pivot block, misses x, and contains a nonempty proper part of H. A
block H is exceptional if a column has a spanning state meeting H and
a different state meeting H and x. Other blocks are ordinary.

#### If there is no arrow

Choose one binary display in each omission. Each can be chosen to
expose three leaves simultaneously. Indeed if the four contracted hulls
are on a path, the end with two x-free pieces can be forked off by
the selected-end rule. A state reaching just
the outer piece from the inner one must contain the whole inner block.
This makes the inner block a leaf, keeping both old leaves.

The capacity of 24 leaves gives equality everywhere. Each omission has
exactly three possible leaves and a unique forced internal block,
called its center. Every block centers exactly two omissions. At most
one block can be exceptional. Indeed two witnessing columns would be
distinct by uniqueness of the span. A leaf with its witness retained
must have x on its side, since its pure cut has two crossing states.
Two different leaves cannot both do so in a three-leaf display. Thus
the six common omissions would have to center one of the two blocks,
exceeding their combined capacity four.

##### A failed table for each ordinary block

For an ordinary H let M_H be the table on H and one marker representing
everything outside H. The marker takes the unique crossing state, or is
a singleton if there is none. We claim that M_H fails. Fix an omission
centered at H and take its three-leaf display.

We may put two other leaves B,C together in an x-free branch P and call
the remaining leaf R. To see this, first suppose there are two components
with other blocks off the H hull. If the component holding a pair also
holds x, the opposite single leaf and H are x-free and H can be forked
off, impossible. Thus the pair already works. Otherwise there are three
components. Root toward x and choose the two leaves B,C that meet first
on the way toward x, before the third joins. These are x-free branches
and their junction y lies in the H hull. Attach them together at y,
resolving the new vertex if needed. Every state needing the attachment
already used y. Indeed it either reaches both leaves, reaches R or x
from one of them, or reaches just H from one of them and so covers H by
absence of arrows. All old routes outside the moved branches only
shrink. This gives the claimed display.

We show that the complementary table, everything outside H with one
marker h for H, displays in this omission. If R+x is the other branch,
join P, R+x and h at a fork. All three cuts are allowed, so two distinct
states cannot require the fork. Otherwise x is in its own component off
H. Indeed if x were in the P component, H could again be forked off.
Keep P and R intact and connect their markers with h and x. The only
possible obstacles are incompatible quartet requirements on these four
tips, since all four individual cuts are allowed.

A requirement hR | Px is impossible. Its state from H to R must be
partial on H, since the route from P to x meets the H hull. This gives
an arrow. Similarly a requirement hP | Rx needs a state meeting H
partially and reaching **both** B and C, together with another state
joining R to x. Suppose a column a gives this requirement and another
column b requires hx | PR.

* If the span of b reaches only R and one block of P, it covers
  both wholly by absence of arrows. In an omission retaining both
  columns with H a leaf, H must be a pure clade by a. Replace it by
  h. Choose the R label from the x-state of a and a label of the
  indicated P block from the span of a. Together with h,x these
  give conflicting quartets.
* If the span of b reaches R,B,C, take a common omission centered
  at B or C. This exists since six common omissions cannot all
  center H or R. In its three-leaf display H is pure by a. Both
  R and the other P leaf are pure by b, since adjoining x to
  either would put two b states across that cut. Contract these
  three pure leaves to markers. The same two quartets conflict.

Thus the complementary table displays. If M_H displayed as well,
gluing would make H a leaf in a centered omission, which proves the
claim.

##### Counting small tables

For each ordinary H choose an inclusion-minimal failure of M_H, of
size s_H. The pivot is vacuous in M_H. Write p_H for the number of our
eight chosen displays in which H itself is a clade, excluding x. Every
such deleted index belongs to the failure, so s_H ≥ p_H. By the
small-table bounds on four, five and six labels (at most two, three
and five essential columns), the size of H is at least p_H, with
strict inequality when p_H ≤ 4. Here even a failure on three or fewer
labels is impossible and p_H ≤ 6.

If an original column other than i participates in r chosen failures,
it has at least r+1 nonsingleton states. Each failure requires at least
two nonsingleton states in the marked column. At least one is a
nonsingleton wholly inside its H. If there are just those r internal
states in the original, none can supply the second state for any such
H. For r = 0 use nonvacuity. An exceptional witness costs at least
r+2, since its two distinguished states are distinct from all the
ordinary internal states counted. Singleton cover requires at least
n−1 gaps in the eight other columns. Therefore

    n + Σ s_H ≤ 33 − (number of exceptional blocks).

Each three-leaf display has at least two pure leaves. If all blocks
are ordinary, Σ p_H ≥ 16 and n ≥ 1 + Σ p_H. Equality in the budget
would require Σ p_H = 16 and every p_H ≥ 5, impossible. If one block
is exceptional, it can be pure only when its witness is omitted.
Thus Σ p_H ≥ 15 on the other three and n ≥ 1 + 2 + Σ p_H. This
gives n + Σ s_H ≥ 33 against a budget of 32.

Consequently at least one arrow must exist.

#### General arrow facts

We now allow arrows. Say a pair or assignment is blocked
in an omission when no display permits it. The assignment to H is
possible in a given display precisely when the path from x to the H
hull avoids the other three hulls.

Take an arrow c from A into H. One of the two or more blocked AH
omissions retains c. A block B intervenes and needs two states,
leaving just

    A+H₁ | H₂ | B₁ | B₂ | D

with x in one of the last four states. Thus every arrow covers its
source wholly, has a fixed intermediary B and a monochromatic fourth
block D. If an x-free end of a path is Y–Z and Z is forced internal,
the selected-end rule gives an arrow from Y into Z. The
same argument works with just two components off Z, one containing Y
alone and the other containing both remaining blocks and x.

We will use the following observation for the placements of x with H₂
or B₁. In an omission retaining c in which D is internal, deleting the
D hull gives two exterior groups. They are A,H and B, with x in the
group of its c state. This follows since both nontrivial routes of c
avoid D. The two groups are clades, by their attaching edges.

Suppose a column q forbids at least one of these two cuts, by having
two crossing states. Then D is a leaf in all six omissions retaining
c,q. In every such display D itself is a clade, since x reaches a
different block in c without crossing D. Deleting c or q must force D
internal. No other column can forbid either cut, since both occur
when q is omitted.

Moreover **every one of the six other columns splits D**. The D cut
is allowed globally since it occurs in six omissions. In the omission
of q we could make D a leaf by joining the two exterior groups to a
display of M_D at a fork. Hence M_D fails there. Its pivot and c
columns are vacuous. Deletion of any of the other six indices admits
the D cut, so all six are essential in that failure. In particular
none can be monochromatic on D.

In fact **no other arrow can join B with A or H**. In the omission
of q its span would run between the two exterior groups. The arrow
would have at most two states on D, each of which projects to one
point along that route. Mark the exterior groups. The two markers
agree or one is singleton in every column, since two distinct states
crossing into D would forbid the D cut. The two-projection move of
§1 yields a display of M_D, impossible.

#### The gap with the intermediary

Suppose

    c = (A+H₁) | H₂ | (B₁+x) | B₂ | D.

Write P = B+x and Q = A+H for the two cuts above. Choose a blocked
AH omission retaining c and a blocked assignment to B retaining c.
Call their displays T and U respectively.

* In T only B can intervene. Along the AH path, B₁+x and B₂ project
  to distinct interior points. Orient the path from the end L nearer
  B₁+x to the other end R, so {L,R} = {A,H}. Its order is
  L – (B₁+x) – B₂ – R.
* In U only H can intervene between x and B, since A is contained
  in the first state and D is monochromatic. Its order is
  x – W – Z – B, where W,Z are H₁+A and H₂ in some order.

The stated orders suppress D, which projects together at one point.
Besides the two internal projection groups, the exterior branches are
the indicated blocks or x, augmented by D if it is there. In particular two
different interior projections are necessary for an intervening hull.
The omissions are distinct since otherwise both routes of c would use
the bridge between B and H.

In either order we can pair the two interiors and pair the exteriors
to realize the blocked property. If D projects outside the closed
interval of the interiors, only the interior-pair cut is new. If D
projects with an interior, only the exterior-pair cut is new. If it
projects strictly between, both are new. Here the cuts are P and Q
in T, and Q and P in U. Thus there is a unique obstructing column q
as above, retained in both displays. In particular both displays have
D a pure clade and every other column splits D.

To forbid P or Q, q has a state X joining x to one block t and a
different spanning state S. Necessarily t is A, H or D. We detail the
path consequences used below.

* If t = D, only P is forbidden and S reaches B. In T the D
  projection cannot equal either interior, so X uses the first
  projection and S can touch B only in B₂. In U the D projection
  lies in the closed interval of W,Z. Thus X uses the first
  projection there too, and S cannot meet D as it comes from B.
* If t is A or H, it must be L in T. Indeed if X runs to R it
  occupies both interior projections. When D is outside the closed
  interval, S would have to connect B to another block and cannot
  leave either interior branch. When D is in the closed interval,
  neither B nor D can be reached from L or R by a route disjoint
  from X. Thus X goes to L. It uses the exits of both the L and
  B₁+x branches. A state confined to one old branch cannot cross
  the new cut that is needed. Hence S cannot touch L or B₁, and
  must join at least two of R,B₂,D. In U, X always uses the first
  interior projection.

##### S meets B but misses D

Here S joins B to exactly one other block and is partial on B.
Indeed even when t = D, X uses the first projection in T and S
cannot reach both exteriors. The other block is covered wholly by
the arrow count. This cannot be H, since X uses
the first H projection in U. Thus S joins A to B, and t is H or D.
The H block is split in q, since X reaches or crosses its first
projection and S goes from B to A through the branch of H₁+A.
Indeed X cannot use that branch as well, so H₂ is first. Thus

    q = (A+B′) | B″ | H′ | H″ | D

with x added to an H state or to D.

First suppose t = D. In every common display B,x,D lie together
off A by the x-states of c,q. If A is ever forced internal in a
common omission, its isolated H end gives an arrow f from H to A.
If A is never forced internal there, it exhausts its six leaf
admissions. Omitting q then forces both A,D internal, giving the
path H–A–D–B with x on the B side, again requiring f. This arrow
is distinct from c,q and must have D as intermediary since it splits
D. Therefore T omits f, so U retains f. In U removing H leaves x
separate from both B and A. Since f covers all H in its span, x
can only be with D in f.

Now take a blocked assignment to D retaining f. Only A can intervene
between x and D by the form of f. It cannot do so if q is retained,
since q has D+x and all A in a different state. But when q is omitted,
c is retained and D separates A,H from B,x, again impossible.

The case t = H is included below with the spans meeting all three
of R,B,D.

##### S meets D and exactly one of R,B, with t = L

If S joins R,D only, q forbids Q alone. In T the D projection is
strictly after the first interior and no farther than the second.
Here X and S use the first and second interior projections respectively.
In U the D projection cannot equal either interior, so the routes
from x and D to L and R use different interior branches. Thus H
is split, as is B by T, exhausting the five states besides the
prescribed allocation of X and S. More explicitly there are exactly
two states on B, since q needs X, S and at least one further state
on A,H,D. If R = H then S reaches just one H group. If L = H then
X reaches just one H group. In either case that further state is
needed on H.

In T, B₂ is a clade even if D projects with it. Indeed its labels
form one q state, since no B state can cross between the two
projections. That state avoids the route from R to D inside the
joint branch. Reconnect the five pieces as P and R+D with L between
them. P is allowed. Two crossings of R+D would require one of the
following.

* A state from x to D and one from R to B. These forbid P.
  A route from R to L instead would meet the x–D route.
* A state from x to R and one from D to B₂ in their common
  branch. The latter would be an arrow from D into B, impossible
  since every column besides c,q splits D.

Thus the change gives AH adjacency.

If S joins B,D only, it is an arrow from D into B. Here q forbids
P alone. In U the D projection is strictly after the first interior
and no farther than the second. Both projections are used, by X
and S respectively, so H is split. If t = H, q has its gap with
the intermediary H and fourth block A. Column c forbids its cut
H+x. Thus both A,D have used all six leaf admissions in the common
omissions. Deleting either c or q forces the path H–A–D–B, since
in the first case A separates H from D,B and in the second D
separates B from A,H. Deleting q gives an arrow H into A, with D
as intermediary. Thus AH is adjacent in both deletions and in at
least five common omissions, impossible.

If t = A then W = H₁+A and Z = H₂. As before H₂ is a clade even
if D projects with it. In U reconnect the five pieces as Q and
B+D with x between. Q is allowed. Two crossings of B+D would
require a state from x to D and one from B to A or H, forbidding
Q's companion P in a column other than q. Or they would require
a state from x to B and one from D to H₂ in their common branch,
an impossible arrow from D. This permits the assignment to B.

##### S meets R,B, possibly D, with t = L

Here S meets just a proper part of B. If D is absent from S, the
earlier analysis gives L = H and R = A.

In all six common omissions A can be a leaf. If L = A, x and B
are together off A by c. Since X reaches A, S cannot use the same
exit to connect B with H,D. Hence H,B,D are together. If L = H,
x and B are again together off A. H cannot lie in a different
component, since X would share the exit toward B with S. Therefore
an internal A would isolate D alone. If A were forced internal the
fork would give a forbidden arrow from D into A.

Consequently A,D are both forced internal in the omissions of c and
q. The latter gives H–A–D–B with x on the B side. Its required
arrow f from H into A has intermediary D. Thus the omission of c
cannot give the same path, since AH would be adjacent in both
omissions and in at least five of the common ones. It must give
H–D–A–B.

If L = H, x is on the H side of this middle cut. Indeed X reaches
H and S uses the cut when it meets D. When it misses D that block
is monochromatic in q and X cannot cross D. Thus another arrow g
goes from B into A, contrary to the two-projection observation.

Finally if L = A, S meets H,B,D. In the omission of c it occupies
the middle cut and X reaches A. Thus x is on the A side and we get
an arrow g from H into D. In U the x component off H contains none
of A,B,D. Indeed H intervenes between x and B, the A group projects
at an H projection, and S cannot reach D in the x component since
X uses that exit. Both f,g cover H wholly and have x in a different
state reaching another block. Neither can be retained in U, which
is impossible.

This excludes the placement of x with the intermediary.

#### The gap with the target

Suppose

    c = (A+H₁) | (H₂+x) | B₁ | B₂ | D.

In every display retaining c the H hull separates A from x, as
their two c routes would otherwise use the same exit from H.
Take a blocked AH omission retaining c. Its path order is

    A – B₁ – B₂ – (H+x)

after naming the B parts in order and suppressing the group D.
As before there must be a unique retained q forbidding P = B or
Q = A+H+x. Thus D is pure in all six common omissions and the
two observations on the other six columns apply. In q let X join
x to one block and let S be the separate spanning state.

If X reaches D then only Q is forbidden. Thus D projects within
the closed interval of the B groups. X uses the second projection
and S can only join A to a proper part of B. This is an arrow into
B, so x must be in the fourth block D since the intermediary
placement is excluded. In the six common omissions H,x,D lie
together off A by the x-states of c,q. If A were forced internal
it would isolate B alone, requiring a forbidden arrow from B into
A. Thus A, like D, exhausts its leaf admissions. Omitting c now
forces H–D–A–B, since D separates A,B from H in q. The x-state of
q avoids the whole A hull, so the A,B end can be chosen x-free.
This again requires a forbidden arrow from B into A.

Otherwise X reaches B. If S misses B then Q alone is forbidden.
The D projection lies in the closed interval. X comes from the H
side and uses the second projection, so S joins A to D and the D
projection is strictly before the second. H is split since X passes
through H. B is split since S uses the first projection. Thus q
has precisely two states on each of H,B besides its A+D state.
Even if D projects with B₁, the latter is a clade, being one q
state avoiding the route from A to D. Indeed the state X can only
reach B₂ and the other B state cannot traverse its projection.

Reconnect the five branches as B and A+D with H+x between. B is
allowed. To forbid A+D, a state from x to D would require another
from A to B, which forbids Q in a different column. A state from
x to A could coexist only with a route from D to B₁ in their common
branch, an impossible arrow from D. This gives AH adjacency.

Finally suppose S meets B. Then B separates x from every other
block met by S. In particular S cannot meet H, since X uses the
H–B bridge in the blocked display. If S misses A it is an arrow
from D into B, splitting H because X passes through H, so A is
monochromatic in q.

In all six common omissions H,x are together off A by c, and B is
with them. Indeed if S touches A and B were separate, X and S
would share the exit from A toward B. If S misses A use the whole
A state just noted. Thus a forced internal A would isolate D alone,
requiring an impossible arrow from D. Hence A and D must both be
internal on deleting c or q. Omitting q gives H–A–D–B with x on
the H side. This requires an arrow from B into D. Omitting c leaves
B an endpoint with x beyond it, since B separates x from a source
in q. The arrow from B into D cannot be retained there. Its span
covers all B and its x-state reaches another block. This is the
last contradiction for the target placement.

#### The gap with the fourth block

Write (A,H;B,D) for the remaining arrow form

    c = (A+H₁) | H₂ | B₁ | B₂ | (D+x).

An exceptional block can now have only a witness whose span touches
at least three blocks. Otherwise the witness would be an arrow with
x on the target.

Take a blocked AH omission retaining c and use the order
A – B₁ – B₂ – H with D+x projected at p. Pairing interiors or exteriors
as before uses the cut B unless p equals a B projection, and
the cut A+H unless p is outside the closed interval. Whenever
the B cut is needed it is allowed on the retained columns. Otherwise
an exceptional witness at B would need a span meeting at least
three blocks. If p is exterior, its x-state uses the exit of the
exterior branch containing D,x and one of A,H. If p is strictly
interior, its x-state uses p and the D+x exit. In the first case
the span can reach only the other end from B, and in the second
it can reach neither D nor both ends together.

Thus p lies in the closed interval and some q forbids the cut A+H.
One state joins x to one exterior L. The other joins the opposite
exterior R to a proper part of B, since it cannot use p or the
nearer B projection on the route from L to x. This gives an arrow
q of form (R,B;D,L), necessarily with x on its fourth block.
Call q a successor of c.

Any two columns in these respective forms force D to be a leaf
in every common display. Otherwise D separates A,H from B by c.
Choose a label of A and one of H₁, and let y be a point of the D
hull on the q route from the representative of R to B. Column c
separates the path between the two representatives from x–y.
Column q separates the path from the L representative to x from
the path from the R representative to y. These quartet conditions
conflict, also for an internal point y. Thus the six common
omissions exhaust D's leaf admissions.

Choose one successor for each arrow and take a directed cycle.
When a cycle column c = (A,H;B,D) is omitted, both B and D are
forced internal, by the preceding and following pairs in the cycle.
Therefore the path has endpoints A and H. In particular **no other
arrow can have these two ends**, in either order. Its span would
have to cross both intervening blocks, one of which is monochromatic.

The predecessor of c is either (A,D;H,B) or (D,A;H,B). In the latter
case the path omitting c has order A–D–B–H. Indeed B separates A,D
from H by the predecessor. Its state B+x avoids the whole D hull,
so A,D can be chosen x-free. The fork requires an arrow from A
into D, contradicting the just-proved uniqueness for the predecessor.

Thus every cycle step keeps its source. Three consecutive columns
have forms

    (A,H;B,D),   (A,B;D,H),   (A,D;H,B).

Take a common omission. The three pairwise tests force D,H,B
simultaneously to be leaves. Each must be a pure clade, since the
column targeting it forbids its augmented cut with x. Pick a label
of A and project to its path to x. The three pure clades project
individually to single points. In order from A to x the first
column requires H before D, the second B before H and the third
D before B. This is impossible.

Every placement of x on an arrow is excluded, completing the
contradiction.

This excludes the remaining one-gap originals. Every original has at least two gaps.

## E. The binary two-gap exclusion

This part uses the tree moves of T and N, the five-label bound of T §7 and, at the end, N §4 on an auxiliary split with nine admissions.

**Claim.** Let F be an incompatible family of nine complete characters such that deleting any one gives a display. Every character has at most five states, of which at least two are singletons. Suppose every full binary split and every binary split with one gap, with both blocks nonsingleton, is admitted in at most six omissions. Then no original character is a binary split with two gaps.

As usual a display has distinct pendant leaves for the labels and vertex-disjoint state hulls within each column. An omission is one deleted index. We count it whenever some display of the retained columns has the indicated property. We may use binary trees throughout. A clade means either side of an edge. We write sums or juxtaposition for unions of disjoint label sets.

Suppose the original column i reads

    A | B | x | y,             |A|, |B| ≥ 2.

Choose one displaying tree and a separating edge in each of the eight omissions retaining i. Write AA, AB, BA, BB for the sides of x and y respectively, with counts a,b,c,d. Minimize b+c, so a selected mixed choice admits neither AA nor BB. Each assignment of just one gap is available in at most six omissions by the one-gap hypothesis, counting even omissions for which a different placement was selected. Hence all four selected marginal counts lie between two and six. The ninth display, deleting i, will be used separately. It cannot admit i.

### 1. Tree facts

A cut is blocked if some column has two states meeting both sides. Two admitting omissions make it unblocked in all columns. For an unblocked cut, mark each side with a leaf for its exterior, bearing the unique crossing state or a new singleton if none crosses. The two marked displays glue by replacing the markers by one edge. We can also use this rule within a retained subfamily. In a marked tree an anchor is a state connecting a terminal to base labels. With terminals x,y,r, their tripod consists of the three paths from their median to those terminals. Every base label projects to an open arm, since a binary tree has no fourth branch at the median.

The **interior** of a clade H is its marked tree on H and one exterior marker. For H contained in a base side, this marked table is independent of where x,y are outside H. On contracting disjoint clades to leaves, each leaf carries its crossing state, or a singleton. A repeated identical contracted tree in two omissions works for every column on this quotient. It can be used in any other omission supplying the interiors. For one column, the quotient constraint can also be checked by restricting a display to one representative per group, choosing a label of its crossing state when present. If there is no crossing, any label works. When a group is not itself a clade, this latter check requires the claimed restricted topology for the chosen representatives.

**Merging two terminals.** For an unblocked change of placement moving one gap, only the losing side must merge that gap with its marker. The receiving side expands its old marker to a cherry. In each column of the losing side the terminals agree or one is singleton, by the target cut. The merged leaf keeps the active state or becomes singleton. These rules also apply when only the retained columns allow the two placements.

Project all other labels onto the terminal path by nearest point. Labels at one point form one off-path clade. With at most two points the merger works by inserting the merged leaf between them or at the sole point, as in T §1. A competing hull using the added route of an anchor from one terminal would already meet it at its old projection. More generally a competitor uses the path only by spanning distinct points, in which case it occupies the interval between its extreme projections. For a state containing both terminals, every required route on the old tree is contained in its previous hull.

With three projection groups U,V,W in order, failure on the open segment V–W needs a left-only anchor reaching U alone and a rival spanning V,W. Failure on U–V needs a right-only anchor reaching W alone and a rival spanning U,V. The rivals touch neither terminal. An anchor already reaching the nearer endpoint of a trial segment can extend safely, since a rival using that segment would meet it there. If the first anchor and rival cover the three groups then the merged requirement is sU | VW, with s the new marker. It conflicts with the other obstruction on s and suitable representatives of U,V,W. We use this observation in both directions.

For a group T and one extra label z, a T interior gives a T+z interior by marker expansion when the larger cut is unblocked. Two distinct states connecting the cherry to T would already violate the T cut. Conversely in a T+z interior we can try merging z and the marker when T is unblocked. A clade T or T+z in seven distinct omissions forces T to be singleton, whenever the complement of T+z has at least two labels. This is the one-gap cap. We will use the analogous full cap for exact clades.

**Small trees.** On at most five labels any failure has a witness of at most three columns by T §7. For a fixed binary tree with one extra leaf free to insert, three different omissions admitting an insertion guarantee one insertion satisfying every column. Indeed each column is equivalent to the quartets on pairs from two of its states. A quartet involving the extra leaf specifies an arm at the median of three old leaves. Subdivide the old edges at their midpoints and take the component in that arm after removing the median. Any two requirements occur together, hence their components intersect. Subtree Helly gives a common vertex. If it is old, every incident midpoint is also common. Quartets omitting the extra leaf already hold. This is the insertion argument of N §4.

### 2. Opposite mixed choices

Suppose b,c > 0. In a mixed tree name the exterior marker on either side after the gap it replaces, so its terminals are called x,y. If AA and BB are both unblocked, the first argument of N §4 uses only positivity of b,c. In AB, moving x to the marker on A must fail through an x anchor only on A and a second nonsingleton A state. No other state crosses A to B by BB. A separate y anchor on A would block BB, one on B would block BA, and singleton y would leave at most two B states. In the latter case a BA choice retaining this column pairs x with the marker on B, so its two-point merge gives AA. Thus every selected BA omission deletes that obstructing column. The other failed move from AB similarly forces a y anchor on B and a second nonsingleton B state, again deleted in every BA choice. The two obstructing columns must coincide, requiring four nonsingleton states, impossible.

By symmetry take AA blocked. When both mixed cuts are unblocked, the blockers of AA are exactly **B separators**, attaching x and y separately to nonempty parts of B alone. Blockers of BB are the symmetric A separators. Indeed a fixed A–B crossing cannot coexist with a separate anchor on either side without blocking a mixed cut. The case of a blocked mixed cut comes first.

#### A blocked mixed cut

Exchange x,y if needed so that BA is blocked too. Then a,c ≤ 1 and a+c ≥ 2, so a=c=1. The other marginals give b,d ≥ 1. Each blocked placement thus has a unique blocker, deleted in its chosen omission, and the blockers are distinct. Its blocker allows all other placements. Hence the AA blocker β is a B separator, and the BA blocker P has separate anchors on x in A and y in B.

If AB is unblocked, at least two omissions cannot put y on B. One retains P, so it is AA and cannot give AB. Likewise one retaining P is BB and cannot give AB by counting x on A. In the AA marked A tree with marker r, P pairs y,r and joins x to A. Thus the open x arm of the x,y,r tripod is occupied by A. Adding x does not increase the number of A projections on y–r. At least three are needed to prevent the move to AB. Each A state of P avoids y–r and projects singly, so P has at least three A states. The BB tree similarly forces three B states, impossible.

Therefore AB is also blocked, by Q anchoring y in A and x in B. Now b=1 and d=5. In BB, the B attachments of P,Q lie on different open arms of the terminal tripod, so each has at least two B states.

In either mixed tree, at least three A projections on x–y are needed to prevent BB. They are exactly the three A states of β since β pairs the terminals there. Its other states xU and yV partition B between U,V. In AB try the two mergers among the three A groups. The x obstruction must use at least three states on A+x. Otherwise it gives the full first group against the other two, and one of the five BB omissions retains both conflicting obstructions. No other state crosses A to B by BB. If y were singleton, all B would be one state. This column would be retained in BA since it differs from P. There its B state would avoid the path from x to the marker, contrary to the two separate β anchors. Nor can y attach separately to A by BB. Thus the obstruction is P, the unique BA blocker. It has three A and two B states, with a nonsingleton A rival spanning two β groups. Its remaining A and B residuals are singletons. The reverse argument in BA gives the corresponding form for Q.

The disjoint B attachments of P,Q each miss just one B label, so |B|=2. The two singleton groups U,V are on the x and y arms respectively in BB, as required by β. In particular xU is a state of Q and yV of P. Both are clades in the five BB choices, and β gives xU also in BA and yV also in AB.

In the display deleting i the paths x–U and y–V are disjoint by β. From each path cut the first edge toward the other. Let L,M be the extra labels on the xU and yV sides respectively. They are disjoint subsets of A, each of size at least two by the six clades already obtained and the full and one-gap caps. No label of L can be in Q's y anchor, since its path to y would meet xU. Only one A label of Q is singleton, so L meets Q's nonsingleton A rival. Its entire hull stays on this side since it avoids xU. Thus L meets at least two β groups. By P so does M. No β group can meet both, as its hull avoids the two paths. Four groups would be necessary, a contradiction.

#### Both separators

Assume AB,BA unblocked and fix an A separator α and a B separator β. The six omissions retaining i,α,β are called regular and admit only mixed placements. After possibly exchanging x,y at least three regular choices are AB.

**Transfer.** We show every regular omission admits AB. It suffices to build the AB marked A side. Exchanging A,B and x,y gives the B side.

In every regular mixed display on A, β pairs x,y while α anchors them separately. Each A state of β projects singly onto x–y and no group meets both anchors. Thus β has two or three A states, at most one nonsingleton. With two, both are clades in a fixed order. Their contracted AB quartet displays all columns since it occurs in at least three choices. Attach the interiors from each regular omission.

With three, write the states T,q,t with q,t singleton. If T misses both α anchors, those attach to q,t. Also T is one state of α since α needs at least two B states by symmetry. Its hull avoids x–y by β and the two anchor paths by α, so T is a clade. After contracting T its representative is the fifth leaf on a fixed quartet. The insertion argument gives a common AB exterior. Each regular omission supplies the interior.

Otherwise T meets the anchor of one terminal e. Choose t in the anchor of the other terminal f. Then T and t project separately in that order from e. Put G = T+q. Every regular tree exposes T or G, since only q can share T's projection. A contracted G gives eG | ft. If at least two chosen regular AB trees expose G, this quartet works for all AB columns. Each regular tree exposing only T supplies a G interior by expanding its marker to a cherry on q and a new marker. G is unblocked, and distinct connections from the cherry into T would violate the existing T cut. This proves transfer in this case.

Otherwise at least two chosen AB trees expose T, so T is unblocked. Contract T in the AB table. Every chosen regular AB tree now supplies an extension of eT | ft by q. For a G clade contract G and expand to the cherry T,q, valid since only one state can cross G there. The insertion argument gives a common AB extension. Any regular tree exposing T supplies its interior.

Consider a regular BA tree exposing G instead. Use its G interior with eG | ft unless a retained column C objects to that quartet under AB marking. The objection cannot pair the terminals separately with G,t in the opposite order. Indeed the x state then misses B by AB, and the marker state misses B by BA since x already crosses BA. Thus it uses y itself, and the same objection holds in BA.

The only alternative is xy | Gt. The pair xy cannot persist in BA, so x and y are in different original states. Hence x joins B and misses A, since t and the unique G crossing are used by the other state. The gap y is singleton, as attaching to A blocks AB and attaching to B restores the pair in BA. In a chosen regular AB tree retaining C, its state through t avoids x–y, so cannot meet T. It is therefore qt. In the current G interior this becomes qr with exterior marker r. At most two states of C remain on T, and each projects singly onto q–r. As T is unblocked the two-point move merges q,r for all retained columns. This gives the T interior for the common AB extension and completes transfer.

**Exceptions.** All six regular omissions now admit AB. The marginal caps force the deletions of α and β to admit BA only. A second α′ would give six regular omissions for α′,β with a common orientation by the same transfer. The α omission forces it to be BA, while the β omission outside those six would give a seventh. Thus α and likewise β are unique.

Deleting α leaves BB unblocked. Its BA tree needs three A projections, or moving y gives BB. Thus β has three A states, all clades there. If one T is nonsingleton, all six regular trees expose T or T+q for a fixed q as above. This seventh exposure violates the one-gap cap. Hence |A| = 3, and deleting β similarly gives |B| = 3. On A, α fixes a quartet on the terminals and one label from each anchor. The insertion argument gives a common marked AB display. On B use β. Their join displays the entire family, a contradiction.

#### Opposite mixed choices with only AA blocked

It remains to treat the case where AB, BA, BB are unblocked. Fix a B separator β blocking AA as in T §7. Let b′,c′ count selected AB, BA retaining β. We have a ≤ 1 and b,c ≥ 2−a. Any AA choice deletes β, so b′,c′ are both positive and b′+c′+d ≥ 7.

Name each mixed marker after the removed gap. In every selected mixed tree retaining β the A side has at least three projections on x–y, else BB is possible. Here β pairs x,y, so each A state projects once. Its two B anchors leave only three slots. Thus the three A groups are exactly the three A states of β, and the remaining states are xU,yV with B = U+V. On the B side all U projections precede all V projections from x to y, by disjointness of those anchors.

Take AB retaining β and write X,Y,Z for its A groups from x to y. The first obstruction P to merging on A joins x to X in part or in full, missing B and y, with a rival meeting Y,Z. A separate attachment of y to A would block BB, one to B would block BA, and a further A–B crossing would block BA. Hence y is singleton and P has at most two B states. If it has two, its other states are exactly xX, YZ and y. In the marked table on A for BB, with marker s, this gives sX | YZ. The reverse obstruction gives the conflicting quartet sZ | XY on suitable representatives. Every BB choice must delete one of the two columns, so d ≤ 2. A BA retaining β gives the analogous y-anchor Q with x singleton.

If d > 2, both P and Q must therefore have B as one state. Every BA retaining β must delete P, since on B its paired terminals would force one projection of B, contrary to β. Likewise every AB retaining β deletes Q. Then b′ = c′ = 1 and d ≥ 5. Take BB retaining β,P,Q and mark A by r. The hull of B avoids x–r by P and y–r by Q, hence avoids x–y, again impossible by β. Thus d ≤ 2 and b′+c′ ≥ 5.

We now find two choices of the same mixed orientation retaining β, with the same A order and with U,V both clades. Swap x,y if necessary so b′ ≥ c′. Then b′ ≥ 3. In any of these AB choices retaining Q, the B states of Q avoid x–y and project singly. There are at most two, so β forces precisely U,V as the groups. Consequently Q has two B states, and its y anchor covers an entire A group, with the other two as one rival. Its group must be last toward y in either mixed orientation, since otherwise the anchor meets the rival. For b′ ≥ 4, at least three AB choices retain β,Q and there are only two orders of the remaining groups. For b′ = 3 we have c′ ≥ 2, so a BA retaining β,P similarly fixes the first group toward x. At least three mixed choices retain β,P,Q, with both ends fixed and U,V clades by Q in AB and P in BA. Two have the same orientation.

Relabel so the repeated orientation is AB and name the A groups by their common order. Collapsing the five clades gives the same tree with X,Y,Z,U,V along x–y. This tree displays every original after marking each collapsed group by its crossing state or a fresh singleton. Indeed each column survives in one of the two choices. Thus any omission exposing all five clades can use this AB tree, gluing back its own marked interiors by T §1.

Take any selected BA retaining β, with A order L,M,H from x to y. The y obstruction joins y to H with a rival meeting L,M. If H differed from Z, the common collapsed tree would route y to H through the Z branch point, occupied by that rival. Both states survive the marking since each connects distinct parts. Thus H = Z. The x-marker obstruction joins the marker to L with a rival meeting M,Z. Its anchor cannot meet B, since the route from B to L would again pass through the Z branch point. It therefore joins x to A alone. By BA and BB, y is singleton and at most two B states remain. In this BA tree they avoid the paired terminals on B. Thus U,V are clades by β. This BA omission also admits AB. Counting all b′+c′ mixed omissions and the d choices of BB now puts y on B in at least seven omissions, impossible.

We have proved bc=0.

### 3. Same-side placements and at most one blocker type

Since bc=0, the marginal bounds give a,d ≥ 2. Thus AA and BB are unblocked. As in T §7 the only **direct blockers** of mixed cuts are

1. x joined to A and y to B in separate states, blocking BA,
2. y joined to A and x to B in separate states, blocking AB,
3. xy as a state and a separate A–B crossing, blocking both.

Indeed a fixed crossing cannot coexist with a separate attachment of either gap to a base side by AA and BB. Without a fixed crossing the two gaps must attach separately to opposite sides.

On side A call the AA marked table **near**, with terminals x,y,r where r marks B. Call the BB table **far**, with one marker s for B+x+y. Reverse the roles on B. In the near A tripod each direct blocker has one distinguished terminal attached to A while the other two are paired separately. The distinguished terminals are x,y,r in types 1,2,3 respectively, and on B interchange x and y. In each blocker the counts of states touching A and B sum to at most five. In type 3 the crossing counts twice and the xy pair is uncounted.

First suppose at most one type occurs.

Let S_A consist of selected AA omissions not admitting BB, and define S_B symmetrically. Call these choices stable. Each set has at least two members, since at most 6−d−b−c selected AA choices admit BB, counting the B marginal covering the selected mixed orientation. Also at least 2−c AA choices admit neither AB nor BB, by counting y on B. Likewise at least 2−c BB choices admit neither AB nor AA.

If type 1 alone occurs, AB is unblocked and c ≤ 1. Choose one omission of each orientation in the last two counts retaining a fixed representative. If c = 1 the BA choice itself deletes that representative. The argument of N §4 now forces three A and three B states in it. Indeed in AA its x arm is occupied and its y,r pair makes each A state project singly on y–r. Fewer than three projections would allow AB, even counting x. Reverse on B. Type 2 is symmetric.

Only type 3 can remain. By T §7 the far marker can expand with x,y a cherry. Indeed the only possible local pairing demand on the three terminals is xy. Thus in any stable choice merging the near terminals x,y,r must fail. At least three tripod points have base labels branching off. With at most two the merger works between them since every competing base hull using the segment would already meet the anchor at its old projection.

#### Lone anchors

Suppose P joins x to a nonempty proper part of A alone with y singleton. BB excludes any other A–B crossing, leaving at most two B states. Every selected BA choice must delete P, since otherwise P pairs x with the marker on B and the two-point move gives AA. Thus c ≤ 1.

In a stable BB choice retaining P, the B labels have at most two projections on x–r. At least two occupied tripod points therefore lie on the y arm. Adding y gives no new projection, so AB is possible if unblocked on the retained table. With no direct blocker this contradicts the count 2−c above, since if c = 1 all same-side choices retain P.

With type 3 present, some j in S_B retains P and a type 3 column. Otherwise there is a unique such column C and S_B = {P,C}, identifying omissions by deleted column. Only deletion of C could allow a mixed choice, and that omission is selected BB, so b+c = 0. The a AA and d−2 flexible BB choices already admit x on A six times. Deleting C permits AB by the preceding move, a seventh.

In j a retained type 3 column pairs x,y and anchors r. Thus the r arm has exactly one occupied point, the x arm none, and every retained type 3 column needs at least three B states by projection on x–y. As in T §7, merging at the center can fail only through a lone reverse anchor Q joining y to part of B with x singleton. Indeed an anchor reaching the center is safe and a competitor obstructing the sole r-arm attachment would already meet it.

Any stable AA choice retaining Q forces three A states in each type 3 column it retains. No type 3 column can have both counts, since the crossing is counted twice and xy is uncounted. Such a choice must therefore delete every type 3 column retained in j. Hence there is just one of these, C_Y, and S_A = {Q,C_Y}. The preceding existence argument for Q forces a second type 3 column C_X retained when deleting C_Y, necessarily C_X = j. It has at least three A states, so S_B = {P,C_X}. The reverse center obstruction when deleting C_Y must be P itself. A different lone x anchor would survive deletion of P with C_X, forcing three B states in C_X.

Neither mixed choice is then possible. The four choices outside S_A and S_B admit both orientations, so each orientation is admitted six times. In BB deleting C_X write D for the labels on the open y arm and E for the sole r-arm group. These are exactly the two B states of P by projection on x–r. The center obstruction Q touches a nonempty proper part V of D. Reaching E would cover the center and covering D would leave competitors only inside E. In AA deleting C_Y write K,L for the corresponding x-arm labels and r-arm group. They are the A states of Q and P touches a nonempty proper part U of K. Counting five states gives

    A = K + ℓ,     B = D + e,
    P = xU | (A minus U) | D | e | y,
    Q = yV | (B minus V) | K | ℓ | x.

Indeed K,D and the two differences are nonsingleton, so the second singletons force E = {e}, L = {ℓ}. The crossing of C_X meets A just in ℓ, by its r anchor in AA deleting C_Y. Similarly the crossing of C_Y meets B just in e.

If C_X has two B states it has exactly three A states. The latter project separately on x–y in AA deleting C_Y. The two x-arm groups are U and K minus U, since the xU route and the route from ℓ to K minus U are disjoint. Far A fails globally, or a stable AA choice could switch to BB. It displays after deleting C_X. Thus C_X is nonvacuous there. Besides sℓ, exactly one of its other two A states is nonsingleton, since xy and the crossing already use two original blocks. Call it R and the other label q.

Five BB-admitting omissions retaining C_X expose R or R+q. Deleting C_Y and deleting i give two more, since P,Q,C_X alone force R to be a clade. Indeed the hulls of xy, yV, D and B minus V meet in sequence and cover B since V is proper in D. The crossing of C_X joins ℓ to B. Add the hull of A minus U if R = U, or of xU otherwise. This connected union spans the complement of R and avoids its hull by the respective columns. The resulting seven admissions with q free are impossible.

Hence C_X has only one B state, and symmetrically C_Y only one A state. Their crossings ℓ+B and e+A intersect and together span A+B while avoiding xy. All seven omissions retaining both expose xy | A+B, impossible. This excludes lone anchors in every orientation.

#### Joint anchors

Take a ≤ d by symmetry. The final move of T §7 now applies through the construction of the conflicting pair. Failure at r in a stable AA choice needs a joint xy anchor on A with a residual. A stable BB choice retaining it forces three B states, leaving just two on A. Reverse to obtain a joint B anchor and take a stable AA choice retaining it. These steps each need only one retained column. Its three A states force exactly three occupied points by avoiding the entire tripod. An obstructing joint A anchor has a rival spanning two points on the open r arm. Its own group must be the remaining one, closer to x–y or off that arm. Trying the open segment before those two points forces an r-only anchor at the last group with a rival spanning the first two. Thus the groups U,V,W toward r give a joint column xyU versus VW and a second column joining B to some w in W with a residual through u in U and v in V. Both residuals are pure A states by AA and BB. In **any** non-AA choice retaining both, the A marker sees at least one exterior gap and all of B. Hence it forces both su | vw and sw | uv, even in a mixed choice. There are 8−a ≥ 4 such choices before requiring retention, a contradiction.

### 4. Two different types force a common orientation

Take blockers P,Q of different types. The six omissions retaining i,P,Q are now called regular. Only AA and BB are possible there. We show that all six admit a common orientation. If the chosen orientations already agree there is nothing to prove, so suppose both occur. We will transfer the two marked sides separately.

#### Groups on one side

Work on A. Rename the near terminals p,q,t so P attaches p to a nonempty X in A and pairs q,t, while Q attaches q to Y and pairs p,t. In any regular near tree X lies on the open p arm and Y on the open q arm. Thus X,Y are disjoint, and on far A the corresponding states are sX and sY. The same reasoning on B gives at least two states of either blocker on each side. Hence each has only one or two residual states on A, and at most one nonsingleton residual in total besides its two original blocks containing the paired and distinguished terminals.

Let N be the union of Q residuals meeting X, and M the union of P residuals meeting Y. In a near tree each constituent of N projects singly on the p arm by the p–t path of Q, and each constituent of M projects singly on the q arm. Thus N,M are disjoint. Put Z=A minus N and M.

If Z is empty, each of N,M in every regular tree is either a clade or consists of two individually exposed constituent clades. This follows on the near side from the arm positions. On the far side each N constituent is in a component off the hull of sY. Its attachment is on the hull of sX since the component contains an X label. No M label can lie there, as its P state meets Y and would meet sX at the attachment. The same holds with N,M interchanged.

If Z is nonempty, each blocker needs a residual containing Z, so N,M are single constituents. The remaining residuals of P,Q are respectively

    (N minus X) + Z,      (M minus Y) + Z.

If N differs from X, the first of these is nonsingleton, so M=Y is singleton. In both orientations all of Z lies in the branch of N. In the near tree the P residual from N minus X to Z cannot exit the branch without meeting pX. In the far tree it cannot leave the component just described without meeting sX. Thus N+Z and M are fixed clades and on the near tree they lie on the respective p and q arms. The other unequal case is symmetric.

This leaves two configurations. Either two groups cover A as above, or A=X+Y+Z with Z a common residual. In the latter case P and Q on near A read

    pX | qt | Y | Z,      qY | pt | X | Z.

Z is a clade since its hull avoids both anchor routes and the two paired paths, and on far A it avoids both sX and sY. If Z is nonsingleton, X and Y are singletons. Otherwise write Z={z}. In a near tree X and Y each project singly on their own arms, so X or X+z and Y or Y+z are clades. The same holds in a far tree by avoiding sY and sX respectively. The two enlargements cannot occur together.

#### Transfer for two covering groups

Write N,M for the two covering groups, including the fixed-clade case. An observation is a regular choice in the orientation to be transferred. The target omission already supplies the interiors of the clades in its chosen tree. A cut called allowed for this target has at most one crossing per retained column. A target already displaying the desired side needs no work. Among k observations one retains any specified set of fewer than k columns.

**Three near observations suffice for transfer to near A.** The branches p+N and q+M meeting t occur in every near observation. Build the first independently. If N is allowed for the target, obtain its interior from the target N clade or from the two constituent interiors by a three-leaf join with one marker. Adjoin p in the same way. The cut p+N is allowed by repetition. If N is blocked for the target, the two constituents are already target clades. Fix a retained blocker. Two near observations retain it. Each must split N into those same clades, and the two crossings prescribe the same quartet on the constituents, p and the branch marker. Indeed they must use different constituents and go separately to p and to the exterior of p+N. The repeated quartet works with the target interiors. Treat q+M identically.

**Transfer to far A.** Three far observations suffice if at most one group has two constituents. When both groups are target clades join them to s. Otherwise use the quartet on s, the two exposed constituents and the other group. Any two retained demands occur in a common observation. The induced quartet is independent of representatives since the split group is either a clade, yielding a cherry after restriction, or already exposes the two constituents. Thus no demands conflict.

When both groups have two constituents use four far observations. Here N=X, M=Y. If the target exposes all four constituents, apply the five-label bound on them and s. Any three retained columns occur together in an observation, whose restriction is again independent of representatives. If the target exposes X and Y, join them directly.

Otherwise suppose the target is near with X a clade, and V,W the two constituents of Y projecting separately on the q arm. Write X=U+u, where u is a singleton constituent. We want a quartet on s,X,V,W. If some retained column blocks U, take it with any two demands in a far observation. That observation must expose X, so the two demands agree.

If U is allowed, try merging u with the exterior marker inside X. Success supplies all four interiors. Failure requires at least three U projections. Then any target quartet demand on s,X,V,W must cross X at a label of U. Otherwise its crossing touches only u and the U states are pure, avoiding the u-to-marker route. They require at least three slots, leaving only the two states used by the quartet. The state containing the marker s after contraction must then contain all of B,x,y in the original, since no other state can reach the exterior. It occupies the entire near tripod. But the other quartet state joins two of the distinct near projection groups X,V,W, impossible. Thus choose all X representatives in U. The quartet of any common far observation is then independent of the representatives, since U is a clade or lies in the clade X containing just one extra label. Pairwise agreement again suffices.

#### Transfer with common residual Z

Three far observations suffice for far A. If the target supplies an enlargement, use its interior and the other group with s. Otherwise take the quartet on s,X,Y,Z. Any two demands occur together in a far observation, whose quartet is independent of the chosen representatives.

For near A use four near observations. If all three interiors are available in the target, contract the groups. After deleting the Z representative the tree is fixed with cherries pX,qY and fifth leaf t. Each observation inserts the Z representative on an edge, independently of group representatives. The insertion argument supplies a common tree.

The remaining target supplies G=X+z and Y, up to symmetry. Try the tree on p,q,t,G,Y with cherries pG,qY. If a retained column h objects, its crossing of G touches only z in G. Indeed without a crossing, or with one touching X, restrict a near observation retaining h to a suitable X representative and a Y representative. This gives the proposed tree. Moreover in every such observation z must lie off the p arm, or using z itself gives that same tree. Thus X is exposed at least three times and unblocked.

In the target G interior, merge z with the marker w to obtain the X interior. If this fails, at least three X projections are needed. The X states of h are pure and avoid z–w, and there are at most three since an objection uses two states besides them. Hence there are exactly three groups U,V,W from z to w. The first obstruction K joins z to U in part or in full, with a rival spanning V,W. Its anchor misses the exterior of G and the rival is confined to X because X is unblocked.

In a near observation retaining h,K the z-to-X route crosses the tripod center. Thus the two gaps and any representative of B must be in three distinct K states. Any pair together would use the center in the near marking. All three states are distinct from the two X states just found. Hence K has exactly two states on X+z and gives the full first group against the other two after merging. The second obstruction then conflicts with K on the marked X table by the three-group test. One of the four near observations retains h and both obstructions, and exposes X, impossible. This proves the merger and finishes the transfer.

#### Choosing one orientation

A side requiring four observations in a direction uses three states of each blocker on that side. The opposite side then has just two states per blocker and two fixed clades. If neither side has a four-observation case, choose the orientation selected at least three times. Otherwise on the exceptional side choose the direction requiring just three observations if it occurs at least three times, and the other direction otherwise, when it occurs at least four times. Both required marked sides now display in every regular omission and glue as claimed.

Choose names so the common orientation is AA. Its six admissions exhaust both A marginals. Thus deleting P or Q admits BB only. No third direct blocker R exists. Pair R with whichever of P,Q differs in type, say P. Their regular set includes the deletion of Q, forcing the common orientation to be BB. But deleting P would give a seventh BB.

### 5. The two exceptional omissions

Exchange x,y if needed so P has type 1. The only other blocker Q has type 2 or 3. Write J for the six originals other than i,P,Q and choose AA for their omissions.

#### The common form

In BB deleting Q the move of x to the marker r would give AB, unblocked there but unavailable. P pairs x,r and occupies the y arm, so B alone needs at least three projections on x–r. Each B state of P projects singly. In regular AA, the distinct distinguished arms of P and Q require two A states of P. Thus P has exactly two A and three B states.

Its sole A residual contains Q's A attachment. It projects singly on that attachment's arm by the y,r pair, with all other A labels on the x arm. It is a clade in the six regular choices and in far A deleting Q, hence a singleton α. Each B residual of P is a separate projection group in BB deleting Q. If either were nonsingleton, the other would be singleton, and the six regular far B trees would expose the same group with at most that singleton added. Thus

    A = X + α,      B = U + δ + ε,
    P = xX | yU | α | δ | ε.

All regular near A trees have branches xX, the distinguished terminal of Q with α, and the remaining terminal. In particular xX is a clade in six omissions.

If Q has type 2, reversing x,y gives

    Q = yα | xV | X | δ′ | ε′,     B = V + δ′ + ε′,

where X is a singleton. If Q has type 3 it contains xy and αV for some nonempty V in B.

Fix a display deleting i. Cut the first edge from the hull of xX toward the hull of yU. Its x side contains at least two of α,δ,ε since a smaller addition to xX would give a seventh admission with at most one free label. This edge lies on x–y. Consider type 3. Only xy of Q can cross this cut. If V=B, then αV containing U puts all three extra labels on the y side, impossible. Thus Q has at least two B states and at most two residuals covering X. Each nonsingleton one projects singly on the x arm by xy with at most one extra singleton in the branch. Far A deleting P gives the same alternatives by the αV crossing. This would again give seven admissions. Hence all these residuals are singleton and |X| ≤ 2.

In either case the regular near A tree has at most three resolutions inside xX. Two choices coincide, giving near A globally. Far B must therefore fail even after deleting Q, since this deletion cannot admit AA. As P and i are vacuous on far B, J alone fails there. Deleting each member works by its regular choice, so every J column is nonvacuous there. Any two of J together with Q display there. The five-label bound gives |B| ≥ 5, hence |U| ≥ 3.

#### Location of the labels in the display deleting i

In type 2, |U|=|V|=|B|−2 implies U and V intersect. At the median of x,y and a label in their intersection, X lies toward x by P and α toward y by Q. Thus the paths x–X and y–α are disjoint. The latter is on the y side of our cut, so δ,ε are on the x side. By the same six-clade count the symmetric cut from y–α puts δ′,ε′ on its side toward y. These two end pieces are disjoint since both cuts are on opposite sides of the median. In particular the two pairs are disjoint, δ,ε belong to V, and δ′,ε′ to U.

In type 3 suppose αV were on the x side. Then U lies in at most two B residuals of Q, one nonsingleton R and possibly a singleton u. The x side and x–y are connected, span all remaining labels except possibly u and avoid R. This gives R or R+u as a clade, as do the six regular far B trees by Q. Thus αV is on the y side and δ,ε on the x side. Consequently V ⊆ U. No Q residual can meet both U and {δ,ε} across the cut. Q therefore has the state δε or has δ,ε separately with V=U.

In both types the cut separates δ,ε from α and U.

#### The two failed moves

In BB deleting Q the groups along x–r are U+y at the center and δ,ε separately, since P pairs x,r and joins y to U on its open arm. Write G,H,I for their order from x. The three-group test gives K with an x-only anchor reaching G and a rival spanning H,I, and L with an r-only anchor reaching I and a rival spanning G,H. These are distinct members of J, since P pairs x,r and i has only one B block.

If G=δ, then K has singleton y by AA and absence of a further type 2. Its x,r pair in regular near A forces two A states since X and α have distinct projections on x–r. When α is on the y arm it projects at the center, still distinct from X. No other state spans A,B by AA. Therefore

    K = xδ | (B minus δ) | X | α | y.

Exchanging δ and ε as needed leaves three orders.

**δ, U+y, ε.** L joins A to ε and δ to a label of U, since joining δ just to y would block AA in the presence of that fixed crossing. This conflicts with K on the far B quartet with s,δ,ε and that U label.

**δ, ε, U+y.** L cannot touch U in its r anchor by the same far B conflict. It therefore joins y to part or all of A and pairs y,r on near B. The other gap x is singleton by BB and absence of a further type 2. Its rival spanning δ,ε is precisely δε, since reaching U would meet y–r. Any further A–B crossing would block BB.

In type 2, BB deleting P has the three B projection groups V,δ′,ε′ on y–r by the same failed-move argument with Q in place of P. The at most three B states of L avoid y–r, so must be exactly these groups. None has size two, contradicting δε.

In type 3, Q cannot have a state δε since its far sV | δε would conflict with K. Hence V=U. In L the U labels form one nonsingleton R and possibly a singleton u, since |U| ≥ 3, at most two slots remain and L needs two singletons. If u is present all A belongs to the y state. We obtain seven occurrences of one full or one-gap split.

* The four regular choices retaining K,L expose R or R+u by the connected hulls of sδ and δε avoiding R.
* In BB deleting Q, R projects singly on the y arm by the y,r pair, with only u possibly added.
* In BB deleting P, Q puts U on the r arm. By L the labels δ,ε project together on y–r. If on an open arm of that path, the route x–δ of K uses their branch attachment, so the other K state containing ε and U must stay inside that branch. All B would project to one tripod point, allowing a merger and a far B display of J. Thus δ,ε lie on the x arm, and R again projects singly with only u possibly added.
* In the display deleting i, the hulls of xδ, δε, xy, xX and the y state of L form a connected union avoiding R. Outside R they miss at most u if present, otherwise at most α. In the latter case the preceding six clades were exactly R.

Either way the same free label works throughout, contradicting the cap.

**U+y, δ, ε.** L joins A to ε and δ to some label of U as in the first order. The ε anchor misses x,y. Either gap separately attached to the bases would block AA or BB, and a separate xy pair would give a further type 3. Thus both are singleton. The δ rival crosses the cut in the display deleting i, so the ε anchor must miss α. The fifth slot is therefore a pure A state containing α, forcing the δ rival to include all U.

The x anchor of K now misses U by the far B conflict with L. It is xy alone. There is therefore no A–B crossing in K by the absence of a further type 3. Its rival is exactly δε since it cannot reach U across the center. Nonvacuity on far B requires another B block. The two required singletons must cover A, so |X|=1 and

    K = xy | δε | U | X | α,       L = Xε | δU | α | x | y.

In type 2, BB deleting P has all V on the x arm, with δ′,ε′ projecting separately away from the center on y–r. Since U contains these two labels and meets V, its hull meets x–y, contrary to K.

In type 3, Q cannot contain δε by the conflict with L, so V=U. In four regular choices retaining K,L the hulls of δε and sε expose U as a clade. Collapsing U gives the same quartet sε | δU, so two choices give a global display on the collapsed far B table. In BB deleting Q, P puts U on the y arm and K makes it project singly there. Thus U is a clade. Its interior, the same in near and far B, displays every column since Q joins all U to its marker. Gluing supplies far B globally, the final contradiction.

### 6. Consequence for a lexicographic minimum

If a smallest counterexample to seven-locality has k=9 and every original has at least two gaps, these full and one-gap caps follow from E §1 and T §1 as explained at the start of N §1. The full-split argument uses 8 < 9 and the preliminary one-gap argument uses only eight admissions. Since every original has at least four states, replacement by a three-state split strictly decreases the state count.

The claim excludes the last possible four-state originals, so every original has five states. An auxiliary binary split with two gaps and at least seven admissions could now replace each original in turn. Every test involving the replacement uses at most six original columns, all retained by some admitting omission. The replacement is therefore seven-local and has fewer states, so it displays. All nine omissions would admit the auxiliary, contradicting N §4. Thus every two-gap binary split is admitted at most six times in this minimum.

## F. The all-binary exclusion

Suppose every original has two blocks. By Parts A–E, all have three gaps. The two pair tests of N §7 still apply. Each gap placement is available in at least k − 7 = 2 omissions, so can retain any one other specified column. Also k − 2 = 7 > 6. The clique bounds of N Appendix B are 7,8,8 on seven, eight and nine taxa. Fewer than seven taxa cannot supply two blocks and three gaps. We may therefore assume n ≥ 10.

The selected-edge argument through the small-block conclusion of E §6 uses just these same two thresholds. Each column has a smaller block A of size at most three and a mate B of size at least n − 6. The rooting argument there, including moving a label in the case n = 10, uses only the pair rule and retention of one additional column with a specified assignment. Consequently all proper subfamilies can be rooted to realize the triples aa′|b for distinct a,a′ in A and b in B. The whole family cannot, so by the rooted graph criterion there is a connected witness on a subset Y using all nine colors in each spanning tree. In particular |Y| ≥ 10.

If n = 10 then Y is the entire set. Every small block is a pair since two edges of a three-vertex clique can be extended to a spanning tree with a repeated color. Thus |B| ≥ 5 at n = 10 as well as at n ≥ 11.

Delete t and take an unrooted display. Ignore
columns with only one A label remaining. Write primes for restricted
blocks. Each original B_i has size at least five, so |B_i′| ≥ 4.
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
least 2n − 12, and at n = 10 to at least ten. Deletion cannot increase
this number. Hence one restricted small block is entirely in the
opposite large block. In all cases the root regions meet pairwise,
so they have a common point by subtree Helly.

Y must be the whole taxon set since one could otherwise delete an outside
label. Now delete a leaf of a spanning tree. Each
remaining edge still has a large-block witness and the tree stays
connected, contradicting rootability after that deletion.

We are left with binary and ternary originals, with at least one ternary.

## G. Ten or fewer taxa

We use a small independent calculation in two places. Part H needs at least ten taxa at k = 9. Our final bound will also use it at k = 8.

**Claim.** On at most ten taxa, a character-minimal incompatible family with at most five states per character has at most seven characters.

This is within the range reported in PR 1478, §4. The omission display and cover method is due to greenpendulum in [PR 1280](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1280) and developed in PR 1478. We give the argument and a separate implementation, `bound10.cpp` in the appendix.

### Reducing the candidate columns

Call a state of size at least two a block. A tree displays a character
if different state hulls are vertex-disjoint. We may resolve the tree
to be binary. A binary tree displays a character if and only if every
edge is crossed by at most one block. Indeed two hulls meeting at an
internal vertex would use at least two incident edges each, sharing one
by trivalence. Equivalently, a failure always has a quartet witness,
with a path between two labels of one block meeting a path between two
labels of another.

For any target number of states r at least the current number and at
most n−2, replace a character by **all** characters obtained by splitting
off singleton labels up to exactly r states, discarding vacuous results.
The conjunction is equivalent. One direction follows by shrinking hulls.
In the other direction preserve the four labels of a failed quartet and
split off other labels until r is reached. Keeping just the two designated
pairs and making all other labels singletons would give n−2 states, so
the process cannot get stuck earlier. In particular the resulting
character keeps the failure.

Pad smaller instances to the desired number of taxa by copying a label.
Adding a sibling or pruning the copy proves equivalence for every
subfamily, preserving state counts.

To exclude eight or more columns replace each column by its exact
five-state family. Every incompatible subfamily of the expanded list
must use a representative of each original column, since omitting any
original leaves a display. Shrink to an inclusion-minimal failure.

Keep copies tagged by their original parent until this shrinking step is complete. Two identical copies cannot survive together, so the final list has distinct columns and has at least the original length.

### Verifying a fixed pivot

Order block-size profiles first by number of blocks and then by the sorted list of block sizes. Choose a pivot column of largest profile. Choose a tree T
displaying every other column and failing the pivot. Work up to
permutations of the labels, first on T and then by its stabilizer on the
pivot. The candidates are all exact five-state columns displayed by T,
subject to the profile bound in the choice of pivot.

For each binary tree displaying the pivot, form the row of candidates
it displays. Retain just distinct inclusion-maximal rows. A candidate
hits a row when it is absent. The target set of companions must hit all
rows and each companion must have a private row hit only by it. Indeed
a display after deleting that companion gives such a row. Enlarging
the row to a maximal one cannot restore the deleted companion, as that
would display the full family. Conversely every such cover supplies a
minimal obstruction, using T for the pivot deletion.

Candidates with identical incidence on maximal rows are interchangeable,
and cannot occur together. A candidate in a cover of size at least g = 7
must be present on at least g−1 rows, the other members' private rows.
The recursion chooses an unhit row and branches over candidates hitting
it, excluding earlier choices in later branches. A branch keeps the
currently unhit rows and each chosen member's private rows. Intersect the
old private sets with the rows displaying the new member. Its new private
set is the rows it hits among the previously unhit rows. Abandon the
branch on loss of any private set or when there are fewer unhit rows
than the number of further choices required. Future private rows must
be distinct and currently unhit. Stop on coverage, counting success only
at or above the desired size.

Root at the last taxon. All unordered rooted binary decompositions of the other nine labels give 2,027,025 labelled binary trees on ten taxa. Every internal
split is recorded on the side away from the outgroup. The program takes
the first remaining tree and removes all its permutation images,
checking the orbit-stabilizer count for each of the eleven shapes.

The program generates blocks in increasing bit-mask order with total
excess sum (block size − 1) equal to n−r, leaving unused labels singleton.
All pivots of one profile have the same list of displaying trees up to a
permutation, so it suffices to filter the entire tree list once per
profile. For each specific pivot, relabel that list and intersect the
candidate masks of its internal splits. To test whether a row is
dominated, it suffices to check previously retained supersets in the
posting list of any one of its members. Empty rows are handled directly.

For the cover search the following recursion runs faster than iterating through these lists. Work on the reference pivot and use the permutation to look up the mask of each split. Use a node for every permitted cluster of the nine labels, with one common node for the singleton clusters. The root cluster
contains every label except the outgroup. Disallow a cluster if
its cut has two crossing states in the pivot. For each bipartition
of the cluster, intersect a mask from each child with the mask of
the current cut. Leaf masks are universal. Keep maximal masks at
every cluster, since enlargement is preserved by all subsequent
intersections. The cut's own mask is an upper bound, so its
appearance settles the cluster. Assertions compare the number of
underlying trees to the direct count per profile and the maximal
rows to direct enumeration on the first pivot of each job.

| Taxa | Block sizes | Columns | Trees per column |
|---:|---|---:|---:|
| 10 | 2,5 | 2,520 | 225,225 |
| 10 | 3,4 | 4,200 | 96,525 |
| 10 | 2,2,4 | 9,450 | 32,175 |
| 10 | 2,3,3 | 12,600 | 19,305 |
| 10 | 2,2,2,3 | 12,600 | 6,435 |
| 10 | 2,2,2,2,2 | 945 | 2,145 |

Build with assertions enabled. The exhaustive run on ten taxa uses all 66 combinations of tree shape and pivot profile. The smaller cross-check compiles the same code for nine taxa, with 135,135 trees and 24 combinations. On nine taxa **every** set of maximal rows is compared to direct enumeration. A positive control asks for six companions on the first ten pivots per job.

| Taxa and mode | Pivot cases | Recursion nodes | Cases with covers |
|---|---:|---:|---:|
| 9, `control 0 24 10` | 240 | 334,074 | 29 |
| 9, `weak` | 3,962 | 5,268,032 | 0 |
| 10, `weak` | 39,974 | 131,876,440 | 0 |

Here `weak` asks for at least seven companions. Optional numbers after the mode specify the first job, exclusive end job and limit on the pivot count in each job. No numeric arguments are used for the full checks. The ten-taxon result implies the claim, including for smaller taxon sets by padding.

We may therefore assume n ≥ 11 for the rest of the nine-column argument.

## H. Ternary columns and conflicting endpoints

By Part F at least one original column is ternary. We show that none can occur. We collect the hypotheses here.

Use a counterexample minimal in number of columns, number of labels,
then total number of states. A display is a tree whose leaves carry
the labels and whose state hulls are pairwise vertex-disjoint within
each column. Each subfamily with at most seven columns displays.
The following inputs are needed from the previous reductions.

* The family has nine columns, at least ten labels, and every proper
  subfamily displays. Each column consists of three nonsingleton
  blocks and two singleton gaps, or two nonsingleton blocks and three
  gaps.
* No binary split with up to two free labels and at least two fixed
  labels per side is admitted by more than six distinct one-column
  omissions. Admission means existence of a display realizing the
  split. Count also the omission of the source column when applicable.
* Merging one gap with a specified block of its own column, or
  combining two gaps there, is admitted in at most six omissions
  retaining that column. Indeed the strengthened family fails with
  fewer states, so a failing subfamily already uses the changed
  column and at most six others. Every admitting omission must
  remove one of those others.

A pure cut of a ternary block isolates exactly that block. A cut
is allowed if no column has two blocks crossing it. On either side
of an allowed cut, the marked family keeps the labels on that side
and adds one marker for the other side. It takes the crossing
state in each column and a singleton when none crosses. Displays
of the two marked families glue at the markers. Within each column
the only state needing the new edge is the crossing state and the
incident paths are exactly the old marker paths.

The remaining argument first excludes conflicts between endpoint splits on the common nonsingleton labels. Part I shows that each allowed pure core then has a globally valid marked tree. Parts J and K exclude the blockers of such cuts. Part L uses a conflict on five symbols to finish. All code referred to below is in the Appendix.

**Claim.** For any two ternary columns, the partial split isolating a
block of one cannot conflict with the partial split isolating a block
of the other on their common core labels.

A ternary column has at least two endpoint blocks in each of its eight
retaining omissions. For a block H its endpoint condition is the partial
split of H against the two other blocks with this column's two gaps free.
Call an omission rigid for H if it retains the column and no display of
the omission admits that endpoint. The H hull must then meet the bridge
between the other two block hulls. In particular the other two endpoints
are available. Each H has at least two rigid omissions and the three sets
are disjoint. A flexible omission allows each endpoint, possibly on
different trees.

### Incidence and counts

For ternary columns i,j, put an edge between cores (nonsingleton blocks)
with nonempty intersection. At most one core on either side has degree
above one. Two such cores would share a neighbor, preventing its endpoint
in every common display. It has at least four endpoint omissions retaining
its column and at least three retaining the other as well. The same
observation works for a binary and a ternary column, using the separating
edge of the binary.

Suppose the endpoint conditions at i-core A and j-core D conflict on the
common core labels. They have nonempty intersections in all four cells.
Thus A,D have degree at least two, are adjacent, and there is an edge
avoiding both. By the degree restriction there are exactly four edges.
Up to renaming let the cores, and their four intersections, be

    i   A,B,C            j   D,E,F
    P = AD    Q = AE     R = BD    S = CF.

Here AD means intersection. Some j-gap u lies in C since otherwise C is
contained in F and the A–B bridge inside D always misses C in the seven
common omissions. Likewise some i-gap x lies in F. Write the remaining
j-gap v in i-core h and the remaining i-gap y in j-core k, or write h=k=g
when v=y is common.

The next argument excludes the following positions, and by transposing
the two columns also the reversed positions.

    (h,k) = (A,E), (A,F), (B,E), (B,F).

This covers seven of the nine noncommon positions. In particular it
covers each of the patterns C|BC|Axy and C|ACx|By with singleton supports
A,B in the original core names. The other two noncommon positions are
(A,D) and (C,F).

Choose one binary display per omission, taking any fixed rigid C-middle
omission retaining j for the geometric argument below. Such an omission
exists since there are at least two rigid ones. Count selected displays, for each column only among omissions retaining it, on
which A is not an endpoint and those on which D is not an endpoint. Their
counts sum to at least seven by the four-cell conflict. Each count is at
most four since the other two cores of that column each have at least two
rigid omissions. In particular the following two cases suffice.

* In the first case the selected A count is four. All eight selected i
  displays have an actual middle and their multiplicities are 4,2,2.
  The B and C endpoint caps are saturated in the retaining omissions, so
  neither may be exposed in the omission of i.
* In the second case the selected A count is three and the selected D
  count is four. The j displays have the analogous 4,2,2 counts. The
  seven common displays use exactly one of A,D as an actual middle
  each. The omission of j has A as an endpoint and the omission of i
  has D as an endpoint. If a display retaining i has all three endpoints
  choose the two cuts exposing A and one other endpoint, treating the
  remaining core as a nominal middle. Thus the i counts used for selected
  cuts are 3,3,2 or 3,2,3 with A first.

These counts concern selected displays. They do not assume that
individually possible endpoints of i and j occur on the same tree.

### A double in the C-middle display

In the specified rigid C-middle display contract the A and B exteriors
to two markers. The j state D spans both cuts, so x belongs to the
middle piece. If k=F then y belongs there too. If k=E then y must be
inside the A exterior since E meets A. The middle labels are F and u.
The F hull avoids the marker path occupied by D, so the middle labels
have at most two distinct projections onto this path.

Some retained column must have two distinct active states, one at each
marker. Active means that the state also reaches the middle piece.
Here and below each state using both markers is represented at both,
including a state missing the middle labels altogether. If there were
no such double we could merge the markers, attaching the new leaf
between the projections or at the sole projection. In each column at
most one active state would need this marker. For a state using just
one old marker the necessary extension cannot hit a competitor. A
competitor confined to a single projection lies off the marker path,
and one spanning both would already meet the original state at the
nearer projection. A state using both old markers can only shrink
along the old path. Glue the two old exterior trees and the merged
middle tree at a fork. At most one state per column uses the join and
the marked trees allow those connections. This would expose C in the
rigid omission. The test uses every retained helper, even when C is
rigid in more than two omissions.

The double comes from a helper l distinct from i,j. Name its states
X meeting the A marker, Y meeting the B marker, and possibly Z.
No one of X,Y can touch both exterior pieces since then it would use
the other's marker as well. Their paths from the markers cannot both
reach F, since they would use its common projection. Therefore one
reaches u and the other F. The first cannot meet any F label.

Y meets B. First suppose X meets A. Whichever of X,Y reaches F cannot
touch S, since both X,Y would then span two i cores. It therefore uses
the gap x, after possibly interchanging x,y when both are in F.
Neither X nor Y can touch P. For Y this follows already from the
A marker. If X touched P, choose a selected A-middle display retaining
i,j,l, possible since at least three selected displays have this middle.
The gap x cannot be in the B exterior since D crosses its cut and F
meets C. Nor can it be in the C exterior. The l state reaching u crosses
that cut and the other joins x to a different exterior core or to A.
Contract the B,C exteriors. For a common label p of P and X we obtain
the quartet pB against xC from j. If X reaches x, then l requires px
against BC. If Y reaches x, then l requires pu against xB with u
represented by the C marker. Both conflict.

The other possibility is k=E and X meets the A marker only via y.
Now if Z touches P and Q, contract the outside of the A exterior to
one marker r in the chosen C-middle display. Using p in P and q in Q
from Z, the j requirements give pr against qy but l requires pq
against yr. Thus Z cannot meet both.

### Incidence check

Run `python -I -B k9inc.py` with Python 3.10 or later. The checker uses
only the standard library. It works with one symbol per occupied triple
of block identities, of any positive multiplicity, and one symbol per
taxon having any gap. All tested cuts keep each symbol intact. The
four possible double rows above give the options in `incidence` for
each of AD,AE,BD,CF and the four gap labels. The script chooses a
subset of the allowed third-column blocks at each of the four cells
and fills that column's gap count by a multiset of the four cells.
An empty cell support must get a gap. The test for size at least two
allows any all-block symbol to stand for several labels. A support of
size below ten requires at least one such symbol.

In addition to at most one spanning block, `rowok` uses three tests in
both directions on each pair of columns.

1. If a row reaches two cores in a ternary column, its third core
   cannot be wholly in another row. The bridge of the two cores
   lies in the spanning row, making the third an endpoint in seven
   common omissions.
2. If a gap of the row column belongs to a block meeting row H and
   every other row is contained in one block different from that one,
   the gap can join H in all seven common omissions. Its path to H
   avoids every other row.
3. If a row meets every block of the other column, it uses each of
   that column's chosen cuts. Another row meeting a block of that
   column cannot include a gap of it. That gap would be forced into
   this same piece in each common display.

A specified gap merger is possible in at most six retaining omissions,
as is joining two given gaps into a new block. Each change strengthens
the column and reduces its state count. The changed table fails, so
by minimality a failure already uses the change and at most six other
originals. All admitting omissions must delete one of these six.

For each of the six common omissions and the three single-index
omissions of i,j,l, `capopts` chooses the required cuts by assigning gaps
to blocks. A binary has one separating edge and a ternary two endpoint
cuts. Any display supplies such choices by cutting between the hulls.
Reject crossing edges and edges exposing a core taken to be an actual
middle, as specified by the counts above. No choice may display the
omitted column. The following events have cap six and are encoded by
one bit each.

* Any chosen split with at most two individual gap symbols forgotten,
  provided both remaining sides have at least two labels. A side
  containing one symbol is counted only when it is a whole block.
* Any ternary endpoint exposed by a chosen edge, even in the omission
  of that column.
* A merger in a retaining omission when the enlarged block can be
  separated from every competitor by the chosen edges individually.

The search `witness` enumerates multisets of the six common choices
grouped by their selected i middle. At least one is C by construction
of l. Its threshold masks record events occurring at least one through
six times. In the remaining three choices no event occurring six times
may recur, a five-event cannot occur twice and a four-event cannot
occur three times. The output counts, in order, are support rows for
binary and ternary l, then survivors for the two types under each of
the two count cases above.

    AE 9 41 0 0 0 0
    AF 6 33 0 0 0 0
    BE 18 46 4 0 4 0
    BF 8 30 2 0 1 0

### A marked branch in six omissions

Here is a useful general observation. Suppose a clade K of size at least
two occurs in six omissions and there are at least six labels outside K.
Suppose some original is vacuous on its marked K branch. Then this marked
branch displays globally.

Indeed the cut is allowed, meaning that at most one block crosses in
each column. A ternary with one local block inside K, one wholly outside
and one crossing is impossible. In at least five of the six displays
the column is retained. The inside and outside blocks are both endpoints
there, since their respective opposite pairs meet the other side. Each
of those two blocks still needs two rigid omissions, but only three
other retaining omissions remain.

Take a display omitting a column vacuous on the marked K branch. We
need a point where a root marker may be added. A column with no crossing
state needs no direction. Neither does one with no other active state
inside K. Otherwise its crossing block V contains every exterior label
except gaps, by the exclusion just proved. For each local block U of
the column require the root in the component outside its hull containing
the V hull. These connected regions meet pairwise if the V blocks
intersect. Two disjoint V blocks require six exterior labels exactly
and two binary columns with three complementary exterior gaps each.
Both cover K completely. Each V block then touches the other local
block. The two local blocks cannot intersect. Otherwise there are three
occupied cells and an exterior label in one V that is a gap of the other
column can join the other V in some common display. Indeed for a binary
each gap can join either side in at least two retaining omissions since
the other side has cap six. This would fill the fourth cell. Thus on K
the two columns give complementary bipartitions with the roles reversed.
Their regions meet on the open bridge of the two disjoint local hulls.
Subdivide edges once and apply the Helly property of tree subtrees.
A common point supplies the root. Restriction to K and the new marker
gives all marked requirements and the omitted column was vacuous.

### Closing the survivors

For every surviving support `check_shape` checks a single clade K in
all common choices. It is B of i if the row BDY occurs and E of j
otherwise. Here BDY indicates a label in those three blocks. The core
column is vacuous on its own marked branch. Every symbol outside K
is an individual label and there are six or seven of them. The
preceding observation gives the marked K table globally. Thus the
marked exterior must fail globally, or gluing the marked branches
would display the family.

In particular the six displays must give six distinct marked exterior
trees. For if two omissions supply the same marked tree it displays
the exterior marked columns of every index. The check restricts the
selected edges to this exterior, including its marker. It finds at
most three possible lists of four different nontrivial splits.
With six exterior labels and the marker each list determines the
binary tree. With seven exterior labels and the marker it leaves
just one unresolved degree-four vertex. No listed split separates x
and y and none pairs them as a cherry. Thus x and y are two of the
arms of this vertex in every list.

A list cannot supply three distinct omission trees. Those would be
the three resolutions of that vertex. Every quartet of every marked
column holds on at least two of the three, so holds on all three.
Indeed it either stays fixed or takes three different values. This
would display the marked exterior globally. Therefore each of three
lists must supply two distinct trees. In one such pair choose an
omitted column and a required quartet distinguishing the two trees.
Its four leaves are on the four arms of the unresolved vertex and so
include x,y. The column must hold on both resolutions for a different
list. If the two remaining leaves there are in different other arms,
the quartet differs between those resolutions, impossible. If in the
same arm, it can only be the quartet pairing x and y. Applying this
to the omitted column of each tree in the original pair shows that
both resolutions must pair x and y. They cannot then be distinct.
This contradiction finishes the four indicated positions and their
transposes.

### The position (C,F)

For the three remaining positions, transposition permits taking the
first count case, with four selected A-middle displays. Each selected
B- and C-middle then is rigid. Indeed their six selected endpoint
displays saturate the respective endpoint caps. Keep this orientation
when choosing a C-middle retaining j.

Call a double ordinary if it uses actual A and B labels and one of its
states meets x and no C label while the other reaches u. Here we may
interchange x,y for position (C,F) or u,v in that position. The
A-middle quartet argument above still prevents either state from
touching P. They cannot meet S on their routes to the opposite markers,
by the common F projection and the spanning restriction. In particular
all P and S labels are third-block labels or gaps of this helper.
The additional check `symmetric` considers these ordinary doubles in the
three self-transpose positions. It uses the same cut and event counts,
allowing y to be anywhere in the helper in positions (A,D) and (g,g).

In position (C,F) both x,y belong to F and hence to the middle. The
two marker pieces are A and B. Every double would be ordinary. Any state
reaching u or v from either marker spans two i cores, so the opposite
state must instead reach a gap in F without meeting C.

If there is no double, there must be three projection groups on the
marker path. They are F and the individual labels u,v. Call them U,V,W
in order from the A to the B marker. Merging the markers in the open
segment between U,V must fail. Only a state active from the B marker
and reaching just W can be obstructed, and its competitor must span U
and V. A state confined to one group has its hull off the path and a
state using both markers only shrinks. Similarly there is an A state
reaching just U and having a competitor spanning V,W. Neither competitor
can use the opposite marker since we assumed no double.

Write X,Y for the B helper's two states, respectively reaching W from
B and joining U,V. If this helper is ternary, its third block T must
touch A since A contains P and Q and Q has at least two labels. It
must be wholly in A. Otherwise A would have an active state, giving a
double, or a second state crossing the B cut. The state Y meets C
since at least one of U,V is a singleton u or v. If X meets C then
T is always an endpoint since the X–Y bridge lies in C. Thus W=F,
X reaches x or y only within W and Y is the pair u,v. All of S are
helper gaps. Hence T touches Q. The block X spans D,F of j, so T
cannot also span D,E. All of P must be helper gaps as well. The two
gaps are spent, and E=Q is wholly in T. This makes E an endpoint in
seven omissions, impossible.

Consequently the B helper is binary. All of A are gaps, so A has
size three and there are no other gaps. Thus X contains B and W in
full and Y contains U and V in full. In the A helper choose a label
from A belonging to its A state. This label can join X in some
omission retaining both helpers since a binary gap can join either
side in at least two omissions. The four intersections of the two
displayed pairs of states are then witnessed by this label and the
three groups U,V,W. This is a conflicting quartet. Thus (C,F) is
excluded.

The extra lines of output give binary and ternary helper support counts,
respectively. No support permits all nine omission selections.

    AD 6 42
    CF 6 29
    gg 9 32

### The two remaining positions

Here (h,k) is (A,D) or (g,g). Use the second checker
`k9incmove.py` alongside `k9inc.py`. The check
uses the seven positions already excluded, and no assumption about
other ternary pairs.

First fix a rigid C-middle omission retaining j, and in the common-gap
case also a rigid F-middle omission retaining i. These exist and are
different. Indeed C middle entails A exposed, so D must be middle.
The transposed statement holds for F. In each of these omissions, use
a display and cuts putting y in an exterior if possible. Here y is
the common gap in position (g,g). Complete the choice of displays and
transpose if necessary for four selected A middles. In position
(A,D) one may fix both rigid witnesses before the transposition, using
the transposed names for the free label in the F witness. Alternatively
after choosing the heavy orientation one may rechoose a rigid C display,
since in it C and D are rigid and the selected counts do not change.
In the common-gap case the check of ordinary doubles is also run in
the second count case. Thus it applies in both orientations of that
case.

#### Moving y

In the C-middle display the x label is in the middle since F cannot
also cross a cut used by D. All labels of F project together off the
A–B marker path and u has a different projection, since C must meet
that path. Write F,u for these two groups. We describe a possible
helper by its states X,Y and a possible third state. Letters in a
state description require a nonempty intersection with each indicated
group. No other group is met by that state. Write L for one of A,B,
R for the opposite marker group in this paragraph only, and U for one
of F,u with V the other. Two forms suffice.

    0   X = L,U       Y = y,V
    1   X = L,U       Y = y,R

A third block is confined to A, to B, or to the middle labels
F,u,y. In particular the names L,R here refer to actual core labels,
not any assigned gap.

If y is exterior, there are only two middle projections. We need
a double as before. A double touching actual labels of both cores
would be ordinary. Indeed its two states cannot both reach F and
only one can touch C. Thus one reaches u and the other reaches x
without touching C. For any other double the state from the y
exterior uses just y there, giving form 0 with L the other exterior.
The two states already cross the two cuts, so the third block is
confined as stated.

Suppose y is interior. Along the marker path its projection is
between those of F,u, possibly equal to one. Otherwise a cut can
place it in an exterior. We may merge a marker and y in their piece if
there is no double for this pair and there are at most two projections
onto their joining path. The proof is the same marker move as before,
treating the other marker as a label. Expand the merged leaf as an
exterior marker and y cherry and reattach the old exterior. The old exterior
connection in each column is preserved. This would move y to an
exterior.

Suppose y projects together with V, so the marker path has order
L, U, (V and y), R. There are only two projections so we need a
double for the exterior markers. Each of its two states can reach
just one of the two groups, and it must be the nearer one by their
order. If the state from R reaches V we have an ordinary double or
two spanning states. Thus it reaches just y, giving form 1.

There is a second requirement when V=u or y belongs to D. On the
R–y path V then projects singly. This is automatic for u, and for
V=F follows since the F hull avoids the R–y path in D. The projection
of V lies strictly nearer y than the projection of L and U together.
Indeed V and y share a single branch off the L–R path. Thus a double
must block the R–y merger. Its state from R reaches L or U or both,
and its state from y reaches V. These states can touch no other groups
by the projection order. This helper differs from the first, whose
y state touches R. A possible third block is confined to a single
piece. If the L cut is not already used this follows by the form 0
argument below, exchanging the markers. We use this second requirement
only in (A,D) and in the common-gap case with V=u.

It remains to treat three distinct projections, in order U,y,V from
L to R. For the L–y path there are just two projections of the other
labels, from U and from V together with R. A double is necessary to
block that move. By the order the state from L must reach U and the
state from y reaches V or R. It cannot reach both V and R. That would
give an ordinary double or two states spanning i cores. Thus we have
one of the two forms above. Likewise for the move to the other
marker, with the opposite choice of U. The helpers are distinct.
Indeed the y state of the first either contains labels from R, in
which case it uses the R cut, or reaches V. In the latter case if
V=u the only such label is used, and if V=F two disjoint paths from
R and y to that group would meet at its projection. This precludes
the second double in that helper.

For the third-block restriction in form 0, a state reaching from
R into the middle would have to avoid the first state's projection
U. If V=u then u is taken. If V=F then a state from R reaching S
would be the second spanning state, and one reaching x would give
an ordinary double since the first uses u. All other cases are
immediate from the two occupied marker cuts.

#### Finite tests of the moves

The function `sidepairs` uses exactly these two forms. It takes
the group indices 0,1,2,3,4 to mean F,u,y,A,B respectively and
uses the same symbol convention as before. The test `excluded`
forbids only crossing patterns outside (A,D), (C,F), (g,g), using
the earlier seven exclusions.

To combine helpers, for each occupied pair cell the two lists of
third and fourth entries must be realized together. A shared gap
of the original pair or a label that is a gap in either of them is
individual. At an all-core cell `twin` chooses the number of labels
that are both helper gaps, the non-gap entries opposite remaining
helper gaps as multisets, and any subset of the pairs of non-gap
entries. All prescribed entries must occur. This allows arbitrary
multiplicities of any final symbol without a gap. Check the size
conditions and the earlier pair restrictions also on the resulting
support.

For three or four specified columns the function `rapid` enumerates
choices of cuts and records the same events as before. It uses the
four selected A count. The three masks for merger tests each track
a required separation from one competitor, repeating a competitor
if needed. The bitwise intersection after pooling the cuts therefore
certifies the merger. An additional flag records a possible chosen
C-middle display with the specified helper retained and y at the
required destination. For transposed witnesses another flag does
the same for F. A flag cannot be set if a chosen edge exposes the
supposed middle.

The test `viable` selects the i middle at each specified omission
other than i. This fixes their counts among the common omissions by
4,2,2. Group the remaining choices by the specified single omission,
or by the i middle among common omissions. Each event occurring
in every choice for a group is mandatory throughout that group.
Reject a seventh mandatory occurrence. If six occurrences are mandatory
forbid any further one. A required flag needs a source, and if the
only source is a group of multiplicity one that choice must carry
the flag. Repeat until stable. This relaxation preserves every
possible solution.

Run

    python -B k9incmove.py

The output is

    AD 26 1 1 24
    gg 36 0 0 0
    Two orientations 8 10 127 2

Here the first number on each of the first two lines counts the
individual helper options. The next counts form 0 options tested for
the y exterior in (A,D). The third number counts combinations of
two distinct helpers for the strict interior placement with opposite
markers and groups. The fourth counts supports for (A,D) with a
coincident projection and the second double just described, generated
by `tied`. None survives the mandatory event test. For the strict interior
test it suffices to require the first helper retained in the flagged
C omission. This excludes (A,D), and for the common gap it leaves
form 0 with y exterior or form 1 with y coincident with V.

#### Opposite witnesses when the gap is common

Apply the last conclusion also with i and j exchanged. The common-gap strict-interior count is already zero before the test of mandatory events. Thus that exclusion is independent of which column has four selected middles. For ordinary doubles both orientations were checked. Compare the
two helpers chosen for the two rigid witnesses. The final output
line records eight possibilities for coinciding helpers and ten
combinations with a second double as described below. There are 127
joined supports for distinct helpers, of which just two choices survive
the mandatory events. The distinct-helper test requires both flags
with y at the destinations just proved. The same helper is handled
separately by checking equality of its projection up to permuting its
block names. Two distinct original columns cannot be identical.

**Distinct helpers.** The checker verifies these properties of each
surviving choice. P is one label p, R is a pair, and there are five
omissions retaining the four specified columns. The following clades
occur throughout each indicated group.

    i middle    count    clades
    A             3     pQR, pR, R
    B             2     pQR, pQ, Q

Here concatenation denotes union. Consider the four parts p,Q,R and
the exterior of pQR. No original has two blocks crossing a part cut,
since every such cut occurs in at least two omissions. No original
can require a quartet on these four parts. Such a demand would be
present in some display of each line, while the pR and pQ cuts
give different quartets on any representatives.

Take one B-middle display. Keep its marked Q branch and its marked
exterior of pQR. Use an R branch with its two leaves and one marker,
which makes no demand on three leaves. Join these branches and p
on any tree of the four parts. This works because two states using
multiple parts must have disjoint part sets. The only possible
conflict would be a quartet on the four parts, just excluded. Every
other within-part path is provided by the marked branches. This
exposes B=R in a rigid B-middle omission, impossible.

**Coinciding helpers.** The check finds that if either witness uses
form 1 then both do, with opposite choices of U. Use the orientation
where U=F so V=u. Adjoin the second double for the R–y path using
`test_tie`. This gives the ten combinations in the output. The new
helper must be retained at this witness, in addition to the two
original flag tests. All ten combinations fail. With form 0 in both
witnesses, up to transposition the support is

    i   pQ | R | su | x | y
    j   pR | Q | sx | u | y
    l   Qx | uy | R | p | s.

Here p,s are individual labels. The C-middle witness has the
exteriors A and R+y. The path from y to u avoids the R hull since
they belong to different blocks of l. Thus we can cut off pure R
and leave y in the middle piece. Along the path from the A marker
to R the three projection groups are in order F,u,y. Indeed y is
now on the open bridge at the R end, F projects singly and the
paths from A to x and from y to u are disjoint.

A further helper must have a state joining R to y, containing no
other labels outside R. In a double for the two markers this follows
from their order and exclusion of ordinary doubles. The state
from R cannot reach F since it would pass the projection used
by the other state. If it reached u the other would have to reach
F, giving an ordinary double or two spanning states. Thus the
other state joins A to one or both of F,u. In the absence of a
double, merging between the first two projections requires a state
from R reaching just y, with a competitor joining F and u, as in
the three-projection argument. The competitor in this case misses A.
Any third helper block is confined to one of the two exterior pieces
or the middle. This helper differs from i,j,l by its R and y state.

The function `shifted` tests these two possibilities. Only Q and
R allow repeated labels. It chooses all subsets of permitted helper
entries there, assigns the five individual labels p,s,u,x,y, and
fills any remaining helper gaps in Q or R. The same size and pair
conditions already give an empty list. This final contradiction
excludes the common-gap position.

Consequently no two ternary columns have conflicting endpoint
splits on their common core labels at nine columns under the stated
hypotheses.

In particular suppose two blocks F,E of one ternary column meet H of another, and F also reaches a second block of the latter column. The third block of the former column cannot meet any block of the latter other than H. Otherwise the endpoint splits of F and H have all four intersections. We call this excluded arrangement a crossing adjacency.

## I. Marked trees on unblocked cores

### Hypotheses and result

Take an incompatible nine-column family F whose proper subfamilies
display. Each column has five states consisting of either three
nonsingleton blocks and two singleton gaps, or two blocks and three
gaps. A display is a tree with the taxa as pendant leaves in which
the state hulls of each column are vertex-disjoint. We may resolve
all internal vertices to degree three. An omission drops one original
column. Each property is counted by the omitted index, allowing
different displays for different properties.

Assume that merging one gap of a column into a specified block is
admitted in at most six omissions retaining the column. For each
ternary column assume that the split separating one block from the
other two with its gaps free is admitted in at most six omissions.
Call a block realizing that split an endpoint. At least two endpoints
are present in each retaining display, by contracting the three block
hulls and taking the leaves of their connecting subtree. Consequently
each block is missing as an endpoint in at least two omissions and
is then the forced middle, with its hull meeting the bridge between
the other two hulls. These three sets of forced indices are disjoint,
so each block also has at least four endpoint admissions.

Use the following **additional hypothesis** on every ordered pair
of ternary columns. If a block of one meets two or more blocks of
the other and another block of the first meets one of these, say C,
the remaining block of the first cannot meet any block of the
second other than C. Call the excluded pattern a crossing adjacency.

Fix a ternary column i with blocks H,A,B, called its cores, and gaps
x,y. Other columns are helpers. The pure H cut is unblocked if
no helper has two blocks meeting both H and its complement.
Mark H by replacing its exterior by one marker, carrying each
column's crossing state, or a singleton when none crosses.

**Theorem.** Every unblocked pure H cut has a compatible marked
table on H and the marker. Furthermore no two columns can have
the following pattern on disjoint sets and labels, with V,L nonempty
and E,B of size at least two.

    i    H = E + V + d       A = L + a      B       gaps x,y
    j    G = B + L + y       U = V + x      E       gaps d,a

Here and below sums are disjoint unions.

### Two incidence rules

1. In any helper at most one block meets multiple i cores. Two such
   blocks would share a core, so both would cross that endpoint cut
   in an omission retaining the helper.
2. If a block of one column meets every nonsingleton block of a
   second, then any other block of the first meeting a block of the
   second contains no gap of the second. Indeed in a joint display
   choose a separating cut for the second column if binary, or two
   endpoint cuts if ternary. They all split the first block, so the
   other block lies wholly in one piece. A gap it contained would
   always be assigned to the same block in all seven joint omissions.

Both rules apply with arbitrary original columns in the indicated
roles. The second rule includes the binary three-cell rule.

### Two geometric tests

Suppose the marked H table fails. Take an inclusion-minimal failing
set S of marked columns and then a minimal subset Y of H retaining
failure of S with the marker. Call a block wholly in H local. Every
member of S is a helper with at least two blocks touching H, called
H-active. Moreover each must still have a nontrivial marked column
on Y and the marker. Otherwise S without that member would fail
already on H. The marked i column is automatic.

**Connectivity.** Put a clique on the Y labels of every local block
of every member of S. The graph is connected. Otherwise display
each component with its marker by minimality of Y and join these
displays at a new fork with a single marker. In each column only
the marker state can use the join since every other nonsingleton
state lies in one component.

**Attachment.** Take any display of the original versions of S,
available by omitting i. For each helper in S whose original crossing
block meets Y, remove from the tree the hulls of its local blocks
restricted to Y. Take the component containing the entire original
crossing hull. This is well defined since the helper is displayed.
A common point in all these components would allow attachment of
the marker there, giving the required display after restriction.
Markers singleton after restriction need no test. Open edges can be
subdivided, and an attachment at a pendant leaf can be moved slightly
along its pendant edge. Thus the subtree Helly property gives two
members j,k with disjoint attachment regions. In particular their
crossing blocks U,Q are disjoint even outside Y.

If j has just one local block E, then E cannot be contained in Q.
Otherwise attach on the open edge immediately before reaching the
restricted E hull from U. That edge is safe for j and can be reached
by k from the E hull without a competitor. Also the local blocks of
k cannot all be contained in U. In that case use the open edge just
after leaving U towards Q. We use both observations on the full
display tree, even when some labels of H have been dropped from Y.

### When both crossing blocks touch outer cores

First record the possibilities for a crossing block U reaching A
or B. A binary helper has U and a single local block E. Any outer
core touched by U lies wholly in U by rule 2 since H meets both
helper blocks. For a ternary helper choose a local E. Since U spans
H and an outer core, the remaining block cannot reach A or B
by no-crossing-adjacency. Thus it is either local or the pair xy,
using the unblocked pure H cut. If local, H meets all three blocks
and the same rule 2 applies. In all cases, if U touches only one
outer core then it covers that entire core. In the ternary case
the other outer core already consumes both gaps.

Suppose U and Q both touch outer cores. If one touches both A and
B, disjointness forces both to touch both, with each missing at
least one label of each. Thus both helpers must be ternary with
a separate xy block and no H gaps. Write E,P for their respective
local blocks. Since E is not contained in Q, it meets P. It also
meets Q since U and Q are disjoint. Thus E spans P,Q, while U
meets P and xy meets the opposite xy block. This is forbidden.

The remaining possibility, up to symmetry, is that U includes A
and misses B while Q includes B and misses A. If both helpers are
binary, each must contain one of x,y in its crossing block since
the opposite outer core consumes at least two of its three gaps.
By disjointness each takes exactly one and neither has an H gap.
Again E meets both P and Q. But U meets P while containing A,
a set of k gaps, contrary to rule 2.

If a ternary helper occurs, one can choose j with a separate xy.
Indeed a ternary helper without that pair would contain both x,y
in its crossing block, and a binary one contains at least one.
We have

    j    E | U = A + V | xy     gaps B,

where H = E + V and V is nonempty. The local blocks of k cannot
all be contained in U, so some local P of k meets E. Also Q meets
E. Suppose first that k is ternary. It has both gaps in A. If it
has a separate xy, U meets P and j's xy block reaches the remaining
k block, forbidden since E spans P,Q. Otherwise k has two local
blocks and Q contains x,y. Then E spans P,Q, j's xy block reaches
Q, and U meets a local block of k, again forbidden.

If k is binary, rule 2 applied to E meeting P,Q shows U cannot meet
either since it contains k gaps in A. Thus V consists of just one
k gap. By connectivity some helper in S has a local block meeting
both E and V. This block spans E,U. Another of its blocks reaches
H and must therefore meet E since V is a single label. This second
block cannot reach U or xy by rule 1, and a third block could reach
neither by no-crossing-adjacency. All of A and x,y would have to be
gaps, impossible.

### A crossing block reaching only gaps outside H

Choose j so that U = V + X for a nonempty part V of H and nonempty
X contained in {x,y}. There must be a third block G to cover the
outer cores, since a binary helper has just three gaps. Thus j has
exactly one local block E. If G misses an entire outer core, say B,
then B consists of both j gaps and G covers A. It cannot be A alone,
since then its hull would avoid the path inside H from E to U and
it could never be the forced middle with i retained. Thus up to
names G = A + y and X = {x}. If G touches both outer cores, it
must miss at least one outer label. Otherwise in every joint omission
a label of X could join H along U, which avoids G.

Suppose first that j has no H gap. Then H = E + V. Connectivity
requires a helper l in S with a local block D meeting E and V.
Another block T of l touches H by H activity. Since D spans E,U,
T cannot reach G, nor can a third block of l by the no-crossing
hypothesis. Thus G consists of l gaps.

* If l is binary, T covers at least one whole outer core by the
  earlier description. Consequently G misses that core and the
  one-core case above gives G = A + y. These are the three l gaps.
  Thus T covers B and x and can touch H only in V by rule 1.
  The block D contains E and meets V.
* If l is ternary, the size bound on G forces it to consist of
  just one label of A and one of B. Both remaining outer labels
  are j gaps and X is the pair x,y. Both labels of X must occur in
  T or the third l block. If T touched E, neither could touch U
  by rule 1 and no-crossing-adjacency. Hence T touches V.

In both cases V has size at least two since D and T both touch it.
The sets U,G cover x,y and G contains at least two outer labels.

The partner Q meets E and misses U, and a local k block P meets E.
We claim Q meets G. Otherwise Q reaches outside H only on outer
labels missed by G. In particular it touches an outer core. For
binary k the outer labels of G and both x,y would all be gaps.
For ternary k the remaining block cannot meet an outer core, since
Q spans H and an outer core and P touches H. Thus the two outer
labels of G consume both k gaps, and the remaining block is xy.
Then V lies wholly in P. Hence P spans E,U while Q meets E and
xy meets U, forbidden.

Now Q spans E,G and P touches E. Consequently U consists of k gaps,
by rule 1 for P and by no-crossing-adjacency for any third block.
Since V has at least two labels, only the case with X = {x} and
both k and l binary remains. But D contains E and hence meets both
blocks of k. The other l block T meets Q on B and contains the
k gap x, violating rule 2.

Thus j has an H gap d. It must have just one outer gap a, say in
A. The only surviving forms are

    H = E + V + d
    j    E | U = V + X | G = (A minus a) + B + ({x,y} minus X)
         gaps d,a.

In particular H has at least four labels. The partner Q necessarily
meets G. Indeed if Q touches both outer cores, it meets B. If it
touches just one, it covers it. If it touches neither it must use a
gap outside X, also in G. Any label in Q and G is in k's attachment
region. The path from U to that label must encounter E by the
disjoint regions. Since E avoids G, this puts E in the middle of j
in the chosen display of S.

### Forcing the single-gap pattern

Here is a useful observation about an omission forcing B into the
middle of i. Resolve the tree to a binary tree, cut off the H and A
exteriors and minimize the number of gaps remaining in the middle
piece. Any interior gap must meet B's hull on its path to either
exterior, or the corresponding cut can be shifted toward B to send
it out.

Mark the two middle terminals by the crossing state at their cuts or
by singletons if there is none. A state is active here when it has
at least two local leaves counting terminals. Some retained helper
must have an active A-terminal state avoiding the H terminal together
with a different active state. Otherwise merge the terminals at the
H terminal. States using only the H terminal or using both terminals
only shrink. A state using only the A terminal can extend freely
since it has no active competitor. Joining the two old exteriors and
the merged middle at a fork now gives an endpoint B. The only possible
conflict at the fork would require two distinct states joining the
middle to opposite exteriors, already excluded. The marked paths
elsewhere are preserved. Call the necessary helper an A-side anchor.

Suppose j has both x and y in X. Take a B-middle omission retaining
j, possible since there are at least two such omissions. Both gaps
go to the H piece. Indeed the A cut is already crossed by G and
neither gap can be interior, since U reaches H and avoids G which
contains B. Thus an A-side anchor has to use a block touching A
and B but avoiding the H piece, and another block touching B. The
latter cannot reach H or there would be two spanning blocks. Since
H has at least four labels it cannot be covered by gaps. A third
block touching H is required, giving a crossing adjacency on B.
This contradiction excludes the case of both gaps in X.

### The paired columns at nine

It remains to consider

    i    H = E + V + d        A = L + a       B        gaps x,y
    j    G = B + L + y        U = V + x       E        gaps d,a.

Here L and V are nonempty, E and B have at least two labels. We
adapt the paired-anchor argument for ten columns
to count indices at nine.

In any joint display, merging x into H in i is possible exactly when
merging a into G in j is possible. Both require exactly that the
hulls of A and U be disjoint. The hull of H+x is the union of the
intersecting H and U hulls, and U avoids B since B is in G. The
symmetric argument uses G+a and E contained in H.

Among seven joint omissions call one successful if the mergers can
be made in some display. There is at least one unsuccessful omission
by the six-admission cap. In every display of an unsuccessful omission A is middle
in i and U is middle in j. Indeed A meets both U and G and hence
contains the bridge between them, traversed from V in H to B.
Symmetrically U contains the bridge between A and H, traversed
from L in G to E. Thus at most four omissions are unsuccessful,
since i also has at least two rigid H and two rigid B indices.

Fix an unsuccessful omission. Both H and G are pure clades. An H
endpoint cut cannot take x by failure of the merger. It cannot take
y since U and G would both cross. The symmetric argument applies to
G. Change the resolution of the remaining quartet on H,G,x,a to

    H+x | G+a.

The only new edge is the displayed edge. In a binary tree any two
intersecting nonsingleton state hulls share an edge, since both use
at least two incident edges at an intersection. Consequently some
retained helper r has two states crossing the new edge, or this
would realize the mergers. As both clade cuts are allowed in this
omission, the supports of the two offending blocks must be

    HG | xa      or      Ha | xG.

A third block could only be wholly on H or wholly on G.

The offending blocks miss L. Otherwise, in a successful omission
retaining r, both would meet both H+x and L+a, impossible by
disjointness of those hulls. Such an omission exists since at least
three succeed. Symmetrically the offending blocks miss V. If a
third block lies in H, the G side of the offending blocks must
touch B, since B and L cannot be covered by two gaps. In the former
pattern the HG block spans H,B, the third touches H and the xa block
touches A. In the latter pattern Ha spans H,A and xG touches B.
Both are forbidden crossing adjacencies. A third block inside G is
excluded by symmetry using j. Thus r is binary.

The three r gaps include V and L, leaving at most one elsewhere.
Take labels e in E and b in B belonging to the offending blocks.
In every successful joint omission retaining r choose a successful
display. The imposed quartet is eb against xa or ea against xb,
so the e–x path meets the a–b path. Since U avoids G+a, a label
v in V is in the same component as x off the a–b path. Thus the
e–v path also meets the a–b path. This forces H into the middle of i
in this display. Symmetrically G is middle in j.

We have shown that each of the six omissions retaining i,j,r admits
B as an endpoint in i and E as an endpoint in j. Each column has
eight retaining omissions with at least two rigid indices for each
middle. It follows that the rigid B indices in i are exactly j,r,
and the rigid E indices in j are exactly i,r. Also at least two joint
omissions are unsuccessful. The two or more rigid A indices of i
must be among the six and cannot admit a successful display.

### Every retained helper would be H-active

There is at most one possible paired source j for a fixed H. Indeed
all such sources use the same x. If one used x and the other y, the
second G would span the first U and G and the second U would reach
the first G through y. This would confine the second E to the first
single H gap by no-crossing-adjacency, impossible. The two G blocks
meet since each misses only one outer label.

If two sources have distinct missing outer labels, whenever both are
retained with i the path from x to the H hull lies in both U hulls.
It thus avoids both G hulls, whose connected union contains the
entire hull of A and B. So x can merge into H. Only the omission
of the second source could be unsuccessful for the first, whereas
at least two are necessary. If the missing outer label is the same,
both sources have the same B, so both must be the unique ternary
index in the rigid B pair, the other index being binary r.

Therefore every display of S on the original taxa forces this same
j to have E in the middle. In every one of the six omissions admitting
E as an endpoint of j, the omitted index must belong to S. Together
with j itself this gives seven members. The binary blocker r has
only one block touching H and cannot be in S. Thus in the omission
of r every retained helper is in S and is H-active.

In that omission B is forced into the middle of i. Minimize the
interior gaps as above. The gap x must go to H, since G already
crosses the A cut and U avoids B. Consider the necessary A-side
anchor. Its A-terminal block F meets the A and middle pieces and
avoids the H piece. H activity requires two other blocks P,R
meeting H. The second active state in the middle must then be one
of these, say P, reaching from H into the middle. Thus R is wholly
in H by the unblocked pure H cut. If P touches B, the blocks P,R
touch H while P spans H,B and F reaches an outer core. The last
fact holds since at most one gap is outside the H piece and F
touches two pieces. This is a forbidden crossing adjacency.

Consequently y must be interior, P reaches y, and F meets A,B.
The block F misses a B label. Otherwise the path from y to H in
P could not hit the B hull. Such a missing label is an anchor gap,
leaving at most one other gap.

The block G of j touches both F and P, the latter via y. The block R
must meet E or U of j, since R is wholly in H and has at least two
labels. Both E and U have at least two labels and are disjoint from
F, as F avoids the H piece. Each must therefore meet P or R, since
at most one gap remains there. If either met P, the other could
not meet R by the no-crossing hypothesis applied to G spanning F,P.
The other would then also meet P and in turn the first could not
meet R. This is impossible. It follows that P misses E and U. Thus
P contains just d and y, and x must be the second gap. For some
b in B the anchor is precisely

    P = d+y       R = H minus d       F = A + (B minus b)
    gaps x,b.

This anchor is in S, so d belongs to Y. Otherwise the anchor becomes
vacuous after marking and restricting, contrary to minimality.
There are at least two other labels of Y in R.

No local clique in the connected graph on Y can join d to a label
in R. Suppose a helper has such a local block. It spans P and R.
By H activity another block meets R and therefore misses F, since
two blocks cannot span. A third block would have to miss F as well
by no-crossing-adjacency. Hence a ternary helper would need at least
three singleton gaps, since F has size at least three. For a binary
helper the second block must miss P as well as F, so y too would
be a gap, making at least four. This isolates d, a contradiction.

The proof of compatibility of every unblocked pure H mark is complete.

### Corollary on the paired pattern

The paired pattern in the previous section cannot occur even
without assuming any marked failure. At least two unsuccessful
indices give both pure clades H and G, so their cuts are unblocked.
The two marked branches therefore display. The same binary blocker r
is retained in all unsuccessful omissions, since its omission forces
B into the middle. Its two blocks impose one of the two fixed quartet
resolutions on H,G,x,a. Thus the skeleton is the same in at least two
omissions and every original column obeys it whenever retained. With
the pure cuts allowed, gluing the two marked branches into this common
skeleton displays the full family, impossible.

## J. Two reciprocal blocked branches

Use the nine-column hypotheses, the exclusion of crossing adjacency
and the marked display on every allowed pure core.

Suppose two ternary columns have the form

    i       H              A             B       gaps x,y
    j       U = P+x        V = Q+y       G       two gaps

where P,Q are nonempty disjoint subsets of H and G lies in A+B
and meets both.

Neither the A nor the B endpoint piece can carry x or y in any
joint display. Indeed G crosses that endpoint cut, and U or V would
cross it as well. Each of these endpoints is available in at least
three omissions retaining both i and j. Thus the pure cuts A,B are
allowed and their marked branches display globally.

Take an omission retaining j and forcing A middle in i. If G covers
A, then the hulls of U,V avoid A. Delete the hull of A. Both U,V
touch H and avoid A, so belong to the H component, away from B.
This component has leaf set H+x+y. Its marked display is needed only in this omission. Expose it as a branch and use its actual marked display
with the two global marked A,B branches at a fork. This gives all
three endpoints in the omission, a contradiction. The argument
applies also with A,B interchanged.

Thus G misses a label on each of A and B, using both gaps of j.
We may now write

    H = P+Q       A = C+a       B = D+b
    G = C+D       U = P+x       V = Q+y

with all four of P,Q,C,D nonempty. The two rows are symmetric.
In particular both U and V are allowed pure cuts with marked
displays on the entire family.

### Contacts

In a display retaining both rows call an intersection of one of
the U,V hulls and one of the A,B hulls a contact. A contact between
U and A forces both to be middle blocks. Indeed A contains the
bridge from U to G since it meets both, and the path from P to D
meets that bridge. Likewise U contains the bridge from H to A.
There is at most one contact per display, since each row has at
most one middle. In this case H+y and G+b are clades. An H endpoint
cannot take x because of the contact. It must take y since U,V
cannot both cross its cut. Apply the symmetric argument to G.

Among the seven omissions retaining i,j call an omission stable
if at least one display has no contact. For each of the four terminal
labels x,y,a,b there is a nonstable omission requiring a contact
at its block. Indeed, x can join H if and only if U meets neither
A nor B in some display, since the H+x hull is the union of H and U.
This merger is admitted in at most six of the seven omissions.
The other three cases follow by symmetry.

Choose a nonstable omission and name its contact U,A. The H+y and G+b
clades leave just x and a besides those two branches. Changing the
quartet on these four pieces to expose the edge

    H+x+y | G+a+b

would give a display without any contact, if allowed. Thus, by the new-edge test in Part I, some
retained column r has two blocks crossing this edge. Neither i nor j
has this property.

### What the blocker sees

For any U contact retaining r, one of the two crossing blocks of r
uses just x on the left, by the H+y cut. Likewise a V contact
retaining r makes one left part just y. A and B contacts give
analogous assertions for a and b on the right.

These four kinds of exposure cannot all occur with r retained.
Otherwise the two crossing blocks would be xa and yb, or xb and
ya. Every label of H and G would remain to be covered. Three gaps
do not suffice. A third block cannot touch both H and G, by the
H+y cut in a U contact, already crossed by the block using y.
Hence one of H,G is a pair of gaps, and the other forms the whole
third block. If that block is H, it spans U,V while the two pairs
touch U,V separately. This is the forbidden crossing adjacency
relative to j. If it is G, use i instead.

In particular r is retained by every stable omission. Otherwise
the nonstable omissions witnessing the terminal requirements
would all retain r, giving the configuration just excluded.

In a contact-free display retaining r the hulls of H+x+y and
G+a+b must intersect because of r. They are the unions of H,U,V
and of G,A,B respectively. Only H and G can meet. Their intersection
forces both H and G middle. For example G is contained in the union
of A,B and their bridge, so H meets that bridge. Thus A,B,U,V are
all endpoints, and all four are pure clades. On these four clades
the two crossing blocks of r require a fixed quartet. Each joins
two of the four, and the pairs must be disjoint because each clade
cut allows only one crossing state.

There cannot be two stable omissions. They would have that same
quartet and we could use the four global marked displays with it.
Every column occurs in one of the two omissions, so the resulting
tree would display the full family.

At least two omissions force H middle, one of which retains j.
Any such joint omission is stable because a contact forces A or B
middle. Hence there is exactly one stable omission, and deleting j
forces H middle. Likewise deleting i forces G middle. Consequently
each of A,B,U,V must be forced middle in at least two nonstable
omissions. In each such omission the contact involves that block.
Even after excluding the deletion of r there is an example for
every one of the four blocks. This contradicts the blocker property
and completes the exclusion.

## K. Local blockers at nine

Use the hypotheses and conclusion of Part I,
including the exclusion of crossing adjacencies, and suppose n ≥ 10.
Fix a ternary column i with cores H,A,B and gaps x,y. A core is blocked
if some helper has two states crossing its pure cut.

Here a **local blocker** for H has one block meeting H,A, a second
meeting H,x, and no block meeting B. A possible third block also
meets H. The name A may be exchanged with B. All B labels are gaps,
and every A label lies in the first block. Indeed H meets every
block, so this follows from incidence rule 2 of the marked-core proof.
The gap y may initially be anywhere.

**Result.** If all blockers of i are local, there are none.
The argument is analytic.

We recall two incidence rules. With a ternary reference column at
most one opposite block spans multiple reference cores. If a block
of one column meets every block of a second, each other block of
the first meeting a block of the second contains no gap of the
second. These follow by cutting joint displays and using the merger
cap. Also each core has at least two rigid middle omissions, meaning
the core is no endpoint in any display of that omission.

In any omission forcing a middle core, cut off the two exteriors.
If the middle has no interior gap and is unblocked, its marked
table displays globally. Joining this and the two marked exteriors
on a tripod exposes the middle too, a contradiction. All three
cuts are allowed on the retained columns, and at most one state per
column can need the tripod. Indeed two connections between three
parts would share a part and both cross its cut.

### Initial classification

Every pure H blocker is local or has the form

    Hx | Hy | AB

where the letters record which sets each block meets. Part J excludes the second class. Indeed if a spanning block
touches H,A,B, it crosses both chosen endpoint cuts of i in every
joint display. A different block joining H to a gap of i would
therefore allow that gap to merge with H in all seven joint omissions.
Indeed the gap stays in H's piece after both cuts, which separates
it and H from the other cores.
If the spanning block reaches H and only one outer core, another
crossing block uses H and a gap. The third block if present cannot
meet an outer core by no-crossing-adjacency. It must meet H since
at most one gap label remains, giving the local form.

Otherwise two blocks crossing H must use x and y separately and
meet no outer core. A third block must touch the outer cores since
gaps alone cannot cover them. It cannot meet only one outer core,
since then in every joint display it avoids the path inside H
between the first two blocks. It could never be the forced middle
with i retained. Thus the second form follows.

### Both gaps cannot be forced by one local blocker

Write the spanning block of j as F, meeting H,A. At any H endpoint
retaining j the block F crosses the cut, so x must be on H. Suppose
both x and y belong to blocks of j other than F. They must then
both be on H whenever H is an endpoint and j retained.

Take an A-middle omission retaining j. Its pieces are H+x+y, A, B.
As in the middle-terminal argument of the marked-core proof, some
retained helper p must have a block joining B to A while avoiding
the H piece, and a different active state in the marked middle.
Otherwise merging the B terminal at the H terminal exposes A.
That second state must touch A. It cannot touch H since two blocks
would span i cores. A third block touching H would give a crossing
adjacency. Hence all H labels are gaps of p. As p has at most three
gaps, at least one of x,y is in a p block. If every p block meets
A, then j's F meets every p block. A j block carrying the chosen
x or y contains an H label, hence a p
gap as well, contrary to rule 2.

A third p block missing A could only be xy, since it cannot touch
B by no-crossing-adjacency. In that case H is a pair, both p gaps.
Thus j is binary since all j blocks touch H. The xy block lies
wholly in the j block disjoint from F, whereas both other p blocks
touch A and hence F. The path between them can be taken inside F.
So xy could not be the forced p middle with j retained, impossible.

Thus a local blocker forces just one gap. Its other gap y is in F
or is a j gap.

### Two different blocked cores

Suppose H and A are blocked by j and k, respectively. They are
distinct since a local blocker splits only its designated core.
If B is unblocked, every rigid B omission must lose j or k. Otherwise
the two endpoint requirements are inconsistent when they force the
same gap, and leave no interior gap when they force different gaps.
Consequently the two rigid B omissions are precisely j,k and each
of H,A has just one blocker.

Still assuming B unblocked, suppose j forces x and k forces y.
In the omission of k, x goes to H and y must be interior for B.
The clade H+x in that display works on its own side on all columns.
The only missing column k touches this branch with at most one block.
In fact H is either wholly in k's spanning block or all k gaps, and
x is in that spanning block or is a gap. Thus k neither blocks its
cut nor adds a nontrivial marked condition there. Likewise the
omission of j supplies a globally valid A+y branch. The pure B
branch also works, so the three branches glue to display the full
family, impossible.

#### Two cores demanding the same gap

Now suppose H and A both demand x, without yet assuming anything
about B. Neither blocker can span toward the other blocked core.
Indeed if j's spanning block covers A it meets every k block. Its
other block meeting H and x reaches the k block carrying x.
If H consists of k gaps this violates rule 2. Otherwise H lies
entirely in the k spanning block, so both j blocks meet both of
these k blocks. This violates rule 1 with either ternary member,
or gives an incompatible four-cell pattern for two binary columns.

Thus j and k both span toward B. The A labels are j gaps and the
H labels are k gaps, so H and A each have size at most three. Both
helpers are binary. A third block would be local to its forced
core and have size at least two, requiring at least four labels
there. We have

    j    J+x | R+B with y optional      gaps A plus any unused label
    k    K+x | T+B with y optional      gaps H plus any unused label

where J,R are disjoint nonempty parts of H, and K,T disjoint
nonempty parts of A. The optional y can only be in the second
block. Each helper has exactly three gaps.

B cannot be blocked as well. A blocker for B demanding x would
require j to span toward A by the same argument applied to H,B.
Suppose instead a blocker l for B demands y, and without loss spans
toward H, so all A labels are its gaps. The spanning blocks of j,k
both contain B, so meet every l block. If x is an l gap, the block
J+x contains both an l gap and a label of its H-covering block.
If x is in an l block, K+x contains both an l gap and a label of
an l block. Both alternatives violate rule 2.

In particular three blocked cores are impossible since two must
demand the same gap. We are left with H,A demanding x, B unblocked,
and the rigid B omissions precisely j,k.

### Quartets imposed in the two B-middle omissions

In the omission of j, x is on A and y must be interior, giving the
three cut branches H, A+x and the marked middle B+y. In the omission
of k the corresponding pieces are H+x, A and B+y. Let S be the
six helpers other than j,k. The four cuts H, A+x, H+x and A are
thus allowed on S. The pure B cut is allowed on all columns.

In the omission of j, ask whether the three branches H, A+x, B and
the separate leaf y have a common quartet skeleton. If so the two
existing exterior displays glue to the globally available marked B
display and give B as endpoint, impossible. Any condition on this
skeleton comes from two distinct blocks linking two parts apiece.
The two pairs of parts must be disjoint by allowance of the cuts,
so the condition is a single quartet. Thus there are two different
quartet demands. Neither i nor k supplies one, since in each only
one block can connect different parts. The same reasoning holds
for the other omission.

Some demand pairs y with the H or A side, since there must be two
different pairings. Such a demand is independent of which side
takes x. Indeed H and A are in opposite pairs. The cuts H+x and
A+x as well as H and A are allowed on the demanding helper. If,
say, x is grouped with A, the block touching H already crosses H+x,
so x cannot be in the block joining the A side to its mate.
That block therefore touches A. The H-side block cannot contain
x since A+x is also crossed. A third block containing x could not
leave either H+x or A+x, so x is a gap. Thus the same demand is
present on both skeletons.

We may now exchange H,A and j,k if needed and fix a helper q with
demand AB against Hy. In the omission of j choose a helper p making
a different demand. The B representatives of these two demands are
disjoint. Otherwise contracting H and A+x as in the actual display,
and taking their common B representative and y, gives opposite
quartets on the same four leaves. In particular q misses a B
representative in its AB block. A third q block cannot touch A or
B by no-crossing-adjacency, since AB spans these cores and the
other block reaches H. Thus q has a B gap b as well as its x gap.

#### Form of a demand AB against Hy

If q is ternary its third block lies in H, which then has size at
least three. Hence H has size three, consuming all k gaps, so y is
in k's spanning block. The AB block of q covers all A, so meets
both k blocks. But its Hy block meets a k block through y and
contains k gaps in H, violating rule 2.

Thus q is binary. The remaining q gap must be in H. Otherwise
all of H lies in the Hy block. The spanning block R+B of j,
possibly also containing y, then meets both q blocks while J+x
contains a q gap and a label of a q block, impossible. The AB
block of q therefore covers all A and meets both k blocks. Its
Hy block contains k gaps in H, so y must be a k gap by rule 2.
Consequently H is a pair. Write

    H = h + h'      q    A + (B minus b) | h'+y       gaps h,b,x.

Here y is a k gap and K,T partition A. Since A has size at most
three and n is at least ten, B has at least three labels. By the
same argument, the opposite demand HB against Ay would also cover
all but one B label. Such two demands cannot have disjoint B
representatives. Thus p must pair B with y.

#### Form of the conflicting demand

The By block of p is exactly b+y by disjointness of B representatives.
Its other demanding block P touches H and A+x. Set W = B minus b,
of size at least two. No block of p can meet both blocks of k since
the b+y block already has a k label b and a k gap y. In particular
P cannot contain all of A.

Suppose p binary. All of W must be p gaps. Thus at most one
additional gap remains and P must touch A. If h' were in P, the
h'+y block of q would meet both p blocks, whereas the other q
block A+W would meet P and contain p gaps. Hence h' must also be
a p gap. This leaves no gap for the missing A label, a contradiction.

So p is ternary. Suppose P misses A, hence contains x. The remaining
block cannot reach both W and A, since b+y already crosses the B cut.
If it misses W then all of W are p gaps, leaving it to cover all of
A in violation of rule 2 with k. Otherwise all of A are p gaps,
forcing A to be a pair and y to be a j gap. The remaining p block
is wholly in B by allowance of its cut. Thus P contains both labels
of H, meeting both j blocks, but b+y contains a j label and a j gap,
again impossible.

Therefore P reaches H and A. No-crossing-adjacency with the b+y
block excludes a third p block touching H or A. That third block
is local to B, since x with any B labels would block the pure B cut.
The h'+y block of q cannot touch P at h'. Otherwise it and A+W
would both span p blocks, the latter through A and the B-local block.
Thus h' is a p gap. The second gap must be an A label a, so x lies
in P. Since P contains x it misses the k block T+B and T = {a}.
We have proved

    p    P = h + K + x     W = B minus b     Z = b+y      gaps h',a.

### Final count

In the four omissions retaining i,j,k,p,q, the forced x placements
of j and k prevent H and A from both being endpoints. Thus B is
an endpoint. If A were middle, the H endpoint would contain x.
The two quartets from p and q use a common A representative in K.
A B cut with y on its side would violate q, since both q blocks
would cross it. The H cut with y on its side would violate p
similarly. Contracting the pure B and H+x branches now gives the
opposite demands on the same four leaves, impossible.

Thus H is middle in each of the four omissions, with x on A.
The same cut tests show y must be interior. Indeed the B cut
cannot take y by q, and the A cut cannot take y by p. Thus Z of p
crosses the B cut, which separates its blocks W and P. This forces
Z into the middle of p in the four displays.

At least two indices force each of the other p middles, so Z cannot
be middle in a display of any further omission retaining p.
In particular in the omission of q, B is an endpoint of i with x
attached to the other endpoint, since j,k are retained. Its B cut
must take y or would again force Z into the middle.

Now in every one of the seven omissions retaining i and p the p
gap a can merge with P. In the four common displays above, and in
the omissions of j and k, the entire A core is in an endpoint piece
avoiding both W and Z. Its path from a to K is safe. In the omission
of q, the cut B+y contains W and Z and leaves the entire A core on
the other side. This contradicts the merger cap of six and rules
out two blocked cores.

Finally, if just H is blocked but two blockers force different
gaps, choose one of the at least four rigid A or B omissions that
retains both. Both gaps go to H and the unblocked middle can be
exposed by the initial tripod move.

### One blocked core

Suppose H alone is blocked. Fix a blocker j with spanning block F
meeting A and H and another block E = V+x for nonempty V in H.
All of A lies in F and all of B consists of j gaps. The gap y
either lies in F or is a j gap.

Consider the rigid A-middle omissions retaining j, and likewise for
B. These two sets are nonempty, disjoint and together have at least
three indices. In every such omission x goes to H. The gap y must be
interior by the initial tripod move, since A and B are unblocked.
Thus the H+x cut is allowed on all columns.

Each such omission has conflicting quartet demands on H+x, A, B, y.
Indeed both exterior branches have marked displays and the middle
has its global pure marked display. A common skeleton would expose
the middle. Each demand uses two distinct blocks connecting disjoint
pairs of parts. Neither i nor j supplies one.

A demand whose block touching A contains all of A cannot occur in an
indicated A-middle omission. Otherwise any different demand uses an
A representative also in the first one. Contract H+x and B in the
actual display to obtain opposite quartets on the same four leaves.
The analogous statement holds for B.

Consequently for **any fixed quartet direction**, there is a helper
u imposing a different direction whose demanding blocks miss at
least one label of A and one of B. Indeed if at least two of the
indicated omissions have A in the middle, no demand can cover all of
A, since it would be retained in one of the two. In an indicated
B-middle omission choose a demand different from the fixed one.
It cannot cover B either. Otherwise interchange A and B in this
argument.

A possible third block of u must lie entirely within one of H+x,A,B.
Their cuts are allowed and each is already crossed by a demanding
block.

#### When y belongs to F

Choose the fixed direction pairing y with A. The two demanding
blocks X and Z of u meet H+x and B respectively. Each also meets
one of A,y in opposite order. Thus both meet F, and Z contains
a j gap in B. By rule 2, X misses a whole j block of size at least
two in H+x. Together with the missing labels of A and B this would
require four u gaps for binary u and at least three if a third
block lay in A or B.

Thus a third block W lies in H+x. Both gaps are used in A and B,
so X and W cover H+x. If j is ternary, X cannot meet either j
block other than F. Otherwise it would span F and that block, Z
would touch F and W would touch the missing block, a crossing
adjacency. For binary j, X misses E directly. Thus W contains every
j block other than F and cannot meet F by rule 2.

It follows that W contains x and an H label while X contains every
H label in F. If X meets A it spans H,A while W meets H and Z
meets B, a crossing adjacency. Otherwise X meets y and Z joins A,B.
Then X and W both cross the pure H cut but no block of u joins H to
an outer core. This contradicts the hypothesis of local blockers.

#### When y is a j gap

Now j is binary. Its three gaps are y and the two labels of B,
and F = A + R with R nonempty and H = V + R. Choose the fixed
direction pairing y with B. The demanding blocks X and Z of u
meet H+x and A respectively. Each also meets one of B,y in
opposite order. Thus Z meets F and contains a j gap. By rule 2
no other u block can touch both E and F.

A third u block cannot lie in B since one of its two labels is
already used. If u is binary or its third block lies in A, at most
one u gap remains for H+x. In the binary case this uses the missing
labels in A and B, in the ternary case the missing label in B.
Thus X touches E, whose size is at least two. It then avoids F, so
the nonempty R uses up the possible gap in H+x, and X contains E.

If the third u block lies in H+x, the missing labels in A and B
consume both gaps. The third block and X cover H+x, and neither
can touch both E and F. Again one block contains E.

In every joint display of j and u the block Z therefore avoids
the whole hull of E. Its path from a j gap to a label in A permits
that gap to merge with F in all seven joint omissions. This final
contradiction excludes the isolated blocker.

By Parts J and K, no pure core of any ternary original is blocked. The conclusion of Part I therefore applies to every such core.

## L. A ternary center when every pure core is available

This argument uses `k9clean.py`. It handles binary and
ternary helpers together, with no upper bound on the number of labels.

Use the nine-column hypotheses. There are at least ten labels. The
family fails and each omission displays. Each column has five states
including two or three nonsingleton blocks. A ternary endpoint or a
merger of one gap with a specified block of its own column has at most
six admitting omissions. Throughout, an endpoint means a block which
can be cut off from the union of the other two blocks with its column's
two gaps free.

Assume also the preceding exclusions of crossing ternary adjacencies
and paired anchors. Assume that for **every** ternary core its pure
cut is allowed on the entire family and the marked table on that
core displays globally. A pure cut has only the core labels on its
side. Allowed means no column has two blocks crossing the cut.
The marked table replaces the other side by a leaf carrying the
crossing state in each column or a singleton when none crosses.
Under these conditions no ternary column exists.

### A conflict on five symbols

Fix a ternary center i with cores A,B,C and gaps x,y. The other
columns are helpers. Take displays binary, refining vertices as needed.
The tree joining the three disjoint core hulls either has a middle hull
meeting the path between the other two or has all three endpoints.
Call the latter a star. Among eight omissions retaining i, at least
two are rigid for each middle, meaning that middle cannot be exposed
in any display of that omission. The rigid sets are disjoint. Thus
one chosen display per omission can have each middle at most four
times and can have a star at most twice.

A support is the set of the five symbols met by a state. In a helper
at most two blocks can meet multiple symbols since their supports must
be disjoint by pure allowance. If two do, they demand disjoint hulls
on the five symbols. Were all demands compatible, attach the globally
marked displays of A,B,C to their three leaves of a common tree. Within
any column only the crossing state of each branch can use its attachment,
and the demands keep the paths of distinct states disjoint on the tree
between the attachments. This would display the family.

Some two or three helpers already make incompatible demands. Replace
each demand by its quartets, choosing two symbols from each support.
Two different quartets on the same four labels suffice. Two on
different four-sets with no pair in common determine a unique tree
on five. Of the five places to insert the fifth leaf into one quartet,
three preserve the pair available to both and the other two give the
two remaining choices separately. One further quartet suffices to
exclude the unique tree. If every two quartets share a pair, they
have a common pair, as the only alternative is a triangle involving
three disjoint pairs and hence six labels. A common cherry would
satisfy all. A single helper's demands always display.

Choose a minimal conflicting set R of two or three helpers.

### Support checks

The script uses bits 1,2,4,8,16 for A,B,C,x,y. The function
`helpers` takes multisets of block supports and singleton supports.
It enforces coverage, one occurrence each of x,y, and at least two
labels for a core covered by gaps alone. A block using no core must be
xy. At most one block spans multiple opposite blocks in either
direction. Otherwise two would share an opposite block, and could not
both cross its endpoint cut. Any given endpoint is present in at least
four rigid omissions of the other two middles, so one retains both
columns. For a binary opposite column use its separating cut.

The function `local` enforces allowance, the crossing-adjacency
exclusion, and exclusion of a ternary row with block supports
H, Hx, KLy and gaps in H,K, up to renaming H,K,L and exchanging
the two gaps. This last row is the paired-anchor pattern. For two
ternary columns the checks are made in both directions.

A binary column can put each gap on each side of its separating edge
in at least two omissions, by the merger cap on the other assignment.
One retains any further specified column. Thus if an opposite block
touches both binary sides, another opposite block meeting one side
cannot contain a binary gap. Otherwise filling the missing cell gives
a forbidden four-intersection square. This test is applied also between
binary helpers.


For a pair of columns, represent every occupied cell of the intersection
table by one symbol. In a display, choose one edge separating the two
blocks of a binary column. For a ternary choose endpoint edges on two
different cores, giving two disjoint exterior pieces and a middle
piece with the remaining core. For a star the nominal middle can be
chosen arbitrarily. This gives exactly the form of the choices in
`cuts`, including assignment of every gap to a piece. All cell symbols
are uniform on each chosen cut. Two selected edges must be compatible,
meaning that one of their four intersections is empty.

The function `tags` certifies an endpoint if a chosen edge separates
it from the remaining two cores. It certifies a merger when the
enlarged block is separated individually from each competing block,
possibly by different chosen edges. If no compatible choices exist or
if one event is certified for all compatible choices, the pair is
impossible by the seven joint omissions. Write W for the surviving
supports given by `pairtest`.

The fifteen five-leaf trees in `rowcases` are specified by two disjoint
cherries. A quartet holds when one of its two pairs is a cherry.
The script enumerates minimal conflicting sets of two or three
demands, and then one helper supplying each. It discards repetitions
under permutations of A,B,C, of x,y and of the chosen helpers.

### Refinement by incidences

For each of A,B,C separately, `fills` enumerates tuples of helper
block indices or gap indicators. A tuple with a gap is a single leaf,
so choose a multiset of those tuples using all specified gap counts.
A tuple with no gap stands for one atom of arbitrary positive
multiplicity. Choose any subset of these tuples for the occupied
atoms. Distinct gap occurrences receive distinct state indices.
The function `raw` requires every indicated incidence and the size
bounds on cores, blocks and the whole label set whenever the available
atoms give a finite upper bound.

Discard an incidence table if on **each** core one can select a leaf
serving as a representative of that core for all the demands which
use it. Indeed the omission of i would give a display of the helpers.
Its restriction to these three representatives and x,y would meet
the conflicting demands. Also test every pair of chosen helpers by W
when one is ternary, and by the square and binary three-cell rules
when both are binary.

The remaining tables have a fixed list of atoms. Every edge selected
by `cuts` is uniform on each atom. The function `joined` collects
compatible lists of edges for i and R. For a genuine middle of i
discard any list exposing that middle by a selected edge. For a star
choose all three disjoint arms of i covering the tree's leaves.
In a binary tree these cuts exist at the branch point joining the
three core hulls. There are N = 8 − |R| common omissions retaining i
and R. At least two genuine middles must remain possible, as losing
two disjoint rigid sets would cost four omissions. For any missing
middle at least two of the deletions in R must permit that middle.
This is checked by recomputing the edge choices with each respective
helper absent.

### Marked trees of bounded size

The function `groups` tries disjoint whole ternary cores Q from i and
R covering all atoms of variable multiplicity. Only choices with at
least four leaves after contraction are used. Require that every
remaining list of selected edges cuts off each Q alone or Q with one
extra singleton t, a gap of Q's own column lying outside all chosen
cores. Two such pieces cannot both take t, by compatibility and the
existence of a leaf outside their union.

Contract Q to one leaf q carrying each column's crossing state or a
singleton when none crosses. If the branch isolated Q and t together,
replace that branch by the cherry q,t. This displays all retained
columns after marking. In fact the original cut of Q+t had at most
one crossing state per retained column, and so does the pure cut of Q
by hypothesis. At the new fork a conflict would require two different
states each linking at least two of Q,t and the remaining leaves.
They would share a part, impossible by allowance and by t being a
singleton leaf. All paths farther out are preserved or shortened.
This works simultaneously at the disjoint branches. Conversely a
display of all the marked columns would give a display of the whole
family by gluing in the globally available marks on the chosen cores.

Topologically, these replacements amount to keeping one arbitrary
representative from each Q. The state on its new marker is prescribed
by crossing, regardless of the state of the representative. The
function `actual` projects all selected edges onto the resulting leaf
set. The functions `hier` and `all_refine` enumerate every binary
resolution by rooting at the first leaf and recursively splitting each
unresolved set of children, always putting the last child on the
first side. For d children the number of resolutions is (2d−3)!!,
by successive leaf insertion, and this count is checked. Size limits
3000 and 5000 simply skip a proposed contraction.

Each common omission yields a marked tree passing every column
except the omitted one, which must fail by gluing. Thus a quartet
imposed by the omitted column fails on its tree and holds on every
other tree in the list. Indeed two disjoint sets of at least two
leaves have disjoint hulls precisely when every pair in one is
separated from every pair in the other.

Enumerate the multiset of N types of the original common displays,
with each genuine middle occurring at most four times and stars at
most twice. The function `private` tries one marked tree per entry.
It maintains the quartets true on all chosen trees, and for each
tree the quartets false on that one and true on all the others so
far. Each such private set must stay nonempty and its final quartet
must be possible at each future entry. An effort limit only returns
an inconclusive result and cannot exclude a case.

### Final test

Thirty instances need one further test. Here R is a pair, exactly
two genuine middles are possible and each Q is a single atom,
possibly with multiplicity. Every column in i and R is uniform
on the original labels of each Q. Its marked version is just its
restriction to the representatives, up to singleton names. The
function `exact` checks that every enumerated marked tree passes
these columns. Thus no such tree may pass all six other columns.
Each of the two genuine middles needs at least two common omissions,
since the two rigid omissions of the missing middle use both indices
of R.

Enumerate all possible residual marked columns via `marked_rows`.
They have two or three nonsingleton blocks and at most five states.
A new singleton marker replaces at least one state confined to its
branch and cannot increase the number of states. A column with fewer
than two nonsingleton blocks cannot fail on its own tree. Choose the
gaps, then partition all other leaves into nonsingleton blocks,
successively choosing the block of the first remaining leaf.
Against each original binary helper in R, `compare` enforces the
binary three-cell rule. Every incidence involving a marked block
of size at least two is real because the binary helper is uniform
on each Q.

Keep the sets of enumerated trees passing each candidate column.
Tag each entry with its original middle or star type. A topology
may occur under more than one tag. Each test must exclude some
entry and pass at least five entries. Counting tagged entries
only weakens the filter. Equal test masks cannot serve different
omissions because each needs a private failure.
The recursion `independent` seeks six such sets with empty intersection
and a private failure for each, with at least two possible private
witnesses per genuine middle. It tracks the intersection of the sets
chosen so far and the private failure sets. Adding a test must leave
all earlier private failures possible. Each further private failure
requires a distinct tree in the current intersection. These are
necessary tests, so the absence of a solution suffices.

Run `python -I -B k9clean.py`. The two count rows give |R|, support
choices, surviving incidence tables, tables admitting two middles,
tables after checking missing middles, those also permitting stars,
and unresolved tables, respectively.

    Allowed rows 317
    2 563 68 68 68 5 0
    3 5246 56 32 29 1 0
    Full marked tests 30

Thus no ternary center survives.

## M. A taxon bound from private singleton states

We can already conclude k = 8 by N and Parts A–L. We now sharpen the bound on n. For clarity this part uses its own notation and derives its count independently. Its setup and gap-merger bound are those of E §1. For the earlier private-gap question and the two-marker move see [PR 1290](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1290) and E §2. The component growth method, the rooted tests and the comparison for one three-block column come from ururk in [PR 358](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/358). We give the arguments needed here.

Let F be an incompatible family of complete columns with at most five states each, every seven or fewer of which display. Minimize the number k of columns, then the number n of taxa, then the total number of states. In particular k ≥ 8, every proper subfamily displays and every proper taxon restriction displays. Use pendant labels in binary trees, requiring the hulls of different states of each column to be disjoint. A block is a nonsingleton state, a gap is a singleton, and a gap is private if its taxon is a gap in no other column. A binary column has two blocks.

**Theorem.** Every binary column with at least one gap has a nonprivate gap. This includes k = 8. Consequently n ≤ ⌊5k/2⌋. Additional arguments give n ≤ 18 at eight columns and n ≤ 21 at nine.

**Further restriction.** For any private gap in a binary column, even with three gaps, the graph of the other columns in §1 has at most two components meeting both blocks. Those components can be connected using at most four colors in total. At least one component meets just one block.

Section 1 treats the graph and the singleton cover. Sections 2–6 handle one or two gaps. For three gaps, §7 reduces the eight placements to a single allowed placement or the two aligned ones. Sections 8–9 handle the exceptional placements of the opposite mixed form and those differing in just two positions. Sections 10–12 handle the aligned placements. The general count is in §13. Sections 14–16 give further bounds using small rooted conflicts. Sections 17–20 handle the remaining nineteen-taxon profile at eight columns.

Write A+x or Ax for adjoining a label, and similarly for disjoint unions. The hull of a set of leaves is its minimal connecting subtree. Projecting a label onto a path or subtree means taking the nearest vertex. A connected hull disjoint from the subtree projects to one point. In a binary tree, at most one branch can hang off an interior vertex of a path. Thus all labels in one such branch have hull disjoint from the path. In gluing constructions a vertex can have degree greater than three. Resolving such a vertex preserves the display since at most one state per column used that vertex. Every column has at least two blocks, since a column with at most one block imposes no constraint.

### 1. The graph at a private gap

Fix a private gap x of a binary column i with blocks A,B. Write T for its other gaps, so |T| ≤ 2. On the taxa other than x put a clique of color j on each state avoiding x in each column j other than i. Call the resulting graph H. Adding the two cliques on A and B makes it connected. Otherwise the components with x adjoined display by taxon minimality and can be glued at x. Only states containing x extend between pieces. This is the connectivity argument of the singleton-cover lemma.

We use a simple observation about a displayed family rooted at the leaf x. For any nontrivial component C of its graph of states avoiding x, some color h has its x-state disjoint from C. At the common ancestor of C farthest from x, a clique joining different descendant branches uses that ancestor in its hull. Its color h cannot have an x-state meeting C since that hull too would use the ancestor. Each non-x state of h meeting C lies wholly in C, so at most four such states cover C. It follows that C is connected by at most four colors. Take h and at most three further colors joining its state classes along a spanning tree. More generally any color covering C by t non-x states in this way gives connectivity by at most t colors.

This also proves the singleton cover. For any taxon s the graph of all colors avoiding s is connected by the same gluing argument. If s is never a gap, take a largest component on the remaining taxa obtainable using at most five colors. It is nontrivial and those colors display. Its covering color shows that it is proper, since the state of s contains another label. Retain at most four colors connecting the component and add a color linking it to an outside label. This contradicts maximality, so every taxon is a gap somewhere.

Every H-component meets A or B, and at least one meets both. Call those meeting both mixed, and let m be their number. For each mixed C choose a smallest set W(C) of non-i colors connecting C and write w(C) for its size. The observation applied to F without i gives w(C) ≤ 4.

Display W(C) together with i, and assign x to a block of i using an edge separating A and B. Say x joins A. In the graph for this displayed family after the assignment, the component E containing C includes all B. Its covering color h cannot be i since C meets A. Each h-state avoiding x stays inside one H-component. Covering C uses at least w(C) of these states and every other mixed component uses at least one more, since E contains B. The same reasoning works for the other assignment. Hence

    w(C) ≤ 5 − m,       Σ w(C) ≤ m(5 − m) ≤ 6.

Choose an omitted index j outside i and all W(C). In a display omitting j, assign x as before. The graph component containing the opposite block now contains every mixed component in full. Its covering color h is again different from i. Thus Σ w(C) ≤ 4. At most one h-state can meet both A and B, since i and h display together. Covering the mixed components therefore takes at least 2m − 1 states. This proves m ≤ 2.

In each component meeting only A, contract its A labels and choose colors connecting its remaining labels to the contracted vertex. This takes at most one color per remaining label by a spanning tree. Do the same for components meeting only B. These extra colors number at most |T| ≤ 2. Choose j outside i, the W(C) and these extra colors, possible since at most six non-i colors were specified. In its display, if x joins A, the component E containing B now comprises exactly the union of the H-components meeting B. Its covering color h has its x-state, except x itself, entirely in components meeting only A. This set is nonempty by privacy. The other case is symmetric. In particular a component meeting just one block always exists.

### 2. Placements of two private gaps

Merging a gap into a fixed block in its column is possible in at most six omissions retaining that column. The modification strengthens the constraint and decreases the total number of states. Thus it fails on at most seven columns, including the changed column and every omitted index permitting the merger. Throughout, count omitted indices, allowing arbitrary choices of display in each omission.

Call a full split allowed when no column has two states crossing it. A split which is not allowed occurs in at most one omission. We will use the same terminology relative to a retained subfamily when specified. To mark one side of an allowed split, replace the other side by a leaf in the unique crossing state of each column, or a singleton if there is none. A display with this split gives both marked displays, and conversely the two marked displays glue at the marker edges.

If x is private in i and P,Q separate the two blocks of i with all other gaps assigned, the two splits Px | Q and P | Qx cannot both be allowed. Indeed any non-i state avoiding x which meets both P and Q would force the nonsingleton x-state of its column to cross one of these splits too. Thus all states avoiding x would lie on one side, and we could glue the displays on P+x and Q+x at x. The same gluing works in any omission retaining i when both splits are allowed there, using restrictions of that omission's display. Consequently an omission admitting one split also admits its neighbor if that neighbor is globally allowed.

For one private gap and no other gaps this already contradicts the merger bound. If neither split is allowed, at most two omissions are possible. If one is allowed, all k − 1 omissions retaining i permit the same merger.

Now suppose

    i = A | B | x | y

with x and y both private. Write AA, AB, BA, BB for the four assignments of x,y to A,B respectively. Each denotes a full split. Every omission retaining i admits at least one assignment. Every row or column of this square has at most one allowed position, by the preceding gluing. Some position is allowed since k − 1 ≥ 7.

Whenever AB and BA are both allowed in a displayed subfamily retaining i, either placement can be exchanged for the other in the same subfamily. In a column separating x and y into two different blocks, both blocks must have their other labels on the same side A or B. Otherwise at least one mixed cut has two crossings. On their common side the marked table retains both blocks, with the marker named for the missing gap. On the opposite side the marker and the local gap form a pair. In a column keeping x,y together the two are again together in each marking. In i they give only singleton markers and gaps. Thus the two pairs of marked tables agree up to relabeling, proving the exchange.

If both mixed cuts were globally allowed, each omission would therefore permit both, by first moving to an allowed neighbor if needed. If just one position is allowed, all omissions except possibly one admit it, since only its opposite is not adjacent. The merger cap then forces k = 8 and a single exception admitting only the opposite. The allowed position cannot be mixed since the exchange would apply in that exception too. We are left with two possibilities, renaming A,B if necessary.

* Both AA and BB are allowed. Every omission retaining i admits at least one of them. At least one omission admits AA without BB and at least one admits BB without AA, by the merger cap.
* Only AA is allowed. Then k = 8, six omissions admit AA and the exceptional omission e admits BB alone.

### 3. A test on the two marked sides

For now let D be a collection of non-i columns on which both AA and BB are allowed. In each column x,y are nonsingleton. The following list follows by counting crossings of the two cuts.

* In a separator, x,y are in different blocks. Their other labels are confined to opposite blocks A and B. No other state meets both A,B.
* A column keeping x,y together can have a separate state meeting A and B only when the joint state is exactly xy. Such a link is unique in that column.
* In all remaining columns the joint state contains x,y and possibly further labels, and every other state is confined to one side.

On A call the marked table of AA the near table. It has x,y and a marker r for B. Call the marked table of BB the far table. It has a single marker z for B+x+y. Use the corresponding names on B. The pivot i imposes no condition within a marked side. The first two kinds of columns in the list have an **anchor** on A, the nonempty subset of A belonging to the block of x or y in a separator or to the link in the second kind. Give it type x, y or r according to the marker with which it is joined in the near table. In each such column the other two markers are together and have no A labels. The types on B exchange x and y and preserve r. If d has an anchor and has a states touching A and b states touching B, then

    a + b ≤ 5.

For a link column the shared link is counted twice and xy is not counted. In a separator there is no shared state.

Form R on A with a clique on each state wholly contained in A in the original columns of D. A conflict on A means some component of R touches anchors of two different types. Use the analogous graph on B.

**Near displays preclude conflicts.** In a binary near display the three paths from the common median of x,y,r to these leaves form a tripod. In every column some pair of markers belongs to a single state. That state occupies the median, so every pure A state stays in one arm after deleting the median. Each anchor lies on its own marker's arm because the opposite pair occupies the median. Thus no component touches two types.

**Expansion.** If the far table displays and there is no conflict, the near table displays. Give each R-component its unique required arm, or any arm if unconstrained. Restrict the far display to each component plus z. Hang these pieces by their former marker edges at a fork on the designated arm of a tripod with leaves x,y,r. A piece with one label simply contributes that leaf. An anchor connects to its own marker through just its arm, avoiding the path of the other pair. For a joint state containing A labels in the last kind of column, its connections can extend freely through all forks and the median. Every other state stays in a single piece. Within each piece all required connections to the exterior were already made to z in its restriction. These observations give the near display.

**Compression of a conflict.** Fix any anchor column d with a states on A. If A has a conflict, one is witnessed by at most a + 1 columns including d. Write U for its anchor. Outside U contract its a − 1 pure state cliques. If a component meeting U touches an anchor of a different type, follow a shortest path from the whole set U to such an anchor. It uses at most a − 1 links between contracted vertices, besides d and the column of the other anchor. Otherwise a conflicting component is disjoint from U, and a path between its two anchors needs at most a − 2 links besides the endpoint columns and d. Overlapping anchors need no link. Each counted link can use one column.

In particular, if both sides have conflicts, take both witnesses with the same d. Their union has at most a + b + 1 ≤ 6 columns. Retaining the first witness rules out AA and retaining the second rules out BB.

**Merging at the median.** Suppose that at least two types occur and every anchor column has at most three states on A. A near display then gives a far display. Project the A leaves to their nearest points on the marker tripod. For each arm choose a column with a different anchor type. Its opposite pair occupies the whole arm, its anchor lies on another arm, and its at most two remaining A states each project to one point if on this arm. Thus each arm has at most two projection points.

Replace x,y,r by z attached at the median. For an anchor, extending its connection to the median cannot hit a competing pure state. Such a state would have to span two projection points on that arm between the median and the anchor's nearest projection, excluding that projection since the anchor already uses it. A single point cannot suffice in a binary tree, where its off-path leaves are in one branch. This would require at least three points on the arm. The opposite pair disappears. For a joint state of the last kind needing z, its old hull already occupied the median. This proves the merge.

### 4. Reduction to six joint columns

There is a separator in the original family. Otherwise deleting y and restoring it next to x displays F. We will also use a simple observation for a displayed subfamily containing i with both aligned cuts allowed. If it has only one anchor type and that type comes from separators, both aligned cuts can be displayed. For example, when all separators join x to A and y to B and there are no links, every state avoiding x is local to A or B+y. Glue at x to obtain BB. Gluing at y with the sides B and A+x gives AA. The argument works with the types reversed and also if there are no anchors.

First suppose both aligned cuts are globally allowed. Take D to be all non-i columns. Both sides cannot have conflicts. The union of the two witnesses would miss at least one of the k − 1 omissions, and that omission admits an aligned cut. Suppose A has no conflict, exchanging the sides if necessary. At least two types occur, since otherwise the gluing just described would work in the full family by taxon minimality. Each anchor column has at least two states on A, since an anchor covering A meets every other type. Thus each has at most three states on B.

Consider an omission admitting BB but not AA. If at least two types remain, merge the near B display at the median and expand the far A display by conflict-freeness. This gives AA, a contradiction. If a separator alone supplies the remaining type, the preceding gluing again gives AA. Thus this omission deletes every separator. There is a unique separator e, and every other omission retaining i admits AA. By the merger cap k = 8.

In the other case only AA is globally allowed. Write e for the exceptional omission admitting BB. Let D consist of the six columns other than i,e. Both aligned cuts are allowed on D. There can be no conflict on A in D, since its witness has at most a + 1 ≤ 5 columns and each of the six omissions from D admits AA. If two types occur on D, all anchor columns have at most three states on B as above, and we can convert BB to AA in the omission e. If just one separator type occurs and there are no links, gluing does the same. Thus D has no separators and e is the unique separator again.

In both cases write D for the six columns other than i,e. We have established all of the following.

1. Every column of D keeps x,y together. Both aligned cuts are allowed on D.
2. Omitting e admits BB but not AA. Each of the six omissions from D admits AA.
3. Some column of D has a link, since otherwise gluing gives AA when e is omitted.

We record the precise shape of e. When both aligned cuts are allowed, name its anchors x on A and y on B by exchanging x,y if necessary. Its A anchor is a proper subset of A. Indeed there is an omission admitting AA but not BB, retaining e. If the anchor were all of A, the hull of Ax would avoid the connected union of the B hull and the path from y to its e anchor on B. Thus Ax | By would be exposed and moving to its allowed neighbor BB would be possible.

When e blocks BB, delete y. Any display of this restriction assigns x to B in i, since an assignment to A would let us restore y next to x in the omission of e, giving AA. Similarly deleting x puts y on B. Both deletions therefore remove the double crossing of e at BB. Its two crossing states must be x with labels solely in A and y with labels solely in A. Indeed removing x must eliminate one crossing and removing y must eliminate another, as x,y have distinct states. No other state meets A and B.

Consequently e always has at least two states touching A and at most three touching B, with no state meeting both. We may take x to be anchored on A.

### 5. Three projections on B

The far B table on D is incompatible. Otherwise use the far A display from BB in the omission of e. It expands to a near A display since D has only the anchor type r, so gluing would give AA. On the other hand each deletion from D gives a far B display, by the six AA admissions.

Delete y from the full table. In the resulting display x must lie on the B side of i, since otherwise restoring y beside x would give AA in the omission of e. Mark B+x by r representing A, and denote the remaining x by t. This gives a display on B+t+r. In e, t and r are together. In each column of D the two markers are together or at least one is singleton. Indeed a state of D separate from xy and meeting both A and B is possible only with xy alone. Merging the markers into z, keeping their common or active state, gives exactly the far B table on D.

Project B onto the t–r path. Each B state of e avoids this path, so there are at most three projection points. With at most two, t and r could be merged. Place z between the points, or at the sole point. A state reaching both points or both markers can only shrink on the old tree. A state anchored to one marker reaching only its nearest point can extend safely, since any competing hull using the intervening segment would already meet it at that point. Thus there are exactly three points. Write P,Q,R for their groups in order from t to r. Each is a clade, meaning one side of an edge, since the display is binary.

Try the merge on the segment between Q and R. The only possible obstruction is a column L with a t-only anchor touching P alone and another state spanning Q and R. Indeed an r-only anchor reaches the segment or can safely extend from R. A t-only anchor reaching R needs no extension, and one whose last point is Q cannot be obstructed since the competitor would already occupy Q. For one reaching P alone the competitor must avoid P and thus span Q and R. By trying the segment between P and Q we likewise obtain a column J with an r-only anchor touching R alone and a separate state spanning P and Q. In the original columns, L has xy together with B labels and no A labels, while J has xy alone and a link meeting A and B.

**Both L and J use at most three states on B.** Take an AA omission retaining e,L,J. In the near A display the A labels project to at least two points on the x–y path. When both anchors of e are in A, their paths from x and y are disjoint, giving different projections. Otherwise the x anchor of e is on the x arm of the x,y,r tripod, where here r marks B. The A anchor of J lies on the r arm, giving another projection on the x–y path. In L and J the xy state occupies that path and contains no A label. Hence each needs at least two A states. For L all its states are confined to one side apart from the gaps x,y in its B anchor. For J the link is counted on both sides but xy touches neither. In both cases at most three B states remain.

### 6. The final tree

On B+z the two distinguished states of L require the pairing zP against QR on their contacts with the indicated groups. Those of J require zR against PQ. In each of L,J there is at most one more B state, confined to a single group. To see this for L in the three-projection display, its t anchor occupies the first projection and its other distinguished state spans the second and third. Any third state must avoid all three points. The same argument applies to J.

In at least one group the contacts of L and J must be disjoint. Otherwise one common label per group with z gives two incompatible quartets, whereas L,J display together in a far B deletion. A disjoint contact requires each column to use a third state there. Thus there is exactly one such group C. In each of the other two groups both columns use the whole group in the indicated state.

Let U and V be the respective nonempty contacts of L and J in C. Regard the other two groups and the singleton z as three nonempty sets. Name them M,N,O so that the far columns read

    L     MU | NO | C minus U
    J     NV | MO | C minus V.

Here juxtaposition denotes union. The two partners of C are distinct because the quartet pairings differ.

In any far display retaining L,J, take representatives of M,N,O and their median. The whole set MU lies in the branch of M because its hull avoids the NO path. Likewise NV lies in the branch of N. No label can lie in C outside U and V. Such a label would have to connect to V in the third state of L while avoiding the median, and connect to U in the third state of J while avoiding the median. Thus C is the disjoint union of U and V.

Moreover MU and NV are clades in every such far display. For MU its hull avoids both the NO hull by L and the NV hull by the distinct branches. These latter two hulls intersect on N and together connect its whole complement. The proof for NV is symmetric.

In the original three-projection display, U and V themselves are clades. The C group is a clade. The L contact U connects to the exterior of C in L, either to the partner group or to its active marker, and the remaining state V avoids that connection. The hull of U together with the exterior is therefore disjoint from V. This exposes V, and J exposes U.

Construct a binary tree with three branches from a central vertex. On one branch join M and U at a fork, on another join N and V at a fork, and on the last attach O. For each part other than z copy its clade subtree from the three-projection display. Every cut within or isolating a copied part has at most one crossing state per column of the far table on D. Indeed t,r lay together on its exterior side and their merger keeps the common or single active state. The only remaining cuts are MU and NV. For each column h of D, choose a far B deletion retaining h,L,J, possible as there are six choices of deletion. Both cuts occur there by the preceding paragraph, so each is allowed for h.

In a binary tree this edge condition suffices. If two hulls shared an internal vertex, each would use at least two of its three incident edges and they would share an edge. The constructed tree therefore displays the entire far B table on D. This contradicts §5 and proves the theorem for one and two gaps.

### 7. The placement cube for three private gaps

Suppose now i has blocks A,B and three private gaps. There are N = k − 1 ≥ 7 omissions retaining i. Code a placement by three bits, with 0 putting a gap on A and 1 putting it on B. Its weight is the number of ones. Write all-A and all-B for 000 and 111.

The globally allowed placements form an independent set of the cube, by §2. Within any omission, two placements allowed in that omission can be exchanged if they are adjacent or have equal weight. For adjacency use the gluing of §2. For equal weight they differ by swapping two gaps. Include the third gap permanently on its specified side in the opposite mixed-cut exchange of §2. A display admitting the starting placement already admits this strengthening of i.

**At least one placement is allowed globally.** Otherwise at least seven vertices are admitted in distinct omissions, since each vertex can occur in at most one. Choose one per omission. For a chosen vertex the omitted column must block it. In that column take two crossing states and a pair of labels in each witnessing the crossing. If some gap is unused, flipping it still gives a blocked vertex. If all three were used, two formed one witnessing pair, and exchanging them still gives a blocked vertex. Thus every chosen vertex has another vertex blocked by its omitted column, either adjacent or of equal weight. This other vertex cannot be one of the chosen vertices since their omissions are different. There could only be seven chosen vertices and one unused vertex. But a fixed vertex has at most five neighbors or equal-weight alternatives combined, a contradiction.

Two opposite mixed placements cannot both be allowed. Name the gaps x,y,z so that y,z stay together opposite x in both placements. If some column separates y and z, each of their states contains another label, by privacy. If one contains x, it crosses both cuts, whereas the other reaches A or B and must cross at least one cut too. Otherwise all three states are distinct and each reaches A or B. Each must cross at least one of the two cuts, again impossible. Thus all non-i columns keep y,z together, contradicting taxon minimality by copying. This argument also shows that two such placements allowed on a subset of columns force y,z together throughout that subset.

If there is more than one allowed placement and no opposite pair, all allowed placements have the same parity. Two distinct allowed placements of the same weight can be named 110 and 101 up to symmetry. All vertices except 000 and 011 equal or neighbor one of these. Whenever 011 occurs it exchanges into 110. Thus in every omission the second coordinate can be 0, either directly from 000 or by the exchanges. This violates the merger cap. The only other pair up to symmetry is 000,110. Every vertex except 101 and 011 equals or neighbors one of them. The two exceptions have the same weight as 110 and exchange into it whenever admitted. This would put the third coordinate at 0 in every omission.

There remain a single globally allowed placement, or the pair all-A and all-B.

### 8. Exceptions to a single allowed placement

Suppose only α is allowed globally. Call an omission exceptional if it does not admit α. At least one is exceptional, by the merger cap. Every exceptional placement is at distance two or three from α, and at distance two it must flip two equal coordinates. Every such placement occurs in at most one omission. Write n₀ for the number of omissions admitting α.

If α is mixed, say 100, the only exceptional possibilities are 111 and 011. In particular n₀ ≥ 5. If α is aligned, say 000, the possibilities are the three weight-two vertices and 111. A column blocking 111 also blocks a weight-two placement. Its two crossing states each contain an A label. Keep a B-side contact in each, requiring at most two gaps on B, and put exactly two gaps there. Thus the four possibilities cannot occur in four different exceptional omissions. In this case n₀ ≥ 4.

#### A two-coordinate exception requires a unique separator

Suppose an exceptional omission d admits β at distance two. Let a,b be the two flipped gaps. Fix the third gap on its common side, so the pivot has sides P and Q, one enlarged by that gap. Each full split here already places the third gap on that side, so merging it there preserves the display. The strengthened pivot can always be weakened again. Name them so that α puts a,b on P and β puts them on Q. The two cuts are both allowed in the columns other than i,d. Apply the marked tests of §3 to that set and to the two gaps a,b.

If at least two anchor types occur, the near Q display in omission d shows that every anchor column uses at least two states on Q. Thus each has at most three states on P. A conflict on P could be witnessed by at most four columns, including any specified anchor column. Such a witness must contain every omitted index admitting α. This is impossible if n₀ ≥ 5.

When n₀ = 4, necessarily α = 000 and there are three exceptional omissions. We show that at least one of the two other exceptional indices is an anchor column in the two-gap test, so using it in a witness again leaves too few places. Name the third gap c. A non-anchor keeps a,b together and has no separate state meeting both A+c and B. If it blocks any of the remaining exceptional vertices, at which c is on B, it must have a separate state containing c and an A label. All other states except the one containing a,b are local to one side. Such a blocker therefore blocks both weight-two placements putting c on B, since they split a,b. At least one of the other two exceptional omissions admits a weight-two placement putting c on B. The column omitted in the other one must be an anchor, since it blocks its own exceptional placement and is retained in this weight-two display.

Consequently, in the case of at least two anchor types, P has no conflict. Every anchor then uses at least two states on P and at most three on Q. Merge the near Q display at the median and expand the far P display to obtain α in omission d, a contradiction. If just a separator type occurs, gluing as in §4 gives the same contradiction. There must therefore be no separator of a,b outside d. By taxon minimality d is their unique separator. Moreover there must be a link in the test of §3, since in the absence of both links and separators the same gluing works.

#### Ruling out all two-coordinate exceptions

For mixed α = 100, an exceptional omission admitting 011 is necessary. Otherwise the first coordinate could be 1 in every omission. This omission deletes the unique separator of the last two gaps, by the opposite mixed placement argument of §7. An exceptional omission admitting 111 would have to delete that same separator by the preceding paragraph. But the first coordinate needs an omission in which it cannot be 1, and only the omission admitting 011 could do so. Thus the unique exceptional omission admits only 011.

For aligned α = 000, no exceptional omission can admit two different weight-two placements. Its omitted column would be the unique separator of both flipped pairs. All other columns would keep the three gaps together. None could have a separate link across A and B, since the admitted weight-two placement splits the triple. This leaves no link in the two-gap test either.

Nor can two different exceptional omissions admit weight-two placements. Name the flipped pairs x,y and x,z. Their two unique separators each separate y from z, so a third weight-two exception is impossible. Every other non-i column keeps the triple together and has no separate link across A,B. In the test for x,y the only possible link is therefore in the separator of x,z. It must consist of a state meeting A+z and B, with xy alone.

This link must contain z. Otherwise it meets A and B, and the z state has an A anchor and no B label, by privacy and the crossing limit at all-A. Delete the taxon x. Copy it back next to z with the separator of x,z omitted. That omission is exceptional and the only placements it can admit are the weight-two one moving x,z and possibly all-B. Either way z was on B in the taxon deletion. But the link and the z state would both cross even with x deleted, impossible. The symmetric rule holds for the other separator. Thus neither separator can block all-B, nor can any other column. This contradicts the uniqueness of the allowed placement.

If exactly one exceptional omission d admits a weight-two placement β, say moving x,y to B, some different exceptional omission must admit all-B. Indeed otherwise z could join A in every omission. Hence β is the only placement in omission d. Deleting x from the taxa gives a display which, upon restoring x next to y with d omitted, must have this placement. The same holds for deleting y. We can therefore fix z on A throughout, including in these two taxon deletions. Denote the enlarged side by P = A+z. In the two-gap test the column d blocks the split P | Bxy but both taxon deletions remove the double crossing. Its two crossing states are thus x and y anchored separately into P, with no other crossing.

This is exactly the three-projection contradiction of §§5–6 with A replaced by P and e by d. For clarity, the remaining non-i columns keep x,y together, allow both aligned cuts and have at least one link. Omitting d gives the far P display but cannot give the far B display, since the far P display expands by §3. Deleting y gives the near display on B+x and one marker for P with x and the marker together in d. At least four omissions give the aligned placement on P retaining d. This suffices for every use of the six admissions in §§5–6. One can retain both distinguishing columns L,J and any specified third column. Thus the same construction displays the impossible far B table.

It remains, for a single globally allowed placement, to rule out one exceptional omission admitting only the opposite placement. The N − 1 ordinary omissions all admit α, so N = 7 by the merger cap. The mixed case is next, and the aligned case is covered in §10.

### 9. Opposite mixed placements in the exceptional omission

Suppose α = 100, with x on B and y,z on A. The exceptional omission e admits only β = 011. Write D for the six columns other than i,e. By §7 every column of D keeps y,z together. Hence e separates them, and deleting either of the taxa y,z forces the remaining assignment from β. Otherwise copying the deleted label back beside the other in the omission of e would contradict its unique placement.

The two states of e crossing β must therefore contain y and z respectively, each anchored into A+x and missing B. All its remaining states are local to A+x or B. If x is in neither of the two states it is anchored in A. At most three states touch B.

#### Comparing the marked tables

For the columns in D replace y,z by a single taxon t, which can always be expanded to a cherry. They are always on the same side in the two placements under consideration. In a column keeping all three gaps together no other state can meet both A and B, since the triple is split in each placement. If x and t are separated, x reaches A or B. If t also has other labels, both anchors lie wholly on the same side. Indeed opposite anchors would cross together in one placement and an anchor reaching both sides would leave no crossing available for the other. If t has no other labels, x can also reach both A and B. In all cases no separate state meets both A and B.

On either side give the exterior marker the name of the gap it represents, so the marked tables on a fixed side both use x,t. On A the α table for D is obtained from the β table just by dropping some connections. On B the reverse holds. Here are the details.

* A joint state containing x,t gives identical marked assignments. So do two separate anchors on the same side. On their own side both take their indicated labels, and on the other side the two markers are paired.
* When t is alone after contraction, on A the change from β to α can release t from x if x reaches B. Otherwise it changes nothing. On B the change from β to α joins t to x if x reaches A, and otherwise changes nothing.

These rules concern D only. In particular β supplies the α display on A. Thus the α table on B for D is incompatible, since both marked displays would glue to give α in omission e. There is a column K with both anchors based on B. Otherwise all-A would be allowed as well. In e no state meets both A and B, and the only possible double crossing at all-A among D is given by such a K.

#### Two projection points suffice for a marked piece

We use a simple extension of the two-marker move. In a binary display partition the labels into a piece S and its exterior E. Suppose each column has at most one state crossing the cut. If the labels of S have at most two projection points onto the hull of E, we can display S marked for E. Replace E by a marker attached between the points or at the sole point. Each state connecting S to E already reaches its projections. Extending it over the intervening segment is safe since a pure S state using that segment would span both points and already meet the connecting state. A pure S state projecting to just one point cannot occupy that point. Indeed an attachment at an internal vertex of the exterior hull has only one off-hull branch, and its leaves are pendant labels. This proves the move.

#### The two required groups on B

Take the display deleting y and mark the B+z side with x representing A+x. Call z by the name t. This is a β display on B+x+t for D. In e the two markers are together, and the remaining B states are the same as in the marked α displays retaining e. In particular each of those B states projects to one point on the x–t path. For α, this assertion refers to the marked B side of the original placement before contracting y,z. Its exterior marker represents A+y+z and is named t, and is together with x in e.

The β tree just chosen cannot already display α on D. By the comparison above, some column h must fail on joining t to x. Thus h has yz alone in the original, its x-state meets A, and a different state on B occupies part of the x–t path. The latter state must meet two distinct e classes P,Q on B with different projections. Take the state hitting the path that obstructs the extension, so it is a pure B state.

In any α display retaining e,h,K, the classes P,Q project to the same point since the offending state now avoids the entire x–t path. The two anchors of K must project separately, so e has precisely three B classes. Call the third R. There are exactly two projection groups

    M = P ∪ Q,     R.

Their order from x to t is fixed by K. Both groups are clades and the cut between their attachment points is fixed. Each of these three cuts is allowed for every column of D in the α table. Indeed for each additional column g take one of the six ordinary omissions retaining h,K,g as well as e.

We will also need that K has at most three B states. Since e has three B classes, its two other states contain y and z, one of them also containing x. Say they are xyU and zV with U,V partitioning A, V nonempty. If necessary exchange y,z and take the corresponding taxon deletion for the following argument. U cannot be empty. Otherwise in an ordinary omission retaining h, on the marked A side of α the marker x and y are paired in e, and z is joined to all A. In h the pair y,z is separate from the marker x joined to an A label. These are conflicting quartets. Now take the display deleting y, with x belonging to the state xyU before deletion. On the A side of β, x and the exterior marker are anchored to the two nonempty sets U and V in e. Thus A has at least two projections onto the path between these markers. In K the two markers are together and its A states avoid their path. Therefore K has at least two A states and at most three B states.

#### Constructing the two marked pieces

Return to the chosen β tree on B+x+t. The comparison shows that the marked tables on M alone and R alone are identical for α and β. Indeed joining t to x while both are exterior cannot change the state crossing such a cut. Both cuts have at most one crossing per column in β as well.

If R projects to a third point, the two-projection move immediately gives the marked displays of M and R. Suppose instead R projects with P, exchanging P,Q if needed. One anchor of K lies in R and its other anchor lies in M. No anchor of K touches P. The anchor in R cannot touch P since they must be in opposite groups for α. The other cannot touch P since it must avoid projecting together with the R anchor in β. Thus by the three-state bound the K states on B are precisely P,Q,R, with Q and R the anchored ones. To see this explicitly, one remaining state must cover P. It cannot include Q labels, which project separately from P in β, or R labels, which project separately in α.

Project M to the hull of R+x+t. The K state P avoids the path joining R to its marker, as well as the x–t path by e. Thus it projects singly. Q has a separate attachment on the x–t path, so it too projects singly. This gives the marked M display.

For R, consider the hull of P+Q+x+t. The R labels avoid the P and Q hulls and the x–t path by e. The two stems from the P and Q hulls to the path are covered by the h state joining P to Q. This h state has no R labels, because in α it avoids the marker path and R projects separately. Restrict each other h state to R. Its hull avoids the P and Q hulls and the x–t path by e, and the two stems by h. Thus each nonempty restriction projects singly to the indicated exterior hull. There are at most two of them. Indeed h has yz alone and its x-state touches a nonempty proper subset of A. Properness follows from the α display retaining e,h, since the x-state of h on the marked A side must avoid V in the state zV of e. A label of V in that anchor would give the same two conflicting quartets as above. Hence h uses at least two states on A besides the state yz, leaving at most three states touching B even if the x-state also touches B. One of the three joins P to Q. This supplies the marked R display by the two-projection move.

Join the two marked displays in the fixed order along the x–t path. All internal cuts work by the marked displays, and the cuts at the two attachments and between them were already checked for every column. The binary edge criterion of §6 gives the impossible α display on B. This excludes a single mixed allowed placement.

### 10. One exceptional aligned omission with a repeated pair

Here A is the side receiving all three gaps in the exception. The other six omissions put them on B.

**Lemma.** The following configuration is impossible. Omitting e admits all-A and no other placement. Each omission from D, the six remaining non-i columns, admits all-B. Both aligned cuts are allowed on D. Use the names u,v,w for the three gaps. In D the pair v,w always agrees. Column e has one of these forms, with every unmentioned state pure, meaning contained in A or in B.

* The three gaps are separate, u anchored only in A and v,w separately anchored only in B.
* Gap v is anchored only in B and uw is anchored only in A or is a pair by itself.

Here an anchor means a nonempty set of labels of the indicated side in the state of the gap or gaps.

**Application to the single allowed aligned placement.** If only all-B is globally allowed, §8 leaves this pattern of six all-B admissions and one exception admitting only all-A. In D the three gaps cannot be in three different states of a column. They would all need other labels by privacy and at least two states would cross the same aligned cut. Call a gap a single in a column when it is separated from the other two, which are together. At most one identity occurs as a single reaching A. Indeed in a near B display such a single is paired with the marker for A against the other two gaps, and any two specified columns occur together in an all-B display. At most one identity occurs as a single reaching B, by the all-A display in the exception.

If two distinct identities occur in D we defer the argument to §11. Otherwise name the one identity u, choosing any if none occurs. Then v,w agree throughout D and e separates them. Deleting either taxon forces all remaining gaps onto A since we could copy the deleted one in the omission of e. The two crossings of e at all-A must therefore be the v and w states with labels solely in B besides those gaps. The remaining u must be anchored in A alone. This is the first form of the lemma.

#### Proof of the lemma

In marked tables for D write t for the combined v,w and r for the opposite side. The pair v,w can be collapsed and expanded as a cherry in D. When e is present we specify one of v,w for deletion or retain both explicitly.

The following list exhausts the columns of D by the two allowed cuts. Subscripts denote nonempty contacts with the indicated side. A pair or triple without a subscript has no further labels.

    I       u_A     (vw)_B
    II      u_B     (vw)_A
    I₀      u_A     vw
    II₀     u_B     vw
    H       u_AB    vw
    J       uvw     one separate link meeting A and B
    joint   u,v,w together, no separate link

All other states are pure. When u and vw are separate with both anchored they must reach opposite sides, or they would cross together in an aligned placement. A state meeting both sides outside the gap states requires all three gaps together with no other labels.

At least one II or J occurs. Otherwise every state of D or i avoiding u is confined to A or B+v+w. Gluing at u in the omission of e gives all-B. We aim to obtain all-B in this omission by constructing a far A display and a near B display. As before, near means the side keeps the gaps and receives a marker r, and far means it receives a single marker for everything else.

#### Bounds on the state counts

Delete w. Its restoration beside v with e omitted forces all-A. On the marked A side write t for v. In e, t and r are together, and u either has an A anchor or is now singleton. If this u anchor is present, e uses at most three A states. If absent it uses at most two. For the first form of e this is immediate. In the second form we verify below that at least two e states touch B.

In any near B display in an ordinary omission retaining the specified helpers below, the B labels have at least two projections on the v–w path, with at most two specified helper columns needed to force this. In the first form of e the two disjoint anchors of v,w suffice. In the second form, if some column has a single u reaching B, retain one such column. The B labels anchored to u and those of e anchored to v lie in different branches at the median of u,v,w because the opposite pair occupies the median in each column. They project differently to v–w. If no single u reaches B, there must be a J by the preceding gluing argument, and an I or I₀ by taxon minimality, since otherwise u,w could be copied. Retain these two columns. The quartet is ur | vw. The v anchor of e is on the v arm because its uw pair occupies the path u–w. The r anchor of J is on the r arm. Again their projections differ. In both alternatives for the second form the v anchor cannot be all B since the other specified anchor has a different projection. This proves the asserted bounds for e.

The same projection argument shows that each I₀ and J uses at least two B states, since its B states avoid v–w. The B states of II also avoid that path. For I take an ordinary admission retaining this I and one II or J. In the quartet ur | vw the vw anchor of I is on the side of v,w, whereas the II anchor at u or the J anchor at r is on the opposite side. Thus I also uses at least two B states. All these checks can retain the tested column and the indicated helpers since there are six ordinary omissions.

Consequently each I, II and J has at most three A states. For J the link is counted on both sides but the triple on neither. An I₀ has at most two A states since vw is separate.

#### Merging on A

Use the marked A display after deleting w. Let q be the median of u,t,r. Each I has an anchor at u against the pair tr, each II an anchor at t against ur, and each J an anchor at r against ut. Call these the paired anchors. The types H, II₀ and joint do not present a problem when merging the markers at q or along the u arm. Either they need no new connection or their common state already occupies the path from u to q. The remaining I₀ columns have a u anchor, t and r singleton, and at most one further A state.

The t and r arms have together at most two projection points of A. The tr state of e occupies both arms, its u anchor if present lies on the u arm, and at most two other A states remain. The u arm also has at most two projection points, by a fixed II or J. Its opposite pair occupies the u arm and its anchor is on a different arm. Thus every paired anchor can extend to q by the two-point argument in §3.

Only an I₀ can obstruct the merge there. Write its two A states as the u anchor U and its complement V. To obstruct the extension, the hull of V must contain q. Otherwise an obstruction on the u arm would require two projections for V besides one for U. Thus U is confined to the u branch. If V has any label on the u branch, the arm has exactly two projection points. The point nearer q carries only V labels, and the farther one precisely U. This follows since V reaches q and the u anchor reaches u, so they cannot use the same projection or occur in reversed order.

If some such obstruction has V labels on the u branch, place the merged marker between its two projection points. Otherwise place it just off q toward u, before the first projection, if any. We only need this move when an obstruction at q exists. The new position works for every I₀ and for the u anchors of I. Indeed in the first case the segment from the chosen position toward u has at most one projection. No competitor can reach that point from the direction of q either, since the u anchor necessarily uses the last projection on the arm. In the second case a competitor reaching outward from q along the u arm in a blocking I₀ would have put us in the first case. A competitor confined to the u arm cannot span two points there while leaving room for a disjoint u anchor still farther toward u. The paired anchors at u have their opposite pair through q, so their competitors avoid q.

Finally a paired anchor of II or J extending from q toward the new position could be obstructed only in the first case, by a residual state spanning the two u-arm projections. Take the I₀ which specified that position. This residual would meet both U and V, and the II or J anchor is contained in V. After merging, these two columns give conflicting quartets on the new marker and one label from each of these three contacts. This is impossible since an ordinary omission retaining both gives a far A display. This proves that the far A table on D displays.

#### Expansion on B

There is already a far B display in the exception. Suppose first that D contains no II₀. On the near B side after combining v,w into t, the columns with a single marker anchored against the other pair are I, II and J. Every other column still contains a pair of markers in one state. Indeed I₀ and H contain u,r together and the joint columns contain u,t together. The conflict test and expansion of §3 apply. A conflict has a witness of size at most five, since an anchor column has at most four states touching B. But six omissions admit all-B. Thus expansion works.

Now fix a II₀ column h. In the near A display after deleting w, the A labels have at least two projections on u–r. Otherwise they form a single branch off that path, possibly containing t as well. In either case there is a cut putting u with B in i after restoring w beside t in D, contrary to the unique placement in the exception. The A states of h avoid u–r and therefore number at least two. With vw alone this gives at most two B states.

In an ordinary display retaining h the earlier v–w projection test uses just e and h. Thus h has exactly two B states, an anchor P with u and a second state Q. They project to different points on v–w. The same conclusion holds in every ordinary display retaining h. In the second form of e, h itself supplies the needed single reaching B.

In any column of D every near B state avoiding v,w must lie on one side of the partition P+u versus Q, with r assigned consistently. Indeed such a state projects to a single point on the v–w path. An ordinary omission retaining h and any one tested column proves this for the labels other than r. Any demands on the side of r agree by using an omission retaining h and both tested columns. If there is no demand, use either side.

Take the near B display of the ordinary omission h. Delete w, restrict to each side of this partition with v adjoined, and glue at v. Restore w beside v. This preserves D except possibly h by the localization just proved. It displays h too, since uP and Q are in different pieces, vw is a cherry and r is singleton. Thus we obtain the near B display in every case. Joining it to the far A display gives all-B, finishing the lemma.

### 11. Tests for two distinct singles

We now work with a set of retained non-i columns in which both aligned cuts are allowed. All three gaps are still private.

In each non-i column the three gaps are either together or split into a single one u and a pair v,w. Three different blocks are impossible. Each would need another label by privacy and at least two would cross the same aligned cut. The following rules again follow by counting crossings of the two cuts.

* In a split of the triple, the single u reaches A or B or both. If it reaches just one, the pair may reach the other or have no further labels. If u reaches both, the pair is alone. All other states are pure, contained in A or B.
* When the triple stays together, a separate state meeting both A,B requires that the triple be alone. Call such a column J, with the unique link supplying an anchor on both sides. If there is no separate link, all other states are pure.

In a near A display on A+x+y+z+r, with r marking B, a column with single u reaching B forces the quartet ur | vw. In a near B display the analogous statement holds for u reaching A.

We first analyze the following configuration of retained columns, allowing either of the first two classes to be empty.

* Class X has x reaching only B, with yz reaching A or alone.
* Class Y has y reaching only A, with xz reaching B or alone.
* There are also columns keeping the triple together, including possibly columns J.

Here x,y are distinct. As before, far A has just one marker for B and the three gaps. On A designate as anchors the A labels in yz of X when present, the A labels in y of Y, and the A part of the link of J. The first two are one kind, the J anchors the other. On B use the x anchors of X, the nonempty xz anchors of Y, and the B parts of J links, again distinguishing J from the others. A conflict means a component of pure state cliques touches both kinds on that side. Each column with an anchor on a side has only pure states besides that anchor on this side, so the compression bound of §3 applies unchanged.

**Test on A.** When X is present, the near A quartet is yz | xr. Write p for the fork of y,z and q for the fork of x,r in the minimal tree on the four markers, allowing subdivisions on every path. Every pure A state avoids q. Indeed X contains x,r together, Y contains x,z together, and the joint columns contain x,y,z together. An X or Y anchor is in the branch from q toward p. A J anchor is in the branch toward r. Thus a near display precludes conflict.

Conversely a far display without conflict gives a near display, even if X is absent. Build the indicated quartet and attach the components with their marker edges as in §3. Put the non-J anchors below a fork on the y arm between p and y. Put the J anchors on the r arm. Unassigned components can go on either. An X anchor connects y,z and avoids x,r. A Y anchor connects to y and avoids x,z and also r when r belongs with that pair. A J anchor connects to r avoiding the triple. A joint state needing some A labels can extend through the quartet. The pure states stay in the individual pieces. The B test exchanges A,B and x,y, hence uses the quartet xz | yr forced by Y.

**Merging the near A display.** Suppose X and J are present and the B anchors of every X and J are proper subsets of B. This holds, for instance, if B is conflict-free. Then the near A display gives a far display by merging the markers at q, whether or not Y is present.

To check this, fix one J. It has at least two states on B and therefore at most three states on A. Its triple occupies the subtree on x,y,z. Its A anchor is confined to the r branch at q. At most two pure A states of this J remain elsewhere, each projecting to one point of the subtree on x,y,z.

In an X or Y column with an A anchor, extend that anchor to q along this subtree. The old anchor contains y and at least one A label in the p branch of q. Choose one such label and follow the path from its projection to q. A competing pure state meeting the needed extension would have to project to two distinct points on the subtree, different from the chosen projection. Indeed a hull with just one projection stays in the single off-subtree branch there, by binarity. The competitor avoids q and stays in the p branch. Together with the chosen label this would need at least three projections there, impossible by the fixed J.

For any J anchor on the r arm, use a fixed X. Its x,r state occupies the whole arm, so its A states in that branch project singly to the arm. If yz has an A anchor, this is one of at most three A states and lies in the p branch. If yz is alone, at most two states touch A, since two states touch B and yz uses one more. Thus there are at most two projection points on the r arm, enough for the extension as in §3. The remaining joint states already occupy q when they need the merged marker. This proves the merge.

**When J is absent.** Every state avoiding z lies on one side of A+y versus B+x, including the states of i. Gluing the restrictions at z gives both placements differing only at z with y on A and x on B. They neighbor the two aligned placements and so permit both by the one-gap move. We use this either in a displayed omission or, by taxon minimality, on the full family.

The following two forms of the conflict test will be useful.

* If every X and Y has an anchored pair, no forcing quartet need be specified to detect a conflict. On A, use the median of x,y,r. Every X or Y contains x,r together and has its A anchor on the y branch. Every J has the triple together and its anchor on the r branch. All pure states avoid the median. This applies to any subset of the columns, and similarly on B.
* Suppose an all-A omission retains X,Y,J and at least five omissions of the full family admit all-B. For the columns retained in the all-A omission, B is conflict-free. Indeed each Y has at least two A states, by its anchor and the disjoint A anchor of J in the forced quartet. Use a specified Y for compression. If it has a B anchor, it has at most three B states and any conflict costs at most four columns including that Y. If xz is alone, it has at most two pure B states. Contract these cliques on B. A path between conflicting anchors needs at most one further link, so with the two endpoint columns and Y the cost is again at most four. Either way the presence of Y forces the B quartet, and the conflict would survive in an all-B omission. This is impossible.

In particular an omission as in the second item also admits all-B, by the near A merge and far B expansion. This settles the deferred case in §10. There the exceptional all-A display retains two distinct identities, one single reaching B and the other reaching A. Thus X and Y are both present, and J is required by gluing. All six other omissions admit all-B, so the conversion gives a contradiction.

### 12. Both aligned placements globally allowed

Every placement neighbors an aligned placement or is itself aligned. Thus every omission admits all-A or all-B. Let N_A,N_B be their respective counts. There is at least one omission admitting all-A but not all-B and at least one with the reverse property, by the merger cap. There must be at least two distinct identities of singles among the non-i columns, or two gaps could be copied.

First suppose all singles reaching B have the same identity, and likewise for A. Both classes must then be present and their identities must be distinct. Call them x and y, respectively. Thus we have the configuration of §11. Some J occurs by gluing.

**The two sides cannot both have conflicts.** Use the same J to compress a conflict on each side. If this column has a states on A and b on B then a + b ≤ 5. The union of the witnesses costs at most a + b + 1 ≤ 6. If it contains both X and Y, some omission retains both witnesses and both forced quartets, impossible. The witnesses together contain at least one X or Y, so if the cost is below six we can add the missing type. Thus the only issue is N = 7 and a union of size six missing a type, say X. There is exactly one X in the whole family.

Use this X instead for both compressions. If its pair yz is anchored, with a and b states on the two sides, the union again costs at most a + b + 1 ≤ 6. If yz is alone, contract the a pure state cliques of X on A. The cost on A is at most a + 2 including X, two endpoint columns and at most a − 1 links. Thus the combined cost is at most a + b + 2 ≤ 6, since yz uses one extra state. This new union includes X, so the only outstanding case is that it misses Y and there is exactly one Y. The unique X must have an anchored pair, since a conflict on A in the absence of Y requires an A anchor of X. Likewise the unique Y must have an anchored pair by the original conflict on B missing X. In this case no forcing quartet is needed for either conflict by §11, and even the original six-column union is impossible.

Say B is conflict-free. In any omission admitting all-A but not all-B, a J must remain by gluing. If any X also remains, the near A merge and the far B expansion give all-B. Thus there is a unique X and its omission e is the only one lacking all-B. This forces N = 7, and the six all-B admissions exhaust the merger cap for every gap. Hence omission e admits only all-A. Outside e and i the pair x,z is always together. This is the second form of §10 with u = y, v = x, w = z, a contradiction.

#### Nonconstant identities

Suppose instead that two different singles reach B. Their forced quartets are incompatible on A. Thus N_A ≤ 2 and N_B ≥ 5. All singles reaching A have one identity, if any. An all-A omission must leave some single reaching B and the survivors reaching B have only one identity. Its omitted column is a single of another identity reaching B.

Choose an omission e admitting all-A but not all-B. If two omissions lack all-B, they are exactly the two all-A omissions. In that case there are exactly two columns with singles reaching B, one of each identity. A third would have to agree separately with each of them in the two all-A omissions. Choose e leaving an identity reaching B different from the common identity reaching A, if the latter exists. This choice is possible since the two candidates have different identities.

If the surviving identities reaching A and B are both present and distinct, §11 gives all-B. Indeed we have X and Y, and either there is no J and gluing works, or the five-admission test applies. If they agree, then by our choice only one omission lacks all-B. Thus N = 7 and N_B = 6. The other two gaps in the surviving columns are always together. The omitted column e has a single of another identity reaching only B, since all singles reaching A agree. The six all-B admissions exhaust the merger cap, so e admits no placement putting any gap on B. Thus the second form of §10 applies.

It remains that no surviving single reaches A. The retained columns now have X with one identity x and no Y. Name the different single in e by y. Again there is a J by gluing. For any retained X and J, take an all-B display retaining both and e. The B labels with each of the two singles x and y are in distinct branches at the median of x,y,z, since each opposite pair occupies that median. The B anchor of J avoids the whole triple hull and cannot meet both branches. Thus the X and J anchors on B are proper. By §11 the near A display merges to a far A display.

We finish by expanding the far B display in omission e.

* If all X have yz alone, expand the far B marker into a pendant branch with r nearest the old B tree, then x, then a cherry y,z. Every X anchor can reach x while avoiding the cherry. Each J anchor reaches r while avoiding the triple. The other joint states can use the branch when needed.
* If all X have yz anchored, the conflict test of §11 needs no forcing quartet. Compress using an X. Its A anchor is disjoint from the A anchor of J by the all-A display. Thus it has at most three B states and a B conflict would cost at most four columns, contrary to N_B ≥ 5. Expansion works again.
* If both kinds of X occur, e is the only possible all-A omission since at least two columns with single x reaching B remain. Thus N_B = 6, N = 7, and e admits only all-A. If its single y reaches only B we have the second form of §10 with u = x, v = y, w = z. Otherwise y reaches both sides and xz is alone in e. Any B conflict among the retained columns compresses using an X with yz alone to at most four columns, since that X has at most three B states. Add e. An all-B admission can retain these at most five colors. Column e forces the quartet xz | yr, so the B test of §11 applies to the conflicting retained columns, impossible. Thus expansion works in this last case too.

This gives all-B in the chosen omission, a contradiction. All placements for three private gaps are now excluded.

### 13. Gap count

Let G be the total number of gaps and q the number of binary columns with at least one gap. The theorem supplies at least q gap incidences at taxa with multiplicity at least two. If a taxon has multiplicity d ≥ 2 it contributes d − 1 ≥ d/2 to the excess over the singleton cover. Thus, using the cover from §1 and the fact that columns outside q have at most two gaps,

    n ≤ G − ⌈q/2⌉ ≤ 2k + ⌊q/2⌋ ≤ ⌊5k/2⌋.

In particular n ≤ 20 at k = 8 and n ≤ 22 at k = 9. With c columns having three or more blocks this becomes n ≤ ⌊(5k − c)/2⌋.

### 14. Small supports for rooted conflicts

The rest of the argument sharpens this bound at eight and nine columns. It uses the rooted conflict formulation and the weak comparison for a three-block column from PR 358. We give the details since we also need to control the number of taxa witnessing each conflict.

Root at a taxon x, with all other labels below the vertex adjacent to x. A requirement (L,R) on disjoint sets of those other labels asks that a clade containing L avoid R. For an empty L take the requirement as vacuous. When x is in one block of a binary column, take L to be the other block and R the block of x with x removed. This gives exactly the display condition. With x initially a gap, try both assignments of x to a block, using a separating edge.

A **conflict** is a nonempty collection of requirements with connected intersection graph on their L sets and with their union Y meeting every corresponding R. Existence of a conflict is equivalent to failure of the requirements. Indeed in a display, clades for intersecting sets are nested, so one clade in the connected family contains Y, contradicting its R contact. Conversely, on any current label set D with at least two labels, put a clique on L ∩ D whenever R meets D. If this graph is connected, its contributing cliques give a conflict, since their union covers D. Otherwise split D into its components and recurse. At the first split where L would be separated, R is absent, so the current clade works. Singleton requirements work at a leaf. The construction can be resolved to a binary tree.

An ordinary requirement in this section has at most three labels outside L ∪ R, called gaps. A distinguished ordinary requirement has at most two gaps. We also allow the following optional exception. One three-block column T with x in its block A contributes two **weak requirements**, with L equal to B or C, its other blocks, and common R equal to A without x. A display requires both and also at least one of the two comparisons

    B avoids C,      C avoids B

where a comparison adds the block to be avoided to the R of the indicated requirement. Indeed two disjoint block hulls cannot both have their highest vertex in the other's clade. Conversely either avoidance separates the two hulls. Thus this test is exact, also if a block shrinks to one taxon.

Fix a conflict W minimal by inclusion of its vertices, that is, requirements. Put m = |W|. In every connected growth order of its L sets, the union grows strictly at each step after the first. A redundant vertex could be skipped, preserving the union and connectivity since its labels already belong to the connected prefix. This would preserve all remaining contacts. The same reasoning applies on any restricted label set still witnessing W, since a smaller conflict there would also be one on the original labels.

We have m ≤ 5. Delete a vertex leaving the intersection graph connected. When W contains a weak vertex, retain a vertex meeting the common R of T. This is possible by choosing a leaf of a spanning tree other than a specified vertex. In the remainder some surviving R misses the remaining union, by minimality. Its vertex j is ordinary. Growing this connected remainder from j introduces at least m − 2 labels outside both L and R of j, giving the bound.

Let S ⊆ Y be inclusion-minimal among sets still witnessing W, retaining connectivity and all contacts. Write h = |S|. Each L contains at least two labels of S, since a singleton there would be covered by a neighbor. Here m ≥ 2 by disjointness of L and R. Connected growth starting at any vertex gives

    m + 1 ≤ h,          2 ≤ |L ∩ S| ≤ h − m + 1.

Call a label of S a cut label if removing it disconnects the intersection graph on W restricted to S. Put d equal to their number and z = h − d. Each noncut label s can be assigned to a vertex j having R_j ∩ S = {s}, by minimality of S. The assigned vertices are distinct and at most one can be weak because the weak R sets agree. Thus z ≤ m.

Remove all d cut labels simultaneously, leaving p components on W. Adding back any one cut label joins at least two components even if added last. Hence d + 1 ≤ p ≤ m. Moreover adding a particular cut label first, it touches at most p − d + 1 components, since every further cut label has to reduce the component count by at least one. A noncut label meets only a single component. Consequently the sum M, over the p components, of the largest |L ∩ S| in each satisfies

    M ≤ z + d(p − d + 1).

**Support bounds.** We always have h ≤ 7. When W consists of ordinary vertices and includes a distinguished vertex i we have h ≤ 6.

To prove the first assertion suppose h ≥ 8. Then 3 ≤ d ≤ 4, z ≥ 4 and at least z − 1 assigned ordinary vertices have |L ∩ S| ≥ h − 4 ≥ 4. At least p − (m − z + 1) components contain such a vertex, so

    M ≥ 2p + 2(p + z − 6).

For d = 3 we have z = 5, giving M ≥ 4p − 2 but M ≤ 3p − 1. For d = 4 we have p = 5, giving M ≥ 16 but M ≤ 13.

For the second assertion take h = 7. Then 2 ≤ d ≤ 4 and z assigned vertices have |L ∩ S| ≥ 3. Thus M ≥ 3p − 5 + z. This exceeds the upper bound for d = 3 and for d = 4, where p = 5. For d = 2 all five vertices are assigned, the distinguished vertex has |L_i ∩ S| ≥ 4, and M ≥ 3p + 1 > 2p + 3, again impossible.

### 15. Taxa essential to a conflict

For an all-ordinary W with a distinguished vertex i as in §14, call a label critical if removing it from the **full** set of labels destroys W as a conflict. Every critical label lies in S. When assigning a critical noncut label s, choose a vertex j with R_j ∩ Y = {s}. Such a vertex exists since the graph remains connected on S without s, hence also on Y without s.

**Lemma.** If h = 6 and at least five labels are critical then L_i ⊆ S.

Suppose to the contrary that L_i contains some label of E = Y ∖ S. A vertex j with |L_j ∩ S| = 2 and R_j ∩ Y a singleton in S uses all three permitted gaps in S. It is ordinary, different from i, and L_j contains the whole of E. We will use this observation repeatedly. Since h ≤ 2m − 1 by §14, m is four or five.

**Five vertices.** Each L on S is an edge. They form a tree on the six labels by connectivity and the edge count. Each critical leaf is a noncut label, so its assigned edge j has L_j containing E. Any other vertex whose L meets E must have its edge meeting the edge of j. Indeed start connected growth on Y with j and then that vertex. Only four labels lie outside L_j in Y and all four succeeding vertices must enlarge the union. Two disjoint edges in these first two steps would add two labels in the second step alone.

Let b be the number of leaves. The assigned edges of critical leaves, at least b − 1 of them, and i are therefore pairwise incident. They have a common endpoint v in the tree. A vertex has degree at most b, by considering the leaves in its incident branches. Hence these edges exhaust all incident edges, and one leaf is noncritical. The label v is critical. But removing v on Y leaves the intersection graph connected, since all edges incident to v share a label of E. Thus R_j ∩ Y = {v} for some further vertex j. Its edge must meet i and a chosen leaf assignment by the same growth argument, so it too is incident to v. This contradicts either the exhausted degree or disjointness of L_j and R_j.

**Four vertices.** Each L on S has size two or three. Two sets of size three must share at least two labels. Sharing just one would violate strict growth starting at this pair. If disjoint they cover S, and some third set meets both by connectivity, again violating strict growth. Now d is two or three.

* For d = 2, all four vertices are assigned and |L_i ∩ S| = 3. Except possibly the vertex assigned to a noncritical noncut label, every vertex either has size three on S or has its L containing E. After either cut label is removed on Y all these vertices stay connected to i, by the two-label overlap or by the common exterior label. All R contacts survive since they are noncut labels on S. With no exception both cuts would be noncritical. With one exception both must be critical, but the single exceptional vertex cannot lose its last attachment on deletion of each of two distinct labels.
* For d = 3 we have p = 4. The cuts each touch two vertices and give the three edges of a tree on the four vertices. The other labels each belong to just one L on S. Summing the sizes gives nine, so just one vertex has size three and the others have size two. Three vertices are assigned. Call the unassigned one g. Only g can have a cut label as its sole R contact on Y.

For the latter case let δ be one if there is a noncritical noncut label and zero otherwise. At most 1 − δ cuts can be noncritical. A set of a vertices containing a common label of E in their L sets preserves connectivity on Y upon removal of any cut edge of the subtree spanning those vertices. This holds for at least a − 1 cut edges, since the common label reconnects the two parts. Any such cut which is critical must therefore be the sole R contact of g.

If i has size two, its R contains at least two labels of S. Hence g = i and none of the reconnected cuts can be critical. At least 2 − δ assigned vertices have size two and critical assigned label, so share an exterior label with i. This reconnects at least 2 − δ cuts, impossible.

If i has size three, all other vertices have size two. At least 2 − δ assigned vertices other than i share an exterior label with i. Thus a reconnected cut must be critical. If g = i there were at least 3 − δ such assigned vertices. If g differs from i its sole R contact on Y is a cut label, so its L also contains E. In either case at least 3 − δ cuts are reconnected. At least two would need to be the sole contact of g, impossible. This proves the lemma.

**Two opposite conflicts.** Suppose two minimal all-ordinary conflicts on the same label universe each include a distinguished vertex, with L and R exchanged between the two versions of that vertex. At most ten labels are critical for at least one of the two conflicts.

Indeed to reach eleven, one support S has size six with at least five critical labels. Its distinguished L is contained in S by the lemma. The opposite support must meet that L to make its distinguished R contact. Thus the supports intersect, so both have size six and at least five critical labels each. The lemma now applies to both. Both distinguished L sets have size at most three by the growth bound for h = 6 and m ≥ 4. But together they cover the universe except for at most two gaps, leaving at most eight labels.

### 16. Consequences at eight and nine columns

If all columns are binary and x is a private gap of i, try both assignments at x. Minimal conflicts in the two orientations include i since the other columns display. Its remaining gaps number at most two. Every taxon other than x is critical in at least one conflict, since a display after deleting that taxon permits one assignment. Thus n ≤ 11 by §15. With no private gap, n ≤ ⌊3k/2⌋ directly by the cover.

Suppose just one column T has three blocks and all others are binary. If there is no private gap in a binary column, at most two taxa have multiplicity one. Thus 2n ≤ 3k + 1. Otherwise take a private gap x in a binary column J. Use both assignments for J and the weak requirements of T at x, with A its block containing x.

In any assignment passing the weak test both comparisons of §14 must fail. A minimal conflict for each includes the strengthened vertex of T, and its whole union avoids A. Otherwise the same conflict would already fail the weak test. The other vertex of T must be absent since its R requires a contact with A. Consequently these two conflicts remain on the labels outside A, with T reduced to the opposite requirements (B,C) and (C,B). Take the same conflicts there. They retain minimality, since a proper conflict there would extend to one before restriction. They now satisfy §15, since the two gaps allowed for T are all that lie outside B ∪ C in this universe.

If both assignments passed weakly, deleting a taxon in A other than x preserves both failures for both assignments, contrary to taxon minimality. If neither passes weakly, one support of size at most seven for each assignment suffices, giving n ≤ 15 with x included. In the remaining case take a support of size at most seven for the weak failure. Deleting any label outside that support and x must destroy at least one of the two comparison conflicts in the other assignment. Such a label must lie outside A. Thus §15 gives at most ten further labels, and

    n ≤ 1 + 7 + 10 = 18.

Finally if the sole nonbinary column has at least four blocks then it has at most one gap, saving one in the bound 2k + ⌊q/2⌋ of §13. With two or more nonbinary columns the last bound of §13 suffices. In all cases we have

    k = 8  implies  n ≤ 19,         k = 9  implies  n ≤ 21.

At k = 8, equality n = 19 requires exactly two three-block columns with two gaps each and six binary columns with three gaps each. Indeed q must be six in the case with two or more nonbinary columns and all gap allowances must be attained. The excess over the cover is three. The six required nonprivate incidences in the binary columns must therefore be at three taxa of multiplicity two, one such incidence per binary column. Every other gap is private.

### 17. Two three-block columns

We extend the weak test in §14 to the case of two three-block columns T,U. If the root is a gap in such a column, first assign it to one of its blocks. This is possible in any display for some choice of block. Follow the path from the root to the first block hull it reaches, choosing a nearest block if the path branches. The two weak requirements of each column are then as before. For each three-block column the labels beyond the root are partitioned into its common R, its two disjoint L sets and at most two gaps.

**Lemma.** A failed weak test has a conflict with at most six vertices and a support of at most seven labels. If either three-block column has at most one remaining gap, five vertices suffice.

Choose W first to minimize m, then the number of ordinary vertices. Take S as in §14. Its counting arguments hold with at most two weak assignments among the z noncut labels.

Suppose m ≥ 6. No ordinary vertex can be assigned a noncut label, since this would require at least m − 2 gaps by |L ∩ S| ≤ h − m + 1. Thus z ≤ 2. Together with h ≥ m + 1 and d ≤ m − 1 we get h = m + 1 and z = 2. All L sets on S are edges of a tree as in §15. It is a path since only two labels are noncut. The two common R sets meet S just in the two end labels, one each. Both T and U occur.

Each of the four weak L sets meets S in at most two labels. This is clear for a selected vertex. For an unselected L of T, the path between any two labels of L on S can contain no ordinary edge. Otherwise remove that edge and add L. This reconnects both parts, including an isolated end label if needed, and preserves all contacts, contradicting the tie break. At an endpoint of this subpath the incident edge of the subpath must belong to U, since L is disjoint from the other L of T. There cannot be three labels of L along the path. The middle one would need two incident edges of U, whose L sets are disjoint. This proves the claim, and the same applies with T,U interchanged.

Counting S in T now gives h ≤ 1 + 2 + 2 + 2 = 7, and similarly in U. Therefore m = 6, h = 7 and both columns use both their gaps on S. In particular m ≥ 6 is impossible when either column has at most one remaining gap.

For m ≤ 5 suppose h ≥ 8. Again d is three or four. With at least z − 2 assigned ordinary vertices we have

    M ≥ 2p + 2(p + z − 7).

For d = 3 we have z = 5 and M ≥ 4p − 4 > 3p − 1, since p ≥ 4. For d = 4 we have p = 5, z ≥ 4 and M ≥ 6 + 2z > z + 8. Both violate the upper bound of §14. This proves the support bound.

For example, in the nineteen-taxon profile of §16, take any one of the twelve private gaps of binary columns as root. Both assignments of this root in its gap column cannot fail the two-column weak test. Otherwise two supports of at most seven labels and the root would account for all taxa. Also, whenever a merger of this gap permits six omissions, the corresponding seven-column minimal failure after the merger passes the weak test at this root. All its orientations in binary columns are fixed there, and a weak conflict would already prevent display in at most six columns.

### 18. Assignments forced by a common cell

Assume k = 8 and n = 19. Use the profile at the end of §16. There are six binary columns, each with two private gaps and one shared with exactly one other binary column. The two three-block columns T,U have only private gaps.

The twelve taxa private to binary columns all lie in intersections of blocks of T with blocks of U. At most five of the nine intersections are occupied. Indeed, in a joint display contract the three disjoint hulls of T, regarding each intersection of a U hull with a T hull as a single incidence. The bipartite intersection graph is a forest. To see this directly, a cycle would join consecutive T hulls by paths in distinct disjoint U hulls. After contracting the T hulls on the cycle these paths could not share an edge. This gives a closed walk without repeated edges in a tree.

Take an intersection containing at least three taxa private to binary columns. Write C for **all** such taxa in that intersection, A for their block of T and D for their block of U. Write V for the labels outside C.

For x in C consider the two assignments of x to a block of its binary gap column, rooting at x. By §17 at most one assignment fails the weak test for T,U. For any passing assignment every choice of the two comparisons must fail, by incompatibility of F. In any conflict witnessing such a failure, at least one strengthened vertex must have the union of the conflict missing its original weak R. Otherwise it already witnesses a weak failure. Thus this union misses A or D, in particular it misses **all of C**. The conflict remains on V for the corresponding rooted requirements.

Consequently the two assignments cannot both pass weakly. Otherwise deleting any one member of C other than x leaves both assignments impossible for all comparisons. Name the weakly failing assignment α_x and the other β_x. We have proved two facts.

1. Every display after deleting a single y in C makes all the assignments α_x for x in C other than y. In fact no separating edge can put such an x on its β_x side. Thus the assignments hold simultaneously even when several are in the same column.
2. For β_x, every choice of the comparisons has a conflict on V. Here x still determines the orientations but we have restricted the L and R sets to V.

Write F* for the family with all the assignments α_x made in their binary columns. In F* each binary column is complete on C. All deletions of one member of C display. At each root x in C a weak conflict persists in F* since the assignments only enlarge sets in the rooted requirements, keeping their orientations at x.

### 19. Projecting onto the hull of the common cell

For any C' ⊆ C with at least two members, call a binary column mixed on C' when its two blocks in F* both meet C'. For now form a graph on V with the following cliques.

* Use each of the two non-root blocks of T and U, meaning the blocks other than A and D respectively.
* For each binary column constant on C', use its block opposite C', restricted to V.

Denote the components by H(C'). In any display of F* with one label of C outside C' deleted, each such component projects to a single point on the hull of C'. Indeed each clique hull avoids that hull. For C' = C use the same observation with the components H(C) and the hull of the surviving C labels after deleting any y from C.

Each H(C) component touches at most one block of each binary column mixed on C. Delete a member of C leaving both blocks represented there, possible since |C| ≥ 3. If the component touched both blocks, their paths to their respective C labels would share its projection. The same conclusion holds for H({x,z}) and any column mixed on {x,z}, by deleting a third member of C.

For either of these choices C', project the mixed columns to the label set consisting of C' and one symbol for each component of H(C'). Give a component symbol the block it touches, leaving it a gap if it touches neither. We will use two observations about this operation.

**Projecting a display.** In a display with the relevant C labels present and with both sides of each tested mixed column meeting those labels, all the projected columns under test display. Use the hull of the relevant labels, attaching a leaf at the projection of each component. A block assigned to a component has a path from there to a label of that block on the hull. Thus the new block connections on the hull are already supported by the old ones. For H(C) this works on C without any one deleted member as long as the tested columns stay mixed on the surviving labels.

**Projecting a conflict.** For a root in C′ consider a conflict involving at least one mixed column. All other L sets are confined individually to components. This includes the L sets of T,U even with comparisons imposed. Replace component contacts by the corresponding symbols and drop the nonmixed vertices. This still gives a conflict on the mixed columns. Indeed each chain through the dropped vertices is in one component, preserving connectivity. Any R contact supplied by a dropped vertex is in a component reached by a retained L since the graph was connected. So each required R contact persists. This argument works on V alone when the original conflict is entirely on V. For C' = C it also works with C included, rooting at one of its labels and retaining the other C labels.

Apply the second observation to a weak conflict of F* rooted at x in C, using C' = C. There must be a mixed vertex since otherwise the union avoids C and the conflict survives deleting any other member of C. Hence the projected mixed columns are incompatible. We claim two of them already have all four intersections of their blocks occupied.

To prove this, group mixed columns according to the unordered split they induce on C. For any one group all its projected splits display after deleting a member of C leaving both sides represented there, by the first observation. Therefore the columns of this group can be linearly ordered along their common cut, consistently with all component symbols. Explicitly, distinguish one side as left. Take the separating edges in that display on the path from a surviving left label to a surviving right label. Their order, breaking ties arbitrarily, requires a component to the left of any edge at which it is left and to the right of any edge at which it is right. These requirements are consistent since the component is represented by a leaf. The deleted label does not change these requirements.

Suppose no pair had all four intersections occupied. Then the distinct splits on C are pairwise compatible. Construct their tree by fixing one label and nesting the sides away from it, since two such sides are disjoint or nested. Replace each edge of this construction by a subdivided path bearing the individual cuts of the corresponding group in the order just determined. Allow sufficient room between successive cuts. For any component symbol, the sides of the prescribed cuts are subtrees meeting pairwise. Within a group this is the order property. Across distinct groups each prescribed pair of sides already meets on C, since distinct compatible splits have three occupied intersections there and the symbol cannot fill the fourth. Pairwise meeting subtrees of a tree have a common point. For instance, root the tree and take the deepest of their nearest points to the root. Attach the symbol there. This constructs a joint display, a contradiction. The claimed pair exists.

### 20. Counting the gaps of a conflicting pair

Let j,k' be two projected mixed columns with all four intersections occupied. In this section use k' as a column name, with the family size still eight. Each member of C must be alone in its intersection **among the C labels**. Otherwise delete a repeated member. Both columns stay mixed and the four occupied intersections persist, contradicting the first observation of §19.

Thus |C| ≤ 4. If |C| = 4, some label outside C is active in both columns since each has at most three gaps. Its component duplicates a corner. Delete the C member of that corner. Both columns stay mixed and the four intersections persist, again impossible.

Hence |C| = 3. Name the two sides of each column 0 and 1 so that the C labels occur in

    11,    01,    10.

There is a component of H(C) in 00. None can occur in 11, since deleting the C member of 11 leaves both columns mixed. Nor can a component occur in 01. To see this, delete the C member of 01. The surviving C labels are on opposite sides of k' but together on side 1 of j. The components in 00 and 01 must project to different points of their path, since their k' contacts are opposite. Thus the j block 0, touching both components, meets this path used by block 1, impossible. Interchanging the columns excludes 10 too.

At least one member x of C originally had a gap in one of j,k'. Otherwise the three C labels and a common active exterior label would already give the four crossings in the original family, since every common active exterior label must be in 00. Choose names so x had its gap in j. In particular the side 1 of j on V touches only H(C) components lying **entirely in the gaps of k'**.

We show that at least two such all-gap components of k' exist, using the assignment β_x. Choose z in C on the other side of j from the assigned x. When x is assigned 0 choose z specifically in 11. Use the components H({x,z}), which are unions of components of H(C).

Take a display of F* after deleting the third C label. Root at x and choose the comparisons realized by this display. On V use these same comparisons but the assignment β_x. By §18 there is a conflict. It includes j since the display just chosen works on V for all other requirements. Project it as in §19, keeping just the columns mixed on {x,z}. The projection is valid with the reversed orientation of j, since on V its blocks are unchanged. We obtain a conflict on component symbols alone containing j. Before reversing j all these projected requirements display, by the first observation of §19 applied to the same display.

Take a minimal subconflict, which therefore still includes j. Its L set for j meets at least two component symbols, since a singleton could be deleted as a redundant vertex. Its R set meets at least one. In this reversed orientation L is the side of α_x and R is its opposite.

* If x was assigned 1, two distinct H({x,z}) components touch side 1 of j. Inside them take H(C) components touching this side. Both lie entirely in the gaps of k'.
* If x was assigned 0, both x,z are on side 1 of k'. Thus all of side 0 of k' in V is in one H({x,z}) component. Of the two components touching side 0 of j, at least one avoids that clique. Take an H(C) component inside it touching side 0 of j. It cannot touch side 1 of k' either, since 01 was excluded. This gives one component entirely in gaps of k'. A second one comes from the required contact with side 1 of j.

Finally k' has just three gaps in the original family, hence at most three in V. A singleton H(C) component among them must be the shared gap. Indeed these taxa are active in T and U. A label outside A or D would belong to a non-root clique of size at least two. A private gap of k' lying in both A and D would belong to C by its definition.

Thus the two components in the gaps of k' must be a singleton and a pair. The pair consists of the two private gaps of k'. They agree in every other column. For a mixed column this follows from the projection property. For a constant binary column, if either is in the opposite block from C, the entire block is in this component and has size at least two. The same argument works for the non-root blocks of T,U. So deleting one label and restoring it next to the other gives a display, since in k' both are singleton states. This last contradiction excludes n = 19 and proves n ≤ 18 for k = 8.

## Conclusion

Suppose a seven-local counterexample exists. Choose a minimum as in the setup. By N it has eight or nine columns. At nine columns Part F requires a ternary original, whereas Part L excludes one. Thus the minimum has **eight columns**. By G it has at least eleven taxa, and by M it has at most eighteen. The existence of an obstruction in that interval remains open in this argument.

## Appendix. Reproduction

Save the four blocks under the indicated file names in one directory. Use a C++20 compiler with assertions enabled and Python 3.10 or newer with no optimization flags. The Python programs need only the standard library.

    g++ -std=c++20 -O3 -DLABELS=9 bound10.cpp -o test9
    ./test9 control 0 24 10
    ./test9 weak
    g++ -std=c++20 -O3 bound10.cpp -o test10
    ./test10 weak
    python -I -B k9inc.py
    python -B k9incmove.py
    python -I -B k9clean.py

The output counts appear with each proof in Parts G, H and L. The second Python program imports the first.

### bound10.cpp

```cpp
// Finite check of five-state obstructions. C++20, use -DLABELS=9 for a smaller cross-check.
#include <algorithm>
#include <array>
#include <bit>
#include <cassert>
#include <chrono>
#include <cstdint>
#include <cstdio>
#include <cstdlib>
#include <map>
#include <numeric>
#include <string>
#include <set>
#include <vector>

using namespace std;
using Word = uint64_t;
#ifndef LABELS
#define LABELS 10
#endif
constexpr int N=LABELS;
static_assert(N == 9 || N == 10);
using Tree = array<int, N-3>;
using Perm = array<int, N>;
using Column = vector<int>;
using Bits = vector<Word>;
constexpr int taxa = (1<<N)-1, leaves = taxa>>1;  // root at leaf N-1
constexpr int WIDTH = N==10 ? 13 : N==9 ? 6 : 3;
constexpr int ntrees = N==10 ? 2027025 : N==9 ? 135135 : 10395;
using Row = array<Word, WIDTH>;

template<class F> void positions(Word bits, F f) {
    while (bits) {
        f(countr_zero(bits));
        bits &= bits - 1;
    }
}

template<class F> void positions(const Row& r, F f) {
    for (int j = 0; j < WIDTH; ++j)
        positions(r[j], [&](int i) { f(64*j + i); });
}

int count_bits(const Row& r) {
    int c = 0;
    for (Word x : r) c += popcount(x);
    return c;
}

bool subset(const Row& r, const Row& q) {
    for (int j = 0; j < WIDTH; ++j) if (r[j] & ~q[j]) return false;
    return true;
}

bool allows(int s, const Column& p) {
    int crosses = 0;
    for (int b : p) crosses += (b & s) && (b & ~s);
    return crosses <= 1;
}

bool displays(const Tree& t, const Column& p) {
    for (int s : t) if (!allows(s, p)) return false;
    return true;
}

// Build unordered rooted binary subtrees. The top clade is implicit.
// Attach the last label to the root of the subtree on the other labels.
vector<Tree> make_trees() {
    array<vector<vector<int>>, leaves+1> pool;
    for (int s = 1; s <= leaves; ++s) {
        if (has_single_bit(unsigned(s))) pool[s].emplace_back();
        for (int a = (s-1)&s; a > (s^a); a = (a-1)&s) {
            int b = s^a;
            for (auto& l : pool[a]) for (auto& r : pool[b]) {
                auto v = l;
                v.insert(v.end(), r.begin(), r.end());
                if (!has_single_bit(unsigned(a))) v.push_back(a);
                if (!has_single_bit(unsigned(b))) v.push_back(b);
                pool[s].push_back(move(v));
            }
        }
    }
    vector<Tree> result;
    for (auto& v : pool[leaves]) {
        assert(v.size() == N-3);
        Tree t;
        copy(v.begin(), v.end(), t.begin());
        sort(t.begin(), t.end());
        result.push_back(t);
    }
    assert(result.size() == ntrees);
    return result;
}

int image(int s, const Perm& perm) {
    int v = 0;
    positions(Word(s), [&](int i){ v |= 1 << perm[i]; });
    return v;
}
int split_image(int s, const Perm& perm) {
    int x = image(s, perm);
    return min(x, taxa^x);
}

struct Shape { Tree t; vector<Perm> group; };
vector<Shape> shapes(const vector<Tree>& trees) {
    set<Tree> unseen(trees.begin(), trees.end());
    assert(unseen.size() == trees.size());
    vector<Shape> result;
    while (!unseen.empty()) {
        Tree t = *unseen.begin();
        vector<Perm> group;
        Perm p;
        iota(p.begin(),p.end(),0);
        auto before = unseen.size();
        do {
            Tree u;
            for (int j = 0; j < N-3; ++j) u[j] = split_image(t[j],p);
            sort(u.begin(),u.end());
            unseen.erase(u);
            if (u == t) group.push_back(p);
        } while (next_permutation(p.begin(),p.end()));
        int fact=1;
        for (int i=2;i<=N;++i) fact*=i;
        assert((before-unseen.size())*group.size()==size_t(fact));
        result.push_back({t, move(group)});
    }
    assert(result.size()==(N==10 ? 11 : N==9 ? 6 : 4));
    return result;
}

// Group by the number of blocks, then by the sorted block sizes.
using Classes = map<vector<int>,vector<Column>>;
void make_columns(Classes& columns, Column& c, int left, int excess, int lower) {
    if (excess == 0) {
        if (c.size() >= 2) {
            vector<int> key = {int(c.size())};
            for (int b : c) key.push_back(popcount(unsigned(b)));
            sort(key.begin()+1,key.end());
            columns[key].push_back(c);
        }
        return;
    }
    for (int b = left; b >= lower; b = (b-1)&left) {
        int cost = popcount(unsigned(b))-1;
        if (cost <= 0 || cost > excess) continue;
        c.push_back(b);
        make_columns(columns,c,left^b,excess-cost,b+1);
        c.pop_back();
    }
}

Perm block_order(Column c) {
    sort(c.begin(), c.end(), [](int a, int b) {
        int x=popcount(unsigned(a)), y=popcount(unsigned(b));
        return x==y ? a<b : x<y;
    });
    int gaps = taxa;
    for (int b : c) gaps ^= b;
    c.push_back(gaps);
    Perm p;
    int pos = 0;
    for (int b : c) positions(Word(b),[&](int i){ p[pos++] = i; });
    assert(pos == N);
    return p;
}

using Tests = array<Row,leaves+1>;
using SplitImages = array<int,leaves+1>;
struct Record { Row row; int size; };
SplitImages relabel(const Column& original, const Column& p) {
    Perm a=block_order(original), b=block_order(p), perm;
    for (int j=0; j<N; ++j) perm[a[j]]=b[j];
    SplitImages im{};
    for (int s=1; s<=leaves; ++s) im[s]=split_image(s,perm);
    return im;
}

vector<Row> maximal_rows(vector<Record>& pool, int width) {
    sort(pool.begin(),pool.end(),[](const Record& x, const Record& y) {
        return x.size==y.size ? x.row<y.row : x.size>y.size;
    });
    vector<Row> maximal;
    if (pool.size()<=128) {
        for (auto& rec:pool)
            if (none_of(maximal.begin(),maximal.end(),[&](const Row& r){return subset(rec.row,r);}))
                maximal.push_back(rec.row);
        return maximal;
    }
    vector<vector<int>> posting(width);
    for (size_t i=0; i<pool.size(); ++i) {
        const Row& r=pool[i].row;
        if (i && pool[i-1].row==r) continue;
        int rare=-1;
        positions(r,[&](int j) {
            if (rare<0 || posting[j].size()<posting[rare].size()) rare=j;
        });
        if (rare<0 && !maximal.empty()) continue;
        bool dominated=false;
        if (rare>=0) for (int k : posting[rare])
            if (subset(r,maximal[k])) { dominated=true; break; }
        if (dominated) continue;
        positions(r,[&](int j) { posting[j].push_back(int(maximal.size())); });
        maximal.push_back(r);
    }
    return maximal;
}

// Generate one tree list per pivot profile, then relabel it.
// Each row records which companions that pivot display also displays.
vector<Row> frontier(const Tests& pass, int width, const SplitImages& im, const vector<Tree>& templates) {
    vector<Record> pool;
    pool.reserve(templates.size());
    for (const Tree& t : templates) {
        Row r=pass[im[t[0]]];
        for (int j=1;j<N-3;++j) {
            const Row& x=pass[im[t[j]]];
            for (int z=0;z<WIDTH;++z) r[z] &= x[z];
        }
        pool.push_back({r,count_bits(r)});
    }
    return maximal_rows(pool,width);
}

// Cluster recursion from #1478, chapter 4. Build the list of
// legal decompositions once per profile. All leaves use the same node.
struct Clusters {
    struct Node {
        int split;
        vector<pair<int,int>> choices;
        int count=0;
    };
    vector<Node> order{{0,{},1}};
    array<int,leaves+1> id;
    int build(int s,const Column& pivot) {
        if (has_single_bit(unsigned(s))) return 0;
        if (id[s]!=-2) return id[s];
        if (!allows(s,pivot)) return id[s]=-1;
        Node node{s,{}};
        for (int a=(s-1)&s;a>(s^a);a=(a-1)&s) {
            int l=build(a,pivot);
            if (l<0) continue;
            int r=build(s^a,pivot);
            if (r<0) continue;
            node.choices.emplace_back(l,r);
            node.count+=order[l].count*order[r].count;
        }
        if (!node.count) return id[s]=-1;
        id[s]=int(order.size());
        order.push_back(move(node));
        return id[s];
    }
    explicit Clusters(const Column& pivot) {
        id.fill(-2);
        int top=build(leaves,pivot);
        assert(top==int(order.size())-1);
    }
    vector<Row> compute(const Tests& pass, int width, const SplitImages& im) const {
        vector<vector<Row>> sets(order.size());
        sets[0].push_back(pass[leaves]);
        vector<Record> pool;
        for (int j=1; j<int(order.size()); ++j) {
            const auto& node=order[j];
            const Row& top=pass[im[node.split]];
            pool.clear();
            for (auto [l,r]:node.choices) {
                for (auto& a:sets[l]) for (auto& b:sets[r]) {
                    Row v;
                    for (int z=0;z<WIDTH;++z) v[z]=a[z]&b[z]&top[z];
                    if (v==top) {
                        sets[j].push_back(v);
                        goto done_cluster;
                    }
                    pool.push_back({v,count_bits(v)});
                }
            }
            sets[j]=maximal_rows(pool,width);
            done_cluster:;
        }
        return move(sets.back());
    }
};

// At depth d retain unhit rows and rows hit uniquely by each of the
// d selected companions. These sets are bit vectors indexed by row.
struct Search {
    const vector<Row>& rows;
    int n, words, goal;
    vector<Bits> support;
    vector<vector<Bits>> layer;
    uint64_t nodes=0;
    int deepest=0;
    Search(const vector<Row>& r, int width, int target):
        rows(r), n(int(r.size())), words((n+63)/64), goal(target),
        support(width,Bits(words)), layer(n+1) {}

    bool run() {
        for (int i=0;i<n;++i) positions(rows[i],[&](int j){
            support[j][i/64] |= Word(1)<<(i%64);
        });
        set<Bits> done;
        Row idle{};
        for (int j=0;j<int(support.size());++j) {
            int count=0;
            for (Word w : support[j]) count+=popcount(w);
            if (count>=goal-1 && count<n && done.insert(support[j]).second)
                idle[j/64]|=Word(1)<<(j%64);
        }
        layer[0].emplace_back(words,~Word(0));
        if (n%64) layer[0][0].back()=(Word(1)<<(n%64))-1;
        return branch(0,idle,n);
    }

    bool branch(int d, Row idle, int free_count) {
        ++nodes;
        deepest=max(deepest,d);
        if (free_count==0) return d>=goal;
        if (free_count+d<goal) return false;
        auto& cur=layer[d];
        auto& next=layer[d+1];
        if (next.empty()) next.assign(d+2,Bits(words));
        // Branch on the most constrained of the first few unhit rows.
        int limit=8, best=64*WIDTH+1;
        Row choice;
        for (int w=0;w<words && limit>0;++w) {
            Word bits=cur[0][w];
            while (bits && limit-->0) {
                const Row& r=rows[64*w+countr_zero(bits)];
                Row possible;
                for (int z=0;z<WIDTH;++z) possible[z]=idle[z]&~r[z];
                int ct=count_bits(possible);
                if (!ct) return false;
                if (ct<best) { best=ct; choice=possible; }
                bits &= bits-1;
            }
        }
        for (int z=0;z<WIDTH;++z) while (choice[z]) {
            int i=countr_zero(choice[z]);
            choice[z]&=choice[z]-1;
            idle[z]^=Word(1)<<i;
            const auto& pass=support[64*z+i];
            int remaining=0;
            for (int w=0;w<words;++w) {
                next[0][w]=cur[0][w]&pass[w];
                next[d+1][w]=cur[0][w]&~pass[w];
                remaining+=popcount(next[0][w]);
            }
            if (d+1+remaining<goal) continue;
            bool valid=true;
            for (int j=1;j<=d && valid;++j) {
                Word used=0;
                for (int w=0;w<words;++w)
                    used|=(next[j][w]=cur[j][w]&pass[w]);
                valid=used!=0;
            }
            if (valid && branch(d+1,idle,remaining)) return true;
        }
        return false;
    }
};

int main(int argc, char** argv) {
    string mode = argc>1 ? argv[1] : "weak";
    if (mode!="control" && mode!="weak") return 2;
    int goal = mode=="weak" ? 7 : 6;
    int first=argc>2 ? atoi(argv[2]) : 0;
    int last=argc>3 ? atoi(argv[3]) : 10000;
    int take=argc>4 ? atoi(argv[4]) : 0;
    auto start=chrono::steady_clock::now();
    auto seconds=[&](){ return chrono::duration<double>(chrono::steady_clock::now()-start).count(); };
    auto trees=make_trees();
    auto reps=shapes(trees);
    Classes pivots;
    Column c;
    make_columns(pivots,c,taxa,N-5,1);
    vector<vector<Tree>> templates(pivots.size());
    vector<Clusters> clusters;
    int h=0;
    for (const auto& [profile,cols] : pivots) {
        for (const Tree& t:trees) if (displays(t,cols[0])) templates[h].push_back(t);
        clusters.emplace_back(cols[0]);
        assert(clusters.back().order.back().count==int(templates[h].size()));
        printf("type %d sizes",h);
        for (int i=1;i<int(profile.size());++i) printf(" %d",profile[i]);
        printf(" columns %zu trees %zu\n",cols.size(),templates[h].size());
        ++h;
    }
    printf("n %d mode %s setup %.3f\n",N,mode.c_str(),seconds());
    fflush(stdout);
    long long total_orbits=0, total_hits=0;
    uint64_t total_nodes=0;
    int job=0;
    for (const auto& sh : reps) {
        array<Row,leaves+1> pass{};
        int width=0;
        auto add=[&](const vector<Column>& cols){
            for (auto& q:cols) if (displays(sh.t,q)) {
                assert(width<64*WIDTH);
                for (int s=1;s<=leaves;++s) if (allows(s,q))
                    pass[s][width/64]|=Word(1)<<(width%64);
                ++width;
            }
        };
        h=-1;
        for (const auto& [profile,cols] : pivots) {
            ++h;
            add(cols);
            int index=job++;
            if (index<first || index>=last) continue;
            set<Column> seen;
            int orbits=0, hits=0, maxrows=0, deepest=0;
            uint64_t nodes=0;
            for (auto& p:cols) {
                if (displays(sh.t,p) || seen.contains(p)) continue;
                for (auto& perm:sh.group) {
                    auto q=p;
                    for (auto& b:q) b=image(b,perm);
                    sort(q.begin(),q.end());
                    seen.insert(q);
                }
                auto im=relabel(cols[0],p);
                auto rows=clusters[h].compute(pass,width,im);
                if (!orbits || N==9)
                    assert(rows==frontier(pass,width,im,templates[h]));
                maxrows=max(maxrows,int(rows.size()));
                Search search(rows,width,goal);
                hits+=search.run();
                deepest=max(deepest,search.deepest);
                nodes+=search.nodes;
                if (++orbits==take) break;
            }
            total_hits+=hits;
            total_orbits+=orbits;
            total_nodes+=nodes;
            printf("job %d width %d pivots %d hits %d rows %d depth %d nodes %llu sec %.3f\n",
                index,width,orbits,hits,maxrows,deepest,(unsigned long long)nodes,seconds());
            fflush(stdout);
        }
    }
    printf("total pivots %lld hits %lld nodes %llu\n",total_orbits,total_hits,(unsigned long long)total_nodes);
    return mode!="control" && total_hits>0;
}
```

### k9inc.py

```python
"""Necessary incidence and omission checks for Part H. Python 3.10+."""
from collections import Counter
from functools import lru_cache
from itertools import combinations, combinations_with_replacement, product

A,B,C,G=range(4)
M=(A,B,C)
sides='ABCg','DEFg','XYZg'
def desc(z):
    return ' '.join(''.join(sides[i][x] for i,x in enumerate(t)) for t in z)

@lru_cache(None)
def rowok(s,n,m):
    nbrs=[{b for a,b in s if a==x and b!=G} for x in range(n)]
    if sum(len(r)>1 for r in nbrs)>1:return False
    for i,t in enumerate(nbrs):
        if len(t)>1 and m==3:
            for j in set(M)-t:
                if any(all(a==k for a,b in s if b==j) for k in range(n) if k!=i):return False
        for j in t:
            if (G,j) in s and all(len(u)==1 and j not in u and (k,G) not in s
                                  for k,u in enumerate(nbrs) if k!=i):
                return False
            if len(t)==m and any(k!=i and j in u and (k,G) in s for k,u in enumerate(nbrs)):
                return False
    return True

def compatible(s,n,m):
    return rowok(frozenset(s),n,m) and rowok(frozenset((v,u) for u,v in s),m,n)

def nsok(z,ms):
    if not all(any(s[h]==t and G not in s for s in z) or sum(s[h]==t for s in z)>=2
               for h,m in enumerate(ms) for t in range(m)):return False
    if len(z)<10 and not any(G not in s for s in z):return False
    return True

def subsets(seq):
    for n in range(len(seq)+1):
        yield from combinations(seq,n)

def incidence(h,k,m):
    # AD,AE,BD,CF are possibly repeated, then u,x,v,y are distinct labels.
    # X connects the A marker and Y the B marker. Exactly one reaches u.
    types=((A,A),(A,B),(B,A),(C,C))
    tokens=((C,G),(G,C),(h,G),(G,k))
    third=(2,) if m==3 else ()
    for u,only_y in product((0,1),(False,True)):
        if only_y and k!=1:continue
        side=1-u
        left=third if only_y else (0,)+third
        right=(1,)+third
        interior=(side,)+third
        possible=(third,left,right,interior if only_y else third)
        choices=((u,),interior+(G,) if only_y else (side,),
                 (left if h==A else right)+(G,),
                 (0,) if only_y else (left if k==1 else interior)+(G,))
        for blocks in product(*map(subsets,possible)):
            fixed=tuple((r,d,t) for (r,d),L in zip(types,blocks) for t in L)
            if only_y and blocks[0] and blocks[1]:continue
            missing={i for i in range(4) if not blocks[i]}
            for extra in product(*choices):
                free=5-m-extra.count(G)
                if free<len(missing):continue
                z0=fixed+tuple((r,d,t) for (r,d),t in zip(tokens,extra))
                if not only_y and not any(a==A and t==0 for a,b,t in z0):continue
                if not any(a==B and t==1 for a,b,t in z0):continue
                if not any(b==C and t==side for a,b,t in z0):continue
                for gaps in combinations_with_replacement(range(4),free):
                    if not missing.issubset(gaps):continue
                    z=tuple(sorted(z0+tuple(types[q]+(G,) for q in gaps)))
                    if not nsok(z,(3,3,m)):continue
                    if all(compatible(tuple((r[i],r[2]) for r in z),3,m) for i in (0,1)):yield z
def statebits(z,ms):
    def blocks(h,n):
        cores=tuple(sum(1<<i for i,r in enumerate(z) if r[h]==v) for v in range(n))
        return cores+tuple(1<<i for i,r in enumerate(z) if r[h]==G)
    return [blocks(h,n) for h,n in enumerate(ms)]

@lru_cache(None)
def choices(st,m):
    out=[]
    for middle in (M if m==3 else (G,)):
        for gaps in product(range(m),repeat=5-m):
            edges=tuple(st[u]+sum(st[m+j] for j,v in enumerate(gaps) if v==u)
                        for u in (M if m==3 else (0,)) if u!=middle)
            out.append(((middle,)+gaps,edges))
    return out

def clashes(e,d,w):
    return e&d and e&~d and d&~e and w&~(e|d)

def expos(e,v,p):
    return not (e&v or p&~e) or not (e&p or v&~e)

def capopts(z,m,heavy=True):
    # heavy means four selected A middles for i. Otherwise four D middles for j.
    ms=(3,3,m)
    w=(1<<len(z))-1
    ss=statebits(z,ms)
    cu=[choices(st,m) for st,m in zip(ss,ms)]
    keys={}
    def key(k):
        if k not in keys:keys[k]=1<<len(keys)
        return keys[k]
    gaps=[1<<i for i,r in enumerate(z) if G in r]
    holes=[0]+gaps+[x+y for x,y in combinations(gaps,2)]
    limbs=[st[h] for st,n in zip(ss,ms) for h in range(n)]
    @lru_cache(None)
    def edgeset(e):
        b=0
        def large(p):
            return p.bit_count()>=2 or p in limbs
        for g in holes:
            l=e&~g
            r=w&~(e|g)
            if large(l) and large(r):b|=key(('s',g,min(l,r)))
        for h in range(3):
            S=ss[h]
            n=ms[h]
            for i in range(n):
                if expos(e,S[i],sum(S[:n])-S[i]):b|=key((h,i))
        return b
    for h in range(3):
        for u in range(ms[h]):key((h,u))
    # Each bit is one split, endpoint or admissible merger.
    @lru_cache(None)
    def surf(E,omit):
        b=0
        for e in E:b|=edgeset(e)
        for i,n in enumerate(ms):
            if i==omit:
                if n==2 and b&key((i,0)):return None
                if n==3 and sum(bool(b&key((i,v))) for v in M)>=2:return None
                if i==int(not heavy) and b&(key((i,1))|key((i,2))):return None
                continue
            S=ss[i]
            for j in range(n,5):
                for v in range(n):
                    g=S[j]+S[v]
                    if all(any(expos(e,g,S[k]) for e in E) for k in range(n) if k!=v):
                        b|=key((i,j,v))
            for u,v in combinations(range(n,5),2):
                g=S[u]+S[v]
                if all(any(expos(e,g,S[k]) for e in E) for k in range(n)):
                    b|=key((i,u,v))
        return b if m==3 else b&~(key((2,0))|key((2,1)))
    def cond(i,j):
        L=[]
        for t,(p,E) in enumerate(cu[i]):
            row=[]
            for u,(q,D) in enumerate(cu[j]):
                if i==0 and j==1:
                    if p[0]!=A and q[0]!=A:continue
                    if not heavy and p[0]==A and q[0]==A:continue
                if not heavy and j==1 and any(expos(e,ss[j][q[0]],sum(ss[j][:3])-ss[j][q[0]]) for e in E):continue
                if (i==0 and (heavy or p[0]==A) or i==1 and not heavy) and any(expos(e,ss[i][p[0]],sum(ss[i][:3])-ss[i][p[0]]) for e in D):continue
                if not any(clashes(a,b,w) for a in E for b in D):
                    row.append(u)
            L.append(set(row))
        return L
    mat={(i,j):cond(i,j) for i,j in combinations(M,2)}
    def rows(omit):
        active=[q for q in M if q!=omit]
        out=set()
        def rec(T):
            if len(T)==len(active):
                if not heavy and omit in (0,1) and cu[active[0]][T[0]][0][0]==A:return
                E=tuple(sorted(set(v for i,t in zip(active,T) for v in cu[i][t][1])))
                b=surf(E,omit)
                if b is not None:
                    p=cu[0][T[0]][0][0] if 0 in active else G
                    out.add((p,b))
                return
            i=active[len(T)]
            opts=set(range(len(cu[i])))
            for j,t in zip(active,T):
                opts&=mat[j,i][t]
            for t in opts:rec(T+[t])
        rec([])
        return list(out)
    return [rows(o) for o in range(4)],keys

def witness(z,m,heavy=True):
    T,K=capopts(z,m,heavy)
    if not all(T):return False
    for nj,nk,extra in product(M,M,(A,) if heavy else (B,C)):
        R=[[b for a,b in T[0]],[b for a,b in T[1] if a==nj],[b for a,b in T[2] if a==nk]]
        cnt=[(2+int(v==A)+int(v==extra))-int(v==nj)-int(v==nk) for v in M]
        if not cnt[2]: continue
        cc=[[b for a,b in T[3] if a==v] for v in M]
        if not all(R) or any(q and not l for q,l in zip(cnt,cc)): continue
        groups=sorted(((l,q) for l,q in zip(cc,cnt) if q),key=lambda l:len(l[0]))
        def merge(c,b):
            return [c[0]|b]+[v|(u&b) for u,v in zip(c,c[1:])]
        # C[d-1] marks events in at least d of the six common omissions.
        # Try the three special omissions once the six have been selected.
        def finish(C):
            g,h,j=C[3:]
            L=sorted(([b for b in l if not j&b] for l in R),key=len)
            if not L[0]:return False
            for x in L[0]:
                for y in L[1]:
                    if h&x&y:continue
                    bad=(h&(x|y))|(g&x&y)
                    if any(not b&bad for b in L[2]):return True
            return False
        def tail(n,C):
            if n==len(groups):return finish(C)
            F,q=groups[n]
            for chosen in combinations_with_replacement(F,q):
                nc=C
                for b in chosen:nc=merge(nc,b)
                if any(all(b&nc[5] for b in l) for l in R):continue
                if tail(n+1,nc):return True
            return False
        if tail(0,[0]*6):return (nj,nk)
    return False

def check_shape(z,h,k,m,heavy):
    # One indicated clade must be present in every common placement.
    assert m==2 and h==B
    st=statebits(z,(3,3,m))
    branch=st[0][1] if (B,A,1) in z else st[1][1]
    w=(1<<len(z))-1
    outside=w^branch
    assert all(G in t or branch>>i&1 for i,t in enumerate(z))
    assert outside.bit_count() in (6,7)
    opts,key=capopts(z,m,heavy)
    patterns=set()
    for _,bits in opts[3]:
        cuts={e[2] for e,v in key.items() if v&bits and e[:2]==('s',0)}
        assert min(outside,branch) in cuts
        marked={u if not u&branch else w^u for u in cuts}
        assert all(not e&branch for e in marked)
        marked.remove(outside)
        assert len(marked)==4 and all(2<=e.bit_count()<outside.bit_count() for e in marked)
        if outside.bit_count()==7:
            xy=st[0][3]|st[0][4]
            assert not xy&branch
            assert all(e&xy in (0,xy) and e!=xy for e in marked)
        patterns.add(tuple(sorted(marked)))
    assert 1<=len(patterns)<=3

def certify():
    if not __debug__:raise RuntimeError('Use Python without -O.')
    for h,k in product((A,B),(1,2)):
        count=Counter()
        for m in (2,3):
            rows=set(incidence(h,k,m))
            count[m]=len(rows)
            for z in rows:
                for heavy in (True,False):
                    if witness(z,m,heavy):
                        check_shape(z,h,k,m,heavy)
                        count[heavy,m]+=1
        print('AB'[h]+'DEF'[k],count[2],count[3],
              *(count[t,m] for t,m in product((True,False),(2,3))),flush=True)

def symmetric(h,m):
    # (A,D), (C,F) or the common gap. Orient with selected A count four.
    # X and Y touch actual A and B. One reaches x, the other u.
    types=((A,A),(A,B),(B,A),(C,C))
    tokens=((C,G),(G,C))+(((G,G),) if h==G else ((h,G),(G,h)))
    third=(2,) if m==3 else ()
    for u in (0,1):
        side=1-u
        left=(0,)+third
        right=(1,)+third
        possible=(third,left,right,third)
        if h==C:
            extraopts=((u,),(side,),(u,)+third+(G,),(side,)+third+(G,))
        elif h==A:
            extraopts=((u,),(side,),left+(G,),tuple(range(m))+(G,))
        else:
            extraopts=((u,),(side,),tuple(range(m))+(G,))
        for blocks in product(*map(subsets,possible)):
            fixed=tuple((r,d,t) for (r,d),L in zip(types,blocks) for t in L)
            missing={i for i in range(4) if not blocks[i]}
            for extra in product(*extraopts):
                free=5-m-extra.count(G)
                if free<len(missing):continue
                z0=fixed+tuple((r,d,t) for (r,d),t in zip(tokens,extra))
                if not any(a==A and t==0 for a,b,t in z0):continue
                if not any(a==B and t==1 for a,b,t in z0):continue
                for gaps in combinations_with_replacement(range(4),free):
                    if not missing.issubset(gaps):continue
                    z=tuple(sorted(z0+tuple(types[q]+(G,) for q in gaps)))
                    if not nsok(z,(3,3,m)):continue
                    if all(compatible(tuple((r[i],r[2]) for r in z),3,m) for i in (0,1)):yield z

def symmetric_certify():
    for h in (A,C,G):
        out=[]
        for m in (2,3):
            rows=set(symmetric(h,m))
            out.append(len(rows))
            for z in rows:assert not witness(z,m,True),(h,m,desc(z))
        print('ABCg'[h]+'DEFg'[h],*out,flush=True)

if __name__=='__main__':
    certify()
    symmetric_certify()
```

### k9incmove.py

```python
"""Additional necessary tests for the final two positions in Part H."""
from itertools import product, permutations, combinations, combinations_with_replacement
from functools import lru_cache
from k9inc import (A,B,C,G,M,nsok,compatible,subsets,choices,statebits,
                   clashes,expos,symmetric,witness)


def baser(h):
    return ((A,A),(A,B),(B,A),(C,C),(C,G),(G,C))+(((G,G),) if h==G else ((A,G),(G,A)))


def grouper(h):
    # 0,1,2 stand for F,u,y. 3,4 stand for A,B.
    return (3,3,4,0,1,0)+((2,) if h==G else (3,2))


def excluded(z,a,b):
    rows=frozenset((r[a],r[b]) for r in z)
    e=[(u,v) for u,v in rows if G not in (u,v)]
    sp=[(u,v) for u,v in e if any(s==u and t!=v for s,t in e) and any(s!=u and t==v for s,t in e)]
    if not sp:return False
    A,D=sp[0]
    off=[(s,t) for s,t in e if s!=A and t!=D]
    if not off:return False
    # Previously classified crossing pair
    if (G,G) in rows:return False
    C,F=off[0]
    return not ((A,G) in rows and (G,D) in rows or all(s==C or t!=G for s,t in rows) and all(t==F or s!=G for s,t in rows))


def admissible(z,m):
    return m==2 or not any(excluded(z,a,2) for a in (0,1))


def forms(h,m,first,second):
    """The first and second blocks must meet exactly the named groups."""
    types=baser(h)
    groups=grouper(h)
    def side(g):
        return (0,) if g in first else (1,) if g in second else ()
    for which in ((0,3,4) if m==3 else (5,)):
        # The third block, if any, lies in A, B, or the remaining part.
        possible=[side(g)+((2,) if (g if g>=3 else 0)==which else ()) for g in groups]
        tails=[side(g) if g in (1,2) and side(g) else s+(G,)
               for s,g in zip(possible[4:],groups[4:])]
        for blocks in product(*[subsets(s) for s in possible[:4]]):
            missing={i for i,t in enumerate(blocks) if not t}
            if len(missing)>5-m:continue
            for extra in product(*tails):
                free=5-m-extra.count(G)
                if free<len(missing):continue
                fixed=blocks+tuple((s,) for s in extra)
                if not all(any(g==u and 0 in a for g,a in zip(groups,fixed)) for u in first):continue
                if not all(any(g==u and 1 in a for g,a in zip(groups,fixed)) for u in second):continue
                z0=tuple(t+(u,) for t,T in zip(types,fixed) for u in T)
                for gaps in combinations_with_replacement(range(4),free):
                    if not missing.issubset(gaps):continue
                    z=tuple(sorted(z0+tuple(types[q]+(G,) for q in gaps)))
                    if not nsok(z,(3,3,m)) or not admissible(z,m):continue
                    if all(compatible(tuple((r[i],r[2]) for r in z),3,m) for i in (0,1)):yield z


def sidepairs(h,L,U,m,alt):
    # X reaches marker L and projection U, one of F/u. Y reaches y and
    # either the other projection (alt=0) or opposite marker (alt=1).
    return forms(h,m,(3+L,U),(2,4-L if alt else 1-U))


def tied(h,L,U,m):
    # y and V=1-U project together on the side of the opposite marker.
    for contact in ((U,),(3+L,),(U,3+L)):
        yield from forms(h,m,(4-L,)+contact,(2,1-U))


def flip(z):
    return tuple(sorted((d,r,s) for r,d,s in z))


@lru_cache(None)
def twin(t,U,V):
    if G in t:
        assert len(U)==len(V)==1
        return ((t+(U[0],V[0]),),)
    ug,vg=U.count(G),V.count(G)
    A,B=set(U)-{G},set(V)-{G}
    out=[]
    for r in range(min(ug,vg)+1):
        for u,v in product(combinations_with_replacement(B,ug-r),combinations_with_replacement(A,vg-r)):
            for w in subsets(tuple(product(A,B))):
                if not all(x in v or any(x==j for j,k in w) for x in A):continue
                if not all(x in u or any(x==k for j,k in w) for x in B):continue
                out.append(tuple(t+st for st in w+tuple((G,y) for y in u)+tuple((x,G) for x in v)+((G,G),)*r))
    return tuple(out)


def joined(h,U,V,m,n):
    assert h!=C
    def tag(Z,t):return tuple(z for x,y,z in Z if (x,y)==t)
    pieces=[twin(t,tag(U,t),tag(V,t)) for t in baser(h)]
    for T in product(*pieces):
        z=sum(T,())
        if not nsok(z,(3,3,m,n)):continue
        if not compatible(tuple(r[2:] for r in z),m,n):continue
        if m==n==3 and excluded(z,2,3):continue
        yield z


def sideset(h):
    for L,U,m,alt in product((0,1),(0,1),(2,3),(0,1)):
        for z in set(sidepairs(h,L,U,m,alt)):
            yield (L,U,m,alt,z)


def shifted():
    # Same helper normalized X=Q+x, Y=u+y, Z=R
    base=((0,0,G),(0,1,0),(1,0,2),(2,2,G),(2,G,1),(G,2,0),(G,G,1))
    groups=(3,3,4,0,1,0,2)
    for m in (2,3):
        for direct in (True,False):
            for where in ((0,3,4) if m==3 else (5,)):
                def allowed(g):
                    if g==2:return (0,)
                    s=(0,) if g==4 else (1,) if g<2 or direct else ()
                    return s+((2,) if (g if g>=3 else 0)==where else ())+(G,)
                seq=[allowed(g) for g in groups]
                for Q in subsets(seq[1][:-1]):
                    for R in subsets(seq[2][:-1]):
                        if 0 not in R:continue
                        for p,s,u,x in product(*(seq[i] for i in (0,3,4,5))):
                            if direct and p!=1 and 1 not in Q:continue
                            if not direct and u!=1:continue
                            if not direct and s!=1 and x!=1:continue
                            if direct and 1 not in (s,u,x):continue
                            left=5-m-(p,s,u,x).count(G)
                            for q in range(left+1):
                                r=left-q
                                arr=((p,),Q+(G,)*q,R+(G,)*r,(s,),(u,),(x,),(0,))
                                if any(len(t)<2 and (not t or t[0]==G) for t in arr[1:3]):continue
                                z=tuple(t+(w,) for t,F in zip(base,arr) for w in F)
                                if not nsok(z,(3,3,3,m)):continue
                                if m==3 and any(excluded(z,a,3) for a in range(3)):continue
                                if not all(compatible(tuple((t[a],t[3]) for t in z),3,m) for a in range(3)):continue
                                yield z,m,direct


def rapid(z,ms,task=None):
    # task entries give a retained helper index and a host of y in a
    # required C-middle (first entry) or F-middle (second entry) display.
    # A further index in a task must be retained in the same display.
    n=len(ms)
    st=statebits(z,ms)
    cu=[choices(s,m) for s,m in zip(st,ms)]
    w=(1<<len(z))-1
    gaps=[1<<i for i,r in enumerate(z) if G in r]
    holes=[0]+gaps+[x+y for x,y in combinations(gaps,2)]
    limbs=[st[i][h] for i,m in enumerate(ms) for h in range(m)]
    keys={}
    def bit(t):
        if t not in keys:keys[t]=1<<len(keys)
        return keys[t]
    # edge demands for merger events, one lane per state to avoid
    req=[[] for _ in M]
    relevant=[0]*n
    for i,m in enumerate(ms):
        s=st[i]
        for a in range(m,5):
            for b in (*range(m),*range(a+1,5)):
                k=bit((i,a,b))
                relevant[i]|=k
                rivals=[p for p in range(m) if p!=b]
                for j in M:req[j].append((s[a]|s[b],s[rivals[min(j,len(rivals)-1)]],k))
    ends=[[bit((i,u)) for u in range(m)] for i,m in enumerate(ms)]
    # Binary endpoints are used to rule out restoring the omitted column only.
    bans=sum(sum(v) for v in ends if len(v)==2)
    @lru_cache(None)
    def edge(e):
        b=0
        for g in holes:
            l=e&~g
            r=w&~(g|e)
            if (l.bit_count()>1 or l in limbs) and (r.bit_count()>1 or r in limbs):b|=bit(('s',g,min(l,r)))
        for i,m in enumerate(ms):
            S=st[i]
            tot=sum(S[:m])
            for a in range(m):
                if expos(e,S[a],tot-S[a]):b|=ends[i][a]
        f,g,h=(sum(b for v,r,b in row if expos(e,v,r)) for row in req)
        return b,f,g,h
    def add(p,q):return tuple(a|b for a,b in zip(p,q))
    meta=[]
    for i,opts in enumerate(cu):
        arr=[]
        for c,E in opts:
            es=edge(E[0])
            if len(E)==2:es=add(es,edge(E[1]))
            arr.append(es)
        meta.append(arr)
    @lru_cache(None)
    def bad(e,f):
        return clashes(e,f,w)
    def matrices(i,j):
        matrix=[]
        for t,(p,E) in enumerate(cu[i]):
            row=0
            for u,(q,D) in enumerate(cu[j]):
                if i==0:
                    if j==1 and p[0]!=0 and q[0]!=0:continue
                    if meta[j][u][0]&ends[0][p[0]]:continue
                if not any(bad(v,y) for v in E for y in D):row|=1<<u
            matrix.append(row)
        return matrix
    mat={(i,j):matrices(i,j) for i,j in combinations(range(n),2)}
    def choiceset(omit):
        active=[i for i in range(n) if i!=omit]
        out=set()
        chosen=[-1]*n
        def visit(d,mask):
            if d==len(active):
                b,f,g,h=mask
                if omit<n:
                    if sum(bool(b&v) for v in ends[omit])>=ms[omit]-1:return
                    if omit==0 and b&(ends[0][1]|ends[0][2]):return
                    b|=(f&g&h)&~relevant[omit]
                else:b|=f&g&h
                b&=~bans
                p=cu[0][chosen[0]][0] if omit!=0 else (3,)
                q=cu[1][chosen[1]][0] if omit!=1 else (3,)
                flags=3 if not task else 2 if len(task)==1 else 0
                if task and omit not in (0,1):
                    for i,(idx,dest,*also) in enumerate(task):
                        if omit not in also and omit!=idx and (p,q)[i][0]==2 and not b&ends[i][2]:
                            yy=next(1<<a for a,r in enumerate(z) if r[0]==3 and r[1]!=2)
                            if (p,q)[i][st[i].index(yy)-2]==dest:flags|=1<<i
                out.add((p[0],b,flags))
                return
            i=active[d]
            opts=(1<<len(cu[i]))-1
            for j in active[:d]:opts&=mat[j,i][chosen[j]]
            while opts:
                v=opts&-opts
                opts-=v
                t=v.bit_length()-1
                chosen[i]=t
                visit(d+1,add(mask,meta[i][t]))
        visit(0,(0,)*4)
        return list(out)
    return [choiceset(i) for i in range(n+1)],keys


def viable(T):
    n=len(T)-1
    if not all(T):return []
    good=[]
    # jj lists the i middles in the other specified single omissions.
    for jj in product(M,repeat=n-1):
        cnt=[4-jj.count(0),2-jj.count(1),2-jj.count(2)]
        if min(cnt)<0:continue
        R=[(1,[(b,f) for a,b,f in T[i] if i==0 or a==jj[i-1]]) for i in range(n)]
        R+=[(cnt[h],[(b,f) for a,b,f in T[n] if a==h]) for h in M if cnt[h]]
        # The q identical domains in a class have the same mandatory
        # event mask. Recompute those masks after each domain change.
        while all(L for q,L in R):
            masks=[0]*7
            src=[[],[]]
            must=[]
            for k,(q,L) in enumerate(R):
                b=L[0][0]
                for e,f in L:b&=e
                for bit in range(2):
                    if any(f>>bit&1 for e,f in L):src[bit].append(k)
                must.append(b)
                for j in range(q):
                    masks=[masks[0]|b]+[v|(u&b) for u,v in zip(masks,masks[1:])]
            if masks[6] or not all(src):break
            new=[]
            for k,(q,L) in enumerate(R):
                f=sum(1<<p for p in range(2) if src[p]==[k]) if q==1 else 0
                bad=masks[5]&~must[k]
                new.append((q,[(b,g) for b,g in L if not b&bad and g&f==f]))
            if new==R:
                good.append((jj,R))
                break
            R=new
    return good


def same(z,w):
    return any(tuple(sorted((i,j,p[t]) for i,j,t in z))==w
               for p in (r+(G,) for r in permutations(M)))


def test_tie(h,L,U,m,z,transposed=False):
    # Test a second helper blocking the move of y to the nearer marker.
    # In the common-gap case invoke this only when y coincides with u.
    assert h==A or U==0
    count=0
    for n in (2,3):
        for w in set(tied(h,L,U,n)):
            for q in joined(h,z,w,m,n):
                count+=1
                if h==A:
                    tasks=((2,2,3),)
                elif transposed:
                    tasks=((2,2),(2,2,3))
                    q=tuple((b,a,c,d) for a,b,c,d in q)
                else:
                    tasks=((2,2,3),(2,2))
                assert not viable(rapid(q,(3,3,m,n),tasks)[0])
    return count


def supports():
    # After excluding ordinary doubles and separated interior placements,
    # take the residual blockers for the C and transposed F witnesses.
    rows=list(sideset(G))
    extra=0
    base=((0,0,G),(0,1,0),(1,0,2),(2,2,G),(2,G,1),(G,2,0),(G,G,1))
    together=0
    count=0
    kept=0
    for L,U,m,t,z in rows:
        for R,V,n,r,w in rows:
            w=flip(w)
            if m==n and same(z,w):
                together+=1
                if t or r:
                    assert t and r and U!=V
                    if U==0:extra+=test_tie(G,L,U,m,z)
                    else:extra+=test_tie(G,R,V,n,flip(w),True)
                else:
                    assert m==3
                    assert ((L,U,R,V)==(0,0,1,1) and same(z,base)
                            or (L,U,R,V)==(1,1,0,0) and same(z,flip(base)))
            for q in joined(G,z,w,m,n):
                # If both helper partitions coincide they are redundant.
                if all(all(len({row[s] for row in q if row[b]==k})==1
                           and not any(row[s]==G for row in q if row[b]==k)
                           for k in range(o)) for s,b,o in [(2,3,n),(3,2,m)]):continue
                count+=1
                tasks=((2,2 if t else 1-L),(3,2 if r else 1-R))
                T,K=rapid(q,(3,3,m,n),tasks)
                for middles,groups in viable(T):
                    kept+=1
                    # Three common A middles and two common B middles.
                    assert middles==(2,0,2)
                    assert groups[4][0]==3 and groups[5][0]==2
                    p,Q,Bpart=[sum(1<<j for j,row in enumerate(q) if row[:2]==tag)
                               for tag in ((A,A),(A,B),(B,A))]
                    assert p.bit_count()==1 and Bpart.bit_count()==2
                    assert all(G in row for row in q if row[:2] in ((A,A),(B,A)))
                    wmask=(1<<len(q))-1
                    def check(g,required):
                        for e in required:
                            b=K[('s',0,min(e,wmask^e))]
                            assert all(b&bits for bits,f in groups[g][1])
                    check(4,(p|Q|Bpart,p|Bpart,Bpart))
                    check(5,(p|Q|Bpart,p|Q,Q))
    print('Two orientations',together,extra,count,kept)
    assert (together,extra,count,kept)==(8,10,127,2)
    assert not list(shifted())


def main():
    if not __debug__:raise RuntimeError('Use Python without -O.')
    # Also check the transposed orientation with only three selected
    # nonendpoint displays at its first core.
    for m in (2,3):
        for z in set(symmetric(G,m)):assert not witness(z,m,False)
    for h in (A,G):
        rows=list(sideset(h))
        exterior=interior=ties=0
        for L,U,m,t,z in rows:
            if h==A and t==0:
                exterior+=1
                assert not viable(rapid(z,(3,3,m),((2,1-L),))[0])
            if h==A and t==1:ties+=test_tie(h,L,U,m,z)
            if L!=0:continue
            for R,V,n,r,w in rows:
                if R!=1 or U==V:continue
                for q in joined(h,z,w,m,n):
                    interior+=1
                    assert not viable(rapid(q,(3,3,m,n),((2,2),))[0])
        print('AD' if h==A else 'gg',len(rows),exterior,interior,ties,flush=True)
    supports()


if __name__=='__main__':
    main()
```

### k9clean.py

```python
"""Finite check for a ternary center with all pure core cuts available.
Run as python -I -B k9clean.py. See Part L for the proof.
"""
from collections import Counter
from functools import cache as memo
from itertools import product, permutations, combinations_with_replacement, combinations, chain

core=1,2,4
abc=range(3)
def sec(p):return p//9,(p//3)%3,p%3

def sum_or(xs):
    a=0
    for x in xs:a|=x
    return a
def bit_indices(s):
    while s:
        yield (s&-s).bit_length()-1
        s&=s-1
def helpers():
    for n in (2,3):
        for b in combinations_with_replacement([s for s in range(1,32) if s&7 or s==24],n):
            if any(sum(bool(s&k) for s in b)>1 for k in (8,16)):continue
            if sum((s&7).bit_count()>1 for s in b)>1:continue
            if sum(sum(bool(s&e) for s in b)>1 for e in core)>1:continue
            for g in combinations_with_replacement(core+(8,16),5-n):
                if any(sum(bool(s&k) for s in b+g)!=1 for k in (8,16)):continue
                if any(not any(s&k for s in b) and g.count(k)<2 for k in core):continue
                yield b,g
def rows(b,g):
    return [(r,a) for r,s in enumerate(b+g) for a in range(5) if s&1<<a]
def cuts(S,n):
    for p in range(27 if n==3 else 8):
        m,x,y=sec(p) if n==3 else (0,None,None)
        gaps=(x,y) if n==3 else (p//4,p//2%2,p%2)
        full=list(S[:n])
        for t,d in enumerate(gaps):
            full[d] |= S[n+t]
        yield tuple(s for k,s in enumerate(full) if k!=m)
def edge_compatible(a,b,w):
    return not (a&b and a&~b and b&~a and w&~(a|b))
def separated(a,b,edges):
    return any((not a&e and not b&~e) or (not b&e and not a&~e) for e in edges)
def tags(S,n,edges):
    """Gap-mergers, leaf admissions from selected edges."""
    ev=set()
    if n==3:
        for k in abc:
            if separated(S[k],S[(k+1)%3]|S[(k+2)%3],edges):
                ev.add(('l',k))
    for i in range(5-n):
        for k in range(n):
            if all(separated(S[k]|S[n+i],S[j],edges) for j in range(n) if j!=k):
                ev.add((i,k))
    return frozenset(ev)

def transpose(b):
    return tuple(sum(1<<j for j,v in enumerate(b) if v&1<<k) for k in range(5))
def support(z,n):
    return tuple(sorted(z[:n])),tuple(sorted(z[n:]))
def change(s,p):
    return sum(p[t] for t in bit_indices(s))
def local(b,g):
    """Consequences of pure availability and absence of crossing adjacencies."""
    if any(sum(bool(s&h and s&~h) for s in b)>1 for h in core):
        return False
    if len(b)==3:
        if any(k&F&E and F&(7-k) and H&(7-k)
               for k in core for F,E,H in permutations(b)):
            return False
        if any((u|t) in b and ((7-u)|(24-t)) in b and u in g and
               any(k in g for k in core if k!=u)
               for u in core if u in b for t in (8,16)):
            return False
    return True

def pairtest(a):
    """No admission event is forced throughout seven joint omissions."""
    b,g=a
    if not local(b,g):return False
    n=len(b)
    if n==3 and not local(*support(transpose(b+g),3)):return False
    r=rows(b,g)
    w=(1<<len(r))-1
    V=tuple(sum(1<<j for j,(z,t) in enumerate(r) if z==i) for i in range(5))
    U=tuple(sum(1<<j for j,(z,t) in enumerate(r) if t==i) for i in range(5))
    n=len(b)
    # A row H touching every w-block prevents a w-gap in any
    # other i-block K which touches a w-block, for binary w.
    if n==2:
        for s in U[:3]:
            if all(e&s for e in V[:2]) and any(t!=s and t&sum(V[:2]) and t&sum(V[2:]) for t in U[:3]):
                return False
    eu=ev=None
    for x,y in product(cuts(U,3),cuts(V,n)):
        if all(edge_compatible(d,e,w) for d in x for e in y):
            a=tags(U,3,x+y)
            b=tags(V,n,x+y)
            eu=a if eu is None else eu&a
            ev=b if ev is None else ev&b
            if not eu and not ev:return True
    return False
def binary(a):
    """Three-cell restriction for two binary helpers."""
    return not any(a[i]&3==3 and a[1-i]&3 and a[1-i]&28 for i in range(2))
def trees(u):
    for e in u:
        rest=[s for s in u if s!=e]
        for a in rest[1:]:yield rest[0]+a,sum(rest)-rest[0]-a
syms=[q+r for q in permutations(core) for r in ((8,16),(16,8))]
@memo
def moved(a,p):
    b,g=a
    return tuple(sorted(change(v,p) for v in b)),tuple(sorted(change(v,p) for v in g))
@memo
def dm(a):
    b,g=a
    return tuple(t for t in b if t.bit_count()>1)
def rowcases(W):
    G={}
    for a in W:
        t=dm(a)
        assert len(t)<=2
        if len(t)==2:G.setdefault(t,[]).append(a)
    Z=list(trees(core+(8,16)))
    fit={}
    for d in G:
        l,r=d
        fit[d]=sum(1<<j for j,T in enumerate(Z) if all(sum(x) in T or sum(y) in T for x in combinations([1<<i for i in bit_indices(l)],2) for y in combinations([1<<i for i in bit_indices(r)],2)))
    assert all(fit.values())
    for r in [2,3]:
        for group in combinations(G,r):
            if r==3:
                a,b,c=group
                if not(fit[a]&fit[b] and fit[b]&fit[c] and fit[a]&fit[c]) or fit[a]&fit[b]&fit[c]:continue
            elif fit[group[0]]&fit[group[1]]:continue
            if tuple(sorted(group))!=min(tuple(sorted(tuple(sorted(change(x,p) for x in E)) for E in group)) for p in syms):continue
            for row in product(*(G[d] for d in group)):
                row=tuple(sorted(row))

                if any(tuple(sorted(dm(moved(x,p)) for x in row))==tuple(sorted(group)) and tuple(sorted(moved(x,p) for x in row))<row for p in syms):continue
                yield row


def encode(c):
    b,g=c
    return tuple((tuple(i for i,s in enumerate(b) if s&h),g.count(h),tuple(i for i,s in enumerate(b) if s&h and s.bit_count()>1)) for h in core)
@memo
def fills(s):
    acts=[a+((-1,) if g else ()) for a,g,d in s]
    need=tuple(g for a,g,d in s)
    pools=[p for p in product(*acts) if -1 in p]
    wild=[p for p in product(*acts) if -1 not in p]
    def fill(i,t):
        if not any(t):
            yield ()
            return
        for j in range(i,len(pools)):
            p=pools[j]
            w=tuple(r-(v==-1) for r,v in zip(t,p))
            if min(w)<0:continue
            for u in fill(j,w):yield (p,)+u
    T=[]
    for g in fill(0,need):
        for x in range(1<<len(wild)):
            z=g+tuple(wild[i] for i in bit_indices(x))
            if len(z)<2 and not x:continue
            if any(any(not any(p[h]==k for p in z) for k in a) for h,(a,c,d) in enumerate(s)):continue
            shared=any(all(not d or p[j] in d for j,(a,c,d) in enumerate(s)) for p in z)
            T.append((z,shared,bool(x)))
    return T
def raw(R):
    M=[encode(c) for c in R]
    pool=[fills(z) for z in zip(*M)]
    ns=tuple(len(c[0]) for c in R)
    ends=tuple(tuple(next((i for i,b in enumerate(c) if b&h),-1) for c,g in R) for h in (8,16))
    pure=tuple(tuple(i for i,s in enumerate(b) if s.bit_count()==1) for b,g in R)
    for A,B,C in product(*pool):
        vals=(A,B,C)

        if sum(t[1] for t in vals)>2:continue
        if not any(t[2] for t in vals) and sum(len(t[0]) for t in vals)<8:continue
        col=[*ns]
        z=[]
        for j,line in enumerate([A[0],B[0],C[0],(ends[0],),(ends[1],)]):
            for p in line:
                u=list(p)
                for h,a in enumerate(u):
                    if a==-1:u[h]=col[h];col[h]+=1
                z.append((j,*u))
        z=tuple(z)
        if any(sum(t[a]==k for t in z)<2 and not any(t[a]==k and all(y<l for y,l in zip(t,(3,)+ns)) for t in z) for a,w in enumerate(pure,1) for k in w):continue
        yield z,tuple(j for j,t in enumerate(vals) if not t[1])

def pairgood(z,ns,W):
    for i,j in combinations(range(1,len(ns)),2):
        X=tuple(sum_or(1<<p[j] for p in z if p[i]==k) for k in range(5))
        if ns[j]==3:
            if support(X,ns[i]) not in W:return False
        elif ns[i]==3:
            if support(transpose(X),ns[j]) not in W:return False
        else:
            if not binary(X) or not binary(transpose(X)):return False
            if sum((v&3).bit_count() for v in X[:2])>3:return False
    return True
def project(z,ns):
    return tuple(tuple(sum(1<<j for j,row in enumerate(z) if row[a]==k) for k in range(5)) for a in range(len(ns)))
def joined(I,ns,w,m,clash):
    P=[list(cuts(s,n)) for s,n in zip(I,ns)]
    A=I[0][m%3]; B=sum(I[0][:3])^A
    def extend(j,K):
        if j==len(ns):
            yield tuple(sorted(set(min(t,w^t) for t in K)))
            return
        for row in P[j]:
            if m<3 and separated(A,B,row):continue
            if all(edge_compatible(x,y,w) for x in row for y in K):
                yield from extend(j+1,K+row)
    for u,v in product(abc,repeat=2):
        if clash and m not in (u,v):continue
        K=P[0][9*(m%3)+3*u+v]
        if m==3:K=K+(w^sum(K),)
        yield from extend(1,K)
def groups(I,ns,w,variable,cases):
    options=[]
    for j,(t,n) in enumerate(zip(I,ns)):
        if n!=3:continue
        for h in abc:
            q=t[h]
            if not q&variable:continue
            options.append((q,t[3]|t[4],j,h))
    def disjoint(Y,C):
        if not Y:
            blocked=sum(q for q,g,j,h in C)
            if (w^blocked).bit_count()+len(C)<4:return
            for q,g,j,h in C:
                if any(not any(min(q|b,w^(q|b)) in edges for b in [0,*leaves(g&~blocked)]) for T in cases for edges in T):return
            yield tuple(q for q,g,j,h in C)
            return
        for q,g,j,h in options:
            if not q&(Y&-Y):continue
            if any(q&e for e,*_ in C):continue
            yield from disjoint(Y&~q,C+[(q,g,j,h)])
    yield from disjoint(variable,[])

def actual(w,chosen,cases):
    keep=w
    for u in chosen:
        keep&=~u;keep|=u&-u
    leaves2=list(leaves(keep))
    y=(1<<len(leaves2))-1
    def remap(u):
        e=sum(1<<k for k,a in enumerate(leaves2) if a&u)
        return min(e,y^e)
    small=frozenset(tuple(sorted(set(k for k in map(remap,row) if 2<=k.bit_count()<=len(leaves2)-2))) for row in cases)
    return y,alternatives(y,small)
def leaves(mask):
    while mask:
        yield mask&-mask
        mask&=mask-1

def all_refine(children):
    """All proper nontrivial clusters of rooted binary trees on children."""
    if len(children)==1:
        yield ()
        return
    for i in range(1<<(len(children)-1)):
        L=(children[-1],)+tuple(t for j,t in enumerate(children[:-1]) if i>>j&1)
        R=tuple(t for j,t in enumerate(children[:-1]) if not i>>j&1)
        if not R:continue
        edges=(sum(L),)*(len(L)>1)+(sum(R),)*(len(R)>1)
        for a in all_refine(L):
            for b in all_refine(R):
                yield edges+a+b
@memo
def hier(w,chosen):
    root=w^(w&-w)
    S={e if not e&1 else w^e for e in chosen if 2<=e.bit_count()<=w.bit_count()-2}
    C=S|{root}
    nodes=[];num=1
    for a in C:
        D=[x for x in S if x!=a and not x&~a]
        children=tuple(x for x in D if not any(y!=x and not x&~y for y in D))
        children+=tuple(leaves(a^sum(children)))
        if len(children)>2:
            nodes.append(children)
            for i in range(3,2*len(children)-2,2):num*=i
    return tuple(S),nodes,num
@memo
def resolutions(w,chosen):
    S,N,num=hier(w,chosen)
    if num>3000:return
    ans=[]
    for tr in product(*(all_refine(q) for q in N)):
        t=tuple(sorted(S+tuple(chain(*tr))))
        assert len(t)==w.bit_count()-3
        ans.append(t)
    assert len(ans)==num
    return ans
@memo
def alternatives(w,rows):
    A=set()
    for chosen in rows:
        t=resolutions(w,chosen)
        if t is None:return
        A.update(t)
        if len(A)>5000:return
    return frozenset(A)
@memo
def splitbits(w):
    pairs=[sum(z) for z in combinations(leaves(w),2)]
    qs=[(x,y) for x,y in combinations(pairs,2) if not x&y]
    return qs
@memo
def makes(w,k):
    return sum(1<<j for j,(x,y) in enumerate(splitbits(w)) if not x&~k and not y&k or not y&~k and not x&k)
@memo
def qbits(w,t):
    return sum_or(makes(w,k) for k in t)
@memo
def private(w,cases):
    # Each entry is the set of available trees for one omitted column.
    X=tuple(sorted((tuple(sorted(qbits(w,t) for t in c)) for c in cases),key=len))
    maxbits=[sum_or(c) for c in X]
    # A necessary set of private quartets for any fixed tree t.
    candidate=[]
    for j,c in enumerate(X):
        possible=-1
        for i,avail in enumerate(maxbits):
            if i!=j:possible &=avail
        D=[(t,possible&~t) for t in c if possible&~t]
        if not D:return False
        candidate.append(D)
    n=len(X)
    candidate.sort(key=len)
    effort=0
    def rec(i,shared,failed):
        nonlocal effort
        if i==n:return True
        for t,q in candidate[i]:
            effort+=1
            if effort>160000:return None
            if not shared&q:continue
            if not all(t&a for a in failed):continue
            r=rec(i+1,shared&t,[t&a for a in failed]+[q&shared])
            if r is not False:return r
        return False
    return rec(0,-1,[])


def partitions(labels,k):
    """Unordered partitions into k nonsingleton blocks."""
    if k==1:
        if labels.bit_count()>=2:yield (labels,)
        return
    first=labels&-labels
    a=(labels-1)&labels
    while a:
        if a&first and a.bit_count()>=2 and (labels^a).bit_count()>=2*(k-1):
            for rest in partitions(labels^a,k-1):
                yield (a,)+rest
        a=(a-1)&labels

@memo
def marked_rows(w):
    return [p for n in (2,3) for g in range(6-n) for missing in combinations(leaves(w),g)
            for p in partitions(w^sum(missing),n)]

def compare(a,b,row):
    """A binary reference a,b remains uniform on the marker."""
    spans=[s for s in row if s&a and s&b]
    if not spans:return True
    return len(spans)==1 and all(not s&(a|b) or not s&~a or not s&~b
                                 for s in row if s!=spans[0])

def independent(L,R,extra,tests):
    """Six helpers with private failures. Both middles need two indices."""
    first=(1<<len(L))-1
    second=((1<<len(R))-1)<<len(L)
    total=(1<<(len(L)+len(R)+len(extra)))-1
    def rec(alive,old,T):
        k=6-len(old)
        if any(sum(bool(q&s) for q in old)+min(k,(alive&s).bit_count())<2
               for s in (first,second)):return False
        if k==0:return not alive
        good=[v for v in T if alive&~v and (alive&v).bit_count()>=k-1
              and all(q&v for q in old)]
        for j in range(len(good)+1-k):
            v=good[j]
            if rec(alive&v,[q&v for q in old]+[alive&~v],good[j+1:]):return True
        return False
    return rec(total,[],sorted(tests,key=lambda t:(t.bit_count(),t)))

def exact(I,ns,w,Q,T,cases):
    if len(ns)!=3 or sum(map(bool,cases[:3]))!=2:return False
    if any(t.bit_count()!=1 for t in Q):return False
    L,R=(tuple(t) for t in T[:2])
    extra=tuple(T[-1]) if cases[-1] else ()
    total=(1<<(len(L)+len(R)+len(extra)))-1
    masks={}
    for i,t in enumerate(L+R+extra):
        for edge in t:masks[edge]=masks.get(edge,0)|(1<<i)
    @memo
    def pair(u,v):
        yes=0
        for k,f in masks.items():
            if not u&~k and not v&k or not v&~k and not u&k:yes|=f
        return yes
    for A,n in zip(I,ns):
        for u,v in combinations(A[:n],2):
            if min(u.bit_count(),v.bit_count())>=2 and pair(u,v)!=total:return False
    tests=set()
    for row in marked_rows(w):
        if not all(compare(A[0],A[1],row) for A,n in zip(I,ns) if n==2):continue
        z=total
        for u,v in combinations(row,2):z &= pair(u,v)
        if z!=total and z.bit_count()>=5:tests.add(z)
    counts['marked']+=1
    return not independent(L,R,extra,tests)
def disprove(z,ns,I,cases,w):
    variable=sum(1<<j for j,t in enumerate(z) if all(c<k for c,k in zip(t,ns)))
    data=[]
    for Q in groups(I,ns,w,variable,cases):
        Y,T=zip(*(actual(w,Q,c) for c in cases if c))
        d=Y[0]
        if any(t is None for t in T):continue
        target=9-len(ns)
        good=False
        for dists in combinations_with_replacement(range(len(T)),target):
            if max(dists.count(h) for h in range(len(T)))>4:continue
            if cases[-1] and dists.count(len(T)-1)>2:continue
            if private(d,tuple(T[j] for j in dists)) is not False:
                good=True;break
        if not good or exact(I,ns,w,Q,T,cases):return True
        data.append((Q,[len(t) for t in T]))
    return data

counts=Counter()
def check():
    W={a for a in helpers() if pairtest(a)}
    print('Allowed rows',len(W),flush=True)
    for R in sorted(rowcases(W)):
        n=len(R)
        counts[n,'support']+=1
        ns=(3,)+tuple(len(c[0]) for c in R)
        for z,M in raw(R):
            if not pairgood(z,ns,W):continue
            counts[n,'incidence']+=1
            I=project(z,ns)
            w=(1<<len(z))-1
            cases=[frozenset(joined(I,ns,w,h,False)) for h in abc]
            if sum(map(bool,cases))<2:continue
            counts[n,'joint']+=1
            if any(not cases[h] and sum(next(joined(I[:l]+I[l+1:],
                    ns[:l]+ns[l+1:],w,h,False),None) is not None
                    for l in range(1,len(ns)))<2 for h in abc):continue
            counts[n,'quotient']+=1
            cases.append(frozenset(joined(I,ns,w,3,False)))
            if cases[-1]:counts[n,'star']+=1
            result=disprove(z,ns,I,cases,w)
            if result is not True:
                counts[n,'unresolved']+=1
                print('Unresolved',R,z,M,list(map(len,cases)),result,flush=True)
    for n in (2,3):
        print(n,*(counts[n,k] for k in ('support','incidence','joint','quotient','star','unresolved')))
    print('Full marked tests',counts['marked'])
    assert counts[2,'unresolved']==counts[3,'unresolved']==0
if __name__=='__main__':
    if not __debug__:raise RuntimeError('Run without -O.')
    check()
```
