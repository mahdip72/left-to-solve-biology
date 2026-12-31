# Four nonbinary characters with a large block count at sixteen taxa

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

Consider a finite family of characters with at most five states each. Suppose all subfamilies of at most seven characters display, yet the entire family does not. Minimize the number of characters, then the number of taxa, then the sum of the state counts. We work with eight characters on sixteen taxa in this minimum.

**Result.** If exactly four characters have at least three nonsingleton states, and one has at least four, then the block counts must be $4,3,3,3,2,2,2,2$. Every character has five states. The four binary characters cannot all share the same singleton. In particular no five-block column can occur. [The four-ternary case](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md) was treated separately.

The starting count allows six or seven singleton incidences in the four nonbinary characters. At six the proof uses a cell bound, two arguments about pairs in a cell and a finite test of the remaining two block profiles. At seven the proof eliminates a common gap of all four binaries and a two-gap binary. The table of repeated labels records the cases left open. No new lower-bound example is claimed.

## Background

The notes [R](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md), [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md), [desk 23526](https://github.com/mahdip72/left-to-solve-biology/blob/7e315a23e72a1e66ae298dee6b4244083fe68645/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-8.md) and [desk 23535](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md) restrict the minimum to eight characters and thirteen through sixteen taxa. At sixteen taxa [desk 23627](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md), [desk 23629](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md), [desk 23649](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md) and [desk 23656](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md) leave four or five nonbinary characters, with at least one four-block or larger character in the case of four. These are candidate results for review.

In this series we use prior work by 0thomas, greenpendulum, mettavector and Alex-Bouchet, the rooted tests by ururk in [PR 358](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/358) and the method of private mergers by TanmayPatil-1 in [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478) §15. We do not use the seven-character arity claim or the five-state bound in that PR.

## Terminology and estimates

A display is a tree with the taxa as leaves on which each character has disjoint state hulls. Columns are characters, labels are taxa, a block is a nonsingleton state, and a gap is a singleton. A binary has two blocks and a ternary has three. Nonbinary columns are also called coordinates. A gap is private when its label is a gap in no other column. The owner of a private gap is its column. Each label has at least one gap, by [M §1](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#1-the-graph-at-a-private-gap). Here M denotes Part M of R. Each binary needs a shared gap by [M §13](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#13-gap-count). We write sets additively for disjoint unions. The restriction to a proper set of labels displays. An omission drops a column, a deletion drops a label. All single omissions display.

A taxon-minimal essential obstruction fails to display, but every omission and every deletion displays. Write E for the total number of blocks over two per column, and e for the total gap count over one per label. Thus E+e is the number of states across all columns less twice the number of columns and less the number of labels. We use the [private merger bound](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#a-five-omission-bound-for-private-gaps), [Part A of the seventeen-label note](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-framework), and the [weak test with a companion](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa). The term weak refers to a necessary assignment test on the separate blocks of a column before imposing the order for its away blocks.

## How to read the proof

A complete label is active in each coordinate. Its signature lists its four blocks. A cell consists of all complete labels of one signature. A binary separates a cell if both of its blocks meet it. A private pair in a cell consists of two labels with the same private owner. Here a mixed cell at six gaps contains two private labels with different owners. See [the three-coordinate conventions](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#three-nonbinary-columns-with-a-large-block-count-at-sixteen-labels).

We use the [six-binary estimate on ten labels](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md#six-binary-columns-on-ten-labels) and the [seven-column gapless split estimate](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md#seven-essential-columns-with-a-gapless-split). The latter forbids a gapless binary split in a taxon-minimal essential obstruction with seven columns of at most five states each and E+e at most two. Its [full-split consequence](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md#a-test-for-splits-specified-by-two-columns) suffices in several places where we also give a direct count.

| Stage | Argument |
|---|---|
| Count | [Profiles and cells](#profiles-and-cells) |
| Six gaps | [Separators](#at-six-nonbinary-gaps-a-full-supplier-cannot-start-a-path), [partitions](#a-partition-of-the-four-coordinates-at-six-gaps) and [rank](#rank-consequence) |
| Private pairs with different owners | [Possible mixed cells](#the-possible-mixed-cells-at-six-coordinate-gaps), [adjacent contacts](#the-two-private-owners-cannot-have-adjacent-contacts) and [diagonal contacts](#the-diagonal-of-two-private-owners) |
| Finite tests | [Projection](#a-private-and-a-shared-label-in-the-same-cell), [two four-block columns](#finite-check-for-the-single-orbit) and [one five-block column](#five-blocks-at-six-gaps) |
| Seven gaps | [Two special cases](#seven-coordinate-gaps) and [the remaining profiles](#further-reductions-at-seven-coordinate-gaps) |
| Reproduction | [Commands](#reproduction) and [source](#appendix-replay-programs) |

## Profiles and cells

Write $m$ for the total number of blocks on the four coordinates and $D$ for their total gap count. Thus $m\ge13,\ D\le7$. There is no gapless binary. Indeed with only three binaries having gaps even their nine gap positions plus seven nonbinary ones could not supply the singleton cover and the shared binary gaps required by [M §13](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md). Hence the five-omission private merger bound of [narrow, Part IV](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md) applies.

Let $P$ count binary private gaps, $\delta$ the deficit of the binary gap count from twelve, $w$ the number of nonprivate nonbinary gap incidences and $\sigma$ the sum of multiplicities above two at repeated labels. Counting repeated incidences gives

$$
P=20-2D+\delta+w+\sigma\le8.
$$

Thus $D=6$ or $7$. At six all four binaries are full, each with two private gaps and a third shared with one other binary. There are ten complete labels $X$, namely all the binary gaps, and every nonbinary gap is private. At seven the block counts are $4,3,3,3$ with every coordinate having five states.

We use [the weak test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa) at a private gap with a companion in its cell. A separator of a cell is a binary with two blocks meeting that cell. It can separate at most one cell. It cannot separate the cell of a private gap of its own. If a binary $i$ separates a cell $F$, any block in any coordinate which misses $F$ and contains a private gap of $i$ is contained in its gap set $G_i$. Otherwise an active companion forces a private merger in all six joint omissions. All these assertions are the ones in the general observations of [the three-coordinate proof with a large block count](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#three-nonbinary-columns-with-a-large-block-count-at-sixteen-labels), independent of the coordinate count. Two members of a cell with comparable gap sets need a separator by copying after a deletion. An owner of a private pair cannot separate another private pair by [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair) with the assignments of the weak test.

## At six nonbinary gaps a full supplier cannot start a path

Suppose a binary $i$ separates $F$ and has its private gaps $a,b$ in different cells. Write $u$ for its remaining gap. We prove that $u$ must be in the cell of one of $a,b$.

Choose a coordinate $R$ distinguishing $a,b$. Its value at one of them differs from the target value, and the corresponding block has to be confined to $G_i$. Thus after naming them,

$$
R_a=\{a,u\},\qquad R_b=R_F.
$$

At any other coordinate $J$ distinguishing $a,u$, the block $J_u$ differs from the target and contains a companion active in $i$. Here are the details. If $J_b\ne J_F$ it is confined, and cannot be $\{b,u\}$, since that would force $J_a=J_F$ and give four intersections with $R$. Thus it is $\{a,b\}$, in which case $J_u=J_F$ again gives four intersections. If $J_b=J_F$, also $J_a=J_F$, since otherwise $a$ would be alone in its confined block. This proves the assertion in both cases.

Suppose such a $J$ exists. The crossing of $J_F$ forces $u$ onto a fixed side of $i$, say $P_0$. There cannot be two such coordinates. Their forces would agree by joint display, and in every omission retaining $i,R$ at least one would remain. As $R_F$ crosses, $R_a$ forces $a$ onto the side of $u$, contrary to the private merger bound. Write $S$ for the unique distinguishing coordinate. No coordinate other than $R,S$ can put $a$ outside the target block, since it keeps $a,u$ together and would give the same force on $a$ in every omission retaining $i,S$. In every such additional coordinate $b$ also shares the target value by private confinement. Since $b$ cannot be in the cell of $F$, we must have

$$
S_a=S_b=\{a,b\},\qquad S_u\ne S_F.
$$

Thus the five omissions retaining $i,R,S$ all put $a,b,u$ on the side of $P_0$. The omissions of $R$ and of $S$ cannot admit this full split by the private merger bound at $a$.

Write $B$ for the full split just obtained, choose opposite active witnesses $x,z$ in $F$, and choose $y\ne u$ in $S_u$. Replace $i$ by $B$ and drop $S$. These seven columns fail. Each omission besides that of $R$ displays, using an original omission retaining $i,R,S$ or omitting the replacement itself. We must allow for a six-column failure after dropping $R$ as well. Take whichever of these two families is essential, and a taxon-minimal incompatible restriction $K$ of it.

Only members of $\{a,u,x,z,y\}$ may be lost. Indeed all other single deletions retain the two crossings and the chain from $y$ through $u,a$ to $b$. Even deleting $b$ itself retains the required placements of $u,a$. Thus at least eleven labels survive.

**If both $R,S$ were dropped**, write $r,s$ for their block counts and $g_R,g_S$ for their gap counts. The excess block count of the two remaining coordinates is at most $g_R+g_S$, because they have $6-g_R-g_S$ gaps between them. All private gaps of $R,S$ besides possibly $y$ survive uncovered, as does $b$. Each needs a different block loss. Therefore $E(K)=0$. Also $E(K)+e(K)\le1$. Indeed six columns including the split have at most 27 states before restriction, giving $27-12-16=-1$, and only $a,y$ among the possible discarded labels can have lacked a gap in these six columns. A discarded label with a gap costs a state. This contradicts the six-column gapless estimate.

**If just $S$ was dropped**, we start with $E+e\le2$, and only $a$ among possible losses can have lacked a gap. The remaining three coordinates have excess block count at most $3+g_S$, since their gaps number $6-g_S$. All $g_S$ private gaps of $S$ and $b$ survive uncovered.

* If $a$ survives, it too needs a lost block. Thus $E(K)\le1,\ E(K)+e(K)\le2$, impossible by the seven-column gapless estimate.
* If $a$ is lost, the $R$ block $\{a,u\}$ is also lost as a block, independently of covering those $g_S+1$ labels. Again $E(K)\le1$. If $u$ is lost as well, this block loses a state, giving $E(K)+e(K)\le2$, again impossible. Otherwise at least twelve labels remain and $E(K)+e(K)\le3$. This is excluded by the all-binary bound of [M §16](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md) or the one-ternary bound at $e\le2$ in [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#transferring-the-split-and-incidence-bounds-to-sixteen-labels).

This proves that $a,u$ occupy the same cell.

### No binary separates a cell

In fact if a separator has two private gaps in different cells the preceding result gives $R_a=\{a,u\}$, $R_b=R_F$ and the cell $\{a,u\}$ as its source. Otherwise use its private pair's cell as source. In either case the whole source lies in the supplier's gaps by private confinement. It needs a separator by copying. Draw one arrow per separator from its source to its target. Every source has at most one supplier, identified by a private member. Thus all arrows must lie on cycles, with unique incoming arrows.

A cycle cannot use a supplier with different private cells. All subsequent cells would retain its $R_b$ value, since changing it would confine that private label to another owner's gaps. But the source has a different value. A cycle on paired owners alone would require each to separate a private pair, by uniqueness of incoming arrows. This contradicts the paired-owner lemma. Consequently there is no separator. This conclusion holds even with mixed cells.

## A partition of the four coordinates at six gaps

A pair is saturated if its active incidence graph is a tree on all its block names. In such a pair a leaf contains no gap of the opposite column, by the five-omission private merger bound. Nor is there a degree-two vertex with just one opposite gap, by the adjacent-cut argument of [the few-column argument](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#few-nonbinary-columns-at-sixteen-labels), “Two additional facts”. A degree-two vertex without a gap would force a full split. Replacing the two columns by it gives a seven-column essential obstruction as in [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#transferring-the-split-and-incidence-bounds-to-sixteen-labels). In a taxon-minimal restriction every private gap of the replaced pair must survive and gain a singleton. Each such deletion preserves every active contact, so it admits the required split.

If the partner block counts are $r,s$, the two remaining coordinates have excess over binary of at most $g_R+g_S$, as above. Thus every lost block is used for one of these new private gaps and the restriction is all binary. No surviving binary can have two shared gaps. But the bad marked side of the split must have a marker gap by singleton coverage, since the other six columns are essential on that side. In the column of this gap every exterior label is a gap and each is shared with some exterior witness, by the same argument as in the smaller estimates. This is impossible. Thus no degree-two vertex without a gap occurs.

For three blocks on the opposite side this rules out two vertices of degree two, as each would require two opposite gaps. For four or five opposite blocks it rules out every degree-two vertex, since there is at most one opposite gap. Hence a saturated pair is a double star except possibly opposite a five-block column, where the other side can have two vertices of degree three and one leaf.

We claim there cannot be a partition of the four coordinates into two nonempty classes with the following property. Every pair from opposite classes forms a saturated double star, and each coordinate uses the same center block for all its partners in the opposite class. Thus every noncentral block and every gap of a coordinate is in all the center blocks of the other class.

### One coordinate against three

Let $T$ be the sole coordinate in one class, $C$ its center and $L$ the complement. Its leaves are complete cells. No binary can have a whole leaf among its gaps. Indeed it would need a private member there, which could be copied to a companion since there are no separators.

Suppose $T$ has at most four blocks and a binary $i$ splits both $C$ and $L$. Each leaf has active members in $i$, all on one side. Hence the incidence of $i,T$ is a tree. If the leaves are all on one side a private gap of $T$ on the other side is forced to $C$, impossible. Otherwise the degrees at $i$ are two and two, or two and three. There is a degree-two vertex without an opposite gap. This follows by the solitary private gap argument, since at most two gaps exist when both degrees are two, and at most one when the other degree is three.

The forced full split persists after every deletion except possibly two contacts with $C$ and one leaf contact. Indeed all private gaps of $i$ are in $C$, since a private gap in a leaf would confine the whole leaf, and there is just one shared gap of $i$. Thus at least thirteen labels remain and $E+e\le2$ by the cost of a full split in the split and incidence estimates, impossible. All binaries are consequently constant on one side, ignoring gaps. Mark $C$ by a private partner gap. Mark $L$ by a private gap of $T$, or if it has none use a private binary gap on a leaf. Its owner cannot split $C$, so can be assigned $C$ as its constant side. Thus each column has a constant side with its assigned marker active there. The two restrictions with the opposite marker display and glue at their marker edges.

If $T$ has five blocks, it has four leaves, and at least two of them have only private members since there are just two shared labels. Each such leaf is mixed by the absence of separators. Use the fixed-interval two-owner argument of [the three-coordinate proof with a large block count](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#three-nonbinary-columns-with-a-large-block-count-at-sixteen-labels), “A mixed cell at one nonprivate incidence”, at private members $x,y$ of different owners in a leaf. This argument uses only the two principal owners, weak passage and the displays of the retained columns. The missed root and the root of a required intermediate column must both lie in the owners' gap union of size at most six. The three partner centers all have size at least nine, since they contain all leaves of $T$ and touch $C$. Hence both columns have to be $T$. Its root pair and two other pairs partition the six gaps. Each of the three pairs has one gap from each owner. Their records of the two active binary values agree for the two away pairs but differ at the root.

No away pair can consist of two private labels. It would be a mixed leaf and give the same conclusion with the same two owners and the same six gaps, contradicting the records. Here all three pairs are leaves since the center has at least six labels. Thus the two away pairs each contain one of the two shared labels. Any certificate at the second wholly private leaf would have to use both these very same away pairs, since both shared labels are used. The private member of each of them determines its owner. These two members have different owners by the equal-record pairing and the fact that each owner has just one shared gap. The second certificate would therefore have the same owners, whose only two remaining private labels are the original root pair. This contradiction proves the claim for a singleton class.

### Two coordinates against two

For each class take the union of its noncentral blocks and its gaps. The two unions are disjoint. Assign all labels in all four centers to one of the unions, obtaining sides $A,B$. Every coordinate is constant and active on the opposite side.

Suppose a binary $i$ splits both sides. Its private labels $a,b$ and shared gap $u$ must have three distinct signatures, since their gap sets are comparable and there are no separators. Every center block meets both active sides of $i$. Choose a coordinate $R$ distinguishing $a,b$. Private confinement gives $R_a=\{a,u\}$ and $R_b$ the center, after naming them. Call the side of this coordinate $A$. Its class has one other coordinate $S$, which must distinguish $a,u$ as the other class is constant on $A$. The same four-intersection argument as before shows $S_u$ is noncentral with an active companion $y$, and either $S_a=S_b=\{a,b\}$ or $S_a=S_b$ is the center.

In the former case the proof using the full split $B$ in the preceding section applies without change. For the two witnesses there use opposite active labels of side $B$. They are active in both $R,S$ in their center values, which is all that was used of those witnesses, besides their gap coverage by other columns.

In the latter case $b$ is in all four centers. In fact a noncentral block of the other class containing $b$ would have to be confined to $G_i$ and cannot contain $a,u$. Now replace $i$ by the column joining just $a,u$ to the side of $y$, with $b$ left as a gap. This is admitted in every omission retaining $i,R,S$ and cannot be admitted in either omission of $R$ or $S$ by the private merger bound at $a$. Dropping either coordinate therefore gives an incompatible seven-column family. As before an essential incompatible subfamily can drop the other coordinate too, but no further column. In a taxon-minimal restriction of any such subfamily only $a,u,y$ and two fixed active witnesses on $B$ can be absent.

Every gap of a dropped coordinate must gain a singleton unless it was discarded. This is impossible in either coordinate of the other class. Its block at such a gap contains all of $A$ and also $b$, which survives. If both $R,S$ are dropped, there are at least two gaps between them and only $y$ among the possible losses could be one. Thus the seven columns are essential in both versions.

On dropping $R$, no surviving $R$ gap can become a singleton in $S$. The removed labels other than $u,y$ are in its center. That center retains $b$, while the block at $u,y$ can contain an $R$ gap only as $y$ itself or as another active companion. If there is any second companion, fix it instead of $y$ when testing deletion of $y$, so every such companion survives. Here losing $u$ cannot make a singleton if two companions survive. If there is a sole companion $y$ which is an $R$ gap, it can survive as a singleton on losing $u$. Consequently $g_R\le1$ and if positive its only gap is the sole companion $y$.

If $g_R=1$, drop $S$ instead. No $S$ gap can gain a singleton in $R$. The only possible removed labels in $R$ are then in the center, which keeps $b$, or in the pair $\{a,u\}$, disjoint from the $S$ gaps. But $g_S\ge1$ here. If $g_R=0$, then $S$ has two gaps. At most one can gain a singleton in $R$, since only $y$ among the possible losses could occur in a noncentral block other than $\{a,u\}$. This is again impossible.

Every binary is therefore constant on at least one of $A,B$, and each side contains a private nonbinary gap active in every binary. Using these as markers and gluing the two restrictions as before proves the claim.

### Rank consequence

Call a coordinate pair regular here if it is a saturated double star. Form the graph of all other pairs on the four coordinate names. It is connected. Indeed if two regular partners of one coordinate have different centers in it, their noncentral parts, gaps included, lie in disjoint blocks of this coordinate. They form a regular pair with each other, since the centers meet in a third block of the original coordinate. Moreover they use the same centers toward one another as toward the original coordinate. Consequently the centers used by any coordinate toward a different connected component of the graph agree along that component.

If there were exactly two components, they would now give the excluded partition. With three or four components there are two isolated names $U,V$. For the other two names $R,S$, either their graph edge forces $U$ to use the same center for them, or their pair is regular. In the first case $U$ is peripheral if that center also serves $V$. Otherwise $V$ has the same center toward all three by the preceding argument. In the second case all pairs are regular. If $U$ itself is not peripheral, one of its partners uses a center in $U$ different from both others, and this partner is peripheral. This proves connectedness.

For a nonempty set of coordinates $I$ let $M_I$ count the signatures on all labels active throughout $I$. For two disjoint groups $I,J$ their incidence graph on the $M_I+M_J$ signatures has $M_{I\cup J}$ edges and is a forest. In a display of the coordinates the intersections of the extended connected block regions for the signatures within each group are disjoint connected subtrees, which gives the incidence bound as for two individual coordinates.

If an unsaturated pair $R,S$ connects the groups, with $R\in I,S\in J$, this graph is disconnected. Project by the $R,S$ values. Every edge is projected into one component of the disconnected $R,S$ graph. Every such component has a preimage vertex. An occupied contact has a witness active in at least one whole group since the gaps are private. An isolated $R$ value consists entirely of $S$ gaps and its members are active throughout $I$, and similarly for an isolated $S$ value. Hence

$$
M_{I\cup J}\le M_I+M_J-2.
$$

If the graph of unsaturated pairs is connected, three successive joins therefore give $M\le m-6$ for the total number of complete cells. In particular this holds if no coordinate has five blocks. Without mixed cells, at least eight cells are necessary by absence of separators, forcing $m=14,\ M=8$ in that case.

## The possible mixed cells at six coordinate gaps

In every complete cell the owner sets of the labels are disjoint. Indeed all sets are singletons except for the two disjoint pairs of owners of the shared labels. An intersection would give comparable sets, impossible without a separator.

In fact each cell has at most two labels. To see it, let $x,y$ be private in the same cell with owners $i,j$, necessarily different. Use the two-owner argument in [Part B](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#three-contacts), “Three contacts”, in an omission denying the passing assignment at $x$. Such omissions exist by the private merger bound. Each must retain $j$, since in its absence $x$ could be copied beside $y$ and put on its side of $i$. The root block missed by the conflict contains the whole cell and lies in $G_i\cup G_j$. A third label in it would have an owner in common with one of $x,y$, impossible. A cell with one private label could contain at most one shared label by disjointness as well.

### Two private members force precisely two ordinary contacts

Here the two ordinary contacts refer to distinct bit pairs on labels active in both owners $i,j$. Name the sides 0 toward the companion and 1 away from the companion. The same three contacts argument gives intervals $10,11,01$ in the denying display. There is no $00$. The interval $10$ touches the right side of $j$ in the conflict, $11$ connects the two left sets and $01$ touches the right side of $i$. Thus any interval without an ordinary contact requires two different endpoint labels besides $x,y$ on the connecting chain. These labels are gaps of opposite owners.

At least one interval lacks an ordinary contact, since otherwise the two principals themselves give a weak conflict. Suppose two intervals lack ordinary contacts. Their four distinct endpoints exhaust the union of the two gap sets outside $x,y$, so these gap sets are disjoint. In either such interval the endpoints must lie in an away block of every retained coordinate whose root misses the two principal left sets and the endpoints. Indeed they are complete labels, each away block is confined to the interval, and the only other possible labels in it are $x,y$. In particular the missed coordinate has both away pairs.

Use the fixed-interval choice of [the three-coordinate proof with a large block count](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#three-nonbinary-columns-with-a-large-block-count-at-sixteen-labels), “A mixed cell at one nonprivate incidence”. In a required interval $I$ without an ordinary contact, order its away blocks first in each column. The conflict gives an intermediate vertex of a column $H$ whose weak right set misses the principal union. It cannot be a binary, since the root would be in six labels, its opposite block in the two endpoints and it has at most three gaps. Its away block in $I$ must be the two endpoints and was unstrengthened. Thus its root meets the conflict outside the principal union, necessarily at a gap label other than $x,y$. This can only be an endpoint of the other exceptional interval. In that interval the other endpoint belongs to a principal left set. Indeed of its two endpoints one is always a left contact, and if the interval is $11$ both are. This other endpoint is active in $H$, cannot be in its root, and has no possible companion for an away block in that interval. This contradiction proves that exactly one interval lacks ordinary contacts.

Consequently the following sharper necessary conditions apply in every denying omission. The gap union $G=G_i\cup G_j$ has size five or six. Use the unique interval $I$ without ordinary contacts, ordering away blocks in it first. Write $N$ for the coordinate whose whole root block is missed by the conflict and $H$ for the intermediate column lacking a weak right contact in the principal union, as before. Then either

* one coordinate has the root pair and two away pairs partitioning $G$, each with one gap per owner and both away pairs in $I$, or
* distinct $H,N$ have root blocks in $G$, with $H$'s root meeting the conflict outside $N$'s. Each has an away block wholly in $I$. Indeed all the members of the required intermediate clique are active in $N$ and outside its root.

In the latter case write $h,n$ for their block counts. Among labels active in $i,j,H,N$ there are at most $h+n-6$ distinct $H,N$ contacts. The two ordinary intervals together have at most $h+n-4$ available away blocks, since each coordinate has a root and an away block in $I$. The incidence in each ordinary interval is a forest, costing one more than the number of edges there. Both intervals have a vertex, since no gap of $H$ is a gap of $N$. There is a common active label outside $G$ and the two coordinate gap sets, so $h+n\ge7$.

### A single orbit without mixed cells when no coordinate has five blocks

Here $m=14$ and the widths are $4,4,3,3$, with each coordinate using all five states. The eight complete cells each have one private member. Each shared label must lie with a private member of a binary from the other shared pair. Up to permuting binary names, private gaps of the same name, and the two shared pairs, there is a single arrangement. Number the complete labels from 0 to 9, set $G_i=\{2i,2i+1,8+\lfloor i/2\rfloor\}$ for $0\le i<4$, and take the two double cells to be $\{0,9\}$, $\{4,8\}$.

### The single-coordinate alternative never occurs

Take a cell $\{x,y\}$ of two private labels as before. In **any** coordinate $H$ there cannot be two disjoint away blocks each meeting both prescribed endpoint sets of the missing interval. Indeed use a passing admission at $x$ retaining $j,H$ as well as $i$, possible by the weak test. Move $y$ next to $x$, which is allowed since $y$ has a gap in $j$, is with $x$ on side 0 of $i$, and all other columns group them. Thus both cut edges can be chosen with $x,y$ on their 0 sides.

* If $01$ is missing, the $i$-1 block meets both $j$ sides. Hence the whole 0 side of the $i$ edge is on the 0 side of the $j$ edge. Each connecting away block joins an $i$-0 label to a $j$-1 label, crossing the $j$ edge. Two are impossible. The case missing $10$ is symmetric.
* If $11$ is missing, each 1 side contains a 0 label of the other owner. Since the two 0 sides meet at $x,y$, the two 1 sides are disjoint. Again every connecting away block would cross the same edge.

This excludes the root and two away pairs of the first alternative in each denying omission, since both pairs connect the same prescribed endpoint sets. In particular a mixed cell of private labels always requires a pair of **distinct** coordinates, one with at least four blocks.

## The two private owners cannot have adjacent contacts

We prove this with marked restrictions. In the same mixed cell $\{x,y\}$, a passing admission at $x$ is available retaining $i,j$ and **any two further columns**. Indeed use a minimum weak conflict for the failing assignment in [the weak test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa). It uses at most five requirements, including $i$, and each omission outside the selected columns forces the passing assignment. If the size is five it must use $j$. Every other requirement except that of $i$ has $y$ in its right set. At most one noncut assignment can use such a requirement, while at least two are needed. The $i$ requirement cannot receive one since only two gaps besides $x$ are available there and at size five an assigned binary needs three. Thus in all cases at most three columns besides $i,j$ are used. This proves the assertion. As above we can put $x,y$ beside each other on the 0 sides.

Suppose $01$ is missing, after interchanging owners if necessary. Take a denying omission, with the path intervals $10,11,01$ in that order from $x$ to $y$. Write $I=01$. In a passing admission retaining both owners the 1 side of $j$ is inside the 1 side of $i$, since the $i$-1 block meets both $j$ blocks. Thus the $i$ edge must give a split having

$$
P=\{x\}\cup i_0,\qquad B=i_1\cup j_1
$$

on opposite sides. Here $i_t,j_t$ denote the original blocks. Set $V=i_0\setminus\{y\}$, a nonempty set of at most two members of $G_j$. All of $V$ is in $I$. At least one label of $j_1$ in $I$ is a gap of $i$, by the required indirect contact. Hence at most one label $z$ remains outside $P,B$. It is a gap of $i$ and either a $j_0$ label or a common gap. In the latter case $G_i,G_j$ share exactly this label and $|V|=1$.

Use the old denying display. Call the retained columns besides the two owners the ordinary columns. Their roots contain $x,y$. All away blocks are off the path and in one interval. The members of $I$ other than $y$ are in $G_i\cup G_j$, so are active in every coordinate. When $z$ exists, $I$ contains exactly one label $a$ of $B$. Besides $y,a,V$ it can contain only $z$ itself. When $z$ is absent there are at most two members of $B$ in $I$.

### Choice of the split

Take $A=P$, assigning $z$ to the other side if present, unless some ordinary column forbids this split by two crossings. In that case take $A=P+z$, and fix one such forbidding column $H$. Write $D$ for the complement of the chosen $A$. There is at most one crossing per ordinary column. Indeed a passing admission retaining $i,j,H$ and any further ordinary column is possible and has to put $z$ with $P$. If there is no $z$ the original choice is likewise allowed by each column. Both owners allow the split, with $A$ on the $j_0$ side.

Whenever $z$ is forced into $A$, the marked restriction of $H$ to $A$ has the following forms. A nonroot block joining $V$ to $B$ necessarily lies in $I$. Another possibility for a nonroot crossing of the rejected split is a block of $V$ with $z$, also in $I$. If $z$ is outside $I$, only the first is possible, and the other crossing must be the root through $z$. Indeed two away crossings neither through $z$ would survive either choice. The crossing in $I$ contains $a$ and a member of $V$. Its column cannot be a binary, since its other block would contain the root and outside labels of $B$, giving two crossings even on the chosen split. Each other member of $V$ must be in the root or this crossing block, as there is no companion in $I$ for another block.

If $z$ is in $I$, then $|V|=1$ and this interval has only $y,a,z$ and that one member $v$. The two crossings again require a nonroot block containing $v$. Either this is $v,a$ and the root contains $z$, or it is $v,z$ and the root meets $B$. In the latter case a binary is allowed. In particular, with $x,y$ treated as one label $e$ and the exterior marked $m$, the marking of $H$ is a full split, with both sides nontrivial.

### The display on the $D$ side

In the old display restrict to $D$, retaining an attachment point on the $x$-$y$ path just to the $x$ side of the $j$ cut for the marker. This serves $j$ since $A$ has no $j_1$ label. For an ordinary column with a crossing root, the old paths to $x,y$ supply the attachment. For a crossing away block the old root does not meet $D$. It suffices that the away block can reach the path without meeting a different remaining block of the same column.

If the crossing away block is in $I$, at most two labels of $D$ are in that interval, one already in this block. Thus there is no obstructing hull. The only other possibility is that $z$ was forced into $A$ outside $I$ and a block connects $z$ there to $D$. Call this interval $J$. In $H$ the root contains $x,y,z$, hence every other state is off their hull. At most two states other than this root occur in $J$. One state has been used in $I$, and the remaining third interval has a label of $B$ and so uses at least one further state, possibly a gap. Indeed $10$ and $11$ have ordinary contacts. Thus the labels of $D$ in $J$ project to at most two points on the hull of $x,y,z$.

To check the attachment, follow the old crossing block from $D$ toward $z$, as far as the nearest point on this hull. Its extension to the path might be obstructed only by a remaining competing hull spanning two different points of the segment from $z$ to the path, both beyond the part already used by the crossing block. In a binary tree leaves at a single interior projection point are in a single branch off the segment. Two new points besides the one already used would be needed. This contradicts the bound of two. The case in which the crossing already reaches the path needs no extension. This proves the marking on $D$.

### The display on the $A$ side

Collapse $x,y$ to $e$ in ordinary columns and use the exterior marker $m$. In the two owners this side has only trivial constraints, since no $i_1,j_1$ label is present. An ordinary column with one crossing receives $m$ in that state. With none it receives a singleton marker. Restoring $x,y$ beside each other after this marking is valid in all columns.

If $A=P$, there are at most four labels including $m$. A problem requires two members $v,w$ of $V$ and conflicting quartets. At least one of these has the form $ev\mid wm$. This comes from a crossing away block in $I$ joining $w$ to the exterior. If $z$ is present it is outside $I$ since $|V|=2$. This crossing uses $a$, and cannot be in a binary since its root cannot meet the exterior. Thus $z$ is active in this coordinate, and is not in its root, by the choice of split. Its away block at $z$ has an exterior contact different from $z$, since all other members of $P$ are $x$ or in $I$. Consequently this column requires $z$ to stay outside $P$ in every passing admission retaining $j$ and this column. A passing admission retaining both quartet columns and $j$ now contradicts their conflict, whether or not $z$ exists.

Suppose $z$ was forced into $A$ by $H$. At four labels the full quartet of $H$ decides the marking, since any other column can be retained with $H,j$ in a passing admission. At five labels write $V=\{v,w\}$, with $z$ outside $I$. The split of $H$ is, after naming $v,w$,

$$
ez\mid vwm \quad\text{or}\quad ezw\mid vm .
$$

All other individual markings are compatible with it by the same admissions. A marking in which $z$ is active originally either groups $z$ with $e$ or has precisely the pair $z,m$ in its state. Indeed $z$ is exterior to $I$, so if outside the root its block contains a label of $D$ and no other label of $A$. If it is a gap in a binary, the binary cannot give a crossing through $v$ or $w$ outside the root since this would involve $a$ in $I$, and the root could not then contain any label of $D$.

For a marking with pair $z,m$, the crossing block at $z$ is in the exterior interval $10$. Indeed $z$ is a gap of $i$ active in $j_0$, since $|V|=2$. In either split of $H$, $v$ cannot be with $e$, since $ev\mid zm$ would contradict $H$. Such a marking cannot come from a binary. Its root would have to avoid the whole exterior $D$ by uniqueness of the crossing, and $v$ and $a$ in $I$ would both have to be gaps, as would every ordinary contact in $11$. Already $v,a$ would be two shared gaps, impossible in this profile. In a coordinate $v,w$ are active, and if $w$ were with $e$ then $v$ could only have $a$ as its away companion, giving a second crossing. Thus $v,w$ are together outside the root.

For $ezw\mid vm$, take the refinement with cherries $ez,vm$. All markings grouping $e,z$ and all those with a gap at $z$ permit this refinement, since they permit some refinement of the indicated split. A pair $z,m$ would give $zm\mid vw$, inconsistent with $ezw\mid vm$. This proves the refinement works.

For $ez\mid vwm$, the remaining choice is the quartet on the collapsed pair $ez$ and $v,w,m$. A marking with pair $z,m$ cannot have $v$ or $w$ with $e$, by compatibility with $H$. Thus it has the quartet $zm\mid vw$, requiring $v,w$ together in the refinement. A marking with $z$ a gap cannot prescribe a different refinement. Indeed it has no crossing through $v$ or $w$ outside the root as just seen. Other markings prescribing a different refinement must group $e,z$ and give the same quartet with either $e$ or $z$ representing the collapsed pair. Two conflicting prescriptions therefore conflict already on a common four labels. Moreover at least one of them has a crossing through $v$ or $w$ outside the root, with $e,z$ together. Its crossing goes to $a$ and forces $z$ into $A$ regardless of $H$. A passing admission retaining these two columns and $j$ is again impossible.

Thus both sides display. Gluing gives a passing admission in the denying omission, a contradiction. The only possible ordinary contacts of the private owners are therefore the diagonal $10,01$.

## The diagonal of two private owners

Assume $10,01$ are the ordinary contacts. In the old denying display the exceptional interval is now the middle interval $I=11$. The ordinary columns still have roots through $x,y$ and their away blocks in single intervals. In every passing admission retaining $j$, put $x,y$ together as before. The two cut edges separate disjoint sides, one containing $L_0=i_1$ and the other $R_0=j_1$, by the contacts $10,01$. The remaining central piece contains $x,y$. We will construct such a display in the denying omission.

Every label besides $x,y,L_0,R_0$ is a gap of $i$ or $j$. Call these labels residual. The required chain in $I$ has distinct contacts $a\in L_0,\ b\in R_0$ that are gaps of $j,i$, respectively. Thus at most two labels are residual. A residual gap of $i$ active in $j$ is a $j_0$ label and must be in interval $10$ of the old display. It can go to the left or the center in the new display. Symmetrically a residual gap of $j$ active in $i$ is in $01$ and can go to the right or the center. A common gap, if present, is the only residual label and can in principle go to any of the three pieces.

### A bridge determines the pieces

Some ordinary away block in $I$ meets both $L_0,R_0$. Otherwise the required intermediate chain uses a common gap $t$ in $I$. Then $I=\{a,b,t\}$ on labels, with $a,b$ private in the two owners. The chain must use the pairs $a,t$ and $b,t$. In each such ordinary column the remaining member of the triple is active and has to be in the root for lack of any companion in $I$. This gives contradictory quartets $at\mid bx,\ bt\mid ax$.

Fix such a bridge in a column $H$. In any passing admission retaining $j,H$ this block crosses both cuts, so the root has no $L_0,R_0$ contact. The column is nonbinary since otherwise all labels outside the gap union would need to be gaps of $H$. In particular $H$ is active at every residual label. A residual label outside $I$ is either in this root, or in another away block with a fixed left or right label of its own exterior interval. Indeed there is at most one residual label per exterior interval. Its piece is therefore fixed by $H$, since a different placement would force a second crossing. Likewise a residual label in $I$ in the root is fixed to the center.

There is just one exception to this determination. A common gap $t$ in $I$ could be in the bridge $a,b,t$. If any other retained bridge has $t$ in its root, use that bridge for $H$ instead. Otherwise in each ordinary column $t$ is grouped with at least one of $a,b$. These three labels are active there and occur in no other interval. They are either all together or a pair in an away block with the third in the root. The two possible away pairs containing $t$ cannot both occur by the quartets above. Thus $t$ agrees with one fixed endpoint in every ordinary column. Put it on that endpoint's side. In each passing admission used here first restrict to $i,j$ and the ordinary columns also retained in the fixed denying omission. This keeps $H$ and any one further column needed in the comparison, chosen when taking the passing admission. Now put $t$ beside the chosen endpoint, using its gaps in both owners and agreement in every remaining ordinary column.

We have now specified the sets $L,R,C$ on the left, right and center. Every ordinary column individually admits these two cuts together with $H$. Indeed a passing admission can retain $j,H$ and that column, and the preceding argument gives the same choices. We only need to display the two side markings and the central marking. In the latter use markers $\ell,r$ for the two sides. For each column, a marker is in the unique state crossing the corresponding cut, if any, and a singleton otherwise. If a block runs from left to right it contains both markers. These are the usual markings obtained by cutting off both sides and they glue by the marker edges.

### The outer markings

For $L$ use the old restriction with attachment along the $x$-$y$ path, and similarly for $R$. As before a root crossing uses the old path. A crossing away block in $I$ can reach the path since there are at most two left labels there, all gaps of $j$ distinct from $y$. The same holds on the right. A crossing away block in $10$ on the left must use a residual label $z$ placed in the center. Thus $H$ has $x,y,z$ in its root, the bridge in $I$, and a further state meeting the ordinary contact in $01$. At most two of its states besides the root are available in $10$. This is exactly the projection argument on the hull of $x,y,z$ in the preceding section. Hence the away block can reach the path. The case in $01$ is symmetric. The owners have only trivial requirements on each outer marking since their 1 sides are disjoint and no 0 label of either is in its own 1 side.

### The central marking

As before identify $x,y$ to a label $e$ in ordinary columns. If there is at most one further central label, at most four labels occur. In the four-label case $H$ gives the full quartet with $\ell,r$ together, and every other column is individually compatible with this quartet.

If there are two central residual labels $z,w$, then $z$ was in $10$, $w$ in $01$, and $I=\{a,b\}$. Now $H$ prescribes $ezw\mid \ell r$. We claim that in every ordinary column $z,w$ are in the root or are gaps. Otherwise say $z$ is in an away block. Its only possible companions are left labels in $10$, so it gives a pair $z,\ell$ in the central marking. The root of this column can have no contact with $L$, by uniqueness of the crossing there. It cannot meet $R$ either, since $e,r$ and $z,\ell$ would contradict $H$. In a coordinate $a,b$ are therefore both active and outside the root. They have to be together in a block, giving a second crossing at $L$. In a binary both $a,b$ would have to be gaps, as would every ordinary contact in $01$, since the away block is in $10$. No binary in this profile has even the two shared gaps $a,b$. This proves the claim. The marking now displays with the indicated split, since all active central labels of each ordinary column are in the root. Reexpand $e$ to the two leaves and glue. The owners display on the prescribed cuts.

We have again obtained the passing assignment in a denying omission. This excludes the diagonal, and thus excludes **all mixed cells of two private labels** at six coordinate gaps. In particular when no coordinate has five blocks, the single orbit of widths $4,4,3,3$ above is necessary.

## A private and a shared label in the same cell

We give two necessary tests for the remaining double cells. Use the notation of the single orbit above, with cells $E=\{0,9\}$ and $F=\{4,8\}$. At either one write $x$ for the private member, $i$ for its owner, $y$ for the shared member, and $j,k$ for the owners of $y$. In particular $G_i$ is disjoint from $G_j,G_k$, which meet just in $y$. We will use the following tests only for this orbit.

### A necessary condition on the coordinate projections

At $x$ the passing assignment puts it on the side of $y$, called side 0, with side 1 the opposite. By private merger there are at least two distinct retaining omissions denying that placement. In either take a display, select binary cuts and use the principal path construction of [Part B, on the principal paths](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#two-nonbinary-columns-force-a-single-owner-for-the-private-labels-in-each-cell). We detail the order and counts needed here.

In ordering the away blocks of each retained coordinate at the root $x$, give priority to projection points on the $x$-$y$ path having some away block wholly in the union of two of $G_i,G_j,G_k$. Keep the display order at each point. This is valid since the away hulls at distinct points are in different branches. On reversing $i$ to the passing assignment take a comparison conflict and let $W$ be the union of its left sets. It contains the left set $i_1$ and misses an entire root block of a retained coordinate $N$, by weak passage. Hence $W$ misses $x,y$.

The principal vertices of this conflict are binary requirements whose cuts are on the path. Besides $i$, with left set toward $x$, they can only be $j,k$, with left sets toward $y$. There is at least one other principal, and the earliest one $l$, measured from $x$, is before $i$. Here and below one may select arbitrary separating edges, treating coincident edges as one cut for the intervals. Every other left set is in one interval cut out by the principal edges. A chain from the right contact of $i$ must reach another principal on the $y$ side of the cut of $i$. A chain from the right contact of the earliest other principal on its $x$ side can reach only $i$, hence $l$ is strictly before $i$. Connectivity also needs a chain joining $i$ to its first other principal, between the two corresponding cuts. Thus at least three distinct intervals meet the principal left union $S$. All labels active in both $i,l$ are in $S$, so the root of $N$ is wholly in $G_i\cup G_l$.

**Side 1 contains a complete label.** Otherwise all its labels are active in $j,k$. The right contact chain of $l$ gives a direct contact of $i_1$ with the right block of $l$. The chain joining $i$ to its first other principal also gives a direct contact of $i_1$ with the left block of $l$, since this first other cut is no earlier than $l$. Finally every complete label outside $G_i\cup G_l$ lies in $i_0$ and the left block of $l$. Thus the two principal vertices of $i,l$ alone give a weak conflict. This proves the assertion.

Keep the principal vertices. For their connectivity and right contacts take chains as in Part B using direct contacts when available. A chain requiring intermediate vertices stays in an interval with no common active label of the two corresponding owners. Indeed their prescribed sides hold throughout that interval and a common active label would give a direct contact. There must be an intermediate vertex whose weak right set misses $S$, since otherwise the selected chains give a weak conflict. Fix its interval and let $K$ consist of the labels of the interval except $x,y$. The following are necessary.

1. $K$ is contained in one union of two of $G_i,G_j,G_k$, with $x,y$ removed. It has size from two to four and contains labels active at each of those two owners, the distinct endpoint contacts of the chain. Nor is it wholly in the gaps of the third owner, by the intersections of the three gap sets. Every member of $K$ is complete.
2. In each retained coordinate, each block outside the root meeting $K$ lies wholly in $K$, hence has at least two complete labels there.
3. The intermediate vertex has column $H$ with root wholly in $G_i\cup G_l$, since its weak right set misses $S$. It cannot be binary, with at most six labels in the root, four in the away block and three gaps. Its selected away block lies in $K$ and is contained in the union of the away blocks of $N$ there, as its members are in $W$ and active in $N$.

If $H$ has at least two away blocks each contained in one of the three possible gap unions, we have a single-coordinate witness. Otherwise the selected block was unstrengthened. Indeed an earlier away block at the same projection point would also lie in $K$. An earlier projection point would have another qualifying away block by the priority order. Thus $H$'s root meets $W$ and contains a label outside the root of $N$. This gives a two-coordinate witness.

For the latter let $h,n$ be the two block counts. On complete labels outside all three principal gap sets, there are at most $h+n-6$ distinct contacts of $H,N$. Their two roots and the two away blocks in $K$ are unavailable. There are at least two other intervals meeting $S$, each with at least one away block of $H,N$ since they have no common gap. In each interval the contacts form a forest. This gives the claimed bound by subtracting at least two more from the number of available vertices. There are complete labels outside these gap sets, so $h+n\ge7$. A single-coordinate witness also needs at least four blocks, since three blocks confined to the complete labels could not cover the six remaining labels with at most two gaps.

### Binary sides from the coordinates

In this orbit every binary $t$ has a shared gap in a cell also containing a private label active in $t$. A coordinate block wholly in $G_t$ would therefore have to consist of the two private labels. Any coordinate separating those two labels has no such block. Every block of that coordinate is constant on its labels active in $t$. Otherwise it would cross the cut and another block containing one of the private labels would force a merger in six omissions. This gives a list of at most fifteen binary splits to try, since that separating coordinate has just five states, each meeting the active labels of the binary.

In any coordinate $R$, at most one block crosses a given binary cut. If one does, each other block with a private gap of this binary is confined to its gaps by the same merger argument. If all blocks meet the binary, the pair incidence is then saturated. In that case **all noncrossing blocks are on the same side, as are the gaps of $R$**, ignoring binary gaps. To verify this, write $r=3,4$ for the number of blocks. If the noncrossing blocks use both sides, the binary degrees are $2,2$ or $2,3$. A degree-two vertex with just one $R$ gap is impossible by the adjacent-cut argument in [desk 23629](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#two-additional-facts-for-dge2). Thus some degree-two vertex has no such gap. As before this forces a full split. In the replacement of these two columns by the split, the taxon-minimal essential seven-column obstruction loses at most four labels. Only sole witnesses of the $r+1$ occupied intersections can be lost, and at least one intersection repeats. The discarded labels had gaps in other columns, so $E+e\le 32-14-16=2$. The two private binary gaps and the $5-r$ private coordinate gaps all survive and each requires a lost block. Thus $E\le6-(r-2)-2-(5-r)=1$, contrary to the seven-column estimate. The binary therefore has a leaf, which cannot contain a private coordinate gap by the forced merger in the six joint omissions. This proves the assertion.

For $i=0,2$ every coordinate block meets the binary, since both the first private label and the shared label have active companions. Only the root at $x$ can cross it, since that root contains the private label $x$ and the active companion $y$. If the root crosses it also contains the other private label of $i$.

Finally two binary columns have at most three ordinary contacts. At three the two leaf blocks cannot contain a private gap of the opposite column, once again by the forced merger. The leaf rule holds even if the two binaries share a gap. For example the block opposite the leaf in the same binary meets both opposite blocks. It crosses the opposite cut, so the leaf has to stay on its one side there.

## Finite check for the single orbit

The exhaustive check [`tallfour16.cpp`](#appendix-replay-programs) uses only necessary conditions. The last test takes each label $s$ out and forms the graph of the blocks avoiding $s$ of **all eight columns**, on the other fifteen labels. Every such graph must be connected by the gluing argument of [M §1](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md). No candidate reached this condition.

### Enumeration and pruning

Call a four-block coordinate $Q$ and a ternary $T$. Use the ten complete labels and two repeated cells of the single orbit. Label masks use bits $0,\ldots,15$.

* $\rm gen$ assigns the eight cells to each coordinate by first-occurrence order, completing the list of names with empty projections. It keeps a projection if its shortfall from size two per block can be supplied by the $6-(5-r)$ other labels active in the coordinate. This gives 1,094 ternary and 2,794 four-block projections. The equality mask on the 28 cell pairs, together with the block count, identifies the projection.
* $\rm relate$ tests a projected pair for a forest. Saturation already on the complete labels requires the double star. The two possible double cells give bits of a witness mask. For a two-coordinate witness $\rm cert$ tries both orders of $H,N$ through its two calls. It tests the common gap union for their roots, the root difference, the exterior contact bound and containment of an away block in a union of away blocks there in one possible pair of gap sets. The single-coordinate test uses the two qualifying away blocks. All are necessary for the corresponding witnesses just proved.
* Try unordered pairs of $Q$ projections, **including equality**. Group eligible $T$ projections by their witness mask with these two $Q$'s. Try every unordered pair of groups, allowing equal groups and equal projections, giving the two witness bits together with the $Q$ pair's witnesses. Two ternaries cannot by themselves supply a witness. Use also the permutations generated by exchanging labels 2 and 3, exchanging 6 and 7, and transposing the two binary owner pairs with their corresponding labels (in particular exchanging the cells $E,F$). Keep a lexicographically least tuple of projected indices under these permutations, sorting each equal-width pair with larger index first. A nonminimal $Q$ prefix can already be rejected. These are actual relabelings of the fixed ownership system.
* Require eight distinct complete signatures. On the complete labels alone, incidence forests again give at most the sum of two parts' signature counts minus one on joining them. This gives all projected pair-sum and triple bounds in the main loop. Saturated projected pairs must leave room for the connected graph of other pairs. The routine $\rm possible$ tests each double cell separately. A bit indexes the subset $K$ of a possible pair of gap sets in the path test. Intersect the masks for the retained rows to check the closure of $K$ under nonroot blocks. Require a single witness with an away block there or a pair of witnesses both with away blocks there. This must be possible with all coordinates or with two distinct choices of an omitted coordinate, since there are two denials. The test allows different witnesses in the two omissions.
* For each of the two binary owners $0,2$, the active companion on side 0 leaves six binary choices on the complete labels. The 64 positions of a word index these patterns. The precomputation $\rm preprow$ uses the nonempty side 1 assertion and the crossing rules proved above. For either assignment of the private member $x$, enumerate the four placements of the two other gaps and require at most one crossing per retained coordinate. For each assignment this must be possible with at least two choices of omitted coordinate. Indeed each occurs in at least two distinct retaining omissions by the private merger bound for the opposite assignment, and an omission retaining all coordinates works for all four weaker tests. This is $\rm permitted$.

It remains to introduce six labels active in all the binary columns and with one gap each in a coordinate. Use widths $4,4,3,3$ in that order. The gap owner $t$ has $5-r_t$ such labels, recorded by their triple of values on the other coordinates. Each triple code has three mixed-radix digits and is tested in $\rm Ycheck$. For a fixed gap owner try triples in nondecreasing order with repetitions, which only names the new labels. Try owners in increasing order of number of available triples.

Here are the bounds used in these last steps.

1. On all labels active in the specified coordinates, a pair of widths $r,s$ has between $r+s-2$ and $r+s-1$ contacts. Indeed a lower value would make it unsaturated, and adding the remaining two coordinates along the connected graph of unsaturated pairs would give fewer than eight complete cells. Similarly, omitting one coordinate $t$ gives at least $10-r_t$ distinct triple signatures since adding it costs two in the rank bound. If $a$ pairs in that triple are unsaturated, the upper bound is $10-r_t+\max(0,2-a)$, by joining along up to two such edges. At an intermediate stage one may count only pairs already impossible to extend to a double star. Only labels with gap at $t$ can add new signatures of this triple. Thus a triple already seen on the complete labels cannot be used for such a label if even all the other $4-r_t$ new labels would not achieve the lower bound.
2. For each pair, encode contacts by the bits $4a+b$ for block indices $a,b$ starting at zero. The routine $\rm initrel$ tabulates forests and possible center pairs of a containing double star. As the six labels are added, a gap in one coordinate must take the center value in the other if the pair saturates. The retained center mask records these conditions. Test the remaining block shortfalls, the triple bounds, the possible new contacts in the remaining labels and the connectedness of the nonsaturated graph at completion. For owners $0,2$ a label's active binary value must agree with all its prescribed coordinate blocks, except where a root crossing is still possible. The two-bit masks in $\rm pic$ leave both values in that case or when no active projected value is present.
3. The routine $\rm Bincheck$ generates each binary by the first coordinate distinguishing its private labels, fixing one of the five states to break complementation and trying the nonempty subsets of the other four. Test block sizes, agreement with the projected patterns where specified, absence of cell separators, the coordinate crossing rules and the binary pair test. Finally apply the connectivity test at every label.

### Reproduction

Compile as C++20 with 32-bit or wider unsigned integers and 64-bit unsigned long long. The two optional integer arguments are the inclusive start and exclusive end for the larger zero-based $Q$ index. Running with no arguments covers the same range as these seven single-threaded calls.

```sh
c++ -O3 -std=c++20 tallfour16.cpp -o tallfour16
./tallfour16 0 1000
./tallfour16 1000 1500
./tallfour16 1500 2000
./tallfour16 2000 2300
./tallfour16 2300 2500
./tallfour16 2500 2640
./tallfour16 2640 2794
```

The local replay used MSVC with $\texttt{/EHsc /std:c++20 /O2}$ and these seven intervals. The four right columns give the count of projected row and binary-pattern inputs, the number of completions reaching the binary search, the number reaching the connectivity test, and survivors, respectively. They are the output fields called calls, leaves, and the fourth and fifth numbers on the binary line. The projected pair totals printed at startup are independent of the interval.

| $Q$ interval | Inputs | Completions | Connectivity tests | Survive |
|---|---:|---:|---:|---:|
| 0–999 | 0 | 0 | 0 | 0 |
| 1000–1499 | 3108 | 1242961 | 615962 | 0 |
| 1500–1999 | 15007 | 5860050 | 2953413 | 0 |
| 2000–2299 | 283 | 20465 | 11993 | 0 |
| 2300–2499 | 2890 | 363314 | 340094 | 0 |
| 2500–2639 | 429 | 6606 | 0 | 0 |
| 2640–2793 | 19105 | 1939296 | 1378592 | 0 |
| Total | 40822 | 9432692 | 5300054 | 0 |

This finishes the six-gap case with no five-block coordinate.

## Five blocks at six gaps

Now $T$ has five blocks and no gaps, with ternaries $U,V,W$, each having two private gaps. We prove that the graph of **unsaturated** coordinate pairs is connected here too. This is a stronger claim than connectedness after including exceptional saturated pairs.

In a saturated $T,U$ pair, one block $C$ of $T$ meets all three active $U$ values and every other $T$ block is a leaf. Both $U$ gaps lie in $C$. In the regular case two blocks of $U$ are wholly in $C$ and the other meets all four leaves. In the exceptional case one block of $U$ lies wholly in $C$ and the other two have two leaves each. In particular $|C|\ge6$. Thus **all saturated partners of $T$ use the same $C$**, since two such blocks and three further pairs would cost eighteen labels. At least one ternary is unsaturated with $T$, since otherwise all four leaves would be complete cells of size at least two. At most two complete cells can have that size, since there are no mixed private pairs, no separators and only two shared labels.

Suppose the unsaturated graph is disconnected. A component not containing $T$ has either one or two ternaries. If all pairs crossing a component partition are regular, the argument of the rank consequence above applies. We give the remaining cases, taking some exceptional $T,U$ with $U$ outside the component of $T$. Such a pair is needed since the graph of all nonregular pairs is connected.

### An isolated ternary

Suppose $U$ is isolated in the unsaturated graph. Write $A,B,D$ for its three values, where $D\subset C$ and $A,B$ each take two leaves and meet $C$. Write $s,t$ for its private gaps. Thus both $A,B$ have at least five labels, and $D$ has at most four. Each of $V,W$ is regular with $U$. Its two noncentral blocks and two gaps, together of size at least six, are confined to one $U$ block, which cannot be $D$. Thus $D$ is one complete cell of size two. Both $A,B$ have to receive one of these two sets of size at least six, since otherwise two more leaves would each give a further complete cell of size at least two. Each receiving block also has a contact with the center of its partner, outside the received set. Hence both $A,B$ have at least seven labels. With $D$ and the two gaps this requires eighteen labels, impossible.

### A component of two ternaries

It remains to have $U,V$ in one component apart from $T,W$. Thus $U,V$ are unsaturated with each other, both saturated with $T$, and both regular with $W$. They use the same center in $W$, since otherwise they would be regular with each other. Let $P$ be the union of the noncentral blocks and gaps of $W$. Then $|P|\ge6$, and $P$ lies in a single block of each of $U,V$, with another contact of that block outside $P$.

Use $A,B,D$ for $U$ as in the isolated case, taking $A\supset P$. The counts force

$$
|A|=7,\quad |B|=5,\quad |D|=2,\quad |P|=6.
$$

Both $T$ leaves in $B$ are complete cells, each of size two. Call them $E,F$. They use both shared labels, one each, and hence the full ownership orbit is the same as in the finite check. Each other complete label is single in its cell. The two leaves in $A$ must each meet $P$, since $U,V$ are constant on any $T$ leaf. A noncentral block of $W$ has size two, and its members must be in different $T$ blocks. Indeed both are private complete labels since the two other coordinates take their center values toward $W$ there and $T$ is gapless.

Use a denying omission for $E$ retaining $W$, possible by the private merger bound. In the path argument give the away block $F$ in $T$ first priority, and then order the other away blocks at distinct projection points freely. To justify the use of priority, we record the following closure observation about any interval of a necessary indirect chain. All its labels except the two members of $E$ belong to $K$, a set of at most four complete labels. In particular none can be in an away block there that contains a private nonbinary gap.

If $T$ is retained, no $T$ leaf in $A$ can meet $K$. Indeed then that whole leaf lies in $K$ and has to meet a noncentral $W$ block, since $A\setminus P$ has only one label and $K$ has no $W$ gap. Its partner in this block must be in a different $T$ block in $A$, also wholly in $K$. It cannot be in $C$ since $C$ contains nonbinary gaps. Thus both leaves in $A$ are pairs and fill $K$. Since $W$ has at most one central label in $A$, the four labels are in the two noncentral $W$ pairs. Each pair meets both leaves, a four-cycle. This proves the observation. Consequently any such $K$ when $T$ is present is $F$ itself. It has no other $T$ away block at its projection point, so if a conflict uses $F$, that vertex is unstrengthened by the priority order.

We now check all possible columns $H,N$ from the path argument. The root of $W$ is too large, having ten labels. In $U$ the only possible small away block in $K$ is $D$, since $A$ has size seven. In $V$ the block containing $P$ has at least seven members. If $V$ is regular with $T$, its root contains both leaves in $A$ and both in $B$ and is too large. Otherwise the two leaves in $A$ belong to its block containing $P$, since each meets $P$. Thus the exceptional case for $V$ has the same sizes $7,5,2$ and only its corresponding pair $D'\subset C$ can be a small away block.

The intermediate column $H$ must have a small away block in $K$, as must the missed column $N$ since its active away blocks cover this intermediate clique. If $T$ is present only $F$ is possible, yet that vertex cannot be from the missed column. If $T$ is absent, give priority to the small away block of each available coordinate as in the general path test. Neither $U$ nor $V$ can be both columns. To be two different columns would require $D=D'$ by the covering of the intermediate clique. This would be a complete cell of two private labels in $C$ with $W$ central, again impossible. This proves the connectedness claim.

Consequently the rank bound forces exactly eight cells also with five blocks, and the same ownership orbit applies.

### Finite check with a five-block column

Use the same program [`tallfour16.cpp`](#appendix-replay-programs), this time defining the preprocessor symbol FIVE. These are the changes to the enumeration and bounds.

* The first coordinate is now the unique five-block column with no gaps. It has 3,838 projected partitions. The other three are ternaries with two gaps each. Pick the largest ternary index as the second coordinate, allowing all smaller or equal ternary indices in the two remaining positions, still grouped by witness mask. Canonicalization sorts the three ternary indices descending after comparing the five-block index. The job range now refers to the latter index. Distinct-coordinate witnesses still require the five-block column since two ternaries cannot supply one.
* Use the same forest and rank bounds with these widths. In the five-by-three incidence test use contact bits $3a+b$ with $a$ indexing the five blocks and $b$ the three. The same stride of three applies to ternary pairs. The two-ternary double star rule remains. A saturated five-by-three graph must have no degree-two vertex. Both ternary gaps must lie in the unique five-block value with degree three. Either permitted sequence of degrees at the ternary values is allowed. Before saturation the program allows all center choices in a five-by-three forest.
* A binary crossing the five-block column may have degrees $3,3$. Accordingly the program omits the binary leaf restriction for this column in the projected tests, assignment of the six new labels and final binary generation. The private merger condition on every other noncrossing block is unchanged. The separating-row generation still works with exactly five pieces.
* The total coordinate width is again fourteen, so the complete and triple rank bounds are unchanged in terms of the individual widths. The digits of a new label have the widths of its three active coordinates as radices. Their product is at most 45.

A full call is

```sh
c++ -O3 -std=c++20 -DFIVE tallfour16.cpp -o tallfour5
./tallfour5
```

The local MSVC replay used the extra flag $\texttt{/DFIVE}$, with the same half-open argument convention. The table records inclusive last indices.

| Five-block index | Inputs | Completions | Connectivity tests | Survive |
|---|---:|---:|---:|---:|
| 0–999 | 0 | 0 | 0 | 0 |
| 1000–1499 | 6914 | 1536246 | 751657 | 0 |
| 1500–1999 | 732 | 99055 | 58788 | 0 |
| 2000–2499 | 6294 | 1158643 | 556872 | 0 |
| 2500–2999 | 0 | 0 | 0 | 0 |
| 3000–3299 | 15359 | 750072 | 545973 | 0 |
| 3300–3499 | 0 | 0 | 0 | 0 |
| 3500–3699 | 26071 | 1210683 | 734556 | 0 |
| 3700–3837 | 3132 | 339021 | 187684 | 0 |
| Total | 58502 | 5093720 | 2835530 | 0 |

This finishes all profiles with six nonbinary gaps.

## Seven coordinate gaps

Let $w=0$ first, so all coordinate gaps are private. We treat the two cases with either a short binary or a gap common to all binaries. The short binary has two gaps, one private and one shared. Then the other three have three gaps each, with two private and one shared, and there are two disjoint pairs of owners of the shared labels. Indeed the gap excess is $3-\delta$ and the four binaries need four shared incidences. Thus $\delta\le1$, and equality forces exactly these pairs. If every binary has the same shared gap, the other two gaps of each are private, by the excess bound.

### No separator and no mixed private pair in these two cases

The argument excluding a separator with two private gaps $a,b$ in distinct cells and its third gap $u$ in neither of their cells applies again. It applies also to the short binary with gaps $a,u$ if it separates $F$ and $a,u$ are in different cells. In that case choose a coordinate $R$ distinguishing the private label $a$ from $F$. There is one since the binary cannot separate the cell of its private label. Confinement gives $R_a=\{a,u\}$. At a coordinate $S$ distinguishing $a,u$, necessarily $S_a=S_F$ and $S_u$ has an active companion. This forces $u$ and then $a$ in the five joint omissions. Thus we have the full split as before, with no need for $b$.

Here are the changed counts in the full split replacement. The same possible losses $a,u,x,z,y$ suffice in both versions. The dropped coordinates have private gaps, and $i$ has an additional gap at $u$ in another binary. The latter fact is used only to count $u$ as covered if discarded. When both $R,S$ are dropped, the other two coordinates now have block excess $g_R+g_S-1$. At least this many new singletons are needed at surviving private gaps of $R,S$, even without using $b$. Hence the restriction is all binary and the same gap excess bound applies. With just $S$ dropped the other three coordinates have block excess $2+g_S$. All $g_S$ private gaps of $S$ survive. Another loss is needed for $a$ if it survives, or is supplied by the loss of the block $\{a,u\}$ if it does not. Thus $E\le1$, and the earlier state and label bounds apply without change. This proves the required direction in both versions.

Every separator now takes its source in a cell with a private member, contained wholly in its gaps and needing separation. As before all arrows are on cycles with unique incoming arrows. A full supplier with private labels in different cells is excluded by propagation, as is any paired supplier followed by a paired supplier. The only possible remaining cycle transposes a private pair and the two gaps of the short binary. This is excluded by [the reciprocal argument](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#reciprocal-separation), “Reciprocal separation”. Its proof uses the passing assignment at the short owner's private label, the three passing admissions from the weak test and the state cliques off the pair's path. It allows arbitrarily many away blocks. With only two gaps at the short owner there is no third gap to obstruct the attachment. Thus there is no separator.

The proofs excluding adjacent and diagonal contacts at a mixed pair of two private labels now apply. The three-interval argument uses at most three gaps per owner. In the two-exceptional-interval case four distinct endpoints again force both owners to have three gaps. In the remaining case the two gap sets are disjoint or share just one label and each owner has at most one shared gap, as used in the two marked constructions. A short owner only reduces the available residual labels. In particular a common gap inside the middle interval still leaves exactly one private endpoint at each side. Thus there are no mixed private pairs.

### The common gap case

Every saturated coordinate pair is a double star, with its gaps confined to opposite centers. The only change from the six-gap argument is that a vacant degree-two vertex now gives an immediate contradiction. The block excess of the remaining coordinates is $g_R+g_S-1$, while all $g_R+g_S$ private gaps of the replaced pair must gain singletons in a taxon-minimal incompatible restriction. For the same reason the binary degree argument for a binary with two private gaps and a coordinate still holds, with at most one fewer excess block.

If one label is a gap in all four binaries, there are nine complete labels and all nine cells are singletons. Indeed that label has comparable gap set to every private one, and the eight private labels cannot be together by the preceding arguments. There is room for at most one unsaturated pair. If two different pairs were unsaturated, joining along both and then making the third join would give at most $13-2-2-1=8$ cells by the rank argument. With at least two isolated coordinates in the graph of unsaturated pairs, the center argument of the rank consequence gives a peripheral coordinate regular toward all others with the same center. Its leaves would be complete cells of size at least two. This proves impossibility.

### The short binary case

Here there are seven private binary gaps, so $M\ge7$. A peripheral coordinate has complete leaves. No such leaf lies in one binary gap set, since each binary has at most one shared gap. A binary splitting both the center and its complement would give the same saturated degree argument as at six gaps. In the full split replacement for a short binary paired with a coordinate of width $r$, the remaining block excess is $7-r$. The short binary's private gap and the $5-r$ coordinate gaps require losses, leaving $E\le1$. The state budget has only decreased and at most four contacts can be lost. As before the seven-column estimate applies. Thus all binaries have a constant side, and the two private coordinate markers give a display.

Suppose instead that two classes of two coordinates each have regular cross pairs with fixed centers. As in the six-gap argument put the unions of noncentral blocks and gaps on opposite sides, distributing the labels common to all centers arbitrarily. No full supplier can split both sides for **any** such distribution. Indeed the full split case uses the corrected counts above. The other case in which the remaining private gap $b$ lies in all centers uses only private coordinate gaps, at least two gaps in the two replaced coordinates together, and the surviving central contact $b$. Those hypotheses still hold. For the short binary $i$ with private gap $a$ and shared gap $u$, if $a$ is noncentral and $i$ splits both sides, a noncentral value is $\{a,u\}$ by confinement. A second coordinate in that class distinguishes $a,u$, or they would be in the same cell. We obtain exactly the full split with the short supplier above, using two opposite active witnesses on the other side.

It remains to consider $a$ common to all centers, when $u$ cannot also be common to all centers. No column besides $i$ can have the block $\{a,u\}$. This is clear for coordinates. In a binary this pair would allow it to split both sides by placing $a$ opposite $u$, since each side has at least two private coordinate gaps, active in that binary. Such a binary would be full. Consequently at the private root $a$, every other column has a root block with a companion active in $i$. All blocks away from the root are homogeneous on the active labels of $i$, since otherwise the private merger at $a$ would be forced in six omissions.

If $i$ splits both sides, a coordinate $R$ with $u$ noncentral forces $u$ to a particular side of $i$ by its active companion, since its center crosses the binary cut. Temporarily make this assignment to $u$. If all blocks away from $a$ in other columns are still homogeneous, glue the two proper restrictions at $a$. Thus some column $J$ has an away block becoming mixed. It forces $a$ to a particular side in every omission retaining $i,R,J$, by its root companion. There cannot be two such columns $J$, since their forces would agree in a joint display and one force would remain in all six omissions retaining $i,R$. But dropping the unique $J$ now permits both placements of $a$. Take that omission's display, in which $R$ still forces $u$, and glue its restrictions at $a$ since every retained away block is homogeneous. This is a sixth admission of the placement forced by $i,R,J$, which is impossible.

This excludes a partition of two against two by the same two-marker gluing as before. Thus the unsaturated graph is connected and $M\le13-6=7$. Equality holds. Each of the seven cells has exactly one private label and the two shared labels are in different cells with private companions from the opposite binary pair. Up to relabeling there are two possibilities, according as the short owner supplies one of these private companions or neither.

### Enumeration with the short binary

Both possibilities use [`tallfour16.cpp`](#appendix-replay-programs) with SHORTPROFILE defined. Keep the masks for the two double cells $E=\{0,9\}, F=\{4,8\}$. In the first possibility make owner 0 short by removing label 1 from the complete labels and from its gaps. In the second make owner 1 short by removing label 3 instead. Use the removed bit for the first private coordinate gap, followed by the six bits 10 through 15. The optional owner permutations are now only the swaps within the private pairs of owners 1 and 3 where they still have two private gaps.

The path certificate has no change. The binary gaps are only smaller, the two shared labels still correspond to disjoint pairs of owners, and there is at least one complete label outside the three candidate principal gap sets. Side 1 of each private owner of a double cell must meet the complete labels as before. There are five or six free bits for its projected binary pattern, and the bit for placing its second private gap has no effect if that label is absent.

The seven cells give 365 ternary and 715 four-block projections. The enumeration uses the unique four-block coordinate in the first position, with three ternaries as in the FIVE mode but without any exceptional saturated pair. The total width thirteen and the final count seven reduce the bounds involving the final count by one. In particular the full triple lower bound omitting $t$ is $9-r_t$, with the same possible increase of $\max(0,2-a)$ for the upper bound. The pairwise bounds are unchanged. There are now seven new labels to place.

For a short binary with private gap $a$ and shared gap $u$, a crossing of a coordinate need not put two private gaps in its crossing block. Only the private gap it has is required there when all blocks meet the binary. In the binary generation use a coordinate distinguishing $a,u$, choosing a smallest block at $a$ amongst such coordinates. All its blocks meet this binary, because $a,u$ are in different blocks. In the absence of a crossing the usual fifteen choices suffice. If there is a crossing it must be at $a$ and the opposite leaf rule for this pair confines one whole binary block to this coordinate block. Thus additionally try every proper subset of its active labels of size at least two, checking the complement size as usual.

Run both modes with no arguments or the intervals below.

```sh
c++ -O3 -std=c++20 -DSHORTPROFILE tallfour16.cpp -o tallfourshort0
c++ -O3 -std=c++20 -DSHORTPROFILE -DSECONDPROFILE tallfour16.cpp -o tallfourshort1
./tallfourshort0
./tallfourshort1
```

The MSVC replay used the same definitions via the compiler's D option. The interval column again gives inclusive indices.

| Short owner | Four-block index | Inputs | Completions | Connectivity tests | Survive |
|---|---|---:|---:|---:|---:|
| 0 | 0–249 | 0 | 0 | 0 | 0 |
| 0 | 250–449 | 0 | 0 | 0 | 0 |
| 0 | 450–599 | 300 | 8928 | 9892 | 0 |
| 0 | 600–714 | 3874 | 1172268 | 457708 | 0 |
| 1 | 0–249 | 0 | 0 | 0 | 0 |
| 1 | 250–449 | 742 | 820892 | 554076 | 0 |
| 1 | 450–599 | 357 | 352314 | 220474 | 0 |
| 1 | 600–714 | 3801 | 2180048 | 1622644 | 0 |

Thus every remaining binary has three gaps.

## Further reductions at seven coordinate gaps

Since the short case has been excluded, there are twelve binary gaps, $P=6+w+\sigma$ private. In particular all eight columns now have five states. Besides the case of one common binary gap, already excluded, the repeated labels have one of the following profiles. A label shown as binary or a coordinate gap can be shared among several columns of that type.

| $w$ | $\sigma$ | Repeated labels |
|---:|---:|---|
| 0 | 0 | Three binary pairs |
| 0 | 1 | One binary triple and one binary pair |
| 1 | 0 | Two binary pairs and one binary-coordinate pair |
| 1 | 1 | One triple and one pair, with exactly one coordinate incidence |
| 2 | 0 | Three pairs, with two coordinate incidences |

Indeed the excess of three splits as $1+1+1,2+1$ or 3, and every binary needs a shared gap. In particular at $w=0,\sigma=1$ exactly one binary has two shared gaps and the other three have one shared gap each.

## Conclusion and replay totals

In the seven-gap count, even with nonprivate coordinate gaps, four binaries need at least four repeated incidences. Thus $3-\delta\ge2$. In case of equality there must be two repeated labels with multiplicity two, and all their incidences must be binary. Hence the analysis for a short binary has indeed covered every way for a binary to lose a state. Similarly a label shared by all four binaries exhausts the excess of three. This proves the claimed restrictions without assuming the coordinates have pairwise disjoint gaps at seven.

The four complete runs with GCC 13.3, C++20, optimization level 3 and native architecture agree with the MSVC interval sums. Each row counts visits. The last numerical test in each mode is connectivity at all sixteen labels.

| Mode | Inputs | Completions | Connectivity tests | Survive |
|---|---:|---:|---:|---:|
| Two four-block columns | 40,822 | 9,432,692 | 5,300,054 | 0 |
| One five-block column | 58,502 | 5,093,720 | 2,835,530 | 0 |
| Short owner 0 | 4,174 | 1,181,196 | 467,600 | 0 |
| Short owner 1 | 4,900 | 3,353,254 | 2,397,194 | 0 |

The comments in the source refer to the four-coordinate argument in this note.

## Appendix. Replay programs

### tallfour16.cpp

SHA-256 with LF line endings is `54eebc085b5248d5243727709daa6ca30ebb146619da6f79f80aad2b9f61fc94`.

```cpp
// Four nonbinary columns on sixteen labels. Compile with no option,
// FIVE, SHORTPROFILE, or SHORTPROFILE and SECONDPROFILE. See tallfour16.md for the proofs.
#include <bit>
#include <algorithm>
#include <cassert>
#include <cstdlib>
#include <cstdio>
#include <vector>
#include <unordered_map>
#ifdef _WIN32
#define NOMINMAX
#include <windows.h>
#endif
using namespace std;
using I=unsigned;
using L=unsigned long long;
#if defined(SHORTPROFILE) && defined(FIVE)
#error incompatible profiles
#endif
#ifdef SHORTPROFILE
 #ifdef SECONDPROFILE
 constexpr int shortOwner=1;
 #else
 constexpr int shortOwner=0;
 #endif
#else
constexpr int shortOwner=-1;
#endif
constexpr bool isShort=shortOwner>=0;
constexpr int omit=isShort?(shortOwner?8:2):0;
constexpr int X=1023^omit,extraCount=isShort?7:6;
constexpr int G[4]={259&X,268&X,560,704};
constexpr int em[2]={1+512,16+256};
constexpr int sub(int a,int b){return (a&~b)==0;}
constexpr int pop(int a){return popcount((I)a);}
#ifdef FIVE
constexpr bool five=true;
#else
constexpr bool five=false;
#endif
constexpr bool threeT=five||isShort;
constexpr int widths[4]={five?5:4,threeT?3:4,3,3};
constexpr int stride=threeT?3:4,jobExtent=isShort?715:five?3838:2794;
constexpr int numCells=isShort?7:8;
int cells[8];
// For each projection b[], sim encodes equality of each cell pair.
// The two root labels e=0,1 refer to cells E and F. The masks
// allow, hit and two implement the path tests in tallfour16.md.
struct Row{
  int n=0,b[5]={}; unsigned sim=0, allow[2]={},hit[2]={};
  int root[2]={}, h[2]={}, k[2]={}, two[2]={};
  L pat[2]{};
  L alpha[2][4]{}, beta[2][4]{};
};
vector<Row> rows[6];
int pv[2][64];
// Index the six bits free after setting the companion to side zero.
// The four completions w assign the second private and shared gaps.
void preprow(Row&r){
 for(int e=0;e<2;e++){
  int o=2*e,g=G[o],x=1<<(4*e),a=(x<<1)&g,u=256<<e;
  for(int k=0;k<64;k++){
   int p=pv[e][k];if(!p)continue;L f=1ULL<<k;
   int t=0;bool ok=true;
   for(int j=0;j<r.n;j++){
     int b=r.b[j];if(b&r.root[e]) continue;
     if(b&p)t|=1;
     if(b&~(g|p))t|=2;
     if((b&p)&&(b&~(g|p)))ok=false;
   }
   if(r.root[e]&p){
      if((a&&!(r.root[e]&a))||(t==3&&r.n!=5))ok=false;
   }
   if(!ok)continue;
   r.pat[e]|=f;
   for(int w=0;w<4;w++){
      int s=p|(w&1?a:0)|(w&2?u:0);
      for(int q=0;q<2;q++){
         int z=q?s|x:s;
         int cnt=0;
         for(int j=0;j<r.n;j++)cnt+=!!(r.b[j]&z)&&!!(r.b[j]&~z);
         if(cnt<2)(q?r.alpha:r.beta)[e][w]|=f;
      }
   }
  }
 }
}
// Restricted-growth strings, followed by empty projected names.
void gen(int n,Row r={},int i=0){
 if(r.n>n)return;
 if(i<numCells){for(int j=0;j<=r.n;++j) if(j<n){
   Row s=r;s.b[j]|=cells[i];s.n+=j==r.n;gen(n,s,i+1);
 }return;}
 int need=0;
 for(int j=0;j<n;++j) need+=max(0,2-pop(r.b[j]));
 if(need>extraCount-(5-n))return;
 for(int e=0;e<2;++e){
   int o=e*2,opp=2-o;
   int g0=G[o]|G[opp],g1=G[o]|G[opp+1],g2=G[opp]|G[opp+1];
   int num=0;
   for(int j=0;j<r.n;++j){
     int b=r.b[j];
     if(b&em[e])r.root[e]=b;
     else if(pop(b)>=2 && (sub(b,g0)||sub(b,g1)||sub(b,g2)))++num;
   }
   if(sub(r.root[e],g0)||sub(r.root[e],g1)){
      r.k[e]=num;
      r.h[e]=num&&(pop(r.root[e])>2);
      r.two[e]=num>=2;
   }
   int bi=0;
   for(int g:{g0,g1,g2}){
      int d=g&~em[e];
      for(int l=d;l;l=(l-1)&d){
         if(pop(l)<2||sub(l,G[o])||sub(l,G[opp])||sub(l,G[opp+1]))continue;
         assert(bi<32);
         unsigned v=1u<<bi++;
         int blocks=0;bool ok=true;
         for(int q=0;q<r.n;q++){
            int b=r.b[q];if(b&em[e])continue;
            if(!(b&l))continue;
            if(pop(b)<2||!sub(b,l)){ok=false;break;}
            ++blocks;
         }
         if(ok)r.allow[e]|=v;
         if(ok&&blocks&&r.k[e])r.hit[e]|=v;
      }
   }
 }
 r.n=n;int bit=0;
 for(int i=0;i<numCells;++i)for(int j=0;j<i;++j,++bit)for(int k=0;k<n;++k)if((r.b[k]&cells[i])&&(r.b[k]&cells[j]))r.sim|=1u<<bit;
 preprow(r);rows[n].push_back(r);
}
struct Rel{
 bool ok=false;
 bool reg=false;
 int q=0;
};
Rel relate(const Row&a,const Row&b){
 int n=a.n,m=b.n;
 int p[10];for(int i=0;i<n+m;++i)p[i]=i;
 int da[5]={},db[5]={};
 Rel t;
 for(int i=0;i<n;++i)for(int j=0;j<m;++j)if(a.b[i]&b.b[j]){
   int x=i,y=n+j;
   while(p[x]!=x)x=p[x];while(p[y]!=y)y=p[y];
   if(x==y)return {};
   p[x]=y;++t.q;da[i]++;db[j]++;
 }
 if(t.q==n+m-1){
   for(int i=0;i<n;++i)if(da[i]==2)return {};
   for(int j=0;j<m;++j)if(db[j]==2)return {};
   t.reg=*max_element(da,da+n)==m&&*max_element(db,db+m)==n;
 }
 t.ok=true;return t;
}

int rootOpt[2][3]={{G[0]|G[2],G[0]|G[3],G[2]|G[3]}, {G[2]|G[0],G[2]|G[1],G[0]|G[1]}};
// A necessary pair of different coordinates H,N. The caller tries both orders.
int cert(const Row&h, const Row&n){
 if(h.n+n.n<7)return 0;
 int res=0;
 for(int e=0;e<2;++e)if(h.h[e]&&n.k[e]&& (h.root[e]&~n.root[e])){
   int r=h.root[e]|n.root[e];if(!sub(r,rootOpt[e][0])&&!sub(r,rootOpt[e][1]))continue;
   int ex=X&~(rootOpt[e][0]|rootOpt[e][1]);
   int cnt=0;
   for(int i=0;i<h.n;++i)for(int j=0;j<n.n;++j)cnt+=!!(ex&h.b[i]&n.b[j]);
   if(cnt>h.n+n.n-6)continue;
   for(auto g:rootOpt[e]){
      g&=~em[e];int p=0;
      for(int i=0;i<n.n;++i)if(pop(n.b[i])>=2&&sub(n.b[i],g))p|=n.b[i];
      for(int j=0;j<h.n;++j)if(pop(h.b[j])>=2&&sub(h.b[j],p))res|=1<<e;
   }
 }
 return res;
}
struct Pair {
 unsigned char ok, reg, q, cert;
};
Pair relateX[5000][5000];
Row all[5000]; int nT,nA;
L cnt[16]{};
int sig(const Row&a,const Row&b,const Row&c) {
 int count=0;
 for(int i=0;i<a.n;++i)for(int j=0;j<b.n;++j){
  int p=a.b[i]&b.b[j];if(p==0)continue;
  for(int k=0;k<c.n;++k)count+=!!(p&c.b[k]);
 }
 return count;
}
int il=0,ih=jobExtent;

// Either the path witnesses can occur with all coordinate rows present,
// or they must be possible for at least two different coordinate omissions.
bool possible(int a,int b,int c,int d,int e){
  int id[4]={a,b,c,d};
  unsigned mask[4];
  unsigned both=0;
  for(int j=0;j<4;++j){
    mask[j]=all[id[j]].allow[e];
    if(all[id[j]].two[e])both|=all[id[j]].hit[e];
    for(int k=0;k<j;++k)
       if(relateX[id[j]][id[k]].cert>>e&1)both|=all[id[j]].hit[e]&all[id[k]].hit[e];
  }
  if(!both)return false;
  unsigned x=mask[0]&mask[1],y=mask[2]&mask[3];
  if(x&y&both)return true;
  int total=0;
  for(int i=0;i<4;++i){
    unsigned valid=both;
    for(int j=0;j<4;++j)if(i!=j)valid&=mask[j];
    if(!valid)continue;
    unsigned w=0;
    for(int j=0;j<4;++j)if(i!=j){
       if(all[id[j]].two[e])w|=all[id[j]].hit[e];
       for(int k=0;k<j;++k)if(i!=k&&(relateX[id[j]][id[k]].cert>>e&1))
           w|=all[id[j]].hit[e]&all[id[k]].hit[e];
    }
    if(w&valid)++total;
  }
  return total>=2;
}
// Both positions of a private gap must survive two distinct omissions.
L permitted(int i,int j,int k,int l,int e){
 int ids[4]={i,j,k,l};
 L m=~0ULL;
 for(int x:ids)m&=all[x].pat[e];
 if(!m)return 0;
 L ans[2]{};
 for(int q=0;q<2;q++){
   L once=0,twice=0;
   for(int om=0;om<4;om++){
      L v=0;
      for(int w=0;w<4;w++){
         L yes=m;
         for(int a=0;a<4;a++)if(a!=om){
            auto&r=all[ids[a]];yes&=(q?r.alpha:r.beta)[e][w];
         }
         v|=yes;
      }
      twice|=once&v;once|=v;
   }
   ans[q]=twice;
 }
 return ans[0]&ans[1];
}


int relc[3][65536],hd[3][65536];
int star[3][16];
const int aa[6]={0,0,0,1,1,2},bb[6]={1,2,3,2,3,3};
// Each active contact (i,j) has bit stride*i+j.
// hd records allowable centers, including the exceptional five-by-three case.
void initrel(){
 for(int d=0;d<3;d++){
   if((five&&d==1)||(isShort&&d==0))continue;
   int n=threeT?5-d:4-(d==2),m=threeT?3:4-(d!=0);
   for(int i=0;i<n;i++)for(int j=0;j<m;j++)
     for(int p=0;p<n;p++)for(int q=0;q<m;q++)if(p==i||q==j)star[d][stride*i+j]|=1<<(stride*p+q);
   for(int z=0;z<65536;z++)if(pop(z)<=n+m-1){
     bool ok=true;int P[8]={1,2,4,8,16,32,64,128};
     for(int v=z;v;v&=v-1){
        int e=countr_zero((unsigned)v),i=e/stride,j=e%stride;
        if(i>=n||j>=m||P[i]==P[j+n]){ok=false;break;}
        int mask=P[i]|P[j+n];
        for(int a=0;a<8;a++)if(mask&(1<<a))P[a]=mask;
     }
     if(!ok)continue;
     for(int i=0;i<n;i++)for(int j=0;j<m;j++)if(sub(z,star[d][stride*i+j]))hd[d][z]|=1<<(stride*i+j);
     if(n==5){
        if(pop(z)<n+m-1)hd[d][z]=0x7fff;
        else{
           int r=-1;bool legal=true;
           for(int i=0;i<5;i++){
             int c=pop((z>>(3*i))&7);
             if(c==2)legal=false;
             if(c==3)r=i;
           }
           for(int j=0;j<3;j++)if(pop(z&(0x1249<<j))==2)legal=false;
           hd[d][z]=legal&&r>=0?7<<(3*r):0;
        }
     }
     if(pop(z)<n+m-1||hd[d][z])relc[d][z]=1;
   }
 }
}
L callsY=0,nodesY=0,leavesY=0,okY=0;
struct Type{
 int v[4],trip,edge[6];
};
struct Vars {
 int r[6],hub[6],b[4][5]{};
 int ex[4];
};

constexpr int Z=65535;
L events[5]{},fails[16]{};
struct Bincheck{
 int ra[4][5],rowgap[4],pr[4]={3&X,12&X,48,192};
 int values[4][16384],n[4],pnow[4],pp[2];
 bool bin(int p,int a,int q,int b){
    int u[2]={p,Z&~(p|G[a])},v[2]={q,Z&~(q|G[b])};
    int m0=0,missing=0;
    for(int i=0;i<2;i++)for(int j=0;j<2;j++)if(!(u[i]&v[j])){++m0;missing=2*i+j;}
    if(!m0)return false;
    if(m0==1&&((u[missing/2]&pr[b])||(v[missing%2]&pr[a])))return false;
    return true;
 }
 bool rowcompatible(int t,int p){
    int g=G[t];
    for(int j=0;j<4;j++){
       bool hidden=false;int cross=0;int side[2]={};
       for(int h=0;h<widths[j];h++){
          int b=ra[j][h];
          if(!(b&~g)){hidden=true;continue;}
          if(!(b&p))side[0]|=b;
          else if(!(b&~(p|g)))side[1]|=b;
          else if(cross)return false;
          else cross=b;
       }
       if(cross){
          if((side[0]|side[1])&pr[t])return false;
          if(!hidden){
             if(widths[j]==5)continue;
             if(side[0]&&side[1])return false;
             if(side[0]&&(rowgap[j]&p))return false;
             if(side[1]&&(rowgap[j]&~p))return false;
          }
       }
    }
    return true;
 }
 // For full owners, in a coordinate separating the two private labels, every
 // block of this row must be constant on the binary's active labels.
 // For a short binary, also try proper subsets of the private block.
 bool choices(int t){
    int h=0;int restricted=0;
    if(t==shortOwner){
       int best=17;
       for(int i=0;i<4;i++)for(int b=0;b<widths[i];b++){
          int mask=ra[i][b];if(!(mask&pr[t])||(mask&G[t]&~pr[t]))continue;
          if(pop(mask)<best){best=pop(mask);h=i;restricted=mask&~G[t];}
       }
       assert(restricted);
    }else for(;h<4;h++){
       bool agree=false;
       for(int j=0;j<widths[h];j++)if(sub(pr[t],ra[h][j]))agree=true;
       if(!agree)break;
    }
    assert(h<4);
    int pieces[5],c=0;
    for(int j=0;j<widths[h];j++)pieces[c++]=ra[h][j]&~G[t];
    for(int z=rowgap[h];z;z&=z-1)pieces[c++]=z&-z;
    assert(c==5);n[t]=0;
    for(int m=1;m<16;m++){
       int p=0;
       for(int b=0;b<4;b++)if(m>>b&1)p|=pieces[b];
       if(pop(p)<2||pop(p)>14-pop(G[t]))continue;
       if(p&em[t==2])p^=Z&~G[t];
       if(!(t&1)&&(p&X)!=pp[t/2])continue;
       bool same=true;
       for(int e=0;e<2;e++)if((p&em[e])&&(~(p|G[t])&em[e]))same=false;
       if(!same||!rowcompatible(t,p))continue;
       values[t][n[t]++]=p;
    }
    for(int s=restricted;s;s=(s-1)&restricted){
       if(s==restricted||pop(s)<2)continue;
       int p=s;
       if(p&em[t==2])p^=Z&~G[t];
       if(!(t&1)&&(p&X)!=pp[t/2])continue;
       bool same=true;
       for(int e=0;e<2;e++)if((p&em[e])&&(~(p|G[t])&em[e]))same=false;
       if(!same||!rowcompatible(t,p))continue;
       values[t][n[t]++]=p;
    }
    return n[t]>0;
 }
 // Graph on all labels except bit, from states avoiding bit.
 bool graph(){
   for(int bit=1;bit<65536;bit*=2){
     int reach=(Z^bit)&-(Z^bit),old=0;
     while(old!=reach){
       old=reach;
       for(int j=0;j<4;j++){
          for(int b=0;b<widths[j];b++){
             int m=ra[j][b];
             if(!(m&bit)&&(m&reach))reach|=m;
          }
          int p=pnow[j],q=Z&~(p|G[j]);
          if(!(p&bit)&&(p&reach))reach|=p;
          if(!(q&bit)&&(q&reach))reach|=q;
       }
     }
     if((reach|bit)!=Z){ ++fails[countr_zero((unsigned)bit)];return false;}
   }
   return true;
 }
 bool fit(const Vars&s,int p0,int p1){
   pp[0]=p0;pp[1]=p1;
   for(int h=0;h<4;h++){
      rowgap[h]=Z;
      for(int j=0;j<widths[h];j++){
          ra[h][j]=s.b[h][j];rowgap[h]^=ra[h][j];
      }
   }
   if(!choices(0)||!choices(2))return false;
   ++events[0];
   if(!choices(1)||!choices(3))return false;
   ++events[1];
   for(int a=0;a<n[0];a++)for(int b=0;b<n[2];b++){
      int p=pnow[0]=values[0][a],q=pnow[2]=values[2][b];
      if(!bin(p,0,q,2))continue;
      ++events[2];
      for(int c=0;c<n[1];c++){
         int r=pnow[1]=values[1][c];
         if(!bin(p,0,r,1)||!bin(q,2,r,1))continue;
         for(int d=0;d<n[3];d++){
            int s=pnow[3]=values[3][d];
            if(!bin(p,0,s,3)||!bin(q,2,s,3)||!bin(r,1,s,3))continue;
            ++events[3];
            if(!graph())continue;
            ++events[4];return true;
         }
      }
   }
   return false;
 }
};
Bincheck bc4;

// Introduce the private coordinate gaps on the remaining labels.
// Their three other values are mixed-radix digits. Preserve multiplicity
// by nondecreasing, not necessarily distinct, triples for each gap owner.
struct Ycheck{
 Row* rr[4];
 int p[2],low[4],high[4],cnt[4],order[extraCount],pic[4][6][2];
 L proj[4];
 Type domain[4][64];
 Vars base;
 int qid(int k){return 8-widths[aa[k]]-widths[bb[k]];}
 bool leaf(const Vars&s){
   int rgraph[4]={1,2,4,8};
   int uns[4]={};
   for(int k=0;k<6;k++){
     int c=qid(k);
     int n=pop(s.r[k]);if(n<6-c)return false;
     if(n==6-c){
       int x=aa[k],y=bb[k],u=rgraph[x]|rgraph[y];
       for(int j=0;j<4;j++)if(u&(1<<j))rgraph[j]=u;
       uns[x]|=1<<y;uns[y]|=1<<x;
     }else if(!(s.hub[k]&hd[c][s.r[k]]))return false;
   }
   if(rgraph[0]!=15)return false;
   for(int i=0;i<4;i++){
     int n=low[i]+s.ex[i];
     int deg=0;
     for(int j=0;j<4;j++)if(i!=j)deg+=pop(uns[j]&~(1<<i));
     int lower=numCells+2-widths[i];
     if(n<lower||n>lower+max(0,2-deg/2))return false;
   }
   ++leavesY;
   return bc4.fit(s,p[0],p[1]);
 }
 bool rec(int d,const Vars&s,int st){
    ++nodesY;
    if(d==extraCount)return leaf(s);
    int t=order[d];
    for(int f=st;f<cnt[t];f++){
       Type&ty=domain[t][f];
       Vars w=s;
       bool pass=true;
       for(int i=0;i<4;i++)if(i!=t){
          w.b[i][ty.v[i]]|=(isShort&&d==0)?omit:1<<(d+10-int(isShort));
          int deficit=0;
          for(int j=0;j<widths[i];j++)deficit+=max(0,2-pop(w.b[i][j]));
          int left=0;for(int a=d+1;a<extraCount;a++)left+=order[a]!=i;
          if(deficit>left){pass=false;break;}
       }
       if(!pass)continue;
       if(!(proj[t]&(1ULL<<ty.trip))&&(d==0||order[d-1]!=t||f!=st))++w.ex[t];
       if(low[t]+w.ex[t]>high[t])continue;
       for(int k=0;k<6;k++){
          int h=qid(k);
          if(t==aa[k]||t==bb[k])w.hub[k]&=ty.edge[k];
          else w.r[k]|=ty.edge[k];
          int m=pop(w.r[k]);
          if(!relc[h][w.r[k]]||(m==7-h&&!(w.hub[k]&hd[h][w.r[k]]))){pass=false;break;}
          int rem=0;for(int a=d+1;a<extraCount;a++)rem+=order[a]!=aa[k]&&order[a]!=bb[k];
          if(m+rem<6-h){pass=false;break;}
       }
       if(pass&&rec(d+1,w,(d+1<extraCount&&order[d+1]==t)?f:0))return true;
    }
    return false;
 }
 bool calc(int i,int j,int k,int l,int ka,int kb){
    ++callsY;
    p[0]=pv[0][ka];p[1]=pv[1][kb];
    int names[4]={i,j,k,l};
    for(int a=0;a<4;a++){
       rr[a]=&all[names[a]];
       auto&r=*rr[a];
       for(int b=0;b<=r.n;b++)for(int e=0;e<2;e++){
          int g=G[2*e],m=3;
          if(b<r.n){
             int act=r.b[b]&~g;
             if(act&p[e])m&=2;
             if(act&~p[e])m&=1;
             if(r.b[b]==r.root[e]&&(2*e==shortOwner||(r.root[e]&(2<<(4*e))))){
                int rest=X&~(r.root[e]|g);
                if(r.n==5||!(rest&p[e])||!(rest&~p[e]))m=3;
             }
          }
          pic[a][b][e]=m;
       }
       base.ex[a]=0;cnt[a]=0;
       for(int b=0;b<r.n;b++)base.b[a][b]=r.b[b];
    }
    for(int c=0;c<6;c++){
       int a=aa[c],b=bb[c];
       base.r[c]=0;base.hub[c]=65535;
       for(int x=0;x<widths[a];x++)for(int y=0;y<widths[b];y++)if(rr[a]->b[x]&rr[b]->b[y])
          base.r[c]|=1<<(stride*x+y);
    }
    for(int t=0;t<4;t++){
       int forced=0;
       for(int c=0;c<6;c++)if(t!=aa[c]&&t!=bb[c]&&!hd[qid(c)][base.r[c]])++forced;
       high[t]=numCells+2-widths[t]+max(0,2-forced);
       proj[t]=0;
       for(int e=0;e<2;e++)
          if(!pic[t][0][e])return false;
       int total=1;for(int a=0;a<4;a++)if(t!=a)total*=widths[a];
       for(int u=0;u<total;u++){
          Type ty{};int h=u,mask=X;
          for(int a=0;a<4;a++)if(a!=t){ty.v[a]=h%widths[a];h/=widths[a];}
          ty.trip=u;
          int pw[2]={3,3};
          for(int a=0;a<4;a++)if(a!=t){
             mask&=rr[a]->b[ty.v[a]];
             for(int e=0;e<2;e++)pw[e]&=pic[a][ty.v[a]][e];
          }
          if(mask)proj[t]|=1ULL<<u;
          if(!pw[0]||!pw[1])continue;
          bool good=true;
          for(int c=0;c<6;c++){
             int a=aa[c],b=bb[c];
             if(t==a)ty.edge[c]=(threeT?0x1249:0x1111)<<ty.v[b];
             else if(t==b)ty.edge[c]=((1<<stride)-1)<<(stride*ty.v[a]);
             else{
               ty.edge[c]=1<<(stride*ty.v[a]+ty.v[b]);
               if(!relc[qid(c)][base.r[c]|ty.edge[c]]){good=false;break;}
             }
          }
          if(good)domain[t][cnt[t]++]=ty;
       }
       low[t]=popcount(proj[t]);
       if(low[t]>high[t])return false;
       if(widths[t]==5)continue; // no new labels have this gap
       if(!cnt[t])return false;
       int n=0;
       for(int z=0;z<cnt[t];z++){
          int bit=!!(proj[t]&(1ULL<<domain[t][z].trip));
          if(!bit&&low[t]==high[t])continue;
          if(bit&&low[t]+4-widths[t]<numCells+2-widths[t])continue;
          domain[t][n++]=domain[t][z];
       }
       if(!n)return false;
       cnt[t]=n;
    }
    int z[4]={0,1,2,3};
    sort(z,z+4,[&](int x,int y){return cnt[x]<cnt[y];});
    int t=0;for(int a:z)for(int b=0;b<5-widths[a];++b)order[t++]=a;
    return rec(0,base,0);
 }
};
Ycheck yy;


// Cell automorphisms preserve both widths and the chosen ownership orbit.
int imageR[8][5000];
void orbitInit(){
 unordered_map<unsigned,int> index;
 for(int j=0;j<nA;j++)index[all[j].sim|((j>=nT)<<28)]=j;
 assert(index.size()==nA);
 for(int p=0;p<8;p++){
   int a[8]={0,1,2,3,4,5,6,7};
   if(isShort){
      if((p&1)&&!shortOwner)swap(a[2],a[3]);
      if(p&2)swap(a[5],a[6]);
   }else{
   if(p&1)swap(a[3],a[4]);
   if(p&2)swap(a[6],a[7]);
   if(p&4){swap(a[0],a[1]);for(int i=2;i<5;i++)swap(a[i],a[i+3]);}
   }
   for(int j=0;j<nA;j++){
      unsigned sim=0,bit=0;
      for(int u=0;u<numCells;u++)for(int v=0;v<u;v++,bit++)if(all[j].sim>>bit&1){
         int x=max(a[u],a[v]),y=min(a[u],a[v]);sim|=1u<<(x*(x-1)/2+y);
      }
      imageR[p][j]=index.at(sim|((j>=nT)<<28));
   }
 }
}
int canonical(int i,int j,int k=-1,int l=-1){
 for(int p=1;p<8;p++){
   int a=imageR[p][i],b=imageR[p][j];
   if(threeT){
      if(a<i)return 0;
      if(a==i&&k>=0){
         int b0[3]={b,imageR[p][k],imageR[p][l]};
         sort(b0,b0+3);
         if(b0[2]<j||(b0[2]==j&&(b0[1]<max(k,l)||(b0[1]==max(k,l)&&b0[0]<min(k,l)))))return 0;
      }
      continue;
   }
   if(a<b)swap(a,b);
   if(a<i||(a==i&&b<j))return 0;
   if(k>=0&&a==i&&b==j){
      int u=imageR[p][k],v=imageR[p][l];if(u<v)swap(u,v);
      if(u<max(k,l)||(u==max(k,l)&&v<min(k,l)))return 0;
   }
 }
 return 1;
}

void run(){
 initrel();
 int count=0;
 for(int x:{513,272,2,4,8,32,64,128})if(x!=omit)cells[count++]=x;
 assert(count==numCells);
 for(int e=0;e<2;e++){
   int d=X&~(G[2*e]|em[e]),n=0;
   for(int s=d;;s=(s-1)&d){pv[e][n++]=s;if(!s)break;}
   assert(n==32||n==64);
 }
 gen(3);gen(widths[0]);
 assert(rows[3].size()==(isShort?365:1094)&&rows[widths[0]].size()==jobExtent);
 printf("Q range [%d,%d), %zu ternary and %zu high-arity projections\n",il,ih,rows[3].size(),rows[widths[0]].size());
 nA=0;
 for(auto&r:rows[3])all[nA++]=r;nT=nA;
 for(auto&r:rows[widths[0]])all[nA++]=r;
 orbitInit();
 L p[2][2][4]={};
 for(int i=0;i<nA;++i)for(int j=0;j<=(threeT?min(i,nT-1):i);++j){
   auto&r=all[i];auto&s=all[j];auto t=relate(r,s);
   if(!t.ok)continue;
   unsigned char k=cert(r,s)|cert(s,r);p[i>=nT][j>=nT][k]++;
   relateX[i][j]=relateX[j][i]=Pair{1,(unsigned char)t.reg,(unsigned char)t.q,k};
 }
 for(int a=0;a<2;++a)for(int b=0;b<=a;++b)printf("pair=%d%d c0=%llu c1=%llu c2=%llu c3=%llu\n",a,b,p[a][b][0],p[a][b][1],p[a][b][2],p[a][b][3]);

 int list[4][1200];
 for(int i=nT+il;i<min(nA,nT+ih);++i)for(int j=threeT?0:nT;j<=(threeT?nT-1:i);++j){
   auto&a=all[i];auto&b=all[j];auto&ab=relateX[i][j];if(!ab.ok||!canonical(i,j))continue;
   int e=ab.cert|(!!(a.two[0]||b.two[0]))|(2*!!(a.two[1]||b.two[1]));
   ++cnt[e];int lens[4]{};
   for(int k=0;k<(threeT?j+1:nT);k++){
       auto&ak=relateX[i][k];auto&bk=relateX[j][k];
       if(!ak.ok||!bk.ok)continue;
       int f=ak.cert|bk.cert;
       list[f][lens[f]++]=k;
   }
   for(int f=0;f<4;++f)for(int g=0;g<=f;++g)if((e|f|g)==3){
      auto&ct=cnt[4+e];
      for(int ki=0;ki<lens[f];++ki){
        int k=list[f][ki];auto&c=all[k];auto&ac=relateX[i][k];auto&bc=relateX[j][k];
        for(int li=0;li<(g==f?ki+1:lens[g]);++li){
          int l=list[g][li];auto&d=all[l];auto&cd=relateX[k][l];if(!cd.ok)continue;
          auto&ad=relateX[i][l];auto&bd=relateX[j][l];++ct;
          if(a.sim&b.sim&c.sim&d.sim)continue;
          if(ab.q+cd.q<=numCells||ac.q+bd.q<=numCells||ad.q+bc.q<=numCells)continue;
          ++cnt[8];
          int m1=sig(a,b,c),m2=sig(a,b,d),m3=sig(a,c,d),m4=sig(b,c,d);
          if(m1<numCells-2||m2<numCells-2||m3<numCells+1-widths[1]||m4<numCells+1-widths[0])continue;
          if(m1>min({ab.q+2,ac.q+widths[1]-1,bc.q+widths[0]-1})||m2>min({ab.q+2,ad.q+widths[1]-1,bd.q+widths[0]-1})||
             m3>min({cd.q+widths[0]-1,ac.q+2,ad.q+2})||m4>min({cd.q+widths[1]-1,bc.q+2,bd.q+2}))continue;
          ++cnt[9];
          int qreg=ab.reg+cd.reg+ac.reg+bc.reg+ad.reg+bd.reg;
          if(qreg>3||ab.reg+ac.reg+ad.reg==3||ab.reg+bc.reg+bd.reg==3||
             ac.reg+bc.reg+cd.reg==3||ad.reg+bd.reg+cd.reg==3)continue;
          ++cnt[10];
          if(!possible(i,j,k,l,0))continue;
          ++cnt[11];
          if(!possible(i,j,k,l,1))continue;
          ++cnt[12];
          if(!canonical(i,j,k,l))continue;
          L ma=permitted(i,j,k,l,0);if(!ma)continue;
          ++cnt[13];
          L mb=permitted(i,j,k,l,1);if(!mb)continue;
          ++cnt[14];cnt[15]+=popcount(ma)*popcount(mb);
          for(L a=ma;a;a&=a-1)for(L b=mb;b;b&=b-1){
             int ka=countr_zero(a),kb=countr_zero(b);
             if(!yy.calc(i,j,k,l,ka,kb))continue;
             ++okY;
             if(okY<=6){
               printf("hit %d %d %d %d PA=%d PB=%d\n",i,j,k,l,pv[0][ka],pv[1][kb]);
               for(int z:{i,j,k,l}){
                  for(int p=0;p<all[z].n;p++)printf(" %3d",all[z].b[p]);puts("");
               }
             }
          }
        }
      }
   }
 }
 printf("first-disconnection ");for(auto x:fails)printf("%llu ",x);puts("");
 printf("binary ");for(auto x:events)printf("%llu ",x);puts("");
 printf("calls %llu nodes %llu leaves %llu wins %llu\n",callsY,nodesY,leavesY,okY);
 printf("QQ c0=%llu c1=%llu c2=%llu c3=%llu\n",cnt[0],cnt[1],cnt[2],cnt[3]);
 printf("plusTT c0=%llu c1=%llu c2=%llu c3=%llu\n",cnt[4],cnt[5],cnt[6],cnt[7]);
 printf("raw %llu triple %llu rank %llu\n",cnt[8],cnt[9],cnt[10]);
 printf("E %llu F %llu pa %llu pb %llu sum %llu\n",cnt[11],cnt[12],cnt[13],cnt[14],cnt[15]);
}
int main(int argc,char**argv){
#ifdef _WIN32
 SetPriorityClass(GetCurrentProcess(),BELOW_NORMAL_PRIORITY_CLASS);
#endif
 if(argc>1)il=atoi(argv[1]);
 if(argc>2)ih=atoi(argv[2]);
 if(argc>3||il<0||il>=ih||ih>jobExtent)return 2;
 run();return okY?1:0;
}
```
