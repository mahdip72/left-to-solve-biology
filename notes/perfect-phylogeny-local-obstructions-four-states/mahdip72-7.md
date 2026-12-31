# Five-state seven-locality on twelve through seventeen taxa

*A supplementary note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

**Reduction.** Suppose a finite family of complete characters with at most five states per character is incompatible although every subfamily of at most seven characters displays. Minimize the number of characters, then the number of taxa, then the total number of states among such examples. The minimum has **eight characters on 12 to 17 taxa**, inclusive.

This is a conditional reduction. It leaves existence open. The two new results concern opposite ends of the range.

* On at most eleven taxa every character-minimal incompatible family has at most seven characters. Part I gives a reproducible calculation independent of earlier upper bounds on the number of characters.
* A minimum on eight characters cannot have eighteen taxa. Parts II–V prove this by hand. One key step turns a forced assignment into a seven-character obstruction in which several labels have lost their singleton states. Each such label must consume a distinct block in any minimal restriction.

## Dependencies and terminology

We continue the [eight-column reduction](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md) (desk 23511), called **R**. For the stated minimum R gives eight characters on 11 to 18 taxa. We use the results at that pinned version, including its dependencies E (desk 22621 and [PR 1522](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1522)), T (23429) and N (23483). Write **M** for Part M of R. In Parts II–V a reference such as §14 means M §14.

The methods for marked displays, mergers and moving labels in R build on work by 0thomas, greenpendulum, mettavector and Alex-Bouchet. For the component argument and rooted tests see ururk's [PR 358](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/358). The calculation uses the omission display and cover of greenpendulum's [PR 1280](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1280) and techniques from §4 of TanmayPatil-1's [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478). That work proposes a stronger conclusion via a large computation. Here we give separate code, a smaller calculation and the analytic exclusion at eighteen.

A character is a column partitioning the taxon labels into states. A **block** is a nonsingleton state. A **gap** means a singleton state or its label. A label in a block is active in that column. A binary column has two blocks and a ternary column three, regardless of additional gaps. A label that is a gap in just one column is private, with that column its owner. A shared gap has at least two owners. A display is a tree with the labels as pendant leaves and vertex-disjoint hulls for the different states of each column. We can resolve internal vertices to degree three. A family is compatible if it has a display.

## I. Eleven taxa

The calculation on eleven taxa covers all smaller cases by padding. It addresses the number of characters in a character-minimal failure, without imposing taxon minimality.

### Reduction and ordinary rows

A tree displays a character if different state hulls are vertex-disjoint. We may resolve the tree to be binary. A binary tree displays a character if and only if every edge is crossed by at most one block. Indeed two hulls meeting at an internal vertex would use at least two incident edges each, sharing one by trivalence. Equivalently, a failure always has a quartet witness, with a path between two labels of one block meeting a path between two labels of another.

For any target number of states r at least the current number and at most n−2, replace a character by **all** characters obtained by splitting off singleton labels up to exactly r states, discarding vacuous results. The conjunction is equivalent. One direction follows by shrinking hulls. In the other direction preserve the four labels of a failed quartet and split off other labels until r is reached. Keeping just the two designated pairs and making all other labels singletons would give n−2 states, so the process cannot get stuck earlier. In particular the resulting character keeps the failure.

Pad smaller instances to the desired number of taxa by copying a label. Adding a sibling or pruning the copy proves equivalence for every subfamily, preserving state counts.

Given a character-minimal failure of at least eight columns, first pad to eleven labels if needed. Then replace each column by its exact five-state family. Every incompatible subfamily of the expanded list must use a representative of each original column, since omitting any original leaves a display. Shrink to an inclusion-minimal failure.

Keep copies tagged by their original parent until this shrinking step is complete. Two identical copies cannot survive together, so the final list has distinct columns and has at least the original length.

### Verifying a fixed pivot

Order block-size profiles first by number of blocks and then by the sorted list of block sizes. Choose a pivot column of largest profile. Choose a tree T displaying every other column and failing the pivot. Work up to permutations of the labels, first on T and then by its stabilizer on the pivot. The candidates are all exact five-state columns displayed by T, subject to the profile bound in the choice of pivot.

For each binary tree displaying the pivot, form the row of candidates it displays. Retain just distinct inclusion-maximal rows. A candidate hits a row when it is absent. The target set of companions must hit all rows and each companion must have a private row hit only by it. Indeed a display after deleting that companion gives such a row. Enlarging the row to a maximal one cannot restore the deleted companion, as that would display the full family. Conversely every such cover supplies a minimal obstruction, using T for the pivot deletion.

### Trees and improvements

For each choice of pivot and companions take an omission tree T for the pivot **minimizing the number of its internal splits forbidden by the pivot**. In addition to the ordinary rows, require the companions to block each improvement by a nearest-neighbor interchange. An improvement replaces one forbidden split of T by an allowed one while leaving all other splits unchanged. If every companion accepts the new split, the new tree still displays them and the number decreases. These extra conditions never supply private rows.

1. Generate rooted unordered binary branches of each size up to half the number of leaves. A tree has either a central edge dividing the leaves equally or a central vertex with three branches of size strictly less than half. To find the center follow a direction containing more than half the leaves while possible. A balanced edge is unique, and in its absence the stopping vertex is unique, since every incident direction there contains less than half. Enumerate the equal halves or the unordered triple at that center. This gives each shape once. All symmetries preserve the center and act recursively by permuting equal branches. The program checks the generated permutations on the splits and the sum of orbit sizes against the labelled tree count.
2. Encode each split by its side away from the last leaf. A possible replacement crosses just one current split. Cutting out its two incident vertices exposes four subtrees. Since all other splits are kept, each such subtree remains intact, and the only alternatives are the other two pairings. The program checks that it found twice as many moves as internal edges.
3. Enumerate disjoint block masks in increasing numerical order. The sum over blocks of their sizes minus one is the number of labels minus five. This produces the nonvacuous exact five-state columns once each. Order the profiles as above. For a shape, add its displayed columns to the candidate list one profile at a time. At each profile use one orbit representative per failing pivot under the symmetries of T.
4. For a reference pivot of each profile enumerate allowed clusters on the leaves other than the last. At a cluster try all unordered bipartitions into smaller clusters, discarding forbidden splits. A leaf has the all-candidate mask. Intersect two child masks and the current split's acceptance mask. Take the union of these lists over the decompositions, retaining only inclusion-maximal masks. This is exact by induction since intersection preserves containment. A child combination attaining the whole current acceptance mask ends the search at that cluster. For an actual pivot relabel the reference splits by a permutation matching its blocks and gaps. This gives exactly the ordinary rows without listing every labelled tree.
5. A proposed companion must occur in at least six ordinary rows, the other members' private rows, and miss at least one. Columns with the same ordinary incidence cannot both belong to the cover. Merge each such class, allowing it to block **any** improvement blocked by any representative. This relaxation can only add solutions. A final cover on ordinary rows still gives an obstruction by choosing a representative for each class and using the original tree T for the pivot omission.
6. At a search node choose an unblocked improvement or a still unhit ordinary row. Branch over eligible columns blocking the improvement or hitting that row, excluding earlier choices in later branches. Keep the set of unhit ordinary rows and the rows hit just by each chosen member. When a member is added its private set is the newly hit rows, and the other private sets lose all rows it hits. Each private set must stay nonempty. There must be enough unhit rows left for the further members to reach the target. Every extension to a minimal cover passes these tests. On coverage require the target size and all improvements blocked.

### Replay and counts

Save the appendix as `bound11.cpp`. We used GCC 13.3.0 with assertions enabled. The last run can be split into the eighteen ranges `weak 0 9`, `weak 9 18`, …, `weak 153 162`. The upper endpoint is exclusive. An optional fourth argument after the executable caps pivot cases per job and should be omitted for the complete runs.

```sh
for n in 9 10 11
do
    g++ -std=c++20 -O3 -march=native -DLABELS=$n bound11.cpp -o g$n
done
./g9 control
./g9 weak
./g10 weak
./g11 weak
```

The mode `weak` asks for at least seven companions plus the pivot. The control asks for at least six companions, lowering the preliminary row minimum in step 5 to five. A hit counts a pivot case with a cover, stopping at the first cover for that pivot.

| Taxa | Mode | Jobs | Pivot cases | Search nodes | Hits |
|---:|---|---:|---:|---:|---:|
| 9 | control | 24 | 3,962 | 1,854,004 | 112 |
| 9 | weak | 24 | 3,962 | 1,051,786 | 0 |
| 10 | weak | 66 | 39,974 | 22,568,659 | 0 |
| 11 | weak | 162 | 379,795 | 600,452,453 | 0 |

For the smaller sizes we compared the multisets of per-job tuples (candidate count, pivot count, hits, maximum row count) to the earlier enumerator of R, Part G, including the full nine-label control. All matched. The ordering of shapes can differ.

At eleven labels there are 18 shapes with 34,459,425 labelled trees in all. Each row below sums over those shapes.

| Block sizes | Columns | Trees per column | Pivot cases | Search nodes |
|---|---:|---:|---:|---:|
| 2,6 | 4,620 | 3,132,675 | 9,322 | 1,075,325 |
| 3,5 | 9,240 | 1,044,225 | 18,407 | 182,996 |
| 4,4 | 5,775 | 745,875 | 11,198 | 23,720 |
| 2,2,5 | 20,790 | 348,075 | 35,976 | 211,987,302 |
| 2,3,4 | 69,300 | 149,175 | 110,187 | 228,434,768 |
| 3,3,3 | 15,400 | 89,505 | 23,849 | 8,570,146 |
| 2,2,2,4 | 34,650 | 49,725 | 50,928 | 89,079,908 |
| 2,2,3,3 | 69,300 | 29,835 | 95,846 | 52,650,948 |
| 2,2,2,2,3 | 17,325 | 9,945 | 24,082 | 8,447,340 |

This proves the lower cutoff by finite computation. All remaining arguments are combinatorial.

### An independent count of the pivot cases

The Python appendix generates unrooted shapes by taking all rooted binary trees on ten leaves, adjoining one leaf and removing the choice of root at the graph center. It then counts leaf colorings, with one color for the singleton positions and a separate color per block. Burnside averaging over permutations of identical branches, and separately over permutations of block names with equal sizes, counts the orbits. Tracking the histograms of colors under every edge also counts the colorings whose splits are all allowed. Subtracting gives the required number of failing pivot orbits.

All eighteen vectors of nine (cumulative candidate width, pivot count) pairs matched, including the multiplicities of equal vectors. This cross-check also recovers the labelled tree total and trees per column. It reconciles the search logs without repeating the cover search. To use it, redirect the last C++ run to `full.log` and run `python -I audit11.py full.log`. For independent counts alone use `python -I audit11.py --census-only`.

## II. Setup for eighteen taxa

From now on take the minimum in the statement and suppose it has k = 8 columns and n = 18 taxa. Write F for this family. Every proper subfamily and every proper taxon restriction displays. Every column has at least two blocks, since a column with fewer imposes no constraint. An omission deletes one original column. A merger is admitted by an omission if some display of the remaining family also works after the merger. Only omissions retaining the modified column are counted.

We recall three inputs of M.

1. Each taxon is a gap somewhere (§1). This singleton cover also holds for a taxon-minimal incompatible family on seven columns when every six display and arity is at most five. Indeed if a label t has no gap, put a clique on each state avoiding t. The graph on the other labels is connected, since otherwise the component displays with t adjoined glue at t. Among components obtainable with at most five columns maximize the size. Such a component is nontrivial. In a display of those columns rooted at t, a clique joining two branches at the lowest common ancestor of the component uses that vertex. Its column's t state misses the component, since otherwise its path from t also uses the vertex. This makes the component proper. The other states of this column cover it by at most four cliques, so this column and at most three more suffice to connect it. A fifth column would then grow it, impossible.
2. In F any merger of a gap into a fixed block is admitted in at most six omissions (§2). Indeed strengthening this way decreases total states, so a failure on at most seven columns must result. These include the modified column and all admitting indices.
3. Every binary column of F with gaps has a shared gap (§§1–13). We use this stronger statement only for the chosen minimum F.

Write c for the number of nonbinary columns, B for the number of binary gap incidences and N for the remaining gap incidences. There are B + N − 18 incidences in excess of the cover. At most twice the excess can be at shared labels. With q binary columns having gaps, §13 gives

    18 ≤ B + N − ⌈q/2⌉ ≤ 16 + ⌊q/2⌋.

A gapless binary saves two more on the right and requires q ≤ 7, impossible. So q = 8 − c ≥ 4. All-binary families are excluded by §16. For c = 3,4 the maximum B + N = 24 − c is necessary, and every column has five states. For c = 2 at least 21 incidences are needed, so the two nonbinary columns have either three blocks each or three and four. For c = 1 at least 22 incidences are needed, giving at most four blocks in the sole nonbinary.

Call an occupied intersection of one block per nonbinary column a **cell**. In a joint display extend the block hulls of each such column to a connected partition of the tree by adding adjacent vertices until none are left. This can be done independently for every column. A partition with b blocks cuts b − 1 edges. Cutting all the named edges leaves at most

    1 + ∑(b − 1)

pieces, each with at most one complete signature. Thus this bounds the number of cells. Every private binary gap is in a cell.

### Rooted tests and small supports

At a private binary gap x of i, root at x and try assigning x to one of the two blocks of i. Every display permits at least one of these assignments by choosing a separating edge. In all columns use the resulting block of x as the root block. For each block L away from the root impose the weak requirement (L,R) that a clade containing L avoid R, where R is the root block minus x. In a binary column this is exact. In any other column order the away blocks and enlarge each R by the earlier away blocks of the same column. The full test tries all such orders. It is exact. In a display order the highest vertices of the away hulls by increasing depth. A block at equal or shallower depth cannot have a leaf in the clade of a later block without touching its hull. Conversely these avoidances separate all the hulls.

As in §14, a conflict consists of a nonempty collection of requirements whose L sets have connected intersection graph and whose left union meets each corresponding R. Existence of a conflict is equivalent to failure for fixed requirements. This holds for restricted sets as well, keeping original state names when a block shrinks to a singleton. We give a short support bound applicable to all profiles here.

Suppose the weak test fails. First minimize the size h of a label set S supporting a conflict, then minimize the number m of requirements in such a conflict on S. We exclude x from S. Column i occurs since the other seven columns display. By minimality its conflict has left union S. Every selected L contains at least two labels of S, and in every connected growth order each new L enlarges the union. Otherwise a redundant set can be dropped, preserving connectivity and every remaining right contact. In particular h ≥ m + 1.

As in §14, call a label of S a cut label when removing it disconnects the intersection graph on the m requirements. There are at most m − 1 such labels, because restoring them to the graph with all of them removed decreases the number of components at each step, even if any particular one is restored last. Each of the z noncut labels must be the sole R contact on S for some selected requirement by minimality. Assign it to such a requirement. The assignments have distinct columns since their right sets agree within each column. Thus

    2 ≤ z ≤ m,        h ≤ m − 1 + z.

Call a requirement active on S if its R meets S. Start with any a active requirements and put cliques on their L sets in S. If this yields p components, including isolated labels, then m ≤ a + p − 1. Indeed add selected requirements joining components until connected. The nontrivial cliques so obtained give a conflict on S. This works even when the initial requirements were unselected.

Apply this with **all** a away blocks of a column assigned a noncut label. With g of that column's gaps on S, its cliques miss only the sole R contact and those g labels. Thus p ≤ a + 1 + g and m ≤ 2a + g. In particular an assigned binary gives m ≤ 5, or m ≤ 4 for i since at most two gaps remain in i. An assigned ternary gives m ≤ 6.

There are at least two assigned columns, so m ≤ 6 in all the profiles, including the one with a four-block column. For m ≤ 4 we have h ≤ 7. For m = 5 column i occurs but cannot be assigned, so h ≤ 8. For m = 6 only nonbinary assignments are possible, giving h ≤ 5 + c. Hence h ≤ 8 unless c = 4, when h ≤ 9.

At c = 4 the excess is two, so the four binary columns account for all four possible shared incidences, one per column. All eight ternary gaps are private. A support with h = 9 must assign all four ternaries, each with both gaps present. A support with h = 8 must assign a ternary and include at least one of its gaps. Indeed m = 5 requires four assignments, while only three other binaries are available, and m = 6 has only ternary assignments. Therefore even in this case two such supports cannot cover seventeen labels. A size-nine support and a size-eight support overlap, and two of size nine overlap in at least eight labels.

It follows that **at least one of the assignments of x passes weakly**. Otherwise deleting a taxon outside both supports and x would leave both failures in force.

### Consequences for a cell

If another label y lies in the cell of x, exactly one assignment passes weakly. In fact, for any passing assignment and any orders, some conflict occurs by incompatibility. Its left union misses a whole nonbinary root block. Otherwise every strengthened requirement in it still has its weak R contact, contradicting passage. Thus the conflict misses the whole cell. Deleting y preserves these failures for every order. Consequently both assignments cannot pass. Call the weakly failing assignment α and the passing one β.

* Deleting y forces α. Omitting a binary column separating x and y, meaning that it puts them in different blocks, also forces α. Such a separator has y in its left set so cannot occur in the conflicts for β.
* At least two omissions retaining i admit β. The weak failure for α uses at most six columns including i. Any omission outside these columns forces β. In fact at least three omissions admit β in this situation. Each supporting S for α must contain y, as deleting y allows α. Each nonbinary weak R contains y, so at most one selected nonbinary column can be assigned a noncut label. An assigned binary then gives m ≤ 5.
* Every other member of the cell active in i belongs to the β block. Choose orders from a display omitting i. A conflict for β includes i and misses the cell in its left union. Thus the opposite block contains no cell member.

For use below recall how §§18–20 apply when a cell contains at least three private binary labels. Let C contain **all** its private binary labels. Assign each of them to its α block in its own column to form F*. After deleting one member the others are forced simultaneously. Each binary is now complete on C. A weak conflict at a root in C persists, since the assignments enlarge the requirements with their orientations at that root unchanged.

On the exterior of C use the graph of §19. Put cliques on all nonbinary away blocks and on the opposite blocks of binary columns constant on C. A binary is mixed if both its blocks meet C. Project the mixed columns onto C and one symbol per component of this graph. Each component touches at most one side of each mixed cut. Otherwise delete a member of C keeping that cut mixed. The two sides would have to share a point on the surviving cell hull, since each clique hull avoids this hull and every component projects to a single point.

The proof of §19 gives a pair of mixed columns with all four intersections occupied on this projection. It projects the conflict by dropping left sets confined to components, uses the deletion displays to order cuts with the same split on C, and uses the subtree intersection property to place each component symbol if there is no conflicting pair. In §20 this implies |C| ≤ 3, since a repeated corner on C survives deletion, and for |C| = 4 some exterior label is active in both columns, duplicating a corner. When |C| = 3, at least one of the pair owns a gap in C. If j is such an owner, two distinct components are wholly in the gaps of the other column, by the reversal and two-label projection in §20. These conclusions use only the stated deletion displays, mixed cuts, and the cliques of away blocks, so apply unchanged for any number of nonbinary columns here. In particular the final conclusion requires at least two shared gaps in the other column. A singleton component in its gaps cannot be private, since such a label would belong to C or to a nonbinary away clique of size at least two. If only one gap were shared, the other component would therefore have to be a pair of private gaps. They agree everywhere else by the last copying argument of §20, impossible.

We will also use the bound |C| ≤ 3 for a seven-column taxon-minimal failure with at least fifteen labels and one ternary column, once the weak support and deletion hypotheses just used have been checked there. The projection and four-corner argument through this bound uses neither the number of columns nor the merger cap.

### The possible profiles

At least B − 2(B + N − 18) = 36 − B − 2N labels are private binary gaps. For c = 1 this gives eleven such labels in at most three cells or thirteen in at most four. Both contradict the cell bound.

For c = 2 and two ternaries there are at most five cells. If some column has fewer than five states, B + N = 21. All six shared incidences must be binary, one per binary column. There are at least eleven private binary labels since B ≥ 17. Yet a cell of three needs a column with two shared gaps. This eliminates the deficient case. With a ternary and a four-block column, B + N = 21 as well and the twelve private binary labels must fill six cells with two each.

Thus all eight columns have five states and 2 ≤ c ≤ 4.

## III. The cuts between two labels of one cell

A column **separates** two labels if they are active in different blocks. A binary column can separate pairs in at most one cell. Indeed labels of two distinct cells differ in some nonbinary coordinate, and two blocks of that column cannot both cross a separating edge for the binary column in a joint display.

We show a restriction on possible owners. Write G_j for the gap set of a binary column j. Suppose x is private to j and y is a second label of its cell, active in j. We will rule this out when c ≥ 3. When c = 2 we will rule it out for two **private** labels with different owners.

### The path and its intervals

By Part II the β block of j contains y. Take a display of an omission retaining j and denying β, which exists by the merger cap. Choose a separating edge for each retained binary column. In particular the edge for j lies on the path from x to y since the omission forces α. Root at x. In each retained nonbinary column choose an order of the away blocks supplied by this display, with one convention. Where away hulls project to **different** points of the path, put smaller blocks first. More precisely, group by projection point, order the groups by the size of their largest block with ties broken arbitrarily, and keep a valid order inside each group. When y is itself private to a binary l distinct from j and l is retained with its chosen edge on the path, use the following priority before ordering by size. Cut at j and l, and put all groups in intervals containing no label active in both columns first. All the away hulls miss the path. Blocks at distinct projection points are in different branches off the path, so either comparison holds.

Reverse j to β with those orders fixed. Take a conflict in the omission, writing W for its left union. It uses j since the unchanged requirements display. Some strengthened vertex needs its strengthening, since β passes weakly. Thus the root block of some retained nonbinary N misses W. In particular W misses y.

Call a binary vertex of the conflict **principal** if its chosen edge is on the path. In j its left set is now the original block toward x, its right set the original block toward y. Every other principal vertex has its left set toward y, its right set toward x with x removed, and a gap at y. Otherwise its left set would contain y. Every nonprincipal left set lies off the path in a single branch. This includes the away block of any binary whose chosen edge is off the path.

Cut at all principal edges and call the resulting regions intervals, ordered from x to y. Put S equal to the union of the principal left sets. Every interval meeting W meets S, by following a chain of intersecting left sets to a principal vertex. The right contact of j beyond its edge therefore requires another principal vertex. A chain from j to the first other principal vertex along it needs an interval touching both left sets, so this other edge is strictly before that of j. Let l have the earliest principal edge. At least three intervals meet S. The right contact of l gives one before its edge, the joining chain gives one between the earliest edge and the edge of j, and the right contact of j gives one beyond its edge.

Every label active in both j and l lies in S, since a label active in j outside its left block is beyond its edge and thus beyond the edge of l. Hence the root block of N is contained in

    G = G_j ∪ G_l,       |G| ≤ 6.

### Retaining only necessary intermediate vertices

Connect the principal left sets by chains with no intermediate principal vertex. Also follow a chain from each principal right contact to the first principal left set reached. These connections link two principal left sets or a principal left set and a principal right set. In each case the required sets touch one common interval. They come from different columns because opposite sides of a single cut cannot touch the same interval.

If the required sets intersect, use a direct contact. Otherwise retain the intermediate vertices of the chain. The interval I used by such a chain contains two distinct endpoint labels of W, one in each required set. Apart from x and y it consists entirely of gaps of the two principal columns involved, since any other label active in both there would supply the contact. It has at most four labels besides x and y. For a pair involving j remove its gap x and the other column's gap y from the union of the gap sets. For any other pair both gap sets contain y, so their union has at most five members including y.

These choices preserve connectivity and all principal right contacts. Therefore some retained intermediate vertex with left set K in such an I must lack a **weak** right contact in S. Otherwise they would give a weak conflict for β. Its column H has its root block contained in G as well. It cannot be binary, since at most six labels in the root block and four in K together with three gaps do not cover eighteen labels.

### Three or four ternaries

Suppose c ≥ 3. There is at most one nonprivate ternary gap incidence. Indeed the excess is 6 − c and the binaries already consume at least 8 − c shared incidences. In particular the ternary gap sets are pairwise disjoint. At least one of the two endpoint labels of W in I is active in N, since both are binary gaps. It lies outside the root block of N. Its entire N block M is therefore in I, with size at most four. The remaining block D of N has at least 18 − 2 − 6 − 4 = 6 labels, so lies in another interval. Our order places M first. In the two-principal case with the extra ordering priority, I has no label active in both j and l, so this still holds. Thus the requirement for M is unstrengthened and cannot occur in the conflict, since the root block of N misses W.

The other away block of H meets D. Indeed both contain every label outside G and the at most four labels of I other than x,y, except possibly the four gaps of N and H. Here x,y already belong to G. Thus the large away blocks of H and N lie in the same interval. In a third interval meeting S, a label of S is in neither root block and in none of their away blocks. It must be a gap in both, forcing H = N. But then K = M, which could not occur. This proves the **private-cell property**. When c ≥ 3 every cell with a private binary label lies entirely in its owner's gaps.

### Two nonbinary columns

Suppose c = 2 with x,y private to distinct binary columns. The only possible principal vertex besides j is the owner of y, so that owner is l, retained with its edge on the path. The interval I has no label active in both columns. Indeed there are exactly two principal vertices, so the chain's two required sets belong to j and l. Thus K is contained in G. We have two possibilities.

1. H has two away blocks contained in G. With its root block these are three pairs partitioning G. In particular H has four blocks as it is active on at least sixteen labels.
2. Otherwise K is the only away block of H in an interval without a common active label. It came first in the order, so its weak right set meets W. Hence H and N are different. Both have their root blocks in G and H has a second block in G. If N has no further block in G, then both endpoint labels of the chain in I must be gaps of N, since its root block misses W and any away block there would lie wholly in G.

Neither possibility can occur. Write P for the number of private binary labels and write 3,u for the two nonbinary block counts with u = 3 or 4. We have P ≥ 10 for u = 3 and P = 12 for u = 4. At most four private binary labels are in G.

In possibility 1, H has four blocks, so the remaining block of H contains at least eight private binary labels. No two private labels in any one of its cells can have different owners. Indeed another instance of possibility 1 requires the root block of the unique four-block column to fit in the new union of at most six gaps. Possibility 2 requires this for both root blocks. Neither can hold on this large block. At most two private binary labels can have one owner. There are at most three cells on that block, a contradiction.

In possibility 2 the three-block column has a second block in G. This is immediate if it is H. If it is N and u = 4, its gaps are private by the profile count, so the two endpoint labels cannot both be gaps. If u = 3 and N has no second block in G, use H as the three-block column. Thus in every case we may choose a three-block column with two blocks in G. Its remaining block has size at least 18 − 2 − 6 = 10. As before no cell on this block can have two different private owners, since its root block cannot fit in six gaps and we have already ruled out possibility 1. The other nonbinary column has a root block entirely in G, leaving at most u − 1 cells for the private labels outside G. The required P − 4 exceeds 2(u − 1), a contradiction.

Consequently for c = 2 each cell has at most two private binary labels, all of one owner.

### The incidence tree

For c = 2 there are at most u + 2 cells. The count just proved forces all of them to occur, each with exactly two private labels. They give the edges of the bipartite graph on the blocks of the two nonbinary columns. This graph is a tree. It has one fewer edge than vertices and is a forest by §18. A cycle would give a closed walk without repeated edges in the display after contracting the disjoint block hulls of the first column, using the paths through distinct blocks of the second.

Each pair needs a binary separator, since otherwise deleting one private label and restoring it beside the other gives a display. If the binary owner j of one pair separates a pair in another cell, the cell it owns is pendant. Indeed choose a distinguishing nonbinary column. Its block on the other pair crosses every cut of j in a joint display. The block on j's own pair cannot cross. Any active label of j in the latter block would fix the assignment of a private label x there. Yet both assignments occur with this nonbinary column retained. For α omit a separator of the pair of x, and for β use the admissions of Part II. Thus the block consists entirely of gaps of j. It cannot contain a private label from any other cell, so has degree one.

Each binary has at most two private gaps and separates at most one cell. For u = 4 all six binaries own pairs and all six must separate, so every edge is pendant. This is impossible since the tree would be a star with parts of sizes three and four. For u = 3 at least four of the five owners separate, and again the tree is not a star. There is one nonpendant edge, joining the only two vertices of degree greater than one. Write A for this block of the first ternary T and D for this block of the second ternary U. Each meets every block of the opposite column. The central cell has private labels x,y with owner J.

Omit a separator of this cell. By Part II, every display of this omission puts x on the weakly failing side α of J. Indeed for the other assignment β every full comparison conflict misses y, while the separator has y in its L. Take a display of the omission, choose a separating edge e for J, and root at x. Keep the displayed comparisons for T,U but change the assignment at J to β. The resulting conflict contains J, since all other requirements still display. Its L union misses an entire root block A or D since β passes the weak test. By symmetry suppose it misses A.

The L of J in this conflict is the original α block, and its R is the original β block. The other two cells incident to A supply four private binary labels. They are active in J, which already uses its two private gaps at x,y. Since the α block misses A, all four lie in the β block. Thus e separates x from these four labels, and in particular lies in the hull of A.

Every L of the conflict stays to one side of e in the chosen display. This holds for J by construction and for T because its other hulls avoid A. No away block of U can occur, since each meets A. For any other binary column in the conflict, at least one of the four labels is active by the three-gap bound. Its L misses A, so that label belongs to its x block. This block crosses e, preventing its L from crossing.

Connectivity now puts the entire L union on the side of e occupied by the α block of J. It cannot meet the required R of J on the opposite side. This contradiction excludes the last profile.

## IV. A forced binary assignment costs too many blocks

Here c = 3 or c = 4, and all nonbinary columns are ternary. We prove the following rule, including for shared gaps.

### A five-omission bound for private gaps

We adapt the private merger argument of §15 of PR 1478 to eight columns. It applies to a chosen minimum at **any** n ≥ 4 when every original column has at least three states. This holds for our eighteen-label profile.

First a full split with at least two labels per side can be admitted in at most six of the eight omissions. If exactly seven admitted it, replace the remaining column by the split. The new family fails, all proper subfamilies display, and the total number of states drops, impossible. If all eight admitted it, each column would have at most one state crossing the split. On each side replace the opposite side by a marker, assigned to the crossing state when one exists and a singleton otherwise. Each marked family has fewer taxa and at most five states per column. When there is no crossing state each side omits at least one state, leaving room for the singleton marker. Every seven columns display by the admitted omissions. Thus both whole marked families display by minimality in the number of taxa. Joining them at their marker edges gives the full display, also impossible.

Now let x be a private gap of any column i. Merging it into any other state of i, including another gap, is admitted in at most **five** retaining omissions. If six admit it, every subfamily of at most six modified columns displays. In the modified table x has no gap. The graph of states avoiding x on the other labels is disconnected by the component growth argument of Part II, which uses only small subfamily displays for this direction. Fix a smallest component P. In each admitting display and also in the omission of i, restrict to P with x and to the remaining labels with x. Join at x, retaining x as a pendant leaf at the junction. Only a state containing x can span the join in any such column. Thus the display exposes the same split with side P together with x. Splitting x off as a singleton restores the original i whenever present. The chosen component has at most ⌊(n − 1)/2⌋ labels, so both sides have size at least two. The split has at least seven admissions, a contradiction.

In particular **no two columns can force a private merger** in all their common displays. They occur together in six omissions. The next argument includes the case of a shared gap.

### A crossing block and a gap

**No forcing.** If one block of a ternary T meets both blocks of a binary i, any *other* block of T meeting the gap set of i lies wholly in that gap set.

Suppose instead that x is a gap of i in this second block along with a label y active in i. Take p and q from the first block on opposite sides of i. In any display retaining both columns a separating edge of i lies on the p–q path. The x–y path avoids that edge. Hence x can be assigned to the block of y in i. This uses just x,y,p,q and stays valid after restricting to any labels containing them.

Delete T and make this merger, giving a seven-column family H. Six omissions of F retaining i and T admit the merger. The omission of T cannot admit it as well, by the merger cap of Part II. Thus H is incompatible. Every proper column subfamily displays, by using the corresponding original omission, with the merger when i is present. Deleting x from H restores compatibility since it removes the added constraint. Deleting any label outside x,y,p,q restores it as well, by the display after that original taxon deletion and the same forcing argument.

Take a taxon-minimal incompatible restriction W of H, with w labels. Only y,p,q may have been dropped, so w ≥ 15. Every one of the seven columns remains essential and the singleton cover of Part II applies. No binary can lose a block and a ternary can lose at most one, since a column with one remaining block is vacuous.

### Two small seven-column obstructions are impossible

An all-binary W is impossible even for w ≥ 14. There are at most 21 gaps, so a private gap exists. At that root each of the two assignments fails the rooted test. Each minimal conflict uses the root's gap column since the other six display. With at most two gaps remaining in that column, §14 gives a support of at most six other labels per failure. Together with the root they use at most thirteen labels, contradicting minimality.

Each private gap of T survives in W, because y,p,q are active in T. It had no gap in H, so it must acquire a new singleton. For c = 3 at least one of the two gaps of T is private and for c = 4 both are private. Therefore at least c − 2 distinct nonsingleton blocks have been lost from the c − 1 remaining ternaries. At most one ternary is left in W.

Suppose exactly one remains. The loss is then exactly c − 2 blocks. Each discarded label was active in T and distinct from x, so had a gap in H. The number of gap incidences in W is thus at most

    (24 − c) − 2 − 1 − (18 − w) + (c − 2) = w + 1.

At least w − 2 labels are private and at least w − 4 ≥ 11 are private binary labels.

At a private binary gap t of W, any failing weak assignment has a support of at most six labels apart from t. Use the notation of Part M §14, with m vertices in a minimal conflict and h labels on a minimal support. We know m ≤ 5 and h ≤ 7. Suppose h = 7. Then m is four or five. Each assigned binary vertex has at least three labels on its left side in the support, since it has just one right contact and at most three gaps. At most one noncut label can be assigned to a ternary requirement, since the two weak right sets agree.

If d = m − 1 cut labels occur, the component count after deleting them is m. The sum of all left sizes is at most 7 + d. Indeed each cut label then touches two vertices and each noncut one by §14. At m = 4 there are four noncut labels and the sum is at least 3·3 + 2 = 11 > 10. At m = 5 there are three noncut labels and the sum is at least 2·3 + 3·2 = 12 > 11. Otherwise m = 5 and d ≤ 3. At least three assignments are binary, since there are at least four noncut labels. Each left size is at most 7 − 5 + 1 = 3, so each of these three columns uses all three gaps on the support. Nine incidences require at least eight labels by the gap count, impossible.

At least eleven private binary labels lie in at most three blocks of the remaining ternary. One block contains at least four. Apply Part M §§18–20 through the exclusion of four in a cell. To spell out the hypotheses for this use, two weak failures at a private binary root would account for at most thirteen labels here. For any passing assignment each strengthened conflict misses the ternary root block. Thus the assignments and the single-label deletion displays of §18 apply. Use the two non-root blocks of the sole ternary in the projection of §19. The proof needs only their cliques, the binary requirements and the displays after deleting a cell member. The projected four-corner pair has at most three gaps per column, so when the cell has size four there is a common active exterior label as in §20. The argument for at most three labels uses no lower bound on the number of columns. This contradiction finishes the proof.

## V. Separating cells with three or four ternaries

First suppose there are three ternaries and five binaries.

By Part II each binary has three gaps, at least one shared, and each ternary has two gaps. The twenty-one gap incidences cover the eighteen labels. Thus at most six incidences are nonprivate. At least five are binary, so at most one ternary gap is nonprivate and the three ternary gap sets are disjoint.

Let $X$ consist of the twelve labels active in all three ternaries. Their ternary signatures define at most seven cells, by cutting the partition edges in a joint display. Every member of $X$ is a binary gap, and at most three are shared. Put $a$ equal to the number of binaries with a gap outside $X$. Put $e$ equal to the number of binaries with two shared gaps. Then $a+e\le1$, and every other binary has only one shared gap. Indeed each binary already needs one nonprivate incidence and either exception consumes an additional one, in the ternary column or in the binary itself. If a ternary gap is shared there are exactly six nonprivate incidences. All three shared labels then have multiplicity two by equality in the excess bound. Thus only one binary has a gap outside $X$.

### Marked cells and separators

Call a cell marked if it contains a private label and at least one further label. The private-cell property gives it a unique owner $i$ and size at most three. An owner has at most one marked cell $E_i$ since $|G_i|=3$.

A binary column separates a cell if its two blocks both meet the cell. It separates at most one cell, since two different cells differ in a coordinate and two blocks of that ternary cannot both cross the binary cut. A private label and any companion in its cell require a separator, since otherwise one can delete the companion and restore it next to the private label. In particular each marked cell needs a separator. A three-label cell with two private labels needs at least two different separators since each pair needs one and a single binary split cannot separate every pair.

First exclude a cell $Q$ of $q\ge2$ shared labels and no private label. Any binary $i$ with exactly one nonprivate gap, that gap in $Q$, cannot separate a marked cell $F$. In a coordinate distinguishing $Q,F$ the block on $F$ would cross the binary cut, while the block on $Q$ contains both a gap and an active label of $i$, contradicting Part IV.

At least $2q-2$ distinct binaries are thus excluded, since there are at least $2q$ gap incidences in $Q$, at most two of them in a binary with two shared gaps. Every other cell has at most one shared member, hence needs at least its size minus one separators. This requires at least $12-q-6=6-q$ binaries, more than the $5-(2q-2)=7-2q$ available.

### Every separator with three complete gaps is a marked owner

Suppose $i$ separates the marked cell $F$ and $G_i\subseteq X$. For each ternary coordinate, the block on $F$ crosses the cut of $i$. The members of $G_i$ differing in this coordinate from $F$ thus form either the empty set, a pair, or the whole triple. In the latter two cases they constitute a full block, since two disjoint blocks cannot both fit in $G_i$.

Some coordinate has a nonempty difference. Otherwise $F$ contains all three gaps and two active labels, exceeding its size bound. Two different pairs cannot occur, by the four-intersection test. Their common member, their two differences and a member of $F$ would give all four intersections with the respective blocks on $F$.

Thus two members of $G_i$ have identical signatures. If one is private, $i$ owns their marked cell. If both are shared, their cell must contain a private label by the exclusion of $Q$. Its owner has both shared labels as gaps and thus is $i$, since $e\le1$.

### Directed cycles and the final count

For every separator $i$ of a marked cell $E_j$, draw $i\longrightarrow j$. Every marked owner has an incoming arrow, and every binary has at most one outgoing arrow. If the source is marked, every coordinate distinguishing $E_i,E_j$ has its entire block on $E_i$ in $G_i$, by no forcing. This holds even when one gap of $i$ lies outside $X$.

Every cycle is a transposition. Indeed in a changing coordinate each value on the cycle can occur only once, since a block on an arrow leaving that value cannot contain another owner's private label. Three different values would give at most nine active labels instead of sixteen. Fixed points are impossible.

Moreover a transposition admits no incoming arrow from any **third marked owner**. In a distinguishing coordinate its two blocks are confined to the respective owners' gaps. The third owner's private label must be in the remaining block of size at least ten. An arrow to either member of the transposition would confine that block to three gaps as well. Consequently whenever every marked owner has an outgoing arrow, all marked owners lie in disjoint transpositions.

Two marked cells of size two cannot be transposed. Write them as $E_i,E_j$, choosing $i$ with $G_i\subseteq X$, possible since at most one binary fails this condition. The third gap $z$ of $i$ lies in neither cell, since $i$ separates $E_j$. The difference sets above must include the pair $E_i$, since $z$ differs from it, and the triple $G_i$, since $z$ also differs from $E_j$. In detail, where $z$ differs from $E_i$ it must agree with $E_j$, since a single differing gap or two distinct blocks inside the three gaps are impossible. Where $z$ differs from $E_j$ it must then agree with $E_i$. In the coordinate isolating the pair, $z$ is in the block on $E_j$, so $G_j=E_j\cup\{z\}$. In both coordinates the two blocks on the cells therefore use exactly $E_i,E_j,z$. The remaining blocks each have eleven labels, all active in $i$, and lie on one side of its cut since $E_j$ crosses that cut. The two blocks overlap and together cover every label outside $E_i\cup E_j\cup\{z\}$, by disjointness of the ternary gap sets. This leaves only one label in the other block of $i$, which is impossible.

Let $m$ count marked cells, $t$ count three-label cells, and $r$ count arrows. Each cell needs at least its size minus one separators, except that a triple with two shared labels may need only one. There are at most $e$ such exceptions. Every separator with three gaps in $X$ is a marked owner. Consequently

$$
 5-e\le m+t-e\le r\le m+a.
$$

Here $m+t\ge12-7=5$ by the number of cells. Thus $m\ge4$ and $t\le a+e\le1$. Every marked owner sends an arrow. Indeed if $a=0$, all arrows come from marked owners and each marked cell requires one. If $a=1$, then $e=0$ and all five binaries send arrows. Hence the marked owners lie in at least two disjoint transpositions. Each requires a triple, contradicting $t\le1$.

### Four ternary columns

In the four-ternary profile each binary has one shared gap and two private gaps, all active in every ternary. Apply the private-cell property of Part III and no forcing from Part IV. Every separator of a marked cell is again a marked owner by the argument above, since any two of its gaps include a private one. This does not require excluding a cell consisting solely of shared labels. Hence the numbers of arrows and marked cells agree. There can be no marked triple, since each would need two separators. The permutation would consist of transpositions of two-label cells, already excluded. Thus there are no marked cells.

The eight private labels then occupy eight cells alone. The two shared labels must be together in a ninth cell by the eight-edge bound.

### A saturated pair of coordinates

Now let X be the ten binary-gap labels and Y the eight ternary gaps. In a display of the four ternaries, extend the three block hulls of each ternary to three connected parts covering the tree. This is done independently for each column by adding adjacent vertices to the hulls. The two edges between parts are named by that column. As in Part II, removing the eight named edges gives at most nine components, each containing at most one signature on X. Thus all eight edges are distinct, and the components correspond bijectively to the nine signatures. Contracting the components gives a tree on these signatures. Only the named coordinate changes along each edge. For every coordinate each of its three values forms a connected subtree.

In particular **any two ternaries T,U give exactly five signatures on X**. Removing their four edges in the contracted tree leaves five components. Each has a constant pair of values, and equal pairs in different components are impossible since the whole path between equal pairs preserves both values.

At most one of the nine vertices carries more than one X label. Choose a leaf carrying just one, say x, and let T name the incident edge. The T block B of x has no other X label. Indeed the T value changes at the incident edge and its occurrence set is connected. As B is nonsingleton, it contains some y in Y. Let U be the ternary in which y is a gap, necessarily different from T. Write A for the U block of x.

In any display retaining T,U, the merger of y into A is possible. To see this, extend just the three parts for each of T,U as above. The five projected signatures force four distinct edges and exactly five components, each containing a representative from X. Only one component has T value B, so it contains y and has U value A. The connected U part for A therefore accommodates the merger. Since y is a private gap of U, the five-omission bound of Part IV already gives a contradiction. For a second verification we can instead count lost blocks as follows. The argument also works on any restriction retaining y and at least one X representative of each of the five signatures. A block reduced to one representative still has a well-defined hull.

### Delete T and keep the merger

Let H be the seven columns obtained by deleting T and merging y into A in U. Each of the six original omissions retaining both T,U permits the merger. The omission of T cannot permit it too, by the merger cap of Part II. Equivalently, if H displayed, the strengthened eight columns would be incompatible with all proper subfamilies displaying and fewer states, contradicting minimality. Thus H is incompatible. Every proper column subfamily of H displays, using the corresponding original omission and the merger when U is retained.

Choose a taxon-minimal incompatible restriction K of H. There are at most four labels in X which are sole representatives of their projected T,U signature, since ten labels occupy five signatures. Only these labels can be discarded. Indeed deleting any other label, apart from y, gives a display of the original deletion in which the preceding five-signature argument still permits the merger. Deleting y itself simply removes the extra constraint and also gives a display. Hence K has at least fourteen labels and contains all of Y.

The two gaps of T and the label y have no gaps in H. All three survive in K. By the singleton cover in Part II they must acquire singletons, so three distinct nonsingleton blocks of H have been lost. As in Part IV each column must retain two blocks. No binary can lose one and each of the three remaining ternaries can lose just one. Thus K is all binary on at least fourteen labels, impossible by Part IV.

This excludes eighteen taxa. Together with Part I and R, it leaves exactly eight columns and the range of twelve through seventeen taxa for a minimum, if there is one.

## Appendix. `bound11.cpp`

SHA-256 of the LF-terminated file is `c900f333c2cf59c67a4d285a7bb08a496f7a62c27439e2a2f0a01b394c2bc79f`.

```cpp
// C++20. Finite test of five-state obstructions using a centroid census.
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
#define LABELS 11
#endif
constexpr int N=LABELS;
static_assert(9<=N && N<=12);
using Tree = array<int, N-3>;
using Perm = array<int, N>;
using Column = vector<int>;
using Bits = vector<Word>;
constexpr int taxa = (1<<N)-1, leaves = taxa>>1;  // root at leaf N-1
constexpr int WIDTH = N==12 ? 41 : N==11 ? 24 : N==10 ? 13 : 6;
constexpr int ntrees = N==12 ? 654729075 : N==11 ? 34459425 : N==10 ? 2027025 : 135135;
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
// Generate rooted branches using an unordered pair of smaller branches.
// At the centre there is either a balanced edge or a vertex with three
// branches of size strictly below half. All leaf symmetries permute equal
// branches at the centre and recursively within the branches.
struct Branch { int a,b,size; };
vector<Branch> branches={{-1,-1,1}};
using Ordering=vector<int>;
using Orders=vector<Ordering>;

Orders enumerate(const vector<int>& ids, vector<int>& cuts, int& next) {
    vector<Orders> parts;
    for (int k:ids) {
        const Branch& b=branches[k];
        int start=next;
        if (b.size==1) parts.push_back({Ordering{next++}});
        else parts.push_back(enumerate({b.a,b.b},cuts,next));
        assert(next==start+b.size);
        if (b.size>=2) {
            int v=((1<<b.size)-1)<<start;
            cuts.push_back(min(v,taxa^v));
        }
    }
    vector<int> idx(ids.size());
    iota(idx.begin(),idx.end(),0);
    Orders all;
    do {
        bool ok=true;
        for (int i=0;i<int(idx.size());++i) if (ids[i]!=ids[idx[i]]) ok=false;
        if (!ok) continue;
        Orders cur(1);
        for (int i:idx) {
            Orders newer;
            for (const auto& w:cur) for (const auto& q:parts[i]) {
                auto u=w;
                u.insert(u.end(),q.begin(),q.end());
                newer.push_back(move(u));
            }
            cur.swap(newer);
        }
        all.insert(all.end(),cur.begin(),cur.end());
    } while (next_permutation(idx.begin(),idx.end()));
    return all;
}

vector<Shape> shapes() {
    vector<Shape> result;
    vector<vector<int>> by_size(1+N/2);
    by_size[1].push_back(0);
    for (int h=2;h<=N/2;++h) for (int a=1;a<=h/2;++a) {
        for (int i:by_size[a]) for (int j:by_size[h-a]) if (i<=j) {
            by_size[h].push_back(int(branches.size()));
            branches.push_back({i,j,h});
        }
    }
    long long fact=1, total=0;
    for (int i=2;i<=N;++i) fact*=i;
    auto add=[&](vector<int> ids){
        vector<int> cuts;
        int next=0;
        auto perms=enumerate(ids,cuts,next);
        sort(cuts.begin(),cuts.end());
        cuts.erase(unique(cuts.begin(),cuts.end()),cuts.end());
        assert(cuts.size()==N-3 && next==N);
        Tree t;
        copy(cuts.begin(),cuts.end(),t.begin());
        set<Perm> group;
        for (const auto& w:perms) {
            assert(w.size()==N);
            Perm p;
            copy(w.begin(),w.end(),p.begin());
            Tree u;
            for (int j=0;j<N-3;++j) u[j]=split_image(t[j],p);
            sort(u.begin(),u.end());
            assert(u==t && !group.contains(p));
            group.insert(p);
        }
        assert(fact%group.size()==0);
        total+=fact/group.size();
        result.push_back({t,vector<Perm>(group.begin(),group.end())});
    };
    if (N%2==0) for (int i:by_size[N/2]) for (int j:by_size[N/2])
        if (i<=j) add({i,j});
    for (int a=1;a<=N/3;++a) for (int b=a;2*b<=N-a;++b) {
        int c=N-a-b;
        if (2*c>=N) continue;
        for (int i:by_size[a]) for (int j:by_size[b]) for (int k:by_size[c])
            if (i<=j && j<=k) add({i,j,k});
    }
    assert(total==ntrees);
    printf("shapes %zu labelled %lld\n",result.size(),total);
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

// Use a companion display minimizing the number of its cuts that
// violate the pivot. At an internal cut, either alternative resolution
// retaining all other cuts must still violate the pivot or fail some
// companion if it improves this minimum. See #1478, section 4.
using Moves = vector<pair<int,int>>;
Moves alternatives(const Tree& t) {
    Moves moves;
    for (int s=1;s<=leaves;++s) {
        int f=0, old=0;
        for (int v:t) if ((s&v) && (s&~v) && (v&~s)) {
            ++f; old=v;
        }
        if (f==1) moves.emplace_back(old,s);
    }
    assert(moves.size()==2*t.size());
    return moves;
}

// Only primary rows may supply private witnesses. Extra rows can
// restrict branching. Interchangeable candidates are credited with
// any improvement they can block, even via different representatives.
struct Search {
    const vector<Row>& rows;
    int n, words, goal;
    vector<Bits> support;
    vector<vector<Bits>> layer;
    vector<Row> guards;
    vector<unsigned> guardhits;
    uint64_t nodes=0;
    int deepest=0;
    Search(const vector<Row>& r, int width, int target):
        rows(r), n(int(r.size())), words((n+63)/64), goal(target),
        support(width,Bits(words)), layer(n+1), guardhits(width) {}

    bool run(const Column& p, const Moves& moves, const Tests& pass) {
        if (n<goal) return false;
        for (int i=0;i<n;++i) positions(rows[i],[&](int j){
            support[j][i/64] |= Word(1)<<(i%64);
        });
        vector<int> extra;
        for (auto [old,s]:moves) if (!allows(old,p) && allows(s,p)) extra.push_back(s);
        assert(extra.size()<32);
        guards.resize(extra.size(),Row{});
        map<Bits,int> done;
        Row idle{};
        for (int j=0;j<int(support.size());++j) {
            int count=0;
            for (Word w : support[j]) count+=popcount(w);
            if (count<goal-1 || count==n) continue;
            int k=done.emplace(support[j],j).first->second;
            idle[k/64]|=Word(1)<<(k%64);
            for (int g=0;g<int(extra.size());++g)
                if (!(pass[extra[g]][j/64]&(Word(1)<<(j%64)))) {
                    guards[g][k/64]|=Word(1)<<(k%64);
                    guardhits[k]|=1u<<g;
                }
        }
        layer[0].emplace_back(words,~Word(0));
        if (n%64) layer[0][0].back()=(Word(1)<<(n%64))-1;
        return branch(0,idle,n,(1u<<extra.size())-1);
    }
    bool branch(int d, Row idle, int free_count, unsigned missing) {
        ++nodes;
        deepest=max(deepest,d);
        if (free_count==0) return d>=goal && !missing;
        if (free_count+d<goal) return false;
        auto& cur=layer[d];
        auto& next=layer[d+1];
        if (next.empty()) next.assign(d+2,Bits(words));
        // Branch on the most constrained of the first few unhit rows.
        int limit=8, best=64*WIDTH+1;
        Row choice;
        for (unsigned g=missing;g;g&=g-1) {
            const Row& r=guards[countr_zero(g)];
            Row possible;
            for (int z=0;z<WIDTH;++z) possible[z]=idle[z]&r[z];
            int ct=count_bits(possible);
            if (!ct) return false;
            if (ct<best) { best=ct; choice=possible; }
        }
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
            if (remaining==free_count || d+1+remaining<goal) continue;
            bool valid=true;
            for (int j=d;j>=1 && valid;--j) {
                Word used=0;
                for (int w=0;w<words;++w)
                    used|=(next[j][w]=cur[j][w]&pass[w]);
                valid=used!=0;
            }
            if (valid && branch(d+1,idle,remaining,missing&~guardhits[64*z+i])) return true;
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
    auto reps=shapes();
    Classes pivots;
    Column c;
    make_columns(pivots,c,taxa,N-5,1);
    vector<Clusters> clusters;
    int h=0;
    for (const auto& [profile,cols] : pivots) {
        clusters.emplace_back(cols[0]);
        printf("type %d sizes",h);
        for (int k=1;k<int(profile.size());++k) printf(" %d",profile[k]);
        printf(" columns %zu trees %d\n",cols.size(),clusters.back().order.back().count);
        ++h;
    }
    printf("n %d mode %s setup %.3f\n",N,mode.c_str(),seconds());
    fflush(stdout);
    long long total_orbits=0, total_hits=0;
    uint64_t total_nodes=0;
    int job=0;
    for (const auto& sh : reps) {
        array<Row,leaves+1> pass{};
        auto moves=alternatives(sh.t);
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
                maxrows=max(maxrows,int(rows.size()));
                Search search(rows,width,goal);
                hits+=search.run(p,moves,pass);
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

## Appendix. `audit11.py`

SHA-256 of the LF-terminated file is `cb1a45f301dc2826650fafbb07377185f0e53a1ae7a3aa4ad785e67d8cf0ddd5`.

```python
# Independent census for Part I of narrow.md. Python 3.9+ and standard library.
#
# From this script's directory, use one of the following commands.
#   python audit11.py                   # g11-00.log through g11-17.log here
#   python audit11.py --census-only     # independent counts without log files
#   python audit11.py full.log          # stdout of one complete ./g11 weak run
# Multiple explicit paths also work if together they contain all 162 jobs.
# For example, to produce the 18 default logs from an existing ../g11 in sh,
#   for i in $(seq 0 17)
#   do
#       ../g11 weak $((9*i)) $((9*i+9)) > "$(printf 'g11-%02d.log' "$i")"
#   done
#
# Independent results include the tree and column census, trees per column,
# candidate widths and failing pivot orbits for every shape and profile.
# The cover search is not repeated. Its hits and nodes are checked only by
# reconciling the logged jobs and totals with the figures in the note.

import argparse
import re
from collections import Counter, defaultdict
from functools import cache
from itertools import combinations_with_replacement, permutations
from math import factorial, prod
from pathlib import Path

N = 11
STATES = 5
PROFILES = [
    sizes
    for k in range(2, STATES + 1)
    for sizes in combinations_with_replacement(range(2, N + 1), k)
    if sum(sizes) - k == N - STATES
]


@cache
def rooted(n):
    """Generate rooted full binary shapes on n leaves. A leaf is ()."""
    if n == 1:
        return {()}
    return {
        tuple(sorted((a, b)))
        for i in range(1, n)
        for a in rooted(i)
        for b in rooted(n - i)
    }


def unroot(t):
    # Attach one new leaf to the root. Every unrooted tree is obtained
    # since any leaf can be removed in the reverse operation. Peel leaves
    # in parallel to find the graph center, independent of leaf counts.
    graph = defaultdict(set)
    graph[0] = set()

    def visit(branch, parent):
        v = len(graph)
        graph[v].add(parent)
        graph[parent].add(v)
        for child in branch:
            visit(child, v)

    visit(t, 0)
    center = set(graph)
    while len(center) > 2:
        center -= {v for v in center if len(graph[v] & center) == 1}

    def rooted_at(v, avoid):
        return tuple(sorted(rooted_at(u, {v}) for u in graph[v] - avoid))

    if len(center) == 1:
        return rooted_at(next(iter(center)), set())
    # Insert a formal root halfway along a central edge.
    return tuple(sorted(rooted_at(v, center) for v in center))


@cache
def automorphisms(t):
    return prod(automorphisms(a) for a in t) * prod(
        factorial(n) for n in Counter(t).values()
    )


@cache
def child_cycles(t, ordered):
    # Root symmetries permute children with the same uncolored shape.
    # In the ordered calculation distinguish all leaf positions throughout.
    result = []
    for perm in permutations(range(len(t))):
        if any(t[i] != t[j] for i, j in enumerate(perm)):
            continue
        seen = set()
        cycles = []
        for i in perm:
            if i in seen:
                continue
            j, length = i, 0
            while j not in seen:
                seen.add(j)
                length += 1
                j = perm[j]
            cycles.append((t[i], length))
        result.append(cycles)
        if ordered:  # The identity is first.
            break
    return result


def census(trees, sizes):
    # Color 0 denotes all singleton gaps. Each other color is one block.
    # Only colors with equal target sizes can be interchanged.
    target = (N - sum(sizes),) + sizes
    identity = tuple(range(len(target)))
    colors = [
        (0,) + p
        for p in permutations(identity[1:])
        if tuple(target[i] for i in p) == sizes
    ]
    zero = (0,) * len(target)

    @cache
    def fits(v):
        return all(x <= y for x, y in zip(v, target))

    @cache
    def crosses(v):
        # A branch split is forbidden if two blocks straddle it.
        return sum(0 < v[i] < target[i] for i in identity[1:]) >= 2

    @cache
    def fixed(t, pi, ordered):
        # For each histogram in this branch, count colorings fixed by pi
        # and how many of them obey every split in the branch. When ordered
        # is false these colorings have been quotiented by tree symmetries.
        if not t:
            return {
                tuple(int(i == j) for i in identity): (1, 1)
                for j in identity if pi[j] == j and target[j]
            }

        totals, valid = Counter(), Counter()
        symmetries = child_cycles(t, ordered)
        # Burnside with a commuting action. The number of child-permutation
        # orbits fixed by pi is the average number of fixed tuples under
        # pi together with each admissible child permutation.
        for cycles in symmetries:
            pool = {zero: (1, 1)}
            for branch, length in cycles:
                # A length-L cycle takes one choice fixed by pi^L. Its L
                # successive images supply all child histograms in this cycle.
                power = identity
                for _ in range(length):
                    power = tuple(power[j] for j in pi)
                partial, good = Counter(), Counter()
                for w, (count, ok) in fixed(branch, power, ordered).items():
                    h = w
                    for _ in range(length - 1):
                        h = tuple(a + h[j] for a, j in zip(w, pi))
                    if not fits(h):
                        continue
                    for v, (q, d) in pool.items():
                        z = tuple(a + b for a, b in zip(h, v))
                        if fits(z):
                            partial[z] += count * q
                            good[z] += ok * d
                pool = {z: (partial[z], good[z]) for z in partial}
            for z, (count, ok) in pool.items():
                totals[z] += count
                if not crosses(z):
                    valid[z] += ok

        divisor = len(symmetries)
        assert all(x % divisor == 0 for x in (*totals.values(), *valid.values()))
        return {z: (totals[z] // divisor, valid[z] // divisor) for z in totals}

    ncolumns = factorial(N) // prod(factorial(x) for x in target) // len(colors)
    results = []
    for t in trees:
        total, displayed = fixed(t, identity, True)[target]
        assert total == ncolumns * len(colors) and displayed % len(colors) == 0
        # A second Burnside average removes the names of equal-size blocks.
        failures = 0
        for pi in colors:
            a, b = fixed(t, pi, False).get(target, (0, 0))
            failures += a - b
        assert failures % len(colors) == 0
        results.append((displayed // len(colors), failures // len(colors)))

    fixed.cache_clear()
    return ncolumns, results


def audit_logs(paths, header, signatures):
    jobs = {}
    nodes_by_profile = Counter()
    for path in paths:
        lines = path.read_text(encoding="utf-8").splitlines()
        assert lines[:len(header)] == header, f"{path} has a different census"
        assert lines[len(header)].startswith("n 11 mode weak setup "), path
        subtotal = [0, 0, 0]
        for line in lines[len(header) + 1:-1]:
            m = re.fullmatch(
                r"job (\d+) width (\d+) pivots (\d+) hits (\d+) rows \d+ "
                r"depth \d+ nodes (\d+) sec [\d.]+", line
            )
            assert m, (path, line)
            job, width, pivots, hits, nodes = map(int, m.groups())
            assert job not in jobs and hits == 0, (path, line)
            jobs[job] = (width, pivots)
            nodes_by_profile[job % len(PROFILES)] += nodes
            subtotal[0] += pivots
            subtotal[1] += hits
            subtotal[2] += nodes
        assert lines[-1] == "total pivots {} hits {} nodes {}".format(*subtotal), path

    k = len(PROFILES)
    assert set(jobs) == set(range(k * len(signatures)))
    # Compare whole shape records together without assuming the C++ order.
    logged = [[jobs[i * k + j] for j in range(k)] for i in range(len(signatures))]
    assert sorted(logged) == sorted(signatures)
    expected_nodes = [
        1075325, 182996, 23720, 211987302, 228434768,
        8570146, 89079908, 52650948, 8447340,
    ]
    assert [nodes_by_profile[j] for j in range(k)] == expected_nodes
    print(f"Matched {len(jobs)} jobs with {sum(nodes_by_profile.values()):,} "
          "logged search nodes and zero logged hits.")


def main():
    if not __debug__:
        raise RuntimeError("Run with Python assertions enabled.")
    parser = argparse.ArgumentParser(description="Check the eleven-label census.")
    parser.add_argument("--census-only", action="store_true")
    parser.add_argument("logs", nargs="*", type=Path)
    args = parser.parse_args()
    if args.census_only and args.logs:
        parser.error("Specify either --census-only or log files.")

    trees = sorted(set(map(unroot, rooted(N - 1))))
    weights = [factorial(N) // automorphisms(t) for t in trees]
    assert sum(weights) == prod(range(1, 2 * N - 4, 2))
    header = [f"shapes {len(trees)} labelled {sum(weights)}"]
    print(header[0])
    signatures = [[] for _ in trees]
    total_pivots = 0
    for j, sizes in enumerate(PROFILES):
        ncols, counts = census(trees, sizes)
        # Double count displayed tree-column pairs. All columns within a
        # profile are equivalent under permutations of taxon labels.
        pairs = sum(w * count[0] for w, count in zip(weights, counts))
        assert pairs % ncols == 0
        profile = " ".join(map(str, sizes))
        header.append(f"type {j} sizes {profile} columns {ncols} trees {pairs // ncols}")
        pivots = sum(p for w, p in counts)
        print(header[-1], "pivots", pivots)
        total_pivots += pivots
        for sig, (w, p) in zip(signatures, counts):
            previous = sig[-1][0] if sig else 0
            sig.append((previous + w, p))
    print(f"Counted {total_pivots:,} failing pivot orbits.")
    assert total_pivots == 379795
    if not args.census_only:
        paths = args.logs or [
            Path(__file__).with_name(f"g11-{i:02d}.log") for i in range(len(trees))
        ]
        audit_logs(paths, header, signatures)


if __name__ == "__main__":
    main()
```
