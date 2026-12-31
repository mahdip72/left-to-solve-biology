# Five nonbinary characters at sixteen taxa, short and private cases

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

Consider a finite family of characters with at most five states each. Suppose all subfamilies of at most seven characters display, yet the entire family does not. Minimize the number of characters, then the number of taxa, then the sum of the state counts. We work with eight characters on sixteen taxa in this minimum.

**Result.** Suppose exactly five characters have at least three nonsingleton states. Then all eight have exactly five states. Moreover, either

* the block counts are $4,3,3,3,3,2,2,2$, or
* they are $3,3,3,3,3,2,2,2$, and at least one ternary singleton is also a singleton in another character.

We exclude the loss of a state and the full case in which all ten ternary gaps are private. We do not claim a new lower-bound example or exclude the two possibilities just listed.

## Background

The notes [R](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md), [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md), [desk 23526](https://github.com/mahdip72/left-to-solve-biology/blob/7e315a23e72a1e66ae298dee6b4244083fe68645/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-8.md) and [desk 23535](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md) restrict the minimum to eight characters and thirteen through sixteen taxa. At sixteen taxa [desk 23627](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md), [desk 23629](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md), [desk 23649](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md) and [desk 23656](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md) leave four or five nonbinary characters, with at least one four-block or larger character in the case of four. These are candidate results for review.

In this series we use prior work by 0thomas, greenpendulum, mettavector and Alex-Bouchet, the rooted tests by ururk in [PR 358](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/358) and the method of private mergers by TanmayPatil-1 in [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478) §15. We do not use the seven-character arity claim or the five-state bound in that PR.

## Terminology and estimates

A display is a tree with the taxa as leaves on which each character has disjoint state hulls. Columns are characters, labels are taxa, a block is a nonsingleton state, and a gap is a singleton. A binary has two blocks and a ternary has three. Nonbinary columns are also called coordinates. A gap is private when its label is a gap in no other column. The owner of a private gap is its column. Each label has at least one gap, by [M §1](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#1-the-graph-at-a-private-gap). Here M denotes Part M of R. Each binary needs a shared gap by [M §13](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#13-gap-count). We write sets additively for disjoint unions. The restriction to a proper set of labels displays. An omission drops a column, a deletion drops a label. All single omissions display.

A taxon-minimal essential obstruction fails to display, but every omission and every deletion displays. Write E for the total number of blocks over two per column, and e for the total gap count over one per label. Thus E+e is the number of states across all columns less twice the number of columns and less the number of labels. We use the [private merger bound](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#a-five-omission-bound-for-private-gaps), [Part A of the seventeen-label note](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-framework), and the [weak test with a companion](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa). The term weak refers to a necessary assignment test on the separate blocks of a column before imposing the order for its away blocks.

## Guide to the proof

The argument uses [Part I on five ternaries](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#i-five-ternaries), [the split estimates at sixteen labels](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#result-for-seven-columns) and [the test for a single undecided label](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#a-split-with-a-single-undecided-label). A binary has full size when it has three gaps, and a ternary has full size when it has two. The clean condition on a full ternary requires both gaps to be private.

| Question | Where to start |
|---|---|
| What can lose a state? | [Gap profiles](#five-nonbinary-columns-on-sixteen-labels) |
| Could it be a ternary? | [A ternary with a single gap](#one-ternary-v-with-a-single-gap) |
| Could it be a binary? | [A binary with only two gaps](#a-binary-i-with-only-two-gaps) |
| What does the finite check cover? | [The rank argument](#one-extra-dimension-in-the-clean-five-ternary-case), [three different splits](#three-distinct-pair-splits-on-a-triangle), [a pair of rank two](#one-rank-two-pair) and [code](#appendix-replay-programs) |
| What if every gap of a ternary is private? | [Full clean ternaries](#five-full-clean-ternaries-and-three-full-binaries) |

## Five nonbinary columns on sixteen labels

Use the eight-column minimum, notation and admission caps of [the seventeen-label note, Part A](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-framework). In particular all binary columns have gaps and at least one shared gap each. We use [weak passage with a companion](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa), [the seven-column bound](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#result-for-seven-columns) and [the one-undecided-label test](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#a-split-with-a-single-undecided-label). References to I are to [Part I of that note](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#i-five-ternaries).

There are at most nineteen gap incidences. The excess is at least two since three binaries need shared gaps. Thus the deficit from nineteen is at most one. At deficit one, there are four full ternaries and either a fifth ternary with one gap, a four-block column with one gap, or a fifth full ternary with one binary shortened to two gaps. The shared labels have exactly the three incidence patterns of I.

* A common gap of all three binaries.
* Two different shared binary gaps on two different pairs of binaries.
* A shared gap of two binaries and another gap shared by the third binary with one nonbinary column.

Here a full ternary has two gaps. Call it clean when both are private. Let X be the labels active in all the nonbinary columns. A cell is a set of labels of X with the same complete signature. The following arguments exclude all three distributions for a shortened ternary or a shortened binary. Only the last part of the shortened-binary argument uses a finite check.

## One ternary V with a single gap

There are seven members of X and the ternary gap sets are disjoint. Every cell containing a private binary label lies in that binary's gap set. Indeed the path argument of [the three-ternary proof](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#mixed-cells) works verbatim except that the equality check for the order of two size-four blocks is immediate. At least eight labels have no binary gap. In the tie the root block fills the six binary gaps of the principal pair and the short interval consists of binary gaps, so the other away block contains a label with no binary gap. The two distinct end contacts in the interval cannot both be gaps of a third ternary. Thus the obstruction would require a common gap of two ternaries. We also use [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair) with the assignments of [the weak test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa). With three binaries at most one cell has a same-owner private pair.

If a ternary block crosses a binary i, a different block containing a private gap of i lies entirely in $G_i$, by the five-omission bound. For a clean full ternary the same holds for any gap of i. Indeed the crossing and a further active contact give three witnesses. In the seven-column mobility construction the two private gaps of the deleted ternary give $E(K)\le5-1-2=2$, impossible by the seven-column bound.

### Forcing through a second block

Suppose p and q are active on opposite sides of a binary i and agree in each of two ternaries T and U. Let x be a private gap of i and z another gap of i, shared with at least one further column. Suppose T is full and clean, a block different from the one on p,q contains x,z, and in U a block different from the one on p,q contains z and a label a active in i. This is impossible. We allow a third gap of i in either of the blocks on z, and p,q need only be active in these three columns.

In all five joint omissions the two blocks on z avoid the separating edge of i. Hence x is forced to the side of a. All other i-active members of the U block on z give the same side. These are the only five admissions by the private cap. Remove T and merge x into that side. The new seven columns are incompatible. A column-minimal failure can omit at most U in addition, by the five admissions. In a taxon-minimal restriction K only p,q,z and possibly a can have been lost, the last only if unique as an active contact. Every other original single-label deletion still allows the merger or deletes x.

First keep all seven columns. The merged x and the two private gaps of T have become uncovered, except that a could be a lost private gap of T. Each uncovered survivor needs a new singleton and costs a lost block. Thus $E(K)\le2$. Before restriction $E+e=3$, counting the five-state T and the merger removed from the original 39 states. The only possible loss lacking a gap is a. Thus $E(K)+e(K)\le4$, contradicting the seven-column bound unless all four labels are lost. In that case z also loses at least two singleton states, giving $E(K)+e(K)\le3$. Further, the U block on z has at most the third i gap left. Its loss provides no singleton at x or a private gap of T, so $E(K)\le1$. This contradicts the all-binary or [one-ternary bound](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#one-nonbinary-column-in-a-smaller-obstruction) on twelve labels.

If U too is missing then K has at most three ternaries before block losses. Again x and at least one T gap need new singleton states, so $E(K)\le1$. The sum $E+e$ before taxon restriction is at most one since U had at least four states. Among possible lost labels only a can have been uncovered. Thus $E(K)+e(K)\le2$, again impossible on at least twelve labels. This proves the assertion.

### Saturated pairs

All pairs with a private gap each satisfy the double-star conclusion of [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#connected-ternary-pairs-at-sixteen-labels). Here and below saturated means five occupied contacts. The same conclusion holds if V has just a shared gap and no private one. For clarity take U full and clean opposite such a V. The V leaves cannot contain U gaps by the private cap. If V has degrees 2,2,1 and U degrees 3,1,1, one V link is vacant by the terminal-cut argument of that proof. At least one U leaf and the V leaf give repeated contacts. If U has degrees 2,2,1 there is a vacant U link since V has just one gap, and again two repeated contacts suffice.

The only possible shortfall is a path

$$
V_1-U_1-V_2-U_2-V_3-U_3
$$

where the V gap lies in $U_3$ and only the $V_1$ contact is repeated. Use the fixed split at $U_1$. It also persists after losing the sole $U_1,V_2$ witness. Then $U_1=V_1$ and the remaining four block hulls form a connected union avoiding that common hull. Thus at most three labels can be discarded, all active in U,V. The full-split cost again gives a contradiction. This proves the double-star assertion. Whenever one column is full and clean, an opposite shared gap in a leaf of that column is also impossible. Its forced merger has at most three sole contacts to protect since both leaf blocks of the other column are repeated. Use mobility as above.

### A separator with two private gaps

Suppose binary i separates two labels of a cell F and has gaps $x,y,z$, with x,y private and z shared. Neither x nor y is in F. If x,y have different signatures then, up to names, some T has

$$
T_x=\{x,z\},\qquad y\in T_F .
$$

This follows by private confinement in the distinguishing coordinate. In any U with y outside $U_F$, the block $U_y$ contains x. The alternative pair $\{y,z\}$ gives four intersections with T using a label of F. In particular if z is active in U and $U_y$ omits z, then z cannot be in $U_F$ either, by the same four-intersection test.

In every coordinate where z is active it agrees with x. Indeed if separated in R, then z is outside $R_F$ and $R_z$ contains an active label of i. Otherwise the preceding four-intersection tests apply. Hence R cannot be full clean. If T is full clean the preceding two-block force applies directly. Otherwise T,R are the only two possible exceptional ternaries. In particular the distribution is the third one, z is a complete label, and the nonclean two-gap ternary shares a gap with the third binary k. Call the other binary sharing z with i the column j. If $y\in R_F$, take a coordinate W with y outside $W_F$, possible since y is private in i. It is full clean, so the argument just given forces $W_y=G_i$, and W,R give the prohibited two-block force.

It remains that $R_y=\{x,y\}$. The contacts of T,R at x,y,z and a member of F are distinct. The block $T_x$ has degree two, so a fifth contact is impossible. Hence the remaining T block is precisely the gap set of R. Therefore R has two gaps s,t and T is the shortened ternary, with gap v. Also $R_z=\{z,v\}$, since any additional T-active member gives a fifth contact. Write D for the complement of x,y,z,v,s,t. We have the exact table

$$
\begin{array}{c|ccc|c} &\multicolumn{3}{c|}{\text{blocks}} &\text{gaps}\\ T & xz & st & D+y & v\\ R & xy & zv & D & s,t . \end{array}
$$

The three remaining ternaries W all have x,y,z together with F. Otherwise the off-F differences, confined to the gaps of i by clean mobility, form a pair or triple. A pair other than x,z gives four intersections with T, and a block containing x,z gives the prohibited two-block force with R.

Each W also groups v with x,y,z. Otherwise it has four contacts with R at x,z,v and F, with $R_z$ of degree two. Its last block is therefore s,t. But T,W would then force a full split isolating s,t. Their other block hulls form a connected union, with contacts at x,z, on F, and at a member of $W_v-\{v\}$ in $D$. Only the last of these three contacts might be lost on one deletion. All the possible losses are active in T,W. This contradicts the [full-split cost](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#cost-of-a-full-split).

Both j and k keep x,y together, and k keeps z and v with them. Indeed their private gaps are in D together with active labels of each binary. Thus none of the three blocks $T_x,R_x,R_z$ can cross either binary cut, by private confinement. If j keeps x,y with v as well, omit T and move x,y,z next to v, placing x,y together as a cherry disjoint from the z,v path. This is valid in every remaining column and gives the placement of x already forced in the five joint omissions, impossible.

Thus j separates x from v. In a display deleting y the hulls of $x,z$ and $z,v$ meet and both avoid the hull of D. Since the j cut separates x,v, D is constant on its active labels of j. It cannot lie on the v side. Indeed with a j-active $d\in D$, the two quartets $xy\mid dv$ and $xy\mid zv$ from j,R imply $xy\mid dz$, contrary to $xz\mid dy$ from T. To see the implication, both paths to v avoid the x,y path and meet at v. Thus D is on the x side. The other j block contains v and at least one of s,t. It contains both since $T_{s}$ cannot cross j by the same private confinement.

In the display deleting y retain a separating edge of j on the x to v path. Subdivide this edge and attach y,x,z in that order from x toward v, removing the old leaves x,z. The old path from $d$ to x in the first j block reaches the projection of D on the x to v path, which is before the chosen edge. Thus the path extending D to y misses the s,t hull in the opposite j block. In T this extension also misses the new x,z path. In R the paths joining x,y and z,v are disjoint and miss D. In j put the cut after x, and in i every moved label is a gap. Every other retained column already had x,z,v together, so its hull used the chosen edge. This constructs a full display, a contradiction. This finishes the proof that x and z agree in every ternary where both are active.

### The third distribution has seven different signatures

First consider a separator i with its two private gaps x,y in distinct cells. Use T as above. Some other binary h must separate x and z by copying. Its two private gaps a,b lie in the third block $T_*$ and that block is confined to $G_h$. Indeed $T_x$ crosses h and $T_F$ contains y active in h. Both private gaps of the remaining binary are in $T_F$. It follows that no binary separates a pair inside $T_*$. The binary i already crosses $T_F$, h is absent there, and a crossing by the remaining binary would pin one of its private gaps in $T_F$, which has at least nine labels. Thus a,b have different signatures.

Take U with y outside $U_F$. If z is active there, the agreement proved above gives $U_y=G_i$. Its crossing of h forces a,b together in a third block confined to $G_h$, since at least one member of F is active in h. The two blocks $T_F,U_F$ are constant and agree in h via y. By disjointness of ternary gaps they cover all h-active labels except x,z. This leaves just one label on the other side, impossible.

Thus z is a gap of U, $U_y=\{x,y\}$, and h and the remaining binary share a complete gap r. The block $T_*$ is constant in U. Otherwise both $U_F$ and the third U block meet it. Then $U_F$ connects the blocks on y and $T_*$, and $U_y$ connects the two blocks on x and y. This gives five contacts and a degree-two vertex. Hence a ternary W distinguishing a,b is different from T,U and groups x,z. By private confinement we have, after naming,

$$
W_a=\{a,r\},\qquad b\in W_x=W_F .
$$

Indeed $W_x$ crosses h, and contains the private gap x of i together with b active in i, proving the last equality. If r were in $T_F$, use a,b,r and an F label for four intersections of T,W. Hence $r\in T_*$.

No ternary separates a,r. In T and U this is already proved. In every other ternary R, x,z agree and cross h. A confined pair differing from $\{a,r\}$ outside $R_x$ would give four intersections with W using x. If r is outside $R_x$ in a block with an active h label, apply the two-block forcing result with binary h and opposite witnesses x,z, using the full clean one of T and W for its first ternary. At least one of them is full clean, since U has the shared gap and there is just one shortened ternary. Thus a,r cannot be separated at all, contradicting copying.

There is therefore no separator whose two private labels are in different cells. A private pair would require just such a separator by the paired-owner lemma. With no private pair every binary is unpaired, hence no cell has a separator. A cell with a private label and any companion requires one by copying. Only one complete label is nonprivate, proving the assertion.

### Separators in the first two distributions

All binary gaps are now complete. Take the nonsingleton cells as vertices. A vertex with a private member is called marked. It is contained in its owner's gaps and requires a binary separator.

Any binary i separating a cell F contains a vertex in its gap set. For two private gaps this follows from the separator argument, whether they agree or not. For one private gap x and shared gaps z,w consider the off-F differences of the three gaps over all ternaries. Some difference contains x. Choose such a block, which must be confined, say containing x,z. The only way to distinguish x,z while both remain in confined difference blocks or in the block on F is by two different pairs, impossible by four intersections. In more detail, if the chosen block is the whole triple, all confined differences are nested, since two distinct pairs give four intersections. Choose a smallest nonempty confined difference. It has at least two labels. When there is a nonconfined difference meeting $G_i$, it is in V and contains only shared gaps of i and active labels. Every label of that difference which also belongs to an off-F block containing x in a full coordinate would give the prohibited two-block force. In that event choose any full off-F block containing x. It must be a pair avoiding the nonconfined difference. Such a full block exists if x differs in a full coordinate. If x differs only in V, its V block is a confined pair avoiding that difference instead. In either case that pair is kept together in every coordinate by nesting. Thus there is always a whole cell of size at least two contained in $G_i$. It is unique by the three-gap capacity. Draw an arrow from it to F.

When every vertex is marked, each vertex has indegree at least one and outdegree at most one, since only its private owner can send. Hence all arrows form cycles. A triple with two private labels needs at least two separators. A triple with one private and two shared labels needs both the other binaries to separate its private member from its two companions. Thus the cycles use pairs only. A distinguishing coordinate on a cycle changes at every preceding arrow since at the source its block is confined to the three gaps of the sender and cannot contain another vertex. Thus a three-cycle would have all three blocks confined, covering at most nine labels. Only transpositions remain.

For a transposition write A,F for the pairs and i,j for the respective owners. A third gap v of i is outside F since i separates its two labels. If in some distinguishing coordinate T the block on A includes v, then there exists a distinguishing coordinate U omitting v from this block. Indeed some U separates A from v since A is a pair. If U groups A and F, the block of v in U is nonconfined, making U the shortened ternary and T full clean. In this case v must be shared, by private confinement, and T,U give the two-block force at a private member of A. Thus U distinguishes the pairs as asserted.

The large third blocks of T,U overlap and lie on one side of j since A crosses j. They cover all labels outside $A\cup G_j$. In checking the possible exception v, if v is active in j then it lies in the third block of U, since both small blocks are confined. This leaves just one member of A on the other side of j, impossible. Therefore every distinguishing column has blocks exactly A and F. Neither third gap can be private. Otherwise wherever it differs from the separated cell its block is confined and must include the private pair or a private member of the source cell, forcing the whole cell to belong to that block. This would give a distinguishing column with that third gap attached, just excluded.

A transposition of two private pairs is already forbidden. In the first distribution a shared label cannot even be in a marked vertex, by copying. In the second distribution the only possibility left, up to names, is

$$
G_i=\{a,b,z\},\quad A=\{a,b\},\qquad G_j=\{x,w,z\},\quad F=\{x,w\},\qquad G_l=\{c,d,w\}.
$$

Here z lies outside the two pairs. The binary $l$ cannot separate A since it has no vertex in its gaps. It keeps x with a,b. Otherwise its block of a,b crosses j and its block on x must be $\{x,z\}$ by private confinement. Choose a ternary U distinguishing c,d, which have different complete signatures because A already uses the one possible same-owner private pair. Every ternary distinguishing A from F has c,d in its large block, so U groups A and F. Its block containing a,x crosses $l$. By private confinement either of c,d outside this block would have to lie in a block contained in $\{c,d,w\}$. Since w is already with x, this would pair c,d. Thus c,d are both in that crossing block, contradicting the choice of U.

In any distinguishing T the large block lies on one side of each of i,j. Thus after naming, the small sides are one member of F with a nonempty set L of T gaps, and one member of A with a nonempty set M of T gaps respectively. There cannot be another distinguishing coordinate because its gaps would be disjoint. We have $L=M$, by the usual private-pair test. Otherwise at least three corners are occupied by these sets and the common large block. The missing one can be filled by assigning one of a,b in i, as j separates them. Both assignments occur retaining j, by a passing admission and a deletion of the companion without losing any original corner. This is impossible. In a display omitting **i**, relocate the four leaves along the j edge, in the order of the two A labels and then the two F labels from the small side, putting the small-side label first in each pair. The two cuts inside the two pairs now work for j,i by $L=M$, with z a gap of both. Every other ternary except T already groups the four and used the j edge through a,b. So did the block of l on a,b,x even though w is a gap there. The two T pairs now have disjoint paths avoiding the large block. This gives a display.

We have proved distinctness except possibly when there is an unmarked vertex. This requires the second distribution and the notation

$$
G_i=\{x,z,w\},\qquad G_j=\{a,b,z\},\qquad G_l=\{c,d,w\},\qquad F=\{z,w\}.
$$

There can be no other repeated cell except one private pair, say a,b. Only i can separate this pair since l has no vertex in its gaps. Then some ternary block equals $\{x,z,w\}$. Indeed x must differ from a,b in a coordinate, and this block is confined and includes z,w.

### The two shared labels cannot form a cell

Use the graph proof of I, with the following details and changes for sixteen labels. A deletion denies the pair if it admits no cherry of z,w. At least two column deletions deny it by the full-split bound, and neither j nor l does by copying. In every denying display the l cut and then the j cut must be strictly on the z to w path, in that order. Otherwise the two desired sides overlap, or the cuts can be separated by subdivision, permitting a cherry there as in I. Thus every ternary away block, meaning a block outside its root on z,w, is monochromatic on its active labels in each of j,l. This follows even for the shortened V. A contrary crossing would prevent every denial retaining that ternary, whereas there are at least two different denying omissions.

Use 0 for the side of j containing w and of l containing z. Write $\Omega$ for the ten labels active in both. Only regions $10,11,01$ can occur there, by the path order. In fact not all three occur.

To show this suppose all three occur. A private gap of either binary cannot be in the leaf block of the other, by the private cap. Thus a,b are in side 1 of l and c,d in side 1 of j. The label z in the l leaf is forced to side 0 of j. Remove l and merge z there. The modified seven-column family is incompatible by the merger cap, and every six display. In a taxon-minimal restriction K only sole witnesses of the three corners can be discarded, hence at most two labels, all in $\Omega$. Both c,d must gain singleton states. Thus $E(K)\le3$, and $E(K)+e(K)\le3$ by the retained state deficit and the merger. The seven-column result implies $E(K)=3$ and $e(K)=0$. All four binaries have gaps, including the two former ternaries providing new singleton states. The other two retain at least one each since only two labels have been lost and a,b survive. Hence at least two labels must be lost by the [seven-column three-ternary bound in I](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-seven-column-bound-for-three-ternaries-and-only-private-gaps).

Therefore two corners are singletons. Choose names j,l so that one of them, r, is in 01. The other, s, is in either 10 or 11. Use the preceding argument deleting l with these names. To provide singletons at c and d there must be two distinct ternaries having respective blocks $\{c,s\}$ and $\{d,s\}$, since an away block containing either cannot contain r by its j value. In each of these columns the root containing z cannot contain any label of side 1 of l. Such a crossing would pin its private gap c or d using the contact s in the other block. Thus a,b are both in the third block, and r if active is there too. That is impossible. The large corner supplies a j-side-1 contact, either in the third block with r, contradicting monochromaticity, or in the root with w, pinning a via r. Thus r is a gap in both ternaries, a contradiction.

#### The deletion graph

Write $L=\{a,b,c,d\}$. Make $\Omega$ a clique and add all ternary away cliques on $\Omega\cup L$. This graph is connected. The proof in I applies unchanged. Specifically a component confined to L gives a cherry with identical signatures by restricting a joint ternary display to that component and z. Any such private pair has an away clique with x, which is in $\Omega$.

At least one of the regions is empty of $\Omega$. The following consequences are exactly those of the [denial and cut-vertex arguments](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#displays-without-the-pair) in I. They use the just established monochromaticity, disjointness of gaps and exclusion of a fifth contact when a degree-two vertex occurs. They allow a shortened ternary. In particular whenever an entire block is forced to equal an opposite gap set it has size at least two, so the opposite column is full.

* A private vertex in a region containing no surviving member of $\Omega$ is disconnected from $\Omega$ in the deletion graph. Each retained away clique stays in one interval. In the outer case some fixed nonempty set of private vertices must lie in the empty outer region when they survive. In the middle case a denial disconnects at least one of each of the two owners' private labels. Otherwise the two cuts could be made to coincide, permitting the cherry. In particular deletion of i cannot deny, and at least two ternary omissions deny.
* Let D be all pair-denying taxon deletions outside z,w. Each such vertex separates surviving private vertices from $\Omega$. Use the usual ordering of cut vertices away from $\Omega$, saying a vertex lies below another if separated from $\Omega$ by it. No two private vertices one below the other can have both remaining private vertices below the latter. The proof in I uses only the two-link exclusion just recalled, on the four private vertices and z.
* Thus $|D|\le3$. In the outer case D is a chain with at most one member in $\Omega$. In the middle case $|D|\le2$. If D contains exactly one exterior label $r\in\Omega$, every other member is below r. In the middle case this follows since disjoint branches would require at least two private vertices below r and another three in the other branch counting its private cut vertex. If D has two exterior labels, they are in the middle case and have disjoint pairs of private vertices below them, one private vertex of each owner per pair.

#### Accounting for the shortened column

Identify z,w as a marker m, keeping the active value where only one is active. This gives fifteen labels with one initial gap each, including m in i. If a root shrinks to a singleton, count the loss of its block separately. It cannot cover any other label. For any denying ternary omission take a column-minimal incompatible subfamily of the marker table after that omission, then a taxon-minimal restriction K. This works because a marker expands to the cherry and the cherry contracts to the marker. It retains m, loses only members of D, and must retain all three binaries. Let q count the missing ternaries, let $\epsilon=1$ if V is missing and zero otherwise, and let s count the lost labels which were gaps of missing ternaries. Then $s\le2$.

The singleton cover applies even if more than one column is missing. For six columns use ordinary component growth. With at most five there are at most two ternaries. An uncovered label would give a weak conflict on the other labels by connectedness. Its minimum support has at most nine labels, since $m'\le6$ requirements, at most two assignments if $m'=6$, and otherwise at most $2m'-1$ labels. This contradicts minimality on at least twelve labels. Here $m'\le6$ uses the active clique bound on any noncut assignment.

There are $2q-\epsilon-s$ uncovered survivors and only $5-q$ ternaries before restriction. Counting states, or charging each such survivor to a block, gives

$$
E(K)+e(K)\le5-3q+\epsilon+s .
$$

Thus $q\le2$. For $q=2$ the bound is at most one unless $s=2,\epsilon=1$, when at least thirteen labels remain. Both cases contradict the six-column all-binary, one-ternary or [two-ternary private bound](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#two-ternaries-without-repeated-gaps). Hence $q=1$. For any denying full ternary at least one of its gaps belongs to D unless all three possible losses occur, by the seven-column result. At least one full ternary denies.

#### At most one exterior cut vertex

There must now be an exterior cut vertex r. If there were none, losing three labels would require three private cut vertices above a fourth private label, which was excluded. Suppose there is just one exterior cut vertex r.

Every full denying ternary T has a gap at r. Otherwise the restriction must lose three labels. We are in the outer case with $D=\{r,B,C\}$ a chain above a private vertex $a_0$ in that order. The bound on $E+e$ is two, so on twelve labels $E=2,e=0$ by the all-binary and one-ternary bounds. Both available block losses must give singletons at the two gaps of T. Now take a shortest path from r down to C through B. Any away clique supplying an edge of this path is confined to r,B,C and at most one spare private vertex. Another exterior label would bypass r, and including $a_0$ would bypass C. Such a clique loses a block upon deletion of r,B,C and cannot supply a singleton at a gap of T. Thus all these edges would have to be supplied by T. But the two edges at B cannot lie in the same clique of a shortest path. This proves the assertion.

There is exactly one full denying column T with gaps r,u and the other denial must be V, with gap v distinct from r. Whenever a gap u of a denying ternary is not r, there is an entire ternary block $\{r,u\}$. Indeed u survives and must gain a singleton. It cannot be in a shrinking root as m survives, nor in a shrinking binary block by essentiality. Every lost label besides r lies below r and so has no away edge to u. This proves the assertion.

Choose an away block W through r and a private member a below r, using the first step of a path down from r. It contains no other exterior label. We use two observations.

1. If $\{r,u\}$ occurs in R and u is a gap of another ternary missing r, then R cannot deny. In fact u is active in W. The contacts of R,W at r,u,a,z are distinct, with the pair block of degree two. If a is in the root of R, the remaining R block is exactly the gaps of W. Otherwise it contains a, and all of its W-active members lie in the W block on r, since a fifth contact is impossible. In this latter case the remaining R block has no exterior label since it meets a below r and avoids r. Thus it is contained in the W block on r. In either case deleting R does not disconnect the graph.
2. Suppose two such exact blocks $\{r,u\},\{r,v\}$ occur in R,S with all three labels active in both columns. The four contacts at r,u,v,z already include a degree-two pair block. Therefore every other jointly active label is in both roots. In particular a is in the root of R and the remaining R block equals the gaps of S. If u is active in W this contradicts the same four-contact argument of item 1, which puts this remaining block in the gaps of W. Here S and W are distinct since their blocks on r differ.

Apply item 1 to the column R of the exact pair r,u. It cannot be V. The column S of the pair r,v cannot be T since T misses r. Thus item 2 applies, a contradiction.

#### Two exterior cut vertices

Let these be r,s in $\Omega$, with a pair of private vertices below each. For r name the pair $a_r,b_r$. The graph needs the exact pairs

$$
A_r=\{a_r,b_r\},\quad B_r=\{r,a_r\}, \qquad A_s=\{a_s,b_s\},\quad B_s=\{s,a_s\}
$$

as away blocks, after naming. Indeed no away clique touching either vertex below r can leave its pair except through r. In the deletion of r both private vertices must be in the middle, active in 1 in their respective binaries. Since r is an outer label it can join only one of these vertices, by monochromaticity. Connectivity forces both indicated pairs and excludes all other away blocks on this branch. The same holds below s. On the private vertices these paths describe the entire graph.

A denial must remove a B edge or remove both A edges. The second option alone is impossible. Otherwise one column H has both A pairs and r,s must be its two gaps. Indeed if r is active it is in the root, giving four intersections with a column of $B_r$, using z and the three labels $r,a_r,b_r$. In that latter column the other away block cannot be $A_s$, since the denial lost that edge. If it is $B_s$, the two A pairs in H have degree two with five contacts, impossible. Otherwise this other away block is exterior and meets H's root since r is already used. This again gives five contacts, with $A_r$ of degree two.

Thus there are precisely two denying columns, each carrying a unique B edge. Call them R and S respectively, choosing S full. Each full denial must lose a gap in $\{r,s\}$ by the bound on $E+e$ and the loss of at most two labels. Therefore r is a gap of S, and s is a gap of R if R is full.

Let $R',S'$ be their other away blocks. We show they are both wholly exterior. If $R'=A_s$ and $S'=A_r$, the two private pairs and z already give five contacts with degree two. If $R'=A_s$ alone, the contacts on $a_r,a_s,b_s,z$ give four, with $R'$ of degree two. Thus $S'$ lies in the gaps of R, impossible since R is shortened or has its gap s already in $B_s$. The reverse case is identical, with r a gap of S. This proves the claim.

Now take the column H of $A_r$. It differs from S, so r is active there. It cannot be in the root by four intersections with R. The contacts at $r,a_r,b_r,z$ of H,R are distinct with a degree-two block. Thus $R'=G_H$. In particular every member of $R'$ is active in S. The pair R,S has contacts at $a_r,a_s,z$ and cannot be saturated since r is a private gap of S in the R leaf $B_r$. Each of $R',S'$ has an active contact, using for $S'$ the same gap bound as above. Thus their only active contact is with each other. We obtain

$$
R'\subseteq S',\qquad |S'-R'|\le1 ,
$$

since R is shortened or its gap s is already in $B_s$.

The complementary four hulls of R,S form a connected union by the contacts at $a_r,a_s,z,w$. They avoid the hull of $R'$, and together cover all labels outside $S'$ by disjointness of gaps. Thus these two columns force the split between $R'$ and the complement of $S'$, with at most one undecided label. Only $a_r,a_s$ need protection against deletion. Equality of the two blocks contradicts the full-split cost directly. Otherwise apply the [partial-split test](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#a-split-with-a-single-undecided-label) with $b=3,\lambda\ge1$. Both columns have at least four states. The one undecided label is a private gap of R and R has no spanning block. The required competition is impossible. This proves distinctness of all seven complete signatures in the second distribution too.

### Finishing by the rank argument

We have seven distinct complete signatures in all three distributions. The next argument excludes the first two and excludes the third whenever all saturated pairs put each opposite gap in the center. This last requirement already holds when the shared ternary gap belongs to V. In the third distribution with a different shared-gap owner H, it only needs checking for the position of that gap in V when V,H are saturated.

Use the graph $\Gamma$ of unsaturated pairs from I. Under the stated center requirement it is connected. Here are the precise checks for the peripheral-component proof of I. In the first two distributions choose V as root. In the third choose the ternary owning the shared gap as root. For a peripheral component $\mathcal A$ chosen as in I, let L be the union of the exteriors of its members toward the root. The center and minimality arguments use only the double stars and center placement. Thus every outside column among the five ternaries is constant on L, every member of $\mathcal A$ is constant on the complement, and every binary gap in L is complete.

If a binary i splits both sides then every member of $\mathcal A$ has its center crossing i. In each full member every off-center block meeting $G_i$ lies wholly in $G_i$ by clean mobility. All such blocks are nested, by four intersections with a common exterior witness on the complement of L. A smallest one would give equal complete signatures unless V belongs to $\mathcal A$ and distinguishes its members. In this latter case each binary has only one shared gap. An off-center V block through a private i gap is likewise confined and can be included in the nesting. If the smallest confined block is split by a nonconfined V block, the former block belongs to a full ternary and includes a private i gap and the shared gap, which lies in the latter block with an active i label. The two-block force with p,q chosen outside L excludes this. Thus no such confined block occurs.

Consequently all leaf blocks of the component have active i contacts. Both leaves of a given ternary take the same side of i by the [two-link exclusion](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#two-active-binary-links). Indeed i has disjoint gaps from that ternary, and in the shortened case there is at most one shared i gap. All gaps of this ternary are private, hence on that same side by the connected incidence leaf test. Each exterior is therefore monochromatic in i. Adjacent members have intersecting exteriors. At least one is full and its exterior contains no i gap, so their active sides agree. This contradicts the split of L.

We can now glue as in I. A private ternary gap gives a marker on L. There is also one outside L. The only possible exception would have just V outside, with its only gap shared. In that case all members of the component choose the same center in V. A V leaf would consist of at least two complete labels identical in the component, contrary to distinctness. Thus both markers are available, proving connectivity.

The five full state spaces modulo constants now have total dimension $4\cdot4+3=19$, and their sum on the sixteen labels has dimension fifteen by distinctness and the edge-difference proof of I. Hence the kernel again has dimension four. The spanning-tree proof in I applies without change. In particular every maximal clique C of $\Gamma$ of size at least two has a whole-state split $\sigma$ of weight $|C|-1$. These weights sum to four. Each column outside C among the five has a saturated partner in C and has its entire exterior in one side of $\sigma$.

Both sides of $\sigma$ have at least two ternary gap labels. To check the one change here, suppose side D has at most one. All full ternaries outside C are constant on D. If V is in C or is constant on D, use the cherry proof of I. Otherwise V is outside C with its sole gap in D. For each saturated partner in C, the entire V exterior lies in D, determined by that gap. The V center chosen by each such partner contains the complement of D, so is the same. Thus each V leaf consists of complete labels, constant in every column except possibly one unsaturated neighbor of V in C. There is at most one such neighbor by the block-graph conclusion of I. This neighbor would have to distinguish labels in both V leaves. That gives two degree-two links. The V center also has an active contact since the other four ternaries have all eight of their gap labels outside D. This is a forbidden saturation. This finishes the marker check.

At most one ternary gap is nonprivate. The two private markers therefore imply, by gluing as in I, that each clique split is crossed in both blocks by some binary. For any completion of that binary in a display with the five ternaries use $m,r,z$ as in I. The sum of the two restricted rank surpluses remains $5-m$, since $19-(16-2)=5$. Thus again

$$
m+r\le1+z .
$$

Each binary can cross in both blocks only one unit of weight. Three binaries cannot cover all four. This gives the claimed exclusions.

### The exceptional position of a shared gap

We finish the shortened-ternary profile. Let the full H have gaps $t,y$, with y shared with k, and the shortened V have its private gap v. Write their saturated pair as

$$
H=(A,B,N\,;\ t,y),\qquad V=(M,P,Q\,;\ v),
$$

where M,N are the centers,

$$
M=A+B+t+J,\quad P=P_0+y,\quad N=J+P_0+Q+v .
$$

Here $J,P_0$ are nonempty, and all other saturated pairs have ordinary center placement.

There is a clean full ternary W whose block on v consists of v and a nonempty subset of the following possible labels. Use p if $P_0=\{p\}$, and m if $J=\{m\}$. In particular the block has size at most three. Indeed V forces y to N in H, by the contacts of P and M with N and of M with A,B. This persists except possibly on deleting p or m. Removing V and making this merger gives an incompatible seven-column table with all six displaying. In a minimal taxon restriction only the two indicated labels can be lost. The surviving v must acquire a singleton state, necessarily by shrinking a block of a clean ternary. Neither a binary losing a block nor the H block N, which still contains Q, can supply it. In particular W is unsaturated with V. Otherwise its block of v would be a center with three active contacts and the private opposite gap v.

#### Connectivity with the exception

Root the peripheral-component argument at H. The usual implication for distinct centers in a column still holds. For a clean column all its saturated partners have ordinary placement toward it. For H the only change is the possible extra y in the exterior of V. That label belongs to no H block, hence to no other exterior toward H. In checking intersection of the partners' centers the third H block is still available.

For the converse situation suppose H and a clean U choose different centers in V. Then $E_U^V$ lies in P or Q. If it contains y, all its other labels lie in N, including both gaps of U. Its off-center block on y therefore touches N. Its other off-center block lies in N, and its center contains A,B and J. This gives a saturated H,U pair with y in a clean leaf, impossible. Thus $E_U^V\subseteq N$ and the argument for distinct centers again works, using a meeting of the centers on the other V leaf. This proves the implication in every case.

Choose a peripheral component as before, and let L be its exterior union. All the assertions for L continue to hold except that, when the component contains V, $y\in L$ is a gap in H and k. The active labels of H in L are still constant. We only need to reconsider a binary splitting both sides of L in that case. For each binary other than k its gaps are complete and the earlier proof applies. For k write its private gaps as r,s. Every clean member of the component has y in its center, since it is a gap of H. Its center crosses k, so the only possible off-center difference among the gaps of k is the pair $r,s$. In V too, an off-center block through r or s must be confined. Unless $P=\{y,r\}$ up to names, every such difference there is again $r,s$. Such a pair cannot occur, by distinctness. Then both V leaves have active k contacts, and the two-link and intersection arguments above apply. In intersections of the V exterior with other exteriors the shared y is never needed, since all those exteriors miss y.

Suppose then $P=\{y,r\}$. In V the label s belongs to M. No other member can have $r,s$ off-center, by four intersections using $r,s,y$ and a label outside L. Thus r,y agree in all ternaries where both are active. Some other binary h separates them or y could be copied beside r. Its private gaps u,w must both be in Q, and Q is confined to $G_h$. Indeed P crosses h and M is too large for a confined block. The third h gap z is complete. A ternary distinguishing u,w exists and is a clean member of the component since Q lies in L. Its center on r,y crosses h, so up to names one off-center block is $u,z$ and w is in its center. If z is in M, four intersections with V follow from $u,w,z$ and a label outside L. Thus $z\in Q$. But now no other member of the component can separate u and z. It too has the center crossing h and a different confined pair is impossible by four intersections using r. All outside columns among the five are constant on Q. This repeats complete signatures, a contradiction.

This proves connectivity by the same gluing with private markers, since the possible H gap y on L is not used as a marker.

#### The possible defect in a clique split

Use the four-dimensional kernel and clique conclusions already proved for the connected graph. A common whole block of two unsaturated ternaries is impossible here. Indeed the other four blocks give a connected incidence tree with three contacts, by the pair relation dimension one. They cover the complement of the common block since the gaps are disjoint. The common hull therefore gives a fixed full split with at most three sole contacts to protect, contrary to the full-split bound with its seven-column cost.

We claim that **no clique containing H separates y from N in its split**. Suppose otherwise and call the side containing y the side D. Every other member U of that clique has its block on y in D, where all other labels belong to M. Thus the U block on y joins P to M. If U were saturated with V, then $E_V^U$ would lie in a single U block in the side containing v, which is the side of N. This would put all D inside a single V block, impossible. Hence all such U are adjacent to V. Since the graph is a block graph and V is not adjacent to H, there is just one U.

The whole-state split of U,V cannot separate P and M by the contact through y. It must therefore isolate Q or $Q+v$, since v cannot form a side by itself. The second alternative contradicts the small witness W. Indeed its block on v also meets P or M, so W differs from U and cannot belong to the clique of U,V. Since W is unsaturated with V it is saturated with U. Its small block on v cannot be a center. Thus it contains no gap of U and is contained in a single U block, impossible for $Q+v$.

It remains that Q is a whole-state side of U. Suppose it contains a U block. The U blocks of y and v are distinct and both outside Q, so the third block is exactly $Q-G_U$. The block on v cannot meet both P and M by four intersections with the block on y. Since neither $P_0$ nor J meets the U block on y, at least one gap of U is outside Q. The U blocks on y and v together with P and M form a connected union covering the complement of Q. It avoids the hull of $Q-G_U$, which is contained in Q. This forces a split with at most one undecided label. At most three contacts need protection, those connecting the four hulls. For a full split apply the full-split cost. Otherwise $b=3,\lambda=2$ in [the partial-split test](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#a-split-with-a-single-undecided-label), and the sole undecided label is a private gap of U. U cannot span, impossible.

Thus $Q=G_U$. In the clique of U,V any further member would have Q as a whole block, contrary to the common-block observation with V. Every outside ternary has a saturated partner in this pair. For H the block N contains Q, and any clean outside ternary has its exterior off Q, since neither of its two gaps is there. Thus all are constant on Q. Take a marker in Q and one outside from private ternary gaps. The gluing argument now requires a binary splitting Q and its complement.

In V the block Q crosses that binary, so both private gaps of the binary lie in P and P is confined, as M is too large. Since y is in P the binary must be k and $P=\{y,r,s\}$ with r,s its private gaps. In U the block on y meets neither $P_0$ nor J. Each of the two other blocks can touch at most one of P,M, again by four intersections. Thus r,s are together in U, as they are in H and V.

A clean outside ternary distinguishing r,s has its block on Q crossing k, so it has an off-block $\{r,y\}$ after naming. It cannot be saturated with V. Its small block would be a leaf inside P, forcing its whole exterior of size at least six inside P. Nor can it be saturated with U, since U separates y from r. This contradicts the saturated partner property, proving the claim.

#### Markers and conclusion

For a clique containing H the claim restores the needed property for V, since $E_V^H\subseteq N+y$ lies on one side. For a clique containing V, H is constant where active on the side opposite M. Only the gap y may be missing there. Every other use of a saturated partner is ordinary.

We check markers for a clique containing V. If a side with at most one ternary gap contains M, it contains t and both A and B consist of complete labels. It cannot contain y. No other clique member can be saturated with H, since that would place t and y on the same side. Thus there is just one other member U, adjacent to H. Every clean ternary outside the clique is constant on this small side. Consequently U must distinguish labels in both A and B. The additional contact in N from J now gives at least five contacts with degree two or more at both A and B, impossible.

If the small side is opposite M, H is constant there on the complete labels. The ordinary cherry proof therefore works with two or more complete labels. The only new exception with just one would give the side $\{y,p\}=P$. Every member of the clique would have this common block since neither label is a gap of any of them. This too is impossible. For all other cliques the earlier argument for markers applies as written.

We thus have the private markers on both sides and the same gluing proof for every clique split. The possible missing y of H on its constant side is harmless since the marker there is active in H. The weight count finishes the exclusion of every profile with a shortened ternary.

## A binary i with only two gaps

First let the gaps be p private and z shared. Use letters A,B for the blocks of i and words $00,01,10,11$ for the placements of p,z respectively, with 0 meaning A. As in [the six-nonbinary proof](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md#a-binary-with-just-two-gaps-is-impossible) there are two globally allowed words, opposite to one another. Every omission retaining i admits at least one of them. This uses private adjacency only at p. In every column other than i with a gap at z, call the block of p the block L. Every other block is local to A or B. Indeed a spanning block besides L would force L to avoid both sides.

### All other owners of z binary

This covers the common gap of the three binaries, the case of two shared binary pairs with i peripheral, and the third distribution when i belongs to the shared binary pair. All five ternaries are full, and all are clean when z occurs in the three binaries.

Suppose first that the allowed words are aligned. For each other owner j of z let S be its other block, say in A. Then L meets B. Otherwise B consists of the other two gaps of j. No column can separate them, since it would block $00$. At least one of the two is private and the other can be copied beside it, impossible.

The proof for aligned words in [the six-nonbinary proof](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md#a-binary-with-just-two-gaps-is-impossible) now applies to both possibilities for the number of owners. For precision, formally join z to L in *each* such j for the two-marker test of [M §§3–4](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md). Each j then has no anchor and contributes just its pure clique S. This does not change either far test. In the near marking on the side containing S, L already contains p and the exterior marker. Thus S avoids the median, and on compression the new connection of L uses existing paths. On the other side there is no competition. Expansion gives the formal merger itself. There must be a separator among the columns active at z, or z could be copied beside p. A lone anchor type would then allow a mixed word, since the extra cliques S are local. Otherwise opposite conflict witnesses would use at most six of the seven columns besides i, impossible. On a conflict-free side each anchor column uses at least two states, leaving at most three on the other side. Thus compression and expansion give a fixed aligned placement in every omission retaining two anchor types. There is at most one omission losing all separators. If only separators of one type remain as anchors, glue at p to place p opposite its anchor along with z. This works since every extra S is local. Changing p alone is then allowed locally toward its anchor, and hence possible by private adjacency. This gives a fixed placement of p in at least six omissions, contrary to its private cap.

For mixed words an owner j with $S\subseteq A$ can contribute an extra constraint only on A, and only if L meets B. In either marking name the exterior marker for the missing member of p,z. On A the word $10$ asks for

$$
(\{p\}\cup (L\cap A))\mid S,\qquad z\text{ free},
$$

called the weak marking here. The word $01$ asks in addition to join z to the p block if L meets B, called the strong marking. On B there is no competition. Every column active on both p,z has identical marked constraints in the two words by [M §2](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md). Thus if all other owners of z have S on the same side, the word using the weak marking there is admitted in all seven omissions. This already excludes a single binary coowner, including when it has a second shared gap.

### The mixed words when all binaries share z

There remain binary coowners j,k with $S_j\subseteq A,\ S_k\subseteq B$. We can assume the strong markings add the indicated joins on both sides. Otherwise one word is again admitted in all seven omissions. The weak table on A displays by omitting k and weakening the resulting marking if necessary. The missing k has no competition on A. Likewise the weak table on B displays. Consequently **both strong tables are incompatible**, since either one would glue with the opposite weak table.

In each ternary separating p,z the two blocks have all their other contacts on the same side by the allowed mixed words. Call these two nonempty sets of contacts the anchors of a separator based on that side. A separator based on each side exists, since the two aligned words are blocked. Neither A nor B has size two. For example at size two $S_j=A$ and an A separator has p joined to one member and z to the other. Its p block crosses j and its z block contains an active j label besides the shared gap. This contradicts clean mobility as proved above.

Thus every separator based on A has precisely the form

$$
p+P,\quad z+Q,\quad B-G_T
$$

with gap set $G_T$, and similarly on B. Indeed its last block must touch B, and cannot also touch A since a marked anchor crosses each mixed cut. Name the sides with $|B|\ge7$. There is just one separator T based on A. Two would force all B to project to a single point of the p to z path in the weak B display. Their marked p,z blocks are joint and the cliques $B-G_T$ intersect and cover B. This contradicts the two disjoint anchor paths of a B separator.

Here is a test on B. First form an undirected graph of pure B cliques in the ternaries whose marked p,z block is joint on B. These include $C=B-G_T$ from T. For the strong test add the clique $S_k$. On the components of this graph draw an arrow for each pair of labels from the p anchor to the z anchor of each B separator. The strong test is feasible exactly when this directed graph is acyclic, loops included. The same criterion holds on A with j in place of k.

Indeed in a strong display each component projects to a single point on the p to z path, and arrows strictly increase along it. Conversely, order the components topologically and attach their trees at successive points on a fresh path. For each component take the restriction of the **weak** display to it with p as exterior marker. In a ternary with p,z joint every pure clique lies in one component, and all required connections to the path were already made toward p. In k the same holds since the weak table keeps p with the L contacts. The new connection to z runs on the central path, off the competing clique. Each B separator has no further block on B and in each component has only one of its two anchors. The order ensures the two hulls stay disjoint. This proves the criterion. Without the added clique the directed graph is acyclic by the weak display.

We count witnesses for failure. On B the undirected graph before adding $S_k$ has at most three components, by C. If there are three, they are C and two singleton labels. If two, one extra ternary besides T suffices to obtain them, since this requires just one identification. There cannot be one, by the weak display. The added clique must merge at least two components. Thus in the three-component case the resulting cycle needs at most two B separators, and in the two-component case at most one. In either case there is a strong B obstruction using T,k and at most two further ternaries, including some B separator U.

On A there is just one separator T. A cycle here requires a pure-clique path from P to Q. Indeed every arrow goes from a component meeting P to one meeting Q. Use the prescribed U from the B obstruction. Its clique $A-G_U$ misses at least one anchor by the weak display, and meets the other since $|A|\ge3$ and the gap sets are disjoint. Starting at the missed anchor a path to the clique or the other anchor needs at most two edges since there are at most two labels outside that clique. Finish through the clique if needed. One of the edges must require j by the weak display. Thus the A obstruction uses T,U,j and at most one further ternary. Together the two witnesses use at most six columns besides i. An omission retaining them admits neither mixed word, a contradiction.

### The sole other owner of z is a ternary H

Here $G_H=\{z,t\}$ with t private. If both other blocks of H are on the same side, the preceding one-coowner proof works directly. L meets the opposite side, which has at least two labels. H contributes two pure cliques on the first side in the aligned test. For mixed words the change from strong to weak on this side is again free.

Suppose then that H has one local block on each side. If L meets both A and B its active incidence with i is a tree on five vertices with four contacts. Each i block has degree two, and the two H leaves are repeated contacts. Take the degree-two vertex of i missing t. It gives a split with just z undecided, exactly as in [the partial-split test](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#application-to-a-connected-pair). Indeed extending the partitions on the blocks gives four regions after three cuts, all realized, so inside the chosen i block the two adjacent regions give the cut. Only the two contacts with L could need protection. Here $b=4,\lambda=2$, from p,t. No block of H spans the branches and the only other owner of z is binary, contradicting competition.

Thus L meets only A after naming sides. The mixed words are impossible. On A the two markings are identical because L misses B, and on B only one marking adds the join of z to p. For the aligned words, if t is in A then the local H block on B equals B. In every joint display the hulls of A and L meet and both miss the hull of B. This forces $A+p\mid B$ with z undecided. Only a sole contact of A with L needs protection. Again $b=4,\lambda=2$ and neither column spans, impossible. Hence the last table to consider is

$$
i=(R+S,\ C+t\,;\ p,z),\qquad H=(R+p,\ S,\ C\,;\ z,t).
$$

Here $R\ne\varnothing,\ A=R+S,\ B=C+t$.

#### A modification of the aligned marker test

Apply [M §3](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md) to the six columns other than i,H, called ordinary here. Use the near markers p,z,r with r for the opposite side. The far marking has one marker o. For H on B, use the pure clique C and no anchor. This works as before since in the near B marking p and r are joined, C avoids the median and in the far marking there is no competition.

On A form the graph of **ordinary** pure cliques. The following conditions forbid a near A display.

1. An ordinary component meets two different anchor types.
2. Two components meeting S require different types, and some component meeting R requires a type other than p.

The second condition forces the S hull to occupy the median, hence the disjoint hull of $R+p$ lies wholly in the p arm. As usual a component touching an anchor stays in the corresponding arm.

For two more conditions first suppose components meeting S require distinct types, so the S hull occupies the median. On the p arm all projections of R must then precede, from p, every projection of S on the arm. Equality too would intersect the two H hulls. In particular a pure state meeting both R and S must use a segment of the p arm between these projections. This gives the next obstruction.

3. Some pure state meets both R and S in a column other than a p-anchor column with its anchor wholly in R. Indeed in the other columns either the marker pair occupies the p arm or the p anchor already reaches S over that segment.

Call a p-anchor column with its anchor P wholly in R and with a pure state X meeting both R and S a column T of the indicated kind. It is necessarily a full clean ternary with blocks $p+P,\ z+Z,\ X$ for $\varnothing\ne Z\subseteq B$. Write $Q=X\cap R$. If the first two conditions fail, there is at most one such T. In fact its pure clique X meets R, so S labels required on any arm other than p lie in its gaps. There is at least one such label and it is a private gap of T.

4. For such a T there is a path in R joining P to Q using pure cliques, restricted to R, of the following ordinary columns. Include joint columns, all anchor columns with anchor type other than p, and p-anchor columns whose anchor meets S. Each of these cliques has a single projection on the p arm, since the corresponding marker connection occupies the arm at least through the last R projection. But T requires all projections of P to precede those of Q. Indeed its anchor from p and its pure connection from Q toward S are disjoint.

Conditions 3 and 4 here include the prerequisite that two components meeting S require different types.

#### Expanding from the far A display

Suppose there is no obstruction and a far A display is available. If components meeting S require at most one type, add S as a pure clique. There is still no conflict. Apply ordinary expansion, treating H as a joint column and ignoring its local block on B.

Otherwise assign every component meeting R to the p arm. Use the required type for every remaining component, choosing arbitrarily for unforced ones. The far display separates $R+o$ from S by an edge since both are H states. At a fork on each arm place the S portions of the components assigned to it. For each such portion take its restriction with o from the far tree, hanging it by the marker edge. For a pure state crossing from S to R, its S contacts can use this attachment since they already needed to reach the exterior of S. This state uses only a piece assigned to p.

It remains to attach R and p beyond the p fork. If there is no T, attach the restriction of the far tree to $R+o$, renaming o to p and using a subdivision of the pendant edge of p as the attachment. The path from p to the fork then avoids every pure R clique. All connections from R to any marker or to an S piece used the old connection to o since no pure state meets both R and S.

If T exists, form the components on R of the cliques in condition 4. Attach these in order along the path from p to the fork, with components meeting P before those meeting Q. This is possible by failure of condition
4. Take each component with o from the far tree and attach it by the marker edge. Pure states meeting R in the columns of condition 4 stay in a single such piece, by condition 3. Any connection in those columns from R to p, the fork or beyond was already made to o inside that piece. In T the two disjoint groups of components allow the p anchor and the connection from Q to the S portion of X, respectively. This is the only pure state using the fork, and the other marker pair of T stays off this arm. A remaining p-anchor column with anchor wholly in R has no competing pure block on R. Indeed its marker blocks use two of its at most three blocks. Its remaining block must meet S, since T has a private gap there, and does not meet R by uniqueness of T. Thus all its required contacts in R can freely reach p.

These checks verify the R portion of the tripod. On the S pieces and their forks the ordinary expansion check holds except for X, already checked above. Each ordinary anchor reaches only its designated arm, avoiding its opposite pair. Joint marker connections are unobstructed. In H the p piece contains $R+p$ separately from every S leaf. This proves expansion.

#### Compressing the near A display

Suppose at least two ordinary anchor types occur, and each anchor column uses at most three states on A. Use the median compression of M §3 if S misses the median. Then $R+p$ can still reach the new marker along the p arm if S does not cut that arm. If S does cut the arm between p and the median, a small change is needed, also applicable when S contains the median.

More precisely take the last R projection on the path from p to the median, with all other arms projecting to the median. The path from p to this point lies in the hull of $R+p$. Attach the far marker there, deleting the three near markers. This displays H. It also works for the ordinary columns. For a joint state the whole p arm was occupied. For an anchor not of type p, extend first to the median by M §3 and then along the old opposite pair. For a p anchor it suffices to use its old path and the extension toward the median of M §3. No competing pure state obstructs either operation. Equivalently, each arm has at most two projections by the other anchor type, so a competing pure state spanning two points strictly before the first anchor contact from the median is impossible. Thus the far A display is obtained.

#### Counting the conflicts

Opposite obstructions together are witnessed by at most six columns besides i. For an ordinary anchor column d write $a,b$ for its numbers of states meeting A,B. Then $a+b\le5$. On B we use the ordinary conflict with C included, witnessed by at most $b+1$ columns including d by M §3. For condition 1 the analogous A bound $a+1$ gives the assertion.

For condition 2 choose at most three components witnessing the stated requirements, using one anchor for each. If a component meeting R is one of the two meeting S, it may serve both purposes. Choose d as one of the anchor columns used. Contract its a state classes on A. These classes each lie in a single ordinary component, except possibly its own anchor class. For counting, the whole anchor class can be treated as one source of its type. If the contraction joins any components, all joined components have that same type, since condition 1 has been excluded. With $u$ resulting required components, at most $a-u$ additional pure edges suffice to realize the needed connections. One anchor column per component and H therefore give at most $a+1$ columns including d. Together with the B witness this again suffices.

For condition 3 take two anchor columns d,e giving the different types required on S. As before the connections to S need at most $a-2$ more columns. Include H and the offending column to obtain at most $a+2$. Since d,e have different types on B too, a B conflict can be witnessed with d,e,H and at most one further column. Indeed C is a clique and only t is outside it. Unless d,e already conflict, they require distinct types on these two sets. Any further conflict needs only an anchor of a differing type on one set, or a pure connection joining the sets. If $a=4$, d has just one state meeting B so its anchor covers B and no further column is needed. This gives at most six in all.

Finally in condition 4 a shortest path from P to Q uses at most $1+|R\cap G_T|$ more columns. Only gaps of T can be internal. This path also gives a pure connection from the p anchor P to S by X. A label of S required on an arm other than p lies in $G_T$. Its component uses only gaps of T on A, since X meets R and P has type p. Reaching its required anchor takes at most $|S\cap G_T|-1$ more pure edges. Thus with T,H and that anchor column we use at most five columns. For B use the preceding count with T and this different anchor type and H, adding at most one column. This finishes the witness bound.

Hence one side is free of obstructions, since an omission retaining both witnesses would admit no aligned word. As in the earlier aligned argument a separator exists by copying. A single anchor type would allow a mixed word because S and C are local. Every anchor column uses at least two states on the obstruction-free side. Otherwise its anchor meets all other anchors there. Thus at most three states remain on the other side. Compress on the other side and expand on the obstruction-free side in every omission retaining two types. All criteria for expansion persist on removing columns. For clarity, in condition 4 the P,Q path and the two S requirements themselves persist on adding columns, or a prior obstruction appears. If only a separator type remains glue at p and use private adjacency as before. At most one omission can lose all separators. This again gives a fixed p placement in at least six omissions, impossible.

This excludes every deficit-one profile in which the shortened binary has a private gap.

### When both gaps of i are shared

Write $G_i=\{z,w\},\ G_j=\{z,a,b\},\ G_l=\{w,c,d\}$. All five ternaries are full clean. Write $A,B$ for the active blocks of i. The six complete labels have distinct signatures, as follows.

The mixed-cell proof at the start of this note applies with even fewer binary gaps. In a cell with a separator, all the differences in its separator's gaps from the cell are confined, by clean mobility. Thus the separator graph above applies, with just the pair possible as source for i. If all vertices are marked only transpositions are possible. The two-gap i cannot send from a marked vertex. A transposition between j and l must use the two private pairs, since a source pair containing a shared gap has a private third gap, excluded above. In any case two paired owners cannot separate each other's pairs by [the weak test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa).

Thus any repetition requires the cell $F=\{z,w\}$. At most one more pair, say $a,b$, can occur. Only i can separate it. In any ternary T distinguishing the two pairs, F itself is a block by clean mobility since $G_i=F$.

Apply the preceding graph argument for two shared labels. The proof excluding all three occupied corners of j,l is unchanged. The ten labels in $\Omega$ are now the ten private ternary gaps. In the seven-column calculation removing l and merging z in j the retained i still gives the state deficit of one, and both its gaps survive.

We verify the one change to connectivity of the deletion graph. If a component lies inside $\{a,b,c,d\}$, the cherry argument still gives a private pair there. Take it to be $a,b$. A ternary distinguishing this pair from F has F as a block and its block on $a,b$ stays inside the component. If the component also has c or d then every distinguishing ternary includes each such member with $a,b$. Indeed the only remaining block meets $\Omega$. A ternary grouping $a,b$ with F could put one of c,d in an away block of the component only together with the other. Hence with one additional member it would have the signature of $a,b$, and with two additional members c,d would have identical signatures. Neither is possible.

The component is therefore the pair $a,b$. A distinguishing T has blocks F, $a,b$ and a large third block. The third block is constant in i and the small side consists of one pair member and a nonempty subset of the gaps of T. There is only one such T by disjointness of ternary gap sets and intersection of the large blocks. The binary l keeps $z,a,b$ together. Otherwise, since it does not separate $a,b$, the common block in every other ternary crosses l. Any one of c,d outside this block would have to be with the other by clean mobility, since w is in the common block. Thus c,d would agree in all ternaries, including T.

On their jointly active labels i and j agree up to orientation. Both sides of each occur. In i this uses the nonempty set of T gaps on the small side and the large block on the other. In j at most w is active outside the support of i. Three intersections would give a leaf on the i side containing a or b, forcing a private gap in j. Thus there are just two intersections. Omit T and choose the cut of i. On subdivisions of this edge relocate $a,b$, in their original order, and place a cherry on z,w on the side of the new cut specified by j at w. The cut now displays both i,j. Every other retained column already had a block on $a,b,z$ using this edge and w either there or a gap. The three T hulls are disjoint, since the cherry is pendant and the path of $a,b$ stays on the old cut edge away from the large T block. This contradiction establishes connectivity.

The remaining marker proof above now applies with $\epsilon=0$. The marker has one initial gap in i as before. Every ternary is full, so at most one exterior cut vertex would allow at most one denying ternary. The two exterior cut vertex argument applies unchanged. This proves distinctness of all six signatures.

#### A restriction on the two coowners

Write $L_j$ for the block of j on w and $S_j$ for its other block. Then $S_j$ is wholly in one of A,B. Similarly the block $S_l$ of l off z is local.

Indeed if $S_j$ meets both sides, $L_j$ also meets one of them, say A. Hence B is a leaf of the active incidence graph and has neither a nor b by private forcing. Thus $B\subseteq S_j$. In every joint display the hulls of A and $L_j$ meet and both miss B. They force $A+w\mid B$ with z undecided. Only a sole contact of A with $L_j$ could need protection on deletion.

For the application of [the partial-split test](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#a-split-with-a-single-undecided-label) here $b=5,\lambda=2$. There are at least fifteen labels in its seven-column obstruction and $E+e\le3$. The seven-column result and the two lost blocks covering a,b therefore give $E=3,e=0$. All four binaries have a gap, namely the new column at z, l which loses at most one gap, and the two columns giving new singletons at a,b. This contradicts the seven-column three-ternary bound of I. Thus the partial split is admitted by all omissions as in that argument. The only possible spanning column among the owners of z is j, a binary, contradicting competition.

Consequently at a fixed assignment of w the change of z to the side containing $S_j$ is possible from the opposite placement whenever both words are allowed in the retained columns. This is the one-direction move of [the partial-split test](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#a-split-with-a-single-undecided-label), since no other gap column at z can compete on the departing side. The analogous statement holds for w.

### One extra dimension in the clean five-ternary case

The two-gap binary profile just reached has six distinct complete signatures. Its graph of unsaturated ternary pairs is connected by the peripheral-component proof above, now without any exceptions. The two-gap binary causes no problem. Every off-center block containing one of its gaps while the center crosses the binary must be precisely its gap pair by clean mobility. After excluding this, both off-center blocks are entirely active and so the two-link test of [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#two-active-binary-links) applies.

On the sixteen labels the dimension of the kernel of the sum of the full state spaces is $20-15=5$. An unsaturated pair has rank equal to the number of components of its full incidence graph minus one. As in I, use any spanning tree of the unsaturated graph. The full relation spaces on its edges are independent by stripping leaves. Thus every unsaturated pair has rank one or two and at most one pair has rank two. Here a saturated pair has rank zero.

#### The graph when all pairs have rank at most one

Each rank-one pair carries its unique whole-state split. For every such split take as support the set of ternaries having that split as unions of states. These supports are cliques. Make a bipartite graph with vertices the five ternaries and all the different splits, joined by membership. It is connected. It is either a tree or has a single cycle.

Indeed take a spanning tree and at most two further edges of this bipartite graph. At each split vertex the scalar coefficients on incident edges with sum zero specify pair relations, by using opposite multiples of the split indicator on the incident ternaries. These choices give independent relations. Otherwise consider the subgraph of nonzero coefficients of a dependence. Every split vertex there has degree at least two and every ternary vertex degree at least three, since distinct split indicators are pairwise independent modulo constants. In a connected subgraph of cycle rank at most two, the sum of degrees less two at each vertex is at most two. Thus there can be at most two ternary vertices in such a component. But a pair has just one common split. This proves independence. With two extra edges the dimension would be six, impossible.

Write $c\in\{0,1\}$ for the cycle rank. The sum of the weights (support size less one) is therefore $4+c$. For a split with support C, if each outside ternary has a saturated partner in C, the arguments of I for private markers and gluing still apply. Thus some binary has both active blocks crossing that split. Indeed the exterior of an outside ternary, including both its gaps, lies wholly on one side. Only in a cycle of three ternaries could the saturated partner property fail. More precisely this needs a support of size two on that cycle and the remaining ternary of the cycle adjacent to both members on two different splits. Any further member of the support would require another cycle.

#### A geometric restriction on simultaneous crossings

Take a full split S from a separating edge for some binary in a display with the five ternaries. Say S crosses a whole-state split if all four corners are occupied. Whenever S crosses the split of a rank-one pair T,U, both T and U have a block crossing S. Their crossing blocks $X_T,X_U$ are on **opposite** sides of the pair split. Otherwise on one side all states of both columns would be constant with respect to S, so that incidence component would split into two. Each column has at most one crossing block by the cut condition. In particular a support of size at least three with all pairs of rank one cannot have its split crossed by S.

Call a ternary involved if it belongs to a rank-one pair whose split S crosses. For two saturated involved ternaries T,V the crossing blocks are precisely their respective centers,

$$
X_T=C_T^V,\qquad X_V=C_V^T,\qquad X_T\cup X_V =\text{the full label set}.
$$

In fact use any crossed pair through T. The V exterior toward T lies in the T center toward V, wholly on one side of that pair split. The other side lies in the V center and meets both sides of S. This proves the second equality, and the first is symmetric. The union assertion follows from disjointness of exteriors.

Two crossed edges sharing an endpoint therefore require a triangle in the unsaturated graph. Otherwise the crossing block of their common endpoint would miss a union covering all labels. Also, no involved vertex V can be saturated to both ends T,U of a crossed edge. Its two gaps would lie in both $X_T,X_U$, which are disjoint.

Consequently, in the absence of a three-ternary cycle, two crossed edges would have to be disjoint and lie opposite each other on a four-ternary cycle. Indeed each end needs an adjacency to an end of the other pair. These adjacencies must form a matching since the crossed edges have support two. Name the edges $TU,VW$ with $TW,UV$ saturated. Then the two union equalities and two disjointness conditions give $X_T=X_V$ and $X_U=X_W$. A common whole block of a rank-one pair is impossible. The remaining four blocks form a connected incidence tree and cover the complement. This forces a full split with at most three witnesses, excluded by the full-split cost.

Thus when all pairs have rank at most one and the incidence graph of supports has no three-ternary cycle, every support needs a binary crossing and has size two. Each binary can provide only one. There are at least four supports, a contradiction.

#### Three distinct pair splits on a triangle

Use [`five16_triangle.py`](#appendix-replay-programs). We give the reduction and replay below. All supports have size two since any larger one has the saturated partner property but cannot be crossed. Thus the graph consists of a triangle T,U,V and two further tree edges. Each further edge requires its own binary and no binary doing this can also cross a triangle edge. The preceding geometric restriction proves both assertions, since neither another triangle nor a four-cycle is available. Only one binary is left to cross any required triangle splits.

The three ternaries have exactly ten distinct signatures. Indeed their three pair relations are the whole kernel on those coordinates by stripping the other two tree edges from the five independent relations. Surjectivity on functions of the signatures gives $12-3+1=10$. There are six singleton labels, two per column, and four further signatures active in all three. Call these ten classes atoms. Only the four active atoms can have more than one label. Six labels in the four active atoms are complete X labels. The other four are private gaps of the two outside ternaries.

Each outside ternary R is saturated with at least two of T,U,V. Its exterior toward them is the same since they are unsaturated with each other. Hence the exterior lies inside a single active contact of those two rows, and has at least six labels including both gaps of R. In particular it lies in a single region defined by the three triangle splits, since each split belongs to at least one of the two rows.

To see when a triangle split of T,U needs a binary, look at V. If it has at most one spanning block, try to choose a private ternary gap as a marker on each side. When the spanning block is present and another block competes on the opposite side, choose the marker in that spanning block. Otherwise any private ternary gap will do. These choices give exactly the ordinary gluing proof. In V a connection at a marker can be made freely when the marked piece has no competing block. Every outside ternary has a saturated partner in the pair, so its marked display works as before. Thus a successful choice requires a binary crossing in both active blocks.

Here is the coverage of the finite check.

1. The bits $0,1,2,3$ encode the four active atoms and bits $4,5$, $6,7$, $8,9$ the successive gap pairs. Use every partition of the eight active atoms of a row into three nonempty blocks, excluding a lone singleton atom as a whole block. Reduce the first two rows by permutations of the first four bits and independent permutations of each gap pair. The second reduction uses only permutations fixing the first partition. Run the third row over the full list. A rank-one pair has a forest of four active contacts and its split is read from its components. Keep distinct splits and four distinct active signatures.
2. In the pair test 'bad', if two nested blocks differ by at most one bit and the complementary four blocks are connected, their difference can only be a gap bit, since no further active contact is available. The smaller block avoids the connected complement of the larger. The full-split cost or the one-label test with at most three witnesses excludes this. For a strict difference its owner is a ternary of the pair with a private gap and no spanning block.
3. For the initial marker test use the six named gaps. Also, a region of the three splits containing a single active atom as a whole block must contain a private ternary gap. That block has at least two labels. If all were complete then some outside ternary distinguishes them. Its exterior meets this region, so both its gaps lie in the region. This certifies a marker only when the entire region is eligible.
4. One binary must cross every required split. A completion S doing this cannot divide any of the ten atoms. Otherwise two members of a crossed pair would have intersecting crossing blocks. Try every bipartition of the ten atoms up to complement, with at most one block crossing in each row. For this binary keep two masks $g,h$ on the four active atoms, those meeting its gaps and those consisting entirely of its gaps. Thus $h\subseteq g$ and $|g|\le3$. On deleting h the four corners must still occur for every required split. In any row with an active crossing, every other block meeting g must lie entirely in h by clean mobility. Also h cannot contain a certified marker region.
5. For survivors, test joint display on one representative per atom by the binary tree recursion. Each edge cut has at most one crossing block per row and each nonsingleton rooted subtree divides into two such subtrees. This check uses only necessity. Distribute the ten labels of the four active atoms among them with positive sizes and all block sizes at least two. Place the two outside gap pairs in possible exterior contacts as above. If k of these two contacts contain a given atom, at most $3^k$ complete labels can lie in the atom by distinctness. Use the exact private markers now available in each atom and retry the crossing binary with all gap counts in the four atoms. For the remaining binaries try all distributions of their gaps. The code includes the incidence pattern $zw,\ zab,\ wcd$ as well as the three patterns for all full binaries described below. In each use every allocation of the six names to atoms of the given counts and try each of the three binaries as the crossing one.
6. Each remaining binary must actively cross one of the two further tree edges. Choose an outside endpoint R of that edge and two of the triangle columns saturated with R. If the edge has two outside ends choose R farthest from the triangle, so that R is saturated with all three triangle vertices. The whole-state side of the edge split opposite the R center lies in the exterior of R. Thus its containing contact in the two rows must split actively. In particular those two blocks are the crossing blocks and all the others in those rows are monochromatic where active. Apply clean mobility to each. If R is saturated with all three, one active atom has at least six labels including two outside gaps and is split actively, so check clean mobility on its third block as well.
7. In the remaining alternative the third triangle row is joined to R by this edge. The side opposite the R center is a union of states of that row inside the proposed contact. For the third row allow any one active crossing subject to clean mobility, or none. Merge the active labels of all blocks required to be monochromatic, including transitively across the three rows. Try all the indicated unions of states. Both sides must have at least two active labels and neither can be contained in one merged group. The code allows a single active atom to contain several labels wherever size is uncertain. A mask that meets a gap but also has active labels still contributes its active labels to this check.

The possibility tests of the last two steps may use different choices for the two outside edges. This only relaxes the test. In particular the crossing binary is never required to have a common display with both other binaries at once.

Save the program in the appendix as `five16_triangle.py` and run it with Python 3.12. The check uses only the standard library. The first part prints

```
python -I -B five16_triangle.py
pairs 1801 triangles 9759
coarse survivors by number of required crossings [0, 37, 80, 0]
final survivors 0
```

The first count is after the two-row symmetries and pair filters. The second is after adding the third row and before the marker and crossing tests. The list gives the number left after step 4 with zero, one, two and three required crossings respectively. Steps 5–7 exclude all of them. This finishes the case in which every ternary pair has rank at most one.

#### One rank-two pair

Let T,U now be the unique rank-two pair. The three components of its full incidence forest partition the labels into $D_1,D_2,D_3$. Each corresponding one-against-two split is a whole-state split of both ternaries. These are their only common binary splits.

Contract the edge TU in the unsaturated graph to one vertex P. The following facts describe the resulting graph. To prove them, include TU in a spanning tree of the original graph. Its two relations and the other three tree relations give a basis of the full kernel. For any rank-one edge outside the tree, its relation is a combination supported on the intervening tree path, by stripping branches. Every edge of this path is needed. The functions at an internal vertex agree up to a scalar, so the split propagates along the entire path, including across TU if used. This also holds on every simple cycle by taking a tree containing all but one cycle edge and containing TU. When TU is a chord, apply the argument separately to the two cycles containing TU. The two splits on the two cycles may then be different.

* Every rank-one edge has a support whose outside vertices have saturated partners inside it. Otherwise a triangle through the edge with a vertex outside the support would force the same split, by the cycle observation. Thus gluing with the ordinary markers requires a binary to cross its split.
* No support can contain three vertices with all three pairs of rank one. Such a crossing would require all three crossing blocks pairwise opposite. Hence each support is a pair, or T,U with one further member. In particular a common neighbor of T and U gives one support, with split isolating some $D_i$.
* The contracted graph, ignoring parallel copies, is a tree. Indeed a simple cycle there lifts to a simple cycle, using TU to connect its end incidences if necessary. The split would propagate around it and give three members pairwise of rank one. Thus its three edges represent three distinct supports.

The three supports require three different binaries. For incident edges of the contracted tree use two representative rank-one pairs. If they can share the common vertex before contraction, their other ends are saturated with each other, so the geometric restriction applies. Otherwise they attach to different members of P and neither other endpoint is adjacent to both T,U. An outer endpoint is then saturated with both ends of the other pair. For disjoint edges take an end of one farthest from the other edge in the tree, choosing an end other than P if possible. The same saturation argument applies. Equivalently, the two disjoint edges in the four-vertex tree are the end edges of a path, and one of its two leaves is not P.

Now take a separating split S of any binary in a display containing all five ternaries. Thus S crosses its charged rank-one split. Suppose it also crosses a component split of T,U, say the one isolating $D_i$. Then **S is constant on each of the other two components**.

Indeed, on any component divided by S, T or U has a crossing block there, by connectedness of its incidence graph. We show that the crossing blocks of T and U lie in one component. There are three cases.

1. For a charged edge between two outside vertices, the endpoint R farther from P is saturated with both T,U. Their crossing blocks are their centers toward R, since the side of the charged split opposite the R center is contained in both. They meet on both gaps of R.
2. For a charged pair T,R with R saturated with U, the U crossing block is $C_U^R$ by the same argument. Since S also crosses a whole-state split of U, the R crossing block is $C_R^U$. The T crossing block is disjoint from it, hence lies in $E_R^U\subseteq C_U^R$.
3. For a charged support T,U,R, both T and U crossing blocks are on the same side, opposite the R crossing block. The support split isolates a single component. That component is divided by S and hence contains one of these two blocks. It therefore contains both.

Consequently two different component splits cannot both require an active binary crossing. They would need distinct binaries. Display both with all five ternaries, a proper subfamily, and take the two separating edges. The first cut divides $D_1$ and gives opposite constant values to $D_2,D_3$, after naming. The second divides $D_2$ and gives opposite constant values to $D_1,D_3$. The first two components already supply three corners and $D_3$ supplies the fourth. Edge cuts of a tree cannot do this.

If T and U have no common neighbor, all three component splits have the saturated partner property and the ordinary marker proof requires all three crossings. If they have two common neighbors the corresponding supports require crossings of distinct component splits. Thus exactly one common neighbor V remains, requiring the split of $D_1$, say. The other two components must both fail the marker test with V.

The second part of [`five16_triangle.py`](#appendix-replay-programs) checks precisely this last possibility. Again T,U,V have ten full signatures, since the two relations on TU and the one further relation give their whole kernel. The two outside vertices are attached by ordinary tree edges and each is saturated with at least two of the three vertices. In particular each is saturated with T or U, so its exterior is inside one $D_i$. Use the same enumeration with just three active contacts in T,U. Their three components replace the three regions used for marker tests. The other two pairs must carry the same split, one of the three component splits. Try this split on the central binary and reject whenever the marker test requires a crossing of either other component split. All exterior tests are unchanged.

The continuation of the replay above is

```
pairs 435 triangles 2543
coarse survivors by number of required crossings [0, 2, 0, 0]
final survivors 0
```

This excludes the last rank case, hence also the two-gap binary with both gaps shared.

## Five full clean ternaries and three full binaries

Here all ten ternary gaps are private. The six other labels are active in all ternaries and account for nine binary gap incidences. Each binary needs at least one shared gap. Thus the possible gap sets up to names are

$$
012,\ 013,\ 045;\qquad 012,\ 013,\ 245;\qquad 013,\ 024,\ 125 .
$$

These consist respectively of a triple and a double, three doubles with one repeated owner pair, or three doubles on the triangle of owners. The rank argument and both finite checks above apply whenever all six complete signatures are distinct. In fact in the replay of the checks the gap allocation already takes the union of these possibilities and the earlier two-gap case.

### A transposition can be glued

The regular-cell proof applies since all ternary gaps are private. Clean mobility is still available by $E_0=5$. Suppose every repeated cell is marked, meaning that it contains a private binary label. The same arrow argument as before shows that any repetition gives a transposition of pairs. Here are the details for the additional patterns.

A binary separating a cell must have a repeated cell within its own gaps. Indeed some gap differs from the separated cell, which is itself inside its owner's three gaps and has two active members in the separator. The differences are confined and form a nested family, as before. This works also for a separator with no private gap. With only marked vertices, counting gives disjoint cycles. A triple with one private member and two shared members still needs two separators. A gap of all three binaries cannot be separated, and if the shared members have the same two owners the only remaining binary could not separate all three pairs. For two different owner pairs the two comparisons with the private member need different separators. All other marked triples also need two separators by copying. Thus the cycles use pairs only and length three is again impossible by confinement.

Write $A,F$ for transposed pairs of i,j. Every ternary T distinguishing them has A and F as whole blocks. Indeed the argument excluding a third gap in either block applies directly since all coordinates are clean. Distinguishing that gap from its pair must distinguish the pairs too, or the gap would be confined without another gap in its block. The two overlapping large blocks then leave just one label on a binary side. Let D be the third block of T. Every other ternary groups $W=A+F$, since the small sides of i,j each consist of one separated pair member and a nonempty subset of $G_T$, and different ternaries have disjoint gaps.

At least one pair contains a shared member by the paired-owner lemma. That shared member has a gap in the third binary h, since the separator is active on both members. In particular h has an active label and a gap in W, even in one and the same T block. Thus D is constant in h where active, by clean mobility. For each binary call the side of D large and the other side small.

Let L be the subset of $G_T$ on the small side of i or j. In every ternary U other than T, each away block from W meeting L is contained in L. Indeed the root on W crosses both i and j. For a member of L use a binary where it is on the small side. Its away block cannot contain an active large-side label, or even a gap of that binary by clean mobility. Thus the block is contained in L.

Set $N=W+L$. If h is nonconstant on both N and its complement, enlarge L by the remaining T gap. Indeed there must be one, on the small side of h. Every U root on W now crosses h as well. To check this when W is constant in h, the original L was a singleton and in the root of every U, by the away-block property just proved. Any U away block containing the remaining gap would have to lie in the enlarged L, by the same argument with h. After enlargement all active labels outside N are on the large side of h.

Now glue N to its complement. The exteriors of i,j are constant and h is constant where active on at least one side. The A and F blocks of T lie in N and its D block outside. In every other ternary all spanning connections use the root on W. Take a private ternary gap outside N as its marker and a member of W active in h as the marker from N. If U needs an incoming marker on N for a spanning root this marker can be placed in that root freely when all N labels are in the root. Any away block on N must be the entire pair L of T gaps. In this case all binaries are constant on L. Indeed any crossing there in h would force its gap in W into the same block as an active h label, contrary to clean mobility. On the N piece put the two members of L together as a cherry, moving one beside the other. This preserves the binaries and T and allows the requested marker at the root of every U. On the exterior piece the marker in W already has the required value in every spanning U root. Thus the gluing gives a full display.

Consequently every surviving repetition has an unmarked cell consisting of shared labels. In the first distribution these shared labels have comparable gap sets, including the universal gap, and cannot agree by copying. Thus the first distribution is excluded.

### Three pairwise incomparable shared labels together

In the third distribution let F consist of the three shared labels in one cell. Name the binaries $i,j,k$ and their respective private gaps $a,b,c$. Write $f_i$ for the member of F active in i, and similarly for the others. Use side 0 in each binary for the side of its own f. The part of this side outside F is a nonempty set $I,J,K$, respectively.

For each pair $i,j$, no jointly active label has values $00$. Indeed, at least two omissions deny a cherry on $f_i,f_j$, and neither i nor j does. In a denial their separating edges must cut the path between the two labels with disjoint 0 sides by the path move above. The third member of F is a gap in both columns and does not affect this move. In particular $I,J,K$ are disjoint.

Call the ternary block containing F the root. All away blocks are monochromatic on their active labels in each binary by clean mobility. Otherwise the root would have a binary gap and an active label outside a crossing block. Form a graph on the labels outside F by adding the cliques of all away blocks.

No component can have active labels on both sides of i. Suppose otherwise. The change of side on an away-clique path requires the sole i gap outside F, namely a. Take two witnessing away blocks, containing a with an i-side-0 and an i-side-1 contact respectively. Every denial of the cherry on $f_i,f_j$ must omit one of these two columns. Indeed every retained away clique misses the path and stays on one side of the i edge on it. Since at least two omissions deny, each one of the two columns is retained in a denial. Thus a is on side 1 of j, by using the block with the i-side-0 contact. The same reasoning applies to k.

Let e be the i-side-1 contact in the other block. It has value 1 in j and k wherever active, by monochromaticity with a. There is a jointly active 11 contact in i,j. Use e if active in j. Otherwise $e=b$, and any member of K works. Indeed K avoids a,b since both have k value 1. Likewise i,k have a jointly active 11 contact. Each of J,K supplies an active 01 contact with i since a is in neither. Finally some member of I is active in at least one of j,k. Thus for one of these pairs all three corners $10,11,01$ occur. Every display retaining that pair has disjoint 0 sides, so its i cut lies on the path between the corresponding f labels. Retaining the two witnessing ternaries as well is now impossible. This proves the assertion.

Consequently every component is monochromatic where active in every binary. It cannot require side 0 in two different binaries. A component meeting I and J, for example, could then contain only a,b since there is no 00 contact and these are the only gaps outside F. Such a component would give identical complete signatures of two different private owners.

Construct one branch for each $f_i$ bearing all the components requiring side 0 in i. Join the three branches at a central vertex and attach all remaining components there. Each component uses a display of its proper restriction with one f as exterior marker, hung by the marker edge. This displays all binaries by construction. Every ternary connection between pieces belongs to the root and was marked inside the pieces. Pure states stay in a single piece. Resolving the central tree yields a full display, excluding this cell.

### An incomparable pair with three active corners

Let $F=\{f_j,f_k\}$ with $f_j,f_k$ active respectively in j,k and in no other binary. Use side 0 in either binary for the side of its f. There is no common active 00 contact by the denial of a cherry as before. We assume for now that all other complete labels have distinct signatures. The following argument excludes all three corners 01,11,10 being occupied.

Then every joint display of j,k has disjoint 0 sides, and both cuts lie on the path joining F. The same applies after preserving the three contacts and F. Make a graph on the labels outside F from the cliques of all ternary blocks off the root on F, called away blocks. Every component meets an active label of j. Otherwise it consists of one or both of its two remaining gaps, which are complete. This would give another member of F or a repeated cell. Likewise for k. Each component has one prescribed region in $01,11,10$, since in a display omitting i its connected cliques avoid the F path. Include the corresponding f in each outer region, and call the three sets L,M,R respectively.

To force both cuts it suffices to retain j,k and at most four ternaries. For each of j,k connect its two remaining gaps to active labels by paths to the active set, using shared final segments. This costs at most two edges per binary. Thus at either terminal cut i cannot have two crossing blocks, by retaining i too. Every spanning ternary block is a root.

#### Ordinary terminal sizes

If $|L|\ge3$ and $|M+R|\ge4$, glue at L. To mark L retain it and $f_k$ with one common active witness each of 11 and 10. At least one witness is i-active since i has only one more gap outside F. This proper restriction gives the required marked display using the j cut. Its gap placements inside L are certified by paths entirely inside L. The outside witnesses are on the opposite side, including $f_k$ by the order of cuts. Every required spanning ternary connection is witnessed by F. If i spans and is nonconstant on L, all active labels outside L are in that spanning block, so the active witness supplies the marker connection. If it is constant where active on L the marking is free. The same holds for k, constant on L.

To mark $M+R$, retain that set with $f_j$ and one common active 01 contact t. Again use the j cut. This supplies the marker for k as well. Choose t active in i when possible. Otherwise the extra i gap is the only 01 contact. If an i-active witness is needed, keep one more label of L. Use a j-active label if available, else the first step from t toward a j gap, forcing that placement as well. This is proper when $|L|\ge4$. At size three the exceptional L would consist of $f_j,t$ and a label outside the common active set. Its two non-F labels are then complete and their only possible away clique is their pair, contrary to the signature hypotheses. The same proof applies to R.

#### Both terminals have size two

Let the two terminals consist of $f_j,u$ and $f_k,v$. The labels u,v are private ternary gaps since they never have an away occurrence. Both are active in i.

If i separates u,v, each component of the away graph in M is monochromatic in i where active. Indeed two opposite contacts would be joined directly or through the only remaining gap of i. Retain the one or two witnessing ternaries along with i,j,k. We can ensure that the chain has an active contact of each of j,k in its region in this omission. If absent, the chain must be the direct pair of gaps of that binary, so one extra edge to an active contact suffices. Thus the chain stays between the cuts of j,k, avoiding the path between u,v there, impossible since the i cut lies on that path. Put each component in M on the corresponding side of a fresh i cut between the terminals. Use its proper display with one member of F as exterior marker, hung by the marker edge. Every ternary connection between pieces uses its root, and all binaries have the indicated cuts.

Suppose instead that u,v have the same i value. It suffices to display M with a single marker o in this value and in every ternary root. Indeed the two terminals can replace o at a fork, since u,v are in the root or gaps in every ternary. Only the five ternaries and i matter on this thirteen-label table.

Every deletion of a column or label in the table displays. Omitting i just uses the ordinary restriction with one member of F. Deleting o is immediate. For any ternary omission or deletion in M use its original display. All three common active corners survive since M has many common active labels. Choose the j,k cuts. Any additional labels in either terminal are gaps of its corresponding binary, at most two per terminal. Each retained away block on such labels stays inside that set, since it avoids the F path and u,v never have away occurrences.

Retain the part between the cuts with o attached on the F path there. Each retained root with labels in this part already reaches the path from both ends, as does the i block on u,v. All competing hulls there avoid the path. Place each set of additional labels as a separate piece beside o. An away pair in it stays off the marker connections. If an additional label has the opposite i value, all labels of that value are in the same terminal. Otherwise its hull would use the terminal cut already occupied by the u,v path. Thus any nonsingleton opposite state there is that entire extra pair and can be hung separately. This verifies the marking.

A failing table would now be a minimal six-column obstruction. At most eight inherited ternary gaps and one inherited i gap remain. At least four new singletons are needed, so at most one ternary survives and $E+e\le1$. The six-column bounds on thirteen labels exclude this.

#### The remaining sizes

After exchanging L,R if necessary we have $|L|=13,\ M=\{u\},\ R=\{f_k,v\}$. As before u,v have no away occurrence and are private ternary gaps. The exterior of L is marked in the ordinary way already proved by retaining an 01 contact active in i and $f_j$ with it. To mark L itself only i and the five ternaries matter. If i separates u,v it is constant on L and we can just use $f_k$ as marker. Otherwise the desired marker o has their common i value and belongs to each ternary root.

In fact $u,v$ are the two gaps of a single ternary U. Some ternary has an away block containing one of the two additional j gaps and a j-active label. This follows from their paths to the active set. Such a label is on side 0. The root cannot cross j by clean mobility, so both u,v must be gaps of that ternary. Consequently these two extra j gaps cannot be an away pair in U.

Consider again the six-column table, now on $L+o$. Every single-column deletion displays and so does every deletion of a label other than possibly $f_j$. Indeed omission of i or deletion of o is immediate as before. In any of the other original displayed deletions the three common active contacts persist. Take the j cut. The exterior contains $u,v,f_k$ and possibly some extra j gaps, again at most two. Retained away states meeting these extras lie entirely among them. Moreover an away pair of extra labels cannot be split in i. In U it does not occur, and in every other ternary its crossing would contradict clean mobility since the root has u and both i gaps of F.

Mark the interior at the cut and put the extra labels beside the marker. If the i value of u reaches the interior this is exactly its old connection, with any opposite nonsingleton extra block placed separately as before. If the i value of u has no interior contact, all active interior labels have the other value. Place the extra labels of that value nearer the interior and the others nearer o, retaining an away pair together whenever present. If the two extras need different positions in i there is no away pair at all, so in each retained ternary both extras belong to the root. This verifies the marked display in all cases.

Thus an incompatible minimal restriction would have fourteen labels or thirteen on losing $f_j$. The eight inherited ternary gaps and two remaining i gaps, one of them $f_j$, leave at least four labels needing new singletons either way. The same six-column bounds give a contradiction. This completes the exclusion with three occupied corners and no other repeated cell.

### Remaining shared cells

For clarity name the last two distributions respectively

$$
\begin{array}{c|ccc} &G_i&G_j&G_k\\ \mathrm{II}&zwr&zwa&rbc\\ \mathrm{III}&zwa&zrb&wrc . \end{array}
$$

Call a repeated cell unmarked if it consists only of shared labels. There must be one. We can use the same source rule as in the transposition argument even for separating an unmarked cell F. Indeed the separator has two active labels there and cannot have all its gaps in F, since F has at most three members. Its differences off F are confined blocks, nested since two distinct pairs would give four intersections using F. A smallest nonempty difference is a whole repeated cell in its gaps.

#### Equal owner sets

In II suppose first that z,w agree in the ternaries. They must be separated by k, by copying. Its source B is a repeated cell in $r,b,c$ and is marked.

If $F=\{z,w,r\}$, then $B=\{b,c\}$. Its separator must be i, since j has no source. The transposition gluing above works directly. In every distinguishing ternary the two blocks are exactly F and B by confinement, including the fact that r already lies in F. Each crossing pair has exactly two active members in its separator. Thus the small sides have the same form, there is just one distinguishing ternary, and j has a gap and an active member together in its F block. These are all the hypotheses of the gluing, which still uses the whole $W=F+B$.

Now $F=\{z,w\}$. Suppose j separates B. The blocks on F and B in every distinguishing ternary are confined to $G_j,G_k$ respectively. In some such ternary T the F block contains a. Indeed a cannot agree with B by the regular-cell rule and any off-B difference at a must include F. Another ternary U separates a from F. It too distinguishes the two cells, since otherwise a would be a singleton difference. The large third blocks of T,U are constant in k where active and overlap on k-active labels. By disjointness of their gaps they cover all k-active labels outside F, including a in U. This leaves just one label on the other side of k, impossible.

Thus only i can separate B. In particular $B=\{b,c\}$, since a member r of B would need separation from b or c too. In each distinguishing ternary T the blocks on F,B are exactly F,B. Otherwise r is adjoined to one. A ternary U separating r from that cell again distinguishes the two cells, and the overlapping large blocks leave just one member on a binary side as above.

As in the first transposition calculation, i and k have respective small sides consisting of one member of B or F and nonempty subsets of $G_T$. Thus T is unique and the two subsets agree. For the latter assertion use the private-pair test on b,c, separated by i. Different subsets already give three corners, and assigning one of b,c to a side in k fills the missing one. Both assignments are available retaining i and all three corners, using the passing admission and deletion of the companion. Now omit k and relocate b,c followed by the two F labels along the i edge, the small-side label first in each pair. The two cuts work since r is a gap in both columns. The third binary j groups b,c and has gaps z,w. Every other ternary except T groups all four. The two new T pair paths avoid one another and its large block. This gives a display.

#### Incomparable pairs and an extra cell

Only the incomparable pair case remains. By symmetry take $F=\{z,r\}$ in II and $F=\{z,w\}$ in III. Use the notation of the three-corner argument, with $f_j,f_k$ active respectively in j,k, and write $G_i=F+q$.

In II the only other possible repeated cells are $\{a,w\}$ and $\{b,c\}$ by regularity. The first would require k to separate it, hence $\{b,c\}$ as source. Then i cannot separate b,c, since w agrees with a active in i but must differ from b,c somewhere. At that coordinate clean mobility would fail. Thus j separates b,c and we have the already excluded transposition of marked pairs. In III the only further possibility up to exchanging j,k is $\{b,r\}$. Consequently if there is an additional repeated cell B, it is b,c in II or b,r in III, and only i can separate it.

For such B the following hold.

* When F and B agree in a ternary, q agrees with them. Otherwise the difference would be confined to q alone.
* When they differ, the block on F is F or $F+q$, and q belongs to this block or the block on B. Both placements occur among the distinguishing ternaries. Indeed F is exactly a pair, and q cannot agree with B in every coordinate by regularity.

Let $\Omega$ be all labels active in both j,k, and let $L_0$ be the remaining labels outside F. Thus $L_0=\{a,w,b,c\}$ in II and $L_0=\{b,c,r\}$ in III. Form G on $\Omega+L_0$ by making $\Omega$ a clique and adding all ternary away cliques off F. This graph is connected. Indeed a component C inside $L_0$ would have a repeated cell by the cherry argument in I. All its labels are complete, each has an away occurrence, and the restriction to C and one member of F preserves every away block meeting C. Thus C contains B and therefore q by the two placements above. This already excludes III since $q=a$ there.

In II, each distinguishing ternary has its block on B wholly in C. Its large third block is constant in i wherever active, and these third blocks overlap on active contacts. One member of B is on the opposite side. To give it a companion, a must belong to the block on B in every distinguishing ternary. Indeed the only other possible companions are the gaps of that ternary, and there are at least two such ternaries with disjoint gaps. When F and B agree, a must agree too, since an away block in C cannot use a alone. This contradicts regularity and proves connectivity.

In particular the three-corner exclusion now applies even with the additional pair. Without the artificial clique every component meets $\Omega$, which gives both paths to active labels required there. The only other appeal to distinctness, in the exceptional terminal of size three, concerned a pair containing q when q is a common active contact. This can only be III, where q is private in i and is in no repeated cell. The proof with three occupied corners therefore needs no further change.

#### The missing corner

The remaining cases reduce to the deletion graph argument above. We detail the checks since one label in $L_0$ need no longer be private.

There are at least two column deletions denying a cherry on F and none of them omits j or k. At the j and k cuts in a denial, away blocks are confined to one region. Thus the vertices of $L_0$ in a region lacking a surviving $\Omega$ contact are disconnected from $\Omega$. If an outer region is empty of $\Omega$ to begin with, take it as the missing region. A fixed nonempty set of $L_0$, active in the corresponding binary, must be there when retained, and at least one member must survive a denial. If only the middle is missing, a denial must put a j-active and a k-active member of $L_0$ in the middle, necessarily distinct. Indeed otherwise one cut can be moved to the other, permitting the cherry. This uses only the active values in j and k, so it applies even with the common gap r in III. Consequently omission of i cannot deny since G is connected. At least two distinct ternary omissions deny.

Let D consist of denying taxon deletions outside F. We have the same cut-vertex conclusions as in [the deletion graph](#the-deletion-graph), using $L_0$ in place of the four private vertices. For the only nontrivial check, the [chain exclusion in I](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#few-taxon-deletions-can-deny-the-pair) concerns two comparable cut vertices in $L_0$ with two more vertices below both. This needs all four and so occurs only in II. The argument there uses completeness of all four, the fifth contact exclusion and different signatures of the two lowest vertices. If the latter agreed, they would be b,c and one of their two ancestors would be w. But every away clique through w contains b,c by the placements of q above. The last edge of a path from $\Omega$ approaching w would bypass w to b,c, impossible. This verifies the check.

In particular in the outer case D is a chain of at most three with at most one exterior vertex in $\Omega$. In the middle case $|D|\le2$, with two exterior vertices possible only in II with two disjoint pairs below them. In either case the number of nonexterior members of D is at most two.

Contract F to a marker m retaining its active values in j and k and a gap in i. There are fifteen labels and sixteen initial gaps. Take any denying ternary omission and the minimal incompatible marker restriction K as in [the shortened-column calculation](#accounting-for-the-shortened-column). Again all three binaries and m survive. Only members of D can be lost, so at least twelve labels remain. The singleton cover applies as in that calculation. If t ternaries are missing and s of their gaps have been lost, then $s\le2$ and

$$
E(K)\le5-3t+s,\qquad E(K)+e(K)\le6-3t+s .
$$

Indeed $2t-s$ survivors must gain singletons, and before omissions and block losses there is one extra gap incidence. For $t\ge3$ the first bound is negative. For $t=2$ at most one ternary remains, with at most one excess gap if it does. The six-column bounds exclude this.

Thus $t=1$. If $s=0$ the seven-column bound gives exactly twelve labels. Also $E(K)=2$, since with at most one ternary the all-binary or the one-ternary bound on twelve labels applies, the latter with $e(K)\le2$ when $E(K)=1$. Hence all three members of D were lost and the two block losses must both give singletons at gaps of the omitted ternary. But the shortest path contradiction of [the one-exterior argument](#at-most-one-exterior-cut-vertex) applies exactly. The chain has one exterior vertex and two members of $L_0$ above a fourth vertex. Each edge of a shortest path down the chain to the third vertex is in an away clique using only those three vertices and possibly the one spare member of $L_0$. No retained column can supply it without a wasted block loss. The omitted column cannot supply both edges at the middle vertex.

Every denying ternary therefore has a gap in D. There are at least two such ternaries with disjoint gaps. This forces two exterior cut vertices and so case II with exactly two vertices of $L_0$ below each, one active in each binary j,k. Apply [the two-exterior argument](#two-exterior-cut-vertices). Its two branches use only completeness and the complementary j,k activities of the two labels below each cut vertex. They do not require privacy in the third binary i. Both denying columns are now full and must each have the other branch's exterior vertex as gap, just as required there. The resulting full or one-undecided split is impossible.

This excludes all families with five full clean ternaries and three full binaries.

## Conclusion

For five nonbinary characters the initial block excess is at least five. Three binary characters require at least two excess gap incidences. The excesses and the total number of states missing from forty add to eight. Thus a character with fewer than five states would force exactly five ternaries, with just one short ternary or binary. Both have been excluded. If every character is full, at most one ternary can be replaced by a four-block character, and no five-block character is possible. The last section excludes five full ternaries with ten private gaps. These are the stated conclusions.

Both finite checks use the same program. A replay with CPython 3.12.3 gave the two tables above. The steps after the checks treating repeated complete signatures are mathematical arguments. The source comment naming the five-coordinate proof refers to this note.

## Appendix. Replay programs

### five16_triangle.py

SHA-256 with LF line endings is `26e5aff7e40d482923a92fc80478b97fc503b11d44c3a6bfa359b1df2df839ab`.

```python
"""Both clean triples in the rank argument of five16.md.

With two=False all three pairs have different rank-one splits.
With two=True the first pair has rank two and the third column
shares one of its splits with each of the first two.

Atoms 0..3 are distinct signatures active in the three ternaries.
Atom 4+2*i and its successor are the two singleton gaps of column i.
A partition is a tuple of block masks ordered by least bit.
"""
import itertools as it
from collections import Counter
from functools import lru_cache

ALL=(1<<10)-1
X=15
Y=ALL^X
G=(48,192,768)

def bits(t):
    while t:
        s=t&-t
        yield s
        t-=s

def parts(m):
    # All unlabeled triples of nonempty blocks. A block containing
    # only one singleton atom is too small.
    def gen(m,k):
        if k==1:
            if m and ((m&X) or (m&(m-1))):
                yield (m,)
            return
        bit=m&-m
        rest=m^bit
        sub=rest
        while sub:
            a=m^sub
            if a&X or (a&(a-1)):
                for p in gen(sub,k-1):
                    yield (a,)+p
            sub=(sub-1)&rest
    return tuple(gen(m,3))

def pair_splits(T,U,two=False):
    edges=[(i,j+3) for i,x in enumerate(T) for j,y in enumerate(U) if x&y]
    if len(edges)!=(3 if two else 4): return 0
    cc=list(range(6))
    for i,j in edges:
        a,b=cc[i],cc[j]
        if a==b: return 0
        cc=[a if x==b else x for x in cc]
    if two:
        sectors=[]
        for z in sorted(set(cc)):
            d=0
            for k,m in zip(cc,T+U):
                if z==k: d|=m
            sectors.append(min(d,ALL^d))
        return tuple(sectors)
    d=0
    for k,m in zip(cc,T+U):
        if k==cc[0]: d|=m
    return min(d,ALL^d)

def bad(T,U):
    # Equal or near equal nested blocks with connected complement.
    # The rest of each column must remain linked by active contacts.
    for a in T:
        for b in U:
            if (a^b).bit_count()>1: continue
            if sum(bool(x&y) for x in T for y in U if x!=a and y!=b)>=3:
                return True
    return False

def renamings():
    groups=[range(4),range(4,6),range(6,8),range(8,10)]
    for perm in it.product(*(it.permutations(g) for g in groups)):
        pi=sum(perm,())
        yield tuple(sum(1<<pi[t.bit_length()-1] for t in bits(m)) for m in range(1024))

def transform(p,r):
    return tuple(sorted(r[m] for m in p))

def pair_reps(ps,two):
    relabel=list(renamings())
    seen=set()
    for T in ps[0]:
        ts=tuple(sorted(T))
        if ts in seen: continue
        seen.update(transform(T,r) for r in relabel)
        stab=[r for r in relabel if transform(T,r)==ts]
        done=set()
        for U in ps[1]:
            us=tuple(sorted(U))
            if us in done: continue
            done.update(transform(U,r) for r in stab)
            a=pair_splits(T,U,two)
            if not a or bad(T,U): continue
            yield T,U,a

def signatures(p):
    sig=[0]*4
    for i,m in enumerate(p):
        for x in bits(m&X):
            sig[x.bit_length()-1]=i
    return tuple(sig)

def marker_data(T,U,V,a,b,c):
    signals=(a,b,c)
    blocks=T+U+V
    atoms=tuple(sum(t for t in bits(ALL) if tuple(int(bool(t&e)) for e in signals)==word) for word in it.product((0,1),repeat=3))
    return tuple(q for q in atoms if q and (q&Y or any(not p&~q and p.bit_count()==1 for p in blocks)))

def why(a,V,markers):
    span=[x for x in V if x&a and x&~a]
    if len(span)>1: return "multi"
    for side in (a,ALL^a):
        m=side
        if span and any(x!=span[0] and x&~side for x in V):
            m=side&span[0]
        if not (m&Y) and not any(not (x&~m) for x in markers):
            return "marker"
    return "safe"

@lru_cache(None)
def goodcuts(p):
    return frozenset(s for s in range(1,512) if sum(bool(s&x) and bool(x&~s) for x in p)<=1)

@lru_cache(None)
def cross(a):
    return frozenset(s for s in range(1,512) if (a&s) and (a&~s) and (s&~a) and ((ALL^s)&~a))

def displayed(T,U,V):
    cuts=goodcuts(T)&goodcuts(U)&goodcuts(V)
    @lru_cache(None)
    def possible(m):
        if m not in cuts: return False
        if not (m&(m-1)): return True
        first=m&-m
        rest=m^first
        r=rest
        while r:
            if possible(r) and possible(m^r): return True
            r=(r-1)&rest
        return False
    return possible(511)

def alloc(n,k):
    if k==1:
        yield (n,)
    else:
        for j in range(n+1):
            for q in alloc(n-j,k-1):
                yield (j,)+q

def cover(ns): return sum(1<<i for i,t in enumerate(ns) if t)

def mass(m,ns):
    return (m&Y).bit_count()+sum(t for i,t in enumerate(ns) if m>>i&1)

pairs=list(alloc(2,4))
triples=list(alloc(3,4))

def allocations(rows):
    windows={x&y for t,u in it.combinations(rows,2) for x in t for y in u if x&y&X}
    for ns0 in alloc(6,4):
        ns=tuple(t+1 for t in ns0)
        if any(mass(x,ns)<2 for p in rows for x in p): continue
        possibilities=[(e,u) for e in windows if mass(e,ns)>=6 for u in pairs if not cover(u)&~e]
        for (e,u),(f,v) in it.combinations_with_replacement(possibilities,2):
            xs=tuple(n-i-j for n,i,j in zip(ns,u,v))
            if min(xs)<0: continue
            if any(n>3**(int(bool((1<<i)&e))+int(bool((1<<i)&f))) for i,n in enumerate(xs)): continue
            yield ns,xs

def edge_possible(p,window,big,uncolored,pure,must):
    # An exterior vertex R on the edge is saturated with the
    # other two rows. If its third partner is also saturated,
    # R's exterior fits in an active atom.
    def may_cross(x):
        return not any(y!=x and y&uncolored and y&~pure for y in p)
    if any((window&x&big) and may_cross(x) for x in p):
        return True
    # Otherwise the edge joins R to p. One side is a union of
    # p states inside the window. The opposite side must split.
    for pivot in (0,)+p:
        if pivot and not may_cross(pivot): continue
        cliques=must+[x&~pure for x in p if x!=pivot]
        groups=cliques[:]
        while True:
            merged=False
            for i,a in enumerate(groups):
                for j in range(i):
                    if a&groups[j]:
                        groups[j]|=a
                        groups.pop(i)
                        merged=True
                        break
                if merged: break
            if not merged: break
        # Check each possible whole-state side. Any side
        # contained in one monochromatic clique fails.
        units=[x for x in p if not x&~window] + list(bits(window&~(p[0]|p[1]|p[2])))
        choices=[0]
        for t in units: choices+=[a|t for a in choices]
        for a in choices[1:]:
            if all(((side&~pure&X) or (side&Y).bit_count()>=2) and
                   not any(not (side&~pure&~g) for g in groups)
                   for side in (a,ALL^a)):
                return True
    return False

@lru_cache(None)
def exterior_ok(rows,ns,xs,q):
    shared=cover(q)
    pure=sum(1<<n for n,(a,b) in enumerate(zip(ns,q)) if a==b)
    outside=tuple(n-x for n,x in zip(ns,xs))
    big=sum(1<<i for i,n in enumerate(ns) if n>=6 and outside[i]>=2)
    for p1,p2 in it.combinations(rows,2):
        p=next(r for r in rows if r!=p1 and r!=p2)
        for u in p1:
            if any(x!=u and (x&shared) and (x&~pure) for x in p1): continue
            for v in p2:
                if any(x!=v and (x&shared) and (x&~pure) for x in p2): continue
                window=u&v
                if mass(window,ns)<6 or mass(window&X,outside)<2: continue
                must=[x&~pure for x in p1+p2 if x!=u and x!=v]
                if edge_possible(p,window,big,shared,pure,must): return True
    return False

def minus(ns,q):
    return tuple(n-g for n,g in zip(ns,q))

@lru_cache(None)
def other_pairs(xs,gg):
    # The incidence patterns 2+3+3 and 3+3+3 on six complete labels.
    patterns=(
        ((0,1),(0,2,3),(1,4,5)),
        ((0,1,2),(0,1,3),(0,4,5)),
        ((0,1,2),(0,1,3),(2,4,5)),
        ((0,1,3),(0,2,4),(1,2,5)),
    )
    possible=set()
    loc=tuple(i for i,t in enumerate(xs) for _ in range(t))
    for assigned in set(it.permutations(loc)):
        for pattern in patterns:
            tuples=[]
            for g in pattern:
                atoms=[assigned[p] for p in g]
                tuples.append(tuple(atoms.count(i) for i in range(4)))
            if gg in tuples:
                tuples.remove(gg)
                possible.add(tuple(sorted(tuples)))
    return tuple(sorted(possible))

def concrete(rows,a,b,c,two):
    T,U,V=rows
    allowed=goodcuts(T)&goodcuts(U)&goodcuts(V)
    for ns,xs in set(allocations(rows)):
        markers=tuple(1<<i for i in range(4) if ns[i]>xs[i])
        if two:
            if any(why(e,V,markers)=="safe" for e in (a,c)): continue
            R=(b,)
        else:
            R=tuple(e for e,p in ((a,V),(b,T),(c,U)) if why(e,p,markers)=="safe")
        if not R: return "unconstrained"
        for s in allowed:
            if not all(s in cross(e) for e in R): continue
            for gg in pairs+triples:
                if any(g>n for g,n in zip(gg,xs)): continue
                g=cover(gg)
                h=sum(1<<i for i,(u,v) in enumerate(zip(ns,gg)) if u==v)
                if canhit(rows,R,s,markers,g,h) and any(
                    exterior_ok(rows,ns,xs,Q) and exterior_ok(rows,ns,xs,P)
                    for Q,P in other_pairs(xs,gg)):
                    return (ns,xs,R,s,g,h)
    return None

def canhit(rows,R,s,markers,g0=0,h0=-1):
    for g in ([g0] if g0 else range(1,16)):
        if g.bit_count()>3: continue
        h=g
        while True:
            if ((h0==-1 or h==h0) and
                all((s&e&~h) and (s&(ALL^e)&~h) and (e&~s&~h) and
                    ((ALL^e)&~s&~h) for e in R) and
                not any(not m&~h for m in markers)):
                active=ALL^h
                valid=True
                for p in rows:
                    if not valid: break
                    for x in p:
                        if (x&s&active) and (x&~s&active):
                            if any(y!=x and y&g and y&active for y in p):
                                valid=False
                                break
                if valid: return g,h
            if not h: break
            h=(h-1)&g
    return None

def active_reps(two):
    ps=[parts(ALL^g) for g in G]
    sig={p:signatures(p) for L in ps for p in L}
    cache={}
    def neighbors(T):
        if T not in cache:
            e={}
            for V in ps[2]:
                a=pair_splits(T,V)
                if a and not bad(T,V): e[V]=a
            cache[T]=e
        return cache[T]
    counts=Counter()
    samples={}
    for T,U,pair in pair_reps(ps,two):
        counts["pair"]+=1
        ts,us=sig[T],sig[U]
        nt,nu=neighbors(T),neighbors(U)
        for V in nt.keys() & nu.keys():
            b,c=nu[V],nt[V]
            if two:
                if b!=c or b not in pair: continue
                a,c=[z for z in pair if z!=b]
            else:
                a=pair
                if len({a,b,c})<3: continue
            if len(set(zip(ts,us,sig[V])))!=4: continue
            counts["triangle"]+=1
            markers=marker_data(T,U,V,a,b,c)
            if two:
                if any(why(e,V,markers)=="safe" for e in (a,c)): continue
                R=(b,)
            else:
                R=tuple(e for e,p in ((a,V),(b,T),(c,U)) if why(e,p,markers)=="safe")
            M=set.intersection(set.intersection(set(goodcuts(T)),goodcuts(U)),goodcuts(V),*(cross(e) for e in R))
            if R and not any(canhit((T,U,V),R,s,markers) for s in M):
                continue
            counts["held",len(R)]+=1
            if not displayed(T,U,V): continue
            receipt=concrete((T,U,V),a,b,c,two)
            if not receipt: continue
            counts["bypass",tuple(sorted(why(e,p,markers) for e,p in ((a,V),(b,T),(c,U))))]+=1
            samples.setdefault(len(R),(T,U,V,a,b,c,markers,R,receipt))
    print("pairs",counts["pair"],"triangles",counts["triangle"])
    print("coarse survivors by number of required crossings",
          [counts["held",k] for k in range(4)])
    print("final survivors",sum(v for key,v in counts.items() if key[0]=="bypass"))
    if samples: raise AssertionError(samples)

if __name__=="__main__":
    active_reps(False)
    active_reps(True)
```
