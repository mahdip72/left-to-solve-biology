# Sixteen taxa for five-state seven-locality with at most one binary column

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

Suppose a finite family of complete characters with at most five states each has no display although every subfamily of at most seven characters displays. Minimize first the number of characters, then the number of taxa, then the total number of states. Write c for the number of characters with at least three nonsingleton states.

**Theorem.** If the minimum has eight columns on sixteen taxa, then **at least two columns are binary**, in the sense of having two nonsingleton states. Thus c ≤ 6. In particular a minimum at this endpoint cannot consist entirely of characters with three or more nonsingleton states.

This is a structural restriction for the five-state question. It does not settle existence or change the four-state lower bound. The new proof is entirely combinatorial. It contains no finite search.

| Section | Argument |
|---|---|
| [Definitions and inputs](#previous-results-and-conventions) | Minimality, split and private merger bounds, rooted tests |
| [Split and incidence bounds](#transferring-the-split-and-incidence-bounds-to-sixteen-labels) | A forced full split removes two columns. Marking the resulting split controls connected pairs. |
| [Seven ternaries](#seven-ternaries-at-sixteen-labels) | Complete the single binary column one omission at a time. The shared gap is treated separately from the private pair. |
| [Eight ternaries](#eight-ternaries-at-sixteen-labels) | Project to local trees, force two disjoint centers of size seven, and glue across the remaining pair. |

The two exclusions can be read separately. The one-binary proof uses the split and incidence bounds immediately below. The proof without binaries includes an independent derivation of the pair restrictions in that setting. Section numbers preceded by M refer to the note identified below.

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

## Profiles at the upper end

A column has at most five states. With eight nonbinary columns there can be at most sixteen singleton incidences, just enough to cover the labels. All eight columns must therefore have exactly three blocks and two gaps and every gap is private. With seven nonbinary columns the sole binary needs a gap to achieve the cover, and one of its gaps must be shared by M §13. Thus all seventeen possible incidences are required, with a single repeated label shared by the binary and one ternary. No profile with a four- or five-block column remains at this end.

## Transferring the split and incidence bounds to sixteen labels

Use the stated eight-column minimum at sixteen labels. As usual a block is a nonsingleton state and a gap is a singleton. Write E for the sum of block counts less two per column, e for total gap incidences less the number of labels, and d for the sum over columns of the deficits in state counts from five. Thus for the original family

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

## Seven ternaries at sixteen labels

Work in the eight-column minimum with sixteen labels and seven nonbinary columns. There are at most $3+7\cdot 2=17$ gap incidences. The singleton cover forces the sole binary i to have gaps. By M §§1–13 at least one of its gaps is shared. Thus all seventeen incidences are needed, with one repeated label, and the seven other columns are ternaries. Write A,B for the binary blocks, p,q for the private binary gaps and z for the shared gap. Write T for the ternary sharing z, with second gap t. The other six ternaries are called ordinary here. All thirteen labels of A and B have private ternary gaps, so the seven ternary gap sets are pairwise disjoint. We use the [five-omission bound for a private merger](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#a-five-omission-bound-for-private-gaps) and the [connected-pair result](#connected-ternary-pairs-at-sixteen-labels) at sixteen labels. In particular a connected incidence forest of two ordinary ternaries must be a double star.

A word assigns p,q,z in that order to sides A,B denoted by 0,1. A word is allowed if no column has two crossing states. It is admitted in an omission retaining i if its full cut can be displayed in that omission. A blocked word has at most one admission. At least one word is allowed by the counting proof of [Part J](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#no-allowed-completion-splits-the-private-pair). The private-neighbor and mixed-exchange moves of M §2 work at p,q. In particular if a mixed word at fixed z is allowed, every admission in that layer converts to it. No two neighbors differing at p or q can be allowed. Each of z's two values can be admitted in at most six omissions by state minimality.

Each of p,z and q,z is separated by an ordinary ternary. Otherwise delete z and restore it beside its companion, since both other columns have z as a gap. Thus 010 and 101 cannot both be allowed by the opposite-word argument of M §7. We allow for the possibility that all ordinary ternaries group p,q.

### No allowed word separates p,q

Suppose 010 is allowed after renaming. There are at least two omissions requiring p on side 1 and two requiring q on side 0. Each excludes 010 and therefore the entire layer z = 0. The word 011 cannot be allowed by the first count, and 101 cannot be allowed by the preceding paragraph. If exactly one of 001 and 111 were allowed, all omissions in the layer z = 1 would admit it except possibly the one admission of the other word. This violates one of the counts.

#### If the entire second layer is blocked

The two counts require admissions of 001,101,111 in distinct omissions e,d,f. In particular d admits only 101, and every ordinary ternary except d groups p,z. Hence d is ordinary. Collapse p,z to x and use y = q. This is the exchange in [Part J](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#exchanging-a-collapsed-pair-with-another-label). In T use the state of p for x, since z is a gap there. Unless both of the following occur, the exchange gives 010 in d.

* An ordinary ternary R has the exact pair {p,z} and q with an A contact.
* A column H has x and q with separate nonempty B anchors.

Here H blocks 001 and is thus e. The block on q in R cannot meet B, since R would also block 001. The third R block is pure by allowance of 010. As in the exchange proof of Part J, d allows 001 and 111, and deletion of z removes the blockage of 101 by restoring z beside p in the omission of d. The d blocks are therefore

    F = {p,q} or {q,z},   G = the other gap with A contacts,
    D pure.

Indeed p,z are each the sole side-1 contact in their respective crossing blocks, and q the sole side-0 contact in one of them. The nonempty A contacts of G and of the q block in R are disjoint by the four intersections with F and {p,z}.

When H is ordinary the incidence argument of Part J applies unchanged. The pair F gives two edges, G gives a third through the remaining gap, and at most one further edge is possible since F has degree two. For |B| ≥ 3, the two disjoint A contacts are all active A labels of d and R respectively. Thus G meets the third H block, and at least one d gap lies in A. Hence D meets at least one B anchor of H, impossible. When |B| = 2, if D meets B it contains both labels and gives two edges. Otherwise G's A contacts lie in R gaps and meet the third H block, as does D since it contains at least nine A labels.

Finally suppose H = T. For |B| ≥ 3 the same disjoint A contacts imply that all A labels are gaps of d or R. Hence the third T block contains all of A. In the 101 display the connected hull of B with p,q avoids the hull of A. Indeed the B hull avoids it by i, and both paths from p,q to their B anchors avoid it by T. This admits p,q both on side 1, impossible. If |B| = 2, one of d,R has both B labels as gaps, since otherwise their disjoint A contacts would cover only labels in their four gaps. The blocker f of 111 is ordinary. It groups p,z, and must have separate A contacts for p,z together and for q. Indeed a crossing independent of the three gaps would violate 101 or 010, as one of the two blocks moves to each side. Its two anchored blocks cannot meet B by the same two cuts. Thus both B labels are together in its third block. In the 101 display the B side with exterior marker r therefore requires p,r together against the two B labels, whereas H attaches p and r separately to the two B labels. These are incompatible quartets. This finishes the blocked layer case.

#### If 001 and 111 are allowed

There are two omissions requiring q on side 0. They must use 001, since all other words convert to 010 or 111. Similarly two omissions require p on side 1 and must use 111. There is also an omission denying z on side 1, which must use 010.

In the exchange of 001 to 010 the moving labels are x = z and y = q, with p fixed on side 0. Thus A+p takes the role of A in the exchange test. The only possible singleton x is in T. If T separates p,q then their two blocks must be anchored on opposite sides by 001 and 111, and p reaches A and q reaches B by 010. This permits the exchange even in T, since q has no contact with A+p. Hence T groups p,q in a block L.

The two other T blocks are pure by 010. At least one is in A. Otherwise in a 010 display z can be merged into L on side 0, as L spans the cut and no other T block reaches this side. The merger still permits 001, so the private exchange gives 001 in the omission denying z on side 1. Also L must meet B, or the reverse exchange from 010 to 001 would have no obstruction at T, now with B as the side of y. Since L meets B it spans 001 as well. If neither other block were in B we could merge z into L on the B side there and convert 001 to 010, impossible. Thus the other T blocks are F in A and G in B. In particular |B| ≥ 3.

Take an ordinary blocker K of 011, which exists since this word is blocked but T permits it by 010. Changing any one coordinate gives an allowed word. Therefore q,z are the sole side-1 contacts of two different crossing blocks, and p is the sole side-0 contact of one of these. Hence K has a pair {p,q} or {p,z}, the remaining label with a nonempty A contact, and a third pure block containing every active B label.

Choose an omission denying q on side 1 which retains K. In its 001 display T must remain, and the exchange test requires a retained ordinary H with z and q separately anchored in B. The third H block contains p and all active A labels, with no B contact. In particular at least one A label is active there. Mark side A with p,q and exterior marker r in this display. The H block on p must be in the p branch at the median of p,q,r, since the other pair is together. The A contacts of K are in the q or r branch. Moreover F, a pure T block, stays in a single branch since L contains all three markers.

Thus each A label is a gap of H or K. The three labels p,q,z give three distinct edges in their incidence forest, and the K pair has degree two, leaving room for at most one further edge. Consequently one H anchor in B consists entirely of K gaps. Since K already has a gap in the H anchor in A, both anchors are singletons. Write a for the H contact in A. All of A except a consists of the K anchor, in H gaps. The block F cannot meet both anchors, so

    A = F ∪ {a},       |F| = 2,       F is the gap pair of H.

Some ordinary ternary V other than H,K must separate the two members of F by copying. All of A is active in V. Since 111 is allowed, at most one V block can meet A and its exterior. Thus V has the pair consisting of a and one member of F. Let M be its block on the other member, and D the third block.

If M meets B, it crosses both 001 and 010. Then D must lie wholly in B since the three remaining labels p,q,z have distinct position pairs in those cuts. In particular M contains p,q,z. If M misses B then D contains every active B label. It cannot contain p, since then D would cross both cuts and M would have no possible companion for its F member. Also q,z cannot be divided between M,D or one of the two cuts would have two crossings. Putting both in D gives four intersections with the K pair and K anchor block, witnessed by p,q,z and the F member in M.

Thus in every remaining case M contains p,q,z. It meets all three H blocks. The V pair meets the H block of p through a, and D meets a different H block through B. This gives a connected five-edge tree with a degree-two vertex, impossible. This completes the proof that no allowed word separates p,q.

### When T separates p,q

If a T block crosses A,B then any private i gap in a different T block cannot have an active i contact there. Otherwise it has a forced assignment in six omissions. Since z is a gap in T, this is impossible when T separates p,q. Hence each is anchored to A or B and the remaining block is pure.

#### An exposed pair after ignoring z

Suppose p is anchored to B, the T block E containing all active A labels lies on the A side of a displayed i cut, and p is required to be on side 0 in that omission. Here E may additionally contain q when q is anchored on A. Then t belongs to A, and after ignoring z the pair p,t is an edge side in that display.

Indeed in a binary display the path from p to the separating edge avoids the hull of E, since the T block of p spans that edge. Thus E projects to a single point of the path. If A were contained in E we could separate A on the E branch and place p with B. Consequently t belongs to A. Its projection must be strictly nearer p than that of E, or again A could be separated from B+p. Equality of projections puts both in the same branch by binarity. All other labels on the A side, except possibly z, belong to E. This proves the assertion.

In particular every retained ordinary ternary groups p,t or has one of the exact pairs {p,z}, {t,z}. This follows by counting crossings of the exposed pair after ignoring z. If z was on side 1, every such ternary groups p,t.

#### The two anchors cannot be on the same side

Suppose both are on B. Thus T blocks 000 and 001. The only possible allowed words are 110 and 111, and both cannot be allowed since then all six joint omissions retaining T could give both p,q value 1 by private moves. Take 11s to be the sole allowed word and put v = 1−s.

The two omissions denying p on side 1 require the omission of T and a distinct omission d admitting 01v. Indeed 01s converts to 11s, and each 00w needs T omitted. Likewise the exclusions of q on side 1 require the omission of T and an omission e admitting 10v. These omissions d,e are different, and the omission of T admits a word 00w. Column d must separate p,q, since a column grouping them would block 10v as well. Likewise e separates them.

If w = s, both aligned placements with z fixed at s are allowed on all ordinary ternaries. The two blocks of d on p,q are thus anchored on opposite sides of this fixed cut, with the third block pure. In fact p reaches side 1 and q reaches side 0. Otherwise 01s would have no crossing in d and changing z alone could not produce the blockage. Similarly e has p reaching 0 and q reaching 1.

In the omission of e the preceding exposed-pair observation applies to q,t. Thus d groups q,t. Indeed when s = 0 we have v = 1. When s = 1 the two other possibilities {q,z}, {t,z} are excluded by the anchoring of q on side 0 and purity of the remaining block. Similarly e groups p,t. But in the 00s display omitting T these two anchors cannot share t. At the median of p,q and the exterior marker, d requires t on the q branch and e on the p branch, impossible.

For s = 0 and w = 1 the opposite words 110 and 001 would group p,q in every ordinary ternary, contrary to d. Finally let s = 1 and w = 0. Both 000 and 111 are now allowed on every ordinary ternary. There are at least four admissions of 111. Indeed 000 and 001 require omission of T, the blocked 010 and 100 each cost one further omission, and every 110 converts to 111. For the latter move every retained ordinary state avoiding z is local after removing z, since otherwise it would cross with the z block at one of the two cuts. The blocks of T are local as well, so gluing at z works.

By M §11, in each ordinary ternary splitting the triple there is a single u against a pair. All singles reaching B have the same identity by the quartet test in the 000 display omitting T. All singles reaching A have the same identity by retaining any two in a 111 display. To block 010 and permit 100 the single in d must be p reaching B or q reaching A. Indeed d separates p,q, and a single p reaching A would block 100 together with the split pair, while a single q must cross at 010. In e the possibilities are q reaching B or p reaching A. Thus the two identities agree and between them occur on both sides. All split triples have that same single. This would group z with one of p,q in every ordinary ternary, a contradiction.

#### The two opposite anchors

Name the three blocks of T so p reaches A and q reaches B and the third block is in B. At least one joint omission retaining i,T denies q on side 1, and one denies p on side 0, by the private bound. In the former p must be on side 0 too, since T blocks the reverse placement. The exposed-pair argument shows t belongs to A. Hence for disjoint nonempty sets L,M,N we have

    A = L+t,       B = M+N,       T = L+p | M+q | N.

Form two sets of joint omissions, allowing different displays in the same omission.

* Put an omission in D if it has a display in which no i edge can put q on side 1.
* Put it in E if it has a display in which no i edge can put p on side 0.

Both are nonempty. At least four different omissions are in their union. Indeed in a tree with neither property there is an edge with p on side 0 and q on side 1. The candidate edges are ordered on the path from A to B. If the two desired conditions held separately and never together, both p and q would switch sides along that path. Their switching points are distinct because the path from p to L and the path from q to M are disjoint. An intervening edge would then have the reverse placement, blocked by T. Thus an omission outside D and E admits 010 or 011. Each is blocked. If D consists of one omission, that omission denies q on side 1 in every display. Indeed the private bound supplies at least one such joint omission, and it necessarily belongs to D. The corresponding statement holds for a singleton E.

Ignore z in such displays and take any a in L, b in M, c in N. In a D display the induced tree on a,b,c,p,q,t has three cherries ap, tq, bc. Indeed M+q spans the i cut so L+p is exposed on its A side and q,t form a cherry as proved above. In an E display the cherries at and bq occur. Here p and q are both on side 1. The T block L+p spans the i cut. On its B side the hulls of M+q and N avoid that path. The projection of p onto the path joining those hulls must differ from that of A, or we could separate A+p from B. Thus the remaining order is either

    bq — at — p — c,       or       bq — p — at — c,

where a pair at one place denotes its pendant branch on the path. In the first order pc is a third cherry.

Checking the fifteen four-label subsets, the only quartets common to D and at least one E order are

    ap | bq,        at | bc,        pc | tq.

In particular they use three disjoint pairs of opposite edges of the six-cycle a,p,c,b,q,t. The last quartet requires the first E order.

#### Ordinary ternaries compatible with both orders

Here are consequences for any ordinary U retained in a D display and an E display, with z ignored.

1. If U groups p,q,t, each of its two other blocks meets at most one of L,M,N. Indeed no common quartet has pq as a pair. This also holds for a block disjoint from p,q,t whenever any two of p,q,t are grouped, since none can be paired against two of a,b,c in the common list.
2. Suppose U groups q,t but excludes p from their block. Unless p has the exact pair {p,z}, its block reaches N only, since pc is the sole possible pair against tq. The block of q,t then contains no L or M label by the common list, using q and such a label against pc. It cannot contain an N label either, since N is an edge side in the E tree and p,q are outside it. Thus apart from z the blocks are qt, p with a nonempty part of N, and a subset of a single arm L,M,N. In particular one of L,M is wholly contained in the gaps of U. There are at most two such U, by privacy.
3. If U separates q,t, one of the exact pairs {q,z}, {t,z} occurs. In fact any D display retaining this U must have that pair as a cherry. After ignoring z the pair q,t is a cherry. Reinserting z everywhere except next to the specified member would leave the two block hulls meeting. Therefore every other ordinary ternary retained in that display also groups the same pair with z.

The third point gives a stronger count. Each of {q,z}, {t,z} is separated by some ordinary ternary, since z could otherwise be restored after deletion beside its companion. Hence for each ordinary U separating q,t there is at most one D omission retaining U. If D has at least three members, all six ordinary ternaries group q,t. If D,E each have at least two members, the common quartet restrictions hold in all six.

#### Gluing when each arm is present

Call L,M,N the three arms. Suppose every ordinary ternary is of one of the following forms.

* In form J the labels p,q,t lie together in a block X. Each other block apart from z lies in a single arm.
* In form Z the pair p,z is a whole block. Another block X contains q,t and at least one arm label. The third block lies in a single arm.

We show that this situation is impossible. In a J column call the arm in the block of z its tag if z is outside X, and leave it untagged otherwise. There cannot be a tag L and another tag M or N. In a D display the edge exposing L+p and the edge exposing M+N separate those two tags, and their connecting path meets the subtree on p,q,t. In an E display the edge exposing L+t gives the same conclusion, since p,q lie on the opposite side. Yet the paths from z to either tag have to avoid that subtree. The two columns could be retained together in some D or E display since the union has at least four omissions.

At t form the connected graph of all states avoiding t as in M §1. The binary and T give two components L+p and M+N+q, with z isolated. The only possible further links come from tags joining their arm to z, and from Z joining p to z. Consequently there is a Z, at least one J tagged M or N, and no tag L.

Fix any such Z and any tagged J. They cannot be retained together in D. Indeed in the restricted tree ignoring z, the arms L, M+N and the cherry q,t occupy three branches at a fork, with p on the L branch. The J block on z avoids the subtree on p,q,t, so z is on the M+N branch. But then the Z block on p,z uses the fork, as does its block X since the latter meets an arm. This is impossible.

Thus they are retained together in an E display. In such a display project p and z onto the path q–t. They must project to a single point since their pair avoids this path. On the other hand the path joining z to its tag in J avoids the entire subtree on p,q,t. A tag in M projects nearer q than p does, impossible. Hence the tag is in N. The second E order is likewise impossible, since N would then project nearer t than p does. In the first order, the path from p toward z must use the attachment point of p on the path from q to N. Indeed the J block joining z to N avoids the subtree on p,q,t. Consequently X in Z cannot meet N. These conclusions hold for every pair of the indicated columns.

We can now build a full display. Start with a central tree on p,q,t. Attach L beside t, M beside q and N with z beside p. For each attachment use a proper taxon display on the attaching set with the chosen leaf as exterior marker. Graft by the former marker edge. The split at L+t suffices for i. In T the block L+p links the first arm to p without meeting M+q or the N hull. In every J, each block other than X is local to an arm including z with N. The connected extensions needed by X are recorded by its marker in each attachment. In every Z, X cannot enter N. Its extensions into the two other arms use t and q, and the pair p,z stays on the N branch. Its third block stays in a single arm. Thus all the required relations hold, impossible.

In particular if D has at least three omissions, E has at least two and both L and M have size at least three, the ordinary ternaries necessarily have these forms. The common quartet test excludes the exceptional case of item 2 since no gap pair contains L or M. Nor can a Z block on q,t be just that pair since the remaining block would have to contain contacts in several arms. More generally, if all six ordinary ternaries group q,t and satisfy the common quartet test, one of L,M must be wholly contained in a single ordinary gap pair.

#### Allowing the missing arms

We now exclude the case in which D and E each have at least two members and **all ordinary ternaries group q,t**, even with arms missing in some columns. In particular either D or E must have just one member, or D has two members and some ordinary ternary separates q,t.

Use forms J and Z above. All remaining columns have form R. Before assigning z their blocks are

    X = {q,t},     Y = {p} with a subset of N,
    W = a subset of a single arm.

Indeed this follows from the common quartet test. It includes the case X = {q,t}, Y = {p,z}, with both L,M entirely gaps. If Y contains no N label then z must join it. Otherwise Y contains an N label and forces the first E order whenever R is retained. The block W always has an arm contact. If W is in L then M consists of gaps of R. If W is in M then L consists of gaps. If W is in N both L,M are singleton gaps of R.

An R with z in W has the corresponding arm as its tag. Call those with z in X or Y type Rₓ or Rᵧ respectively. We use the following list of pairs that preclude an order whenever both columns are retained.

| Pair | Orders excluded |
| --- | --- |
| Tag L and tag M or N | D and E |
| Tag M and tag N | E |
| Rₓ and any tag | D |
| Rₓ and tag N | E |
| Z and tag M or N | D |
| Z and Rₓ | D |
| Z or Rᵧ, and tag L or M | E |
| Z whose X meets N, and either Rₓ or tag N | E |

For D use the fork with branches toward L+p, the cherry q,t, and M+N after dropping z. A tag puts z on its arm's branch. For J this follows from avoidance of the p,q,t subtree, and for tagged R from avoidance of the p to N path of Y. For the same reason Rₓ puts z on the q,t branch. In Z the state X contains q,t and at least one arm label, hence occupies the fork. Thus z has to be on the p branch.

For E project onto the path q–t. A tag puts z at the projection of the corresponding arm contact, by avoidance of that path. These projections are different for the three arms. Indeed the contacts in M project along the q branch, those in L along the t branch, and those in N at a point between them. Tags in L or M therefore cannot occur with a requirement that p,z be paired against q,t. In the first E order a tag in N forces z onto the N side of the attachment of p along the path from q to N. This follows from avoidance of the p,q,t subtree for J, and of the path from p to the N contact of Y for R. Thus any Rₓ is excluded, since its X would meet its Y. A Z whose X meets N is also excluded, since its pair p,z must avoid the path from q to N. In the second E order the projection of p differs from that of N, so no Z can occur with a tag in N. Finally Rₓ with a Z whose X meets N requires the first E order. Then p,z must be together in a branch off the path from q to N. The Rₓ block X reaching z would have to meet its Y reaching from p into N. This proves the table.

#### Assembly in order E

If there is no pair excluding E in the table, the following assembly gives a full display. Use a center with three branches

    L beside t,       M beside q,       N beside p.

As before, attach each arm using a proper taxon display with the indicated leaf as exterior marker, with the one exception below for N. This gives the i edge isolating L+t. In T the three blocks are L+p, M+q and N as required.

If there is a tag, all tags agree. Include z in that arm. A tag L or M excludes Z and Rᵧ, so the R columns are tagged there or join z to q,t. A tag N excludes Rₓ and forces X in every Z to miss N. In each case the only state needing an extension out of an arm contains the marker used for that arm. In R, the paths of q,t and p,N are disjoint, allowing the required extensions of X and Y respectively. Any Z has its p,z pair confined to the N branch and the other required extensions on the opposite side.

If there are no tags and Rₓ occurs, place z on the open edge between the fork of q,t and the fork of p,N. Again X in any Z misses N. This allows z to join either q,t or p,N without intersecting the other of these two paths. Every J includes z in the state containing p,q,t. These observations verify the assembly in this case.

Finally with no tags or Rₓ, make p,z a cherry on the p branch. If some Z has X meeting N, use t as the exterior marker in the display grafted for N. This records the extensions of Z through X, as well as those of J. No R then has W in N. Indeed that would put both singleton arms L,M in its gaps. The third block of the indicated Z would be in N, since neither singleton can accommodate a whole block. Thus X of Z meets L,M and N. In the T,Z incidence graph this gives all three contacts of X, the contact of p,z with L+p and the contact of the third block with N. This connected tree with a degree-two vertex is impossible by [the connected-pair restriction](#connected-ternary-pairs-at-sixteen-labels), which applies also to T as t is private. Therefore in every R all active N labels are in Y. That block can extend freely into N even with marker t. If no Z has X meeting N the usual marker p works. In all cases the only Z state other than X that might use the central tree is the pair p,z, which stays in its cherry. This proves the assembly.

#### Reducing the pairs that exclude E

Some pair therefore excludes E. Both its members must be the two E omissions. In particular any pair excluding E has to consist of those same two columns. A pair excluding D cannot share even one member with it, since at least four different omissions occur in the union.

These rules leave just the following possibilities. Every other ordinary column is an untagged J.

1. Z and a tag L.
2. Rᵧ and a tag L or M.
3. A tag M and a tag N.

Indeed a pair excluding both orders is already impossible. Any further Z or Rᵧ would pair with an indicated tag L or M to exclude E. An additional tag would either conflict with a different tag or with the indicated Z or Rᵧ. Any Rₓ would conflict with an indicated tag in D. This proves the list.

#### Assembly in order D

For any specified third ordinary column there is a D display retaining it and the two indicated columns, by the four omissions in the union. Use a center with branches toward L+p, the cherry q,t, and M+N. The first branch separates the block L+p of T, the last gives the i cut, and in this last branch T requires the exterior marker with M against N. When grafting an individual arm whose only extending states are from untagged J columns, any of p,q,t,z outside the arm can serve as its marker. An arm wholly active in just one block of a further column needs no marker constraint for that column.

In case 2 include z in the tagged arm, and attach each arm individually using p as its exterior marker. On the first branch L attaches beside p. On the last branch M and N attach separately to the two arms of a fork. This gives the required T constraint. In the indicated Rᵧ, the state Y containing p,z can span the tree, with X confined to the cherry and W to a single arm. If the tagged column is R its Y likewise spans freely against its pure W and its cherry. For a tagged J the only extending state contains p. Thus all required extensions use the chosen markers.

In case 1 the tag must be in R, by the earlier proof for J and Z alone. Include z on the first branch L+p. In its marking let r represent the exterior. In the tagged R, the pair p,r is together against z with its contacts in L. In Z, the pair p,z is together against r with its contacts in L. All other ordinary columns join p,r,z. Pure states in L must therefore avoid their median. Any L label in W of R must lie on the z branch, and any L label in X of Z on the r branch. These sets are disjoint by the available D display. The first covers L except at most one gap, since all of M is in the R gaps. Thus if the second set is nonempty it consists of the one remaining label. No pure state of L can connect it to the first set, since its column can be retained with both indicated columns in D.

If X of Z meets L, put its sole L contact on the r branch and all other L labels on the z branch. Otherwise put all of L together on the z branch. This keeps an unconstrained R gap with the rest of L even when an untagged J state joins them. For each attachment use a proper taxon display with t as marker for the untagged J states. Neither of the two indicated columns requires an internal separation in an attachment. This gives the first branch. Outside it, Z has only X needing extension into M,N, and its other block lies in a single arm. The tagged R has M entirely in its gaps and every active N label in Y. Thus separate attachments for M,N, each using q as marker, give the desired display.

In case 3 exactly one of the tagged columns is R. They cannot both be J by the earlier proof for J and Z alone, and two such R would both have every L label as a gap. Use a D display retaining both. Both tags put z on the M+N branch. Mark that branch with r for the exterior and project its labels onto the path from r to z, in that order. Each untagged J has r,z together, so any of its pure states must project to one point. For all other attachments, L beside p uses marker p as usual, since the tagged R misses all L labels and the tagged J uses p for its extensions.

If R has the tag N, then M is a singleton b. The active N labels in R are all of N as L,M use both gaps. Partition N as N₁,N₂ in Y,W respectively. The paths from r to N₁ and from z to N₂ are disjoint, so all N₁ projections precede all N₂ projections. The T requirement that r,b avoid N puts b before every N projection. Thus the tagged J, having z with b, cannot have any N contact in its state on r. Its third block in N cannot meet both N₁,N₂ either, since it avoids the path from b to z. Nor can any untagged J have a pure state joining N₁ to N₂, by retaining it with these two columns in D. Consequently we can build this marked branch on a path from r to z with separate branches carrying b, N₁ and N₂ in that order.

If R has the tag M, write N′ and M′ for its active N and M labels, both nonempty. Now all N′ projections precede all M′ projections. Since the path from r to M′ avoids the N hull by T, all of N must project to a single point, before every M′ label. In fact the N hull contains an N′ label in a branch off the path from r to M′, so cannot leave that branch. In the tagged J the z block reaches N, so the block on r has no N contact and any M contact in it lies strictly before the N projection. Such an M contact is necessarily the only gap of R outside L. No untagged J can join it in a pure state to any other M label, again by retaining that column in D. Build the marked branch on a path from r to z, putting this M contact first if it exists, then N, then the whole remaining set of M.

In both constructions attach each indicated set using a proper taxon display with z as marker. The untagged J states extending out of these sets all contain z. In the second construction, if the tagged J splits N, its only extension there uses z as well. The remaining indicated constraints have at most one block meeting each attached set and their required path orders were just enforced. This gives all marked displays, hence the desired contradiction.

#### The last case with at least two omissions of each order

Now suppose D and E each have at least two members but some ordinary U separates q,t. Then D has exactly two members U,V. In the D display omitting V the column U has a pair q,z or t,z which is a cherry there. Column V is the unique ordinary separator of that pair. Every other ordinary column groups all three q,t,z. Indeed in the D display omitting U either V has the other pair with z as a cherry, or it groups q,t. In the latter case any retained column separating q,t would force one of those two cherries, so all retained columns group q,t. The four columns besides U,V are thus untagged J or Rₓ. Some E display retains U,V together.

If U has the pair q,z then it groups p,t. Otherwise p and t would need arm contacts. Contacts on distinct arms contradict the common quartet list. Contacts on just one arm would put all other arms in its gaps. That arm must be N, impossible since N is terminal in E while p,t are exterior. If U has t,z then either it groups p,q or its other blocks are p with L and q with M, with N wholly gaps. Indeed these are the only distinct-arm contacts possible, and the same one-arm argument applies.

If U and V both separate q,t, take U to have the pair q,z. Then V has t,z. The two pairs cannot be opposed to p,t and p,q respectively by the incompatible quartets. Hence V must have p with L and q with M. In E, the split isolating L+t ignoring z requires z outside L+t in U, since p,t cross it. The same split requires z inside in V, since p with L crosses. This is impossible.

Thus V groups q,t and separates z from them. Neither Z nor Rᵧ is possible in V, since pairing p,z against q,t contradicts either of the other two pairings. If U has t,z as a pair and separates p,q, that pair again requires z inside L+t in E, also excluding these forms. Thus V has a tag. No Rₓ remains among the four other columns since it would preclude a D display retaining V. They are all untagged J.

If U pairs q,z against p,t then V has tag M. Indeed z has to project onto the path q–t strictly nearer q than p does. If U pairs t,z against p,q then V has tag L, except that a J tag N is possible in the second E order. If U has the pair t,z and separates p,q, the position inside L+t requires tag L. These comparisons all follow by projection onto the q–t path as in the table.

For tag M in the first case V cannot be J. Otherwise the graph of states avoiding t stays disconnected, with L+p separate from M+N+q+z. Similarly for tag L when U has t,z, the graph of states avoiding q would leave M+N separate from L+p+t+z if V were J. These assertions use that the remaining block of U besides a pairing lies in a single arm by the common quartet test. Thus in the indicated cases V is a tagged R with blocks q,t together, p with all active N, and z with the contacts of its tag.

If U has the pair t,z and separates p,q, that pair meets the first and third V blocks. Its block on p meets the second and third, since N uses both U gaps. Its block on q meets the first. This is a forbidden five-edge tree with degree-two vertices.

In the remaining pairing cases the labels p,q,t,z give four incidences through the two paired U blocks, one of which has degree two from its exact pair. There can be no further edge. The remaining U block lies entirely in V gaps, so it consists of both of them. For tag M those gaps must be L, and the U block on p,t cannot meet M since this gives a fifth edge. Thus M is entirely U gaps. For tag L the V gaps are M and L is entirely U gaps. Assemble the first E order with z in the tagged arm, grafting L beside t, M beside q and N beside p, with the same markers. In tag M the pair q,z stays within its attachment and the other pair p,t can extend to N. In tag L the same holds with the pair t,z local and p,q extending to N. All other constraints are the ones already verified in the E assembly.

Finally suppose V is J tagged N and U pairs t,z against p,q. In the second E order the U block of p,q cannot meet L or N. Such an extension would hit the path from t to z, since z is on the N branch by V. Thus the other U block besides the pair t,z and the block on p,q lies in just one of L,N, and the other of L,N is wholly gaps. Build a tree with the attachments in order

    M with q   —   p   —   L with t   —   N with z.

Use q for the marker of M and t for each of L and N+z. The T block L+p connects from the third attachment to p without meeting M+q or N. The U block p,q can extend freely to M and stays disjoint from t,z. If the remaining U block lies in N, its separation from t,z is recorded by the last marker. All J extensions use the prescribed markers. The i cut is the attachment edge of L+t. This last assembly is again a contradiction. Thus at least one of D,E is a singleton.

#### Three or more E omissions

The E assembly actually works whenever E has at least three members and every ordinary column groups q,t. It needs no D test. To see this, in an E display every block avoiding the q,t block projects to a single point on the q–t path. Contacts in distinct arms have distinct projections. Thus J and Z have the forms already given. If the p block has arm contacts they are in N, and the order is the first E order. Here R can have some M labels in X in addition to the contacts given before. No L label can occur in X. Otherwise X meets L+p and M+q, while Y meets L+p and N, and W gives another edge, a connected tree with a degree-two vertex. No N label can occur in X either, since a path from q to N would meet Y. The possibility of p,z and q,t both being exact pairs is still included in Rᵧ.

The E exclusions in the table above continue to hold with these extra M contacts. None of these pairs can occur, since any two columns can be retained in E. In the assembly the extra M contacts of X use marker q and change nothing. The only other point to check is the choice of marker in N when some Z has X reaching N. We only need that no R then has W in N. Such an R would have all of L as gaps. Thus the Z in question has every L label active. If its third block lies in N then its X meets L as well as N, giving the same forbidden T,Z incidence tree used in the E assembly. If its third block is outside N it imposes no internal constraint in N, since only X meets N there. Accordingly we need to use marker t in N only if some Z has both X and its third block meeting N. This proves the claim.

Next suppose E has at least three members and all ordinary columns have the common quartet restrictions of D and E. This includes the case when, in the sole D omission d, some retained ordinary column separates q,t. Indeed in that case the forced cherry containing z can be restored in d after deleting z from the full table. Since d denies q on side 1, this deletion itself has the D order ignoring z. It includes the omitted d column as well, giving the common quartet restrictions there.

As just proved some ordinary U separates q,t. It has an exact pair q,z or t,z and the other blocks described in the preceding two-omission argument. No two separating columns can use different pairs, by the same E test on those two columns. There must be a column of form J or R with a tag, since otherwise z and the member paired with it could be copied, or a column would have p,z paired against q,t. The latter pairing is incompatible in E with U as before. Thus all nonsplitting columns are untagged J, Rₓ, or carry a tag. All tags agree, since every two columns can be retained in E.

If U has the pair t,z with p,q separate, its remaining blocks are p with L and q with M. The tag must be L. No tagged R is possible by the previous five-edge count. A J tag L requires z with a label of L against p,t. This conflicts with the pairing of p with that label against t,z, impossible.

Hence all U are genuine pairings of the same kind. With q,z paired the tag is M. Use the E construction, grafting L beside t as before, and N beside p. Attach the entire group M+q+z by the marker t. In such a U the pair q,z is local and any extending state contains p,t. In a tagged J or R and in an Rₓ the only extension needed on M+q+z uses the marker t. All extensions on the other two arms use their specified markers. With t,z paired and tag L use the same construction with L+t+z attached by marker q, M beside q and N beside p. If instead t,z are paired and the tag is N then only the second E order works with those two columns retained. Here a D display retaining an Rₓ and that tag is impossible, and so is an E display retaining an Rₓ, such a U and the tag. If an Rₓ existed it or the tag would be d. Since d denies side 1 to q, d is never an E omission. Thus some E display retains all three, impossible. The final assembly of the two-omission argument now works without change. For each U the same projection puts its p,q block outside L and N, and the marker t in the N+z attachment works for all tagged J since their extending states contain p,q,t.

#### One D omission and at least three E omissions

Write d for the sole D omission. We are left with the case where every other ordinary column groups q,t, so has the original form J, Z or R by the common quartet test. Call these five columns the retained five. The omission d denies q on side 1, so d is never an E omission. Every pair from the five can be retained in E as well as D. Thus none of the exclusions in the table can occur among them.

The retained five cannot all put z with the same member of p,q,t. Otherwise delete z and restore it beside that member in the omission of d. This works because i and T have a gap at z. It gives the D order on deletion of z in the full family, including d. Then every ordinary column has the common quartet restrictions and the preceding argument applies.

If there is no tag, both Rₓ and Rᵧ must occur. Otherwise z would always be with q or always with p, since Rₓ and Z cannot coexist. These two R columns use different arms for W, namely L and M. Indeed each misses one of these entire arms, and neither can miss both by privacy. No further R can occur.

If there is a tag, all tags agree and there is no Z or Rₓ. Moreover an R must still occur. Otherwise there are just J columns. A tag L puts z in the L+p branch in the D display, and a tag M or N puts z in the M+N branch. Take the i edge giving the corresponding value to z. Changing just q to 1 is allowed in this omission. Indeed each J then has only its p,q,t state crossing, and T is local. The private move would give q on side 1. Thus for tag L or M there is exactly one R, tagged there, by the table and privacy of the opposite arm. For tag N the R columns may also include Rᵧ. In every case there are at most two R columns.

Choose an E display retaining these R columns and one column giving the tag if there is one. This is possible as follows. If some R has a nonempty N contact in Y, at least four omissions belong to E. Indeed each of the other five joint omissions besides d admits q on side 1, and at least four retain that R. In any display with q on side 1 its X crosses the i cut. Thus p must be on side 1. An edge with p on side 0 would also have q on side 0. As in the union count, the two distinct switching points would give a mixed edge, forbidden by T in one direction and R in the other. These four omissions belong to E. If the only R has Y equal to p,z then both L,M are singleton gaps of R and we need retain just this column and a J tagged N.

Each chosen E display has the first order. A nonempty Y anchor on N gives this directly, and otherwise the pair p,z against q,t and the tag N give it. With a tag, z lies in the corresponding one of the three branches

    L+t,        M+q,        N+p.

Without a tag z lies along the stem between the q,t fork and the fork of p,N. In fact Rₓ requires z before the latter fork and Rᵧ after the former. For the tagged case these positions follow from the projection tests in the table. Use this tree of branches and the placement of z as a template, including the central part of the display of d.

Here are the details of reconstructing all five J or R columns on that template while preserving d. Call p,q,t the poles of their respective branches, adding z as a separate pole only in the untagged case. Every J contains all poles in one state. Its remaining blocks stay inside individual branches with the stated placement of z.

We use the following observation for d. At most one d state can extend out of a given branch in a displayed template. Whenever such a state joins different branches, at least one of its labels is a pole. In the three-branch tree a state joining branches uses the central fork. If it had no pole, two of the three poles would be joined in another state and would use the same fork. In the four-pole case the only remaining possibility is a state joining two branches while the other two poles are joined away from its path. But the poles in the two branches it joins would also have to be in the other two states, and joining either one to a pole outside its branch would already use that joining path. This is impossible.

Ordinarily rebuild a branch using a proper taxon display on its labels with one pole as marker. Use a pole in the extending state of d when one exists. If this is the pole inside the branch, attach the rest of the branch beside that pole, so the pole can be connected to the exterior. If the chosen marker is outside, graft the whole branch by the marker edge. The d connections in the center use the same routes as in the template, so they remain disjoint. The J extensions all use the chosen marker as required. This suffices for the N+p branch, including z if assigned there. In every R any separation inside that branch is entirely local. In the untagged case an Rᵧ extends Y from p,N to z, but then Y contains all active N labels.

For a branch L+t or M+q the ordinary construction also suffices unless some R has W in this arm. In fact if no W occurs there, every R has the arm in its gaps, and the placement of the pole is the only concern. If z is assigned to such an arm, the R bearing that tag has W there, so this exception is handled next.

#### The branch with a W constraint

Suppose an R has W on the arm under consideration. It is unique by privacy. Its X joins the pole of this branch to the exterior, while W contains the remaining branch labels except possibly one label h. This includes z if assigned here. The reason is that at least one R gap is used by the opposite arm. Project the remaining labels to the path from the pole to the branch exit. The W labels have a single projection in any template retaining R. A J block avoiding the poles also projects to a single point.

If any such J block joins h to W, choose the template retaining that J too. This forces the same projection for all remaining labels. To justify the extra choice, for a tag L or M there is just one R and it gives the tag. In the untagged case there are two R columns. For tag N and two R columns there are at least five E omissions since each of the five joint omissions besides d retains one R with a nonempty Y anchor on N. Thus in every case with a W constraint here we can keep the required R columns, one tag witness if necessary, and one extra J. For distinct W constraints one may use separate templates on the two branches, since their central skeleton is fixed and the state of d crossing each fixed branch is fixed as well.

Otherwise h can be kept at its own projection if the template puts it there. It then belongs to the pole state of every J. Indeed h is an R gap, hence active in J. A different block of J containing h would have another label on this branch and hence join h to W.

Keep a one-label projection as a single leaf. For each other projection keep the off-path branch carrying its labels and rebuild it by a proper restriction. Its extending d state, if any, contains a pole or the separately placed h outside this piece. This follows from the pole observation when it reaches a different main branch, and otherwise from the fact that the only other labels here are the pole and possibly h. Use that pole or h as exterior marker, or any pole if d has no extension. The J requirements for this piece are then all recorded. Indeed the only J states reaching outside it contain the poles, because the pure blocks stay in the piece or miss it. The R requirement holds since W stays at one point away from the path of X. This constructs the prescribed branch while preserving d.

All R conditions now hold. Their X states link the L and M poles and their Y states use the N branch, with the untagged z on the intervening stem if needed. The binary uses L+t with z if attached there, and T uses L+p against M+q and N as before. The resulting full display is a contradiction. Thus E cannot have at least three members.

#### The remaining singleton

If E is a singleton then D has at least three members by the union bound. Thus every ordinary ternary groups q,t. Choose either of the at least two omissions denying q on side 0. At any admitted word, moving q from 1 to 0 cannot cause a double crossing in an ordinary ternary. Its q block already crosses because it contains t. In particular the omission cannot be that of T, since the private-neighbor move would then give q on side 0. The same move works with T retained if p has value 0, since then only the block M+q can cross in T at the new word. Thus the omission requires p on side 1 as well. Both omissions therefore belong to E, a contradiction.

This proves that T must group p,q.

### Two active links from i to T

Write L for the T block containing p,q. Suppose that both A and B meet L and each meets one other T block, F and G respectively. We show this is impossible, despite the common gap z making the two-link argument for disjoint gaps inapplicable. Name the sides so t belongs to A. Write

    A = F + A′ + t,      B = G + B′,
    L = A′ + B′ + p + q,

where A′,B′ are nonempty. In each joint display the links A,B force F,G to be terminal parts of T, with L central. Indeed extend the T hulls to a connected partition. The two disjoint links must use different partition edges. Since t belongs to A, it cannot go to G, as the A link would then use both edges. The only possibilities at G are G and G+z.

#### G alone cannot be allowed

Suppose G is allowed. In any joint display exposing G+z, temporarily merge z into B in i. This works because the part G+z contains no A label and the B hull exits the part. Now expose G by adjacent gluing at z. In T no state crosses after removing z, and in every other column each state avoiding z must be local since the z state is active and both cuts are allowed on the retained columns. Thus the split isolating G is admitted in all six joint omissions.

We check how this split persists under taxon deletion. Except possibly for a sole member of A′ or B′, both links still exist, so the same two candidates at G apply. In a display exposing G+z after a deletion y, a problem in gluing can only arise if some ordinary U had the exact pair z,y, and another block V crosses G after deletion. In that case y is outside G by allowance of G in the original family. If the third U block misses G, z can be merged into V before gluing by the same argument as for B. The third block cannot cross G either. Thus the only additional exception requires a column

    U = {z,y} | V | D,      D contained in G,

where V reaches outside G on at least two labels. Indeed the exterior has size at least eight, and besides y,z only two U gaps can be missing there. This column bars G+z even after deleting any other exterior label apart from z. Consequently there is at most one additional exceptional label y, since each such label is exterior and needs a display of G+z.

Take the minimal incompatible restriction K after replacing i,T by the split as in [the split cost](#cost-of-a-full-split). Only the listed exceptions can be discarded, so K has at least thirteen labels. If the extra exception y is not discarded then the only losses are labels with ordinary gaps. Hence E(K)+e(K) is at most two, impossible by the gapless split bound there. If y is discarded, E(K)+e(K) is still at most three. Now U is vacuous on the marked exterior of G, having only V active on that side. Thus it is the marked G side that is incompatible, since every remaining column must be essential there. At least five exterior labels survive, each needing a distinct crossing witness with that label as its sole exterior contact. A binary witness would have at least four exterior gaps, so all five would have to be nonbinary, exceeding E(K). Thus G alone is blocked.

#### The exceptional joint omission

Let d block G. In at least five joint omissions G+z is exposed, so the terminal cut at F is either F or F+t. One of these two cuts is globally allowed, and every such omission can use the same allowed choice by adjacent gluing at the private t, preserving G+z. This assigns t to L or F respectively. Hence the remaining joint omission, necessarily d, cannot permit that assignment. In particular it must put z in the F part, since otherwise the same gluing at t works there as well. We therefore have in the omission d the terminal cuts G and F with z and with the opposite choice of t.

If the ordinary choice was F+t, then d exposes F+z. Temporarily merge z into A in i, since A exits that part and B misses it. The cuts F+z and F+t are both allowed on the retained columns with this merger, since A is the only i block that can cross. Exchange z and t by the private mixed move, keeping G pure. Indeed in the exterior marking the move merely renames the old local t and the exterior marker, both outside G. In this argument T can be replaced by the binary with F against L+G and gaps t,z, since G remains pure and the terminal pair of cuts suffices for T. The resulting assignment of t to F is impossible.

Thus the five ordinary joint omissions expose F and G+z, and d exposes F+t+z and G. Again in d merge z into A. Apply the two-gap tests of M §3 with pivot F against C = L+G, gaps t,z, and retained columns i and the five ordinary ternaries other than d. The T requirement is recovered by preserving G pure in the construction from d. Column i is joint on t,z with no separate link. In the five displays of F, used to exclude conflict on C, the merger in i need not hold. Nevertheless A contains t and the exterior marker, so B avoids the median of t,z and the marker, exactly as needed for the conflict test.

If two anchor types occur, each anchor column uses at least two states on F by the near F display in d. Thus a conflict on C costs at most four columns, excluded by the five admissions of F. Each anchor column now also uses at least two states on C. Merge on F and expand on C as in §3. The clade G survives the expansion, since G is in the pure clique B and the piece on its component is copied from the far C display with its exterior marker. Thus t joins L in d, a contradiction.

If only one type occurs and it comes from separators, the usual gluing at one of t,z gives F while preserving G. In fact each G label is in C, and restricting the C piece with the gluing label retains the edge isolating G. The same works if there is no anchor.

It remains that t,z are together in every retained ordinary column and there are links. Each such link column has the pair t,z alone and a second block meeting both F and C. Its third block must miss F. Indeed its non-z blocks are local at G since it permits both G and G+z. If any G label is active, this forces the third block into G. Otherwise both gaps are used on G. In a display with F and G+z retaining this column, t,z span the i cut, since z inside the G+z branch can be put with B and t belongs to A. To justify the placement of z here, the B hull runs from G through the exit of that branch and the A hull is outside. Thus the link meeting F misses B and the third block contains B′. It cannot meet F either, again by the crossing of t,z.

The far F display is now immediate. On the near F side in d discard the marker and z and use t as new marker. Every joint column without a link keeps the required marking, and a link column has just one active block on F so its far requirement is vacuous. The side C has no conflict since only the link type occurs. Expand as before, preserving G. This last contradiction excludes the two active links.

### A separate link with t on the side of the third block

Suppose a T block other than L meets A and B. Then p,q can have no active i contact in L, by the private bound. Thus L is exactly the pair p,q. Assume in this section that t lies on the same i side as the third T block. Name the blocks

    L = {p,q},      F = A + R,     G ⊂ B,      B = R + G + t,

where R is nonempty.

No joint omission can split p,q since F already crosses i. Let D consist of the joint omissions that do not admit p,q on side 1. By the private bound D is nonempty. In each of them p,q are a cherry after ignoring z. Their path lies on the A side, and it avoids the F hull which connects all A labels to the exit. Thus the original display has one of the three cherries pq,pz,qz.

Each cherry identifies a unique possible omission. All ordinary ternaries except the omitted one group its labels, but at least one separates them by copying. This includes p,q since T groups them. Three different omissions of this kind are impossible. The omitted column for any one would group the other two pairs and thus all three labels. Hence

    1 ≤ |D| ≤ 2.

Call an omission of D a pq omission if every retained ordinary column groups p,q. In any other member d of D name the cherry pz, by interchanging p,q as necessary. Here 000 is displayed. Every retained ordinary separator of p,q has the exact pair p,z by the projected cherry pq. All remaining ordinary columns group the triple. We call this a pz omission. If |D| = 2, the ordinary columns other than its two indices all group the triple, and each of the two indices groups one pair and separates the third label from it.

#### Converting a pz omission

Every ordinary column grouping the triple permits both 000 and 111. Indeed a separate crossing of A,B would force the triple to be alone by the private bound. In the pz omission it also has the usual joint or J form of M §11. A retained separator with the exact pair p,z has q reaching A or B or both, with its third block pure. A separate crossing would again contradict the private bound at q.

In the marked B display from 000, expand the exterior marker into a pendant tree, with the new exterior marker r nearest the old B tree, then q, then the cherry p,z. This gives the near B table for 111. Indeed q may join r or extend into B, and the pair p,z stays separate. In a J column the link uses r and the triple stays together below it. A joint column without a separate link works as usual. In T the pair p,q stays together below r and F reaches r. Thus only the far A display for 111 remains to convert the omission.

If omitting T admits 111, its far A display works directly. The T column there is vacuous, so this would contradict d belonging to D.

A second sufficient condition is that all retained separators have q anchored only on B. In particular this condition holds if 110 is globally allowed, since the pair p,z crosses 110. Each separator misses some B label in the q block. Otherwise its third block is in A and the incidence tree with T has five edges. The pair p,z meets L, the q block meets L,F,G, and the third block meets F. This is connected with degree two at L, impossible. If the third block is in A there must therefore be a gap on B. If it is in B, A consists of two singleton gaps. Either way at most two pure states cover A. In the near A display such a separator joins q to the marker r, giving the quartet pz against qr. Merge the markers at the fork of q,r as in §11. A link of an ordinary J can extend from r to this fork because there are at most two A projection points on the r arm, by the two pure states of a fixed separator. Joint columns already use the fork whenever needed. Separators themselves have no A anchor and T is vacuous in the far table. This also converts d.

#### If 111 is blocked

At least four joint omissions admit p,q on side 1, so at least three admit 110, which must be globally allowed. Thus there is no pz omission by the conversion. There is only one member d of D, a pq omission, and at least four joint omissions admit
110. The omitted d is the unique ordinary separator of p,q.

Now omission of T must deny side 1 to each of p,q by the private bound. It admits only 000, since 001 would be globally allowed as well, opposite 110. Here and below any word grouping p,q is permitted by T, so admitting one in the omission of T makes it globally allowed.

Apply the two-gap test with sides A+z and B to the ordinary columns. There is a separator d. With only its type, gluing converts 000 to 110. Otherwise each anchor column uses at least two states on A+z by the near display in the omission of T. Any B conflict costs at most four columns including d. The four or more admissions of 110 all retain d, excluding this conflict. Thus median merge and expansion give 110 in the omission of T, again impossible.

#### If 111 is allowed

Every admission of 110 converts to 111. With T present merge z into F on the A side first, since L,G are on the B side. The same cut at 111 is still permitted by this merger. Hence at least six minus |D| joint omissions admit 111.

Omission of T cannot admit 111. For a singleton D this follows by the private bound. If |D| = 2 one omission is a pz omission, so use the first conversion above. We claim the omission of T must admit 000 or 001. For a singleton D it denies side 1 to each of p,q. Otherwise any mixed word with z on side 1 converts to 111. A mixed word with z on side 0 converts to 000 if that cut is allowed. The only possible blocker of 000 is then one of the two D indices, since all others group the triple. A column with exact pair p,z or q,z and the remaining label with a pure third block cannot block 000. If a column with p,q together and z separate blocks 000, a state other than the p,q state must meet both sides at that word. This state still crosses when p or q alone is moved to B, and the p,q state then crosses as well. Thus both mixed words with z on side 0 are blocked, proving the claim.

For 001 use the two-gap conversion with sides A and B+z as in the preceding case. There are at least four admissions of
111. When there are only four we have |D| = 2, so any fixed separator belongs to D and is retained in all four admissions. Thus the same compression and conversion work.

For 000 use the three-gap test of M §11 on the six ordinary columns. Both alignments are allowed. The ordinary signatures of p,q,z are pairwise distinct, so there are at least two single identities. All singles reaching B have one identity by the near A quartet in the omission of T. Those reaching A also have one identity since any two are retained in some 111 display. Thus both types occur and have different identities. With no J, gluing works. Otherwise the five-admission test of §11 gives the conversion. Again four admissions suffice when |D| = 2, since its conflict compression on B costs at most four columns including a specified single reaching A, which belongs to D. This proves the exclusion when t lies on the side of G.

### When one side is contained in L

Assume T groups p,q in L and has its other blocks F,G on side B. Then t belongs to B. Otherwise it can join L in every joint omission, since L meets the A side and no other T block does. Thus we have

    L = A + p + q + R,     B = F + G + R + t,

where R may be empty. In particular |B| ≥ 5.

#### The allowed words

In this case only 000 and 110 can be allowed. Here is the transfer of [Part J, the case with disjoint sides](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-common-form-with-disjoint-sides), using T in place of its second binary j.

* At z on side 0 merge z into L, adding no blockage at any word. Also p,q are separated in some ordinary column by copying.
* The argument excluding 001 from the cited section applies with the ordinary columns playing the role of its ternaries. In particular the auxiliary collapsed-pair exchange uses T with z merged into L. In the final two incidence tests where a common active B label is used, it exists by |B| ≥ 5 and the two gap pairs. The argument uses the other column only through L and the fact that all its other blocks are on side 1.
* The two-coordinate exception and the exclusion of 111 with 000 blocked use exactly the same moves. T is a joint column without a separate link in the tests moving z together with a private label. In a near B test without the merger its L already contains the private marker and the exterior marker. Both pure blocks F,G therefore avoid the median as required. A moved pair of p,q consists of private gaps throughout.
* For the exclusion with both 000 and 111 allowed, L uses p,q and the exterior marker on B. On A it either uses the same three or the marking of T is vacuous. These three occupy both quartet forks. Both pure T blocks avoid the forks, and the far expansion may temporarily put z into L. In a gluing with residual label z every retained ordinary column has z with p or q. Move z to the nearest point of the L hull. This shortens all such paths and permits merger into L in T. This replaces the bridge to the single other block in Part J. With a different gluing label use the private move unchanged. All anchor counts and conflict compressions there use T only as a column without anchors. Each counted pure clique can still be used as one link.

The three signatures needed in these arguments are those of p,q,z on the ordinary columns. They are pairwise distinct as already proved. In the incidence test with two ordinary columns, use [the connected-pair restriction](#connected-ternary-pairs-at-sixteen-labels) as above.

#### Both 000 and 110 cannot be allowed

Assume both are allowed. For this section a separator means an ordinary column separating p,q. With z fixed on side 0 use the two-gap test on A+z and B. Every separator has one of p,q anchored to A+z and the other to B. In particular each blocks 001. The latter anchor crosses, and the state of z crosses too, either with the first private gap or with a label of A. Thus an admission of 001 must omit the unique separator.

Call an omission exceptional if it does not admit either 000 or 110. It cannot admit any word with z on side 0 by the private moves. We first show that every exceptional omission admits 001 or 111.

Suppose instead that it admits 011, up to swapping p,q. It must retain a blocker U of 111, since otherwise the private move gives 111. In U changing z to 0 removes the blockage by allowance of 110, and changing p to 0 does so by 011. Consequently these are sole side-1 contacts of two crossing states. Hence U has the form

    z + A₁,    p + A₂,    q + B_U,

with A₁,A₂ nonempty and B_U all active B labels. Indeed q cannot accompany either of the two sole contacts and a third crossing is impossible.

We claim that in the 011 display we can merge z into L in T when T is present. Mark the B side by r. The T state L contains q,r, while U joins z,r against q with B_U. At the median of z,q,r the whole set B_U lies in the q branch. Move z to the first point of the L hull toward q,r. This point is reached no later than that median. Every ordinary state containing z and any A label or p,q is preserved, as the move only shortens the requisite path.

In a remaining column V the z block contains just z and some B labels. It already crosses 000 and 110. Thus p,q must be together as an exact pair, since their blocks can reach neither A nor B. The third block cannot meet both A and B. If it misses B, it imposes no further condition on the marked B side. Otherwise both A labels are gaps of V and |A| = 2. In this case the third block stays off the q,r path by the pair p,q. The z block likewise stays off that path, in the z branch. The third block therefore contains B_U and is confined to the q branch. This does not obstruct the stated move toward L either.

We may now exchange p,z to give 110, since z is active after merger and T still permits 110. If T is absent use the exchange directly. This contradiction proves the claim about exceptional omissions.

An exceptional admission of 111 requires T and a column

    H = {p,q} | z + B₁ | B₂,      A = the two gaps of H.

Otherwise the move toward L works again on the B side. Here L contains p,q,r, and every z state reaching any of those markers permits the move. A z block with only B contacts again forces the exact pair p,q. Its remaining block misses B unless the column has the displayed form. Thus in the absence of H we could perform the neighboring move to 110 after merger. The same reasoning works without T by direct adjacent gluing.

We now finish by the two-gap test. First consider no exceptional omission, or just one whose index is itself a separator. In the latter case use this separator in both conflict compressions. In the former case use any separator. Two conflicts would have a joint witness of size at most six. An omission outside it admits one of the two required alignments, impossible. Thus one side is conflict-free. In the whole family there are at least two anchor types, since a single separator type with no link permits gluing by taxon minimality. On the conflict-free side every anchor column therefore has at least two states, hence at most three on the other side.

There is an omission admitting the opposite alignment and excluding the conflict-free one, with a separator retained. In fact the private bound gives at least two exclusions of the corresponding value of p. Without an exceptional omission one can avoid omitting a fixed separator, and in the one exception case that separator is retained throughout the ordinary admissions. Merge and expand in this omission as in §3, or use gluing with one remaining separator type. This is a contradiction.

In every outstanding case there is an exceptional admission of 111 omitting a nonseparator d. Indeed 001 can occur only in the omission of a unique separator. By H above, A has size two. The blocker d of 111 separates these two labels. Both crossings meet A. No other column separates them. To check the last statement, every other ordinary column except H sees both A labels. A splitting column has both A states reaching the exterior of A, hence blocks 111 too. T groups A.

Consequently every separator puts z in its A+z anchor. Otherwise a pure state would contain z and a proper nonempty subset of A, splitting A. Each separator therefore conflicts on A+z with H, whose link has anchor z of the exterior-marker type.

If there is also an exceptional omission admitting 001, it omits the unique separator e. At least one admission of 000 is required by the two exclusions of p on side 1. That admission can only omit H. It can be chosen to exclude 110, and all four remaining omissions admit 110. They retain e. If 111 is the only exceptional admission, at least two admissions of 000 excluding 110 are required. The conflict with H forces a unique separator e again, with these two admissions omitting H and e. The four remaining omissions admit 110 and retain e.

In either case use 000 omitting H. With e the only anchor type use gluing. Otherwise the near A+z display shows that each anchor uses at least two states there. A B conflict would cost at most four columns including e, excluded by the four admissions of 110 retaining e. Median merge and expansion convert the chosen omission to 110. This is the required contradiction. There is therefore exactly one allowed word in this case, either 000 or 110.

#### The sole word cannot be 110

Here at most two omissions admit z on side 1. Indeed any blocker U of 111 has a block consisting of z with a nonempty subset of A, by allowance of 110. A second block reaches A and one of B,p,q. If it reaches B this rules out z on side 1 whenever U remains. Otherwise it contains at least one private gap and the third block covers all active B labels. The second block must then put all its private gaps on side 0 and the third all its private gaps on side 1 when z is on side 1. This allows only one word in that layer, proving the bound.

Every admission with z on side 0 converts to 110 except possibly 000, which is blocked. Thus at least four omissions admit 110. The private bound requires an exceptional omission d admitting 000 but not 110. Otherwise the two indices denying p on side 1 and the two denying q there would have to use the same two omissions, both admitting 001. For the same reason among the exceptions other than d we need either an admission of 001 or admissions of 011 and 101 in different omissions.

Use the two-gap test on the columns other than i,d with sides A+z and B. There is a separator among the other exceptional indices. Indeed if 001 occurs as above, its omitted index is the unique ordinary separator of p,q by opposition to 110. Otherwise a blocker U of 111 permits one of 011 and 101 and must block the other, by the one-word bound just proved for U. Thus it is the omitted index for the latter and separates p,q. With only the one separator type glue directly. Otherwise each anchor has at least two states on A+z by the 000 display in d. A conflict on B thus costs at most four columns including the specified separator, which all four 110 admissions retain. This proves conflict-freeness and permits the conversion as before.

#### The sole word cannot be 000

Now exceptions are omissions not admitting 000. A mixed word with z on side 0 converts to 000, so the only possibilities are

    110,    011,    101,    111,    001.

Each is blocked and can occur at most once. There are at least four 000 admissions. Indeed the first four words cannot occur in four distinct omissions since a blocker of 111 also blocks a weight-two word. Suppose 001 occurs and three of the first four are admitted at distinct other indices.

* If 110 occurs, at least one further word is mixed with z on side 1, say 011. If 111 occurs as well, its blocker permits 110 and 011, so has the form z+A₁, p+A₂, q+B_U above. It blocks 001 too, impossible. If instead 101 occurs, its blocker permits both 110 and 001, hence groups p,q, so blocks 011 too.
* Without 110 all four words with z on side 1 occur in different omissions. The proof in [Part J](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#four-admissions-are-impossible) excludes this. Every blocker is ordinary, and the common active label needed on B exists since |B| ≥ 5.

An exception admitting 001 denies neither private gap side
0. Thus if it occurs the other two exceptions must each deny both p,q side 0. They admit only 110 and 111 respectively. For the omission d admitting 110 apply the two-gap test with z fixed on side 0. Every ordinary separator of p,q must be d or the index e admitting 001, by the opposite-word rule. If e separates, the 000 conflict compression includes e, reducing the available four slots to three admission indices. Indeed any two types on the retained columns imply at least two states on B for every anchor by the near B display in d. The usual conversion follows, also with a single separator type by gluing. Thus d is the unique separator. There must be a link outside d, again by gluing.

Consider now the case without 001 in an exception. For every exception d admitting a weight-two word, d must be the unique ordinary separator of the two flipped gaps. Here is the verification of M §8 with z shared. With z fixed, the argument is unchanged. If q,z move, with p fixed on A, the retained T column acts as a joint column of the two-gap test with no link. In the near B display its L contains q and the marker, so both pure blocks avoid the median. A merge of the three markers therefore retains the B requirements in L. On A the T requirement is vacuous. This proves validity of the compression, merge and expansion for two anchor types. In particular when there are only four 000 admissions, use an anchor from another exception as in §8. The other two exceptions include another weight-two word. A nonanchor blocking one of the remaining exceptional words has to place the fixed gap with an A label in a separate state, so blocks both remaining weight-two words. The two other exceptional indices cannot both be such nonanchors.

If there is a single type coming from separators joining q to B and z to A+p, glue at q for 000. This private gluing also works when there are no anchors. If instead the sole type joins q to A+p and z to B, the neighbor 001 is permitted on these columns. Indeed the separators have no crossing at that cut and the joint columns have no separate link. The private move at q then admits 001 in this exception, excluded. The case with p,z moving is identical. Thus a link and no ordinary separator outside d are necessary. The distinctness of the ordinary signatures proves the uniqueness assertion.

No one exception can admit two weight-two words. Otherwise all retained ordinary columns group the triple, and none can have a separate link across A,B because the triple is split. This leaves no link in either two-gap test. Nor can three different exceptions have weight-two words, since the unique separators of two different pairs would both separate the remaining pair. If two such exceptions occur, every other ordinary column groups the triple and again has no separate link. Thus no further exception can admit 111. But at least one private gap is assigned 0 in one of the two weight-two words and cannot have two exclusions of 0. Consequently the only possibility again has two exceptions admitting only 110 and 111 respectively, by the two private counts.

We now have the same conclusion in both cases. Omission d admits only 110, d alone separates p,q, a link survives, and at least four omissions admit 000. This is impossible by the three-projection construction of M §§5–6,8. Indeed z stays on side 0 in both taxon deletions of p and q since restoring either beside the other works in the omission of d, where only 110 occurs. Thus the sides are exactly A+z and B for this application. Four admissions of the target suffice to retain the two distinguished columns and any third.

This excludes T having both F,G on one side.

### The sole-word argument in the other configurations

The last two subsections actually exclude a single allowed word for every T grouping p,q, with either naming of A,B. Here are the details needed to dispense with the extra shape assumptions in those two arguments.

If an ordinary blocker of 111 permits 110, the bound of at most one permitted word with z on side 1 still holds even when its third block has no B contact. In that case all B labels are gaps and the second block contains both private labels. A third block with one of them would also have to meet A and would give a second crossing at 110. In all cases T permits every word grouping p,q. For the two-gap test with z fixed, T need only be another column in which p,q are private in the sense of being active together outside i. It can have a link.

When the test moves q,z, with p fixed on A, the omission admitting 011 cannot retain T if a block other than L spans A,B. Otherwise the L marking on near B contains q and the exterior marker, as used above. For expansion on A+p treat L as a joint state for q,z and drop z afterwards. Its far marking already includes p and the marker, so all necessary connections are retained. The claim that the T requirement was vacuous is needed only in the earlier special configuration. In the gluing at q, the states in T avoiding q are local. In the alternative private move to 001, T still permits that word. With two weight-two exceptions the argument ruling out a separate link in a retained column uses T only if it permits a word splitting p,q. If a weight-two exception omits T, it cannot have omitted the unique ordinary separator of the moving labels, which is required by the same movement test. This covers the case of a separate link as well.

Here is a substitute for the four-admission count when B may be small. We need it only when 000 alone is allowed and 001,011,101,111 occur in four different exceptional omissions. The corresponding blockers are unique. They are ordinary, since T treats 011 and 101 alike and permits the other two. The blockers U of 111 and V of 001 have forms

    U = p+A₁ | q+A₂ | z+B_U,
    V = {q,z} | p+B_p | D

up to renaming, with the displayed anchors nonempty and D pure. This follows as in [Part J](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#four-admissions-are-impossible) by flipping either private label and using allowance of 000. In an admission of 011 the two B anchors B_U,B_p are disjoint by the opposing quartets on q,z, the marker and any common label.

Apply the two-gap test moving q,z in this last omission, with sides A+p and B. Here U supplies the anchor A₂ of type q on A+p, and V supplies the anchor consisting of p of the exterior-marker type. The pure cliques of U,V alone cover A+p in at most two components including isolated labels. Indeed V gives at most two components on A. If D is on A, at least one V gap is on B by the nonempty set B_U. If D is on B, all of A consists of the two gaps. In both cases the pure clique p+A₁ of U attaches p to one of these components. Consequently a conflict is witnessed by U,V and at most one further column. If their anchors do not already conflict, they occupy the two different components. A conflict must either join those components or present an inconsistent anchor on one of them.

There are at least three admissions of 000, since the only other exceptional possibility 110 cannot occur in a fifth exception by the blocker of 111. All those admissions retain U,V, excluding such a conflict. Median merge on B and expansion on A+p now give 000 in the exceptional omission admitting 011, a contradiction. Thus the required four admissions of 000 hold without the size assumption.

### The two neighboring aligned placements are insufficient

Suppose precisely 110 and 111 are allowed among the four words grouping p,q. This also treats 000 and 001 by reversing the sides. Every mixed admission converts to the alignment with the same z on side 1 for p,q. The private bound therefore forces two distinct omissions d,e admitting only 000 and only 001 respectively. All other omissions admit 110 or 111. Here d,e are ordinary since T permits all four alignments. In particular the omission of T admits 111, moving z alone if necessary.

By opposition of 110 to 001, e is the unique ordinary separator of p,q. Since it permits 000 and 110, write its anchors as p on A+z and q on B. It also permits 111, so z belongs with p. Otherwise its block has an A label, as does that of p, giving two crossings at 111.

Each ordinary column other than d,e permits all four alignments and groups p,q. If it separates z from p,q, then p,q must be alone. Otherwise each of those two blocks has an active i contact and independent choices of their sides can make both cross. Similarly no third block can cross A,B in this case. Moreover the z block cannot reach B. In the 000 display omitting d it would give the quartet pq against zr with the exterior marker r, opposite the quartet pz against qr from e. Therefore all these columns are either joint on the triple with no separate link, or have the exact pair p,q and z with an A anchor only.

Use the two-gap test with z on side 0, converting d from 000 to 110. The only separator is e and the only possible link comes from T. Without that link glue at the private label as usual. Suppose there is a link. Thus T has the exact pair p,q and one other block reaching A and B.

If the p,z block of e reaches A, all five remaining admissions of 110 or 111 can be used to exclude conflicts on B. In fact on B use the median of p,q and the exterior marker r in either case. The e anchor stays on the q branch against the pair p,r, and the T anchor stays on the r branch against p,q. All pure B cliques avoid the median, since every other ordinary column contains p,q together. The near display on A+z in d shows that each anchor column has at most three states on B. Thus a conflict costs at most four columns and cannot occur. The usual merge and expansion give 110.

Suppose next that e has the exact pair p,z and some ordinary column U other than d,e has the pair p,q with z anchored on A. In 111 displays retaining U, the quartet pq against zr makes the medians of p,q,r and p,q,z coincide. Therefore the e anchor stays on the q branch against p,z and the same argument works, retaining U. Indeed at least four of the five admission indices remain, and any conflict witness of size at most four includes e, which is outside these four indices.

Finally let e have the exact pair p,z and no such U occur. If the third T block is on A, then t is on B by the separate-link exclusion above and |A| is at least three. Thus the q block of e contains all active B labels, including t. The blocker d of 000 groups p,q and separates them from z. Their respective blocks both meet B and avoid A, by allowance of 001 and 110. In any 111 display retaining d,e,T the B contacts with z in d miss the q block of e by the two incompatible quartets at a common contact. They therefore miss t and meet the link of T. This link connects to r and avoids the path p,q. The z block of d also avoids that path. Together they force pq against zr. Thus all five 110 or 111 admissions again detect the B conflict upon retaining the witness, which includes T.

If the third T block is on B, all other ordinary columns in the omission d group the triple. We can directly give d the word 111. Take its far A display from the omission of T, where the missing T would be vacuous on this marking because only the link is present. For the near B display expand the marker of the 000 display in d into a pendant tree with r nearest B, then q, then the pair p,z. The link of T can reach r, its pair p,q is below r, and e joins q to its B anchor against p,z. Joint ordinary columns work as before. This finishes the neighboring pair case.

### A fixed value of z cannot give the only allowed alignments

Suppose precisely 000 and 110 are allowed. This covers the other value of z by reversing both sides. If T has no link separate from L, the earlier argument [with both words allowed](#both-000-and-110-cannot-be-allowed) still applies. To make explicit the mixed move, L in 011 contains q and the marker in the B display, regardless of its other active contacts. The blocker U has a nonempty B_U since its q block is nonsingleton. When the move of z to L is needed for 111, the same reasoning uses p,q and the exterior marker if L reaches A. Otherwise T is local and one can simply glue at z. No lower bound on either side is used beyond nonsingularity. The other blocks of T are pure and so T never separates p,q or supplies an anchor in the two-gap test.

Suppose T does have the separate link. Thus L is exactly the pair p,q. Write W for the crossing T block, and recall that the third T block is on the side opposite t. With z fixed on side 0, T is an anchor of exterior-marker type. It uses three states on A+z and two on B. There is at least one ordinary separator of p,q.

As before let an exception mean an omission admitting neither 000 nor 110. The omission of T is not exceptional. Indeed z is then private to i in the retained family, so from any word with z on side 1 a suitable private move or an exchange puts z on side 0. In detail 001 and 111 each move to an aligned neighbor, and 011 or 101 exchanges to 110. All other omissions forbid mixed words. Thus there are at most two exceptions, one admitting 111 and one admitting 001. An admission of 001 must omit the unique ordinary separator e.

#### One side is conflict-free

Suppose there are conflicts on both sides in the fixed-z two-gap test. Compress them using T on each side. The A+z witness costs at most four columns and the B witness at most three, with union of size at most six. If an exception admits 001, its index e lies in both witnesses, since they must include a separator. Thus an omission outside the union must be an exception d admitting 111.

If an ordinary column retained in this d display has a pure A+z state containing z with an A contact, it groups p,q. Indeed a separator not putting z with its A+z private gap would have two crossings at 111. Hence the indicated column forces the quartet pq against zr on the B side, where r marks A. The medians of p,q,r and p,q,z are the same. This display then precludes the B conflict on the retained columns. To see this, a separator, with q anchored on B for instance, has p,z together and its anchor on the q branch. A link with the pair p,q alone must contain z in that link, since otherwise the separate z block would cross 111 along with it. Its anchor is in the z branch. The T link is on the r branch, the same branch at this median. All pure B states avoid the median, by the pair in their own column, including p,q in T. This contradicts retention of the B witness.

Otherwise no pure A+z clique retained in d joins z to anything. Compress the retained conflict on A+z again, using T. Its W anchor and its one other non-z state there form two parts, besides the isolated z. If a further pure clique joins the two parts, a conflict in their union is witnessed by T, that clique and one anchor of a different type. If no clique joins them, a conflict in one part needs at most T and two anchors. A conflict at z costs at most two anchors as well. Thus we have a union of cost at most five with the B witness. There are at least two omissions outside this union, and an exceptional omission of e is still impossible since the union contains a separator. This is again a contradiction.

#### Converting the opposite admission

On a conflict-free side all anchors use at least two states, so the ordinary conversion by median merge and expansion works in an exclusive opposite admission retaining a separator. Here T is always available as a second type unless omitted itself, in which case a sole separator type also permits gluing. For either chosen side there is an exclusive opposite admission by the private count. Indeed at least two omissions deny the corresponding value of p and only one exception can do so.

If no such admission retains a separator, there is a unique separator s, and its omission is the only exclusive opposite admission. There can be no exception admitting 001 since that omission would have to be s. There must be an exception admitting 111 since otherwise at least two exclusive opposite admissions are required. Thus the conflict-free target is 000 and s admits 110. Both p and q must be denied side 0 in the omission of s by the same two private counts. It admits only 110, since the 111 admission is elsewhere and T blocks mixed words. There are at least five 000 admissions. The three-projection argument of §5–6 with z fixed on A applies once more. In particular both taxon deletions used there force the same choice by restoring the deleted private gap beside the other in the omission of s. This proves the fixed-z exclusion.

### Opposite alignments with no separate link in T

By the previous exclusions both 000 and 111 must now be allowed. The two intermediate words 001 and 110 cannot both be allowed. We first assume no block of T other than L crosses A,B. By the other exclusions, the two remaining T blocks F,G are on opposite sides, and L meets at most one side besides p,q.

For the rest of the seven-ternary argument use the classification of M §11 on the ordinary columns. A split of the triple has a single identity u with contacts in A or B or both. The pair is anchored on the other side or alone, and must be alone when u reaches both sides. There are at least two single identities by the pairwise distinct signatures. A J column has the bare triple and a separate link across A,B. All other columns grouping the triple have no separate link. A J blocks every word splitting the triple. In a 000 display two surviving singles reaching B must have the same identity, by the forced quartets. The reverse statement holds at 111.

#### The exact pair in L

Suppose L is the pair p,q. Name the side missing t as B, so G = B. Since T is local at either placement grouping p,q, two neighboring such words cannot both be allowed. Thus 000 and 111 alone are allowed. Every 001 converts to 000 and every 110 to 111 by adjacent gluing, with T local. A mixed word always converts to the alignment with the same z. In particular two omissions must deny 000 by the private bound.

In a joint omission denying 000, no edge can isolate B alone or B+z, since either would admit 000. In any 111 display ignore z. The A hull and the p,q path both avoid the B hull. If they belonged to the same off-hull branch, B would be exposed. Thus the p,q path lies in a branch with no other labels, making a cherry. As in the earlier cherry count there are at most two such joint omissions, each identified by a cherry pq,pz or qz on restoring z.

If omitting T denies 000, it admits 111. Then the ordinary singles reaching A have one identity. Those reaching B also have one, since at least four omissions admit 000. Thus both types occur with different identities. Apply gluing without J or the five-admission conversion of §11 to the ordinary columns in that omission. If there are only four 000 admissions, both ordinary exceptions from the cherry count occur. Every single belongs to one of those two indices, since all other ordinary columns group both cherries. The conflict compression including a prescribed single reaching B therefore still works. This proves that omitting T admits 000.

There must be two ordinary omissions denying 000, one of which has a retained separator of p,q. Say the cherry is pz. The argument of the earlier pz conversion, reversing the sides, now gives 000. Indeed every surviving ordinary column either groups the triple or has the exact pair p,z and the third block outside the q block pure. Take the far B display from the omission of T, where G alone would remain. In the A marking from 111 expand the marker to r nearest A, then q, then the pair p,z. The pair p,q of T is below r and its F stays in A. This gives the required contradiction.

#### L has a contact on A

Here L has a nonempty A part besides p,q. Then t lies on B. Otherwise G = B and in every joint display the A and L hulls meet and avoid B, exposing B or B+z and admitting p,q on side 0 in all six joint omissions. Thus the form is

    A = A′ + F,      L = A′ + p + q,      B = G + t.

In particular T is local at both 000 and 001 after removing z. Therefore 001 cannot be globally allowed and converts to 000 whenever admitted. At least two 000 admissions are needed. Indeed an omission denying p on side 1 must admit 000, as any mixed word with z on side 1 converts to 111. With a word 110 available globally or not, this argument remains valid.

We record a gluing used several times below. Suppose a displayed omission has no surviving ordinary J. Assume every remaining single reaching B is x and every remaining single reaching A is y, with x and y different. Either class can be absent. Write h for the residual label. Every state avoiding h lies on one side of A+y versus B+x. If h is z and T is present, first move z to its nearest point in L and merge it there. This works since every ordinary column has z with p or q. If h is private, the state L contains h already. Thus gluing at h gives both placements of h. In particular at least one of p,q can have value 1. Also 000 is admitted. Place h on side 0 and move x to 0, by a private move if x is private and by the 001 conversion otherwise.

#### A fork test on B

Call an omission which does not admit 000 a B exception. Suppose it admits 111 and retains T, an ordinary J, and a single Y with identity y reaching A. In the B marking let r denote the exterior. The quartet forced by Y has y,r against the remaining pair. Denote the fork of y,r by v. The B anchor of J stays in the r branch at v because the triple occupies v. The G block of T avoids v and the whole r arm since L contains p,q,r.

If one of the ordinary columns has a B anchor in a branch different from the r branch, with all its other B states pure and avoiding v, this is impossible. Indeed its anchor and that of J require B contacts in two different branches. Since all of G is in just one branch, one of the two anchors is the singleton t and the other excludes t. But t is active in both columns, so in the latter column it must join a pure B state, necessarily with a G label. That state could not avoid v. In using this argument J itself has only pure B states besides the B anchor, and those pure states avoid v.

In particular no single reaching only B with identity different from y can be present. Such a single is on the opposite-pair branch of v, since its complementary pair contains y and a member of the opposite pair. And if Y reaches only A then it cannot have an anchored pair in B by the same test.

In fact **Y cannot reach only A** even when its pair is bare. First the J anchor on B must contain t. Otherwise it contains a G label and the pure B state of J containing t has another G label. All G labels project to the same point of the r arm since they avoid that arm as a connected whole. To connect t from a different projection to its G companion would use that point, already used by the J connection to r. So t also projects there, exposing B alone and giving 000. This is impossible. Hence t belongs to the J anchor and lies in the r branch. Now Y has t with a G label in a pure B state avoiding the r arm because Y joins y,r. This again puts t and all G at one projection. In both arguments the projection is strictly within the r arm, so the off-arm branch indeed gives the whole set B.

#### An extra alignment at 110

Suppose 110 is allowed as well. There is no ordinary J. Every separator of p,q has a single reaching only B, since its opposite pair is split at 110. A single z reaching B can have no A anchor on its pair either. There is at least one private identity among the singles reaching B. If they all have the same identity x, the only other possible identity is z reaching A. This is the gluing above with y = z, which contradicts the private bound, or one can glue the two proper taxon restrictions directly to display the full family.

Otherwise exactly two columns have B-reaching singles, of different identities. Indeed at least two omissions admit 000, each leaving only one identity reaching B, and this forces precisely the two columns in question. There are exactly two 000 admissions, their omissions. Both must deny side 1 to both p and q by the private bound. Choose the one retaining a private single reaching B. Any other remaining identity is z reaching A and the same gluing works. This excludes 110.

#### Distinct identities and the final conversions

Now 000 and 111 alone are allowed. Suppose different identities reach A. Any B exception must admit 111 or 110. An admission of 111 retains only one identity reaching A by the quartet test. An admission of 110 likewise retains at most one, since only z can then reach A as a single. There are at least two B exceptions by the private bound. Thus exactly two ordinary columns supply the two A identities, and each B exception omits one of them. At least five omissions therefore admit 000, so all singles reaching B have the same identity, if any.

Choose a B exception leaving an A identity different from that B identity if present. Without a J the gluing gives
000. With a J, 110 is blocked so this exception admits 111. It retains T and the surviving A single reaches only A. This contradicts the fork test.

Suppose instead that different identities reach B. As before exactly two columns do so, and their omissions are the only 000 admissions. Both omissions must deny side 1 to both private gaps. At least four omissions admit 111 since 110 can occur only once. All singles reaching A have one identity if present. Choose a 000 admission retaining a B identity different from it. Without any ordinary J the gluing gives a contradiction. Hence a J exists.

In fact there is no single reaching A. Otherwise choose a 111 display retaining T, a J, a specified single reaching A, and the B single with a different identity. This is possible since at least four 111 admissions retain both B singles, so only three other indices need to be kept. Here all 111 admissions are B exceptions. The fork test gives the contradiction even if the single reaching A also reaches B.

Choose now a 000 omission leaving a private single x reaching B. It must retain a J by gluing. Every such J and the surviving single have proper B anchors. Indeed a 111 admission retaining that J and both B singles puts the single anchors on different branches of the median of p,q,z. A J anchor cannot touch both branches. Apply the near A merge of §11. The new marker must join A′ in the far A display for T. The merge takes place at the fork of x and r in the forced quartet. Since x is p or q, that fork lies on the path between p and q, already in the near hull of L. The A′ contacts can therefore reach the new marker while avoiding F.

For expansion of B there is just one single x. If its pair is bare, use the pendant expansion of §12 with r nearest B, then x, then that pair. The G block stays in B and the T state L occupies the required markers in the pendant part. If the pair is anchored, use the B conflict test with the median of p,q,r, since x is private. The anchor of x in B is on its own branch against the opposite private gap and r, and the J anchors are on the r branch. All pure states avoid the median, including G since L contains p,q,r. The surviving single has at least two A states by disjointness of its A anchor and that of a J in the 000 display. Thus a B conflict would cost at most four columns including this single, which the four 111 admissions all retain. This is impossible. Expansion works as in §11, including T because G stays in its component while L uses only the markers. We have converted the chosen exclusive 000 admission to 111, a contradiction.

It remains that only one identity x reaches B and only one identity y reaches A. They are different and both present by distinct signatures. In every B exception a J must survive by gluing, so 111 occurs. The fork test now says that every B exception omits T or all columns of type y. There are at least two exceptions. Thus there are exactly two, one omitting T, and at least five admissions of 000. In the omission of T the ordinary X,Y,J configuration of §11 converts 111 to 000 by the five-admission test, the final contradiction. This completes the no-separate-link case.

### Opposite alignments with a separate link in T

The last form, with the sides named anew, is

    A = H + t,     B = R + G,
    T = {p,q} | H + R | G,

where H,R are nonempty and G has at least two labels. Here every joint omission uses p,q on the same side. The far A marking from 111 has no constraint from T, since only H with its marker remains.

#### Singles reaching A have a uniform identity

In any 000 display retaining T take the median of p,q,z in the A marking. All H labels and the exterior marker r lie in one branch at this median, since they avoid the p,q path. All pure states of the ordinary columns stay in single branches since those columns group a pair of the triple. Every single reaching A has its A contacts in its own branch against the complementary pair. If two identities reach A, these different branches require one of the two contacts to be t alone. In the other column t is active, outside the single anchor, so it must be with another A label in a pure state. The complementary pair has no A contacts. This is impossible.

For 001 the same argument uses the median of p,q,r. A private single reaching A is anchored on its own branch against the other private gap joined to r. A z single reaching A is anchored on the r branch against p,q. The same two-branch count works. For 111 use the usual quartet rule, and 110 forbids a private single reaching A entirely. Since any two ordinary columns occur with i,T in some joint omission, all ordinary singles reaching A have at most one identity.

Here are two consequences used below.

* In a 000 display retaining T, a single x reaching B and a different single y reaching A, the exterior marker is in the x branch at the median of p,q,z. Thus all H labels are there too, and the y anchor is exactly t. All ordinary columns retained have t with y, since these are the only two labels on that branch. In particular no ordinary J can be retained. If y is z the omission is unique since some ordinary column separates t,z by copying.
* In a 000 display with a private single x reaching B and with its pair anchored on A, that A anchor is exactly t. Indeed the pair lies in the other private marker's branch against x,r at the median of p,q,r, while H stays in the r branch. This also shows t is away from H.

#### If 110 is also allowed

There is no J. Every private single reaches only B and at least one exists by separation of p,q. The only other possible single reaches A or B or both with identity z. An admission of 001 requires omission of a unique private single. The omission of T admits 111. To see this, any mixed admission converts to 000 or 111. The word 001 is blocked by any private single, and 110 converts to 111 without T. If the omission admits 000, all singles reaching B have one private identity. All other singles then have identity z and reach only A, so gluing at the unused private label gives 110 and again 111.

There are at least two joint omissions denying side 1 to both private gaps. In fact all joint assignments group the pair and 110 and 111 are both allowed, while omitting T admits 111. For each such denial choose 000 if available. If only 001 is possible, it omits the unique private single. Hence there is a joint denial admitting 000 and retaining a private single.

At most three joint omissions can admit 000 or 001. If two different identities reach B, at most two of the omissions can admit 000 by the forced quartets, and 001 costs at most one further omission. Otherwise let x be the private identity reaching B. There is also a single z reaching only A by distinct signatures. A 001 omission must omit all x columns. A 000 omission must omit all of one type, or else it is the unique omission identified by the t,z cherry above. This proves the count. At least three joint omissions therefore admit 110 or 111.

Choose the joint denial admitting 000 and retaining a private single, choosing it to retain a z single reaching only A as well if possible. All private singles it retains have the same identity x by the quartet test. If it retains a z single, each x has its pair anchored at t by the first consequence above. If it retains no z single, the surviving x columns either all have anchored pairs or all have bare pairs. Indeed if there were a choice with different B identities globally, the two different 000 admissions would force the surviving x to be unique. To justify the count when one denial instead admits only 001, that denial already requires x to be unique. With a single B identity globally the only way to lack a z single here is to omit the unique such column. The other joint denial then omits all x columns by the choice just made. This again makes x unique.

With bare pairs and no z singles, take the far A display from 111 omitting T. In the B marking from 000 append a pendant branch with r nearest B, then x, then the complementary pair. The T link reaches r and p,q stay below it. This gives 111 in the chosen denial.

Otherwise all x pairs are anchored at t. Convert 000 to 110 with z fixed. The only anchors in the two-gap test are T and the private singles. Each z single in this display reaches A only. Its p,q block is either the pair alone or has further contacts only in B, so the column supplies no anchor in this test. A B conflict costs at most three columns including T since T uses only two B states. All three joint 110 or 111 admissions can be used for this test. At 111 use the median of p,q,r, since each retained separator has its opposite pair with an A contact and hence joins the opposite private marker to r. The T link is in the r branch against p,q and all pure B states avoid the median. Thus no conflict is possible since each of the three admissions retains T. Merge and expand as in the two-gap test to obtain 110. This excludes the additional word 110.

#### If 001 is also allowed

Again there is no J. All private singles now reach only A and have the same identity, say p. There is at least one. Every other single therefore has identity z and reaches only B, and this second class exists as well. Gluing at q in the omission of T gives 001 and then 111 by the private move from the other glued cut 011.

Use the two-gap test with sides A and B+z. The separators are the p singles and T is a link. The only omissions that might admit neither 001 nor 111 are as follows.

* An omission admitting 110 must omit the unique separator e by opposition to 001.
* An omission admitting 000 but not 001 must omit the unique z single d. Indeed if any such column remains, z is joined to r against p,q in the near A display. Hence z can be merged into the H+R block of T, since the path to r avoids p,q and G is on B. This permits the neighboring move to 001.

An omission admitting neither target will be called exceptional. If both sides have conflicts, compress with T. It uses two states on A and three on B+z, so the union of the witnesses has size at most six. If e is exceptional it belongs to that union since it is the unique separator. Therefore the only omission outside the union must be an exceptional d.

There is then a shorter union, of size at most five. Indeed if some separator anchor on A meets H, this is a two-column conflict with T. Otherwise all separator anchors on A are exactly t. For an A conflict retained in d there must be a pure state joining t to H. Its column is joint on the triple, since it is neither a separator nor the omitted z single. Thus t is in the r branch at the median of p,q,r in the 000 display of d, by the pair p,q in this joint column. A separator with q,z anchored on B would instead place t on the p branch against q,r. Hence every separator has q,z alone, p with just t, and a third block containing all its active B labels. The third block is pure since the other two cuts are allowed. As |B| ≥ 3, every H label is a gap of this separator. Therefore there is a unique separator. In this case both conflict witnesses contain it as well as T, again giving union size at most five. An omission outside the shorter union apart from d now admits one of the two targets, a contradiction.

Use the usual conversion toward the conflict-free side in an exclusive admission of the other target retaining a separator. The private counts ensure such an admission excluding the required private value, except possibly when all such admissions omit the unique separator s. If e is exceptional, all nonexceptional admissions retain the separator. Without an exceptional d both denials of side 1 retain the possibility of conversion in at least one omission, and similarly in the other direction by avoiding s unless e is exceptional. Thus the outstanding case has d exceptional, no e exceptional and s the sole admission of 001 excluding 111, with 111 as the desired target.

In s only the link type from T remains. Thus the far B+z display from 001 expands to the near B+z display for 111 without conflict. The far A display is supplied by 111 in the omission of T, where the T requirement on this marking is vacuous. This closes the case.

#### Opposite words alone, with an ordinary J

Now only 000 and 111 are allowed globally. Suppose an ordinary J occurs.

The omission of T admits 111. Otherwise it admits 000 by the private moves. All singles reaching B then have one identity x. All those reaching A have one identity y by the uniformity above. Both are present and distinct. Use the X,Y,J configuration of §11 on the ordinary columns, where X reaches only B and Y only A. In the 000 display outside T the A anchors of Y and J are disjoint. Thus the compression on B in the five-admission test of §11 would give a witness costing at most four columns including a specified Y for any conflict. This witness includes a J. At least two ordinary indices are outside it. Their omissions retain T,Y and this J. Neither admits 111 by the conflict and its forcing Y quartet. Neither admits a split triple by J. Thus they both admit 000. By the t-branch observation above, each must omit all X. This is impossible. Thus B is conflict-free and §11 converts the 000 display omitting T to 111 as claimed.

Every joint omission retaining a J and a separator of p,q also admits 111. Indeed if it admits 000, take the median of p,q,r on A. All H labels are in the r branch. The J link also stays in this branch since the triple occupies the median. If t is outside the link, it is with an H label in a pure A state avoiding the median. Thus t likewise stays on the r branch. After ignoring z there is a cherry p,q. Since a separator survives, the actual cherry must be p,z or q,z. Say it is p,z. All surviving ordinary columns group p,z. In the separators these two are an exact pair, since otherwise p,q would not be a cherry on ignoring z. Use the far A display from 111 outside T together with the earlier pz conversion on B from 000. The pendant expansion has r nearest B, then q, then p,z. In T the H+R link reaches r and the pair p,q stays below it. This gives 111.

At least two joint omissions must deny side 1. Thus j is the unique ordinary J and s the unique separator of p,q for some two indices j,s. Their omissions are the two denials, and all four other joint omissions admit 111. Omission j retains every single, including the private single in s and a z single by copying. These are the only identities. They reach opposite sides only by A uniformity and a 00 admission in j. Indeed at 000 apply the B identity quartet test. At 001 the private single cannot reach B, so the z single reaches only B by A uniformity.

If the private single reaches A, j admits 001. Even from 000, the z single joins z,r against p,q, permitting merger of z into the T link and the neighboring move to 001, which is permitted since the z singles reach only B. Apply the two-gap conversion with z fixed on side 1. The separator s and the link T give both types. A conflict on B+z costs at most four columns using T, and the four joint 111 admissions retain T and s. Thus the conversion gives 111.

If the private single reaches B, j admits 000. The z single anchored on A is with t by the t-branch test and the complementary pair of the private single contains t as well. The word 110 is permitted in this omission. Apply the two-gap conversion with z on side 0. The B conflict test using T costs at most three columns and is detected also by 111 since the private single has an anchored pair. The four joint 111 admissions suffice as before. Thus j would admit 110. This excludes an ordinary J.

#### Opposite words alone, without an ordinary J

We first describe the tests when the singles reaching B are all private q and the singles reaching A are all private p, with the names chosen for this paragraph. Both identities occur. Call the two groups X and Y respectively. They reach only the indicated side. Use the two kinds of anchors from M §11. On A they are the A contacts of the p,z pair of X when present and of p in Y, against H in T. On B they are the B contacts of q in X and of the q,z pair in Y when present, against R in T. Use pure state cliques as in that test.

In a 000 display retaining X, the near A quartet is pz against qr. The fork of q,r lies on the p,q path, so H lies on its r arm. The remaining anchor and pure state tests are exactly those in §11. Similarly in a 111 display retaining Y, the B quartet is qz against pr and R is on the r arm at the fork of p,r. The G block is pure and avoids that fork. A conflict-free expansion from a far table can treat T as a J with the triple together, then drop z from that state. This imposes no added condition on the far markings.

We detail the corresponding near merges. From 000 the far A marker can be put at the fork of q,r. Any ordinary anchor requiring extension is in the opposite branch and contains the marker p. All A labels in that branch are confined to the single label t, so there is no competing pure hull obstructing the extension. T itself is vacuous on the far A marking. From 111 use the fork of p,r instead. The ordinary anchors needing extension contain q. All B labels on the branch toward q are in G and project to one point on the p,q path, which G avoids. Thus again a competing pure state cannot obstruct extension along that path. On the r arm the T link needs extension. As in §11, if the A anchors of a retained Y and of T are proper and disjoint, that Y has at most three states on B, one of them off the r arm if the q,z pair is anchored. With that pair bare there are at most two B states. They project singly to the r arm since p,r are together in Y. The two projections suffice for extension there. These arguments allow the unused ordinary single type to be absent from the particular near display. In either merge the joint ordinary columns already occupy the fork when needed.

Suppose now that the B-reaching singles have one common identity. The A-reaching singles have one as well by uniformity, and both are present and different by distinct signatures. Since 001 and 110 are both blocked and no ordinary J occurs, both identities must be private. Indeed if z reaches only B and the other single only A then 001 is allowed, and in the reverse case 110 is allowed. We are in the situation just described. If both sides have conflicts, use T to compress each. It has two states touching each side, so their union costs at most five. At least one ordinary single occurs in it. Add the other type if needed, for cost at most six. An omission outside the union retains T,X,Y. It cannot use 001 because of X, or 110 because of Y. The two conflicts exclude 000 and 111. Thus one side is conflict-free.

The omission of T permits both 000 and 111 by gluing at z with p on A and q on B, then using the private moves. Thus at least two joint omissions deny side 1 and two deny side 0. Toward a conflict-free B choose a denial of side 1 retaining X. It admits 000 since X blocks
001. Merge and expand as above to obtain 111. Toward a conflict-free A choose a denial of side 0 retaining Y. It admits 111 since Y blocks 110. Its A anchors of T and Y are proper and disjoint by conflict-freeness in the full test. Thus the other merge and expansion give
000. This excludes the uniform case.

#### Different identities reaching B

The omission of T now admits 111. Indeed 000 is impossible by the two B identities and both 001 and 110 are blocked by ordinary columns. A mixed word converts to the alignment of the same layer. Thus at least two joint omissions deny side 1. Each leaves just one B identity, since 000 forces this by its quartet and 001 permits at most the identity z reaching B. Consequently exactly two columns have B-reaching singles, with distinct identities. Their omissions are precisely the two denials. The other four joint omissions admit 110 or 111, with at least three admitting 111.

Choose a denial leaving a private B identity x, and let X be its column. We may choose the denial so that any remaining singles reaching only A have identity different from the surviving B identity. Indeed those reaching only A have at most one identity. If avoiding it requires the other denial which leaves z as the B identity, we treat that choice separately below. When there are no singles reaching only A, choose a private B identity. After this choice the surviving ordinary columns besides X are joint on the triple or have single identity y reaching only A. When y occurs, x reaches only B by A uniformity.

First let x be private. The chosen denial admits 000 since X blocks 001. If y is absent and X has a bare pair, the pendant expansion on B with r nearest B, then x, then the pair, gives the 111 marking. The far A display comes from 111 omitting T. This also works if x reaches both sides.

Otherwise the X pair is anchored at t. When y is present this follows from the t branch in the 000 display, and when absent it follows from the anchored-pair observation above. If y is absent or z, apply the same conversion to 110 as in the case when 110 was globally allowed. The target is permitted on these retained columns. In the two-gap test the only separator is X and the only link is T. Any B conflict costs at most three columns including T, and it is detected in 111 as well since X has an anchored pair. Thus the three joint 111 admissions exclude the conflict, giving the conversion.

If y is the other private label, use the private x,y tests above to convert from 000 to 111. A B conflict costs at most three columns including T. Specify a Y for the forcing quartet, for total at most four. If all four remaining joint omissions admit 111 this suffices. If only three do, the fourth admits 110. It omits the unique Y since each Y blocks 110. Thus the specified Y is retained in all three 111 admissions, which suffices again since T is also retained. Therefore the A merge and the B expansion give 111 in this denial.

Finally consider the choice leaving x = z. It was made only when some single y reaching only A has private identity. The chosen denial admits 001. This is permitted on the retained columns, and in any 000 display the X column joins z,r against p,q. This lets z merge into the T link before the neighboring move. Now use the two-gap test with z fixed on side 1. Its separators are the Y columns and T supplies the link. An obstruction on B+z costs at most four columns including T and at least one Y. The same four joint admissions, or three retaining the unique Y, suffice. Thus the two-gap conversion to 111 works in this last denial too.

These contradictions exclude the profile with seven ternaries.

## Eight ternaries at sixteen labels

Take the minimum incompatible family with every seven columns displayable, minimizing first the number of columns, then the number of labels, then the number of states. Suppose there are eight ternaries on sixteen labels, each with three nonsingleton blocks and two singleton gaps, with all sixteen gaps private. A display is an unrooted tree with disjoint state hulls in each column. As usual use pendant labels and refine the tree to be binary when convenient. An omission deletes one column. Every proper taxon restriction also displays.

We first establish the needed pair restrictions at sixteen labels. The smaller obstructions arising along the way require no minimality in the number of states.

### A small auxiliary bound

The following two kinds of incompatible table with at least twelve labels are impossible. In each case suppose every proper column and taxon restriction displays and there are at most five states per column.

* All columns are binary and some gap is private.
* There are five binary columns and one ternary, every label has exactly one gap and every binary has a gap.

Here are details of the rooted argument, including the overlap case at twelve labels. They adapt the small-support analysis in M §§14–20.

#### Rooted conflicts

Root at a private gap $x$ of a binary $i$. Assign it to one of the two blocks by a cut edge. For each binary let $L$ be its opposite block and $R$ the block of $x$ with $x$ removed. For the optional ternary, take both its other blocks as left sets with the same right set formed from its root block. This is the weak test. Each left set must be in a clade avoiding its right set. For the full test also require one of the two away clades to avoid the other away block, by adding that block to its right set. Trying both choices is exact since clades rooted at the highest points of disjoint away hulls are nested or disjoint, and both containments of a leaf of the other block are impossible for disjoint hulls.

A conflict is a collection of requirements with connected intersection graph on the left sets, whose left union meets each corresponding right set. This is exactly an obstruction. In a display one of the nested clades would contain the entire left union. Conversely in the absence of conflicts, within any current leaf set put cliques on left sets whose right sets are still met. The connected components give a nontrivial split unless there is just one leaf. Recurse on them. A left set can first split only when its right set no longer occurs.

For a weak failure choose an inclusion-minimal collection of requirements giving a conflict on the full set, then an inclusion-minimal support $S$ still witnessing it. Write $m,h$ for their two sizes and $W$ for the full left union. In connected growth on the full set, or on any support, each left set added after the first strictly extends the union. Otherwise it was redundant. Each left set on $S$ thus has size from two to $h-m+1$. The owner $i$ occurs since the other columns display. Also $m\le5$. To see this, remove one vertex leaving the intersection graph connected, while retaining a vertex meeting the weak right set if there was one. Choose a leaf of a spanning tree other than this specified vertex. By minimality some remaining right set now misses the union. Its vertex is ordinary, meaning binary. Growing the remaining collection from it uses at least $m-2$ labels outside both its left and right sets, and it has at most three gaps.

Call $d$ labels of $S$ cuts if their individual deletion disconnects the intersection graph on the requirements. Restoring them after removing all of them decreases the number of components at every step, even if a given cut is restored last. Hence $d\le m-1$. The $h-d$ noncut labels must be assigned to distinct columns with just that label in their right set on $S$. At most one assignment is weak. When $d=m-1$ each cut touches just two vertices and the other labels just one, so the sum of left sizes is $h+d$.

In the one-ternary case $h\le6$. For $h\ge8$ we would have $m=5$ and at least three assigned binaries, each needing all three gaps on $S$ by the left-size bound. At $h=8$ these nine gaps do not fit, and at $h=9$ four assigned binaries would need twelve. At $h=7$, $m=4$ gives $d=3$, hence a left-size sum at least $3\cdot3+2>10$. At $m=5,d=4$ the sum is at least $2\cdot3+3\cdot2>11$. For $m=5$ and fewer cuts three ordinary assignments again need nine gaps.

In the all-binary case $h\le6$ even allowing shared gaps. For $h\ge7$, $m=4$ would force four ordinary assignments, already too many for the left-size sum. For $m=5$, $i$ cannot be assigned since its two remaining gaps would require a left size at least $h-3$, above $h-4$. Hence $h\le8$. At $h=8$ or $h=7,d=4$ the sum bound fails. At $h=7,d=3$ four assigned vertices have size three and $i$ has size at least two. If removing the cuts gives four components, the sum of the largest sizes per component is at least $3+3+3+2=11$, yet at most $4+3\cdot2$ by the restoration argument. With five components the sum is at least fourteen, above $4+3\cdot3$. This proves the support bound.

#### Critical labels

A label is critical when its deletion from the full set destroys the chosen conflict. It must lie in $S$. A critical noncut label can be assigned using a right contact unique even on $W$. Indeed its deletion still leaves connectivity on the reduced support, hence on the full union. A binary vertex of left size two on a six-label support with that unique right contact uses all three gaps there, so its full left set contains $D=W\setminus S$. Such a vertex cannot be $i$.

We use two versions of a claim at $h=6$. If at least five labels are critical and all vertices are ordinary, or all six are critical and there is at most one ternary column, then $L_i\subseteq S$.

Suppose instead that $L_i$ meets $D$. If $m=5$ the left sets on the support are the edges of a tree on six labels. Let $b$ denote its number of leaves. The noncuts are the leaves. At least $b-1$ are critical with an ordinary assignment. These assigned edges and the edge of $i$ are pairwise incident. Indeed each assigned edge has all $D$ in its left set, and any other edge meeting $D$ must touch it on $S$. Start connected growth on the full union $W$ with the assigned edge followed by this other edge. The first already contains $D$, leaving only four labels to add in four strict increases, so the second edge cannot introduce two. Pairwise incident edges in a tree have a common endpoint $v$ whose degree is at most $b$. Thus they exhaust that degree and $v$ is critical. In the all-ordinary case one leaf was necessarily noncritical. In the other case the only weak assignment was used on a leaf. Deleting $v$ preserves connectivity via a common label of $D$ on all its incident edges. A further ordinary vertex must therefore have $v$ as its unique right contact on $W$. Its edge would be incident at $v$ by the same argument, impossible.

If $m=4$, left sizes are two or three. Two sets of size three overlap in at least two labels. Meeting in one violates strict growth starting with that pair. If disjoint they cover the support and a third set links them, also violating strict growth.

* At $d=2$ all four vertices are assigned, $i$ having size three. All but at most one are ordinary with a critical noncut assignment. Each of these remains connected to $i$ after either cut deletion through the overlap of size-three sets or a common exterior label. All right contacts survive. If there is an exceptional vertex, both cuts must be critical, yet it cannot lose its last attachment upon each of two distinct deletions. Without one both cuts would be noncritical.
* At $d=3$ the cuts are the edges of a tree on the four vertices. Just one vertex has size three on the support. Let $g$ be the unique unassigned vertex. Write $\delta$ for the number of noncut labels without a critical ordinary assignment. It is zero or one. At most $1-\delta$ cuts are noncritical. A common exterior label in $t$ left sets reconnects at least $t-1$ cuts upon deletion, namely the edges spanning those vertices. Any such critical cut has to be the sole right contact of $g$ on $W$. If $i$ has size two, then $g=i$ with at least two right contacts on $S$. At least $2-\delta$ assigned size-two vertices share a label of $D$ with $i$, reconnecting too many cuts. If $i$ has size three, again at least $2-\delta$ assigned size-two vertices share such a label, so a critical cut is reconnected. If $g=i$ there were at least $3-\delta$ such other vertices. If $g\ne i$ and is ordinary, its unique right contact on $W$ forces it to contain all $D$ in its left set too. In either case at least two critical cuts need to be the sole right contact of $g$. If $g$ is weak there is either an assigned weak vertex with a common noncut right contact, or all the assigned vertices are ordinary and at least two critical cuts are reconnected.

This proves the claim.

If both assignments fail, the two supports cover every non-root label by taxon minimality, and a label appearing on just one support is critical there. Thus one support has size six. For disjoint supports the claim applies to that support, contradicting the need of the opposite conflict for a contact in $L_i$. If the supports meet, there are twelve labels and the two six-label supports meet in one label. In the all-binary case the claim applies to each, bounding the two opposite left sets by three apiece. They cover at least nine labels, impossible. This proves the all-binary assertion since the ordinary test is exact.

#### Overlapping supports with one ternary

Take a ternary block $C$ with at least four labels, possible since at least ten are active there. Every label in $C$ has a unique binary gap. Root at any $x\in C$. If both assignments fail, one six-label support $S$ contains at least two members of $C$ other than $x$, so its weak right set cannot supply a unique contact. All its noncut assignments are ordinary. Here $m=4$ is impossible. Four assignments each need at least two distinct gaps. With three, just one size-three left set is available, requiring at least $2+3+3$ gaps altogether. Thus $m=5$. Every assignment uses all three gaps of an ordinary vertex. Exactly two vertices $j,k$, neither $i$, are assigned, and their gap sets partition $S$. The five-vertex proof of the critical-label claim works on this support with at least five critical labels, since no weak vertex can supply a unique right contact even on the full union. Therefore $L_i\subseteq S$ and $|L_i|=2$.

On the opposite support $S'$ the sole common label is needed for the $i$ right contact. Thus at least three labels lie in the new left set of $i$, since there are at most two remaining gaps of $i$. It follows that $m'=4$, this left set has size three on $S'$ and both remaining gaps of $i$ are present. Four noncut assignments are impossible. At least three ordinary assignments would each need at least two gaps, yet neither $j$ nor $k$ can supply even two, and the other columns have just five available labels. Thus there are three assignments and only one left set of size three, that of $i$. At least one other ordinary vertex is assigned and uses three gaps. These and the two remaining gaps of $i$ use all five available labels. With $x$ and the six gaps of $j,k$, this leaves the fifth binary without a gap, impossible.

#### Excluding four labels in the same ternary block

For each $x\in C$ at least one assignment therefore passes weakly. In a passing assignment both choices of comparison must fail, and each conflict has left union missing $C$. Otherwise the added right contact was unnecessary. These failures persist on deleting any other member of $C$, so exactly one assignment passes. After such a deletion every display forces the weakly failing assignment at every surviving member of $C$. They hold simultaneously by choosing a cut edge in each binary.

Make all these failing assignments, so each binary is complete on $C$. The new table displays on deleting any member of $C$, and has a weak conflict rooted at a member of $C$ since the other assignments only enlarge the left and right sets. A binary is mixed if both blocks now meet $C$. On the exterior put cliques on the two other ternary blocks and on the opposite block of each binary constant on $C$. Each component projects to one point on the hull of the remaining $C$ labels in each deletion display, because its clique hulls avoid that hull. For each mixed binary delete a label keeping it mixed. Each component touches at most one of its blocks since otherwise the two paths to that hull would meet. Project all mixed binaries to $C$ and one symbol per component, using a gap when a component touches neither block. In a deletion display every group of binaries remaining mixed still displays after this projection, by attaching component symbols on the hull.

The projected mixed binaries are incompatible. A weak conflict must involve a mixed column, or it would persist after deleting another member of $C$. Drop nonmixed requirements from the conflict and use component symbols for exterior contacts. Each dropped left set stays in one component, so connectivity and all the retained right contacts persist.

In fact two projected binaries have all four intersections. Otherwise their distinct splits of $C$ are compatible. Realize them on a tree by nesting the sides away from a fixed label. For each equal-split group use a deletion keeping both sides represented. Order the cuts in the order on a path between the two sides in that projected display, breaking ties arbitrarily, and subdivide the group edge accordingly. For each component symbol its required sides meet pairwise. Within a group this follows from the chosen order, and between groups the two different splits already realize three intersections on $C$, so the symbol cannot require the fourth. Pairwise intersecting subtrees share a vertex, as seen by taking the deepest of their closest points to a root. Attach each symbol there. This contradicts incompatibility.

In the conflicting pair each $C$ label is alone among $C$ in its corner, or one could delete a repeated label without losing the four corners or either mixed split. Hence $|C|=4$. At least one exterior label is active in both columns by the three-gap bound. Its component duplicates a corner, and deleting the corresponding $C$ label gives the same contradiction. This proves the auxiliary bound.

### Pair restrictions at sixteen labels

For clarity we record the reduction to the auxiliary bound here. The more general version is in [the split and incidence argument](#transferring-the-split-and-incidence-bounds-to-sixteen-labels). We use no seventeen-label estimate.

A full nontrivial split occurs in at most six omissions. If seven admit it, replace the last column by the split. By state minimality all eight modified columns display. Thus every original omission would admit the split. Mark each side by a leaf for the other side in the unique crossing state of each column, or in a singleton if none crosses. These marked restrictions still have at most five states, and every seven columns display. Both display by taxon minimality, and gluing at the markers is impossible.

Any merger at a private gap is admitted in at most five omissions retaining its column. Otherwise the modified family displays on every six columns and that gap label $x$ is active everywhere. The graph formed by cliques on states avoiding $x$ is disconnected. Indeed choose a largest component obtainable with at most five columns. In a display of them rooted at $x$, a state joining different branches at its top vertex occupies that vertex, so the corresponding root block avoids the component. The component is proper and covered by at most four states of that column, each wholly in it. It can be connected with that column and at most three more by joining the states along a tree. Adding a column linking outside would contradict maximality. In the six admitting omissions and also on omitting the modified column, glue displays of the components with $x$ adjoined at $x$. Only states containing $x$ need span the join. The smallest component with $x$ gives the same nontrivial split in seven omissions, a contradiction. The same component argument also proves the singleton cover in any taxon-minimal incompatible table displaying on all five-column subsets. Without a gap at $x$, gluing the components there would give a display of the table.

#### Saturation

For a pair $T,U$ put an edge between two nonsingleton blocks whenever they intersect. Their incidence graph is a forest. A cycle would give a closed walk without repeated edges on contracting the disjoint hulls of one column in a display of the pair. In every display one can extend each column's block hulls independently to a connected partition of the tree. If the incidence graph is connected, called saturation, the four cut edges of the two partitions give at most five pieces. All five occupied contacts have to occur. Hence there are exactly five pieces and no extra contact can be introduced. In particular a degree-one block cannot contain any opposite gap, by the merger bound.

Suppose two blocks $D,E$ of $U$ have degree two. They give links $A,O$ and $B,O$ in $T$. The parts $A,B$ must be terminal since otherwise the two disjoint links would traverse a common cut edge. Both gaps of $T$ must be in just one of $D,E$. Otherwise call the gaps $x\in D,y\in E$. At the terminal part $A$ the only two possible cuts isolate $A$ or $A+x$. At least one is globally allowed, meaning no column has two states crossing it, since a blocked cut occurs in at most one omission. In the six joint omissions change the cut to a fixed allowed one, preserving the opposite terminal cut. Indeed when a change is needed both neighboring cuts are allowed by the retained columns. No state avoiding $x$ can span the sides with $x$ removed. In any column other than $T$ such a state would cross one of the two cuts together with the nonsingleton state of $x$. Thus restrict to both sides with $x$ adjoined and glue at $x$, which keeps the opposite terminal cut. Now $x$ can merge into a fixed block in all six joint omissions, either $A$ or $O$, impossible.

Say both gaps are in $D$. Thus the terminal cut of $B$ is a fixed full split $S$ in all six joint omissions. This is still true after any single label deletion preserving the four indicated link contacts, keeping the block names even after a shrinkage. This uses only those four contacts. If the fifth disappears, the two links still force the two terminal parts. Neither gap in $D$ can go to $B$, as the $D$ hull would then have to use the same partition edge as $E$. At least one of $A,B$ has degree one and no opposite gap. Its link contact is repeated. Thus only three active labels can be exceptional.

#### The seven columns with a full split

Replace $T,U$ by this split. The resulting seven columns are incompatible. If they displayed, replacing just $T$ by $S$ would give an eight-column table displaying on every seven columns. State minimality would give an additional omission admitting $S$, impossible. Every six columns of the seven display by the joint omissions. In a taxon-minimal incompatible restriction $K$ only the exceptional active labels can be lost. Thus $n(K)\ge13$, and the four gaps of $T,U$ survive and require new singleton states by the singleton cover. Among the six remaining ternaries at least four must therefore become binary. Write $E$ for the number still ternary and $e$ for the excess of gap incidences over $n(K)$. Every discarded label removed its original gap and at most $6-E$ new gaps can arise, so $E+e\le2$.

Both sides of the split in $K$ are nonsingleton by essentiality. At least one marked side is incompatible, now with the six other columns. Every five of those columns display by projection of the corresponding split display. The marked table is taxon-minimal too. Deleting the marker uses an ordinary restriction and deleting a side label uses a projection after that deletion. Let $Q$ be the exterior of this marked side, of size $q$. Each exterior label needs a witness, a crossing block meeting $Q$ just at that label, since otherwise deleting it preserves the incompatible marked side. The witnesses use distinct columns. A binary witness has each other exterior label as a gap. There is also a column with a marker gap by the singleton cover. A binary with a marker gap would need all of $Q$ as gaps, by essentiality.

For $q\ge4$, at least $q-E$ binary witnesses each use $q-1$ gaps there, exceeding $q+e$. For $q=3$ include the marker-gap column as well, getting at least $2(4-E)>3+e$ gaps. Thus $q=2$. Even a ternary witnessing one label of $Q$ must have a gap at the other, since it has no exterior partner and cannot use two crossing states.

The case $E=0$ is excluded by the all-binary bound, since at most twenty-one gaps on thirteen or more labels give a private gap. Otherwise $e\le1$, so each marker-gap column must have $Q$ as a block, since two gaps would repeat both witnessed gaps. It loses that block in the projection. If the marked table is all binary the same bound applies to its at least twelve labels. The remaining case has $E=2$, $e=0$ and just one marker gap, leaving one ternary. Both witnessed gaps disappear, the marker gains one gap, and no interior label acquires a gap since each crossing block keeps the marker. Hence all labels have private gaps.

To see that each marked binary has a gap, recall that the split isolated $B$. Its complement in $K$ contains the two $T$ gaps and at least two other labels. Indeed the third $U$ block, a leaf, supplies these unless it meets $B$, in which case the leaf $A$ supplies them. So $Q$ is on the $B$ side. If $B$ contains a $U$ gap, it contains both, by the degree-two argument in the other direction or by the leaf prohibition when $T$ has a center of degree three. Then $B$ is also incident with the third $U$ block, which lies wholly in it and survives, so has more than two labels. Thus $Q$ avoids all four original gaps of $T,U$. Each of the four ternaries which became binary in $K$ had to supply one new singleton at these four labels, still present on the marked side. The fifth marked binary has the marker gap itself. This contradicts the one-ternary auxiliary bound.

This proves that every saturated pair is a double star, with the two centers adjacent and both gaps of each column contained in the opposite center.

### Structural restrictions

Let $\Gamma$ have the eight ternaries as vertices and edges precisely at the unsaturated pairs. For a saturated pair $T,U$ write $C_T^U$ for the degree-three block of $T$, and $E_T^U$ for its complement on all sixteen labels. Thus $E_T^U\subset C_U^T$, including the two gaps of $T$. Conversely if the complements of two blocks in distinct columns are disjoint and the blocks intersect, their incidence graph is the double star with those centers.

#### Connectivity and common splits

If $U,V$ are saturated partners of $T$ choosing different centers in $T$, their exteriors toward $T$ lie in disjoint $T$ blocks and their centers meet on the third $T$ block. Thus $U,V$ are saturated with $C_U^V=C_U^T$ and $C_V^U=C_V^T$. Consequently a connected set of saturated partners, connected in $\Gamma$, chooses a single center in $T$.

The graph $\Gamma$ is connected. Otherwise fix a root $R$, and among components $\mathcal A$ not containing $R$ minimize

$$
|D_{\mathcal A}|,\qquad D_{\mathcal A}=\bigcup_{T\in\mathcal A}E_T^R .
$$

Every outside column chooses the center $C_T^R$ in each $T\in\mathcal A$. Otherwise another component $\mathcal B$ chooses a different center in $T$. For every $U$ there, $E_U^R=E_U^T$ is contained in that single other block of $T$, giving a strict reduction. Every outside column is thus constant on $D_{\mathcal A}$, and each inside one is constant on its complement. Both sides have at least two labels. The proper taxon restrictions to each side with one marker from the opposite side glue. Indeed the marker from a constant side already carries the required crossing value, if there is a crossing. On the constant side itself the incoming marker can be given that value freely.

More generally let $S$ be a full split consisting of whole states in each column of a set $\mathcal A$ of size at least two. Both sides have size at least two by privacy. If every outside column $V$ were saturated with some $T\in\mathcal A$, its exterior $E_V^T$ would lie wholly in the $S$ side containing $C_T^V$. This again gives marker gluing, since each outside column is constant on one side and each inside column has no crossing. Thus some outside vertex is adjacent to every vertex of $\mathcal A$.

Two columns share a full split exactly when their active incidence graph is disconnected. Including singleton states merely adds leaves, and the components are the common classes on which a state function of both columns must be constant. Thus every edge of $\Gamma$ lies in a triangle, and no maximal clique can have a common split.

#### Homogeneous sets

Say that a set of labels is homogeneous if in each column all its active members are together. A gap pair in a column cannot be homogeneous, by copying. Neither can a triple. Its three gap owners would be distinct and the median of its three leaves in any omission would belong to every active hull on these labels. Attach the three as one twig at that median, using only the active state of the triple in each column to reach the twig. This exposes the same nontrivial split in every omission.

If $x,y$ are homogeneous with respective owners $T,U$, then $T_y\cap U_x=\varnothing$, writing $T_y$ for the block on $y$. Otherwise take the median of $x,y$ and a common label in any omission. It belongs to both of these hulls when present, and to every other relevant hull since those contain the $x,y$ path. Moving the pair there as a cherry contradicts the split bound. In particular $T,U$ are adjacent in $\Gamma$.

### Local restrictions on projected trees

#### A second restriction on homogeneous pairs

Let $x,y$ be a homogeneous pair with owners $X,Y$. The two blocks $X_y,Y_x$ cannot both link the same two active blocks of a third column $R$. Otherwise in every omission retaining these three columns their hulls both contain the bridge between the two indicated $R$ hulls. Their intersection then meets the $x,y$ path, by taking the median of any common point and $x,y$. Move $x,y$ to a cherry there. This preserves all other columns since they group the pair. Omitting either owner also allows the cherry by copying. Thus all seven omissions retaining $R$ would admit it. The same argument works whenever in every display under consideration the two owner hulls both cross some single edge, without specifying active contacts of $R$ in advance.

#### An additional obstruction for homogeneous pairs

Suppose $x,y$ are homogeneous with owners $X,Y$. There cannot be a third column $I$ and labels $s,z,r$ such that

* $x,y$ lie together in $I$, opposite $s,r$ together in another block of $I$,
* $y,s$ lie together in $X$, opposite $z,r$ together in another block of $X$,
* $x,z$ lie together in $Y$.

Indeed in any display retaining $I,X,Y$, root at $r$. The first quartet puts $x,y$ in a clade avoiding $s$. The second puts $y,s$ in a clade avoiding $z$. The clades are nested in the indicated order. Thus the path from $x$ to $z$ meets that from $y$ to $s$ at their latter pair's least common ancestor. This gives the same forbidden cherry as the linking test.

#### Trees of projected labels

Fix a block $A$ of $T$ and a subset $S$ of $A$. A helper with at least two active values on $S$ is a splitter of $S$. For now suppose each splitter has just two active fragments there. Other helpers are constant wherever active on $S$. For $m$ splitters take a display of those columns. For each splitter take a cut between the two corresponding block hulls. These cuts may place a gap in either part. Restrict the tree to $S$, subdividing coincident cuts, and contract all remaining edges. We obtain a tree with $m$ edges, one per splitter. A vertex can carry several labels, or none. Across the corresponding edge the two active fragments must occupy opposite sides.

For the purely local arguments we can use **any** tree with these properties. In particular a label which is a gap of a splitter can be moved across that edge when it is at an endpoint, preserving the properties. We only return to cuts in actual displays when specified. The labels at a single vertex are homogeneous, so there are at most two. Call a vertex with two labels doubled.

We give several restrictions on these trees.

1. **Adjacent doubled vertices are impossible.** None of their labels is a gap at the joining edge, since moving it would give a homogeneous triple. For one pair $x,y$ with owners $X,Y$, the owners therefore group the four labels wherever active. Since $X_y\cap Y_x=\varnothing$, the opposite pair must consist of the other gaps of $X,Y$. The two owner blocks then both link the two sides in the joining column, impossible.
2. **Two doubled vertices at distance two cannot have an occupied middle vertex.** Take the two pairs and a middle label $s$. Let $I,J$ be the two successive edges. The five labels are grouped where active by every other column. The owner $R$ of $s$ is neither $I$ nor $J$, by the triple rule after moving $s$. If the first pair has a gap $x$ of $I$, then $x,s$ are homogeneous. The disjointness of $I_s,R_x$ forces the other pair to consist of the second gaps of $I,R$. Both owner blocks now link the two active sides of $J$, impossible. Similarly the second pair has no gap of $J$. Each pair must use an owner among $I,J$, since otherwise its two owner blocks would meet somewhere among these five labels. Hence the first pair has one gap of $J$ and one label of an outside owner. This outside owner must be $R$, or the two owner blocks meet at $s$. The same holds for the second pair, giving $R$ three gaps.
3. At a doubled **leaf** with owners $X,Y$, suppose the incident edge $I$ is neither owner. Delete from the projected tree the edges named $X,Y$ if present. Apart from the leaf itself its resulting component contains at most one label. Indeed the two owners group this component where active, so further labels must be their two remaining gaps. Two would give both owner blocks linking the sides of $I$, impossible.

In particular, when every splitter has only two active fragments on the projected set, a set of four labels needs at least two splitters and a set of five needs at least three. For the latter, a three-vertex tree would require adjacent doubled vertices or two with an occupied middle.

#### Six labels with only three binary splitters

Suppose six labels have just three binary splitters. Their four-vertex tree has one of the two following shapes, by the preceding restrictions.

* A path with occupancies $2,1,1,2$.
* A star with paired leaves and empty center.

No leaf contains a gap of its incident edge. Moving that gap to the neighbor would violate the second restriction. Write the edge names $I,J,K$.

On the path name the labels $ab,c,d,ef$ from left to right, with edges in the stated order. Each end pair includes a gap of $J$, or the two middle labels violate restriction 3. Say $a,f$ are its gaps. Then $c$ has the same owner as $b$, by disjointness of the two owner blocks of the first pair. That owner must be $K$. Otherwise it is outside the three columns and its block on $a$ contains $f$, while the $J$ block on $b$ contains $c$. Both would link the two sides of $I$. Symmetrically $d,e$ are the gaps of $I$.

On the star each pair uses the two nonincident owners. Otherwise another whole leaf pair would remain in the component of restriction 3. Give the leaves names $ab,cd,ef$ at $I,J,K$ respectively, naming their members as in the table.

The active restrictions to the six labels must thus be as follows. Each vertical bar separates the two fragments of one column, and the two missing labels are its gaps.

| Shape | $I$ | $J$ | $K$ |
|---|---|---|---|
| Path | $ab\mid cf$ | $bc\mid de$ | $ad\mid ef$ |
| Star | $ab\mid df$ | $cd\mid be$ | $ef\mid ac$ |

Each case has exactly two potential completions by three edge cuts on these labels. We list one side of each cut, always the side containing its first fragment in the table.

| Shape | $I$ | $J$ | $K$ |
|---|---|---|---|
| Path | $ab$ | $abc$ | $abcd$ |
| Path | $abde$ | $bcf$ | $ad$ |
| Star | $ab$ | $cd$ | $ef$ |
| Star | $abce$ | $acdf$ | $bdef$ |

Indeed in the path description exactly two columns have homogeneous pairs as fragments, the end columns. In the star all three do, so the two shapes cannot be exchanged. In the path one pair from each end column must be chosen disjointly, giving $ab,ef$ or $cf,ad$, and the middle column then separates the two remaining labels. In the star the pairs form a six-cycle with two perfect matchings.

Both completions must occur when taking cuts in full displays of the omissions retaining all three helpers. Otherwise fix an end pair in the unique completion. Its two owners are the other two helpers. Their respective blocks on the opposite members of the pair each contain another active label beyond the leaf cut, since each fragment has two members. Both hulls therefore use that cut. The cherry argument above, including the omissions dropping either owner, contradicts the seven-omission bound.

Code the first and second fragments by $0,1$. For two helpers, any label active in one of the indicated blocks of each must give a corner present on the six labels in **both** completions. Indeed each completion has three occupied corners there, and an additional corner is impossible for two cuts of the full display. Intersecting the corner sets in the table gives the following allowed contacts.

| Shape | $I,J$ | $I,K$ | $J,K$ |
|---|---|---|---|
| Path | $00,10$ | $00,11$ | $10,11$ |
| Star | $01,10$ | $01,10$ | $01,10$ |

In particular **no exterior label can belong to an indicated block of all three helpers**. In the path this would require both values of $J$, and in the star three mutually different binary values.

Thus if the three splitters remain binary on the original block $A$, there can be no further member of $A$. The six labels would be the whole block, since all six gaps already occur there.

#### Gluing rules out the six-label exception

Suppose a whole block $A$ of $T$ has size six with precisely three binary splitters. Write $E$ for its ten-label complement, $\mathcal I$ for the three splitting helpers and $\mathcal O$ for the other five columns, including $T$. All gaps of $\mathcal I$ lie in $A$, exactly covering it. Every column of $\mathcal O$ has a block containing all of $A$. Call its other two blocks away blocks. For a column of $\mathcal I$, call its two blocks touching $A$ indicated and its remaining block the third block. Each indicated block meets $A$ twice.

Partition $E$ first by connecting the labels in each away block of every column of $\mathcal O$. The same partition can be produced using at most four of these columns. Start with $T$, leaving four parts, and add a column whenever it reduces the number. Let $\mathcal O'$ be the selected columns. Next close the partition under the following rule for every column of $\mathcal I$. If a part meets both an indicated block and the third block, join it with every part meeting that third block.

In every display of $\mathcal I\cup\mathcal O'$ the hull of each resulting part is disjoint from the hull of $A$. This holds also after deleting a single label of $A$ and using its remainder. Initially the claim follows from the connected unions of away hulls. For the closure step, an indicated block meeting the part contains the bridge from its hull to the hull of $A$. The third block meets the part and avoids that bridge, so its hull avoids the hull of $A$. Joining along this connected hull preserves the assertion.

No part can meet two indicated blocks of a single column since both would use its bridge to $A$. Thus across any part each column has at most one crossing block. For a column in $\mathcal O$, it is the block containing $A$ if there is any crossing. For a column in $\mathcal I$, either the crossing is indicated or the whole part is contained in its third block. Here we use the closure rule and the absence of any gaps of $\mathcal I$ outside $A$.

Use a display of the at most seven columns $\mathcal I\cup\mathcal O'$. Retain $A$ and replace each part by a marker at the point of its hull nearest the hull of $A$. For each column give the marker the crossing value across that part, if any, and a separate singleton state in that column otherwise. For every retained column this point lies in the required hull whenever it must carry a crossing value, by the bridge argument or because the whole part lies in the third block. Coincident marker points are harmless, using new pendant edges. The resulting tree works also for every omitted column in $\mathcal O$, since it has just one relevant nonsingleton state here.

For each part separately take a full-family display after removing any one label of $A$. Both indicated blocks of each internal column still reach the remaining $A$. The crossing states for this part are unchanged, and the same nearest point construction gives a display on the part with a single exterior marker carrying all the crossing values. Joining these trees to the first tree at their markers displays all eight columns, impossible.

### Every column has a saturated partner

For any block $A$ of $T$ and subset $S\subseteq A$ put

$$
m(S)=\sum_{U\ne T}\max\{0,b_U(S)-1\},
$$

where $b_U(S)$ counts the active blocks of $U$ meeting $S$. The following slightly stronger local fact is useful. Suppose every helper having all three values on $A$ has both its gaps **outside** $A$. Then $m(A)\ge |A|-2$.

Indeed any such helper $U$ needs a different block of $T$ equal to its gap pair. Otherwise its three contacts on $A$ and at least one on each remaining block give saturation, contrary to its gaps being outside $A$. Thus there are at most two such helpers.

If the conclusion fails take a smallest subset $S$ with $n=|S|$ and $m(S)\le n-3$. Each active fragment of a splitter has size at least two, since deleting a unique contact would decrease the count. In particular the case of a helper having three fragments needs $n\ge6$. Construct a projected tree with $m(S)$ edges as before, using two edges for each three-fragment helper. These can be chosen to separate its three disjoint hulls, one per resulting component. Every leaf is doubled and has neither of the gaps of its incident helper. Its active fragment is represented there alone. Both owners of any leaf are binary on $S$ when they split $S$, since their gaps are in $S$.

#### A binary edge at a leaf

For $n\le5$ the original local bounds suffice. At $n=6$, if a three-fragment helper occurs, the only other possible splitter in this case is a single binary helper $I$ incident to the leaf in question. Both leaf owners would be constant on $S$ where active, and their blocks intersect. Otherwise the five-label bound requires at least three splitters and the projection argument gives the six-label path or star with all gaps of the three splitters on $S$. None of these three can acquire a third value on $A$, by hypothesis. Hence $S=A$, excluded by gluing.

Suppose then that $n\ge7$. Take a leaf $x,y$ with owners $X,Y$ and incident edge $I$ binary on $S$. Besides $x,y$, each label active in $I$ is in its opposite fragment. Each of $X_y,Y_x$ contains another label of $S$, by the two-label lower bound on fragments or by constancy off at most two gaps.

Suppose first neither owner block reaches the opposite $I$ fragment. Then $X_y$ and $Y_x$ each contain a different gap of $I$, say $s,t$ respectively. These are active in both $X,Y$. The two owners are splitters, as there are labels outside $\{x,y,s,t\}$ active in both. Their projected cuts have all four corners. The leaf supplies the common near corner, $s,t$ supply the mixed corners, and an outside label active in both supplies the far corner. This is impossible.

Thus say $X_y$ reaches the other $I$ fragment. Then $Y_x$ does not, by the linking test. It contains a gap $z$ of $I$, active in $X$ and outside $X_y$. In particular $X$ is a splitter. Its other fragment $X_z$ cannot reach the other $I$ fragment, by the additional obstruction just proved. Hence

$$
X_z\cap S=G_I
$$

since this fragment needs two labels and the original leaf has no member of $X_z$.

The resulting far side $Q$ of the $X$ edge has the two $I$ gaps and precisely the other gap of $X$ since it contains another doubled leaf with distinct owners. The $Y$ block on $x$ meets $Q$ in $z$, yet avoids its $X$ gap since the latter is active in the other $I$ fragment. It must also avoid at least one label outside $Q\cup\{x,y\}$, where at least two labels occur and at most one can be a gap of $Y$. This gives all four corners for the cuts of $X,Y$, impossible.

#### All leaf edges have three-fragment helpers

Take a leaf as above, now incident with a three-fragment helper $I$. Its two owners are both splitters. Otherwise a constant owner would reach both of the other $I$ fragments, each having at least two labels and losing at most one to a further gap of this owner. The other owner reaches at least one of them, giving forbidden linking. By the same test each owner's near block meets just one other $I$ fragment, different for the two owners.

The tree cannot be a path. To reach the far fragment past the second $I$ edge from the chosen leaf an owner's near block would also reach the middle fragment, which has at least two labels and loses at most one to that owner. Thus there are at least three leaves, hence two three-fragment helpers and at least three binary splitters as owners. We get

$$
7\le m(S)\le n-3\le7
$$

since every block has size at most ten. There are exactly three leaves, using all six gaps of the three binary splitters. Their helpers with three fragments have no gaps on $S$. The remaining four labels therefore have nonsplitting owners. No two of them can occupy a vertex together, since the corresponding owner blocks would intersect. The eight vertices consist of the three paired leaves, four singletons and one empty vertex.

Some helper $I$ supplies the incident edges of two leaves $D,D'$. Its remaining block contains all six other labels of $S$. At $D$ one owner's near block must reach $D'$, so the edge of that owner is off the path to $D'$. It cannot also reach the third block of $I$. All four singletons are active in this owner, hence none lies on that path. The only possible internal vertex on it is the one empty vertex. But the other owner at $D$ must avoid $D'$, requiring its edge on the path between the two leaf edges, impossible. This proves the local fact.

#### Summing around a column

Suppose $T$ has no saturated partner. Every helper touching all three values on a block of $T$ then misses a whole block of $T$, as noted above. Thus the local fact applies at all three blocks. If $h$ of the blocks are entire gap pairs of helpers, each of these needs at least one splitter by copying. Consequently

$$
8+h\ \le\ \sum_{A\text{ block of }T}m(A)
          \ \le\ 7+h .
$$

Indeed each helper contributes at most four active contacts minus the number of blocks of $T$ that it meets. This contradiction proves the assertion.

### A disjoint pair of centers is necessary

Each column $T$ now has a unique center $C_T$, of size at least seven, since a saturated partner has two whole blocks and two gaps in it as well as a central contact. Write $E_T$ for its complement, of size six to nine. Call the other two nonsingleton blocks leaves of the column. For each column there is a partner with disjoint exterior.

Suppose every omission has a display in which all retained center hulls meet at one point. Call such a display rooted there. In any rooted display, take a connected family of leaves, connected by nonempty label intersections. The union must lie in $E_R$ for some participating column $R$. Indeed the smallest rooted clades containing the leaves are nested or disjoint and each avoids its own center. By connectivity a maximal one includes the whole union.

In the full family form the components on labels by connecting the members of each leaf. No component can involve leaves of all eight columns. Otherwise grow a connected family of leaves, stopping just before adding the first leaf of the last missing column $P$. Use a rooted display omitting $P$. The preceding connected union lies in $E_R$ for one participating $R$. No saturated partner of $R$ could participate, since its exterior is disjoint from $E_R$. So $P$ is such a partner, but then its first leaf cannot meet the preceding union either.

For each component use a rooted display of the columns whose leaves occur there, restricted to its labels with the root retained. Attach all components by their roots at a common vertex, subdividing as necessary. In a component with no leaf of a given column, all its active labels are in its center and can join the root freely. Otherwise the original rooted display keeps its leaf hulls apart from all paths in its center to the root. This gives a full display, a contradiction.

Thus some omission has no such rooted display. In particular two center sets are disjoint, since otherwise the center hulls in every omission meet pairwise and hence have a common point by the subtree intersection property.

### The disjoint centers must both have size seven

In fact there are two disjoint centers $X,Y$, each of size seven, for which the remaining two labels form a whole leaf of a column. We give details, since this step does not assume common roots for the omissions.

It suffices to have the following property for every connected family of leaves using fewer than eight columns. In a display of the participating columns each chosen leaf $A$ can be enclosed in a clade $K_A$ avoiding the center of its column, all with respect to one root. Indeed this is all that the connected-growth and component-gluing argument above uses. The component step can handle a column with one chosen leaf and one outside the component, since only center contacts must reach the root there.

Thus choose such a connected family where the property fails. In an unrooted display of its columns take $K_A$ to be the side of the first edge from the hull of $A$ toward its center, containing $A$. The inclusion-maximal label sets among the $K_A$ cannot be unique. Otherwise a point outside that maximum provides the common root. Any two intersecting, incomparable sets $K_A,K_B$ cover all labels by edge compatibility. Write $T,U$ for their columns and $X=C_T,Y=C_U$. The centers are disjoint and the intersection of the two sets is contained in

$$
M=E_T\cap E_U,\qquad |M|\le2.
$$

If $A,B$ meet, then some leaf of $T$ or $U$ equals $M$. Otherwise each of their four leaves touches the opposite center, giving four contacts besides $A\cap B$. Saturation is impossible with centers disjoint. A whole leaf in $M$ forces $|M|=2$ and $|X|=|Y|=7$.

It remains to consider the case where for every two meeting leaves the chosen sides are comparable. Some side $K_D$ must lie in two distinct maximal sides. Otherwise comparable sides have the same unique maximum above them, contradicting connectivity. The two maxima intersect, so the preceding size bound applies. Since $D$ has size at least two,

$$
D=K_D=M,\qquad |X|=|Y|=7 .
$$

Consequently the two columns with these centers have respective saturated partners whose exteriors are $X\setminus\{a\}$ and $Y\setminus\{b\}$ for some $a\in X,b\in Y$. Each partner has two leaves of size two and they are saturated with each other. In particular four distinct columns are specified.

### A restriction on a seven-label center

Suppose $Y=C_U$ has size seven and another column $T$ puts its two gaps $H$ in $Y$ and the other five labels $D=Y\setminus H$ in one block. Assume that $D$ is a whole block, so $T$ is constant on $Y$ where active. If every three-value projection on $Y$ is from a saturated partner of $U$, then **at least four helpers split $Y$**.

To prove this, at least three helpers split $D$. Each saturated partner of $U$ has, on $Y$, two gaps in $D$, two pairs and one center singleton. Its center contains all nine labels outside $Y$. It cannot have three fragments on $D$. Indeed it has a contact also at both other blocks of $T$, so this would give saturation with $D$ as a center. Thus all projections on $D$ are binary or constant.

Suppose only three helpers split $Y$. At least two are saturated partners of $U$. Otherwise remove the single center contact of the one saturated partner, which exists by the partner theorem. This would leave six labels with only three binary splitters, requiring all six labels to be gaps of the three, although at least one is in $H$. Here only the path and star classification, before considering any exterior contacts, is needed.

Name the two partners $Q,R$, their gap pairs $A,B$, and the remaining label of $D$ by $t$. The third splitter $S$ is binary on $Y$, since there is no room for a third saturated gap pair. The restrictions have the following form.

* In $R$, the three labels of $A\cup\{t\}$ occupy a pair and a singleton $a$ on $D$. Either $a$ is the center contact and $H$ is a pair, or $a$ is paired with one $h\in H$ and the other member of $H$ is the center contact.
* In $Q$ the analogous description holds for $B\cup\{t\}$ with singleton $b$.

We first record that whenever $a\in A$ is paired with $h\in H$, the splitter $S$ must distinguish $a,h$. Otherwise the pair is homogeneous, with owners $Q,T$. The block $Q_h$ avoids $D=T_a$. If $Q$ pairs the two members of $H$, the center of $R$ meets $Q_h$ at the other member of $H$ and meets $Q_b$ outside $Y$. If $Q_h$ is the center, the same two contacts occur in reverse order, since the other member of $H$ is then paired with $b$ in $Q$. Either gives the additional homogeneous pair obstruction, with $R$ as the third column. The remaining possibility, pairing $h$ with $b$, already violates disjointness. The same observation holds with $Q,R$ interchanged.

If $a=b=t$, both $A,B$ must be split by $S$ since they are pairs of gaps. Taking an equally colored member of each gives a homogeneous pair with owner blocks $A,B$, both linking the two fragments in $S$, impossible.

Suppose $a\in A,b=t$, and put $A=\{a,a'\}$. Then $S$ splits $B$. For each member of $A$ there is a member of $B$ with the same value of $S$, forming a homogeneous pair. In particular $R_a$ cannot link the two fragments of $S$, as $Q$ groups $B$. The observation therefore shows that $R_a$ is the center and $H$ is a pair of $R$. If $H$ is also a pair of $Q$, then $S$ must split $H$, giving four corners with $Q$ on $H,B$.

Thus $Q$ pairs $t$ with some $h\in H$. Using the matching member of $B$ for $a'$, we see that $t$ cannot have the opposite value of $S$ from $a'$, by linking on $B$ and $\{a',t\}$. Consequently $a',t$ are homogeneous. Their owners are $Q$ and the owner of $t$. If the latter were a nonsplitter, its block on $a'$ would contain $h$, meeting $Q_t$. So $t$ is a gap of $S$, and $S$ distinguishes $a',h$ by disjointness. Now for the homogeneous pair of $a'$ with its matching member of $B$, the opposite fragment in $S$ meets $Q_B=B$ and $Q_t$ at $h$, while $t\in R_{a'}$. This is the additional obstruction again. The case $a=t,b\in B$ is symmetric.

Finally let $a\in A,b\in B$ and name the other members $a',b'$. They must differ in $S$, since otherwise their owner blocks meet at $t$. If $t$ is active in $S$, it matches one of $a',b'$, say $a'$. These two are homogeneous but the nonsplitting owner of $t$ groups $a',b'$, meeting $Q_t$ at $b'$. Thus $t$ is a gap of $S$ and is homogeneous with each of $a',b'$. Every other fragment of $R$ besides $\{a',t\}$ must be constant in $S$. Otherwise it meets both $S_{a'}$ and $S_{b'}$, giving the additional obstruction for $t,a'$ since $b'\in Q_t$. The same applies to $Q$. Our first observation therefore forces both $Q,R$ to pair the members of $H$, and $S$ keeps them together as well. This contradicts copying and proves the restriction.

#### The two disjoint centers cannot both have the remaining pair as a leaf

Write $M$ for the pair outside the two centers. Suppose the two columns are

$$
T=(X,M,D;\ G_T\subset Y),\qquad U=(Y,M,F;\ G_U\subset X)
$$

where $D,F$ have size five. Among the other six columns, a helper touching all three values on $Y$ without being saturated with $U$ must have gaps $M$. It must then be constant on $F$, since the contacts on $Y$ already number three. Thus three contacts on both $X,Y$ by a helper with gaps $M$ would force constancy on both $D,F$.

In the case of such a gap-pair helper $V$, the following count suffices instead. A five-label block needs at least three cuts, even if one helper has three values. The binary case is already proved. For a single three-value helper delete one of its singleton fragments and apply the four-label bound. For the six helpers sum the costs on $D,F$ and the indicator for splitting $M$. Each ordinary helper costs at most one. If it splits $D$, the other two blocks $X,M$ stay together where active, and similarly from $F$. Splitting $M$ also forces constancy on both $D,F$. The exceptional $V$ costs at most two, since three contacts on $D$ force constancy on $X$, and conversely. Now $M=G_V$ needs a splitter, so the sum is at least seven, forcing $V$ to contribute two. In particular $V$ cannot be constant on both $D,F$. Hence in all cases one side, say $Y$, has no nonsaturated three-value helper.

The restriction just proved gives at least four splitters on $Y$, all among the six helpers. For each of the six, the indicator for splitting $Y$ plus its cost on $F$ is at most one, with a possible extra one for $V$ alone. If $V$ exists, some ordinary helper must split $M$, and such a helper contributes zero here by incidence at $U$. Thus the indicator sum plus the $F$ costs is at most six, contrary to $4+3=7$.

### A three-column obstruction in the asymmetric case

Assume the centers are $X,Y$ as above, $T$ has leaf $M$, and $U$ has a leaf $B$ touching both $X,M$. The other leaf of $T$ is $D=Y\setminus G_T$. In particular $G_T\subset Y$.

Suppose a leaf $L$ of a third column $V$ touches $M,Y$. Each of the following conditions is impossible.

1. $C_V=X$.
2. $C_V$ meets both $X$ and $M$.
3. $C_V$ meets $B\cap X$ and also $Y$.

In each case $T,U,V$ alone force a cut isolating $X$. For the first condition both $M,L$ have hulls disjoint from $X$ and together they connect $M$ to $Y$. An edge between their connected hull and $X$ is traversed by $B$, which meets both $M$ and $X$. Thus the entire $Y$ hull must be on the side containing $L$, as it avoids $B$.

Under the second condition root at a common label of $C_V,X$. There is a clade containing $M$ and avoiding $X$, and one containing $L$ and avoiding $C_V$. They intersect and the latter must be inside the former because it avoids the other member of $M$. The cut at the former clade again carries $B$, so contains $Y$ on the side of $L$.

For the third condition, if the hulls of $X,Y$ intersected, the hulls of $X,Y,C_V$ would have a common root. The connected family of leaves $M,B,L$ touches all three centers and would violate the rooted union bound. Thus $X,Y$ have disjoint hulls and $C_V$ spans their bridge. The hull of $L$, touching $Y$ and avoiding the bridge, avoids $X$ too. Hence the hulls of $M,L,Y$ give a connected union disjoint from $X$.

The forcing argument works after a single deletion that preserves its stated contacts. We explain why this suffices. No column can have two crossing blocks at the forced split, by taking a display with the forcing columns and that column. Mark either side using the unique crossing value for each column, if any, and a singleton otherwise. To obtain a marked display it suffices to delete an opposite-side label preserving the forcing argument and the last opposite contact of each crossing block. Project the resulting display at the forced split. A column constant on the retained side need not protect its last opposite contact since its marker is free.

Choose a label to delete in $X$, of size seven. Protect a label in $B\cap X$, using one in $C_V$ in the third case. In the second case no additional protection is needed for the contact $C_V\cap X$. Indeed $V$ splits $M$, so $X$ is constant in $V$ where active and the contact has at least five labels. The first and third cases likewise have all needed crossing contacts of $T,U,V$ protected. At most five other labels need protection.

On the nine-label opposite side protect both labels of $M$, one in $L\cap Y$, and in the third case one in $C_V\cap Y$. These also protect all required opposite contacts of $T,U,V$. In the second case $C_V$ crosses already via $M$. Among the other columns is a saturated partner of $T$, whose center contains the entire nine-label side. It has no last contact there, so at most four more labels need protection. The partner is distinct from $V$, since $L$ touches $M,Y$.

Both marked displays therefore exist and glue, a contradiction.

#### Two consequences for splitters of the opposite center

Keep $X,Y,M,T,U,B,D$ as in the preceding obstruction. Let $K$ be the second leaf of $U$. Since the other block of $T$ is $M$, at most one of $B,K$ meets $M$. Otherwise there would be five contacts with the centers disjoint. Thus $K\subseteq X$.

Let $h$ count the leaves of $U$ that are entire gap pairs. Then

$$
m(B)+m(K)\ge 3+h.
$$

Indeed each leaf has size at most five and needs at least its size minus two in costs, with an extra one on a gap pair. The only nonbinary projection issue at these sizes is the single three-value helper already treated by deleting a singleton fragment. The contribution from $T$ is exactly one. For each of the remaining six helpers, its contribution plus the **indicator** for splitting $Y$ is at most one, with an additional allowance of one if its gap pair is a leaf of $U$. This follows by counting active contacts, with saturated partners contributing exactly the indicator. Therefore at most four helpers split $Y$. In case of four all these bounds are attained. In particular every helper with three values on $Y$ must then be saturated with $U$. An unsaturated one would miss a leaf and be constant on the other, falling short of its allowance.

Every helper has at most two values on $D$. Indeed if it had three, its gaps would have to equal $M$ by counting at $T$, and also a leaf of $U$ by counting at $Y$, impossible. In particular at least three helpers split $D$.

**First consequence.** There cannot be a helper $V$ splitting both $X,Y$ and having all three values on $X\cup M$, with at least one of its gaps in $M$.

For $V$ cannot split $D$, since $D,X$ both split and $M$ active would give five contacts at $T$. If $M$ is wholly gaps of $V$, three contacts on $X\cup M$ require all three on $X$, again leaving just one on $D$. Hence there are four splitters of $Y$. For any saturated partner $Q$ of $U$, the center $X\cup M\cup\{b\}$ of $Q$ meets all three values of $V$. Thus $Q,V$ are saturated, since $V$ cannot miss a whole leaf of $Q$ with one gap outside $Y$. Consequently all of $Y$ except possibly $b$ lies in $C_V$. Since $V$ splits $Y$, the exceptional label $b$ is common to all such $Q$, and it lies in $G_T$ by constancy on $D$. Delete $b$ from $Y$. There are now at most three binary splitters on six labels, requiring all six to be their gaps. The remaining gap of $T$ contradicts this.

**Second consequence.** A column $V$ cannot have $G_V=B$, be constant on $X$ where active, have a different active value on $M$, and have three values on $Y$.

Indeed $V$ then contributes only one against its allowance of two, so there are exactly three splitters of $Y$ and all split $D$. The only possible unsaturated three-value helper on $Y$ is $V$, since $B$ is the unique two-label leaf of $U$. Take any saturated partner $Q$ of $U$. Its two leaf pairs in $Y$ are each constant in $V$. Its center meets at least two values of $V$, since $X$ is constant and the active member of $M$ in $V$ differs from that constant. If it met three, saturation would follow since both leaf pairs are fully active in $V$. That is impossible since $V$ has three values on $Y$, only one of whose labels belongs to the center of $Q$. Thus the pair constancy follows by four contacts.

Let $H=G_T$. The third value of $V$, absent on $D$, occurs entirely within $H$ on $Y$. If $Q$ has its center contact $b$ in $H$, its other member is paired with a member of $D$ as in the preceding seven-label bound. Hence the third value occurs only at $b$. All other saturated partners would have the same center contact by their pair constancy. Removing $b$ leaves six labels and at most three binary splitters, impossible since the other member of $H$ is a gap of $T$.

Otherwise all saturated partners have $H$ as a leaf, and $V$ groups $H$. The third splitter $S$ must distinguish $H$ by copying, so it is binary on $Y$. Take the other leaf pair $J$ of $Q$, wholly in $D$. Column $S$ cannot split it by four corners with $Q$. Thus $J$ is homogeneous. Its owners are neither $Q$ nor $V$. If both are nonsplitters on $Y$, their blocks on the opposite members intersect in $H$. If one is $S$, its block on the other contains one member of $H$, again giving an intersection. The equal-owner case was already forbidden. This proves the second consequence with the stated distinct-value hypothesis.

#### A display with opposed clades at the remaining leaf

In a joint display suppose the sides enclosing $M$ from $T$, and $B$ from $U$, respectively, are incomparable, intersect and cover all labels. Assume the former is $Y\cup M$, and the latter is $X\cup M$ or $X\cup\{p\}$ with $M=\{p,q\}$. In particular $X$ has a pendant edge in the display.

**No leaf of a displayed column can touch both $Y$ and its complement.** Suppose a leaf $L$ of $V$ does so. The columns $T,U$ do not have such leaves.

First suppose $L$ touches $M$. If $C_V$ avoids $Y$, its size forces it to equal $X$ or meet both $X,M$, already excluded. If $C_V$ avoids $X$, the size bound forces it to consist of six labels of $Y$ and one of $M$. Temporarily name that member $q$ and the other $p$, and let $y$ be the excluded member of $Y$. As $V$ splits $M$, $X$ stays together where active. It supplies at least five active labels, so $L$ cannot contain them along with $p,y$. Thus

$$
C_V=(Y\setminus\{y\})\cup\{q\},\qquad L=\{p,y\},\qquad G_V\subset X.
$$

If $B$ contains $p$, apply the three-column obstruction with $V,T,U$ in place of $T,U,V$. The two centers are $C_V,X$, the remaining pair is $L$, the leaf $M$ of $T$ meets $C_V,L$, and the leaf $B$ of $U$ meets $X,L$ while $Y$ meets $C_V,L$.

Otherwise $B$ contains $q$ and $p$ is a gap of $U$. Root at any member of $Y\setminus\{y\}$. A clade for $B$ avoiding $Y$ and one for $L$ avoiding $C_V$ must be disjoint, since the first avoids $y$ and the second avoids $q$. The first therefore contains $q$ and avoids $p$. The path between $p,q$ avoids $X$, and $B$ meets $X$. Thus the first clade contains all of $X$, giving the forced split

$$
X\cup\{q\}\mid Y\cup\{p\}.
$$

As before, the three forcing columns forbid two crossings in any other column. On the first side protect $q$ and one label of $B\cap X$, and on the other protect $p,y$. Each side has eight labels, and at most five further contacts need protection. Deleting an unprotected label on each side in turn gives both marked displays, again impossible.

It remains that $C_V$ meets both $X,Y$. It must avoid $M$ and $B\cap X$ by the three-column obstruction. Its hull crosses both of the displayed edges in the hypothesis, so $L$ avoids $X$ and can meet only $q$ in $M$, with $X\cup\{p\}$ the side for $B$. If $V$ splits $X$, the third value is supplied on $X\cup M$ by $q$, and $p$ must be a gap of $V$ since $M$ cannot also be split. This is the forbidden first consequence above. If $V$ is constant on $X$ where active, its third block touches $Y$ since it has at least two labels and only $p$ remains available elsewhere. Thus $V$ has three values on $Y$ and its gap pair must be a leaf of $U$. It misses $B\cap X$, so this leaf has to be $B$, contrary to the second consequence.

Finally suppose $L$ touches $X,Y$ and avoids $M$. Its hull crosses both displayed edges. The center must avoid $X$ by size, and the side for $B$ must be $X\cup\{p\}$, since the center cannot avoid both $X,Y$. Thus $C_V\subseteq Y\cup\{q\}$ and it has exactly six labels of $Y$ and $q$. Column $V$ splits $X$, since otherwise $L$ would contain at least five members of $X$ and one of $Y$. It follows that $p$ is a gap of $V$. Again all three values occur on $X\cup M$, contradicting the first consequence. This proves the assertion.

### Completing the exclusion

We give the remaining argument in detail. For a connected family of leaves $\mathcal A$, write $W$ for its union. Suppose its participating columns number at most seven, and choose a display of an omission containing all these columns. There is precisely one column $J$ not in the chosen display. The conclusions needed are as follows.

* Some participating center misses $W$, or equivalently $W\subseteq E_R$ for some participating column $R$.
* When $W$ is a whole component of the graph on labels obtained by connecting each leaf of every column, the participating columns display on $W$ with an additional marker in each center. Here use all leaves within $W$ as the connected family. An empty center contact on $W$ merely makes the marker a singleton in that column.

These statements suffice. Indeed the connected growth argument in the disjoint-centers proof uses only the first of them to show that no component involves all eight columns. The second then gives all the rooted component displays needed for gluing. Isolated labels can of course be adjoined at the common root.

#### Two sides needed for a failure

Use a binary display and the minimal edge sides $K_A$ defined above, each adjacent to the hull of its leaf $A$. Call a side relevant if its column's center meets $W$. If no two relevant sides are intersecting and incomparable, choose a common root outside their maximal sides. Indeed the maximal sides are disjoint and one may subdivide an edge between complementary sides. If all sides are relevant, the connected union lies in one maximal side by nesting, contrary to its meeting that side's center. Thus the first conclusion holds. For a whole component the root just chosen gives the second conclusion by restriction. All paths from retained center labels to it avoid the corresponding leaf hulls. An absent center imposes no condition on where to attach the marker.

Suppose then that two relevant sides $K_A,K_B$ are intersecting and incomparable. They cover all labels. As before put $X=C_T,Y=C_U$ for the centers of the two columns. Each of $A,B$ touches the intersection of the sides. Indeed if $A$ were contained in the complement of $K_B$, that latter edge already separates $A$ from $X$. The first edge from the hull of $A$ toward $X$ could only give a side inside the complement of $K_B$.

If $A,B$ meet, one equals the remaining pair $M$ outside the two seven-label centers, by the contact count above. Indeed some leaf of the two columns equals $M$, and neither of their other leaves can equal $M$ since the two meeting leaves already use a common member of $M$. Say $A=M$. Then $K_A=Y\cup M$ since it contains $Y$ and $M$. The case $B=M$ has already been excluded when $A=M$, so $B$ also meets $X$. The preceding display argument now applies. No displayed leaf reaches both $Y$ and its complement. The connected union $W$, containing $M$, therefore avoids $Y$, contrary to relevance.

It follows that $A,B$ are disjoint. They use the two different labels of the intersection. Thus both centers have size seven, $K_A=Y\cup M$, $K_B=X\cup M$, and $M=\{p,q\}$. Write

$$
A=A_Y\cup\{q\},\qquad B=B_X\cup\{p\},
          \qquad A_Y\subseteq Y,\quad B_X\subseteq X .
$$

Both indicated subsets are nonempty. All four leaves of $T,U$ touch the opposite center. There can be no further contact, hence $p$ is a gap of $T$ and $q$ a gap of $U$. In the chosen display both $X,Y$ are pendant sides.

We claim that any two meeting leaves in $\mathcal A$ have comparable sides, even if one side is irrelevant. Otherwise the same argument with meeting leaves gives a seven-label center $Z$ that no displayed leaf crosses, and $W$ must avoid $Z$. The display has a side of size seven or eight containing $Z$, by the forms of the two opposed sides in that argument. With $X,Y$ pendant, any side of size seven or eight is $X$ or $Y$, or one of these with one additional member of $M$. This follows by compatibility with the two pendant cuts, or by contracting their subtrees. Since $W$ contains $M$, a disjoint $Z$ must be $X$ or $Y$, impossible.

The two maximal sides $K_A,K_B$ now require some chosen leaf equal to $M$. Indeed every chosen side is contained in at least one of $K_A,K_B$. A side touching both $X,Y$ would have to be incomparable with both, and its complement, of size at least seven, would be contained in $M$. Along a chain of meeting leaves from $A$ to $B$, comparability therefore requires a side contained in both maxima. Its leaf must be all of $M$.

#### The two-label leaf on the bridge

Let $V$ be any displayed column having $M$ as a leaf. Its center must touch both $X,Y$. Otherwise it equals one of them, say $X$, and we can apply condition 1 of the three-column obstruction with $V,U,T$ in place of $T,U,V$. Thus the center hull of $V$ spans the bridge between $X,Y$. The path between $p,q$ avoids that bridge. Since $X,Y$ are pendant, this means $p,q$ form a cherry, as can be seen on the four-leaf tree obtained by contracting the two pendant sides.

Consequently each displayed column other than $T,U$ groups $p,q$. Separating them with two nonsingleton states would send both hulls along the same cherry edge. They are together either in the center or as a whole leaf. Indeed a leaf containing both and reaching $Y$ would force the column's center to avoid $Y$, since it cannot also cross the pendant cut and cannot lie wholly in $Y$. That center would have to equal $X$. Its two leaves would then meet $Y$ and both leaves of $U$ meet $X$. The contact at $p$ gives an impossible fifth, with centers disjoint. The case of reaching $X$ is symmetric. Likewise every other leaf of these columns lies wholly in $X$ or wholly in $Y$, since a leaf meeting both would force its center to avoid both pendant sides by the same size argument.

#### If the center of a column with leaf $M$ meets $W$

Suppose $C_V\cap W\ne\varnothing$ for one such displayed column $V$. We first show that a few contacts suffice to force both pendant cuts and the cherry.

Either $C_V$ already touches $B_X$ or $A_Y$, or there is a chain from one of these sets to $C_V$ inside the corresponding side $X$ or $Y$, each step joining two labels of a single displayed leaf. Indeed $W$ is connected by its chosen leaves, and only $A,B$ connect $M$ to the two sides. We may shorten the chain using any displayed leaf. It needs at most four labels including its endpoints. To see this in the case of neither direct contact, the other leaf of $V$ lies in one side, say $Y$, and $B_X$ then consists of gaps of $V$. On $X$ there are only two possible gaps outside $C_V$. On $Y$ all labels outside $C_V$ are in one leaf clique and at most one remaining gap. A shortest path to the center needs at most two labels from that clique and one gap before its last label.

Protect the chain labels, using a common label for a direct contact. On the other side protect one member of the indicated set $A_Y$ or $B_X$ and one contact of $C_V$. Thus at most four labels are protected per side. Retain $p,q$ as well.

Consider any display of the seven columns, also allowing one unprotected deletion in $X$ or $Y$. Use the original block names for surviving sets even when they shrink. We show the hulls of $X,Y$ are disjoint. Otherwise those hulls and $C_V$ have a common point by the two protected center contacts. Root there. Take the minimal clade at $M$ avoiding $C_V$, using the first edge from the $p,q$ path toward $C_V$. It contains both $A$ and $B$. Indeed the three clades for $A,B,M$ are connected by their intersections and a maximal one must contain the whole union. Neither of the first two can do this since they respectively avoid $X,Y$.

No displayed leaf can cross the edge of this clade. For $T,U$ their center hulls already cross it, since the common root is outside and $B_X,A_Y$ provide contacts inside. For every other column, the inner endpoint of the edge lies on the path between $p,q$, hence in the hull of their common block. If that block is a leaf it is $M$ itself, and any other leaf must avoid the endpoint. If it is the center the same avoidance applies. Thus the protected chain cannot reach $C_V$, a contradiction.

Now that $X,Y$ have disjoint hulls, $C_V$ spans their bridge, which $M$ avoids. The hull of $M$ cannot meet $X$, since together with $A$ it would connect $X$ to $Y$ but $A$ avoids $X$ and $M$ avoids the bridge, including its endpoint in $X$. Similarly $M$ avoids $Y$. The connected union of the hulls of $M,A,Y$ thus gives a cut isolating $X$, and symmetrically $Y$ is pendant. The cherry follows as before.

#### Projecting the two sides

Choose one deletion in $X$ and separately one in $Y$, preserving also a contact of each active block of the omitted column $J$ on the side being shortened. There is room on each seven-label side. With at most three protected labels, even three extra representatives fit. With four already protected, at least one active value of $J$ is represented since it has only two gaps.

Each deletion gives a display of all eight columns, and by the preceding argument both have the central arrangement of the pendant sides $X,Y$ and cherry $p,q$. In particular the block contacts of $J$ with these parts, including each individual cherry label, allow that arrangement on the full label set. To see why the protected representatives suffice, contract each pendant side to its attachment and keep the leaves $p,q$ distinct. For each block of $J$ the set of contacts with these four parts is unchanged. This remains true even if just one representative was retained in one of the parts. Every connection using a central edge is thus already witnessed in the deletion display. Its two marked sides are available by projecting the display which did not shorten the side under consideration.

The same projections work for the original seven columns. For $T,U$ the contacts with $A,B$ were protected. For other columns whose centers include $M$, the only possible crossing state at either side is that center and its exterior contacts survive in $M$. For a column with leaf $M$, the other leaf lies wholly on one side. A crossing center contact could be lost on the shortened side only if that other leaf lies there too, since otherwise at least five labels of the shortened side originally belonged to the center. In that event the unshortened side is constant where active, so its marker can be assigned the center value freely.

Hence the two marked sides, joined with the cherry as the third branch, display all columns. The central arrangement for the original seven is the one in the chosen display, and for $J$ it is certified by the preserved contacts. This contradiction proves that **every displayed column with leaf $M$ has its center disjoint from $W$**.

#### Rooting the component in the remaining case

There is at least one such column, so the first required conclusion holds. When $W$ is a whole component, use the original display restricted to its labels on $X$ and on $Y$, retaining their respective attachment edges. On the $X$ branch put $p$ just outside its attachment, and on the $Y$ branch put $q$ in the same way. Join the two resulting branches at a root and put the center marker there.

For $T$ the leaf $A$ stays on the $Y$ branch with $q$, away from all center contacts on $X$ and their paths to the marker. Its paths within $Y$ are the same restrictions of the old paths to $q$, so the other leaf remains disjoint. The check for $U$ is symmetric. For any column with $M$ in its center, old center contacts on either side could already reach the attachment edge since they connected to $M$. All its leaves are internal to those sides. Finally a column with leaf $M$ has no center contact on $W$. The new path between $p,q$ is outside both side subtrees and avoids its other leaf. Its center marker is a singleton. This gives the second conclusion and completes the exclusion of eight ternaries on sixteen private gaps.

## Conclusion

The two profiles at c ≥ 7 have both been excluded. This proves the two-binary lower bound for an eight-column minimum at sixteen labels. It leaves the profiles with fewer nonbinary columns and the other label counts to separate arguments.
