# Two exclusions for the exceptional component

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

Consider a finite family of characters with at most five states each. Suppose all subfamilies of at most seven characters display, yet the entire family does not. Minimize the number of characters, then the number of taxa, then the sum of the state counts. We work with eight characters on sixteen taxa in this minimum.

Continue the case of five ternaries and three binaries where exactly one ternary gap is nonprivate. By [desk 23669](https://github.com/mahdip72/left-to-solve-biology/blob/d69f2a62dea4484c6dea5c985698310c93b0b0a4/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-15.md) all columns have five states. By [desk 23679](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md), the singleton has one binary coowner and there must be a repeated complete signature on the ternaries. The only remaining pattern is D of [desk 23680](https://github.com/mahdip72/left-to-solve-biology/blob/b221497c5c0bdd8e7bac2e0859b94abaa0c2745e/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-19.md) and [desk 23681](https://github.com/mahdip72/left-to-solve-biology/blob/488f19010786ccee5a28f707df377b5da2e60f22/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-20.md).

**Partial result for review.** In the two-component reduction of [desk 23683](https://github.com/mahdip72/left-to-solve-biology/blob/a305d64369903c2cf390633542b86edc32904ec9/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-22.md), the component away from the exterior clique cannot be the singleton $y$ or the pair $b,y$. It must contain at least one of $c,d$. The cases containing such a member remain open here.

## Background

The notes [R](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md), [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md), [desk 23526](https://github.com/mahdip72/left-to-solve-biology/blob/7e315a23e72a1e66ae298dee6b4244083fe68645/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-8.md) and [desk 23535](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md) restrict the minimum to eight characters and thirteen through sixteen taxa. At sixteen taxa [desk 23627](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md), [desk 23629](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md), [desk 23649](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md) and [desk 23656](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md) leave four or five nonbinary characters, with at least one four-block or larger character in the case of four. These are candidate results for review.

In this series we use prior work by 0thomas, greenpendulum, mettavector and Alex-Bouchet, the rooted tests by ururk in [PR 358](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/358) and the method of private mergers by TanmayPatil-1 in [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478) §15. We do not use the seven-character arity claim or the five-state bound in that PR.

## Terminology and estimates

A display is a tree with the taxa as leaves on which each character has disjoint state hulls. Columns are characters, labels are taxa, a block is a nonsingleton state, and a gap is a singleton. A binary has two blocks and a ternary has three. Nonbinary columns are also called coordinates. A gap is private when its label is a gap in no other column. The owner of a private gap is its column. Each label has at least one gap, by [M §1](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#1-the-graph-at-a-private-gap). Here M denotes Part M of R. Each binary needs a shared gap by [M §13](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#13-gap-count). We write sets additively for disjoint unions. The restriction to a proper set of labels displays. An omission drops a column, a deletion drops a label. All single omissions display.

A taxon-minimal essential obstruction fails to display, but every omission and every deletion displays. Write E for the total number of blocks over two per column, and e for the total gap count over one per label. Thus E+e is the number of states across all columns less twice the number of columns and less the number of labels. We use the [private merger bound](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#a-five-omission-bound-for-private-gaps), [Part A of the seventeen-label note](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-framework), and the [weak test with a companion](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa). The term weak refers to a necessary assignment test on the separate blocks of a column before imposing the order for its away blocks.

## The four patterns

There are five ternaries and three binaries. The five ternaries have disjoint gap pairs. Exactly one of their gaps, $y$ in $H$, is shared, with one binary. Call the other four ternaries clean. A complete label is active in all five ternaries.

The six complete labels consume eight binary gap incidences. They therefore include one universal gap or two gaps each with two binary owners. Up to names the binary gap sets are

$$
\begin{array}{c|ccc}
 &G_i&G_j&G_k\\ \hline
 A & yaz&zbc&zde\\
 B & yab&zwc&zwd\\
 C & yzw&zab&wcd\\
 D & azw&yzb&wcd
\end{array}
$$

For the double occurrences this follows by separating equal owner sets from unequal ones and using that each binary needs a shared gap.

The [mixed-cell proof](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#mixed-cells) with [the tie check](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md#the-gap-in-exactly-two-binaries) applies. Nine labels have no binary gap. The two different binary end contacts in the path argument cannot both be gaps of a ternary, and the ternaries have disjoint gaps. Thus a cell, the set of complete labels with one fixed signature, is contained in the gap set of any private owner in it. A pair whose sets of gap owners are comparable by inclusion needs a separator, a binary putting them in distinct blocks. Otherwise on deleting the more gapped member we could restore it beside the other. A binary cannot separate two cells since two blocks of a distinguishing ternary would cross its cut.

We will use the [private merger bound](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#a-five-omission-bound-for-private-gaps), [weak passage](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa), [reciprocal separation](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#reciprocal-separation), [the bound for paired owners](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair) and [the seven-column mobility test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#result-for-seven-columns). With three binaries at most one pair of gaps private to one owner can share a signature. Each such pair needs a different separator outside all the owners of these pairs.

Call a ternary other than $H$ clean. For a binary separating a pair let the root in each ternary be the block containing that pair. Any other block containing a private gap of the separator lies wholly in its gap set. Otherwise it would force a private merger in all six omissions keeping both columns. In a clean row the same holds for every gap by mobility. Here the crossing and one other active contact use at most three witnesses, and the two private gaps of a dropped clean row need new singletons. Also recall the [double-star and nested-block restrictions](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md#the-saturated-pairs). A saturated pair of ternaries with five active contacts is a double star with all opposite gaps in the centers. In a pair with four active contacts, two meeting blocks with three complementary contacts cannot agree or differ by just a private singleton, by [the one-undecided-label test](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md#enumerating-the-initial-triangle).

## The two components

The binary and exceptional ternary gaps are

$$
G_i=\{a,z,w\},\qquad G_j=\{b,y,z\},\qquad G_k=\{c,d,w\},\qquad G_H=\{y,h\}.
$$

By [desk 23682](https://github.com/mahdip72/left-to-solve-biology/blob/763832f11cca3cfab75b92b3e51fe7cd2bb6f2e9/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-21.md) and [desk 23683](https://github.com/mahdip72/left-to-solve-biology/blob/a305d64369903c2cf390633542b86edc32904ec9/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-22.md) the only repeated cell is $F=\{z,w\}$. A root in a ternary is the block on $F$, and its two other blocks are away blocks. We use side 0 in $j$ at $w$, and side 0 in $k$ at $z$. Let $\Omega$ consist of the ten labels active in both $j,k$. The joint active values there are among 01,11,10 and at most two of these are occupied. In a graph on all labels outside $F$, put a clique on $\Omega$ and on each ternary away block. There are exactly two components. Write $Y$ for the one containing $y$. Then

$$
y\in Y\subseteq \{y,b,c,d\},
$$

and the other component contains all of $\Omega$.

Call an omission or a taxon deletion outside $F$ denying if it has no display with a cherry on $F$. We recall the [cut argument](https://github.com/mahdip72/left-to-solve-biology/blob/a305d64369903c2cf390633542b86edc32904ec9/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-22.md#the-shared-pair). At least two omissions deny, and omitting either $j$ or $k$ permits the cherry. In a denying display the cuts of $j,k$ occur in this order on the path from $w$ to $z$ and have disjoint 0 sides. Each retained away clique avoids this path, so its labels lie in one region 01,11,10. Each original away block is therefore monochromatic in $j,k$ wherever active.

The following implications will be useful.

* If 01 is missing on $\Omega$, a nonempty subset of $c,d$ forms the rest of the $j$ block on $w$. Some member survives any denial, and every surviving member is separated from the exterior clique $\Omega$ in the remaining graph. The analogous statement for a missing 10 uses $b,y$ with $z$ in $k$.
* If 01 and 10 both occur, the middle region 11 is missing. A denial must put at least one of $c,d$ and one of $b,y$ in that region. Otherwise the cuts could be made to coincide and permit the cherry. These two labels are separated from the surviving $\Omega$.

### A useful form of the marker argument

We record the part of [the connected-case proof](https://github.com/mahdip72/left-to-solve-biology/blob/a305d64369903c2cf390633542b86edc32904ec9/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-22.md#the-marker-count) which needs only a small connected graph on a subset of the labels.

Suppose omission of $i$ admits the cherry. Let $D$ be the set of denying taxon deletions outside $F$. Use a graph of the same form on the other component. Take $X$ to be the complement of $F+Y$. It is a union of whole away cliques and possibly singleton vertices. Make a clique on an exterior set $E_0\subseteq X$ containing all nine private ternary gaps. Suppose the resulting graph on $X$ is connected and the following hold.

1. $D$ consists of at most three vertices of $X$ comparable in the cut order away from $E_0$. Here $u$ below $v$ means removal of $v$ disconnects $u$ from the surviving $E_0$. In particular at most one member of $D$ is exterior.
2. At most three vertices of $X$ are outside $E_0$, and all are complete.
3. If omission of $H$ denies, it disconnects the graph on $X$.

These conditions are impossible. To check this, identify $F$ to one marker $m$, a gap in $i$ with the active values in $j,k$. There are at least two denying ternary omissions. For each, choose a column-minimal incompatible marker family after that omission, then a taxon-minimal restriction $K$. The three binaries and $m$ survive and only members of $D$ can be lost. By [the marker estimate](https://github.com/mahdip72/left-to-solve-biology/blob/a305d64369903c2cf390633542b86edc32904ec9/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-22.md#the-marker-count), if $q$ ternaries are missing, $\epsilon$ indicates that $H$ is missing and $s$ discarded labels were private gaps of missing ternaries, then

$$
E(K)\le5-3q+\epsilon+s,\qquad E(K)+e(K)\le6-3q+s.
$$

Here at least twelve labels remain and $s\le1$, so $q=1$ by the same six-column bounds. This count uses only the original gap sets and the number of possible losses.

Every denying clean row has to lose a gap. Otherwise the seven-column bounds require exactly three lost labels, with both available block losses giving singletons at the gaps of the omitted row. Take a shortest path from the highest of the three to the last through the middle. Every clique supplying an edge of this path is an away block with at most one member outside the three, itself nonexterior. Indeed any other exterior contact bypasses a cut, and there are only three nonexterior vertices. Such a block cannot be retained since it wastes a loss. But the two edges at the middle vertex of a shortest path cannot both come from one column.

There must therefore be one exterior member $r$ of $D$, with a clean denial $T$ with gaps $r,u$ and the other denial $H$ with gaps $y,h$. There are exact away pairs $r,u$ and $r,h$ in rows $R,S$, respectively, since $u,h$ must gain singletons, the marker survives, and only $r$ among the losses can have an away edge to either. The vertices below $r$ include a neighbor $x$ in an away block of a row $W$. In particular $x$ is complete.

If $R$ is clean, the contacts at $F,r,u,h$ of $R,S$ are four with a degree-two pair block. Hence $x$ lies in the root of $R$, and its remaining block is contained in $\{h\}+G_S$. But comparing $R,W$ at $F,r,u,x$ puts that entire remaining block in $G_W$. Here $u$ is active in $W$, since $T$ misses $r$. This contradicts disjointness of $G_S,G_W$.

Thus $R=H$. In comparison with $W$ we again have four contacts at $F,r,u,x$. If $x$ is in the root of $H$, the remaining block of $H$ is in $G_W$, a subset of the exterior clique. If $x$ is in that remaining block, every $W$-active label there belongs to the $W$ block through $r$. As the block on $x$ cannot contain exterior labels, all its labels are $W$-active. Removal of these edges therefore leaves the graph connected, contrary to condition 3. This proves the marker argument.

## The exceptional component cannot be one label

Assume $Y=\{y\}$, so $y$ is in each clean root. First take $E_0=\Omega$, with three other vertices $b,c,d$. The graph on $X$ is connected.

If 01 is missing, every denial separates all surviving members of a fixed nonempty subset of $c,d$, with at least one surviving. Thus omission of $i$ cannot deny and a denying omission of $H$ must disconnect this graph. The denying taxon deletions form a chain above a fixed required label. Choose one with no other required label below it. Its own deletion cannot deny. With at most three nonexterior vertices this gives $|D|\le3$, so the marker argument applies.

### Both outer regions occupied

Suppose that 01 and 10 both occur. Every denial disconnects at least one of $c,d$ from $\Omega$. Thus the conditions on omissions in the marker argument hold. If $y$ has $k$ value 0, every denial must also disconnect $b$, giving the same chain bound.

Take $y$ on side 1 of $k$. Every clean root crosses $k$ at $z,y$. Hence in clean rows an away occurrence of $c$ or $d$ can only be their pair, by private confinement since $w$ is already in the root. We claim all denying taxon deletions are comparable. Otherwise incomparable cuts must disconnect $c$ and $d$ separately. In particular $c,d$ have no away edge to one another. Thus their connections to $\Omega$ start with separate away blocks in $H$. Each has at most one exterior contact, since a single vertex can cut its label off from $\Omega$.

There is a clean denying omission, since at least two ternaries deny. So at least one of the two $H$ blocks just considered must miss $\Omega$, and it must contain $b$. But a block containing $b$ and one of $c,d$ forces the root to avoid both $j$-side 1 and $k$-side 1 by private confinement. There is no place for the remaining exterior contacts. This proves comparability. The lowest denying vertex has another vertex below it, so there are at most three, and the marker argument applies again.

### A missing 10 with b on side 0 of k

The required labels in this terminal, apart from $z$, are some of $b,y$. Suppose they include $b$. Every denial that retains $b$ disconnects it from $\Omega$, giving the conditions on omissions and putting all of $D$ on a chain ending at or above $b$. We only have to exclude a chain of four, necessarily $r,A,B,b$ with $r$ exterior and $\{A,B\}=\{c,d\}$.

The consecutive edges exist as entire away pairs, since no other vertices can intervene and a third member would bypass a cut. In the row with pair $B,b$, the root has no exterior label by private confinement. Thus $A$ belongs to that root since the third block contains exterior labels and $A$ is below $r$. In the row with pair $A,B$, the only possible away neighbor of $b$ is already used, so $b$ is in its root. This gives four intersections on $F,A,B,b$. The chain is impossible and the marker argument applies.

### A missing 10 with only y on that terminal

Now the $k$ block on $z$ is $z,y$. Its other block is all of $\Omega$ together with $b$. In this paragraph call this other block $K_1$.

The labels of $K_1$ active in $i$ have a single $i$ value. Otherwise the pair $i,k$ has three occupied corners, with the $k$ leaf $z,y$ containing the $i$ gap $z$. Drop $k$ and merge $z$ toward $y$ in $i$. The merger is forced by the three active contacts, so all seven columns are essential and only sole contact witnesses can be lost. There are at most two such labels, $y$ and possibly a sole witness $t$ in $K_1$. The two private gaps $c,d$ of $k$ must gain singleton states. Their shrinking blocks must be away from $F$ and so cannot use $y$. Hence two distinct ternaries must have the pairs $c,t$ and $d,t$.

Each of those roots avoids $K_1$, by private confinement since $t$ is in $K_1$. Thus both third blocks contain at least eight labels of $K_1$. They intersect. This adds a fifth contact to those on $F,c,d,t$, with a pair of degree two. This contradiction proves the single-value assertion.

Use now

$$
E_0=K_1-\{a\},\qquad X-E_0=\{a,c,d\}.
$$

All private ternary gaps are still exterior. The graph is connected, since a component avoiding $E_0$ would consist of complete labels different from $F$ with distinct signatures, impossible by the [cherry argument](https://github.com/mahdip72/left-to-solve-biology/blob/a305d64369903c2cf390633542b86edc32904ec9/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-22.md#consequence).

Let $B$ consist of those of $c,d$ having $i$ value opposite to $E_0$. It is nonempty since $y$ alone cannot make up a block. In any denial $y$ survives and $i$ is retained. Indeed if $y$ were lost the $k$ column would be vacuous and the cherry could be made by copying at $w$. Without $i$ we could put $y,z$ beside $w$ as a group with $z,w$ a cherry. The $k$ block $z,y$ would see $w$ as a gap, and every clean root contains $y$ as well as $F$. This same operation works if no member of $B$ survives, since the active $i$ partition would then have at most one nonsingleton block.

Every surviving member of $B$ has to be disconnected from $E_0$ in a denial. Suppose otherwise and take a path of away cliques to a first exterior label. Its connected hull misses the $w,z$ path. Thus it stays on the $K_1$ side of the $k$ cut, and it meets both $i$ values. A cutting edge of $i$ lies in this hull and so misses the $w,z$ path. That path is therefore on the $i$ side of $y$, since $y$ is in the opposite terminal of $k$. Move $z,y$ next to $w$, with a cherry on $z,w$. This respects $i$. The $j$ column has gaps on both moved labels, the $k$ block through them has no other member, and all ternary requirements hold as above. This contradicts denial. The argument uses only the remaining cliques and works for a denying omission of $H$ as well.

We again have the chain above one fixed required vertex, now in $B$. Thus all the conditions of the marker argument hold in the new graph. This excludes $Y=\{y\}$.

## The pair b,y cannot form the whole component

Suppose $Y=\{b,y\}$. There is a clean row $T$ with this away pair and they agree throughout the clean rows. They have the same $k$ value by monochromaticity. Thus $i$ must separate them, since otherwise $y$ could be copied beside $b$. By clean mobility the root of $T$, which contains the $i$ gaps $z,w$, is contained in $F+a$. Its large third block contains $c,d$ and exterior labels.

If $b,y$ have $k$ value 0, both $i$ values occur there. Then all $k$-side-1 labels active in $i$ have a common $i$ value by compatibility. The large third block of $T$ has this same value wherever active in $i$, as it cannot cross in addition to $b,y$. This includes $c,d$. There is then only one label opposite in $i$, impossible.

If $b,y$ have $k$ value 1, region 10 must be occupied by an exterior label by the size of the $k$ block through $z$. So 01 is missing or both outer regions occur. Either way every denial must disconnect some member of $c,d$ from $\Omega$. This is impossible on any column omission retaining $T$, since its large block keeps both connected to $\Omega$. At least two omissions must deny. We conclude that $Y$ contains at least one of $c,d$.
