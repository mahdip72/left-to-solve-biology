# Excluding seventeen taxa for five-state seven-locality

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

**Theorem.** Suppose some finite family of complete characters with at most five states each is incompatible although every subfamily of at most seven characters displays. Among all such families minimize the number of characters, then the number of taxa, then the total number of states. The minimum has **eight characters on thirteen through sixteen taxa**, inclusive.

**New step.** A minimum on eight characters cannot have seventeen taxa. The two numerical cutoffs inherited from previous notes are stated below. The proof at seventeen uses a finite calculation only in Part G. We include its full sources. This is a reduction of the five-state question. Existence remains open in this approach. The four-state lower bound is unchanged.

The proof works by following singleton states. They cover all labels, and every binary column with a singleton has to share at least one. At seventeen labels this leaves few choices of block counts. A small number of nonbinary columns forces too many labels to agree in those columns. At the other extreme, when there are five ternary columns we show that the seven labels active in all five must have different signatures. The resulting rank equality produces four independent relations that three binaries cannot accommodate. With six ternaries there are only two binaries. We control their completions by using the omissions admitting each one.

| Part | Scope |
|---|---|
| [A](#a-framework) | Terminology, earlier results, profile bound and rooted tests |
| [B](#b-zero-to-two-nonbinary-columns) | At most two nonbinary columns, including all higher block counts possible there |
| [C](#c-seven-column-bounds) | Small obstructions arising from a forced change |
| [D](#d-forcing-and-ternary-pairs) | Forcing a gap, forcing a split and the shape of connected ternary pairs |
| [E](#e-three-nonbinary-columns) | Three nonbinary columns |
| [F](#f-one-four-block-column-and-three-ternaries) | Four nonbinary columns, one having four blocks |
| [G](#g-four-ternaries-with-at-most-one-nonprivate-gap-incidence) | Four ternaries, at most one nonprivate ternary gap incidence |
| [H](#h-four-ternaries-with-two-nonprivate-gap-incidences) | Four ternaries, two nonprivate ternary gap incidences |
| [I](#i-five-ternaries) | Five ternaries, including the rank argument |
| [J](#j-six-ternaries) | Six ternaries and the two binary completions |
| [Appendix](#appendix-replay-programs) | Python and C++ for Part G |

## A. Framework

### Prior results and credit

We build on three pinned research notes.

1. [R, desk 23511](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md) gives eight characters on eleven through eighteen taxa, using the earlier reductions E ([PR 1522](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1522)), T and N. Write **M** for [Part M of R](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#m-a-taxon-bound-from-private-singleton-states).
   Unqualified section numbers such as §14 refer to M.
2. [Desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md) excludes eleven and eighteen. References to **Parts II–V** always refer to that note. We will reuse its lemmas with the numerical hypotheses specified here, in particular the path analysis of Part III and the private merger bound of Part IV.
3. [Desk 23526](https://github.com/mahdip72/left-to-solve-biology/blob/7e315a23e72a1e66ae298dee6b4244083fe68645/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-8.md) excludes up to twelve by a separate computation. Neither that computation nor the eleven-label computation enters the exclusion of seventeen.

We use the methods of 0thomas, greenpendulum, mettavector and Alex-Bouchet credited in R. For the rooted tests and component growth see ururk's [PR 358](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/358). The private merger argument in Part IV adapts §15 of TanmayPatil-1's [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478), which proposes a stronger conclusion. We do not assume its seven-character arity theorem or its five-state upper bound. We use the earlier work as mathematical inputs subject to review. This note is a mathematical argument with a replayable finite step.

### Conventions

A character is a column partitioning the taxon labels into states. A **block** is a nonsingleton state. A **gap** means a singleton state or its label. A label in a block is active in that column. A binary column has two blocks and a ternary column three, regardless of additional gaps. A label that is a gap in just one column is private, with that column its owner. A shared gap has at least two owners. A display is a tree with the labels as pendant leaves and vertex-disjoint hulls for the different states of each column. We can resolve internal vertices to degree three. A family is compatible if it has a display.

Use the stated minimum at eight columns and seventeen labels throughout unless studying an explicitly smaller family. Every proper column subfamily and every proper restriction of the labels displays. Every column has at least two blocks, since a lone block with singleton states imposes no constraint. A column is nonbinary here if it has at least three **blocks**. A clean column has all its gaps private. An omission deletes one column. An omission admits an assignment, split or merger if some display after this deletion realizes it. For a merger count only omissions retaining the modified column.

A cut is a bipartition of the entire label set. When we call it a full split, both sides have at least two labels unless otherwise stated. A block crosses a cut if it meets both sides. A cut is allowed when no column has two crossing blocks, globally unless a retained family is specified. A blocked cut occurs in at most one omission. An allowed cut is realized if and only if both marked sides display. On each side replace the other by a marker in the crossing block, or by a singleton marker where there is no crossing. This is restriction and gluing at the marker edges, as in M §2.

Every label is a gap somewhere by M §1. The proof also applies to a taxon-minimal incompatible family in which every subfamily of at most five columns displays. In fact the graph of cliques of the states avoiding a fixed label has to be connected on the remaining labels, or one glues its component displays at that label. If the fixed label has no gap, the component-growth argument of Part II rules out connectivity. We will also use the necessary connectivity alone at a private label.

M §§1–13 show that every binary column with gaps has at least one shared gap in the chosen minimum. We use this conclusion only for the original eight columns. M §2 bounds the admissions of a merger of any gap into a block by six. When all original columns have at least three states the [bound of Part IV](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#a-five-omission-bound-for-private-gaps) gives at most six admissions of a full split and at most **five** admissions of a private merger, including a merger with another singleton. Thus a merger of a private gap cannot be forced in all six joint omissions of two specified columns. By M §§14–16 a taxon-minimal and column-minimal all-binary failure having a private gap has at most eleven labels. Indeed the opposite conflicts at that gap have to account for all other labels by criticality, and together they cover at most ten critical labels. This last argument is independent of the number of columns.

### The profiles

Write c for the number of nonbinary columns, l for the number of gapless binary columns, and d for the deficit of the total number of gap incidences from 24−c. Write E for the sum of the block counts minus two per column and e for the number of gap incidences minus the number of labels, also in restrictions. The number of incidences at shared labels is at most 2e. The 8−c−l binaries with gaps need at least 8−c−l shared incidences. Thus

    17 ≤ 24−c−d−⌈(8−c−l)/2⌉,      d ≥ 3l.

This gives c ≤ 6. For c ≥ 3 it gives l = 0, so all columns have at least three states. In this range d ≤ 1, with d = 0 for c = 5 or 6. There is at most one four-block column, all other nonbinary columns being ternary. If f counts the four-block columns, then E = c+f and d−f counts missing states relative to five per column. At c = 4 there are at most two nonprivate ternary gap incidences, and if a four-block column occurs all nonbinary gaps are private. At c = 5 at most one ternary gap is shared. At c = 6 all ternary gaps are private.

Call an occupied intersection of one block per nonbinary column a **cell**. In a joint display extend the block hulls of each such column to a connected partition of the tree by adding adjacent vertices until none are left. This can be done independently for every column. A partition with b blocks cuts b − 1 edges. Cutting all the named edges leaves at most

    1 + ∑(b − 1)

pieces, each with at most one complete signature. Thus this bounds the number of cells. Every private binary gap is in a cell.

Two labels are separated by a column if they lie in distinct blocks. A binary column can separate labels within at most one cell, since otherwise two blocks of a distinguishing coordinate would cross its cut. For any two columns the bipartite incidence graph of blocks on jointly active labels is a forest (M §18). A cycle would give a closed trail in a tree by contracting the disjoint hulls of one column and using the disjoint connecting paths from the other. In particular four occupied corners of two pairs of blocks are impossible. When a block shrinks to one label in a deletion, one can keep its old name and its one-vertex hull when applying such tests.

### Rooted tests

At a private binary gap x of i, root at x and try assigning x to one of the two blocks of i. Every display permits at least one of these assignments by choosing a separating edge. In all columns use the resulting block of x as the root block. For each block L away from the root impose the weak requirement (L,R) that a clade containing L avoid R, where R is the root block minus x. In a binary column this is exact. In any other column order the away blocks and enlarge each R by the earlier away blocks of the same column. The full test tries all such orders. It is exact. In a display order the highest vertices of the away hulls by increasing depth. A block at equal or shallower depth cannot have a leaf in the clade of a later block without touching its hull. Conversely these avoidances separate all the hulls.

As in §14, a conflict consists of a nonempty collection of requirements whose L sets have connected intersection graph and whose left union meets each corresponding R. Existence of a conflict is equivalent to failure for fixed requirements. This holds for restricted sets as well, keeping original state names when a block shrinks to a singleton. We give a short support bound applicable to all profiles here.

Suppose the weak test fails. First minimize the size h of a label set S supporting a conflict, then minimize the number m of requirements in such a conflict on S. We exclude x from S. Column i occurs since the other seven columns display. By minimality its conflict has left union S. Every selected L contains at least two labels of S, and in every connected growth order each new L enlarges the union. Otherwise a redundant set can be dropped, preserving connectivity and every remaining right contact. In particular h ≥ m + 1.

As in §14, call a label of S a cut label when removing it disconnects the intersection graph on the m requirements. There are at most m − 1 such labels, because restoring them to the graph with all of them removed decreases the number of components at each step, even if any particular one is restored last. Each of the z noncut labels must be the sole R contact on S for some selected requirement by minimality. Assign it to such a requirement. The assignments have distinct columns since their right sets agree within each column. Thus

    2 ≤ z ≤ m,        h ≤ m − 1 + z.

Call a requirement active on S if its R meets S. Start with any a active requirements and put cliques on their L sets in S. If this yields p components, including isolated labels, then m ≤ a + p − 1. Indeed add selected requirements joining components until connected. The nontrivial cliques so obtained give a conflict on S. This works even when the initial requirements were unselected.

Apply this with **all** a away blocks of a column assigned a noncut label. With g of that column's gaps on S, its cliques miss only the sole R contact and those g labels. Thus p ≤ a + 1 + g and m ≤ 2a + g. In particular an assigned binary gives m ≤ 5, or m ≤ 4 for i since at most two gaps remain in i. An assigned ternary gives m ≤ 6.

In these arguments a selected requirement is also called a vertex. An ordinary one is from a binary column. A weak vertex in a count of vertices means a nonbinary requirement before strengthening. In any minimum-support conflict every active left clique has size at most h−m+1, since starting with it takes at most h minus its size more cliques to connect the support. For the consequences below one can use the selection by support size just described. Particular criticality arguments from M specify their own minimal choice.

Suppose at least one assignment passes weakly. If another label y lies in the cell of x, exactly one assignment passes weakly. In fact, for any passing assignment and any orders, some conflict occurs by incompatibility. Its left union misses a whole nonbinary root block. Otherwise every strengthened requirement in it still has its weak R contact, contradicting passage. Thus the conflict misses the whole cell. Deleting y preserves these failures for every order. Consequently both assignments cannot pass. Call the weakly failing assignment α and the passing one β.

If there is a companion, deleting any companion or omitting any binary separator of the two labels forces α. Each active companion in the owner of the private label belongs to its β block. These are the [cell consequences in Part II](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#consequences-for-a-cell). The support of the failure α must contain the companion, so only one nonbinary column at most can receive a noncut assignment. Hence m ≤ 5 and at least three of the seven retaining omissions force β. In particular a passing admission can retain any two other specified columns.

## B. Zero to two nonbinary columns

Assume c ≤ 2. With no nonbinary column the all-binary bound of Part A suffices. In the absence of a private gap the cover itself gives 34 ≤ 24, impossible.

### Counts

For one or two nonbinary columns let $B,D$ count gap incidences in the binary and nonbinary columns respectively. Write $P$ for the number of labels private to binary columns. The number of incidences at labels of multiplicity at least two is at most $2(B+D-n)$. In particular

$$
 P\ \ge\ 2n-B-2D.
$$

If at least two nonbinary gap incidences are nonprivate we can add two to the lower bound. Each binary has at most two private gaps. A cell is a complete signature on the nonbinary blocks. Every private binary label has such a signature. With two nonbinary columns having $t,u$ blocks the occupied cells form a bipartite forest on the blocks by M §18. Thus any choice of $a,b$ blocks on the two sides supports at most $a+b-1$ occupied cells when both counts are positive.

With two nonbinary columns all six binaries have gaps. Indeed if only $q\le5$ have gaps then $n\le 3q+4-\lceil q/2\rceil\le16$. Consequently

$$
 B\le18,\qquad 2\le D\le4,\qquad t+u\le10-D\le8,\qquad
 12\ge P\ge16-2D.
$$

Here $D\ge2$ follows from $B+D\ge n+3$.

### Weak tests and private pairs

Root at a private binary gap $x$ of $j$. Use the two assignments in $j$, the ordinary rooted requirements for the binaries, and one weak requirement per away block of each nonbinary column. Within a nonbinary column the weak right set is the root block minus $x$. For the full test order its away blocks and require each also to avoid the earlier blocks, as in Part A.

For a weak failure, minimize support size h and then the number m of requirements as in Part A. The failure uses the owner j. Write z for the number of noncut labels and d for the number of cut labels on that support.

An assigned ordinary column therefore gives m ≤ 5, and j if assigned gives m ≤ 4. If m ≥ 6, both nonbinary columns must be present and assigned, z=2 and h=m+1. A three-block column then gives m ≤ 6. The remaining possibility is two four-block columns, since their total block count is at most eight. Each has one gap, so m ≤ 7. Equality requires both specified gap labels on the support.

If m ≤ 5 and h ≥ 8, we must have m=5. The distinguished j cannot be assigned, so z ≤ 4. Then d=z=4 and h=8. On removing all four cut labels there are five components, since five is both the upper bound and the number needed for four successive reductions. Each cut label occurs in exactly two left sets, by restoring it first, and each other label occurs in just one. Thus the sum of left sizes on S is h+d=12. At least two assigned columns are ordinary and their left sizes are at least 8−1−3=4. Together with the three other sizes of at least two this gives at least fourteen, impossible.

Two failing assignments would have supports covering all labels other than x, since either assignment must be possible after deleting any uncovered label. Two supports of size at most seven cannot suffice. Even two of size eight overlap on the prescribed gaps and cannot cover sixteen labels. Thus at least one assignment passes weakly.

If $x$ has a companion in its cell, the two assignments cannot both pass weakly. Every full comparison conflict for a weakly passing assignment misses an entire nonbinary root block in its left union. Thus it misses the whole cell and survives deletion of the companion. Write $\alpha_x,\beta_x$ for the weakly failing and passing assignments. Deleting any companion forces $\alpha_x$, as does omitting any binary separator of $x$ from that companion. Its opposite block at the root would meet the cell, so the separator cannot occur in such a conflict.

At least three omissions retaining $j$ force $\beta_x$. Indeed any weak support for $\alpha_x$ contains the companion. Every weak right set contains that label. Of the at least two noncut labels assigned to requirements with a unique right contact in §14, at most one can therefore be assigned to a weak requirement. A binary assignment gives at most five vertices by the growth bound. The conflict includes $j$ and persists in at least three omissions.

### A paired owner cannot separate another private pair

This lemma applies whenever the orientation and admission results of Part A hold for the two pairs. In particular we will also use it later with more nonbinary columns. A private pair consists of two gaps private to the same binary owner with both labels in one cell. A separator of the pair puts the two labels in different blocks.

**Claim.** If $x,y$ are a private pair owned by $j$, then $j$ cannot separate a private pair $u,v$ owned by $r$ in another cell.

### A separator outside the two owners

Suppose $j$ separates $u,v$. Write $G_j=\{x,y,z\}$ for its gaps, and $G_i$ for the gaps of any other binary $i$. A separator of $x,y$ exists, since otherwise deletion of $y$ and restoration beside $x$ would display the full family. A binary cannot separate both pairs. In a distinguishing nonbinary column two different blocks would have to cross its separating edge.

Suppose first that some separator $s$ of $x,y$ is different from $r$. Thus $u,v$ are active in $s$ and in the same block. On labels active in both $s,j$ at most two of the four block intersections occur. Four contradict joint display. With three, the missing intersection could be supplied by assigning one of $x,y$ to the required side of $j$, since $s$ separates them. For the passing assignment retain $s$ in an admitting omission. For the failing assignment delete the other member of $x,y$. This loses none of the original intersections, as that member was a gap of $j$. Either way we get four intersections.

The block of $s$ containing $u,v$ already meets both blocks of $j$. Its opposite block is therefore contained in $G_j$. It has at least two labels and contains just one of $x,y$, so after naming them it is exactly $\{x,z\}$. This argument applies to every such separator outside $r$. None can have block $\{y,z\}$, since it would require the quartet $yz\mid xu$ against $xz\mid yu$ from $s$.

We show that $z$ agrees with $x$ wherever $z$ is active.

* If $r$ separates $x,z$, the small block of $s$ crosses the edge of $r$. Thus the large block of $s$, containing $y,u,v$, stays on one side. This forces $u$ to the side of $y$ in $r$ both in a passing admission retaining $s$ and on deletion of $v$. These two displays give opposite assignments, impossible.
* Every other possible disagreement is in a column $h$ keeping $x,y$ together, by the description of the separators. The block of $x,y$ crosses the edge of $s$, so the block $Z$ of $z$ in $h$ lies in $\{z\}\cup G_s$. Choose $w\in Z\setminus\{z\}$. Then $w$ is active in $j$, since $x,y,z$ are all active in $s$. The private labels $u,v$ are active in $h$, lie outside $Z$, and are together there. Indeed for a binary there is just one other block, and for a nonbinary column they are in the same cell.

  Compare a passing admission at $x$ retaining $s,h$ with a display deleting $y$. In both, the block containing $u,v$ in each of $s,h$ crosses the edge of $j$. Hence $x,z$ in $s$ and $z,w$ in $h$ must each stay together across that cut. This fixes $x$ on the side of $w$ in both displays, again impossible.

Deleting $z$ now allows its restoration beside $x$, since both are gaps of $j$ and all further gaps of $z$ are singletons. This contradiction excludes every separator $s\ne r$.

### The reciprocal case

It follows that $r$ separates $x,y$. Interchanging the pairs in the preceding result, $j$ is the only separator of $u,v$. Every other binary keeps each pair together.

For any column $H\ne j,r$ keeping the pairs in different blocks, its block of $x,y$ is contained in $G_j$. Indeed the block of $u,v$ crosses the edge of $j$. An active label of $j$ in the block of $x,y$ would therefore fix the assignment of $x$, yet both assignments occur with $H$ retained, by omitting $r$ and by a passing admission. Symmetrically its block of $u,v$ lies in $G_r$. A binary has at least fourteen active labels, so cannot have both blocks so confined. Thus all remaining binaries keep the four labels together.

Choose a display omitting $r$ and a separating edge $e$ of $j$. It assigns $x$ to $\alpha_x$. We move a group $D$ to the edge $e$. Normally $D=\{x,y\}$. If some distinguishing nonbinary column $T$ has block $\{x,y,z\}$, take $D=\{x,y,z\}$.

In the latter case, for every $H\ne j,r$ the label $z$ is a gap, in the block of $x,y$, or in the block of $u,v$. Otherwise its block contains another label active in $j$ and misses both pairs. Compare the chosen display with a passing admission at $x$ retaining $T,H$. In both, the $u,v$ block of each column crosses the edge of $j$. Therefore $T$ puts $z$ with $x$ and $H$ puts $z$ with that fixed active label. This contradicts the two assignments.

Detach the leaves of $D$, retaining the old edge $e$ and any subdivision vertices for now. The path between $u,v$ still uses $e$. Attach a pendant subtree at a new subdivision point of $e$, with $x,y$ a cherry and, if present, $z$ its sister leaf. In each column keeping all four labels together the common hull already uses $e$ through $u,v$. The only extensions it needs are into the new subtree. In each distinguishing nonbinary column the block of $x,y$ is entirely in the pendant subtree. Its hull is disjoint from the $u,v$ hull even if the latter extends to the sister leaf $z$. Every further block avoids $e$ and has no moved labels. Thus all retained columns still display. Prune unused twigs and suppress degree-two vertices as needed.

The two segments of the subdivided edge allow either assignment of $x$ in $j$, because every moved label is a gap of $j$. In particular $\beta_x$ occurs in the omission of $r$, contrary to the separator denial. This proves the claim.

Consequently p same-owner pairs in p different cells need p distinct separators, none an owner of one of those pairs. Since every binary has at most two private gaps the owners are distinct too. In particular six binaries permit at most three such cells.

### A restriction on two different owners

Let $x,y$ be private binary labels in the same cell with distinct owners $j,l$. Put $G=G_j\cup G_l$, where $G_i$ denotes the gap set of $i$. Then $|G|\le6$ and $G$ contains at most four private binary labels.

There is an omission $d$ retaining $j,l$ that forces both $\alpha_x,\alpha_y$. In a display of that omission the cut of each owner separates $x,y$. **Among the retained nonbinary columns at least one of the following alternatives holds.**

* A column has its root block and two away blocks entirely in $G$. These three blocks are pairs partitioning $G$, with root pair exactly $\{x,y\}$. The column has at least four blocks, since there are more than two labels outside $G$.
* Two columns have their root blocks entirely in $G$, and at least one of them has a further block entirely in $G$. If the other has no such further block it has two gaps in $G$.

Here and below the root block of a nonbinary column is the block containing $x,y$.

#### The omission and order of the comparisons

As in Part A, $\beta_x$ joins the block of $y$ in $j$. Take comparisons from a display omitting $j$. A conflict for $\beta_x$ then uses $j$ and its left union avoids $y$, which proves the assertion. Likewise $\beta_y$ joins the block of $x$ in $l$. If a binary separates $x,y$, omit it. Otherwise omitting $l$ admits $\beta_x$ by placing $x$ next to $y$. The six-omission merger cap gives another omission $d$ denying $\beta_x$ and retaining $j,l$. Admitting $\beta_y$ there would again permit moving $x$ beside $y$, proving the simultaneous denial.

Name the original blocks of $j,l$ by bits 1 for the $\alpha$ side and 0 for the $\beta$ side. In a display omitting $d$, choose separating edges of $j,l$. Each lies on the $x$–$y$ path. Cut at them and give each resulting interval its two bits. Call it actual if it has a label active in both owners. Every other interval is contained in $G$ on labels. Each away hull of a nonbinary column is off the path, so is in one interval. **In each retained nonbinary column order the away blocks in nonactual intervals first.** This can be done in the display rooted at $x$. Within each interval preserve an order supplied by the display. Across different intervals the away hulls are in different branches off the path, so either comparison holds.

#### Three contacts

Reverse $j$ to $\beta_x$, retaining these orders. Take a conflict in this omission and write $W$ for its left union. The conflict uses $j$ and misses a whole root block of some retained nonbinary column $N$, by weak passage. In particular it misses $y$, so it uses no original binary separator of $x,y$. Apart from $j,l$ each left set in the conflict is in a single interval. For a binary keeping $x,y$ together its opposite block also misses the path.

The left set of $j$ is $j_1$. Its right contact beyond its edge requires $l$ with left set $l_1$, since an intersection chain from that contact cannot leave its interval before it reaches one of these owners. This gives an interval $01$. Similarly the right contact for $l$ gives $10$. An intersection chain joining the left sets of the two owners gives $11$. Thus all three intervals occur and there is no $00$. In particular $S=j_1\cup l_1$ contains all labels active in both owners. The root block of $N$ is contained in $G$.

Keep both owners. For each of the three contacts use a direct common label if the interval is actual. Otherwise keep the intermediate vertices of the indicated chain from the conflict. Each such chain stays in its nonactual interval and has two distinct endpoint labels in $W$, one active in each owner. These choices preserve connectivity and both owner right contacts. If every kept intermediate vertex had its weak right set meeting $S$, this would already give a weak conflict for $\beta_x$.

Thus some kept intermediate vertex has a left set $K\subseteq G$ and a weak right set missing $S$. Its root block is contained in $G$ too. It cannot be binary by the gap bound. Call its column $H$. If $H$ has two away blocks in $G$, we have the first alternative. Otherwise $K$ is its only away block in a nonactual interval. It came first in our order and was never strengthened. Its root block therefore meets $W$, so $H\ne N$. If $N$ has no away block in $G$, the two endpoint labels of the chain using $K$ are both gaps of $N$. They miss its root block and their interval cannot contain an away block of $N$. This proves the second alternative.

#### Two private labels per cell when P = 12

For this paragraph suppose c = 2. All six binaries have gaps, so we can use the five-omission bound for private mergers.

Suppose P=12 and a cell C contains at least three private binary labels. Each binary has precisely two private gaps and one shared gap. Choose two different owners j,l represented in C. The first alternative is impossible because it gives a root pair, while the root block contains all three labels. Hence the blocks on C of both nonbinary columns lie in G_j ∪ G_l. All private labels in C therefore belong to these two owners. After naming them, two belong to j. By copying, some binary s separates this pair. It is neither j nor l. At a private member of l, the passing assignment in l joins all active companions of the cell, so l cannot separate the pair.

Both private gaps a,b of s are outside G_j ∪ G_l. In either nonbinary column the block on C crosses the cut of s. Any other block containing a or b must be confined to G_s. An active companion would force the corresponding private merger in all six joint omissions, impossible by the five-omission cap. Two distinct such blocks would require at least four gaps of s. Thus a,b agree in both nonbinary columns and form a private pair in a different cell. By the paired-owner exclusion s cannot separate the private pair of j. This proves the bound of two private labels per cell.

### One nonbinary column

Only the first alternative is possible for different owners. Hence any block with different owners is exactly a pair. A single owner has at most two private gaps. With $B\le21$ and at most $5-D$ blocks, this gives

$$
 13-2D\le P\le 2(5-D),
$$

a contradiction.

### Two nonbinary columns force a single owner for the private labels in each cell

#### A four-block column paired with a three-block column

Suppose the first alternative is witnessed by a four-block column $T$. Its remaining block contains at least $P-4$ private binary labels. Since the other column has three blocks, $D\le3$ and hence $P-4\ge6$. No cell on that remaining block can have different owners. In either alternative for such a cell, its root block in $T$ would have to fit inside the gaps of two owners, which contain at most four private labels. Indeed only $T$ could give the first alternative.

The six or more labels therefore give exactly three private pairs in the three available cells. Their owners are distinct from $j,l$, since all of $G$ was used by the other three blocks. None of those three owners can separate any of these pairs by the private-pair bound. Nor can $j,l$ do so. In the omission $d$, retaining $T$, each cut already separates $x,y$ in a different block of $T$. There is just one remaining binary for three required separators.

#### Eight blocks in total

Here $D=2,\ P=12$, and all nonbinary gaps are private. Indeed the necessary six binary nonprivate incidences exhaust the excess bound. The second alternative would require two blocks in $G$ in **each** column. The private labels outside $G$ then have at most $(t-2)+(u-2)-1=3$ cells. At most two private labels per cell are possible by the $P=12$ consequence above, whereas at least eight labels are needed.

For the first alternative let $T$ be the column with three pairs partitioning $G$. Suppose the two block counts are five and three. Only the five-block column can serve as $T$. Any different owners of two private labels outside $G$ would need three whole blocks of this same $T$ in their own gap union $G'$. The new owners are distinct from $j,l$. Thus $G'$ misses $x,y$ and also the other private gap of each of $j,l$, since every binary has two private gaps. At most one of the original three pairs can be in $G'$. Of the two remaining blocks at most one can be a pair, as together they have eleven labels. This excludes the new different owners. The eight or more private labels outside $G$ occupy at most $2+3-1=4$ cells. They require four same-owner pairs, which is impossible.

With two four-block columns, all eight or more private labels outside $G$ lie in the remaining block of $T$. Thus each of the four blocks of the other column contains exactly two such labels, by the two-per-cell bound. A pair of different owners there cannot give the first alternative in $T$, since its root block is large. Nor can it do so in the other column, where three blocks would have at least six private labels. This again requires four same-owner pairs.

#### At most seven blocks in total

Name the block counts $3,u$, where $u=3$ or $4$. The first alternative has been excluded. In particular every cell with different owners must have both root blocks contained in the gaps of those two owners. We have $D\le7-u$, so $P\ge2u+2$.

If each column has two blocks in $G$, the remaining block of the three-block column has at least $n-2-6\ge9$ labels. None of its cells can have different owners by the root-block condition. The private labels outside $G$ thus number at most $2(u-2)$, whereas at least $P-4\ge2u-2$ are needed.

Otherwise one column has two gaps in $G$, so it has three blocks and the improved count gives $P\ge2u+4$. The other has at least two blocks in $G$. The private binary labels outside $G$ have at most $2+(u-2)-1=u-1$ cells. For $u=3$ they again lie in a block of at least nine labels of the other column, excluding different owners. For $u=4$ we have $P=12$, so again at most two private labels per cell occur. The bound $2(u-1)$ contradicts the required $P-4\ge2u$.

### Counting the remaining cells

Every cell now has at most two private binary labels, with one common owner. Let $p$ count cells with two such labels. We have

$$
 3\ge p\ge P-(t+u-1)\ge (16-2D)-(9-D)=7-D.
$$

For $D\le3$ this is impossible. The only remaining case has $D=4,\ p=3,\ P=8$, two ternaries and all five available cells occupied by private labels. Equality also forces $n=17,\ B=18$. The excess is five and the ten nonprivate binary incidences already attain twice the excess. Thus five shared labels each have two binary gaps. All ternary gaps are private. The thirteen binary-gap labels are all active in both ternaries.

#### Shared labels in a private label's cell

Every member of the cell of a private binary label $x$ is a gap of its owner $j$, by the path argument of Part III. Here are the details for the changed numerical bounds and the possible extra binary cuts.

Suppose $y$ in this cell is active in $j$. Then $\beta_x$ joins $y$, as proved above. Use a display of a retaining omission denying $\beta_x$, which exists by the merger cap, and choose all binary cut edges. The edge of $j$ lies on the $x$–$y$ path. When the two away blocks of a retained ternary project to different points of that path, strengthen just the larger one, breaking ties arbitrarily. Otherwise use the comparison of the display. In a conflict on reversing $j$ to $\beta_x$ the left union $W$ misses a whole root block of some ternary $N$, hence misses $y$.

Call the conflict's binary vertices with cuts on that path principal. These include $j$, whose left set is toward $x$. Every other principal left set is toward $y$ and its column has a gap at $y$. Cut the path at the principal edges to obtain intervals and let $S$ be the union of the principal left sets. Every other left set is in one interval. A chain from $j$ toward its right contact must reach another principal vertex, with cut strictly before that of $j$ in the direction from $x$ to $y$. Let $l$ have the earliest cut. Three distinct intervals meet $S$, as seen from the right contact of $l$, the joining chain from $j$ to its first other principal vertex, and the right contact of $j$. Indeed each interval meeting $W$ meets $S$ by connectivity. All labels active in both $j,l$ lie in $S$, so the missed root block is contained in $G_j\cup G_l$, of size at most six.

Keep the principal vertices and realize their connectivity and right contacts by chains with no principal intermediates, using direct contacts whenever available. Each necessary intermediate chain lies in an interval $I$ where two prescribed principal blocks have no actual common label. Excluding $x,y$, this leaves at most four labels, all binary gaps. For a pair involving $j$ remove $x,y$ from the two gap sets. For any other pair both columns have a gap at $y$. Neither $x$ nor $y$ occurs in $W$.

For such an $I$, a label of $S$ there is active in $N$, so one away block of $N$ lies in $I$ and has size at most four. Its other away block has size at least $17-2-6-4=5$, so lies in another interval. The small block came first and cannot occur in the conflict since the root block misses $W$.

If a kept intermediate vertex in $I$ has weak right set missing $S$, its root block also lies in $G_j\cup G_l$. A binary is impossible since $6+4+3<17$. For another ternary its large block intersects the large block of $N$, as at least $17-6-4-4>0$ labels lie outside that gap union, the four possible intermediate labels and the two ternary gap sets. A third interval meeting $S$ would have a label of $S$ in neither root block nor any away block of these two columns. The gaps are private, so the columns must coincide, yet the small block of $N$ could not occur. Hence all kept intermediate vertices have weak right contacts in $S$. This gives a weak conflict for $\beta_x$, proving the property.

#### No third label with two private labels

Each cell now has size at most three, as its members are gaps of a single owner. A cell with two private labels cannot contain a third label. We prove that some pair would have no separator. Let $G_i$ be this three-label cell and take a private root. In the omission of a separator, reversing $i$ to the passing assignment gives a conflict outside $G_i$, joining opposite sides of $i$. One other left set $L$ meets both sides. Its root block lies in $G_i$ by the two assignments, so it is a ternary with root block $G_i$, since a binary would lack a right contact.

Write G for this cell. A separator b of G necessarily separates the chosen private root x from some member y, since x is active in b. Delete the remaining z for the failing assignment. For the passing assignment retain b and the ternary with root G. Suppose L has a member active in b. In both displays the b cut meets the surviving G hull. The i cut lies in the hull of L, on the same named side of b in both displays by this active contact. The entire opposite side of b is on the x side of i, since the surviving G hull crosses b and misses the i cut. Any exterior label in that opposite b block survives the deletion of z and is active in i. It would force the same assignment in both displays. Hence this b block is a pair inside G.

All such pair blocks agree. Each separator with a pair has the third member of G active in its other block, so two different pairs and a common active exterior label give four intersections. For any separator not covered by this argument, L lies among its at most three gaps. The members of L are then binary gaps and are active in both ternaries. Thus L contains the whole cell of any of them, and in particular a private binary gap, identifying the only possible exceptional separator. When it exists, the remaining ternary block has at least 17−2−3−3 = 9 labels. The block lies to one side of the exceptional cut since the G block crosses it. The other side must use a ternary gap unless it is a pair from G. The large block supplies a common active label with any pair separator, and that ternary gap supplies the other exterior corner if the exceptional separator splits that pair. Thus a pair of G is left unseparated. Every pair contains a private member, contradicting copying. The three cells containing private pairs have no room for a shared label, and each of the remaining two cells can hold at most two shared labels. This accounts for only four of the required five. This excludes all cases with at most two nonbinary columns.

## C. Seven-column bounds

These auxiliary results concern taxon-minimal and column-minimal incompatible families of at most five states per column. No minimality in the number of states is assumed. In this part e counts gap incidences above the number of labels, and E counts blocks above two per column.

### A seven-column bound

Suppose K is taxon-minimal incompatible, has seven essential columns of at most five states, and has at least fourteen labels. Every label has a gap by M §1, since every six columns display. Then

* K cannot have E = 0.
* K cannot have E = 1 and e ≤ 2.

For E = 0, at most 21 gaps give a private gap. Root there. In each assignment the conflict includes the assigned column since the other six display. The two ordinary supports of M §14 use at most six labels each besides the root, contradicting minimality.

#### Six labels suffice in the one-ternary weak test

Let E = 1 and root at a private binary gap, assigning it to one block. Use a weak test at the sole ternary. We give a small improvement to the support bound in §14. Use its notation, with m requirements in a minimal conflict and h labels on a minimal support S. We have m ≤ 5 and h ≤ 7. Suppose h = 7. Then m is four or five. Each ordinary vertex assigned a noncut label has left size at least three on S, since it has just one right contact and at most three gaps. At most one assigned vertex can be nonbinary since the weak right sets agree.

For d = m−1 cut labels the components after their simultaneous removal are single vertices. Thus the sum of left sizes is at most 7+d. For m = 4 its lower bound is 3·3+2 = 11 above 10. For m = 5 it is 2·3+3·2 = 12 above 11. The only remaining case is m = 5 and d ≤ 3. The distinguished assigned column cannot receive a noncut label since its left size is at most h−m+1 = 3 and it has at most two gaps. Thus d = 3, with four noncut labels and at least three ordinary vertices of left size three.

Let p be the number of components after removing the three cut labels. If p = 4, the sum of maximum left sizes per component is at least 3+3+2+2 = 10. The bound of §14 is 4+3·2 = 10. Equality requires that in each component the largest left set contains every label touching that component. Indeed the bound counts each noncut label once and each cut label at most twice over the components. In the two-vertex component this gives a redundant left set, contrary to minimality.

If p = 5, the sum of all five left sizes is at least 3·3+2·2 = 13, and the bound is 4+3·3 = 13. Therefore each cut label touches three vertices. Restoring any first cut label joins three vertices, and each of the remaining two must still decrease the component count. Thus any two of the three triples of vertices intersect in exactly two vertices. Their union has size five by connectivity. Inclusion and exclusion gives two common vertices of all three triples. These vertices have identical left sets on S since the maximum size is three. Again one is redundant. This proves h ≤ 6.

Now suppose e ≤ 2. At least 14−2−2 = 10 labels have private binary gaps. Group them by their block in the ternary T. The cell argument of M §§18–20 applies. Indeed two weak failures at a private root would use at most thirteen labels with the root. Every strengthened conflict for a passing assignment misses the T block of the root. The projection uses the two away blocks of T, and a cell of size four has a common active exterior label for any two binary columns. These steps need only the single-label deletion displays and three-gap binary bounds. Consequently there are at most three private binary labels per cell.

Indeed e ≤ 2 permits at most two shared labels, and at most two private labels belong to the ternary as gaps. Ten private binary labels do not fit in three cells of capacity three. This proves the bound.

### Two excess blocks and at most one excess gap incidence

Let K be incompatible with seven columns of at most five states each. Assume every six columns display and every proper taxon restriction displays. Write n for the number of labels, E for the sum over columns of the number of nonsingleton blocks minus two, and e for the number of singleton incidences minus n. We prove

    E = 2, e ≤ 1  implies  n ≤ 13.

Also, for E = 1 and e ≤ 1 we prove n ≤ 12. This latter bound applies with six essential columns too, assuming every five display. The singleton cover and weak test before the one-ternary conclusion allow six columns. The admission counts after the test are unnecessary for that conclusion.

Suppose n ≥ 14 for E = 2, or n ≥ 13 for the auxiliary case E = 1. Every column has at least two blocks by essentiality. Every label is a gap somewhere by the singleton cover. At most one label is nonprivate and it can be a gap in just two columns. The nonbinary columns are one ternary, one four-block column or two ternaries. Let X be the labels active in every nonbinary column, where active means belonging to a block. Thus X consists of binary gaps. Group them into cells by their list of nonbinary blocks.

### A companion forces a short weak failure

Take a private gap x of a binary i with another label y in its cell. Root at x and try both assignments in i, applying the weak test to all nonbinary columns. Every weak conflict includes i since the other columns display. We first prove that at least one assignment passes the weak test.

Minimize first the number m of requirements in a conflict, then the number of ordinary requirements, then the size h of a support S. Thus connected growth is strict on both S and the full left union. With d cut labels and z = h−d, the counts of Part A apply to this choice too. Removing a noncut label with no sole right contact would preserve the chosen conflict on a smaller support. The active-clique bound follows by minimality of m. Thus h ≤ 7 and m ≤ 6, as in Part B. Indeed m ≥ 6 requires two assigned ternaries, giving m = 6 and z = 2, while h = 8 at m = 5 was excluded there by the sum of left sizes.

Every noncut label is assigned to a different vertex with just that right contact on S. At most one assignment per nonbinary column is possible.

**A support of size seven must assign two noncut labels to weak vertices of different columns.** For m = 6 both assignments must be ternary. For m ≤ 5 use h ≤ 2m−1, so m is four or five. Assigned ordinary vertices have left size at least three on S because they have at most three gaps. When d = m−1, the sum of left sizes is at most 7+d by §14. For m = 4 we must have d = 3 and z = 4. Three assigned ordinary vertices would give at least 11 above 10. For m = 5 and d = 4 we have z = 3. Two assigned ordinary vertices would give at least 12 above 11. Finally for m = 5 and d ≤ 3, z ≥ 4 and each assigned ordinary vertex needs all three gaps on S by the left size bound h−m+1 = 3. Three such vertices would use nine gap incidences on seven labels, impossible since e ≤ 1.

In particular h = 7 is impossible for a single nonbinary column. For two ternaries it implies that S misses y, which belongs to both weak right sets and cannot be their two different sole contacts.

If both assignments fail, their supports must cover every label other than x by taxon minimality. With two ternaries this forces n = 14 and disjoint supports of sizes seven and six, with y on the latter. Indeed two sevens would both miss y. With a single nonbinary column the only possibility is n = 13 and disjoint supports of size six. In either case consider the size-six support S containing y. Every supported label is critical to its own conflict on the full label set, since the opposite failure survives its deletion. We show directly that S is impossible.

Write W for the full left union of this conflict and D = W minus S. The left set of i meets D since it supplies the opposite conflict with a right contact on the disjoint support. A noncut label can be assigned to a vertex having it as its sole right contact on all of W by criticality. At most one assignment is weak, and any such assignment must be at y, since y lies in every weak right set. An ordinary vertex of left size two on S with a sole right contact on W uses all three gaps on S, so its left set contains D. The distinguished vertex i has at most two gaps.

Here m = 4 or 5. We give the criticality argument in detail.

* For m = 5 the left sets on S are edges of a tree on six labels. With b leaves there are at least b−1 assigned ordinary edges, none equal to i. Each meets every other edge whose full left set meets D. Indeed in a connected growth order starting with such an assigned edge, all of D is covered and just four labels remain for four strict increases. A disjoint edge on S meeting D could be taken second and would add two. Thus the assigned ordinary edges and i are pairwise incident. They exhaust the maximum possible degree b at their common vertex v. There is exactly one weak assignment, at the leaf y. Deleting v leaves all its incident edges connected via a common exterior label from i. Hence v needs a sole right contact on W. No weak column can supply it, since all have y as a right contact. A further ordinary vertex with that sole contact would also contain D and its edge would meet i and an assigned edge, forcing it to be incident at v. This is impossible.
* For m = 4 each left size on S is two or three. Any two sets of size three meet on at least two labels by strict growth as in M §15. If d = 2 all four vertices are assigned. The left size of i is three. After deleting either cut label, every ordinary vertex stays connected to i via a second common label of S or via D. All right contacts survive. The only possible weak vertex cannot lose its last attachment upon removing each of two distinct labels.
* If m = 4 and d = 3, the cuts are the edges of a tree on the four vertices. One left size is three and the rest are two. There is just one unassigned vertex g. Each cut reconnected on W by a common exterior label must be the sole right contact of g. A group of t vertices containing such a label reconnects at least t−1 cuts, those of the subtree spanning them. If i has size two then g = i with at least two right contacts on S. Some assigned ordinary vertex of size two shares an exterior label with i, reconnecting a cut, impossible. If i has size three, at least one other assigned ordinary vertex shares that exterior label. If g = i there are at least two such others. If g is weak, it cannot have a cut as sole right contact when another weak vertex is assigned, since both then have the noncut contact y. Without an assigned weak vertex there are at least two other assigned ordinary vertices. Finally if g is ordinary and different from i, its sole contact at a reconnected cut implies that it also contains D, again reconnecting at least two cuts. All cases contradict criticality.

This proves weak passage for at least one assignment. For a passing assignment every full choice of comparisons fails. Any conflict for these comparisons misses a whole nonbinary root block in its left union, since otherwise it already fails weakly. In particular the failure persists upon deleting y. Thus there is exactly one passing assignment β and one failing assignment α. Deleting y forces α, so every weak support for α contains y. The chosen support therefore has h ≤ 6, since any support of size seven of the chosen kind misses y. This gives m ≤ 5 by strict growth. With seven columns we obtain two useful consequences.

1. At least two of the six omissions retaining i admit β, since at most four can remove another column of the weak conflict.
2. Omitting any binary separator of x,y forces α. Such a separator has y in its left set and hence occurs in none of the full comparison conflicts for β.

### At most two private labels per cell

The argument of M §§18–20 now applies to the set C of all private labels in a cell if it has size at least three. Its assignment facts were proved above. The projection uses cliques on all non-root blocks of the nonbinary columns, which works unchanged for a four-block column with the comparisons of Part A. A common active label outside C for a conflicting pair when |C| = 3 or 4 exists by n ≥ 13 and at most three gaps per binary.

In detail, the projection and corner count force |C| = 3 and give two distinct H(C) components entirely in the gaps of one binary. Each has size at most two. At least one consists only of private labels, since there is at most one nonprivate label. It cannot be a singleton, since a private binary gap outside C lies in a non-root block of some nonbinary column. If it is a pair, its labels agree in every other column by the copying argument at the end of §20. This too is impossible.

The one-ternary case now fails, since |X| ≥ n−2 gives at least ten private labels in at most three cells. This proves the auxiliary bound. The four-block case also fails, since |X| ≥ n−1 gives at least twelve private labels in at most four cells. Henceforth let T,U be the two ternaries. At most five cells occur by the incidence forest of §18. T and U cannot share a gap, since then at least n−3 ≥ 11 labels in X would all be private.

### A cell containing a private gap of i contains only gaps of i

Let x be such a private gap, and suppose a companion y is active in i. The assignment β puts x in the block Q of y. Indeed take the comparisons of a display omitting i. Any conflict for β includes i and misses y in its left union. Thus the opposite block P misses y.

#### A smaller instance denying β

We claim there is a displayable deletion K₀ of one column other than i or one label other than x,y which still denies β. If x,y have a separator, omit it by consequence 2 above. Otherwise merge x,y into one marker m. In i use the state of y, and elsewhere the state of x. Call this table H. Its display is equivalent to a display allowing β in K. Delete y and rename x after assigning β, or expand m to a cherry. This equivalence also holds after the indicated deletions. H is incompatible, but H without i and H without m both display by the corresponding restrictions of K.

If the claimed deletion does not exist, H has seven essential columns, all six-column displays and taxon minimality. The marker m must be a gap by the singleton cover. This requires a former block consisting of just x,y. It cannot be binary, since its column would become redundant. Thus at least one ternary loses a block. If both do, the all-binary bound of M §16 rules out n−1 ≥ 13. If just one does, H has e(H) ≤ e(K), since at least two old gaps are lost and only one created. This contradicts the thirteen-label one-ternary exclusion just proved. This proves the claim.

#### Projection along the path from x to y

Use the path argument of Part III on K₀ with the following choice of comparisons. Keep the original block and gap designations even if a block has shrunk to one label. There are at least thirteen remaining labels. Write G for the union of the remaining gaps of i and of every retained binary having a gap at y. Thus |G| ≤ 8, since there are at most two such latter columns and they share y.

Choose a display of K₀ rooted at x, and a separating edge for each binary. The edge of i is on the x–y path, with P toward x. Each ternary away hull avoids the path, since its root block contains x,y. When the two away blocks project to different points and exactly one has labels outside G, strengthen only that one. Both comparisons are valid for such distinct projections. In all other cases use any comparison valid in the display.

Reverse i to β, keeping the comparisons. There is a conflict, including i, because the deletion denies β. Its left union W misses the root block O of a retained ternary N by weak passage in K. In particular W misses y.

Call a binary vertex of the conflict principal if its chosen edge is on the path. The left set of i is now P, its right set Q. Every other principal vertex has its left set toward y and must have a gap at y, since W misses y. All nonprincipal left sets lie in individual branches off the path. Cut at the principal edges, using each distinct edge once, and call the ordered regions intervals. Let S be the union of the principal left sets. Every interval meeting W meets S by following a chain of intersecting left sets to the first principal vertex.

At least three intervals meet S. The right contact of i requires another principal vertex. A chain joining i to its first other principal vertex needs a common interval of their left sets. Thus some other principal edge comes strictly before the edge of i. For the earliest such edge the right contact lies before it. The joining interval is between this earliest edge and the edge of i, and the right contact of i lies beyond its edge. Also every label outside G lies in S, since a label active in i and the earliest principal column belongs either to P or to the latter left set. In particular x,y belong to G and O is contained in G.

Join the principal left sets by chains without intermediate principal vertices, and likewise supply each principal right contact from a principal left set via such a chain. Use a direct intersection whenever possible. For each connection still needing intermediaries, the two required sets meet a common interval I, but are disjoint. They belong to different principal columns since opposite sides of one edge cannot meet the same interval. Every label of I other than x,y must be a gap of at least one of those two columns, since otherwise it supplies the direct contact. Thus I lies in G. The chain has two different endpoint contacts in W in this interval. Both are binary gaps, so at least one is active in N by e ≤ 1. It lies outside O. Consequently an entire away block M of N lies in I. The other away block D contains every label outside G except possible gaps of N. It lies in a different interval, and by our choice of comparisons only D was strengthened. The vertex for M cannot occur since its weak right set misses W.

Every retained intermediate vertex in I has a **weak** right contact in S. Otherwise its root block lies in G as well as its left set. For a binary this covers at most 8+3 labels including its gaps. For a ternary, it must be a different column from N, by the exclusion of M. Its other away block D′ meets D, since outside G there are at least five labels and at most four gaps of the two ternaries. Hence D,D′ lie in the same interval. In a third interval meeting S, different from I and the interval of D, a label of S would be a gap of both ternaries. This has already been excluded.

The principal vertices and retained chains now give a weak conflict on reversing i. This contradicts weak passage, proving the cell claim.

### Saturation and two transpositions

Every cell has size at most three, and a nonsingleton cell consists of gaps of a single owner i, the gap column of each of its private labels. One column cannot own two such cells, since that would need four gaps. Every pair in such a cell needs a separator. Otherwise one could copy the other private label, or restore a shared label next to a private one, since it is a gap wherever the private one is. Thus a cell of size a needs at least a−1 distinct binary separators for a ≤ 3. No binary separates two different cells, since it would cross two different blocks of a distinguishing ternary in a joint display. There are only five binaries. With t cells,

    5 ≥ |X|−t ≥ n−4−5 ≥ 5.

Consequently n = 14, |X| = 10, t = 5, both ternaries have two gaps each, and every binary separates exactly one cell. Each pair cell has just one separator and each triple has two. The sizes are either five pairs, or one triple, one singleton and three pairs. Indeed a triple must contain the unique nonprivate label.

Draw an arrow i to r on the owners when i separates the cell of r. Each owner has one outgoing arrow to a different owner. For any ternary coordinate distinguishing the two cells, its block on the cell of i lies entirely in the gaps of i. In fact its block on the cell of r crosses every i cut in a joint display. Its block on the cell of i must therefore stay on one side. At a private label of i both assignments occur with the coordinate retained, by consequences 1 and 2. Thus there is no active label of i in that block.

On a directed cycle choose a coordinate changing along an arrow. It changes on every preceding arrow as well, since each block at the source of a change contains only gaps of that source and cannot contain another owner's private label. Thus all its values on the cycle are distinct. Three are impossible since three such blocks cover at most nine labels whereas twelve are needed. Every cycle is a transposition. Also no third owner can point into a transposition. A coordinate distinguishing its members would then have three distinct blocks all contained in the respective owners' gaps, with the same impossible count. Following arrows proves that all owners occur in transpositions. Five pairs are impossible.

There are therefore two transpositions, with the nonprivate label in the triple. Both ternaries have only private gaps. Each ternary distinguishes exactly one transposition, since distinguishing both would require four distinct blocks. Each transposition's two cells lie in the third block of the other ternary. The singleton cell's label lies in both third blocks. Indeed lying in a small block of only one coordinate would give an existing cell, and lying in small blocks of both would require gaps of two different owners. All four small blocks consist exactly of their cells, since they are contained in binary gaps, hence in X.

### Replacing the four private labels

Choose the transposition of two private pairs, with owners i,j and cells {x,y}, {a,b} respectively. Let T distinguish them. Its blocks are these pairs and the remaining block D apart from its two gaps u,v. The other ternary U keeps all four labels together in its third block. Every binary other than i,j separates a cell in one of the other two U blocks, so cannot split this third block. It is active on all four private labels.

The smaller blocks of i,j up to renaming are

    {a} ∪ B,        {x} ∪ C,

where B,C are nonempty subsets of {u,v}. Indeed D lies on one side of each cut since the opposite owner's pair crosses it, and the two gaps of T are private. The large blocks meet on D.

There are at most two original occupied corners of i,j. Given three, one could fill the missing corner by assigning x or y to the appropriate i block. The passing assignment occurs in an omission retaining j, and the failing one on deletion of the other private gap of i. This deletion preserves all original corners. Four corners are impossible. Thus B = C, since two distinct nonempty subsets of {u,v} would give at least two further corners besides the large-large one.

Take a display omitting j and a separating edge of i. The path from a to b uses it, so D lies wholly on the large side, including any i gaps in D. Subdivide this edge and move the four pendant leaves onto it in order a,b,x,y from the small side toward D. Every column other than i,j,T had the four labels in one block already using this edge. Its new hull stays within the old one and the new twigs. In T the two pairs now occupy disjoint segments avoiding D. The cut between a and b displays i. The cut between x and y displays j since B = C and all other active labels of j outside the four and C are on the large side. This displays K, the final contradiction.

## D. Forcing and ternary pairs

We return to the original family of eight columns on seventeen labels with c ≥ 3. All binaries have gaps.

### Weak assignments for three or four nonbinary columns

In the next support calculation suppose c = 3 or c = 4.

At a private gap of a binary column i, at least one assignment passes weakly. Use the argument of Part II of #23522, minimizing support size h and then the number m of selected requirements. Since there are at least two assigned noncut labels and at most one four-block column, m ≤ 6. We have h ≤ 8 for m ≤ 5, and h ≤ 5 + c ≤ 9 in general. A ternary assigned a noncut label needs both gaps on the support if m = 6.

### Nine is impossible

At h = 9 we have c = 4, m = 6 and z = 4 noncut labels. Form the connected graph of all active left cliques on this minimum support. This includes requirements outside the selected conflict. A non-articulation vertex must be a sole right contact on the support for some column, since otherwise deleting that label still leaves a connected union of active cliques and hence a smaller failure. By the same active-clique bound such a column cannot be binary at m = 6. Thus this graph has at most four non-articulation vertices.

For a connected graph with t non-articulation vertices, its graph blocks (maximal biconnected subgraphs and bridges) satisfy

    2 + Σ (size of graph block − 2) ≤ t.

Indeed for b blocks there are at most b−1 articulation vertices by the block tree, and the sum of block sizes is h+b−1. Thus the active graph has room for at most one block of size four or two triangles. Every left clique of size at least three lies in a block.

At least three assigned columns are ternary. Their away sets on the support have total size six per column, since each has its sole right contact and both gaps there. The active-clique bound gives an upper bound of four per away set. If there is a four-vertex graph block all these ternaries must have sizes four and two, since two disjoint triangles cannot fit in that block. The four-set is the same for all and contains none of the assigned ternary gaps. But the assigned ternary gaps have at least six distinct labels. If there are only three assigned ternaries then the four-block column occurs and all six gaps are private. With four assigned ternaries at least seven of their eight gaps are distinct. This is impossible on nine labels. Otherwise each of the assigned ternaries supplies two disjoint triangles, all using the very same pair of triangles. This leaves just three places for all their gaps, again impossible.

### Eight requires three nonbinary columns

At h = 8 and m = 6 all z ≥ 3 assignments are nonbinary. If m = 5, i cannot be assigned, whence z = 4 and d = 4 cut labels. The sum of the five selected left sizes is at most 8 + 4 = 12, as in M §14. Each assigned binary would have left size at least four on this support, and each other selected left size is at least two. Thus at most one assigned column is binary.

Any assigned ternary again has both gaps on this support. Indeed m ≤ 4 + g where g is its number of gaps on the support. At m = 5 and g = 1, starting from both of its active away cliques and adding cliques until connected yields a conflict using at most five requirements. By minimality there must be exactly five, using both of the initial requirements. But a five-vertex conflict on this support must use i and have four distinct assigned columns other than i. Thus it cannot use two requirements from one column.

Consequently two failed assignments would need two supports of size eight covering all sixteen other labels. Each assigns at least three nonbinary columns. Their assigned sets overlap in at least two columns, one necessarily ternary. Its two gaps occur in both supports, impossible. This proves the assertion, and all the orientation and admission facts of Part II apply to any private binary label with a companion in its cell.

### A uniform mobility condition

In the original seventeen-label profile every binary has gaps. Indeed with b = 8−c binaries, if l ≥ 1 are gapless, the count of M §13 gives

    17 ≤ 24−c−3l−ceil((b−l)/2),

which is impossible for c ≥ 3. Write d for the deficit from the maximum 24−c gaps. Then d ≤ 1 for c = 3,4 and d = 0 for c = 5,6. We have E = c+f, where f is the number of four-block columns, and d equals f plus the total deficit in the numbers of states from five per column.

Suppose a nonbinary T forces a gap x of another column U into one specified block. More precisely assume this merger is possible in any display retaining T,U, and also after deleting any one label other than x or a set D of at most three labels active in T. Write g for the number of gaps of T and r for its block count. Put

    λ = number of private gaps of T + 1 if x is private,

where only the first summand is used for a shared x.

Delete T and perform the merger in U to form H. The merger already has six admissions in joint omissions retaining T and U. The six-omission cap of Part A therefore makes H incompatible, while every proper column subfamily displays. Choose a taxon-minimal incompatible restriction K. Only D can be discarded, by the forcing hypothesis and because deleting x removes the merger. Hence K has at least fourteen labels. All λ uncovered labels survive.

Every column of K retains at least two blocks by essentiality. Every uncovered label must acquire a gap, so

    E(K) ≤ c+f−(r−2)−λ.

Each discarded label had a gap in H, and each new singleton costs one lost block. It follows that

    e(K) ≤ (7−c−d)−g−1+c+f−(r−2)−E(K)
         = 3−E(K)−d+f+(5−g−r)
         ≤ 3−E(K).

By Part C the only possibility is E(K) = 3 and e(K) = 0, so every label in K is private. Thus any such forcing requires

    λ ≤ c+f−r−1.

When c = 3 or c = 4, every nonbinary column with at least one private gap excludes such forcing. Indeed in the only apparent exception c = 4, f = 1, r = 3 each ternary has two private gaps. At c = 5 the same prohibition holds for every ternary having two private gaps.

For binary U suppose a T block meets both sides of U and another T block contains x and a label active in U. The separating edge lies in the first T hull, so the second T block stays on one side. Protect one active label of each side in the first block and the active companion of x in the second. This gives the forcing above. We call its exclusion **mobility**. It says that if a T block crosses a binary cut then each other T block meeting the gaps of the binary lies entirely in those gaps. For private binary gaps separately this already follows from the five-omission bound.

### A separator must disconnect a ternary partition

Let T be a ternary with two private gaps x,y. Take any other column R and form the bipartite incidence graph of their nonsingleton blocks using labels active in both. If **all three T vertices lie in one component**, then x and y lie in the same block of R.

Suppose they are in distinct R blocks D,E. Both must meet at least one T block since neither contains the other gap and both are nonsingleton. In any joint display, extend the T hulls to three connected parts. The incidence graph with these parts in place of the T blocks is still a forest, by the same path argument as in M §18. Thus neither D nor E can acquire a new neighbor, since all T vertices are already connected. In particular each has degree at least two, or the corresponding gap would have a forced merger in all six joint omissions.

The only possibility is that D links A,C and E links B,C for a naming A,B,C of the T blocks. In every joint display A and B are terminal parts. Otherwise the two links would use a common edge of the T partition. The placement of x is in A or C and that of y in B or C, again by acyclicity.

Consider the two possible terminal cuts at A, isolating A alone or A with x. A cut blocked by two crossing states of one column can occur in at most the omission of that column. The cut isolating A alone must be globally allowed. Indeed otherwise at least five of the six joint omissions isolate A with x, so that cut is globally allowed. In the remaining joint omission, if any, change the cut from A to A with x by adjacent-cut gluing, giving six admissions of x into A.

For clarity, adjacent-cut gluing here only needs a private gap of T. If both neighboring cuts are allowed in a displayed subfamily, every state avoiding x lies on one side of the cut with x removed. This is clear for T, and in any other column a state violating it would cross together with the nonsingleton x state for one of the cuts. Restrict to the two sides with x adjoined and glue at x. Both cuts occur. In particular if a terminal cut at the opposite end was present, it is preserved by the restriction to that side with x, and can be kept on gluing.

Symmetrically the pure B cut is globally allowed. In each of the six joint omissions move each terminal gap out by adjacent-cut gluing, keeping the opposite terminal cut. With A and B both isolated, x and y can both be merged into C. Indeed C and the two gaps are outside those two disjoint pendant parts. This contradicts the five-admission bound.

In particular a connected ternary pair with all four gaps private keeps each other's gap pair together. This includes every pair with five active intersections. No binary separator of x,y can have its two blocks connect the three T blocks through intersections either.

### A full split forced by two nonbinary columns

Take any two nonbinary columns T,U. Suppose a nontrivial full split S occurs in each of the six omissions retaining T,U. Form

    H = (F minus T,U) together with S as a binary column.

Then H is incompatible. Indeed, if H displayed, replace T by S in the original family. Every seven columns would display, using H on omitting U, the original omission of T on omitting S, and the six joint omissions otherwise. By state minimality the whole new family would display. Thus S would occur in the original omission of T as well, violating the seven-omission prohibition. Every proper column subfamily of H displays.

Suppose further that after deleting any one label which is a gap only in T or U or both, there is a display of the original deletion carrying the restricted split. This is impossible in **all** the profiles c = 3,4,5,6, including shared or deficient gaps. Indeed let K be a taxon-minimal incompatible restriction of H. All labels uncovered in H must survive in K.

Write r for the sum of the block counts of T,U and g for their total number of gaps. At most

    2(7−c−d)−(8−c) = 6−c−2d

nonprivate incidences are available in all nonbinary columns together, by the total excess and the required binary incidences. Thus at least g−6+c+2d labels are uncovered in H and survive in K. The available block losses are

    E(H) = c+f−r+4 ≤ g−6+c+2d,

since the state deficit 10−r−g of the pair is at most d−f. Every uncovered label needs a new singleton, so K is all binary. Also every lost label had a gap in H. Thus

    e(K) ≤ 7−c−d−g+E(H)
         = 1−d+f+(10−r−g) ≤ 1.

If the split was witnessed by at most five active labels, so that no other label can be lost, the all-binary bound n(K) ≤ 11 from M §§15–16 already suffices. Indeed there are at most 21 incidences on at least twelve labels, giving a private gap. The bound needs only taxon and column minimality. Here is an argument not needing a witness count.

#### A gapless split in an all-binary obstruction

Both sides of the restricted split are nonsingleton by essentiality. It is allowed by pairwise compatibility. At least one marked side must be incompatible. On that side the six columns other than the split form a taxon-minimal incompatible family with all five-column subfamilies displaying. Indeed omitting one of them allows projection of the displayed split. Deleting a label of the side also allows projection, and deleting the marker gives an ordinary restriction on a proper taxon set. Hence the marker must be a gap somewhere by the singleton-cover argument, which needs only displays of every five columns.

Write Q for the exterior of that marked side. A binary column in which the marker is a gap has both blocks on the marked side by essentiality, so Q consists entirely of gaps of that column. For each label t of Q some crossing state must meet Q just at t. Otherwise deleting t preserves the entire incompatible marked side. These states have distinct columns. In the binary column witnessing t, every other member of Q must be a gap, since its second block must have labels on the marked side and cannot also cross the split. This already gives excess at least two since Q has at least two members. It contradicts e(K) ≤ 1.

#### Connected ternary pairs

Suppose T has two private gaps x,y, U is ternary, and their incidence graph on nonsingleton blocks is connected. If two different U blocks link A,C and B,C respectively, the separator lemma puts x,y together in one U block. That block must have degree at least two by the forced-merger prohibition, so name it the block linking A,C. The T block B is then a full split in every joint display. Indeed the two links force C central, and neither gap can be assigned to B by acyclicity.

Choose just four witnesses, one for each link intersection. The same forcing persists on deleting any other label. The two links still force C central, and the first link cannot acquire a B contact since the second joins B to C. This includes deletion of either gap and any reduction of a block to a singleton. The four witnesses are active in both columns, so the preceding bound rules this out.

Consequently if both ternaries have only private gaps, their connected incidence graph must be the double star. One block of each meets all three of the other column, and all four other blocks have degree one. Each pair of gaps belongs to the degree three block of the other column. In particular, for c = 6 this applies to every connected pair, and for c = 5 it applies to all pairs outside at most one exceptional ternary.

### A binary cannot give two distinct active links

Let T have two private gaps x,y and suppose a binary U has two blocks linking A,C and B,C respectively. By the separator lemma x,y belong to one of the links, say the first. As above, the full split at B is forced using four active witnesses. Form the seven-column H with this split in place of T,U. Its minimal incompatible restriction K has at least thirteen labels.

The same count as for two nonbinary columns applies with one more potential nonprivate incidence in the removed columns, since one of them is binary. Thus E(K) ≤ 1 and e(K) ≤ 1−E(K). The all-binary case is already impossible. In the remaining case K has exactly one ternary and all gaps are private.

As in the gapless-split argument, take an incompatible marked side with exterior Q. The six columns on this side are essential, the marker is a gap somewhere, and each exterior label requires a distinct crossing state for which it alone gives the exterior contact. At least |Q|−1 of these states are in binary columns. If |Q| ≥ 3, a third exterior label would be a gap in both of two binary witnesses, impossible. Thus |Q| = 2. Some binary witness makes one of these two labels a gap. No binary can now be noncrossing, since it would need both as gaps. Therefore the sole ternary is noncrossing and both witnesses are binary. The two exterior labels are active in the ternary, hence together in its third block since the marked column is essential. The marked obstruction is all binary on at least twelve labels. At most eighteen incidences give a private gap, contradicting the eleven-label bound once more.

This excludes the two specified links for a binary. For a ternary giving those same two links, the third state must be precisely {x,y}. Indeed otherwise the incidence graph is connected and the connected-pair result applies. All such two-link obstructions at T force the same central block C, by simultaneous display with T. These statements concern links meeting distinct nonsingleton blocks of T. They leave open a crossing state meeting C and one or both gaps of T but neither A nor B.

#### Active links when one ternary gap is nonprivate

At c = 5 at most one ternary singleton is nonprivate. The following argument also applies for c = 4 with four ternaries and up to two such incidences when its stated hypotheses hold. Consider a ternary T with gaps s,t where s is private and t is active in the other column R. Suppose R gives two links A,C and B,C.

If R is binary or the incidence graph is connected, the R block of s must be one of the links. Otherwise it has degree one, giving a forbidden private merger. Name its link A,C. If t is in the B,C link then the only terminal cuts at A in the six joint omissions are A and A with s. The adjacent-cut argument at the private s above moves s into C in all six, a contradiction. This needs no movement or privacy of t.

If t is in the A,C link then B is a forced full split with the same four witnesses as before. This was excluded for both binary and ternary partners. These applications used privacy of the two T gaps only to obtain a placement, which is given here. Finally t could lie in a third block of R of degree one. Its placement is then fixed, by incidence acyclicity. If placed in B the same adjacent-cut argument at A applies. Otherwise B is a forced full split with five active witnesses, taking one additional label to certify the degree-one contact. This time R is ternary, so the two-nonbinary split bound applies.

### Homogeneous sets

Call a set homogeneous if in every column all its active labels are in one block. Two labels of a homogeneous set cannot have one gap set contained in the other. Delete the one with more gaps and restore it beside the other. Furthermore there is no homogeneous triple whose three gap sets are pairwise disjoint. In every omission take the median of the three leaves. In each retained column at least two of them belong to the same block, so that block already contains their median in its hull. Attach a new three-leaf twig there and move the three labels onto it. This preserves all columns, since the active hull need only reach the old median and enter the new twig. The triple split now occurs in every omission, impossible.

At c = 6 there is a single shared label. Hence the gap sets of a homogeneous triple would be pairwise disjoint by incomparability, and a homogeneous set has size at most two. The same applies at c = 5 unless two nonprivate labels have a common gap column.

## E. Three nonbinary columns

**Claim.** In the eight-column minimum of [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md), seventeen labels and exactly three nonbinary columns are impossible.

Use Parts II–IV of that argument and the bounds of Part D. All five binary columns have gaps. Each requires at least one shared gap, so the total number of gaps is at least 17+3 = 20. The maximum is 21. Thus either all three nonbinary columns are ternary, or two are ternary and the third has four blocks. In the latter case every column has five states. All original columns have at least three states, as required for the full-split and private-merger bounds of Part IV.

Write X for the labels active in all nonbinary columns, with their signatures defining the cells. A complete label means a member of X, so a complete gap of a binary i lies in G_i ∩ X, where G_i is its gap set. All private binary labels lie in X. Write P for their number. A pair or triple as a cell means two or three labels respectively. For a label a active in a column R write R_a for the block containing a. We use three consequences of the earlier arguments.

* A binary i separates a cell when its two blocks both meet it. It can separate at most one cell. Each nonbinary block on that cell crosses every separating edge of i. Any other block of the same column containing a **private** gap of i lies in G_i, since an active companion would force a private merger in six omissions. Say the nonbinary column supplies mobility when this confinement holds for **every** gap of i. By [Part D](#d-forcing-and-ternary-pairs), in the three-ternary profile any ternary having at least one private gap supplies mobility. In the four-block profile every nonbinary column with all gaps private supplies it.
* By [Part D](#d-forcing-and-ternary-pairs) the weak orientation conclusions of Part II hold at every private binary gap with a companion in its cell. In particular all members active in its owner lie on the passing side. Thus the owner cannot separate that cell. If the cell has an active companion in the owner, then the owner cannot separate **any** cell. A distinguishing nonbinary column would force a private merger as above.
* A **private pair** consists of two private binary labels of the same owner in one cell. Each such pair needs a separator, since otherwise either label could be copied beside the other after deletion. By the [paired-owner lemma](#a-paired-owner-cannot-separate-another-private-pair), the owner of a private pair cannot separate another private pair in a different cell. Thus at most two different cells contain private pairs. The lemma applies here with the assignments of [Part D](#d-forcing-and-ternary-pairs). A paired owner still has exactly three gaps since one is shared. Other binaries have at most three gaps and at least fourteen active labels. Those are the only numerical bounds used. For a four-block column all additional away blocks also avoid the cut through the second pair in the reciprocal move. If the third gap moves, a block containing it and missing both pairs is excluded by the same two assignments as in that lemma.

### Two columns forcing a split

Suppose two nonbinary columns T,U force a full split S with at least two labels on each side in every joint display. Six omissions already admit S. By the full-split bound neither omission of T nor omission of U admits it. Thus replacing T by S gives an incompatible family. It has fewer states. Every omission except possibly U displays, so deleting U from it must still leave an incompatible family K by minimality. All seven columns of K are essential.

In a taxon-minimal incompatible restriction of K every label whose individual deletion preserves the forcing must survive. Indeed the original deletion display then supplies a display of K on that deletion. In particular, each such private gap of T or U needs a new singleton in the restriction, by the seven-column singleton cover. Neither any original binary nor S can lose a block. If the remaining nonbinary has b blocks, at most b−2 such labels can survive.

#### A leaf of a saturated incidence graph

Call two nonbinary coordinates R,S with r,s blocks **saturated** if X realizes r+s−1 distinct pairs of values. The partition edges of Part II in any display then give exactly one component per pair. Contract these components to get a tree. Each edge changes one coordinate and every value is connected. In particular, when the full set of three coordinates attains the cell bound of Part II, every pair is saturated. Contract the edges of the third name in the full tree of cells, as in Part V. These saturation assertions can also be certified by any subset of X attaining the same counts.

Assume R,S saturated with disjoint gaps. Suppose an R block A occurs with just one S value on X, and that value occurs with exactly two R values. The component on A has only one possible neighbor, the other component at that S value, and is a leaf. If the S block at that leaf contains no R gap, the leaf component contains exactly A. All of A is there by its R value. No additional label can be there since the gap sets are disjoint. Thus the split with side A is forced. If all labels of A are binary gaps, deleting any private gap of R or S preserves the forcing, since the whole of A and all witnesses in X remain. This contradicts the split bound when R,S have more than b−2 private gaps together, where b counts the blocks of the third nonbinary column.

For example, take A a pair in X and its S block exactly A together with one more label of X. The criterion applies. We will also need the case where A has a member that is a shared gap of S.

#### A separator with two private gaps

Suppose a separator i of cell F has private gaps a,b in different cells and a third gap z. At a coordinate R distinguishing a,b at least one differs from F. After naming them, R_a = {a,z} and b agrees with F, since the block on a is confined to G_i and a second disjoint block cannot fit there. Choose a coordinate S where b differs from F. It exists since i cannot separate its own private gap's cell. Then S_b is confined to G_i too. It cannot be {b,z}, since in that case a agrees with F in S, and a,b,z and a member of F give all four intersections. Thus S_b is either {a,b,z} or {a,b}.

In the second case we need to check that z is a gap of S. This follows under either of these conditions.

* S supplies mobility. An active z outside S_b would have to agree with F, since a second confined block is impossible. But a,b,z and F would then give all four intersections.
* The label z is in X and its cell has a private member. That member can only be a, by R_a = {a,z}. Thus z would agree with a in S as well.

Whenever the check holds, the two alternatives both give the leaf configuration above for A = {a,z} and its S block S_b. Thus for saturated R,S with disjoint gaps, when enough private gaps occur in R,S, these two private gaps of the separator have to be in the **same** cell. In particular the separator owns a private pair.

### Three ternaries with every ternary gap private

We exclude this profile, including a one-state deficit in any column. Put h equal to the number of shared labels. They are all in X and all their gaps are binary. There are at least eleven labels in X, at most seven distinct signatures there, and h ≤ 4. Equality h = 4 requires all columns to have five states and all shared labels to have exactly two gaps. Every binary has a shared gap, and all have three gaps except possibly one with two. Every ternary has at least one private gap. Thus the mobility bound of [Part D](#d-forcing-and-ternary-pairs) applies even to shared binary gaps. In particular if a block of a ternary crosses a binary cut, every other block of that ternary meeting the gaps of the binary consists entirely of its gaps.

The private-cell property of Part III holds here. In its path argument every intermediate interval has at most four labels besides the two endpoints of the path. Both labels at the ends of a necessary intermediate chain are active in every ternary. The large away block has at least 17−2−6−4 = 5 labels, and the two large away blocks intersect since 17−6−4−4 > 0. The third interval would again require a common gap of two different ternaries. Thus a cell containing a private binary label consists entirely of gaps of its owner.

#### The graph of separators

Consider just cells of size at least two, called vertices. A vertex is marked if it contains a private label. It then has size at most three and has a unique possible owner. A separator puts two members in different blocks of a binary column. One binary separates at most one cell by the two crossing blocks argument of Part III. If two members have comparable sets of gap columns they require a separator. Otherwise delete the one with the larger gap set and restore it next to the other. In particular a private member requires separation from each companion.

For every separator i of a vertex F, draw an arrow A → F from a different vertex A entirely in its gap set G_i. Indeed in each ternary the block on F crosses the cut of i. Thus the gaps of i differing from F in this coordinate are either absent or constitute a whole block, of size two or three. Two distinct pairs cannot occur, since their intersection, their two differences and a label of F give all four intersections in the two ternaries. Some difference occurs, or F would have at least |G_i|+2 members, impossible even for an unmarked vertex by the bounds on h. A smallest nonempty difference set now has constant signature. Its whole cell A lies in G_i since that coordinate differs from F. It is the unique such vertex in G_i. In particular the outdegree of a marked vertex is at most one.

On any arrow each ternary distinguishing the ends has its whole block on the source confined to the separator's gaps. A coordinate changing on a directed cycle cannot take any value twice there. Indeed its last vertex before leaving that value would have to accommodate two different vertices of size at least two in three gaps. Three different values would put at most nine labels in the three blocks. Thus every cycle is a transposition. It admits no incoming arrow from a third vertex, since in a distinguishing coordinate the two small blocks are already occupied and the remaining block has at least nine labels.

#### When a pair sends an arrow

Suppose A → F is supplied by i with A a pair and G_i = A ∪ {z} where z is outside F. In a coordinate where z differs from A, it must agree with F and the block on A is exactly A. In a coordinate where z differs from F, it must agree with A and the block on A is A ∪ {z}. Call these coordinates T,U respectively. Both exist by the definition of cells. If there are seven cells, the coordinates T,U are saturated by contraction of the third coordinate in the tree of cells. The two-column split argument above therefore rules out this arrow at seven cells.

Even with fewer cells **A has no incoming arrow**. Suppose D → A comes from j. In both T and U the block on D differs from the block on A since two whole vertices cannot fit there. Both blocks on D are confined to G_j. In each coordinate the third block is large and on one side of j, since A crosses the cut. The two large blocks overlap and cover every label outside A and G_j. Indeed the gap sets are disjoint, and z is active in T outside A. Only one member of A remains for the other block of j, impossible.

In particular two pairs cannot be transposed. At least one of the two separators has three gaps and its third gap is outside its target. In a transposition between a pair and a triple, a three-gap separator from the pair must have its third gap in the triple.

#### Excluding cycles

The sum of the numbers of shared gaps in the binaries is at most eight. Each binary contributes at least one, so two binaries with three shared gaps each are impossible.

Suppose a pair A and triple F are transposed. First consider a two-gap separator from A. There is only one such binary and h ≤ 3. It needs a shared gap in A. If F is unmarked this exceeds h. Otherwise F must have another incoming arrow unless it has two shared labels. Another incoming arrow must have all of A as gaps, forcing A unmarked and using two shared labels there. In that case the other separator has three gaps and its third gap lies in F. If F has just one shared label, it has two private labels. The two-gap separator uses all of A as shared gaps, the other separator has three shared gaps, and the other three binaries each have one. This requires at least eight nonprivate incidences although the deficit allows only six. If F has two shared labels, A has only one. Then the two-gap separator has one shared gap, the owner of F has two, and the other three have at least one each. All six shared incidences are used, at three labels of multiplicity two. The owner of A has its other gap private. This exceptional transposition is isolated since both vertices are marked.

For a three-gap separator from A, its third gap z lies in F. If F is marked then separating its private label from z requires another arrow from A. Unless there is a two-gap separator, already treated, the two separators use all of A and one member of F each as shared gaps, impossible. If F is unmarked its outgoing separator has three shared gaps, so is unique. A is marked since h ≤ 4. Thus this transposition too is isolated.

In either isolated case at least three shared labels are used. There are at least six further labels in at most five cells, so a further vertex exists. All remaining vertices are marked and each needs an incoming arrow. Another cycle is therefore necessary, and cannot involve a triple since at most one shared label remains and every remaining vertex has outdegree at most one. This is impossible.

Finally suppose two triples A,F are transposed. Two unmarked triples exceed h. An unmarked triple could supply only one arrow and the other triple would have at least two private labels requiring two. Thus both are marked. Write i,j for the binary owners of A,F, respectively. Each triple has just one incoming arrow, so each has one private label and two shared ones. The incoming separator puts the private member opposite both others. All shared labels have multiplicity two and the two in each triple have different second owners, since otherwise they require their own separation.

Every binary other than i,j therefore has an active label on both sides of each separated triple. It keeps each triple's active labels together. If it puts them in different blocks, its block on A must be entirely in G_i. Indeed the block on F crosses i and any active label of i in the block on A would force a private merger at A in six omissions. Similarly the block on F lies in G_j. The two blocks cannot be so small. Thus it keeps all its active labels in the two triples together.

Take a display omitting j and a separating edge of i. Detach A and attach it as a pendant subtree at a subdivision of this edge. In every column keeping the triples together the common hull still uses the edge through F. In every distinguishing ternary the block on A is exactly A. Thus the modification preserves the display. Since A = G_i the two segments of the edge now allow both assignments of the private gap of A. This contradicts the denial of the weakly passing assignment on omission of its separator j.

#### Counting the sources

There is a vertex since |X| ≥ 11. In the absence of cycles some vertex Q has no incoming arrow. It is unmarked. The sets of gap owners of its labels are pairwise incomparable by copying. With q = |Q|, at least q binaries have a gap in Q without containing all of Q. Indeed after removing the common owners, two columns support at most two incomparable subsets and three support at most three. These binaries cannot send any arrow. An arrow into a different cell would confine Q to the separator's gaps by mobility, and Q itself has no incoming arrow. There is at most one common owner of Q. Otherwise at least two labels would each have multiplicity at least three, costing the entire excess of four and leaving at most two shared labels. Their two common owners and at least two exclusive owners use six incidences. With five binaries all needing a shared gap this would require at least seven, impossible.

Suppose a second unmarked vertex exists. Both are pairs and h = 4. All other vertices are pairs with two private labels. Every arrow goes to a pair, hence has a pair source without an incoming arrow, as all binaries have three gaps. Thus there are at most two arrows and at most two marked pairs. At least eleven labels in at most seven cells require four pairs altogether. Equality gives seven cells, where these arrows were ruled out by the split argument.

Otherwise every vertex outside Q is marked. There is at least one such vertex since q ≤ 4 and |X| ≥ 11. Thus all vertices lie on a single directed path starting at Q, as outdegrees are at most one. Every marked vertex receives just one arrow, so a marked triple requires two shared labels. For q = 4 there can be no outgoing arrow from Q. For q = 3 the remaining vertices are pairs and there are at least two of them. The first must send an arrow and so its owner has only two gaps. This requires a deficit, so h = 3 and all shared labels are in Q. That owner needs a shared gap but cannot have just part of Q. This is impossible.

There remains q = 2. If the path has no triple, it has at least three arrows. Each interior pair sending an arrow needs a two-gap owner, and there is at most one. If there is a triple then h = 4, all gaps are complete in the binaries and there is just one such triple. An arrow from an interior pair cannot enter this triple either. The separator would need a gap there and so could not separate the private member from both shared ones. Thus the first marked vertex must be the triple. Its separator, coming from Q, has its third gap outside the triple. This is impossible at seven cells. At six or fewer cells at least three arrows are needed, since Q and the triple together save only three cells. After the triple the path cannot continue beyond one pair. This finishes the exclusion.

### One shared ternary gap incidence

Still suppose all three nonbinary columns are ternary. Let y be the only shared ternary gap, in column T. The three ternary gap sets are disjoint and the private-cell argument above still works. At least one endpoint of each intermediate chain is active in the missed ternary, since both endpoints are binary gaps and they are distinct. Continue to use the same large-block argument.

Write h for the number of shared labels in X and μ for the number of binary gaps at y. Let d be the deficit from 21 gap incidences. The excess over the cover gives h + μ ≤ 4−d. Thus h ≤ 3, and the number P of private binary labels satisfies

    8 ≤ |X| − h = P ≤ number of cells + 2 ≤ 9.

If |X| ≥ 12 then d = 1 and h ≤ 2, impossible. Thus |X| = 11, all ternaries have two gaps and each has a private gap. Mobility for every binary gap applies. There are two possibilities.

* For h = 2, all seven cells contain private labels, two cells have private pairs, and there are at most two binaries with y as a gap or with only two gaps, counted together since μ+d ≤ 2.
* For h = 3, there is no deficit, μ = 1 and all four shared labels have exactly two gaps each. At least six cells occur. With six cells all contain private labels. With seven at most one lacks a private label.

Every separator i with three gaps in X again gives an arrow as above. For any such arrow from a pair A to F with third gap outside F, the nested blocks A and A ∪ {z} still exclude an incoming arrow from any vertex, and exclude this arrow itself at seven cells. The proof by the forced split only needs the two columns to have at least two private gaps altogether.

#### Six cells

There is just one exceptional binary, the owner of y. Regard its arrow, if it separates a cell, as having no source vertex for now. All other separators give arrows from marked vertices of outdegree at most one. None of those arrows can form a cycle. A transposition of pairs is impossible, two triples would each require two shared labels since their indegrees from marked vertices are one, and a pair sending to a triple would have its third gap in the triple, requiring another separator of that triple. Here the exceptional binary could in principle give an extra incoming arrow to a cycle. To exclude this, take all vertices outside that cycle. The cycle uses both its outgoing arrows and consumes the exceptional arrow if needed. Without the exceptional arrow no cycle is possible, so the outside vertices cannot all have incoming arrows. There is at least one such vertex since the excess |X|−6 = 5 cannot fit in two cells of size at most three.

Thus all vertices form a single path entered by the exceptional separator. Every vertex has just one incoming arrow. A triple requires two shared labels, so there is at most one. At least four vertices are needed to account for |X|−6 = 5. A pair that is neither the first nor the last vertex cannot occur. Its outgoing arrow either has its third gap outside the target, contradicting the preceding incoming arrow, or misses a label of the target triple, which needs separation from its private member. There are at least two interior vertices, a contradiction.

#### Seven cells

First we show that a separator i having y as a gap also has a source. There is a useful prohibition on another ternary U. It cannot have a block consisting of y and just one label a in X. The five occupied T,U pairs on X force the merger of y into the T block of a, by the connected-part argument of Part V. This persists on deletion of any label other than y and five fixed representatives in X, one of which is a. Delete U and make the merger in T. Since the six original omissions retaining T,U admit the merger, omission of U cannot admit it by the six-omission merger bound. The resulting seven columns are incompatible, with every omission displaying. Deleting y removes the merger. Thus only the five representatives could be dropped in a taxon-minimal incompatible restriction. It retains at least twelve labels, including the two private gaps of U. They must acquire new singletons, exhausting the two remaining ternaries. But a failure with seven essential binary columns on twelve or more labels is impossible. Indeed the singleton cover and at most 21 gaps give a private root. By Part M §§15–16 the two opposite all-ordinary conflicts cover at most ten critical labels besides that root, contradicting minimality. This last argument uses only the six-column displays, the private root and the three-gap bound.

Now in T any difference of a complete gap of i from the target must involve a pair of complete gaps because their block cannot contain y. In the other two ternaries a difference using just one complete gap would need y as its only companion, just excluded. Hence the complete gaps of i have one common signature. In fact there must be two, with signature different from the target. Otherwise if there is a private gap of i in X it cannot belong to a cell separated by i. If both complete gaps are shared, their target would have size at least four and be unmarked, impossible as h ≤ 3. The two-gap case has a private gap since a deficit forces just one shared gap per binary. This proves the assertion. A two-gap separator without y likewise has a pair as source by the usual difference argument.

Thus every arrow has a source. Call it exceptional if its separator has fewer than three gaps in X. Such arrows have a pair as source. A nonexceptional arrow from a pair requires its third gap in its target, so that target must have at least three labels.

If all vertices are marked, every vertex receives and sends exactly one arrow. They are transpositions as before. Two triples would consume four shared labels, and any pair in a transposition must send an exceptional arrow since a marked triple needs separation of its private member from every companion. Thus each transposition uses either two exceptional arrows or one exceptional arrow and two shared labels. There are at most two exceptional arrows and at most three shared labels, so at most one transposition. Yet two vertices cannot account for |X|−7 = 4 unless both are triples, already excluded.

The remaining case has h = 3 and one unmarked vertex Q. Each shared label has two gaps, and the only exceptional arrow possible is from the binary with gap y. There are no cycles. Indeed a cycle of two marked vertices would require either two exceptional arrows or two shared labels outside Q. If Q is a pair in a cycle, the opposite vertex must be a triple. This triple has at most one shared label, so it needs two incoming arrows from Q. Both separators would have only shared gaps, either Q together with y or Q together with a gap in the triple. This costs too many shared incidences. If Q is a triple in a cycle it has just one possible outgoing arrow, again by the cost of three shared gaps. The cycle is isolated, leaving at least six labels in at most five cells. Some remaining marked vertex would require another cycle, impossible.

Hence Q has no incoming arrow. Its incomparable sets of owners give it outdegree at most one. All vertices lie on the single path from Q. Outside Q each vertex must be a pair, since there is at most one shared label available and indegree is one. If Q is a pair all arrows would have to be exceptional, though at least three are needed. If Q is a triple at least two arrows are needed. All vertices after Q are private pairs, and an owner of one cannot separate the next. This completes the case.

### At least two shared ternary gap incidences

Assume all three nonbinary columns are ternary. There is now no deficit, since the five binaries and the ternaries already require at least seven nonprivate incidences. There are at most three shared ternary incidences. The number P of private binary labels is at least nine. In particular at most one binary has fewer than two private gaps and every binary has at least one.

We first exclude a cell with two private labels x,y of different owners j,l. Call such a cell mixed for this argument only. Neither j nor l can separate any cell. Indeed in their own cell the active labels are on a single side by weak passage. For separation in a different cell a distinguishing ternary would force the merger of a private gap with the block of its active companion, impossible by the five-omission bound. Consequently, in the presence of a mixed cell, at most one further cell can have a private pair owned by one of the remaining three binaries. Two different such cells would need two further distinct separators by the paired-owner lemma.

#### The two principal edges

Take the path argument of Part III at x,y, choosing an omission denying the passing assignment at x. There are exactly two principal columns in the conflict, namely j and l, because y is private to l. Use G = G_j ∪ G_l, of size at most six, and the notation of that argument. W is the left union of the conflict on reversing j, S the union of the principal left sets, and N a nonbinary column whose root block misses W. The three intervals are those before the edge of l, between the two edges and after the edge of j. Each meets S. Keep the necessary intermediate chains and take a retained vertex with weak right set missing S. Call its column H and its left set K. Its chain lies in an interval I with no label active in both j,l, hence contained in G. The two endpoint labels p,q of that chain are different members of W, each active in one and a gap in the other. Neither x nor y belongs to W.

The root block of N misses W. The root block of H misses S. Both are contained in G, as is the away block K of H in I. All three assertions are exactly the intermediate-chain argument of Part III, using 6+4+3 < 17 to exclude a binary H. Thus the other away block of H has size at least 17−2−6 = 9, in an interval different from I. The block K is first in the displayed order, so the root block of H meets W. In particular H and N differ.

If p or q is active in N, then N too has an away block in I and a large away block of size at least nine. The two large blocks intersect and lie in one interval. A label of S in the third interval is a gap in both H and N. If neither endpoint is active in N, its two gaps are exactly p,q, and W meets I only there. Indeed all other labels of I would have to be in the missed root block of N or an away block there. In the latter case the third interval would again supply a common gap of H and N distinct from p,q. Therefore K is exactly the pair of gaps of N in this case.

#### A common ternary gap

Suppose two ternaries share a gap. This pair is unique, since there are at most three shared ternary incidences and a gap common to all three is impossible. Such a triple would already use the three incidences and reduce the maximum number of nonprivate incidences from eight to seven, leaving too few for the binaries. The two endpoints p,q above cannot both be gaps of N. If N is outside this pair this needs four nonprivate ternary incidences. Otherwise one endpoint would be the common gap and would have multiplicity at least three, which is incompatible with three shared ternary incidences and five shared binary incidences.

Thus H,N are the fixed two ternaries sharing a gap. All private binary labels outside G lie in the two large blocks, since the other two blocks of each lie in G. At least P−4 ≥ 5 private binary labels occur there, in at most three cells by the last coordinate. None of those cells can be mixed. Repeating the argument there would require both large root blocks to fit into a union of at most six gaps. Hence those labels include two private pairs outside the owners j,l. This contradicts the paired-owner count above, excluding mixed cells in this case.

#### Disjoint ternary gap sets

With disjoint ternary gaps, any mixed cell instead requires the second case, with p,q the two gaps of N and K = {p,q} an entire block of H. In particular H has a block missing X. Thus there are at most six cells. This count follows by extending the hulls of the blocks meeting X on the restricted tree as in Part II.

Such a mixed cell has no separator at all. The two owners j,l are already excluded. Any other separator has a private gap. This private gap cannot be in the root block of H contained in G, or in K. The large block of H containing it would therefore have to fit in three gaps, since the root block crosses the separator and forcing a private merger is impossible. All private labels in the mixed cell have owners among j,l, since the H root block is contained in G. Two of a single owner would require a separator, so this cell has exactly two private labels.

The column N is fixed since at most three ternary incidences are shared. At least one of p,q has only one binary owner. Indeed if both have multiplicity at least three, they exhaust the excess of four and leave at most four binaries with shared gaps. That unique binary owner must be one of the two private owners at every mixed cell, by the endpoint description. Hence there are at most two mixed cells. Outside their owners at most one private pair is possible. We have

    9 ≤ P ≤ 6 + 2 + 1.

Equality requires two mixed cells and six occupied cells. Exactly two labels of X are shared, since the disjoint ternary gaps leave eleven labels there. These two labels and p,q exhaust the excess and all have multiplicity two. Thus both mixed cells use the same owners j,l and G consists of p,q and the four private labels of the mixed cells. The column H is also fixed. If two columns had the block {p,q}, two block values would be missing on X, leaving at most five cells.

For the first mixed cell the large block of H has at least nine labels. It meets an away block of N on a label outside G since N has its root and gaps inside G. In the third interval, different from I and the interval of this large block, a member of S must be a gap of H. It is outside G, since p,q and the four private labels are all active in H. This label therefore lies in the other away block of N. Thus in each of H,N only one block can serve as a root block contained in G. These same two blocks must accommodate both mixed cells. Both contain all four private labels. But the H root block must meet W outside the N root block and cannot use p,q from K. This contradiction excludes mixed cells also for disjoint gaps.

#### Saturation after excluding mixed cells

Every cell has at most two private binary labels and two there must have the same owner. There are at most two private pairs, so P = 9, there are seven cells, every cell contains a private label, and two cells have private pairs. The two separators of these pairs must be distinct and outside both owners.

First consider disjoint ternary gap sets. Every pair of coordinates is saturated, with at least two private gaps altogether since P = 9 allows at most two shared ternary incidences. Apply the two-private-gap separator argument. If z is in X, its cell has a private member. If z is outside X but active in S, it has a gap in the third coordinate since R_a contains it. Thus at most one gap of S is shared and S supplies mobility. This proves that every separator with two private gaps owns a private pair. But at most one binary has fewer than two private gaps, and two distinct separators must come from outside the two paired owners. This is impossible.

Finally suppose a common ternary gap occurs. Since P = 9, six binary gap incidences are shared. The two common ternary incidences therefore exhaust the allowance of eight. Every shared label has multiplicity two, every binary gap lies in X, and every ternary has a private gap. Mobility holds for every binary gap. Draw the arrows as before, considering only vertices that have a separator. Each arrow's source A is a vertex of this type since it lies in the separator's three gaps and contains a private label. In the difference argument a target F cannot contain all three gaps and two active labels. Indeed F contains a private label, so its owner cannot separate it. If all three gaps there were nonprivate the separator would have no private gap. Thus sources are again well defined. Every vertex of the graph has indegree at least one and outdegree at most one, hence the graph consists of transpositions.

Take the vertex containing a private pair. It must have size two, since a third label would require two incoming arrows. Its arrow to its partner cannot go to a triple. For a third gap outside the triple the nested coordinates would put that gap in the block of the triple in a distinguishing coordinate, but this whole block is already confined to the three gaps of its own owner. A third gap inside the triple would miss one of the required separations from its private member. Thus the partner is a pair. Let z be the third gap of the first owner. It is outside both pairs and is shared. A coordinate isolating the first pair places z in the block of the second. The reverse arrow therefore confines the whole cell of z to the three gaps of the second owner, namely the second pair and z. This leaves no private label in the cell of z, a contradiction.

### A four-block column and two ternaries

Write Q for the four-block column and T,U for the ternaries. Each binary has three gaps, Q has one, and T,U have two each. There are just three incidences in excess of the cover. There is at most one shared nonbinary gap, so the nonbinary gap sets are disjoint, |X| = 12 and there are at most eight cells. There are either nine or ten private binary labels. With nine, all nonbinary gaps are private and the three shared labels are in X with multiplicity two. One binary has a single private gap and each other binary has two. With ten, every binary has two private gaps. The paired-owner lemma applies as above.

#### Applying the saturated-pair argument

For R,S with r,s blocks the number of private gaps is at least (5−r)+(5−s)−1. This exceeds the number of spare blocks in the third nonbinary column, which has 10−r−s blocks. All gap sets of nonbinary columns are disjoint. For the two-private-gap separator argument, if every cell contains a private label, then z in X has a private cell member as required. If z is outside X but active in S, the only shared nonbinary gap is in the third coordinate and S supplies mobility. If all nonbinary gaps are private, mobility holds outright. Thus in either situation saturation of R,S excludes different signatures for the two private gaps of the separator.

#### A mixed cell would isolate three pairs in Q

Suppose private labels x,y of distinct owners j,l are in the same cell. As above j,l cannot separate any cell, leaving at most one cell with a private pair among the three other owners. Use the two principal edges, G, the three intervals and the intermediate block K of H from the preceding proof. Give priority to all intervals without a common active label of j,l before ordering by size, as in Part III. Again the root blocks of N,H lie in G, as does K in I. At least one of the endpoint labels in I is active in N, since there is at most one shared nonbinary gap. Thus N has an away block in I too.

If N and H are distinct ternaries, the large away blocks in one other interval leave a common gap in a third, impossible. If H = N, then K must have been strengthened, so some other away block was also in an interval without a common active label. Thus this column has three blocks contained in G, its root and two away blocks. It must be Q, and those blocks are pairs partitioning G. In particular |G| = 6 and G_j,G_l are disjoint.

To finish the reduction suppose H,N differ and one is Q. Call the other T. Its large away block contains every label outside G active in T, in one interval J different from I. At least eight labels outside G are active in both T and Q, so Q has an away block in J. In the third interval a member of the principal union must be a gap in T and hence active in Q. Since it avoids the root block of Q there is also an away block of Q in this third interval. The three away blocks of Q are now accounted for, one per interval. All complete labels outside G share their values in T and Q and their Q block has size at least eight.

In either case where a mixed cell is possible, its Q block must therefore lie in six gaps. So in the distinct-column case at least P−4 ≥ 5 outside private labels lie in at most three cells, none mixed. This requires two private pairs among the remaining owners, impossible. Only the case of three pairs partitioning G in Q remains.

#### The large block of Q

Write D for the remaining block of Q, of size ten. Its complete labels occupy at most five cells using T,U. Every private binary label outside G is in D, hence there are at least five there, all owned by the other three binaries. Conversely these owners have all their private gaps in D. No cell there is mixed, and at most one contains a private pair. In fact the private-cell property holds in D, even for companions which are shared. Apply the path argument of Part III to any offending companion. Neither missed root block nor intermediate root block can be D, which has ten labels. Thus only T,U are available and the argument with at most one nonprivate ternary gap applies as before.

If six private binary labels lie in D then five cells must be occupied there. One contains a private pair and all three remaining binary owners have two private gaps. The T,U incidence graph is saturated on D. A separator of the private pair must have its own two private gaps in D in different cells, since it cannot be the owner of the pair. Use the two-private-gap separator argument with R,S here the two ternaries. The only case still needing a check is z active in S outside S_b with S having a shared gap. If z lay outside X, a second nonbinary column would have a shared gap since z is active in R,S. If z were in D its cell would have a private member, since all five cells there have one. Thus z is in X outside D, and R_a = {a,z} has z in one of the three small Q blocks. Every R value has a representative in D by saturation on D, and the same is true of S. Thus every small block of Q is constant wherever active in either ternary. Indeed two different values in it would also occur in D and give four intersections. The other member of the small Q block containing z must therefore be a gap of R, because R_a has no space for it. It is a binary gap in G, so it would be a second shared nonbinary gap besides the one in S. This is impossible.

It follows that D has exactly five private binary labels, so P = 9. All nonbinary gaps are private. The two owners j,l have two private labels each and G contains their four private labels and two shared labels. There are six complete labels in D, the five private ones and a shared label v. Among the three remaining binaries write A for the one with just one private gap and B,C for the others. The gap columns of v are two of A,B,C, since j,l have all gaps in G. The other two shared labels each have one owner in j,l and a second in A,B,C.

If five cells are occupied in D, precisely one is a pair and needs a separator. A separator with two private gaps would have to own this very pair by T,U saturation. Hence A separates it. Mobility holds for every binary gap in every nonbinary column, since Q and both ternaries have all gaps private. Any gap of A in G requires its whole small Q block to consist of gaps of A since D crosses A. At least one gap of A is in G, so both shared labels there constitute one Q block Z and are both gaps of A.

The private gap a of A in D differs from the separated cell in some ternary coordinate R. Its block lies in G_A = Z ∪ {a}. All small Q blocks are constant in R since every R value occurs in D. Thus R_a is exactly Z ∪ {a}. The Q,R incidence graph is saturated, with three pairs incident to D and one to each of the three small blocks. The component of Z is a leaf since its R value has degree two and its Q value degree one. This component contains exactly Z since R_a has no Q gap. Its forced split survives deletion of every private gap of Q or R, contradicting the two-column bound.

Only four cells can now occur in D. They must all contain a private label and one contains a private pair. Let E contain v. It requires a separator active at v, distinct from both its gap owners. This separator must have a gap in G, hence both shared labels in G are its gaps by the preceding small-block argument. It is therefore A, and v is a gap of B,C.

Suppose E contains two private labels of B. A is the only possible separator of v from either of them. It puts them together opposite v. Thus C separates the private pair in E. The two private gaps of C must have the same signature. Indeed wherever one differs from E the other must accompany it in the confined block, as v itself is in E. This gives a second private pair, impossible.

Otherwise E consists of v and a single private label b of B after naming B,C. The private pair in D must then be owned by C, so only B can separate it. The third gap b' of B is private and is outside both E and that pair. As in the pair-arrow argument the ternaries T,U have blocks E and E ∪ {b'} respectively, after renaming. The private gap a of A is outside both blocks, hence in **each** ternary its block is confined to the gaps of A, since A separates E. The remaining large blocks lie on one side of A and overlap, and together cover every label outside E and G_A. Here b' is active in the coordinate isolating E and the ternary gaps are disjoint. Only one label of E remains on the other side, impossible. This excludes mixed cells.

#### Counting cells in the four-block profile

There are at most two private pairs, so ten private binary labels force eight cells, each with a private member. The saturated-pair argument now forces every separator to own a private pair. This contradicts the two private pairs needing outside separators.

With nine private binary labels all nonbinary gaps are private and all binary gaps are complete. If eight cells occur, the saturated-pair argument again applies to every separator having two private gaps. The one binary with fewer cannot supply both separators of two private pairs. There is at least one private pair, so exactly one and every cell has a private member. With seven cells equality in the count also forces a private member in each. Fewer cells are impossible.

Draw arrows on all cells requiring a separator. Every separator again has a unique different source cell confined to its gaps. The difference-set proof works for any number of blocks, since two disjoint blocks cannot fit in three gaps. A target F cannot contain all three gaps and two active labels since one of those gaps is private and its owner cannot separate that cell. Every source contains a private gap and a companion in the same gap set, so it too requires a separator. All vertices have outdegree at most one. Thus the arrows form disjoint cycles.

Choose the cycle through a cell containing a private pair. That cell consists of just the pair since it receives one arrow. A changing coordinate takes distinct values at all vertices of the cycle as before. In a cycle of length at least three neither ternary can change, so only Q changes. Let z be the third gap of the paired owner. It agrees with the cycle in both ternaries, since a single differing gap would have to be a whole block. In Q it either agrees with its own pair or with the target. A third value would require two disjoint blocks inside three gaps. The first choice puts z in the pair's cell, already excluded. The other puts it in the target, which cannot receive just this separator since its private member requires separation from z.

In a transposition a third gap inside the target is excluded in the same way. If outside the target, a coordinate distinguishing z from its own pair puts z with the target. The reverse arrow confines the entire block on the target to three gaps, hence the target is a pair and these gaps are the target together with z. The whole cell of z is in those gaps and cannot contain a private label since z is shared and outside the target. This final contradiction excludes the four-block profile and completes the proof for three nonbinary columns.

## F. One four-block column and three ternaries

Suppose c = 4 and let Q have four blocks. A column is constant on a set if all its active labels there have the same value. A block crosses a binary column if it meets both binary blocks.

The maximum gap count in this profile is nineteen. A gapless binary would reduce the count to at most sixteen, contradicting the singleton cover. Each binary must therefore have a shared gap. The four required shared incidences use at least two incidences above the singleton cover of seventeen. Equality holds throughout, so every shared label has multiplicity two. Every column has five states, there are two shared labels each with two binary owners, and each binary i has gap set G_i consisting of its two private gaps P_i and one shared gap r_i. All seven nonbinary gaps are private. Let X be the ten binary-gap labels and Y the other seven. A cell is a class of labels in X agreeing in all four nonbinary columns. A binary separates a cell if both its blocks meet it. It can separate only one cell, since two different cells differ in a nonbinary coordinate and two disjoint hulls of that column cannot both cross a separating edge of the binary.

We first restrict the intersections of pairs of columns. We then show that X occupies at most eight cells and that private labels in one cell have a common owner. Excluding repeated signatures among the gaps of one binary will force the eight private labels to occupy eight distinct cells. The location of a shared label in one of those cells will give the final contradiction.

### Three elementary rules

**Crossing.** If a block of a column crosses a binary i, any other block of that column containing a private gap of i lies wholly inside G_i. Otherwise it also contains an active i label, and the path to that label avoids every separating edge of i. This forces the private merger in all six omissions retaining the two columns. We only apply this rule to a block with a private gap.

**Copying.** Two gaps of any one column, at least one of them private, must be separated by a column putting them in different blocks. Otherwise delete the other label and restore it beside the private one. In their common gap column both are singletons. In every other column the restored label either agrees with the private label or is a singleton.

**Markers.** Given two disjoint sides, display each with one marker for the opposite side. If at most one state per column spans the sides and every spanning state contains the marker in both local displays, delete the markers and join their attachment points. The joining path continues only the spanning hull in each column. Where no state spans, the marker may be a singleton.

### A hereditary split test

A display admits a split if some edge separates its two sides, leaving any exceptional gap unrestricted. Let U be a nonbinary column and y a private gap of U. Consider a partial split A | B with sole gap y, both sides of size at least two, such that no U block meets both sides. Exactly seven admissions are impossible. Replacing the nonadmitting column by this three-state character gives an incompatible family with every proper subfamily displaying and fewer states.

Suppose all eight omissions admit it. If a column has a block meeting A and B but avoiding y, that column differs from U, hence y is active in another block. All omissions retaining the column then admit the same full split. Indeed a separating edge between A and B lies in the hull of the crossing block and cannot separate y from its own block. This contradicts the full split bound. Consequently every state avoiding y lies in one side. Glue displays of the restrictions to A with y and B with y at y, retaining y as a pendant leaf at the join. Only the states containing y use the join. This would display the whole family.

Take any other column V. Suppose every display of U,V admits the same full split, or the partial split just treated with a single private U gap and no U block crossing. The six omissions retaining U,V admit the split, so neither other omission admits it. Delete U,V and adjoin the split. The resulting seven-column family H must be incompatible. Otherwise replacing U alone by the split gives a failure, because the omission of U does not admit the split. All proper subfamilies would display, using H when V is omitted and the original omissions otherwise. This lowers the total number of states. Every proper column subfamily of H displays by an original omission.

Take a taxon-minimal incompatible restriction K of H. A label whose deletion preserves the implication from U,V to the restricted split must survive in K. Indeed its deletion from the original family displays, so H would also display after that deletion. Every column of K needs at least two blocks, since a column with fewer imposes no constraint. Every surviving label with no gap in H must acquire one by the seven-column singleton cover. Each such singleton costs a different nonsingleton block of H. The number of available losses is the total number of blocks of H less two per column.

For U with t gaps the available losses are t+u−1 if V is nonbinary with u gaps, and t+2 if V is binary. This follows from the original surplus of five blocks above two per column and the fact that the new split has two blocks. For a full split preserving every private gap of U,V as a label in K, the corresponding numbers of labels needing new singletons are t+u and t+2. The first is impossible. The second leaves K all binary, impossible when K has at least fourteen labels by [Part IV, Two small seven-column obstructions are impossible](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#two-small-seven-column-obstructions-are-impossible). For the partial split one fewer new singleton is required because the exceptional label is already a gap.

### A restriction on connected block intersections

Form the bipartite incidence graph on the blocks of U,V, joining two blocks if they share a jointly active label. It is a forest by the path contraction argument of [Part III, The incidence tree](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#the-incidence-tree). In particular two values of each column cannot witness all four intersections. Call the pair saturated when the forest is connected, including every block. In any display extend the hulls of each column to a partition into its block count of connected parts. Saturation forces every resulting pair of values to be one of the observed pairs. Indeed there are already as many observed pairs as one plus the total number of partition edges. All partition edges are therefore distinct, and each observed pair occupies one component after cutting those edges. The latter also follows from connectedness of the intersection of two subtrees.

In a saturated pair let B be any block of V.

1. If B has one neighbor, it contains no gap of U. Such a gap would be forced into the unique neighboring U block in all common displays, violating the private gap bound.
2. If B has two neighbors, it must contain a gap of U. Otherwise the connected part of B comprises exactly two components after cutting all partition edges. Their common edge gives a fixed full split. Its sides are the two branches of the incidence tree at B. Every label has a well-defined side via its active U or V block other than B. All these blocks have connected parts avoiding that edge, and each side contains a whole U block. The implication persists after any single deletion preserving each jointly active intersection, in particular on deleting any gap of U or V. Keep the names of blocks shrinking to singleton hulls in this argument.

For the second assertion apply the hereditary split test. For binary V we also need fourteen labels in K. A deletion can destroy the implication only by removing the sole representative of a jointly active intersection. When U is ternary there are four intersections, at least one repeated. For U = Q there are five, with three leaf Q blocks and one Q block crossing V. A leaf Q block cannot contain a private V gap by the five-omission bound, so at least two leaf Q blocks contain no V gaps. Both supply repeated intersections. Thus at most three deletions are possible in either binary case.

#### A block of degree two with a gap

In the saturated-pair argument above, suppose a V block has degree two and contains precisely one U gap y. As before the two branches force the same split, now with y unspecified, and no U block crosses. The hereditary split test therefore gives a seven-column failure H upon replacing U,V by this partial split. Deleting y also preserves the implication. Thus K contains every gap of U or V, and only sole representatives of jointly active intersections can be absent.

We have at least fourteen surviving labels. This was shown above for binary V. For two ternaries the incidence tree has five edges, and each of at least two leaves supplies a repeated intersection by the private gap bound. For a ternary and Q there are six edges and at least three leaves. Indeed the four Q blocks have total degree six and hence at least two leaves. The three ternary blocks cannot all have degree two since this would require three different Q gaps by the exclusion of degree two without a gap. Thus at most three labels can be discarded.

For nonbinary V, all available losses are exhausted. The private gaps to cover number t+u−1 as y is already a gap of the new binary column. Thus K is all binary, impossible.

For binary V, at least t+1 losses are required out of t+2. If K contains a nonbinary column, a single ternary survives and there are exactly t+1 losses. Each discarded label is active in U,V and therefore had a remaining gap in H. For w surviving labels the gap incidence count is at most

    19 − t − 3 + 1 − (17 − w) + t + 1 = w + 1.

Here the seven-column singleton cover and the bound w+1 give at least w−2 private labels and hence at least w−4 private binary labels. The one-ternary support argument of [Part IV, Two small seven-column obstructions are impossible](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#two-small-seven-column-obstructions-are-impossible) applies already at w ≥ 14. Its six-label support estimate uses just the single ternary, at most three gaps per binary and the gap bound. In particular the nine gap incidences in its last case require at least eight distinct labels. Thus at each private binary gap at least one assignment passes weakly, as two failures together with their root would use at most thirteen labels.

The w−4 ≥ 10 private binary labels force at least four into one ternary block. Apply [Part M §§18–20, Assignments forced by a common cell through Counting the gaps of a conflicting pair](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#18-assignments-forced-by-a-common-cell) through the exclusion of four labels. To check the hypotheses here, take all private binary labels C in that block. Every strengthened conflict for a passing assignment has left union missing the sole ternary root block, since otherwise it would already be a weak conflict. After deleting a member of C, all surviving members are therefore forced simultaneously to their weakly failing assignments. With these assignments the weak conflicts persist, since the orientations at each root in C are unchanged and its requirements only grow. The exterior graph of §19 uses the two ternary away cliques and the opposite blocks of binaries constant on C. Their hulls still avoid the surviving C hull. The projection argument gives two mixed binaries occupying four corners. A duplicated corner on C would permit deleting one of its C members while both columns remain mixed and all four projected corners survive. Thus |C| ≤ 4. In equality at least 14−4−3−3 = 4 exterior labels are active in both columns. The component of one duplicates a corner and allows the same deletion. This is the desired contradiction.

Finally a degree-two V block cannot contain two U gaps. Then U is ternary, so the sum over V blocks of degree minus one is two. There would have to be another degree-two V block with no U gap, already excluded.

#### Consequence for the gap locations

For each saturated pair U,V with U nonbinary, exactly one V block meets all U blocks. We call it the V center for this pair. All other V blocks have degree one. Indeed the sum of the degrees less one is two or three and no degree is two. All U gaps lie in the unique high-degree V block. For two saturated nonbinary columns this holds in both directions, so their incidence tree consists of two adjacent centers with all remaining blocks attached as leaves.

### The path argument with a fourth block

#### Weak assignments and their admissions

Use [Part II, Rooted tests and small supports](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#rooted-tests-and-small-supports) and [Consequences for a cell](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#consequences-for-a-cell), with the weak passage supplied by [Part D](#d-forcing-and-ternary-pairs). If x is private to a binary j and has a companion y in its cell, exactly one of the assignments of x in j passes the weak test. Call this assignment β and the other α. We record the details that matter when y is itself a gap of j.

For a passing assignment, every order of comparisons among the nonbinary away blocks produces a conflict by incompatibility. Its left union must miss the root block of some nonbinary column, or all the weak right contacts would hold. It therefore misses the whole cell. Deleting y preserves these conflicts, so only one assignment can pass and deleting y forces α. Omitting any binary separating x,y also forces α, since its left set contains y and cannot occur in these conflicts. All members of the cell active in j are on the β side. Indeed using orders from a display omitting j, a conflict for β has to use j, whose opposite block thus misses the cell.

At least three omissions retaining j admit β. In the minimal support of a weak failure for α, y must occur, since deleting y permits α. Every nonbinary weak right set contains y, so at most one noncut label can be assigned to a nonbinary column in the support argument of Part II. At least two noncut labels are assigned, hence one is assigned to a binary. The conflict uses at most five requirements and includes j. Each omission outside its columns forces β. The five-omission bound for private gaps also gives at least two omissions retaining j but denying β.

#### Principal cuts and necessary intermediate vertices

Now suppose y is active in j, so β puts x on the side of y. We use [Part III, The path and its intervals](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#the-path-and-its-intervals) and [Retaining only necessary intermediate vertices](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#retaining-only-necessary-intermediate-vertices), before the specializations to individual profiles.

In a display of an omission retaining j but denying β choose binary cuts and root at x. The cut of j is on the path to y. Choose the comparison orders supplied by this display, giving different projection groups of away blocks the priorities indicated below. The groups project to different points of the path, so can be ordered arbitrarily relative to each other. Reverse j to β and take a conflict for those orders. Its left union misses the root block of some nonbinary N. In particular the left union misses the whole cell. Among its binary vertices the ones cut on the path are principal. Besides j, each has a gap at y. The earliest principal cut precedes j. Write G for the union of its gaps and those of j, and S for the union of all principal left sets. Then S contains every label outside G and meets at least three intervals of the path cut at the principal edges.

As in Part III replace chains between principal sets by direct contacts whenever possible. Some retained intermediate left set K from a column H must lack a weak right contact in S. It lies in an interval I with two distinct endpoint labels in the conflict. Apart from x,y all its labels are gaps of the two relevant principal columns, at most four of them. These steps use only the binary gap counts and the rooted comparisons. In particular both N,H have root blocks contained in G, and H cannot be binary as its two blocks and gaps would cover at most 6+4+3 labels. The two endpoints are in X, hence both active in N and outside its root block. Thus N also has an away block in I.

### A separated cell with a private label

Suppose a binary i separates a cell F. If x in F is private to j, then all of F lies in the gaps of j.

Suppose instead that y in F is active in j. The assignment rule gives the passing assignment β for x and places all active members of F in the β block, so j differs from i. Choose a β-denying omission retaining i, possible because at least two retaining omissions deny β. Use the path, principal vertices and chain reduction of Part III. In the ordering of a retained nonbinary column, put first the projection groups whose away blocks contain neither Y labels nor private gaps of i. Keep a valid order within each group.

The separator i has no private gap in F, since otherwise the same weak assignment consequence at that gap would put all its active members on one side. Also i cannot occur in the conflict. Its left set would meet F, whereas the left union misses a whole nonbinary root block and hence misses F. Thus the union G of the gap sets of j and the earliest principal column contains no Y label and no private gap of i. The same is true of the interval I of a necessary intermediate chain, since its labels are gaps of the two relevant principals, apart from x,y which also avoid Y and the private gaps of i.

In each of N,H the root block crosses i at F. The private gaps of i are active outside that root. Any block containing one must be wholly in the gaps of i, by the five-omission bound. This supplies a third block distinct from the root and the away block in I. A fourth is needed for the active Y labels. Thus N=H=Q. There is only one away block of Q in I, and its projection group contains no other block since the other two away blocks contain private i gaps or Y labels outside I. By the order chosen it is first. Consequently K is unstrengthened and cannot occur in the conflict missing the Q root block, a contradiction.

### Two private labels cannot have different owners in a cell

Suppose x,y are private to distinct j,l and belong to one cell. By the separated-cell result every column except j,l has x,y in the same block. There are at least two omissions retaining j and denying its passing assignment β at x. Use the principal cuts in each. The other principal must be l, which must therefore be retained. Its edge is earlier than j along the path from x to y, so these are exactly the two principal vertices. In particular the orientation of each active j or l label relative to each cut is fixed independently of the omission. The j block of y is on the right and the l block of x on the left.

Put G equal to the union of their gaps. The three intervals cut by l,j will be called left, middle and right. Every label outside G has a fixed interval from its pair of active states. Call an interval empty if it contains none of these labels. This convention still allows labels of G. Order the nonbinary away blocks as in Part III, prioritizing projection groups in empty intervals. This is well-defined since any valid order first shows that the l cut is present and precedes j. Repeating with the stated priority keeps those cuts fixed. Write S for the union of the two principal left sets. It contains every label outside G.

There is an empty interval. Otherwise the two principal vertices alone give a weak conflict, the middle joining their left sets and the two ends supplying their right contacts. In every empty interval a chain supplies the corresponding contact, with two distinct endpoint labels of G other than x,y. One endpoint is active in j and a gap of l, and the other is active in l and a gap of j. The column N whose root misses the conflict has its root in G and an away block in each such interval, since all endpoint labels are active in every nonbinary column. The column H of the necessary intermediate vertex has its root in G and an away block in an empty interval. As in the principal cut argument H is nonbinary. The two cannot both be ternary. Indeed a ternary with its root and an away block in G has the remaining block containing all labels outside G except possibly its own gaps. This remaining block is in a nonempty interval. With two ternaries the large blocks overlap outside G. In the third interval a member of S would have to be a gap of both, so the ternaries coincide. Their small away block was ordered first and cannot occur in the conflict missing their root.

We claim that the interval of every label is fixed across the denying omissions.

* If two intervals are empty, each needs two endpoints. They exhaust G apart from x,y. The root of N contains x,y and the endpoints cannot be in the root. Hence N is Q, with two away pairs in the empty intervals and one large remaining block. Each pair consists of one gap of j active in l and one gap of l active in j, since the contact joins required sets of different columns. These two active sides fix the interval of the pair. The Q pairs are fixed since Q is unique and its large block contains the Q-active labels outside G.
* Suppose only I is empty. There are at least eleven labels outside G in two fixed intervals. Some column among N,H has its root and all but one of its away blocks in G. This is immediate for a ternary. If N=H=Q, the necessary intermediate in I needs a strengthening, so at least two Q away blocks are in I by the order priority. In either case the large remaining block contains all labels outside G except this column's own gaps. Thus the smaller occupied interval consists outside G entirely of those gaps. This identifies the column uniquely since the nonbinary gaps are disjoint.
* If this column is Q, both N,H must be Q since a ternary there would also be identified. Its root and the two away blocks in I are three pairs exhausting G. All placements are fixed.
* Otherwise the identified ternary T and Q are N,H in some order. Their root blocks lie in G and miss S. The away blocks of T have fixed intervals, one in I and the other meeting the larger occupied interval. The three Q away blocks also have fixed intervals. One is in I, and the two occupied intervals each contain active Q labels outside G, since the smaller one contains T gaps. The larger one has more labels outside G than the one Q gap. These determine the latter two Q blocks and thus the third. This fixes every label except possibly those in both roots. At least two labels of G other than x,y are in I. A label in both roots apart from x,y must be outside S, so if active in l it lies on the left, and if active in j it lies on the right. A gap shared by j,l cannot be in both roots. Otherwise G has just five labels. Besides x,y and the common gap, all in both roots, there are only two labels left for the away block of each column in I. Each such block needs both labels, so the roots would agree. But H has only one away block in I, ordered first, so its root meets the conflict whereas the root of N does not.

This proves the claim. Every column other than j,l is retained by some denying omission. Its blocks away from x,y therefore each lie in a single fixed interval, as their hulls avoid the x to y path. For each interval display its labels other than x,y together with x as a marker, using taxon minimality since y is omitted. Attach each display by its marker edge to an x to y path in the prescribed order. In the columns other than j,l only the block containing x,y uses this path, and the two cuts between intervals display l,j. This displays the full family, a contradiction.

### Partners needed for connectivity

For a private gap y of a nonbinary U, make cliques on all states avoiding y as in Part II. The graph must be connected since otherwise the component displays with y adjoined glue at y. Contract the four other U states, including any remaining gap. A partner contributes if some state avoiding y meets two of these four vertices. Call a partner effective for U if it contributes at some U gap.

A saturated partner is ineffective, since all its blocks except the one containing all U gaps lie wholly inside a single U block. No one partner can connect the four vertices alone. For an unsaturated partner, adding all singleton states to its incidence forest with U merely adds leaves, since the gaps of U are private. The forest remains disconnected, with U vertices in every component. Deleting y and the partner state containing y cannot remove a whole component of U vertices, since the latter state contains at least one other label. Hence the four vertices remain disconnected.

If two nonbinary columns U,V are saturated with each other, their effective binary partners are disjoint. Indeed a binary i contributing to U meets the V center on both sides. One side contains the U gap used for the test. The other meets at least two different U states, and all except the U center lie wholly in the V center. If i also contributed to V, it would cross both centers. If every U block met an active i label, the crossing at the U center would connect the U,i graph. Thus unsaturation with U and with V requires a noncentral block from each wholly contained in its gaps. The two blocks are disjoint, requiring at least four gaps.

### A ternary with only binary effective partners needs three

Write U for the ternary and y,z for its gaps. A clique meeting d contracted vertices has rank d−1, the maximum reduction it can make in the number of connected components. Each of the two connectivity tests needs total rank at least three. For an effective binary i separating y,z, its two contributions to connectivity have total rank at most three. In the graph at y its opposite block joins z and the U blocks it meets, with the analogous count at z. The binary sees at most three block intersections in all by unsaturation. An effective binary grouping y,z contributes at most one to each rank unless its block on y,z is exactly that pair. Indeed unless this exception holds the block on y,z already meets a U block, leaving at most two intersections for its opposite block. The exception cannot occur. Some other binary must separate the pair to connect the vertex z at y. Its two private gaps lie in the other block of the exceptional binary, along with active labels. This forces a private assignment, since the pair itself crosses the separating binary.

Suppose just two binaries i,j are effective. The two rank requirements sum to six. Thus both separate y,z and each meets exactly three block intersections. At the test rooted at z the two contributing sides on y must cover all three U blocks, and the same is true with y and z exchanged. The total of six intersections therefore gives exactly one side on y and one on z meeting each U block. Index sides 0 at y and 1 at z. Every label active in both binaries other than y,z is in an off-diagonal corner. There is such a label by the three-gap bound, and both off-diagonals cannot occur by pair compatibility. Say all are in (0,1).

The i side 1 therefore consists of z and gaps of j. Since the j side 1 crosses i at z and the common exterior labels, no private gap of i can lie on the j side 0. Likewise no private gap of j can lie on the i side 1. The sides have at least two labels, so the small i side is exactly z with the shared gap of j, and the small j side is exactly y with the shared gap of i. The shared labels are distinct.

If the two shared labels are in one U block, this block is exactly their pair by the one-side counts and disjointness of the two binary gap sets. Otherwise their U blocks lie respectively inside the gaps of i and j. Indeed a block containing the shared gap of i meets j side 0, cannot meet i side 0, and can meet i side 1 only by the other shared label.

Let P consist of these one or two U blocks together with y,z. Every column except U,i,j groups y,z together. Otherwise its block on z also contains some other label and would contribute at y. Every block avoiding them meets only one U state by ineffectiveness. Thus only the block containing y,z can span P and the exterior.

Take a display of the restriction to P and one exterior marker active in i,j. Such a label exists outside y,z and the six i,j gaps, and the restriction is proper since P has at most eight labels. The marker is a singleton for U. Reattach it as a leaf at its projection on the path from y to z. The projection lies on both former paths from the marker to y and to z, hence in the large-side hulls of i and j respectively. In columns other than U,i,j give it the value of y,z, possible because this path is in the corresponding hull. On the exterior use a display restricted to the complement of P with y as marker. Change the marker to the large side in both i,j, harmless since only their large sides occur there. Joining at the markers displays the original family, a contradiction.

### The unsaturated graph has no isolated vertex

Put an edge between two of the four nonbinary columns when their pair is unsaturated. There cannot be two isolated vertices. Each would have only binary effective partners, requiring at least two apiece and at least three for a ternary, with disjoint sets of partners.

Suppose U alone is isolated. The other three vertices form a connected graph. They all pick the same center C in U. Indeed if V,W picked distinct U centers then every label outside the V center is in the first U center and every label outside the W center is in the second. Thus these two exteriors are disjoint. Each noncentral block of one column is wholly inside the other's center. The centers meet on a third U block. This would saturate V,W, so the choice is constant along the connected graph.

Write L for the complement of C. It contains the U gaps, all the other nonbinary gaps being in C. Every other nonbinary column is constant on L. Each U block other than C is therefore an entire cell in X.

Call a binary an owner here if both its private gaps belong to one such cell. Each of these cells with an owner needs a separator, by deleting one private label and restoring it beside the other if there is none. Every separator i of any U block outside C must itself be an owner, even without assuming that the separated cell has an owner. Its two private gaps are outside the cell by the weak assignment consequence. Because the cell is an entire block of U crossing i, each of the U blocks containing those private gaps must lie wholly in the three i gaps. There is room for only one such block and C contains at least five labels of Y. Thus the two gaps are together in another cell outside C. A separator cannot serve two cells and a cell cannot have two owners by the two-private-label result. Consequently the cells with an owner consume all possible separators of cells outside C. All owners separate such a cell and no further cell outside C can require a separator.

Consider now a binary i crossing C. Any U block outside C inside its gaps would contain a private gap, and a second label also in its gaps. Their cell needs a separator by the copying argument. Thus the cell has an owner, necessarily i since the block is contained in the gaps of i. This is impossible as i already crosses C and cannot also cross another U block. So every U block meets an active i label, and the pair is saturated because C crosses i. The unique high-degree block of i contains all U gaps and every i-active member of L. Thus every binary column is constant on one of C,L, allowing gaps. Every nonbinary column has the same property.

Display the restriction to L with one marker from C chosen among the other nonbinary gaps. Display C with one marker from L chosen among the U gaps. Both markers are active in every binary. In any column constant on one side, the marker for that side on the other side can therefore be given its constant value. For a nonbinary column the same is true by the choice of marker. On the constant side itself the marker can always be set to the constant value if that state spans the split, or made a singleton if none does, since only one block occurs there. Gluing gives the forbidden display.

### At least two repeated X signatures, counted with multiplicity

There must be at most eight distinct cells of X. Otherwise take a joint display of the four nonbinary columns and extend each to connected parts. There are nine named edges counted with repetitions. If ten X signatures occur every pair is saturated. Indeed cuts belonging to that pair are all distinct and every region left by those cuts still has an X representative. If nine occur then either two edge names coincide and all resulting components contain X, or the nine edges are distinct and exactly one component lacks X. In the former case only the two coinciding columns can be unsaturated.

In the latter case contract the components into vertices. For a pair to remain unsaturated its projected signatures must miss the vertex lacking X, so every edge incident to that vertex must bear one of the two column names. Three incident names would leave no unsaturated pair. If two names occur this specifies the only possible pair. If only one name U occurs, the vertex carries an entire U block without X labels, by connectedness of the U value. It has at least two members, all in Y. For this U value to have no representative jointly active with another column, these members must all be gaps of that column. There is at most one such column. In every case there would be an isolated vertex in the unsaturated graph.

### A private pair cannot lead to another private pair

Suppose P_i and P_j each lie in a cell, with i and j distinct. These cells are different by the private-owner result. Write P_i = {a,b}. We prove that i cannot separate P_j. We adapt [A paired owner cannot separate another private pair](#a-paired-owner-cannot-separate-another-private-pair), including its reciprocal case, to this profile.

#### A separator other than the opposite owner

First observe that if a binary h separates P_i, then h,i have at most two occupied corners on jointly active labels. Four would contradict the incidence forest. Three would make one h block cross i and the other h block meet an active i label. Since h separates P_i, the latter block also contains a private i gap, contradicting the crossing rule.

Nor can any binary separate the two labels of a two-label block of another binary. Its private gaps would then lie in the opposite block of the other binary, along with active labels of the separator. This again contradicts the crossing rule.

Suppose i separates P_j and a binary h different from j separates P_i. The labels of P_j are active in h and agree there, since h already separates a different cell. They occupy both i sides. By the two-corner bound every label active in both h,i lies in their h block. Thus the other h block lies wholly in G_i. It contains exactly one member of P_i, so after interchanging a,b if necessary it is

    {a, r_i}.

In particular r_i differs from r_h. Copying requires a separator of a and r_i. No binary can do this by the preceding two-label observation, so take a nonbinary separator N. Its block on P_i crosses h. The N block on r_i therefore contains no other active h label, since the only other one on that side is a. Nor can it contain a private h gap, since r_i is active in h. Thus this N block is exactly {r_i,r_h}.

At a choose a β admission retaining h,N, possible since at least three omissions admit β. Compare this with a display after deleting b, which forces α. In both displays the blocks of h and N containing P_j cross i. In h the block {a,r_i} must stay on one side of the i cut, and in N the block {r_i,r_h} must stay on one side as well. This fixes a on the side of r_h, active in i, in both displays. The assignments cannot be opposite. This proves that a separator of P_i must be j.

#### The reciprocal case

By copying there is a separator of P_i, hence j separates P_i. Interchanging the pairs now shows that i is the only separator of P_j. All four labels of P = P_i ∪ P_j are private. Thus every column except i,j is active on all four, and by the uniqueness of the two separators each such column keeps both pairs together. Such a column either groups P in one block or distinguishes the two pairs. For a distinguishing column its blocks on P_i and P_j lie in G_i and G_j respectively, by the crossing rule in both directions. Thus no remaining binary distinguishes them, since it has fourteen active labels.

Take a display omitting j, which forces α at a because j separates P_i. Fix a separating edge e for i. It lies on the path joining the two labels of P_j. We will detach and reattach a set D of i gaps. Ordinarily D is P_i. If a distinguishing column T has block P_i ∪ {r_i}, put D = P_i ∪ {r_i}.

In this second case, for every column H other than i,j the label r_i is either a gap or in a block meeting P. Otherwise its H block contains an active i label, since all other i gaps belong to P. Compare the chosen display with a β admission at a retaining T,H, which exists by the three-admission bound. The blocks on P_j in both columns cross i. Thus T keeps a with r_i across the i cut and H keeps r_i with the fixed active label, contradicting the opposite assignments.

Detach D, keeping the edge e and allowing subdivision vertices. Attach a pendant subtree at a new subdivision of e, with a,b a cherry and r_i its sister leaf if moved. In a column grouping P the common hull still contains the subdivided edge through P_j and can extend to all moved labels of that block. In a distinguishing column the entire P_i block lies in the new subtree. Its hull avoids the P_j block, even if that block extends to the sister leaf r_i. Every other block of that column avoids e and has no moved label. A moved label that was a singleton remains a pendant singleton. This checks all retained columns except i. Since every moved label is a gap of i, either segment of the subdivided edge can serve as the i cut. This admits β at a in the omission of j, a contradiction.

### The case of eight cells

If X occupies exactly eight cells, the unsaturated graph is a matching of two pairs. Here are details accounting for block values absent on X.

For each nonbinary column take the space of real functions on its block values modulo constants. The sum of their dimensions is nine. Map their direct sum to functions on the eight cells modulo constants by adding the four values at a cell. This map is onto. Indeed in a joint display with connected extensions, the indicator of either side of any partition edge depends on just the column naming the edge. No value can occur on both sides by connectedness. These indicators span the functions modulo constants on the contracted tree, hence on its occupied vertices. Thus the kernel has dimension two.

Each block missing on X contributes one independent kernel dimension via its indicator. These indicators are independent modulo constants since each column has at least one present value. After dropping these missing values the remaining kernel dimension is two less their number. Whenever the incidence graph of a pair using only X labels and values present on X is disconnected, the two indicators of a component, one for each set of values, agree on X. This gives a relation with a nonzero coefficient at both columns. Along a forest these relations are independent by removing a leaf at a time. Thus a connected graph of such pairs on all four vertices needs three dimensions, impossible even before any dimensions are dropped.

An unsaturated pair whose incidence on present values is connected must have an additional component made entirely of missing values. With only one missing block, this makes the block consist entirely of the other column's gaps, possible for only one partner. The other edges of a spanning tree would still require two dimensions. With two missing blocks there is no remaining dimension. Every unsaturated pair must then have a component made entirely of missing values. If the two are in one column each can isolate it from only one partner. If the missing blocks are in different columns, an edge to a third column requires the missing block to be entirely in that third column's gaps. The two columns without missing blocks cannot be adjacent. To connect the graph both must therefore have edges to the columns with missing blocks. This uses the two missing blocks on distinct edges because the gap sets are disjoint. There must also be an edge between the two columns with missing blocks, but there is no additional component for this pair. Indeed each missing block then meets an observed value of the opposite column since the gap sets are disjoint. Hence the unsaturated graph cannot be connected. Having no isolated vertex, it is a matching.

#### Location of the eight cells

Write A,B for the pair containing Q, in either order, and T,U for the opposite pair of ternaries. Each column has the same center relative to either member of the opposite pair, by the distinct-center argument in the proof excluding an isolated vertex. Let L be the union of the complements of the A,B centers and R the corresponding union for T,U. These sets are disjoint by saturation across the pairs. Each contains all the gaps of its own pair and lies in both centers of the opposite pair. Put Z equal to the remaining labels. They have all four center values.

The unsaturated forests give at most five A,B pairs and four T,U pairs on X. Both L and R meet X, since otherwise one pair of columns alone would distinguish eight cells. Thus both projected center pairs occur on X. Each cell in L uses a distinct noncentral A,B pair, and each in R a distinct noncentral T,U pair. Reaching eight cells requires exactly four in L, three in R and one in Z. In particular there are exactly five A,B edges already on X.

#### A binary varying on both sides

Some binary h varies both on R and on its complement. Otherwise every column is constant on one side, since A,B are constant on R and T,U on its complement. The two sides glue by the marker argument used to exclude an isolated vertex. Use a T gap from R and an A gap from L as markers. Both are active in every binary and each belongs to both centers of the opposite pair.

We claim that h must have a private gap in R. If it has none, at most one h gap is there. Every T and U block then meets an active h label, since the centers cross h and the other blocks in R have size at least two. Thus both pairs T,h and U,h are saturated. In each pair the h block meeting every block contains all the gaps of the nonbinary column and all h-active labels outside its center. Thus the complement of each center is monochromatic where active in h. These complements intersect, or else T,U would be saturated, with all noncentral blocks in the opposite center and the centers meeting in L. The intersection contains an active h label. Otherwise it consists of the shared h gap alone, a member of X. Its noncentral T and U blocks each contain another label, necessarily in the opposite center. These two labels, the shared gap and a member of L give all four intersections, impossible. Hence h would be constant on R, proving the claim.

For such an h, take any noncentral T or U block containing a private h gap. This block is contained in G_h by the crossing rule. Consequently at least one of the following holds.

1. Some such block contains r_h in R.
2. The two members of P_h occupy a single cell in R. Moreover every noncentral T or U block meeting P_h is exactly P_h.

Indeed, if the first alternative fails, the chosen block must be precisely P_h. In the other coordinate of T,U either both private labels are central or the same argument puts them together in a block equal to P_h. They also agree in A,B throughout R.

### At most one unmarked binary can separate a marked cell

Call a binary **marked** if two of its gaps occupy the same X cell. One is necessarily private. This cell requires a separator, so the separated-cell result puts the entire cell in that binary's gaps. Call this a marked cell. The cell is unique for its owner since two pairs in three gaps would overlap. The owner is unique for the cell since private labels of different owners cannot share one. For each marked binary designate the pair of its two private gaps whenever possible (type D). Otherwise designate its private and shared gaps in the cell (type S). A triple starts as type D.

Here the separator may separate **any** two gaps in a marked cell, including a pair other than the designated one. Suppose i is an unmarked separator with target cell F. With p,q private to i and r its shared gap, there are unique nonbinary columns A,B with the following pattern, after naming p and q.

| Column | Full two-label block | Other values |
| --- | --- | --- |
| A | p,q | r and F have different values, both outside this block |
| B | p,r | q lies in the block of F |
| Any other nonbinary | | p,q,r lie in the block of F |

Neither private i gap belongs to F, by the weak orientation at a private gap. In each nonbinary coordinate the block on F crosses i. Thus any other block containing p or q lies inside the three i gaps. Since i is unmarked, some coordinate B distinguishes p from q. Two full blocks cannot fit in G_i, so one gap, say q, lies in the block of F and the other has full block {p,r}. The opposite pair q,r is impossible elsewhere by the four intersections with B witnessed by p,q,r and any member of F active in i. Since q lies outside F there is a coordinate A distinguishing q from F. It must group p,q away from F, possibly with r.

Since r differs from p in some coordinate, that coordinate also puts r outside the block on F. Otherwise it would group p,q apart from r,F, giving four intersections with B. In any such coordinate the block on r contains neither p nor q, hence contains an active i label. This forces r to that fixed side of i, since its block avoids the cut through the block on F. All such forcings agree by joint display of i with the two columns giving the forcings. The block p,r in B keeps p and r on the same side of the i cut, as would any block p,q,r away from F. Call this a tie. A second forcing or a second tie would therefore admit the same private merger of p in at least six omissions retaining i. Indeed with two witnesses of one kind, every omission retaining i and the one witness of the other kind retains both kinds. Thus A has just p,q in its indicated block, or else there would be a second tie. It is the unique forcing coordinate and B supplies the unique tie. In every other nonbinary column p,r must agree, and if q differed from them that would give a second tie. All three must therefore lie in the block on F. The pair A,B is unsaturated since the A block {p,q} has degree two. The two full blocks isolate p,q,r separately in the projection onto A,B. In particular each of the three occupies its cell alone. This works for any target of such an i.

Suppose there are two such separators i,k. Use primes for the data of k, allowing its target to differ. If they share r, then the B block on p,r forces the side of r in k. Indeed p is active in k and the B block of the target F' crosses k and cannot be the full pair p,r. Thus B = A', and symmetrically A = B'. At least one of A,B is ternary. Interchange the separators if needed so that A is ternary. Its two full blocks are {p,q} and {p',r}. The third contains F,F' and q'. In B the blocks on p,r and p',q' are full, and q lies with F. Taking any f in F, the labels p,q,f,q',p',r witness a six-cycle in the A,B incidence forest. This also treats distinct targets.

If the shared gaps differ, the six singleton cells leave four private labels, which require at least two cells. Thus there are exactly eight cells and the unsaturated graph is a matching. The edges A,B and A',B' must differ. Otherwise each of the six singleton cells is isolated already by its pair of projected values, and at least a seventh projected pair also occurs. Even a connected forest here has at most six edges. At least one separator therefore has two ternaries as its two coordinates.

In the eight-cell case **no unmarked separator can use two ternaries as A,B**, even if it is the only separator. Indeed p,q,r and F give four edges connecting the three A values and two B values. An additional edge to the third B value would saturate the pair. So the remaining B block consists exactly of the two A gaps. These private gaps need a separator by copying. The opposite two nonbinary columns are saturated with A and group its gaps, so the separator is a binary h. It differs from i since i already crosses the B block on F. As h crosses the B block consisting of the two A gaps, its private gaps must be in other B blocks wholly contained in its own gaps. Neither the block p,r nor the block on q,F can be such a block, since p,q are active in h. This contradiction both excludes the two-ternary choice and proves uniqueness of the unmarked separator.

### The possible paths among marked binaries

Suppose some binary is marked. Draw an arrow from each binary separating a designated pair to that pair's owner. Each marked vertex has an incoming arrow, and each vertex has outdegree at most one. There are no cycles. In a changing coordinate along a cycle, a departing block is inside its owner's gaps because the arriving block crosses that owner. Each value in a changing coordinate occurs only once on the cycle. Indeed take an arrow leaving that value. Its block is confined to the departing owner's gaps and cannot contain the private label of any other owner. In a constant coordinate the common block crosses each owner. If a cycle vertex were of type S, its remaining private gap would have to join its cell in each coordinate. In a constant coordinate it could not form a separate block alone. In a changing coordinate it cannot join the arriving block, which is confined to the next owner's gaps, or form a second disjoint block inside just three gaps. This rules out type S on cycles, and a cycle of type D would have one private pair leading to another, already excluded.

Consequently some unmarked binary i has an outgoing arrow. By uniqueness and the degree bounds all marked vertices follow i on a single directed path. Indeed a backward chain from each must terminate at i, which has only one forward path. Write p,q,r,A,B,F as above. Since r is alone in its cell, only the other shared label s can occur in a marked cell. In particular there is at most one type S vertex.

No D can precede a D by the private-pair result. Nor can a D precede an S. Otherwise the predecessor of that D must be i, since another D cannot precede it and S is unique. Write j for the owner of this D. Both members of the target S are active in i since p,q,r occupy singleton cells. They agree there since i already separates the D cell. They realize both j values. Since i separates the two private gaps of j, the i,j pair has at most two common corners. Hence the other i block lies in the gaps of j and is exactly one private j gap with r_j. In particular r_j differs from r, so equals s. But j separates the S pair containing s, impossible.

There can be no triple. It would consume s, leaving only type D, so the path could only be i → D. A second separator is needed for the three pairs of a triple. Each pair contains a private gap, so each requires separation by copying, and one binary cannot separate all three pairs. This would be another unmarked separator, already excluded.

Every repeated cell now has size two. Apart from marked cells the only possible repetition is s together with a private label whose owner does not have gap s. Different private owners cannot share a cell, and r,p,q are alone. There is at most one D, since it cannot precede either type. Since ten labels occupy at most eight cells, there must be a D and there must be a pair containing s. Thus exactly eight cells occur, with either i → D and an unmarked pair containing s, or i → S → D. In the latter case S is the pair containing s. We also use D and S to denote the respective cells.

### Excluding the two paths

Return to the matching at eight cells. The unsaturated pair A,B from the table of i includes Q by the two-ternary exclusion. Use L,R,Z as in the location of the eight cells, with T,U the opposite ternaries.

The full blocks p,q and p,r cannot be centers, since the centers contain all four T,U gaps. Thus p,q,r belong to L. The target F of i agrees with them in T,U, and hence is **outside R**.

Choose a binary h varying on R and on its complement. In the alternatives proved above, no noncentral T or U block confined to G_h can contain r_h. Indeed r is in L. If the pair containing s is marked then it is F and lies outside R. Otherwise the private label in that pair is active in every owner of s and must belong to any such block containing s, impossible when r_h = s. Hence P_h lies in a single cell in R. Its cell is D, and every noncentral T or U block meeting D is exactly D.

This excludes i → D since F is outside R. It remains that i → S → D. Write j for the owner of S, with gaps x,s in S and remaining private gap t. We have t outside R. Indeed a noncentral T or U block on t cannot be the block on D by the preceding paragraph. As j separates D, the block on t would then lie wholly in the j gaps, only t of which could be in R. This cannot form a block.

Both A and B centers cross j at D. If S were in Z, then t, in a different cell outside R, would be in L. A noncentral A or B block on t would again have to lie in the j gaps with only t available. Hence S is in L, using its fourth cell after p,q,r. Accordingly t lies in Z.

The B block containing q and S must be central, since otherwise its private j gap x would confine it to the j gaps despite q being active in j. Now the A,B incidence forest has the four edges

    p = (a1,b1), q = (a1,b2), r = (a2,b1), S = (a3,b2)

with b2 central. The fifth edge is the joint center, distinct from all four since they lie in L. Its A value cannot be a1 or a3, since those pairs with b2 already occur. It cannot be a2 either, which would give a four-cycle with p,q,r. Hence A has a fourth value, so A is Q and B is ternary. All five possible edges are used, leaving B's third block with no jointly active label. It would have to consist of the sole A gap. This is impossible for a nonsingleton block.

This excludes every marked binary.

### Finishing at seventeen labels

The eight private binary gaps now occupy eight distinct cells. These exhaust all cells, so both shared labels lie with private labels. In the eight-cell matching, take h varying on R and on its complement. Its two private gaps cannot occupy one cell, so the first alternative holds and a shared label y lies in R. Write x for the private label in its cell, with binary owner j. Since j is unmarked, y is active in j.

Apply the path argument of Part III once more, choosing any omission retaining j but denying β at x and putting projection groups without Y labels first. The necessary columns N,H cannot both be ternaries. In detail, their root blocks are in the principal gap union G, and each needs an away block in the small interval I. For N this follows because the two endpoints are binary gaps and so active in N. The interval contains only binary gaps, including x or y if present. If both are ternary their remaining large blocks meet, since each contains all Y labels except its own gaps. Thus they lie in the same interval. A third interval meeting S then needs a gap in both columns, forcing N=H. But the unique away block in I is ordered first, since the other away block contains Y labels and projects to a different interval. It cannot occur in the conflict missing that root. As before H cannot be binary by the size bound.

Thus Q is among N,H. Its block on x,y must lie wholly inside the binary gap union G. Yet all of R lies in the Q center, which contains the four private gaps of T,U in Y. This is impossible. The four-block profile at seventeen labels is excluded.

## G. Four ternaries with at most one nonprivate gap incidence

We exclude these profiles on seventeen labels by a finite calculation. It uses the private-cell property, the seven-column bounds, and a restriction on saturated ternary pairs. No large-census result at a different number of taxa enters the calculation.

### Complete cells

Let Y consist of the labels having a ternary gap, and let X be its complement. The four ternary gap sets are disjoint and each ternary has at least one private gap. Indeed a deficit d from twenty gap incidences is at most one. At d = 1 the four required shared binary incidences use the entire budget of twice the excess, so all ternary gaps are private. Call a ternary clean if all its gaps are private. In all cases a ternary supplies mobility at **every** binary gap. In the uniform mobility bound, deleting this ternary would have λ ≥ 1 and E(K) ≤ 4−1−1 = 2, impossible by the seven-column bounds.

As in the three-ternary case, the cells of X are the complete signatures in the four ternaries. If a cell contains a private gap x of a binary i, it lies wholly within the gaps of i. To recall the numerical checks for the path argument of Part III of #23522, at most one binary gap label is in Y. Thus at least one of the two distinct endpoints of the necessary intermediate chain is active in the missed ternary. The intermediate column cannot be binary since 6+4+3 < 17. Each of the two relevant ternaries has a small away block of size at most four in the interval and a large one of size at least 17−2−6−4 = 5. The large ones intersect since 17−6−4−4 > 0. The third interval would require a common gap of two distinct ternaries, impossible. As there, for one and the same ternary the small block is ordered first, precluding its use as the necessary intermediate.

Each pair in a cell with comparable sets of gap columns must be separated. Otherwise delete the more gapped label and restore it beside the other. A separator must be binary and can separate only one cell. Otherwise two different blocks in a distinguishing ternary cross its cut.

### The deficit-one case

At d = 1 there are exactly two shared labels, both with two binary gaps, and each binary has one shared gap. We recall the short part of the separator graph argument needed here.

Call a cell of size at least two marked if it contains a private label. Each marked cell requires separation and has one possible owner. For every binary i separating such a cell F and each ternary, the gaps of i differing from F in that coordinate, if any, constitute one whole block of size two or three by mobility. Some difference occurs, as F cannot contain all the gaps and two active members of i. Two different pairs of gaps cannot occur as difference sets, by four intersections. A smallest nonempty difference set is therefore a whole cell A in the gaps of i. It contains a private label since i has only one shared gap. Draw A → F. A marked cell sends at most one arrow, so all marked cells send and receive exactly one if any exist. A triple would require at least two incoming arrows since two members are private. Thus the marked cells are pairs.

On a cycle a changing coordinate cannot repeat a value. Just before leaving the value its block lies within three gaps, too small for two pairs. Nor can it take all three values on a cycle, as three blocks of size at most three cannot accommodate the active labels. Thus any cycle is a transposition. At least one of the two senders i has three gaps, a pair A and z outside the target pair F since i separates F. In some coordinate the block on A is A alone, and in another it is A with z. Indeed z differs in signature from both ends and a lone differing gap is impossible. In both coordinates the block on F lies within the gaps of the reverse separator j. The remaining large blocks overlap and cover every label outside A and the gaps of j, since the ternary gap sets are disjoint and z is active in the first coordinate outside A. Both large blocks lie on one side of j since A crosses j. Only one member of A is left for the other side. This is impossible, so no marked cell occurs.

If a ternary has just one gap, there are ten X labels. The eight private labels are alone, so the two shared labels must be together in a ninth cell by the bound of eight partition edges. As in Part V of #23522 every pair of ternaries then gives five signatures on X. Take a leaf carrying a single X label in the tree of cells. Its incident coordinate has a block with that single X label, hence also a private Y label. The five signatures force a merger of that private label into its companion's state in the gap column, impossible by the five-omission bound. This argument only uses the number of partition edges and privacy.

If instead a binary has just two gaps then |X| = 9 and at least eight cells occur. This case will be ruled out by the large calculation below, before using any binary gap templates.

### Five intersections

Now each ternary has two gaps. For every pair T,U of ternaries with five distinct pairs of jointly active values, the incidence graph is a double star. Also each coordinate's gaps belong to the opposite hub, the unique block meeting all three blocks of the other coordinate.

Here are details allowing one nonprivate gap. As in the connected-pair argument, if a gap s of T is in a degree-one block of U its placement in T is pinned, impossible for a private s. If two U blocks link A,C and B,C in T, respectively, a private gap s of T is in one of them, say the first. The other T gap t lies in a link or has its placement fixed by a degree-one contact. If t can be in B, it is confined to B,C. Then the only terminal cuts at A are A alone and A with s. If one is globally blocked, the other is globally allowed and adjacent-cut gluing at s realizes the latter in each of the six joint omissions. If both are allowed, realize A with s in each. The cuts at B with its prescribed gap placement can be retained during the move. This gives six admissions of s into A or C, impossible. If t cannot go in B, the full split at B is forced. It persists on deletion of any gap of T,U by the four active link intersections and, when needed, the extra active contact pinning t. This violates the two-nonbinary-column split bound. Applying the argument in both directions gives the double star.

All private gaps must therefore lie in the opposite hub. Suppose the one possible nonprivate gap y of T were in a leaf block of U. Then U is clean. The five active contacts force y into the T hub in any display retaining T,U. Each outer T block meets only the U hub, and contains neither U gap, so these two contacts each have at least two representatives. At most three contacts need protection against a single deletion. The uniform mobility count with forcing column U has λ ≥ 2, again impossible. This proves the assertion in full.

### Binary gap systems

For the binary templates take d = 0. The first stage of the large calculation below also excludes eight or more cells in the remaining d = 1 case before any binary templates are used. There are nine labels in X and eight in Y. We use two modes.

* In mode 0 all Y labels are private. The shared X multiplicities are 4, or 3 and 2, or three 2s. In the last case put an edge between the two owners for each shared label. The three-edge multigraph on four binary columns has no isolated vertex. It is a star, a path, or a double edge with a disjoint edge. For multiplicities 3 and 2 the owners must overlap once. These give five templates.
* In mode 1 one Y label y is shared with one or two binaries. If two, the remaining shared label is in the other two binaries. If one, the remaining shared X labels give a triple of owners on the other three, or two pairs. Two pairs either cover all four owners or overlap at one of the three other owners. These give four templates.

All other binary positions in the templates hold distinct private labels. These lists use only the total excess three and the fact that each binary has a shared gap.

### Large calculation, at least seven complete signatures

Extend each ternary in a joint display to three connected parts and name its two partition edges. Replace an edge with several names by a chain with the changes in any order. The added vertices need carry no labels. Contract unnamed edges. This gives a tree on nine vertices, with a distinct complete signature at each, since a coordinate never returns to an earlier value along a path. Every label has a vertex preserving all its active values.

The program `four17.py` in large mode generates unlabelled trees by multisets of rooted branches, minimizing the code over choices of the root. It tries the 47 shapes and 105 pairings of the eight edges per shape, with the pairs representing ternaries. Choose k = 0,1,2 vertices with no X label. Put one X label at each remaining vertex, then distribute the k extra copies with repetition.

For each coordinate pair the four edges cut the tree into five zones with different projected signatures. Either all five pairs occur on jointly active labels, requiring the double star and both hub placements, or some zone has no such label. In the latter case choose a missing zone. It has no X and can hold only gaps of those two coordinates. The function permissions intersects the resulting position masks for every Y owner over the six pairs.

For each owner place two permitted partial signatures with repetition. Each block needs at least two labels. The masks d1,d2 track blocks needing at least one or at least two more. If p,q denote blocks receiving at least one or both added labels, the next masks are (d1 minus p) union (d2 minus q), and d2 minus p. A branch can stop if an outstanding demand has no future supplier. A block confined to one vertex without a possible active Y must have a repeated X there. Equal tables up to label, column and state permutations are combined. The digit 3 denotes a gap, always a separate singleton. Choosing any possible special Y label later makes this symmetry reduction valid for both modes.

There is no table for k = 0 or 1. This finishes the deficit-one case. For k = 2 the program gives 2,061 tables with a triple and 12,445 with two pairs. The C++ reader puts the repeated cells first. It considers mode 0 and then each distinct choice of y in mode 1, putting its gap column first. It tries every permutation of X in the binary templates up to identical unordered systems. Each repeated cell with a private member must be wholly in that member's gap set and cannot have three private members. For each pair within a cell containing a private member of the pair, some binary must have an available option separating it.

### Small calculation, at most six complete signatures

Here fix the binary templates first. In `four17.py small` the function cellpatterns partitions each owner's private X labels and adds shared X labels in every way respecting the private-cell property. For each cell the function covers finds subsets of binaries sufficient to separate the required pairs. It tries all cuts of the active labels of that cell. Retain the inclusion-minimal sets of binary indices covering the requirements. It suffices to require these indices to separate the cell, without preserving the individual cuts. Every actual system supplies such a subset and different cells use disjoint subsets.

For a triple without comparable pairs we impose one more condition if every binary is active on zero or at least two members. Some binary must separate the triple. Otherwise in every omission the active state on the triple in each retained column contains its median in its hull whenever present. Move the triple to a twig there. No other state uses that attachment in the column, and a column with no active member places no constraint on them. This realizes the full split at the triple in all eight omissions, impossible.

Enumerate each ternary projection on X and also on y when present and active, into at most three blocks. In a separating binary i, a ternary block away from the assigned cell that contains a gap of i must consist entirely of i gaps, by mobility. We use just private i gaps for this test in the exceptional ternary, a relaxation. Such a block already needs two members, since all future labels are private Y and active in i. Require pairwise incidence forests, the five-intersection rule wherever applicable, and distinct signatures for different cells. Clean coordinates may be sorted. The C++ reader then fills all other Y labels one pair per owner, ordering interchangeable pairs. The pruning tests require the same incidence restrictions, forbid adding to a block confined to binary gaps, and check the remaining supply of active labels for each ternary's block sizes.

### Common final tests

For a proposed binary gap set, a clean ternary block containing both a gap and an active label forbids every other block of that ternary from crossing the binary cut. Join the resulting equality classes and enumerate every bipartition of these classes into two blocks of size at least two. Require some assignment of the binary gaps giving a full split crossing at most one block per ternary. Indeed the binary displays with all four ternaries. Two binary columns must avoid all four active intersections. Apply the assigned cell separations in the small calculation.

At each private label the union of cliques of blocks avoiding it must connect all other labels by the gluing argument of M §1. On every surviving family the program seeks a positive certificate. Complete each ternary's gaps in all nine ways and choose two terminal blocks among the three, using the splits isolating those two. Complete each binary cut in all eight ways. Search for one option per column so that all selected splits are pairwise compatible. They then occur on a tree, for example by rooting at a leaf and taking the nested or disjoint sides avoiding it. The two terminal splits separate the three completed blocks of their ternary. Thus every positive certificate suffices to reject that family, with no reliance on the converse.

Replay with Python 3.10 or later and a C++20 compiler on Linux with 32-bit int and unsigned, leaving assertions enabled. Use the two sources from the appendix.

    python3 -I -B four17.py large > large17.txt
    python3 -I -B four17.py small > projections17.txt
    g++ -std=c++20 -O3 four17.cpp -o check4
    ./check4 large < large17.txt
    ./check4 small < projections17.txt

| Route | Input rows | Tables | Gap systems | Families tested | Connected | Displayed | Left |
|---|---:|---:|---:|---:|---:|---:|---:|
| large 0 | 14,506 | 14,506 | 135,275,385 | 3,567,728 | 1,440 | 1,440 | 0 |
| large 1 | 14,506 | 91,496 | 351,072,960 | 1,466,677,700 | 576 | 576 | 0 |
| small 0 | 9,666 | 845,130 | 845,130 | 394,944 | 0 | 0 | 0 |
| small 1 | 15,147 | 569,378 | 569,378 | 35,344,920 | 0 | 0 | 0 |

The two large rows use the same input. The counts are visits, allowing repetitions between equivalent choices. The SHA-256 hashes for the two Linux output files with LF line endings are

    c896362a1acb08b800033da6e587221577b505d8cfef8e0958ed620c9e5d3f3d  large17.txt
    650289b511dc1ace7467035d8d78d43a4f4d3f4e8bbcfd24725062b386b38064  projections17.txt

Thus no case remains with four ternaries and at most one nonprivate ternary gap incidence.

## H. Four ternaries with two nonprivate gap incidences

**Claim.** The eight-column minimum cannot have seventeen labels, four ternaries, four binaries and exactly two shared ternary gap incidences.

Use the minimum at eight columns and seventeen labels from [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md), with the support and assignment facts of [Part D](#d-forcing-and-ternary-pairs). Both ternary and binary columns have five states. Indeed four binary columns each need a shared gap, so the six required nonprivate incidences need the full excess of three. There are exactly three shared labels, each with two gaps. Each binary has two private labels and one shared gap.

Write $X$ for the labels in complete ternary cells. There are two possible distributions.

* If two ternaries share a gap, the other two shared labels are each in two binary gap sets. Here $|X|=10$.
* Otherwise the two nonprivate ternary gaps $p,q$ have one binary owner each, necessarily distinct. They may be gaps of the same ternary or of two different ternaries. The remaining shared label is in the two other binary gap sets. Here $|X|=9$.

In both cases eight members of $X$ are private binary labels. Call a ternary clean when both its gaps are private.

Write $G_i$ for a column's gaps, $T_x$ for the block of $T$ containing an active label $x$, and $T_F$ for its block on a complete cell $F$. An unpaired binary has its two private labels in distinct complete cells. We use the orientation consequence of [Part D](#d-forcing-and-ternary-pairs). A binary cannot separate a cell containing its private label, since all active companions lie on the passing side. If it separates $F$, each $T_F$ crosses the separating edge of that binary in every joint display. Thus any other $T$ block containing a private gap of the binary is confined to its gap set. Otherwise the private gap would be pinned to the side of an active companion in six omissions, violating the five-omission bound. If a private label of the binary has an active companion in its own cell, the binary therefore cannot separate any cell.

The incidence graph of two partitions on the same tree is a forest. In particular two distinct blocks of one column cannot meet the same two distinct blocks of the other. We refer to this contradiction as four intersections.

### Nine occupied cells are impossible in either distribution

Suppose there are nine complete signatures. As in Part V of [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md), in a display retaining the four ternaries extend the three hulls in each column to connected parts of the tree. Cutting their eight partition edges gives a tree on the nine cells. Each edge has a name, the coordinate changing there, and each name occurs twice. Every value in a coordinate occurs on a connected subtree. In particular every pair of ternaries gives five signatures on $X$, by cutting their four named edges in this cell tree.

Mark a vertex if it has at least two labels of $X$ or the corresponding part of the chosen display contains a nonprivate label outside $X$. There are at most two marked vertices. Indeed either there is one repeated cell and one such label, or there are no repeated cells and two such labels.

Every vertex whose incident edges have just one name $T$ is marked. Its $T$ value occurs only there, by connectivity, so if it has only one member $x$ of $X$, the nonsingleton block must contain a further label $b$ outside $X$. If $b$ were private in $U$, then the five projected signatures on $T,U$ would force the merger of $b$ into the $U$ block of $x$. Indeed in any joint display the four partition edges for $T,U$ have to give five pieces, each representing a signature on $X$. There is only one such piece in this $T$ block. This would allow the private merger in six omissions, contrary to Part IV.

In particular the cell tree has just two leaves and is a path, with no two consecutive edges of the same name. Choose any clean ternary $T$, and a name $U$ occurring between its two edges. In the path projected onto these names, the two $T$ changes take place at **different** $U$ values since no coordinate ever returns to an earlier value. Thus two distinct blocks of $U$ link the first and second, respectively the second and third blocks of $T$ along the path. Their incidence graph is connected by the five signatures. This is impossible by the connected ternary pair argument in [Part D](#d-forcing-and-ternary-pairs). That argument needs both gaps of $T$ private and allows arbitrary gaps of $U$.

Hence at most eight cells occur.

### Disjoint gap sets with the two incidences in different ternaries

In this section each ternary has a private gap and its other gap is active in all the other ternaries. The argument for *Active links when one ternary gap is nonprivate* in [Part D](#d-forcing-and-ternary-pairs) applies to a **ternary** partner here. For clarity, suppose two blocks of $S$ link $A,C$ and $B,C$ in $T$ and the pair is connected on its active blocks. A private gap $s$ of $T$ lies in a link, say the first, since a degree-one block pins it. The other gap $t$ lies in a link or has a fixed placement by incidence acyclicity. If it can only go in $B,C$, the adjacent-cut argument at $A$ in that part moves $s$ into $C$ in six omissions, impossible. If it cannot go into $B$, the full split at $B$ is forced. This forcing survives deleting each gap of either column by the four link witnesses and, if needed, the extra active witness of the fixed placement. The two-nonbinary-column split bound of that note gives a contradiction also for four ternaries. Thus two distinct links force the third block of $S$ to consist of the two gaps of $T$. In particular every connected pair is a double star.

Every cell containing a private binary label $x$ belongs to the gaps of its owner $i$. To see this, suppose a companion $y$ were active in $i$. Use Part III of [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md) through the necessary intermediate vertices, including the ordering by size at distinct path points. This works even with two gap owners of $y$. For the exceptional intermediate vertex the binary alternative is still impossible since $6+4+3<17$. Of the two endpoints in its interval $I$, at least one is active in the column $N$ missing the conflict union in its root block. Indeed both endpoints are binary gaps and $N$ has a private gap. Thus the $N$ away block there has size at most four, while the other has size at least five. The latter and the large away block of the intermediate column meet, since $17-6-4-4>0$. The same third-interval argument as in Part III would give a common ternary gap, impossible.

We use the private-pair bound as in [Part E](#e-three-nonbinary-columns). At most two cells contain two private labels of one owner, and no owner of such a pair separates another such pair. In particular six private binary labels need at least four cells.

#### A separator with three complete gaps owns a private pair

Suppose $i$ separates $F$, with its private labels $x,y$ in different cells and third gap $z$. As in the two-private-gap argument of [Part E](#e-three-nonbinary-columns), there are ternaries $T,U$ with
$$ T_x=\{x,z\},\qquad T_y=T_F,\qquad \{x,y\}\subseteq U_y\subseteq\{x,y,z\},\qquad U_y\ne U_F.
$$ Here neither $x$ nor $y$ is in $F$. In particular $z$ is active in $T$. If $z$ is active in $U$, it belongs to $U_y$. Indeed if in $U_F$ it gives four intersections, and if in the third block then $T_x,T_F$ link all three $U$ blocks. In this last case the third $T$ block must be precisely the gaps of $U$.

We justify why even the last exception cannot arise. In that exception every complete label except $x,z$ is in $T_F$. The third $U$ block cannot meet $T_F$, by four intersections. Thus the six other private binary labels all lie in $T_F,U_F$. The two gaps of $U$ in the third $T$ block need a separator, by restoring the one with more gaps beside the private one otherwise. A binary cannot do this. Column $i$ already crosses $T_F$, and any other binary has its private gaps in this large block so cannot cross a different block. A separating ternary $V$ must be constant on the six private labels. Otherwise the third $T$ block and $T_F$ give two links on $V$, but $T_x$ cannot be its gap pair. Thus the six private labels can vary in only one coordinate, contradicting their four required cells.

Suppose now $z\in U_y$. We show that $x,z$ cannot be separated, which contradicts copying $z$ beside $x$. A ternary separator $S$ must have $x,y\in S_F$. In fact, if $y$ differs from $F$, the argument just given with $S$ in place of $U$ puts $x,z$ together. And $x$ cannot differ from $F$ alone in $S$, since it would need $z$ as its companion.

Choose $t\in S_z-\{z\}$. This label is active in at least one of $T,U$, say $R$. The small $R$ block on $x,z$ is contained in $\{x,y,z\}$. The label $t$ cannot be in $R_F$, by four intersections. Thus $S_F,S_z$ link all three $R$ blocks and the remaining $S$ block equals the two $R$ gaps. This argument applies to **every** such $t$ and every coordinate in which it is active among $T,U$. Hence all such labels are gaps of the other coordinate $P$. All six other private binary labels lie in $S_F,R_F$, since $S_F$ cannot meet the third $R$ block by four intersections. They also lie in $P_F$. Otherwise $S_F$ meets all three $P$ blocks, and the third $S$ block has an active contact in $P$ by the disjoint gap sets. This connected pair cannot be a double star, since the small $P$ block already meets $S_z,S_F$ and cannot meet the third $S$ block. Again there would be only one coordinate for the six private labels to vary.

Finally suppose a binary $h$ separates $x,z$. Its two private gaps are in the third $T$ block. Indeed they cannot be in $T_x$, and $T_F$ contains $y$ active in $h$, so a private gap there would be pinned. The whole third block therefore lies in $G_h$. Likewise in $U$ the private gaps of $h$ must lie together in a block confined to $G_h$, since $U_y$ crosses the cut and two confined blocks would need four gaps. This cannot be $U_F$, since $F$ contains neither private gap of $h$, and at most one member of $F$ can be the shared gap of $h$. Thus the third blocks of both $T,U$ lie in $G_h$. The blocks $T_F,U_F$ lie on the same side of $h$, since they contain this common active label from $F$. By disjointness of the ternary gaps these blocks cover every label active in $h$ except $x,z$. This would leave the other side with only one label.

Consequently $z$ must be a gap of $U$, and $U_y=\{x,y\}$. In particular an unpaired separator is one of the two binary owners of the nonprivate ternary gaps.

#### Every unpaired separator is impossible

In fact at least seven cells occur in this distribution. The eight private labels require six. Equality for all of $X$ would require two private pairs, each separated by a different unpaired binary. The preceding result then makes the paired owners precisely the two binaries with the common complete gap $r$. This label must share a cell with one of the private pairs. The three labels there need at least two separators, by copying and the size of a binary partition. Both must come from the two unpaired owners, leaving no separator for the other pair.

Return to an unpaired separator $i$ with $T_x=\{x,z\}$, $T_y=T_F$, $U_y=\{x,y\}$, and $z$ a gap of $U$. Write $T_*$ for the third block of $T$, and $E=X-\{x,y\}$. We have the following useful observation. If $T$ takes two values on $E$, then $U$ is constant on each of these two classes. Indeed $U_y$ links $T_x,T_F$. If $T_F$ meets the third $U$ block besides $U_y,U_F$, the incidence graph is connected, since $T_*$ meets $E$. This is impossible because $U_y$ has degree two. And $T_*$ cannot meet both remaining $U$ blocks since then $U_y,U_F$ give two links on $T$ while the third $U$ block has a contact in $T_*$.

No ternary $S$ can separate $x,z$. Otherwise $T_x$ links two $S$ values. The signatures of $E$ on $T,U,S$ then number at most two, as the three possibilities show.

* If $T$ takes two values there, $U$ is constant on each class as just proved. So is $S$, since otherwise there would be two links given by $T$ with all three $T$ blocks meeting $X$.
* If $T$ is constant there and $U$ varies, $T_F$ links three $U$ values, since it also contains $y$. If $T_*$ has an active contact in $U$ the pair is connected and cannot be a double star, since $U_y$ meets exactly two $T$ blocks. Thus $T_*$ consists of the gaps of $U$. The column $S$ must be constant on $E$, or the two links at $T_x,T_F$ require $T_*$ to be the different gap pair of $S$.
* If both are constant there, $S$ takes at most two values on $E$, since $T_F$ cannot meet both $S$ blocks meeting $T_x$.

On $E$ this leaves at most four signatures after including the last ternary. Indeed the two classes in the projection are connected in the tree with extended partitions, and cutting at two further edges gives at most two additional classes. Together with $x,y$ this contradicts seven cells.

Consequently some binary $h$ separates $x,z$. As before its two private gaps $a,b$ both lie in $T_*\subseteq G_h$. Hence $T_F$ has size at least ten. No binary can separate two labels of $T_*$. Column $i$ already crosses $T_F$, $h$ is absent from $T_*$, and every other binary has private gaps in $T_F$, so a crossing of $T_*$ would pin a private gap. In particular $a,b$ are in different cells by copying, and if the third gap of $h$ also lies in $T_*$ and is complete it cannot occupy either of their cells. Moreover $h$ cannot separate any complete cell, since it crosses $T_x$, whose only complete label is $x$.

We now show there must be eight cells. If $h$ owns a nonprivate ternary gap, only $i$ remains among the two possible unpaired separators. Thus there is at most one private pair. If one occurs, it is separated by $i$. The complete shared gap $r$ cannot share a cell with a private label, because only $i,h$ can separate such a pair, and $i$ alone cannot separate both that pair and a private pair, even if they belong to a triple. Without a private pair the eight private labels already require eight cells.

If $h$ instead owns $r$, at most one private pair is again possible. Two would require both exceptional owners as unpaired separators, while $h$ itself is unpaired. Also $r$ lies in $T_*$. Indeed $T$ varies on $E$ and hence $a,b$ agree in $U$. Choose a distinguishing ternary $V$, which therefore differs from $T,U$. It keeps $x,z$ together. Since this block crosses $h$, one of $a,b$, say $a$, is in a block $\{a,r\}$ of $V$, and $b$ is with $x,z$. If $r$ were in $T_F$, that would give four intersections provided $V_x$ meets $T_F$. In fact $V_x$ contains $x$ and the label $b$ active in $i$, so it must equal the crossing block $V_F$ to avoid pinning $x$. Thus $r\in T_*$, and it has a cell to itself by the no-separation result. This proves the lower bound eight also in this case.

This is impossible. In either case choose $V$ distinguishing $a,b$ as above, with $w$ the third gap of $h$. We have $V_a=\{a,w\}$ and $V_b=V_x$. The block $T_*$ has degree exactly two in the $T,V$ incidence graph because it lies in $\{a,b,w\}$ and meets both of those values. Thus this pair has at most four signatures on $X$, by the double-star property. So does $T,U$, since $U_y$ meets exactly two $T$ blocks. On each fixed $T$ class the number of $U,V$ signatures is at most the numbers of individual values there added together minus one, by the incidence forest. Hence on $X$ there are at most $4+4-3=5$ signatures on $T,U,V$, as all three $T$ values occur. The fourth column adds at most two, a contradiction.

There is therefore no unpaired separator. A private pair would require one, so all eight private labels are in different cells. By the nine-cell exclusion the label $r$ shares one of those cells. It needs a separator by copying, but now every binary is unpaired. This excludes disjoint gap sets with one nonprivate gap each in two ternaries.

### Disjoint gap sets with both incidences in one ternary

Let the two nonprivate gaps $p,q$ now belong to $N$, with distinct binary owners $j,l$. The other three ternaries are clean and the other two binaries $k,m$ share the complete label $r$. As in the previous section we use the private-pair bound. We will also use mobility for a clean ternary from [Part D](#d-forcing-and-ternary-pairs). When one block crosses a binary, every other block containing a gap of the binary lies wholly in its gaps. For a connected incidence graph with a clean ternary $T$, the **other** column has no two distinct blocks linking the three blocks of $T$, so in particular has no degree-two block.

Here is one further case of this rule. If a clean $T$ has two links on $N$ and one of those links contains neither $p$ nor $q$, then $T$'s remaining block is exactly $\{p,q\}$. If the pair is connected, the terminal $N$ block at the end of the specified link cannot acquire either gap. Indeed the common $N$ block of the two links already has degree two, so must have degree three by cleanliness of $T$. This puts the third $T$ block at the common value. No $T$ block containing either gap of $N$ can acquire a contact with the specified terminal without creating a cycle. Thus the terminal block gives a forced split. On deleting a gap of $T$ or $N$ the four link witnesses and the active contact of the third block survive. The two-nonbinary split bound applies.

#### A reduced tree

Suppose a clean $H$ has the block $\{p,q\}$, each of its other two blocks contains at least two distinct cells, and at least two of the three $N$ values occur in more than one cell, or one specified $N$ value occupies a repeated cell $F$ and at most three cells in all. In the latter alternative suppose $F$ is the only repeated cell. Then eight cells are impossible.

To prove this, restrict the display to $X$ and use the two occupied $H$ values. With eight signatures the tree is saturated, with one edge named $H$ and two named for each of $N,V,W$, where $V,W$ are the other two clean ternaries. Every pair projects to its full number of signatures, four or five. The two edges of each of $V,W$ are adjacent. For a separating edge of a third name between the two $V$ edges would yield two links on $V$ from that name. This remains impossible when that name is $H$, since its missing block $\{p,q\}$ has active contacts in $V$ and completes the connected graph. The same holds for $W$.

The sum over vertices of their numbers of incident names is at most $14-2=12$. Therefore at least four vertices have only one incident name. Its corresponding value occurs only there. No such vertex has name $H$. At most one with name $N$ can occur outside the unique repeated cell, since otherwise the third $N$ value occupies all six remaining cells. This violates either alternative of the hypotheses.

Consider one with name $V$ or $W$, say $V$, outside the repeated cell. The $V$ block must contain a label beyond its single complete label. This cannot be a private gap of $W$ by saturation. Unless the $V$ block meets $p,q$ it cannot contain a private gap of $H$ either, since the connected $H,V$ incidence graph would pin its assignment to the sole $H$ neighbor. Indeed the reduced $H,V$ graph on $X$ is already connected and the missing $H$ block attaches by its active contacts. In particular $p,q$ are together in $V$, and likewise in $W$. This resource can serve only one vertex in total. If both singleton values containing $p,q$ were used in $V,W$, saturation of this pair puts them together at one complete signature, hence the same vertex. Counting also the unique repeated cell leaves at most three vertices with just one incident name, a contradiction.

#### Mixed cells and unpaired separators

Call a cell mixed if two private binary labels there have different owners. The two-principal-edges proof of [Part E](#e-three-nonbinary-columns) gives that these owners are $j,l$. Indeed the missing root column in that proof must have two binary gaps and is therefore $N$. The intermediate column $H$ has the block $\{p,q\}$, and the two root blocks are in $G_j\cup G_l$. The root block of $H$ contains at least one further private label outside the root block of $N$, since it meets the conflict union. As in that proof, the mixed cell has no separator. Other binaries have private gaps in the large $H$ block, and $j,l$ cannot separate any cell. Thus the cell contains just its two private labels. A companion $r$ active in a private owner is impossible anywhere. In the multiple- principal argument of Part III the two endpoints in the exceptional interval would again have to be $p,q$ by disjointness of the ternary gap sets. But at least one of the contributing principals is a gap owner of $r$, with neither of these two gaps.

At most one mixed cell occurs. For a first such cell, $N$ has only one block in $G_j\cup G_l$. In the path proof, a large away block of $H$ meets an away block of $N$ outside this union. In the third interval an element of the principal left union must be a gap of $H$, outside $G_j\cup G_l$, hence belongs to the other away block of $N$. Two mixed cells would thus put all four private labels of $j,l$ in this same root block of $N$, leaving no private label for the required extra contact in the $H$ root. In particular any six private labels occupy at least four cells. With a mixed cell, at most one same-owner pair is possible among $k,m$, since $j,l$ cannot act as separators and paired owners cannot separate one another. Without a mixed cell use the ordinary two-pair bound.

Consider an unpaired separator $i$ with $x,y,z,T,U,F$ as before. We first treat $z$ active in $U$. It cannot agree with $F$ there, by four intersections.

**When $z\in U_y$**, the argument excluding a separator of $x,z$ again applies, with the following checks.

* A ternary $S$ separating $x,z$ must equal $N$. For a clean $S$, mobility puts every gap of $i$ outside $S_F$ in one confined block. A pair $x,y$ or $y,z$ alone outside would give four intersections with $T$. Thus $S=N$, $z=r$, and $T,U$ are clean. In this case, if $y\notin S_F$, necessarily $S_y=\{x,y\}$ and $z$ is in the third $S$ block. But $T_x,T_F$ then give two links on $S$, and the degree-two $S_y$ forces the third $T$ block to be $\{p,q\}$. This is the special case treated just below with $S$ in the role of $U$. Otherwise $S_F$ contains $x,y$ and the previous proof goes through. The links given by $S$ are on a clean ternary. In the last connected pair $P,S$, the block of $P$ containing $x,z$ meets $S_z,S_F$, and contains neither $p$ nor $q$. Since $S_F$ meets all three $P$ blocks and the third $S$ block meets another $P$ block, this is the forbidden two-link case above.
* The proof excluding a binary separator $h$ only uses disjointness of the ternary gaps and the five-omission bound at private binary labels, so it applies unchanged.

**The special case.** Suppose $z$ is active in $U$ but is in its third block. Clean mobility would exclude this, so $U=N$, $z=r$. The two links given by $T_x,T_F$ and degree two at $N_y=\{x,y\}$ force the third block of $T$ to be the two gaps $p,q$ of $N$. The six other private labels all lie in $T_F,N_F$, by four intersections. Thus no mixed cell is possible, as the required $N$ root in $G_j\cup G_l$ would contain private labels of the other complete owner. On $X$, $x,y,r$ occupy three different cells by $T,N$.

There can be no second private pair among those six labels. Otherwise two different unpaired separators are needed, one different from $i$. Both its private labels and its target pair occur in $T_F,N_F$, so its two distinguishing coordinates in the unpaired argument must be the remaining two clean ones. Its third gap is active there. The preceding argument excludes this, including the possibility of an additional ternary separator $S=N$. Indeed that could happen only if the unpaired owner were the other complete owner, and $N$ is constant on its two private labels and the target. This would use only the already excluded branch where the second private label agrees with the target in N. Thus at least five cells are needed for the six private labels, and eight overall. The reduced tree exclusion applies with $H=T$. Both $T$ values have at least two cells, and $N_y,N_F$ each have more than one. This excludes the special case.

We conclude again that every unpaired separator owns $p$ or $q$, and has $U=N$. If a mixed cell exists neither of these two owners can separate anything. Thus no private pair is possible and $r$ is alone, since only these two owners can separate it from a private companion. This gives eight cells. The mixed-cell $H$ and $N$ satisfy the reduced tree hypotheses. The root of $H$ contains the mixed cell and a further cell, and its large block contains the private labels of both complete owners. The root of $N$ contains the mixed cell and at most two further cells. This excludes the last mixed case.

Now the proof that every unpaired separator is impossible in the preceding section applies as follows. The seven-cell lower bound is unchanged. $U=N$, $T$ is clean, and the links $U_y,U_F$ on $T$ are forbidden if the remaining $U$ block has a $T$ contact. Also $U_y$ has degree two, ruling out a connected incidence graph. These are exactly the facts used to make $U$ constant on each of the two $T$ classes of $E$ when both occur. No ternary can separate $x,z$, since $N$ misses $z$ and the others supply clean mobility. The argument with a binary $h$ therefore gives at least eight cells as before. The last coordinate $V$ distinguishing $a,b$ is clean, as is $T$, so their pair still loses a signature, and $T,N$ lose one by degree two at $N_y$. This gives the same contradiction. Without an unpaired separator neither a private pair nor, by the nine-cell exclusion, a display profile is possible.

Thus both distributions with disjoint ternary gap sets are excluded.

### One common gap of two ternaries

Write $N,H$ for the ternaries sharing $t$, and $V,W$ for the two clean ternaries. All binary gaps are complete.

#### No indirect pin through a shared binary gap

Suppose $i$ has private gaps $x,y$ and shared gap $z$. Suppose two ternaries $T,U$ both separate their block on two labels $f,g$ from other blocks $T_x=\{x,z\}$ and $U_z$ respectively, where $f,g$ are on opposite sides of $i$, and $U_z$ contains a label $a$ active in $i$. This is impossible.

In every joint display a separating edge for $i$ lies in the hulls of both blocks on $f,g$. Thus it misses the path from $x$ through $z$ to $a$, so $x$ can be merged into the side of $a$. These five admissions exhaust the cap. The same merger is possible after deleting any one label outside $z,a,f,g$, using the original deletion display and the same paths, or trivially for deletion of $x$.

Delete $U$ and merge $x$ as just indicated. The resulting seven columns are incompatible, since an admission in this omission would be a sixth. A minimal incompatible column subfamily can omit only $T$, since the joint omissions retaining $i,T,U$ admit the merger and omitting $i$ drops the constraint. Take a taxon-minimal incompatible restriction. It can lose only labels in $z,a,f,g$.

* If all seven columns remain essential, $x$ and a private gap of $U$ survive and are uncovered. Thus at least two of the remaining three ternaries must lose a block. With just one ternary remaining the excess is at most two. Indeed before restriction there are $20-2-1=17$ gaps, each label lost has at least one of these gaps since all four possible losses are active in $U$, and the two block losses add at most two gaps. If $z$ is lost the excess is at most one since it had two gaps. Thus we have either at least fourteen labels or at least thirteen with excess at most one. Both this case and the all-binary case are impossible by the seven-column bounds of Part C. For the all-binary case on thirteen labels one can use the eleven-label bound cited there, since there are at most 21 gaps and hence a private gap.
* If $T$ is absent too, the six-column singleton cover applies with only two remaining ternaries. If $T,U$ share the common gap then their three distinct gaps and $x$ were uncovered, and only $a$ among them can be lost. Otherwise they have at least three private gaps in total and the same count applies. At least three uncovered labels survive with only two possible block losses, impossible.

#### No binary separates a complete cell

As before suppose first that an unpaired $i$ separates $F$, with $T_x=\{x,z\}$, $T_y=T_F$, and a coordinate $U$ having $\{x,y\}\subseteq U_y\subseteq G_i$ away from $U_F$. In fact $x,z$ have the same complete signature. If a ternary $S$ separated them, then $z\notin S_F$. Otherwise $S_x=\{x,y\}$ and four intersections occur. If $S_z$ has no active label of $i$, it is $\{y,z\}$. The block $S_x$ would then have to be $S_F$, again giving four intersections. Thus the indirect pin just excluded applies to $T,S$. It follows also that $U_y=G_i$.

A binary $h$ must separate $x,z$, by copying. Its private gaps $a,b$ belong to the third $T$ block $T_*\subseteq G_h$ as before, since $T_F$ contains $y$ active in $h$. Thus $T_F$ has size at least ten. No binary can separate a pair in $T_*$ since the other two binaries have private gaps in $T_F$, while $i$ already crosses $T_F$. In particular $a,b$ are in different cells, and $h$ is itself unpaired.

Since $U_y$ crosses $h$, both $a,b$ also occur in one block of $U$ confined to $G_h$. This cannot be $U_F$, since at least one member of $F$ is active in $h$. Indeed $F$ contains neither private gap of $h$, and at most one of its labels can be the shared gap of $h$. Thus the third $U$ block is confined. The blocks $T_F,U_F$ lie on the same side of $h$. If $T,U$ have disjoint gaps these blocks cover every label active in $h$ except $x,z$, leaving only one label on the other side. Consequently the two coordinates must be $N,H$. But now the unpaired $h$, separating the cell of $x,z$, would by this very argument have to distinguish $a,b$ using $N,H$, whereas they agree in both. This excludes every unpaired separator.

A private pair of one owner would require an unpaired separator. Thus there are no such pairs, and every binary is unpaired, proving the assertion. In every cell any two labels now have disjoint gap sets, since intersecting ones would give a same-owner pair or a private label with its owner's shared gap, and hence permit copying. Such a cell is homogeneous in every column, so it has size at most two by the median argument in [Part D](#d-forcing-and-ternary-pairs). There are at least two repeated cells by the nine-cell exclusion.

#### The geometry of a repeated cell with a private label

Choose such a cell, with private label $x$ of $i$ and companion $y$ active in $i$. If a cell with two private labels exists, choose it first. Use Part III of [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md) through the intermediate vertices. When $y$ is shared we allow both its owners as principal columns. Denote the earliest principal column by $j$, put $G=G_i\cup G_j$, and write $Z$ for the conflict union and $S$ for the union from its principals.

The argument there furnishes a ternary whose root misses $Z$ and a necessary intermediate vertex whose root misses $S$. The latter is ternary since $6+4+3<17$. Both root blocks lie in $G$. Write $I$ for the interval with the intermediate vertex and its two endpoint labels. These endpoints are binary gaps and hence active in every ternary. They are in $Z$, so the column missing $Z$ in its root also has an away block in $I$. For each of the two columns the block there has size at most four. Indeed apart from $x,y$ this entire interval consists of at most four gaps of the two contributing principals. The other away block has size at least five and lies in another interval. As in Part III, ordering the two away blocks puts the one in $I$ first. If there is a priority for intervals lacking a common active label, there are only two principals and $I$ has this priority. In particular the intermediate vertex is unstrengthened, and its root block meets $Z$. The two columns differ.

Their large blocks intersect since $17-6-4-4>0$, and are in one common interval. A third interval touching $S$ supplies a common gap. Thus the two columns are $N,H$. Name $N$ the one whose root misses $Z$, and $H$ the other. Use subscripts on $O,K,D$ for the root block, the away block in $I$, and the large away block respectively. The following facts will be used.

* Both $O$ and $K$ blocks of either column consist entirely of complete labels. In particular both large blocks contain the four private gaps of $V,W$, and each contains the private gap of the other column.
* $K_H\subseteq K_N$, since its labels belong to $Z$ and lie in $I$. The block $K_N$ itself is unstrengthened and cannot be selected in the conflict. We have $D_H\cap K_N=\varnothing$ by their intervals. Also $O_H$ meets $Z$ outside $O_N$.
* Put $B=X\cap D_H\cap D_N$. This contains at least two labels, since outside $G$ the interval $I$ can use at most the two private labels of a third principal. Such a principal shares $y$ with $j$. When $y$ is private, $B$ contains at least the four private labels of the two other binary columns.
* In any repeated cell with at least one private label both $H,N$ blocks must be small. Indeed the same argument would make both its root blocks subsets of a union of binary gap sets, while neither $D$ block can be such a subset. Furthermore the two root blocks must differ, since one meets the conflict union and the other misses it.

There are exactly **four** signatures on $H,N$ in $X$. Three are $O_H,O_N$, $K_H,K_N$, $D_H,D_N$. The extra contact of $O_H$ gives a fourth. Five are impossible. Otherwise the pair would be connected, so $D_H,D_N$ must both have degree at least two. A degree one there would pin the private gap of the other column, by incidence acyclicity. Thus $D_H$ would have to meet $O_N$, and $D_N$ meet $O_H$, giving four intersections.

#### Constancy on the small blocks

We show that both $V,W$ are constant on each of the four small $H,N$ blocks.

If the chosen $x,y$ are both private, the four private labels in $B$ from the other two owners have distinct cells by the preceding facts. Both $V,W$ must vary on these four, since one ternary alone gives at most three signatures. A small block varying in $V$, for example, would give a second link on $V$ besides the one given by the corresponding large block. By cleanliness of $V$ the remaining block would have to be its pair of gaps, impossible since all small blocks lie in $X$.

Otherwise all eight private labels have distinct cells. Hence there are exactly eight occupied cells. Every pair of one of $H,N$ and one of $V,W$ realizes five signatures on $X$. For example, with at most four on $H,V$, the incidence forest on each fixed $H$ class would give at most $4+4-3=5$ on $H,N,V$ and at most seven after adding $W$. Now the gap sets of $H,V$ are disjoint and both have a private gap, so this pair is a double star by the connected-pair rule proved above. The two private $V$ gaps are in $D_H$, so $D_H$ must be the degree-three value, as degree one pins those gaps. Thus the two small blocks are constant. The other three pairs give the same conclusion.

#### The exterior has four cells

Each of the three signatures on $H,N$ outside $B$ is therefore one complete cell. The first is the chosen pair $x,y$. The second contains $K_H$, hence is also a pair. Consequently $B$ occupies four or five cells, using the four private labels there when the original pair was private, and the eight-cell count otherwise.

Suppose $B$ occupies five cells. Then it has exactly five labels since the three exterior signatures already use at least five. The pair $V,W$ is a double star on $B$. Each of the four leaf values has exactly one label there and requires an additional label. No single label can serve two leaves since even on all labels active in $V,W$ a new signature would violate acyclicity.

All members of $X-B$ supply at most two of these leaf values. Indeed they lie in $O_H$ or $K_N$, each constant in both coordinates. A leaf value with no such extra complete label cannot use a private gap of any other ternary. All pairs of $V$ or $W$ with another ternary are saturated. Indeed on pairing with $H$ or $N$ the three values in the large block and one each in the small blocks already give five signatures. A private gap in the singleton value would therefore be pinned. Only the common gap $t$ remains available, accounting for at most one further leaf. This contradiction leaves exactly four cells in $B$. In particular there are seven cells in all and our initial pair consists of two private labels.

#### The last contact

Now $i,j$ are the only principals since $y$ is private. Take $w\in O_H\cap Z$. Its membership in $Z$ requires a selected left set containing it. Neither principal supplies this, since $O_H$ misses $S$. The other two binaries cannot separate $O_H$ at all. Their private gaps are outside $G$, hence in $D_H$, so a separation would pin a private gap in that large block. Neither $V$ nor $W$ supplies the contact, by constancy on $O_H$. This leaves $N$, whose $K_N$ is unselected. Thus $w\in D_N$.

The fourth signature on $H,N$ is consequently $O_H,D_N$. In particular $K_N=K_H$, since both are entirely in $X$ and no other signature meets $K_N$. Their two-label cell cannot contain a private label. Otherwise its two root blocks would have to differ, as proved above. This pair therefore uses both shared labels of $X$. Now every label of $B$ and every label in the fourth signature is private. They must all occupy different cells since they meet $D_N$. This requires six cells for the remaining six labels, while there are only five. The common-gap case is impossible.

Together the arguments exclude the entire four-ternary profile with exactly two nonprivate ternary incidences.

## I. Five ternaries

Use the eight-column minimum and the conventions of Parts II–IV in [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md). The seven-column estimates with two excess blocks used below rely on [Part C](#c-seven-column-bounds). As usual a block is a nonsingleton state, and a gap is a label in a singleton state.

Each of the three binaries has at least one shared gap. Indeed a gapless binary is impossible by the incidence count. There are at most nineteen gap incidences for seventeen labels. Thus all columns have five states, all five nonbinary columns are ternary, their gap sets are disjoint, and the following are the only possibilities.

1. A single shared gap occurs in all three binaries.
2. Two shared gaps occur in two binaries apiece. One binary owns both.
3. Two binaries share a gap, and the third binary shares a gap with one ternary.

Here we partition the seven labels $X$ active in all five ternaries into cells by their complete signatures. In the first two cases every ternary is clean, meaning it has two private gaps. In the third case four are clean. Use $G_i$ for the gaps of $i$ and $T_x$ for a block of $T$ containing $x$. For a cell $F$ write $T_F$ likewise.

### The weak test still passes at each private binary gap

Use the notation of [Part D](#d-forcing-and-ternary-pairs). At support size nine or ten one has $m=6$. Every non-articulation vertex of the graph of all active left cliques on the minimum support must be the sole right contact for some column. Indeed deleting it otherwise leaves the remaining cliques connected and all these right sets met. This column cannot be binary by the active-clique bound of Part II. Distinct non-articulation vertices use distinct ternaries, each with both gaps on the support. There are only four such columns at size nine, since their gaps are disjoint. Thus the four-assignment argument of [Part D](#d-forcing-and-ternary-pairs) applies without change.

At size ten the same bound is five. The sum of the sizes of the graph blocks less two per block is therefore at most three. Each of five assigned ternaries has two active away cliques on a total of seven labels. They have sizes five and two or four and three, since each clique has size at most five by Part II. If a clique of size five occurs, it is the unique graph block of size above two, so every assigned ternary has the same five-clique. Otherwise every assigned ternary uses the same two graph blocks of sizes four and three. In either case some common clique is disjoint from all ten distinct gaps of the assigned columns, impossible. Larger supports were already excluded by $m\le6$ and at most five assigned ternaries when $m=6$.

At size eight the proof of [Part D](#d-forcing-and-ternary-pairs) that at least three ternaries are assigned with both their gaps on the support is unchanged. Thus two weak failures would have to use two supports of eight covering all sixteen non-root labels, yet they share the gaps of at least one ternary. This proves weak passage.

Consequently Part II's co-cell assignment rules hold. In particular a binary does not separate a cell containing its private label. Part III's private-cell proof also applies. Every cell containing such a label lies in that owner's gap set. The endpoints of any exceptional intermediate interval are two distinct binary gaps, so at least one is active in the ternary missing the conflict in its root. The numerical checks there now read $6+4+3<17$, $17-2-6-4>4$ and $17-6-4-4>0$. All ternary gap sets are disjoint. We also use the paired-owner lemma as in [Part E](#e-three-nonbinary-columns), which requires only these assignment facts and at most three gaps per binary. An owner of two private labels in one cell cannot separate another private pair. With three binaries this permits at most one such private pair.

### Crossing rules

Each clean ternary supplies mobility against all binary gaps by Parts C and D. That is, if its block on $F$ crosses both sides of a binary cut, each other block containing a gap of that binary consists entirely of its gaps. For a private binary gap this is true even with the nonclean ternary, by the five-omission bound.

For every pair of ternaries the active incidence graph, if connected, is a double star. This is the clean and one-nonprivate-gap result of [Part D](#d-forcing-and-ternary-pairs). In particular a block of degree two excludes connectedness. Two distinct links joining three blocks on one side require the remaining block on the other side to be exactly the pair of gaps on the first side.

#### A clean pair of binary gaps cannot transmit a forced assignment

Suppose a binary $i$ has two private gaps including $x$, and complete shared gap $z$ of multiplicity two. Suppose two labels $f,g$ on opposite sides of $i$ agree in each of two ternaries $T,U$, with $T$ clean. Suppose $T_x=\{x,z\}$ and $U_z$ differs from the block on $f,g$ and contains a label active in $i$. These hypotheses are impossible.

In a joint display a separating edge of $i$ is in both hulls on $f,g$. It therefore misses the path joining $x$ through $z$ to each active label of $U_z$. Thus $x$ can be merged into that side of $i$ in all five joint omissions. By the five-omission bound these are the only retaining omissions admitting the merger. Delete $T$ and impose the merger. The resulting seven columns are incompatible. A minimal incompatible column subset can lose only $U$, since omitting $i$ drops the constraint and every other omission is already covered.

Take a taxon-minimal incompatible restriction $K$ of this subset. The only possible losses are $z,f,g$, and, if $U_z$ contains just one label $a$ active in $i$, also $a$. Any other single deletion preserves the forcing in its original deletion display or deletes $x$ and the constraint. When $a$ occurs, $U_z=\{z,a\}$, because a further gap of $i$ in this block would be private and therefore pinned.

If $U$ is lost, at least three uncovered labels must survive. These are $x$ and the at least three private gaps of $T,U$ with only $a$ possibly lost. By the six-column singleton cover all three remaining ternaries must become binary. There are at least thirteen labels and at most eighteen gaps, giving a private gap, contrary to the all-binary eleven-label bound cited in [Part D](#d-forcing-and-ternary-pairs).

Otherwise $K$ has seven essential columns and four ternaries before taxon restriction. It has at least three block losses. Indeed $x$ and both private gaps of $T$ must acquire singleton states, except that if one of the latter gaps $a$ is lost, the block $U_z=\{z,a\}$ is also lost without providing a singleton to either surviving uncovered label. This leaves at most one ternary. With one remaining, write $d$ for the number of lost labels. Before restriction there are $19-2-1=16$ gaps. Normally each lost label removes at least one gap and $z$ removes two. If $a$ lacks a gap, then the loss of $U_z$ gives no new singleton when $z$ is also lost. If $a$ lacks a gap and $z$ is retained, deleting $a$ can give a further singleton at the already shared $z$. We handle that case separately below. In the ordinary cases the excess is at most $16-d+3-(17-d)=2$, reduced to at most one if all four labels are lost, since these include $z$. The seven-column bounds of Part C exclude one ternary here, and an all-binary restriction is excluded by the private gap and the eleven-label bound.

Suppose finally $a$ lacks a gap and $z$ survives. Then $z$ retains two binary gaps and acquires its third gap in $U$. The crude count gives excess at most three, hence at most two labels with more than one gap, as $z$ alone uses two units. There are at least fourteen labels. The one-ternary weak support bound of six and the bound of three private labels per cell from Part C apply independently of the excess. But at least $14-2-2=10$ labels are private binary gaps in at most three cells, a contradiction.

### No repeated cell with a private label in the third distribution

Call a binary unpaired if its two private labels have distinct complete signatures. Suppose such a binary $i$ separates a cell $F$, with private gaps $x,y$ and third gap $z$. The private labels of $i$ both lie outside $F$, since $i$ separates it. Exactly as in [Part E](#e-three-nonbinary-columns), choose a coordinate $T$ distinguishing the private gaps. Up to naming we have
$$ T_x=\{x,z\},\quad T_y=T_F.
$$ Indeed a block differing from $T_F$ and containing a private gap must be confined to the three gaps. At a coordinate $U$ where $y$ differs from $F$ the block $U_y$ contains both $x,y$. Otherwise it would be the pair $y,z$ with $x\in U_F$, giving four intersections with $T$.

We claim $x,z$ agree in every ternary in which both are active. If such a column $S$ separates them, $z$ cannot be in $S_F$, since then $S_x=\{x,y\}$ gives four intersections. Nor can $S_z=\{y,z\}$, by the same reasoning with $S_x=S_F$. Thus $S_z$ contains an active label of $i$. In particular $S$ is the sole nonclean ternary, by clean mobility. This makes $T$ clean and $z$ complete. The preceding forced assignment result applied to $T,S$ excludes this.

By copying, a binary $h$ separates $x,z$. The third block $T_*$ of $T$ contains both its private gaps $a,b$ and is wholly contained in $G_h$. Indeed neither gap can be in $T_x$, which crosses $h$, nor in $T_F$, which contains $y$ active in $h$. Thus $T_F$ has size at least ten. No binary can separate a pair in $T_*$, since $i$ already crosses $T_F$, $h$ is absent on $T_*$, and the remaining binary has private gaps in $T_F$. Therefore $a,b$ have different complete signatures.

If $z$ is active in $U$, we have $U_y=G_i$. As this block also crosses $h$, both private gaps of $h$ are confined together in a different $U$ block. This cannot be $U_F$, since $F$ contains neither $a$ nor $b$ and at least one member of $F$ is active in $h$. Thus the third $U$ block is confined to $G_h$. The two blocks $T_F,U_F$ lie on the same side in $h$, and by disjointness of the gaps cover all active labels other than $x,z$. This leaves at most one label on the opposite side.

Consequently $z$ is a gap of $U$, with $U_y=\{x,y\}$. Binary $h$ and the remaining binary share a complete gap $r$. In this case $U$ is constant on all complete members of $T_*$. Otherwise both $U_F$ and the third $U$ block meet $T_*$, and $U_F$ and $U_y$ give two links on $T$, with the third block having an active contact as well.

Choose a coordinate $V$ distinguishing $a,b$. This is neither $T$ nor $U$, so it is clean, and $x,z$ are together in $V$. As $V_x$ crosses $h$, clean mobility gives, after naming,
$$ V_a=\{a,r\},\qquad b\in V_x .
$$ The block $V_x$ contains $F$, since it has the private gap $x$ of $i$ together with $b$ active in $i$. If $r\in T_F$, the labels $a,b,r$ and a member of $F$ give four intersections. Hence $r\in T_*$.

There is now no separator of $a,r$. A binary cannot split $T_*$. Both $T,U$ keep them together. In any other ternary $R$, the block on $x,z$ crosses $h$. By clean mobility the only nonempty differences among $\{a,b,r\}$ from this block are pairs or the entire triple. A pair different from $\{a,r\}$ gives four intersections with $V$ using $x$. Thus $a,r$ agree there too. Copying $r$ beside $a$ gives the contradiction.

There is therefore no unpaired separator. By the paired-owner lemma there cannot be a private pair in a cell, as it would need such a separator. All binaries are now unpaired, so no cell has a separator. A private gap together with a companion would require a separator by the private-cell result and copying. Since at most one complete label is nonprivate, all seven complete labels have distinct signatures.

### Cells in the all-clean distributions

The following recovers the separator graph argument of [Part E](#e-three-nonbinary-columns) without requiring a bound on the number of ternaries. Use as vertices the cells of size at least two. A marked vertex contains a private label and hence lies entirely in its owner's gaps. By copying it has a separator.

Suppose $i$ separates a cell $F$. By clean mobility in every coordinate where a gap differs from $F$, the differing gaps constitute a single whole block, a pair or the triple. There are such differences since $F$ contains no private gap of $i$. Two different pairs of gaps cannot occur, by four intersections using $F$. Thus a smallest nonempty difference has a constant signature. Its whole cell $A$ lies in $G_i$, and it is the only vertex wholly in $G_i$. Draw $A\to F$. For a marked vertex only its owner can supply such an arrow, and a binary can separate only one cell.

If every vertex is marked, this graph has indegree at least one and outdegree at most one, so is a union of cycles. Every triple needs two distinct separators. This is immediate if it has two private labels, while a triple with one private label must be $x,z,w$ where $x$ is private and $z,w$ are shared with different binaries. The latter two binaries are both needed to separate $x$ from its two companions. Thus the cycles consist of pairs. A coordinate which changes on an arrow of a cycle takes distinct values throughout the cycle. Indeed its block at the source of the change lies in three gaps, too few to include any other vertex. Apply this also to the preceding arrows. A three-cycle would have three blocks of size at most three instead of fifteen active labels. Thus the cycles are transpositions.

In a transposition of pairs, some arrow $A\to F$ has third gap $v$ outside its target. Otherwise the two binary owners have at least two common gaps. Take two coordinates, one distinguishing $A$ from $v$ and one distinguishing $v$ from $F$. The blocks on $A$ are then $A$ and $A\cup\{v\}$ respectively, by the difference property. The blocks on $F$ are confined to its owner's gaps by the reverse arrow. The two remaining large blocks lie on the same side in that owner, since $A$ crosses it and the large blocks intersect. These large blocks cover every label outside $A$ and that owner's gaps, by disjointness of the ternary gaps and since $v$ is active outside $A$ in the first coordinate. This leaves only one label on the other side, impossible.

Thus in the first distribution all seven signatures are different. In the second distribution, the only possibility for any repetition requires the cell $\{z,w\}$ of the two shared labels, with binary gap sets
$$ G_i=\{x,z,w\},\qquad G_j=\{a,b,z\},\qquad G_l=\{c,d,w\}.
$$ This cell itself has no separator. A further repeated cell would have to be one private pair, say $a,b$, separated only by $i$, since the binary $l$ has no vertex in its gaps. Then there are ternary blocks exactly $\{z,w\}$ and $\{z,w,x\}$ by the same difference argument.

### A seven-column bound for three ternaries and only private gaps

Let $K$ have seven essential columns of at most five states, three ternaries and four binaries. Assume every binary has a gap, every label is a gap exactly once, all six-column subfamilies display and every proper taxon restriction displays. If $K$ fails, then it has at most fourteen labels.

Suppose it has at least fifteen. At a private binary gap use the weak test as before. A minimum support has size at most eight. Suppose it has size eight. If $m=5$, the distinguished owner is unassigned by the active-clique bound, so there are exactly four cut labels and four assigned noncut labels. The five selected left sizes sum to at most $8+4=12$ by the maximal-cut case of Part II. Each is at least two and an assigned binary has size at least four. Thus at least three assignments are ternary. These exhaust the three ternaries and the one assigned binary uses all three gaps on the support. Each assigned ternary needs both gaps there as well. With no gap, the two-clique bound gives $m\le4$. With one gap, starting from its two active away cliques would require both in a conflict of size five, impossible since the four assignments need four distinct columns other than the owner. This gives nine gap incidences on eight labels, contrary to privacy.

Thus $m=6$ with three assigned ternaries having all their gaps on the support. The active left graph has at most three non-articulation vertices by the argument above. Thus one triangle and otherwise edges are the most its graph blocks allow. Each assigned ternary uses two cliques on a total of five labels, so all use the same triangle. This triangle avoids all six distinct gaps, impossible on eight labels.

Two simultaneous weak failures would therefore require fifteen labels and disjoint supports of seven. By the size-seven argument of [Part C](#c-seven-column-bounds), each must assign at least two ternaries. Indeed in its last count three assigned binaries would require nine gap incidences on seven labels. An assigned ternary needs at least one gap on the support when $m=5$ and both at $m=6$. At $m=4$ there are four assigned labels and at least one assigned binary. If a ternary has no gap on that support, its two active cliques have total size six. In this case a separate observation suffices for our purpose. For a root with a companion in its cell, any size-seven support assigning two ternaries must miss the companion, which lies in both weak right sets. Thus both failures are impossible at all such roots, which are the only ones needed below.

At a root with a companion the co-cell conclusions in [Part C](#c-seven-column-bounds) now hold. A failing weak assignment uses at most five requirements since the support contains the companion, allowing only one assigned ternary. Consequently the passing assignment is admitted by at least two omissions. Omitting any separator forces the failing assignment. The projection of §§18–20 used in that part bounds the number of private labels of one cell by two, since a triple would require two components confined to the gaps of one binary, impossible with private gaps only. The proof uses only the non-root cliques of the ternaries and works for three of them also.

We explain why the private-cell argument there still applies. For two complete labels of distinct private owners in one cell, either there is a separator to omit, or merge the two labels into one marker, keeping the value of the active one at each gap column. A display of this marker table is equivalent to allowing the passing assignment at the first label by expanding them as a cherry. If no single deletion of another label or of a column other than the first owner still denies that assignment, the marker table has all single-deletion displays. Here removing the marker itself or the first owner is immediate from restricting the original table. The marker needs a gap by the singleton cover, so at least one ternary must lose a block. A binary cannot lose a block since it would become redundant. If exactly one ternary loses a block the new excess is zero and the table has at least fourteen labels, contrary to [Part C](#c-seven-column-bounds). If two lose a block the excess is one, excluded in Part C. The all-binary case there also applies.

Thus there is a displayable deletion still denying the passing assignment. The two-principal path proof of [Part C](#c-seven-column-bounds) applies directly to this deletion. There are at least fourteen labels remaining, the two principal gap sets use at most six, all endpoint labels are active in all remaining ternaries, and distinct ternaries have disjoint gaps. This excludes two private owners in one cell.

There are at least nine complete labels in at most seven cells. Each repeated cell is a private pair, and it needs a binary separator. A binary owns at most one pair. Thus at least two of the four binaries are paired. If some binary is unpaired there are at most ten complete labels, since the number of pairs is at most three. Hence there are at least five ternary gaps and each ternary has a gap.

#### A possible pin in the seven-column family

We do not have the five-admission bound for this family. Let an unpaired binary $i$ separate a pair $p,q$. Suppose $a$ is a gap of $i$ in a block $T_a$ different from $T_p=T_q$, and $b\in T_a$ is active in $i$. Then $b$ is the **only** active label of $i$ in $T_a$. It is a gap of another ternary $U$, and $a,b$ agree in every column except $i,U$.

Indeed the merger of $a$ into the side of $b$ is forced in joint displays of $i,T$ by the path between $p,q$. It is also admitted on omission of $T$. Otherwise this six-column failure has all columns essential, and its taxon-minimal restriction loses at most $b,p,q$, since the forcing uses only these and $a$. It has at least twelve labels. Both $a$ and every gap of $T$ survive and need new singleton states. With at most two remaining ternaries this would leave an all-binary family, impossible by the eleven-label bound. There is a private gap since there are at most eighteen gap incidences.

With this merger all six-column subfamilies display. The graph of states avoiding $a$ on the remaining labels is therefore disconnected by component growth as in Part II. Let $P$ be the component containing $p,q$. It contains the whole block on the other side of $i$ from $b$. If $P\cup\{a,b\}$ were a proper restriction, its ordinary display would admit the merger by the same forcing. Use it on $P\cup\{a\}$. On each remaining component with $a$ use the ordinary display of that proper restriction, since there are no labels on the opposite side of $i$. Gluing at $a$ gives a display of the modified table, impossible. Thus the only other component is the singleton $b$.

This applies to every active $b$ in $T_a$, proving uniqueness. Any other block containing $b$ must contain $a$, by isolation. If $b$ were complete they would share a cell despite having different binary owners. Consequently $b$ has its gap in a ternary $U$, and the claim follows.

If there are seven cells then $T_a$ cannot have only one complete label $a$. Otherwise $T_a=\{a,b\}$. Contract $a,b$ to a single marker with their common values and the active value wherever only one is active. The resulting incompatible table displays on every column deletion, using the merger above or simply deleting $b$ when $i$ is absent. Its display would expand by a cherry. It also displays on every taxon deletion. For deletions other than the marker or $p,q$, use the same merger and then keep $a$ and delete $b$ so as to retain the prescribed value of $U$. For marker deletion use the original proper restriction.

For deletion of $p$ or $q$, the incidence graph on $T,U$ remains saturated, because seven cells attain the partition bound and the two labels share a cell. The block $T_a$ then has just its contact with $U_a$, so $b$ must be assigned to $U_a$ by incidence acyclicity. This time keep $b$ and delete $a$. Thus the marker family is minimal with at least fourteen labels. Exactly $T$ loses a block, since all seven columns are essential and no other column has just the pair as a block. Indeed a second such ternary block would also project to a leaf at their common signature, incompatible with saturation of those two coordinates. With exactly one block loss the excess is zero, contradicting [Part C](#c-seven-column-bounds).

#### A cycle exists

If there are seven cells no unpaired separator is possible. Indeed for an unpaired separator $i$ of $F$, every block differing from $F$ and containing an $i$ gap must contain at least two $i$ gaps by the preceding argument. This includes a confined block by its size. Thus the differences in $G_i$ from $F$ are once again pairs or the triple, and there cannot be two different pairs by four intersections. Some pair of gaps of $i$ then has identical signatures, a contradiction.

In general draw an arrow from a binary to the owner of a private pair it separates. Each arrow out of a paired binary has the same confinement property as before in every coordinate distinguishing its own pair from its target. This follows from the two admissions at the private pair and the failing assignment forced on omitting its separator, retaining the distinguishing coordinate. There can be no path $i\to j\to l\to m$ of four distinct binaries. In a coordinate $T$ distinguishing the pairs of $l,m$, the block on the pair of $l$ is confined to $G_l$. The pair of $j$ cannot lie there, so its different block is likewise confined to $G_j$. The third block has size at least seven. It contains all gaps of $i$. This excludes the first arrow by the confinement rule if $i$ is paired, and otherwise by the preceding pin argument, since each binary has a gap and this block has more than one label active in $i$.

If there are fewer than seven cells, at least three binaries are paired. In the absence of a cycle the sole possible unpaired source would have to start a path through all three paired binaries. Indeed every paired binary has an incoming arrow and every binary has outdegree at most one. This is the excluded path. At seven cells every paired binary has a paired predecessor, already giving a cycle.

#### Transpositions in the seven-column family

As in the all-clean argument, a cycle must be a transposition. Let the pairs be $A=\{x,y\}$ of $i$, $B=\{a,b\}$ of $j$. Any distinguishing ternary $T$ has $A\subseteq T_x\subseteq G_i$ and $B\subseteq T_a\subseteq G_j$, with remaining block $D$ of size at least seven. No other binary separates either pair, by the large-block argument just used. Such a binary is constant on their union. Otherwise its block on $A$ would lie inside $G_i$, by the crossing of its $B$ block by $i$ and both assignments at $x$ retaining that binary. Likewise its block on $B$ would lie within $G_j$, impossible.

Suppose $T_x=A\cup\{v\}$ with the third gap $v$ of $i$. There is a ternary $U$ distinguishing $x,v$, since the cell contains only the pair. If it distinguishes $A,B$ too then $U_x=A$. The large blocks of $T,U$ overlap and cover every label outside $A\cup G_j$, using disjointness of gaps and the fact that $v$ is active in $U$ outside its two small blocks. Both large blocks lie on one side of $j$ since $A$ crosses that cut, leaving one label on the other side. Thus $U$ groups $A,B$. The same argument shows that any other distinguishing ternary has $A\cup\{v\}$ as a block.

In every display retaining $i,T,U$, the $i$ cut crosses the blocks on $B$. It misses both $T_x$ and $U_v$, which meet at $v$. All other labels of $U_v$ are active in $i$. Thus $x$ goes to a fixed side of $i$, necessarily the weakly failing assignment $\alpha$ by the omission of $j$. Write $\beta$ for the passing one. If the last ternary $V$ distinguishes the pairs, the same forcing holds retaining $i,V,U$. One of the at least two omissions admitting $\beta$ retains $U$ and at least one distinguishing ternary, impossible.

Otherwise both remaining binaries $h,k$ and $V$ group the four labels. A minimum weak conflict for $\alpha$ has at most five requirements. Omitting any unused column forces $\beta$, so the conflict has to use all of $i,j,h,k,V$. Its support has size six, since five requirements need at least six labels and a support of seven misses the companion $y$. There are at least two assigned noncut labels. Column $i$ cannot receive one, and $h,k,V$ can receive at most one between them since all their right sets contain $y$. Thus $j$ must be assigned. The active-clique bound $5=m\le2+g_j$ puts all three of its gaps there, including $a,b$. But now the right sets of $h,k,V$ each contain $y,a,b$ there, making a second assignment impossible.

This proves $T_x=A$ and symmetrically $T_a=B$. Any third binary gaps of these owners are in $D$.

The small sides of $i,j$ have the form $\{a\}\cup L,\{x\}\cup M$ respectively for nonempty subsets $L,M$ of the gaps of $T$, after naming the pair members. Indeed $D$ is on the large side in both. Thus $T$ is the unique distinguishing ternary, since any other one has disjoint gaps. The argument at the end of [Part C](#c-seven-column-bounds) gives $L=M$. Otherwise the large-large intersection and the distinct nonempty subsets give at least three occupied corners. The missing corner can be filled by one of the two assignments at $x,y$ in $i$, since they occupy different $j$ sides. Both assignments of the needed label occur retaining $j$, one in a column omission and the other deleting its companion, without losing any original corner.

Take a display omitting $j$ and subdivide the cut of $i$, moving the four leaves onto the subdivision in the order $a,b,x,y$ from the small side. All other columns except $T,i,j$ already group them, and that block's hull used the cut edge. In $T$ the two paths are disjoint and avoid $D$. The two cuts between $a,b$ and between $x,y$ work for $i,j$ since $L=M$. This contradiction proves the seven-column bound.

### Three binary intersections cannot force a shared assignment

Back in the five-ternary eight-column minimum, suppose two binaries $j,l$ have three occupied active intersections. Any gap $z$ of $j$ in the degree-one block of $l$ is pinned to one side of $j$ by acyclicity. Private gaps are excluded by the five-omission bound. Suppose $z$ instead is a shared gap of $j$, active in $l$. Delete $l$ and make that merger in $j$. The seven columns are incompatible by the six-admission bound for arbitrary gaps of Part II. Every six display by the joint omissions or by omitting the modified column.

In a taxon-minimal incompatible restriction only labels which are sole witnesses of one of the three intersections can be lost. Indeed the same forcing works on deleting any other label, or the merger disappears on deleting $z$. Since at least eleven labels are active in both binaries, at most two labels can be lost. Before restriction there are $19-3-1=15$ gaps. Every lost label has a gap there, as it was active in both columns. If $E$ ternaries remain, the excess is thus at most $3-E$. This leaves only $E=3$ and excess zero by Parts C and D.

All binaries here have gaps. The two remaining original binaries have at least one, since the two remaining gaps of $j$ are protected, and the third binary can lose at most two of its original three gaps. Also $l$ originally had two private gaps, which survive uncovered by deletion of $l$. In fact a shared binary gap active in a different binary requires that this different binary have two private gaps in the listed distributions. Each of the two ternaries becoming binary must therefore create a new gap. This is the seven-column impossibility just proved.

### The shared pair in the all-clean case

We exclude the remaining possible repeated cell $\{z,w\}$, with $G_i=\{x,z,w\}$, $G_j=\{a,b,z\}$, $G_l=\{c,d,w\}$ as above. The argument also allows the possible additional private pair.

Use $0$ for the side of $j$ containing $w$ and the side of $l$ containing $z$, and $1$ for the opposite sides. Put $L=\{a,b,c,d\}$. Write $\Omega$ for the eleven labels active in both $j,l$. Every ternary has a root block containing $z,w$. Each of its two other blocks, called away blocks, is monochromatic on its active labels of $j$, and likewise of $l$. Indeed a crossing would contradict clean mobility since the root contains an active label and a gap in each of these binaries.

#### Displays without the pair

Say a deletion of a column or of a label outside $z,w$ denies the pair if its displays do not allow a cherry on $z,w$. By the full-split bound at least two different column deletions deny the pair. Neither $j$ nor $l$ does, by replacing the label with fewer active constraints beside the other. In any denying display the chosen cuts of both $j,l$ must be on the path $z$ to $w$. Indeed otherwise one could move one of these labels next to the other, preserving the cuts. All ternary root hulls contain that path, and both labels are gaps in $i$. For the same reason the cut of $l$ must be strictly earlier than the cut of $j$. If the desired sides overlap on the path, replace $z,w$ by a cherry there. The same operation works if the cuts are the same edge, by subdividing it. Even after a label deletion, a block shrunk to a singleton can still be isolated by its pendant cut.

The three regions in order are thus $10,11,01$ in the coordinates $j,l$. The original $\Omega$ has no $00$ label since some column deletion denies the pair and retains $j,l$. Also it cannot have all three other corners. In that case the $l$ side containing $z$ has degree one, contrary to the preceding prohibition of a shared assignment. Hence at least one region is empty of labels of $\Omega$.

Consider the graph $G$ on $\Omega\cup L$ obtained by making $\Omega$ a clique and putting a clique on every away block of every ternary. In each deletion use the cliques of the remaining ternaries, with the deleted label removed when applicable. Every away clique is confined to one region in a denying display since its hull misses the path. In particular every label of $L$ in an empty region is disconnected from the surviving $\Omega$ in this graph. This remains true with the artificial $\Omega$ clique, since a path from that label to its first actual label would already have to stay in the empty region.

The original graph $G$ is connected. Otherwise a component $C\subseteq L$ has at least two labels, since none of them is in the cell of $z,w$ and all original away blocks are nonsingleton. Take a joint ternary display restricted to $C$ and the root $z$. In a binary refinement rooted at $z$, a cherry of two members of $C$ has the same complete signature. Indeed any away block on them stays nonsingleton by closure of $C$, and a separating root block would still contain $z$. Such a cherry would give a private pair. But the only possible such pair has a ternary block in common with $x$ disjoint from $z,w$, as shown at the end of the all-clean separator argument. This is an edge out to $\Omega$, impossible.

There are two relevant ways a deletion can deny the pair.

* If an outer region lacks an actual label, assume it is $10$ by symmetry. The $0$ side of $l$ consists of $z$ and a nonempty subset $A$ of $\{a,b\}$. Every surviving member of $A$ is disconnected from $\Omega$ after a denying deletion. At least one survives since otherwise $z$ could be restored next to $w$.
* Otherwise the missing region is the middle one. In every denying deletion there must be a middle label active in $j$ and a middle label active in $l$. For example, without an active $j$ label there one could put the cherry just at the $l$ cut, keeping all $j$ labels on their prescribed sides with the $j$ cut moved to that edge. The symmetric move works if there is no active $l$ label. Thus at least two distinct private labels, one from each of $\{a,b\},\{c,d\}$, are disconnected from $\Omega$ after a denying deletion.

In particular omitting $i$ cannot deny the pair, as it keeps all graph edges. So there are at least two different denying ternary omissions.

#### Few taxon deletions can deny the pair

Regard the clique $\Omega$ as the top of the graph. For a vertex $v$, say a private label below it is one disconnected from the surviving $\Omega$ on deleting $v$. These are vertices of $L-\{v\}$. This is the usual cut-vertex order, equivalently obtained by adjoining a common source adjacent to every vertex of $\Omega$. For each vertex, all others separating it from the source are linearly ordered along any simple path from the source. The sets below incomparable vertices are disjoint.

We need one restriction. Two different private vertices $A,B$ with $B$ below $A$ cannot have the other two private vertices $C,D$ both below $B$. To see this, there is a ternary $R$ whose block is $\{A,B\}$, as the edge from $A$ toward $B$ must go directly to $B$ and cannot use any further label of its clique. Every away block meeting $C,D$ is contained in $\{B,C,D\}$. Also $C,D$ have different signatures. If they were the exceptional private pair, their block with $x$ would give a path to $\Omega$ avoiding $B$. Thus up to exchanging them some ternary $S$ has block $\{B,C\}$. Its root contains $D$.

No ternary can have the pair $\{C,D\}$ as a block. For such a ternary its block on $B$ cannot be the root by four intersections with $S$. It must then be $\{A,B\}$. If $A$ is in the root of $S$ we have four intersections again. Otherwise the two pair blocks give two links on $S$, while the remaining block has the contact $z$, impossible. In particular $R$ has $C,D$ in its root. Four intersections now exclude $A$ from the root of $S$. The block $\{A,B\}$ and the root of $R$ link all three values of $S$, so the remaining $R$ block is $G_S$. For $D$ to be connected some column must have $\{B,C,D\}$ as a block, since the pair $\{B,D\}$ would give four intersections with $S$ using $z$. Repeating the argument with this column instead of $S$ gives a second distinct gap set equal to the remaining block of $R$. This proves the restriction.

Let $D$ now denote the set of all pair-denying taxon deletions outside $z,w$.

In the middle case, $|D|\le2$. Each vertex in $D$ has at least two private vertices below it. At most one such vertex can itself be private, by the preceding restriction and the count of four private vertices. Two such vertices in $\Omega$ have disjoint pairs below them, leaving no room for a private vertex with two below.

In the outer case all members of $D$ lie on the chain above one fixed $a_0\in A$. Choose $a_0$ with no other member of $A$ below it. It cannot be deleted in a denial since a surviving member would have to be below it. Thus $|D|\le3$, by the same restriction on two private vertices with a further pair below, and at most one member of $D$ belongs to $\Omega$.

#### What the marker must lose

Collapse $z,w$ to a marker $m$ using the active value whenever just one is active. The resulting table $J$ has sixteen labels. Count the original gaps after identifying the pair, with $m$ counted once as a gap of $i$. Thus every label has one initial gap. If a ternary root block was just $\{z,w\}$, count its shrinkage at $m$ as a block loss and an additional gap. This loss cannot help cover an uncovered label. A display is equivalent to a cherry in the original table, also after any deletion under discussion. In particular $J$ is incompatible. For any ternary omission denying the pair, take a column-minimal incompatible subfamily of $J$ after that omission. It misses $q\ge1$ ternaries and no binaries. Then take a taxon-minimal incompatible restriction $K$. The marker survives since removing it gives an ordinary proper restriction. All losses belong to $D$, so at least thirteen labels survive.

There is a singleton cover even if the number of columns here is small. Indeed at a label active everywhere, the cliques of states avoiding it must form a connected graph, or the component displays glue at the label. Every root block has another label, giving a weak conflict on the other labels. The minimum-support bound of Part II still gives $m'\le6$ requirements and at most $2m'-1\le11$ labels since there are only binaries and ternaries. This bound needs no distinguished gap column, just the two noncut assignments and at most three gaps for a binary, two for a ternary. The conflict persists with the root on at most twelve labels, contradicting minimality.

Let $s$ be the number of lost labels which were gaps of the $q$ missing ternaries. These are all in $\Omega$, so $s\le2$. At least $2q-s$ uncovered survivors must acquire singleton states, at the cost of that many ternary blocks. Thus at most $5-3q+s$ ternaries remain in $K$. This excludes $q\ge3$. If $q=2$, at most one ternary remains. With one, $s=2$ and the excess is zero, since both block losses were needed to cover the deficit. This violates the six-column one-ternary bound at thirteen labels in Part C. With none, at least thirteen labels and at most eighteen gaps give a private gap, and the all-binary bound applies. Consequently $q=1$.

For every denying ternary omission $T$, we therefore have a seven-column minimal obstruction. If none of the lost labels belongs to $G_T$, at most two ternaries remain and the excess is at most two minus the number remaining. By Part C, at least three labels must have been lost, hence exactly three, and both block losses must give singletons at the two uncovered gaps of $T$. Indeed at thirteen labels zero or one remaining ternary is still excluded. Thus no other block can disappear in that case.

#### Excluding two lost exterior labels

First suppose $|D|\le2$. Every denying ternary must then have a gap in $D$. There must be exactly two such omissions, since their gaps are disjoint, and $D$ consists of two vertices $r,s$ of $\Omega$, with one gap in each omitted ternary. This is the middle case. Two private vertices are below $r$ and the other two below $s$, in each case one from each binary.

Consider the pair below $r$. Every away block touching it is contained in that pair together with $r$. Since $r$ is in $10$ or $01$ while both private vertices are in the middle after deletion of $r$, just one of these two vertices can share an away block with $r$. Indeed each away block is monochromatic where active in $j,l$. Hence both a block consisting of the private pair and a block consisting of $r$ and the eligible member must occur, by connectivity. Call their respective columns $A_r,B_r$, choosing one occurrence of each. Define $A_s,B_s$ likewise.

The two chosen private pairs cannot come from the same column. Such a column would have at least one of $r,s$ active, say $r$, since their gap columns differ. It would have $r$ in its root, while $B_r$ has the other member of the pair in its root. This gives four intersections using $z$. Thus $A_r\ne A_s$. On omitting the gap column of $r$, the link from $r$ to its eligible member in $B_r$ remains. To disconnect at least two private vertices the omitted column must therefore be $B_s$. Otherwise only the two private pair blocks could be lost and they have different columns. Likewise $B_r$ is the gap column of $s$.

If $r$ is active in $A_r$, it cannot be in its root, by the same four-intersection argument. The root and private pair of $A_r$ touch the root of $B_r$, while the private pair and the other away block touch the block of $r$ in $B_r$. These are two links on $A_r$, so the remaining $B_r$ block must be $G_{A_r}$. In particular $B_r\ne A_s$, making $s$ active in $A_s$ too. Hence the corresponding block of $B_s$ is $G_{A_s}$. In this case $B_r,B_s$ are saturated. Each of their two away blocks has an active contact with the other's root, and the roots meet at $z$. To check the contacts, the two gap-pair blocks are disjoint and their labels are active in both columns, while the two blocks containing $r,s$ each have their private binary member active in the other's root. But $r$ is a private gap of $B_s$ in a degree-one $B_r$ block, impossible.

The remaining case has $A_r=B_s$ and $A_s=B_r$. On the four private labels and $z$ these two columns already have five signatures. Each private pair is split by the other column, with one member in its root and the other in the block on its exterior label. This gives a connected incidence graph with degree two, excluded.

#### Excluding three lost labels

We are left with the outer case and a chain $r,B,C,a_0$ in that order from the exterior, with $D=\{r,B,C\}$, $r\in\Omega$, and $B,C$ private. At least one of the pairs $\{r,B\}$ and $\{B,C\}$ occurs as an entire ternary block. Indeed the two segments from $r$ to $B$ and from $B$ to $C$ must be connected by away cliques. Only one spare private vertex is available. A segment not given by an exact pair needs this vertex either on the path or as a third member of a clique, since reaching past the next cut vertex would bypass it. The spare vertex cannot serve both segments without connecting $r$ to $C$ around $B$.

Choose a denying ternary $T$ having no gap at $r$. There is one, since at least two ternaries deny the pair. All three labels $r,B,C$ must be lost, and no other block loss is possible beyond the two new singleton states at $G_T=\{u,v\}$. In particular the exact pair just found has to belong to $T$, since it would otherwise disappear entirely. This also proves that only one such denying $T$ is possible. Thus another denying ternary $T'$ has gaps $r,u'$.

The two new singleton states at $u,v$ come from exact pairs $\{r,u\},\{r,v\}$ in distinct ternaries $R,S$. Indeed their blocks avoid the surviving marker and cannot contain $B,C$, as an edge from either of those vertices to $\Omega-\{r\}$ would bypass $r$. Applying the same reasoning to $T'$, at least the gap $u'$ must survive and acquire a singleton, so there is an exact pair $\{r,u'\}$ as well.

Here is the last incidence observation. For two blocks $\{r,u\},\{r,v\}$ in different ternaries, with all three labels active in both and outside both roots at $r$ in the sense that $r$ is in neither root, the contacts at $r,u,v$ and at the two roots give four distinct signatures, unless the latter duplicates one already counted. The latter duplication is impossible as each of the first three involves a pair block. No fifth signature is possible, since the pair blocks have degree two. Hence every other jointly active label lies in both roots. In particular three exact pairs at $r$ with all their labels active in all three columns are impossible. Applying the observation to each pair of columns puts the other two endpoints in each column's root and gives four intersections.

Thus the column with block $\{r,u'\}$ must be $T$, since the only other potential missing contacts are in $T'$, which misses $r$ itself. Now $r$ must also belong to an away block connecting it to the private vertices below it. Choose the first edge of a simple path from $r$ down to $B$. Its clique in some $W$ contains $r$ and a private vertex and no other exterior label. This column is distinct from $T,T',R,S$. Every private vertex lies in both roots of $R,S$ by the incidence observation. Hence $u$ cannot be in the root of $W$, by four intersections with $R$ using $r,u,z$ and the private vertex. Likewise $v$ cannot be in the root of $W$. Thus $u,v$ belong to the other away block of $W$. But now $R,W$ have five contacts, at $r,u,z$, the private vertex and $v$, with the block $\{r,u\}$ of degree two. This last contradiction excludes the shared pair.

**Conclusion.** All seven complete labels have different ternary signatures in every five-ternary profile under consideration.

### Connectivity of the graph of unsaturated ternary pairs

Form the graph $\Gamma$ on the five ternaries. A pair is an edge if the bipartite incidence graph of their nonsingleton blocks on labels active in both is disconnected. We call these pairs unsaturated. We show $\Gamma$ is connected.

#### Centers and exteriors

For a saturated pair $T,U$ let $C_T^U$ be the degree-three block of $T$, and $E_T^U$ its complement including the gaps of $T$. Both gaps of $U$ belong to $C_T^U$. For a private gap this follows by the five-omission bound and the double-star result. For a nonprivate gap $s$ of $U$, the partner $T$ is clean. If $s$ lies in a leaf block of $T$, it is pinned in $U$ to $C_U^T$. This forcing survives deletion of any label except possibly two active in $T$, or becomes vacuous on deleting $s$. Indeed one needs the leaf's active contact with $C_U^T$ and one witness of the center-center contact. Both leaf blocks of $U$ are entirely in $C_T^U$, since both gaps of $T$ are in $C_U^T$. Each therefore still supplies a contact on any one deletion. This gives all witnesses needed to prevent the specified $T$ leaf from reaching either other $U$ block by acyclicity. Such forcing by a clean ternary is excluded by the uniform mobility condition of Part D.

In particular $E_T^U,E_U^T$ are disjoint. Conversely, if the complements of two chosen blocks of two ternaries are disjoint and the chosen blocks meet, the pair is saturated with those centers. Indeed each of the other two blocks in either column is wholly inside the opposite chosen block.

Suppose $U,V$ are saturated partners of $T$ choosing different centers in $T$. Then their exteriors toward $T$ lie in disjoint blocks of $T$, and their centers meet on the third $T$ block. Thus $U,V$ are saturated, and
$$ C_U^V=C_U^T,\qquad C_V^U=C_V^T .
$$ Consequently a whole connected component of $\Gamma$ outside the component of $T$ selects just one center in $T$.

#### A peripheral component

If $\Gamma$ is disconnected, fix a root vertex $R$ which is the nonclean ternary if there is one. For a component $\mathcal A$ other than its component, put
$$ L_{\mathcal A}=\bigcup_{T\in\mathcal A} E_T^R.
$$ Choose $\mathcal A$ minimizing the size of this union. Every ternary outside $\mathcal A$ chooses the same center as $R$ in each $T\in\mathcal A$. Otherwise some other component $\mathcal B$ chooses a different center in $T$. For every $U\in\mathcal B$, the preceding observation gives $E_U^R=E_U^T$ contained in that different center, so $L_{\mathcal B}$ lies inside a single block in $E_T^R$, a strict reduction.

Write $L=L_{\mathcal A}$. Every outside ternary $U$ is constant on $L$ since each $E_T^R=E_T^U$ lies in $C_U^T$, which is constant as a choice along the connected component $\mathcal A$. Each member of $\mathcal A$ is constant on the complement of $L$. In particular all gaps of ternaries outside $\mathcal A$ are outside $L$.

No binary $i$ can split both $L$ and its complement. Suppose it did. Then $C_T^R$ crosses the cut for every $T\in\mathcal A$, and all those columns are clean. Every nonempty intersection of $G_i$ with $E_T^R$ is therefore a pair or triple constituting a whole block by mobility. Two different pairs cannot occur, by four intersections using any label outside $L$. A smallest nonempty such set would give equal signatures in $\mathcal A$, and hence everywhere. Its labels are complete, since no gap of a clean member of $\mathcal A$ is binary and any shared ternary gap is outside $L$. This contradicts distinctness. So $G_i$ misses $L$.

In particular both leaf blocks of each $T\in\mathcal A$ are active in $i$ and each occupies just one side. They occupy the same side by the prohibition of two binary links on a clean ternary in [Part D](#d-forcing-and-ternary-pairs). The other side contacts only the center of $T$. Neither of the two gaps of $T$ can be there by the private merger bound, since the incidence graph is connected. Thus $i$ is constant on $E_T^R$. These regions intersect for adjacent vertices of $\mathcal A$, as their centers meet on the complement of $L$ and disjoint regions would imply saturation. It follows that $i$ is constant on $L$, a contradiction.

Every column is therefore constant on at least one side, ignoring its gaps. As markers take a private gap of a ternary in $\mathcal A$ and a private gap of $R$, one on each side. Display each side with the opposite marker by taxon minimality. In a column constant on one side the marker chosen from that side is active there. This holds for binaries by privacy and for ternaries by the center properties, choosing their prescribed constant side. Thus it carries the constant value when marking that side in the opposite display. On the constant side itself set the incoming marker to the constant value if it spans and otherwise to a singleton, harmless since only one block is present there. Gluing gives the full display. This proves connectivity.

### Equality of dimensions on the full label set

Use all five states of each ternary, including its two gaps. All seventeen full signatures are distinct, since the seven complete signatures are distinct and each gap label has a singleton state. For a ternary $T$ let $V_T$ be the four-dimensional space of real functions of its states modulo constants. The map
$$ \bigoplus_T V_T\ \longrightarrow\ \mathbb R^{17}/\mathbf 1
$$ adding these functions on the labels is onto. Indeed extend the five state hulls of each column to a connected partition of a joint display. The indicators of the sides of the cut edges span all functions of the full signatures modulo constants. One can see this by contracting the parts after all cuts, extending functions to empty vertices, rooting the resulting tree and using edge differences. Each such indicator depends on just one column since its states cannot straddle a cut edge bearing its name. Thus the kernel has dimension four.

For a pair $T,U$, the number of independent relations supported on this pair is the number of components of the full incidence graph minus one. Indeed common functions are exactly those constant on each component. Adding the two singleton states of each column to the active incidence graph merely attaches leaves, since the gap sets are disjoint. Even an isolated block in the active graph therefore contributes a component in the full graph. Each nonzero pair relation is nonzero in both coordinates.

Choose a spanning tree of $\Gamma$. Taking one nonzero relation per edge gives four independent relations by stripping leaves. They exhaust the kernel. In particular the relations along any one edge have dimension one, since that edge can be included in such a spanning tree. The following properties result.

* Every unsaturated pair has exactly four active intersections and two components. Its components induce a binary split of the **full** label set, consisting of whole states of each column. These sides need not be cuts of the display.
* Every simple cycle is a clique with a common full split. Indeed take all but one edge of a cycle in the spanning tree. Its remaining relation must be a linear combination of the relations along the intervening path, since branches can be stripped away. All path coefficients are nonzero, so at each interior vertex the two incident indicators agree up to scaling modulo constants and define the same split. This gives the common relation on every pair of cycle vertices.
* Consequently $\Gamma$ is a block graph. Each maximal clique of size at least two has one split, and different such cliques have different splits. For any connected subfamily of $s$ vertices, choose a spanning tree extending a tree on that subfamily. The relation space on those vertices has dimension exactly $s-1$. Applying the same surjectivity argument, the number of signatures is $4s-(s-1)+1=3s+2$. After removing the $2s$ singleton labels there are exactly $s+2$ active signatures.

### A restriction on every potential edge cut

For a bipartition $S=A\mid B$ suppose each ternary has at most one block crossing $S$. This includes every cut in a joint ternary display and in particular every completion of a binary cut obtained from such a display. Let $m$ be the number of ternaries with no crossing block. Give each maximal clique $C$ of $\Gamma$ weight $|C|-1$. Write $r$ for the total weight of clique splits incompatible with $S$, meaning all four corners are occupied. Write $z$ for the weight of the clique with split $S$, or zero if there is none. Then
$$ m+r\le 1+z .
$$ Indeed choose a spanning tree of $\Gamma$, which uses $|C|-1$ edges in each clique. On $A$ the rank surplus
$$ \sum_T (\#\{\text{states of }T\text{ meeting }A\}-1)
       -(|A|-1)
$$ is at least the number of tree edges whose splits are nonconstant on $A$. Surjectivity persists on restriction, and those pair relations are independent by stripping leaves of the corresponding subforest, since each of the two coordinates remains nonconstant. Repeat on $B$. The two surpluses sum to $5-m$, as a ternary contributes four dimensions in the sum of the two domains when it has a crossing block and three otherwise. The two edge counts sum to $4+r-z$. This proves the claim.

If $S$ is incompatible with any clique split and equal to none, every ternary has a crossing block, and exactly one clique of size two has split incompatible with $S$. If $S$ is not a clique split, at most one ternary has no crossing block.

### Four units of clique weight require four binaries

Fix a maximal clique $C$ of $\Gamma$, of size at least two, and write $\sigma=D\mid F$ for its full split. Every ternary in $C$ has every state wholly in one side. For each ternary $V$ outside $C$, choose $U\in C$ with $U,V$ saturated, possible by maximality. Then
$$ E_V^U\subseteq C_U^V .
$$ In particular the whole exterior of $V$, including its two gaps, belongs to one side of $\sigma$, since $C_U^V$ is a block of $U$. On the other side $V$ is constant without gaps.

#### Markers on both sides

Each side has at least two labels, since its being a singleton would require a shared singleton of two ternaries. In fact each side contains at least two ternary gap labels. Suppose $D$ contains at most one. Every ternary outside $C$ is then constant on $D$ by the exterior property. Any ternary gap on $D$ must belong to a member of $C$. If $D$ has just that gap and one complete label, the gap owner's block on the complete label has no second member, impossible.

Thus $D$ contains at least two complete labels. Restrict a joint ternary display to $D$ and refine to a binary tree. There is a cherry of complete labels, rooting at the unique gap label if one exists. For two complete labels alone take that pair. Each member of $C$ has all its blocks on these labels still nonsingleton, since none straddles $\sigma$. Hence the cherry labels have the same block in every member of $C$. Otherwise the paths from the two leaves to their respective other block members would meet. The outside ternaries are constant there. This contradicts distinctness of the complete signatures and proves the assertion.

There is at most one nonprivate ternary gap in the table. Choose a private ternary gap on each side, giving markers $d\in D,f\in F$ active in every binary.

#### A binary must cross in both blocks

Suppose each binary has at most one block meeting both $D$ and $F$. Use displays of the two proper restrictions
$$ D\cup\{f\},\qquad F\cup\{d\}.
$$ In each column we want the marker in the unique crossing block if one exists, and alone otherwise. In a column without a crossing block the marker already stands alone. For a ternary with a crossing block, one side is entirely in that block by the exterior property. The marker from that side has the desired value in the opposite display. On the constant side itself changing the incoming marker to the same value is harmless. For a binary with one crossing block the other block is confined to one side. On the remaining side every active label is in the crossing block. Its marker is active by privacy, so the same argument applies there, leaving all singleton gaps unchanged. Singleton hulls at pendant leaves obstruct no path among the other labels.

Thus both marked displays exist with the stated marker values. Remove the marker leaves and join at their attachment points. Only crossing blocks need to use the join, and their hulls up to those points were certified by the markers. This displays all eight columns, a contradiction. Hence for **each** maximal clique $C$ there is a binary with both blocks crossing its full split.

#### The weight count

For any binary choose a display of it with all five ternaries, a proper column subfamily. An edge separating its two block hulls defines a full split $S$ assigning its gap labels to the sides determined by that edge. Each ternary has at most one block crossing $S$. If $S$ equals a clique split, then $m\ge z+1$ since each member of that clique has no crossing block. Thus $m+r\le1+z$ yields $r=0$ in this case and $r\le1$ in every case.

Every clique whose split is crossed by both active blocks of this binary contributes its entire weight to $r$, independently of the gap assignments. Each binary therefore accounts for at most one unit of weight. But the clique weights sum to four, the number of edges of a spanning tree of $\Gamma$. Three binaries cannot account for all of them. This eliminates the five-ternary profile at seventeen labels.

## J. Six ternaries

Use the eight-column minimum with six ternaries. By M §13, the two binaries i,j have private gap pairs P_i,P_j respectively and a common third gap z. All twelve ternary gaps are private. Write X = P_i ∪ P_j ∪ {z} and Y for the other twelve labels. Every column has five states. A block means a nonsingleton state.

We use the five-omission bound for a merger of a private gap from Part A. In particular if one block of T crosses a binary cut, every other T block containing a private gap of that binary lies wholly within its gaps. Indeed the crossing block uses the separating edge, so a second block with an active binary label would force the private gap's assignment in six omissions. We also use the connected-pair result of Part D. The active incidence graph of two ternaries, when connected, must be the double star.

### The five complete ternary signatures are distinct

A cell groups the labels in X by their six ternary blocks. The shared label z occupies a cell alone. Otherwise delete z and restore it beside its companion. Both binaries have a gap at z.

#### Weak passage in a repeated cell

Take a private binary gap a of i with a cell companion b. Root at a and try either assignment to a block of i. Use the minimum support size h and then the minimum number m of requirements in any weak conflict on that support, as in Part A. Write d for the number of cut labels. We recall the bounds used below.

* The h−d noncut labels are assigned to different vertices having just that right contact on the support. Each ternary can supply at most one such right contact. We have m+1 ≤ h ≤ 2m−1.
* Every active left clique has size at most h−m+1 on the support. An ordinary vertex with a sole right contact needs at least m−2 gaps there. For a ternary with a sole right contact and g gaps there, starting the connected cover with both its away cliques gives m ≤ 4+g. Thus m ≤ 6.
* In the graph of all active left cliques on the support, every non-articulation vertex must be a sole right contact of some active column, by minimality of h. The graph block bound in [Part D](#d-forcing-and-ternary-pairs) gives

      2 + Σ (size of graph block − 2) ≤ t,

  with t the number of non-articulation vertices. Here graph blocks are the biconnected pieces and bridges. Each clique of size at least three belongs to a graph block.

In fact h ≤ 8. Otherwise m = 6, and every sole right contact comes from a ternary with both gaps on the support. These gap pairs are disjoint. Thus h−5 ≤ h−d ≤ t ≤ ⌊h/2⌋, giving h = 9 or 10. For h = 9 we have t = 4. Each of the four corresponding ternaries has away clique sizes four and two or three and three. There is room for just one graph block of size four or two triangles. All four columns must therefore use the same four-clique or the same pair of triangles. These avoid eight distinct gaps, impossible. For h = 10 we have t = 5. The two away cliques of each of five corresponding ternaries have sizes five and two or four and three. They require respectively a graph block of size five or two graph blocks of sizes four and three. In the second case the disjoint cliques cannot both be in a single graph block by its size bound. Again all five columns use the same large clique while avoiding ten distinct gaps.

At h = 8 at least two assigned vertices are weak. For m = 6 all assignments are weak. For m = 5 we have h−d ≥ 4 and only one ordinary vertex other than i, which itself cannot be assigned. Thus a support of size eight misses b, a member of every weak right set. Two failed assignments could not cover all sixteen labels besides a by their supports. So at least one passes weakly. As in M §18, every full comparison conflict for a passing assignment misses the whole cell in its left union. Consequently exactly one assignment passes weakly, since both failures would otherwise survive deletion of b.

#### Different owners

Suppose b is private to j. The passing assignment of a in i joins the block of b by using the comparisons of a display omitting i. Choose an omission retaining i but denying this assignment by the five-omission bound. Apply the path projection of [Part C](#c-seven-column-bounds) to this displayed omission. Here G is the union of the binary gap sets, of size at most five. The proof works for any number of ternaries with pairwise disjoint gaps.

Indeed on reversing i, j must be the other principal vertex, as it alone has a gap at b. Three intervals meet the principal left union S, which contains every label outside G. A necessary intermediate chain lies in an interval within G. A ternary N whose root block misses the conflict union has an away block there, since the chain endpoints are binary gaps. Its other away block contains all labels outside G except the gaps of N. Order the comparisons as in that projection, strengthening this latter block only. Thus an intermediate vertex lacking a weak right contact in S would need a different ternary with its remaining away block meeting this large one. A third interval meeting S then requires a gap of both ternaries. This is impossible, so the projection gives a weak conflict, a contradiction.

#### A repeated private pair

Suppose P_i is a cell. Only j can separate its labels, and must do so by copying. On Y the two binaries have at most two occupied corners. Indeed if there were three, one j block would cross i and the other would contain both a private i gap and an active i label. Four are impossible by pair compatibility. Both j sides meet Y since they split P_i and have size at least two. Thus i is constant on Y or the two partitions agree there up to names.

First suppose P_j = {p,q} has distinct ternary signatures. In every ternary the block containing P_i crosses j. Any other block containing p or q therefore lies inside {p,q,z}. In a coordinate T separating p,q, name them so that T has the block {p,z} and its block on P_i contains q. No coordinate can have {q,z} as a block by the four intersections witnessed by p,q,z and P_i. Since q has a different signature from P_i by the different-owner result, some U has a block {p,q} or {p,q,z}.

Some coordinate separates p,z, since z occupies a cell alone. In it z cannot join P_i. Otherwise p,q would form a block, giving four intersections with T. Nor can z join q apart from p. Hence z is in a block with a j-active label outside the crossing block. This forces z to a specific j side, say 0. All such forcings agree by joint display. In T the block {p,z} ties p to z in j. There can be no second coordinate tying p to z outside the crossing block, and no second forcing of z. Either would give six admissions of p on side 0. Consequently U has the pair {p,q}, its block on z is the unique forcing block, and all other ternaries besides T,U group P_i,p,q,z together.

Column i cannot separate p,q. Otherwise U has P_i as an entire block by the crossing of {p,q}, with z in the remaining block Z. The active T,U incidence forest already has a path of length four through the two T blocks on P_i and {p,z}, using the U blocks P_i, {p,q}, Z in that order. The block Z contains at least one T-active label other than z. Its incidence with the T block on P_i would be a cycle, and with the third T block would give a connected tree with a degree-two vertex, also impossible.

Now display the omission of T. Take a separating edge of j, with z on side 0 by U. Move p,q as a cherry onto a subdivision of that edge, taking the new j cut on side 1 of the cherry. All other ternaries except U had the common block containing P_i,p,q already using this edge, and U has its pair intact. The i cut also exists. If i is constant on Y, its other block is just p,q. Otherwise the Y partition agrees with j, and the i cut can be taken on either side of the cherry as needed since P_i and z are i gaps. This admits p on side 0 also in the omission of T, in addition to the five omissions retaining j,T,U, a contradiction.

#### Two repeated pairs

Finally let both P_i and P_j be cells. Each binary separates the other pair. The two partitions on Y now agree up to names and have two sides. Any distinguishing coordinate T has blocks P_i and P_j possibly extended by z, and a third block D containing every Y label except its two gaps. Indeed each opposite pair crosses its binary, confining the first two blocks to their owners' gaps. Both binaries are constant on D. Two distinguishing coordinates would cover Y with overlapping D blocks by privacy, impossible. Thus T is unique and D contains z unless one pair is extended.

Here are details of the gluing, a specialization of the reciprocal case in Part F. Write P for the union of the pairs. In each ternary put cliques on its blocks avoiding P. Every such clique lies on one side of each binary cut in a display retaining its column, T,i,j. Indeed both cuts lie on the respective paths between the private pairs' members, and the clique hull avoids both paths. Thus no clique joins different sides of Y. If z has an edge to Y, every such neighbor has the same side, by retaining any two witnessing columns together with T,i,j. In that case include z in that side's set of labels. Call the resulting two sets arms. Otherwise leave z in the center.

Choose a central display retaining T,i,j and, if z has an edge to Y, one witness of this. The binary cuts lie on disjoint paths and divide the tree into three regions each containing a label of P. The two occupied Y corners have regions there. Choose a label of P in each corresponding region as an attachment marker for its arm. If z extends P_i in T and belongs to an arm, use a marker of P_i for that arm. This is possible since z lies in the region of its chosen neighbor, on the i side containing P_i, and P_i has a member on each j side. Likewise for an extension of P_j.

Restrict the central display to P and any central z, keeping the cut positions. This displays every ternary there. Indeed the others group P together, and if z is central it must join them since any other block on z needs a neighbor in Y. For each arm take a display of its proper taxon restriction with its marker. Graft it beside that marker in the center, on the marker's side of both cuts. The binary cuts are preserved since each arm has the designated values wherever active. In a ternary grouping P, every spanning state contains the marker, since no clique avoiding P joins the arms or a central label to an arm. In T, D stays in one arm, and the only possible extension of a pair uses the prescribed marker. Thus the grafts display the whole family. This contradiction proves distinctness of all five signatures.

### Exchanging a collapsed pair with another label

We will use the following refinement of the mixed exchange of M §2. In a displayed omission suppose two of the three gaps of i have been collapsed to one label x. The other gap is y. In each retained ternary the collapsed pair was together, so x can expand to a cherry. In j we use only a collapse which can expand the same way. Write A,B for sides 0,1 of i. Suppose

    A+y | B+x     is displayed, and     A+x | B+y     is allowed

among the retained columns. Suppose also y is nonsingleton in every retained column other than i. The second split is displayed as well unless **both** of the following columns occur.

* In T, x is a singleton and the y block meets A.
* In H, x,y are separate and both blocks have further labels in B.

To see this, use the missing label x or y to name the exterior marker on either side. Outside i, when x,y are in distinct nonsingleton states, their other contacts are all on the same side A or B by counting crossings. Both markings agree from one split to the other, as they also do for a joint state. If x is singleton, the new marking on A only weakens the old one. The new marking on B is unchanged unless the y state reaches A, and then adds x to the state of y. Thus T is necessary for failure. In the absence of H we can simply delete x in the old B marking and put it beside y. Every column outside i where x is nonsingleton already has x,y together in this marking. This gives both new markings and proves the refinement.

### No allowed completion splits the private pair

For a binary i name its blocks 0,1 and let its gaps in order be p,q,z with p,q private. A word of three bits gives a full cut by assigning the gaps in that order. A cut is allowed when no column has two states crossing it. A blocked cut occurs in at most one omission. In this section count the seven omissions retaining i.

At least one word is allowed by the counting argument of M §7. Indeed otherwise take one admitted word for each omission. Each is blocked only by its omitted column. Two crossing states can be witnessed by a pair each. An unused gap can be flipped while retaining the blockage. If all three gaps are used, two witness the same crossing and can be swapped. Thus each chosen word needs a blocked neighbor or a blocked word of the same weight from the same column. This must be the one unused word. It has at most five such alternatives, impossible.

At fixed z, a display admitting one word admits an allowed neighbor by gluing at the differing private label, or an allowed swap of p,q if they are on opposite sides, by M §2. Two neighbors at a private coordinate cannot both be globally allowed by the same gluing on the full family. Opposite words other than 000,111 cannot both be allowed. Indeed in each ternary the two gaps paired in both words must be together by the two crossing count of §7. This would repeat a signature.

Suppose 010 is allowed, up to names. Each omission admitting any word with z on side 0 admits 010. At least two omissions admit only p on side 1, and at least two admit only q on side 0, by the private merger bound.

**Both 001 and 111 must be allowed.** If 011 were allowed every omission could put p on side 0, and 101 is the forbidden opposite. If just one of 001,111 is allowed in the layer z = 1, every omission admitting that layer can use this word except possibly the single admission of its blocked counterpart. Together with 010 this violates one of the two counts. If the layer is entirely blocked, the two counts require admissions of 001,101,111 in distinct omissions e,d,f respectively. Indeed excluding p on side 0 twice requires 101 and 111, and excluding q on side 1 twice requires 001 and 101. Thus d admits only 101.

**Exchange in omission d.** Every retained ternary groups p,z by the opposite-word argument. In particular d is a ternary by signature distinctness. Collapse p,z to x using the state of p in j, where z is a gap. With y = q the preceding refinement would convert 101 into 010 unless T,H both occur. Suppose so. Use A,B for the two active i sides as in that refinement.

Column H blocks 001, so H = e. The ternary T has its pair {p,z} alone, and q with a nonempty subset of A and no B label, since otherwise T would also block 001. The third T block is pure. Indeed the q block crosses 010 already.

Column d blocks 101 but allows 001 and 111. Moreover deleting z eliminates the double crossing at 101. In a display after deleting z, restore it beside p in the omission of d. The result must have 101 since this is the only admission in that omission. Thus in d each of p,z must be the sole side-1 contact of a crossing block, and q the sole side-0 contact of one of them. Its two crossing blocks are consequently a pair F equal to {p,q} or {q,z}, and a block G consisting of the remaining gap with a nonempty subset of A. The third block D is pure. The A contacts of G and of the T block on q are disjoint by the four intersections with F and the T block on p,z.

If H were j, both its blocks would be anchored only in B, so A would consist of the two private j gaps. Both are active in T and d, and B is large. All of A must then lie in G and in the T block on q, impossible. Hence H is ternary.

In the d,H incidence forest, F meets both H blocks on x,y, and G meets the H block on x. There can be at most one further edge, since F has degree two. When B has at least three labels, T and d both have active B labels, so all active A labels in each are in the disjoint A contacts above. Thus the A contacts of G are gaps of T and hence active in H. This supplies an edge to the third H block. Also at least one d gap lies in A, so one of the two H anchors on B meets D. This is impossible.

If B has just two labels, both are used by the two H anchors. If D meets B it contains both, giving two further edges already. Otherwise B consists of the d gaps. The A contacts of G are again gaps of T, since T has both B labels active. They thus meet the third H block. But D now has at least ten A labels and meets that H block as well, again impossible.

**The other binary j separates p,q.** Otherwise let L be its block containing both and S the other. The block S is wholly on one side of i. Indeed it is active in i, and if it crossed, L could not meet either active i side by allowance of 001,111. Then L = {p,q} and 010 would be blocked.

If S is on side 1, take any display of 010. When j is retained, L spans the i cut. Its side 0 contains no S label, so z can be merged into L along that side. Both 010 and 001 remain allowed in this subfamily after this merger, since S stays on side 1. Exchange q,z by §2, keeping p on side 0. The same exchange works on omitting j. Thus every omission admits z on side 1, impossible by state minimality even for a shared gap. If S is on side 0 instead and side 1 meets Y, take a display of 001 and make the reverse exchange. Here the side 1 contains no S label and L again spans the cut, since it contains q and an active Y label on side 1. Every omission now admits q on side 1, again impossible.

In the remaining case side 1 consists precisely of the two private j gaps u,v, and side 0 is Y. By signature distinctness a ternary T separates u,v. In the allowed cut 010, one of these two blocks must lie wholly in {u,v,q}, hence is a pair with q. Likewise 001 requires a pair with z. Thus T has blocks {u,q} and {v,z} up to names. Its remaining block contains p and every active Y label. It cannot meet S, since then it would cross j and force the private j gap u to the side of q. Therefore S consists precisely of the two T gaps.

Some ternary U separates these two labels by copying, since the binaries agree on them. One of their U blocks avoids L and so has an additional label among the gaps u,v,z of j. This block crosses
001. The other S block therefore has no j gap by 001 and must meet L by nonsingularity. Thus it crosses j. The first S block cannot contain a private j gap and is exactly one S label with z. By 001 the third U block must now be {u,v}. Consequently p,q are in the second S block. Both S blocks cross 111, impossible.

Both j sides consequently meet Y. Both i sides do too, since otherwise one of 001,111 would put p,q on the side with no Y label, making both j blocks cross. The two binaries have the same split on Y up to names. Indeed three occupied corners would force a private i gap and four are impossible. Name the sides according to i. The preferences of p,q in j are 0,1, since the reverse would block 010.

On Y fix this common split and on the four private binary labels use their active binary values. Call the two resulting full cuts S₀,S₁ according to the value of z. Here S₀ is 010 for i, and S₁ is 011, blocked since it neighbors 001 in a private coordinate. Whenever S₁ occurs in a displayed omission, S₀ occurs there too. In fact every retained state avoiding z is local to one side after removing z. For the binaries this follows by definition of these cuts. For a ternary a violating state would cross together with the nonsingleton z state in one of the two cuts. Thus one can glue at z.

If both private gaps of j have value 1 in i, choose one of the two omissions excluding q on side 1 in i which retains j. It must admit 001. Indeed any word with z = 0 gives 010 and any word with z = 1 other than 001 gives 111. In a display of 001 retaining j, the j edge precedes the i edge along the path from the 0 to the 1 group of Y, because q has moved from 1 to 0. Thus the two j gaps in question and z are on the 1 side of j. This exposes S₁, hence permits S₀, a contradiction. Similarly, if both private gaps of j have value 0 in i, choose an omission retaining j and excluding p on side 0. It must admit
111. The i edge precedes the j edge by the movement of p. Thus the two private j gaps stay on side 0 of j. Its edge gives S₀ or S₁. Again S₀ would admit p on side 0 in i.

Finally, if j also splits its private pair in the other binary, then S₀ is a word of the same mixed form for j. The argument above gives 001 and 111 allowed for j as well. No ternary can block S₁. Indeed from S₁ moving z alone to 0 gives S₀, so of any two crossing states in a blocker one contains z and the other avoids it. Moving q alone to 0 also gives an allowed cut. The state containing z still crosses, so the other state has q as its sole contact on side 1. Moving the private j label of value 1 to 0 instead likewise gives an allowed cut, forcing a different sole contact for that same state. Both binaries respect S₁ by definition, impossible.

### Two adjacent corners cannot accompany a separated private pair

Suppose i is constant on Y and j is not. The smaller i side 0 is then P_j and its side 1 is Y. The two private i labels p,q are active in j. First suppose they are separated there.

Every word 00s in i is blocked by j, since both j blocks meet Y. By the preceding result the only possible allowed words are 110 and 111. They cannot both be allowed. Otherwise every omission retaining j could assign both p,q to side 1 by using a private move at fixed z. Thus precisely one word 11s is allowed. Write t = 1−s. The two omissions excluding p on side 1 must include an admission of 01t and the omission of j, since 01s converts to 11s and 01t is blocked. Similarly q needs 10t and omission of j. The two admissions of 01t and 10t occur in distinct omissions retaining j, as either would violate the other exclusion. The omission of j admits a word 00w.

Suppose w = s, so the two aligned placements of p,q with z fixed are both allowed on the ternaries. In any ternary separating p,q the two states on these labels have nonempty anchors on opposite fixed sides, and every other state is confined to a side, by M §3. A ternary grouping p,q cannot block either of 01t and 10t since it would block both. A blocker of 10t therefore has p anchored on side 0 and q on side 1. Indeed at fixed z the reverse anchoring would align both without crossings, so moving z alone could create only one crossing. The blocker of 01t has the opposite anchoring.

Each of these two 0 anchors contains a member of P_j. For s = 0 an anchor consisting solely of z would not cross when its label moves with z to 1. For s = 1 this is immediate. The 0 anchors are disjoint. In the 00s display omitting j they connect p and q respectively to their anchors while the other label connects to the exterior side. A shared label gives incompatible quartets with p,q and the exterior marker. Thus each anchor contains just one member of P_j. In either column the other member must be in a third block confined to side 0. For s = 1 that would be a singleton, impossible. For s = 0 it must be paired with z. Consequently in the first column every active Y label belongs to the block of q. That block cannot cross j since the p block has a private j gap and p is active in j. Thus all labels of Y on the j side of p are gaps of this column. The other column gives the same conclusion for the j side of q. Four gaps cannot cover twelve labels.

If w differs from s and s = 0, the words 110 and 001 are opposite and allowed on every ternary, making the signatures of p,q equal. There remains s = 1 and w = 0. Both 000 and 111 are allowed on the ternaries. An admission of 110 also admits 111. Indeed both j blocks are on side 1 since side 0 here consists of P_j and z, all gaps of j. No retained ternary state avoiding z crosses the cut without z since it would give two crossings in one of 110,111. Thus gluing at z works for this move. A ternary splitting the triple has a single gap u separate from the other two, with u reaching one or both sides. Here the triple consists of the three i gaps, all active in the ternary. Three separate states would give two crossings in one of the aligned placements.

All singles reaching side 1 have the same identity, since in the 000 display each forces u with the exterior marker against the other two. Likewise all singles reaching 0 have the same identity. There are at least four omissions admitting 111, since the only other words that need not convert to 111 are 000,010,100 and possibly 001, which together account for at most three omissions, as 000 and 001 both require omission of j. Thus any two specified ternaries can be retained for the second identity test. Both identities exist and differ by distinctness of the signatures.

Write u for the identity reaching 1 and v for that reaching 0. If u = z, its column blocks both 010 and 100, impossible. If u = p, no column can block 100. In fact a column with single p does not cross in its p state, one with single v does not cross in its v state, and all other states beyond the single and pair are pure. A column grouping all three would block 010 as well. Column j itself does not block 100. This contradicts the absence of allowed words splitting p,q. The case u = q is symmetric.

We have excluded separation of p,q by j in the indicated case.

### When both binaries are nonconstant on Y

If there are two occupied corners on Y and both binaries vary there, they induce the same unordered split on Y. Either they both separate the other private pair, or they both group it on opposite sides. Indeed if i groups both private j gaps on side 0, then neither private i gap can have value 0 in j, where the sides are indexed by their Y labels. If such a label existed, choose one of its two omissions forcing value 1 in i while retaining j. Along the path from the 0 to the 1 group of Y, the i cut must precede the j cut. Thus both private j gaps stay on side 0 of j. The j cut itself then serves for i with the selected label on side 0, impossible.

#### A common form with disjoint sides

Suppose there are three occupied corners on Y. For i let side 0 be the side meeting just one j block L there. By the private merger bound L also contains p,q. Symmetrically P_j lies wholly on side 1 of i. Thus L meets both i sides, and the other j block S lies entirely on side 1. Use the same naming rule when the two binaries are interchanged.

Use the same argument below also when both pairs are grouped on opposite sides in the two-corner case. Name side 0 of i the one whose Y labels accompany P_i in j, and likewise for j. The sole change in the above description is then that L contains only the i side 0 and p,q, without a label of the i side 1.

We show that **the only possible allowed words are 000 and 110**. In particular both binaries have at least two joint omissions requiring z on their own side 0. These two sets of omissions are disjoint.

In any display with z on side 0 of i we can merge z into L in j. Indeed L meets this side and S is entirely on the other side. This modification adds no blockage to any i word since S is always on side 1. In particular moves from z on side 0 to an allowed neighbor or by an allowed swap involving z are valid, by the private moves after this merger.

The word 001 is impossible as an allowed word. All admissions with z on side 0 except possibly 110 could convert to 001 by these moves. Choose an omission d denying z on side 1 by state minimality. It admits only 110, so every retained ternary groups p,q by the opposite-word argument. In particular d is a ternary separating p,q. Merge z into L and collapse p,q to x. With y = z the collapsed-pair exchange would now give 001 unless there are ternaries T,H as in that test. Write A,B for the active i sides. Thus T has x alone and y with an A contact. Column H has x,y with separate B anchors.

Deleting either p or q from the full family removes the double crossing of d at 110. Indeed in a display after either deletion restore the missing label beside its companion, which works in the omission of d. Since this forces 110, the two crossing blocks of d have p and q each as the only side-1 contact in its block. Every active B label must lie in the third block D, including both private j gaps. Thus z joins p or q. Name the blocks

    P = {p,z} ∪ A₁,    Q = {q} ∪ A₂,    D,

where A₂ is nonempty. The T block on y avoids A₂ by the four intersections using p,q,z and any common label. In fact all of A₂ consists of gaps of T. Otherwise its third block meets Q. This block is pure since the y block already crosses 001. Hence the y block contains all active B labels and meets D. Together with the three edges from p,q,z this is a connected five-edge tree with a degree-two vertex, impossible.

Now A₂ is active in H by privacy. Thus Q meets the third H block. Also D meets one of the two H blocks on x,y through the private j gaps. In fact H has no active A label in either of these two blocks, so its third block meets A₂ and is pure. Together with p,q,z this again gives a connected tree with a degree-two vertex, impossible. This excludes 001.

#### A useful two-coordinate exception

Suppose 111 is allowed and admitted in at least five omissions, and some other omission d admits **only** 001. This is impossible by the two-private-gap argument in M §§3–6,8. Here the two moving coordinates are p,q, with z fixed on side 1. Although z is shared, p,q are private throughout.

For detail, in the columns outside i,d both placements are allowed. If there are at least two anchor types, the near display on side 0 gives a compression to at most four columns of any conflict on the opposite side. The five admissions exclude this. The median merge and expansion then convert 001 to 111. A sole separator type also converts by gluing. Thus there is no separator outside d and there is a link. By signature distinctness d separates p,q. Deleting either label forces the other onto side 0 and z onto side 1, since the deleted one can be restored beside its companion in the omission of d. Both crossings of d at 001 must therefore be the two respective states of p,q with anchors on the enlarged side 1. This is the three-projection contradiction of §§5–6, as used in §8. Those arguments require only four admissions with the opposite placement, so that two distinguished columns and any specified third can be retained. The two taxon deletions both respect the fixed position of z, as required.

#### If 111 is allowed and 000 blocked

Use 111 as the target word. An exceptional omission is one not admitting it. If 110 is also allowed, every word converts to 111 except possibly 000 and 001. Both are blocked, so the private merger bound forces both as distinct exceptions excluding both p and q on side 1. The preceding two-coordinate argument excludes the omission admitting only 001.

Otherwise 111 is the only allowed word by the preceding reductions. The only possible exceptions are

    000,    001,    010,    100.

Each is blocked. At most three exceptional omissions occur, since a blocker of 000 also blocks a weight-one word as in §8. Thus at least four omissions admit 111.

For each exceptional admission of a weight-one word, its omitted column must be the unique ternary separating its two coordinates moved from 1 to 0. Here is the verification of the shared-gap point in applying §8. If both moved coordinates are private, the argument there applies unchanged. If one is z, the exceptional display puts z on side 0 and we merge it into L in j before using the two-coordinate test, when j is retained. Column j is joint in this test, with no separate link. Its only pure block apart from gaps is S on side 1. In the near displays of 111 used to exclude a conflict, j need not admit that merger. Nevertheless L contains the private moved coordinate and the exterior marker for side 0. Hence its hull occupies the marker median, so the pure states of j obey exactly the arm restriction needed to exclude the same conflicts.

In particular a conflict on the target side costs at most four columns when there are two anchor types. With exactly four target admissions one may prescribe a different exceptional index as an anchor as in §8. Indeed among the two other exceptional indices at least one admits a weight-one word. A nonanchor blocking such a word must block both weight-one words splitting the two moved coordinates and moving the third to 0. Thus if the index admitting this weight-one word is a nonanchor, the other index cannot admit the other such word. It must admit 000. A nonanchor blocking 000 also blocks the specified weight-one word by the same count, impossible. All blockers here are ternaries, since j blocks no word. This justifies the prescription. The merge, expansion and single-type gluing in §8 now apply in the exceptional display. Consequently no retained ternary separates the moved pair and a link is required. Signature distinctness gives the claim.

One exceptional omission cannot admit two different weight-one words. Otherwise the retained ternaries group the whole triple, and no separate link can coexist with that split triple. Column j also supplies no link. Nor can three different weight-one words occur as exceptions. The unique separators of two different pairs would both separate the remaining pair. If two different weight-one words occur, every other ternary groups the triple, and none of those others can block 000 since a separate link is impossible. Thus no further exceptional omission can admit 000. But at least one of p,q receives value 1 in one of the two weight-one words. It cannot have two omissions excluding that value. With only one weight-one exception, the same private count requires it to be 001 and to occur separately from 000. The two-coordinate argument above applies. This excludes the case.

#### Both 000 and 111 allowed

Call an admission of all three gaps on side a an a-admission, with counts N₀,N₁. Every word converts to one of these except possibly 001, which has at most one admission. Hence

    N₀ + N₁ ≥ 6,      N₀,N₁ ≤ 5.

There are at least two 1-admissions excluding 0, since an omission excluding p on side 0 cannot admit 001. There are also at least two 0-admissions excluding 1. Otherwise N₁ ≥ 5 with an omission admitting neither alignment, hence admitting only 001. This was just excluded. Whenever using two exclusive 1-admissions below, choose the two excluding p on side 0 in particular.

Apply the three-gap tests in M §§11–12 to the ternaries. A split triple has a single u reaching one or both sides and a pair. Otherwise the triple is together, possibly alone with a separate link, called type J. At least two identities of singles occur by distinctness of the five signatures.

Here are the details concerning j in these tests.

* In either near display the state L contains p,q and the exterior marker, except in the two-corner case on side 0 where the whole marked j column is vacuous. In the other cases these three of the four markers occupy both fork vertices of the marker quartet. Thus all pure states of j stay away from the tested fork, and L already contains it whenever a merge is required. The expansion from a far display can treat L as joint on all four markers, leaving z as a gap afterwards. There is no anchor of j.
* In the case with one single identity reaching each side, the gluing of §11 when J is absent is also valid in either direction. The residual gap, neither of these identities, is the gluing label. If it is private, j has L containing it. If it is z, every retained ternary has z together with p or q. In any display move z to the end toward L of the bridge from S to L when j is present and z does not already admit merger into L. Every path from z to p or q includes this point, so all ternary states are preserved. The binaries have z as a gap. Thus one may glue using z merged into L. The same reasoning works for one surviving single identity reaching only one side, choosing an unused gap for gluing. If the gluing label is private, the final step from one of the glued cuts to an alignment can require a move of z. The move to 1 works by the merger on side 0. When the desired alignment is 0 and the last move would be z, the glued cut itself is 001. This already contradicts the choice excluding p on side 0.

First suppose each side has at most one identity reaching it. Both occur, with different identities. If J is absent, the preceding gluing in an exclusive admission is impossible. Otherwise use the two conflict compressions of §12 with the same J. If both sides had conflicts, their witnesses together with the requisite quartet tests would use at most six columns by that argument, including its second compression when one type is missing. Each union contains some J. Any omission admitting neither alignment has to omit **every** J since each blocks 001. Therefore an omission outside the union admits an alignment, impossible. On the conflict-free side the expansion and opposite near merge of §11 now convert an exclusive admission of the other side. One may choose such an admission retaining a prescribed column forcing its near quartet since there are at least two choices. If no J survives, use gluing instead.

Finally suppose two identities reach the same side m. Write n for the other side in this paragraph. Their forced quartets are incompatible in an n-admission. There must be exactly two such columns, since there are two exclusive n-admissions. Each omits one of the two and the surviving identities differ. Thus Nₙ = 2 and Nₘ ≥ 4. All singles reaching n, if any, have one identity. Choose one of the two exclusive n-admissions leaving a single reaching m of a different identity from that one, if present. If no J survives, use gluing.

When both identities survive, the five-admission test of §11 uses a witness of at most four columns for a conflict on m. This suffices also if Nₘ = 4. In that case some omission admits neither alignment and it must omit the sole J. Every conflict witness includes that J, hence misses one of the four m-admission indices. This proves conflict-freeness and the conversion as in §11.

If only the single reaching m survives, its anchor on m and the m anchor of every surviving J are proper subsets. As in §12, take an m-admission retaining this single, the other omitted single and the tested J. Their two single anchors lie on different branches at the median of the three gaps, and the J anchor cannot meet both branches. Thus the near n merge applies. For expansion on m there is just one single column left. If its pair is alone use the pendant expansion of §12. If anchored, use the conflict test without a forcing quartet there. Its witness costs at most four columns including a J, sufficient as before. The resulting conversion is again impossible.

This proves that 111 cannot be allowed. The four words assigning z to side 1 are all blocked. At most four omissions retaining i can therefore admit z on side 1. At least three require 0, at least two of them retaining j as well. In any joint display the two side-0 regions of i,j cannot both be required to contain z. Indeed if both contain z they overlap only there, so they must cover the whole tree by compatibility of the two cuts. This is impossible with three corners. With two corners both cuts then already serve for either binary, with z movable between sides. Thus the two lower bounds of two joint omissions are on disjoint sets of indices.

### Exclusion of both cases with disjoint sides

Continue with that naming. Write A for side 0 of i and B for its side 1. In particular |A| ≥ 2 and B contains S and the two private gaps of j. Let b_i be the number of omissions retaining i and admitting z on side 1 in i. Every such omission retains j as well, since all four words are blocked and j blocks none. We have

    b_i ≤ 4,     b_j ≤ 4,     b_i + b_j ≥ 6.

The last inequality holds by the preceding argument about the positions of z in a joint display.

#### If 110 is allowed then b_i ≤ 2

Take a ternary blocking 111. Since 110 is allowed, its state on z contains an A label and lies wholly in A with z. A second state meets A and the exterior of A with z. If this state meets B, z is forced onto side 0 in every joint display, giving b_i ≤ 1. Otherwise this state contains at least one of p,q and neither state meets B. The third block contains all active labels of B. In the layer z = 1 the z state already crosses. Thus the private labels in the second block must take value 0, and any in the third block must take value 1. Only one word in this layer is allowed by this ternary. Apart from its own omission the layer has at most one admission, proving the bound.

#### Four admissions are impossible

Suppose b_i = 4. Then 000 is allowed. The four words with z = 1 have four different unique blockers, each a ternary. Each such column permits all three other words of this layer.

The blocker U of 111 has blocks

    p + A_p,     q + A_q,     z + B_U,

where A_p,A_q are nonempty parts of A and B_U consists of the U-active labels of B. Indeed changing p alone or q alone must remove one of the two crossings, so each is the sole side-1 contact of its crossing state, in different states. The remaining block cannot cross.

The blocker V of 001 has a block {q,z} and a block p + B_p, up to interchanging p,q. Indeed moving either private gap to 1 removes a crossing, so these are the sole side-0 contacts of different crossing states. Moving z to 0 also removes a crossing by allowance of 000. Thus one of the crossing states is just the indicated pair, and B_p is a nonempty subset of B.

Consider the admission of 011, retaining U,V. On the marked side B with q,z and exterior marker r, U joins q to r against z with B_U. Column V joins q to z against r with B_p. Thus B_U and B_p are disjoint by the incompatible quartets at any common label. In particular B_p lies in the gaps of U. The third V block cannot meet both A and B since this would leave a third crossing at 001. It must meet B, since the two private j gaps in B are active in both U,V. Consequently all A labels are V gaps and |A| = 2.

The blocker W of 011 has a state containing p,z and a state containing q with a nonempty part of A. To check this, the cuts 001 and 111 require q as the sole side-1 contact of one crossing state and p as the sole side-0 contact of another, unless the state is {p,q}. In that last case 101 would also be blocked since the pair remains split and all other states are unchanged. Thus q indeed has an A anchor. The z label cannot be with q, and if it were in the third state this state could not meet A by the crossing count at 011. Its B contact would then block 000 together with the p state. Thus p,z are together. Both A labels are active in W by privacy of V gaps. The third block cannot contain just one of them together with B labels, again by the crossing count. So both belong to the q state. Symmetrically the blocker of 101 has q,z together and both A labels with p. In the admission of 001 these two columns require incompatible quartets on p,q,z and a label of A. This excludes four admissions.

#### The two blockers at 001

We now have b_i = b_j = 3. Thus 110 is blocked and 000 allowed for each binary. Put

    I = A ∪ P_i,    J = S ∪ P_j,    C = Y minus (A ∪ S).

These are disjoint. Both cuts I+z and J+z are allowed. If C is empty these are neighboring cuts where both binaries are local after removing z. Every ternary state avoiding z is local there as well, by the two crossing test. Gluing at z gives a display, impossible. Thus C is nonempty. Take a ternary T blocking I alone, namely 001 in i. Its block Z containing z lies in I+z and meets I. Another block M links I to its exterior. It cannot reach J, since Z already crosses J+z. Thus M reaches C. Every active label of J belongs to the third block R. In particular P_j lies in R.

The two private labels of P_i belong to Z or M. Indeed R cannot meet I since it would give another crossing at I+z. They cannot both belong to M. Otherwise Z meets A. If M meets A too, then M crosses i and forces z onto side 0, impossible. If M misses A, then in the layer z = 1 the state Z crosses and both p,q must be on side 1 to keep M from crossing. Again b_i ≤ 2. Nor can both belong to Z. In that case M reaches A and C, so Z cannot reach A by the private merger bound. Thus Z is precisely {p,q,z}. In the layer z = 1 only 111 avoids a second crossing besides M. This is again impossible. Therefore Z and M contain one private i gap each.

Apply the same argument to a ternary U blocking J alone. Its states Z′ and M′ each contain one private j gap, and R′ contains P_i. The columns differ because T permits J alone. In their active incidence graph P_i gives edges from Z,M to R′ and P_j gives edges from Z′,M′ to R. The label z adds the edge Z to Z′. This is a connected path through all six block vertices. It contradicts the double-star condition. Thus the two binaries cannot have three occupied corners on Y.

### Both binaries cannot be constant on Y

Suppose i is P_j against Y and j is P_i against Y. Write P_i = {p,q} and P_j = {r,s}. A ternary cannot place p,r in one block and q,s in another. Indeed in a display retaining this ternary and the two binaries, the paths p–q and r–s must meet by the quartet pr against qs. Each of the paths avoids the Y hull, so their connected union avoids it too. Thus in all five joint omissions p and q can both join the small side of i. In the omission of j the private bound requires both p,q to be on the large side of i. This crosses both paired blocks, impossible. The same applies to the reversed matching.

Some ternary T separates p,q by signature distinctness. If a block doing so reaches Y, it crosses j. The other cannot reach Y or contain a private gap of j, and hence consists of its one private i gap and z. Also r,s are together. Indeed either both are in the crossing block or any outside it belongs to a block entirely of j gaps, necessarily their pair. If neither separating block reaches Y, at least one again consists of its i gap and z. Otherwise both would have to meet P_j, the excluded matching. The other block must contain both r,s. If just one, say r, were there, then s would be in the large block reaching Y, which crosses i. The block on r would contain a private i gap and an active i label, impossible.

Thus we can name the labels so that T has a block {p,z} and another block containing r,s. Likewise a ternary U separating r,s has a block {r,z} and another containing p,q. The latter two full-pair blocks cannot meet. If they did, z,p,r and their contact give a four-cycle. Thus the r,s block of T excludes q, and the p,q block of U excludes s. These blocks are exactly the pairs, since the remaining q and s must be in the respective crossing blocks, and a separate pair cannot reach Y as well. The incidence graph now contains a six-cycle via z,p,q, a Y label active in both, s,r in order. This finishes the case.

### Excluding the remaining adjacent corners

Suppose i has side 0 equal to R = P_j = {r,s}, side 1 equal to Y, and private gaps p,q. Assume j varies on Y and has p,q in one block L. The opposite j block S lies in Y. Write G = {r,s,z}.

#### Separators of R

Some ternary V separates r,s. Every such ternary has the form

    {r,z},     {s} ∪ K,     N

up to names. Indeed if one of the separating blocks reaches Y, the other cannot reach Y or contain a private i gap, by the crossing rule applied to i. If neither reaches Y, the two separating blocks cannot both contain private i labels. Otherwise in the five omissions retaining i,j,V both r,s have to join L in j. They must stay together since the Y block of i crosses j. Putting both opposite L would cross both separating V blocks. The five admissions of L therefore force both gaps opposite L in the omission of i too, impossible with V retained. This proves the form. When K meets Y, the two labels p,q agree in V, since they must join the crossing block or belong to the same pure i-gap block.

The word 111 is blocked by V. No separator of R can block 110, since only the state of s can cross that cut. We first exclude the following configuration.

**When 110 is blocked, a unique separator d of p,q cannot have an omission admitting only 110.** Indeed d itself must then block 110. Deleting either private gap forces the surviving one to take value 1 and z to take value 0, since the deleted label can be restored beside its companion in the omission of d. Thus both crossings at d must disappear individually on deleting their respective private labels. Column d groups r,s since it blocks 110. Its two crossing states must be

    {p,r,s},     {q,z}

up to names, since each has a different sole exterior contact and both must meet G. But V groups p,q, and these two states with the V pair on r,z and the V block on p,q give four intersections.

#### The word 110 must be allowed

Suppose otherwise. If 001 is allowed, a display with z on side 0 and at least one of p,q there permits z to join L in j. Indeed L meets this side and S does not. Thus the display permits 001 by a neighbor or a swap using the merger into L. The private moves apply directly if j is omitted. By state minimality one omission must exclude z on side 1, so it admits only 110. By the opposite-word argument every retained ternary groups p,q. This is precisely the excluded unique separator configuration.

Hence only 000 is allowed. In the layer z = 1, column V rules out any word assigning a specified private label, say p, to side
1. Indeed {r,z} crosses, so the block on s must stay on side 0. If K meets Y no word works, and otherwise take p in K. In the layer z = 0 all words except 110 convert to 000. The private cap therefore forces a different omission d admitting only 110, since this blocked word can occur at most once and two omissions must exclude p on side 0.

There are at least four admissions of 000. Apart from omitting V, the layer z = 1 has at most one admission. If K meets Y there is none. If K contains both private gaps then the only word is
001. Otherwise K = {p}, and 001 is also impossible since the third V block contains q and some Y labels. This leaves just 011. All these words are blocked.

Apply the two-coordinate test with p,q moving, z fixed on side 0. Both aligned cuts are allowed in the omission d. Every ternary has at most two states on the target side G, by the separator form above. Every anchor column is ternary since j groups p,q and has only gaps on G. If two anchor types occur, a target conflict therefore costs at most three columns by §3, impossible with four admissions. The no-conflict test and median merge convert 110 to 000, since both the source and target sides then require at least two states per anchor column. With only a separator type the same conversion works by gluing. Thus no separator survives outside d. This again gives the excluded configuration.

#### A cut isolating all gaps of j

Now 110 is allowed, isolating G. Every ternary splitting G must have a pair of those labels as a whole block and the remaining label with an exterior contact. This follows since at most one of the blocks meeting G can reach outside it. At least two pair types occur by distinctness of the three signatures.

For two ternaries splitting G in different ways, all their jointly active labels outside G have the same pair of values. Indeed the three labels of G give a three-edge path on the two pair blocks and the two blocks of the single labels. A further edge between the latter two would close a cycle. Each additional possible edge touches one or both remaining blocks. Two additional edges would give five in a forest on six vertices, hence a tree. Both pair blocks already have degree two and cannot acquire more, contrary to the double-star condition. In particular every ternary splitting G groups p,q, since they are both active in each of these columns.

Take an omission d which denies z on side 0, necessary by state minimality. It cannot admit 111. The move to 110 works by gluing at z, since the unaugmented side 0 then consists only of R, both j gaps. Any retained separator V of R now requires K = {p,q} by the preceding result and the crossing of {r,z}. This would give 001 in the omission. But some ternary W uses a different pair from V in G. The only jointly active exterior incidence with V already uses the V block on p,q. The V block N contains every Y label except its two gaps, so some Y label active in W gives a second exterior incidence, impossible.

Thus d omits the unique separator V of R. Every ternary separating p,q is retained. The opposite 001 is impossible by 110 and signature distinctness of p,q. Rename so the display has 011. Each ternary U separating p,q groups all of G. Its block on G crosses the displayed cut, since z is on side 1. It contains p, as otherwise the block on p would have to stay on side 0 with no other label available. This block on G cannot contain a Y label, since that would cross i and force q in the other block which necessarily has a Y contact. Thus U has the form

    G ∪ {p},     {q} ∪ Q,     D,

where Q,D lie in Y. There must also be a retained ternary W separating p from z. Otherwise restore z beside p, giving value 0 in i. It cannot group G, since then its G block crosses 011 and p must again belong to that block. Hence it splits G with pair R and groups p,q. Its blocks are

    R,     {z} ∪ Z,     {p,q} ∪ P,

where Z is nonempty and contained in Y.

By the single exterior incidence for V,W, all Z labels are gaps of V. In the U,W incidence graph the first U block meets all three W blocks, and the second meets the last by q. Thus D cannot meet the middle W block, since this would give a connected tree with a degree-two vertex. Also the second U block cannot meet the middle W block by acyclicity. It follows that all Z labels are gaps of U as well. This violates privacy and settles the remaining adjacent-corner case.

### The diagonal case

The remaining possibility has the same nonconstant split A,B on Y in both binaries. Each splits the private pair of the other. Name the blocks, in order,

    i = A+r | B+s,        j = A+p | B+q.

Here p,q are the private gaps of i and r,s those of j. Let N be the cut A+p+r against B+q+s, ignoring z. Write N₀ and N₁ for its two completions. Each is blocked by the mixed-word result.

In a joint omission, meaning one retaining i and j, choose separating edges for the two binaries. Both lie on the path between the A and B hulls. If neither cut is a completion of N, the two orders of the edges give precisely

    +    i before j, with p,s between the edges,
         i assigns p,q to 1 and j assigns r,s to 0,
    −    j before i, with r,q between the edges,
         i assigns p,q to 0 and j assigns r,s to 1.

In fact in the first order r stays on side 0 of j, and q on side 1 of i. To avoid a completion of N, both p and s must therefore lie between the edges. The other order is symmetric.

#### No ternary has two crossings of N even before z is placed

Suppose T has two such crossings. Every joint omission retaining T uses one of the two orders just given. If both occur, T allows each of the four changes from N moving one private label to the opposite side, ignoring z. The same holds if just one order occurs. Indeed if all five omissions use the first order, the five-omission bound forces both p,q onto side 0 in the omission of j and both r,s onto side 1 in the omission of i. These give the two missing changes. The second order works the same way.

Consequently every one of p,r is the sole side-0 contact of a crossing state, and likewise q,s on side 1. There are exactly two crossing states. They are pairs, up to the inclusion of z. The third block D contains every active Y label and none of the four private binary gaps. In particular one of A,B lies wholly in the T gaps and so has size at most two.

Choose a crossing pair F without z, and call the other crossing block G. Some ternary U separates F by signature distinctness. In the active incidence graph of T,U the degree of F is two. Each of G,D has positive degree, and five edges would give a connected tree contrary to the double-star condition. Thus G,D each have degree one. In particular the U block on z contains either the other pair or at least eight active Y labels.

If F is p,q, then the U block containing r,s crosses i. A private i gap outside this block would have to be paired with z alone, impossible. The case F equal to r,s is the same. In the other pairing, by exchanging binaries if necessary we can take F to be p,s. By simultaneously reversing the names of the two sides and exchanging binaries if necessary we can also take A wholly in the T gaps. Thus G contains r,q, and D contains at least ten B labels.

The U block H containing r,q cannot cross i. Otherwise it must contain p as well, since the pair p,z is unavailable. It would then cross j and have to contain s too. Likewise H cannot cross j. Thus H contains just r,q, possibly with z. No other U block can cross i or j, as H has a private gap and an active label for each binary. Hence U has the form

    A+p,       r+q,       B′+s,

with B′ the active B labels and with z in the second or third block according as it belongs to G or D. Here every A label is U-active by privacy, and neither of the two outer blocks can meet both sides of Y.

The U blocks on p and q forbid assigning p,q both to 1 in i. Assigning p to 1 and q to 0 would cross both blocks of j, since A and B are nonempty. Thus every one of the five joint omissions retaining U admits p on side 0. The four that retain T as well must use the second order above. In those four the crossing of F forces z to 0 if in G, and to 1 if in D. Write t for this value. Thus 00t is globally allowed in i. In the omission of j, the private bound now requires p on side 1 and hence q on side 0. The U block on p crosses, so the other blocks again require z to have value t. Changing p alone gives the allowed 00t, a contradiction by the private neighbor move.

#### A blocker at an extreme determines the order

Each blocker T of N₀ has one block C crossing N and a second block Z consisting of z and a nonempty subset of B+q+s. In particular T does not block N₁. The analogous result holds with 0 and 1 exchanged.

Suppose T is retained with order + and z on side 0 of both cuts. Relative to N₀ these cuts move just p or just s. Thus p is the sole side-0 contact of C, and s is the sole side-1 contact of C or Z. The third block must contain r and all active A labels and no side-1 contact. In particular some A label is active by nonsingularity. If s is the sole side-1 contact of Z, then p,q lie together in C. This crosses j and forces its private gap r in the third block, impossible. Hence the blocks are

    {p,s},       A′+r,       B′+q+z,

with primes denoting active labels. Order − is now impossible with T, at any position of z. Indeed its j cut assigns r,s both to 1, crossing the first two blocks.

By exchanging binaries and reversing sides as needed, this proves the general rule. If a blocker of Nₜ is retained in either order with z on side t of both cuts, the other order is impossible with that blocker.

#### Two blockers determine the order even in the middle

Fix a blocker T of N₀ and a blocker U of N₁. In the four joint omissions retaining both, no completion of N occurs. If both orders occurred there, the preceding rule would put z between the two edges in both orders.

In T consider the two cuts with z on side 0. They change just s or just q from N₀. Therefore the side-1 contacts of C and Z are the singletons s and q in some order. Moreover p,r are both in C. Indeed if p were in the third block, this block would cross the cut changing p alone from N₁, since it is pure on side 0 of N and nonsingleton. The block C would still cross. That cut is the i cut of order +. The same argument with the j cut of order − applies to r.

Symmetrically in U the crossing block C′ contains q,s and one of p,r, and Z′ is z with the other one of p,r. But then all four intersections of C,Z with C′,Z′ occur, witnessed by z and private binary gaps. This is a cycle in the active incidence graph, a contradiction.

Thus the four joint omissions retaining T,U all use a single order. This order is common to all choices of T,U, since any two such pairs can be retained in one joint omission. Choose names such that the order is +.

#### Losing the last blocker

At least two omissions retaining i deny q on side 1, by the five-omission bound. One retains j as well. No completion of N and no order + can occur in that omission. Thus it uses order −. It must lose all blockers of some Nₜ, and it retains every blocker of the other completion since no ternary blocks both.

Neither edge can put z on side t. Otherwise its cut differs from Nₜ by a single private gap of the corresponding binary. Since Nₜ is allowed among the retained columns, the private neighbor move gives Nₜ in this omission, impossible.

Thus both edges put z on side 1−t. The extreme-position rule for a retained blocker of N with this value excludes order + whenever this blocker is retained. But this same blocker occurs with order + when retained with a blocker of Nₜ, a contradiction.

This excludes the diagonal and completes the exclusion of six ternaries at seventeen labels.

## Conclusion

The profiles from Part A have all been excluded. This proves the seventeen-label step. R and desks 23522 and 23526 now leave exactly eight columns and thirteen to sixteen labels for a minimum, if one exists. Only the case of four ternaries with at most one shared ternary gap incidence required a calculation here.

## Appendix. Replay programs

### four17.py

SHA-256 with LF line endings is `4929358c75480d072a3162121d1ec9f7982d0cb26529b0e98a2187c907dd0bfb`.

```python
"""Four-ternary projections on seventeen labels, Python 3.10+."""
from functools import cache, lru_cache
from itertools import chain, product, combinations, permutations, combinations_with_replacement
from collections import Counter
import sys

@cache
def rooted(n):
    ans=[]
    def extend(r,t,lo):
        if r==0:
            ans.append(tuple(t));return
        for i in range(lo,r+1):
            for a in rooted(i):
                if t and i==lo and a<t[-1]:continue
                extend(r-i,t+[a],i)
    extend(n-1,[],1)
    return ans

def adjacency(tree):
    adj=[]
    def rec(t):
        r=len(adj);adj.append([])
        for a in t:
            x=rec(a);adj[r].append(x);adj[x].append(r)
        return r
    rec(tree);return adj
def canon(g):
    def rec(i,p):
        return tuple(sorted(rec(x,i) for x in g[i] if x!=p))
    return min(rec(i,-1) for i in range(len(g)))
def trees(n):
    return sorted({canon(adjacency(a)) for a in rooted(n)})

def pairings(E):
    if not E:
        yield ();return
    for i in range(1,len(E)):
        for a in pairings(E[1:i]+E[i+1:]):
            yield ((E[0],E[i]),)+a

def colored(c=4):
    n=2*c+1
    for shape in trees(n):
        g=adjacency(shape)
        edges=[(i,j) for i in range(n) for j in g[i] if i<j]
        paths=[0]*n
        for j,(u,v) in enumerate(edges):
            paths[v]=paths[u]|(1<<j)
        parts={}
        for a,b in combinations(range(n-1),2):
            vals=[x&((1<<a)|(1<<b)) for x in paths]
            remap={v:i for i,v in enumerate(sorted(set(vals)))}
            parts[a,b]=tuple(remap[v] for v in vals)
            assert len(remap)==3
        for P in pairings(list(range(n-1))):
            yield tuple(parts[e] for e in P)

D=range(4)
V=range(9)
FULL=(1<<len(V))-1
PAIRS=tuple(combinations(D,2))

def data(t):
    parts=[[sum(1<<v for v in V if c[v]==a) for a in range(3)] for c in t]
    zones=[]
    for i,j in PAIRS:
        cells=[a & b for a in parts[i] for b in parts[j] if a & b]
        assert len(cells)==5
        # Each hub is the state meeting all three of the opposite kind.
        def hub(i,j):
            return next((a for a in parts[i] if all(a&b for b in parts[j])),0)
        zones.append((i,j,cells,hub(i,j),hub(j,i)))
    return parts,zones

def permissions(zones,empty):
    # Branch on five jointly active pairs, or name one missed zone.
    choices=[]
    for i,j,cells,hi,hj in zones:
        opts=[]
        if hi and hj:
            opts.append(tuple(hj if u==i else hi if u==j else FULL for u in D))
        for z in cells:
            if not z&~empty:
                opts.append(tuple(FULL if u in (i,j) else FULL^z for u in D))
        if not opts:return
        choices.append(opts)
    candidates={(FULL,)*4}
    for opts in sorted(choices,key=len):
        candidates={tuple(p&q for p,q in zip(a,b)) for a in candidates for b in opts}
        candidates={a for a in candidates if min(a)>0}
    yield from candidates

def union(items):
    mask=0
    for i in items:mask|=i
    return mask

def tables(signatures,vertices,repeat,av):
    # X at the specified vertices. An owner u has exactly two Y labels.
    x=tuple(sorted(signatures[v] for v in vertices+repeat))
    ids={ (u,a):1<<(3*u+a) for u in D for a in range(3) }
    one=two=0
    for (u,a),bit in ids.items():
        n=sum(s[u]==a for s in x)
        if n<2:one|=bit
        if n==0:two|=bit
    options=[]
    for owner in D:
        views=set()
        for v in V:
            if not av[owner]>>v&1:continue
            s=signatures[v]
            row=s[:owner]+(3,)+s[owner+1:]
            views.add(row)
        masks={r:sum(ids.get((u,r[u]),0) for u in D)&one for r in views}
        options.append([(masks[p]|masks[q],masks[p]&masks[q],(p,q))
                        for p,q in combinations_with_replacement(sorted(views),2)])
    # Work through the owner pairs with a bit mask for deficits >=1 and >=2.
    options.sort(key=len)
    suffix=[0]*5
    for u in reversed(D):
        suffix[u]=suffix[u+1]|union(p for p,q,y in options[u])
    def visit(u,d1,d2,y):
        if d1&~suffix[u]:return
        if u==4:
            yield x+tuple(sorted(y))
            return
        for p,q,rows in options[u]:
            yield from visit(u+1,(d1&~p)|(d2&~q),d2&~p,y+rows)
    yield from visit(0,one,two,())

def sortperm(xs):
    return product(*(permutations(i for i,u in enumerate(xs) if u==x) for x in sorted(set(xs))))
@lru_cache(150000)
def cf(lines):
    att=[]
    for u in D:
        att.append(tuple((sum(t[u]==i for t in lines[:9]),sum(t[u]==i for t in lines[9:])) for i in range(3)))
    picks=[list(tuple(chain(*p))+(3,) for p in sortperm(a)) for a in att]
    perms=[tuple(chain(*p)) for p in sortperm([tuple(sorted(a)) for a in att])]
    best=None
    for maps in product(*picks):
        tab=[tuple(maps[u].index(t[u]) for u in D) for t in lines]
        for p in perms:
            cur=tuple(sorted(tuple(t[u] for u in p) for t in tab))
            if best is None or best>cur:best=cur
    return best


def large():
    answers=set()
    shapes=0
    for t in colored():
        shapes+=1
        sig=list(zip(*t))
        parts,zones=data(t)
        for k in range(3):
            for e in combinations(V,k):
                empty=sum(1<<a for a in e)
                vv=tuple(v for v in V if v not in e)
                for av in permissions(zones,empty):
                    if any(not p&~empty and not any(av[u]&p for u in D if u!=i)
                           for i in D for p in parts[i]):continue
                    needed=union(p for i in D for p in parts[i] if p.bit_count()==1
                                 and not any(av[u]&p for u in D if u!=i))
                    if needed.bit_count()>k:continue
                    for repeat in combinations_with_replacement(vv,k):
                        if needed&~union(1<<v for v in repeat):continue
                        for tab in tables(sig,vv,repeat,av):
                            assert k==2
                            answers.add(("triple" if repeat[0]==repeat[1] else "two",cf(tab)))
    assert shapes==4935
    print("tables",Counter(k for k,t in answers),file=sys.stderr)
    for kind,t in sorted(answers):
        print(kind,*("".join(map(str,row)) for row in t))

X=511;Y=512
PRIVATE=[
(3|256,12|256,48|256,192|256),
(3|128,12|128,16|128|256,32|64|256),
(64|128|256,3|64,12|128,48|256),
(3|64,4|64|128,8|128|256,48|256),
(1|64|128,2|64|128,12|256,48|256)]
SHARED=[
(1|2|Y,4|8|Y,16|32|256,64|128|256),
(1|2|Y,4|8|256,16|32|256,64|128|256),
(1|Y|128,2|4|128,8|16|256,32|64|256),
(1|2|Y,4|128|256,8|16|128,32|64|256),
]
def bits(x):
    while x:
        yield x&-x;x&=x-1
def masks(g):
    m=0;h=0
    for x in g:
        h|=m&x;m|=x
    return h
@lru_cache(None)
def partitions(labels,r):
    if not labels:return ((),)
    a=labels[0];out=[]
    for p in partitions(labels[1:],r):
        if len(p)<r:out.append((a,)+p)
        for i in range(len(p)):out.append(p[:i]+(p[i]|a,)+p[i+1:])
    return out
def cellpatterns(G):
    shared=masks(G);P=X&~shared
    # private gaps have their own owner. Only within-owner unions may occur.
    priv=[g&P for g in G]
    for partial in product(*(partitions(tuple(bits(a)),2) for a in priv)):
        cells=tuple(v for p in partial for v in p)
        def ext(b,c):
            if not b:
                if len(c)<=6:yield c
                return
            y=b&-b
            yield from ext(b-y,c+(y,))
            for i,f in enumerate(c):
                if not (f&P) or any(not((f|y)&~g) for g in G):
                    yield from ext(b-y,c[:i]+(f|y,)+c[i+1:])
        yield from ext(shared&X,cells)

def covers(G,cells):
    shared=masks(G);P=X&~shared
    menus=[]
    for f in cells:
        if f.bit_count()<2:continue
        need=set()
        for x,y in combinations(bits(f),2):
            a={i for i,g in enumerate(G) if x&g};b={i for i,g in enumerate(G) if y&g}
            if a<=b or b<=a:need.add(x|y)
        if not need:
            # Three labels, with each column active on zero or >=2,
            # cannot agree wherever active (the median argument).
            if f.bit_count()==3 and all((f&~g).bit_count()!=1 for g in G):
                menus.append((f,[1<<i for i,g in enumerate(G) if (f&~g).bit_count()>=2]))
            continue
        parts=[]
        for i,g in enumerate(G):
            sets={frozenset()}
            for side in range(1<<f.bit_count()):
                block=sum(x for u,x in enumerate(bits(f&~g)) if side>>u&1)
                sets.add(frozenset(xy for xy in need if not xy&g and block&xy and ~block&xy))
            parts.append(sets)
        subs={sum(1<<i for i,s in enumerate(a) if s) for a in product(*parts) if set().union(*a)==need}
        mins=[s for s in subs if not any(m!=s and not m&~s for m in subs)]
        menus.append((f,mins))
    for choice in product(*(s for f,s in menus)):
        if any(x&y for x,y in combinations(choice,2)):continue
        yield tuple(sum(f for (f,_),m in zip(menus,choice) if m>>i&1) for i in D)

def allowed(G,cells,row,add,clean):
    parts=cells+((Y,) if add else ())
    shared=masks(G)
    for t in partitions(parts,3):
        valid=True
        for f,g in zip(row,G):
            if not f:continue
            for b in t:
                if b&f:continue
                if b&g and (clean or b&g&~shared) and (b&~g or b.bit_count()<2):
                    valid=False;break
            if not valid:break
        if valid:yield t

def accepts(t,u,marked):
    pairs={(i,j) for i,x in enumerate(t) for j,y in enumerate(u) if x&y}
    p=len(pairs)
    if p>len(t)+len(u)-1:return False
    if p==5:
        # double star. y must be in hub against a nonowner.
        ra=[i for i in D if all((i,j) in pairs for j in range(3))]
        rb=[j for j in D if all((i,j) in pairs for i in range(3))]
        if not ra or not rb:return False
        if marked and not sum(t)&Y and not u[rb[0]]&Y:return False
        if marked and not sum(u)&Y and not t[ra[0]]&Y:return False
    if p==4:
        if len(set(i for i,j in pairs))==len(set(j for i,j in pairs))==2:return False
    return True
def tuples(g,c,r,marked):
    A=list(allowed(g,c,r,False,not marked));B=list(allowed(g,c,r,marked,True))
    def same(t):return sum(1<<i for i,(x,y) in enumerate(combinations(c,2)) if any(u&x and u&y for u in t))
    if any(all(any(v&x and v&y for v in p) for p in A+B) for x,y in combinations(c,2)):return
    eq={q:same(q) for q in A+B}
    both={t:[u for u in B if u>=t and accepts(t,u,marked)] for t in B}
    for a in A:
        aa=[b for b in B if (marked or b>=a) and accepts(a,b,marked)]
        if any(all(eq[a]&eq[b]&(1<<i) for b in aa) for i in range(len(c)*(len(c)-1)//2)):continue
        aa=set(aa)
        for b in aa:
            bb=aa.intersection(both[b])
            for x in bb:
                bad=eq[a]&eq[b]&eq[x]
                for y in bb.intersection(both[x]):
                    if bad&eq[y]:continue
                    yield a,b,x,y


def small():
    rows=[]
    for mode,patterns in enumerate((PRIVATE,SHARED)):
        for g in patterns:
            for cells in cellpatterns(g):
                for sep in covers(g,cells):
                    for cols in tuples(g,cells,sep,mode):
                        entries=tuple(x for col in cols for x in col+(0,)*(3-len(col)))
                        rows.append((mode,)+g+sep+entries)
    print("projections",Counter(q[0] for q in rows),file=sys.stderr)
    for record in sorted(rows):print(*record)

if __name__=="__main__":
    if not __debug__ or sys.argv[1:] not in (["large"],["small"]):
        raise SystemExit("Use large or small with assertions enabled.")
    (large if sys.argv[1]=="large" else small)()
```

### four17.cpp

SHA-256 with LF line endings is `c9e69d2b3c77527b4f6f72bbec8a140edc9327137f1ef8b1d539e204bbbbf4a6`.

```cpp
// C++20. Read the full output of four17.py. Run large and small separately.
#include <algorithm>
#include <set>
#include <utility>
#include <numeric>
#include <array>
#include <bit>
#include <cassert>
#include <iostream>
#include <map>
#include <string>
#include <vector>
using namespace std;
using U=unsigned;
constexpr U X=511, all=(1u<<17)-1;
using Gaps=array<U,4>;
using Ternary=array<U,3>;
struct Binary { U a,b; };
using Family=array<Binary,4>;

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
 CSP(const array<Ternary,4>&T,const Family& bs){
  for(int i=0;i<4;++i){
   int g=all^(T[i][0]|T[i][1]|T[i][2]),x=g&-g,y=g-x;
   assert(popcount((unsigned)g)==2);
   for(int a=0;a<3;++a)for(int b=0;b<3;++b){
    Ternary t=T[i];t[a]|=x;t[b]|=y;
    for(int j=0;j<3;++j)dom[i].emplace_back(t[j],t[(j+1)%3]);
   }
   U mask=all^bs[i].a^bs[i].b;
   for(U p=mask;;p=(p-1)&mask){
    dom[4+i].emplace_back(bs[i].a|p,0);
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

struct Counts {
    long long tables=0, systems=0, tested=0, connected=0, remaining=0, displays=0;
};
struct Check {
    array<Ternary,4> T{};
    array<vector<Binary>,1024> possibilities;
    array<bool,1024> known{};
    Family chosen{};
    Gaps force{};
    bool marked;
    array<int,1024> sep{};
    int permitted(U g){
       int& ret=sep[g];
       if(!ret){
           ret=16;
           for(auto q:options(g)){
              if(crosses(q,3))ret|=1;
              if(crosses(q,5))ret|=2;
              if(crosses(q,6))ret|=4;
              if(crosses(q,12))ret|=8;
           }
       }
       return ret;
    }
    int kind;
    Counts& count;

    Check(bool m,int k, Counts& cnt):marked(m),kind(k),count(cnt){}
    bool fits(U s) const {
        for(auto& t:T){
            int split=0;
            for(U b:t)if((b&s)&&(b&~s))++split;
            if(split>1)return false;
        }
        return true;
    }
    const vector<Binary>& options(U g){
        auto& out=possibilities[g];
        if(known[g])return out;
        known[g]=true;
        vector<U> comp;
        for(U h=all^g;h;h&=h-1)comp.push_back(h&-h);
        // If a block contains both a gap and an active label,
        // no other block of its ternary can cross the binary cut.
        for(auto& t:T)for(U r:t)if((r&g)&&(r&~g)&&(!marked||&t!=&T[0]))
            for(U s:t)if(r!=s&&(s&~g)){
                U part=s&~g;
                for(int i=int(comp.size())-1;i>=0;--i)if(comp[i]&part){
                    part|=comp[i];
                    comp.erase(comp.begin()+i);
                }
                comp.push_back(part);
            }
        // Choose the first side, keeping the last component on side two.
        for(U m=1;m<(1u<<(comp.size()-1));++m){
            U a=0;
            for(U h=m;h;h&=h-1)a|=comp[countr_zero(h)];
            U b=all^g^a;
            if(popcount(a)<2||popcount(b)<2)continue;
            bool ok=false;
            for(U p=g;;p=(p-1)&g){
                if(fits(a|p)){ok=true;break;}
                if(!p)break;
            }
            if(ok)out.push_back({a,b});
        }
        return out;
    }
    bool crosses(Binary q,U p) const {
        return (q.a&p)&&(q.b&p);
    }
    bool connected(U shared) const {
        // At each private label, form the union of the cliques avoiding it.
        for(U y=1;y<=all;y<<=1)if(!(y&shared)){
            U reach=(all^y)&-(all^y);
            auto add=[&](U b){if(!(b&y)&&(b&reach))reach|=b;};
            for(U old=0;old!=reach;){
                old=reach;
                for(auto& t:T)for(U b:t)add(b);
                for(auto q:chosen){add(q.a);add(q.b);}
            }
            if((reach|y)!=all)return false;
        }
        return true;
    }
    void search(const Gaps& g,U shared,int i){
        if(i==4){
            ++count.tested;
            if(!connected(shared))return;
            ++count.connected;
            CSP solver(T,chosen);
            if(solver.check(255)){++count.displays;return;}
            ++count.remaining;
            cerr<<"SURVIVOR ";
            for(auto& t:T)for(U s:t)cerr<<s<<" ";
            for(auto v:chosen)cerr<<v.a<<"/"<<v.b<<" ";
            cerr<<"\n";
            return;
        }
        for(auto q:options(g[i])){
            if(force[i]&&!crosses(q,force[i]))continue;
            bool ok=true;
            for(int j=0;j<i;++j)
                if(crosses(q,chosen[j].a)&&crosses(q,chosen[j].b))ok=false;
            if(!ok)continue;
            chosen[i]=q;
            search(g,shared,i+1);
        }
    }
    void one(const Gaps& g){
        U used=marked?512:0,shared=0;
        for(U m:g){shared|=used&m;used|=m;}
        ++count.systems;
        if(kind==2){search(g,shared,0);return;}
        int need=0;
        if((shared&3)!=3)need|=1;
        if(kind==1){
            if((shared&12)!=12)need|=8;
        }else{
            if((shared&5)!=5)need|=2;
            if((shared&6)!=6)need|=4;
        }
        for(U m:g){int p=permitted(m);if(possibilities[m].empty())return;need&=~p;}
        if(need)return;
        search(g,shared,0);
    }
};
using Mat=array<Ternary,4>;
void report(string title,long long rows,const Counts& c){
    cout<<title<<" input "<<rows<<" tables "<<c.tables<<" gap systems "<<c.systems
        <<" tested "<<c.tested<<" connected "<<c.connected
        <<" displays "<<c.displays<<" remaining "<<c.remaining<<endl;
}

vector<Gaps> families[2][2];
void prep(int two,int marked){
 set<Gaps> pool;
 vector<Gaps> proto{
  {259,268,304,448},
  {131,140,400,352},
  {448,67,140,304},
  {67,196,392,304},
  {193,194,268,304}
 };
 if(marked)proto={
  {515,524,304,448},
  {515,268,304,448},
  {641,134,280,352},
  {515,388,152,352}
 };
 for(auto& m:proto){
   array<U,9> x;iota(x.begin(),x.end(),0);
   do{
     Gaps g{};
     U s=marked?512:0,r=0;
     for(int j=0;j<4;++j){
       g[j]=m[j]&512;
       for(U z=m[j]&511;z;z&=z-1)g[j]|=1u<<x[countr_zero(z)];
       r|=s&g[j];s|=g[j];
     }
     bool ok=true;
     for(U c:(two?array<U,2>{3,12}:array<U,2>{7,0}))if(c&~r){
       if(popcount(c&~r)>2)ok=false;
       for(U a:g)if((a&c&~r)&&(c&~a))ok=false;
     }
     if(ok){sort(g.begin(),g.end());pool.insert(g);}
   }while(next_permutation(x.begin(),x.end()));
 }
 families[two][marked]={pool.begin(),pool.end()};
 cerr<<"families "<<marked<<" "<<two<<" "<<families[two][marked].size()<<endl;
}
bool large(){
 for(int m:{0,1})for(int k:{0,1})prep(k,m);
 Counts stats[2];
 long long n=0;
 string kind;
 while(cin>>kind){
    vector<string> rows,y;
    map<string,int> cells;
    for(int i=0;i<17;++i){
       string row;cin>>row;
       assert(cin&&row.size()==4&&row.find_first_not_of("0123")==string::npos);
       if(row.find('3')!=string::npos)y.push_back(row);else cells[row]++;
    }
    for(int r=3;r>=1;--r)for(auto&[row,c]:cells)if(c==r)rows.insert(rows.end(),c,row);
    assert(rows.size()==9&&y.size()==8&&cells.size()==7);
    bool two=kind=="two";
    assert(two||kind=="triple");
    assert((rows[0]==rows[1])&&(two?(rows[2]==rows[3]):(rows[0]==rows[2])));
    for(int pos=-1;pos<8;++pos){
       if(pos>0&&y[pos]==y[pos-1])continue;
       int marked=pos>=0;
       auto z=rows;
       if(marked)z.push_back(y[pos]);
       for(int j=0;j<8;++j)if(j!=pos)z.push_back(y[j]);
       Check solver(marked,two,stats[marked]);
       int gap=marked?int(y[pos].find('3')):0;
       for(int i=0;i<4;++i)for(int j=0;j<17;++j){
          int v=z[j][(gap+i)%4]-'0';
          if(v<3)solver.T[i][v]|=1u<<j;
       }
       ++stats[marked].tables;
       for(auto& g:families[two][marked])solver.one(g);
    }
    ++n;
 }
 for(int m:{0,1})report(m?"large1":"large0",n,stats[m]);
 return n==14506&& !stats[0].remaining && !stats[1].remaining;
}
int hub(int code){
 for(int a=0;a<3;++a)if((code>>(3*a)&7)==7)return a;
 return -1;
}
struct Ext {
 Mat base{};
 Gaps g{},force{};
 vector<array<int,4>> opts[4];
 bool marked;
 Counts& stats;
 Ext(bool m,Counts& c):marked(m),stats(c),core(m,2,c){}
 U mult=0;
 bool role(int t,U b) const {
  for(int i=0;i<4;++i)if(force[i]&&!(b&force[i])&&(b&g[i])&&(!marked||t||(b&g[i]&~mult)))return false;
  return true;
 }
 bool partial(const Mat& t,U sub){
  for(int a=0;a<4;++a)for(int b=0;b<a;++b){
    auto&A=t[a];auto&B=t[b];
    int p=0,q=0;
    for(int i=0;i<3;++i)for(int j=0;j<3;++j)if(A[i]&B[j]){
       p|=1<<(3*i+j);q|=1<<(3*j+i);
    }
    int s=popcount((U)p);
    if(s>5)return false;
    if(s<4)continue;
    if(s==4){
      auto missing=[](int x){return !(x&7)||!(x&56)||!(x&448);};
      if(missing(p)&&missing(q))return false;
      continue;
    }
    int i=hub(p),j=hub(q);
    if(i<0||j<0)return false;
    if(((sub^(A[0]|A[1]|A[2]))&~B[j])||((sub^(B[0]|B[1]|B[2]))&~A[i]))return false;
  }
  return true;
 }
 Check core;
 void fill(const Mat&t,int pos,int start){
    if(pos==17){
        ++stats.tables;
        core.force=force;
        core.T=t;
        for(auto m:g){
            core.known[m]=false;
            core.possibilities[m].clear();
        }
        core.one(g);
        return;
    }
    int owner=(pos-9)/2;
    auto& choices=opts[owner];
    for(int h=start;h<int(choices.size());++h){
        auto z=t;
        for(int i=0;i<4;++i)if(i!=owner)z[i][choices[h][i]]|=1u<<pos;
        bool ok=true;
        for(int i=0;i<4;++i){
            int deficit=0;
            for(U b:z[i])deficit+=max(0,2-popcount(b));
            if(deficit>16-pos-max(0,10+2*i-max(pos,8+2*i))){ok=false;break;}
        }
        if(ok&&partial(z,(1u<<(pos+1))-1))
            fill(z,pos+1,pos%2?h:0);
    }
 }
 void run(){
    U seen=marked?512:0;
    for(auto h:g){mult|=seen&h;seen|=h;}
    for(int k=0;k<4;++k)for(int code=0;code<27;++code){
        int z=code;
        bool ok=true;
        array<int,4> row{};
        auto t=base;
        for(int i=0;i<4;++i)if(i!=k){
            int a=z%3;z/=3;
            if(!role(i,t[i][a])){ok=false;break;}
            row[i]=a;t[i][a]|=1024;
        }
        if(ok&&partial(t,marked?2047:1535))opts[k].push_back(row);
    }
    for(auto&r:opts)if(r.empty())return;
    fill(base,marked?10:9,0);
 }
};
bool small(){
 Counts stats[2];
 int n[2]={},m;
 while(cin>>m){
  assert(m==0||m==1);
  Ext e(m,stats[m]);
  for(auto& h:e.g)cin>>h;
  for(auto& f:e.force)cin>>f;
  for(auto& t:e.base)for(auto& h:t)cin>>h;
  assert(cin);
  e.run();
  ++n[m];
 }
 for(int j:{0,1})report(j?"small1":"small0",n[j],stats[j]);
 return n[0]==9666&&n[1]==15147&&!stats[0].remaining&&!stats[1].remaining;
}
int main(int argc,char** argv){
 if(argc!=2)return 2;
 string size=argv[1];
 if(size=="large")return !large();
 if(size=="small")return !small();
 return 2;
}
```
