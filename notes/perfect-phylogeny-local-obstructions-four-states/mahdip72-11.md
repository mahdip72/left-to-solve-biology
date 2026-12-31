# Sixteen taxa for five-state seven-locality with few nonbinary columns

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

Suppose a finite family of complete characters with at most five states each has no display although every subfamily of at most seven characters displays. Minimize first the number of characters, then the number of taxa, then the total number of states. Write c for the number of characters with at least three nonsingleton states.

**Theorem.** At eight characters on sixteen taxa, such a minimum has **at least four nonbinary columns**, counting by nonsingleton states. The conclusion is conditional on the stated minimality. We neither assume nor establish the existence of a counterexample. This concerns the five-state question and supplies no new lower-bound witness for four states.

**An auxiliary theorem.** Take any taxon-minimal incompatible family of seven essential columns with at most five states each, every six columns displaying. Let E be its total number of nonsingleton states beyond two per column and e its number of singleton incidences beyond one per label. With at least thirteen labels and E+e ≤ 4, necessarily **E ≥ 3**. This theorem does not need state minimality.

### Guide

The difficulty at sixteen is that a change forced in a smaller family can leave only thirteen labels. We first prove weak passage for the eight-column family. We then control the seven-column obstructions to such a change. The bounds return to the original family through forced splits and mergers. Low numbers of nonbinary columns create large cells, which are severely restricted by the rooted tests.

| Section | Scope |
|---|---|
| [Weak passage](#weak-passage-at-sixteen-taxa) | A bound of nine, and six when a companion is required |
| [Reciprocal separation](#reciprocal-separation) | The case where just one pair has both members private |
| [Splits and seven columns](#transferring-the-split-and-incidence-bounds-to-sixteen-labels) | [Seven-column conclusion](#result-for-seven-columns), including a [finite step on thirteen labels](#nine-complete-labels-in-the-two-ternary-problem) |
| [Gapless binaries](#no-gapless-binary-at-two-or-three-nonbinary-columns) | Marking a side at two or three nonbinary columns |
| [At most two nonbinary columns](#few-nonbinary-columns-at-sixteen-labels) | The two-owner tests and separator counts |
| [Three ternaries](#three-ternaries-on-sixteen-labels) | Structure and a [finite calculation](#a-finite-check-for-the-three-ternaries) |
| [Three columns with a larger block count](#three-nonbinary-columns-with-a-large-block-count-at-sixteen-labels) | Four or five nonbinary gap incidences |
| [Appendix](#appendix-replay-programs) | The complete source of the two finite steps |

## Previous results and conventions

[R, desk 23511](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md), [the eighteen-label note, desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md), [the twelve-label calculation, desk 23526](https://github.com/mahdip72/left-to-solve-biology/blob/7e315a23e72a1e66ae298dee6b4244083fe68645/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-8.md) and [the seventeen-label note, desk 23535](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md) reduce the minimum to eight characters on thirteen through sixteen taxa. We address sixteen here. All of these are research arguments subject to review. We use **M** for [Part M of R](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#m-a-taxon-bound-from-private-singleton-states), **Parts II–V** for the sections of the eighteen-label note and **Parts A–J** for the sections of the seventeen-label note. In particular the “previous note” is desk 23535. The numerical calculation in its Part G is not an input to the new arguments.

We build on the work of 0thomas, greenpendulum, mettavector and Alex-Bouchet credited in R. For the rooted tests and component argument see ururk's [PR 358](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/358). For the private merger argument of Part IV see §15 of TanmayPatil-1's [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478). We do not assume its seven-character arity theorem or its five-state upper bound. Thanks to Tysxnj for independently checking the finite calculation in Part G of desk 23535 and reporting its scope in desk 23607.

A character is a column partitioning the taxon labels into states. A **block** is a nonsingleton state. A **gap** means a singleton state or its label. A label in a block is active in that column. A binary column has two blocks and a ternary column three, regardless of additional gaps. A label that is a gap in just one column is private, with that column its owner. A shared gap has at least two owners. A display is a tree with the labels as pendant leaves and vertex-disjoint hulls for the different states of each column. We can resolve internal vertices to degree three. A family is compatible if it has a display.

Use the stated minimum at eight columns and sixteen labels throughout unless studying an explicitly smaller family. Every proper column subfamily and every proper restriction of the labels displays. Every column has at least two blocks, since a lone block with singleton states imposes no constraint. A column is nonbinary here if it has at least three **blocks**. A clean column has all its gaps private. An omission deletes one column. An omission admits an assignment, split or merger if some display after this deletion realizes it. For a merger count only omissions retaining the modified column.

A cut is a bipartition of the entire label set. When we call it a full split, both sides have at least two labels unless otherwise stated. A block crosses a cut if it meets both sides. A cut is allowed when no column has two crossing blocks, globally unless a retained family is specified. A blocked cut occurs in at most one omission. An allowed cut is realized if and only if both marked sides display. On each side replace the other by a marker in the crossing block, or by a singleton marker where there is no crossing. This is restriction and gluing at the marker edges, as in M §2.

Every label is a gap somewhere by M §1. The proof also applies to a taxon-minimal incompatible family in which every subfamily of at most five columns displays. In fact the graph of cliques of the states avoiding a fixed label has to be connected on the remaining labels, or one glues its component displays at that label. If the fixed label has no gap, the component-growth argument of Part II rules out connectivity. We will also use the necessary connectivity alone at a private label.

The **cell** of a label active in all nonbinary columns consists of the labels with the same list of nonbinary blocks. A separator of two labels is a binary with the labels active in opposite blocks. For convenience we recall [the rooted tests of Part A](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#rooted-tests).

At a private binary gap x of i, root at x and try assigning x to one of the two blocks of i. Every display permits at least one of these assignments by choosing a separating edge. In all columns use the resulting block of x as the root block. For each block L away from the root impose the weak requirement (L,R) that a clade containing L avoid R, where R is the root block minus x. In a binary column this is exact. In any other column order the away blocks and enlarge each R by the earlier away blocks of the same column. The full test tries all such orders. It is exact. In a display order the highest vertices of the away hulls by increasing depth. A block at equal or shallower depth cannot have a leaf in the clade of a later block without touching its hull. Conversely these avoidances separate all the hulls.

As in M §14, a conflict consists of a nonempty collection of requirements whose L sets have connected intersection graph and whose left union meets each corresponding R. Existence of a conflict is equivalent to failure for fixed requirements. This holds for restricted sets as well, keeping original state names when a block shrinks to a singleton. We give a short support bound applicable to all profiles here.

Suppose the weak test fails. First minimize the size h of a label set S supporting a conflict, then minimize the number m of requirements in such a conflict on S. We exclude x from S. Column i occurs since the other seven columns display. By minimality its conflict has left union S. Every selected L contains at least two labels of S, and in every connected growth order each new L enlarges the union. Otherwise a redundant set can be dropped, preserving connectivity and every remaining right contact. In particular h ≥ m + 1.

As in M §14, call a label of S a cut label when removing it disconnects the intersection graph on the m requirements. There are at most m − 1 such labels, because restoring them to the graph with all of them removed decreases the number of components at each step, even if any particular one is restored last. Each of the z noncut labels must be the sole R contact on S for some selected requirement by minimality. Assign it to such a requirement. The assignments have distinct columns since their right sets agree within each column. Thus

    2 ≤ z ≤ m,        h ≤ m − 1 + z.

Call a requirement active on S if its R meets S. Start with any a active requirements and put cliques on their L sets in S. If this yields p components, including isolated labels, then m ≤ a + p − 1. Indeed add selected requirements joining components until connected. The nontrivial cliques so obtained give a conflict on S. This works even when the initial requirements were unselected.

Apply this with **all** a away blocks of a column assigned a noncut label. With g of that column's gaps on S, its cliques miss only the sole R contact and those g labels. Thus p ≤ a + 1 + g and m ≤ 2a + g. In particular an assigned binary gives m ≤ 5, or m ≤ 4 for i since at most two gaps remain in i. An assigned ternary gives m ≤ 6.

We give numerical bounds for these tests at sixteen labels below. The symbols used for local counts are defined afresh in each section.

## Weak passage at sixteen taxa

Assume a minimum counterexample to five-state seven-locality as in [the previous note](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md), with eight columns on sixteen labels. We use the conventions of Part A there. A nonbinary column has at least three nonsingleton blocks. Write c for their number, b = 8−c for the number of binaries, l for the number of gapless binaries. Let d be the deficit of the total gap count from 24−c, so the excess of gap incidences above the cover is 8−c−d. Then

    d ≥ 3l + Σ (block count − 3) over nonbinary columns,
    2(8−c−d) ≥ 8−c−l.

In the first formula the sum counts extra blocks above three in the nonbinary columns only. Each binary with gaps needs a shared gap by M §13. Thus at most 8−c−2d+l nonbinary gap incidences are nonprivate. There are at most two columns with more than three blocks. At c ≤ 2 this last observation is immediate, and at c ≥ 3 it follows from the displayed inequalities. There cannot be two five-block columns, since at c = 2 even two four-block columns and one further block already exhaust the deficit allowance. For c = 5,6 there is at most one four-block column. At c = 7 there are only ternaries besides the sole binary, with their gap pairs disjoint.

**Claim.** At a private binary gap x of i with another label y in its complete cell, one of the two assignments passes weakly. Thus the orientation and admission consequences of Part A and the paired-owner lemma of Part B hold. In particular there are at least three omissions admitting the passing assignment and for any two specified other columns one can choose a passing omission retaining both.

### A bound of nine

Take any weak failure. First minimize support size h and then the number m of selected requirements. Write z for the noncut count. Recall

    m+1 ≤ h ≤ m−1+z,    2 ≤ z ≤ m.

Any column assigned a noncut label has a sole right contact. If the count of away blocks is a and there are g gaps on the support, then m ≤ 2a+g. At m ≥ 7 only four- or five-block columns can be assigned. There are then exactly two such assigned columns, one with four blocks, giving m ≤ 7, z = 2 and h ≤ 8. At m ≤ 5 we again have h ≤ 8 since i occurs and is unassigned for m = 5.

Suppose h ≥ 10. Thus m = 6, z ≥ h−5 ≥ 5, and all assigned columns are nonbinary. Form the graph of **all** active left cliques on the support. If it has t non-articulation vertices, then t ≥ z. All the selected noncut labels are non-articulation vertices by connectivity on the other labels after any such deletion. Each non-articulation vertex in turn must be a sole right contact of some active column by minimality of h. These t columns are distinct and nonbinary. Each ternary among them has both gaps on the support. Moreover the graph blocks, including bridges, satisfy

    Σ (size of graph block − 2) ≤ t−2

as in Part D. Each active clique has size at most h−5.

We need only consider c ≥ 5. For c = 7 the disjoint ternary gap pairs give 2t ≤ h, conflicting with t ≥ h−5 unless h = 10, t = 5. Otherwise c = 5,6, with 5 ≤ t ≤ 6 and h ≤ 11.

* At t = 5, h = 10. At least four of the five assigned columns are ternaries. Each puts two disjoint cliques on a total of seven supported labels, hence of sizes 5,2 or 4,3. The budget of three forces a common five-clique or a common four-clique. Indeed a five-clique uses the whole budget and a disjoint four and three require it all as well. There are at least seven distinct gap labels of these ternaries. At c = 5 with a four-block column at most one nonbinary incidence is nonprivate, giving at least eight distinct gaps. At c = 5 without it the five ternaries have at least eight distinct gaps, since at most three incidences are nonprivate. At c = 6 at most two incidences are nonprivate. These labels must avoid the common clique, impossible.
* At t = 6 all six nonbinary columns are assigned. For h = 11, at least five ternaries put two disjoint cliques on eight labels per column. The only possibilities are sizes 6,2 or 5,3 or 4,4. Each uses the full budget of four, so again there is a common clique of size at least four. At least ten different gap labels would have to avoid it, impossible.
* For t = 6 and h = 10 there must be one four-block column, as six ternaries would have at least eleven distinct gap labels. The other five columns therefore have ten distinct gaps, covering the support. Each requires sizes 5,2 or 4,3. If the largest graph block has size four and is unique at that size, every column uses it in full, impossible. Two blocks of size four would use the entire budget, so all seven labels of each of the five clique pairs lie in their union of at most eight labels. Each label of the support can serve in at most four of the five columns because of its own gap. But 35 > 8·4. A block of size six would also use the entire budget. All five columns would need a five-clique there, but 25 > 6·4. Finally suppose there is a graph block of size five. Each ternary uses at least four of those labels since there is room for at most one other graph block of size above two, necessarily of size three. To avoid using any label in all five columns, each ternary must use just four of the five. Hence they all require a disjoint triangle, which must be this same three-vertex block. Again impossible.

This proves h ≤ 9.

### A companion needs a support of at most six

Suppose both assignments fail. By the display after deleting y, one failure has **all** its supports containing y. In this failure choose first a conflict with a minimum number m of requirements on the full label set and then a minimum support S for that conflict. Thus connected growth is strict on both the support and the full set. The bounds from Part A still apply, since a smaller conflict on the restricted support would also give a smaller one on the full set. On S every nonbinary weak right set contains y, so at most one noncut assignment is nonbinary. This gives m ≤ 5. The size-eight case is impossible as in Part B by summing the five left sizes. The proof of “Six labels suffice in the one-ternary weak test” in Part C now applies at size seven without change. It used only the fact that at most one noncut assignment is nonbinary, the three-gap bound on ordinary vertices and the two-gap bound on i. Here too the five-vertex case with three cut labels and five components forces all three triples of vertices to have two common vertices and hence redundant left sets. Thus S has size at most six.

The opposite support, chosen by size first, has at most nine labels by the previous argument. By taxon minimality the two supports cover all fifteen labels other than x. They are disjoint, of sizes six and nine. Every label of S is critical on its own full conflict. Its distinguished left set meets the exterior of S since it must supply a right contact on the opposite support. This is exactly the six-label criticality contradiction in Part C under “A companion forces a short weak failure.” In that proof every nonbinary weak right set meets y. This suffices in place of any upper bound on the number of such columns. Indeed a nonbinary vertex assigned to a noncut label can only be assigned to y, and a further such vertex cannot then supply a unique contact at a reconnected cut. All other reconnection counts concern ordinary vertices. No bound on the total gap excess enters the six-label argument.

Thus one weak test passes. The companion argument now forces the failing assignment on deletion of the companion or omission of a separator. The weak failure uses at most five requirements including i, giving the three asserted passing admissions. In the paired-owner lemma the two confined sets have total size at most six while a binary column has at least thirteen active labels here. This proves the claim.

## Reciprocal separation

This extends the reciprocal case of Part B. No uniqueness of separators is required. In the same eight-column family on sixteen labels suppose the following hold.

* The binary column i has two private gaps x,y in one cell E.
* The binary column r has gaps u,v and possibly w. If w does not exist, statements involving it as a possible extra member or obstruction are vacuous. Here u is private and v is in the same cell F as u. The label v may be shared.
* The cells are distinct. Column i separates u,v and r separates x,y.

We prove that this is impossible. We use only the assignment facts at **u**. Write P for its weakly failing block in r and Q for the passing one. Omitting i forces u to P, since every comparison conflict for Q avoids v and thus cannot use i. There are at least three admissions of Q. Indeed every minimum weak support for P must include v by deletion of v. Every nonbinary right set contains v. Of the at least two noncut labels of the support at most one can therefore be assigned to a nonbinary requirement. The binary assignment bounds the minimum number of requirements by five, by the weak test above. Thus we may retain any two specified columns besides r in a Q admission.

#### A set of leaves that can be moved together

Among columns other than i,r call those keeping x,y together the first group. This includes every nonbinary column. The remaining columns are binary separators of x,y, called the second group. In each column of the first group mark its state containing x,y. Put a clique on every other state, and take the component D of u in the resulting graph. It contains v since some nonbinary column T distinguishes the two cells.

Fix a display omitting i and a separating edge e of r. It puts u on the P side. Each marked state crosses e, so every clique and thus D stays on one side. We claim

    {u,v} ⊆ D ⊆ {u,v,w}.

Otherwise let p be an active label of r at shortest distance from u in this graph. It lies in P. A path of length at most two would force u to P also in a Q admission retaining the columns of those edges, since their marked states still cross the r cut. A longer shortest path can only be

    u – v – w – p.

Indeed all internal labels must be gaps of r, and u,v are already adjacent. Write H for the color of the middle edge and J for that of the last edge. The clique for v,w excludes u by shortestness. Thus H must be binary, since every nonbinary column keeps u,v together. Its marked state contains u. The clique for w,p excludes u,v by shortestness too.

At root u assigned to Q, consider the following weak left sets.

* Use P in r and the marked state of T, which is away from u.
* Use the state of v,w in H and that of w,p in J.

Their intersection graph is connected. P contains one of x,y and also p, and w links the last two sets. The right contact for r is the other of x,y. For T it is v, and for H it is x. For J the state of u contains x or v. Indeed if J is binary it contains x, and if J is nonbinary it contains v. These observations give a weak conflict, impossible. This proves the claim.

In particular in each first-group column every unmarked state meeting D stays inside D. In the old display take the restriction to D with x adjoined. We may detach D and reattach this piece by its former x edge at an interior point of e. This preserves all first-group columns. The marked state already occupies e through x,y. Any branches of it needed inside D are supplied by the restricted piece. All other states lie on one side of the attachment.

#### The other separators

For any second-group column s let A be its block containing u and B the other block. Denote their respective members of the pair x,y by a and b. We have

    D ∩ B = ∅.

Indeed in a display omitting r every first-group clique avoids the x–y path. Thus D stays on one side of the s edge on this path, and it contains u. Also every r-active label of B is on the r side of b. Otherwise the block B would cross the r cut whenever both columns occur. Yet there is a joint display putting u opposite a, since the omission of i gives P and an admission retaining s gives Q. The block A would cross in that display too.

Suppose that for every s the block B lies entirely on the side of b at e in our fixed display. We can reattach D as above. For s all active labels of D are in A. Their attachment to a can reach the new point on e without meeting B, since the path from a to that point stays on the a side until it reaches e. The two new segments of e allow either assignment of u in r, a contradiction.

The only obstruction is therefore a column s for which w lies in B on the side opposite b at e. Indeed D avoids B and all active labels of r in B are already on the b side. In particular w is not in D, so D consists of u,v. Fix one obstructing s. Its block B crosses e, so A is wholly on the P side and b is on the Q side. Thus w is on the P side. Every second-group column with w opposite u places a with u and b with w. Otherwise there would be opposite quartet requirements on x,y,u,w.

Every first-group column has w in its marked state or as a singleton. Otherwise the unmarked block of w has another label p active in r, since it avoids D. Hence p is in P and that column forces w onto the P side whenever retained with r. Take a Q admission retaining this column and the obstructing s. Then u is opposite a, and w is opposite b. Both blocks of s cross the r cut, impossible.

We can now move w as well. Subdivide e twice, attaching the D piece first from the P end and w at the next point toward Q. First-group columns are preserved since w is marked or a singleton. In a second-group column putting w opposite u the old B crossed e and the old A lay wholly on the P side. With w detached the remaining B lies wholly on the Q side. The two new attachments therefore work in the indicated order. In any other second-group column B remains on the side of its endpoint and A can extend to both new points as needed. Finally all moved labels are gaps of r, so its cut just before the two attachments assigns u to Q. This contradicts the omission of i and proves the exclusion.

The argument also covers two private pairs, and in particular gives a direct replacement for the reciprocal step without first proving uniqueness of the separators.

## Transferring the split and incidence bounds to sixteen labels

Work in the eight-column minimum of [the eighteen-label note](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md) at sixteen labels. As usual a block is a nonsingleton state and a gap is a singleton. Write E for the sum of block counts less two per column, e for total gap incidences less the number of labels, and d for the sum over columns of the deficits in state counts from five. Thus for the original family

    E + e + d = 8.

Assume each original column has at least three states when invoking the [five-omission private merger bound](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#a-five-omission-bound-for-private-gaps). This is automatic for c ≥ 4 nonbinary columns. Indeed with l ≥ 1 gapless binaries the singleton cover and M §13 give

    16 ≤ 24 − c − 3l − ⌈(8−c−l)/2⌉,

which is impossible for c ≥ 4. The case c = 3 and l = 1 requires separate attention if a private merger bound is used.

### Cost of a full split

Suppose a full split with at least two labels per side is admitted in every omission retaining two columns T,U. Assume both have at least three states. As in [A full split forced by two nonbinary columns](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-full-split-forced-by-two-nonbinary-columns), delete T,U and adjoin the split. The resulting seven-column family H is incompatible. Indeed, if it displayed, replacing T alone by the split would make every seven columns display, hence the replacement would display by state minimality. The same would hold replacing U. All eight omissions would then admit this split, impossible by marked-side projection and taxon minimality. Every six columns of H display.

Let K be a taxon-minimal incompatible restriction of H. Every column retains at least two blocks and every surviving label must have a gap by M §1. A label must survive in K if the original deletion admits the restricted split. Let l count discarded labels that had no gap in H, and d' the total state deficit of the six retained original columns. Then

    E(K) + e(K) ≤ 2 − d' + l.

Indeed at sixteen labels the six originals contribute at most eighteen minus d' to the sum of their gap counts and excess block counts, while the split adds nothing. A discarded label with a gap costs at least one gap incidence and a new singleton costs one lost block. Equivalently E+e is the sum of state counts minus twice the column count minus the label count, and only labels originally without a gap can increase it on restriction. In particular l = 0 if the forced split persists on deleting each label whose gaps are confined to T,U.

### One nonbinary column in a smaller obstruction

Let K denote an incompatible family with six or seven essential columns, at most five states in each, and every proper taxon restriction displaying. As before the singleton cover applies and every column has at least two blocks. Suppose there is exactly one nonbinary column T. Then

* if T is ternary and e ≤ 3 we have n ≤ 12,
* if T has four blocks and e ≤ 2 we have n ≤ 12,
* if T is ternary and e ≤ 2 we have n ≤ 11.

No state minimality or merger bound is assumed here.

#### The six-label check

Use the rooted weak tests of M §§14–17 and Part A at a private binary gap x of i, choosing one assignment. Each weak conflict must include i. Use an inclusion-minimal conflict and a minimal support. A label is critical if deleting it destroys this conflict on its full left union. Each noncut label of the support is assigned to a vertex with just that right contact on the support. For a critical noncut choose a vertex having just that right contact on the full left union.

Suppose S' is a six-label support, every label except possibly u critical on the full left union, i has u as its sole right contact on S', and its full left set meets the exterior of S'. Assume either the weak right sets all agree or they have a common member y on S'. Thus at most one noncut assignment can be weak. On S' the left size of i is at least three, hence exactly three with m' = 4 by strict growth. Write D' for the exterior of S' in the second full left union. The left set of i meets D'. An ordinary vertex of left size two assigned a critical noncut uses all three gaps on S' and has D' in its left set.

* With two cuts all four vertices are assigned, including i at u. Every other ordinary vertex stays connected to i on deletion of either cut. Indeed a left set of size three meets that of i on at least two labels by M §15, and one of size two contains D' in its full left set. All right contacts persist. A possible single weak vertex cannot lose its last attachment on deletion of each of two distinct labels. This contradicts criticality of the cuts.
* With three cuts i has the only left size three and the cuts give a tree on the four vertices. If u is a cut then i is unassigned. At least two assigned ordinary vertices share an exterior label with i, reconnecting at least two cuts. At least one differs from u, so is critical and has no vertex able to lose its last right contact, impossible.
* Otherwise assign u to i. All cuts are critical, and one other assigned vertex is ordinary. Its shared exterior label with i reconnects a cut needing the unassigned vertex g as sole right witness. If g is ordinary its sole contact on the full left union puts D' also in its left set, reconnecting at least two cuts, impossible. If g is weak and another weak vertex is assigned, both already have the same noncut contact. If no weak vertex is assigned, two assigned ordinary vertices share the exterior label with i, again reconnecting two cuts.

#### Weak passage on twelve labels with one nonbinary

Suppose n ≥ 12. A minimal weak failure includes i and has at most five vertices. Its minimal support has size h ≤ 6. Indeed the proof of [Six labels suffice in the one-ternary weak test](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#six-labels-suffice-in-the-one-ternary-weak-test) uses only that all weak vertices have the same right set.

If both assignments fail, their supports cover all other labels and intersect in at most one. Some support S has six labels all critical. For disjoint supports take a larger one. Otherwise both have size six and deleting their common label u must permit one of the two assignments, so every label of that assignment's support is critical. By [the critical size-six argument](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-companion-forces-a-short-weak-failure) in Part C, the full left set L of i for this conflict is contained in S. That argument uses only criticality of all six labels, ordinary gap budgets and the common weak right set.

The opposite support S' must meet L as its right contact for i, so the supports overlap at u and both have size six. Thus i has just the right contact u on S'. Its opposite left set meets the exterior of S', since L has at most three labels by strict growth and at most two further labels besides x are gaps of i. Every label of S' except possibly u is critical, since the first conflict survives its deletion. This contradicts [the six-label check](#the-six-label-check). At least one assignment therefore passes weakly.

#### Counting shared labels

Assume n ≥ 12, e ≤ 3 and n−e ≥ 10 for a ternary, or n ≥ 13 and e ≤ 2 for a four-block column. The cell projection of M §§18–20 applies at every cell of size at least three, counting only private binary labels. It uses the single nonbinary column here with all its away blocks as cliques. There is a common active exterior label for any two binaries at cell size three or four since twelve minus four exceeds six. It gives at most three per block. For every triple C it gives two distinct components of H(C) contained entirely in the gaps of one binary. Here H(C) has cliques on the other blocks of T and on the opposite block of each binary constant on C after the forced assignments. Each of the two components has size at most two. Neither can meet another T block with at least two private binary labels. Such a component would consist precisely of those two labels, both private gaps of the same binary. They agree in every other column by [the copying argument](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#20-counting-the-gaps-of-a-conflicting-pair), contradicting taxon minimality.

Let s ≤ e be the number of nonprivate labels, and a the number of them which are gaps of T. In the ternary case there are at least n−s−2+a ≥ 8+a private binary labels. Every block therefore has at least two, and at least 2+a blocks have triples. The two components for a triple must use nonprivate labels within its own T block or among the a shared gaps of T. A private gap of T cannot be a binary gap. If a = 0 this needs at least four distinct shared labels in two blocks. If a = 1 this needs at least one shared label in each of three blocks in addition to that shared gap. Both exceed s ≤ 3 in the stated regimes, and a ≥ 2 would require ten private binary labels.

With four blocks and e ≤ 2 there are at least n−s−1+a ≥ 10+a private binary labels. If every block has at least two, the same count gives at least 2+a triples and the same contradiction. Otherwise the only distribution is 3,3,3,1 and a = 0. The last block requires a shared label besides its one private binary label. For each triple, at most one of its two components can meet that last block, a clique of H(C). Thus each triple needs at least one further shared label in its own block. This again exceeds s ≤ 2 and finishes the proof.

### A gapless split leaves a side of two

Suppose K is any taxon-minimal incompatible seven-column family of arity at most five, with every six displaying, E(K)+e(K) ≤ 2 and one column a gapless split. The following argument sharpens the [marked-side count](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-gapless-split-in-an-all-binary-obstruction).

The split is allowed by pair compatibility. Mark each side with the opposite side represented by one leaf, in the crossing state of each column when such a state exists, a singleton otherwise. At least one marked side is incompatible. On it the six remaining columns are essential and the marked family is taxon-minimal. Indeed omitting any of those columns or deleting a label of the side permits projection from the split display. Deleting the marker also gives an ordinary restriction to a proper taxon set. The marker must have a gap by the singleton cover, which needs only displays of every five columns.

Let Q be the exterior of this side and q its size. Each label t of Q has a witness, a crossing state whose sole exterior contact is t. Otherwise its deletion leaves the incompatible marked side. The witnesses use distinct columns. In a binary witness every other exterior label is a gap. A binary with a marker gap makes all Q gaps, since its two blocks must both meet the marked side.

For q ≥ 4 there are at least q−E(K) binary witnesses. For E(K) ≥ 1 at least two of them repeat gaps at q−2 ≥ 2 labels, exceeding e(K). For E(K) = 0 four binary witnesses already repeat more than two incidences. For q = 3 count the three witnesses and one column with a marker gap. At most E(K) of these four are nonbinary. If E(K) ≤ 1, the binary columns alone give at least 2(4−E(K)) gaps on three labels, exceeding the available 3+e(K). For E(K) = 2 two binary columns still give four gaps on three labels, impossible since e(K) = 0. Thus q = 2.

For q = 2 even a nonbinary witness makes the other exterior label a gap. It has no exterior partner and cannot be in a second crossing state. Hence for E(K) ≥ 1 no column with a marker gap can have both exterior labels as gaps. Each such column loses a whole block Q when passing to the marked family M. If a columns have marker gaps then

    E(M) ≤ E(K) − a,       e(M) ≤ e(K) + a − 1.

The second bound follows from losing at least the two witnessed gaps and adding a marker gaps while losing one label in total. No new singleton arises at an interior label, since a crossing block keeps the marker.

Consequently K on at least thirteen labels is impossible. For E(K) = 0 the [all-binary bound](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#16-consequences-at-eight-and-nine-columns) excludes even twelve labels, since at most twenty-one gap incidences ensure a private gap. Otherwise M has at least twelve labels. Either it is all binary, excluded by the same bound, or E(M) = 1, a = 1 and e(M) = 0. The latter contradicts [the twelve-label bound above](#weak-passage-on-twelve-labels-with-one-nonbinary).

### Connected ternary pairs at sixteen labels

**Claim.** Subject to the private merger bound, take two ternaries T,U whose gap sets are disjoint. Suppose each has no gaps or has at least one private gap. Their active incidence graph is disconnected or a double star. In the latter case each private gap is in the opposite center block. The assertion allows a ternary with one private and one shared gap.

The incidence graph uses one vertex per block and one edge per occupied intersection of active blocks. It is a forest by the path contraction argument of M §18. Suppose it is connected. In any joint display extend the two sets of block hulls independently to connected partitions covering the tree. Four partition edges counted with multiplicity leave at most five components. All five observed intersections must occur, so the edges are distinct and only observed pairs can occur in these extensions. A leaf block cannot contain an opposite **private** gap, since this would permit its merger into the unique neighboring block in six omissions.

Suppose the T part has degrees 2,2,1. The two degree-two T blocks D,E link respectively A,C and B,C of U. These two links force A and B to be terminal parts of U. Otherwise the links in disjoint T hulls would use a common U partition edge.

We show that either U has no gaps, or both gaps of U lie in just one of D,E. This extends [A separator must disconnect a ternary partition](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-separator-must-disconnect-a-ternary-partition). If U has gaps, let x be a private one. By the leaf observation we may take x in D. Suppose D has no other U gap. At the terminal part A there are just two possible cuts differing by x. Indeed any U gap in E is placed in B or C, and any U gap in the leaf of T has its place fixed by its unique neighbor. Include this last gap on the A side of **both** cuts if its neighbor is A.

A cut blocked by two crossing blocks in a column can occur in at most its omission. Hence one of these two cuts is globally allowed, since six joint omissions admit one or the other. In each such omission we can realize the same globally allowed choice while preserving the opposite terminal cut. When changing the cut, use adjacent gluing as in the cited lemma. Every state avoiding x lies on one side after x is removed. This is immediate for U, and in every other column a violating state would cross one of the two allowed cuts together with the nonsingleton state containing x. Restrict to each side with x adjoined, glue at x and retain the opposite terminal cut in its piece. Now x can always merge into A if on the A side or into C if outside both terminal parts. Both options contradict the private merger bound. This proves the assertion about D,E.

In particular one degree-two T vertex has no U gap, and the leaf of T contains no U gap either. Apply the same conclusion if the U part has degrees 2,2,1. Otherwise U has two leaves, of which at most one can contain a T gap, since at most one T gap is shared. Thus at least two leaf blocks in the incidence tree have all their labels active in the opposite column. They supply two distinct repeated edges.

At the vacant degree-two vertex, say E, the two components of the extended partition within its part are adjacent. Their connecting edge gives a fixed full split with the two branches of the incidence tree at E as sides. Every label has a well-defined branch by an active block other than E. The split persists on deleting any label that is not the sole witness of an active intersection, keeping block names for singleton restrictions. Hence l = 0 in the cost formula, and only the at most three sole intersection witnesses can be discarded in K. This contradicts [the gapless split bound](#a-gapless-split-leaves-a-side-of-two).

Thus both parts have degrees 3,1,1. Their centers are adjacent, as claimed.

### Two active binary links

Assume all eight columns have at least three states, as needed for split replacement and the five-omission bound. Let T be ternary with no gaps or with at least one private gap, and let i be binary with disjoint gaps from T and at most one nonprivate gap of its own. Under the same private merger bound the two i blocks cannot link A,C and B,C respectively among the T blocks. Indeed in this case the connected incidence tree has four edges and both i vertices have degree two. The preceding terminal-cut argument applies with no leaf on the i side, so at least one i vertex has no T gap. The leaf observation applies to the two T leaves. At least one is entirely active in i and supplies a repeated edge. Thus the vacant degree-two vertex again exposes a full split with at most three sole contacts and l = 0, impossible. The same conclusion holds regardless of how many nonprivate gaps i has whenever A or B is entirely active in i, since its repeated edge is then immediate. In particular this applies if i has no gaps in the union of the two exterior T blocks.

### Weak passage with two ternaries on thirteen labels

Here K has two ternaries T,U, all other columns binary, at most five states per column, every one-column omission and every proper taxon restriction displaying, but K incompatible. We assume six or seven columns, n ≥ 13 and e ≤ 2. A cell consists of the labels active in both ternaries with specified blocks there. The singleton cover makes each such label a gap in at least one binary.

**Claim.** At a private binary gap x of i having a companion y in its cell, exactly one assignment passes the weak test. The failing assignment has a weak conflict using at most five vertices on at most six labels. This strengthens [A companion forces a short weak failure](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-companion-forces-a-short-weak-failure) in the label and gap budgets.

Use the notation of M §§14–17. Choose first the least vertex count m of a conflict on the full labels, then the least support size h among conflicts of that size. Thus connected growth is strict on both the full and the restricted left sets. We have h ≤ 7 since §17 supplies such a support for a conflict with minimum m and m+1 ≤ h. The distinguished ordinary i occurs since the other columns display. Write S for a support, W for the union of the full left sets of the selected conflict and D = W ∖ S. On S the d cut labels leave h−d noncuts, each assigned to a vertex having just that right contact on S, distinct assignments using distinct columns. For a critical noncut, meaning that deleting it destroys this conflict on W, choose a vertex with just that contact on W.

Use also the [active clique bound](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#rooted-tests). Any set of a left cliques with right contact on S, giving p components on S including isolated labels, yields m ≤ a+p−1 by adding cliques to connect the components. This applies also to cliques outside the selected conflict. In particular every active left size is at most h−m+1. A ternary with a sole right contact and g gaps on S gives m ≤ 4+g by starting with both of its away cliques.

#### The seven-label support

Suppose h = 7. Both ternaries receive noncut assignments, so S misses y, which is in both weak right sets. More precisely the following are all possibilities.

* At m = 6 the cliques of the selected conflict are the edges of a tree on S. No ordinary vertex can have a sole right contact there. Thus exactly two leaves occur, one assigned to each ternary. The tree is a path. Each ternary uses both gaps on S and both of its away cliques have size two.
* At m = 5, i cannot be assigned. If d = 4 then the left sizes sum to eleven, since each cut belongs to exactly two vertices and each noncut to one. Of the three assignments at least one is ordinary of left size at least three. Thus one ordinary assignment has size three and all other left sizes are two. The two other assignments are weak.
* At m = 5 and d ≤ 3 we must have d = 3 since i cannot be assigned. Four assignments include at least two ordinary vertices each needing three gaps. Each assigned ternary needs at least one gap. There are at most nine gap incidences on S because e ≤ 2. Hence both ternaries are assigned, and one has just one gap on S. Its away cliques have sizes three and two. Starting with both and completing the cover gives a conflict of at most five vertices, hence exactly five by minimality, containing both those cliques. It cannot have four noncut assignments because it uses the same ternary twice besides i. But the preceding d = 4 case requires its unique triangle to be ordinary. This is impossible.
* At m = 4 there must be four assignments, including i of size at least four and another ordinary of size at least three. Their left sizes together with the two others sum to at least eleven, above 7+3. Smaller m is impossible by h ≤ 2m−1.

We need one consequence. If deleting **any** member of S destroys weak failure for this assignment of x on the full remaining labels, then the full left set L of i is contained in S.

Suppose instead that t belongs to L in D. In the m = 5 case the assigned ordinary triangle uses all three gaps on S. Its assigned noncut is its sole right contact on W by criticality. Thus its left set contains t. On S the four cuts give a tree on the five selected vertices, each cut joining exactly two vertices. Deleting a cut on the path from i to this triangle preserves connectivity on W via t. No vertex can lose its last right contact. The assigned vertices keep their noncut contacts, and any unassigned vertex either shares such a weak contact or is ordinary of size two with at least two right contacts on S. This contradicts the deletion condition.

At m = 6 each ternary has its sole right contact on W at its assigned leaf. Hence t belongs to an away block of T, both T gaps already being on S. That away block meets S in a pair. The pair cannot coincide with the edge of i, as replacing i by that active clique gives a conflict without i. Take on the path a vertex v of the i edge separating its other endpoint from a member of that pair beyond v. After deleting v, t connects the two remaining portions of the path via i and the away clique, adding the latter vertex to the conflict if necessary. All right contacts persist, since the weak ones are at leaves and all ordinary vertices have several. This again contradicts the deletion condition, proving L ⊆ S.

#### Comparing the two orientations

Suppose both fail. Their supports S,S' cover all n−1 labels besides x. A support of six containing y cannot have every label critical on its full left union and have its distinguished left set meet the exterior. This is exactly the six-label argument in [Part C](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-companion-forces-a-short-weak-failure). It uses that all weak right sets contain y and hence at most one noncut assignment is weak. Its proof for that support uses no excess bound.

If both sizes are at most six they must be disjoint sixes. Apply that argument on the side containing y, whose distinguished left set supplies the opposite right contact. If one size is seven, say |S| = 7, then y belongs to S' and |S'| ≤ 6. The supports intersect in at most one label. The distinguished left set of the second conflict contains at least three labels of S, since i has left size two on S in the first orientation and at most two gaps. It therefore meets the exterior of S'.

In the disjoint case, deleting any member of S preserves the opposite conflict, so destroys weak failure in the first orientation by taxon minimality. In the overlapping case let u be the common label. Then |S'| = 6. All labels of S' except possibly u are critical in the second conflict, since the first survives their deletion. By the six-label argument just recalled, u must be noncritical in that second conflict. Thus again deleting **any** member of S destroys weak failure in the first orientation. The consequence above gives L ⊆ S. As S' needs a right contact in L, the supports must overlap at u and i has just this right contact on S'.

The [six-label check above](#the-six-label-check) on S' gives a contradiction, since all weak right sets contain y on S'.

Thus at least one assignment passes. As in M §18, every full comparison conflict for a passing assignment misses the whole cell in its left union. Deleting y therefore forces the opposite assignment, which must fail weakly. Every support for that weak failure must contain y, so our chosen support has size at most six, with at most five vertices. In particular at seven columns the passing assignment occurs in at least two omissions retaining i. Omitting any binary separator of x,y forces the failing assignment, since a separator's left set contains y and cannot occur in a full comparison conflict for the passing assignment.

### Two ternaries on fifteen or more labels

**Theorem.** An incompatible seven-column family with every six columns and every proper taxon restriction displaying, at most five states per column, E = 2 and e ≤ 2, has at most fourteen labels.

It remains to treat two ternaries T,U and five binaries. Suppose n ≥ 15. Let X be the labels active in both ternaries. There are at least eleven. The active incidence forest has at most five edges, so there are at most five cells in X.

#### Triple cells and the shared labels

For a set C of all private binary gaps in one cell, weak passage gives the hypotheses of the projection of M §§18–20. In fact for n ≥ 15 weak passage also follows directly from M §17. A seven-label support must assign a noncut to each ternary and hence miss every companion, so two such supports cannot cover all other labels. This gives |C| ≤ 3, and in the equality case two different components of H(C) lying entirely in the gaps of one binary k. Each has size at most two. An all-private component is impossible, since a singleton would be in another cell and hence in a non-root clique of size at least two, and a pair would be copyable as at the end of §20. Thus a private triple requires **two distinct nonprivate labels, both gaps of the same binary**. They must have multiplicity two since e ≤ 2. If both belong to X they cannot be together in a different cell from C, since they would lie together in a non-root clique.

Consequently T,U have disjoint gap sets. Otherwise |X| ≥ 12 and at most one of them is nonprivate, requiring a private triple, but a gap shared by T,U cannot also be a binary gap alongside a second nonprivate label. Further, if both gaps of one ternary are shared with binaries, those two binary owners must coincide. Indeed all of X is then private and a private triple is again necessary.

#### A private label determines the owner of its cell

Let x be a private gap of i and y a companion in its cell. Suppose y has gap multiplicity at most two. Then y is a gap of i.

For completeness the following proof applies for n ≥ 14 too, provided T,U have disjoint gaps and any two gaps in one ternary shared with binaries are shared with the same binary. Assume y active in i. Write β for the weakly passing assignment at x. It joins the block of y, by choosing comparisons from an omission of i as in [Part C](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-cell-containing-a-private-gap-of-i-contains-only-gaps-of-i).

There is a displayed deletion of a column other than i or a label other than x,y still denying β. The [marker proof](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-smaller-instance-denying-β) applies. Briefly, a binary separator can itself be omitted. Without a separator merge x,y into a marker, taking the state of y in i and that of x elsewhere. Its display is equivalent to β by cherry expansion and restriction. If there is no indicated deletion then this new table is taxon-minimal incompatible, every six columns display, and the marker must acquire a gap by the singleton cover. A binary losing a block is impossible by essentiality. Losing two ternary blocks is ruled out by the all-binary bound. Losing just one gives a sole ternary on at least twelve labels with e at most the old e, impossible by [the one-ternary bound above](#one-nonbinary-column-in-a-smaller-obstruction).

Apply [Projection along the path from x to y](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#projection-along-the-path-from-x-to-y) in this displayed deletion. The union G of gaps of i and all binaries with a gap at y has size at most eight. At least thirteen labels remain, so at least five outside G. The proof there uses e ≤ 1 only to ensure that two distinct endpoint contacts of a retained chain cannot both be gaps of the deficient ternary. This remains true. The two end sets are in **different** principal binary columns and are disjoint within their common interval. Each endpoint label is active in its own end column and a gap in the other. Thus if both were gaps of the same ternary, they would be shared with different binary owners, contrary to the hypothesis. They are distinct and each already costs one excess incidence. All other steps apply unchanged, including the final use of disjoint ternary gaps. This proves the assertion.

#### Counting separators

First suppose one label has multiplicity three. All other labels are private. There are at least ten private labels in X and no private triple. Hence each of the five cells has exactly two private labels. They are gaps of the same binary by the preceding argument, and have a separator by copying. These five owners are distinct, since one binary cannot own four gaps. Each separator is a binary and no binary separates two different cells, as two blocks of a distinguishing ternary would cross its separating edge. Thus every binary separates a different owner's pair.

Otherwise every nonsingleton cell containing a private gap of i consists of gaps of i, and has size at most three. A pair involving one of its private labels requires a binary separator, since without one the other label can be restored beside the private one. Any three labels in such a cell require at least two separators unless the other two labels are both nonprivate and no separator distinguishes them. This follows because a binary cannot put three labels pairwise in different blocks. At most two nonprivate labels exist, so a cell without a private label has size at most two as well.

Writing t for the number of cells, we would need at least |X|−t ≥ 6 separators unless both nonprivate labels lie together in one cell with no separator distinguishing them. There are only five binaries and none can separate two cells. Thus the exception is necessary. There is no triple of private labels in any other cell, by the component observation above. Consequently the at least nine private labels in X must occur as four pairs and a singleton, the singleton sharing its cell with the two nonprivate labels. The five cells again have five distinct owners. Each binary must separate one other owner's cell, including one binary separating the singleton private label from both of its companions. In particular this case already fails if any binary has three private gaps, or if no binary has two nonprivate gaps.

In both cases draw an arrow from each binary i to the owner j of the cell it separates. This is a permutation without fixed points. For every coordinate T or U distinguishing the two cells, its block on the cell of i must lie entirely in the gaps of i. Indeed the opposite cell crosses the separating edge of i. At a private gap in the cell of i, both assignments occur with the coordinate retained, one in an omission of a separator of its cell and the other in at least two omissions by [weak passage](#weak-passage-with-two-ternaries-on-thirteen-labels). An active label in the first block would fix the assignment, since that block cannot also cross the edge.

As in [Saturation and two transpositions](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#saturation-and-two-transpositions), a coordinate changing along one arrow of a cycle changes along every preceding arrow, since the source block of a change cannot contain another owner's private label. Its values on the cycle are all distinct for the same reason. Three such blocks are impossible, covering at most nine labels where at least n−2 are needed. Thus every cycle is a transposition. This contradicts the odd number of owners and proves the theorem.

### Mobility in the smaller two-ternary family

Continue with seven essential columns, two ternaries, n ≥ 13, e ≤ 2, and every proper taxon restriction displaying. The following is independent of state minimality.

**A possible forced assignment.** Let i have blocks P,Q and private gap x. Suppose a ternary T with at least one private gap has a block L containing p in P and q in Q, and another block B containing x and a label y of Q. In every joint display these two T blocks force x into Q. Indeed L uses the separating edge of i, so B must stay on the side of y. Write U for the other ternary.

Delete T and merge x into Q of i. Every five of these six columns display by the forcing. If the six columns were incompatible, take a taxon-minimal incompatible restriction. The only labels that can be discarded are p,q,y, since the merger remains possible in every other original single-label deletion, and deleting x removes the merger. All uncovered labels survive, including x and any private T gap. But gaining gaps for them costs at least two lost blocks by the singleton cover, whereas the six columns have just one excess block. Hence the modified six columns display.

Now restore T, keeping the merger. The resulting seven columns are incompatible and every six display. The graph of states avoiding x is disconnected by the component argument of M §1, since x is uncovered. At least one component with x adjoined remains incompatible by gluing. It contains all of P, since P is a clique and its loss makes i redundant. It also contains q by the clique L. Thus only y can be outside this component by the same persistence under single-label deletion. At least one label is outside it, so y is isolated. We draw three conclusions.

1. In every column other than i in which y is active, it agrees with x. Otherwise its block would be a nonsingleton clique through y avoiding x. In particular **a second active label of i in B besides y is impossible**, since it could replace y as witness after deleting y. Also y cannot be in a U block different from that of x.
2. In the incompatible restriction deleting y after the merger, the graph of states avoiding x on the other labels is connected. Thus x acquires a singleton there by the component growth argument with six-column displays. No binary can lose a block by essentiality, so some ternary block was exactly {x,y}. In particular if y is a gap of U then B = {x,y}.
3. The only further deletions that could leave incompatibility are p and q. If each of these original single-label deletions admits the merger, the restriction deleting y after merger is taxon-minimal and has at least twelve labels with at most one excess block. The all-binary case is excluded. If one ternary remains then e has not increased, since the merger removed one gap, deleting y removed at least one more and losing one block added at most one. This contradicts [the sole-ternary bound](#one-nonbinary-column-in-a-smaller-obstruction).

Here is the version of **mobility** used below. Retain the private T gap hypothesis. Suppose every member of X with a private binary gap has its entire cell in the gaps of that binary. Then y cannot be active in U by conclusion 1. By conclusion 2, B = {x,y} is a T leaf with sole active contact x. Assume the T,U incidence tree is connected and remains so on deletion of either p or q. The latter condition follows from the first if i separates a repeated cell and p,q are chosen in that cell. Keep the active block names after any such deletion. The connected partitions force y into the U block of x in every display after the deletion.

* If y is a private U gap, the configuration is therefore impossible. In a display deleting p or q, first make that U assignment. In every other column except i the active values of x and y agree. Remove x and restore it beside y, permitting the merger in i. This gives conclusion 3.
* The same argument works when y has only one additional gap, in a binary h different from i, provided that on either deletion some block of T other than B still crosses i or h. With a crossing of i we retain the original force. With a crossing of h we can assign y in h to the block of x, since B avoids that cut, and then again copy x beside y. The assignments in U and h use the same display and may be made independently.

In particular when both ternary gap sets are private and the cell condition holds, a binary separating a cell must have every block of a distinguishing ternary that contains a private gap of the binary confined to its gaps. This refers to blocks other than the one containing the separated cell.

### Two ternaries without repeated gaps

**Theorem.** With six or seven essential columns, E = 2 and e = 0, an incompatible taxon-minimal family has at most twelve labels. Here every proper column subfamily displays and each column has at most five states.

The sole four-block case on at least thirteen labels is already excluded. With two ternaries and n ≥ 13, all labels are private. There are at least nine labels in X. No cell has three, by [the triple-cell argument](#triple-cells-and-the-shared-labels). Each pair has a common binary owner. Indeed [the path argument](#a-private-label-determines-the-owner-of-its-cell) still applies at n = 13, since y is private, giving |G| ≤ 6 with at least twelve labels remaining. In the marker step the sole-ternary bound applies on twelve labels. The argument works with six columns as well since their singleton cover still applies.

Thus there are five cells, either five pairs or four pairs and a singleton. Five pairs would require five separators. With seven columns the five owners and separators contradict the odd permutation argument above, and with six there are only four binaries. Hence n = 13, both ternaries have two gaps, and X consists of four pairs and a singleton z.

Call the four owners of the pairs A,B,C,D for now. Each binary separates at most one pair. Draw an arrow from an owner to the owner of the pair it separates, whenever it does so. On every arrow, for each ternary coordinate changing along the arrow, the block of its source consists entirely of gaps of that source binary. To check this even at six columns, take a private label x of the source with cell mate y. The mate is a gap of the source. If the source block of a changing coordinate contained an active label of the source binary, this would force x to that side because the target pair crosses the binary edge. This force survives deleting y, so it forces the weakly failing assignment. But deleting any label outside x, the at most six labels of its weak support and the three active witnesses of this force still leaves the force in place while requiring the passing assignment. Such a label exists, a contradiction.

#### A transposition of private pairs

There is a transposition of owners. Indeed at least three of the four owners have outgoing arrows. If all four do, there is a directed cycle. Otherwise the three arrows have distinct targets, since the remaining binary has to separate a fourth pair. Without a cycle there would be a directed path of length three. Choose a coordinate changing on the last arrow. It must also change on every preceding arrow, since at each source of a change its block cannot contain any other owner's private label. The three successive source blocks are distinct and each has at most three labels, whereas the three blocks together must cover eleven labels. The same argument excludes cycles of length at least three. It also precludes a third owner pointing into any transposition.

If there are four outgoing arrows, all owners therefore occur in two transpositions. Each ternary distinguishes exactly one, since distinguishing two would require four distinct source blocks. The pairs of a transposition share the third block of the other ternary. If there are just three arrows, there is one transposition and one arrow between the two remaining owners. In this case also the transposed pairs share a ternary coordinate. Otherwise both ternaries would have two small source blocks from the transposition and the two remaining pairs would coincide in the two third blocks, impossible.

With seven columns the fifth binary must have a gap by [the gapless split bound](#a-gapless-split-leaves-a-side-of-two), so it has precisely z and each owner has just its pair. With six columns there must be two transpositions. Choose one whose owners do not have z. In either case name the selected owners i,j, their pairs {x,y} and {a,b}, and the distinguishing coordinate T. Its two source blocks consist exactly of these pairs. The third block is denoted by D and the two private gaps by u,v.

We can choose this transposition so that every binary other than i,j is active on all four labels and constant on each of the two pairs individually. With four owners separating four pairs only a fifth binary can separate an additional pair, so select the other transposition if necessary. With three outgoing arrows, the fifth binary must separate the unserved pair among the remaining two owners. This proves the choice.

#### Replacing the four leaves

Up to relabeling the smaller blocks of i and j are respectively

    {a} ∪ B,          {x} ∪ C,

where B,C are nonempty subsets of {u,v}. Indeed D lies wholly on one side of each binary cut since the other owner's pair crosses the cut, and each block has size at least two. Both binaries are active on all labels outside the four.

There are at most two occupied corners between the original i,j blocks. If three were occupied, assigning either x or y to the appropriate block of i would fill the fourth. This label can take either assignment while preserving all original corners. The failing assignment is available after deleting the other private gap of i. For the passing assignment delete a label outside the root, a weak support of size at most six and three chosen corner witnesses. The failure survives this deletion, so the passing assignment is required. Both displays preclude four occupied corners. It follows that B = C, because unequal nonempty subsets would give at least two additional corners besides the large-large one.

As in [Replacing the four private labels](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#replacing-the-four-private-labels), the four leaves can now be put along a single edge. Here an extra binary may distinguish the two pairs as groups. To choose their order, first take a display retaining i,j,T and **all** binaries which distinguish the two pairs as groups, omitting the ternary that keeps them together. On the path from any member of B to any exterior label outside B and the four leaves, the edges of i,j are distinct, since one separates a,b and the other x,y and the two pair hulls are disjoint in T. Their order from B is the same for all these paths. A binary distinguishing the pairs as groups has its cut strictly between the two edges, since each of these edges is in the hull of the corresponding pair. Consequently all of its active exterior labels in B lie with the first pair and all other active exterior labels with the second.

Finally take a display omitting j and subdivide the separating edge of i. Move the four leaves onto it in the order just determined from the B side, with a before b in their pair and x before y in theirs. All labels outside the four have the same side prescribed by i and j, so both binaries display by cutting within their respective pairs. The two pairs in T occupy disjoint segments avoiding D, and the binaries distinguishing them as groups display by cutting between the pairs. Every other retained column previously had all four labels in a single block already using the edge, since it contained a,b. Its new hull stays in its old hull with the new twigs. This displays the whole family, a contradiction.

### A gapless binary in the fourteen-label regime

In an essential seven-column obstruction with E = 2, e ≤ 2 and n ≥ 14 no binary is gapless. Use the same witnesses and marker column as in [the gapless split argument](#a-gapless-split-leaves-a-side-of-two). The only nontrivial case is two ternaries, by the sole-nonbinary bound. For exterior size q ≥ 5 a binary witness would need at least four gaps. For q = 4 a column with marker gap must be ternary, so there are at least three binary witnesses needing nine gaps on four labels.

For q = 3 the three witnesses and one column with a marker gap use at most five exterior gap incidences. If the marker column is binary it needs three and at least one binary witness needs two. Both remaining witnesses must be ternaries without exterior gaps. Each then has the other two exterior labels as a whole block and loses it on marking. If the marker column is ternary there must be exactly two binary witnesses, already using four exterior gaps. The remaining witness is ternary, and its other two exterior labels must be a whole block since they cannot both be gaps. The marker column, with at most one exterior gap, also loses a block. In either case the marked side is all binary on at least twelve labels, impossible.

For q = 2 there are already two witnessed gaps. If no marker gap comes from having both exterior labels as gaps, the preceding estimates give at most one ternary in the marked family, and at most two excess gaps if that ternary remains. This is excluded at n−1 ≥ 13. Otherwise there are four exterior gap incidences, using up the entire excess, and exactly one marker gap of this kind. Write r for the number of other marker gaps, all costing a lost block. The marked side has E ≤ 2−r and e ≤ r. The only case beyond the all-binary and sole-ternary bounds has E = 2 and e = 0. It is excluded by [two ternaries without repeated gaps](#two-ternaries-without-repeated-gaps) for six essential columns on at least thirteen labels.

### The fourteen-label cell lemma

Continue in the two-ternary seven-column case with n = 14 and e ≤ 2. We show that T,U have disjoint gaps and every cell containing a private label consists of gaps of its owner.

#### Private companions

First let x,y be private binary gaps in the same cell. If their owners differ, use the [displayed deletion and path projection](#a-private-label-determines-the-owner-of-its-cell) without assuming the extra conditions there on the ternary gaps. There are at least thirteen labels remaining. There are just two possible principal binaries, the owners i,j of x,y, and |G| ≤ 6. Recall the projection with left union W, union S of the principal left sets, and a ternary N whose root block O is missed by W. The intervals are formed by the principal edges in the displayed deletion. At least three intervals meet S, and every label outside G belongs to S.

If this proof does not already give a weak conflict, some retained intermediate vertex has no weak right contact in S. Its left set is in an interval I contained in G and its root block is also in G. A binary would have at most 6+3 labels, so it is a ternary R. Its other away block contains every label outside G except possible R gaps, in a different interval J.

When at least one of the two endpoint contacts of the chain in I is active in N, the argument in [Part C](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#projection-along-the-path-from-x-to-y) puts an away block of N in I, precludes its use in the conflict by the comparison convention, and puts the other away block in J. Thus R differs from N and there must be a common ternary gap in a third interval meeting S. But with a common gap there are at most three labels outside X. At least 13−6−3 = 4 labels outside G lie in X and all in one cell, on the two away blocks in J. At most one of them is nonprivate. This would give a private triple, impossible by [the triple-cell observation](#triple-cells-and-the-shared-labels) since one excess is already used by the common ternary gap.

Otherwise both endpoint contacts are gaps of N. They are binary gaps too and use up the whole excess. In particular every label in X is private. In two other intervals meeting S there are N-active labels, since both N gaps lie in I. Thus both N away blocks are in those other intervals, so R differs from N. At least 13−6−2 = 5 labels outside G are active in R and N, since no N gap is outside G. They are together in the R block in J and must be together also in N, as its two away blocks are in different intervals and its root misses S. This again contradicts the triple-cell observation.

This proves that private companions have the same owner. It also works at n = 13 when T,U have disjoint gaps, since in the second case there would still be four private labels in one cell.

If the two ternaries shared a gap at n = 14, then |X| ≥ 11 with at least ten private labels, and no private triple is possible. The five private pairs would require the impossible odd permutation of the fifteen-label argument. Thus T,U have disjoint gaps. If both gaps of a ternary were shared with distinct binary owners, all of X would be private, again with no private triple and at least ten labels. This too is impossible. Consequently [the ordinary two-owner path argument](#a-private-label-determines-the-owner-of-its-cell) applies to any companion of multiplicity at most two.

#### A companion with three gaps

Suppose y is a companion with three gaps. All other labels are private and no private triple is possible. Thus X has at least nine private labels and at most one cell with just one private label. If x is a private label with y in its cell, and y is active in the owner i of x, use the displayed deletion argument again. If x has another private companion, omit a separator of those two private labels. This omission denies the passing assignment at x, since every comparison conflict misses the entire cell. Otherwise use any displayed deletion provided by the marker argument.

Here G comprises gaps of i and up to three binaries with gap y, so |G| ≤ 10 with at least thirteen labels remaining. In fact **some label of X outside G survives**. Indeed a binary outside these four has a gap by the fourteen-label gapless bound, necessarily a private label in X outside G. If none survived, a single such label z would have been deleted, and its binary would have only that gap. By the private companion result z is the only private label of its cell. But then x has another private companion and our deletion was a column, a contradiction.

There cannot be ten private labels in X, by the odd permutation argument on five private pairs. Hence |X| = 10, and the surviving label outside G gives |G| ≤ 9 since G ⊆ X. Now apply the path proof. Every endpoint contact in a retained chain interval within G is active in both ternaries. Each deficient ternary therefore has one away block in that interval, and the surviving label outside G is in its other away block. The comparison convention of [Part C](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#projection-along-the-path-from-x-to-y) applies. An intermediate binary lacking a weak right contact in S would have its root and left set in G, giving at most 9+3 = 12 labels, impossible. For two distinct deficient ternaries the other away blocks meet at the surviving label, leaving the same contradiction in a third interval from disjoint ternary gaps. This proves the cell lemma.

### Closing fourteen labels

We now exclude n = 14 with seven essential columns, E = 2, e ≤ 2. Continue with the two ternaries T,U, since the other case is already settled.

#### Four owners

Use [the fourteen-label cell lemma](#the-fourteen-label-cell-lemma). There are at least ten labels in X and at most five cells. Each nonsingleton cell with a private label has an owner binary whose gaps include the whole cell, so has size two or three. No owner owns two such cells. As in the fifteen-label count, a cell of size a needs at least a−1 distinct binary separators except possibly when it contains **both** nonprivate labels and neither is separated from the other. There is at most one such exception and it saves at most one separator. No binary separates two cells.

Thus |X| ≤ 11. Equality requires five cells and the exception just described. Exactly as in the fifteen-label argument, these would be four private pairs and a cell of one private and both nonprivate labels, with five owners separating five cells, impossible. Therefore |X| = 10 and both ternaries have two gaps. With four or fewer cells the exception would be needed, but then the other cells have at most two labels apiece, since [a private triple cannot coexist with both nonprivate labels together in another cell](#triple-cells-and-the-shared-labels). This gives at most nine labels in X. Thus five cells occur.

The sizes are therefore five pairs, a triple with three pairs and a singleton, or two triples with one pair and two singletons. When every binary separates an owned cell, the odd permutation argument works equally for any odd number of owners. Indeed among owners draw an arrow to the owner of the cell separated. Every owner has one outgoing arrow, and a changing coordinate has its source block contained in the gaps of the source, by weak passage and omission of a separator. Each cycle must be a transposition. No third owner can point into a transposition, since a coordinate distinguishing the two members would have to change also on the incoming arrow, requiring three distinct blocks each of size at most three. Hence all owners occur in transpositions.

* With five pairs, five owners are impossible. Consequently four are private pairs and the fifth cell consists of both nonprivate labels.
* With a triple and three pairs all four nonsingleton cells are owned. Otherwise the private triple would coexist with the two nonprivate labels together in another cell.
* With two triples, neither the separator exception nor a pair of two nonprivate labels is possible, by the same private triple observation. Thus all five binaries separate owned cells and there are just three owners, impossible.

We are left with four owned cells. Let R denote the fifth cell, either the pair of nonprivate labels or a singleton. As in [A transposition of private pairs](#a-transposition-of-private-pairs), there are at least three arrows between owners. With four arrows they form two transpositions, one distinguished by T and the other by U up to renaming. With just three, their targets are distinct, and the length-three path argument again gives a transposition together with one arrow between the other two owners. The two cells of the transposition share one ternary coordinate in this case too.

We distinguish two situations.

1. **Five separators needed on the four owned cells.** There is a triple requiring two separators. There are two transpositions. The binary outside the four owners must separate the triple, since each owner is targeted by its partner. Select the transposition of two pairs outside the triple.
2. **Four separators needed on the four owned cells.** Either R is the pair of two nonprivate labels or a triple consists of one private label and both nonprivate labels, with no separator between the latter. Indeed a triple with only one separator has this form by the copying criterion. Thus all four ternary gaps are private. Choose a transposition for which no other binary separates either cell. With three arrows every owned cell has a unique separator. With two transpositions choose the one unaffected by a possible additional separator. Prefer a transposition of two private pairs when the choice remains.

Write i,j for the selected owners and I,J for their cells respectively, distinguished by T and together in a block of U. All binary columns outside i,j are constant wherever active on I and separately on J. In situation 1, more holds. Every outside binary separates an owned cell of the other transposition, so crosses the third T block and a different U block from that of I,J. It is constant wherever active on the U block of I,J and on each of the two T blocks of I,J.

#### Two useful incidence tests

The active graph of T,U is a tree on six vertices, since there are five cells. At most one incidence edge has a sole label, the possible singleton R. All exposed splits or unique-neighbor mergers below persist in every original single-label deletion except possibly that one label, by retaining the names of singleton restrictions. This follows from the two connected partitions argument in [Connected ternary pairs](#connected-ternary-pairs-at-sixteen-labels).

First, no leaf block of this tree contains an opposite private gap x. Otherwise merge x into its unique neighbor's block in the opposite column. Deleting the column of the leaf gives six modified columns with every five displaying. If they are incompatible, a minimal incompatible restriction has at least thirteen labels by persistence, and the uncovered x must gain a gap by the singleton cover. This leaves all binaries, impossible. Thus all seven modified columns now display on every six, while remaining incompatible together. The same restriction argument gives at least thirteen labels with at most one ternary. If a ternary remains, losing exactly one block and making the merger gives e at most the old e since any discarded label had a gap. Both cases are excluded.

Second, a degree-two vertex of this tree with no opposite gap cannot expose a split having at least four labels in **repeated** intersections on each side. Suppose such a split S occurs. Delete T,U and adjoin S. All five-column subfamilies display by the split, so the six all-binary columns display. Otherwise a minimal incompatible restriction would retain at least thirteen labels by persistence. Now replace just T by S, or just U by S. In either case every six columns display by the previous step. If the modified seven columns were incompatible, a minimal incompatible restriction would still have at least thirteen labels with at most one ternary. If a ternary remains no blocks have been lost, and e has not increased, since both deleted-column gaps survive as labels and any possible discarded label belonged to an active intersection and had a gap elsewhere. Again impossible.

Thus all seven omissions admit S. Mark its two sides. At least one marked side is incompatible, and on that side every column is essential by projection. Every exterior label of a repeated intersection must be a sole exterior contact of a crossing block. Indeed deleting it preserves S and could otherwise be projected onto the unchanged marked side. These witnesses are distinct columns. One ternary, the one opposite the vacant vertex, has no crossing block, so at least three of the four witnesses are binary. Each must make every other exterior label a gap, since its two blocks must meet the incompatible marked side. More than four exterior labels are impossible by the gap budget, and on four labels nine incidences exceed e ≤ 2. This proves the second test.

#### The selected blocks of T

Let A,B be the T blocks of I,J and D its third block. The changing-coordinate observation gives A contained in the gaps of i, B contained in the gaps of j. We show A = I and B = J.

An extra label of X in A could only be in R. If R is the two-label cell, both labels would have to belong to A and the gap budget of i fails. So let R be a singleton r in A. The U block of r differs from the one containing I,J. When there are two transpositions this block contains a cell of the other transposition. When there are three arrows and the U block of r contains no other cell, it would be a leaf containing a private T gap, because in that situation the ternary gaps are private and every block has at least two labels. The first incidence test excludes this. Thus in either case the U block of r also touches D, and the U block of I,J does not touch D by acyclicity. Now A has degree two and no opposite gap, since it already contains a pair and r. Its split has the two selected cells on one side and the two other owned cells on the other, violating the second incidence test. This excludes extras in X for A and similarly B.

It remains to check a U gap in A or B, possible only in situation 1. We record a constraint on any **private triple** in that situation. Both nonprivate labels are gaps of a binary k separating the triple. In fact the projection of M §20 gives the two components in the gaps of k. Each must use a nonprivate label. The triple itself consists entirely of the three gaps of one owner. In the projected conflicting pair at least one column had a gap in the triple, so it was that owner, and k is the other mixed column, active on the triple and separating it. At least one of the two components is a singleton and hence cannot be an X label in a different cell, since such a label lies in a non-root clique. Nor can a further X label lie in the triple cell, since its owner has no more gaps. Thus at least one nonprivate label is outside X. In particular k is distinct from i,j, which separate each other's cells.

Suppose a U gap w lies in A. It is also a gap of i, so the other transposition cannot contain a private triple by the constraint just proved. Its triple therefore uses the other nonprivate label. Both I and J are private pairs. In j the label w is active and agrees with one member of I. In all other binaries except i it also agrees with that member wherever active, by constancy on A in situation 1. Both are gaps of i, they agree in T, and w is a gap of U. Deleting w and restoring it beside that member displays the family. This contradiction and its symmetric version prove A = I and B = J.

#### The exterior labels and the order of the cuts

Write u,v for the T gaps. Both are active in i and j. This is immediate in situation 2. In situation 1, suppose u is a gap of i. The private triple constraint again implies the triple of the other transposition uses the other nonprivate label and I,J are both private pairs. In U the label u lies with I,J, since the other two U blocks are contained in the gaps of the two other owners, and a third gap of u would exhaust the excess before counting the triple. Now u agrees in j with some member of I, is a gap of i and T, and agrees with that member in all remaining columns by constancy on the U block. This is again copyable, impossible. The other cases are symmetric.

At least one selected cell is a fully private pair. Indeed in situation 1 the other triple either uses a nonprivate label or is private, when at least one nonprivate label is outside X by the constraint above. In situation 2 the only alternative to two private pairs is a triple and a private pair. Name the private pair J = {a,b}. With the T blocks now known, D is entirely on the large side of each binary cut in any joint display. This includes gaps of the binary inside D, since each cut is used by the other cell's hull and there are active D labels.

Call the subsets of {u,v} on the small sides of i and j respectively P and Q. For i the small side is a, say, together with P, so P is nonempty. For j it is a nonempty proper part of I together with Q. If Q is empty the part has at least two labels, so I is the exceptional triple. Its two nonprivate members are together in j, opposite its private member, and must constitute this small side. Take a display omitting j, remove those two leaves and restore them as a cherry beside the private member of I. This preserves every other column, since no other binary separates any two members of I, and all three are gaps of i and together in T,U. It also displays j, impossible.

Thus P,Q are nonempty. As in [Replacing the four leaves](#replacing-the-four-leaves), at most two original i,j corners are occupied. Indeed a,b are private gaps of j separated by i, so any missing corner could be filled if three were occupied, using either assignment at a or b while retaining the witnesses. The failing assignment follows by deleting the other member and the passing one by deleting outside a support and the witnesses. A large-large contact exists in D. Hence P = Q.

In situation 1 every other binary is constant on its active labels in I,J jointly and contains all of a,b. In situation 2, a binary distinguishing I and J as groups is active on opposite sides of each of the two selected cuts within the corresponding cells. This is automatic for private pairs. For the exceptional triple the separating binary j puts its private member opposite the other two, so only a binary having gaps at both other members could be an exception. Such a binary cannot own another private pair. It must be the fifth binary. With two transpositions we would have selected the private-pair transposition unless this fifth binary also separates a cell there. In that case its cut crosses a different U block and it is constant on its active labels in I,J. With three arrows the fifth binary separates the unserved cell of the remaining arrow. That cell is its source and has a small U block contained in its owner's gaps, different from the U block of I,J. Again the fifth binary is constant on I,J wherever active.

We can therefore repeat the order argument of [Replacing the four leaves](#replacing-the-four-leaves). In an omission of U take the order of the i,j edges from P toward D. Every outside binary distinguishing the two groups has its separating edge between those two edges, since its active labels in each group span the corresponding edge. Hence it places its active labels of P with the nearer group and those of D with the farther group. This works also for labels in D which are gaps of i or j, since the T block D stays wholly on the large side of both cuts.

In a display omitting j subdivide the i edge and move the leaves of I,J onto it in that order, putting within each group the labels on the small side of its separating cut first. Both groups now have disjoint segments avoiding D. The cuts inside the groups display i,j and the cut between them handles all outside binaries distinguishing the groups. Every other column except T already had its active group labels together in a block using the edge since it contained a,b. This includes U and preserves all these columns. The resulting display of the whole family is impossible. This proves the fourteen-label exclusion.

### Thirteen labels with a common ternary gap

Continue with seven essential columns, E = 2, e ≤ 2, n = 13 and two ternaries. We first extend the private companion conclusion to the case of a common ternary gap. This case needs a separate check because just twelve labels can remain in the displayed deletion. There is no private triple by [the triple-cell observation](#triple-cells-and-the-shared-labels), since the common gap already uses an excess incidence. There are at least ten labels in X and at most one of them is nonprivate.

#### Finishing private companions

Suppose private x,y in the same cell have different binary owners i,j. Use the [private companion proof](#private-companions) and its notation. The only surviving possibility has a common gap s of the two ternaries and two deficient ternaries R,N in the proof, with both large away blocks together in interval J and both other away blocks in interval I. The labels outside G in X in the displayed deletion are together in a single cell. At least 12−6−3 = 3 such labels remain there, so equality holds. Otherwise three would be private. In particular these labels include one nonprivate binary gap. There are exactly three labels outside X, namely s and one private gap of each ternary. We have |X| = 10, with nine private labels. All six labels of G are private binary gaps. The displayed deletion removes one label z of X outside G, and all three labels outside X survive. No column deletion can deny the passing assignment, because it would leave at least four members of X outside G. Thus x,y have no separator.

The label z is the only possible deletion giving the denial among labels other than x,y. Indeed there are four labels in X outside the original G, and a second such deletion would give two overlapping triples in a single cell, making a cell with at least three private labels. In the marker argument, therefore, merging x,y and deleting z gives a taxon-minimal incompatible seven-column family with every six displaying. Its marker must be a gap. This cannot come from a binary losing a block. Thus in the displayed deletion one ternary has root block exactly {x,y}. This must be N. Indeed R supplies an intermediate left set in I, not strengthened by our comparison convention. It must have a right contact in W, the full left union in the path argument, which avoids x,y. Hence the R root block is larger.

The active incidence graph in the original family has five edges by the nine private labels, so is a tree. At most one edge has just a single label, since the nine private labels have multiplicities 2,2,2,2,1 across the cells. Thus the first [incidence test](#two-useful-incidence-tests) still applies. The common ternary gap s does not affect a unique-neighbor merger of a private gap. At least twelve labels remain in the minimal incompatible restrictions there, sufficient for the all-binary bound and for the sole-ternary bound when one block is lost. In the latter case e has not increased since the only discardable label is active in both ternaries. In particular a leaf cannot contain an opposite private gap.

The R block in J contains the private gap of N, which lies outside G. In the displayed deletion that R block meets only the N block in J. The other N blocks are in I and at {x,y}. Thus z must be in the R block in J and in a different N block, or the R block would be a forbidden leaf.

Here a more direct count finishes the argument. The only X labels in the R block in J after deletion are the three outside G. Indeed in J any further X label would also be in the N block in J, giving three private members of a cell. Thus z, lying in a different N block, occupies a singleton cell before deletion. The six labels of G must therefore consist of three cells of two private labels each.

Besides x,y there is a second pair with one private gap of each of i,j. To see this, in making the original path projection we may keep just **one** intermediate clique for each indirect connection. In any such interval all labels besides x,y are private gaps of exactly one of i,j. Each belongs to precisely one of the required end sets, since their sides are fixed on the interval. A chain joining the end sets without x,y must have a clique touching both. Choose these single cliques before taking the deficient R. Its intermediate clique then contains two opposite contacts, one private in i and one private in j. They are in the same N away block in I too, so give the second pair.

The remaining pair also has one private gap of each owner, since each has three in G. It belongs to the R root block, which contains a label of W in G outside the first pair. Its N block is either the block in I containing the second pair, or the block in J containing the exterior triple. Apply the earlier marker argument to this remaining pair. The same union G and the same unique deletion z are necessary, since the four exterior X labels consist of the triple and z. In the deletion one ternary root block for this pair must therefore be exactly that pair. Yet its R block also contains x,y and its N block has the additional labels just described. This contradiction proves the private companion claim.

#### Excluding the common gap

There are at least nine private labels in X. Ten would give the impossible odd permutation of five owners. Thus there are nine, in four pairs and a singleton. The only other label in X is a nonprivate gap shared by two binaries. In particular each ternary has one private gap besides the common gap.

Apply the arrow argument of [A transposition of private pairs](#a-transposition-of-private-pairs) to the four private pairs, ignoring the remaining two labels for the arrows. There is a transposition with no additional separator of either private pair. Name the owners i,j. Their pairs have a common U block and distinct T blocks each contained in its respective owner's gaps.

Each of these T blocks is exactly its pair. An added private label in X would be a third gap of the corresponding owner, say i, and would have to be in a different U block. The U block of the selected pairs crosses i. Every other label of the U block of that extra private gap is active in i, since all three gaps are already in the selected T block. By [conclusion 1 of the mobility argument](#mobility-in-the-smaller-two-ternary-family), each such label would be in that same T block or a T gap. The former is impossible since i is inactive throughout the selected T block. The latter would make the U block a leaf with an opposite private gap, already excluded by the first incidence test. An added nonprivate label of X in a different cell would bring along a private member of that cell, already excluded. If it is in the same cell, the pair and this label are all gaps of i. Each of the two private labels would need a separator from the added label as well as from one another. This requires two separators of the three labels. In this case choose the transposition avoiding this cell as follows. Four private pairs already need four distinct separators. A second separator in this cell leaves all five binaries separating cells containing private pairs. Every owner then points to another such owner, since even a separator distinguishing only the added label from the pair crosses the same coordinate blocks. The changing-coordinate proof still applies, so there are two transpositions, and we use the other one. Finally the private U gap is active in the binary and cannot enlarge either selected T block.

Both T gaps, including the common gap, are active in i,j. The selected pairs consist of private labels. In T the third block D lies wholly on the large side of each of the i,j cuts since the opposite pair crosses it and it has active labels there. This includes any i,j gaps within D. Every outside binary is active on all four selected labels and constant separately on the two pairs. The argument of [Replacing the four leaves](#replacing-the-four-leaves) now applies unchanged, treating every member of D as on the large side of both cuts, even if a gap in one of them. In particular the path order is valid for every such label since the block D cannot cross either separating edge. The resulting display excludes a common ternary gap.

### Thirteen labels with disjoint ternary gaps

Continue with seven essential columns, E = 2, e ≤ 2, n = 13. Assume disjoint ternary gaps. Private companions have the same owner by [Private companions](#private-companions). We extend this to any companion by sharpening the path argument at its last step.

Let x be a private gap of i in a cell with y, where y is nonprivate and active in i. Use the displayed deletion denying the passing assignment exactly as in [the path argument](#a-private-label-determines-the-owner-of-its-cell). Whenever x has a private companion, choose the omission of a separator from that private companion. Keep the original labels of X, restricting to those surviving in the displayed deletion. Write G for the gaps of i and of binaries having a gap at y, using only surviving incidences as before.

#### If some member of X survives outside G

As in [Part C](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#projection-along-the-path-from-x-to-y), any required indirect connection lies in an interval I within G. Its two endpoint contacts are binary gaps of distinct principal columns, each active in one and a gap in the other. At least one is active in the deficient ternary N since y already consumes at least one excess incidence. This puts one away block of N in I. The member of X outside G is in the other away block and serves also in any second deficient ternary. Thus the comparison convention and the third-interval contradiction apply just as before.

An intermediate binary without weak contact in the principal left union S is impossible. For y of multiplicity two it could cover at most |G|+3 ≤ 11 labels. For multiplicity three every ternary gap is private and therefore outside G and active in every binary. Such a gap survives, since |X| ≤ 11 by the private pair bound and at most one label was lost. It belongs to S and not to I, contradicting the absence of a weak right contact. Hence the projection gives a weak conflict, impossible.

#### If every surviving member of X lies in G

Suppose first that y has multiplicity two. As |X| ≥ 9 and |G| ≤ 8, we must have |X| = 9, the deletion was one label, and G consists of precisely the other eight members of X. The three binaries in its definition use three gaps each, disjoint except at y. In particular every gap of each of those binaries survives.

Suppose instead that y has multiplicity three. Then all other labels are private, the ternary gaps are private and G consists only of members of X. Unless a case handled separately below occurs, each ternary has an active label outside G. Such a label suffices to make the same comparison convention work for a ternary whose root block misses S. A deficient binary is still impossible by the preceding paragraph in both multiplicity cases.

In both situations every label of a required indirect chain interval I, apart from x,y, is a gap of exactly one of the two principal end columns of the chain. For multiplicity three, y is the only repeated gap. For multiplicity two, use the equality case of |G| = 8. The two end sets therefore partition the labels there other than x,y, since their sides are fixed on the interval and there is no direct contact. When such a chain is needed, keep **just one intermediate clique** touching both end sets. It exists because a chain of intersecting cliques joins them, and x,y are absent from the conflict's left union.

If one of these intermediate vertices has no weak right contact in S, it is a ternary R. Its left set in I is not strengthened, since the other away set contains a label outside G. Thus it cannot be the ternary N whose root is missed by the full conflict. The two contacts of this one clique are in X, hence in the same N away block as well, since the other N away block contains a label outside G. These contacts are therefore in the same cell, while belonging to the gaps of different principal columns and each active in the other. They cannot both be private by [Private companions](#private-companions). This finishes multiplicity three, subject to the case deferred below.

For multiplicity two, one of the two contacts must be a second nonprivate label t and the other a private label w. The second binary gap of t must be in a fourth binary b outside the three defining G, by the disjointness there except at y. Apply the preceding necessary condition for a companion of multiplicity two to w,t, since t is active in the owner of w. This requires three gaps in b as well. But there are just |X|+2 = 11 binary gap incidences, as y,t are the only nonprivate labels. Four binaries with three gaps each are impossible. Hence in either case all kept vertices have weak right contacts in S, yielding the forbidden weak conflict.

#### The deferred multiplicity-three case

Suppose some ternary has no active label outside G. The other ternary therefore has no remaining gap by disjointness and privacy. We have |X| ≤ 10, since eleven would give ten private labels in five pairs and the impossible odd permutation. Thus there are at least three ternary gaps, and the only possibility is that there were three, with the sole gap of one ternary deleted. We have |X| = 10 and G = X. In particular there are four private pairs and a singleton private label x, the latter because we would have used a column omission if x had a private companion. The fifth cell consists of x,y.

All four pair owners are among the four binaries defining G, so i owns one of the pairs. The binary i cannot separate another cell, since a distinguishing coordinate from the cell of x,y would force the private gap x beside y even after the displayed deletion. Indeed the deleted label is a ternary gap, so that cell and x,y survive. This contradicts denial of the passing assignment. Therefore there are precisely three owner arrows and a transposition, with each pair having a unique separator. The two selected owners are different from i. Their respective small blocks in the distinguishing ternary equal their private pairs. An extra active intersection would have to contain both x,y, exceeding the gap budget, and opposite ternary gaps are private. All gaps of the distinguishing ternary are active in the two binaries. The [four-leaf replacement](#replacing-the-four-leaves) again applies. It only requires the common small-side exterior set to be nonempty and is valid also with a single ternary gap and with binary gaps inside the third block staying on its side. This excludes the deferred case.

We have proved that every cell of X containing a private label consists entirely of gaps of its owner.

#### A cell cannot have three private labels of one binary

The following simplification applies whenever the cell lemma and weak passage have been established. Suppose C consists of three private labels of i. At least two binaries separate C, since any two members need a separator. In the projection of M §§18–20 the incompatible pair of projected mixed columns must consist of i and one such separator k. Indeed §20 shows that one had a gap in C, and all three gaps were in i.

Omit a different separator l. Every private label of C is separated by l from a companion, so the omission forces every one of the weakly failing assignments. A separating edge of i realizes these assignments simultaneously. The graph H(C) is unchanged because l was mixed on C. Hence projecting this displayed omission onto C and the component symbols still gives the incompatible pair i,k, a contradiction. This dispenses with all private triples once ownership is known.

#### Transfer of the previous cell counts

The proof of [Closing fourteen labels](#closing-fourteen-labels) applies also at thirteen labels if |X| ≥ 10. For clarity, here are the only budget changes. There are at most three ternary gaps in total. In the incidence tests a discarded sole contact still leaves twelve labels, enough for the all-binary and sole-ternary bounds. On replacing one ternary by a split, if the other ternary remains, no block is lost and e is at most two, since the only discardable label was active in both and had a binary gap. The argument on a path with just three owner arrows uses privacy of the ternary gaps, not their exact number. In the repair use all gaps of the distinguishing ternary in place of u,v. If none occur, the small binary block containing a cannot reach size two. The rest only uses that any gaps present are active in both selected owners, and that D contains common active labels, which is still true since it has at least five labels and each selected binary has at most one further gap outside the two cells. Thus |X| = 9 remains, with two gaps in each ternary.

Here is more detail on this transfer. As before, at most eleven complete labels fit. Eleven would require four private pairs and a triple, giving the odd permutation already excluded. At ten complete labels there must be five cells. With at most four, the required separator saving needs both nonprivate labels together and then at most nine labels fit. There are four owned cells after the odd permutation exclusion. The three gaps of the two ternaries have distribution one and two. At most one cell is a singleton. In the merger test the merger pays for any new singleton, and in the split test a surviving ternary means no block was lost. Both tests therefore still reach the all-binary bound or the one-ternary bound with at most two excess gap incidences.

For the selected transposition the distinguishing coordinate has one or two gaps. The copying argument gives activity in both selected owners also when there is just one gap. Both small-side exterior subsets must be nonempty. For one gap they coincide immediately. For two, the common large-large contact and the two-corner bound give equality as before. At least one selected cell is a pair, so the third block has at least $13-2-3-2=6$ labels. The common contact and the order of the selected cuts therefore persist.

### Nine complete labels in the two-ternary problem

It remains to exclude two ternaries T,U with two disjoint gaps each and five binary columns, on thirteen labels with e ≤ 2. There are nine complete labels X and four other labels Y. The preceding arguments give the following small search. It uses no assumption that a binary has any gap or that a gap of T or U is private.

* At most two labels in X are nonprivate. Each cell with a private label consists entirely of gaps of its binary owner, so has at most three labels, including at most two private ones. A cell with no private label has size at most two as well. There are at least four cells for the at least seven private labels. The active incidence graph on the six ternary blocks is a forest, so at most five cells occur. Every triple has a nonprivate member, so there are at most two triples.
* In a cell with a private label x of i and another label y, a binary must separate x and y. Otherwise delete y and restore it beside x in a display. More generally the same copying argument applies to any pair whose sets of gap owners are comparable by inclusion. Call the private labels in nonsingleton cells marked.
* For a column D other than i, suppose one D block crosses the cut of i. Then any other D block containing a marked x of i must lie in the gaps of i, provided D is not a separator of the cell of x. Indeed [weak passage](#weak-passage-with-two-ternaries-on-thirteen-labels) gives two omissions retaining i with the passing assignment, so one retains D. Omit a separator of x from a companion for the other assignment, again retaining D. An i-active label in that other D block would force a fixed assignment in these displays. The same argument applies to a ternary D, which cannot separate a cell.

#### Enumeration of the two ternaries

The program `two13.py` uses the values 0,1,2 for the three blocks of each ternary and 3 for either singleton, with each occurrence denoting a separate singleton state. It chooses four or five distinct occupied pairs of block values, tests acyclicity by joining components, then adds copies to obtain nine labels, respecting the size and triple bounds. It appends two rows of each of the forms (a,3) and (3,b), and requires all six blocks to have size at least two. It minimizes the occupied set, then the multiset of complete rows, then the multiset of other rows, using separate permutations of the three states and swapping the two columns. At each stage only symmetries of the preceding choices are used. Thus at least one representative is retained. Within each resulting table the first nine rows group the cells by decreasing size and then block values.

#### Coverage of the binary search

1. For each subset of Y of size at most two to receive binary gaps, `Library` enumerates the binary owner sets at these labels and throughout X. Each selected label has at least one owner. Charge one for each selected label of Y and one for every further owner after the first in each processed row. This is exactly e. Check each binary's three-gap capacity, the bound of two private labels per cell, and that a private label's owner is also an owner of every other label of its cell. Unselected members of Y have no binary gaps. The library depends only on cell sizes and the selected subset.
2. Use nondecreasing integer owner masks within each complete cell, with bit zero for the first binary. For two consecutive binary columns with identical gap histories so far, do not use the second at a label without the first. Among all reorderings of binaries and reorderings within the cells take a lexicographically least mask sequence. Either violation would admit a decrease, by swapping labels or globally swapping the two columns without changing any earlier mask. These two symmetry tests are therefore simultaneous.
3. For each pair requiring separation, `cover` either finds it already separated or chooses a new binary to separate it and fixes the entire cut within the active part of that cell. One side is designated by the first label in the pair. A binary cannot separate two cells, since in a coordinate distinguishing them two blocks would cross. On a branch consistent with an actual solution, if no previous choice covers the pair then one can always choose a still unused separator and its actual cut. Apply the marked-label restriction for both ternaries when choosing the separator. The restriction also applies to any other cut in the completed search.
4. The binary menus try every bipartition of the active labels into sides of size at least two up to reversal. The test `yes` requires some assignment of the gaps to give a full split which displays with T and U. Keep the cuts agreeing up to reversal with any choice made in item 3, imposing the marked-label restriction on all cuts. Recursively try the resulting menus in order of size. On each pair of binaries test that they do not realize four corners and impose the marked-label restriction in both directions. The code allows the exception for a binary separating any part of the marked cell.
5. For each label z, turn each block missing z into a clique and require the union to be connected on the other labels. Otherwise the displays on each component with z adjoined, which exist by taxon minimality, can be glued at z. Only states containing z can meet several components. To keep z a leaf attach it to the joining vertex.
6. Test display exactly by the following split procedure, also used in the ternary menu test of item 4. In each binary assign all its gaps to its two blocks in every possible way. In each ternary assign the two gaps to its three blocks and choose two distinct terminal blocks in all three ways. The options consist of one full cut in the binary case and the two cuts isolating the terminal blocks in the ternary case. The implementation pads single cuts with the empty set. Two cuts can coexist precisely when some corner is empty. Search for one option per column, requiring this compatibility between every pair of cuts. In a display, extend the disjoint connected block hulls to a partition into connected regions, giving cuts of this form. Conversely, orient the cuts away from a fixed leaf. The far sides of compatible cuts are nested or disjoint, so placing them and the singleton leaves in the inclusion tree realizes all cuts. The terminal cuts separate all the blocks of the ternary. Every original singleton is a leaf and imposes no further constraint. This proves exactness. The routine `CSP` extends a column with fewest remaining options and intersects the remaining domains with its compatibility masks.

#### Replaying the thirteen-label calculation

The two source files are in the appendix. Use Python 3.10 or later and a C++20 compiler with at least 32-bit unsigned integers. Leave assertions enabled. We used GCC 13.3. Run with LF line endings.

```sh
python3 -I -B two13.py > two13.txt
wc -l two13.txt
sha256sum two13.txt
g++ -std=c++20 -O3 -march=native -Wall -Wextra -Wpedantic two13.cpp -o check13
./check13 < two13.txt
```

The input has 1,300 lines, SHA-256 `9bd75bb84f5399600867cf27d29ed829c1eb702d667358bbc008548978b592c2`. The cumulative final counts allow repetitions. The unused prefit counter is zero.

| Quantity | Count |
|---|---:|
| Gap systems across the tables | 784,238 |
| Choices reaching the end of the required pairs | 294,723 |
| Visits in the search of the menus | 363,432,554 |
| Completed assignments | 298,071,708 |
| Connected at every label | 47,748,808 |
| Full display | 27,270,064 |
| Failed a single-column omission | 20,478,744 |
| Left | 0 |

Every connected family therefore displays or fails the requirement on its omissions. This excludes the final two-ternary case.

#### Hand count of ternary tables

Ignore the block names and interchange the two colors of the bipartition when possible. On each occupied edge put its multiplicity among the nine complete labels. The possible multisets in decreasing order are

| Edges | Types |
|---|---|
| 5 | $A=22221,\ B=32211,\ C=33111$ |
| 4 | $D=3222,\ E=3321$ |

Each side of the graph gets two additional block contacts from the four labels outside X. A vertex requires $\max(0,2-d)$ such contacts, where d is the sum of its incident weights. Subtract these requirements from two on each side. A negative remainder gives no extension. For remainders $0,1,2$ the remaining multisets on three vertices have counts $1,3,6$. Under a transposition of two vertices the fixed counts are $1,1,2$. If an automorphism interchanges the sides, count on just one side under its square.

The following tables give the fixed-weighting sums including these extensions. Average over automorphisms. Each parenthesized entry has coordinates in weight-type order.

| Five-edge shape | Identity | Other fixed sums | Orbit counts |
|---|---:|---|---:|
| Six-vertex path | (144,675,171) | reversal (6,9,9) | (75,342,90) |
| Three arms of lengths 1,2,2 | (126,504,105) | long-arm swap (2,6,3) | (64,255,54) |
| Double star | (108,360,60) | two single leaf swaps each (24,32,14), double swap (4,4,4), two side involutions each (6,6,6), two four-cycles each (2,0,0) | (22,55,13) |
| Total | | | **(161,652,157)** |

The five-edge trees have degree sequences on each side $(2,2,1)$ or $(3,1,1)$. This gives precisely those three shapes. For example, on the path the middle weight in a reversal-fixed assignment is odd. For B and C the outer repeated pair of edges can have weight one or greater, giving $3+6=9$ fixed extensions in either type.

| Four-edge shape | Identity | Other nonzero fixed sums | Orbit counts |
|---|---:|---|---:|
| Isolate and five-vertex path | (24,54) | none | (12,27) |
| Isolate and arms of lengths 1,1,2 | (24,36) | short-arm swap (4,2) | (14,19) |
| Two three-vertex paths | (144,216) | two single leaf swaps each (24,12) | (24,30) |
| Edge and four-vertex path | (144,243) | side swap (12,9) | (78,126) |
| Total | | | **(128,202)** |

These are the component sizes $1+5,\ 3+3,\ 2+4$, with both parts of the bipartition of size three. The automorphism orders in table order are $2,2,8,2$. The input count is $161+652+157+128+202=1300$.

The Python loops use exactly these weights and contact allocations. The acyclicity check joins the endpoints of each distinct edge. Minimization first by the occupied graph, then by the weighted graph under its stabilizer, then by the extra rows under the remaining stabilizer gives the same orbits. Sorting the output by cell size does not change the row set.

#### Hand count of binary gap systems

For one table the gap count depends only on its size type. Within X write the extra cost of a mask as its weight minus one. Selecting a Y row for binary gaps consumes its whole mask weight. Each row of the following table counts a fixed choice of the selected Y labels. Multiply the one-Y column by four and the two-Y column by six.

| Type | X only at costs 0,1,2 | One Y | Two Y | Total |
|---|---:|---:|---:|---:|
| A | (5,78,794) | 329 | 73 | 2,631 |
| B | (0,22,247) | 63 | 0 | 521 |
| C | (0,0,35) | 0 | 0 | 35 |
| D | (0,4,49) | 13 | 0 | 105 |
| E | (0,0,10) | 0 | 0 | 10 |

Here are counting details. Columns are named in order of first use. Columns first used together are ordered by the first later distinction. A pure pair consumes two of the three slots of a distinct column. For a triple with one shared member the base owner consumes all three and a second owner consumes one. For a triple with two shared members the two additional owners are tried in increasing mask order. If both first appear at these different rows, they have different histories thereafter.

* For C the two triples have either the same extra owner or different ones. The three singleton cells then have 10 or 25 choices. For E the final pair and singleton have 3 or 7 choices.
* For D the extra owner at cost one is a pair owner or a spare, giving $3+1$ choices. With one Y there are $3\cdot3+4=13$. At cost two the possibilities are a weight-three mask in the triple, two double masks in the triple, or one double in the triple and one in a pair. The counts are $6+13+30=49$.
* For B at cost one the extra owner can be one of the two pair owners or an outside column. The two singleton cells give $2\cdot4+14=22$ choices. With one Y the count is $2\cdot10+43=63$. At cost two the preceding three possibilities give 26, 63 and 106 choices, respectively. A double in the triple and one in a singleton gives 52 more.
* For A at cost zero the singleton has five choices. With cost one a double mask in the singleton or a pair gives $10+68=78$. The single-Y entries from costs zero and one are 55 and 274. Two Y labels use two single masks, giving $4\cdot13+21=73$. At cost two a weight-three mask in the singleton or in a pair gives 10 or 84, a double in a pair and in the singleton gives 112, and doubles in two different pairs give 300.

For the remaining A count, both labels in one pair have double masks. For $k=0,1,2,3$ preceding private pairs, the respective counts are $88,78,67,55$. One way to check these small numbers is to take i old and $2-i$ fresh columns in the first mask. In the second take j other old columns, l of the fresh ones as a prefix, and $h=2-j-l$ new columns. Retain the choices with available capacity and second mask at least the first. The three remaining groups eligible for a private pair have sizes

$$
a=2-i-l,\qquad b=h,\qquad c=5-k-(2-i)-h .
$$

For each choice of the actual two masks sum over $u+v+w=3-k$ with the three entries nonnegative and bounded by $a,b,c$, respectively. The summand is

$$
\frac{(3-k)!}{u!\,v!\,w!} \big(k-i-j+[l>0]+[u<a]+[v<b]+[w<c]+w\big).
$$

The multinomial assigns the remaining private pairs to groups. The bracket counts singleton choices by remaining distinct histories. This gives the last 288 patterns and hence $10+84+112+300+288=794$.

Combining the two independent counts gives

$$
161(2631)+652(521)+157(35)+128(105)+202(10) =784238 .
$$

### Result for seven columns

For a taxon-minimal incompatible seven-column family of arity at most five, every six columns displaying, the preceding arguments give

    n ≥ 13,    E + e ≤ 4     implies     E ≥ 3.

Indeed E = 0 is excluded by M §16, E = 1 by the one-nonbinary argument and E = 2 by the four-block bound and the two-ternary arguments. No minimality in state count is required in this seven-column result.

At sixteen labels in the eight-column minimum, apply this to the [uniform mobility construction](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-uniform-mobility-condition) whenever T forces merging a gap x of another column into one of its existing nonsingleton blocks, and the forcing survives deleting every label other than x or at most three witnesses active in T. In the modified family deleting T and merging one singleton removes at least one state besides those of T. If the other six unchanged columns and the merged column had total original state deficit d' from five, the resulting seven columns have at most 34−d' states. Deleting x itself leaves an ordinary restriction of the original columns other than T. Every other deletion apart from the stated exceptions preserves the forcing. Thus a minimal incompatible restriction K retains at least thirteen labels and all uncovered labels, since each uncovered label besides x was a private gap of T. Hence E(K)+e(K) ≤ 4−d' by the same accounting as for full splits. Each uncovered label must cost a lost block, so with r blocks of T, original E₀ and λ uncovered labels this gives

    3 ≤ E(K) ≤ E₀ − (r−2) − λ.

Here the modified seven columns are incompatible under precisely the state-minimality hypothesis of the mobility construction. If they displayed, all eight one-column omissions would display after the merger, violating that minimality. In particular λ ≤ E₀−r−1, and the case of equality has E(K) = 3 and e(K) ≤ 1−d'.

## No gapless binary at two or three nonbinary columns

Work in the eight-column minimum on sixteen labels. Write c for the number of nonbinary columns and assume c is two or three. Suppose a binary S has no gaps. No private merger cap is invoked.

The gap count of [the weak test](#weak-passage-at-sixteen-taxa) forces exactly one gapless binary, all other columns to have five states, and all nonbinary columns to be ternaries. Indeed on taking out S there are at most 21−c gaps. With only S gapless there must be at least 7−c shared incidences in the remaining binaries. Each additional gapless binary drops the gap budget by three but requires only one fewer shared incidence. Thus the excess e of gap incidences above sixteen is 5−c, and the maximum number of nonprivate incidences is 2e.

In particular there is at most one nonprivate ternary occurrence and at most one binary with more than one nonprivate gap. At c = 3 there is no such exception. All six ternary gaps are private, and each binary except S has exactly one nonprivate gap. There are two shared labels, with two gaps each.

### Mark the split

The full split of S is allowed by pair compatibility. Mark the two sides as in [Part A of the previous note](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-framework). At least one marked side yields an incompatible family K of the seven columns other than S. This family is column-minimal and taxon-minimal. Indeed omitting another column or deleting a label of this side allows projection of the original split. Deleting the marker gives a restriction of a proper taxon set. In particular every column of K has at least two blocks and some column has a singleton at the marker, by the singleton cover.

Write Q for the exterior of the chosen side, q for its size and a ≥ 1 for the number of columns in K where the marker is singleton. These are exactly the columns with no crossing state. Every exterior label t requires a witness, a column having a crossing state with t as its only exterior contact. Otherwise deleting t would preserve the incompatible marked side. These q witnesses are distinct and disjoint from the a noncrossing columns.

Call an original block wholly in Q lost. Let L be the number of lost blocks and e_Q the sum over Q of the gap multiplicity minus one per label. A crossing state retains the marker, so no interior label acquires a new singleton. Then

    n(K) = 17−q,    E(K) = c−L,    e(K) = e−1−e_Q+a.

In particular L ≤ c, no binary can lose a block, and each ternary loses at most one. Any witness without a loss has q−1 gaps in Q. A noncrossing column without a loss has all q labels of Q as gaps.

### The exterior has two labels

A witness without loss exists if q ≥ 4, so q ≤ 4. At q = 4 at least q+a−c ≥ 2 of the specified columns have no loss. They must be binary witnesses, each with three gaps in Q. Their intersection then gives two shared gaps in each, impossible.

Consider q = 3. If a noncrossing column suffers no loss it must be binary. Any witness without loss shares at least two gaps with it, impossible by the nonprivate incidence bounds. Hence all three witnesses lose a block, giving E(K) = 0. This contradicts the all-binary bound of M §16 at fourteen labels, since K has a private gap by counting.

Otherwise all a noncrossing columns have losses. The number w of witnesses without loss lies between 3+a−c and two, since three would each have at least two shared gaps. At w = 1 we again have E(K) = 0. At w = 2 we have E(K) ≤ c−a−1 ≤ 1 and e_Q ≥ 1, by the repeated gap of the two witnesses. Equality E(K) = 1 requires c = 3 and a = 1, giving e(K) ≤ 1. This is excluded by the [one-ternary bound](#one-nonbinary-column-in-a-smaller-obstruction).

### The two-label exterior

Thus q = 2 and n(K) = 15. Each witness uses the other exterior label as a gap, since it has no exterior partner and a second crossing state is impossible. Let a₀ denote the number of noncrossing columns without loss. Any such column shares two gaps with the witnesses, so a₀ ≤ 1, and a₀ = 1 requires c = 2 and e_Q ≥ 2. Consequently

    E(K) ≤ c−a+a₀,    e(K) ≤ 4−c−2a₀+a.

The all-binary case is impossible as above. At E(K) = 1 the second bound gives e(K) ≤ 3, again impossible by the one-ternary bound. Only E(K) = 2 remains. Either c = 2 and a = a₀ = 1 or c = 3 and a = 1, a₀ = 0. In each case e(K) ≤ 2. The [fifteen-label exclusion](#two-ternaries-on-fifteen-or-more-labels) finishes the proof.

## Few nonbinary columns at sixteen labels

Use the minimum of R with $k=8,n=16$ and at most five states per column. A block is a nonsingleton state, a gap is a singleton state, and a private label has a gap in just one column. Use the singleton cover, the six-omission cap for any gap merger, and the theorem of M §§1–13 that every binary with gaps has a shared gap. In particular a binary has at most two private gaps. We allow a gapless binary at the outset.

We will show that **there must be at least three nonbinary columns**. The preliminary estimates handle zero and one of them. For two, the proof splits according to the total number of their gaps. We first treat four gaps, when both columns have three blocks. For fewer gaps we count the blocks forced into the gaps of two binary columns by private labels with different owners.

### A support observation

We use the rooted tests of [Part II](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#ii-setup-for-eighteen-taxa) at a private binary gap $x$ of $i$. With at most two nonbinary columns, **at every such root with a companion in its complete nonbinary cell, exactly one assignment passes weakly**.

In the notation of Part A, minimize the support size $h$, then the number $m$ of selected requirements. Each of the $h-d\ge2$ noncut labels is assigned to a different column with just that right contact on the support, where $d\le m-1$ counts the cuts. With $a$ away blocks and $g$ gaps on the support, such a column gives $m\le 2a+g$. An assigned binary gives $m\le5$, or $m\le4$ for $i$.

For $m\le5$ the argument in Part B gives $h\le7$. Indeed at eight or more one needs $m=5$ and $i$ unassigned. Hence $h=8,d=4$, with four assignments. At least two are binary, of left size at least four. The other three left sizes are at least two each, contradicting the total $h+d=12$ at maximal cut count.

For $m\ge6$ both assignments must be nonbinary and $h=m+1$. At least one of these columns has at most four blocks. Otherwise they have no gaps, and the six binaries permit at most $18-3=15$ labels by the cover and shared-gap count. The four-block bound gives $m\le7$, hence $h\le8$.

A support containing a cell companion of the root has at most one nonbinary assignment, since every nonbinary right set contains the companion. Such a support has size at most six. For detail, the size-seven exclusion at Part C under “Six labels suffice in the one-ternary weak test”, uses only this bound on the assignments. At $m=4,d=3$ three assigned binaries and another left set cost at least eleven above ten. At $m=5,d=4$ two assigned binaries cost at least twelve above eleven. In the remaining case $m=5,d=3$ there are at least three assigned binaries each of left size three. Removing the cuts leaves four or five components on the requirements. With four, the sum of maximum left sizes in the components is at least ten and at most $4+3\cdot2=10$. Equality makes the smaller left set of the two-vertex component redundant. With five, all five left sizes sum to at least thirteen and at most $4+3\cdot3=13$. Each cut then touches three vertices. Any two of the three triples intersect in exactly two vertices, since even restoring the third cut last must decrease the component count. Their union has size five, giving two vertices common to all three triples. They have identical left sets, again impossible.

Two weak failures must cover the fifteen non-root labels by taxon minimality. One must cover the companion, so the total is at most $6+8=14$. The usual full comparison argument in Part B now gives the unique failing assignment $\alpha$ and passing assignment $\beta$. Deleting a companion or omitting a binary separator of it from $x$ forces $\alpha$. Every companion active in $i$ lies on the $\beta$ side of $i$. Since a weak conflict for $\alpha$ must contain the companion, $m\le5$, so at least three omissions force $\beta$.

We can therefore use the paired-owner conclusion in Part B, including the argument with arbitrary arity recalled in Part E. The lower bound on a binary's active size becomes thirteen, still more than the two three-gap sets in the reciprocal case. A binary cannot separate pairs in two cells. If $p$ cells have two private labels of the same owner, these require $p$ different separators outside their $p$ owners. With six binaries this gives $p\le3$.

### Zero and one nonbinary column

With only binaries the cover gives a private gap. The two assignments there both fail and each has support size at most seven by the count above, impossible. With one nonbinary column having $D$ gaps, the number $P$ of private binary labels is at least $32-21-2D=11-2D$ by the cover. Apply [the two-owner alternatives](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-restriction-on-two-different-owners). They use the preceding assignment facts and only the six-omission cap. The binary counting step still works since $6+6+3<16$ (in fact both small sets are in a single gap union). Only the first alternative is available. A block containing distinct private owners is thus a pair. One owner provides at most two labels anyway. Hence $P\le2(5-D)$, impossible.

### Two nonbinary columns

Write $T,U$ for the two columns, $t,u$ for their block counts, $D$ for their total gaps and $B$ for the total binary gaps. Write $s$ for the number of nonprivate gap incidences in $T,U$, $\delta=18-B$, and $\sigma=\sum_{v:\,\mu_v\ge2}(\mu_v-2)$, where $\mu_v$ is the number of gaps at $v$. Then

$$
P=14-2D+\delta+s+\sigma,\qquad P\le12,\qquad t+u\le10-D,\qquad 1\le D\le4.
$$

This follows by subtracting the shared binary incidences from $B$. The set $X$ of labels active in both $T,U$ consists of the complete cells. There are at most $t+u-1$ such cells, by the bipartite incidence forest. If only $q\le5$ binaries have gaps,

$$
16\le 3q+D-\lceil q/2\rceil\le16 .
$$

Then $q=5,\ B=15,\ D=4,\ s+\sigma\le1$, since five shared binary incidences are necessary with excess three.

#### A one-ternary estimate used for mobility

An essential six- or seven-column taxon-minimal obstruction of order at least thirteen cannot have one ternary, all other columns binary, and gap excess $e\le3$. Here essential means every proper column subfamily displays. The singleton cover holds by the component growth argument with any five columns displaying.

The one-ternary weak support bound of six and the critical-support argument for thirteen in Part C, under “Six labels suffice in the one-ternary weak test” and “A companion forces a short weak failure”, use no excess bound. To clarify the last subcase there, if the unassigned vertex $g$ is weak and another weak vertex was assigned, their common right set already has a noncut sole contact. It therefore cannot have a reconnected cut as sole contact. Otherwise, when $g$ alone is weak, the two size-two assigned vertices other than the root column are both ordinary, as needed there.

Thus weak passage holds. Apply the common-cell projection of M §§18–20 exactly as in Part C after the size-seven exclusion. There are at most three private binary labels per cell. A triple of them needs two distinct exterior components confined to the gaps of a binary, each of size at most two. Write $r\le3$ for the number of shared labels and $g\le2$ for the number of private ternary gaps. There are at least $13-r-g\ge8$ private binary labels, so each other ternary block has at least two such labels. Neither confined component can meet such a block. It would contain the whole block, giving a pair of private gaps of the same owner that agree everywhere else by the copying argument of §20. Nor can either component contain a private ternary gap, since it lies in binary gaps.

Consequently each triple needs two different shared labels in its own block or among the ternary gaps. If $g=2$, at least two triples need four different shared labels. If $g=1$, all three blocks must be triples, and even allowing one common shared ternary gap the three blocks still need four different shared labels. If $g=0$, at least ten private binary labels are needed. These alternatives prove the estimate.

**Mobility.** Whenever the remaining nonbinary column $U$ is ternary, a block of $T$ meeting both active sides of a binary $i$ forces each other $T$ block touching $G_i$ to lie wholly in $G_i$. Here $G_i$ is the gap set of $i$.

Otherwise a gap $v$ in the other block is forced onto the side of an active companion, since its path to the companion avoids the cut edge of $i$. Drop $T$ and impose the merger. The resulting seven columns fail by the six-admission cap, while every six display. A taxon-minimal failure can lose only the chosen companion and the two witnesses in the crossing block, so retains at least thirteen labels. Each possible loss is active in $T$ and different from $v$, so it had a gap after dropping $T$ and making the merger. If $U$ stays ternary the excess is at most $18+2-1-16=3$, impossible by the estimate. Otherwise the obstruction is all binary with at most twenty-one gaps, hence has a private gap and at most eleven labels by M §16. This proves mobility even for a shared gap.

### Four nonbinary gaps

Here $T,U$ are ternaries with two gaps each, and both give mobility. Call a cell marked if it contains a private binary label. We first obtain two restrictions on the owners.

#### At most one private owner per cell

For $s\le1$ we have the stronger assertion that the whole cell of a private binary gap lies in the gaps of its owner. Apply [the principal path proof](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#two-nonbinary-columns-force-a-single-owner-for-the-private-labels-in-each-cell) at $x$ private to $j$ and a companion $y$ active in $j$. The argument needs a denying omission by the six-admission cap. The root block missed by the conflict is in $G_j\cup G_l$ for the earliest other principal $l$. Each interval needing an intermediate chain has at most four labels besides $x,y$, all binary gaps. At least one of the two different endpoint contacts of the chain is active in the missed column $N$, since only one gap incidence among both ternaries can be nonprivate. The away block on this contact lies wholly in the interval.

There is one change in ordering at sixteen. At different projection points, strengthen the away block containing a private gap of the other ternary in preference to one without such a contact. Break any remaining tie arbitrarily. Indeed each ternary has at least one private gap. In $N$ the other ternary's private gap is outside the missed root block and the exceptional interval, so it lies in the second away block. The first cannot be used in the conflict. The remaining inequalities are $6+4+3<16$ and $16-6-4-4>0$, giving the same weak conflict as in Part B. A third interval cannot supply a common gap of $T,U$ since $s\le1$. This proves the assertion.

In particular a gapless binary is now excluded. In that case $P\ge9$, but five marked cells with at most three private pairs can hold at most eight private labels. All six binaries now have gaps. The remaining arguments do not need a five-admission cap for shared gaps.

Suppose $s\ge2$ and two private labels of different owners $j,l$ share a cell. Use the two-owner alternatives of Part B. The first is impossible for a ternary. In the second both root blocks lie in $G=G_j\cup G_l$, and one column $H$ has a further block there. At least $P-4\ge4$ private binary labels lie outside $G$. All lie on the remaining $H$ block of size at least $16-2-6=8$. No cell there can mix owners, since that would require this block to fit into another union of at most six gaps. If the other ternary $N$ also has two confined blocks, all these private labels lie in just one cell, impossible.

Thus $N$ has its two gaps in $G$, and there are at most two exterior cells. Equality is necessary throughout. We have $P=8,\delta=\sigma=0,s=2$. The two owners $j,l$ have four private gaps in $G$ together and their other two gaps are the two gaps of $N$. In particular the gaps of $H$ are private. The exterior private labels give two same-owner pairs. Their two distinct separators cannot be either paired owner. Nor can they be $j,l$, since in the omission used for the two-owner proof both already separate the original two private labels on the root block of $H$. All eight private labels are accounted for.

Each of the two separators has three gaps, all shared, none in $G$ or at a gap of $H$. Its three gaps are therefore complete. They are in the large $H$ block. They cannot lie on the other exterior pair's $N$ block by mobility, since that block contains private labels of another owner. Thus the respective three gaps are in different exterior cells. This requires six more complete labels besides the eight private ones, exceeding $|X|=12$. This excludes mixed owners also for $s\ge2$.

#### Excluding eight or more private binary labels

Let $M\le5$ be the number of marked cells. We have $P=M+p$, since each has just one owner of its private labels, so $P\le8$. If $P=8$, all five cells are marked and $p=3$. Each of the three binaries outside the paired owners separates a different private pair. A complete label cannot be a gap of two of these separators. If its cell is not a target of either separator, mobility places the whole cell in the gaps of both, impossible for a marked cell. If its cell is a target of one of them, the other separator cannot have any complete gap there either, since the target contains labels private to the paired owner.

The number of absent binary gap positions and binary gaps outside $X$ together is at most $\delta+s+\sigma=2$. Indeed a shared label outside $X$ has one or two nonbinary gap incidences and at most that many plus its multiplicity excess above two in the binaries. Thus the three separators have at least seven complete gap positions, of which only two are private. If the ternary gap sets are disjoint, only $12-8=4$ complete shared labels exist. Otherwise $s=2$ is exhausted by the common gap and $\delta=\sigma=0$. All nine positions are then complete, with only $13-8=5$ complete shared labels available for the seven shared positions. This excludes $P=8$.

#### Three-label cells

Use the following observation. For a three-label cell equal to the gaps of its owner, with at least one private label, there is a ternary $V$ with this cell as an entire block and another block $L$ meeting both active sides of the owner. Indeed omit a separator, then reverse the owner from the failing assignment to the passing one with the indicated comparisons. The resulting conflict lies outside the whole cell, so its connected union joining the two sides needs another left set $L$ crossing them. The corresponding root block lies in the owner's gaps by the two assignments with this column retained. A binary with such a root block has no right contact outside the cell. Thus the column is a ternary, as asserted. For later use with more than three blocks the identical argument gives a nonbinary column with the cell as an entire block.

Every separator of this triple either has a pair in the triple as one of its entire blocks or has all of $L$ in its gaps. To see this, retain the separator and $V$ in a passing admission, and also use deletion of the unused third member for the failing assignment at the private root. The cut of the owner is in the hull of $L$, on a fixed side of the separator if $L$ has an active label there. The opposite block of the separator would fix the assignment at the root if it contained any exterior label. Thus that block must be a pair inside the triple.

### The remaining four-gap profiles

We now have $P=6$ or $7$, and $\delta+s+\sigma=P-6\le1$. All marked cells lie in their owner's gaps, and $|X|=12$. An unmarked cell consists only of shared labels.

#### Rules for counting separators

Call a cell of size at least two a vertex. A binary separating a vertex can separate no other vertex. It has at most one of its gaps in a marked target vertex, since this vertex has at most three labels and the separator has at least two active labels there. If the target has only one separator, that separator must be active on all of it. Indeed a private label and each companion must be separated by copying. In particular a marked triple with two private labels needs two separators, since all three pairs need separation.

If the separator $i$ of $F$ has a complete gap in a cell $E\ne F$, then **all** of $E$ lies in $G_i$. This uses mobility in a coordinate distinguishing $E,F$. If $E$ is a vertex, draw $E\to F$, counting one arrow per separator. There can only be one such source for this separator. A marked source can give at most one arrow, from its owner.

When all three gaps of a separator are complete and at least one is outside $F$, it always has a source vertex. In either coordinate the nonempty set of gaps differing from $F$ is a single entire pair or triple block by mobility. Two different pairs give four intersections using the three gaps and a label of $F$. Thus a smallest nonempty difference is constant in both coordinates.

We record two further rules.

1. There is no directed path through four distinct vertices $A\to E\to F\to H$. In a coordinate distinguishing $F,H$ the block on $F$ is confined to at most three gaps. Since every vertex has at least two labels it cannot contain $E$. Thus the block on $E$ is also confined. The block on $A$ must be the remaining large block, contrary to confinement on the first arrow.
2. Suppose a two-label source $E$ has an incoming separator, and gives an arrow $E\to F$ with three complete gaps. **Its third gap must be in $F$.** Otherwise that gap $v$ differs from $E$ in one coordinate and from $F$ in another. The only possible nonempty differences from $F$ are then $E$ and $E\cup\{v\}$. In each coordinate the other two blocks include a block wholly confined to the gaps of the incoming separator $h$. Indeed it has at least two complete gaps, neither in $E$. At most one is in the small block on $E$, so mobility gives the other confined block. The remaining two large blocks intersect and together contain every active label of $h$ outside $E$. For the exceptional $v$ use the coordinate whose small block is $E$, and for all other labels use disjointness of the ternary gap sets. The large blocks stay on the same side in $h$ as the blocks on $E$ cross its cut. This leaves only one label on the opposite side, impossible.

In rule 2 each large block has size at least $16-2-3-3=8$. In fact they overlap on the common active labels outside $E\cup\{v\}\cup G_h$ and the two ternary gap sets, a set of at least six labels.

Consequently a marked pair with a separator and three complete owner gaps cannot send an arrow to a marked target with just one separator. When both members of the source are private it cannot send one to any marked target with two private members either. For a triple target the required third gap would have to be the shared member there, forcing separation of the two private labels by a paired owner.

#### All cells marked

Let $v$ count the vertices. We have $v\ge4$ since twelve labels occupy at most five cells of size at most three. At most one separator could lack a source. Such an exception needs just two complete gaps, one in the sole possible singleton cell and one in its target. Indeed with at least two complete gaps and at most one in the target, every outside gap would need to be in a singleton cell. This requires $v=4,\ P=7$ and the only exceptional binary given by the one missing or incomplete gap position.

Without this exception every vertex has exactly one separator and every owner of a vertex must send an arrow. There are $p\ge P-5$ vertices with two private labels. Each is a pair since a triple would need two separators. At least one has three complete owner gaps, since at most $P-6$ binary gap positions are absent or incomplete. This contradicts rule 2.

With the exception there are five marked cells and four vertices, three triples and one pair. There are two cells with two private labels. At least one of these is a triple, so at least five separators are needed. All four marked owners must send arrows and the exceptional separator is a different binary. Thus exactly one of the two cells with two private labels is a triple. Every other vertex has just one separator. The paired owner of the two-label cell now has no possible target by rule 2.

#### At least one unmarked cell and seven private labels

We have four marked cells, three with private pairs and one with a single private label. There is one unmarked cell $W$. The three nonpaired binaries have to separate the three private pairs, one each. Two of them have no private labels. All their complete gaps outside their targets must be in $W$, and if present must fill $W$. Each has at least two complete gaps and at most one in its target. At least one has three complete gaps. Thus $|W|=2$ or $3$, and both binaries have all of $W$ as gaps. At most one label can have multiplicity above two. The gap sets of the labels in $W$ are therefore pairwise comparable by inclusion, so copying requires a separator for each pair.

Write $t'$ for the number of marked triples containing a private pair. If $|W|=3$, the last marked cell has size $3-t'$. The required separators number at least $3+t'+2$, plus one when $3-t'\ge2$. Hence $t'=0$. Two paired owners must separate $W$. For each, rule 2 requires a missing or incomplete third gap or a third gap in $W$. The latter would consume an extra incidence at a label already having both $W$ owners. Only one such exception is possible by $\delta+s+\sigma=1$.

If $|W|=2$, the last marked cell has size $4-t'$. The count $3+t'+1$, plus one when $4-t'\ge2$, gives $t'=1$. Only one of the two binaries without private gaps can then have three complete gaps. Thus the other uses the one missing or incomplete gap position. The first, say $b$, splits a private pair $x,x'$ in a triple $F$, missing its third member $y$. The further required separator $a$ of $F$ is a paired owner. There is no other such separator, since the three private pairs, the extra separation of $F$, the last marked cell and $W$ already require six.

Use the triple observation above at $F$. We have $L\subseteq G_b$, as $b$ misses $y$. Thus $L=W$. The paired $a$ cannot have $L$ among its gaps, since it has two private labels. It therefore has a pair block in $F$. This must be $x,x'$ because $a$ cannot split that private pair. The remaining block of the ternary exhibiting $F,L$ has nine labels, all on one side of $b$. Its other side has just one of $x,x'$ in $F$, so it must also contain a gap of that ternary. This gap is active in $a$, since the only missing or incomplete binary gap position was used by the other binary without private labels. Together with a label of the nine-label block active in both binaries this gives all four intersections of $a,b$.

#### At least one unmarked cell and six private labels

Now all binary gaps are complete, every binary has three of them and every shared label has multiplicity two. Both ternaries have only private gaps. There are three or four marked cells.

With three, the three paired owners account for all private labels, and the three other binaries must separate the three private pairs. No marked cell can be a triple. Indeed its separator $b$ of the private pair and a further required separator $a$ would be respectively a binary without private labels and a paired owner. Use the triple observation at that cell. They cannot both have $L$ in their gaps, since the paired owner shares at most one gap. Two pair blocks must agree by four intersections and would give the same separation. If just one has a pair block, the other cannot split that pair. To see this, the remaining ternary block has at least eight labels and lies on one side of the separator missing $L$. Its other side must meet a ternary gap. Otherwise it consists entirely of members of the triple, hence is a pair there since the triple is split. The gap is active in the pair separator. This and a common active label of the large block would give four intersections if the pair were split. The separators $a,b$ can be chosen to distinguish different pairs, since $a$ must separate the third member from a private member that $b$ does not separate from it. This proves the assertion.

Thus the unmarked cells contain six labels. The gaps of each of the three binaries without private labels are unions of whole unmarked cells, since these binaries split marked pairs. At most two such cells exist. Both must have size three. Two binaries therefore have the same unmarked triple as gap set. All three members have identical owners and hence require two separators. Only paired owners are available. None can send an arrow there by rule 2, since the three labels already have multiplicity two.

With four marked cells there are two containing private pairs, say $A,B$, and two with a single private label, say $C,D$. There is just one unmarked cell $W$ of size $w$. We need only count arrows whose target is a marked vertex, or $W$ when $W$ has two owners containing it in full. All these arrows have sources. This holds for the marked targets by the three-complete-gap rule. In the latter case $W$ has size two or three and a separator cannot have all three gaps in $W$.

If $W$ cannot be a source, all marked vertices have exactly one incoming and one outgoing arrow. The paired sources have size two and cannot send any arrow by rule 2. Thus $w=2$ or $3$. Write $t'$ for the number of triples among $A,B$. If there is only one possible source column at $W$ we have $t'\le1$ by counting all marked vertices and their extra separators. With two such columns we need $w-1$ separators of $W$ too, since its members have identical gap sets, and then $t'\le 2-(w-1)$.

If $t'=1$, equality is necessary in the arrow count. The other private pair must send an arrow. Its target cannot be the paired triple or any marked target with a unique separator. Nor can it be $W$, since in the two-owner case $w=2$, and in the one-owner case every counted target is marked. This excludes $t'=1$.

Now $A,B$ are pairs. If $w=3$, the other two marks have sizes two and three. All three marked pairs need separators. No source of size two can supply one by rule 2. Only the marked triple and the owners of $W$ are available. With one owner this is insufficient. With two, $W$ itself needs two separators, and no pair can send to it since both gap positions of each of its labels are already used. Only the marked triple remains for those two separations.

If $w=2$, then $C,D$ are triples. With two owners at $W$ the three pairs $A,B,W$ again need separators and all three pairs have incoming arrows. Only the two triples could supply their separations. With just one possible source at $W$, there are at most five arrows to marked targets. With four, every target has just one separator, so neither $A$ nor $B$ can send one. With five, both must send to the same triple with two incoming arrows, say $C$. Now $C,D,W$ supply the three arrows to $A,B,D$. If $C\to D$, name the pairs so that $D\to A$. Then $B\to C\to D\to A$ violates rule 1. Otherwise name the pairs so that $C\to A$. Then $D\to B$, giving the forbidden $D\to B\to C\to A$. This completes the exclusion with four nonbinary gaps.

### Tools for one, two or three nonbinary gaps

All six binaries have gaps. Set $m=t+u$ in the rest of this note. Thus $m\le10-D$. A mixed cell contains two private binary labels of distinct owners. Make a graph on the six binaries, joining any two owners represented together in a mixed cell. Take a maximum matching of size $r$. For each matched edge use one pair of witnessing private labels and let $G$ be the union of their two owners' gaps. Different edges in the matching have disjoint owners, so their unions overlap only on shared labels.

#### Blocks confined by a matched edge

Apply [the two-owner alternatives](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-restriction-on-two-different-owners) to each chosen pair. We can count the following blocks lying wholly in $G$.

* In type I there are three pairs of one column partitioning $G$, with the witnessing cell on the root pair.
* In type II there are two blocks of each column, one of which is its root block on the pair.
* In type III there are two blocks of one column and the root block of the other, and the latter column has two gaps in $G$. In particular $s\ge2$.

When alternatives overlap, prefer I, then II. In every type the matched owners cannot separate any other cell. In the displayed omission in Part B both cuts split the witnessing pair. In type I its root block is just the pair, and in the other types both coordinates are retained. Thus an active separation in a different cell would cross a second block of a retained coordinate.

Let $c$ count the **distinct** confined blocks just counted, and let $P_*$ count private binary labels outside all the $G$'s. Then $P_*\ge P-4r$. If $P_*>0$, the remaining incidence forest has at most $m-c-1$ cells for those labels. They cannot mix owners among themselves by maximality of the matching. At most $3-r$ of these cells have two exterior private labels, since their owners and separators are disjoint and outside the matching. In particular

$$
P-4r\le P_*\le m-c+2-r. \tag{1}
$$

For $r=0$ this gives $P\le m+2$.

#### A bound on repeated blocks in this count

Put

$$
R=\sum_{v}\max(0,\#\{\text{binary gaps at }v\}-1).
$$

This is $B-|X|$ minus the number of labels outside $X$ having any binary gap. In particular $R\le 2+D$. For a given coordinate the number of repeated occurrences of confined blocks, over and above their first occurrences, is at most $R/2$. Each such repetition consumes at least two repeated label occurrences, since within a coordinate blocks are disjoint. The total number of repetitions in the two coordinates is at most $R$. A stronger bound when $r=3$ and at most one edge is of type II or III is $R/2$ **in total**. Indeed each type I edge counts only one coordinate. For each label, the sets of matching indices counted in the two coordinates overlap in at most one index. The sum of the two repetition counts at that label cannot exceed its binary multiplicity minus one if it has positive multiplicity.

#### Two additional facts for $D\ge2$

If the dropped column $T$ has at least $u-3$ private gaps, the mobility proof above still works. These gaps survive the three possible deletion exceptions, all active in $T$. Each must acquire a singleton by losing a block of $U$. Thus at most one excess block remains. If one remains, its gap excess is at most

$$
18+g_U-1-16+(u-3)\le3 ,
$$

where $g_U\le5-u$ is the number of gaps of $U$. In particular both coordinates have mobility when $D-s\ge2$.

Suppose the active incidence graph is connected, the gap sets of $T,U$ are disjoint, and at least one nonbinary gap is private. A degree-two block $V$ of $T$ must contain at least one gap of $U$. If there is exactly one, it must be nonprivate.

Indeed extend the two partitions over a display retaining both. The connected incidence tree already contains all possible contacts. Extending the hulls to connected parts cannot introduce a further edge by acyclicity. The two neighbors of $V$ in $U$ have parts meeting the $T$ part of $V$. The edge between these two parts inside it separates all $U$ states according to the two components left by deleting $V$ in the incidence tree. This follows also by following the successive joined parts inside each of those components. Every label other than the $U$ gaps in $V$ has a fixed side. Indeed a $T$ gap is active in $U$, and a $U$ gap outside $V$ lies in another $T$ part disjoint from the separating edge.

With no such gap the full split is forced. It is nontrivial since each side includes a whole $U$ block. Replace $T,U$ by this split. The resulting seven-column family is incompatible with every six displaying. For completeness, if it displayed, replacing just $T$ by the split in the original would give all seven-column displays and hence a display by state minimality. The split would then occur in seven original omissions, impossible by Part IV, since all columns now have at least three states. In the seven-column failure take a taxon-minimal restriction. Every private nonbinary gap must survive. Deleting one preserves the active incidence tree with the original block names, even if a block shrinks to a singleton, so the original taxon deletion already displays the required split. But a surviving private nonbinary gap is uncovered. This contradicts the singleton cover.

With exactly one gap $w$ in $V$, private in $U$, there are two neighboring splits differing at $w$. At least one is globally allowed since the two columns occur together in six omissions. Use that split in every joint omission, by adjacent gluing at $w$ whenever necessary. In fact, in a displayed subfamily allowing both cuts, every state avoiding $w$ is local on the sides with $w$ removed. This holds in $U$ by construction and elsewhere by privacy and the two-crossing test. Restricting and gluing at $w$ exposes both. In a display of the chosen split, $w$ may be merged into the neighboring $U$ block on its side. Its path to a contact of that block in $V$ stays in the hull of $V$ and misses the other neighbor by the split. No further $U$ hull can meet the hull of $V$, by incidence acyclicity. This gives six admissions of a private merger, impossible.

Consequently, in the connected case with all nonbinary gaps private, neither coordinate has a degree-two block. Indeed two gaps of $U$ in such a block require $u=3$, so the sum of the degrees minus one per vertex on the $T$ side is two. There would be another degree-two block with no $U$ gap.

Under full mobility, all three gaps of a separating binary being complete, this last conclusion implies that all its gaps outside the target cell are in a **single** other cell. To see this, the differing gaps in any coordinate are an entire pair or triple, as in the four-gap separator count. Two different pairs would give four intersections. Distinct outside signatures therefore require a triple in one coordinate and a pair in the other. The triple then has degree two since its other member agrees with the target in the pair coordinate. This is excluded.

### One nonbinary gap

Here $P=12,\delta=s=\sigma=0$, and $m\le9$. If $r=0$ or $1$, (1) gives a contradiction since $c\ge3r$. For $r=2$, at most one confined block per coordinate can repeat, since each matched edge has just two binary shared incidences. Two type I edges in the same coordinate are impossible, since they would need at least five distinct pairs in a column of at most five states on sixteen labels. Otherwise $c\ge6$, since two type I edges in different coordinates have no repetitions, an I and II can share at most one, and two II at most two. Then (1) gives $4\le9-6=3$, impossible.

Finally take $r=3$, so $R\le3$. With three type I edges at least eight distinct pairs are needed, more than $m-2$ as each coordinate has a block larger than two. With just one type II edge at least nine confined blocks are needed, by the stronger repetition bound. With at least two type II edges there are at least eleven occurrences, with at most two repeats since there is at most one per coordinate. In both cases a block must also remain unconfined, as the single private nonbinary gap occurs in a block of the other column. This excludes the one-gap case.

### Two nonbinary gaps

Here $m\le8,\ P\ge10,\ R\le4$. A type III edge requires both gaps in one ternary shared with binaries. It forces $P=12,\delta=\sigma=0,\ R\le2$. Only one matched edge can have this type, since both indicated gaps have multiplicity two.

#### At least two disjoint mixed pairs

Suppose $r=3$ and first allow a type III edge. Its gap union cannot intersect either of the other two. The two nonbinary gaps are the only nonprivate labels in that union and neither is in another binary. The block counts are $3,4$ or $3,5$, or $3,3$, and the column with the two gaps has three blocks. With two more type I edges these would have to use the same coordinate and at least five distinct pairs, impossible. With one more type I and one II, there are at least ten occurrences and at most one repetition, since the III union is disjoint from the others. With two more type II edges there are eleven occurrences and at most two repeats.

Now let $r=3$ without type III. Three type I edges require at least seven different pairs, more than $m-2$. A single type II and two type I give at least eight distinct confined blocks. These cannot cover both columns since the summed block sizes of all their occurrences are at most $6(1+1+2)=24$, below the at least twenty-eight active label incidences. With at least two type II edges and $R\le3$, at most one repetition per coordinate is possible, leaving at least nine distinct blocks.

It remains here to take $R=4$, so all nonbinary gaps are private. At least one block containing such a gap must lie outside the count. With three type II edges we need at least $12-4=8$ confined blocks. With two type II and one I the number of repeats is at most three. Indeed in addition to the budget $R$ of repeated label occurrences, only the intersection of the two type II gap unions can contribute a second repetition of a label in the other coordinate. That intersection has at most three labels. There are at most eight shared binary gap incidences and the type I owners already use at least two. Thus the repeat budget in blocks is $\lfloor(4+3)/2\rfloor=3$. Again at least eight blocks must be confined. This excludes $r=3$.

For $r=2$, (1) gives $P-8\le m-c$. With type III, $P=12$ and the corresponding union is disjoint from the other union as above, so $c\ge6$, impossible. Otherwise we have $P\le12$. If $P\ge11$, every matched union contains at most three nonprivate labels, since the four outside binary owners contribute at most eight private ones. There can be at most one repeated block per coordinate. Two type I edges on the same coordinate would need at least five pairs. Otherwise $c\ge6$ as in the one-gap case, impossible.

Suppose $P=10$. We justify the same lower bound $c\ge6$ here even if a union has four nonprivate labels. Write $a$ for the number of private labels of the four matched owners. If the two gap unions meet in at least four labels, the four owners have at least eight shared incidences, impossible since each remaining binary also has a shared gap and there are only eight in all. Hence at most one block per coordinate repeats. We obtain equality throughout,

$$
m=8,\quad c=6,\quad P_*=2,\quad a=8.
$$

The two exterior private labels form a pair, and the two remaining binaries are its owner and separator $b$, with no private labels in $b$. All binary gaps are complete, the four shared labels have multiplicity two and both coordinates have mobility. If the two gap unions overlap in two labels, these are unavailable as gaps of $b$, leaving only two possible gaps for $b$ instead of three. Hence there are no repeated blocks in the count. The matched edges must both have type I in different coordinates, necessarily two four-block columns.

In each column the three pairs of its matched edge lie off the block containing the exterior private pair. Thus any gap of $b$ in one of those pairs requires the whole pair to belong to $G_b$. Each union contains exactly two shared labels. If the unions meet at one label it already has its two gaps. Then neither union can contribute a pair of gaps of $b$, leaving at most one possible gap. If they are disjoint all four shared labels are in them, and the three gaps of $b$ would be a disjoint union of pairs. Both are impossible.

#### At most one disjoint mixed pair

With $r=1$, (1) gives $P-4\le m-c+1$, forcing $P=10,\ m=8,\ c=3$. This is type I and all gaps of the nonbinary columns are private. There are six exterior private labels, in four cells with exactly two same-owner pairs and two singles. The three confined pairs contribute at least three further incidences of blocks, since every binary gap is complete. Thus the active incidence tree is connected. Each of the two exterior pairs must be separated by one of the two still available binaries $h,k$ outside the original two owners and the two paired owners. These two separators have two private labels in total. Neither can have both. Indeed these would be in the two different cells carrying single exterior private labels, whereas all gaps of a separator outside its target have just one signature by the degree-two exclusion. Hence each separator has one private label. Its other gaps can only belong to that label's cell or its target. These two sets of cells are disjoint for $h,k$. This would require four distinct exterior shared labels whereas there are just two.

Finally $r=0$ gives $P\le m+2$ so $P=10,\ m=8$, and there are seven cells carrying private labels with three same-owner pairs. Again the incidence tree is connected, the nonbinary gaps are private, and the other three binaries must each separate a private pair. They have four private labels between them. One has two in different cells outside its target, again impossible by the degree-two exclusion.

### Three nonbinary gaps, mixed cells

Here $m\le7,\ P\ge8,\ R\le5$. All three gaps are distributed as one and two. A type III edge needs $s\ge2$ and hence $P\ge10,\ R\le3$, since its two nonbinary gaps each consume a binary incidence outside $X$.

#### Disjoint edges

There is at most one type I edge in a matching. It must use a four-block coordinate, which has only three possible pair blocks. Two different edges would have to cover the same three pairs in their gap unions even though those pairs include private labels.

For $r=3$ with no type III edges the count requires at least eleven occurrences, with at most four repetitions. This leaves no block for a private nonbinary gap in its opposite coordinate. If there is no such gap, $R\le3$ since the three incidences occupy either three labels outside $X$ with binary gaps, or a common nonbinary gap and another label with a binary gap. Then there are at most two repetitions. With a type III edge the same two-repetition bound holds. The only way to have at most seven confined blocks would require no type II edge, thus at least two type III edges. Their two specified gaps must be shared by the same ternary with two different binary owners each. This requires $s+\sigma\ge4$, hence $s=2,\sigma=2$, leaving the last nonbinary gap private. Again another block is needed.

For $r=2$ at least one block per coordinate is outside the count since the two gap unions together have size at most twelve and each coordinate is active on at least fourteen labels. Thus $c\le5$. With types I and II there is at most one repeat, since a root block cannot repeat. Two type II edges similarly give $c\ge6$. Thus one edge has type III, giving $P\ge10$. At most one block can repeat since only one away block is counted for III. By (1) equality is needed with $P=10,\ c=5$ and $P_*=2$. Each matched owner thus has two private gaps and one shared gap. The two shared positions of the type III owners are precisely the two gaps of the ternary, of multiplicity two since $s+\sigma+\delta=2$. No overlap is possible.

#### A single edge

Suppose $r=1$. By (1), $P_*\le m-c+1\le5$, so $P=8$ or $9$, and $s+\delta+\sigma\le1$. Mobility holds at both columns. Type III is excluded. In type II we need $m=7,\ P=8$ with four exterior private labels in two same-owner pairs. The two remaining binaries must separate them, one each. They have no private labels. Each has three gaps among the five complete shared labels, hence they have a common gap. That gap cannot be in the matched union $G$, since every shared label has multiplicity two. But every exterior label lies in one of the two cells with a private pair. A gap of the separator of the other pair would confine the whole cell, including its private members, to the gaps of that separator. This is impossible.

In type I write $T$ for the four-block coordinate with three pair blocks partitioning $G$, and $U$ for the ternary. Write $Z$ for the nine-label fourth block of $T$. Its cells contain all the exterior complete labels. We use the following local version of the private-cell property.

**Every cell on $Z$ with a private binary label lies entirely in the gaps of its owner.** Indeed take a private label $x$ of $i$ and a companion $y$ active there. Use the path proof from the four-gap case. The missed root block and the root block of a necessary intermediate vertex with no weak contact in the principal left union must both be in $G_i\cup G_l$ for the earliest other principal $l$. Neither can be $Z$, since it has nine labels. The intermediate vertex cannot be binary since $6+4+3<16$. Consequently both columns must be $U$. Each necessary intermediate interval has at least one endpoint active in $U$, since $s\le1$.

If the gap of $T$ is private, order the two $U$ away blocks at different projections so the block with this gap is strengthened if available. That gap is outside the missed root and outside the intermediate interval. So the $U$ block there is unstrengthened and cannot occur. If the gap of $T$ is shared, all shared labels have multiplicity two. Order smaller $U$ away blocks first at different projections. A block in the interval has size at most four. The other has size at least $16-2-6-4=4$ and cannot be in that same interval. A tie would mean the whole six-label union $G_i\cup G_l$ equals the missed root block. Yet among the principals there are at most $i$ and the two owners of $y$. Each necessary chain involves two different principals, thus at least one of $i,l$, and has an endpoint in the gaps of that principal. This endpoint is in the conflict union, contrary to missing the entire six-label block. Hence the block in the interval again comes first. The resulting contradiction proves the property.

There are four or five exterior private labels in at most three cells. If all three exterior cells are occupied, $T,U$ have a connected incidence tree. Indeed the three pairs of $T$ each have an active contact in $U$ since $s\le1$. With the three contacts at $Z$ this is the full six edges. In particular each of the pairs on $G$ meets only one $U$ block.

##### All three exterior cells marked

First suppose there are two exterior private pairs, and thus five exterior private labels. The remaining exterior private label has owner $k$, and there is a binary $h$ with no private label. These two must separate the two pairs. Write $A,B$ for the cells of the pairs separated by $h,k$, of owners $a,b$ respectively, and $C$ for the cell with the private gap of $k$.

Every complete gap of $h$ outside $G$ must belong to $A$, since any other exterior cell would be confined to $G_h$ despite containing a private gap. Thus there is at most one such gap. Since $h$ has at least two complete gaps, it touches a pair in $G$ and must have both members as gaps by mobility in $T$. At least one of these two is complete. Its $U$ block must be the block on $A$, since every other $U$ block also contains an exterior private label. But now $A$ cannot be a triple. Neither $Z$ nor its $U$ block equals $A$, contrary to the triple observation (which applies with just these two nonbinary coordinates as well). More explicitly that observation requires a nonbinary block equal to the triple because every member of the triple has the same two coordinates.

Thus $h$ has no exterior gap and uses exactly one whole $T$ pair among its gaps. Its third gap position is missing or incomplete since it cannot touch a second pair. This forces $P=9$, with the sole deficit or shared nonbinary incidence at $h$, outside $G$. All of $G$ is complete, consisting of four private labels and the two shared with $h$. All shared labels have multiplicity two. The remaining two complete shared labels are gaps of $k$, with one further gap in each of $a,b$. They cannot be in $A$, already a pair, and at most one can be in $B$.

Binary $a$ cannot separate another exterior cell. Its two private gaps in $A$ would confine the entire block of $U$ there, including the extra pair from $G$, to its three gaps. If $B$ is a triple it needs a second separator besides $k$. Neither original matched owner can separate an exterior cell. Binary $h$ separates $A$, and $b$ owns $B$, leaving no possibility. Otherwise $C$ is a triple with the two additional shared labels. Only $b$ remains as a possible separator, but it misses one of those labels while its separation from the private label is necessary.

Next suppose there is just one exterior private pair, hence four exterior private labels. Then $P=8$, the nonbinary gaps are private and all binary gaps are complete. A binary without private gaps cannot separate an exterior cell $F$. The same argument as for $h$ gives at most one gap in $F$, with an entire pair of $G$ in its gaps as well. If a gap is in $F$, it is a triple and neither block on it equals the triple. Without such a gap, all three gaps would be a union of pairs in $G$.

Every exterior separator has therefore a private label in an exterior cell other than its target. By the degree-two exclusion all its gaps outside the target lie in just that cell. It cannot separate if its private labels lie in different cells. Otherwise its source cell is a vertex and the $U$ block there must be confined to its gaps. In the connected incidence tree the degrees on the $U$ side sum to six and none is two, hence they are $4,1,1$. The $U$ block of degree four cannot be a source. All exterior vertices need a separator, so by the arrow count each must be a source, have just one incoming arrow and send an arrow. In particular the private pair's cell has size two. Its owner must send an arrow, yet the third gap cannot be in the target with just one separator, nor in the two-label source.

##### Only two marked exterior cells

These must both be private pairs. We again have $P=8$, hence all nonbinary gaps private. There are seven complete exterior labels and the two marked cells accommodate at most six, so there is an unmarked cell $W$. The two binaries $h,k$ separating the two pairs have no private labels. Among the five shared labels they have a common gap, necessarily outside $G$ by multiplicity two. This gap must lie in $W$ by mobility at the other two cells. The whole of $W$ therefore lies in both gap sets.

The three exterior cells give a connected incidence tree. By the degree-two exclusion all gaps of either separator outside its target are in $W$. The common-gap cell has at least two members since there is room for at most one gap in either target. If it has two, two further distinct shared labels are needed in the two targets, although there are only three shared labels outside $G$ including $W$. Thus both separators have the same triple $W$ as their gap sets. This triple needs two separators by copying. Only the two exterior paired owners are available. Each has its last gap in $G$, which would force both members of the corresponding $T$ pair into its gaps by mobility. This is impossible.

This excludes mixed cells with three nonbinary gaps.

### Three nonbinary gaps without mixed cells

There are $M=P-p$ marked cells and at most six cells in total. Hence $8\le P\le9$ and $p=2$ or $3$. Since $\delta+s+\sigma=P-8\le1$, mobility holds in both coordinates, the two nonbinary gap sets are disjoint and $|X|=13$.

Suppose $p=3$. Each of the three binaries outside the paired owners must separate a different private pair. In particular their target cells are different. A complete label which is a gap of two of these separators can lie only in an unmarked cell. Indeed if its cell differs from both targets, mobility puts the whole cell in both gap sets, precluding a private label there. If it is in either target, mobility from the other separator would include a private gap of that target's owner, impossible.

The three separators together have at least $9-(P-8)$ complete gap positions, of which only $P-6$ are private. They therefore use at least $23-2P$ shared positions in $X$, whereas there are only $13-P$ shared labels there. The difference is at least one. Thus an unmarked cell $W$ exists. This forces $P=8,\ M=5,\ m=7$, with all six cells occupied, and the active incidence tree is connected. All binary gaps are complete. Two of the separators share a gap in $W$. Since every gap outside their targets is in just one cell by the degree-two exclusion, neither of these separators can have a private label. The third separator then has both remaining private labels. They are in distinct cells, since there are only three same-owner pairs. Both are outside its target, contradicting the same degree-two exclusion.

Finally suppose $p=2$. Necessarily $P=8,\ M=6,\ m=7$. All cells are marked and both nonbinary gap sets are private. Again we have a connected incidence tree. Each binary has three complete gaps and every shared label has multiplicity two.

No separator $i$ of a cell $F$ can have all its gaps in $F$. Otherwise $|F|\ge5$, counting the two active members also. Let $x$ be a private label there, of owner $j$. Column $i$ cannot own $x$, since all companions active in $j$ must be together in $j$. Choose $y\in G_i$ active in $j$, possible as $j$ has at most two gaps in addition to $x$. Omit $i$. This forces $\alpha_x$, as $i$ separates $x$ from a companion. The other gap owner of $y$ is now the only other possible principal in the path argument at $x,y$. Apply [the two-owner alternatives](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-restriction-on-two-different-owners). This application does not require privacy of $y$. The edge of $j$ is on the path by denial, and the other principal edge is forced onto it by the right contact of $j$. Every further binary occurring in the conflict keeps $x,y$ together. The first alternative needs a root pair and the second requires a root block and another whole block in a union of at most six gaps. Both fail since every root block contains the five or more members of $F$.

It follows that every separator of a vertex has a gap in a different cell $E$. By mobility, a coordinate distinguishing the cells has the entire block on $E$ confined to these gaps. This block has at least two labels. The degree-two exclusion places all gaps outside the target in $E$ alone. Thus $E$ is a vertex and, being marked, identifies the owner supplying this arrow. Every vertex needs an incoming arrow by copying and each gives at most one arrow. They all have exactly one of each. A target's only separator must be active on all of it, so all three gaps belong to the source. Every vertex is therefore a triple. But a triple with two private labels needs at least two separators. This contradiction completes the case.

**Conclusion.** At sixteen labels the eight-column minimum requires at least three nonbinary columns.

## Three ternaries on sixteen labels

Suppose our minimum has three ternaries T,U,V and five binaries. There is no gapless binary by the marked-side argument. All original columns have at least three states. Call a label complete if it is active in all three ternaries. Let X be the complete labels, Y the rest. We call the three entries on X the signature. Labels sharing one such signature form a cell. Put n = |X| and let q count the **distinct** labels of Y that also have a binary gap. Write P for the number of private binary gaps, and h = n−P. Each binary has between one and three gaps and at least one is shared. We have

    n ≥ 10,    2n + q − 15 ≤ P ≤ 10,    h ≤ 15−n−q.

Indeed the ternaries have at most six gaps together, and the binaries must supply the n gaps covering X, another h gaps for the nonprivate complete labels and at least q gaps in Y. Consequently n ≤ 12 and the number of cells is at most seven by extending partitions. Each cell contains at most three private labels by the cell argument of M §§18–20 and weak passage. A private pair means two labels in a cell that are both private to one binary. The owner of one private pair cannot separate a second, by the paired-owner lemma in Part B of the previous note. A binary can separate at most one cell, since otherwise two different blocks of a distinguishing ternary cross its cut. Thus at most two cells contain private pairs. Indeed each such cell requires a separate binary separator outside all their owners, by copying. Here and below two labels in one cell require separation whenever their sets of gap owners are comparable by inclusion. Otherwise restore the more gapped label beside the other one in a deletion display.

### Mixed cells

Call a cell regular if, for each private member, the whole cell lies among the gaps of its owner. In the alternative let x be a private gap of i with a companion y active in i. The binary i cannot separate **any** cell. It puts all active companions on the passing side by weak passage. If it separated another cell, the block of a distinguishing ternary on x,y could not cross the separating edge. This would force x beside y in all six joint omissions, impossible by the five-omission bound.

Use the path between x and y from [Part III of the eighteen-label note](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#iii-the-cuts-between-two-labels-of-one-cell). We specify the exact necessary conditions, including the size check at sixteen. Choose an omission denying the passing assignment and order the away groups at different projection points by size as there. For ties between groups with largest block of size four, put a group using only binary gaps before one that uses a label with no binary gap. Write G_j for a binary gap set.

The conflict after reversing i has left union W missing the whole root block of some ternary N. Its principal vertices come from i and some binaries having a gap at y. With l the earliest of the latter, put G = G_i ∪ G_l. Their left union S meets at least three path intervals and contains every label outside G. The argument retaining the necessary intermediate chains gives an interval I bounded in size as follows. There are two distinct principal columns a,b whose required end sets do not have a direct contact there. Apart from x,y the interval uses only G_a ∪ G_b, with at most four labels. It has two endpoint contacts in W, one active in a and a gap of b, the other active in b and a gap of a. A retained intermediate left set K on this interval has its weak right set missing S. Its column H is ternary, since 6+4+3 < 16. Both root blocks H_x,N_x are contained in G, with |G| ≤ 6.

The other H away block has at least 16−2−6−4 = 4 labels. It is in a different interval from K. We show K was ordered first, so H_x must meet W, in particular H ≠ N and H_x is not contained in N_x. This is immediate when the other away block has greater size. In a tie both have size four and H_x uses all six places in G. The interval away block K, disjoint from G, must then use four gaps outside G of the two end columns. Neither end column can be i or l. Thus y has at least three binary owners. These three shared incidences together with q others in Y give

    3 + q ≤ 15 − P ≤ 30 − 2n − q.

So q ≤ 13−n, and there are at least three labels of Y with no binary gap. At least one is active in H and must lie in its other away block. Our order places K first as claimed.

If either endpoint is active in N, it is in an N away block in I because W misses N_x. Then N and H have intersecting large away blocks. They both contain every label outside G and the at most four labels of I besides x,y except for at most four gaps altogether, and 16−6−4−4 > 0. In a third interval meeting S a label of S must be a gap of both N and H. This argument works for any label of W in I active in N. In particular we have proved the following alternatives.

* H,N share a gap and each has an away block within (G_a ∪ G_b) minus x,y, of size two through four. Indeed K lies in W and cannot consist only of N gaps when the two columns already share a gap.
* Otherwise K is exactly the pair of gaps of N, since all of K belongs to W. It uses the two endpoint contacts above.

In both alternatives the intersection cell has size at most five, since H_x includes the cell and a further member in G outside N_x. If x,y are both private to different owners then a,b are i,l in some order, and the cell has size at most three because K too lies in G and is disjoint from H_x. No third private owner can then occur in that cell. For a regular cell the same bound of five follows from h ≤ 5 or containment in three gaps.

### Nine or more private binary gaps

Call a cell mixed when it contains private labels of different owners. Suppose P ≥ 9 and take a mixed cell, with notation x,y as above. The only two principal columns are i,l, the owners of x,y. In particular the interval I has at most the four other labels of G besides x,y. We claim there is no such cell.

First, in the common-gap alternative, two blocks of each of H,N lie within G. Both remaining blocks have size at least 16−2−6 = 8. All complete labels outside G fall in both large blocks, hence in at most three cells by the third coordinate. No such cell can be mixed, since two root blocks there would have to fit into six gaps, and only one of its blocks has size at most six. There are at least P−4 ≥ 5 exterior private labels. These give at least two private pairs whose owners are different from i,l. But i,l cannot separate a cell, and the pair owners cannot separate private pairs, leaving at most one separator for the two pairs.

Thus each mixed cell consumes a block K of H missing X, namely the pair of gaps of N. Each particular H can be used in this way for at most one mixed cell. To see this, the root block of H is confined to G minus K, hence has size at most four, is of size at least three because it meets W, and the third block has size at least eight. So K and the root block are fixed by H. Also N is fixed since two ternaries having the same two gaps would require n ≥ 12 and q ≥ 2, giving P ≥ 11.

Suppose the same H serves two mixed cells. The four private members of the two cells all belong to its fixed root block. Hence each of the two unions G contains all four private labels as well as the two labels of K, so the unions are the same. In particular H has no gap there. Consider the conflict of the first cell. A label outside G active in H belongs to its large block. It is active in N and outside its root block. In a third interval meeting S, separate from I and the interval of this large block, a label of S has to be a gap of H, so is outside G. This second label is in the **other** away block of N, as each away block lies in a single interval. Thus neither away block of N is contained in G. Both mixed cells would need the same root block of N contained in G. This would contain all four private labels, leaving no member of the H root block in W. The contradiction proves the assertion.

If there are t mixed cells the bound on the number k of cells is now k ≤ 7−t, counting partition edges only for blocks meeting X. In addition **no mixed cell can have a separator**. Every binary has at least one private gap since P ≥ 9. For a binary other than the two owners its private gap must be in the large H block, as the two smaller blocks are in G. A separation in the mixed cell would force this private gap by the crossing in the root block, impossible. Thus no mixed cell contains a private pair and neither mixed owner can own one elsewhere, since it has at most two private gaps. Thus there can be at most one private pair. Two require two separators outside i,l and outside both pair owners. Each mixed cell holds exactly two private labels, and each other cell contributes at most one besides the single possible pair. Consequently P ≤ k+t+1 ≤ 8, impossible.

We have shown that P ≥ 9 forces **P = 9, seven cells, all containing a private label, two of them with private pairs**, since in the absence of mixed cells P ≤ k+2. This argument allows a shared companion active in the private owner's binary.

#### Twelve complete labels

Suppose n = 12. The lower bound on P now forces P = 9 and q = 0. All binary gaps are complete, and every binary has a private gap. Take as vertices **only** the cells containing a pair with comparable binary gap-owner sets. This includes every cell with a private pair. Each vertex has a unique owner of its private labels and requires a separator by copying. We impose no separator requirement on a private label and an incomparable shared companion.

Every separator i of a vertex F owns a vertex A. Indeed the earlier restriction on separating owners implies that every cell containing a private label of i is wholly contained in G_i. If nonsingleton it is therefore a vertex. We show that these cells cannot all be singletons. For a private gap a of i the cell on a is different from F. In any coordinate where it differs from F, the block on a is confined to G_i, since the block on F crosses the cut of i. Every cell in this confined block has a private label, necessarily of i. If all the private labels of i lay in singleton cells then each confined block would have to consist precisely of the same two private labels. The two would agree in every coordinate, as each coordinate differing from F for either would have such a confined block. This contradicts singleton cells.

Draw the arrow A to F. Each vertex has indegree at least one, and outdegree at most one because its owner is unique and a binary can separate only one cell. Thus all arrows are on cycles. On an arrow from A to F, in any coordinate distinguishing them, the block on A is contained in the gaps of the owner of A. The block on F is likewise confined to the gaps of its own owner. Indeed follow the cycle starting at F to the first departure from that value. The block just before departure is confined and cannot contain another vertex, since two vertices have at least four labels in total. Thus the departure is immediate.

It follows that **all private labels of the sender of A are in A**. In a distinguishing coordinate a private label cannot belong to the block of F by its confinement. Any block on this private label differing from F is confined to G_i, so must be the block on A, since two disjoint blocks cannot fit there. In a coordinate agreeing on A and F a private label differing from them would need two further positions in G_i outside A, again impossible. This proves the assertion.

The two private pairs need separators outside their owners. Thus two different senders must each have just one private label, whereas P = 9 forces at least four binaries to have two. This contradiction excludes n = 12.

### Disjoint gaps with at least one private gap per gapped ternary

First suppose no two ternaries have a common gap, and each ternary with a gap has a private gap. All cells are regular by the preceding alternatives. Hence P ≤ k+2 for k cells. We have k ≥ 4, since three cells with a private label in each could cover at most nine labels, while an unmarked cell among three would give P ≤ 4.

### A finite check for the three ternaries

We are left with n = 10 or 11. In particular each ternary has a gap. We use both of the following routes, with the same verifier. The regular route takes disjoint ternary gap sets with each ternary having a private gap. All cells are then regular, since neither mixed-cell alternative is possible even for a shared companion. The exceptional route takes every other profile. A cell in the exceptional route can still be regular.

#### When a block forces a gap placement

We record exactly which mobility conditions enter.

1. If two columns have a connected active incidence graph, their connected partitions in every joint display admit only the observed pairs of block values. Indeed with r,s blocks respectively, cutting those partitions gives at most r+s−1 parts, and this many observed pairs are already required. Thus a private gap in a leaf block of the opposite column is impossible by the five-omission bound. This applies even with another common gap.
2. Suppose a ternary T with a private gap forces a gap x of a column i into one specified block in all joint omissions. Suppose this also holds on deletion of any one label apart from x and at most three fixed labels active in T. Then this is impossible even for a shared x. Delete T and impose the merger in i. The resulting seven columns are incompatible and every six display, as in Part C of the previous note. Indeed six omissions already admit the merger, so omission of T cannot admit it as well. In a taxon-minimal incompatible restriction K only the at most three fixed labels can be lost. Each lost label therefore had a gap before restriction, and the private gap of T must survive and acquire a new singleton. Hence E(K) ≤ 1. Also E(K)+e(K) ≤ 4, by counting the states of seven columns after one merger, subtracting fourteen and the label count, and charging each discarded label to its lost singleton. This contradicts the all-binary or one-ternary exclusion on at least thirteen labels.
3. In particular, when a block of T crosses an active binary cut, every other T block meeting the binary gaps is confined to them, provided T has a private gap. Otherwise the two crossing witnesses and a binary-active label in that other block force the placement, by the path argument of Part IV of the eighteen-label note. Without a T private gap the same confinement is used only for a block containing a **private** binary gap, by the five-omission bound. The latter rule for a private gap also applies between two binaries.
4. For a pair T,U of ternaries with disjoint gap sets, each having at least one private gap, five jointly active intersections require a double star by the connected-pair result. In this situation all gaps must lie in the opposite center block. This holds for private ones already. If a nonprivate gap of U lies in a T leaf block, the five intersections similarly force its assignment. At least one leaf on each side has two active representatives, since the other column has at most one nonprivate gap and its private gaps are confined to the center. Thus at most three sole contacts need protection. Item 2 applies with T as forcing column.
5. If T with a private gap and a binary i have disjoint gaps, then the active incidence tree with two degree-two binary vertices is impossible. Use the two-link argument. Even if i has several shared gaps, both T leaves have at least two active representatives. Indeed by item 3 neither leaf can contain an i gap since the T center is crossing and each leaf already has an active label of i. The proof excluding two links uses the bound on shared gaps of i only to ensure at least one repeated contact at the leaves.

#### Generation

The generators label the three ternaries by coordinates 0,1,2. Values 0,1,2 are block names within a column. Digit 3 always means a singleton, distinct at every occurrence in that column. We describe the source files complete3.py and exception16.cpp in the appendix.

* In `complete3.py` grow sets of k distinct complete signatures by one triple at a time, taking representatives under the 1,296 permutations of the three columns and the three block names in each column. For any subset of the signatures the number of rows cannot exceed the sum of the numbers of distinct active values minus two. This is the partition edge bound applied to that subset. All pair incidence graphs must be forests. Also on that subset each column admits one choice of center such that the splits isolating the other two values are compatible across the columns. Indeed contracting the extended connected parts leaves a tree on the values, a path when there are three of them. Missing values give trivial cuts. These tests are hereditary consequences of a joint display, so all required supports are reached. Only 3 ≤ k ≤ 7 can be needed. The exceptional route has P ≥ 7 and each cell has at most three private labels. In the regular route 5 ≤ P ≤ k+2.
* Distribute the remaining n−k copies among the k signatures up to the stabilizer of the support. Retain cell sizes up to five and total capacity at least p = 2n+q−15, with capacity the size capped at three per cell. When p = 9 we need seven cells with at least two repeated ones. The column symmetries are valid since all profiles on Y and all binary positions are tried after this step.
* Every Y label has a nonempty mask of ternary gaps in its lower three bits, plus bit 3 if it has at least one binary gap. Use unordered lists of these masks, with at most two gaps per ternary. The number q with bit 3 is at most four since p ≤ 9. The number of shared binary incidences must be at least five and is at most q+2(15−n−q). Indeed after giving one required binary gap to each complete label and each marked Y label, an extra incidence can contribute at most two to this count.
* Assign each label with a single ternary gap its two active values, separately for the labels with and without bit 3. Together with X these give exactly the active incidence of the other two columns. Enforce the forest test. At five intersections record the vertex degrees. In a pair as in item 4, every gap in one coordinate needs degree three in the other. Otherwise only private gaps are tested and degree at least two suffices. The masks missing two or more values are completed in all ways with the same degree-three restriction as applicable. Sort the resulting Y labels separately with and without bit 3, since all later tests use the actual assigned values with their gap marks. Each record groups a support, its possible cell sizes and its possible Y tables for fixed n,q.
* In the C++ reader take all combinations within a group, requiring at least two representatives in each of the nine blocks. The k cells occupy the first n positions in descending order of size. The q labels of Y with binary gaps follow. Therefore exactly the first n+q labels have a binary gap.

#### The necessary conditions for irregular cells

For each cell of size at least two, `Local::prepare` tries H,N as in the mixed-cell argument. Both root blocks must use only the first n+q labels. Their union has size at most six and H has a root contact outside the N root block. In the common-gap case try an away block of each column, with union of size at most four, on binary gaps outside the cell. In the other case an H block of size two is exactly the pair of N gaps and both are binary gaps. These are relaxations of the interval condition.

Only where this is possible may a cell be irregular. To allow two private members of **different** owners, the two root blocks and the chosen interval blocks together must fit in six positions, the cell has size at most three and P cannot reach nine. In counting capacity a cell of size above three without the irregular possibility can have no private label. Other cells use their size capped at two, or three if different private owners are possible. The total count of private labels also cannot exceed the number of cells admitting any private label, plus the number admitting different private owners, plus two for private pairs. These upper bounds must be at least p.

After the binary gaps are chosen, `Local::consistent` checks each private x with each companion y active in its owner i. Both roots must fit inside the union of the gaps of i and some owner of y. The interval blocks chosen above fit inside the gaps of two distinct columns among i and the owners of y. Each of these columns must have a gap active in the other, different from x,y and outside the missed root block of N. These are the two endpoint contacts. When H,N have disjoint gaps the contacts must be the two N gaps themselves.

#### The binary search

1. `Patterns` assigns every one of the n+q labels a nonempty subset of the five binary columns as owners, starting with the q special labels. Use no more than three gaps per binary and require each binary to have at least one shared gap. Each special incidence counts as shared. While processing X require enough free slots to finish the cover plus at least half the number of binaries still needing a shared gap, rounded up. Enforce the private counts, the regular and mixed cell conditions and the P = 9 conditions. At most two different owners can have private pairs.
2. When two binary columns have identical gap histories so far, use the lower index first. Within each cell process labels by nondecreasing numerical owner mask, bit zero corresponding to the first binary column. This combined symmetry convention is valid. Among all permutations of binary columns and of labels within each cell choose the lexicographically least sequence of integer masks in the processing order. An inversion inside a cell can be improved by swapping those labels. A higher index used instead of a lower one with the same history can be improved by swapping the columns globally, since all earlier masks are unchanged.
3. For each pair in a cell with comparable owner sets require a separating binary outside both sets. No binary owner of a private label with a companion active in that binary can serve, and for a private pair all paired owners are excluded. In particular the number of paired owners plus the size of the union of these two sets of ineligible owners must be at most five, since private pairs need distinct separators. The index in `groups` selects one required pair per pattern and puts the pattern under **every** eligible gap set for that pair. Patterns without such a requirement are tested separately. A pattern can be skipped if there is no such separator. A pattern reached several ways need only be tested once.
4. For each candidate binary gap set, generate cuts on the active labels up to swapping sides. In a ternary with a private gap, if one block contains both a binary gap and a binary-active label, each other block has to stay together on its binary-active labels, by item 3 of the mobility rules. Join these equality classes before enumerating cuts. Both sides need at least two labels. Require the pair restrictions of items 1 and 5. At least one assignment of its gaps must make the cut cross at most one block of each ternary, since the three ternaries and this binary jointly display.
5. Choose one option per binary, enforcing the required separations. In a ternary without a private gap check the confinement for private binary gaps only. For every pair of binaries check that they do not realize all four corners and enforce the same private confinement in each direction. Also when two gaps of one ternary, at least one private, agree in both other ternaries on active values, they need a binary separator by copying.
6. At each label t put a clique on every block avoiding t, taking all columns together. Require connectivity on all other labels. Otherwise each component with t adjoined displays by taxon minimality, and these displays glue at t. Only states containing t can use more than one piece.
7. Finally decide display of the full family and, when it fails, of its single-column omissions. The domain of a ternary consists of all assignments of its gaps to its three blocks and all choices of two terminal blocks out of the resulting three. Its option is the two full cuts isolating the terminal blocks. A binary assigns its gaps to its two blocks and contributes one full cut. Try one option per column subject to pairwise compatibility, meaning an empty corner in every comparison of two full cuts. The domains have size at most 27 and 8 respectively. In `CSP`, the zero cut used as padding is compatible with every cut. Recursion tries an available column with a smallest remaining domain, deleting incompatible options at each step.

   This decision is exact. In a display, extend the nonsingleton block hulls independently to connected partitions, so the partition edges provide the required choices. Conversely orient the full cuts away from any fixed label. Pairwise compatibility makes the far sides nested or disjoint, so ordering these sets and the singleton leaves by inclusion below the whole label set gives a tree realizing them. The two terminal cuts of a ternary put its three blocks in distinct components, as required. A gap originally denoted a singleton leaf. Its own hull places no further restriction.

#### Reproduction

Use Python 3.10 or later and a C++20 compiler with at least 32-bit `unsigned`. Leave assertions enabled. We ran the following computation with GCC 13.3, compressing the intermediate streams losslessly on disk.

```sh
g++ -std=c++20 -O3 -march=native -Wall -Wextra -Wpedantic exception16.cpp -o ex16
for kind in regular exceptional
do
  python3 -I -B complete3.py "$kind" > "$kind.txt" || exit 1
  wc -l "$kind.txt"
  sha256sum "$kind.txt"
  ./ex16 < "$kind.txt" || exit 1
done
```

The hashes refer to the ASCII streams with LF line endings. Counts below are visits, allowing repetitions. The two routes use identical C++ code. In each case the last line gives the cumulative counts. The first count of tables is after `prepare` and requiring a nonempty pool of binary gap patterns. `tested` counts completed assignments entering the connectivity test.

| Route | Lines | Groups | Tables | Patterns | Complete assignments | Connected | Full display | Failed omission | Left |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| regular | 12,171,402 | 476 | 1,804,895 | 74,968,917 | 23,616 | 0 | 0 | 0 | 0 |
| exceptional | 15,642,425 | 681 | 6,356,888 | 1,187,461,847 | 744,950 | 576 | 256 | 320 | 0 |

The stream SHA-256 digests in the same order are

    593b62a30968485a620c8f6b965c8c0e835ebcd77c143dee9c800e8bfe5a63b4
    3e0f81cd2b6b90e74922710b63b6b8771ab7fb1455106ada309e6d131261f05f

Every connected family therefore has a full display or has a single-column omission with no display. This excludes the case of three ternaries.

## Three nonbinary columns with a large block count at sixteen labels

Use the minimum in R at eight columns and sixteen labels. Take five binary columns and three nonbinary ones $R,S,T$ with $r,s,t$ blocks, where at least one of these counts exceeds three. Put $m=r+s+t$ and let $D$ count nonbinary gap incidences. Let $X$ consist of the labels active in all three nonbinary columns. Their signatures on these columns are called cells.

No binary can be gapless. Indeed if just $q\le4$ have gaps, the cover and the shared-gap theorem of M §§1–13 would give $16\le 3q+5-\lceil q/2\rceil\le15$. Thus the five-omission private merger bound of [Part IV](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#iv-a-forced-binary-assignment-costs-too-many-blocks) applies.

Write $P$ for the private binary gap count, $\delta$ for fifteen minus the number of binary gaps, $w$ for the nonprivate nonbinary gap count, and $\sigma$ for the sum of the multiplicities above two at repeated gaps. Then

$$
P=17-2D+\delta+w+\sigma\le10,\qquad 4\le D\le5,\qquad m\le15-D.
$$

Indeed each binary has at most two private gaps, and the repeated incidences number twice the excess of the cover minus $\sigma$. At $D=4$ we have $P=9$ or $10$ and $\delta=0$, since $P=10$ requires two private and a shared gap in every binary. Here $w+\sigma\le1$, the nonbinary gap sets are disjoint and $|X|=12$.

### General observations

Call a cell marked if it contains a private binary gap, and mixed if it contains two with different owners. By [the weak test](#weak-passage-at-sixteen-taxa) at a private binary gap $x$ of $i$ with a companion in its cell, exactly one assignment in $i$ passes weakly. The preliminary observations of Part E before “Two columns forcing a split”, apply with the following details.

* A binary cannot separate two cells, since a distinguishing coordinate would have two blocks crossing its cut. It cannot separate the cell of any of its own private gaps, since every companion active in that column is on its passing side.
* If $i$ separates $F$, any block of any coordinate different from the value at $F$ and containing a private gap of $i$ lies entirely in $G_i$, the gap set of $i$. Otherwise it forces a private merger in all six joint omissions. In particular an owner of a private gap with a companion active in the owner cannot separate any cell. This includes every owner in a mixed cell.
* Two labels in a cell whose gap sets are comparable require a separator. Otherwise one may delete the one with more gaps and copy it beside the other. A private pair means two private binary gaps of one owner in one cell. By [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair), paired owners cannot separate other private pairs, so at most two cells contain a private pair.

Write $M$ for the number of cells in $X$ and

$$
d=m-2-M.
$$

For any coordinate pair $R,S$ write $d_{RS}=r+s-1-M_{RS}$, where $M_{RS}$ counts the pairs of values on $X$. Call the pair saturated if $r+s-1$ pairs occur on **all** labels active in both columns. All deficiencies are nonnegative and

$$
d_{RS}+d_{RT}\le d+\epsilon_R ,
$$

where $\epsilon_R$ counts $R$ values missing on $X$. To see this, extend the block hulls over any joint display to connected partitions, ignoring gaps. Removing all their separating edges leaves at most $m-2$ regions, each constant. The corresponding two-coordinate statement gives the pair bounds. For the last inequality use the spaces of functions of a single coordinate on $X$, modulo constants. Their sum spans all functions of the cells, since the indicators of the sides of partition edges span these functions by taking edge differences along the contracted tree. Each indicator depends on its naming coordinate. In the abstract direct sum of dimensions $r-1,s-1,t-1$ the kernel thus has dimension $d$. Pair relations have dimensions $d_{RS},d_{RT}$ and their intersection consists of the functions of $R$ vanishing on $X$. Each pair deficiency separately is at most $d$.

In particular if $d=0$ all pairs are saturated. With disjoint nonbinary gaps, if $d=1$ there is at most one unsaturated pair. Indeed if $d_{RS}=d_{RT}=1$, exactly one value of $R$ is missing on $X$. Each of its labels is active in $S$ or $T$, so at least one of the two pairs is saturated on all active labels.

If $d=0$, the quotient on the cells is a tree with $m-3$ edges bearing the three coordinate names, each edge changing just its own coordinate and each value connected. Call an $R$ block pure if it consists entirely of labels of one complete cell. Call an $R$ block exceptional for $S$ if it meets two or more $S$ values or contains any $S$ gap. A block is pure if it is exceptional for neither other column. Pure blocks supply distinct cells of size at least two, since a common pure cell would give an isolated edge in a saturated incidence tree. If $b$ is the sum of the six ordered exceptional counts and $d=0$, we have

$$
|X|-M\ \ge\ \#\{\text{pure blocks}\}\ \ge m-b+2 .
$$

In fact whenever two adjacent edges have names $S,T$, their common $R$ value is exceptional for both. At least two different unordered pairs of edge names occur adjacently, since the tree uses all three names. Thus at least two exceptional counts overlap.

### Incidence restrictions at four nonbinary gaps

Assume $D=4$. A saturated pair $R,S$ has a tree on the $r+s$ blocks with an edge for each occupied pair. In every display retaining both columns, extending their block hulls to connected parts gives only these contacts, since a new edge would violate acyclicity. We use the following consequences.

1. A leaf cannot contain a private gap of the opposite coordinate, since this forces its merger into the unique neighbor in six omissions.
2. A degree-two $R$ block $V$ cannot contain just one $S$ gap which is private. The edge inside $V$ separating its two neighbors gives two possible full splits differing just there. At least one is globally allowed. By adjacent gluing at the private gap it can be exposed in all joint omissions, forcing the same private merger. See [the few-column argument](#few-nonbinary-columns-at-sixteen-labels), under “Two additional facts”, for the argument for arbitrary arities.
3. A degree-two block with no opposite gap forces one fixed full split. This assertion follows by the same partition argument. Its two neighbors meet on an edge inside the block's part, and the two branches of the incidence tree determine all the labels' sides. Every deletion other than a sole contact preserves this forcing, retaining the original state names even at singleton restrictions.

Consequently **every degree-two vertex in a saturated pair must contain an opposite gap**. For suppose there is none. Replace the two columns by their forced split. The seven-column family fails with every six displaying by [the split and incidence argument](#transferring-the-split-and-incidence-bounds-to-sixteen-labels), “Cost of a full split”. In a taxon-minimal restriction every private gap of $R,S$ survives uncovered, since the active incidence tree persists on its deletion. Only $T$ can lose blocks. If its gap count is $g_T$, at least

$$
4-g_T-w\ge t-2
$$

of these labels must acquire singleton states in $T$. Strict inequality is impossible. Equality requires $w=1$ in $R,S$ and all columns of the restriction binary. Every lost block of $T$ has created a gap at one of those uncovered labels, so no new shared gap has been created. Since $P=10$, every original binary had just one shared gap. No remaining column can have two.

But an essential all-binary seven-column obstruction with a gapless split must have a column with two shared gaps. Mark the sides of the split as in [the split and incidence argument](#transferring-the-split-and-incidence-bounds-to-sixteen-labels), “A gapless split leaves a side of two”. On an incompatible marked side, its six columns are essential and it is taxon-minimal. The marker needs a gap by the singleton cover. In this column the whole exterior consists of gaps, as both blocks have to survive. Each exterior label needs a distinct witness column in which it is the only exterior contact of a crossing block. In that witness all the other exterior labels are gaps. There are at least two exterior labels, a contradiction.

### Four gaps prevent the maximum number of cells

Continue at $D=4$. Suppose $d=0$. For a pair $R,S$ each side has positive degree everywhere. On the $R$ side the sum of the degrees minus one per vertex is $s-1$. We bound the number of $R$ blocks exceptional for $S$.

* For $s=3$ there is just one $R$ vertex of degree three. Otherwise there are two of degree two. Both would need an $S$ gap. At least one of these would contain just one opposite gap which is private, impossible.
* For $s=4$ there is likewise one vertex of degree four unless $S$ has the nonprivate gap. Then degrees three and two are also possible, the latter containing that gap.
* For $s=5$ the possible nonleaf degrees are five, or three and three.

Thus at most one $R$ block is exceptional for $S$, increased to at most two when $s=5$ or $S$ has the nonprivate gap. In the latter case the second exception requires that gap to be in a leaf or a vertex of degree two.

There is a useful improvement when $R$ is ternary and $S$ has the nonprivate gap $x$ and at most four blocks. Suppose $x$ lies in an $R$ leaf. It is forced to the $S$ center, since their tree is then a double star by the preceding degree possibilities. This forcing survives any deletion other than $x$ and at most two contact witnesses. Indeed retain a witness of the leaf's active contact and a center-center witness. All $S$ leaves lie wholly in the $R$ center, since all $R$ gaps are private. Each therefore retains a contact under one deletion. These contacts already prevent the leaf from reaching another $S$ block.

Dropping $R$ and imposing the merger now gives seven essential incompatible columns, by the six-omission merger cap. Take a taxon-minimal restriction. It has at least fourteen labels, since deleting $x$ removes the added constraint and only the two witnesses can be lost. Each private $R$ gap survives uncovered and must acquire a singleton. Write $E$ for the excess block count above two per column and $e$ for the gap excess above the cover. Then

$$
E\le (s-2)+(t-2)-g_R\le 2,\qquad E+e\le4 ,
$$

where $g_R=4-g_S-g_T\ge s+t-6$. Indeed the seven original columns other than $R$ have at most twenty-one gap incidences and excess blocks together, the merger subtracts one, and every possible discarded witness had a gap after dropping $R$. This contradicts [the split and incidence argument](#transferring-the-split-and-incidence-bounds-to-sixteen-labels), the all-binary, one-nonbinary and fourteen-label bounds. Thus for ternary $R,S$ there is only one $R$ block exceptional for $S$.

We now have a contradiction to the pure-block count except for one possibility.

* For $m=11$ we need $b\ge 11+2-(12-9)=10$. With at most one exceptional column, meaning five blocks or a nonprivate gap, we have $b\le8$. With both exceptions the counts are $5,3,3$ and the improvement for the ternary pair gives $b\le9$.
* For $m=10$ we need $b\ge 10+2-(12-8)=8$. This requires the four-block column $Q$ to have the nonprivate gap. Each ternary must have two blocks exceptional for $Q$.

Write $R,S$ for the two ternaries in that last possibility. In either pair of $Q$ with a ternary, $Q$ has one vertex of degree three and three leaves. Name the degree-three vertices $Q_R,Q_S$. Since the gap $x$ of $Q$ cannot lie in a ternary leaf, the degrees on each ternary side must be three, two and one, with $x$ in the degree-two block.

Let $C_R,C_S$ be the centers in the double star of $R,S$. In $R$ the center $C_R$ has degree at least two toward $Q$. Otherwise it is the sole leaf and lies in $Q_R$, since that block meets all three $R$ values. The three other $Q$ values then lie in $C_S$, as their members are in noncentral $R$ blocks. Since $Q_R$ meets both noncentral $R$ blocks it too meets $C_S$. This gives $C_S$ degree four toward $Q$, impossible. Here a noncentral $R$ block has no $S$ gap, since all $S$ gaps are private. Likewise $C_S$ has degree at least two toward $Q$.

Thus both ternaries already have overlaps in the exceptional counts. We must have $Q_R\ne Q_S$, or there would be three overlaps instead of two. Now $Q_S$ is constant in $R$, at $C_R$ since it meets all $S$ values. Similarly $Q_R$ lies in $C_S$. The gap $x$ is in at least one of the two centers, say $C_R$. Then $C_R$ has degree two toward $Q$ and touches only $Q_R,Q_S$. The two remaining $Q$ blocks therefore lie in $C_S$, giving that center degree four once again. This excludes $d=0$.

### Four gaps with no mixed cell

Call a binary with two private gaps full here. All binaries are full, except that at $P=9$ one binary has a single private gap. In this section assume no mixed cell. If $p\le2$ cells contain a private pair, there are $P-p$ marked cells. Since $M\le m-3\le8$, at least one private pair occurs.

#### The direction forced by two private gaps in different cells

Let a full binary $i$ separate $F$ and have two private gaps $a,b$ in different cells. Denote its remaining gap by $z$. Choose $R$ where $a,b$ differ. Naming the labels appropriately,

$$
R_a=\{a,z\},\qquad R_b=R_F.
$$

Indeed a block different from $R_F$ containing either private gap is confined, and two such blocks cannot fit. In a coordinate $S$ where $b$ differs from $F$, the block $S_b$ is also confined and cannot be $\{b,z\}$, by four intersections with $R$. Thus $S_b$ is $\{a,b\}$ or $\{a,b,z\}$. In either case it is a degree-two vertex with no opposite gap, so the pair $R,S$ is unsaturated. We use two consequences.

* A target of $i$ has a coordinate value $R_F$ containing a private label of $i$. On the other hand, if the cell of $a$ contains $z$, **both** of its values in the unsaturated pair are confined to $G_i$.
* If $z$ is complete and its cell has a private member, that member can only be $a$, by the two-label block $R_a$.

We also need the second conclusion in the one case with an unmarked cell. Necessarily $M=8,\ m=11,\ p=2,\ P=9$. There is exactly one unmarked cell and $d=1$. All nonbinary gaps are private, every binary gap is complete, and each shared label has multiplicity two.

Suppose $z$ differs from $a$ in a coordinate $V$. Since $R_a$ has degree two toward $V$ without any gap, $R,V$ are unsaturated. There is only one unsaturated pair, so $V=S$ and $a,z$ agree in the two other coordinates. Now $S_b=\{a,b\}$. The block $S_z$ differs from $S_F$, by four intersections with $R$, and has a member $y\ne z$ active in $i$.

In any joint display, two active witnesses in $F$ span the cut of $i$ while the $z,y$ path avoids it. Drop $S$ and merge $z$ into the side of $y$ at $i$. By the merger cap these seven columns are incompatible and every six display. A taxon-minimal restriction can discard only $y$ and the two witnesses, so has at least thirteen labels. All $5-s$ private gaps of $S$ survive uncovered, each costing a lost block. As above we have $E+e\le4$, and

$$
E\le m-s-4-(5-s)=2.
$$

This contradicts [the seven-column result](#result-for-seven-columns). Thus $a,z$ share their cell also in this situation.

#### The directed graph of separators

Use every binary separating a cell. Draw its arrow into the cell it separates, with source chosen as follows.

1. If it owns a private pair in $A$, use $A$.
2. If it is full with private gaps in different cells, use the cell of $a,z$ above. When $z$ is not complete, use an extra starting vertex instead.
3. For the possible binary with just one private gap $u$, use the cell of $u$ if it contains a companion. Otherwise use an extra starting vertex.

Each ordinary source contains a private gap and lies wholly in the gaps of the supplying binary, by confinement in a distinguishing coordinate. Hence it needs an incoming arrow by copying, and can supply at most one outgoing arrow. There is at most one extra starting vertex. At $P=10$ just one binary gap at most can be incomplete. At $P=9$ all are complete.

A directed cycle cannot include an arrow supplied by a full binary with private gaps in different cells. Indeed its target carries a value containing a private label $b$ of that supplier, in coordinate $R$ above. Every further arrow along the cycle must retain that value. Changing it would confine a block containing $b$ to the gaps of a different binary. Yet at the original source $R_a\ne R_F$.

Every ordinary source needs an incoming arrow and supplies one, so at most one incoming arrow can be surplus. A cycle entirely on paired sources is impossible. Each incoming arrow there would still need a second separator to distinguish the private pair, by [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair), and a cycle has at least two members. A cycle containing the binary with one private gap has no starting vertex, so all incoming arrows are unique and no two paired owners can then follow each other. The only remaining cycle is a transposition between a paired owner and the binary with one private gap. In this case $P=9$. Every source needs an incoming arrow, so all arrows are on cycles and incoming arrows are unique. The transposition is excluded by [the reciprocal exclusion](#reciprocal-separation). For clarity, the private pair $x,y$ has only its reciprocal separator $r$. In the opposite cell take the private member $u$ of $r$ and a companion $v$ separated by the owner $i$ of $x,y$. Every column other than $i,r$ keeps $x,y$ together. The component argument there applies regardless of block count, since every nonbinary column keeps $u,v$ together. In the shortest-path argument a column separating $u,v$ must therefore be binary, and any nonbinary last column has $v$ in the block of $u$. These are the only uses of arity. Thus the component can be moved to the cut of $r$, giving both assignments of $u$ in the omission of $i$, impossible.

#### A path cannot serve both private pairs

There must therefore be one extra starting vertex and all arrows form a single directed path from it. Indeed following predecessors from any arrow must reach such a vertex, and outgoing arrows are unique. When $P=10$, the eight available cells all have private members and $p=2,\ m=11,\ d=1$. When $P=9$, a starting vertex requires the single private gap $u$ of the exceptional binary $i$ to have no companion. In a coordinate $R$ where it differs from the target $F$, its block $R_u$ lies wholly in $G_i$. Any other member there must belong to an unmarked cell, since the only private label in these gaps is $u$. Thus this is also the case $p=2,\ m=11,\ d=1$ with just one unmarked cell.

In that last case all labels of $R_u$ other than $u$ have one common signature. Choose $S$ distinguishing it from $u$. Then $R_u$ has degree two with no opposite gap, so $R,S$ are the unique unsaturated pair. Moreover $S_u=S_F$. Otherwise the confined block $S_u$ would need another member, necessarily in that same unmarked cell. Thus the starting arrow again has a target value in the unique unsaturated pair containing a private gap of the supplier. At $P=10$ the same fact holds by the two-private-gap argument.

Every later cell of the path retains this value by confinement. In particular no later arrow can be supplied by a full binary with private gaps in different cells. Both its values on the unique unsaturated pair at its source would be confined to its own gaps, excluding the specified private gap of the first supplier. All later suppliers must therefore be paired owners. Only the first arrow could separate a private pair, yet two pairs need separation. This proves the exclusion in the absence of mixed cells.

### Separating a peripheral coordinate

Here is a second way to exclude a large number of cells. It allows mixed cells. Assume $D=4$, all nonbinary gaps private and no five-block coordinate. In particular every coordinate has four or fewer blocks and is clean, and a saturated pair is a double star by the degree restrictions. In fact the argument for the exceptional counts at $d=0$ used only saturation of that one pair.

Suppose $T$ is peripheral, meaning both other coordinates choose the same center $C$ in $T$ in saturated double stars. Let $L$ consist of the other $T$ blocks and the gaps of $T$. In each partner $R$, the entire set $L$ lies in its center toward $T$. In particular the leaf blocks of $T$ are whole complete cells. Each of those two partner centers has size at least $2(t-1)+g_T+1$, counting the leaves of $T$, its gaps, and an active contact with $C$.

No leaf can have a separator. Indeed all private gaps of a separator of one must lie in **one other leaf**, since the center cannot fit into three gaps and two leaf blocks cannot both fit. Here the center has at least four labels by contact with the partner leaves. The source leaf lies wholly in the separator's gaps and has a private label, so it too requires a separator. Such arrows must all form cycles with unique incoming separators. There is at most one binary with just one private gap and no consecutive paired owners. The only possible transposition is excluded as above.

If $t=3$, at least one of the two leaves has a private member, since at most three shared labels exist. Its companion must be active in the owner since otherwise it needs a separator. Use [the principal path proof](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#two-nonbinary-columns-force-a-single-owner-for-the-private-labels-in-each-cell). The missed root and the root of an intermediate vertex lacking a weak right contact are both in a union of at most six binary gaps. Neither can be either partner center since each contains the private $T$ gaps. A binary still cannot supply the intermediate vertex by the size bound $6+4+3<16$. Thus both must be $T$. In the necessary intermediate interval, an endpoint belongs to a $T$ away block there. This cannot be the center, which contains private gaps from at least one partner. The other leaf therefore supplies the away block. Give this block priority over the center at distinct projections, retaining the order of the display otherwise. The center projects in a different interval since it contains nonbinary private gaps. Hence the away block is unstrengthened and cannot occur in the conflict, impossible.

Suppose now $t=4$. We show that every binary is constant on $L$ or $C$, ignoring gaps, with at most one exception. A binary $i$ splitting $C$ has all its private gaps in $C$. Indeed a private gap on a leaf would confine that leaf, which would then require a separator. Each leaf has labels on at most one side of the cut. First suppose all three leaves have active labels in $i$ and both $L,C$ are split.

The incidence tree of $i,T$ is connected. Both $i$ values meet the center, and every $T$ leaf is attached to one of them. There is at most one $T$ gap, necessarily private. If all leaf contacts are on one side, splitting $L$ requires that gap on the other side, forcing a merger into the center by the leaf test, impossible. Otherwise the $i$ degrees are two and three. The degree-two block cannot have the sole private gap of $T$ by adjacent gluing. It forces a full split. This application to a binary and $T$ uses exactly the same connected-partition proof, since their gaps are disjoint.

Replace $i,T$ by the forced split and take a minimal seven-column restriction. Of the five contacts, at least one is repeated, since $i$ has at most two nonprivate gaps and each of the three leaves has size at least two. Thus at least twelve labels survive. All private gaps of $i,T$ survive uncovered, costing at least $1+g_T$ lost blocks among the at most $2+g_T$ excess blocks of $R,S$. Moreover $E+e\le2$ by the cost of a full split, since only sole active witnesses may be discarded and each has an original gap outside $i,T$. The all-binary bound and [the one-column estimate](#one-nonbinary-column-in-a-smaller-obstruction) give a contradiction even at twelve labels.

The only possible exception has a whole leaf among its gaps. That leaf is unmarked and requires two shared gaps, so this exception can only be the binary $i$ with one private gap. Call the missing leaf $W$. Its two labels have different other owners or they would require a separator. At least one other leaf contains two private labels, since at most three shared labels occur. Take these two private labels. Their owners $j,l$ are different by absence of separators. Apply [the two-owner alternatives](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-restriction-on-two-different-owners). The principal root blocks in the gaps of $j,l$ cannot be either partner center, since each has size at least seven. Thus the three leaves of $T$ are pairs partitioning $G_j\cup G_l$. Both $j,l$ have two private gaps. Consequently the remaining two shared incidences in this union are the two labels of $W$. All four other leaf members are private to $j,l$. In particular every binary other than $i,j,l$ is active throughout $L$, while $j,l$ are both constant and active throughout $C$.

#### Gluing with one exceptional binary

In the absence of an exception use the two sides with a marker from the opposite side. Choose a private partner gap in $C$, active in every binary. In $L$ use the private gap of $T$ if present. Otherwise use a private binary gap in a leaf, available since only three shared labels exist. Its owner cannot split $C$, so assign that owner to $C$. Thus every binary assigned to $L$ is active at the chosen marker. The markers from the respective constant sides work also in the nonbinary columns. For each column its marker on the constant side may be given the constant value if it spans and otherwise left singleton. The two restrictions display by taxon minimality and glue, a contradiction.

With the exception $i$, assign $C$ as the constant side of $T,j,l$, and $L$ as the constant side of the two partners. Each of the two remaining binaries has a constant side. Use $L$ if possible and $C$ otherwise. All columns assigned $L$ are constant there without gaps. Every column assigned $C$ has the same value on its active labels there, and is active at a fixed private partner gap $c_1\in C$, on side 1 of $i$ say.

Choose $\ell_0,\ell_1\in L$ active on opposite sides of $i$. Take a display on $C\cup\{\ell_0,\ell_1\}$ and a cut of $i$. Write $C_0,C_1$ for the resulting sides on $C$, both with active labels. The unique gap $a$ of $i$ on $C$ is private. If every column assigned $L$ puts $a$ with its two markers, we may place $a$ on side 1 near the cut. Indeed those states already span the cut and the columns assigned $C$ have only their constant state to preserve on this side once the markers are removed. We require the display here only for $i$ and columns assigned $L$. Otherwise $a$ belongs to a block of a column assigned $L$ with another member $b$ in $C$. That block avoids the cut since the marked state crosses it, so the side of $a$ is forced by $b$. This same force works whenever $a,b,\ell_0,\ell_1$ and the corresponding columns are retained.

Take a second display retaining all of $L$, the marker $c_1$, one member of $C_0$ active in $i$, and one member of $C_0$ active in each column assigned $C$ if any is present there. The first of the $C_0$ choices already serves $T,j,l$. If $a$ is among these choices add $b$ as well. At most five members of $C$ are used, fewer than its nine or ten labels. Every chosen $C_0$ representative lies on side 0 of the resulting $i$ cut, including $a$ when used, by the force just proved.

Replace those representatives by one leaf $c_0$ at their branch point nearest the cut, using their position itself when there is just one. In each column assigned $C$ the desired value at $c_0$ is the constant value if active anywhere in $C_0$, and otherwise a singleton. The replacement works since each required constant state used the path from its selected representative to $c_1$, so passed through the chosen point. Keep this second display on $L,c_0,c_1$ for $i$ and the columns assigned $C$.

In the first display remove the path between $\ell_0,\ell_1$. Each branch off that path is on one side of the $i$ cut and every state avoiding the markers in a column assigned $L$ is confined to one branch. At the position of $c_j$ in the second display attach all the branches on side $j$, for $j=0,1$. For columns assigned $C$, the markers now expand precisely to their prescribed active values, ignoring singleton leaves. For columns assigned $L$, only the marked state needs extension between branches. Its connections up to the old attachment points already worked in the first display, and every label of $L$ is in that state. The cut of $i$ still works. This gives a full display, proving that no such peripheral coordinate occurs.

#### Consequence at deficiency one

Suppose $d=1$ with all nonbinary gaps private and at most four blocks in each coordinate. At least two pairs are saturated. Write $T$ for a common partner. If its centers coincide it is peripheral. If they differ, the two other coordinates themselves form a saturated double star. Indeed their exteriors, including gaps, lie in the two disjoint centers of $T$, and their centers meet on a third $T$ block. Moreover each has the same center toward the other as toward $T$, making it peripheral instead. Thus $d\ge2$ in this profile even when some cells are mixed.

### A deletion test at two gaps of a binary

Let $a,b$ be private gaps of a binary $i$, and $c,d$ two gaps of a ternary $V$, in opposite active blocks of $i$. Suppose every column apart from $i,V$ puts $a,b,c,d$ together. This is impossible.

The labels $a,b$ must be in different $V$ blocks by copying. Neither of these blocks can meet both active sides of $i$. Otherwise delete the corresponding private label. The surviving block uses any separating edge of $i$, so reattaching the label on that edge restores a display. All other columns already use that edge in their common state through $c,d$. At least one of the two blocks has a member active in $i$ because they are disjoint and $i$ has at most three gaps. Thus no other $V$ block can cross either, since it would force a private merger in all six joint omissions.

Write $A,B,H$ for the blocks of $V$, containing respectively $a,b$ and neither. Put cliques on the states of all columns other than $i,V$ avoiding $c$. These cliques also avoid $a,b,d$. In a display omitting $V$ they are each on one side of the $i$ cut. Thus if the possible third gap $z$ of $i$ belongs to a nonsingleton such clique, its side is fixed by an active label of that clique, and every such clique fixes the same side.

When $z$ is free give it the side of any active companion in its $V$ block. The only possible conflict is if $z$ has a fixed side opposite to some active companion in that block. This cannot happen for $A$ or $B$. For instance if $z$ is in $A$, delete $a$. Its side is still fixed, so the rest of $A$ uses the cut and $a$ can be restored there. Thus, assigning $a,b$ according to $A,B$, all the above cliques and the cliques $A,B$ are each on one side.

If $H$ too is on one side, add that clique. For each component use its display with marker $c$ from an omission of $i$, ignoring the separate labels $c,d$ for now. Join the components at their markers on their assigned sides of a new cut, and add $c,d$ on their own sides. The only states spanning components are states of $c$, so this works.

Otherwise $H$ crosses the cut even in a display after deleting one of $a,b$, since the position of $z$ is fixed by a clique avoiding both. Do not add the $H$ clique. No component then contains both $a,b$. Otherwise a connected chain of the original cliques links a label of $A$ to one of $B$. In an omission of $i$ this chain projects to a single point on the $a,b$ path, forcing both $A$ and $B$ through it. Thus for each component there is a display deleting one of $a,b$ outside it. Take the marker at a subdivision of the $i$ cut in that display. It belongs to $H$ and to every common state of $c,d$ in the other columns. Restrict to that component with this marker. Gluing these displays as before now extends $H$ as well. This last contradiction proves the test.

### Mixed cells at four gaps

Continue with $D=4$. Take a pair $x,y$ of private labels of distinct owners $j,l$ in a cell. Use [the two-owner alternatives](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-restriction-on-two-different-owners) on $G=G_j\cup G_l$. The first possibility, called type I here, is three pairs of one coordinate partitioning $G$, including the root pair $\{x,y\}$. The other possibility uses two distinct coordinates with two blocks each confined to $G$. Indeed two nonbinary gaps in $G$ would need two nonprivate incidences.

#### Two type I pairs cannot have disjoint owners

Suppose there are two such pairs with four different owners. Denote the gap unions by $G,G'$. Their intersection has at most two labels since these four binaries have at most five nonprivate gap incidences together. The fifth binary $i$ has a private gap outside both. Thus two type I certificates cannot use the same coordinate. They would need at least five distinct pairs and one more block. They therefore require two four-block coordinates $R,S$, leaving a ternary $V$.

Disjoint unions of size six would cover all twelve members of $X$ except possibly one if a nonprivate nonbinary gap occurs. But in the latter case $i$ has two private labels. Thus the intersection is nonempty. It cannot be just one label $z$. Otherwise with the large-large contact of $R,S$ their two pairs at $z$ would give four intersections, unless one pair's other member is a gap of the opposite coordinate. There can be only one such gap. In this exception the active incidence graph has seven edges. The pair containing the gap has one contact with the opposite pair at $z$. This opposite pair also meets the large block on the first side. All four remaining pairs meet the opposite large blocks, and the large blocks meet each other. So the opposite pair gives a degree-two vertex without an opposite gap in a saturated tree, impossible.

With intersection size two all members of both unions lie in $X$. A nonprivate nonbinary gap inside would use an additional nonprivate position in the four binaries, yet its presence forces $P=10$. The two labels of $X$ outside the unions are private gaps of $i$. Indeed this is immediate if $P=10$. Otherwise every gap has multiplicity at most two, and taking two nonprivate gaps in $i$ would require two matching incidences from the four owners beyond the four already used in the intersection. Now these two labels and the two gaps of $V$ are together in both large blocks and agree in all four matched binaries. For the latter assertion, if a matched binary split the large block of its own certificate, it would force a private merger on its mixed root pair. The two gaps of $V$ must be separated by $i$ by copying. The deletion test gives a contradiction.

#### Distinct coordinates in the two-owner argument

Prefer type I whenever a root and two more blocks of a coordinate lie in $G$. Otherwise write $R,S$ for the two coordinates of the other alternative, type II. We spell out the interval facts from [the two-owner alternatives](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-restriction-on-two-different-owners).

In a display of the denying omission the two principal edges split the path of $x,y$ into three intervals. All three meet the union of the principal left sets. Every other nonbinary block of $R,S$ apart from their roots lies in one interval. The two roots miss the principal left union, and **the roots differ as sets**. Indeed one misses the entire conflict union. The other, in the column of the intermediate vertex, must meet the conflict union because the vertex comes first among the away blocks. Any second away block in a nonactual interval would already give type I.

There is one interval $I$ with labels entirely in $G$, containing an away block of each coordinate. One is the chosen intermediate block. The other exists because at least one of the two distinct endpoint contacts in $I$ is active in the missed coordinate. Each contact lies in the conflict and is a binary gap, while at most one nonbinary incidence is nonprivate. There is just one such away block per coordinate in $I$.

Consider the projected pairs of values of $R,S$ on $X\setminus G$. If both remaining intervals have such labels, their count is at most $r+s-6$, by using the incidence forest bound separately in the two intervals on the $r+s-4$ remaining blocks. If only one interval has them, the other still meets the principal left union. Its witness is in a further away block in at least one of $R,S$, since there is no common gap. This leaves at most $r+s-5$ values available and again at most $r+s-6$ pairs. In particular two ternaries cannot give type II. A ternary and a four-block coordinate give just one exterior pair.

We record one further consequence whenever one of $R,S$ is a ternary. All exterior labels active in that ternary lie in its large block, in a fixed interval $J$ other than $I$. In the third interval a principal left contact must then be a gap of the ternary, and lies in a further away block of the other coordinate. This block is separate from any block on an exterior label active in both coordinates.

#### Type II has no mixed pair of outside owners

A second mixed pair with disjoint owners uses a gap union $G'$ meeting $G$ in at most two labels. Any repeated confined block in one coordinate must therefore be a pair of labels common to both unions. It cannot be either root, since these contain private labels. If there is such a repeat, both unions consist entirely of complete labels. Indeed a nonprivate nonbinary incidence would force all four owners to have only one shared gap each, already used on these two common labels. In every coordinate at least one block besides all confined blocks is needed for a private label of the fifth binary.

First let the other certificate have type I. A coordinate used in both certificates would require at least $2+3-1+1=5$ blocks. Thus if shared it has five blocks, with a repeated pair, and the type II partner is ternary. This is impossible. The additional block required in the third interval contains a gap of that ternary, so cannot be any of the confined blocks. Nor can it be the block containing the fifth owner's private label. If the type I coordinate is separate, the counts are $4,4,3$. The type II projection has only one exterior pair. The fifth owner cannot have two private labels since both would be in this pair and in the remaining large block of the type I coordinate. The four mixed owners cannot separate them and no other separator exists. Thus $P=9$, all nonbinary gaps are private and the fifth owner has just one private label. The four matched owners have at most one common label in their two gap unions since the fifth owner needs two further shared incidences from them.

Now every value in the type II coordinates $R,S$ occurs in the large block of the type I coordinate $T$. Each confined block has at least two labels and meets $G'$ in at most one. The extra block in the third interval contains a private gap of its ternary partner, and the remaining two large blocks contain the fifth owner's private label. All three small $T$ pairs have contacts in both $R,S$. Thus $T,R$ and $T,S$ are saturated. They give a peripheral coordinate by the argument above, impossible.

Next let both certificates have type II. They share a coordinate, which must have at least four blocks. If it has four there is a repeated pair, leaving only one block outside the two roots and the repeat. Neither certificate using this coordinate can have a ternary partner, since its extra block in the third interval could not be any of those three confined blocks or the last one containing the fifth owner's private label.

Thus both use the same two four-block columns. Their two repeated pairs must be the very same pair in both columns, since there are at most two common labels. In the display of the first certificate these two blocks are in $I$, and the two large blocks are in another interval through the fifth owner's label. The two roots of the other certificate meet each other. They also meet that latter interval. Indeed their sets differ and a label in just one of them cannot belong to the first root in the opposite coordinate, since the entire intersection of the two unions is used by the repeated pair. It therefore belongs to the opposite large block. These two other roots are away blocks in the first display, so lie in the large-block interval. This leaves the third interval without any away block, impossible.

Finally if the shared coordinate has five blocks, its two partners must be different ternaries. Call the block containing a private label of the fifth owner $D_0$. Each certificate needs a block different from $D_0$ in its third interval, containing a gap of its ternary. Without a repetition the four confined blocks leave no room. At least one of the two required ternary gaps lies outside both unions because at most one nonbinary gap is nonprivate. With a repetition both unions consist of complete labels and just one block besides $D_0$ and the three confined ones remains. It must house both of the required gaps, one per ternary. But each of these gaps lies in the large block of the opposite ternary, in the interval of $D_0$ in its display. This contradicts the third-interval requirement.

#### Excluding type II

All the private labels outside $G$ now have at most one owner per cell. Among the three remaining binary owners there is room for just one private pair, since the two original owners cannot separate any cell. Thus at least $P-5\ge4$ cells are needed outside $G$. Their number is at most

$$
(r+s-6)+t-1=m-7\le4.
$$

Here the pairs of $R,S$ values are a single coordinate for incidence with $T$. In a joint display their intersections of connected parts are disjoint connected subtrees. Equality forces $m=11,\ P=9$, all nonbinary gaps private, and a connected incidence graph between the exterior pairs and all $T$ values.

It follows that $T,R$ and $T,S$ are saturated. Indeed the graph just obtained remains connected on identifying pairs with the same first, or the same second, coordinate. Any additional $R,S$ values need only one active contact with $T$ to join. The confined values have one because they lie in $G$. At equality in the interval count the only other possible unused value is the extra block in the third interval when just one interval has exterior pairs. That interval cannot have active away blocks of both $R,S$, or the count would be smaller. Thus a principal contact there is a gap of one of them and active in $T$, as required.

With at most four blocks per coordinate we obtain a peripheral coordinate, impossible. The only alternative is a five-block coordinate $Q$, a ternary $U$ as its type II partner, and the remaining ternary $T$. In the $U,T$ double star the center of $U$ is its large block. The two smaller blocks are confined to $G$, while the large one contains the private gaps of $T$. In $T$, the center toward $U$ contains the two small blocks and both $U$ gaps. Thus it meets the root block of $Q$, the $Q$ block in $I$, and the additional $Q$ block in the third interval, through a $U$ gap. The $Q,T$ tree has a $Q$ vertex of degree three containing the $T$ gaps. This is a fourth neighboring block since neither of the first two nor the third-interval block contains a $T$ gap. Indeed both $T$ gaps are in the large $U$ block. The degrees on the $T$ side are five and two ones, or two threes and one, by the degree-two exclusion. The common center has degree at least four, forcing the first possibility. Therefore $T$ is peripheral in double stars with both partners. The ternary peripheral argument used only these two stars and applies unchanged. This completes type II.

#### Type I with six exterior private labels

It remains to consider three pairs of a coordinate $Q$ partitioning $G$. Call labels of $X\setminus G$ exterior. There is no mixed exterior cell by the preceding results. The three exterior owners have five or six private labels altogether and at most one private pair. The three pairs in $G$ contribute at least three complete cells, since at most one label there can be incomplete. Thus there are at most five exterior cells.

Suppose there are six exterior private labels. Then exactly five exterior cells occur, all marked, with a private pair in one. We have $m=11,d=1$. A separator $i$ of this pair must be one of the other two exterior owners, with private labels $a,b$ in different cells. Use the unsaturated pair $R,S$ and the notation $z,R_a,S_b,F$ of the direction argument.

Suppose first that a member of $G$ is incomplete. Then there are seven exterior labels, one of which is a shared gap $v$. Its two owners are both exterior owners. The private member of its cell cannot belong to the third owner if that owner separates a cell. In particular if $i$ has its third gap in $G$, that third owner is $i$. Then the private member's owner is one of the owners of $v$, so a separator of $v$ from that member is needed. Only $i$ can do this. Its target would be the cell of the private pair and it would have to separate $v$ from **both** members while separating them, impossible. Thus $z=v$. The cell of $a,z$ needs an incoming separator. The other gap owner of $z$ cannot supply it, leaving only the third owner. If that owner is the owner of $F$, this is a reciprocal separation of a private pair against a private and a shared gap, excluded by [the reciprocal exclusion](#reciprocal-separation). Its full argument allows additional separators. The arity observation used above applies also to the remaining steps, since every additional state avoiding the marked private pair lies in one of the components. If the third owner is not the owner of $F$, it has its third gap in $G$ and separates the cell of $a,z$. But the only unsaturated coordinate pair is $R,S$. The target of this second separator, by the direction argument, has a value in this pair containing a private label of that separator. Both values on $a,z$ there are confined to $G_i$, impossible.

Hence all of $G$ is complete and all six exterior labels are private. If $z$ is complete it is in $G$. The two-label block $R_a=\{a,z\}$ is in a coordinate different from $Q$ and has degree two toward $Q$, so $S=Q$ by uniqueness of the unsaturated pair. Then $Q_b=\{a,b\}$, which requires five blocks in $Q$. Among its five vertices in the $Q,R$ incidence graph all have positive degree. Both the pair $\{a,b\}$ and the pair containing $z$ have degree two toward $R$. This would saturate the graph since $R$ is ternary, impossible.

Thus $z$ is the unique nonprivate nonbinary gap. Suppose first that $Q$ has four blocks. Both $R,S$ are different from $Q$ since all exterior labels have the same $Q$ value. The pairs with $Q$ are saturated. If $z$ is a $Q$ gap, then $R_a$ is a leaf containing that gap. The double-star leaf forcing above excludes this also for four-block $R$. Indeed $R$ is clean, hence the tree is a double star since the dirty $Q$ gap is on a leaf. Its forced merger survives all but at most two deletions. The same estimate $E\le s'+t'-4-g_R\le2$ uses the two retained block counts $s',t'$, giving the same contradiction at fourteen labels. Otherwise $z$ is a gap of $S$, in the large $Q$ block. The pairs with $Q$ are double stars. Indeed the three $Q$ pairs are constant in both partners, each having just one signature. Hence saturation requires the large $Q$ block to meet every partner value. With no nonprivate gap of $Q$ the opposite degrees are four and ones. The clean peripheral proof applies to $Q$. It only requires both double stars with their respective gaps in the opposite centers, the private gap of $Q$ and a private gap of a partner in its center for the markers. All binary owners here have two private gaps, so there is no exceptional binary missing a leaf.

Finally let $Q$ have five blocks.

* If $Q=S$, then the third coordinate $T$ is the only possible gap owner of $z$ among the nonbinary coordinates. The $R$ leaf $\{a,z\}$ in the saturated ternary pair would force that nonprivate merger, already excluded.
* If $Q=R$, the other two coordinates $S,T$ form a double star. The block $S_b$ of size at most three is a leaf, since the center contains two opposite leaves and a central contact. Its labels $a,b$ are together in the $T$ center, which also contains the other $S$ leaf. Thus $F$ has this same $T$ value, since the center cannot fit in $G_i$. In the saturated $Q,T$ pair, the $T$ degrees are five and two ones, or two threes and one, since $Q$ has no gap. The $T$ center toward $S$ is not a leaf toward $Q$ since it contains $a,b$. Thus at least one $T$ leaf toward $Q$ is also a leaf toward $S$. This whole leaf lies in the $S$ center and in the large fifth block of $Q$, which is the only possible degree-three $Q$ vertex. It gives an exterior repeated cell different from $F$, impossible.
* If $Q$ differs from both $R,S$, then $z$ is a gap of $S$. Saturation with $Q$ requires the two-label blocks $R_a$ and $S_b$ to be constant in $Q$ since it has no gaps and they cannot have degree two. So $a,b,z$ are together there. Their $Q$ block also contains $F$. Otherwise it would be exactly $\{a,b,z\}$ by confinement, giving a forbidden degree two toward $R$. This $Q$ block has at least two contacts toward each ternary, through $a,b$ in $R$ and $a,F$ in $S$. Hence it is the degree-three block in both, since in a saturated pair the degrees toward a ternary can only be three and ones. The other exterior $Q$ block is a leaf in both. It cannot have a gap of either ternary, since all their private gaps must avoid leaves and $z$ is already accounted for. Again this gives a second repeated exterior cell.

This rules out six exterior private labels.

#### Type I with five exterior private labels

Here $P=9$, all nonbinary gaps are private and every binary gap is complete. The two matched owners $j,l$ have four private and two shared labels $z,w$ in $G$. Outside are five private labels and one shared label $v$. The three exterior owners are $A$ with one private gap $a$, and $B,C$ with two each. Both owners of $v$ are exterior. There are four or five exterior cells.

We use the following merger test. If a nonbinary coordinate $U$ has a crossing block at a binary $i$, and in another block a shared gap $z'$ of $i$ with an active companion $y'$, drop $U$ and merge $z'$ to that companion's side. As above at least thirteen labels survive in a minimal restriction, since only the two crossing witnesses and $y'$ can be lost. Every private $U$ gap survives uncovered, giving

$$
E\le m-u-4-g_U\le2,\qquad E+e\le4.
$$

This is impossible by [the seven-column result](#result-for-seven-columns). The resulting confinement applies to any gap of $i$. When $U=Q$, every separator of an exterior cell with a gap in $G$ must contain a whole $Q$ pair in its gaps. Only $A$ could do so, with gap set $\{a,z,w\}$, and then $Z=\{z,w\}$ is one of the $Q$ pairs.

##### Four exterior cells

A private pair $F$ occurs and all four cells are marked. If $A$ is an owner of $v$, then two of the three exterior owners each have one gap in $G$ and cannot separate $F$. The remaining one is full and has third gap $v$. If it separates $F$, the two-private-gap direction argument puts $v$ in a cell with a private member of that same separator. These two labels require a separator, which is unavailable.

Thus $B,C$ own $v$. Let $B$ own $F$. If only $A$ can separate exterior cells, it must separate $F$. Its private member $a$ cannot have a companion active in $A$, so $v$ belongs to $B$'s or $C$'s cell with a private member. The only available separator cannot supply these required separations as well as $F$, even on a triple. A full owner must therefore separate an exterior cell. It cannot use a private pair as source against $F$, and if it separates a different cell it must separate $v$ there, which is a gap of both full owners. Thus $C$ separates $F$.

Write $c,c'$ for the two private gaps of $C$. The direction argument gives a cell $\{c,v\}$ and in two coordinates

$$
R_c=\{c,v\},\qquad S_c=\{c,v,c'\}.
$$

Only $A$ can separate $c,v$, so its gaps are $\{a,z,w\}$ with $Z=\{z,w\}$ a $Q$ pair. In both $R,S$ the block of $a$ lies in those gaps. Thus neither coordinate can be $Q$. Each block of $a$ must contain **both** $z,w$. Indeed if one of these shared labels were outside, it would have an active companion in its block since the other two gaps are already used. The merger test with crossing witnesses $c,v$ is impossible because $v$ is shared.

If $Q$ has four blocks, at least one of $R,S$ is ternary. Its three values all occur in the large $Q$ block, through $a,c$ and $F$. In the case of $R$ use $R_F=R_{c'}$. The three small $Q$ blocks are complete, so this saturates the pair. But $\{a,z,w\}$ then gives a degree-two vertex without an opposite gap. If $Q$ has five blocks, both $R,S$ are ternary. Their remaining large blocks intersect and together contain every active label of $A$ outside $c,v$, since their gap sets are disjoint and $c'$ belongs to the large block of $R$. They are on the same side in $A$, since both blocks on $c,v$ cross. The other side has only one active label, impossible.

##### Five exterior cells

This gives $m=11,\ d=1$, with all three $Q$ pairs in $G$ being complete cells. By the peripheral argument $Q$ must have five blocks. Name the two ternaries $R,S$.

Suppose $Q,S$ and $R,S$ are saturated. In the double star of $R,S$ let $C_S$ be the center in $S$. In the $Q,S$ tree the degrees on the $S$ side are five and ones or two threes and one. Every leaf on that side lies wholly in the degree-three $Q$ block, which is outside $G$. If $C_S$ itself is such a leaf, both $R$ leaves lie in it, giving two repeated exterior cells where there is room for just one. Otherwise take a common leaf of $S$ in the two trees. It is a whole repeated exterior cell, since it has no opposite gaps. No separator of this leaf can have an exterior private gap in another $S$ block unless that whole block fits in its gaps. When both other $S$ blocks have degree three toward $Q$, each has at least five members, from at least two whole $Q$ leaves and the center contact. Thus no separator exists in this case. Yet all companions of a private member must be gaps of its owner. Indeed the other two root blocks are the $R$ center and the large $Q$ block, both containing private nonbinary gaps. The ternary peripheral path proof applies, since the two other $S$ blocks each have size at least five, too large for any necessary intermediate interval. This is impossible by copying. When $S$ has degree five toward $Q$, the two double stars have either the same center in $S$, giving two repeated exterior cells, or different centers. In the latter case $Q,R$ are themselves a double star, and $R$ is peripheral with the same centers in both. Its two leaf blocks are complete cells, and the ternary peripheral proof applies.

The same holds with $R,S$ interchanged, so the two saturated pairs must be $Q,R$ and $Q,S$. The two degree-three values in $Q$ must coincide. If different, each is constant in its other ternary and contains no gap of that other ternary. Thus each realizes three different complete cells outside $G$, too many. Write $D_0$ for the common degree-three block. The other exterior $Q$ block $E_0$ is a complete cell of size exactly two, since both ternaries have only private gaps and those are in $D_0$. No exterior owner can separate this pair. Its private gap would have to be outside the pair in $D_0$, too large for confinement. Therefore $E_0$ consists of a private label $x'$ and the shared $v$, active in the owner of $x'$.

Apply [the principal path proof](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#two-nonbinary-columns-force-a-single-owner-for-the-private-labels-in-each-cell) at $x',v$. The principal binary vertices are among the three exterior owners. Let $G_0$ be the union of the gaps of all three exterior owners, meeting $G$ in just $z,w$. The missed root and the root of a necessary intermediate vertex without a weak contact in the principal union both lie in the smaller union of the root owner's gaps and the earliest other principal's gaps. Binaries cannot be the latter, by $6+4+3<16$. Two ternaries alone cannot supply them by the disjoint-gap path argument of [the few-column argument](#few-nonbinary-columns-at-sixteen-labels). Order their away blocks as there.

Each ternary value at $E_0$ meets $D_0$ as well, so has degree at least three toward $Q$. Thus if its block is in $G_0$ it must contain one other whole $Q$ leaf, necessarily $Z=\{z,w\}$. A necessary intermediate interval contains only members of $G_0$ besides the roots, themselves in $G_0$. Hence the only possible away block of $Q$ there is $Z$. Give it priority at a distinct projection. If required in such an interval it is unstrengthened, since no other $Q$ away block could project in that interval.

If $Q$ supplies the intermediate vertex, then $Q$ cannot be the missed root, since its unstrengthened vertex occurs. But the missed ternary root would contain $Z$ itself, contrary to missing the conflict union. If $Q$ supplies the missed root and a ternary supplies the intermediate vertex, that vertex cannot use $Z$, already in its own root block. Its left set must lie in $D_0$, forcing the entire large $Q$ block into the intermediate interval, impossible. This proves the contradiction and completes the exclusion when $D=4$.

### Five nonbinary gaps

Here the coordinates are $Q,R,S$ with four, three and three blocks, and gap counts one, two and two. We have

$$
P=7+\delta+w+\sigma,\qquad \delta+w+\sigma\le3.
$$

The four-block coordinate always supplies mobility. A ternary supplies mobility if it has a private gap. Indeed if one of its blocks meets both active sides of a binary and a different block forces a gap onto the side of an active companion, apply [the seven-column result](#result-for-seven-columns). The three witnesses are active in the forcing column and the original excess block count is four. With $r'$ blocks and $\lambda$ private gaps in the forcing column we would need $3\le4-(r'-2)-\lambda$. This is impossible under the indicated conditions.

#### All nonbinary gaps private

First assume $w=0$. Then $|X|=11$, all binary gaps are complete, and at most $11-P\le4$ labels are shared. Every saturated pair is a double star with the opposite gaps in the centers. Indeed the two coordinates have $t$ private gaps together, where $t$ counts blocks in the third coordinate. Thus the vacant degree-two argument gives a strict contradiction to the $t-2$ block budget. The solitary private gap test and the degree count exclude all other degree-two vertices.

We first extend the peripheral argument without any assumption on the cells or on the number of private labels in one binary. Suppose $T$ is peripheral, with center $C$ and complement $L$ as before. Its leaf blocks are complete cells. Call a binary exceptional here if it splits both $L$ and $C$. Every exceptional binary has an entire leaf in its gaps. Indeed by mobility a gap in a leaf would already confine it. Otherwise each leaf is active and one-sided. Both binary sides must touch leaves. If just one side did, any private $T$ gap on the other side would be forced to the center in the connected incidence tree. This would contradict the private merger bound, since splitting $L$ requires such a gap. Thus for three blocks the binary degrees are two and two, and for four blocks two and three. There must be a degree-two vertex without a $T$ gap, by the solitary private gap test. This forces a full split persisting after every deletion except possibly the two center contacts, since the leaves are fully active. In its seven-column restriction $E+e\le2$ by [the split cost](#cost-of-a-full-split). At least fourteen labels survive, contradicting [the two-label exterior bound](#a-gapless-split-leaves-a-side-of-two).

For each leaf $A$ let $o(A)$ count the binaries containing all of $A$ as gaps. For a marked leaf this is at most one, and when positive that leaf needs a separator. For an unmarked leaf $o(A)\le2$. In fact two such owners already give two binaries with at most one private gap, hence $P\le8$ and $\sigma\le1$. In particular some member of $A$ has multiplicity two, precluding three owners and making a pair comparable whenever there are two owners. Thus one separator is required in that case too.

Every required separator in this count must use a whole other leaf among its gaps. Indeed its target has at most three labels and it has at least two gaps. A binary with just one gap would have no private gap and $\delta\ge2$, contradicting $P\ge9$. The center is too large for confinement. Each whole-leaf owner can be used only once and cannot also be an exceptional binary. Subtracting the required separators from $\sum_A o(A)$ therefore bounds the number of exceptional binaries by the number of unmarked leaves.

Only the case of two unmarked leaves could give two exceptions. Then these leaves are pairs containing all four shared labels, $\delta=\sigma=0$, and every binary has three gaps. No marked leaf can have a whole-leaf owner in this case. It would require a separator missing a whole unmarked pair, with no position for its third gap because it cannot touch another nontarget block or the wholly private target. Thus any two exceptions both miss an unmarked pair. Their third gaps are outside $L$, since a further gap in a different leaf would confine that too. These two private labels must lie in the centers of both partners. The exceptions split $L$, so both partner centers cross their cuts. Each gap outside the center in a partner would require a confined block, but both other gaps are in $L$. Thus the two private labels have the same signature. All three root blocks there contain private nonbinary gaps. This contradicts both two-owner alternatives, whose root blocks would have to be contained in binary gaps.

So there is at most one exception. As before, use markers if there is none. With one exception $i$, assign the partners and all other columns splitting $C$ to $L$, and all remaining columns to $C$. The exception has at most one gap $a$ on $C$. Choose any $\ell_0,\ell_1$ in $L$ active on opposite sides of $i$. First suppose that the two markers are active in every column assigned to $L$.

Use the earlier one-exception gluing, with these details. In the first display any gap $a$ can be placed near the cut unless some column assigned to $L$ uses it in an unmarked block of size at least two. Singletons impose no condition, even if $a$ is shared. In the latter case the second member $b$ still forces its side. In the second display retain $c_1$ as before and up to four representatives of $C_0$, taking all of $C_0$ if smaller. Include $b$ among those representatives if $a$ is forced to side zero, and include at least one active in $i$. Four suffice since each binary has at most three gaps. The center has size at least six by the leaves and gaps of a partner, so the restriction is proper. In the final gluing every column assigned to $L$ uses its marked value on $L$ whenever active, which suffices for expansion.

It remains to allow a column assigned to $L$ with a gap at one of the two markers. The count using $o(A)$ bounds **all** binaries splitting $C$ and having a gap in $L$ by the number of unmarked leaves. Indeed they too use an entire leaf and cannot be required separators. Thus there are two unmarked leaves, containing all four shared labels, and exactly two binaries splitting $C$, since every binary has a shared gap. These are the exception $i$ and the other binary $h$. We may assume one active side of $i$ in $L$ lies wholly in $G_h$, since otherwise markers active in $h$ can be used. Choose $\ell_0$ there and choose $\ell_1$ among the private $T$ gaps.

As above, $i$ has a private gap $a$ in $C$ and both partner centers. The private gap of $h$ in $C$ cannot also be in both centers by the two-owner alternatives. Thus $h$ cannot split at least one partner center. Its value at $a$ is therefore the value on $L$.

The other block of $h$ cannot meet both active sides of $i$. Otherwise its two witnesses and $\ell_1$ force $\ell_0$ into that block in every joint omission, by four intersections. Drop $i$ and impose the merger. In a minimal incompatible restriction of these seven columns, only these three witnesses can be absent, as before. The uncovered $a$ cannot gain a singleton. Its three nonbinary centers have at least six labels each. Its $h$ block has at least four active in $L$ besides $a$. Every remaining binary has at least four active labels in $C$, since at least one gap is in $L$, and only two witnesses can lie in $C$. This contradicts the singleton cover.

Use the first display on $C,\ell_0,\ell_1$ for $i,h$ and the two partners. Name its $i$ sides $C_0,C_1$ by the two markers. Move the private gap $a$ to the side of a private partner gap $c\in C$. If $c$ is on side 1, place $a$ beside $\ell_1$, since it agrees there in $h$ and the partners. Otherwise place $a$ at the cut on side zero. Both partner states cross the cut. Since $c$ is active in $h$, either its marked state already crosses the cut or the other state is confined to side zero. In the latter case extend the marked state from $\ell_1$ up to the cut. This justifies the move in either case.

Use the earlier second display, with $c$ and at most four representatives of the opposite side. All these markers are active in $i$, since $a$ is on the side of $c$. For the last gluing attach the whole first side $C_0$ rooted at the cut, removing $\ell_0$, and the whole side $C_1$ rooted at $\ell_1$, removing that marker too. Both partner states reach the designated roots wherever needed. The marked $h$ state on side 1 reaches its root, and any active occurrence of it on side zero was already connected across the cut to $\ell_1$. The other $h$ state is confined to one side and its paths are preserved inside that side. As before the columns assigned to $C$ work by expansion of the two representatives. This completes the peripheral exclusion.

Consequently there cannot be two saturated pairs, by the same two-center argument as at four nonbinary gaps. In particular $d\ge2$, so $M\le6$.

#### Five gaps, all private in the nonbinary columns, without mixed cells

In fact the directed graph closes this case immediately once $M\le6$ is known. If $p$ cells contain a private pair then $P-p\le6$, so $1\le p\le2$. At most one cell $W$ is unmarked. If present it forces $p=2,P=7,\delta=\sigma=0$. All binary gaps are complete.

Use all binary separators. For an arrow into $F$ supplied by $i$, every coordinate block disjoint from $F$ and touching $G_i$ lies wholly in $G_i$, by mobility. Thus every gap outside $F$ brings its entire cell. Moreover it brings at least one other gap outside $F$, by a coordinate distinguishing it from $F$. If exactly two gaps are outside $F$, they have the same signature. In each coordinate a value different from that of $F$ on one of them must contain both.

The gaps cannot all lie inside $F$. Otherwise $i$ has no private label since it separates $F$. Thus $P\le8$. It has at least two gaps. Exactly two would force $\delta\ge1$, $P=8$, and all other binaries to have two private labels. Then there would be only $2+4=6$ shared incidences and three shared labels. We deal with this smaller possibility separately below.

First let $i$ have three gaps in $F$. Then $|F|\ge5$, so $F$ has a private member $x$ of owner $j$. At least one of the three gaps, say $y$, is active in $j$. Each such $y$ is shared with exactly one other binary. For the only case where $\sigma=1$, choose $y$ of multiplicity two if possible. If only the triply shared gap is active in $j$, that column already has two shared gaps, impossible since $\sigma=1$ forces $P=8$ and the other four owners all have two private labels.

Omitting $i$ denies the passing assignment at $x$. Every comparison conflict for that assignment misses a nonbinary root block, hence all of $F$, and therefore cannot use $i$. In this omission use [the principal path proof](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#two-nonbinary-columns-force-a-single-owner-for-the-private-labels-in-each-cell) with root $x$ and companion $y$. Besides $j$ only the remaining owner $l$ of $y$ can be principal. Thus all of $F$ lies in $G_j\cup G_l$, and a necessary indirect chain uses two distinct labels of this union outside $F$. Indeed with just two principals every needed indirect contact lies in a single interval with no active witness of its prescribed bits. A chain is necessary since otherwise the two principals give a weak conflict. This exceeds six labels.

If instead $i$ has two gaps, $P=8$ and every cell is marked, two being private pairs. Each shared label has multiplicity two, and the other four binaries have one shared gap apiece. A target $F$ containing the two gaps has at least two other members. Take a private label $x$ of its owner $j$ and a gap $y$ of $i$ active in $j$. As before $F$ lies in $G_j\cup G_l$, where $l$ is the other owner of $y$. But $j,l$ both have two private labels, and one of the chain endpoints outside $F$ must be a gap of $j$. The two shared labels in $F$ already exhaust the shared gaps of $j,l$. Consequently $F$ cannot contain a private pair, as that would leave no gap of $j$ outside. If $F$ contains just one private label, it must contain the third shared label to reach size four, again impossible. This proves the assertion.

Whenever there is a marked nonsingleton cell among the gaps outside the target, use it as source. It has a private label of the supplier, so it requires an incoming separator, and can supply at most one arrow. All remaining arrows are called starting arrows. Each must use $W$ outside the target. Indeed if only marked singletons were outside, the supplier would have at most two gaps there, contrary to the equal signature condition.

There is at most one starting arrow. For a supplier with no private label this follows from the counts if it is the only kind used. Any other starting arrow must have a private singleton outside its target, and some distinguishing coordinate confines a block containing that singleton and the entirety of $W$. To justify the last statement, if there are two private singletons use a coordinate distinguishing them. A block of one differing from the target must contain another gap outside it, necessarily from $W$. With just one private singleton the assertion is direct. No other supplier can use $W$ outside its target. That block contains a private label of the first supplier, and cannot meet the second target either. If it did, it would have two active witnesses of the second cut while containing $W$ wholly among the second supplier's gaps. When $W$ is a singleton the only remaining two labels in that block are private singletons of the first supplier in different cells. When it is larger there is not even room for two witnesses.

For every ordinary source charge one incoming arrow. There is at most one arrow left over. Thus if a starting path joins a cycle, only one source may have two incoming arrows and there is no terminal target. Otherwise a single terminal target is possible, and all ordinary sources have unique incoming arrows.

Consider a private-pair owner whose arrow targets another ordinary source, and suppose the incoming arrows at both ends are unique. Its own source is the cell of its pair. It has a third gap $z$. That gap cannot lie with the pair, because the three mutually comparable labels would require two incoming separators. It cannot be in the target, because there it would be comparable with the target's private label and the unique incoming separator has a gap at $z$. It cannot lie in any other marked cell, since this would confine a different owner's private label. Hence $W=\{z\}$ and a block containing $z$ and a private member of the pair is confined.

Neither a starting arrow nor a second such paired owner can then use $W$ outside its target. Indeed a starting arrow using a singleton $W$ needs two private singletons, since just two gaps outside a target must agree. Thus in both cases the second supplier would have two private labels and $z$. In a coordinate distinguishing $W$ from the second target, the confined block of $z$ includes some private label of the second supplier. The first supplier cannot confine it, so it must contain the first target. This would require its two labels besides $z$ to be in one cell and separated by the first paired owner, contrary to [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair).

If $W$ is absent there is no starting arrow and no paired owner can send an arrow to an ordinary source. Yet at least one private pair must receive an arrow and be on a cycle. If $W$ is present both paired cells need incoming arrows. Without a starting arrow both pairs would belong to cycles, which is impossible by the same argument. With a starting arrow and a terminal target each paired cell must be either the terminal target or its immediate predecessor. The paired-owner lemma precludes their adjacency.

Finally suppose a starting path joins a cycle. Both paired owners are ordinary sources. Each must be the doubly targeted vertex or an immediate predecessor of it. A paired owner cannot precede a doubly targeted paired source. Indeed its own source has unique incoming arrow. Its third gap cannot lie there or in another marked cell outside its target, and the preceding argument excluding $W$ in the presence of a starting arrow used only the third gap being outside its target. Thus this gap would have to be in the target. That target is wholly in its owner's gaps and has just its two private members besides that gap. The paired predecessor cannot separate those two, by [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair). So both paired owners immediately precede one nonpaired source $H$, their third gaps being in $H$. These gaps are distinct since the private owner of $H$ also has both and $\sigma=0$. Call them $z_1,z_2$, and the private label $u$. One paired owner belongs to the cycle. The cycle cannot have length two, by the argument in [the reciprocal exclusion](#reciprocal-separation). The cycle predecessor at $H$ separates $u$ from the other shared member, since both must be separated and each incoming binary has one gap in $H$. Thus a second nonpaired owner lies on the cycle. It cannot have private labels in different cells, by the earlier propagation of the target value around a cycle. The five binaries now consist of the two paired owners, these two single-private owners and the starting supplier. The latter must have one private gap too, since $P=7$. Both it and the second single-private owner on the cycle must use the remaining two shared labels together, since $z_1,z_2$ are fully used. The starting supplier needs a nonsingleton $W$, so those two shared labels are in $W$ and require a separator by copying. But there is no terminal target. This proves the exclusion without mixed cells.

#### Five gaps, all private in the nonbinary columns, with a mixed cell

Take the two owners $j,l$ and put $G=G_j\cup G_l$. As in the four-gap case use type I if available, and otherwise type II. Call the members of $X\setminus G$ exterior. There are at least five, of which at least three are private. Only the three binaries other than $j,l$ can separate cells.

In type I the three pairs of $Q$ partition $G$, so all exterior labels lie in its fourth, large block. There are at most three exterior cells because $M\le6$. In type II, by the same interval argument as above, the only possible pair of coordinates is $Q$ and a ternary $R$. On the exterior each has one value, and the remaining ternary $S$ gives at most two exterior cells. Indeed three would saturate both $R,S$ and $Q,S$, since the two confined blocks of each partner have contacts with $S$, as does the extra $Q$ block in the third interval by its private $R$ gap. This would contradict the peripheral exclusion.

**Exterior cells with private labels.** In either case the $Q$ block on exterior labels contains private nonbinary gaps. For type II use the $S$ gaps, which are active in both $Q,R$, outside $G$, and therefore in the exterior pair of values.

At a private exterior label $x$ of owner $i$, every companion in its cell is a gap of $i$. Otherwise apply the principal path argument in [the few-column argument](#few-nonbinary-columns-at-sixteen-labels) under “At most one private owner per cell”. It still works with $Q$ present, since neither the missed root block nor the root of any intermediate vertex without a weak right contact in the principal left union can be in $Q$. Both must be contained in a union of two binary gap sets. For clarity the indirect contacts needed to keep the principal vertices connected with their right contacts each use an interval holding at most four labels besides the root and companion, all binary gaps. A missed ternary root forces one away block in that interval. At distinct projection points order this block first, by giving priority for strengthening to the block containing the opposite ternary's private gaps. Thus it cannot contribute the intermediate failure. Such a failure cannot be binary since $6+4+3<16$, and another ternary would have its large away block meeting the first large one since $16-6-4-4>0$. A third principal interval would need a common gap of the two ternaries, impossible. This proves the assertion.

Consequently at most one exterior cell contains two private labels. Two such owners would leave only one other separator and cannot separate one another. Every marked exterior cell has size at most three, and if nonsingleton it needs an incoming separator. A marked triple needs at least two separators. With two private members this follows by comparability of all three. With one private member the other two each have another gap owner among the other two possible separators. A single separator of both from the private member would require them to have the same other owner. Their gap sets would then be comparable, and it could not separate them as well. Here the gap columns of every member of an exterior cell being counted are among the three exterior owners.

Two exterior cells are impossible. Both would have to be marked, with a private pair and a separate private label. At least three separators are needed, so all three exterior owners must separate cells. The cell of the separate private label has a shared companion. Its other gap owner can neither separate it from the private label nor separate the other cell. The latter would confine the whole first cell, including the private label. If that cell has two members the other gap owner thus cannot supply any separator at all. If it has three, the first cell has just the private pair. The owner of the triple must separate that pair and the owner of the pair must separate the private label of the triple from a companion. This contradicts the argument in [the reciprocal exclusion](#reciprocal-separation). All these counts use only exterior members of each cell, which suffices also if the cell has a further member in $G$.

Thus only type I remains. There are exactly three exterior cells on five labels. Each of the three $Q$ pairs in $G$ is a complete cell too, since $M\le6$. Every supplier of an exterior separator has either no gaps in $G$ or exactly a whole $Q$ pair there, by mobility. Both mixed owners $j,l$ are constant on the large $Q$ block, since a split of it would force a private merger at their common root pair.

Write $P_*$ for the exterior private count. We have $3\le P_*\le4$. At $P_*=3$ both mixed owners have two private labels each, $\delta=\sigma=0$, and all binary gap sets have size three.

**An exterior triple.** The other cells are singletons. The triple must be marked, and both available separators outside its owner have to target it.

* If the triple has just one private member, the other two have distinct second owners among the two separators, or all three pairs of members would be comparable with only one separator active on the shared labels. Both separators thus have a gap on the triple. At least one owns a private singleton outside it. This leaves at most two gaps outside the target. They cannot include that singleton, since gaps outside the target bring a second gap there and exactly two must have the same signature.
* Otherwise the triple has two private members and a shared member $z$. A second owner of $z$ cannot own a private singleton either, by the same argument. The third owner must own all the private singletons and be active at $z$. If both singletons are private it has two different private singleton cells outside its target. Its third gap cannot be alone in $G$, and there is no other position for it. If just one singleton is private, $P_*=3$. The third owner needs that singleton and both its other gaps in $G$, since it cannot take $z$. Those are the only two shared positions of $G$, each now used twice. The second owner of $z$ needs three shared gaps, with just $z$ and the unmarked singleton still available.

**Two pairs.** If neither pair is a private pair, both are marked, since $P_*\ge3$. They have distinct owners and each contains a shared member. The second owner of such a member can supply neither separator. It cannot separate this pair, and targeting the other pair would confine the first owner's private label. Thus both shared members have the same second owner, the third binary. Each pair's owner must separate the other pair. But $P_*=3$, so each has a third gap, which cannot be alone in $G$ or in the other pair. Both would need the private singleton, impossible.

Write $A=\{x,y\}$ for a private pair with owner $i$, and call the other exterior binaries $p,r$. Suppose the other pair is marked, say $B=\{b,z\}$ with $b$ private to $p$ and $z$ shared. Let the singleton be $c$. The other gap owner at $z$ cannot separate either pair and must be $i$. Otherwise $i,p$ would separate each other's pairs, contrary to [the reciprocal exclusion](#reciprocal-separation). Thus $G_i=A\cup\{z\}$, $p$ separates $A$ and $r$ separates $B$. In particular $z$ is not a gap of $r$. By the whole-pair rule for $G$, we have

$$
B\subseteq G_p\subseteq B\cup\{c\},\qquad U\subseteq G_r\subseteq U\cup\{c\}
$$

for a $Q$ pair $U\subset G$. Here every binary has at least two gaps, as noted in the peripheral argument.

The singleton cannot be shared. Otherwise $c$ is a gap of both $p,r$. A block distinguishing $c$ from $B$ at the cut of $r$ lies in $U\cup\{c\}$ and meets $U$. That block also differs from $A$, so $p$ would have to confine it too, impossible. Thus $c$ is private, exactly one of $p,r$ has two gaps, and $P_*=4$ forces $\delta=1,\sigma=0$ with both $j,l$ having two private labels each. In particular each has one gap in $U$ and an active label there.

Choose a ternary $R$ where $B$ is a whole block. If $G_p=B$, any coordinate distinguishing $B$ from $A$ works. If $G_p=B\cup\{c\}$, use one distinguishing $B$ from $c$. It cannot put $B$ with $A$, since then the singleton $c$ would require a second gap in its confined block. Thus it also works. Since $r$ separates $B$, the $R$ block of $U$ is confined in $G_r$. The third $R$ block therefore contains all four private members of $G$. Now $j$ cannot split this third block, by mobility applied to its gap with an active companion in the $U$ block. This third block meets the large $Q$ block on $A$, where $j$ is active. Thus all active labels of $j$ outside $U$ have the same value, leaving at most one on the other side. This is impossible.

**An unmarked pair.** Write $V=\{u,v\}$ for this pair and $b$ for the singleton, private to $p$. Now $P_*=3$ and $r$ has no private gap. A separator of $A$ cannot be $r$, since $r$ would need two gaps in $G$ and one member of $V$, yet must confine $V$ if touched. Hence $p$ separates $A$. Its two other gaps cannot both be in $G$, since that would leave only $u,v$ to supply three gaps of $r$. We obtain, naming $u,v$ suitably,

$$
G_p=\{b,u,v\},\qquad G_i=\{x,y,u\},\qquad G_r=\{v,g,h\},
$$

where $g,h$ are the two shared labels of $G$. Indeed $r$ must use one of $u,v$. It remains to rule out the choice $G_i=\{x,y,g\}$, $G_r=\{u,v,h\}$. Then $u,v$ would require a separator by copying. This cannot be $p,r$, or $i$, since $i$ would have just one gap in $G$. Thus the displayed arrangement is necessary.

Choose $R$ distinguishing $b$ from $A$. Its block of $b$ is exactly $\{b,u,v\}$, by confinement for $p$. The other ternary $S$ distinguishes $b$ from $u,v$, so has block $\{u,v\}$ and puts $b$ with $A$, again by confinement. Write $R_A,S_A$ for the blocks containing $A$, and $R_D,S_D$ for the remaining blocks in each coordinate. Neither $i$ nor $r$ can split $S_A$ or $S_D$, by mobility at the shared pair $\{u,v\}$ with one member active in each binary.

If $i$ keeps $b,v$ together and $r$ keeps $b,u$ together, delete $u,v$ and reattach them as a pair beside $b$. This works in all columns, since in $S$ their own block can branch off from the leaf edge of $b$.

Suppose $i$ separates $b,v$. The crossing of the $R$ block $\{b,u,v\}$ forces $R_A=A$. Thus every label of $G$ is in $R_D$, as are both $S$ gaps. The $Q,R$ pair is saturated, since the large $Q$ block meets all three $R$ values and the three other $Q$ blocks meet $R_D$. Therefore $Q,S$ is unsaturated. The large $Q$ block cannot meet $S_D$, since it meets both other blocks of $S$ and every $Q$ pair has an $S$ contact. So both private $R$ gaps are in $S_A$. Now $r$ cannot separate $b,u$, since $R_D$ contains its two other gaps and active labels. Its block opposite $b$ is therefore wholly in $R_D$. Delete $u$, then restore it on the edge of $v$. Its connection to $b$ in $r$ can follow the $b,v$ path, disjoint from $R_D$, and the new pair is a block of $S$. This displays everything.

Finally suppose $r$ separates $b,u$. The same crossing test confines $g,h$ to $R_D=\{g,h\}$, since $R_A$ contains active labels of $r$. All active labels of $R_A$ in $r$ agree with $b$, through $x,y$ and $S_A$. Therefore the block of $u$ in $r$ must meet a private $R$ gap to reach size two. This gap lies in $S_D$, which is one-sided in $r$. Consequently all four private members of $G$ lie in $R_A\cap S_A$. Each is active in $i$ on the side of $b$.

The large $Q$ block now meets all three $S$ blocks, including $S_D$ at the private $R$ gap. Hence $Q,S$ are saturated and form a double star. Its $S$ center is $S_A$ by the private labels in $G$. The only remaining possible members of $S_D$ are the two $R$ gaps, so it consists exactly of them. They agree in $i,r$ and both mixed owners, and have identical nonbinary states. Hence $p$ must separate them by copying. Yet $p,i$ can have at most two active intersections by the corner argument of [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair). The passing and failing assignments of either private label $x,y$ can both be realized with $p$ retained, the latter by deleting the other label, so no missing fourth intersection is possible if three occur. Here both $p$ sides meet one $i$ side on the $R$ gaps, and both $i$ sides have labels active in $p$. Indeed $b,v$ lie together in $i$, with private members of $G$ on that side, and every label on the other side is active in $p$. This contradiction finishes the case of five private nonbinary gaps.

### Five nonbinary gaps with one nonprivate incidence

Assume $w=1$. Then $P\ge8$, the nonbinary gap sets are disjoint, and the unique shared nonbinary gap $z$ is in one coordinate and one or more binaries. We call that coordinate the dirty coordinate. All three coordinates give mobility. There are at most three shared labels in $X$.

The degree restrictions on saturated pairs used above still hold. A degree-two vertex without a gap would leave at least $t-1$ uncovered labels with only $t-2$ blocks to lose in the remaining coordinate. A leaf containing $z$ would force a merger persisting except at two possible witnesses, by the same double-star argument as at four nonbinary gaps. To see that it is a double star, the side carrying the leaf has no opposite gap available for a degree-two vertex except private ones. If its opposite is a ternary, two degree-two vertices would be necessary, impossible. If its opposite has four blocks, there is no further opposite gap at all. The other side has only private opposite gaps, and the same count gives a single nonleaf. The opposite leaves have repeated contacts. The sole leaf and center contacts which may be lost therefore give at least fourteen labels after dropping the coordinate of the leaf and imposing the merger. This contradicts the seven-column result, since the dropped column has all its gaps private and loses three units of gap and block excess.

Consequently every saturated pair is a double star with the opposite gaps in its centers except possibly a pair of a ternary with the dirty four-block $Q$. In the exception the ternary degrees are three, two and one with $z$ in the degree-two vertex and $Q$ has one vertex meeting all three ternary blocks. In particular the sum of the six ordered exceptional counts at $d=0$ would be at most eight. The pure-block estimate would require at least $10+2-(11-8)=9$, so $M\le7$.

#### No peripheral coordinate in the absence of mixed cells

Assume no mixed cell. There are $P-p$ marked cells where $p\le2$ contain private pairs, so $p\ge1$. At most one cell $W$ is unmarked, and if present we have $P=8,p=2,M=7,\delta=\sigma=0$. In this last case exactly one binary has a gap outside $X$, namely $z$.

Suppose a coordinate $T$ is peripheral in the two double stars, with center $C$, complement $L$ and leaf blocks as before. Its leaves are whole cells. All gaps of both partners are in $C$, so the entire $T$ center is too large to fit in any binary's gaps. Any binary separating a leaf therefore has no gap in $C$, by mobility. Conversely if a binary splitting $C$ touches a leaf with a gap it takes the whole leaf. A whole marked leaf in a binary's gaps requires an incoming separator by copying.

Each separator of a leaf of size at most three needs another whole leaf in its gaps. The target can hold only one of its gaps, the center none, and there is at most one available $T$ gap. A binary with two gaps would have a private label by $P\ge8+\delta$, so cannot use only a target gap and a $T$ gap. A binary with one gap is impossible by the same counts. Here a separator cannot have a private gap in its own target.

**When every leaf is marked.** Consider first all suppliers of whole leaves. Each needs an incoming arrow and any separator of such a leaf uses a whole leaf as source, each source unique by its private member. All these arrows are therefore cycles, with unique incoming arrows at each source. No supplier can split $C$. If $T$ is clean every binary splitting both $C,L$ must contain a whole leaf, by the earlier clean peripheral argument using the $T$ and binary incidence tree. This uses all leaves active, only the $T$ gaps private, and the same seven-column estimates. Hence there is no exception. Mark both sides by a private $T$ gap and a private partner gap as before, obtaining a display.

Suppose $T$ is dirty. A marked leaf in these cycles contains either a private pair or just one private label. A supplier of the latter kind has only that private label, since no further private label can occur in the target, in $C$ or in a second whole leaf. Consecutive paired sources are impossible, as is a reciprocal separation of a paired source and any other marked source by [the reciprocal exclusion](#reciprocal-separation). A cycle of length three would need at least two single-private suppliers, so $P=8$ and every binary has three gaps. Each of those two suppliers has two shared gaps restricted to its own leaf or $z$, since the unique incoming separator of a whole marked target must be active on its entire target. The same count applies to a cycle of two single-private suppliers. Thus in either case the two leaves use all three shared labels of $X$, and one supplier also uses $z$. All other leaves, if any, are private pairs requiring separation. For three leaves, a cycle on only two of them leaves no separator for the third, since it would need a whole leaf. In a three-cycle a paired source would need a shared gap too, with none available on its own leaf, its target or at $z$. For two leaves both are single-private, and there must be a private pair in $C$. Its separator needs a shared gap, but all shared labels are on the leaves or at $z$. Either whole-leaf supplier already separates a leaf, and $z$ has already been used. Thus there is no whole-leaf supplier.

For a ternary $T$ every marked leaf must be wholly in its private owner's gaps. Otherwise use the principal path in the ternary peripheral proof. Both partner centers contain at least one private $T$ gap and the center of $T$ contains private partner gaps. At least one of the two endpoint contacts in the required intermediate interval is active in $T$, since only $z$ could be an exception. The other leaf is again the only possible away block and came first, a contradiction. Thus the absence of whole-leaf suppliers is impossible.

Suppose $T$ has four blocks. No leaf has size above three. Indeed a larger leaf leaves at most three labels of $X$ in $C$. Since $M\ge6$, all would have to be singleton cells and both private pairs would have to be on leaves. One of the other two leaves would thus be a private pair and a whole-leaf source. Now no leaf can have a private pair since it would need a separator. Each leaf therefore has a shared label, using all three and forcing $P=8$. Both the sharing of $z$ and that of each shared label in $X$ are simple double occurrences. A private pair in $C$ needs a separator. That separator cannot have any leaf gap, so it has $z$ and two private labels in distinct cells of $C$, by [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair). The direction argument requires a block of size two on $z$ and one of these labels. Yet its two active coordinate blocks are the two large partner centers. This is impossible.

**When a leaf $W$ is unmarked.** We have $p=2$, $P=8$, and all binaries have three gaps. If $t=3$ the other leaf is a whole marked source by the ternary principal path proof just given, also valid for clean $T$. A separator of that leaf must use $W$ and cannot have a private gap. Call it $i$. It is the only binary without two private gaps. Hence the other leaf has a unique incoming separator. The gap set of $i$ is $W$ itself or $W\cup\{z\}$ with $T$ dirty, since its target must be entirely active.

For $t=4$, there are four cells in $C$. At most five labels of $X$ are in them. Thus at least one of the two private pairs occurs on a leaf, say $A$. If both do, their two separators cannot be paired owners, so would each have to use $W$ and have no private gap, impossible. Hence all three leaves are pairs, the second private pair is in $C$, and the third leaf $B$ has one private and one shared member. The separator of $A$ cannot take $B$ as source. It would have just one private gap, so all other binaries would have at least one. To separate $B$, the only possible supplier would then own $A$, a reciprocal separation excluded by [the reciprocal exclusion](#reciprocal-separation). Thus again the separator $i$ has no private gap and takes $W\cup\{z\}$ with $T$ dirty.

For either arity the only other binaries are full. A separator of a private pair in $C$ must have its two private gaps in different cells and cannot touch $W$, since this would take two gaps. If it touches another leaf it must contain the whole leaf, thus a private label and its shared companion there. There must be a separator of this leaf too.

In the four-block case the latter leaf could only be $B$. But its separator cannot be $i$, already separating $A$, nor can it use $A$ as source, since its third gap could be neither $z$ nor a gap on the target pair. Thus the separator of the pair in $C$ must have a shared gap in $C$, impossible since all three shared labels of $X$ are on the leaves.

In the ternary case, if the marked leaf is not a private pair, both pairs are in $C$. One shared label of $X$ is then on that marked leaf and two in $W$. Also $z$ has been used by $i$. At most one separator of the two pairs can use the marked leaf, leaving none for the other pair. If the marked leaf contains a private pair, it is exactly that pair by uniqueness of its incoming separator. A separator of the other pair cannot use it by [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair). With $G_i=W\cup\{z\}$ the only shared label now available is a single $v$ in $C$. By the direction rule the private-pair separator must have a block $\{a,v\}$ for a private label $a$ of its own. Since the cell of $v$ is marked it contains $a$. A separator of $a,v$ would also need $v$ as a gap unless it used the paired leaf, in which case it still needs $v$ as its third gap. This is impossible.

Finally suppose $G_i=W$ has size three. The only shared gap available to a separator of the pair in $C$ is $z$. If $T$ is dirty this is impossible by the direction rule and the two partner centers as before. Otherwise no binary splitting $C$ can have a gap in a leaf. Indeed the sole possible additional supplier would be the owner of the paired leaf, whose third gap would also have to be $z$, already used. Since $T$ is clean, the ordinary peripheral gluing applies once again. This proves the peripheral exclusion.

#### Counting separators when $w=1$ and no cell is mixed

We now use the directed graph. A separator has an ordinary source if it takes a marked nonsingleton cell outside its target. All such cells lie wholly in its gaps, identify the supplier by a private member, and need incoming arrows. Again a separator without such a source is a starting arrow. As in the all-private case, the number of incoming arrows beyond one per ordinary source, counting every arrow to a terminal cell, is precisely the number of starting arrows.

Here are four observations about the possible starts.

1. A separator with two private gaps in different cells has the direction described earlier. If the third gap $v$ is complete it must be in the cell of $a$ in $R_a=\{a,v\}$. Otherwise in a coordinate distinguishing them any of their values different from the target must be confined, so must contain $b$. Thus one of them shares the target value and the other shares the value of $b$, giving four intersections with $R_a,R_b$. This proves that such a start requires $v=z$.
2. A supplier with no private label is possible only when $P=8$, and then has three gaps. In a start it must take $W$ outside its target. Indeed otherwise it has at least two gaps inside the target, which has at least four members and is marked. Three gaps there are impossible by the two-principal argument for the all-private case, and two are impossible by its same size-four argument. Here every other binary has two private gaps and just one shared gap, and each shared label has multiplicity two.
3. A single-private supplier starting without $z$ must use $W$, since a lone private singleton cannot be the only gap outside the target. It needs the whole of $W$ and its private singleton outside the target. This forces $|W|=2$, since just two complete gaps outside the target would agree. In particular any start avoiding $z$ uses a nonsingleton $W$. For a supplier with no private member this last fact also follows since all gaps outside the target must be in $W$.
4. If $W$ is used outside the target by a single-private starter avoiding $z$, no other supplier can use it there. A coordinate block containing the two members of $W$ and the private singleton of the starter is confined. No other supplier taking $W$ can confine that block or have two active target witnesses there. There is at most one start avoiding $z$. Indeed the only other possibility is a starter with no private gap, making all other binaries full.

In particular if $W$ is absent there is at most one start, even if two binary columns have the gap $z$. In that latter case $P=9,\delta=0,\sigma=1$, since $P\le M+2\le9$. A start must have a private singleton $a$ and a confined block $\{a,z\}$. For a full supplier this is the direction rule, and otherwise its other shared gap must be on the target. No other separator could even use $z$, by mobility in this block.

**A surplus count.** With no starts all incoming arrows are unique. On a cycle each changing coordinate has different values at all its vertices. Indeed any value which changes on departure is confined to the supplier's gaps and cannot hold a private member of another vertex. No full supplier with private labels in different cells can be on a cycle by the propagation argument. Two consecutive paired suppliers are impossible. Thus if there are two paired cells, cycles through both require two single-private suppliers. A cycle of length four is impossible since the four distinct confined values would omit the private nonbinary gaps of at least one partner. Two transpositions are excluded by [the reciprocal exclusion](#reciprocal-separation). With one paired cell there is no $W$, and a cycle containing it needs two single-private suppliers by the same transposition exclusion. Thus $P=8$ and only one binary can have $z$. The paired supplier has to take $z$, since a third gap on its source or target would need an extra incoming arrow and other marked cells are unavailable. Each of the two remaining suppliers on that cycle would need two shared labels in its own cell, as neither can have a gap in its uniquely separated target. This requires four distinct shared labels of $X$, impossible.

Suppose $p=2$ and there is one start. First consider the case when the two paired owners, if supplying arrows, must have their third gaps on their own source or target. This holds if there is no $W$ and the start uses $z$, by the preceding observations. It also holds if the start uses both $z$ and $W$, since a paired supplier could only use $W$ outside its target if $|W|=1$. In that event take a coordinate distinguishing $W$ from the starter's target. Its confined block contains $W$ and at least one other gap of the starter. The only possible others are $z$ and the starter's private singleton. Neither is a gap of the paired supplier, and the block cannot contain two complete active witnesses of its target. This proves the assertion.

The same surplus argument as in the all-private case now excludes two paired cells. In detail a terminal target would require both paired cells to occur last or immediately before it, contradicting [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair). With one double target instead, each paired owner must be that target or an immediate predecessor. A paired owner preceding a doubly targeted paired owner would have its third gap in that target and could not separate the remaining private pair. Thus both paired owners point to a third source $H$ and both third gaps are inside it. They cannot be the same label since they would then both be inactive on it, yet it needs separation from the private member of $H$. Hence $H$ has one private and two shared members. The cycle through it needs a second single-private owner by [the reciprocal exclusion](#reciprocal-separation) and the exclusion of full suppliers with different private cells from cycles. Therefore $P=8$. That new owner cannot have $z$, which is used by the starter, or either shared member of $H$, already used twice each. Only one shared label in $X$ remains for its two shared gaps, impossible.

Consequently every remaining case has $M=7,d=1$. Indeed $M=6$ would give $p=2$ and no $W$. We may also take $P=8$, since $P=9$ forces $p=2$ and no $W$.

**A start with $z$ but without $W$ among its outside gaps.** The only possible starts of this form have a private singleton $a$ and a coordinate block $R_a=\{a,z\}$, by the direction rule or the single-private count. The dirty coordinate and $R$ are unsaturated by the leaf test. The other two pairs are saturated since $d=1$. If both were double stars we would obtain a peripheral coordinate, already excluded. Thus the dirty coordinate is $Q$, and its saturated pair with the other ternary $S$ is branched. Indeed if $R$ itself were $Q$, the two saturated pairs would each have a clean $Q$ or be two ternaries.

The block $R_a$ is a leaf in the double star with $S$. Write $V$ for the $S$ center there, $P_0$ for the $R$ center, and $D_0$ for its leaf other than $R_a$. The block $V$ contains $z$, so has degree two toward $Q$. It meets the central $Q$ block $K$ and a $Q$ leaf $J$. Both other $S$ blocks lie in $P_0$ and are wholly active in $Q$. In particular $K$ meets $P_0$, as do the other two $Q$ leaves.

A full starting supplier is impossible. Its block $S_b$ in the notation of the direction rule would have to be $\{a,b\}$ in $Q$, since only the pair $R,Q$ is unsaturated and the third gap $z$ belongs to $Q$. This block must be $J$, since $a$ is in $V$ and $K$ has degree three. But $D_0$ lies in $V$ and must meet $K$, since at most $b$ from $D_0$ can be in $J$. This makes $R,Q$ saturated. The block $K$ reaches both $P_0,D_0$, and $J$ joins $R_a$ to one of them.

The remaining starter $i$ has one private gap $a$, and its third gap $v$ is in its target $F$. If $F=W$, then $|W|\ge3$. There is no further start, since it would need a private singleton and a two-label $W$. No paired owner could use $W$ or $z$ outside its target and source, so the surplus count already gives a contradiction.

Thus $F$ is marked. We have $F\subset V$ by mobility at $z$, and $F$ has the $Q$ value of $a$, since a different value at $a$ would leave that label alone in its confined block. Let $h$ be the private owner of $F$. Every member of $F$ is a gap of $h$. To see this first suppose $v$ is active in $h$. Omit $i$ and use the two-principal argument at a private member of $F$ and $v$. The only other possible principal besides $h$ is the second gap owner of $v$. The missed root and the root of a needed intermediate vertex without a principal left contact are in their gap union. Neither root can be in $S$, since $V$ contains private $R$ gaps, or in $Q$, since its block contains the private $a$ of the omitted owner. A binary intermediate vertex is impossible by size, and the single remaining ternary cannot serve both purposes. Its away block in the interval comes first and hence is unstrengthened, as its other away block is too large to fit in the same interval. In particular the latter lies outside the gap union since only six labels are available there. This is the same two-principal proof used for type II. Thus $v$ is a gap of $h$. The same conclusion for any other companion follows if necessary by the principal path argument. The $S$ root contains private nonbinary gaps and each union of two principal gap sets misses $a$ in $Q$. For an indirect chain at least one of the endpoint contacts is active in $R$, and its other away block contains a private $S$ gap in another interval. This gives the same contradiction.

The target $F$ now has size exactly three and needs a second incoming arrow since $i$ cannot separate $v$ from the private member. Also, $h$ cannot supply an arrow into an ordinary source. Such a target would have to agree in $S,Q$, since $V$ and the specified $Q$ block cannot be confined to $G_h$. The $R$ value $R_a$ has only one complete member. The value $P_0$ cannot belong to a source supplying any further arrow in these $S,Q$ values if all three values cannot be confined. Here for the $Q$ value, a supplier at $P_0$ could in principle own $a$ only if it were $i$, already the starter. Likewise $F$ itself cannot supply an arrow if its $R$ value is $P_0$. This leaves no possible ordinary target.

At least two starting arrows are needed, charging for the second incoming separator and a terminal target. A second start would have to take the two members of $W$ and a private singleton, since one single-private supplier has already been used. There are only three shared members of $X$, so $F$ consists of a private pair and $v$. The other paired owner can use neither $v$ nor $z$, which are already shared twice. Its third gap therefore belongs to $W$ and it cannot supply an arrow to any marked cell, by confinement. This would require a third surplus arrow. More explicitly the first two charges pay for $F$ as a terminal with two incoming arrows, or for a double target $F$ followed by a terminal. In the latter case $h$ is a paired owner and cannot be the sole separator of the other private pair. This rules out a start using $z$ without taking $W$ outside the target.

**Last starts.** Hence $W$ is present and $p=2$. There is at most one start, because a start avoiding $z$ and using two members of $W$ prevents another one using $W$, by the four observations above. If the start takes both $W,z$, the surplus count applies. Otherwise it avoids $z$.

If the starter has no private label, all other binaries are full. Then there is no cycle. A cycle could use only paired sources, needing two extra separators, more than the single surplus. Thus the arrows form one path. Either the starter takes a gap in its target, preventing that target from being an ordinary source by uniqueness, or $W$ has three members. In the latter case all complete shared labels lie in $W$. No full supplier with different private cells can occur later on the path, because its third gap must be complete and in a marked source. One path with only paired suppliers after its first arrow cannot serve two pairs by [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair).

Thus the starter has private singleton $a$ and both members of $W$. In a coordinate $R$ distinguishing $a$ from its target, its block is exactly $\{a\}\cup W$. In a coordinate $S$ distinguishing $a$ from $W$, the block of $W$ is exactly $W$, with $a$ sharing the target value. The $R$ block of $a$ is a vacant degree-two vertex toward $S$, so $R,S$ is the unique unsaturated pair. Every step from the starting target retains the $S$ value of $a$ by confinement. As at four nonbinary gaps this precludes any later full supplier with different private cells. Indeed its two confined source values would be in this same unique unsaturated pair.

There is one further single-private owner $k$. It cannot take $W$ outside its target, by the fourth observation about starts. Nor can it separate $W$ with a gap there, since $W$ is a pair. Hence if $k$ supplies an arrow its two shared gaps must be $z$ and the sole other shared label $v$ of $X$.

With a terminal target the path through both paired cells would need $k$ between them and a paired owner going into an ordinary source. That paired owner would have to use $z$, since it cannot take the two members of $W$ or have a gap in its uniquely separated marked target. But $k$ already uses $z$. With no terminal target the cycle fed by the start must consist of $k$ and a paired owner. Indeed it cannot be all paired, and a third vertex would give consecutive paired owners. In a three-cycle this last possibility deserves a check when the paired target has a second incoming arrow. Then its paired predecessor would have to use $z$ or $v$, the latter only inside the target, since its own incoming arrow is unique. But $k$ uses $z$, and taking $v$ in a paired target would leave only the private pair to separate. Thus the cycle has length two. The ordinary source of $k$ is a pair consisting of its private member and $v$, since $z$ is incomplete. The paired predecessor has only $v$ available as a third gap, since $k$ takes $z$ and $W$ is unavailable. Thus it cannot separate this pair. This finishes the case without mixed cells at $w=1$.

#### A mixed cell at one nonprivate incidence

Use owners $j,l$ and their gap union $G$. As before call the members of $X\setminus G$ exterior. We detail a refinement of the two-owner choice, since we need one additional feature of type I.

In the display denying the passing assignments fix an interval $I$ between or outside the two principal cuts where no connecting chain of the prescribed kind has weak right contacts in the union of the two principal left sets at all intermediate vertices. Otherwise the two principals and three such chains give a weak conflict. This fixes $I$ before any comparisons. It has no doubly active label. For the comparisons in each column take the away sets in $I$ first, then take a shortest chain in that interval in the resulting conflict. Some intermediate vertex of its column $H$ has no weak right contact in the principal union. Indeed the chain has both required endpoint contacts. If each intermediate vertex also met the principal union on its weak right, it would be a chain of the excluded kind. Here all original blocks retain their labels. The comparison order is free across the different projection points. Taking the groups projecting into $I$ first ensures that if an earlier away block is used for strengthening within this chain, that block lies in $I$ too.

If $H$ has two away blocks in $I$, they are pairs partitioning $G$ together with the root pair in $Q=H$. Call this type I. Each away pair has one gap of each owner. Indeed the four labels besides the root pair each belong to one of the two prescribed end sets, since $G_j,G_l$ must be disjoint. A shortest chain therefore has one intermediate clique, and its pair has one member of each end set. The other pair has the two remaining labels. The ordered record of a pair is its active value in $j$ and its active value in $l$. The two away records agree since both pairs are in $I$, while the root record differs from either. Its prescribed sides are disjoint in the displayed order of the cuts.

Otherwise the intermediate vertex is unstrengthened, the missed root belongs to a different column $N$, and we have type II. As before at least one of the two endpoint contacts in $I$ is active in $N$, and hence $N$ also has an away block in $I$. The roots both miss the union of principal left sets, but the $H$ root meets the conflict union and has size at least three. Its union with the away block in $I$ thus contains at least five labels of $G$. The two-interval count gives the pair $Q,R$ with $R$ ternary and just one pair of values on the exterior. Indeed two ternaries would have both remaining away blocks together in one of the other intervals, leaving a common gap necessary in the third.

In both cases the $Q$ block of the exterior contains at least one private gap of another nonbinary column, since it contains the private gaps of the remaining ternary. Every exterior cell with a private member consists wholly of gaps of that owner, by the same principal path proof as when all nonbinary gaps were private. The only possible missed and intermediate roots are the two ternaries. At least one contact in the required interval is active in the missed ternary, each ternary has a private gap, and there is no common gap. These are the hypotheses used in [the few-column argument](#few-nonbinary-columns-at-sixteen-labels) under “At most one private owner per cell”.

Denote the number of exterior private labels by $P_*$ and their number of cells together with all other exterior cells by $M_*$, counting just the distinct signatures on the exterior. We have $P_*\ge4$. There is at most one exterior private pair since $j,l$ are unavailable as separators. Thus

$$
3\le P_*-1\le M_*\le4.
$$

For type II the upper bound is three. For type I the three $Q$ pairs provide at least three other cells, as at most one member of $G$ is incomplete.

##### Three exterior cells

Here $P_*=4$, $P=8$, and $j,l$ have two private gaps each. All binaries have three gaps and every shared label has two gap owners. All three exterior cells are marked. Call the one with a private pair $A$, its owner $i$, and the other two exterior owners $p,r$.

There are just five exterior labels. Otherwise at least three separators are needed, by the marked triple bound. Hence all three owners would have to separate exterior cells, and exactly six labels would be possible. A pair with one private member and one shared member is impossible, since its second gap owner cannot separate that pair or target a different cell. Thus the sizes would have to be three, two and one, with $A$ the pair. Its owner must separate the triple and the triple's owner must separate the pair. This is excluded by [the reciprocal exclusion](#reciprocal-separation). Every count still works when only the exterior members of a cell are considered.

It follows that $G$ has six complete members. Besides the four private labels it contains two shared labels $g,h$. There is a single shared label $v$ on the exterior and the incomplete $z$. In particular the three shared gaps to place in $p,r$ besides their private labels and any incidence at $v$ are $g,h,z$. There are two possibilities.

* The sizes are two, two and one. Write the other pair as $B=\{b,v\}$ with private owner $p$, and the singleton as $c$. The other owner at $v$ is $i$. Otherwise it would be $r$, unavailable as a separator, leaving the forbidden reciprocal $i,p$. Thus $p$ separates $A$ and $r$ separates $B$. Here $G_i=A\cup\{v\}$.
* The sizes are three, one and one, with $A$ the triple. Write the singleton labels as $b,c$. Both $p,r$ separate $A$. Write $p$ for the other owner at $v$. The two other gaps of $p$ cannot be $b,c$ because they have different signatures. The two singleton labels can in principle both belong to $r$.

In both cases $p,r$ separate exterior cells, and their six gaps together are precisely $b,c,v,g,h,z$.

**Type II.** The remaining ternary $S$ takes all three values on the exterior. Thus both $Q,S$ and $R,S$ are saturated. This uses a contact with $S$ in each confined block and in the third-interval extra block through an $R$ gap, as at five private gaps. If one of $p,r$ takes only one of $g,h$, that label cannot lie in the $H$ root or the $H$ block in $I$. Its cut already crosses the large exterior block of $H$, and a confined block in $G$ cannot fit in just that one gap there. As the two $H$ blocks have at least five members in $G$, both $g,h$ must go to one supplier.

With a second pair $B$, the two gaps $g,h$ must go to $r$. If $c$ is a gap of $p$, the two exterior $S$ values at $b,c$ would both be confined to $B\cup\{c\}$ by the cut of $p$, leaving the block at $c$ a singleton. Thus $c$ belongs to $G_r$ and $G_p=B\cup\{z\}$. The remaining possibility is addressed below. With a triple $A$, $b,c$ cannot both belong to $G_r$ since their different $S$ blocks would have to fit in three gaps. Thus one belongs to $p$, say $b$. The other gap of $p$ besides $b,v$ must be $z$. Now the $S$ block at $b$ is $\{b,z\}$, a leaf containing the unique nonprivate opposite gap in a saturated pair, impossible.

To finish the second-pair possibility, $r$ must take an entire confined $H$ block, since $g,h$ together cannot avoid the two such blocks. That block must be $\{g,h\}$ itself. The $S$ block at $c$ is confined to $\{c,g,h\}$ by $r$. It meets exactly two $H$ values and contains no $H$ gap, violating saturation of $S,H$. This excludes type II.

**Type I.** In every type I certificate whose two owners $j,l$ each have two private labels, a $Q$ pair of two private labels other than the root pair cannot be a cell. Indeed it would have one label of each owner by the record rule. Apply the same proof at the new pair with the same owners. Type II is already excluded. The three confined $Q$ pairs are necessarily the same, since the last block is too large. But its new root record cannot differ from both of the others. The argument also applies if the two private labels are the only complete labels of this block, as they already form the entire block.

Every exterior separator touching $G$ must take a whole $Q$ pair, by mobility. Hence $g,h$ are a pair, with the other away pair consisting of two private labels. The latter must be split by one of $R,S$, say $R$, so the pair $Q,R$ is unsaturated by the vacant degree-two test. All seven cells are accounted for. In particular $g,h$ have the same signature, and this is the only unsaturated coordinate pair.

For the second-pair configuration, $p$ has $B$ and one of $c,z$, and $r$ has $g,h$ and the other. Choose a ternary coordinate where $B$ differs from $A$. Its $B$ block is confined to $G_p$. Since $r$ separates $B$, the block of $g,h$ is confined to $G_r$. The remaining block contains all four private members of $G$. In that coordinate $j$ cannot split this remaining block, since one of $g,h$ is a gap of $j$ with an active companion in their common block. Hence the two active private contacts of $j$ in $G$ agree. The same holds for $l$, contradicting the different records of the root and the private away pair.

In the triple configuration, $r$ cannot take $b,c$ together. Its third gap would have to be $z$, since single gaps in $G$ are forbidden. The direction rule then gives a vacant degree-two vertex between the ternaries, a second unsaturated pair. Hence $G_p=\{b,v,z\}$ and $G_r=\{c,g,h\}$, renaming $b,c$ if needed. A ternary distinguishing $c$ from $A$ has block $\{c,g,h\}$. This gives a vacant degree-two vertex toward $Q$, so this ternary is $R$. A ternary distinguishing $b$ from $A$ has block $\{b,z\}$ and forms an unsaturated pair with the coordinate of $z$, by the leaf test. Thus it too is $R$. This again puts all four private members of $G$ in the remaining $R$ block, contrary to the required split of the private away pair. This finishes three exterior cells.

##### Four exterior cells

This requires type I, with $M=7,d=1$. Each of the three $Q$ pairs contributes one complete signature. Every exterior separator touching $G$ must take a whole $Q$ pair. If $j,l$ each have two private labels, no such pair of gaps is available. Otherwise the remaining private away pair would itself be a cell, contrary to the record argument.

We first exclude $R,S$ as the unique unsaturated pair of coordinates whenever $Q$ is clean. If $R,S$ are the only unsaturated pair, $Q$ is saturated with each ternary. The label $z$ cannot be in $G$, since that would give a leaf containing $z$ opposite its gap column. The three $Q$ pairs are therefore complete and constant in both ternaries. Write $C$ for the large $Q$ block. The single $Q$ gap cannot be the dirty gap whenever some ternary has a block $\{a,z\}$, by the leaf test. In this last situation $Q$ is clean, and the two pairs of coordinates with $Q$ are double stars with $Q$ center $C$. More generally the following conclusion holds whenever $Q$ is clean in this paragraph.

A binary splitting both $C$ and its complement must take a whole $Q$ pair by the clean peripheral argument. Only one such supplier is possible. The mixed owners cannot split $C$. Among the other three owners, if any can take a whole pair in $G$ then $j,l$ have at most three private labels, so $P_*\ge5$ and at most one of the three exterior suppliers has fewer than two private gaps. In that case its third gap is a private exterior label. Thus use the ordinary gluing if there is no exceptional supplier and the one-exception gluing otherwise. All other columns splitting $C$ are active throughout its complement. The $Q$ gap and a private partner gap in $C$ are available for the markers, and the first display and the second display with at most four representatives work as before.

In particular, no exterior separator can have as its gaps two exterior labels in different cells outside its target and the incomplete $z$. Indeed the direction argument works unchanged even when one label is shared. Confinement follows by mobility. One ternary has a block consisting of one of these labels with $z$, and the other supplies a vacant degree-two vertex toward it. The $Q$ coordinate cannot distinguish exterior labels. Thus $R,S$ would be the sole unsaturated pair, with $Q$ clean as just proved.

**Four private labels on the exterior.** Here $P=8$, $j,l$ have two private labels each and no exterior separator can have a gap in $G$.

If $z$ is outside $G$, there are five exterior labels, including just one shared label $v$. Their only repeated cell is a pair with a private member and hence needs a separator. All three gaps of such a separator must be the other three exterior labels or $z$. If it uses $z$ this is the excluded direction above. Otherwise it takes the three different exterior singletons. Confinement makes this impossible. For a coordinate distinguishing a singleton from the target its block would have to contain at least two of those three labels. If just two, the third lies at the target value. In a coordinate distinguishing those two we need a different confined pair, with the remaining label again at the target value. Such two overlapping pairs give four intersections using the target. A coordinate containing all three together cannot distinguish any two of them.

If $z$ lies in $G$, the $Q$ pair containing it is a leaf toward the dirty ternary, so this pair of coordinates is unsaturated. Thus $R,S$ are saturated. There are six exterior labels and the gaps of any exterior separator are all complete exterior labels.

If all four exterior cells are marked, each exterior separator has a marked nonsingleton source. Indeed its target, being in its own private owner's gaps, has at most three members. At least two other gaps of the separator are outside it. Exactly two agree, and three in three different singleton cells are impossible by the preceding argument. The suppliers must form cycles with unique incoming arrows. As before a full supplier with private labels in two cells cannot participate. Thus every supplier has all three gaps in its own marked cell, contradicting the need for two separators of a triple.

Otherwise write $A$ for a private pair with owner $i$, and $W$ for the unmarked exterior cell. If $W$ has two members the remaining cells are private singletons. A separator of $A$ needs three gaps elsewhere. Taking both singleton labels with a member of $W$ is impossible by confinement. Taking one singleton with all of $W$ gives one block consisting of those three labels and another consisting just of $W$ in the two ternaries, by the argument for the start avoiding $z$. This would give a vacant degree-two vertex in their saturated pair.

If $W$ has one member, one marked cell contains an additional shared label $v$. When this is the cell of $A$, the other owner of $v$ would have to separate the triple, but its two other gaps would have to be two different singletons, impossible. When it is another pair, $v$ must be shared with $i$, as in the three-exterior-cell argument. The supplier separating that other pair then has at most two available gaps, since it cannot take either private member of $A$. This finishes four exterior private labels.

**Five private labels on the exterior.** All four cells are marked. Call the owner of the private pair $i$ and its cell $A$. The remaining exterior owners are $p$ with two private labels in different cells and $r$ with one, say $a$.

If $z$ belongs to $G$, there is one exterior shared label $v$. As above $R,S$ are saturated. The supplier $p$ cannot separate any exterior cell. It cannot touch $G$ with just one gap, and otherwise the direction rule would give a vacant degree-two vertex between $R,S$. Thus $r$ must separate the private pair. If it takes $v$, those are its only two gaps by the whole-pair rule for $G$. They lie in one cell by confinement. Its separator must be $i$, contradicting [the reciprocal exclusion](#reciprocal-separation). Otherwise $v$ is shared by $i,p$. It lies with a private gap of one of them and needs separation from this member by $r$. But $r$ already separates the private pair and could not distinguish $v$ from both its members in doing so. This excludes $z\in G$.

Otherwise the five exterior labels are all private. Again $p$ cannot separate $A$, since its third gap would have to be $z$, giving the excluded direction. Thus $r$ does so, and $G_r$ consists of $a$ with either $z$ or a whole $Q$ pair in $G$.

Take $R$ distinguishing $a$ from $A$. Its block of $a$ equals $G_r$, since a pair in $G$ is a whole cell. If that block is $\{a,z\}$, its pair of coordinates with the dirty column is unsaturated. If the dirty column is $S$, the clean peripheral argument for $Q$ above excludes this. Thus $Q,R$ are unsaturated. The same follows if the block contains a whole $Q$ pair, since this gives a vacant degree-two vertex toward $Q$.

Now $R,S$ form a double star, and $S,Q$ are saturated. The $R$ block of $a$ lies wholly in the $S$ center toward $R$. When it contains $z$, $z$ is a $Q$ gap, and when it contains a whole pair those two labels agree in $S$. Thus in either case the block has at most two $S$ contacts with no $S$ gap, so has to be a leaf. Its $S$ value is shared by $A$, since the center is too large for confinement by $r$.

That same $S$ center has degree at least two toward $Q$. When it contains a whole $Q$ pair this is immediate. When it contains $z$ from $Q$, it follows from the leaf test. Thus there is an $S$ leaf toward $Q$ which is also a leaf toward $R$. It is a whole complete cell since no opposite gap is in a leaf. It lies in the large $Q$ block, the unique vertex of degree three there. This gives a repeated exterior cell different from $A$, impossible. The exclusion at $w=1$ follows.

### Two or three nonprivate incidences at five nonbinary gaps

We have $P=9$ or $10$, $\delta=0$. At $P=9$ there is one single-private binary, $w=2,\sigma=0$. At $P=10$ all binaries have one shared gap each, and $w+\sigma=3$. There is at most one common nonbinary gap, since two cost four incidences and a triple would itself have $w+\sigma\ge4$.

#### A vacancy test

Let $R,S$ be a saturated pair with disjoint gap sets. A degree-two block without an opposite gap is impossible in each of the following situations.

* At most two nonprivate incidences belong to the pair.
* Both members of the pair are ternaries, meaning $r=s=3$.
* The nonbinary gap sets are pairwise disjoint and $d=0$.

To prove it replace the pair by the forced full split. Write $t$ for the number of blocks in the remaining coordinate and $w'$ for the nonprivate gap count in $R,S$. In a taxon-minimal restriction $K$ every gap label of $R,S$ survives and the $t-w'$ private ones have to acquire singletons by losses in the third coordinate. Hence

$$
E(K)\le w'-2,\qquad E(K)+e(K)\le2.
$$

Here $w'\ge2$ is necessary. Only sole active contacts may be discarded. Since there are at most six contacts and at least one is repeated, the order of $K$ is at least eleven. At twelve or more the all-binary bound and [the one-column estimate](#one-nonbinary-column-in-a-smaller-obstruction) are impossible since $E(K)\le1$. This in particular disposes of $r=s=3$ since they give at most four sole contacts.

At eleven there were exactly five sole contacts and one other contact, and just those five sole labels were lost. Every active label surviving the replacement is on that same contact. Thus in the proof of [the two-label exterior bound](#a-gapless-split-leaves-a-side-of-two), the two exterior labels must both have been gaps of $R,S$, since the one surviving contact has more than two labels.

If $w'=2$, all columns of $K$ are binary. The marker gap requires a binary with both exterior labels as gaps and each of these gaps must be shared with a witness. The third coordinate lost precisely the needed blocks to cover the original private labels, so neither of those two labels can be an originally private gap of the replaced pair. At $P=9$ every repeated gap is double, so removing $R,S$ leaves neither exterior label shared. At $P=10$ no binary could have two shared gaps. Nor could the reduced nonbinary coordinate, since two shared positions there would require two more nonprivate incidences outside $R,S$. This proves the first case.

If $w'=3$, then $P=10,\sigma=0$ and the third coordinate is clean. An all-binary $K$ would still be impossible. Indeed both exterior labels had multiplicity two originally, so neither remains shared after dropping the two columns. Since $r+s=7$ the remaining coordinate is ternary, and can gain just one new singleton. At most one of these two exterior labels can therefore gain a shared gap, whereas the marker gap requires both to be shared. If $E(K)=1$, the proof of [the two-label exterior bound](#a-gapless-split-leaves-a-side-of-two) forces the remaining ternary to have the two exterior labels as an entire block. In fact $e(K)\le1$, so the marker gap cannot come from two gaps on the exterior, which would both be shared. Assume now $d=0$ and pairwise disjoint nonbinary gap sets. There were eight complete cells in six projected contacts with five sole labels. All three possible values of the remaining ternary therefore occur on the one repeated contact. They all survive, so no ternary block can consist of just the two exterior labels. This proves the test.

#### Leaf test with more than one dirty gap

Suppose a saturated pair $R,S$ has disjoint gaps and vacant degree-two vertices are excluded. Assume $R$ is four-block or has a private gap. No $R$ leaf contains an $S$ gap. For a private gap this is already known. Suppose it contains a nonprivate gap $z$. On the $R$ side only one center $C$ meets multiple $S$ values. Indeed two nonleaves with $s=3$ would both need $S$ gaps, and for $s=4$ only one gap exists and it is already in the leaf. Hence $C$ meets every $S$ value.

At most two contacts of $C$ can be sole. On the $S$ side there is either one center with at most one extra leaf containing a nonprivate $R$ gap, or two nonleaves when $R$ has four blocks with its nonprivate gap in the degree-two vertex. Leaves with no opposite gap have repeated contacts. Thus a merger of $z$ to its leaf's sole neighbor is forced except possibly on deletion of at most three active witnesses. Keep that leaf contact and all contacts of $C$. These already preclude any second contact at the leaf by four intersections. The seven-column result then contradicts the assumed block and private-gap counts of $R$.

If $w=2$ and the nonbinary gaps are disjoint, we deduce $M\le7$. In fact at $d=0$ every pair would be saturated, and the sum of the six ordered exceptional counts is at most eight. A ternary with at least one private gap creates only one exceptional vertex in either partner. A dirty four-block column can create two, and a ternary without private gaps can create two. If the latter occurs both other columns are clean, so leaf gaps are excluded by the test when counting exceptions it causes. In counting its own exceptional vertices the opposite columns have only private gaps. Thus at most one of the three coordinates can create an increase over one per partner. This contradicts the pure-block bound at $d=0$. The same argument excludes $d=0$ for $w=3$ with disjoint gap sets and a private gap in each ternary.

#### No mixed cells with $w=2$ or $3$

First suppose $P=10$. Then $M=8,p=2,d=0$, and every cell is marked. A full supplier with private gaps in different cells still gives $R_a=\{a,v\}$, $R_b=R_F$, and a block $S_b$ containing $a,b$, confined to that supplier's gaps. It is a vacant degree-two vertex toward $R$. Since the coordinate pair is saturated, the vacancy test excludes this if the nonbinary gap sets are pairwise disjoint.

Suppose instead there is a common nonbinary gap. There is at most one binary incidence outside $X$. Any full supplier as above must use the unique pair of coordinates with a common gap as $R,S$. Indeed, if $R,S$ are disjoint at most two of their gap incidences can be nonprivate, since one member of the common pair is missing. If $v$ is complete, the marked cell of $v$ contains $a$. Thus in the directed graph at most one start is possible. As at four nonbinary gaps, full suppliers with private labels in different cells cannot participate in cycles, and a cycle on paired owners alone needs two surplus arrows. Hence all arrows form a single path. The first arrow has a target value containing the supplier's private gap $b$ in the unique common pair of coordinates. Each later cell retains that value, so no other full supplier with different private cells can appear on the path. All remaining suppliers would be paired, impossible with two pairs to separate.

Hence $P=9,w=2,\sigma=0$. If there is a common nonbinary gap then every binary gap is complete. Both ternaries have a private gap so all coordinates are mobile. There is one single-private binary and $p\ge1$. If an unmarked cell $W$ exists it is unique and $p=2$. A full supplier with private labels in different cells always has its third gap in a cell with one of them, by the four-intersection argument in the first observation at $w=1$. Hence only the single-private binary could start. With no start the cycles cannot account for a private pair, by [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair), the propagation rule and [the reciprocal exclusion](#reciprocal-separation). A start would need a private singleton and a two-member $W$, by the third observation there. This precludes all cycles, and no paired supplier can point to an ordinary source. Indeed its third gap cannot be in the source or target by uniqueness, or in a different marked cell by mobility, or in $W$ since it would have to take both members. Thus a path cannot serve both pairs.

It remains that $P=9,w=2$ and all nonbinary gaps are disjoint. Write $v_1,v_2$ for the two incomplete binary gaps. By the pure count just proved we have $M=7,d=1$, two private pairs and all cells marked. As before use all binary separators. An owner with a private pair uses it as source. A full supplier with distinct private cells uses its marked cell containing the third gap if that gap is complete and otherwise is a start. The single-private binary uses its private label's cell if nonsingleton and otherwise is a start. As usual a nonsingleton source is wholly in its owner's gaps by private confinement and requires an incoming separator.

A full supplier with private gaps $a,b$ in different cells gives the same vacant degree-two vertex as above. Thus $R,S$ is the unique unsaturated pair. Denote the third coordinate by $T$. The gap $v$ of the supplier in $R_a=\{a,v\}$ is active in $T$. Otherwise $R_a$ would be a leaf containing a nonprivate opposite gap. The leaf test applies since in that case at most one nonprivate gap belongs to $R$. Thus $a,v$ agree in $T$, by the vacancy test for $R,T$. Also $b$ shares that value since $S_b$ meets at most two $T$ values and has no $T$ gap. Consequently $R_a,S_b$ are both leaves toward $T$.

In using peripheral exclusion in this case we need just two versions. A clean peripheral $T$ is excluded as at $w=1$. All its leaves are complete and marked. Every separator of a leaf wholly in some binary's gaps needs a different whole leaf, since the target has at most three members and $T$ is clean. Thus all whole-leaf owners separate leaves and none splits the center. Hence the clean peripheral full-split argument and ordinary gluing apply, since there is at least one private partner gap for a marker. We also exclude a peripheral ternary $T$ with just one nonprivate gap when both partners have their gaps in the $T$ center and one partner is clean. The ternary principal path proof requires both marked leaves to be whole sources. Each needs a separator with a different whole leaf, as at $w=1$, giving a transposition impossible by [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair) and [the reciprocal exclusion](#reciprocal-separation) since there is only one single-private supplier.

There must be a start. Otherwise all arrows are on cycles with unique incoming arrows, impossible as above. First consider one start. All arrows are then reached from it. Indeed a separate component has all incoming arrows unique, and such cycles are impossible as above.

If the starter is full, its gap $v$ is a gap of $S$. The common $T$ value $C$ at $a,b,v$ is also the target value. Indeed $C$ meets $R_a$ and has at least four labels. In the saturated $R,T$ tree, if $R$ is ternary then $C$ is the vertex meeting all three $R$ values, since $R$ has at most one nonprivate gap. It contains the pair $a,v$ as well as the two other contacts. When $R$ has four blocks, the only other possibility is that $C$ has degree two and contains the nonprivate $R$ gap, again giving at least four labels. Thus it cannot be confined. Every later target retains $C$ and $R_b$ because both contain a private label of the first supplier. In particular no other full supplier with private labels in different cells can occur. Both its source values in the unique unsaturated pair would have to be confined.

The two private pairs must each be separated by a nonpaired owner. Thus besides the first supplier we need the single-private supplier on this path or its subsequent cycle. This gives at least three distinct target cells, the two pairs and this ordinary source. They agree in $R,T$. Their three distinct $S$ values are different from $S_b$, which lies wholly in the starting gaps. Therefore $S$ has four blocks and $C$ meets all four. Hence $T,S$ is a double star. Its center $C$ on the $T$ side is also the center in the double star with $R$, since $R$ is ternary. All gaps are in the opposite centers by the leaf test. Thus either $T$ is clean and peripheral, or it is a peripheral ternary with one nonprivate gap and $R$ clean, both impossible.

Suppose instead the single-private owner starts, at a private singleton $u$. No cycle is possible since it could only contain paired owners and would need two surplus arrows. On the unique path at least one full supplier with private labels in different cells is required to separate the second private pair. The starter has at least one incomplete gap. Otherwise confinement at $u$ would require another complete gap in its block, impossible since each such gap would bring another marked label with it.

If it has only one incomplete gap $v$, then every block of $u$ different from the target value is $\{u,v\}$. This gives an unsaturated pair with the coordinate of $v$ by the leaf test, since the column of the block cannot also have two nonprivate gaps. In the coordinate of $v$ the label $u$ shares the target value. This is a propagating value in the unique unsaturated pair, forbidding all later full suppliers with different private cells.

If the starter has both incomplete gaps, the first paired cell along the path must be followed by an ordinary source of a full supplier with different private cells, since a second pair needs separation. Call that next cell $H$. Its supplier has complete third gap and its two values in the unsaturated pair are confined to the supplier's gaps. The preceding paired owner must use a complete third gap $y$ different from that in $H$, since $H$ consists just of a private label and a companion which must be separated. At least one of the two coordinates of the unsaturated pair supplies mobility. Its value on $H$ is confined to that supplier's gaps and therefore cannot contain $y$. Indeed the only shared member of those gaps is in $H$. This confines the cell of $y$ to the paired owner's gaps. It is marked and therefore would have to be the paired cell itself, where a shared third member requires two incoming separators. This is impossible on a path.

Finally there may be two starting arrows. Both incomplete labels must then occur, one in each. The two starts give the same unsaturated pair $R,S$, since each full start has the direction proved above and a single-private start has the two-label leaf just established. Use a full start with $R_a=\{a,v_1\}$ and $S_b=\{a,b\}$, naming the gaps accordingly. Their common $T$ value is $C$, and $v_1$ is a gap of $S$. For the other start there is a leaf $\{a',v_2\}$ in the coordinate opposite the gap of $v_2$ within $R,S$. This is a leaf also toward $T$, by the vacant degree-two exclusion. Both incomplete gaps belong to $R,S$, so $T$ is clean.

If both gaps belong to $S$, the clean pair $T,R$ forms a double star and $C$ contains both gaps. As $S$ is ternary the $T$ side toward $S$ cannot have two degree-two vertices, since both would need an opposite gap. Hence it has a sole center, $C$ by the leaf test. The $S$ side also has a sole center since $T$ is clean. This gives a forbidden clean peripheral $T$.

If $v_2$ belongs to $R$, the second leaf is in $S$. Unless a four-block partner has a branched tree with $T$, we again have two double stars with common center $C$. If $S$ has four blocks and $R$ is ternary, the second leaf at $a',v_2$ need not at first have the same $T$ value as $a,b,v_1$. But $v_2$ is an $R$ gap and therefore is in $C$ by the double star with $R$. Thus $C$ meets the two different $S$ leaves and the $S$ center. It cannot be branched, since it contains the $S$ gap $v_1$ and would have to have degree two.

It remains that $R$ has four blocks and is branched. The ternary pair $T,S$ gives the common center $C$ containing $a,b,a',v_1,v_2$. Thus $C$ meets just the $R$ leaf $\{a,v_1\}$ and the central $R$ value. Both $b,a'$ are in that central value. The other $R$ leaves and another contact of its center lie in noncentral $T$ blocks and hence in the $S$ center. This connects all $R,S$ values, since $\{a,b\}$ connects the remaining $R$ leaf and $a'$ connects the second $S$ leaf. It contradicts unsaturation. This finishes the proof without mixed cells for every profile.

#### Two-owner alternatives when $w\ge2$

Take a mixed cell, retain the owners $j,l$, and use the fixed interval $I$ in the denying display exactly as at $w=1$. Retain the type I conclusion and its record rule. In type II the intermediate column $H$ and missed column $N$ have different roots confined to $G=G_j\cup G_l$. The root of $H$ has size at least three and together with its block in $I$ uses at least five labels of $G$. There are two versions of type II.

* In version B, $N$ also has an away block in $I$.
* In version C, $N$ has no away block there. Then both endpoint contacts of the chain are gaps of $N$, so it is a ternary and both its gaps are in $G$. They are distinct, one in each principal's gap set. Each is active in the other principal. Also the $H$ block used in $I$ consists exactly of these two labels. Its entire left set belongs to the conflict union, which avoids the $N$ root. A gap of $N$ here cannot also be a gap of a third nonbinary column, since this would give $w\ge3$ and $\sigma\ge1$ simultaneously.

On the exterior $X\setminus G$, let $b_*$ be the number of observed $H,N$ pairs. With $h,n'$ the block counts, both versions satisfy

$$
b_*\le h+n'-5 .
$$

In version B there are at most $h+n'-4$ available values counting both coordinates, giving the bound by the incidence forest. If neither coordinate shares a gap with the other, the argument for the third interval used at four nonbinary gaps improves this by one. In version C there are at most $h+n'-3$ available values, and at least one more unit is lost than the ordinary forest bound. Indeed use the bound in each of the other two intervals when both have exterior pairs. Otherwise in the remaining interval a principal left contact must be active in $N$ since both gaps are in $I$. Its $N$ block is unavailable on the exterior.

Writing $T$ for the remaining coordinate, incidence of these pairs with $T$ gives

$$
M_*\le b_*+t-1\le4.
$$

For two ternaries $H,N$ all exterior labels have the same pair of values. In version B this requires a common gap of the ternaries.

##### There is no second mixed pair with disjoint owners

Suppose such a pair has gap union $G'$. The four owners cannot separate any cell. They have at most five shared binary incidences in all. In particular $|G\cap G'|\le2$, and a confined block repeated in one coordinate across certificates must be a pair on this intersection. It cannot be a root. Every coordinate needs a block for a private label of the fifth owner outside both unions.

Two type I certificates are impossible because both use the four-block column. If one certificate is of type I, any other certificate must use only the two ternaries. A shared use of $Q$ would require at least $3+2-1+1=5$ blocks, since a column with only its root confined in version C must be ternary. Name the two ternaries $H,N$ as in type II. The fifth owner cannot have two private labels. They would agree in all coordinates, since $Q$ has one value outside the first union and $H,N$ have one pair outside the second. No separator would be available. Hence $P=9$, the fifth binary has one private gap and the four matched owners are full.

In version B there is a common gap of $H,N$, using all $w=2$. Thus all binary gaps are complete. The fifth owner needs two of the four shared positions of the matched owners for its own two shared gaps, so $|G\cap G'|\le1$. Every confined $H,N$ block therefore meets the large $Q$ block, and each remaining block meets it through the fifth owner's private label. The $Q$ pairs have contacts with both ternaries. In version C the two shared positions of the type II owners are both gaps of $N$. Hence $G\cap G'$ is empty, and the same contact argument works. The extra $N$ block used in the third interval, other than the exterior interval and $I$, meets the large $Q$ block at a private $H$ gap. Indeed $H$ is ternary, its root misses the principal left union, and its two away blocks lie in the other two intervals.

It follows in both versions that $Q$ forms two saturated double stars with the same large center. For each pair the three $Q$ leaves have just one active contact value apiece, and the opposite side can have no degree-two vertex since $Q$ is clean. No opposite gap lies on a leaf. This last assertion on the ternary side uses the private leaf test, and on the $Q$ side all three pairs are complete. Each such pair has a private member. Indeed if a pair had two shared members the other away pair would be private and in one cell. Applying the two-owner argument there could give type II as well as type I, so we justify this last step separately below.

Here is the independent exclusion of two type II certificates. If one has version C, the two gap unions cannot have two members in common. Otherwise the four repeated binary positions together with its two endpoint gaps in $N$ require at least six positions unless one of the endpoint labels belongs to the intersection. But that would force $\sigma=1,P=10$, leaving only four shared positions and requiring both endpoint labels to be triply shared. Thus no block can be repeated. Both certificates use a common coordinate. If both use two confined blocks there, five blocks are needed including the one for the fifth owner. If only one uses just its root, the coordinate is ternary and would need four blocks. Two version C certificates necessarily need the same fully nonprivate ternary. Both its gap labels would have at least two binary owners, impossible.

So suppose both are of version B. Only $Q$ can be common to their coordinate pairs, and then the two away blocks in $I$ must be one repeated pair. The $Q$ blocks are exactly this pair, the two roots, and the block of the fifth owner's private label. Each certificate uses a different ternary partner, whose one block outside its two confined blocks belongs to the interval of that fifth label. In the third interval a principal left contact has to be a gap of the ternary. It must be either a common gap with $Q$ or a member of the opposite certificate's root block in $Q$. In the latter case it uses one further shared binary position beyond the four already needed on the repeated pair. Both cannot use that option since only five positions are available. A common gap with $Q$ in one certificate leaves none for the other. At $w=2$ there is no nonprivate gap position left, and at $w=3$ all four matched binaries have just one shared position each, already used. This proves the independent exclusion.

Returning to the three $Q$ pairs, a new mixed private away pair of the same owners would therefore have to give type I again, contradicting the record rule. Thus each $Q$ leaf is marked. No binary splitting the center can use a whole leaf. Indeed a whole leaf in its gaps would be marked and need a separator, and every such separator needs another whole leaf since $Q$ is clean. The whole marked suppliers must all be used for these separations, as in the peripheral argument. Mixed leaves themselves cannot be wholly in a binary's gaps. By the clean peripheral full-split argument every binary is constant on the center or its complement. Both sides have markers at private nonbinary gaps. This contradiction finishes all cases of a second mixed pair with disjoint owners.

##### Elimination of type II

Let $P_*$ count private labels outside $G$, all complete. On the exterior no cell can have private members of different owners by the preceding result. There is at most one private pair, since the two original owners cannot separate and paired owners cannot separate one another's pairs. Hence

$$
4\le P_*-1\le M_*\le4.
$$

We have $P=9,w=2,\sigma=0$, with $j,l$ full, and every exterior cell marked. Equality in the projection bound has the following consequences.

In version B the coordinates $H,N$ share a gap, so $T$ is clean and every label of $G$ is complete. All values other than the two confined ones in each partner must occur on the exterior. In version C the two $N$ gaps are in $G$ and $H,T$ are clean. Again every nonconfined value is on the exterior except possibly one $N$ value when a single interval carries all exterior pairs. In that case the missing $N$ value meets $T$ at the principal left contact in the remaining interval. Indeed $H$ has no unused away block there by equality in the count, and that principal contact must be active in $N$. Hence it is an $H$ gap, private.

The incidence of observed exterior pairs and $T$ values is a tree on all such pairs and all $T$ values. This makes $T,H$ and $T,N$ saturated. Identifying pairs agreeing in one coordinate already connects all exterior values of that coordinate and all of $T$. The confined blocks meet $T$ since all their members are binary gaps and $T$ is clean. The possible remaining value was treated above.

In version B, if both partners are ternaries, $T$ forms two double stars. The centers in $T$ agree because of the common gap. If one partner is $Q$, the other is a ternary and supplies a double star. Its two confined blocks are leaves, since the center must have private $T$ gaps. The $T$ center therefore meets the $Q$ root and the $Q$ block in $I$. Indeed the roots intersect, and the $H$ block used in $I$ meets the $N$ block there since it is in the conflict union and all labels of $G$ are complete. It also meets a third $Q$ value on the exterior. As this $T$ center contains the common gap, its degree toward $Q$ cannot be two, so again the $Q$ pair must be a double star with that same center. All leaf-gap tests here apply to disjoint pairs with $T$, which is clean.

In version C, $T,H$ form a clean double star. The $H$ root and the block of the two $N$ gaps are leaves, since they have no private $T$ gap. Their $T$ center therefore contains both $N$ gaps and has contacts with the $N$ root and a different exterior $N$ value. Two separate degree-two vertices in $T$ toward $N$ are impossible because they would need those gaps in different blocks. On the $N$ side all opposite gaps are private. Thus we again have double stars with a common center in $T$.

Consequently $T$ is clean and peripheral, all gaps are in the respective opposite centers, and every leaf of $T$ is marked because each has an exterior contact. The argument for whole marked leaves and ordinary gluing just used for disjoint mixed pairs applies without change. This excludes type II.

##### Type I with six exterior private labels

We have $P_*=5$ or $6$. The record rule applies at any mixed pair of the same two owners since type II has been excluded. Thus an away pair in $Q$ consisting of two private labels of $j,l$ must occupy two different cells.

Suppose $P_*=6$. There are exactly five exterior cells. At least five are needed by the private-pair count. When both matched owners are full, the three $Q$ pairs give at least three more cells. Indeed if a pair is entirely incomplete, the other away pair is private and supplies two. If a matched owner has just one private gap then $P=9$. With disjoint nonbinary gaps $M\le7$, and at least two other cells are needed in $G$. Otherwise all binary gaps are complete and we again need three.

All exterior cells are marked, with just one private pair. Its separator is full with two private gaps $a,b$ in different exterior cells. Thus the two coordinates of its direction argument are the two ternaries $R,S$, since $Q$ is constant on the exterior. The block $S_b$ is a vacant degree-two vertex toward $R$. Consequently $R,S$ are unsaturated or share a gap. They are the only possible such pair. For disjoint gap sets this is because $M\ge7$, and with a common gap we have $M=8$.

Consider the third gap $v$ of this separator. If it is complete and in $G$, the block $R_a=\{a,v\}$ would be a vacant degree-two vertex toward $Q$ too. This pair is saturated and disjoint, with at most two nonprivate gap incidences. If $v$ is complete and exterior, its cell must contain $a$ since all are marked. These two members then need another separator, distinct also from the other gap owner of $v$. The owner of the original private pair cannot do this by [the reciprocal exclusion](#reciprocal-separation). Another full separator with private labels in different cells would need a target value in the ternary pair containing a private gap of its own. But both values at $a,v$ there are confined to the first separator's gaps.

If $v$ is incomplete and the nonbinary gaps are disjoint, the $Q$ pairs still give at least three complete cells since at most one other binary incidence can be incomplete when $P=9$. This is impossible at $M\le7$. At $P=10$ we already need $M=8$, contradicting the vacancy in the two ternaries. Thus the only possibility left is a common ternary gap, and $v$ is the sole incomplete binary gap. If it too were common to the ternaries, it could not be in $R_a$. Therefore $w=3,\sigma=0$ and $v$ is either a gap of $S$ or a gap of $Q$. The latter would make $R_a$ a leaf containing an opposite nonprivate gap in the saturated $R,Q$ pair. This is excluded by the leaf test.

Consequently $Q$ is clean, with three complete $Q$ pairs each in a single cell. Both partner pairs with $Q$ are saturated and form double stars. Indeed the large block of $Q$ must meet all three values of either partner, and a clean $Q$ precludes branching on the other side. All three leaves are marked by the record rule, so the ordinary clean peripheral argument gives a contradiction.

##### Type I with five exterior private labels and a common gap

Now $P=9$ and $j,l$ are full. The three exterior owners are two full binaries and a binary $r$ with one private gap $d_0$. All binary gaps are complete in the common-gap case and mobility holds for every coordinate. There is one shared label $v$ on the exterior and two shared labels $g,h$ inside $G$. Any exterior separator with a gap in $G$ must take a whole $Q$ pair and therefore takes both $g,h$. The number of exterior cells is four or five.

Suppose first there are five. At $M=8$ the three $Q$ pairs are whole cells and each has a private label by the record rule. Thus an exterior separator cannot take any gap in $G$. If $R,S$ share the common gap, $Q$ is clean in two saturated pairs and the ordinary clean peripheral argument applies. Otherwise $R,S$ have disjoint gaps, each with a private one. The principal proof for private companions on the exterior applies unchanged, as both root blocks used for the contradiction have to be in the ternaries. The large $Q$ block is too large at the root. For the ternaries the assumptions in [the few-column argument](#few-nonbinary-columns-at-sixteen-labels) suffice since the only shared nonbinary gap is not a binary gap.

Thus the sole repeated exterior cell requires separation. But any such separator must have $v$ as its sole shared gap, and by the direction argument and mobility $v$ must be in its own private member's cell. That would be the repeated cell itself, impossible.

Suppose there are four exterior cells. Let $i$ own the private pair $A$, and $p$ be the remaining full owner. All exterior cells are marked. If $r$ is an owner of $v$, both it and one full owner have a single gap in $G$ and cannot separate an exterior cell. Thus $p$ would have to separate $A$ and have third gap $v$ in the cell of a private label of its own, which requires another separator.

Consequently $i,p$ own $v$. A full owner must separate an exterior cell. Otherwise $r$ must separate $A$ and hence cannot have a companion active in $r$ in the cell of $d_0$. The label $v$ must then be in a cell with a private gap of $i$ or $p$, requiring the same unavailable separator, even if the cell contains $A$. Since $i,p$ cannot separate $v$ they can only separate the private pair. Thus $p$ separates $A$. Write $a,b$ for its two private labels, naming the ternaries so that

$$
R_a=\{a,v\},\qquad S_b=\{a,b,v\}.
$$

The required separator of $a,v$ is $r$, which forces $\{g,h\}$ to be a $Q$ pair. In each ternary the block of $d_0$ must contain both $g,h$. It cannot meet the target by the displayed blocks, and if either of $g,h$ were left outside this block it would be alone in another confined block of the same coordinate.

In both ternaries the three values all meet the large $Q$ block, via $a,d_0,A$. All three $Q$ pairs are complete. Thus both pairs of coordinates with $Q$ are saturated. At least one of these pairs has disjoint gaps. In it $\{d_0,g,h\}$ is a vacant degree-two vertex, impossible.

##### Type I with five exterior private labels and disjoint gaps

We still have $P=9$ and full $j,l$. Now $M\le7$ and the three $Q$ pairs give at least three cells by the record rule. Thus $M=7$, there are four exterior cells and all are marked. Use $i,p,r,d_0,A$ as before. Write $s$ for the number of incomplete labels in $G$. There are $5+s$ exterior labels, of which $s$ are shared, with $0\le s\le2$.

**At least one incomplete label in $G$.** The private companion argument applies on the exterior. Indeed besides the root owner's binary the only other principals would have a gap at the exterior companion. Thus they are all among the three exterior owners. At most one of the two nonprivate nonbinary gaps occurs as a gap of any of these owners. In every required intermediate interval the endpoint contacts are gaps of these owners. At least one contact is therefore active in the missed ternary. Each ternary has a gap outside the three owners' gap sets, even when both nonprivate gaps are in the same ternary. Prioritize for strengthening the away block containing such an opposite gap, as in [the few-column argument](#few-nonbinary-columns-at-sixteen-labels). The opposite gap cannot lie in a missed root or the required interval, so the same weak conflict results. Here the two root blocks used for the argument must be ternary because the large $Q$ block has size nine. Thus every marked exterior cell consists of gaps of its private owner, as far as its exterior members are concerned.

If $s=2$, the seven exterior labels in four cells require at least three separators. All three exterior owners must separate cells. A two-member cell with a shared label would preclude its second owner from supplying any of the needed separators whenever mobility applies to its cell. Here a ternary might have both gaps nonprivate, so we give a direct argument instead. Any full supplier besides $i$ has to be $p$, with both its private labels in different cells. Its direction argument gives a vacant degree-two vertex between the ternaries, so they must be the unique unsaturated pair.

But both incomplete labels here are in $G$. If either belongs to a $Q$ pair with a complete label, that pair is a leaf containing an opposite nonprivate gap in a saturated pair, impossible. Otherwise both are in the same $Q$ pair. If the two are gaps of the same ternary, its active incidence graph with $Q$ is disconnected since a whole block is missing. If they are gaps of different ternaries, their pair is a leaf with an opposite nonprivate gap as before. This excludes $s=2$.

Suppose $s=1$. The $Q$ pair with the incomplete label makes its pair of coordinates with the relevant ternary unsaturated, by the leaf test. The two ternaries are therefore saturated, so $p$ cannot separate any cell by the direction rule. Also $i$ cannot separate the private pair it owns. Hence $r$ must separate $A$. All three $Q$ pairs have a private member. Indeed a pair of two shared labels would have at least one complete member and would force a fourth cell in $G$ by splitting the other, private away pair. Thus $r$ cannot take a gap in $G$, by mobility in $Q$. Its two shared gaps are the remaining incomplete label and the shared exterior label $v$. One of $i,p$ owns the other gap of $v$. The third exterior binary has a lone gap in $G$ and cannot separate any exterior cell. Thus no one is available to distinguish $v$ from the private member of its cell.

**All six members of $G$ complete.** Now the $Q$ pairs are whole cells, each having a private member by the record rule. No binary separates any of them. The two matched owners cannot separate cells, and every other binary has a private exterior gap in the large $Q$ block $C$, too large for confinement. An exterior separator is therefore active throughout $G$. We need a small addition to the vacancy test.

Suppose a degree-two vertex in a saturated pair has as its neighbors the large block $C$ of $Q$ and a $Q$ pair $B$. Suppose further that the only opposite gap at that vertex is the single $Q$ gap $x$. The two cuts obtained in the connected-partition argument isolate $B$ or $B\cup\{x\}$. In fact $B$ alone can always be isolated. In a display isolating $B\cup\{x\}$, move $x$ onto the edge bounding that set. Each column has at most one block active in $B$, since no column separates this pair. Any state of $x$ reaching the outside just shortens its connection, with any needed connections within $B$ still available. If its state meets $B$ alone it can extend to the boundary since no competing state is active in $B$. This proves the assertion, including after every single deletion preserving the original active contacts. It applies also if $x$ is a common gap of the two columns. In that case first restrict the display by deleting $x$ to see the two possibilities for the cut in the full tree. In general if a cut isolating $B$ is visible after deleting $x$, the same edge before suppression isolates either $B$ or $B\cup\{x\}$.

In particular whenever $Q$ is saturated with a ternary, their tree is a double star. All three $Q$ leaves are constant there, so their central block is $C$. Branching on the other side would have a degree-two vertex with neighbors $C,B$ as above. The resulting fixed full split is impossible by the vacancy proof, including its persistence at all gap-label deletions. No opposite gap is on a leaf, by the leaf test for $Q$ and by the private leaf test or the nonprivate one for the ternary when it has a private gap. In the remaining possibility that the ternary has no private gap, the $Q$ gap is private.

We claim that $Q$ cannot be saturated with both ternaries. Otherwise both partner centers contain all of $L$, the complement of $C$. We show no binary splits both $C$ and $L$. Such a binary $k$ would have to be an exterior owner, since the mixed owners cannot split $C$. It must be active on all three leaves by mobility at $Q$ since each contains a gap private to another owner.

If active leaf contacts occur on both sides, delete $x$, the $Q$ gap, for the moment. The $k,Q$ incidence tree has binary-side degrees two and three. The degree-two vertex gives a cut isolating one leaf $B$ in this restriction. Thus $B$ alone can be isolated in the full display, by the move just proved. This persists after any single-label deletion except possibly the two contacts of $k$ with $C$, since each leaf contact is repeated. Replacing $k,Q$ by the fixed split gives a seven-column failure on at least fourteen labels with $E+e\le2$, impossible.

If all leaf contacts are on one side, $x$ must be active in $k$ on the other side. The opposite binary block meets only $C$ among the $Q$ values, so $x$ is forced to merge into $C$ by the leaf argument. This is impossible if $x$ is private. Otherwise $k$ has two private gaps. Indeed a single-private exterior owner active at $x$ and throughout $G$ would have just one available shared gap. Drop $k$ and impose this merger. All three $Q$ leaves are repeated contacts and the forcing persists except at the two possible sole center contacts. The two uncovered private gaps of $k$ require two lost blocks, so $E\le2$, impossible by the seven-column result.

Hence the ordinary gluing works. A private gap of a partner marks $C$, available even if the other partner has no private gap. For $L$ use a private label of the mixed pair, since its binary owner cannot split $C$ and may be assigned to that side. This proves the claim.

The separator of the private pair $A$ cannot be $p$. Indeed its direction vertex would make $R,S$ unsaturated, so both pairs involving $Q$ would be saturated. Thus $r$ is the separator and has the two incomplete labels besides $d_0$. Choose a ternary $R$ distinguishing $d_0$ from $A$. Its block $R_{d_0}$ is confined to $G_r$.

If $R_{d_0}$ contains an $S$ gap, $R,S$ cannot be saturated. Indeed if it contains both such gaps it is a leaf with an opposite gap, forbidden since $R$ is clean. If it contains just one, $R$ has at least one private gap and the leaf test again applies. A degree-two vertex is impossible as well unless both $S$ gaps are nonprivate and distributed among two distinct degree-two vertices. In that last event $R_{d_0}$ has just $d_0$ and one of those gaps and therefore is a leaf. As above unsaturation of $R,S$ gives the contradiction of both pairs with $Q$ being saturated.

The only remaining possibility is $R_{d_0}=\{d_0,x\}$, with $x$ the $Q$ gap. Then the leaf test precludes saturation of $R,Q$. Both $R,S$ and $Q,S$ are saturated double stars. In the first, $R_{d_0}$ lies in the $S$ center, which also contains $A$ since it cannot be confined to $G_r$. In the second this same $S$ center holds the $Q$ gap. Thus the other two $S$ blocks are leaves in both double stars, giving two repeated exterior cells besides $A$, impossible on five exterior labels in four cells.

This completes the cases with two or three nonprivate nonbinary incidences and hence all profiles for three nonbinary columns with one of them having at least four blocks.

## Conclusion

The last two sections exclude every three-column profile, according to whether all three nonbinary columns are ternary. Together with the exclusion of zero through two this proves the stated restriction c ≥ 4 for a minimum on eight columns and sixteen taxa. The two finite steps used here are the end of the seven-column bound and the three-ternary calculation.

Together with [the complementary upper bound, desk 23627](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md), this leaves only c = 4, 5 or 6 at sixteen taxa. The upper bound is a separate result and plays no part in the proof here.

## Appendix. Replay programs

### two13.py

SHA-256 with LF line endings is `b0a41d82a6390e5b05a49a8cd1b5428bf8dd46b206c698a1250da3f8d623c7e5`.

```python
from itertools import permutations,product,combinations,combinations_with_replacement
from functools import cache
import sys
O=range(3)
rows=list(product(O,repeat=2))
def ok(s):
    lab=list(range(6))
    for (a,b) in s:
        p,q=lab[a],lab[3+b]
        if p==q:return False
        lab=[q if h==p else h for h in lab]
    return True
def sym(row,u,v,f):
    a,b=row
    h=(3 if a==3 else u[a],3 if b==3 else v[b])
    return h[::-1] if f else h
symmetries=list(product(permutations(O),permutations(O),(False,True)))
def colors(X,g):
    return tuple(sorted(sym(x,*g) for x in X))
def split(X):
    return tuple(sorted(X,key=lambda r:(-X.count(r),r)))
def run():
 for t in (4,5):
  for C in combinations(rows,t):
    if not ok(C):continue
    if any(colors(C,g)<C for g in symmetries):continue
    group=[g for g in symmetries if colors(C,g)==C]
    for fills in combinations_with_replacement(C,9-t):
        X=tuple(sorted(C+fills))
        if max(X.count(x) for x in X)>3:continue
        if sum(X.count(x)==3 for x in C)>2:continue
        if any(colors(X,g)<X for g in group):continue
        H=[g for g in group if colors(X,g)==X]
        z=list(combinations_with_replacement(O,2))
        for r,s in product(z,repeat=2):
            Y=tuple((v,3) for v in r)+tuple((3,v) for v in s)
            if any(colors(Y,g)<Y for g in H):continue
            if min(sum(row[j]==i for row in X+Y) for j in (0,1) for i in O)<2:continue
            print(''.join(str(a)+str(b) for a,b in split(X)+Y))
if __name__=='__main__':run()
```

### two13.cpp

SHA-256 with LF line endings is `c627159ef3be849e2bb2de352d7fe833d444caa367f1029b17f7a1baedcdb124`.

```cpp
// Two ternaries and five binaries on 13 labels, nine complete.
#include <algorithm>
#include <array>
#include <bit>
#include <cassert>
#include <cstdint>
#include <iostream>
#include <map>
#include <numeric>
#include <set>
#include <string>
#include <tuple>
#include <utility>
#include <vector>
using namespace std;
using U=unsigned;
constexpr U all=8191, bin=31;
using Gaps=array<U,5>;
using Ternary=array<U,3>;
using Mat=array<Ternary,2>;
struct Binary {U a,b;};
using Family=array<Binary,5>;
inline U low(U x){return x&-x;}
inline bool crosses(Binary q,U p){return (q.a&p)&&(q.b&p);}
inline bool subset(U p,U q){return !(p&~q);}

struct Pattern{Gaps g;U single,marked;vector<U> needs;};
struct Library{
    vector<Pattern> out;
    U cell[13]{},m[13]{};
    Gaps g{};
    Library(const vector<int>& sizes,U w){
        int n=0;
        for(int k:sizes){
            U f=((1u<<k)-1)<<n;
            while(k--)cell[n++]=f;
        }
        assert(n==9);
        gen(511|w,2-popcount(w),0,0);
    }
    void gen(U left,int slack,U priv,U repeated){
        if(!left){
            vector<U> needs;
            for(int i=0;i<9;++i)for(int j=0;j<i;++j)
             if(cell[i]==cell[j]&&(subset(m[i],m[j])||subset(m[j],m[i])))
                 needs.push_back((1u<<i)|(1u<<j));
            out.push_back({g,priv,repeated,move(needs)});
            return;
        }
        int t=countr_zero(left);U x=low(left),free=0,prev=0;
        for(int j=0;j<5;++j){
            if(popcount(g[j])<3)free|=1u<<j;
            if(j&&g[j]==g[j-1])prev|=1u<<j;
        }
        for(U h=free;h;h=(h-1)&free){
            int cost=popcount(h)-1;
            if(cost>slack||(prev&h&~(h<<1)))continue;
            if(t&&t<9&&cell[t-1]==cell[t]&&h<m[t-1])continue;
            bool single=t<9&&!cost;
            if(single&&popcount(priv&cell[t])>=2)continue;
            bool ok=true;
            if(t<9)for(int i=t-1;i>=0&&cell[t]==cell[i];--i){
                if((single||(priv>>i&1))&&!(m[i]&h))ok=false;
            }
            if(!ok)continue;
            m[t]=h;
            for(int j=0;j<5;++j)if(h>>j&1)g[j]|=x;
            gen(left^x,slack-cost,single?priv|x:priv,single&&popcount(cell[t])>=2?repeated|x:repeated);
            for(int j=0;j<5;++j)g[j]&=~x;
        }
    }
};
using Cut=pair<int,int>;
bool fit(int a,int b){
 return !(a&b)||!(a&~b)||!(b&~a)||!(all&~(a|b));
}
bool fit(Cut a,Cut b){
 return fit(a.first,b.first)&&fit(a.first,b.second)&&fit(a.second,b.first)&&fit(a.second,b.second);
}
// Find compatible full splits certifying a positive display.
struct CSP{
 vector<Cut> dom[7];
 unsigned valid[7][27][7]={};
 CSP(const Mat&T,const Family& bs){
  for(int i=0;i<2;++i){
   int g=all^(T[i][0]|T[i][1]|T[i][2]),x=g&-g,y=g-x;
   assert(popcount((unsigned)g)<=2);
   for(int a=0;a<3;++a)for(int b=0;b<3;++b){
    Ternary t=T[i];t[a]|=x;t[b]|=y;
    for(int j=0;j<3;++j)dom[i].emplace_back(t[j],t[(j+1)%3]);
   }
  }
  for(int i=0;i<5;++i){
   U mask=all^bs[i].a^bs[i].b;
   for(U p=mask;;p=(p-1)&mask){
    dom[2+i].emplace_back(bs[i].a|p,0);
    if(!p)break;
   }
  }
  for(int i=0;i<7;++i)for(int j=0;j<i;++j)
   for(int a=0;a<int(dom[i].size());++a)
    for(int b=0;b<int(dom[j].size());++b)
     if(fit(dom[i][a],dom[j][b])){
       valid[i][a][j]|=1u<<b;
       valid[j][b][i]|=1u<<a;
     }
 }
 using Domains=array<unsigned,7>;
 bool dfs(int live,Domains avail){
  if(!live)return true;
  int k=-1,w=100;
  for(int j=0;j<7;++j)if((live>>j)&1){
   int sz=popcount(avail[j]);
   if(!sz)return false;
   if(sz<w){k=j;w=sz;}
  }
  live^=1<<k;
  for(auto b=avail[k];b;b&=b-1){
   auto next=avail;
   auto a=valid[k][countr_zero(b)];bool ok=true;
   for(int j=0;j<7;++j)if(live>>j&1)if(!(next[j]&=a[j])){ok=false;break;}
   if(ok&&dfs(live,next))return true;
  }
  return false;
 }
 bool check(int live){
  Domains d{};
  for(int i=0;i<7;++i)d[i]=(1u<<dom[i].size())-1;
  return dfs(live,d);
 }
};


struct Totals{
    long long tables=0,systems=0,prefit=0,covers=0,visits=0,checked=0,conn=0,display=0,left=0;
    void log(){cout<<tables<<" systems "<<systems<<" prefit "<<prefit<<" covers "<<covers
        <<" visits "<<visits<<" complete "<<checked<<" conn "<<conn<<" display "<<display<<" left "<<left<<endl;}
} cnt;
struct Entry{Binary b;U blocked;};
struct Menu{vector<Entry> cuts;bool done=false;};
map<pair<vector<int>,U>,Library> books;
struct Solve{
    Mat T{};
    vector<int> sizes;
    int z[13][2]{};
    U gaps[2]{};
    bool yes[8192]{};
    map<U,Menu> cache;
    Gaps target{},cut{},order{};
    const Library* L=nullptr;
    const Pattern* p=nullptr;
    Family f{};
    vector<Binary> opts[5];
    Solve(const string& s){
        assert(s.size()==26);
        for(int i=0;i<13;++i)for(int j=0;j<2;++j){
            int a=s[i*2+j]-'0';z[i][j]=a;
            if(a==3)gaps[j]|=1u<<i;
            else T[j][a]|=1u<<i;
        }
        for(int i=0,j;i<9;i=j){
            j=i+1;
            while(j<9&&z[i][0]==z[j][0]&&z[i][1]==z[j][1])++j;
            sizes.push_back(j-i);
        }
        Family empty{};
        for(auto& h:empty)h={3,all^3};
        CSP space(T,empty);
        vector<pair<Cut,Cut>> q;
        for(auto a:space.dom[0])for(auto b:space.dom[1])if(fit(a,b))q.push_back({a,b});
        for(U a=1;a<all;++a){
            for(auto [s,t]:q)if(fit(s,{int(a),0})&&fit(t,{int(a),0})){yes[a]=true;break;}
        }
    }

    Menu& get(U g){
        auto& m=cache[g];if(m.done)return m;
        m.done=true;
        U rest=all^g,tail=rest-low(rest);
        for(U a=tail;a;a=(a-1)&tail){
            U b=rest^a;
            if(popcount(a)<2||popcount(b)<2)continue;
            bool ok=false;
            for(U u=g;;u=(u-1)&g){
                if(yes[a|u]){ok=true;break;}
                if(!u)break;
            }
            if(!ok)continue;
            Binary h{a,b};
            U block=0;
            for(auto& t:T)for(U r:t)if(crosses(h,r))
                for(U l:t)if(l!=r&&(l&rest))block|=l&g;
            m.cuts.push_back({h,block});
        }
        return m;
    }
    bool connected()const{
        for(U z=all;z;z&=z-1){
            U root=low(z);
            U w=low(all^root);
            auto add=[&](U r){if(!(r&root)&&(r&w))w|=r;};
            for(U old=0;old!=w;){
                old=w;
                for(auto& t:T)for(U b:t)add(b);
                for(auto q:f){add(q.a);add(q.b);}
            }
            if((w|root)!=all)return false;
        }
        return true;
    }


    bool ok(Binary q,Binary h,int i)const{
        bool a=crosses(q,h.a),b=crosses(q,h.b);
        if(a&&b)return false;
        if(!a&&!b)return true;
        U w=a?h.b:h.a;
        if(w&(q.a|q.b))for(U d=w&p->g[i]&p->marked;d;d&=d-1)
            if(!crosses(h,L->cell[countr_zero(d)]))return false;
        return true;
    }
    void search(int level){
        ++cnt.visits;
        if(level==5){
            ++cnt.checked;
            if(!connected())return;
            ++cnt.conn;
            CSP space(T,f);
            if(space.check(127)){++cnt.display;return;}
            for(int i=0;i<7;++i)if(!space.check(127^(1<<i)))return;
            ++cnt.left;
            if(cnt.left<=5){
                for(auto& t:T)for(auto a:t)cerr<<a<<" ";
                for(auto q:f)cerr<<q.a<<"/"<<q.b<<" ";
                cerr<<endl;
            }
            return;
        }
        int i=order[level];
        for(auto q:opts[i]){
            bool valid=true;
            for(int j=0;j<level;++j){
                int h=order[j];
                if(!ok(q,f[h],i)||!ok(f[h],q,h)){valid=false;break;}
            }
            if(!valid)continue;
            f[i]=q;
            search(level+1);
        }
    }
    void finish(){
        ++cnt.covers;
        for(int i=0;i<5;++i){
            opts[i].clear();
            U g=p->g[i],t=target[i]&~g;
            for(auto [q,w]:get(g).cuts){
                if(w&p->marked)continue;
                if(t&&((q.a&t)!=cut[i])&&((q.b&t)!=cut[i]))continue;
                opts[i].push_back(q);
            }
            if(opts[i].empty())return;
        }
        iota(order.begin(),order.end(),0);
        sort(order.begin(),order.end(),[&](U i,U j){return opts[i].size()<opts[j].size();});
        search(0);
    }


    void cover(int pos){
        if(pos==int(p->needs.size())){finish();return;}
        U a=p->needs[pos];assert(a&&a<512);U w=L->cell[countr_zero(a)];
        for(int i=0;i<5;++i)if(!(p->g[i]&a)&&target[i]==w&&popcount(a&cut[i])==1){
            cover(pos+1);return;
        }
        for(int i=0;i<5;++i)if(!target[i]&&!(p->g[i]&a)){
            U g=p->g[i];bool valid=true;
            for(auto& t:T)for(U b:t)if(!(b&w)&&(b&g&p->marked)&&(b&~g))valid=false;
            if(!valid)continue;
            target[i]=w;
            U rest=w&~(g|a);
            for(U h=rest;;h=(h-1)&rest){
                cut[i]=h|low(a);cover(pos+1);
                if(!h)break;
            }
            target[i]=cut[i]=0;
        }
    }
    void process(){
        ++cnt.tables;
        for(U y=0;y<16;++y)if(popcount(y)<=2){
            auto [u,r]=books.try_emplace(make_pair(sizes,y),sizes,y<<9);
            L=&u->second;
            for(auto& v:L->out){
                p=&v;++cnt.systems;cover(0);
            }
        }
    }
};
int main(int argc,char** argv){
    int lo=argc>=2?stoi(argv[1]):0,hi=argc>=3?stoi(argv[2]):1000000;
    string s;int j=0;
    while(j<hi&&cin>>s){
        if(j++<lo)continue;
        Solve task(s);
        task.process();
        if(cnt.tables<4||!(cnt.tables%20))cnt.log();
    }
    cnt.log();
}
```

### complete3.py

SHA-256 with LF line endings is `97cae92a1858afa2a6b71997e8f22efeabe335fbc2fdfe1aebfbc730f86e1178`.

```python
"""Generate complete signatures of three ternaries. Python 3.10 or later."""
from itertools import product, permutations, combinations, combinations_with_replacement
from collections import Counter
from functools import cache
import sys
I=range(3)
rows=list(product(I,repeat=3))
labels=bytes(range(len(rows)))
pp=list(permutations(I))
def maps():
    for c in pp:
        for col in product(pp, repeat=3):
            yield bytes(rows.index(tuple(col[i][r[c[i]]] for i in I)) for r in rows)+bytes(229)
sym=list(maps())
def canonical(s,group):
    return min(bytes(sorted(s.translate(g))) for g in group)
def co(x):
    return tuple(sorted(set(x)))
def incid(edges):
    # Return None for a cycle.
    v=list(range(6))
    for a,b in edges:
        p,q=v[a],v[b+3]
        if p==q:return None
        v=[p if t==q else t for t in v]
    return True

pairs=tuple(tuple(i for i in I if i!=j) for j in I)
@cache
def active(s):
    return tuple(tuple(sorted(set((rows[x][a],rows[x][b]) for x in s))) for a,b in pairs)
def valid(s):
    es=active(s)
    if len(s)>sum(len({rows[x][a] for x in s}) for a in I)-2:return False
    if not all(incid(e) for e in es):return False
    # On the complete labels, each column admits a choice of center
    # state so that every other block gives a cut. Check all choices.
    parts=tuple([sum(1<<h for h,x in enumerate(s) if rows[x][j]==a) for a in I] for j in I)
    whole=(1<<len(s))-1
    def fits(x,y):
        return not (x&y and x&~y and y&~x and whole&~(x|y))
    def agree(i,a,j,b):
        return all(fits(r,t) for u,r in enumerate(parts[i]) if u!=a
                   for v,t in enumerate(parts[j]) if v!=b)
    return any(agree(0,a,1,b) and agree(0,a,2,c) and agree(1,b,2,c)
               for a,b,c in product(I,repeat=3))
def project():
    S={b''}
    for k in range(1,8):
        new=set()
        for s in S:
            for t in labels:
                if t in s:continue
                v=canonical(s+bytes([t]),sym)
                if v not in new and valid(v):new.add(v)
        S=new
        if k>=3:
            yield from sorted(S)
def sizes(s,n):
    k=len(s)
    if n<k or k*3<2*n-15:return
    subgroup=[g for g in sym if bytes(sorted(s.translate(g)))==s]
    for t in combinations_with_replacement(s,n-k):
        v=bytes(sorted(t))
        if v!=canonical(v,subgroup):continue
        x=bytes(sorted(s+v))
        mult=Counter(x)
        if max(mult.values())>5:continue
        if sum(min(3,a) for a in mult.values())<2*n-15:continue
        yield x

def sub(m):return [i for i in I if m>>i&1]
def reindex(M,p):return tuple(sorted((m&8)|sum(1<<i for i in I if m>>p[i]&1) for m in M))
def defs(exceptional):
    for k in range(5,7):
        for M in combinations_with_replacement([m for m in range(1,16) if m!=8],k):
            g=tuple(sum(m>>i&1 for m in M) for i in I)
            if max(g)>2:continue
            q=sum(m>>3 for m in M)
            pmin=2*(16-k)+q-15
            if pmin>9:continue
            # Shared X incidences are maximal when the occurring binary
            # marks on M have multiplicity one.
            if q+2*(15-(16-k)-q)<5:continue
            regular=all((m&7).bit_count()==1 for m in M) and all(not g[i] or 1<<i in M for i in I)
            if regular==exceptional:continue
            yield M
V=list(product(I,repeat=2))
@cache
def views(o,edges,private,shared,force):
    a,b=pairs[o]
    out=[]
    for p in combinations_with_replacement(V,private):
        for q in combinations_with_replacement(V,shared):
            edge=co(edges+p+q)
            if not incid(edge):continue
            allowed=[7]*3
            if len(edge)==5:
                for j,col in enumerate((a,b)):
                    allowed[col]=sum(1<<i for i in I
                                     if sum(e[j]==i for e in edge)>=(3 if force else 2))
                if force and (not allowed[a] or not allowed[b]):continue
            rows=[]
            def rows_for(w):
                r=[]
                for i,j in w:
                    z=[3]*3;z[a],z[b]=i,j;r.append(tuple(z))
                return tuple(r)
            out.append((rows_for(p),rows_for(q),tuple(allowed),force))
    return out

def fits(A,B,j):
    a,b,allowed,force=A
    x,y,need,strict=B
    return (all((allowed[j]>>t[j])&1 for t in (x+y if force else x)) and
            all((need[j]>>t[j])&1 for t in (a+b if strict else a)))

def fill(s,M):
    good=[(1<<i in M or not any(v>>i&1 for v in M)) for i in I]
    opts=[]
    for j,(a,b) in enumerate(pairs):
        strict=good[a] and good[b] and not any((v>>a&1) and (v>>b&1) for v in M)
        opts.append(views(j,active(s)[j],M.count(1<<j),M.count(8|(1<<j)),strict))
        if not opts[-1]:return
    extra=[w for w in M if (w&7).bit_count()>=2]
    ext=list(product(*(list(product(*(((3,) if m>>i&1 else I) for i in I))) for m in extra)))
    for a in opts[0]:
        bs=[b for b in opts[1] if fits(a,b,2)]
        cs=[c for c in opts[2] if fits(a,c,1)]
        for b,c in product(bs,cs):
            if not fits(b,c,0):continue
            for e in ext:
                att=a,b,c
                yes=True
                for l,t in enumerate(e):
                    if any(w[3] and not(w[2][j]>>t[j]&1)
                           for i,w in enumerate(att) for j in I if j!=i and t[j]!=3 and t[3-i-j]==3):
                        yes=False;break
                if not yes:continue
                yield a[1]+b[1]+c[1]+tuple(x for m,x in zip(extra,e) if m&8)+a[0]+b[0]+c[0]+tuple(x for m,x in zip(extra,e) if not m&8)

def token(t):
    return ''.join(str(i) for i in t)
def group(exceptional):
    S=list(project())
    L=list(defs(exceptional))
    for n in (11,10):
        for idx,s in enumerate(S):
            k=len(s)
            xs=list(sizes(s,n))
            if not xs:continue
            cnt=Counter()
            for q in range(5):
                p=2*n+q-15
                if (p==9 and k<7) or p>9 or p>k*3:continue
                xx=sorted(set(tuple(x.count(a) for a in s) for x in xs
                              if sum(min(x.count(a),3) for a in s)>=p
                              and (p!=9 or sum(x.count(a)>1 for a in s)>=2)))
                if not xx:continue
                yy=set()
                for M in L:
                    if len(M)!=16-n or sum(m>>3 for m in M)!=q:continue
                    for y in fill(s,M):
                        yy.add(tuple(sorted(y[:q]))+tuple(sorted(y[q:])))
                if not yy:continue
                cnt[q]=len(yy)
                print(n,idx,k,q,len(xx),len(yy),*(token(rows[v]) for v in s))
                for x in xx:print(token(x))
                for y in sorted(yy):print(''.join(map(token,y)))
            if cnt and idx%25==0:print(n,idx,cnt,file=sys.stderr,flush=True)
if __name__=="__main__":
    if not __debug__:raise SystemExit("Assertions must be enabled.")
    if sys.argv[1:] not in (['regular'],['exceptional']):raise SystemExit("Use regular or exceptional.")
    group(sys.argv[1]=='exceptional')
```

### exception16.cpp

SHA-256 with LF line endings is `8b01a5c4085ae52c4987b7b296d33916de641930a91dc0f8afd6738d23978ce0`.

```cpp
// Complete tables of three ternaries on sixteen labels. C++20.
#include <algorithm>
#include <array>
#include <bit>
#include <cassert>
#include <cstdint>
#include <iostream>
#include <map>
#include <numeric>
#include <set>
#include <string>
#include <tuple>
#include <utility>
#include <vector>
using namespace std;
using U=unsigned;
constexpr U all=65535, bin=31;
using Gaps=array<U,5>;
using Ternary=array<U,3>;
using Mat=array<Ternary,3>;
struct Binary {U a,b;};
using Family=array<Binary,5>;
inline U low(U x){return x&-x;}
inline bool crosses(Binary q,U p){return (q.a&p)&&(q.b&p);}
inline bool subset(U p,U q){return !(p&~q);}
struct Pattern{
    Gaps g;
    U shared,paired,irregular;
    // Labels whose private owner has an active companion.
    vector<pair<U,U>> needs; // label mask and forbidden separators
};
struct Patterns{
    int nx;
    vector<Pattern> out;
    vector<U> cells;
    vector<int> blank;
    map<pair<U,U>,vector<int>> groups;
    array<U,16> cell{},m{};
    U y,irr,mix;
    Gaps g{};
    explicit Patterns(const vector<int>& sizes, int marked,U w,U v):irr(w),mix(v){
        nx=0;
        for(int z:sizes){
            U h=((1u<<z)-1)<<nx;cells.push_back(h);
            for(int j=0;j<z;++j)cell[nx++]=h;
        }
        y=((1u<<marked)-1)<<nx;
        if(nx+marked<=15)special(y,0);
        for(int i=0;i<int(out.size());++i){
            auto& p=out[i];
            if(p.needs.empty()){blank.push_back(i);continue;}
            auto [f,no]=*max_element(p.needs.begin(),p.needs.end(),
                [](auto a,auto b){return popcount(a.second)<popcount(b.second);});
            for(int j=0;j<5;++j)if(!(no>>j&1))
                groups[{f,p.g[j]}].push_back(i);
        }

    }
    void special(U rest,U met){
        if(!rest){visit(0,met,0,0,0);return;}
        int room=15;
        U prev=0,free=0;
        for(int i=0;i<5;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        U x=low(rest);
        for(U j=free;j;j=(j-1)&free){
            if(prev&j&~(j<<1))continue;
            if(room-popcount(j)<nx+popcount(rest)-1)continue;
            for(int i=0;i<5;++i)if(j>>i&1)g[i]|=x;
            special(rest-x,met|j);
            for(int i=0;i<5;++i)g[i]&=~x;
        }
    }
    // X labels are ordered by cell. Within a cell prefer smaller owner masks.
    // In each group of indistinguishable binary columns take a prefix.
    void visit(int t,U met,U paired,U single,U own){
        int room=15;
        U free=0,prev=0;
        for(int i=0;i<5;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            else if(!(met>>i&1))return;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        if(room<nx-t+(5-popcount(met)+1)/2)return;
        if(popcount(single)>9)return;
        if(t==nx){
            if(met!=bin)return;
            U bad=0,unavailable=0;
            if(popcount(single)==9 && cells.size()!=7)return;
            for(U f:cells){
                U pr=f&single;
                if(popcount(single)==9 && !pr)return;
                if(!pr)continue;
                U oi=0;
                for(U h=pr;h;h&=h-1)oi|=m[countr_zero(h)];
                if(popcount(oi)>1 && (popcount(single)==9||!(mix&f)))return;
                for(U h=oi;h;h&=h-1)if(f&~g[countr_zero(h)]){
                    unavailable|=low(h);bad|=f;
                }
            }
            if(popcount(paired)+popcount(paired|unavailable)>5)return;
            Pattern p{g,(((1u<<nx)-1)|y)&~single,paired,bad,{}};
            for(int a=0;a<nx;++a)for(int b=0;b<a;++b)
                if(cell[a]==cell[b] && (subset(m[a],m[b])||subset(m[b],m[a]))){
                    U ban=m[a]|m[b]|unavailable;
                    if((single>>a&1)&&(single>>b&1))ban|=paired;
                    if(ban==bin)return;
                    p.needs.push_back({(1u<<a)|(1u<<b),ban});
                }
            out.push_back(move(p));
            return;
        }
        bool cont=t&&cell[t]==cell[t-1];
        int slack=room-(nx-t);
        for(U j=free;j;j=(j-1)&free){
            if(prev&j&~(j<<1))continue;
            if(cont&&j<m[t-1])continue;
            if(popcount(j)>slack+1)continue;
            bool priv=has_single_bit(j);
            U o=cont?own:0,pa=paired;
            U f=cell[t];
            if(!(f&irr) && o && !(j&o))continue;
            if(priv){
                if(popcount(single)==9||popcount(f&single)>=3)continue;
                if(!(f&irr)&&popcount(f)>3)continue;
                if(j&o){
                    pa|=j;
                    if(popcount(pa)>2)continue;
                }else if(o&&(!(f&mix)||popcount(o)>1))continue;
                if(cont && !(f&irr)){
                    bool good=true;
                    for(int r=t-1;r>=0&&cell[r]==f;--r)if(!(m[r]&j))good=false;
                    if(!good)continue;
                }
                o|=j;
            }
            U x=1u<<t;
            m[t]=j;
            for(int i=0;i<5;++i)if(j>>i&1)g[i]|=x;
            visit(t+1,priv?met:met|j,pa,priv?single|x:single,o);
            for(int i=0;i<5;++i)g[i]&=~x;
        }
    }
};
using Cut=pair<int,int>;
bool fit(int a,int b){
 return !(a&b)||!(a&~b)||!(b&~a)||!(all&~(a|b));
}
bool fit(Cut a,Cut b){
 return fit(a.first,b.first)&&fit(a.first,b.second)&&fit(a.second,b.first)&&fit(a.second,b.second);
}
// Find compatible full splits certifying a positive display.
struct CSP{
 vector<Cut> dom[8];
 unsigned valid[8][27][8]={};
 CSP(const Mat&T,const Family& bs){
  for(int i=0;i<3;++i){
   int g=all^(T[i][0]|T[i][1]|T[i][2]),x=g&-g,y=g-x;
   assert(popcount((unsigned)g)<=2);
   for(int a=0;a<3;++a)for(int b=0;b<3;++b){
    Ternary t=T[i];t[a]|=x;t[b]|=y;
    for(int j=0;j<3;++j)dom[i].emplace_back(t[j],t[(j+1)%3]);
   }
  }
  for(int i=0;i<5;++i){
   U mask=all^bs[i].a^bs[i].b;
   for(U p=mask;;p=(p-1)&mask){
    dom[3+i].emplace_back(bs[i].a|p,0);
    if(!p)break;
   }
  }
  for(int i=0;i<8;++i)for(int j=0;j<i;++j)
   for(int a=0;a<int(dom[i].size());++a)
    for(int b=0;b<int(dom[j].size());++b)
     if(fit(dom[i][a],dom[j][b])){
       valid[i][a][j]|=1u<<b;
       valid[j][b][i]|=1u<<a;
     }
 }
 using Domains=array<unsigned,8>;
 bool dfs(int live,Domains avail){
  if(!live)return true;
  int k=-1,w=100;
  for(int j=0;j<8;++j)if((live>>j)&1){
   int sz=popcount(avail[j]);
   if(!sz)return false;
   if(sz<w){k=j;w=sz;}
  }
  live^=1<<k;
  for(auto b=avail[k];b;b&=b-1){
   auto next=avail;
   auto a=valid[k][countr_zero(b)];bool ok=true;
   for(int j=0;j<8;++j)if(live>>j&1)if(!(next[j]&=a[j])){ok=false;break;}
   if(ok&&dfs(live,next))return true;
  }
  return false;
 }
 bool check(int live){
  Domains d{};
  for(int i=0;i<8;++i)d[i]=(1u<<dom[i].size())-1;
  return dfs(live,d);
 }
};

// For a private label with a companion active in its owner,
// witnesses bound two root blocks and an intermediate interval.
struct Condition{U roots, interval, Nroot; bool common;};
struct Local{
    Mat T{};
    U gaps[3]{},priv[3]{};
    U y=0,complete=0,binary=0,irr=0,mix=0,cellmask=0;
    vector<Condition> cond[12];
    Local(const Mat& m,int nx,int q):T(m){
        complete=(1u<<nx)-1;binary=(1u<<(nx+q))-1;y=binary^complete;
        for(int j=0;j<3;++j)gaps[j]=all^T[j][0]^T[j][1]^T[j][2];
        for(int j=0;j<3;++j)priv[j]=gaps[j]&~(gaps[(j+1)%3]|gaps[(j+2)%3]|y);
    }
    bool prepare(const vector<U>& cells,int pmin){
        int cap=0,mixed=0,tmarks=0;
        for(U f:cells){
            int x=popcount(f);
            if(x==1){++cap;++tmarks;continue;}
            U b[3]{};
            for(int j=0;j<3;++j)for(U g:T[j])if(g&f)b[j]=g;
            for(int h=0;h<3;++h)for(int n=0;n<3;++n)if(h!=n){
                U r=b[h]|b[n];
                if(!(b[h]&~b[n])||(r&~binary)||popcount(r)>6)continue;
                for(U a:T[h])if(a!=b[h]&&!(a&~binary)&&popcount(a)<=4){
                    auto add=[&](U interval,bool common){
                        if((interval&~binary)||popcount(interval)>4)return;
                        if(interval&f)return;
                        irr|=f;
                        if(popcount(r|interval)<=6&&x<=3&&pmin<=8)mix|=f;
                        cond[countr_zero(f)].push_back({r,interval,b[n],common});
                    };
                    if(!(gaps[h]&gaps[n])){
                        if(a==gaps[n])add(a,false);
                    }else for(U c:T[n])if(c!=b[n])add(a|c,true);
                }
            }
            if(x>3&&!(irr&f))continue;
            ++tmarks;
            cap+=min(x,(mix&f)?3:2);
            if(mix&f)++mixed;
        }
        return pmin<=min(cap,tmarks+mixed+2);
    }
    bool consistent(const Pattern& pat,const Patterns& lib)const{
        if(!pat.irregular)return true;
        auto& g=pat.g;
        for(U f:lib.cells)if(pat.irregular&f){
            for(U t=f&~pat.shared;t;t&=t-1){
                U x=low(t);
                int i=0;while(!(g[i]&x))++i;
                for(U l=f&~g[i];l;l&=l-1){
                    U v=low(l),M=1u<<i;
                    for(int j=0;j<5;++j)if(v&g[j])M|=1u<<j;
                    bool ok=false;
                    for(auto [r,d,w,common]:cond[countr_zero(f)]){
                        bool roots=false;
                        for(int j=0;j<5;++j)if((v&g[j])&&subset(r,g[i]|g[j]))roots=true;
                        if(!roots)continue;
                        for(int a=0;a<5;++a)if(M>>a&1)
                          for(int b=0;b<a;++b)if(M>>b&1){
                            if(!subset(d,g[a]|g[b]))continue;
                            U room=~(x|v|w);
                            if(!common)room&=d;
                            if((g[a]&~g[b]&room)&&(g[b]&~g[a]&room))ok=true;
                          }
                    }
                    if(!ok)return false;
                }
            }
        }
        return true;
    }
};

struct Menu{
    vector<Binary> list;
    U split[16]{}; // labels separable from each label
    bool ready=false;
};
struct Counts{
    long long tables=0,patterns=0,fit=0,tested=0,conn=0,display=0,rejected=0;
    void log(){
        cout<<"tables "<<tables<<" patterns "<<patterns<<" fit "<<fit
            <<" tested "<<tested<<" connected "<<conn<<" display "<<display
            <<" left "<<rejected<<endl;
    }
};
struct Solve{
    const Local& L;
    const Mat& T;
    Family f{};
    const U* gaps;
    const U* priv;
    const Patterns& P;
    Counts& c;
    map<U,Menu> cache;
    vector<U> twogaps;
    Solve(const Local& info,const Patterns& p,Counts& cnt):L(info),T(info.T),gaps(info.gaps),priv(info.priv),P(p),c(cnt){
        for(int i=0;i<3;++i){
            U w=gaps[i];
            assert(popcount(w)<=2);
            if(!priv[i]||popcount(w)!=2)continue;
            bool same=true;
            for(int j=0;j<3;++j)if(j!=i){
                bool ok=false;
                for(U b:T[j])if(subset(w,b))ok=true;
                if(!ok)same=false;
            }
            if(same)twogaps.push_back(w);
        }
    }
    bool allowed(Binary q,U g)const{
        for(int i=0;i<3;++i){
            int ca=0,cb=0,d=0;
            for(U r:T[i]){
                ca+=!!(r&q.a);cb+=!!(r&q.b);d+=crosses(q,r);
            }
            if(d>=2)return false;
            if(ca+cb==4){
                // All leaves of the ternary must be free of binary gaps
                // by mobility. Two active links are then impossible.
                if(ca==2){if(priv[i]&&!(g&gaps[i]))return false;continue;}
                if((ca==1?q.a:q.b)&priv[i])return false;
            }
        }
        for(U z=g;;z=(z-1)&g){
            U s=q.a|z;
            bool ok=true;
            for(auto& t:T){
                int d=0;for(U r:t)if((r&s)&&(r&~s))++d;
                if(d>1){ok=false;break;}
            }
            if(ok)return true;
            if(z==0)return false;
        }
    }
    Menu& options(U g){
        auto& menu=cache[g];
        if(menu.ready)return menu;
        menu.ready=true;
        vector<U> part;
        for(U z=all^g;z;z&=z-1)part.push_back(low(z));
        for(int i=0;i<3;++i)if(priv[i])
        for(U r:T[i])if((r&g)&&(r&~g))for(U b:T[i])if(b!=r&&(b&~g)){
            U a=b&~g;
            for(int i=int(part.size())-1;i>=0;--i)if(a&part[i]){
                a|=part[i];part.erase(part.begin()+i);
            }
            part.push_back(a);
        }
        for(U m=1;m<(1u<<(part.size()-1));++m){
            U a=0;for(U z=m;z;z&=z-1)a|=part[countr_zero(z)];
            U b=all^a^g;
            if(popcount(a)<2||popcount(b)<2)continue;
            if(allowed({a,b},g)){
                menu.list.push_back({a,b});
                for(U z=a;z;z&=z-1)menu.split[countr_zero(z)]|=b;
                for(U z=b;z;z&=z-1)menu.split[countr_zero(z)]|=a;
            }
        }
        return menu;
    }

    bool connected()const{
        for(U z=all;z;z&=z-1){
            U root=low(z);
            U w=low(all^root);
            auto add=[&](U r){if(!(r&root)&&(r&w))w|=r;};
            for(U old=0;old!=w;){
                old=w;
                for(auto& t:T)for(U b:t)add(b);
                for(auto q:f){add(q.a);add(q.b);}
            }
            if((w|root)!=all)return false;
        }
        return true;
    }
    // A block of h crossing q confines any private gap of q
    // in h's other block. Make the same test in reverse.
    static bool mobility(Binary q,Binary h,U priv){
        if(crosses(q,h.a)&&(crosses(q,h.b)||((h.b&priv)&&(h.b&(q.a|q.b)))))return false;
        if(crosses(q,h.b)&&(h.a&priv)&&(h.a&(q.a|q.b)))return false;
        return true;
    }
    const Menu* choices[5]{};
    Gaps privateG{},order{};
    void search(int lev,const Pattern& p){
        if(lev==5){
            for(U w:twogaps){
                bool cut=false;
                for(auto h:f)if(crosses(h,w))cut=true;
                if(!cut)return;
            }
            ++c.tested;
            if(!connected())return;
            ++c.conn;
            CSP solver(T,f);
            if(solver.check(255)){++c.display;return;}
            for(int j=0;j<8;++j)if(!solver.check(255^(1<<j)))return;
            ++c.rejected;
            if(c.rejected<=10){
                cerr<<"pending ";
                for(auto& t:T)for(U b:t)cerr<<b<<" ";
                for(auto q:f)cerr<<q.a<<"/"<<q.b<<" ";
                cerr<<endl;
            }
            return;
        }
        U i=order[lev];
        for(Binary q:choices[i]->list){
            bool ok=true;
            for(int u=0;u<3;++u)if(!priv[u])for(U b:T[u])if(crosses(q,b))
                for(U r:T[u])if(b!=r&&(r&privateG[i])&&(r&(q.a|q.b)))ok=false;
            if(!ok)continue;
            for(int k=0;k<lev;++k){
                U j=order[k];
                if(!mobility(q,f[j],privateG[i])||!mobility(f[j],q,privateG[j])){ok=false;break;}
            }
            if(!ok)continue;
            f[i]=q;
            for(auto [xy,no]:p.needs){
                assert(xy>0&&xy<65536);
                bool done=false;
                for(int k=0;k<5;++k){
                    U j=order[k];
                    if(no>>j&1)continue;
                    if(k<=lev?crosses(f[j],xy):bool(choices[j]->split[countr_zero(xy)]&xy)){
                        done=true;break;
                    }
                }
                if(!done){ok=false;break;}
            }
            if(ok)search(lev+1,p);
        }
    }
    void run(){
        vector<bool> seen(P.out.size());
        for(int idx:P.blank)one(P.out[idx]);
        for(auto& [key,group]:P.groups){
            auto [f,g]=key;
            assert(f>0&&f<65536);
            // To separate f, every other block of a mobile ternary
            // that meets g must be wholly contained there.
            bool ok=true;
            for(int i=0;i<3;++i)if(priv[i])
                for(U b:T[i])if(!(b&f)&&(b&g)&&(b&~g))ok=false;
            if(!ok || !(options(g).split[countr_zero(f)]&f))continue;
            for(int idx:group)if(!seen[idx]){seen[idx]=true;one(P.out[idx]);}
        }
    }
    void one(const Pattern& p){
        ++c.patterns;
        if(!L.consistent(p,P))return;
        for(int j=0;j<5;++j){
            choices[j]=&options(p.g[j]);
            if(choices[j]->list.empty())return;
            privateG[j]=p.g[j]&~p.shared;
        }
        for(auto [pair,no]:p.needs){
            assert(pair>0&&pair<65536);
            bool ok=false;
            for(int i=0;i<5;++i)if(!(no>>i&1)&& (choices[i]->split[countr_zero(pair)]&pair)){ok=true;break;}
            if(!ok)return;
        }
        ++c.fit;
        iota(order.begin(),order.end(),0);
        sort(order.begin(),order.end(),[&](U a,U b){return choices[a]->list.size()<choices[b]->list.size();});
        search(0,p);
    }
};

struct InputX{
    Mat T{};
    vector<int> sizes;
    vector<U> cells;
    InputX(const vector<string>& sig,const string& mult,int nx){
        int pos=0;
        assert(sig.size()==mult.size());
        for(int z=5;z;--z)for(int i=0;i<int(sig.size());++i)if(mult[i]-'0'==z){
            U f=((1u<<z)-1)<<pos;
            pos+=z;
            cells.push_back(f);sizes.push_back(z);
            for(int u=0;u<3;++u)T[u][sig[i][u]-'0']|=f;
        }
        assert(pos==nx);
    }
};
using Key=tuple<vector<int>,int,U,U>;
map<Key,Patterns> lib;
long long combos=0,shaped=0,generated=0;
int main(int argc,char** argv){
    ios::sync_with_stdio(false);cin.tie(nullptr);
    int lo=argc>=2?stoi(argv[1]):0,hi=argc>=3?stoi(argv[2]):10000;
    Counts c;
    int n,id,k,q,s,r,group=0;size_t mem=0;
    while(cin>>n>>id>>k>>q>>s>>r){
        assert(n==10||n==11);assert(k>=3&&k<=7);
        vector<string> cell(k);
        for(string& a:cell){cin>>a;assert(a.size()==3&&a.find_first_not_of("012")==string::npos);}
        bool use=group>=lo&&group<hi;
        vector<InputX> X;
        for(int i=0;i<s;++i){
            string u;cin>>u;
            if(use)X.emplace_back(cell,u,n);
        }
        vector<Mat> Y;
        for(int i=0;i<r;++i){
            string u;cin>>u;
            assert(cin&&int(u.size())==(16-n)*3&&u.find_first_not_of("0123")==string::npos);
            if(!use)continue;
            Mat t{};
            for(int j=n;j<16;++j)for(int h=0;h<3;++h){
                int b=u[(j-n)*3+h]-'0';if(b<3)t[h][b]|=1u<<j;
            }
            Y.push_back(t);
        }
        ++group;
        if(!use)continue;
        for(auto& x:X){
            if(mem>2100000){lib.clear();mem=0;}
            for(auto& z:Y){
                ++combos;
                Mat three=x.T;
                bool ok=true;
                for(int i=0;i<3;++i)for(int j=0;j<3;++j){
                    three[i][j]|=z[i][j];
                    if(popcount(three[i][j])<2)ok=false;
                }
                if(!ok)continue;
                ++shaped;
                Local L(three,n,q);
                if(!L.prepare(x.cells,2*n+q-15))continue;
                auto [it,fresh]=lib.try_emplace(Key{x.sizes,q,L.irr,L.mix},x.sizes,q,L.irr,L.mix);
                if(fresh){mem+=it->second.out.size();++generated;}
                if(it->second.out.empty())continue;
                ++c.tables;
                Solve solver(L,it->second,c);
                solver.run();
            }
        }
        if(group<=6||!(group%10)){
            cout<<group<<" of "<<n<<" "<<id<<" q "<<q<<" size "<<mem<<" pools "<<generated
                <<" visits "<<combos<<" shaped "<<shaped<<" ";c.log();
        }
        if(group>=hi)break;
    }
    cout<<"final group "<<group<<" visits "<<combos<<" shaped "<<shaped<<" ";c.log();
    assert(!c.rejected);
}
```
