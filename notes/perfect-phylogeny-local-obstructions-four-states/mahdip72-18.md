# Five ternaries at sixteen taxa with one nonprivate singleton

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

Consider a finite family of characters with at most five states each. Suppose all subfamilies of at most seven characters display, yet the entire family does not. Minimize the number of characters, then the number of taxa, then the sum of the state counts. We work with eight characters on sixteen taxa in this minimum.

**Result.** Suppose five characters have three nonsingleton states and the other three have two. If exactly one of the ten singleton states of the five ternaries is shared with one or more binaries, then some two of the six labels active in every ternary have the same five ternary values. Here the other nine ternary singleton states are private.

Moreover, **exactly one binary** has the shared gap. We first exclude distinct signatures by testing pairs of cuts in a common seven-column display. The remaining arguments are by hand. For two binary owners the key step is to read the order of the away blocks from a display with one label deleted, then use that order in a different display problem. A repetition with just one binary owner is still open.

## Background

The notes [R](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md), [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md), [desk 23526](https://github.com/mahdip72/left-to-solve-biology/blob/7e315a23e72a1e66ae298dee6b4244083fe68645/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-8.md) and [desk 23535](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md) restrict the minimum to eight characters and thirteen through sixteen taxa. At sixteen taxa [desk 23627](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md), [desk 23629](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md), [desk 23649](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md) and [desk 23656](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md) leave four or five nonbinary characters, with at least one four-block or larger character in the case of four. These are candidate results for review.

In this series we use prior work by 0thomas, greenpendulum, mettavector and Alex-Bouchet, the rooted tests by ururk in [PR 358](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/358) and the method of private mergers by TanmayPatil-1 in [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478) §15. We do not use the seven-character arity claim or the five-state bound in that PR.

## Terminology and estimates

A display is a tree with the taxa as leaves on which each character has disjoint state hulls. Columns are characters, labels are taxa, a block is a nonsingleton state, and a gap is a singleton. A binary has two blocks and a ternary has three. Nonbinary columns are also called coordinates. A gap is private when its label is a gap in no other column. The owner of a private gap is its column. Each label has at least one gap, by [M §1](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#1-the-graph-at-a-private-gap). Here M denotes Part M of R. Each binary needs a shared gap by [M §13](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#13-gap-count). We write sets additively for disjoint unions. The restriction to a proper set of labels displays. An omission drops a column, a deletion drops a label. All single omissions display.

A taxon-minimal essential obstruction fails to display, but every omission and every deletion displays. Write E for the total number of blocks over two per column, and e for the total gap count over one per label. Thus E+e is the number of states across all columns less twice the number of columns and less the number of labels. We use the [private merger bound](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#a-five-omission-bound-for-private-gaps), [Part A of the seventeen-label note](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-framework), and the [weak test with a companion](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa). The term weak refers to a necessary assignment test on the separate blocks of a column before imposing the order for its away blocks.

## Reduction to two graphs

By [desk 23669](https://github.com/mahdip72/left-to-solve-biology/blob/d69f2a62dea4484c6dea5c985698310c93b0b0a4/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-15.md) every column uses five states. Each binary has three gaps and each ternary has two. Write $y$ for the shared ternary gap and $H$ for its ternary. The gap pairs of the five ternaries are disjoint. Call each ternary other than $H$ clean. Write $X$ for the six labels active in every ternary, and suppose their signatures are distinct. Thus on **all** five states per ternary there are sixteen distinct joint signatures. Each binary gap lies in $X\cup\{y\}$. Every label of $X$ is a gap of at least one binary.

We use [Part I of desk 23535](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#i-five-ternaries), [the seven-column mobility bound](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#result-for-seven-columns), the [two-link test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#two-active-binary-links), the [full-split estimate](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md#a-test-for-splits-specified-by-two-columns), the [one-undecided-label test](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#a-split-with-a-single-undecided-label) and [the rank argument of desk 23669](https://github.com/mahdip72/left-to-solve-biology/blob/d69f2a62dea4484c6dea5c985698310c93b0b0a4/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-15.md#one-extra-dimension-in-the-clean-five-ternary-case). The following checks identify where privacy matters in their use.

### The saturated pairs

The incidence graph of the two sets of blocks in a ternary pair is a forest by display. Each occupied intersection gives one edge. A saturated pair has five occupied intersections. A vertex of degree two cannot lack opposite gaps, as the [two-branch construction](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#application-to-a-connected-pair) then forces a full split. Only sole witnesses of the five occupied intersections need to be excepted in the single-deletion test. All are active in both columns. A vertex of degree two containing precisely one opposite gap which is private is ruled out by [adjacent gluing](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#two-additional-facts-for-dge2).

On either side, the degrees are therefore $3,1,1$. Indeed $2,2,1$ would put one opposite gap in each link of degree two, with at least one private. Thus the incidence tree is a double star. A leaf cannot contain an opposite private gap since that gap would have a forced merger in six joint omissions. If a leaf of a clean row contained $y$, it would force $y$ into the center of $H$. Both leaves of $H$ consist wholly of contacts with the clean center, so each such contact repeats. Thus there are at most three sole contact witnesses. [Clean mobility](https://github.com/mahdip72/left-to-solve-biology/blob/d69f2a62dea4484c6dea5c985698310c93b0b0a4/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-15.md#one-ternary-v-with-a-single-gap) forbids this force. Indeed removing a clean ternary and merging one gap gives the bound $E\le5-1-2=2$ in the seven-column restriction because both private gaps of the removed ternary need new singletons. This argument requires privacy in the forcing ternary and allows a shared forced gap.

For a saturated pair $T,U$, the complement of the center $C_T^U$ is its exterior $E_T^U$, including its gaps. We have proved that each exterior lies wholly in the opposite center. Two saturated partners using different centers in $T$ are themselves saturated with their centers toward $T$, since their exteriors are in disjoint blocks of $T$ and their centers meet in its third block.

### Connectivity

The graph on the five ternaries with edges for **unsaturated** pairs is connected. Apply the [peripheral component argument](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-peripheral-component) with root $H$. Suppose it is disconnected. Choose a component off $H$ minimizing the union $L$ of its exteriors toward $H$. Every outside row chooses in each member the same center as $H$ does. Otherwise an outside component choosing a different center lies with all its exteriors toward $H$ inside that one different block, contradicting minimality by the preceding center observation. Thus the outside rows are constant on $L$, and the component rows are constant on the complement.

If a binary splits both sides, the center of each component row crosses it. These rows are clean. In each, every leaf meeting a binary gap must consist wholly of gaps of this binary by clean mobility. These confined leaves are sets of two or three gaps from one triple and are nested. Indeed incomparable pairs would give four intersections using an outside label. A smallest confined leaf has its labels together in every ternary, since all other component rows have them in a confined leaf or the center. Its labels are complete since $y$ is outside $L$, a contradiction. So all leaves of the component are entirely active. The two-link test makes both leaves of each row take the same binary value, and the leaf rule puts its private gaps on the same side. Thus each exterior is monochromatic. Adjacent exteriors intersect, since otherwise their centers meeting outside $L$ would give saturation. This contradicts splitting $L$. Finally each column constant on a side allows gluing as in the cited proof. Take one private gap of the component and the private gap of $H$ as markers. This proves connectivity.

## Two possible triangles

We include the relevant steps of [the rank argument](https://github.com/mahdip72/left-to-solve-biology/blob/d69f2a62dea4484c6dea5c985698310c93b0b0a4/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-15.md#one-extra-dimension-in-the-clean-five-ternary-case) here to specify the hypotheses of this check. References to Part I mean [Part I](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#i-five-ternaries).

Consider the map adding the five spaces of real functions of one ternary state, all spaces taken modulo constants, to the space of functions on labels modulo constants. It is onto, also on any subset of rows if the target is functions on the resulting full signatures. Indeed take a joint display and extend each partition into connected regions. Cut every edge separating regions of any one row. Each side indicator depends on the state of that row. The components carry single signatures, with labels of the same signature together by connectedness. Prescribe values on these components, extending arbitrarily to empty ones. Rooting the contracted tree and taking edge differences gives the required sum. See [the dimension proof](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#equality-of-dimensions-on-the-full-label-set). For a pair, common functions are precisely functions of the connected component of the incidence graph. Adding the four gap states to the graph on blocks just appends leaves. The rank of the pair means the dimension of its relation space.

Here is the marker argument used below. Take a split into unions of states of two or more rows. Its support consists of all rows respecting it. When every outside row has a saturated partner in the support, that row's exterior lies on one side, so it is constant on the other side. **Each side has at least two ternary gap labels**, by [the cherry argument](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#markers-on-both-sides). A side of size one requires a common gap of two ternaries. If a side contains at most one gap, all outside rows are constant on that side. With just a gap and a complete label the owner's block on the latter would be too small. Otherwise a cherry of two complete labels in the restricted display, rooted at the gap if present, must agree in every supporting row, since its blocks there are still nonsingletons. This violates distinctness.

Thus each side has a private ternary gap since only $y$ is nonprivate, regardless of how many binaries share it. By [gluing](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-binary-must-cross-in-both-blocks), some binary has **both active blocks** meeting both sides. Indeed if all binaries had at most one spanning block, display each side with a private marker from the other side. In each row with a spanning block the marker from a side with no other block carries that value. The opposite marker can be set to that value harmlessly in the display of the constant side. The private markers are active in all binaries. Joining at the two marker attachments would display everything.

On the sixteen labels the dimension of the kernel of the sum of the full state spaces is $20-15=5$. An unsaturated pair has rank equal to the number of components of its full incidence graph minus one. As in Part I, use any spanning tree of the unsaturated graph. The full relation spaces on its edges are independent by stripping leaves. Thus every unsaturated pair has rank one or two and at most one pair has rank two. Here a saturated pair has rank zero.

### The graph when all pairs have rank at most one

Each rank-one pair carries its unique whole-state split. For every such split take as support the set of ternaries having that split as unions of states. These supports are cliques. Make a bipartite graph with vertices the five ternaries and all the different splits, joined by membership. It is connected. It is either a tree or has a single cycle.

Indeed take a spanning tree and at most two further edges of this bipartite graph. At each split vertex the scalar coefficients on incident edges with sum zero specify pair relations, by using opposite multiples of the split indicator on the incident ternaries. These choices give independent relations. Otherwise consider the subgraph of nonzero coefficients of a dependence. Every split vertex there has degree at least two and every ternary vertex degree at least three, since distinct split indicators are pairwise independent modulo constants. In a connected subgraph of cycle rank at most two, the sum of degrees less two at each vertex is at most two. Thus there can be at most two ternary vertices in such a component. But a pair has just one common split. This proves independence. With two extra edges the dimension would be six, impossible.

Write $c\in\{0,1\}$ for the cycle rank. The sum of the weights (support size less one) is therefore $4+c$. For a split with support C, if each outside ternary has a saturated partner in C, the arguments of Part I for private markers and gluing still apply. Thus some binary has both active blocks crossing that split. Indeed the exterior of an outside ternary, including both its gaps, lies wholly on one side. Only in a cycle of three ternaries could the saturated partner property fail. More precisely this needs a support of size two on that cycle and the remaining ternary of the cycle adjacent to both members on two different splits. Any further member of the support would require another cycle.

### A geometric restriction on simultaneous crossings

Take a full split S from a separating edge for some binary in a display with the five ternaries. Say S crosses a whole-state split if all four corners are occupied. Whenever S crosses the split of a rank-one pair T,U, both T and U have a block crossing S. Their crossing blocks $X_T,X_U$ are on **opposite** sides of the pair split. Otherwise on one side all states of both columns would be constant with respect to S, so that incidence component would split into two. Each column has at most one crossing block by the cut condition. In particular a support of size at least three with all pairs of rank one cannot have its split crossed by S.

Call a ternary involved if it belongs to a rank-one pair whose split S crosses. For two saturated involved ternaries T,V the crossing blocks are precisely their respective centers,

$$
X_T=C_T^V,\qquad X_V=C_V^T,\qquad X_T\cup X_V =\text{the full label set}.
$$

In fact use any crossed pair through T. The V exterior toward T lies in the T center toward V, wholly on one side of that pair split. The other side lies in the V center and meets both sides of S. This proves the second equality, and the first is symmetric. The union assertion follows from disjointness of exteriors.

Two crossed edges sharing an endpoint therefore require a triangle in the unsaturated graph. Otherwise the crossing block of their common endpoint would miss a union covering all labels. Also, no involved vertex V can be saturated to both ends T,U of a crossed edge. Its two gaps would lie in both $X_T,X_U$, which are disjoint.

Consequently, in the absence of a three-ternary cycle, two crossed edges would have to be disjoint and lie opposite each other on a four-ternary cycle. Indeed each end needs an adjacency to an end of the other pair. These adjacencies must form a matching since the crossed edges have support two. Name the edges $TU,VW$ with $TW,UV$ saturated. Then the two union equalities and two disjointness conditions give $X_T=X_V$ and $X_U=X_W$. A common whole block of a rank-one pair is impossible. The remaining four blocks form a connected incidence tree and cover the complement. This forces a full split with at most three witnesses, excluded by the full-split cost.

Thus when all pairs have rank at most one and the incidence graph of supports has no three-ternary cycle, every support needs a binary crossing and has size two. Each binary can provide only one. There are at least four supports, a contradiction.

### Three distinct pair splits on a triangle

All supports have size two since any larger one has the saturated partner property but cannot be crossed. Thus the graph consists of a triangle T,U,V and two further tree edges. Each further edge requires its own binary and no binary doing this can also cross a triangle edge. The preceding geometric restriction proves both assertions, since neither another triangle nor a four-cycle is available. Only one binary is left to cross any required triangle splits.

The three ternaries have exactly ten distinct signatures. Indeed their three pair relations are the whole kernel on those coordinates by stripping the other two tree edges from the five independent relations. Surjectivity on functions of the signatures gives $12-3+1=10$. There are six singleton labels, two per column, and four further signatures active in all three. Call these ten classes atoms. Only the four active atoms can have more than one label. Six labels in the four active atoms are complete X labels. The other four are gaps of the two outside ternaries.

Each outside ternary R is saturated with at least two of T,U,V. Its exterior toward them is the same since they are unsaturated with each other. Hence the exterior lies inside a single active contact of those two rows, and has at least six labels including both gaps of R. In particular it lies in a single region defined by the three triangle splits, since each split belongs to at least one of the two rows.

### One rank-two pair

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

If T and U have no common neighbor, all three component splits have the saturated partner property and the ordinary marker proof requires all three crossings. If they have two common neighbors the corresponding supports require crossings of distinct component splits. Thus exactly one common neighbor V remains, requiring the split of $D_1$, say.

Again the three ternaries $T,U,V$ have ten full signatures, since the two relations on $TU$ and one further rank-one relation give their whole kernel by stripping the remaining two edges. The two remaining rows are attached by ordinary tree edges, each requiring a different binary. As before each is saturated with at least two of the three triangle rows.

In either case we now need only the two ordinary tree edges outside the triangle. We do not test whether any further component split needs a crossing.

## Checking the two exterior edges

We use neither a marker at $y$ nor a confinement rule for $H$. Instead extend the triangle one row at a time, keeping one bit per distinct signature on **all** states of the rows so far. A gap is its own state. Once all five rows are present the bits are the individual labels.

## Two necessary tests for a binary

In a joint display of the ternaries and a binary, extend its separating edge to a full split $s$ by reading which side contains each gap. Every ternary has at most one block crossing $s$. Call a crossing active when the block still meets both sides on deleting the binary gaps.

1. Suppose a clean ternary has an active crossing $B$. Every other block meeting the binary gaps consists entirely of them, by [clean mobility](https://github.com/mahdip72/left-to-solve-biology/blob/d69f2a62dea4484c6dea5c985698310c93b0b0a4/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-15.md#one-ternary-v-with-a-single-gap). If neither other block is hidden this way then **the whole complement of $B$ is on one side of $s$**. Indeed both blocks are then fully active, so opposite sides would give the two active links excluded in [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#two-active-binary-links). The gaps of the ternary are private and disjoint from the binary gaps. Neither can lie on the opposite side, since the binary block on that side is a leaf of the connected incidence tree, touching only $B$. Such a gap could merge with $B$ in all six joint omissions. This proves the test called *clean_valid*.
2. When both active binary blocks cross a rank-one pair split, $s$ is constant on each joint full-state signature of that pair. Indeed $s$ divides both incidence components. In each component its connectedness requires some block to cross $s$. As each row allows at most one crossing, the two crossing blocks are on opposite sides of the pair split. A divided active intersection would put them on the same side. A signature with a gap contains only one label. Thus the eight signatures, four active contacts and four gap labels, suffice to try all completed cuts up to complementation.

## Enumerating the initial triangle

Write $T,U,V$ for the triangle. Either all three pairs have rank one and different splits, or $T,U$ have rank two and the other pairs have the same rank-one split, isolating one component of $T,U$. Use the ten-signature count just proved. Bits zero through three are the classes active in all three rows. The next six are the two singleton gaps of each row in turn. For each row take all unlabelled partitions of its eight active bits into three blocks. A block consisting solely of one gap label of another row is forbidden. For each pair require the incidence forest with four edges at rank one or three at rank two. The union of the blocks in a component is its full set of labels, since every label is active in at least one row of the pair. Keep the required split pattern and four distinct active signatures.

The following filter applies at each stage, also when introducing new rows. For a rank-one pair consider two meeting blocks $A,B$ whose complementary four blocks have three contacts with one another. Those four blocks are connected since the contact graph is a forest. If $A=B$, the two disjoint hulls on this block and on its complement force a full split, except possibly on deleting a sole witness of one of those three contacts. They are all active in both rows. The [full-split estimate](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md#a-test-for-splits-specified-by-two-columns) rules this out.

Suppose $B$ is larger by just one bit $d$. That bit must be a gap of the row of $A$, since otherwise it makes a fifth contact. Thus it represents one actual label, and none of these conclusions can change on refining signatures. The hull of $A$ lies inside that of $B$. It avoids the connected union from the complementary blocks, covering all labels outside $B$. This forces the partial split with $d$ undecided in every omission keeping the pair, and on every deletion apart from at most three sole witnesses as above.

Apply the [one-undecided-label test](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#a-split-with-a-single-undecided-label). Here $b=3$ and $\lambda\ge1$ since at least one private gap of the pair remains other than $d$. Thus both sides need competition. The ternary gap owner has no spanning block. The other row is active at $d$, and the remaining ternaries have disjoint gap sets. Only binaries with gap $d$ can compete, each on just one side. In particular $d=y$. Keep all such forced bits and reject if more than one is required. We can safely ignore the stronger requirement that at least two binaries own this gap.

Take first-row representatives under permutations of the four active bits and independent permutations within the three gap pairs, then second-row representatives under the first stabilizer. The last stabilizer can also act on $V$. A row's shape records the sorted pairs of counts of active bits and gap bits per block. Order the rows by shape, ordering only $T,U$ when they have rank two. This loses no possible assignment of $y$, since the choice of this label comes later.

## The two extensions

Name the next row $R$, attached by a rank-one edge to a triangle vertex $i$. The last row $S$ is attached either to another triangle vertex, possibly the same $i$, or to $R$. For two direct attachments name them by nondecreasing parent index. Both choices of the position of $H$ outside the triangle are still available.

**The successive numbers of full signatures are 10, 13, 16.** Indeed, adjoining a row to the previous full signatures costs at least two from the sum of the previous count and five. The incidence graph on these signatures and the five new states is a forest by joint display, since intersections of connected state regions are disjoint connected regions for different signatures. It is disconnected by projection to the unsaturated parent pair. Every component of that pair has a preimage since all states, including singleton gaps, are used here. Thus the increase is at most three. Both increases must be exactly three because the final sixteen labels all have different signatures.

The new row is saturated with two or three members of the initial triangle. Its center toward those partners is the same by the center argument above. Take every intersection $W$ of one block per such partner. The two new leaves and both new gaps must be inside $W$, so give the center value to everything outside. An old singleton gap inside $W$ receives just one block value. At each of the $k$ old active classes inside $W$ take a subset of the three block values, possibly empty. These subsets have exactly $k+1$ entries altogether, since the two new singleton gaps account for the other two new signatures. Place those two gaps in any two of the $k$ classes with repetition. Require a nonempty assignment in each class. This enumerates the exact refinements, with one bit per resulting value within each old class. The two gaps can be ordered by their class. The two leaves can be ordered by first occurrence when that occurrence breaks the tie. Again $y$ is chosen only after this ordering.

Check the parent pair at rank one and every other pair with the new row for a double star with opposite gaps in the centers. Equivalently, the two centers intersect and their union is the full label set. No block consisting of a lone permanent singleton is allowed, and at the final step every block needs at least two bits. At that step $W$ had at least three old signatures since the two leaves and gaps require six labels. Each chosen partner center had at least four, as it also needs a central contact. In fact every old block in a saturated partner of $S$ had at least two signatures. A leaf cannot grow at all, being constant in $S$, and a center can grow by at most three but needs at least seven labels. A singleton block of the parent must be in $W$ to grow.

## Fitting both cuts in a single tree

Choose $y$ among all ten ternary gaps, subject only to the nested-block filter. For each of the two tree edges enumerate completed binary cuts using the eight signatures of its parent pair. Take each triple of binary gaps among $X\cup\{y\}$. Require four occupied corners against the edge split after removing the triple, at most one block crossing the completed cut in each ternary, and the first binary test in each clean row. These checks may leave many options. They impose no test in the nonclean row beyond the cut condition.

The two edges require distinct binaries. Both binaries together with the five ternaries form a proper subfamily, so take a display of **these seven columns**. In that display there are separating edges for the two binaries. The full cuts $s,t$ of those edges must appear in the two lists for this same choice of $y$. But two edges of one tree cannot have all four intersections occupied, even with the gaps included. Thus some pair of options in these lists must pass this last test. We need no consistency check on the remaining binary, nor any coverage condition on the two chosen gap triples.

## Replay

Save the Python source from the appendix as `oney_geometry.py` and run `python3 -I -B oney_geometry.py`. The reference run used Python 3.12.3 and the standard library. To replay just one column of this table, append `--rank one` or `--rank two`. The optional half-open `--start` and `--stop` bounds refer to the ordered triangle stream.

| Stage | Three rank-one pairs | One rank-two pair |
|---|---:|---:|
| Initial pairs | 2,353 | 435 |
| Triangles | 25,245 | 3,303 |
| Ordered representatives | 2,249 | 620 |
| Four-row extensions | 19,547 | 9,611 |
| Five rows, direct attachments | 0 | 0 |
| Five rows, chain | 28,720 | 9,318 |
| Choices of diagram and shared gap | 124,408 | 56,856 |
| First edge has an option | 390 | 390 |
| Both edges separately have options | 130 | 130 |
| A compatible pair of options | 0 | 0 |
| Surviving diagrams | 0 | 0 |

These counts can include isomorphic copies. The last cut test excludes every remaining diagram in both cases. Hence **two complete labels have equal signatures**.

## The gap cannot be shared with all three binaries

Here we allow repetitions. Suppose $y$ is a singleton of all three binaries. They have six other gaps between them, so the six complete labels are private, two for each binary. All nine remaining labels other than $y$ have no binary gap.

A cell of equal complete signature containing a private gap of $i$ lies entirely in the gaps of $i$. To spell out the transfer, apply the [mixed-cell path argument](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#mixed-cells) as in [desk 23669](https://github.com/mahdip72/left-to-solve-biology/blob/d69f2a62dea4484c6dea5c985698310c93b0b0a4/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-15.md#one-ternary-v-with-a-single-gap). If a private gap has a companion active in its owner's binary, there are only two principal binaries, the two private owners. Their gap union has size five since both have gap $y$. For the intermediate ternary on the short interval, the away block there has size at most four while the other away block has size at least $16-2-5-4=5$. Thus no tie in ordering is needed. The path proof uses the number of blocks of each nonbinary column, with no bound of three on the number of columns. It forces either a common ternary gap, or an interval block equal to the gap pair of a ternary with two different binary end contacts. Both alternatives are impossible. The ternary gap pairs are disjoint and only $y$ could be a ternary gap among the binary gaps.

The repetition just proved is therefore a private pair $p,q$ of some binary $i$. Some other binary $j$ separates the pair, since otherwise we could restore $p$ beside $q$ in a deletion display. Write $u,v$ for the two private gaps of $j$. They cannot have equal signatures, by [the paired-owner lemma](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair) with [weak passage](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa).

In each ternary call the block containing $p,q$ the target. It crosses the binary $j$. Any other block containing $u$ or $v$ lies wholly in $\{u,v,y\}$ by the private merger bound. Otherwise its active contact would force that private gap to one fixed side in all six joint omissions. Hence in a ternary distinguishing $u,v$, after naming, the off-target block is $\{u,y\}$ and $v$ is in the target. This row is clean since $y$ is a gap of $H$.

In every clean ternary $u$ and $y$ agree. Indeed if separated, at least one is off target, and by clean mobility each off-target block meeting those three gaps lies entirely among them. Thus either $\{u,v\}$ or $\{y,v\}$ is such a block and the remaining label is in the target. Comparing with the preceding row gives all four intersections on $u,v,y,p$, impossible. Finally $y$ is a singleton in $H$ and every binary. Restoring $y$ beside $u$ in a deletion display therefore satisfies every column. This is the contradiction.

## The gap in exactly two binaries

We give additional structure in this case. Up to renaming, the binary gap sets are

$$
G_i=\{a,y,z\},\qquad G_j=\{b,c,y\},\qquad G_k=\{d,e,z\}.
$$

Indeed the six complete labels use seven incidences, so just one, $z$, is shared. The binary missing $y$ needs a shared gap, so it has $z$. Let $B=\{b,c\}$, $D=\{d,e\}$ and write $h$ for the private gap of $H$.

Again a cell containing a private member lies within its owner's gaps. This time use the [mixed-cell argument](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#mixed-cells) with the tie check of [desk 23669](https://github.com/mahdip72/left-to-solve-biology/blob/d69f2a62dea4484c6dea5c985698310c93b0b0a4/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-15.md#one-ternary-v-with-a-single-gap). There are nine labels without binary gaps. If the two away blocks have size four, the root fills a union of six binary gaps and the short interval uses only binary gaps. The other away block must contain a label without a binary gap and so is ordered second. As before the gap sets of two ternaries cannot meet and the two different end contacts cannot both be ternary gaps.

In particular every repeated cell must contain a private member. The pairs within it with comparable gap-owner sets require separators by copying the more gapped label beside the other. Two different cells cannot both be separated by one binary, since two blocks of a distinguishing ternary would cross its cut. At most one of $B,D$ can be a private pair by [the paired-owner bound](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair).

### The label z has no companion

Suppose $x,z$ agree throughout the ternaries. Then $x$ is $a,d$ or $e$ by the cell property. Only $j$ can separate $x,z$, so it does. If $b,c$ differ, the argument with two private gaps in the preceding section gives a clean ternary with block $\{b,y\}$ and $c$ in the target on $x,z$, after naming. It also gives agreement of $b,y$ in all clean ternaries. Thus $k$ separates $b,y$, since otherwise $y$ can be copied beside $b$. This contradicts clean mobility for the displayed row. Outside its crossing block the target has the $k$ gap $z$ and the $k$-active label $c$.

So $B$ is a private pair. Its separator cannot be the private owner of $x$, by [reciprocal separation](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#reciprocal-separation) with $x$ private and $z$ the shared companion. Here $j$ owns the private pair and separates $x,z$. Thus the other binary with gap $z$, say $l$, separates $B$. Every clean ternary groups $B,x,z$, since otherwise the block on $x,z$ would have a gap of $l$ and an active label outside the crossing block. Then $H$ must distinguish the two cells.

Remove $H$ and merge $z$ in $l$ into the block of $x$, using [the seven-column mobility argument](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#result-for-seven-columns). In all six omissions retaining the two columns the block on $B$ crosses $l$, so the merger is forced. A minimal incompatible restriction of the modified family has all seven columns and can lose only $b,c,x$. The private gap $h$ needs a new singleton. A binary cannot lose a block by essentiality, and in any clean ternary the block containing any possible lost label still has $z$. No singleton at $h$ can arise. This proves the assertion.

### The sole separator

Now the only repetition is one of $B,D$, and one must occur by the computation. If it is $D$, then $j$ cannot separate it. Indeed the argument with $\{b,y\}$ just given works with target $D$, since it also contains a $k$ gap. So $i$ separates $D$.

Suppose instead that the repetition is $B$ and that $k$ separates it. Since $d,e$ have different signatures, some ternary $T$ has the off-target block $\{d,z\}$ with $e$ in the target, after naming. This uses private confinement and allows $T=H$. The labels $d,z$ differ elsewhere. In a distinguishing row the off-target block of $d$, if present, could only be $\{d,e\}$, with $z$ in the target or in a block with an active contact. The former gives four intersections with $T$ on $b,d,e,z$. The same test prohibits a confined pair $\{e,z\}$ with $d$ in the target. Hence $z$ is off target in a block with a $k$-active contact $t$. By clean mobility the row is $H$.

In the five omissions retaining $k,T,H$, the two off-target blocks through $z$ avoid the cut of $k$, forcing $d$ to the side of $t$. Thus there is no second ternary with off-target block $\{d,z\}$, since this would also force that merger in the omission of $T$, exceeding five. In particular every other ternary keeps $d,e$ together. Indeed a distinguishing row must have either that pair with $z$ or the prohibited $\{e,z\}$.

Delete $T$ and perform the merger of $d$ in $k$. Neither omission of $T$ nor omission of $H$ could admit this merger by the five-omission cap. Any minimal incompatible column subfamily of the modified table can drop at most $H$ in addition, since every other omission displays. In a taxon-minimal restriction only $b,c,z,t$ can be lost, by persistence of the two off-target contacts. In particular $d,e$ survive. The singleton cover applies on at least twelve labels and six or seven columns by [the component argument](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#ii-setup-for-eighteen-taxa), which needs displays of all subfamilies of at most five columns. Yet $d$ has lost its gap, no binary can lose a block, and every retained ternary keeps $d$ with $e$. This contradiction proves that in either case **only $i$ separates the private pair**.

### The pair required in a clean row

Let $F=\{p,q\}$ be this private pair, either $B$ or $D$, and use the block on $F$ as root in each ternary. Write $W=F+\{a,y,z\}$. The root crosses $i$. In the clean rows any off-root block meeting $G_i$ lies wholly in $G_i$. There is at most one such block per row. These blocks are nested over all rows since two different pairs give four intersections with the root, using $p$. In $H$, either $a,z$ are both in the root, or $\{a,z\}$ is an off-root block, or $a$ is in the root and $z$ is in another block with an $i$-active label. This follows from confinement at the private gap $a$.

**Some clean row separates $a$ from $z$.** Suppose otherwise. Since $z$ has no companion, they differ in $H$. Its block of $z$ has an $i$-active contact $t$. Since $a$ cannot agree throughout with $F$, some clean $T$ has the off-root pair $\{a,z\}$ or triple $\{a,y,z\}$. These rows force $a$ in $i$ to the side of $t$. As in the preceding two-row argument, no second clean row has such a block and hence all other clean rows group $W$. Delete $T$ and make the merger of $a$. There are six or seven essential columns with possible losses $p,q,z,t$. Only $H$ can give the required new singleton at $a$, since $y$ survives. Thus $H$ is retained and its root is **exactly** $F+a$.

The contacts of $T,H$ at $a,z,p$ already include a degree-two vertex. By the double-star result there is room for at most one further contact. The third $T$ block has at least one contact since only $h$ among the $H$ gaps can be there. Consequently the root of $T$ lies inside $F+y+h$. Its third block has at least eight labels.

If $T$ has the off-root triple, $a,y$ agree in every clean row. Thus $k$ must separate them or $y$ could be copied beside $a$. This is impossible for $F=B$, since the third $T$ block would have to contain both private gaps $d,e$ of $k$, but cannot be confined to $G_k$. For $F=D$ the crossing triple in $k$ forces the root to be just $D$ by private confinement. In particular $h$ then lies in the large third block. If $T$ has the off-root pair instead, its root contains $y$.

Now drop $H$ and merge $z$ in $i$ to the side of $t$. By mobility the possible losses are $p,q$ and at most $t$ as a sole active contact, and $h$ must gain a singleton. This cannot happen in $T$, by the positions of $h,y$ just proved. In any other clean row the root contains $W$, so $h$ must occur in a block $\{h,t\}$ in some such $U$. Thus the $H$ block through $z$ is exactly $\{z,t\}$, and $h,t$ have the same value in $i$.

The two large third blocks of $T,H$ overlap on $i$-active labels and thus have the same $i$ value. Its opposite needs a member beyond $F$, so by the $H$ table $h,t$ have that opposite value. Hence $h$ belongs to the $T$ root. Only the off-root pair $\{a,z\}$ case remains. On $p,a,z,h,t$, the $U$ block $\{h,t\}$ avoids the whole hull of $p,a,z$ and thus gives a cherry on this restriction. But $T$ requires $ph\mid az$ and $H$ requires $pa\mid zt$, incompatible on identifying the cherry. This proves the claim.

Consequently some clean row has off-root pair $\{a,y\}$ or $\{y,z\}$. In the first case $a,y$ agree in every clean row by nesting, so $k$ must separate them. The root of the displayed row contains $z$, hence lies in $G_k$ by clean mobility. This requires $F=D$.

### Excluding the pair a,y

Assume then that $F=D$ and that clean $T$ has blocks $\{a,y\},D+z,L$ with $L$ the large third block. In any other clean row with $a,y$ off root that block is the pair or the triple. Its crossing in $k$ again puts the entire root inside $D+z$. Its large third block and $L$ agree in $k$ by overlap and cover all $k$-active labels besides $a,y$, since the gap pairs are disjoint. This leaves a singleton opposite, impossible. Thus every other clean ternary groups $W$.

First exclude $H$ having $a$ in the root and $z$ outside. As before drop $H$ and merge $z$ in $i$. Its private gap $h$ must gain a singleton. Since $h$ lies in $L$ and the other clean roots contain $W$, the $H$ block on $z$ is $\{z,t\}$ and a clean row has $\{h,t\}$, giving these labels the same $i$ value. Compare $T,H$ at $p,z,a$. These three contacts include a degree-two vertex and permit just one more contact. The third $H$ block must meet $L$, since otherwise it is exactly the gap pair of $T$, leaving two contacts of $L$ with the $H$ root and the block of $z$. Thus $t$ is a $T$ gap, of the $i$ value of $L$ via $h$. The other $T$ gap is needed in the root of $H$ to provide a second label on the opposite side of $i$. Hence the third $H$ block is exactly $L-h$. This is the nested-block exclusion already proved, with three complementary contacts at $p,z,a$ and the private gap $h$ undecided.

In the remaining cases $j$ agrees on all its active members of $W$. Indeed the block $D+z$ of $T$ cannot cross $j$, since $\{a,y\}$ contains both a gap of $j$ and an active label. If $a$ has the other value, every other clean row has its $W$ block crossing $j$. Then $b,c$ agree in each, since any off-root block through either of these private gaps must contain the other, with $y$ already in the root. They also agree in $T$, being in $L$. In $H$, either its root contains $D,a,z$ or its block $\{a,z\}$ crosses $j$. Again $b,c$ cannot differ, as $y$ is absent. This would be a second private pair.

On labels outside $W$, columns $i,k$ are active and agree up to orientation. Indeed both sides occur there in each. Each column splits two labels in $W$ and has precisely those two active there. Three common corners are impossible by the private-pair test. To recall the test, the missing corner could be filled by assigning the appropriate member of $D$ in $k$, since $i$ separates them. For its passing assignment use a passing admission retaining $i$. For the other use the deletion of its companion. Neither loses an original common contact. This contradicts display.

Use a display omitting $T$, with the cut of $i$. Relocate $W$ along subdivisions of this edge. Starting from one end put the two members of $D$ in $i$ order, then $z$, then $a,y$ in $k$ order, with the two orders oriented by the common outside labels. This displays both binaries. The two small blocks of $T$ have disjoint paths, while $L$ is wholly on one side of the old cut. The other clean ternaries and $j$ already had the relevant block using that cut through $D$. If $H$ groups $D,a,z$, the same holds for it.

If $H$ has the pair $\{a,z\}$, start from the end having the exterior labels of its root. To see that one end suffices, the contacts of $T,H$ at $p,z,a$ again leave at most one more. If the third $H$ block misses $L$, it equals the $T$ gaps and the exterior root contacts are in $L$. If it meets $L$, it contains $L-h$. At least one $T$ gap must be in the root to supply the opposite $i$ side beyond $D$. If both are there the third block is exactly $L-h$, again impossible by the nested-block exclusion at $h$. Hence the root has just one exterior label. With the indicated order the root reaches the new $D$ from that side before the path on $z,a$, and the third block avoids the cut since the old root crossed it. Thus all columns display, a contradiction.

We conclude that with two binary owners of $y$ the only repetition is a private pair $F$ separated only by $i$, and **some clean row has $\{y,z\}$ as an entire block with $a$ in the root on $F$**. In particular $y,z$ agree in every clean row.

### The two assignments at a private pair

We finish both choices of $F$ together. Denote its owner by $R$, the remaining binary besides $R,i$ by $U$. Put

$$
G=G_i=\{a,r,s\},\quad \{r,s\}=\{y,z\},\quad G_R=F+r,\quad
 G_U=\{u,v,s\},\quad C=\text{all labels outside } F+G.
$$

Thus $|C|=11$. The two private gaps $u,v$ of $U$ belong to $C$. We continue to call the block on $F$ the root, now also in $U$. Choose a clean row $P$ with the block $\{y,z\}$. In $P$, its root contains $a$ and cannot cross $U$, since the other block $\{r,s\}$ contains a gap and an active label of $U$. Consequently $U$ puts $a$ with $F$.

Make a graph with a clique on each nonroot block of the five ternaries and $U$, omitting $i,R$ from this construction. Its graph on $G$ is connected. Indeed $P$ joins $y,z$, and $a$ must differ from $F$ somewhere. Private confinement puts a second member of $G$ with $a$ there. In a clean row a nonroot block meeting $G$ is precisely the pair $y,z$ or the triple $G$, since $y,z$ agree throughout the clean rows. A clique meeting both $G$ and $C$ can therefore come only from the nonroot block of $U$ on $r$, or the nonroot block of $H$ on $z$ when $a$ belongs to the root. In either case the root contains $a$.

Both signs of the cut of $i$ occur on $C$, since only $p,q$ are active in $i$ among $F+G$, on opposite sides. In a display omitting $R$ each graph clique misses the path from $p$ to $q$. Thus each component meets at most one sign in $C$, using a separating edge of $i$ on that path. In particular one can partition $C=S+O$ by its signs so that **no clique joins $O$ to $S+G$**. Choose $S$ to be the sign reached from $G$ if there is one.

We recall the assignment test from [Part A](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#rooted-tests) and [weak passage](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa). Root at $p$, assign $p$ to one of the two blocks of $R$, and for each away block use a left set consisting of that block. Its weak right set is the root block minus $p$. A conflict has connected intersecting left sets whose union meets every required right set. For the full test, in each ternary order its two away blocks and add the earlier block to the right set of the later one. A display exists exactly when some choice of orders has no conflict. The orders can be read from a display by increasing depth of the highest vertex in the away hulls. Hulls in disjoint branches can use either order.

For each choice of the root label in $F$, exactly one assignment to $R$ fails weakly. Call its block $A$, and the weakly passing block $B'$. Both deletion of the companion and omission of $i$ force the assignment to $A$. In fact for the passing assignment each full conflict misses an entire ternary root in its left union, since some strengthening is needed. It therefore misses the companion and cannot use $i$. In a display omitting $i$, one edge of $R$ assigns both members of $F$ to sides, so the forced block $A$ is the same for the two choices of root.

### One sign has only one exterior label

The weak conflict on assigning $p$ to $A$ uses both $R$ and $i$, since dropping $R$ permits a display and dropping $i$ permits one with that assignment. The left set from $i$ contains $q$ and one sign of $C$, and its right contact must be in the other sign of $C$. Thus the left union connects the two signs. The clique on $B'$, the $R$ left set, must provide a connection between $O$ and $S+G$, since neither the graph cliques nor the $i$ left set can do so. In particular $B'$ meets $O$.

On $C$ the two binary cuts $i,R$ have at most two occupied intersections, by the private-pair test just used, with $R$ in place of $k$. Hence either $B'$ contains all of $C$, or $B'\cap C=O$ and $A\cap C=S$.

If $C\subseteq B'$, then $A=\{a,s\}$. Some graph clique must join $G$ to $C$, since the weak conflict for $A$ needs a right contact in $A$. This gives a weak conflict for assigning $p$ to $B'$. Use the left sets $A$, the pair $\{r,s\}$ of $P$, and this joining clique. They connect, and $A$ meets the two other right sets at $a$, while the joining clique meets $B'$ on $C$. This is impossible.

Thus $A$ contains $S$ and $B'$ contains $O$. There is a path of graph cliques from $B'\cap G$ to $S$ entirely within $S+G$, by the connection in the weak conflict. If $O$ has at least two members, delete just one of them. Root at the $F$ member on the $O$ side of $i$, naming it $p$. Assigning $p$ to $A$ still fails weakly. Use the left sets $B'$ restricted to surviving labels, $q+S$, and the cliques of this path. Their right contacts are supplied by $S$, the surviving part of $O$, and $q$ for every path clique.

Hence the deletion admits the assignment of $p$ to $B'$. Now omit $i$ and restrict this display to the complement of $O$. Reattach $O$ at $p$ using a display of $O+p$. In $R$ all of $O+p$ belongs to the assigned block $B'$. In each other column only the root on $p$ may span the join by the graph separation. Formally join the two edges toward $p$ at a node and keep one pendant leaf $p$ there. This would realize $B'$ on omitting $i$, impossible. Thus $O=\{w\}$. In particular $w$ is in the root or a gap of every graph column, since a nonroot block cannot be a singleton.

### The order after deleting the companion

Name $p$ on the $w$ side, and take a display deleting $q$. It admits the forced assignment of $p$ to $A$ in $R$. An edge $e$ of $i$ separates $p,w$ from $S$. The assigned $R$ hull of $A+p$ uses $e$, so **all of $B'$** is on the $p$ side with $w$.

Take the away orders from this display. Whenever a ternary away block has a label on the $p$ side of $e$ and the other away block lies wholly in $S$, put the former first. This agrees with the rooted order by depth whenever order matters. Indeed the latter hull lies strictly beyond $e$, and the highest vertex of the former does not. Now omit $i$ and restore $q$ beside $p$. This retains the orders and the assignment to $A$, as the added label joins the root of every graph column and is a gap of $R$.

Use these orders but switch the assignment to $B'$. A full conflict must exist and must use $R$, whose left set is now $A$. Take one minimal in its requirements and call its left union $V$. Then

* $V$ contains $A$ and in particular all of $S$.
* $V$ misses $w$, which occurs in no available left set. It misses $p,q$ as well.
* It meets $B'$ and hence contains some label of $B'\cap G$.

There must be a ternary in the conflict whose root misses $V$, with the later of its two away blocks selected. The later block cannot lie inside $S$, since its left set is then contained in the selected left set $A$. Such a redundant requirement can be removed without changing the union or breaking connectivity.

No clean row can be this ternary. The label in $V\cap B'\cap G$ must be in its off-root block in $G$, and the other away block lies wholly in $S$. So that off-root block came first. The same argument excludes $H$ if $V\cap B'\cap G$ contains $a$ or $z$. Indeed every off-root block of $H$ meeting $G$ is the pair $a,z$ or the block of $z$ with active contacts, with its other away block entirely in $S$.

It remains for this intersection to consist of $y$ alone and the missed root to be in $H$. Here $s=y$, so $U$ has a gap at $y$. To include $y$ in $V$ some selected clean away block must contain it, hence also $z$. If $z$ lies on the $p$ side of $e$, the $H$ block through $z$ comes first just as before. Otherwise the selected clean block on $y,z$ crosses $e$. It came first, so its root must meet $V$ without strengthening. This root has no label of $S$, since it contains $p$ and cannot cross the same edge. Its only possible contact is $a$, which is therefore in $V$ on the $p$ side of $e$. But now the missed $H$ root forces $a$ into its off-root pair with $z$. Once again that block came first.

This exhausts the ways a strengthening could be needed. It contradicts weak passage and excludes the case of two binary owners of $y$.

## Appendix. Replay programs

### oney_geometry.py

SHA-256 with LF line endings is `f686748b77fbc79676dd3c719905959b7122fedf0a9781cf70753592ab73aacd`.

```python
"""Five ternaries with one gap shared with binaries, six complete cells.

The search first works on *all* full signatures of three, four, then
five rows. A bit of a partial diagram is a signature, possibly containing
several labels. A bit of the five-row diagram is one actual label.
Test the two tree edges outside the triangle.
"""
import argparse
import itertools as it
from collections import Counter
from functools import lru_cache


def bits(x):
    while x:
        b = x & -x
        yield b
        x ^= b


def union(seq):
    r = 0
    for x in seq:
        r |= x
    return r


def single(x):
    return x and not x & (x-1)


def mixed(x, s):
    return (x & s) and (x & ~s)


def four(s, e, active):
    return mixed(e & active, s) and mixed(active & ~e, s)


def gapset(p, full):
    return full ^ (p[0] | p[1] | p[2])


def partition(m, k):
    """Unlabelled nonempty blocks. Bits 0..3 are expandable."""
    if k == 1:
        if m and (m & 15 or not single(m)):
            yield (m,)
        return
    free = m ^ (m & -m)
    r = free
    while r:
        b = m ^ r
        if b & 15 or not single(b):
            for rest in partition(r, k-1):
                yield (b,) + rest
        r = (r-1) & free


def pair(p, q, full, two=False):
    """Reject a common block with connected complement."""
    adj = [(i, j+3) for i, x in enumerate(p)
           for j, y in enumerate(q) if x & y]
    if len(adj) != (3 if two else 4):
        return ()
    cc = list(range(6))
    for i, j in adj:
        a, b = cc[i], cc[j]
        if a == b:
            return ()
        for k, val in enumerate(cc):
            if val == b:
                cc[k] = a
    if not two:
        for i, j in adj:
            if p[i] == q[j-3]:
                if sum(h != i and v != j for h, v in adj) == 3:
                    return ()
    masks = {}
    for k, block in zip(cc, p+q):
        masks[k] = masks.get(k, 0) | block
    return tuple(sorted({min(m, full ^ m) for m in masks.values()}))


@lru_cache(32768)
def nested(p, q):
    adj = [(x, y) for x in p for y in q if x & y]
    if len(adj) != 4:
        return 0
    return union(x ^ y for x, y in adj
                 if single(x ^ y) and sum(a != x and b != y for a, b in adj) == 3)


def forced(rows):
    return union(nested(p,q) for p,q in it.combinations(rows,2))


def triangle(two, tally):
    base = 1023
    rows = [tuple(partition(base ^ g, 3)) for g in (48, 192, 768)]
    renames = []
    for parts in it.product(*(it.permutations(r) for r in
                              (range(4), range(4,6), range(6,8), range(8,10)))):
        perm = sum(parts, ())
        renames.append([sum(1 << perm[b.bit_length()-1] for b in bits(m))
                        for m in range(1024)])

    def image(r, p):
        return tuple(sorted((r[p[0]], r[p[1]], r[p[2]])))

    @lru_cache(None)
    def neighbors(p):
        return {v: t[0] for v in rows[2] if (t := pair(p, v, base))}

    def signatures(p):
        return tuple(next(i for i, b in enumerate(p) if b & t)
                     for t in (1, 2, 4, 8))

    words = {p: signatures(p) for ps in rows for p in ps}
    shape = {p: tuple(sorted(((x & 15).bit_count(), (x & ~15).bit_count())
                            for x in p)) for p in words}
    seen = set()
    for p in rows[0]:
        key = tuple(sorted(p))
        if key in seen:
            continue
        seen.update(image(r, p) for r in renames)
        st = [r for r in renames if image(r, p) == key]
        done = set()
        for q in rows[1]:
            if tuple(sorted(q)) in done:
                continue
            done.update(image(r, q) for r in st)
            sides = pair(p, q, base, two)
            if not sides:
                continue
            tally["pairs"] += 1
            a, b = neighbors(p), neighbors(q)
            fixes = [r for r in st if image(r, q) == tuple(sorted(q))]
            for v in a:
                if v not in b:
                    continue
                if two:
                    if a[v] != b[v] or a[v] not in sides:
                        continue
                elif len({sides[0], a[v], b[v]}) != 3:
                    continue
                if len(set(zip(words[p], words[q], words[v]))) != 4:
                    continue
                tally["triangles"] += 1
                if shape[p] > shape[q] or (not two and shape[q] > shape[v]):
                    continue
                if any(image(r, v) < tuple(sorted(v)) for r in fixes):
                    continue
                if forced((p,q,v)).bit_count()>1:
                    continue
                tally["ordered"] += 1
                yield (p, q, v)


def saturated(p, q, full):
    # The union condition puts each gap and both leaves in the other
    # center. All leaves are nonempty.
    return any((a | b) == full and a & b for a in p for b in q)


def windows(rows, parent):
    # Only the two or three saturated partners in the initial triangle
    # are used to bound the window. The fourth partner is tested later.
    ws = [p for i, p in enumerate(rows[:3]) if i != parent]
    for blocks in it.product(*ws):
        if len(rows) == 4 and any(b.bit_count() < 4 for b in blocks):
            continue
        w = blocks[0] & blocks[1]
        if len(blocks) == 3:
            w &= blocks[2]
        if w:
            yield w


@lru_cache(None)
def local_templates(k, s, last):
    """k expandable classes and s old singleton classes in the window.

    In each expandable class a subset of states 0,1,2 occurs once
    per distinct extended signature. The new singleton states are
    3,4. State zero is the center chosen toward the triangle partners.
    """
    if not k:
        return ()
    out = []
    for occupied in it.combinations(range(3*k), k+1):
        base = [0]*k
        for a in occupied:
            base[a//3] |= 1 << (a % 3)
        for i, j in it.combinations_with_replacement(range(k), 2):
            kinds = base[:]
            kinds[i] |= 8
            kinds[j] |= 16
            if not all(kinds):
                continue
            for fixed in it.product((1, 2, 4), repeat=s):
                states = tuple(kinds) + fixed
                # Label the leaves by first occurrence. Retain both
                # choices in case of a tie.
                if next((b & 6 for b in states if b & 6), 0) == 4:
                    continue
                if any(sum(bool(b & leaf) for b in states) < 2 and
                       (last or not any(b & leaf for b in base))
                       for leaf in (2, 4)):
                    continue
                out.append(tuple(tuple(bits(b)) for b in states))
    return tuple(out)


def extend(rows, active, parent):
    """Add one row attached by an ordinary rank-one edge."""
    last = len(rows) == 4
    old = 8191 if last else 1023
    full = 65535 if last else 8191
    # A block of a saturated partner visible in just one old
    # signature cannot grow. A noncenter stays constant and a
    # center would need at least seven labels, but can gain only three.
    if last and any(single(b) for i, p in enumerate(rows) if i != parent for b in p):
        return
    needs = union(b for b in rows[parent] if single(b))
    for w in windows(rows, parent):
        if last and (w.bit_count() < 3 or needs & ~w):
            continue
        choices = tuple(bits(w & active))
        fixed = tuple(bits(w & ~active))
        inside = choices + fixed
        for states in local_templates(len(choices), len(fixed), last):
            # Retain each old bit as one of the extended classes.
            # Duplicate it for the three further classes.
            by_state = [0] * 17
            by_state[1] = old ^ w
            clones = []
            bit = old + 1
            for before, states_here in zip(inside, states):
                by_state[states_here[0]] |= before
                for t in states_here[1:]:
                    by_state[t] |= bit
                    clones.append((before, bit))
                    bit <<= 1
            r = (by_state[1], by_state[2], by_state[4])
            gaps = by_state[8] | by_state[16]
            (f, i), (g, j), (h, l) = clones

            def expand(x):
                return x | (i if x & f else 0) | (j if x & g else 0) | (l if x & h else 0)

            old_parent = tuple(map(expand, rows[parent]))
            if not pair(old_parent, r, full):
                continue
            prev = tuple(tuple(map(expand, p)) for p in rows)
            if last and parent < 3 and not saturated(prev[3], r, full):
                continue
            if any(not saturated(p, r, full) for n, p in enumerate(prev[:3])
                   if n != parent):
                continue
            labels = (active | (full ^ old)) & ~gaps
            assert gaps.bit_count() == 2 and labels.bit_count() == len(rows) + 2
            if last and any(single(x) for p in prev for x in p):
                continue
            if forced(prev + (r,)).bit_count() <= 1:
                yield prev + (r,), labels


def clean_valid(p, s, gap, absent, full):
    """gap meets the binary gaps, absent consists entirely of gaps."""
    for x in p:
        if not mixed(x & ~absent, s):
            continue
        hidden = False
        for b in p:
            if b != x and b & gap:
                if b & ~absent:
                    return False
                hidden = True
        # Both remaining blocks are fully active when neither is hidden.
        # The binary leaf rule includes both private gaps of this row.
        if not hidden and mixed(full ^ x, s):
            return False
    return True


def diagrams(two, tally, start, stop):
    for index, rows in enumerate(triangle(two, tally)):
        if index < start:
            continue
        if stop is not None and index >= stop:
            return
        for i in range(3):
            for p, a in extend(rows, 15, i):
                tally["extensions"] += 1
                # For two direct attachments name them by parent order.
                # For a chain, the second new row is always the farther one.
                for j in range(i, 4):
                    for q, active in extend(p, a, j):
                        tally["chain" if j == 3 else "direct"] += 1
                        yield q, active, i, j


FULL = 65535


def cut_ok(p, s):
    return sum(bool(mixed(x, s)) for x in p) <= 1


@lru_cache(16384)
def edge_cuts(p, q, e):
    """All completed binary cuts crossing a rank-one pair split.

    A crossing pair of blocks has to be on opposite sides of e.
    Thus even a partial binary has some completion constant on each
    of the eight joint full-state signatures of this pair.
    """
    cells = [x & y for x in p for y in q if x & y]
    cells.extend(bits(gapset(p, FULL) | gapset(q, FULL)))
    assert len(cells) == 8
    options = [0]
    for x in cells[1:]:
        options += [v | x for v in options]
    return tuple(s for s in options if four(s, e, FULL)
                 and cut_ok(p, s) and cut_ok(q, s))


@lru_cache(8192)
def triples(places):
    return tuple(a | b | c for a, b, c in it.combinations(bits(places), 3))


def row_ok(p, dirty, s, g):
    return dirty or clean_valid(p, s, g, g, FULL)


@lru_cache(16384)
def edge_options(p, q, e, active, y):
    """Filter only on this pair to reuse the result across diagrams."""
    dirty_p, dirty_q = gapset(p, FULL) & y, gapset(q, FULL) & y
    return tuple((s, g) for s in edge_cuts(p, q, e)
                 for g in triples(active | y)
                 if four(s, e, FULL ^ g)
                 and row_ok(p, dirty_p, s, g) and row_ok(q, dirty_q, s, g))


def options(rows, a, b, e, active, y):
    p, q = rows[a], rows[b]
    rest = tuple((z, gapset(z, FULL) & y) for i, z in enumerate(rows)
                 if i != a and i != b)
    last = -1
    for s, g in edge_options(p, q, e, active, y):
        if last != s:
            allowed = all(cut_ok(z, s) for z, _ in rest)
            last = s
        if not allowed:
            continue
        if all(row_ok(z, dirty, s, g) for z, dirty in rest):
            yield s, g


def witness(rows, active, i, j, tally):
    edge = pair(rows[i], rows[3], FULL)[0]
    edge2 = pair(rows[j], rows[4], FULL)[0]
    result = None
    pending = forced(rows)
    assert not (pending & active)
    for y in bits(pending or (FULL ^ active)):
        tally["choices"] += 1
        first = tuple(options(rows, i, 3, edge, active, y))
        if not first:
            continue
        tally["first"] += 1
        second = tuple(options(rows, j, 4, edge2, active, y))
        if not second:
            continue
        tally["both"] += 1
        for (s, g), (t, h) in it.product(first, second):
            if four(s, t, FULL):
                continue
            tally["compatible"] += 1
            result = y, (s,g), (t,h)
            break
    return result


def run(two, start, stop):
    tally = Counter()
    for rows, active, i, j in diagrams(two, tally, start, stop):
        receipt = witness(rows, active, i, j, tally)
        if receipt is not None:
            tally["survivors"] += 1
            if tally["survivors"] == 1:
                print("first survivor", rows, active, i, j, receipt)
    for field in ("direct", "chain", "choices", "first", "both", "compatible", "survivors"):
        tally.setdefault(field, 0)
    print("two" if two else "one", dict(tally), flush=True)
    return tally["survivors"]


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--rank", choices=("one","two","both"), default="both")
    parser.add_argument("--start", type=int, default=0)
    parser.add_argument("--stop", type=int)
    args = parser.parse_args()
    if args.start < 0 or (args.stop is not None and args.stop <= args.start):
        parser.error("invalid triangle interval")
    result = sum(run(two, args.start, args.stop) for two in (False, True)
                 if args.rank in ("both", "two" if two else "one"))
    raise SystemExit(int(bool(result)))
```
