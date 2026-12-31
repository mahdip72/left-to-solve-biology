# A shared singleton of two nonbinary characters at sixteen taxa

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

Consider a finite family of characters with at most five states each. Suppose all subfamilies of at most seven characters display, yet the entire family does not. Minimize the number of characters, then the number of taxa, then the sum of the state counts. We work with eight characters on sixteen taxa in this minimum.

**Result.** Suppose exactly four characters have at least three nonsingleton states. Their sets of singleton labels must be pairwise disjoint. In particular the seven singleton states of those four characters require seven different labels. A label in this set may still be a singleton in a binary.

The proof reduces a putative shared singleton to a single pattern of complete labels. A finite search with source below excludes the pattern. This is a necessary condition for a five-state obstruction. It supplies no new lower-bound example.

## Background

The notes [R](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md), [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md), [desk 23526](https://github.com/mahdip72/left-to-solve-biology/blob/7e315a23e72a1e66ae298dee6b4244083fe68645/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-8.md) and [desk 23535](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md) restrict the minimum to eight characters and thirteen through sixteen taxa. At sixteen taxa [desk 23627](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md), [desk 23629](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md), [desk 23649](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md) and [desk 23656](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md) leave four or five nonbinary characters, with at least one four-block or larger character in the case of four. These are candidate results for review.

In this series we use prior work by 0thomas, greenpendulum, mettavector and Alex-Bouchet, the rooted tests by ururk in [PR 358](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/358) and the method of private mergers by TanmayPatil-1 in [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478) §15. We do not use the seven-character arity claim or the five-state bound in that PR.

## Terminology and estimates

A display is a tree with the taxa as leaves on which each character has disjoint state hulls. Columns are characters, labels are taxa, a block is a nonsingleton state, and a gap is a singleton. A binary has two blocks and a ternary has three. Nonbinary columns are also called coordinates. A gap is private when its label is a gap in no other column. The owner of a private gap is its column. Each label has at least one gap, by [M §1](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#1-the-graph-at-a-private-gap). Here M denotes Part M of R. Each binary needs a shared gap by [M §13](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#13-gap-count). We write sets additively for disjoint unions. The restriction to a proper set of labels displays. An omission drops a column, a deletion drops a label. All single omissions display.

A taxon-minimal essential obstruction fails to display, but every omission and every deletion displays. Write E for the total number of blocks over two per column, and e for the total gap count over one per label. Thus E+e is the number of states across all columns less twice the number of columns and less the number of labels. We use the [private merger bound](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#a-five-omission-bound-for-private-gaps), [Part A of the seventeen-label note](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-framework), and the [weak test with a companion](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa). The term weak refers to a necessary assignment test on the separate blocks of a column before imposing the order for its away blocks.

## The case under study

By [desk 23657](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#further-reductions-at-seven-coordinate-gaps) the coordinate widths, counting blocks, are $4,3,3,3$, and every column uses five states. There are nineteen gap incidences on sixteen labels. Each binary has a shared gap. If one label $z$ is a gap of two coordinates, this uses two of at most six incidences at repeated labels. Hence exactly three labels are repeated, each twice. The other two are binary gaps, shared by disjoint pairs of binaries. This is one of the possibilities in the last row of the table in desk 23657.

A label is complete if active in every coordinate. Its four coordinate values constitute its signature. A cell consists of the complete labels of one signature. We write $M$ for the number of cells in this proof, distinct from the part name M above. A separator of a cell is a binary both of whose blocks meet the cell. Write $X$ for the set of complete labels. The [cell observations](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#profiles-and-cells), the [supplier argument](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#at-six-nonbinary-gaps-a-full-supplier-cannot-start-a-path) and the [cycle argument](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#no-binary-separates-a-cell) will be used below. In a saturated pair the incidence graph on all block names with edges for nonempty intersections is a tree. Its leaf rule forbids a **private** opposite gap on a leaf. Clean coordinates have no common gap with another coordinate, and dirty coordinates are the two with gap $z$.

For split replacements we use the [six-binary bound](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md#six-binary-columns-on-ten-labels), the [gapless seven-column estimate](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md#seven-essential-columns-with-a-gapless-split), the [full-split consequence](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md#a-test-for-splits-specified-by-two-columns) and the [partial-split test](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#a-split-with-a-single-undecided-label). The seven-column estimate forbids a gapless binary in a taxon-minimal essential obstruction with $E+e\le2$. For each coordinate $T$, write $g_T$ for its number of gaps and $r_T$ for its width.

## Excluding separators

Fix such a pair of coordinates with common gap $z$. Write $U,V$ for them and $R,S$ for the other two. Thus $z$ is active in every binary. There are five private coordinate gaps. The binary gaps have the six-gap orbit of four private pairs and two shared gaps, each shared by a disjoint pair of binary owners. In particular $X$ consists of those ten binary gap labels.

There are no binary separators. We check the changed counts in the proof for a supplier with two distinct private cells. Use $T,J$ for its two forcing coordinates (formerly $R,S$), and $p,q$ for its opposite witnesses in the target cell. These witnesses and the private pair $a,b$ and shared gap $u$ of the supplier are complete. Only $y$ among possible losses $a,u,p,q,y$ can be a coordinate gap. As before $y$ is active in $J$.

* If both forcing coordinates are omitted, the two remaining coordinates start with block excess $g_T+g_J-1$. Besides $b$, at least $g_T+g_J-2$ different labels need new singletons. To see this, if just one dropped coordinate has $z$ as a gap we lose at most this one incidence and $y$ from the count. If both have it, $z$ itself survives uncovered since $y\ne z$. Thus the restriction is all binary and the old state bound $E+e\le1$ and label bound $n\ge11$ apply.
* If just $J$ is omitted, the three remaining coordinates start with block excess $2+g_J$. At least $g_J-1$ private gaps of $J$ and $b$ need new singletons. Add one for $a$ if it survives or for the loss of the block $\{a,u\}$ if it does not. Thus $E\le1$. The state estimates are unchanged, since the other owner of $z$ is retained.

The same propagation and cycle argument finishes the exclusion of separators. Two labels in one cell with comparable sets of gap owners are now impossible, since a deletion could be reversed by copying one next to the other. This handles two private labels of the same binary and also a private and a shared label having an owner in common.

### Private labels of different owners

For this step apply the [two-owner argument](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#the-possible-mixed-cells-at-six-coordinate-gaps) through the two alternatives for the interval without an ordinary contact, the [exclusion of the single-coordinate alternative](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#the-single-coordinate-alternative-never-occurs) and the [adjacent](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#the-two-private-owners-cannot-have-adjacent-contacts) and [diagonal](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#the-diagonal-of-two-private-owners) markings. Here are the details of transfer.

* All binary gaps are complete. The two private owners have the same gap pattern as at six coordinate gaps, with at most one shared gap apiece. In the omission denying the passing assignment at one private member all ordinary columns keep the pair together. The same three intervals result. Every endpoint of an indirect contact in the missing interval must be a gap of one of the two binary owners, hence active in every coordinate. Two exceptional intervals still exhaust four endpoints. Thus the argument forcing one exceptional interval and the passing admission excluding two disjoint connecting pairs transfer. In particular we need **no width bound** on the two distinct witness coordinates here. The estimate $h+n\ge7$ for disjoint coordinate gaps in desk 23657 is not being invoked.
* In the adjacent and diagonal constructions the shared coordinate gap $z$ is active in both owners. It cannot be an endpoint just considered or lie in the missing interval. If an ordinary interval has just $z$ as contact, a coordinate that has a gap there still spends a state on it, as required in the five-state projection counts. When the two owners share a gap in the central interval, that label and both private endpoints are active in every ordinary column, so the two opposing quartet tests apply unchanged. The exceptional binary in either marking would need two shared gaps. Each binary has only one.

Thus no two private labels share a cell. The eight private labels require at least eight cells.

## Bounding the number of cells

Use the [forest bound on signatures](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#rank-consequence). On joining two groups we count only labels active in all their coordinates. We join one coordinate at a time here, so the projection argument below need only handle one shared gap.

For the rank bound, adjoining one coordinate $T$ to a group via an unsaturated pair $T,J$ still costs at least two in the incidence bound. Every component of their incidence graph with an edge or an isolated $T$ value has a preimage vertex on the $T$ side. An isolated $J$ value consists wholly of $T$ gaps and therefore has a member other than $z$, active in the entire old group. Taking a spanning forest of unsaturated pairs and adjoining coordinates singly in tree order gives

$$
M\le 13-3-d,
$$

where $d$ is the number of edges in that forest.

In fact $M\ne10$. If equality held in the general bound $M\le10$, the joins restricted throughout to $X$ would have to be tight in every order. Thus every coordinate uses all its blocks there, and every pair of coordinates has a tree of contacts on $X$. Extend the four coordinates in a joint display, assigning gaps to blocks and filling the tree so each block is connected. Each coordinate changes across exactly its block count minus one edges. Cutting all these change edges gives at most ten regions. Equality forces every region to contain one member of $X$. Each leaf region in the tree of regions therefore has a coordinate block meeting $X$ only in its single member. Indeed take any coordinate changing across its boundary.

Such a block needs another label. No private gap of another coordinate can occur there. The block is a leaf toward that coordinate by the tree of contacts on $X$ and acyclicity on the full label set, so this private gap would have a merger in six omissions. The only possible extra label is $z$. But two different leaf regions require different blocks both containing $z$. If they belong to different coordinates, the contact at $z$ is absent on $X$, impossible by saturation there. If they belong to the same coordinate the blocks are disjoint.

Consequently $M=8$ or $9$, with the unsaturated graph disconnected. At nine there is at most one unsaturated pair. At eight both shared labels have private companions in distinct cells, each companion supplied by the other pair of owners. At nine exactly one cell has two members, either the two shared labels or a private label and the other pair's shared label.

## Nine cells are impossible with a common coordinate gap

Work in that same profile. Call a pair regular here if it is a saturated double star with all its noncentral blocks and all its gaps, **except possibly the label $z$**, inside the opposite center. A saturated leaf still has no private gap of the opposite coordinate by the merger bound. Consequently any saturated double star is regular.

Here are the possibilities for a saturated pair other than $U,V$. The pair has no common gap. A vacant degree-two vertex is impossible by the full split replacement. Indeed the two other coordinates start with block excess $g_T+g_J-1$ for a replaced pair $T,J$, and at least that many private gaps of the pair need new singletons. There are at most six witnesses, one per contact, with at least one repeated contact since the total active overlap has at least twelve labels. Thus the preceding seven-column gapless estimate at eleven suffices. A degree-two vertex with just one opposite gap which is private is excluded by the [adjacent-cut argument](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#few-nonbinary-columns-at-sixteen-labels), discussed in the two additional facts there.

In particular two vertices of degree two on the same side are impossible. The opposite side has at most two gaps, at most one of them nonprivate. A nonregular saturated pair other than $U,V$ must therefore be a dirty four-block $U$, with gap $z$, against a clean ternary $R$ (or $S$). Its tree has the following form, where letters in the right column denote blocks of $U$.

$$
\begin{array}{c|c} R & \text{neighbors}\\ \hline p & a,b\\ q & a,c,d\\ r & a \end{array} \qquad z\in p.
$$

Indeed the side facing the ternary has a single center $a$, and the ternary needs degrees $3,2,1$. Both private gaps of $R$ are in $a$.

For this tree use [the partial-split test](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#a-split-with-a-single-undecided-label) at $p$, with $z$ the undecided label. There are only six contacts, at least four of which repeat, since all four leaves have no opposite gaps. The excess of the remaining coordinates is two and the two private gaps of $R$ survive uncovered. Competition on both sides must therefore come from $V$, since $U$ cannot span. In particular one block of $V$ spans the branches of $b$ and $a,c,d$, and the other two are in different branches. It follows that $U,V$ cannot be regular. Indeed $b$ touches two blocks of $V$, and the spanning block touches at least two of $U$, so these would have to be the centers, yet the second nonspanning block of $V$ misses $b$.

Two general observations will be useful.

1. For two regular partners of one coordinate the [center argument](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#rank-consequence) still holds. Remove $z$ in applying the containment argument. If they use different centers in that coordinate, their noncentral parts and gaps off $z$ are disjoint. Their mutual centers meet on a third block off $z$, and every noncentral block has at least one member off $z$. Thus they form a saturated double star even before restoring $z$, and acyclicity precludes any additional contact. In the graph of nonregular pairs, the old argument therefore gives a peripheral coordinate if there are at least two isolated vertices, or exactly one isolated vertex with a connected complementary triple.
2. At $M=9$ a peripheral coordinate $T$, regular with the same center $C$ toward all others, is impossible. Its leaves consist only of complete labels and possibly $z$, and away from $z$ each leaf lies in one cell. If $T$ is dirty this gives at least two repeated cells. If it is clean, use the [one-coordinate partition argument](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#one-coordinate-against-three). No binary can miss an entire leaf since $z$ is active, and no pair of complete labels in one cell can have a common binary owner. A binary splitting both $C$ and its complement would give a vacant degree-two vertex by exactly the same argument. In the full split replacement at least $2+g_T$ new singletons are needed, accounting for the entire block excess $7-r_T$ of the remaining coordinates. There are at most five contact witnesses. Thus the seven-column gapless estimate applies. For gluing take a private gap of $T$ as marker outside $C$, and a private gap of a clean partner in $C$. The other coordinates are constant on the exterior, ignoring gaps. In particular if $z$ is there, both dirty coordinates have it as a gap, and the other clean partner is constant there including $z$, by the actual double star with $T$.

Assume $M=9$, so at most one pair is unsaturated. We first rule out the exceptional tree in the table. If $R,V$ are not regular, they are the sole unsaturated pair. Unless $S,U$ also form the exceptional tree, $S$ is peripheral by the connected triple $R,U,V$. In the other case $S,V$ are regular and we can interchange $R,S$. Thus assume $R,V$ regular.

The center in $R$ toward $V$ is $p$, as $b$ is split by $V$. Write $L$ for the block of $V$ confined to $b$, $H$ for the spanning block and $N$ for the block in the other branch. The center in $V$ contains $q,r$, hence touches $a,c,d$. If that center is $H$, it touches $b$ as well, while $N\subseteq p\cap a$. This gives a saturated pair $U,V$ with two degree-two vertices $a,b$ each adjacent to a leaf. One of them lacks the sole private gap of $V$. At this vertex $z$ is the only undecided label. The four leaves give repeated contacts, since no private gap can be in a leaf. The two remaining coordinates have excess two, so the partial-split test applies. The only spanning block possible in a gap column of $z$ is this degree-two vertex itself, and on the leaf branch it has no competing block in its column, a contradiction.

The center in $V$ must therefore be $N$. Now $H$ is in $p$ and meets both $b,a$. The six contacts

$$
L:b,\qquad H:b,a,\qquad N:a,c,d
$$

saturate $U,V$. In particular $c,d$ are wholly in $N$, with no private gap of $V$, and wholly in $q$. Likewise $L$ is wholly in $b,p$. These three blocks are homogeneous on the three coordinates $U,V,R$.

* If $U,S$ are regular, at most one of $c,d,L$ can meet anything but the center of $S$, since they are in three different $U$ values off $z$. Hence there are at least two repeated cells.
* If $U,S$ have the exceptional tree, its distinguished leaf on the $U$ side in the role of $b$ must also be $b$. Indeed its branch must contain an entire block of $V$ and meet a spanning one. The contact table shows only $b$ can do this. So $L$ lies entirely in that distinguished leaf, and at least one of $c,d$ is another leaf of $U$ toward $S$. Each such leaf has a single $S$ value and no $S$ gap. This again gives two repeated cells.
* Otherwise $U,S$ are the sole unsaturated pair. Both $V,S$ and $R,S$ are regular. Unless $N$ is the center in $V$ toward $S$, both $c,d$ are complete homogeneous blocks. If $N$ is that center, $L$ is a complete homogeneous block. At least one of $q,r$ is noncentral toward $S$, giving a second such block, either $c\subset q$ or $r\subseteq a\cap N$.

This excludes the exceptional tree in every case.

It remains to consider a saturated nonregular $U,V$. Indeed, with no such pair the graph of nonregular pairs has at most one edge and hence a peripheral coordinate. To avoid the same conclusion its other edge has to be the unsaturated pair $R,S$. The two classes $\{U,V\},\{R,S\}$ have regular cross pairs and fixed centers off $z$, by the center argument.

In the incidence tree of $U,V$, their two centers toward the other class are adjacent. They meet, for example, on a private gap of $R$. Any leaf other than these centers is a complete homogeneous block. It is active in its dirty partner since no private gap can be in a leaf, and the two clean coordinates are constant and active on it. Distinct such leaves give distinct cells. Of two adjacent centers at most one can be a leaf. We therefore have precisely two leaves and one of them is a center. The tree is a path. The unequal sizes four and three are impossible here, since a path with seven vertices has both leaves on the four-block side and the three degree-two vertices on the other side have no opposite private gap. At either one next to a leaf, the partial-split test applies as follows. There are at most four sole contacts, and in fact at most three if one more contact repeats. Even without a third repeated contact the two remaining ternaries have block excess two, and the one private gap of the dirty ternary needs a new singleton. Thus $E\le1,\ E+e\le3$ at twelve or more labels. The all-binary and one-ternary bounds of [M §16](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#16-consequences-at-eight-and-nine-columns) and [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#transferring-the-split-and-incidence-bounds-to-sixteen-labels) give the same conclusion as the partial-split test. Competition against the leaf is impossible. Here and below the single undecided label is $z$.

In the six-vertex path write the successive vertices as

$$
U_1,V_2,U_3,V_4,U_5,V_6 ,
$$

where the first two are the centers. Since the two leaf contacts repeat, there are at most three sole contacts. Both the leaf neighbors must contain the private gap of the opposite coordinate. Otherwise the partial-split test at that neighbor again requires competition on a leaf branch. Hence at $U_3$ only $z$ is undecided. The same partial-split argument gives two allowed full splits there. In each of $R,S$ the center spans the split. In fact the contacts $U_3\cap V_2$ and $U_3\cap V_4$ are on opposite sides, both in this center. It follows that $z$ belongs to the center in each of $R,S$, since otherwise placing it on the opposite side to its block would give a second crossing in that column.

We can now use the [two-against-two gluing argument](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#two-coordinates-against-two), placing $z$ with the dirty coordinates. More explicitly, put the noncentral parts and gaps of $U,V$ on one side and those of $R,S$ on the other, distributing the all-central labels as before. Each opposite class is active and constant on the whole side. If a binary splits both, the same two forcing coordinates $T,J$ in a single class arise from its three distinct gap cells. In the case of the full split the counts for the common-coordinate-gap profile above apply, taking the two opposite witnesses from the other side. If $T,J$ are dirty those witnesses are off $z$, so only $y$ can be a gap of a dropped coordinate. If $T,J$ are clean both witnesses are likewise active in $T,J$. In both cases the other class covers their gaps as needed, together with the other binary owners.

In the case with the private gap $b$ in all centers, use the same replacement leaving just $b$ undecided. It suffices to count the **private** gaps of $T,J$ in the singleton argument. Each coordinate has at least one, including each dirty ternary. If both coordinates were dropped at least one such gap survives, since only $y$ could be lost among them. It cannot acquire a singleton in either opposite center containing $b$. If $T$ alone is dropped the argument there forces its sole private gap to be $y$, the sole active companion of $u$ in $J$. Dropping $J$ instead leaves no way to cover its private gap in $T$, since only the center and the pair $\{a,u\}$ can lose members there, and the center retains $b$. This proves no binary splits both sides. Each side has a private coordinate gap as marker. Gluing proves the contradiction.

Thus for two coordinates sharing a gap only the eight-cell orbit is left.

## Eight cells and the shared gap

Label the ten complete taxa by $0,\ldots,9$. Relabel the four binaries so

$$
G_i=\{2i,2i+1,8+\lfloor i/2\rfloor\},\qquad 0\le i<4.
$$

Each binary shared label has to occur with a private label from the other pair of owners. Thus we may take the two double cells to be $E=\{0,9\}$ and $F=\{4,8\}$. Name the remaining labels $10,\ldots,15$, with $15=z$. The five private coordinate gaps and $z$ are all active in every binary.

### Projection witnesses

Use the [necessary condition on the coordinate projections](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#a-necessary-condition-on-the-coordinate-projections) through the distinction between the single-coordinate and the two-coordinate witnesses. The principal binary gaps and all their intersections are exactly the same here. For clarity we record the test and the change to the count.

At either double cell write $x$ for the private member with owner $i$, and $y$ for the shared member with owners $j,k$. Side zero of $i$ contains $y$. In at least two retaining omissions the passing placement of $x$ on side zero is denied. In each, side one has a complete label. The principal path argument gives a coordinate $N$ whose root block at $x,y$ misses the conflict, and an intermediate column $H$. The principal left union $S$ meets at least three different intervals, and the roots of $H,N$ are contained in $G_i\cup G_l$ for the same $l\in\{j,k\}$. In the interval used by the intermediate column, the labels other than $x,y$ form a set $K$ of at least two members, contained in the union of two of $G_i,G_j,G_k$, and in no one gap set. Every retained coordinate has each of its nonroot blocks meeting $K$ wholly within $K$. In particular $H$ is a coordinate. Its chosen away block is covered by away blocks of $N$ there. All the labels in $K$ are complete.

If $H$ has two away blocks each confined to a union of two principal gap sets, this is the single-coordinate witness. It needs four blocks since otherwise its root and two away blocks leave six labels to be covered by at most two gaps. Otherwise the intermediate requirement was unstrengthened in the priority order of the cited argument. Its root meets the conflict and therefore contains a member outside the root of $N$, giving two distinct coordinates.

Write $h,n$ for their widths. The number of distinct $H,N$ contacts on complete labels outside $G_i\cup G_j\cup G_k$ is at most

$$
h+n-6+\mathbf{1}_{\{H,N\}=\{U,V\}}.
$$

Indeed both roots and an away block of each coordinate in $K$ are unavailable. Each other interval has an incidence forest on its own away blocks. There are at least two other intervals meeting $S$. Each costs at least one vertex in excess of edges unless it has no vertex at all, which requires every meeting with $S$ there to be a common gap of $H,N$. Only the interval containing $z$ can benefit, and only when these are $U,V$. There is at least one complete label outside the three principal gap sets. The test must therefore **allow a pair of ternary witnesses** when they share $z$.

### Binary cuts

The [binary side argument](https://github.com/mahdip72/left-to-solve-biology/blob/59da45e8dd86d7e8ea242a5fb3818f4b3b719a0a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-14.md#binary-sides-from-the-coordinates) applies with the following qualifications. The two private labels of a binary $t$ are in different cells. A block wholly in $G_t$ would have to be their pair, since the shared gap has an active companion. A coordinate distinguishing the two has no such block. None of its blocks can cross the cut, since then a noncrossing block would contain a private gap of $t$ and an active companion, forcing a merger in six omissions. Thus one may try the fifteen nontrivial unordered bipartitions of its five states, restricted to the active labels of $t$.

In any coordinate at most one block crosses. In the presence of a crossing no other block meeting the active labels can contain a private gap of $t$, by the same argument. When every block meets the active labels and one crosses, the incidence is saturated. For a clean coordinate every noncrossing block and every coordinate gap must then be on one side, as in desk 23657. Indeed a degree-two vertex on the binary side with exactly one opposite gap, private, is impossible by the [adjacent-cut argument](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#two-additional-facts-for-dge2). One with no opposite gap gives a full split. At most four sole contacts can be lost in the seven-column restriction and each had a gap in another column, so $E+e\le32-14-16=2$, impossible. For a ternary with gap $z$, noncrossing blocks on opposite sides would give two vertices of degree two. At least one has no gap or just the private gap, again impossible. In the cases where a binary leaf is forced, that leaf is forbidden to contain a **private** opposite gap. We put no such restriction on $z$, and we dispense with the one-side test for a four-block coordinate with gap $z$.

For $t=0,2$ every block meets the active labels since one private gap and the shared gap each have an active companion. Only the root at the corresponding double cell can cross, and if so it must contain the other private gap too. Two binaries have at most three contacts. At three, neither leaf can contain any private gap of the opposite binary, as in the cited proof.

## Finite test

The [replay code](#appendix-replay-programs) assigns the eight cells to one four-block coordinate and three ternaries. It uses masks for labels with the conventions above. In the code rows refer to coordinates. The following describes all pruning.

1. Generate projections in order of first appearance of blocks, allowing empty projected blocks. The shortfall from size two in each block must fit among the $6-(5-r)$ available labels of a coordinate of width $r$. This gives 2,794 and 1,094 projections respectively. Test pairwise contacts for forests. Record for each projection and pair the possible witness bits for $E,F$. For pairs, try both orders of $H,N$, requiring the common root bound, root difference, covering of the selected away block by the other coordinate's away blocks in a single gap union, and the exterior contact bound. Record both the ordinary and the relaxed versions. We can use the relaxed masks for preliminary tests.
2. Choose the four-block projection $Q$. Use all ternary projections having an incidence forest with it, including repeated choices of a projection. To cover the first double cell $E$ there are three possibilities. If $Q$ has the single witness bit, use the three ternary indices in decreasing order, ties allowed. Otherwise, if a ternary can supply the bit together with $Q$, put the largest such index first and the other two in decreasing order. Otherwise use the lexicographically largest decreasing pair of ternary indices providing the bit and then the remaining row. In that last case the loops need only compare the pair with those using the last row. This covers every unordered triple. Check the six pair forests and the witness bit for $F$ as well. These are relaxed witness bits at this stage.
3. Require eight distinct signatures. On the complete labels, joining any two disjoint groups gives at most the sum of their signature counts less one by the incidence forest bound. This gives the three pair-sum tests and the upper and lower bounds on triples. For each double cell, the function `possible` intersects the sets of admissible $K$ over retained coordinates, checking closure of all nonroot blocks and requiring a witness with the appropriate away blocks there. It suffices to pass with all coordinates retained or with two distinct choices of omitted coordinate. A denial omitting a binary retains all coordinates.
4. No further quotient by symmetry of the complete labels is used. The pattern of equalities on the 28 pairs of cells lets the search reject a pair of cells still identical in all four rows. All six choices of the pair carrying $z$ will be available, including when projections coincide.
5. For each of binaries 0 and 2 fix its active companion on side zero and try the 64 patterns for the six other active labels of $X$, requiring a nonempty side one there. Check the crossing conditions. In `permitted` try both assignments of $x$ and all four placements of the other two gaps. For each assignment there must be at least two choices of an omitted coordinate for which a placement gives at most one crossing per retained coordinate. Indeed the private merger bound for the opposite assignment gives two retaining omissions, and any omission retaining all coordinates suffices for all four weaker tests.
6. For each choice of the two owners of $z$, require both witness bits, allowing the relaxed contact bound only on that pair. A saturated pair remains saturated when more labels are introduced. By the tree classification in the nine-cell argument, whose degree and leaf tests were independent of $M=9$, a saturated pair must be a double star except possibly the common pair or a dirty four-block coordinate with a clean ternary. Allow arbitrary saturated trees in these exceptions. For every saturated double star require the private opposite gaps to be in the center.
7. In `Ycheck` add the five private coordinate gaps and the common gap. A private gap receives a triple of values in the other coordinates and the common gap a pair. Generate all possibilities by mixed-radix indices, processing gap types by number of choices. Require nondecreasing indices within a type, which just names the labels. Retain only possible sides at binaries 0 and 2 for each new label. A nonroot block with an active member already has a fixed side. The root containing the second private gap may cross subject to the preceding one-side test. Maintain pair forests, center constraints on private gaps, and enough remaining labels to reach size two per block. At completion the unsaturated pairs must have spanning forest size at most two by $8\le10-d$.
8. In `Bincheck` form the binary choices from the separating coordinates as above, requiring block sizes, agreement with the fixed patterns, absence of cell separators, the coordinate crossing tests and the binary pair tests. Finally, for each label $s$ require connectivity on the other fifteen labels using all the blocks of the eight columns avoiding $s$, by [M §1](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#1-the-graph-at-a-private-gap). No tuple passes for every $s$.

## Reproduction

Save the source below as `common4verify.cpp`. Compile with C++20 and assertions enabled. Optional integer arguments give a half-open interval of four-block indices between 0 and 2,794.

```sh
g++ -std=c++20 -O3 -march=native -Wall -Wextra -Wpedantic common4verify.cpp -o common4
./common4
```

The full GCC 13.3 run produced 72,733,636 tuples before the signature tests and 35,185 after both binary pattern sets were required nonempty. The pair column refers to the zero-based coordinate indices after choosing the four projections. The last column counts inputs with their choices of both binary patterns.

| Pair sharing the gap | Inputs | With patterns |
|---|---:|---:|
| 0,1 | 14,773 | 48,415 |
| 0,2 | 7,861 | 28,239 |
| 0,3 | 7,117 | 26,427 |
| 1,2 | 4,301 | 16,397 |
| 1,3 | 3,217 | 13,177 |
| 2,3 | 5,221 | 20,649 |

The 153,304 calls produced 29,208,381 recursion visits and 7,437,720 completions. There were 6,062,176 visits to connectivity and zero survivors. This excludes the final eight-cell orbit with a common coordinate gap and proves the result.

### Relaxed control

```sh
g++ -std=c++20 -O3 -march=native -DCONTROL common4verify.cpp -o relaxed
./relaxed
```

This switch removes the ban on other saturated tree shapes and the rank test on the unsaturated pairs. It retains pair acyclicity and the private-gap condition in double stars. The program reports 11,240 calls with a surviving assignment in this weaker test and exits with status 1, as expected for a positive count. Each call stops at the first survivor. This checks that the last test can return true. These assignments satisfy only the weakened necessary conditions, so this count has no implication for existence.

## Appendix. Replay programs

### common4verify.cpp

SHA-256 with LF line endings is `b5222523d0fd370ac96a7391953585bd45c5fcdfdeedeb33e9c2a54f05df03f1`.

```cpp
// Sixteen labels. Four nonbinaries. A gap shared by two of them.
// Compile with assertions on. Optional half-open limits on four-block index.
#include <bit>
#include <algorithm>
#include <cassert>
#include <cstdlib>
#include <cstdio>
#include <vector>
#include <utility>
#ifdef _WIN32
#define NOMINMAX
#include <windows.h>
#endif
using namespace std;
using I=unsigned;
using L=unsigned long long;
constexpr int X=1023,extraCount=6;
constexpr int G[4]={259&X,268&X,560,704};
constexpr int em[2]={1+512,16+256};
constexpr int sub(int a,int b){return (a&~b)==0;}
constexpr int pop(int a){return popcount((I)a);}
#ifdef CONTROL
constexpr bool control=true;
#else
constexpr bool control=false;
#endif
constexpr int widths[4]={4,3,3,3};
constexpr int jobExtent=2794;
constexpr int numCells=8;
int cells[8];
// For each projection b[], sim encodes equality of each cell pair.
// The two root labels e=0,1 refer to cells E and F. The masks
// allow, hit and two implement the path tests of the four-coordinate argument.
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
      if((a&&!(r.root[e]&a))||(t==3&&r.n==3))ok=false;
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
   while(p[x]!=x)x=p[x];
   while(p[y]!=y)y=p[y];
   if(x==y)return {};
   p[x]=y;++t.q;da[i]++;db[j]++;
 }
 if(t.q==n+m-1){
   t.reg=*max_element(da,da+n)==m&&*max_element(db,db+m)==n;
 }
 t.ok=true;return t;
}

int rootOpt[2][3]={{G[0]|G[2],G[0]|G[3],G[2]|G[3]}, {G[2]|G[0],G[2]|G[1],G[0]|G[1]}};
// A necessary pair of different coordinates H,N. The caller tries both orders.
int cert(const Row&h, const Row&n, bool common){
 if(h.n+n.n<7-int(common))return 0;
 int res=0;
 for(int e=0;e<2;++e)if(h.h[e]&&n.k[e]&& (h.root[e]&~n.root[e])){
   int r=h.root[e]|n.root[e];if(!sub(r,rootOpt[e][0])&&!sub(r,rootOpt[e][1]))continue;
   int ex=X&~(rootOpt[e][0]|rootOpt[e][1]);
   int cnt=0;
   for(int i=0;i<h.n;++i)for(int j=0;j<n.n;++j)cnt+=!!(ex&h.b[i]&n.b[j]);
   if(cnt>h.n+n.n-6+int(common))continue;
   for(auto g:rootOpt[e]){
      g&=~em[e];int p=0;
      for(int i=0;i<n.n;++i)if(pop(n.b[i])>=2&&sub(n.b[i],g))p|=n.b[i];
      for(int j=0;j<h.n;++j)if(pop(h.b[j])>=2&&sub(h.b[j],p))res|=1<<e;
   }
 }
 return res;
}
struct Pair {
 unsigned char ok, reg, q, cert, strict;
};
Pair relateX[5000][5000];
Row all[5000]; int nT,nA;
L tested=0, projections=0;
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

const int aa[6]={0,0,0,1,1,2},bb[6]={1,2,3,2,3,3};
L callsY=0,nodesY=0,leavesY=0,okY=0;
L events[6]{},fails[16]{};
L projCases[6]{},pieces[6]{};
int activePair; // which coordinate pair carries the common gap
bool dirty(int i){return aa[activePair]==i || bb[activePair]==i;}
bool admissible(int i,int j,int k,int l){
    const int id[4]={i,j,k,l};
    int any=(all[i].two[0]?1:0)|(all[i].two[1]?2:0);
    for(int m=0;m<6;++m){
        int u=aa[m],v=bb[m];auto a=relateX[id[u]][id[v]];
        any|=(m==activePair?a.cert:a.strict);
        if(a.q<widths[u]+widths[v]-1)continue;
        if(!control && !a.reg && m!=activePair && !(u==0&&dirty(0)))return false;
    }
    return any==3;
}

constexpr int Z=65535;
constexpr int sharedLabel=1<<15;
struct Graph { bool forest=false, full=false; int centers=0; };
Graph table[2][4096];
Graph graph(int k,int v){return table[aa[k]>0][v];}
void initrel(){
 for(int kind=0;kind<2;kind++){
   int n=4-kind;
   for(int mask=0;mask<(1<<(3*n));++mask){
      int less[7]={1,2,4,8,16,32,64};
      int a[4]{},b[3]{};
      bool ok=true;
      for(int s=mask;s;s&=s-1){
         int h=countr_zero((unsigned)s),i=h/3,j=h%3;
         if(less[i]==less[j+n]){ok=false;break;}
         int u=less[i]|less[j+n];
         for(int r=0;r<n+3;r++)if(u&(1<<r))less[r]=u;
         ++a[i];++b[j];
      }
      if(!ok)continue;
      Graph& g=table[kind][mask]; g.forest=true;g.full=pop(mask)==n+2;
      if(g.full)for(int i=0;i<n;i++)for(int j=0;j<3;j++){
         if(a[i]==3&&b[j]==n)g.centers=1<<(3*i+j);
      }
   }
 }
}
struct Vars {
 int r[6]{},hub[6]{},b[4][4]{};
};
bool legal(int k,int r,int hub){
 Graph g=graph(k,r);
 if(!g.forest)return false;
 if(!g.full)return true;
 if(g.centers)return bool(g.centers&hub);
 if(control||k==activePair)return true;
 if(!dirty(0)||aa[k]!=0)return false;
 // Relax the exceptional case to any saturated shape here.
 return true;
}
bool rankok(const Vars&v){
    int used[4]={1,2,4,8},cost=0;
    for(int k=0;k<6;++k){
       int a=aa[k],b=bb[k];
       Graph z=graph(k,v.r[k]);
       if(z.full&&z.centers)continue;
       if(!z.full&&used[a]!=used[b]){
          int c=used[a]|used[b];
          for(int i=0;i<4;i++)if(c&(1<<i))used[i]=c;
          ++cost;
       }
    }
    return cost<=2;
}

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
             if(dirty(j) && widths[j]==4)continue;
             if(side[0]&&side[1])return false;
             if(side[0]&&(rowgap[j]&~sharedLabel&p))return false;
             if(side[1]&&(rowgap[j]&~sharedLabel&~p))return false;
          }
       }
    }
    return true;
 }
 // For full owners, in a coordinate separating the two private labels, every
 // block of this row must be constant on the binary's active labels.
 bool choices(int t){
    int h=0;
    for(;h<4;h++){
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

struct Type{int v[4]{},r[6]{},hub[6]{};};
struct Ycheck{
    int p[2],length[5],order[6],holes[5],avail[4][5][2];
    int left[7][4]{};
    Type data[5][40];
    bool put(const Vars&v,int d,int first){
        ++nodesY;
        if(d==6){
            if(!control&&!rankok(v))return false;
            ++leavesY;
            if(!bc4.fit(v,p[0],p[1]))return false;
            if(okY<6) {
                for(int i=0;i<4;i++){
                    printf("row");
                    for(int j=0;j<widths[i];j++)printf(" %d",v.b[i][j]);
                    printf("\n");
                }
                printf("binary");
                for(int j=0;j<4;j++)printf(" %d",bc4.pnow[j]);
                printf("\n");
            }
            return true;
        }
        int t=order[d];
        int bit=labels[d];
        for(int f=first;f<length[t];++f){
            const auto& item=data[t][f];
            Vars w=v;
            bool good=true;
            for(int k=0;k<6;++k){
                w.r[k]|=item.r[k]; w.hub[k]&=item.hub[k];
                if(!legal(k,w.r[k],w.hub[k])){good=false;break;}
            }
            if(!good)continue;
            for(int i=0;i<4;++i)if(!(holes[t]>>i&1)){
                w.b[i][item.v[i]]|=bit;
                int def=0;
                for(int j=0;j<widths[i];j++)def+=max(0,2-pop(w.b[i][j]));
                if(def>left[d+1][i]){good=false;break;}
            }
            if(good&&put(w,d+1,(d+1<6&&order[d+1]==t)?f:0))return true;
        }
        return false;
    }
    int labels[6];
    bool calc(int a,int b,int c,int d,int ka,int kb){
        ++callsY;
        p[0]=pv[0][ka];p[1]=pv[1][kb];
        int names[4]={a,b,c,d};
        Vars base{};
        for(int i=0;i<4;i++){
            const auto &r=all[names[i]];
            for(int k=0;k<r.n;++k){
                int block=base.b[i][k]=r.b[k];
                for(int e=0;e<2;e++){
                    int act=block&~G[2*e],m=3;
                    if(act&p[e])m&=2;
                    if(act&~p[e])m&=1;
                    if(block==r.root[e]&&(block&(2<<(4*e)))){
                        int rest=X&~(block|G[2*e]);
                        if((!i && dirty(0))||!(rest&p[e])||!(rest&~p[e]))m=3;
                    }
                    if(!m)return false;
                    avail[i][k][e]=m;
                }
            }
        }
        for(int k=0;k<6;k++){
            int i=aa[k],j=bb[k];
            base.hub[k]=4095;
            for(int x=0;x<widths[i];++x)for(int y=0;y<widths[j];++y)
                if(base.b[i][x]&base.b[j][y])base.r[k]|=1<<(3*x+y);
            if(!legal(k,base.r[k],base.hub[k]))return false;
        }
        int at=0;
        for(int t=0;t<5;t++){
            holes[t]=t<4 ? 1<<t : (1<<aa[activePair])|(1<<bb[activePair]);
            int mult=t==4?1:5-widths[t]-int(dirty(t));
            if(!mult)continue;
            for(int j=0;j<mult;j++)order[at++]=t;
            int top=1;
            for(int i=0;i<4;i++)if(!(holes[t]>>i&1))top*=widths[i];
            assert(top<=40);
            length[t]=0;
            for(int code=0;code<top;code++){
                Type ty{};
                int n=code,pa=3,pb=3;
                for(int i=0;i<4;i++)if(!(holes[t]>>i&1)){
                    int h=ty.v[i]=n%widths[i];
                    n/=widths[i];
                    pa&=avail[i][h][0];pb&=avail[i][h][1];
                }
                if(!pa||!pb)continue;
                bool good=true;
                for(int k=0;k<6;k++){
                    int i=aa[k],j=bb[k];
                    ty.hub[k]=4095;
                    if(t==i)ty.hub[k]=0x249<<ty.v[j];
                    else if(t==j)ty.hub[k]=7<<(3*ty.v[i]);
                    else if(!(holes[t]&((1<<i)|(1<<j))))ty.r[k]=1<<(3*ty.v[i]+ty.v[j]);
                    if(!legal(k,base.r[k]|ty.r[k],ty.hub[k])){good=false;break;}
                }
                if(good)data[t][length[t]++]=ty;
            }
            if(!length[t])return false;
        }
        assert(at==6);
        sort(order,order+6,[&](int i,int j){return length[i]!=length[j]?length[i]<length[j]:i<j;});
        int idx=10;
        for(int h=0;h<6;h++)labels[h]=order[h]==4?sharedLabel:1<<idx++;
        assert(idx==15);
        for(int z=5;z>=0;--z)for(int i=0;i<4;++i)left[z][i]=left[z+1][i]+!(holes[order[z]]>>i&1);
        return put(base,0,0);
    }
};
Ycheck yy;

void run(){
 initrel();
 int count=0;
 for(int x:{513,272,2,4,8,32,64,128})cells[count++]=x;
 assert(count==numCells);
 for(int e=0;e<2;e++){
   int d=X&~(G[2*e]|em[e]),n=0;
   for(int s=d;;s=(s-1)&d){pv[e][n++]=s;if(!s)break;}
   assert(n==32||n==64);
 }
 gen(3);gen(widths[0]);
  assert(rows[3].size()==1094 && rows[4].size()==jobExtent);
 printf("Q range [%d,%d), %zu ternary and %zu high-arity projections\n",il,ih,rows[3].size(),rows[widths[0]].size());
 nA=0;
 for(auto&r:rows[3])all[nA++]=r;
  nT=nA;
 for(auto&r:rows[widths[0]])all[nA++]=r;

 L p[2][2][4]={};
 for(int i=0;i<nA;++i)for(int j=0;j<=min(i,nT-1);++j){
   auto&r=all[i];auto&s=all[j];auto t=relate(r,s);
    if(!t.ok)continue;
    unsigned char k=cert(r,s,true)|cert(s,r,true);
    unsigned char v=cert(r,s,false)|cert(s,r,false);
    p[i>=nT][j>=nT][k]++;
    relateX[i][j]=relateX[j][i]=Pair{1,(unsigned char)t.reg,(unsigned char)t.q,k,v};
 }
 for(int a=0;a<2;++a)for(int b=0;b<=a;++b)printf("pair=%d%d c0=%llu c1=%llu c2=%llu c3=%llu\n",a,b,p[a][b][0],p[a][b][1],p[a][b][2],p[a][b][3]);

 if(control)puts("RELAXED CONTROL: saturated shape and unsaturated rank tests disabled");
 vector<pair<int,int>> uv;
 for(int j=0;j<nT;++j)for(int k=0;k<=j;++k)if(relateX[j][k].cert&1)uv.emplace_back(j,k);
 for(int i=nT+il;i<nT+ih;i++){
   auto &a=all[i];
   vector<int> ts;
   for(int y=0;y<nT;++y)if(relateX[i][y].ok)ts.push_back(y);
   auto first=[&](int j,int k,int mode){
      auto &b=all[j];auto &ab=relateX[i][j];
      if(!relateX[j][k].ok)return;
      int e=ab.cert|relateX[i][k].cert|relateX[j][k].cert|a.two[0]|(2*a.two[1]);
      assert(e&1);
      auto test=[&](int l){
          auto &c=all[k],&d=all[l];
          auto &ac=relateX[i][k],&bc=relateX[j][k],&ad=relateX[i][l],&bd=relateX[j][l],&cd=relateX[k][l];
          if(!cd.ok||!bd.ok||(e|ad.cert|bd.cert|cd.cert)!=3)return;
          ++tested;

          if(a.sim&b.sim&c.sim&d.sim)return;
          if(ab.q+cd.q<=numCells||ac.q+bd.q<=numCells||ad.q+bc.q<=numCells)return;

          int m1=sig(a,b,c),m2=sig(a,b,d),m3=sig(a,c,d),m4=sig(b,c,d);
          if(m1<numCells-2||m2<numCells-2||m3<numCells+1-widths[1]||m4<numCells+1-widths[0])return;
          if(m1>min({ab.q+2,ac.q+widths[1]-1,bc.q+widths[0]-1})||m2>min({ab.q+2,ad.q+widths[1]-1,bd.q+widths[0]-1})||
             m3>min({cd.q+widths[0]-1,ac.q+2,ad.q+2})||m4>min({cd.q+widths[1]-1,bc.q+2,bd.q+2}))return;

          if(!possible(i,j,k,l,0))return;

          if(!possible(i,j,k,l,1))return;

          L ma=permitted(i,j,k,l,0);if(!ma)return;

          L mb=permitted(i,j,k,l,1);if(!mb)return;
          ++projections;
          for(activePair=0;activePair<6;++activePair){
             if(!admissible(i,j,k,l))continue;
             ++projCases[activePair];
             pieces[activePair]+=popcount(ma)*popcount(mb);
             for(L x=ma;x;x&=x-1)for(L y=mb;y;y&=y-1){
               int ka=countr_zero(x),kb=countr_zero(y);
               if(!yy.calc(i,j,k,l,ka,kb))continue;
               ++okY;
               if(okY<=6)printf("hit %d %d %d %d PA=%d PB=%d gap=%d\n",i,j,k,l,pv[0][ka],pv[1][kb],activePair);
             }
          }
      };
      for(int l:ts){
          if(mode<2&&l>k)break;
          if(mode==1&&l>j&&(relateX[i][l].cert&1))continue;
          if(mode==2&&((relateX[i][l].cert&1)||(l>k&&(relateX[j][l].cert&1))||(l>j&&(relateX[k][l].cert&1))))continue;
          test(l);
      }
   };
   // Prefer E witnessed by Q, then by Q with a ternary, then by two ternaries.
   // Place the largest possible witnessing index or sorted pair first.
   if(a.two[0]){
       for(int j:ts)for(int k:ts){if(k>j)break;first(j,k,0);}
   }else{
       for(int j:ts)if(relateX[i][j].cert&1)for(int k:ts){
           if(k>j&&(relateX[i][k].cert&1))continue;
           first(j,k,1);
       }
       for(auto [j,k]:uv)if(relateX[i][j].ok&&relateX[i][k].ok&&!((relateX[i][j].cert|relateX[i][k].cert)&1))
           first(j,k,2);
   }
 }
 printf("witness tuples %llu projections %llu\n",tested,projections);
  for(int m=0;m<6;m++)printf("pair %d inputs %llu binary %llu\n",m,projCases[m],pieces[m]);
 printf("first-disconnection ");for(auto x:fails)printf("%llu ",x);puts("");
 printf("binary ");for(auto x:events)printf("%llu ",x);puts("");
 printf("calls %llu nodes %llu leaves %llu wins %llu\n",callsY,nodesY,leavesY,okY);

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
