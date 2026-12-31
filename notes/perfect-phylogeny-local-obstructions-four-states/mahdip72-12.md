# Four ternaries at sixteen taxa

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

Suppose a finite family of complete characters with at most five states each has no display although every subfamily of at most seven characters displays. Minimize first the number of characters, then the number of taxa, then the total number of states. Write c for the number of characters with at least three nonsingleton states.

**Theorem.** This minimum cannot have eight characters on sixteen taxa with four characters having three nonsingleton states each and four having two.

The proof uses local structure at singleton labels followed by a finite calculation. It includes overlapping singleton sets and columns having fewer than five states. This is a restriction on a hypothetical counterexample for five states. It does not settle existence or change the four-state lower bound.

## Context and conventions

The earlier notes [R, desk 23511](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md), [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md), [desk 23526](https://github.com/mahdip72/left-to-solve-biology/blob/7e315a23e72a1e66ae298dee6b4244083fe68645/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-8.md) and [desk 23535](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md) restrict the minimum to eight characters on thirteen through sixteen taxa. On sixteen taxa, [desk 23627](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md) and [desk 23629](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md) leave four through six nonbinary columns. We study the case of four when none has more than three blocks. Only the preliminary lemmas cited below, including the seven-column result in desk 23629, are needed here. These arguments are subject to review.

Use **M** for Part M of R and **Part IV** for that of desk 23522. As there we use the work of 0thomas, greenpendulum, mettavector, Alex-Bouchet, the rooted tests of ururk in [PR 358](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/358) and the private merger method of TanmayPatil-1, [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478) §15. We do not assume the latter's seven-character arity result or five-state bound.

A block is a nonsingleton state. Each singleton is called a gap and has its own state. Each label is a gap in some column by M §1, and a private gap in one column if that is its only gap. A binary has two blocks, a ternary three. A display is a tree on the labels in which each column has disjoint hulls for its blocks. A block crosses a split when it meets both sides. A binary separates two labels if they lie in its two different blocks. A separator of a cell separates two of its labels. Every omission of one column or deletion of one label displays. In particular, the active incidence graph of any two columns, with edges for nonempty intersections of blocks, is a forest. See [Part A of the seventeen-taxon note](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-framework).

## Disjoint gaps with a private gap in each gapped ternary

Use the eight-column minimum, four ternaries and four binaries. First suppose that all ternary gap sets are disjoint and every ternary with a gap has a private one. Let X consist of labels active in every ternary, $n=|X|$, and Y be its complement. Call a label of Y marked when it has a binary gap. Let q count marked labels and P count private binary gaps. Every binary has a shared gap by [the gap bound](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#13-gap-count) and the [exclusion of gapless binaries](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#transferring-the-split-and-incidence-bounds-to-sixteen-labels). Each label has a gap. The binary slot count gives

$$
n+(n-P)+q\le12,\qquad P\le8,\qquad 8\le n\le10,\qquad q\le20-2n .
$$

Each marked member of Y is one of a pair of gaps in its ternary. At most one of that pair can be marked. Some ternary can have no gaps only for $n=10,q=0$, when the other three have two each. The search at $n=10$ also includes two one-gap and two two-gap ternaries.

A cell consists of all labels of X with a given complete ternary signature. A cell is regular if for every private binary gap in it, the whole cell consists of gaps of that binary. As justified below, any cell with a private label lies wholly in the gaps of its binary owner. The two private labels of any one owner in one cell need a separator outside all such paired owners. A binary separates at most one cell, since two distinct blocks of a distinguishing ternary cannot both cross its cut. Hence at most two cells have a private pair. If k cells occur, $k\ge P-2$. Each cell has size at most three unless it has no private member. There are at most $12-n-q$ nonprivate members in X, so size four is possible only at $n=8,q=0$. There are at most nine cells by the outline argument below.

## Why a whole cell belongs to its private owner

In the stated minimum the gap bounds and the [weak test at sixteen labels](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa) apply. In particular a binary gap with a companion in its complete cell, private to that binary, has a weakly passing assignment admitted at least three times. All other active members of that cell in the binary lie on the passing side. For the principal cuts and the order of the away blocks we use [Part III](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#iii-the-cuts-between-two-labels-of-one-cell) and the [three-ternary argument](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#mixed-cells).

Suppose $x$ is a private gap of binary $i$ with a cell companion $y$ active in $i$. First $i$ cannot separate a cell. It puts all active companions on the passing side. If it separated another cell, the block of a distinguishing ternary on $x,y$ would have to stay on one side, since a second block already crosses the cut. Thus $x$ could be assigned to the side of $y$ in all six joint omissions, contrary to the private merger bound of Part IV.

Take an omission denying the passing assignment and order the away groups along the path between $x,y$ as in the cited three-ternary argument. Its path argument is local to the retained columns. The union of the left sets of the conflict after reversing $i$ misses the root block of a ternary $N$. The principal columns are $i$ and binaries having a gap at $y$. If $l$ is the earliest of the latter and $G$ the union of the gap sets of $i,l$, the principal left sets together contain every label outside $G$, and this union meets at least three path intervals. Two principal columns have no direct contact between their required end sets in some interval $I$. Apart from $x,y$, only their at most four other gaps occur in this interval. Two distinct contacts used by the conflict are binary gaps in this interval. A retained intermediate left set $K$ has its weak right set missing the principal union. Both its column's root block and the root block of $N$ are contained in $G$. As in the cited argument put smaller away groups first when their projections differ. When two groups with largest block size four tie, prefer a group using only binary gaps.

For the retained intermediate away block K whose weak right set misses the principal union, its column H is ternary by $6+4+3<16$. Indeed the root and K use at most ten labels, leaving at least four for its other away block after allowing two gaps. In the tie of two fours the root block uses all six positions in G. K uses only binary gaps. At least $16-n-q\ge4$ labels have no binary gap and at most two are gaps of H. Thus the other away block contains at least one label without a binary gap, and the specified tie order leaves K unstrengthened. As in that proof H differs from the ternary N whose root block misses the conflict. The two distinct end contacts in I are binary gaps, so at least one is active in N since every gapped ternary in this case has a private gap. The two large away blocks of H and N meet since $16-6-4-4>0$. The third interval meeting the principal union then requires a common gap of H and N. This contradicts the hypotheses and proves regularity.

The [paired-owner proof](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-paired-owner-cannot-separate-another-private-pair) uses the following assignment bounds. With a companion, all strengthened conflicts for a passing assignment miss the cell and use no separator of that pair. Thus deletion of the companion and omission of a separator each force the other assignment. Its weak conflict must include the companion in its support. All ternary right sets contain the companion, so at most one noncut assignment can be ternary and $m\le5$. At least three omissions retain that conflict, permitting the passing assignment with any two other specified columns retained. These give precisely the bounds used there. Both paired owners have three gaps since each has a shared gap. In the reciprocal case an outside binary has at least thirteen active labels, still more than both three-gap sets combined. The rest of the relocation argument uses only these bounds and pair geometry.

## Mobility

* The [seven-column consequence](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#result-for-seven-columns) gives $3\le E(K)\le4-(3-2)-1=2$ if a ternary with a private gap forces the merger of any gap of another column, with at most three protected witnesses active in the forcing ternary. This contradiction gives the confinement test. If one block crosses a binary cut, no other block may contain both a binary gap and an active binary label. Protect the two crossing labels and that active label. For a forcing binary or a gapless ternary the same rule is used only for a private binary gap, by the five-omission bound.
* In a connected active incidence tree every display extension has only the observed pairs. Thus an opposite private gap in a leaf is impossible. For two ternaries the [double-star result](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#connected-ternary-pairs-at-sixteen-labels) applies. If a shared gap is at issue, both columns have private gaps, since a gapless ternary requires $n=10,q=0$. On each side at least one leaf supplies a repeated active contact. There are at most three sole contacts, so the same merger argument confines even the shared gap to the opposite center. This is why the generators may enforce center placement before Y is marked.
* The [two-link exclusion](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#two-active-binary-links) applies to a gapped ternary and a binary with disjoint gap sets even if that binary has several shared gaps. Its two ternary leaves already have active contacts, so confinement leaves them entirely active. Every original binary here has at least three states, as required in the split replacement.

## The outline and the two generators

In a display of the four ternaries, extend the three block hulls of each to a connected partition. Each contributes two cuts. If cuts coincide, subdivide their edge to give each its own edge, extending the partitions across the new vertices. Contract everything except the eight resulting cut edges. All nine vertices of the resulting tree have different full signatures. Indeed any intervening cut changes its coordinate and the equal-value parts are connected. Projecting to s coordinates gives exactly $2s+1$ signatures by the same argument, contracting all other edges.

The rooted tree recursion takes multisets of smaller rooted trees, ordering children by size and then by their rooted codes within a size. Minimizing the rooted encoding over all roots identifies unrooted shapes exactly. In the preorder numbering every parent precedes its children, so the bit path for an edge's parent is available when indexing its child. Each unordered pairing of the eight edges is tried by fixing the mate of the first remaining edge in turn. Restricting the bit paths to two specified edges gives the three components. The final normalization orders coordinates by their sorted state frequencies and values within a coordinate by their frequencies. It tries all permutations among ties, then minimizes the sorted rows. These are all permissible symmetries.

For comparison the rooted shape counts through nine vertices are $1,1,2,4,9,20,48,115,286$, obtained by $R=x\prod_{j\ge1}(1-x^j)^{-[x^j]R}$. Tree dissymmetry gives $286-(115+48+2\cdot20+4\cdot9)=47$ unrooted shapes. The raw count is $47\cdot105=4935$. The appendix checks the 632 normalized supports independently.

For each missing coordinate the seven projected triples give 1, 7 or 28 multisets when that coordinate has 0, 1 or 2 gaps. A chosen triple stores an arbitrary representative vertex in `where`. Only its contacts on observed coordinates are queried, so this choice loses no information. For each pair of coordinates, the contacts supplied by X and by the Y rows missing neither coordinate are exactly their active contacts. If all five outline contacts occur, both hubs and all opposite gap placements must satisfy the center test. Otherwise `miss` keeps exactly the incomplete subsets, including the case of a missing value. The mask intersections impose these tests simultaneously.

The array `contains` first requires every state missing from Y in the chosen support of X. After one copy at each chosen vertex, a state has two witnesses precisely if it is repeated in Y, repeated on that support, or present in both. Hence `need` is exactly the list requiring another copy. The multiset recursion `make` tries every remaining allocation in nondecreasing vertex order. Reusing its current index is intentional. Its extra-state mask suffices since every state already occurs once.

The following counts precede any pair or minimum-block-size test. In the first row the allocation count also precedes the `Rule` test.

| n and q | Ternary gap sizes up to permutation | Y choices per outline | All Y choices | Allocations of X per outline |
|---|---|---:|---:|---:|
| 8, 0 | 2222 | 614,656 | 388,462,592 | 11,385 |
| 8, positive | 2222 | 614,656 | 388,462,592 | 8,451 |
| 9, any | 2221 | 614,656 | 388,462,592 | 12,967 |
| 10, 0 | 2220 or 2211 | 318,304 | 201,168,128 | 10,665 |

The X counts are the coefficients of $x^n$ in $\sum_k\binom9k(x+\cdots+x^a)^k$ over the admitted support sizes. The respective lower bounds on k are 2, 3, 4 and 6, and the caps a are 4, 3, 3 and 3. These follow from the slot count, regularity and the paired-owner rule.

Both output signatures encode each actual coordinate by two bits, using 3 for a gap. The frequency sort only renames coordinates and values. Ties may retain duplicate representatives. Complete rows and incomplete rows are sorted separately. The duplicate tables check equality of the full 16 bytes, so hashing and clearing the cache can at worst cause extra work. A zero-filled record is impossible because Y is nonempty.

## The `project4` source-cell test

This extra argument is specific to $n=8,q=0$. Suppose binary i separates cell F and has a gap outside F. All $G_i$ are in X. For each coordinate where any such gap differs from F, its off-F block is entirely in $G_i$ by confinement. There can be only one off-F block of this kind in a coordinate. Each has at least two labels in a set of at most three. Two different such sets must be nested. Otherwise their intersection, their two differences and a member of F give four occupied corners in the two coordinates.

A smallest such set is consequently a whole nonsingleton cell distinct from F. Its labels agree in every coordinate, either on F's value or on the unique off-F value. Conversely any label of X agreeing with them belongs to this set. This proves the `other && !src` rejection. For any nonsingleton cell H contained in $G_i$ and different from F, every value of H differing from F is absent from Y. Those are exactly the bits `src[h] & ~src[j]`. The rule table takes the union for one set of separator choices and accepts if at least one such union avoids the Y values. Therefore the auxiliary pretest is necessary even though it discards the underlying binary identities. The ordered multiplicity list is determined by the numbers of cells of sizes two, three and four since their sum with the singletons is eight labels. At most four cells are nonsingletons, so the four-by-four bit indexing is sufficient.

## Both binary readers

1. `Patterns` first gives each marked Y label a nonempty binary owner mask, then does so for X. Every such Y incidence counts as shared. At an X step, after one incidence per remaining label, each extra incidence can satisfy at most two owners still needing a shared gap. This gives the rounded-up room test. All four owners must be met. With three slots per owner this already implies $P\le8$. The code's looser cap of nine is harmless. A cell containing a private label is required to lie entirely among that owner's gaps, in both processing directions. Thus the irregular-owner flags are empty throughout this use.
2. Permute binary columns and the labels inside each X cell. Choose a least sequence of integer owner masks in processing order. It is nondecreasing inside a cell. Among columns with identical earlier histories, a smaller index must be used first or swapping columns decreases the sequence. These arguments hold together and do not permute marked Y rows.
3. Two labels in a cell with comparable gap sets need a separator, or the more gapped one could be restored beside the other after deletion. For a private pair, exclude all paired owners as well. In both uses of `Ass`, follow a true assignment of separators. If an already fixed local cut covers the current pair, no new cut is needed. Otherwise its actual separator can be taken unused, since it can separate only this cell. Orient it on the pair and try every assignment of the other active members. Forgetting local orientations after this recursion only weakens the preliminary tests.
4. In `clean4b` the initial index picks a required pair and lists a pattern under every eligible gap set. It requires a separating option and the confinement of every other block which meets the gap set. Patterns with no required pair go directly to the search. Once reached, a pattern is tested without restricting the identity of its separator, so duplicate visits may be suppressed.
5. In `marked4` the q positions are abstract. `assign` chooses q distinct two-gap ternaries, one label from each. Ordering the chosen labels by their actual bit indices identifies them with the abstract positions. Every assignment of owner masks to those positions is already available in `Patterns`. There is no need to try their permutations again. The largest list has $\max_q\binom4q 2^q=32$ choices, safely below the 64-bit mask width. The subset map has $2^q\le16$ entries and is recomputed from its zero entry.
6. The `Book` trie indexes the necessary cell and gap-set pairs from the target lists. For target F, `link` joins a label to every off-F block containing it in a gapped ternary. If a gap lies in such a block, the whole block must be among the gaps. The X-only test is a subtest, then `expand` and `check` apply it to all gaps and require some option splitting the cell. The result is independent of the marked placement if the tested gap set is in X. The path intersections keep a common placement. An empty target list is tested at the trie root. The final search is unconditional on the path that first reached the pattern and placement, so its per-pattern `used` mask cannot suppress a distinct test.
7. In either menu, suppose one ternary block contains both a binary gap and an active label. By confinement all other blocks stay together on their active labels. With two such mixed blocks every block stays together. The backwards union loop maintains disjoint classes, so after merging the overlapping classes no previously disjoint class can newly intersect. Unjoined active labels are added as singletons. The menu fixes the last class on one side and tries all nonempty subsets of the rest, requiring two labels on either side. A gapless ternary is skipped here and the private-only test is deferred to `search`.
8. The four-contact ternary-binary case with both binary degrees two uses the two-link exclusion only for disjoint gaps and a gapped ternary. With degrees one and three, any ternary gap in the binary leaf would be forced. In `clean4b` every such gap is private. In `marked4` this is checked against the actual marks by `pin`. The extra test for a common completion crossing at most one block of each ternary is necessary since the four ternaries and that binary jointly display. Menus use the full actual gap mask as key, with the table number as generation counter. They do not depend on the remaining marks.
9. Two gaps of a ternary which agree everywhere else in the ternary table have comparable whole gap sets, since at least one is private. The preliminary mask and final `twogaps` test correctly require a binary separator. All X pair requirements are checked on the chosen options, using the union of possible separations only for as yet unchosen columns. Binary pairs are tested for four corners and private-gap confinement in both directions.
10. The graph on all labels except a chosen root, with a
    clique on each block avoiding the root, must be connected.
    Otherwise the displays on its components with the root
    adjoined glue at the root. The fixed-point loop tests
    this for every root.
11. `CSP` gives each ternary every gap assignment and three
    choices of the two terminal blocks. An absent gap merely
    repeats options. Each binary supplies each completion
    of its active cut, padded by the empty cut. Compatibility
    of all full splits is exactly the empty-corner test on
    every pair. Orient away from a label and nest the far
    sides to build the tree. Conversely a display supplies
    the cuts by extension to connected partitions. The 27
    and 8 option maxima fit the unsigned masks, and all eight
    omissions are checked after a negative full test. A
    positive full display or a negative omission excludes
    the candidate. Only the counter `left` represents
    unresolved cases.

### Results for disjoint gaps with a private gap in every gapped ternary

With Python 3.10 or later, GCC 13.3 and Linux, leave assertions enabled. The complete sources appear in the appendix. We kept the binary streams in lossless gzip files between producer and reader. A direct pipe in Bash has the same effect. To save the streams, pipe through gzip with the options `-1 -n` and feed the reader with `gzip -dc`. Hash the uncompressed bytes.

```sh
set -euo pipefail
for src in project4 disjoint4 clean4b marked4
do
    g++ -std=c++20 -O3 -march=native -Wall -Wextra -Wpedantic "$src.cpp" -o "$src"
done
python3 -I -B outlines.py 4 > outlines4.txt
sha256sum outlines4.txt
./project4 0 632 all emit < outlines4.txt | ./clean4b
for n in 8 9 10
do
    ./disjoint4 "$n" < outlines4.txt | ./marked4 "$n"
done
```

The SHA-256 of the 632-line outline input, with LF line endings, is `d93fe08a4daae4722439d80ca79501f1104e3f82e802246b38d2c05881dfd72a`.

Each program reading a binary stream consumes complete records of sixteen bytes, using the following full ranges. The final record count must agree with the producer. The counters count visits and need not be counts of isomorphism classes.

| n | q | Records | Gap patterns visited | Passed preliminary tests | Full assignments tested | Connected | Display | Failed omission | Left |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 8 | 0 | 4,775,348 | 996,239,406 | 167,528,554 | 267,678,535 | 14,182 | 10,536 | 3,646 | 0 |
| 8 | 1–4 | 28,222,702 | 1,166,513,913 | 189,969,356 | 346,717,148 | 54,490 | 44,550 | 9,940 | 0 |
| 9 | 0–2 | 31,987,868 | 3,529,939 | 1,307,459 | 5,681,276 | 0 | 0 | 0 | 0 |
| 10 | 0 | 5,519,752 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

`project4` needs four arguments after the executable to emit records. The first two select a half-open range. The remaining arguments are detected by their presence. Every emitting run disables the experimental connectivity and six-cell filters. Shorter commands emit no records. The per-rule totals and the reader's final table count check the stream length. The `sized` and second per-k diagnostics of `project4` are never incremented. In contrast `disjoint4` updates them. It also asserts that it read 632 outlines. `marked4` defaults to q ranges 1 through 4, 0 through 2, and just 0 for n of 8, 9 and 10 respectively. Reader ranges are also half-open. When splitting streams or ranges, compare coverage, producer exit status, record counts and the sum of the readers' `left` counts. A zero final counter on an empty stream alone would not establish coverage.

In the appendix the three sources project4.cpp, clean4b.cpp and marked4.cpp have spaces on two otherwise empty lines removed. The digests beside the sources use the published form.

The four uncompressed stream SHA-256 values, in table order, are

    802272951b8598ccdc9108227226a51474e5d7c8dd474e2d70487c69883a0e47
    e7e9d0e844a341d7080c0719f31c81a1cf5df2f6e0b9da64737578db7e3ef251
    44c6e42dad40d18f8d9b18326edb807e9fa6f3b737631727bba9cc3a632cd78f
    feb022f3054d57e7a8af2c86552d74ee428f9025630b700924a9f6c49c36751c

When replaying on another standard library, ties in the frequency sorts can change the representatives and order. The tests compare full records, so any extra duplicates do not affect the conclusion. The last three record counts can be compared with the producers directly. For the first row the ten emitted counts by rule are 828438, 35811, 302114, 755174, 303393, 146972, 1340987, 1058612, 3847 and 0. In the last row no consistent choice of the necessary separators and gaps even reaches the full binary menus. In all rows, every connected completed family either displays or already fails on deleting a column. This completes the first case of the theorem.

## The remaining four-ternary profiles

Keep the same notation, allowing the ternary gap sets to intersect and a gapped ternary to have no private gap. We call a member of Y **marked** if some binary has a gap there. As before $8\le n\le10$, $2n+q-12\le P\le8$ and $q\le20-2n$. There are two outstanding possibilities.

* With disjoint ternary gap sets, some ternary has a nonempty gap set consisting entirely of marked labels. For $n=8$ this requires $q\ge2$. At $n=9$ we need $q\ge1$, and at $n=10$ it is impossible.
* With a common gap of two ternaries we have $n=9$ or $n=10$. At $n=9$ all ternaries have two gaps and exactly one label is a gap of two of them. At $n=10$ we include all incidences with union of size six.

In all of these cases $P\ge6$. We give the structural changes first, then the finite calculation.

### Irregular cells

Call a complete cell **regular** if for each private binary gap in it the entire cell consists of gaps of that binary. Call a cell **mixed** if it has private gaps of two distinct owners. For a cell failing regularity take a private gap $x$ of $i$ and a member $y$ active in $i$. As in the argument on the path between these labels, $i$ cannot separate any cell. That argument up to the absence of strengthening did not require any disjointness or privacy of ternary gaps. In particular the two ternaries $H,N$ there are distinct. Their root blocks $H_x,N_x$ are confined to $G_i\cup G_l$, where $G_j$ denotes the gaps of a binary $j$, and $l$ is a binary owner of $y$. Moreover $H_x\setminus N_x$ meets the conflict.

Write $a,b$ for the distinct principal columns defining the short interval. They are drawn from $i$ and the binary owners of $y$. Both end contacts are outside $N_x$ and different from $x,y$. One is a gap in $a$ active in $b$, the other a gap in $b$ active in $a$. The interval uses only the at most four labels in $(G_a\cup G_b)\setminus\{x,y\}$. Here and in the following argument this refers to the off-path labels of the interval. There are two possibilities.

1. If $H,N$ have disjoint gap sets, the retained $H$ block $K$ is exactly the pair of gaps of $N$. Indeed any member of the conflict in this interval active in $N$ puts an away block of $N$ here, forcing a common gap by the third-interval argument. Thus both end contacts are the members of $K$, and both are marked.
2. If they have a common gap, at least one member of $K$ is active in $N$, so each column has an away block in this interval. The union of these two away blocks therefore has size at most four and lies in $G_a\cup G_b$.

The cell has at most five labels because $H_x$ has an extra member and at most six labels. This bound includes regular cells by containment in one binary's gaps or the bound on the number of nonprivate complete labels.

If $x,y$ are both private with different owners, the two principal columns are just those owners. Both roots and the indicated interval blocks together fit into six gaps. In particular the cell has size at most three, and a third private owner cannot occur in it. Any cell contains at most three private labels, since a binary has at most two private gaps. In addition, if $P\ge7$, no mixed cell contains three private labels. To see this, every binary then has a private gap. The two owners of the mixed cell cannot separate any cell. Each other binary has a private gap outside the union of the first two gap sets, so that label belongs to the third block of $H$, outside both $H_x$ and $K$. This third block has at least eight labels since the other two fit in six gaps. A separation of the mixed cell would cross $H_x$, forcing the private gap by its active companion in the third block. So no binary separates the mixed cell. Three private labels would include a private pair of one owner, which needs a separator.

At least three cells occur. Otherwise the six required private gaps would be in two mixed triples. Each contains a private pair and requires a distinct separator. At least three distinct binaries own the six gaps, all unavailable as separators. This is impossible.

## A split with a single undecided label

Keep the eight-column minimum at sixteen labels as in [desk 23629](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md). Assume each column has at least three states. A **block** is a nonsingleton and a **gap** a singleton. An omission deletes one column. A full split with both sides of size at least two can be admitted in at most six omissions, by Part IV of desk 23522.

Let $L,D,\{x\}$ partition the labels, with at least two in each of $L,D$. Let $S$ be the column with those three states. Suppose the following hold for columns $T,U$.

* Every omission retaining both admits $S$.
* Except for a set $W$ of labels active in both $T,U$, every deletion of a single label admits the resulting restriction of $S$.

Write $b$ for the sum, over the six other columns, of the numbers of blocks in excess of two. Let $\lambda$ count labels other than $x$ whose gaps are confined to $T,U$. By the singleton cover each such label has at least one gap.

### When the split is admitted

In either of the following circumstances the six other columns together with $S$ display.

1. $|W|\le3$ and $b-\lambda\le2$.
2. $|W|\le4$ and $b-\lambda\le0$.

Indeed every six of these seven columns display. In a taxon-minimal incompatible restriction $K$, only members of $W$ could have been discarded. Each discarded label had a gap among the six retained original columns. Consequently

$$
E(K)+e(K)\le 6\cdot5+3-14-16=3 .
$$

Here $E$ counts excess blocks over two per column and $e$ gap incidences over one per surviving label. Each of the $\lambda$ labels survives without any inherited gap, and therefore must gain one from a block becoming a singleton. Distinct such labels cost distinct blocks. Hence $E(K)\le b-\lambda$. The first case contradicts the seven-column result of the note on few nonbinary columns, since at least thirteen labels survive. The second leaves an all-binary obstruction on at least twelve labels, excluded by M §16. The gap count at that size still guarantees a private gap.

If $T$ has at least four states, replace just $T$ by $S$ in the original family. Every omission now displays, by the preceding conclusion and the hypothesis on joint omissions. By state minimality the replacement displays. Equivalently the original omission of $T$ admits $S$. The same reasoning applies to $U$. Thus if both have at least four states, all eight omissions admit $S$.

### Moving the undecided label

Assume all eight omissions admit $S$. Each then admits one of the two full splits

$$
(L+x)\mid D,\qquad L\mid(D+x).
$$

Indeed an edge separating the two block hulls places $x$ on some side. Call a split allowed if no column has two blocks crossing it. Both full splits are allowed. Otherwise one would occur only at the omission of a blocking column, so the other would be admitted at least seven times.

Say a block spans if it contains labels of both $L$ and $D$. In a column active at $x$, only the block of $x$ can span. Any other spanning block would block one of the two full splits together with the block of $x$. In a column having a gap at $x$, at most one block spans.

**Both sides need competition.** For each of $L,D$, some column with a gap at $x$ has both a spanning block and a different block on that side. The same column may supply the competition on both sides.

To prove this, suppose there is no such column for $D$. Take any omission admitting $L\mid(D+x)$. On its $L$ side retain the attachment of the cut edge as a marker. On the other side take the restriction to $D+x$, using $x$ as marker. Join the marker edges at a new vertex with a third edge to leaf $x$. This gives a display admitting $(L+x)\mid D$, as follows.

* In columns active at $x$, all connections to the new leaf use on $L$ the old paths toward the exterior and on $D$ the paths to the old $x$. All other blocks are confined to a side.
* In columns with a gap at $x$ and no spanning block, nothing has to be connected across. If there is a spanning block it can still reach the old attachment on $L$. In $D$ no other block competes with its paths to the new attachment. Singleton leaves cannot obstruct these paths.

Thus the first full split is admitted in every omission, contrary to the cap. Reversing the sides proves the other assertion. In particular, if only one column with a gap at $x$ can span and this column is binary, the hypotheses are impossible.

### Application to a connected pair

Suppose two ternaries $T,U$ with at least one gap each have a connected block incidence graph. It is a tree with five occupied intersections. Let $B$ be a vertex of degree two on the $T$ side. Suppose precisely one gap $x$ of $U$ is either in $B$ or also a gap of $T$. Label the two branches of the incidence tree at $B$ by $L,D$. Every label except $x$ is assigned to a definite branch by its active blocks other than $B$. Both branches contain a full $U$ block.

The extended connected partitions in any joint display give five regions after the four cuts. They realize the five occupied intersections, so all four edges are distinct, and no other pair of values occurs. Inside $B$ the two regions are adjacent. The edge between these regions separates the two branches, giving the stated partial split. This remains true on deleting any one label except possibly a sole witness of an occupied intersection. Indeed all five intersections still occur otherwise, and any block that has shrunk to a singleton can retain its name in the connected partition. The assertion also holds on deleting $x$.

For four ternaries and four binaries, $b=2$. Thus two repeated intersections suffice, as does one repeated intersection when $\lambda\ge2$. The competition condition now applies.

1. If $T,U$ have disjoint gaps, $U$ has no spanning block. The gap $x$ must be shared with at least two further columns, unless one further nonbinary column with this gap both spans and has other blocks in the two different branches. In particular, when the four ternaries have pairwise disjoint gaps, $x$ belongs to the gaps of at least two binaries.
2. If $x$ is common to $T,U$ and private to the pair, the only possible spanning block in its gap columns is $B$. Thus the two other blocks of $T$ must lie in different branches. One branch contains the other degree-two vertex of $T$. The leaf of $T$ must lie in the opposite branch.

### Incidence filters in the remaining profiles

For clarity, a ternary is **strong** here if it has a private gap. Its blocks obey confinement for arbitrary binary gaps, by the seven-column argument. For every other ternary the same argument with the private merger cap suffices for private binary gaps. These statements do not require the ternary gaps to be disjoint.

Call a pair of ternaries saturated if its active incidence graph is connected. There are five occupied intersections in a saturated pair. A contact is repeated if its intersection contains at least two labels, counted on the whole set. Retain the following necessary tests.

1. In every saturated pair $T,U$ a leaf in $T$ contains no private gap of $U$. With at least two repeated contacts and $T$ strong it contains no $U$ gap at all. For the latter, the placement in the unique neighboring block is forced after any single deletion apart from the gap itself and at most three sole witnesses. Use the seven-column consequence as in the disjoint calculation.
2. For disjoint $T,U$, each with either no gaps or a private gap, the double-star result applies. If neither has a shared gap, this gives center placement directly. If both have a private gap and some gap is shared, both have a leaf supplying a repeated contact and item 1 gives center placement for all their gaps. If one has no gaps here, then $n=10,q=0$, all three remaining ternaries have two gaps and these gap sets must be disjoint to cover Y. So there is no overlooked case with a gapless ternary and a shared ternary gap.
3. For a saturated disjoint pair, a degree-two vertex without an opposite gap gives a full split. This is impossible if two contacts are repeated, by the cost and marked-side bounds of desk 23629. If just one is repeated, it is still impossible with two private gaps of the pair. A minimal obstruction after replacement retains at least twelve labels. The two uncovered private gaps cost both remaining excess blocks, leaving only binaries, impossible by M §16. There is always some repeated contact since at least twelve labels are active in both.
4. We use the partial split argument above when at least two contacts are repeated and both columns have a gap. For a disjoint pair with degrees $2,2,1$ on the $T$ side, both $U$ gaps must then occur, one in each degree-two vertex, by item 3. Every such $U$ gap occurring in no other ternary therefore needs at least two binary co-owners. If there are $u$ such gaps, they must be marked, and $n+q+u\le12$.
5. With exactly one common gap $x$, private to the pair, each degree-two vertex with no opposite gap besides the undecided $x$ must have no leaf neighbor. Indeed, if it had one, both other blocks of its own column would be in the other branch. On a side with degrees $2,2,1$, exactly one such vacancy is necessary. There is at most one remaining opposite gap, and there cannot be two vacancies since a leaf on the opposite side is adjacent to a degree-two vertex. Here too we apply this test only with at least two repeated contacts.

## Projecting the remaining cases

The program `rare4.cpp` uses the same 632 outlines. The arguments are $n$, an indicator of the presence of a common ternary gap, and optionally a half-open interval of zero-based outline numbers. We give details of the coverage because the records sent to the reader have already passed necessary tests.

### Placement of the incomplete rows

1. Give each member of Y a nonempty mask of its missing coordinates, in nondecreasing mask order. Each coordinate has at most two gaps. The unused space for incidences beyond one per remaining row limits the mask weight. A mask of weight four would require at least three excess incidences, but at most $8-(16-n)\le2$ are available. With no common gap the masks have weight one.
2. For a row missing $r$ coordinates, project the outline onto the others. There are $9-2r$ distinct choices. Use every multiset of these choices among rows of identical mask. Retain one outline index representing each projection. That index is queried only in coordinates observed in the row. These choices supply all Y tables. The binary marks are chosen independently as subsets of positions, so even when the missing masks are identical the row ordering does not identify different required assignments of marks.
3. `Live` uses two words to track the subsets of marked Y rows, of size at most $20-2n$. In the disjoint case require some nonempty gap set entirely marked. At $n=8$ this leaves $4+24+54=82$ subsets of respective sizes 2, 3 and 4. At $n=9$ there are at most $1+7+21=29$ possibilities and at $n=10$ just the empty set. A Y row that is already a shared gap of two ternaries can also be marked.
4. Each $T,U$ uses five outline edges. The code computes the contacts of rows missing neither of these coordinates. These are the Y contacts. After combining with those of the support of X, apply the incidence filters exactly when all five are present. When no choice of marks can pass, `miss` keeps precisely those supports with an incomplete set of contacts. Otherwise intersect the allowed mark sets for the applicable pairs.
5. The weaker tests use the support before multiplicities. A contact is known repeated already if witnessed by two Y rows, two different X support rows, or one of each. Further repeated contacts can be detected from the mask of support rows used more than once. The separate masks for the stronger tests are applied when at least two contacts are repeated. In the common-gap test the only time a vacancy demands an extra owner of the common gap is when the opposite leaf test in item 5 of the incidence filters fails. When the same label is also missing in a third ternary, that test is skipped.

### Size and separator tests

Assign multiplicities from one to five to a chosen support of three to nine outline vertices, with total $n$. Check that every ternary block has size at least two. The bit sets of unmet and repeated values are used as in the first calculation. The sorted order used for the next steps is by nonincreasing multiplicity.

As in the first calculation, run the binary owner masks and the local separator recursion first on abstract cells. Try each admissible $q$ with $q$ additional marked positions. Give every member of X and each of these positions a nonempty owner mask. Each binary owns at most three gaps and needs a shared one. The first use and within-cell order conditions are the same simultaneous symmetry conditions. Additional owners in X or owners at the marked positions give exactly the shared binary gap incidences. Neither this stage nor the reader assumes that every binary actually uses three gaps.

The following relaxations depend only on the sizes.

* Mark a cell irregular if some private member's binary has an active companion within that cell. Initially permit irregularity and mixing in every cell, subject to the size bounds above. Each such binary is unavailable as a separator of any cell. A binary with a private pair is unavailable for separating any private pair. Therefore the sum of the number of paired owners and the size of the union of these two sets of unavailable owners is at most four. Apply the comparable-mask copying test to all pairs in each cell. Use `Ass` to assign their required separators, keeping the target cell of each chosen separator. If a pair is covered by a previous cut the recursion need not assign another cut at that step.
* In each cell of a regular family there are at most two private labels, at most one unless a private pair occurs, and zero if the cell has size above three. Therefore in this case the capacity computed by `standard` must reach $2n+q-12$. This restricted list is used only if no irregularity is possible. It suffices for this test to take a lower bound on $q$, since the capacity requirement increases with $q$.

For a separator $i$ targeting cell $F$, take a private gap of $i$ at $z$. For each ternary in which $z$ differs from $F$, the block of $z$ is confined to $G_i$ by the crossing of the block of $F$. Check this first in X. If $i$ has no gap in Y, this block must already have size at least two in X and be absent from Y. If $i$ has one or two gaps in Y it can meet at most that many Y rows. These give the masks `zero`, `one` and `two` in `compile`. A separator without a private gap imposes none of these tests. In combining entries with the same necessary conditions one may keep only a representative. The entire binary search is done again by the reader.

For irregularity the preliminary tests are as follows.

* If the auxiliary $H,N$ share a gap, both their root and interval blocks contain only labels with binary gaps. Thus all active unmarked Y rows in each of $H,N$ must be in one single block of that column. Test for such a pair. If they have disjoint gaps, the two gaps of $N$ must both be marked and form a whole block of $H$, without an X member. Check that their $H$ value occurs exactly twice in Y and is absent from the support.
* For a precise test on a repeated cell, `imask` tries each possible ordered $H,N$. Require an $H$ root member outside the $N$ root and a root union of size at most six. In the disjoint case require an $H$ away block equal to the gaps of $N$. In the common case use an away block from each, of combined union size at most four. There must be an admissible placement of marks covering all Y rows of these root and interval blocks. For mixing require that the roots and interval blocks together fit in six labels. A member of the abstract size and separator list must be possible with the indicated irregular cells and mixed cells. Allowing different tests to use different placements only enlarges the list.

The projected records are compressed by renaming values, sorting and testing full equality as before. They contain neither marks nor binary columns.

### Speeding up the case with nine complete labels and a common gap

`ninefast.cpp` implements the same projection for this case alone. It records possible root data once per choice of Y rows. For an ordered pair $H,N$ having a common gap, each of the two columns has five active Y members. At least three of them are unmarked, since $q\le2$. All unmarked active members must belong to the same large block. Thus there is exactly one possible large block, the unique block with at least three Y members, if it exists. The proposed root of a cell fixes the other away block as well. Mark every active Y member off the large block in each of $H,N$. In the disjoint alternative the two marks are exhausted by the two gaps of $N$, and both roots are empty on Y. In both alternatives the precomputed list also records the mask of these required marks. Only an outline vertex used more than once can supply the repeated cell. Adding the complete labels and testing the same cardinalities then gives exactly the same irregularity checks. This changes when a size test can be made, so the earlier diagnostic counts need not agree.

### Reading the projected records

`detail4.cpp` again sorts the cells by size. The reader discards the producer's intermediate data. For each table it builds a new list of irregularity possibilities, assigns all possible mark sets for each $q$, and enumerates binary gap patterns again.

1. `Local::prepare` tries the same root and interval sets without knowing the marks. They may use at most $20-2n$ members of Y. For each repeated cell, remember whether irregularity and mixing remain possible. To bound the number of private members, allow two at most in any ordinary cell, three if mixed, and none in a cell of size above three without an irregular option. Independently, at most one per eligible cell plus one per potentially mixed cell plus two for paired owners is possible. Use the cell size itself as an upper bound in either calculation when applicable. Both totals have to reach the lower bound on $P$ for the smallest $q$ under consideration.
2. Use the owner masks and local separation procedure above, indexed by the permitted irregular and mixed cells. The union of all binary gaps is X together with the $q$ marked positions. Translate the latter in increasing bit order to each choice of marked labels. The largest placement count for fixed $q$ is 54, fitting in a 64-bit word. This new enumeration does not need to repeat the saturated-pair filters.
3. Each separator required by the local recursion contributes its target, gap mask and private-gap mask to the search tree of `Book`. For a gap at a coordinate value off the target, require the entire block to be in the separator's gaps if the gap is private or the coordinate is strong. A path keeps precisely the placements satisfying all such tests. All further checks at a leaf are independent of the path, so a pattern and placement found along two paths need only be tested once.
4. In `Local::consistent`, for each private member of an irregular cell and every companion active in its owner, check for the two root blocks in the gaps of that owner and some owner of the companion. Require that two distinct principal columns as above cover the interval blocks and that each has an available end contact, active in the other, outside $x,y,N_x$. For the disjoint alternative the end contacts must be in the pair of gaps of $N$ itself.
5. The binary menus now join forced classes using **all** binary gaps in a strong ternary and **only private** ones in other ternaries. The two-link test is applied only to a strong ternary with gaps disjoint from those of the binary. A gap in a ternary is private precisely when it is neither in the union of the pairwise intersections of ternary gap sets nor marked in Y. Use this for the leaf test. The cache at a binary gap mask is stamped with the table number, its private gaps and the set of strong ternaries. Two identical gap masks in the same pattern have no private members and the same stamp.
6. In addition to required X separations, for each $a$ in Y consider every $b\ne a$ that agrees wherever $a$ is active in the ternaries. If every binary gap of $b$ is a gap of $a$ as well, some binary must separate these two labels, by the copying argument. Test this on the chosen cuts. The remaining checks of pair compatibility, confinement in binary pairs, connectivity, display and omission failure are as for the first calculation. Each distinct pattern and placement that passes these tests is tried in full once.

### Results for the remaining profiles

Here is an independent count of the raw choices for Y. Give a Y label with missing-coordinate set $S$ one of its $9-2|S|$ projected signatures. With $m(S)$ such labels we take an unordered multiset, contributing $\binom{8-2|S|+m(S)}{m(S)}$. Multiply over the nonempty sets, then sum over $m$ with total $16-n$ and degree at most two in each coordinate. For $n=10$ the common-gap choices have one double, two doubles or one triple. These contribute 905,520, 662,235 and 115,248 per outline. The following totals agree with the producers before filtering.

| n | Common gap | q | Missing-set multisets | Y choices per outline | Over 632 outlines |
|---|---|---|---:|---:|---:|
| 8 | no | 2–4 | 1 | 614,656 | 388,462,592 |
| 9 | no | 1–2 | 4 | 614,656 | 388,462,592 |
| 9 | yes | 0–2 | 6 | 1,152,480 | 728,367,360 |
| 10 | yes | 0 | 49 | 1,683,003 | 1,063,657,896 |

Use the same outlines and build settings as before. Index ranges below are half-open. The flag following $n$ is one for a common gap. Each fresh stream is read from the beginning with the default mark range.

```sh
set -euo pipefail
for src in rare4 ninefast detail4
do
    g++ -std=c++20 -O3 -march=native -Wall -Wextra -Wpedantic "$src.cpp" -o "$src"
done
replay() {
    local n=$1 common=$2 start=$3 end=$4 program=$5 m=$6
    local file="stream-$n-$common-$start.bin.gz"
    "./$program" "$n" "$common" "$start" "$end" < outlines4.txt | gzip -1 -n > "$file"
    test "$(gzip -dc "$file" | wc -c)" -eq "$((16*m))"
    gzip -dc "$file" | sha256sum
    gzip -dc "$file" | ./detail4 "$n"
}
replay 8 0 0 632 rare4 2769532
replay 9 0 0 632 rare4 95256
replay 9 1 0 158 rare4 5860164
replay 9 1 158 316 ninefast 3586565
replay 9 1 316 474 ninefast 5304478
replay 9 1 474 632 ninefast 4554094
replay 10 1 0 632 rare4 9851
```

Check that each producer reached the upper endpoint and gave the indicated number $m$ of records. Check the reader's final index and table count against $m$ too, as clean EOF alone would not exclude a short stream. If changing the build environment changes the order or duplicate count, use the actual producer count and check the same coverage. No reader range may stop early.

| n | Common gap | Outlines | Producer | Records | Patterns | Preliminary passes | Tested | Connected | Display | Failed omission | Left |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 8 | no | 0–632 | `rare4` | 2,769,532 | 1,881,875,874 | 7,064,065 | 36,271,784 | 827,865 | 164,929 | 662,936 | 0 |
| 9 | no | 0–632 | `rare4` | 95,256 | 1,955,294 | 26,542 | 72,960 | 0 | 0 | 0 | 0 |
| 9 | yes | 0–158 | `rare4` | 5,860,164 | 5,960,650 | 3,002,303 | 13,982,565 | 0 | 0 | 0 | 0 |
| 9 | yes | 158–316 | `ninefast` | 3,586,565 | 32,344,659 | 1,542,350 | 7,106,489 | 16,240 | 2,164 | 14,076 | 0 |
| 9 | yes | 316–474 | `ninefast` | 5,304,478 | 44,321,705 | 2,927,060 | 14,330,286 | 6,252 | 0 | 6,252 | 0 |
| 9 | yes | 474–632 | `ninefast` | 4,554,094 | 19,290,005 | 2,301,755 | 9,362,425 | 7,476 | 1,164 | 6,312 | 0 |
| 10 | yes | 0–632 | `rare4` | 9,851 | 47,889 | 7,333 | 178,469 | 0 | 0 | 0 | 0 |

Uncompressed stream SHA-256 values, in order, are

    9acdf21575e15699a076698fb48089899bfa100824bfe7c10583d67ea820e7ad
    47b83cef3f2e84cc3fddbde879cccf14869dfa7d7939f424295d4f1cf0fb2e11
    2af496226ed9392296be5b1daf3248df203313bda574501ca4f36b429a1280e4
    0d78dc547941de279dcc2b1d154481b6d853f9ce5c2affd1e5217bf9b70e80e8
    e0fef60a410a5e5fd01acb03fb0ad4b7ad48c0e847bb9c498b8be95d69ff3947
    dbcae714620c39374c544b52dad96529987e526e2ac9e1ea5f646ff62a8e56bd
    8c0ff68c2739ed826680719629ddc8f354b1159f14339be13296b0e25527ffd7

As a comparison on the common-gap case, for the single outline in $[23,24)$ at $n=9$, both producers emitted the same 468,873 records, with SHA-256 `b685d5bfff04a985dc9c04ebb60c605b9133cb54f05a797180cb423261fb6c83`.

Across the two calculations, 92,685,610 projected records gave 701,381,937 tested full assignments and 926,505 visits passing connectivity. In 223,343 visits all columns displayed. In the other 703,162, deleting one column already left a family without a display. No visit meets the conditions of the minimum. This proves the theorem.

### A second test of the tree decisions

The optional `audit_four.py` instruments all three readers. It checks the decisive query at each connected visit with a separate tree algorithm. For a full display it checks all eight columns. For the other visits it checks the seven remaining columns at the first failed omission. This check uses the same enumerated assignments, so it tests the tree decisions only.

Root a binary tree at the edge to label 15, numbering from zero. For each nonempty subset of the other fifteen labels test the edge separating the subset. For every character at most one block may meet both sides. This is necessary and sufficient when imposed on every edge. Two subtrees joining disjoint sets of leaves that intersect in a binary tree share an edge, since at a common internal vertex each uses at least two of the three incident edges. A displaying tree can always be resolved to a binary one. A singleton subset is feasible. A larger subset is feasible precisely when its edge passes and it divides into two feasible nonempty subsets. Test all divisions by fixing the least label in one child. The top subset contains all fifteen other labels.

```sh
python3 -I -B audit_four.py clean4b marked4 detail4
```

Use the corresponding reader with suffix `audit` on the first two streams of the first table of results and on the first, fourth, fifth and sixth streams of the second table. These are all streams with connected visits. No pause file should be present. Each diagnostic gives eight counts in omission order and then the count of full displays.

    1974 832 360 480 0 0 0 0 10536
    1040 714 506 7680 0 0 0 0 44550
    541530 85106 36300 0 0 0 0 0 164929
    11362 234 2480 0 0 0 0 0 2164
    4892 1288 72 0 0 0 0 0 0
    6264 48 0 0 0 0 0 0 1164

The two methods agree on all 926,505 decisions. In particular, the first four positions account for all 703,162 failed omissions. No binary omission was needed.

## Appendix. Independent count of the 632 outlines

Join two of the nine rows if they differ in exactly one coordinate, coloring the edge by that coordinate. Two vertices are joined exactly when their path in an outline tree uses just one color. Thus a color contributes either two nonincident edges or a triangle. Replace each triangle by a three-vertex hyperedge. The incidence graph is a tree. Conversely any such tree expands to an outline by choosing a two-edge path inside each triangle. The rows, up to block renaming, are recovered by deleting all edges of one color at a time and assigning one state per component. This proves the correspondence, including symmetries.

Here is a small fixed-point count. Let a color have weight $x_i$ on an ordinary edge, $x_i^2$ on a triangle. Work modulo all $x_i^3$ and initially allow smaller degrees. Rows are unlabeled. For a permutation $\sigma$ of the four colors let $A=A_\sigma(X)$ count the row-rooted isomorphism classes fixed by that permutation, including a lone root. Put

$$
A_d=A_{\sigma^d}\left(\left(\prod_{j=0}^{d-1} x_{\sigma^j(i)}\right)_{i=1}^4\right),\qquad z_C=\prod_{i\in C}x_i .
$$

For a cycle C of length l the root either uses none of its colors, has an ordinary branch for each, or a triangle for each. One representative branch fixed by $\sigma^l$ determines the rest. An ordinary branch would give $z_C A_l$, except that a second incident edge of the same color at the child is forbidden. Removing that second edge gives two rooted trees and subtracts $z_C^2 A_l^2$. A triangle gives an unordered pair of rooted trees, contributing $z_C^2(A_l^2+A_{2l})/2$. Therefore

$$
A=\prod_C\left(1+z_C A_l+
          \tfrac12 z_C^2(A_{2l}-A_l^2)\right).
$$

The recursion determines each total degree from lower ones.

Write $P=\sum x_i,\ Q=\sum x_i^2$ over the fixed colors only. Tree dissymmetry on the incidence graph gives the unrooted series

$$
U=A+\tfrac12 P(A_2-A^2)+\tfrac13 Q(A_3+2A^3).
$$

Indeed add an edge or triangle root and subtract an incidence root. An ordinary edge of fixed color i requires excluding that color at the root of each adjoining tree. To first order this changes $A$ to $A-x_i A^2$, so its net contribution is $x_i(A_2-A^2)/2+x_i^2 A^3$. For a triangle subtract a distinguished member and an unordered pair from an unordered triple. This gives $x_i^2(A_3-A^3)/3$, as claimed.

For arithmetic details set $I=A_{\mathrm{id}}$, and write $A=H\exp(PA-QA^2)$. Use u and v for fixed variables and z and w for products on nontrivial cycles. H has only even powers of each fixed variable. In the table $C_s$ is the coefficient in $H^{1+2(f-s)}$ of the product of the squares of s specified fixed colors and all moving colors, with the remaining variables to power zero. Here f is the number of fixed colors. The lists begin at $s=0$.

| Type | H | $C_s$ | Full fixed count |
|---|---|---|---:|
| $1^4$ | $I(x_1^2,x_2^2,x_3^2,x_4^2)^{1/2}$ | $1,7/2,45/4,243/8,729/16$ | 13,904 |
| $2\,1^2$ | $I(z,z,u^2,v^2)^{1/2}$ | $20,51,74$ | 136 |
| $2^2$ | $I(z,z,w,w)^{1/2}$ | $120$ | 120 |
| $3\,1$ | $I(z,z,z,0)^{1/3}(1+u^2(1+z^2)/2)$ | $12,2$ | 8 |
| $4$ | $I(z,z,z,z)^{1/4}$ | $4$ | 4 |

One can obtain these entries directly by truncating the product recursion. To detail a shorter calculation, temporarily regard H as independent. Lagrange inversion gives the term of $A^r$ with powers $P^aQ^b$ as

$$
\frac{(-1)^b r(r+a+2b)^{a+b-1}}{a!\,b!} H^{r+a+2b} P^a Q^b .
$$

This follows first for positive integer r and then for rational r by polynomial identity after removing $H^r$. For I with arguments $t_j$, the multiplier H is $I((t_j^2)_j)^{1/2}$. When all arguments are square-zero, the corresponding identity series is simply $I=\exp((\sum t_j)I)$. For example in the first row $C_s=(9/2-s)(9/2)^{s-1}$. In the second row one gets $(5/2-s)(7(9/2)^s+(5/2)^s)$, according as the two powers of z come from the exponential or its multiplier. In the third row the two, one or zero cycle products supplied by the exponential contribute $441/4,15/2,9/4$, totaling 120. For the last two rows the coefficients of $z^2$ in $I(z,z,z,0)$, its cube root, and $I(z,z,z,z)^{1/4}$ are 12, 3 and 4.

In $A-PA^2/2+2QA^3/3$ the same coefficient formula replaces $r(r+a+2b)^{a+b-1}$ by $(1+a+2b)^{a+b-2}$, with H to power $1+a+2b$. To supply the squares of m fixed colors from P,Q this gives the multiplier

$$
L_m=\frac{(N(N-2)/2)^m}{N^2},\qquad N=1+2m .
$$

Indeed choose any subset of those m colors to use a Q term and two P factors for each other one. Thus the full coefficient is $\sum_s\binom fs C_s L_{f-s}$ plus any contribution of $P A_2/2+Q A_3/3$. The latter is zero except at type $3\,1$, where $Q A_3/3$ contributes $12/3=4$. Averaging over permutations gives

$$
(13904+6\cdot136+3\cdot120+8\cdot8+6\cdot4)/24 =632 .
$$

## Appendix. Replay programs

### outlines.py

SHA-256 with LF line endings is `9db5fad4397b9d9fd271e4711fe6fe7677ce777a71302bec510f8674d201622b`.

```python
"""Joint ternary partitions, Python 3.10+."""
from functools import cache
from itertools import chain, product, combinations, permutations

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


def ordered(xs):
    return product(*(permutations(i for i,u in enumerate(xs) if u==x) for x in sorted(set(xs))))
def normal(t):
    counts=[tuple(a.count(u) for u in range(3)) for a in t]
    order=[tuple(chain(*a)) for a in ordered([tuple(sorted(x)) for x in counts])]
    options=[sorted({tuple(tuple(chain(*p)).index(v) for v in row) for p in ordered(s)})
             for row,s in zip(t,counts)]
    return min(tuple(sorted(zip(*(tab[i] for i in p))))
               for p in order for tab in product(*options))
if __name__=="__main__":
    c=int(sys.argv[1])
    seen=set()
    total=0
    for t in colored(c):
        seen.add(normal(t))
        total+=1
    for tab in sorted(seen):
        print(*(''.join(map(str,v)) for v in tab))
    print(total,len(seen),file=sys.stderr)
```

### project4.cpp

SHA-256 with LF line endings is `716281e58b31586c5f2c8fab061671ee5277adee959e8442e85bc3dc4cf0110a`.

```cpp
// Complete tables of four ternaries on sixteen labels. C++20.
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
constexpr U all=65535, bin=15;
using Gaps=array<U,4>;
using Ternary=array<U,3>;
using Mat=array<Ternary,4>;
struct Binary {U a,b;};
using Family=array<Binary,4>;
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
        if(nx+marked<=12)special(y,0);
        for(int i=0;i<int(out.size());++i){
            auto& p=out[i];
            if(p.needs.empty()){blank.push_back(i);continue;}
            auto [f,no]=*max_element(p.needs.begin(),p.needs.end(),
                [](auto a,auto b){return popcount(a.second)<popcount(b.second);});
            for(int j=0;j<4;++j)if(!(no>>j&1))
                groups[{f,p.g[j]}].push_back(i);
        }

    }
    void special(U rest,U met){
        if(!rest){visit(0,met,0,0,0);return;}
        int room=12;
        U prev=0,free=0;
        for(int i=0;i<4;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        U x=low(rest);
        for(U j=free;j;j=(j-1)&free){
            if(prev&j&~(j<<1))continue;
            if(room-popcount(j)<nx+popcount(rest)-1)continue;
            for(int i=0;i<4;++i)if(j>>i&1)g[i]|=x;
            special(rest-x,met|j);
            for(int i=0;i<4;++i)g[i]&=~x;
        }
    }
    // X labels are ordered by cell. Within a cell prefer smaller owner masks.
    // In each group of indistinguishable binary columns take a prefix.
    void visit(int t,U met,U paired,U single,U own){
        int room=12;
        U free=0,prev=0;
        for(int i=0;i<4;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            else if(!(met>>i&1))return;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        if(room<nx-t+(4-popcount(met)+1)/2)return;
        if(popcount(single)>9)return;
        if(t==nx){
            if(met!=bin)return;
            U bad=0,unavailable=0;

            for(U f:cells){
                U pr=f&single;

                if(!pr)continue;
                U oi=0;
                for(U h=pr;h;h&=h-1)oi|=m[countr_zero(h)];
                if(popcount(oi)>1 && (popcount(single)==9||!(mix&f)))return;
                for(U h=oi;h;h&=h-1)if(f&~g[countr_zero(h)]){
                    unavailable|=low(h);bad|=f;
                }
            }
            if(popcount(paired)+popcount(paired|unavailable)>4)return;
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
            for(int i=0;i<4;++i)if(j>>i&1)g[i]|=x;
            visit(t+1,priv?met:met|j,pa,priv?single|x:single,o);
            for(int i=0;i<4;++i)g[i]&=~x;
        }
    }
};
struct Ass{
    const Pattern& p;
    const Patterns& P;
    U target[4]{},cut[4]{};
    int nr=0;
    set<array<U,4>> ways;
    void go(int pos=0,U avoid=0){
        if(pos==int(p.needs.size())){
            ++nr;ways.insert({target[0],target[1],target[2],target[3]});
            return;
        }
        auto [a,no]=p.needs[pos];
        U f=P.cell[countr_zero(a)];
        if(f&avoid)return;
        for(int i=0;i<4;++i)if(!(no>>i&1)&&target[i]==f&&popcount(cut[i]&a)==1){
            go(pos+1,avoid);return;
        }
        for(int i=0;i<4;++i)if(!(no>>i&1)&&!target[i]){
            U g=p.g[i];
            U other=g&~f,src=0;
            for(U w:P.cells)if(w!=f&&popcount(w)>=2&&subset(w,g))src=w;
            if(other&&!src)continue;
            U more=avoid;
            target[i]=f;
            U pool=f&~(g|a);
            for(U u=pool;;u=(u-1)&pool){
                cut[i]=u|low(a);
                go(pos+1,more);
                if(!u)break;
            }
            target[i]=cut[i]=0;
        }
    }
};

struct Rule{
    int r;
    set<U> need;
    Rule(const vector<int>& sizes,Patterns& P){
        r=0;while(r<int(sizes.size())&&sizes[r]>1)++r;
        for(auto& p:P.out){
            Ass a{p,P,{},{},0,{}};
            a.go();
            for(auto target:a.ways){
                U demands=0;
                for(int i=0;i<4;++i)if(target[i])
                    for(int j=0;j<r;++j)if(target[i]==P.cells[j])
                    for(int h=0;h<r;++h)if(j!=h&&subset(P.cells[h],p.g[i]))
                        demands|=1u<<(4*h+j);
                need.insert(demands);
                if(!demands)return;
            }
        }
    }
};
int countType[5][5][5]{}; // number of pairs, triples, quadruples
vector<Rule> rules;
void rec(vector<int>& sz,int room,int prev){
    if(!room){
        Patterns P(sz,0,0,0);
        auto c=[&](int k){return count(sz.begin(),sz.end(),k);};
        int& id=countType[c(2)][c(3)][c(4)];
        id=-1;
        rules.emplace_back(sz,P);
        if(!rules.back().need.empty())id=int(rules.size())-1;
        else rules.pop_back();
        for(int s:sz)cerr<<s;
        cerr<<" "<<id;
        if(id>=0)cerr<<" masks "<<rules.back().need.size()<<" min "<<*rules.back().need.begin();
        cerr<<endl;return;
    }
    for(int i=min(prev,room);i>=1;--i){sz.push_back(i);rec(sz,room-i,i);sz.pop_back();}
}
using LL=long long;
constexpr U full=4095;

inline int idx(U x){return countr_zero(x);}
struct Subsets{
    uint64_t w[8]{};
    void add(U s){w[s>>6]|=1ull<<(s&63);}
    void take(const Subsets& s){for(int i=0;i<8;++i)w[i]&=s.w[i];}
    bool empty()const{return !(w[0]|w[1]|w[2]|w[3]|w[4]|w[5]|w[6]|w[7]);}
};
struct Rows{U u,v,hit,both,where;};
struct Pair{
    int i,j,k,l;
    U hub_i=0,hub_j=0;
    U val[512]{};
    Subsets miss[512]{};
    Pair(int a,int b,const U* rows):i(a),j(b){
        k=0;l=3;
        while(k==a||k==b)++k;
        while(l==a||l==b)--l;
        U v[9]{},r[3]{},s[3]{};
        for(int z=0;z<9;++z){
            int u=idx(rows[z]>>(3*i)),w=idx(rows[z]>>(3*j));
            v[z]=1u<<(u*3+w);r[u]|=1u<<w;s[w]|=1u<<u;
        }
        for(int u=0;u<3;++u){
            if(r[u]==7)hub_i=1u<<(3*i+u);
            if(s[u]==7)hub_j=1u<<(3*j+u);
        }
        for(U t=1;t<512;++t)val[t]=val[t-low(t)]|v[idx(t)];
        assert(popcount(val[511])==5);
        for(U x=val[511];;x=(x-1)&val[511]){
            for(U t=1;t<512;++t)if((val[t]|x)!=val[511])miss[x].add(t);
            if(!x)break;
        }
    }
};
struct Count{
    LL y=0,viable=0,raw=0,ok=0,sized=0;
    LL k[10]{},d[10]{};
    void log(){
        cerr<<" y "<<y<<" viable "<<viable<<" raw "<<raw<<" ok "<<ok<<" sized "<<sized;
        for(int j=2;j<=8;++j)cerr<<" k"<<j<<" "<<k[j]<<"/"<<d[j];
        cerr<<endl;
    }
};
struct Plan{
    U extra;
    int id;
    vector<U> avoid;
    array<U,8> x;
};
struct Aggregate{
    LL raw[32]{},novel[32]{};
    void stats(){
        for(int i=0;i<int(rules.size());++i)cerr<<" "<<i<<":"<<raw[i]<<"/"<<novel[i];
        cerr<<endl;
    }
} sumdata;

#include <unordered_set>
#include <cstring>
using Finger=array<uint8_t,16>;
struct Hash{
    size_t operator()(const Finger& f)const{
        uint64_t a,b;
        memcpy(&a,f.data(),8);memcpy(&b,f.data()+8,8);
        a=a*0x9e3779b185ebca87ULL+rotl(b,27);
        a=(a^(a>>31))*0xd6e8feb86659fd93ULL;
        return a^(a>>32);
    }
};
unordered_set<Finger,Hash> seen;
long long output=0;
bool emit=false;
// Sorting by marginal counts suffices. Retain any remaining duplicates.
Finger signature(const array<U,8>& x,const Rows* y){
    int cnt[12]{};
    U data[16]{};
    for(int j=0;j<8;++j){
        data[j]=x[j];
        data[8+j]=(j%2?y[j/2].v:y[j/2].u);
        for(U a=data[j];a;a&=a-1)cnt[idx(a)]+=16;
        for(U a=data[8+j];a;a&=a-1)++cnt[idx(a)];
    }
    int state[4][3]{};
    unsigned code[4]{};
    for(int i=0;i<4;++i){
        int* t=state[i];t[0]=3*i;t[1]=3*i+1;t[2]=3*i+2;
        sort(t,t+3,[&](int a,int b){return cnt[a]<cnt[b];});
        for(int j=0;j<3;++j)code[i]=256*code[i]+cnt[t[j]];
    }
    int order[4]={0,1,2,3};
    sort(order,order+4,[&](int i,int j){return code[i]<code[j];});
    U table[12]{};
    for(int i=0;i<4;++i)for(int j=0;j<3;++j)table[state[order[i]][j]]=(3u-j)<<(2*i);
    Finger f{};
    for(int i=0;i<16;++i){
        U v=255;
        for(U m=data[i];m;m&=m-1)v^=table[idx(m)];
        f[i]=v;
    }
    sort(f.begin(),f.begin()+8);
    sort(f.begin()+8,f.end());
    return f;
}
void accept(const Plan& p,const Rows* y){
    auto f=signature(p.x,y);
    if(seen.size()>=5000000){seen.clear();cerr<<" reset "<<endl;}
    if(seen.insert(f).second){
        ++sumdata.novel[p.id];++output;
        if(emit)cout.write((const char*)f.data(),16);
    }
}
struct Task{
    Count& c;
    U rows[9]{},hs[512]{},ds[512]{};
    vector<Pair> pairs;
    vector<Rows> opt[4];
    Subsets contains[4096]{};
    Rows y[4]{};
    bool conn;
    Task(Count& stats,const array<string,9>& table,bool use):c(stats),conn(use){
        for(int z=0;z<9;++z)for(int i=0;i<4;++i)rows[z]|=1u<<(3*i+table[z][i]-'0');
        pairs.reserve(6);
        for(int i=0;i<4;++i){
            for(int j=0;j<i;++j)pairs.emplace_back(j,i,rows);
            map<U,U> choice;
            for(int z=0;z<9;++z)choice[rows[z]&~(7u<<(3*i))]=1u<<z;
            assert(choice.size()==7);
            for(auto [r,a]:choice)for(auto [s,b]:choice)if(r<=s)
                opt[i].push_back({r,s,r|s,r&s,a|b});
        }
        for(U t=1;t<512;++t){
            auto prior=t-low(t),v=rows[idx(t)];
            hs[t]=hs[prior]|v;
            ds[t]=ds[prior]|(hs[prior]&v);
            if(popcount(t)<2||popcount(t)>(conn?6:8))continue;
            for(U sub=hs[t];;sub=(sub-1)&hs[t]){
                contains[sub].add(t);
                if(!sub)break;
            }
        }
    }
    bool connected(U x)const{
        U links[4]={1,2,4,8};
        for(auto& p:pairs)if(p.val[x|y[p.k].where|y[p.l].where]!=p.val[511]){
            auto u=links[p.i]|links[p.j];
            for(U a=u;a;a&=a-1)links[idx(a)]=u;
        }
        return links[0]==15;
    }

    vector<Plan> plans[512];
    void make(U t,U avail,int room,U* freq,U extra){
        if(room){
            for(U a=avail;a;a&=a-1){
                auto z=idx(a);
                if(freq[z]>=4)continue;
                ++freq[z];make(t,a,room-1,freq,extra|rows[z]);--freq[z];
            }
            return;
        }
        int n[5]{};
        for(int j=0;j<9;++j)++n[freq[j]];
        int i=countType[n[2]][n[3]][n[4]];
        if(i<0)return;
        Plan p{extra,i,{},{}};
        U src[4]{};
        int r=0,b=0;
        for(U times=4;times;--times)for(int j=0;j<9;++j)if(freq[j]==times){
            if(times>1)src[r++]=rows[j];
            for(U z=0;z<times;++z)p.x[b++]=rows[j];
        }
        assert(r==rules[i].r&&b==8);
        for(U mask:rules[i].need){
            U v=0;
            for(U m=mask;m;m&=m-1){
                int h=idx(m)/4,j=idx(m)%4;
                v|=src[h]&~src[j];
            }
            if(find(p.avoid.begin(),p.avoid.end(),v)==p.avoid.end())p.avoid.push_back(v);
            if(!v)break;
        }
        plans[t].push_back(move(p));
    }
    void generate(){
        for(U t=1;t<512;++t)if(popcount(t)>=2&&popcount(t)<=(conn?6:8)){
            U f[9]{};
            for(int j=0;j<9;++j)f[j]=t>>j&1;
            make(t,t,8-popcount(t),f,0);
        }
    }
    void extra(U t,U yhit,U need){
        for(auto& p:plans[t])if(!(need&~p.extra)){
            for(U forbid:p.avoid)if(!(forbid&yhit)){
                ++sumdata.raw[p.id];
                accept(p,y);
                break;
            }
        }
    }
    void place(U h,U d){
        ++c.y;
        Subsets a=contains[full^h];
        for(auto& p:pairs){
            if((p.hub_i&y[p.j].both)&&(p.hub_j&y[p.i].both))continue;
            U r=p.val[y[p.k].where|y[p.l].where];a.take(p.miss[r]);
            if(a.empty())return;
        }
        ++c.viable;
        for(int j=0;j<8;++j)for(auto b=a.w[j];b;b&=b-1){
            U t=64*j+countr_zero(b);
            ++c.raw;
            U need=full^(d|ds[t]|(hs[t]&h));
            int room=8-popcount(t);
            if(!room&&need)continue;
            if(conn&&!connected(t))continue;
            ++c.ok;
            ++c.k[popcount(t)];
            extra(t,h,need);
        }
    }
    void go(int i=0,U h=0,U d=0){
        if(i==4){place(h,d);return;}
        for(auto w:opt[i]){
            y[i]=w;
            go(i+1,h|w.hit,d|w.both|(h&w.hit));
        }
    }
};
int main(int argc,char** argv){
    ios::sync_with_stdio(false);cin.tie(nullptr);
    int lo=argc>=2?stoi(argv[1]):0,hi=argc>=3?stoi(argv[2]):1000;
    Count c;
    vector<int> sz;rec(sz,8,4);
    emit=argc>=5;
    int n=0;
    array<string,9> tab;
    while(cin>>tab[0]){
        for(int i=1;i<9;++i)cin>>tab[i];
        if(n>=lo&&n<hi){
            Task t(c,tab,argc<4);
            t.generate();t.go();
            if(n<3||!((n+1)%20)){cerr<<n+1;c.log();sumdata.stats();}
        }
        ++n;if(n>=hi)break;
    }
    cerr<<"final "<<n;c.log();sumdata.stats();
}
```

### clean4b.cpp

SHA-256 with LF line endings is `f751ff1dc7766d8c522548867c58c5fc4fc8a701701f86440d8f9c9fa5106b49`.

```cpp
// Complete tables of four ternaries on sixteen labels. C++20.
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
constexpr U all=65535, bin=15;
using Gaps=array<U,4>;
using Ternary=array<U,3>;
using Mat=array<Ternary,4>;
struct Binary {U a,b;};
using Family=array<Binary,4>;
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
        if(nx+marked<=12)special(y,0);
        for(int i=0;i<int(out.size());++i){
            auto& p=out[i];
            if(p.needs.empty()){blank.push_back(i);continue;}
            auto [f,no]=*max_element(p.needs.begin(),p.needs.end(),
                [](auto a,auto b){return popcount(a.second)<popcount(b.second);});
            for(int j=0;j<4;++j)if(!(no>>j&1))
                groups[{f,p.g[j]}].push_back(i);
        }

    }
    void special(U rest,U met){
        if(!rest){visit(0,met,0,0,0);return;}
        int room=12;
        U prev=0,free=0;
        for(int i=0;i<4;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        U x=low(rest);
        for(U j=free;j;j=(j-1)&free){
            if(prev&j&~(j<<1))continue;
            if(room-popcount(j)<nx+popcount(rest)-1)continue;
            for(int i=0;i<4;++i)if(j>>i&1)g[i]|=x;
            special(rest-x,met|j);
            for(int i=0;i<4;++i)g[i]&=~x;
        }
    }
    // X labels are ordered by cell. Within a cell prefer smaller owner masks.
    // In each group of indistinguishable binary columns take a prefix.
    void visit(int t,U met,U paired,U single,U own){
        int room=12;
        U free=0,prev=0;
        for(int i=0;i<4;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            else if(!(met>>i&1))return;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        if(room<nx-t+(4-popcount(met)+1)/2)return;
        if(popcount(single)>9)return;
        if(t==nx){
            if(met!=bin)return;
            U bad=0,unavailable=0;

            for(U f:cells){
                U pr=f&single;

                if(!pr)continue;
                U oi=0;
                for(U h=pr;h;h&=h-1)oi|=m[countr_zero(h)];
                if(popcount(oi)>1 && (popcount(single)==9||!(mix&f)))return;
                for(U h=oi;h;h&=h-1)if(f&~g[countr_zero(h)]){
                    unavailable|=low(h);bad|=f;
                }
            }
            if(popcount(paired)+popcount(paired|unavailable)>4)return;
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
            for(int i=0;i<4;++i)if(j>>i&1)g[i]|=x;
            visit(t+1,priv?met:met|j,pa,priv?single|x:single,o);
            for(int i=0;i<4;++i)g[i]&=~x;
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
  for(int i=0;i<4;++i){
   int g=all^(T[i][0]|T[i][1]|T[i][2]),x=g&-g,y=g-x;
   assert(popcount((unsigned)g)<=2);
   for(int a=0;a<3;++a)for(int b=0;b<3;++b){
    Ternary t=T[i];t[a]|=x;t[b]|=y;
    for(int j=0;j<3;++j)dom[i].emplace_back(t[j],t[(j+1)%3]);
   }
  }
  for(int i=0;i<4;++i){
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

struct Menu{
    vector<Binary> list;
    U split[16]{}; // labels separable from each label
    long long ready=0;
    U pairs=0;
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
    const Mat& T;
    Family f{};
    U gaps[4]{};
    const Patterns& P;
    Counts& c;
    inline static Menu cache[256];
    vector<U> twogaps;
    Solve(const Mat& table,const Patterns& p,Counts& cnt):T(table),P(p),c(cnt){
        for(int i=0;i<4;++i){
            U w=gaps[i]=all^T[i][0]^T[i][1]^T[i][2];
            assert(popcount(w)<=2);
            if(popcount(w)!=2)continue;
            bool same=true;
            for(int j=0;j<4;++j)if(j!=i){
                bool ok=false;
                for(U b:T[j])if(subset(w,b))ok=true;
                if(!ok)same=false;
            }
            if(same)twogaps.push_back(w);
        }
    }
    bool allowed(Binary q,U g)const{
        for(int i=0;i<4;++i){
            int ca=0,cb=0,d=0;
            for(U r:T[i]){
                ca+=!!(r&q.a);cb+=!!(r&q.b);d+=crosses(q,r);
            }
            if(d>=2)return false;
            if(ca+cb==4){
                // All leaves of the ternary must be free of binary gaps
                // by mobility. Two active links are then impossible.
                if(ca==2){if(!(g&gaps[i]))return false;continue;}
                if((ca==1?q.a:q.b)&gaps[i])return false;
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
        assert(g&&g<256);
        if(menu.ready==c.tables)return menu;
        menu.ready=c.tables;
        menu.list.clear();menu.pairs=0;
        fill(menu.split,menu.split+16,0);
        // Merge forced equality classes before splitting.
        U part[16],joined=0;
        int n=0;
        for(const auto& t:T){
            U marked=0;int k=0;
            for(U r:t)if((r&g)&&(r&~g)){marked=r;++k;}
            if(!k)continue;
            for(U b:t)if((k>1||b!=marked)&&(b&~g)){
                U a=b&~g;
                for(int i=n-1;i>=0;--i)if(a&part[i]){
                    a|=part[i];part[i]=part[--n];
                }
                part[n++]=a;
                joined|=a;
            }
        }
        for(U z=all&~(g|joined);z;z&=z-1)part[n++]=low(z);
        for(U m=1;m<(1u<<(n-1));++m){
            U a=0;for(U z=m;z;z&=z-1)a|=part[countr_zero(z)];
            U b=all^a^g;
            if(popcount(a)<2||popcount(b)<2)continue;
            if(allowed({a,b},g)){
                menu.list.push_back({a,b});
                for(U w:twogaps)if((w&a)&&(w&b))menu.pairs|=w;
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
    const Menu* choices[4]{};
    Gaps privateG{},order{};
    void search(int lev,const Pattern& p){
        if(lev==4){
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

            for(int k=0;k<lev;++k){
                U j=order[k];
                if(!mobility(q,f[j],privateG[i])||!mobility(f[j],q,privateG[j])){ok=false;break;}
            }
            if(!ok)continue;
            f[i]=q;
            for(auto [xy,no]:p.needs){
                assert(xy>0&&xy<65536);
                bool done=false;
                for(int k=0;k<4;++k){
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
            for(int i=0;i<4;++i)
                for(U b:T[i])if(!(b&f)&&(b&g)&&(b&~g))ok=false;
            if(!ok || !(options(g).split[countr_zero(f)]&f))continue;
            for(int idx:group)if(!seen[idx]){seen[idx]=true;one(P.out[idx]);}
        }
    }
    void one(const Pattern& p){
        ++c.patterns;

        for(int j=0;j<4;++j){
            choices[j]=&options(p.g[j]);
            if(choices[j]->list.empty())return;
            privateG[j]=p.g[j]&~p.shared;
        }
        if(!twogaps.empty()){
            U ok=0;for(auto q:choices)ok|=q->pairs;
            for(U w:twogaps)if(!(ok&w))return;
        }
        for(auto [pair,no]:p.needs){
            assert(pair>0&&pair<65536);
            bool ok=false;
            for(int i=0;i<4;++i)if(!(no>>i&1)&& (choices[i]->split[countr_zero(pair)]&pair)){ok=true;break;}
            if(!ok)return;
        }
        ++c.fit;
        iota(order.begin(),order.end(),0);
        sort(order.begin(),order.end(),[&](U a,U b){return choices[a]->list.size()<choices[b]->list.size();});
        search(0,p);
    }
};

struct Input{
    Mat T{};
    vector<int> sizes;
    void add(U row,int id){
        for(int i=0;i<4;++i){
            U val=(row>>(2*i))&3u;
            if(val<3)T[i][val]|=1u<<id;
            else assert(id>=8);
        }
    }
    Input(const array<unsigned char,16>& data){
        vector<pair<int,U>> mult;
        for(int i=0;i<8;){
            int k=i+1;while(k<8&&data[i]==data[k])++k;
            mult.emplace_back(k-i,data[i]);i=k;
        }
        sort(mult.rbegin(),mult.rend());
        int a=0;
        for(auto [n,row]:mult){
            sizes.push_back(n);
            for(int j=0;j<n;++j)add(row,a++);
        }
        assert(a==8);
        for(int j=8;j<16;++j)add(data[j],j);
        for(auto& t:T){
            for(auto r:t)assert(popcount(r)>=2);
            assert(popcount(t[0]|t[1]|t[2])==14);
        }
    }
};
map<vector<int>,Patterns> pool;
int main(int argc,char** argv){
    ios::sync_with_stdio(false);cin.tie(nullptr);
    int lo=argc>1?stoi(argv[1]):0,hi=argc>2?stoi(argv[2]):2000000000,at=0;
    array<unsigned char,16> data;
    Counts stats;
    while(at<hi&&cin.read((char*)data.data(),16)){
        if(at++<lo)continue;
        Input r(data);
        auto [it,newly]=pool.try_emplace(r.sizes,r.sizes,0,0,0);
        ++stats.tables;
        Solve s(r.T,it->second,stats);
        s.run();
        if(stats.tables<=10||stats.tables%10000==0){cout<<at<<" ";stats.log();}
    }
    assert(at==hi||(cin.eof()&&!cin.gcount()));
    cout<<"Final "<<at<<" ";stats.log();
    assert(!stats.rejected);
}
```

### disjoint4.cpp

SHA-256 with LF line endings is `cc1e365a8ed5a58ad9f5b0928a9c657401c0da29d0c1ad2d672bdda7e52d5462`.

```cpp
// Four ternaries. Projection tables with disjoint gap sets.
#include <algorithm>
#include <array>
#include <cassert>
#include <bit>
#include <cstdint>
#include <iostream>
#include <map>
#include <set>
#include <string>
#include <utility>
#include <vector>
using namespace std;
using U=unsigned;
using LL=long long;
constexpr U full=4095;
inline U low(U x){return x&-x;}
inline int idx(U x){return countr_zero(x);}
struct Subsets{
    uint64_t w[8]{};
    void add(U s){w[s>>6]|=1ull<<(s&63);}
    void take(const Subsets& s){for(int i=0;i<8;++i)w[i]&=s.w[i];}
    bool empty()const{return !(w[0]|w[1]|w[2]|w[3]|w[4]|w[5]|w[6]|w[7]);}
};
struct Rows{U u,v,hit,both,where;};
struct Pair{
    int i,j,k,l;
    U hub_i=0,hub_j=0;
    U val[512]{};
    Subsets miss[512]{};
    Pair(int a,int b,const U* rows):i(a),j(b){
        k=0;l=3;
        while(k==a||k==b)++k;
        while(l==a||l==b)--l;
        U v[9]{},r[3]{},s[3]{};
        for(int z=0;z<9;++z){
            int u=idx(rows[z]>>(3*i)),w=idx(rows[z]>>(3*j));
            v[z]=1u<<(u*3+w);r[u]|=1u<<w;s[w]|=1u<<u;
        }
        for(int u=0;u<3;++u){
            if(r[u]==7)hub_i=1u<<(3*i+u);
            if(s[u]==7)hub_j=1u<<(3*j+u);
        }
        for(U t=1;t<512;++t)val[t]=val[t-low(t)]|v[idx(t)];
        assert(popcount(val[511])==5);
        for(U x=val[511];;x=(x-1)&val[511]){
            for(U t=1;t<512;++t)if((val[t]|x)!=val[511])miss[x].add(t);
            if(!x)break;
        }
    }
};
int nx;
struct Plan{U extra;array<U,10> x;};
struct Count{
    LL y=0,viable=0,raw=0,ok=0,sized=0;
    LL k[10]{},d[10]{};
    void log(){
        cerr<<" y "<<y<<" viable "<<viable<<" raw "<<raw<<" ok "<<ok<<" sized "<<sized;
        for(int j=2;j<=9;++j)cerr<<" k"<<j<<" "<<k[j]<<"/"<<d[j];
        cerr<<endl;
    }
};

#include <unordered_set>
#include <cstring>
using Finger=array<uint8_t,16>;
struct Hash{
    size_t operator()(const Finger& f)const{
        uint64_t a,b;
        memcpy(&a,f.data(),8);memcpy(&b,f.data()+8,8);
        a=a*0x9e3779b185ebca87ULL+rotl(b,27);
        a=(a^(a>>31))*0xd6e8feb86659fd93ULL;
        return a^(a>>32);
    }
};
U limit=1u<<24;
vector<Finger> seen;
U recorded=0;
long long output=0;

// Sorting by marginal counts suffices. Retain any remaining duplicates.
Finger signature(const array<U,10>& x,const Rows* y){
    int cnt[12]{};
    U data[16]{};
    for(int j=0;j<nx;++j)data[j]=x[j];
    int at=nx;
    for(int j=0;j<4;++j){
        if(y[j].u)data[at++]=y[j].u;
        if(y[j].v)data[at++]=y[j].v;
    }
    assert(at==16);
    for(int j=0;j<16;++j)for(U m=data[j];m;m&=m-1)cnt[idx(m)]+=j<nx?16:1;
    int state[4][3]{};
    unsigned code[4]{};
    for(int i=0;i<4;++i){
        int* t=state[i];t[0]=3*i;t[1]=3*i+1;t[2]=3*i+2;
        sort(t,t+3,[&](int a,int b){return cnt[a]<cnt[b];});
        for(int j=0;j<3;++j)code[i]=256*code[i]+cnt[t[j]];
    }
    int order[4]={0,1,2,3};
    sort(order,order+4,[&](int i,int j){return code[i]<code[j];});
    U table[12]{};
    for(int i=0;i<4;++i)for(int j=0;j<3;++j)table[state[order[i]][j]]=(3u-j)<<(2*i);
    Finger f{};
    for(int i=0;i<16;++i){
        U v=255;
        for(U m=data[i];m;m&=m-1)v^=table[idx(m)];
        f[i]=v;
    }
    assert(8<=nx&&nx<=10);
    for(int i=1;i<16;++i){
        int lo=i<nx?0:nx;
        for(int j=i;j>lo&&f[j]<f[j-1];--j)swap(f[j],f[j-1]);
    }
    return f;
}
void accept(const Plan& p,const Rows* y){
    auto f=signature(p.x,y);
    if(recorded>=limit*3/4){fill(seen.begin(),seen.end(),Finger{});recorded=0;cerr<<"reset"<<endl;}
    U k=Hash{}(f)&(limit-1);
    while(seen[k]!=Finger{}){
        if(seen[k]==f)return;
        k=(k+1)&(limit-1);
    }
    seen[k]=f;
    ++recorded;++output;
    cout.write((const char*)f.data(),16);
}
struct Task{
    Count& c;
    U rows[9]{},hs[512]{},ds[512]{};
    vector<Pair> pairs;
    vector<Rows> opt[4];
    Subsets contains[4096]{};
    Rows y[4]{};
    array<int,4> g;
    Task(Count& stats,const array<string,9>& table,array<int,4> sizes):c(stats),g(sizes){
        for(int z=0;z<9;++z)for(int i=0;i<4;++i)rows[z]|=1u<<(3*i+table[z][i]-'0');
        pairs.reserve(6);
        for(int i=0;i<4;++i){
            for(int j=0;j<i;++j)pairs.emplace_back(j,i,rows);
            map<U,U> choice;
            for(int z=0;z<9;++z)choice[rows[z]&~(7u<<(3*i))]=1u<<z;
            assert(choice.size()==7);
            if(!g[i])opt[i].push_back({0,0,0,0,0});
            else if(g[i]==1){for(auto [r,a]:choice)opt[i].push_back({r,0,r,0,a});}
            else for(auto [r,a]:choice)for(auto [s,b]:choice)if(r<=s)
                opt[i].push_back({r,s,r|s,r&s,a|b});
        }
        for(U t=1;t<512;++t){
            auto prior=t-low(t),v=rows[idx(t)];
            hs[t]=hs[prior]|v;
            ds[t]=ds[prior]|(hs[prior]&v);
            if(popcount(t)<max(3,2*nx-14)||popcount(t)>nx)continue;
            for(U sub=hs[t];;sub=(sub-1)&hs[t]){
                contains[sub].add(t);
                if(!sub)break;
            }
        }
    }

    vector<Plan> plans[512];
    void make(U t,U avail,int room,U* freq,U extra){
        if(room){
            for(U a=avail;a;a&=a-1){
                auto z=idx(a);
                if(freq[z]>=3)continue;
                ++freq[z];make(t,a,room-1,freq,extra|rows[z]);--freq[z];
            }
            return;
        }
        Plan p{extra,{}};
        int b=0;
        for(int j=0;j<9;++j)for(U z=0;z<freq[j];++z)p.x[b++]=rows[j];
        assert(b==nx);
        plans[t].push_back(p);
    }
    void generate(){
        for(U t=1;t<512;++t)if(popcount(t)>=max(3,2*nx-14)&&popcount(t)<=nx){
            U f[9]{};
            for(int j=0;j<9;++j)f[j]=t>>j&1;
            make(t,t,nx-popcount(t),f,0);
        }
    }
    void extra(U t,U need){
        for(auto& p:plans[t])if(!(need&~p.extra)){
            ++c.sized;
            ++c.d[popcount(t)];
            accept(p,y);
        }
    }
    void place(U h,U d){
        ++c.y;
        Subsets a=contains[full^h];
        for(auto& p:pairs){
            auto atHub=[](U h,const Rows& v){return h&&(!v.u||(h&v.u))&&(!v.v||(h&v.v));};
            if(atHub(p.hub_i,y[p.j])&&atHub(p.hub_j,y[p.i]))continue;
            U r=p.val[y[p.k].where|y[p.l].where];a.take(p.miss[r]);
            if(a.empty())return;
        }
        ++c.viable;
        for(int j=0;j<8;++j)for(auto b=a.w[j];b;b&=b-1){
            U t=64*j+countr_zero(b);
            ++c.raw;
            U need=full^(d|ds[t]|(hs[t]&h));
            int room=nx-popcount(t);
            if(!room&&need)continue;
            ++c.ok;
            ++c.k[popcount(t)];
            extra(t,need);
        }
    }
    void go(int i=0,U h=0,U d=0){
        if(i==4){place(h,d);return;}
        for(auto w:opt[i]){
            y[i]=w;
            go(i+1,h|w.hit,d|w.both|(h&w.hit));
        }
    }
};
int main(int argc,char** argv){
    ios::sync_with_stdio(false);cin.tie(nullptr);
    if(argc!=2)return 1;
    nx=stoi(argv[1]);assert(nx>=8&&nx<=10);
    if(nx<=9)limit=1u<<26;
    seen.resize(limit);
    Count c;
    int n=0;
    array<string,9> tab;
    while(cin>>tab[0]){
        for(int i=1;i<9;++i)cin>>tab[i];
        assert(cin);
        for(int a=0;a<=2;++a)for(int b=0;b<=2;++b)
        for(int d=0;d<=2;++d){
            int e=16-nx-a-b-d;if(e<0||e>2)continue;
            Task t(c,tab,{a,b,d,e});
            t.generate();t.go();
        }
        ++n;
        if(n<4||!(n%20)){cerr<<n<<" records "<<output;c.log();}
    }
    assert(n==632&&cout);
    cerr<<"Final "<<n<<" records "<<output;c.log();
}
```

### marked4.cpp

SHA-256 with LF line endings is `28a41c16fa6a28ed4c4bf38663837806d8f42ff827f9bbfee98503f2e5cecb47`.

```cpp
// Complete tables of four ternaries on sixteen labels. C++20.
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
constexpr U all=65535, bin=15;
using Gaps=array<U,4>;
using Ternary=array<U,3>;
using Mat=array<Ternary,4>;
struct Binary {U a,b;U pin=0;};
using Family=array<Binary,4>;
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
        if(nx+marked<=12)special(y,0);
    }
    void special(U rest,U met){
        if(!rest){visit(0,met,0,0,0);return;}
        int room=12;
        U prev=0,free=0;
        for(int i=0;i<4;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        U x=low(rest);
        for(U j=free;j;j=(j-1)&free){
            if(prev&j&~(j<<1))continue;
            if(room-popcount(j)<nx+popcount(rest)-1)continue;
            for(int i=0;i<4;++i)if(j>>i&1)g[i]|=x;
            special(rest-x,met|j);
            for(int i=0;i<4;++i)g[i]&=~x;
        }
    }
    // X labels are ordered by cell. Within a cell prefer smaller owner masks.
    // In each group of indistinguishable binary columns take a prefix.
    void visit(int t,U met,U paired,U single,U own){
        int room=12;
        U free=0,prev=0;
        for(int i=0;i<4;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            else if(!(met>>i&1))return;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        if(room<nx-t+(4-popcount(met)+1)/2)return;
        if(popcount(single)>9)return;
        if(t==nx){
            if(met!=bin)return;
            U bad=0,unavailable=0;

            for(U f:cells){
                U pr=f&single;

                if(!pr)continue;
                U oi=0;
                for(U h=pr;h;h&=h-1)oi|=m[countr_zero(h)];
                if(popcount(oi)>1 && (popcount(single)==9||!(mix&f)))return;
                for(U h=oi;h;h&=h-1)if(f&~g[countr_zero(h)]){
                    unavailable|=low(h);bad|=f;
                }
            }
            if(popcount(paired)+popcount(paired|unavailable)>4)return;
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
            for(int i=0;i<4;++i)if(j>>i&1)g[i]|=x;
            visit(t+1,priv?met:met|j,pa,priv?single|x:single,o);
            for(int i=0;i<4;++i)g[i]&=~x;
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
  for(int i=0;i<4;++i){
   int g=all^(T[i][0]|T[i][1]|T[i][2]),x=g&-g,y=g-x;
   assert(popcount((unsigned)g)<=2);
   for(int a=0;a<3;++a)for(int b=0;b<3;++b){
    Ternary t=T[i];t[a]|=x;t[b]|=y;
    for(int j=0;j<3;++j)dom[i].emplace_back(t[j],t[(j+1)%3]);
   }
  }
  for(int i=0;i<4;++i){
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
struct Ass{
    const Pattern& p;
    const Patterns& P;
    U target[4]{},cut[4]{};
    int nr=0;
    set<array<U,4>> ways;
    void go(int pos=0,U avoid=0){
        if(pos==int(p.needs.size())){
            ++nr;ways.insert({target[0],target[1],target[2],target[3]});
            return;
        }
        auto [a,no]=p.needs[pos];
        U f=P.cell[countr_zero(a)];
        if(f&avoid)return;
        for(int i=0;i<4;++i)if(!(no>>i&1)&&target[i]==f&&popcount(cut[i]&a)==1){
            go(pos+1,avoid);return;
        }
        for(int i=0;i<4;++i)if(!(no>>i&1)&&!target[i]){

            U more=avoid;
            target[i]=f;
            U pool=f&~(p.g[i]|a);
            for(U u=pool;;u=(u-1)&pool){
                cut[i]=u|low(a);
                go(pos+1,more);
                if(!u)break;
            }
            target[i]=cut[i]=0;
        }
    }
};

using Step=pair<U,U>;
struct Node{
    vector<pair<int,int>> next;
    vector<int> values;
};
struct Book:Patterns{
    vector<Node> nodes;
    vector<Step> code;
    vector<uint64_t> used;
    Book(const vector<int>& sz,int ext):Patterns(sz,ext,0,0){
        map<Step,int> ids;
        nodes.emplace_back();
        for(int j=0;j<int(out.size());++j){
            auto& p=out[j];
            Ass a{p,*this,{},{},0,{}};
            a.go();
            for(auto target:a.ways){
                vector<Step> order;
                for(int i=0;i<4;++i)if(target[i])
                    order.emplace_back(p.g[i],target[i]);
                sort(order.begin(),order.end());
                int n=0;
                for(auto [g,f]:order){
                    auto [it,nw]=ids.emplace(Step{f,g},int(code.size()));
                    if(nw)code.emplace_back(f,g);
                    int key=it->second,to=-1;
                    for(auto [k,id]:nodes[n].next)if(k==key){to=id;break;}
                    if(to<0){
                        to=int(nodes.size());nodes[n].next.emplace_back(key,to);nodes.emplace_back();
                    }
                    n=to;
                }
                nodes[n].values.push_back(j);
            }
        }
        used.resize(out.size());
    }
};

struct Menu{
    vector<Binary> list;
    U split[16]{}; // labels separable from each label
    long long ready=0;
    U pairs=0;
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
    const Mat& T;
    Family f{};
    U gaps[4]{};
    U marks=0;
    int nx;
    U X;
    U link[16][16]{};
    // Full placement of each abstract marked label.
    struct Assignment{U bits[16]{};U allmarks=0;};
    Assignment arr[64]{};
    vector<uint64_t> good;
    Book* book=nullptr;
    int nassign=0;
    Counts& c;
    inline static Menu cache[65536];
    vector<U> twogaps;
    Solve(const Mat& table,int n,Counts& cnt):T(table),nx(n),X((1u<<n)-1),c(cnt){
        for(int i=0;i<4;++i){
            U w=gaps[i]=all^T[i][0]^T[i][1]^T[i][2];
            assert(popcount(w)<=2);
            if(popcount(w)!=2)continue;
            bool same=true;
            for(int j=0;j<4;++j)if(j!=i){
                bool ok=false;
                for(U b:T[j])if(subset(w,b))ok=true;
                if(!ok)same=false;
            }
            if(same)twogaps.push_back(w);
        }
    }
    bool allowed(Binary& q,U g)const{
        for(int i=0;i<4;++i){
            int ca=0,cb=0,d=0;
            for(U r:T[i]){
                ca+=!!(r&q.a);cb+=!!(r&q.b);d+=crosses(q,r);
            }
            if(d>=2)return false;
            if(ca+cb==4){
                // All leaves of the ternary must be free of binary gaps
                // by mobility. Two active links are then impossible.
                if(ca==2){if(gaps[i]&&!(g&gaps[i]))return false;continue;}
                q.pin|=(ca==1?q.a:q.b)&gaps[i];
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
        assert(g&&g<65536);
        if(menu.ready==c.tables)return menu;
        menu.ready=c.tables;
        menu.list.clear();menu.pairs=0;
        fill(menu.split,menu.split+16,0);
        // Merge forced equality classes before splitting.
        U part[16],joined=0;
        int n=0;
        for(int j=0;j<4;++j)if(gaps[j]){
            const auto& t=T[j];
            U marked=0;int k=0;
            for(U r:t)if((r&g)&&(r&~g)){marked=r;++k;}
            if(!k)continue;
            for(U b:t)if((k>1||b!=marked)&&(b&~g)){
                U a=b&~g;
                for(int i=n-1;i>=0;--i)if(a&part[i]){
                    a|=part[i];part[i]=part[--n];
                }
                part[n++]=a;
                joined|=a;
            }
        }
        for(U z=all&~(g|joined);z;z&=z-1)part[n++]=low(z);
        for(U m=1;m<(1u<<(n-1));++m){
            U a=0;for(U z=m;z;z&=z-1)a|=part[countr_zero(z)];
            U b=all^a^g;
            if(popcount(a)<2||popcount(b)<2)continue;
            Binary q{a,b};
            if(allowed(q,g)){
                menu.list.push_back(q);
                for(U w:twogaps)if((w&a)&&(w&b))menu.pairs|=w;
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
    const Menu* choices[4]{};
    Gaps privateG{},order{};
    void search(int lev,const Pattern& p){
        if(lev==4){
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
            if(q.pin&~marks)continue;
            bool ok=true;
            for(int u=0;u<4;++u)if(!gaps[u])for(U b:T[u])if(crosses(q,b))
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
                for(int k=0;k<4;++k){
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

    U expand(U g,int z)const{
        return (g&X)|arr[z].bits[g>>nx];
    }
    uint64_t check(int k){
        auto& valid=good[k];
        if(valid!=~uint64_t{})return valid;
        auto [f,m]=book->code[k];
        int u=countr_zero(f);
        U fixed=0;
        for(U x=m&X;x;x&=x-1)fixed|=link[u][countr_zero(x)];
        if(fixed&~m&X)return valid=0;
        valid=0;
        int n=(m&~X)?nassign:1;
        for(int z=0;z<n;++z){
            U g=expand(m,z),test=fixed;
            for(U x=g&~X;x;x&=x-1)test|=link[u][countr_zero(x)];
            if(test&~g)continue;
            Menu& opt=options(g);
            for(U x=f&~g;x;x&=x-1)if(opt.split[countr_zero(x)]&f){
                valid|=uint64_t(1)<<z;break;
            }
        }
        if(n==1&&valid)return valid=(uint64_t(1)<<nassign)-1;
        return valid;
    }
    void tree(int node,uint64_t avail){
        auto& r=book->nodes[node];
        for(int j:r.values){
            auto todo=avail&~book->used[j];
            book->used[j]|=avail;
            for(;todo;todo&=todo-1)one(book->out[j],countr_zero(todo));
        }
        for(auto [step,child]:r.next)if(auto ok=avail&check(step))tree(child,ok);
    }
    void assign(int len,int need,U bits,int at){
        if(!need){
            assert(nassign<63);
            auto& a=arr[nassign++];
            a.allmarks=bits;
            U p=1;
            for(U x=bits;x;x&=x-1,p*=2)for(U t=0;t<p;++t)a.bits[t|p]=a.bits[t]|low(x);
            assert(p==(1u<<len));return;
        }
        for(int i=at;i<4;++i)if(popcount(gaps[i])==2){
            for(U x=gaps[i];x;x&=x-1)assign(len,need-1,bits|low(x),i+1);
        }
    }
    void run(Book& B,int q){
        book=&B;
        nassign=0;assign(q,q,0,0);
        if(!nassign)return;
        for(U f:B.cells)if(popcount(f)>=2){
            int u=countr_zero(f);
            for(int i=0;i<4;++i)if(gaps[i])for(U r:T[i])if(!(r&f))
                for(U x=r;x;x&=x-1)link[u][countr_zero(x)]|=r;
        }
        fill(B.used.begin(),B.used.end(),0);
        good.assign(B.code.size(),~uint64_t{});
        tree(0,(uint64_t(1)<<nassign)-1);
    }
    void one(const Pattern& p,int z){
        marks=arr[z].allmarks;
        ++c.patterns;

        for(int j=0;j<4;++j){
            choices[j]=&options(expand(p.g[j],z));
            if(choices[j]->list.empty())return;
            privateG[j]=p.g[j]&~p.shared&X;
        }
        if(!twogaps.empty()){
            U ok=0;for(auto q:choices)ok|=q->pairs;
            for(U w:twogaps)if(!(ok&w))return;
        }
        for(auto [pair,no]:p.needs){
            assert(pair>0&&pair<65536);
            bool ok=false;
            for(int i=0;i<4;++i)if(!(no>>i&1)&& (choices[i]->split[countr_zero(pair)]&pair)){ok=true;break;}
            if(!ok)return;
        }
        ++c.fit;
        iota(order.begin(),order.end(),0);
        sort(order.begin(),order.end(),[&](U a,U b){return choices[a]->list.size()<choices[b]->list.size();});
        search(0,p);
    }
};

int nx;
struct Input{
    Mat T{};
    vector<int> sizes;
    void add(U row,int id){
        for(int i=0;i<4;++i){
            U val=(row>>(2*i))&3u;
            if(val<3)T[i][val]|=1u<<id;
            else assert(id>=nx);
        }
    }
    Input(const array<unsigned char,16>& data){
        vector<pair<int,U>> mult;
        for(int i=0;i<nx;){
            int k=i+1;while(k<nx&&data[i]==data[k])++k;
            mult.emplace_back(k-i,data[i]);i=k;
        }
        sort(mult.rbegin(),mult.rend());
        int a=0;
        for(auto [n,row]:mult){
            sizes.push_back(n);
            for(int j=0;j<n;++j)add(row,a++);
        }
        assert(a==nx);
        for(int j=nx;j<16;++j)add(data[j],j);
        for(auto& t:T){
            for(auto r:t)assert(popcount(r)>=2);
            assert(popcount(t[0]|t[1]|t[2])>=14);
        }
    }
};
map<pair<vector<int>,int>,Book> pool;
int main(int argc,char** argv){
    ios::sync_with_stdio(false);cin.tie(nullptr);
    assert(argc>=2);
    nx=stoi(argv[1]);assert(nx>=8&&nx<=10);
    int lo=argc>2?stoi(argv[2]):0,hi=argc>3?stoi(argv[3]):2000000000,at=0;
    int from=argc>4?stoi(argv[4]):int(nx==8);
    int to=argc>5?stoi(argv[5]):20-2*nx;
    array<unsigned char,16> data;
    Counts stats;
    while(at<hi&&cin.read((char*)data.data(),16)){
        if(at++<lo)continue;
        Input r(data);
        ++stats.tables;
        Solve s(r.T,nx,stats);
        for(int q=from;q<=to;++q){
            auto [it,newly]=pool.try_emplace(make_pair(r.sizes,q),r.sizes,q);
            s.run(it->second,q);
        }
        if(stats.tables<=10||stats.tables%10000==0){cout<<at<<" ";stats.log();}
    }
    assert(at==hi||(cin.eof()&&!cin.gcount()));
    cout<<"Final "<<at<<" ";stats.log();
    assert(!stats.rejected);
}
```

### rare4.cpp

SHA-256 with LF line endings is `67bf93d238c1e779d6ab9e6978a70f709cc19ea2f13046853fcefe551960c970`.

```cpp
// Exceptional profiles with four ternaries. Projection stage. C++20.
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
constexpr U all=65535, bin=15;
using Gaps=array<U,4>;
using Ternary=array<U,3>;
using Mat=array<Ternary,4>;
struct Binary {U a,b;U pin=0;};
using Family=array<Binary,4>;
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
        if(nx+marked<=12)special(y,0);
    }
    void special(U rest,U met){
        if(!rest){visit(0,met,0,0,0);return;}
        int room=12;
        U prev=0,free=0;
        for(int i=0;i<4;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        U x=low(rest);
        for(U j=free;j;j=(j-1)&free){
            if(prev&j&~(j<<1))continue;
            if(room-popcount(j)<nx+popcount(rest)-1)continue;
            for(int i=0;i<4;++i)if(j>>i&1)g[i]|=x;
            special(rest-x,met|j);
            for(int i=0;i<4;++i)g[i]&=~x;
        }
    }
    // X labels are ordered by cell. Within a cell prefer smaller owner masks.
    // In each group of indistinguishable binary columns take a prefix.
    void visit(int t,U met,U paired,U single,U own){
        int room=12;
        U free=0,prev=0;
        for(int i=0;i<4;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            else if(!(met>>i&1))return;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        if(room<nx-t+(4-popcount(met)+1)/2)return;
        if(popcount(single)>9)return;
        if(t==nx){
            if(met!=bin)return;
            U bad=0,unavailable=0;

            for(U f:cells){
                U pr=f&single;

                if(!pr)continue;
                U oi=0;
                for(U h=pr;h;h&=h-1)oi|=m[countr_zero(h)];
                if(popcount(oi)>1){
                    if(!(mix&f)||popcount(f)>3)return;
                    if(popcount(single)>=7&&popcount(pr)>2)return;
                }
                for(U h=oi;h;h&=h-1)if(f&~g[countr_zero(h)]){
                    unavailable|=low(h);bad|=f;
                }
            }
            if(popcount(paired)+popcount(paired|unavailable)>4)return;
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
            for(int i=0;i<4;++i)if(j>>i&1)g[i]|=x;
            visit(t+1,priv?met:met|j,pa,priv?single|x:single,o);
            for(int i=0;i<4;++i)g[i]&=~x;
        }
    }
};
struct Ass{
    const Pattern& p;
    const Patterns& P;
    U target[4]{},cut[4]{};
    int nr=0;
    set<array<U,4>> ways;
    void go(int pos=0,U avoid=0){
        if(pos==int(p.needs.size())){
            ++nr;ways.insert({target[0],target[1],target[2],target[3]});
            return;
        }
        auto [a,no]=p.needs[pos];
        U f=P.cell[countr_zero(a)];
        if(f&avoid)return;
        for(int i=0;i<4;++i)if(!(no>>i&1)&&target[i]==f&&popcount(cut[i]&a)==1){
            go(pos+1,avoid);return;
        }
        for(int i=0;i<4;++i)if(!(no>>i&1)&&!target[i]){

            U more=avoid;
            target[i]=f;
            U pool=f&~(p.g[i]|a);
            for(U u=pool;;u=(u-1)&pool){
                cut[i]=u|low(a);
                go(pos+1,more);
                if(!u)break;
            }
            target[i]=cut[i]=0;
        }
    }
};

struct Scheme{
    U irr=0,mix=0;
    array<U,4> code{};
    auto operator<=>(const Scheme&) const=default;
};
struct Rules{
    vector<Scheme> rules;
    Rules(const vector<int>& sz,int q){
        Patterns P(sz,q,all,all);
        set<Scheme> allrules;
        U x=(1u<<P.nx)-1;
        for(auto& p:P.out){
            Scheme b{};
            U privateSet=x&~p.shared;
            for(int j=0;j<int(sz.size());++j){
                auto cell=P.cells[j];
                if(!(cell&p.irregular))continue;
                b.irr|=1u<<j;
                int m=0;
                for(U g:p.g)m+=!!(g&privateSet&cell);
                if(m>1)b.mix|=1u<<j;
            }
            Ass a{p,P,{},{},0,{}};
            a.go();
            for(auto targets:a.ways){
                Scheme r=b;
                int n=0;
                for(int i=0;i<4;++i)if(targets[i]){
                    // Target cell index, packed above 2 10-bit masks
                    U k=find(P.cells.begin(),P.cells.end(),targets[i])-P.cells.begin();
                    U mask=p.g[i]&x,priv=mask&privateSet,sp=popcount(p.g[i]&~x);
                    if(!priv)continue;
                    r.code[n++]=(k<<22)|(sp<<20)|(mask<<10)|priv;
                }
                sort(r.code.rbegin(),r.code.rend());
                allrules.insert(r);
            }
        }
        rules.assign(allrules.begin(),allrules.end());
    }
};
using LL=long long;
constexpr U full=4095;
#include <deque>
#include <fstream>
inline int idx(U x){return countr_zero(x);}
struct Reqs{
    U zero=0,one=0,two=0,irr=0,mix=0;
    auto operator<=>(const Reqs&) const=default;
};
struct Regime{
    vector<Reqs> ok[5];
    U present=0,tight=0;
};
map<pair<vector<int>,int>,Rules> cache;
void compile(Regime& out,const array<U,10>& x,int nx){
    vector<int> sizes;
    U w[9]{};
    for(int j=0;j<nx;){
        int k=j+1;
        while(k<nx&&x[k]==x[j])++k;
        w[sizes.size()]=x[j];sizes.push_back(k-j);j=k;
    }
    U m=0,d=0;
    for(int j=0;j<nx;++j){d|=m&x[j];m|=x[j];}
    for(int q=(nx==8?2:0);q<=20-2*nx;++q){
        auto& r=cache.try_emplace(make_pair(sizes,q),sizes,q).first->second;
        vector<Reqs>& ok=out.ok[q];
        for(auto& a:r.rules){
            Reqs b;
            b.irr=a.irr;b.mix=a.mix;bool possible=true;
            for(U t:a.code){
                if(!t)break;
                U f=w[t>>22],gp=(t>>10)&1023,pv=t&1023;
                U sp=(t>>20)&3,values=0;
                for(U p=pv;p;p&=p-1)values|=x[idx(p)];
                values&=~f;
                if(!sp&&(values&~d)){possible=false;break;}
                for(U p=((1u<<nx)-1)&~gp;p;p&=p-1)
                    if(x[idx(p)]&values){possible=false;break;}
                if(!possible)break;
                if(!sp)b.zero|=values;
                if(sp==1)b.one|=values;
                if(sp==2)b.two|=values;
            }
            if(!possible)continue;
            b.one&=~b.zero;b.two&=~(b.zero|b.one);
            if(!b.irr&&!b.zero&&!b.one&&!b.two){
                ok.clear();ok.push_back(b);break;
            }
            if(find(ok.begin(),ok.end(),b)==ok.end())ok.push_back(b);
        }
        if(!ok.empty())out.present|=1u<<q;
        for(auto& b:ok)if(!b.irr){out.tight|=1u<<q;break;}
    }
}
struct Subsets{
    uint64_t w[8]{};
    void add(U s){w[s>>6]|=1ull<<(s&63);}
    void take(const Subsets& s){for(int i=0;i<8;++i)w[i]&=s.w[i];}
    bool empty()const{return !(w[0]|w[1]|w[2]|w[3]|w[4]|w[5]|w[6]|w[7]);}
};

struct Pair{
    int i,j,k,l;
    U hub_i=0,hub_j=0,leaf_i=0,leaf_j=0;
    U val[512]{},twice[512]{};
    U links=0;
    Subsets miss[512]{};
    Pair(int a,int b,const U* rows):i(a),j(b){
        k=0;l=3;
        while(k==a||k==b)++k;
        while(l==a||l==b)--l;
        U v[9]{},r[3]{},s[3]{};
        for(int z=0;z<9;++z){
            int u=idx(rows[z]>>(3*i)),w=idx(rows[z]>>(3*j));
            v[z]=1u<<(u*3+w);r[u]|=1u<<w;s[w]|=1u<<u;
        }
        for(int u=0;u<3;++u){
            if(popcount(r[u])==2)links|=1u<<(3*i+u);
            if(popcount(s[u])==2)links|=1u<<(3*j+u);
            if(popcount(r[u])==1)leaf_i|=1u<<(3*i+u);
            if(popcount(s[u])==1)leaf_j|=1u<<(3*j+u);
            if(r[u]==7)hub_i=1u<<(3*i+u);
            if(s[u]==7)hub_j=1u<<(3*j+u);
        }
        for(U t=1;t<512;++t){val[t]=val[t-low(t)]|v[idx(t)];twice[t]=twice[t-low(t)]|(val[t-low(t)]&v[idx(t)]);}
        assert(popcount(val[511])==5);
        for(U x=val[511];;x=(x-1)&val[511]){
            for(U t=1;t<512;++t)if((val[t]|x)!=val[511])miss[x].add(t);
            if(!x)break;
        }
    }
};
int nx;
struct Plan{U extra,twos;array<U,10> x;U X[12]{},repeat[5]{};int r=0;Regime* regime=nullptr;};
struct Count{
    LL bad=0,y=0,viable=0,raw=0,ok=0,sized=0;
    LL k[10]{},d[10]{};
    void log(){
        cerr<<" irr "<<bad<<" y "<<y<<" viable "<<viable<<" raw "<<raw<<" ok "<<ok<<" sized "<<sized;
        for(int j=2;j<=9;++j)cerr<<" k"<<j<<" "<<k[j]<<"/"<<d[j];
        cerr<<endl;
    }
};

#include <unordered_set>
#include <cstring>
using Finger=array<uint8_t,16>;
struct Hash{
    size_t operator()(const Finger& f)const{
        uint64_t a,b;
        memcpy(&a,f.data(),8);memcpy(&b,f.data()+8,8);
        a=a*0x9e3779b185ebca87ULL+rotl(b,27);
        a=(a^(a>>31))*0xd6e8feb86659fd93ULL;
        return a^(a>>32);
    }
};
U limit=1u<<26;
vector<Finger> seen;
U recorded=0;
long long output=0;

// Sorting by marginal counts suffices. Retain any remaining duplicates.
Finger signature(const array<U,10>& x,const U* y){
    int cnt[12]{};
    U data[16]{};
    for(int j=0;j<nx;++j)data[j]=x[j];
    for(int j=nx;j<16;++j)data[j]=y[j-nx];
    for(int j=0;j<16;++j)for(U m=data[j];m;m&=m-1)cnt[idx(m)]+=j<nx?16:1;
    int state[4][3]{};
    unsigned code[4]{};
    for(int i=0;i<4;++i){
        int* t=state[i];t[0]=3*i;t[1]=3*i+1;t[2]=3*i+2;
        sort(t,t+3,[&](int a,int b){return cnt[a]<cnt[b];});
        for(int j=0;j<3;++j)code[i]=256*code[i]+cnt[t[j]];
    }
    int order[4]={0,1,2,3};
    sort(order,order+4,[&](int i,int j){return code[i]<code[j];});
    U table[12]{};
    for(int i=0;i<4;++i)for(int j=0;j<3;++j)table[state[order[i]][j]]=(3u-j)<<(2*i);
    Finger f{};
    for(int i=0;i<16;++i){
        U v=255;
        for(U m=data[i];m;m&=m-1)v^=table[idx(m)];
        f[i]=v;
    }
    assert(8<=nx&&nx<=10);
    for(int i=1;i<16;++i){
        int lo=i<nx?0:nx;
        for(int j=i;j>lo&&f[j]<f[j-1];--j)swap(f[j],f[j-1]);
    }
    return f;
}
void accept(const Plan& p,const U* y){
    auto f=signature(p.x,y);
    if(recorded>=limit*3/4){fill(seen.begin(),seen.end(),Finger{});recorded=0;cerr<<"reset"<<endl;}
    U k=Hash{}(f)&(limit-1);
    while(seen[k]!=Finger{}){
        if(seen[k]==f)return;
        k=(k+1)&(limit-1);
    }
    seen[k]=f;
    ++recorded;++output;
    cout.write((const char*)f.data(),16);
}
struct Live{
    uint64_t x=0,y=0;
    void set(int p){
        assert(p<128);
        if(p<64)x|=1ull<<p;else y|=1ull<<(p-64);
    }
    bool any()const{return x||y;}
    void intersect(Live w){x&=w.x;y&=w.y;}
    bool has(Live w)const{return (x&w.x)||(y&w.y);}
    bool same(Live w)const{return x==w.x&&y==w.y;}
};
struct Option{
    U row,where;
};
struct Slot{
    int start;
    U mask;
    vector<Option> choices;
};
struct Task{
    Count& c;deque<Regime> regimes;
    U rows[9]{},hs[512]{},ds[512]{};
    vector<Pair> pairs;
    Subsets contains[4096]{};
    U y[8]{},rep[8]{},gaps[4]{},columns[16]{};

    bool common=false;
    int pos[8]{};
    vector<Slot> slots;
    Live alive{};
    Live allow[6][2][256]{};
    U hits[6]{},doubleY[6]{},joint[6]{};
    Live sparse[6]{},noPrivate[4]{};
    Live lowQ[5]{};
    // A degree-two vertex containing the only pending label.
    U jointGaps=0;
    Live twiceAllowed[4],twoActive[6];
    U noMore(U b,int i,int j){
        for(int h=0;h<4;++h)if(h!=i&&h!=j)b&=~gaps[h];
        return b;
    }

    void partial(int i,bool good,U used,Live& z){
        const auto& p=pairs[i];
        if(!p.links||!gaps[p.i]||!gaps[p.j]||good)return;
        U x=gaps[p.i]&gaps[p.j];
        if(!x){
            if(p.links&columns[1u<<p.i])z.intersect(twiceAllowed[p.j]);
            if(p.links&columns[1u<<p.j])z.intersect(twiceAllowed[p.i]);
            return;
        }
        if(!has_single_bit(x)||!noMore(x,p.i,p.j))return;
        // If a vacant vertex has a leaf neighbor, the other T blocks
        // both belong to a single branch.
        bool possible=true;
        for(int u:{p.i,p.j})if(U f=p.links&columns[1u<<u]){
            U other=p.i+p.j-u;
            U ok=f&~used;
            if(popcount(ok)!=1){possible=false;continue;}
            U otherLeaf=columns[1u<<other]&(p.leaf_i|p.leaf_j);
            bool near=false;
            for(U m:rows)if((m&ok)&&(m&otherLeaf))near=true;
            if(near)possible=false;
        }
        if(!possible)z.intersect(twoActive[i]);
    }
    U markedMask[128]{};
    U nlive=0;
    Live withMarks[256]{};
    void markExtra(U yb,int pos){
        markedMask[pos]=yb;
        for(U z=yb;;z=(z-1)&yb){
            withMarks[z].set(pos);
            if(!z)break;
        }
        for(int u=0;u<4;++u){
            U unique=gaps[u]&~jointGaps;
            if(!(unique&~yb) && popcount(yb)+popcount(unique)<=12-nx)
                twiceAllowed[u].set(pos);
        }
        for(int i=0;i<6;++i){
            const auto& p=pairs[i];
            U a=gaps[p.i],b=gaps[p.j];
            if(a&b&yb)twoActive[i].set(pos);
        }
    }
    Live commonLive{};
    void scanIrregular(U h){
        commonLive=Live{};
        if(!common)return;
        // Unmarked Y labels must meet at most one block in each
        // of two columns with a common gap.
        for(U s=0;s<nlive;++s){
            U hv=h;
            if(markedMask[s]){
                hv=0;
                for(U b=((1u<<(16-nx))-1)&~markedMask[s];b;b&=b-1)
                    hv|=y[idx(b)];
            }
            U good=0;
            for(int i=0;i<4;++i)if(popcount(hv&columns[1u<<i])<=1){
                if(good&gaps[i])commonLive.set(s);
                good|=gaps[i];
            }
        }
    }
    U optionBlock[12]{};
    Live optionLive[12]{};
    int nopt=0;
    void option(U b,U l){
        if(popcount(b)!=2||!withMarks[b].any())return;
        int i=idx(b),j=idx(b-low(b)); assert(i<8&&j<8);U m=y[i]&y[j]&l;
        if(!m||m&d3)return;
        assert(nopt<12);
        optionBlock[nopt]=m;
        optionLive[nopt++]=withMarks[b];
    }
    bool canIrregular(U t,Live w){
        if(w.has(commonLive))return true;
        for(int i=0;i<nopt;++i)if(!(optionBlock[i]&hs[t])&&w.has(optionLive[i]))return true;
        return false;
    }
    int qmin=0;
    Task(Count& stats,const array<string,9>& table):c(stats){
        for(int z=0;z<9;++z)for(int i=0;i<4;++i)rows[z]|=1u<<(3*i+table[z][i]-'0');
        for(int i=0;i<4;++i)for(int j=0;j<i;++j)pairs.emplace_back(j,i,rows);
        for(int i=0;i<16;++i)for(int j=0;j<4;++j)if(i>>j&1)columns[i]|=7u<<(3*j);
        for(U t=1;t<512;++t){
            auto prior=t-low(t),v=rows[idx(t)];
            hs[t]=hs[prior]|v;
            ds[t]=ds[prior]|(hs[prior]&v);
            if(popcount(t)<3||popcount(t)>nx)continue;
            for(U sub=hs[t];;sub=(sub-1)&hs[t]){
                contains[sub].add(t);
                if(!sub)break;
            }
        }
    }
    vector<Plan> plans[512],standard[512][5];
    void make(U t,U avail,int room,U* freq,U extra){
        if(room){
            for(U a=avail;a;a&=a-1){
                auto z=idx(a);
                if(freq[z]>=5)continue;
                ++freq[z];make(t,a,room-1,freq,extra|rows[z]);--freq[z];
            }
            return;
        }
        Plan p{extra,0,{}};
        for(int j=0;j<9;++j)if(freq[j]>1)p.twos|=1u<<j;
        int b=0;
        for(int sz=5;sz;--sz)for(int j=0;j<9;++j)if(int(freq[j])==sz){
            if(sz>1)p.repeat[p.r++]=rows[j];
            for(U z=0;z<freq[j];++z){
                for(U h=rows[j];h;h&=h-1)p.X[idx(h)]|=1u<<b;
                p.x[b++]=rows[j];
            }
        }
        regimes.emplace_back();p.regime=&regimes.back();
        compile(*p.regime,p.x,nx);
        if(!p.regime->present)return;
        assert(b==nx);
        plans[t].push_back(p);
        int cap=0,count=0,multi=0;
        for(U j=0;j<9;++j){
            if(freq[j]>3)continue;
            count+=freq[j]>0;multi+=freq[j]>1;cap+=min(2u,freq[j]);
        }
        for(int q=0;q<=20-2*nx;++q)if(min(cap,count+min(2,multi))>=2*nx+q-12)
            standard[t][q].push_back(p);
    }
    void generate(){
        for(U t=1;t<512;++t)if(popcount(t)>=3&&popcount(t)<=nx){
            U f[9]{};
            for(int j=0;j<9;++j)f[j]=t>>j&1;
            make(t,t,nx-popcount(t),f,0);
        }
    }
    U Y[12]{},hh=0,dd=0;
    Live exact[5];
    bool ready=false;
    Live whole(U mask)const{return withMarks[mask>>nx];}
    void getY(){
        if(ready)return;
        ready=true;
        fill(begin(Y),end(Y),0);
        for(int j=0;j<16-nx;++j)
            for(U r=y[j];r;r&=r-1)Y[idx(r)]|=1u<<(nx+j);
    }
    void imask(const Plan& p,U& irr,U& mix,Live w){
        getY();
        U F[4]{};
        for(int k=0;k<p.r;++k){
            U row=p.repeat[k];
            for(int j=0;j<4;++j)F[j]=idx(row&(7u<<(3*j)));
            for(int h=0;h<4;++h)for(int n=0;n<4;++n)if(h!=n){
                int i=F[h],j=F[n];
                U a=p.X[i]|Y[i],b=p.X[j]|Y[j];
                if(!(a&~b)||popcount(a|b)>6||!w.has(whole(a|b)))continue;
                for(int u=3*h;u<3*h+3;++u)if(u!=i){
                    U c=p.X[u]|Y[u];
                    if(popcount(c)>4)continue;
                    auto give=[&](U ints){
                        if(popcount(ints)>4||!w.has(whole(a|b|ints)))return;
                        irr|=1u<<k;
                        if(popcount(a|b|ints)<=6)mix|=1u<<k;
                    };
                    if(!(gaps[h]&gaps[n])){
                        if(c==(gaps[n]<<nx))give(c);
                    }else for(int v=3*n;v<3*n+3;++v)if(v!=j)give(c|p.X[v]|Y[v]);
                }
            }
        }
    }
    bool keep(const Plan& p,Live w,bool may,int q){
        auto& m=*p.regime;
        U candidates=may?m.present:m.tight;
        if(!(candidates>>q))return false;
        U irr=0,mix=0;
        bool init=false;
        for(int i=q;i<=20-2*nx;++i)if((candidates>>i&1)&&w.has(exact[i])){
            for(auto& z:m.ok[i]){
                if((z.zero&hh)||(z.one&dd)||(z.two&d3))continue;
                if(z.irr){
                    if(!may)continue;
                    if(!init){imask(p,irr,mix,w);init=true;}
                    if((z.irr&~irr)||(z.mix&~mix))continue;
                    ++c.bad;
                }
                return true;
            }
        }
        return false;
    }
    void emit(U t,U need,Live w,U vary,bool irr){
        int k=popcount(t),q=qmin;
        while(!w.has(lowQ[q]))++q;
        auto& pool=irr?plans[t]:standard[t][q];
        for(auto& p:pool)if(!(need&~p.extra)){
            auto z=w;
            if(vary){
                for(U v=vary;v;v&=v-1){
                    int j=idx(v);
                    auto& r=pairs[j];
                    if(popcount(joint[j]|r.val[p.twos])>=2)z.intersect(sv[j]);
                }
                if(!z.any())continue;
            }
            if(!keep(p,z,irr,q))continue;
            ++c.sized;++c.d[k];accept(p,y);
        }
    }
    Live sv[6];
    void place(U h,U d){
        ++c.y;
        Subsets a=contains[full^h];
        if(a.empty())return;
        Live passes[6];
        ready=false;hh=h;dd=d;nopt=0;U marked=0,check=0;
        for(int i=0;i<6;++i){
            const auto& p=pairs[i];
            U required=0,used=0;
            bool good=p.hub_i&&p.hub_j;
            bool li=false,lj=false;
            for(U b=gaps[p.j]&~gaps[p.i];b;b&=b-1){
                U v=y[idx(b)];
                if(!(v&p.hub_i))good=false;
                used|=v&(7u<<(3*p.i));
                if(v&p.leaf_i){required|=low(b);li=true;}
            }
            for(U b=gaps[p.i]&~gaps[p.j];b;b&=b-1){
                U v=y[idx(b)];
                if(!(v&p.hub_j))good=false;
                used|=v&(7u<<(3*p.j));
                if(v&p.leaf_j){required|=low(b);lj=true;}
            }
            auto w=allow[i][good][required];Live z=w;
            if(li)z.intersect(noPrivate[p.i]);
            if(lj)z.intersect(noPrivate[p.j]);
            if(!(gaps[p.i]&gaps[p.j])&&(p.links&~used)){
                z=Live{};w.intersect(sparse[i]);
            }
            partial(i,good,used,z);
            option(gaps[p.j],7u<<(3*p.i));option(gaps[p.i],7u<<(3*p.j));
            if(z.same(alive))continue;
            U hit=0,twin=0;
            for(U b=((1u<<(16-nx))-1)&~(gaps[p.i]|gaps[p.j]);b;b&=b-1){
                U v=p.val[rep[idx(b)]];
                twin|=hit&v;hit|=v;
            }
            if(popcount(twin)>=2)w=z;
            if(!w.any()){
                a.take(p.miss[hit]);
                if(a.empty())return;
            }else{
                marked|=1u<<i;hits[i]=hit;passes[i]=w;sv[i]=z;
                doubleY[i]=twin;
                if(!w.same(z))check|=1u<<i;
            }
        }
        ++c.viable;scanIrregular(h);
        for(int j=0;j<8;++j)for(auto b=a.w[j];b;b&=b-1){
            U t=64*j+countr_zero(b);
            bool irr=canIrregular(t,alive);
            if(!irr&&standard[t][qmin].empty())continue;
            ++c.raw;
            U need=full^(d|ds[t]|(hs[t]&h));
            if(nx==popcount(t)&&need)continue;
            Live w=alive;
            U vary=0;
            for(U z=marked;z;z&=z-1){
                int k=idx(z);auto& p=pairs[k];
                if((hits[k]|p.val[t])!=p.val[511])continue;
                auto use=passes[k];
                if(check>>k&1){
                    U db=doubleY[k]|p.twice[t]|(hits[k]&p.val[t]);
                    if(popcount(db)>=2)use=sv[k];
                    else{vary|=1u<<k;joint[k]=db;}
                }
                w.intersect(use);
                if(!w.any())break;
            }
            if(w.any()){
                ++c.ok;
                ++c.k[popcount(t)];
                emit(t,need,w,vary,irr&&canIrregular(t,w));
            }
        }
    }
    U d3=0;
    void go(int i=0,U h=0,U d=0,U e=0){
        if(i==16-nx){d3=e;place(h,d);return;}
        auto &o=slots[i];
        for(int j=(!i||o.start)?0:pos[i-1];j<int(o.choices.size());++j){
            auto w=o.choices[j];
            pos[i]=j;y[i]=w.row;rep[i]=w.where;
            go(i+1,h|w.row,d|(h&w.row),e|(d&w.row));
        }
    }
    void fillMasks(){
        U repeated=0;
        for(int i=0;i<4;++i)for(int j=0;j<i;++j)repeated|=gaps[i]&gaps[j];
        if(bool(repeated)!=common)return;
        alive=Live{};
        qmin=5;
        fill(begin(exact),end(exact),Live{});
        fill(begin(lowQ),end(lowQ),Live{});
        fill(begin(noPrivate),end(noPrivate),Live{});
        fill(begin(sparse),end(sparse),Live{});
        int count=0;
        for(auto& a:allow)for(auto& b:a)fill(begin(b),end(b),Live{});
        jointGaps=repeated;
        fill(begin(withMarks),end(withMarks),Live{});
        fill(begin(twiceAllowed),end(twiceAllowed),Live{});
        fill(begin(twoActive),end(twoActive),Live{});
        for(U yb=0;yb<(1u<<(16-nx));++yb){
            if(popcount(yb)>20-2*nx)continue;
            U miss=repeated|yb;
            U dirty=0;
            for(int i=0;i<4;++i)if(gaps[i]&&!(gaps[i]&~miss))dirty|=1u<<i;
            if(!common&&!dirty)continue;
            exact[popcount(yb)].set(count);alive.set(count);markExtra(yb,count);
            qmin=min(qmin,popcount(yb));
            for(int j=popcount(yb);j<=4;++j)lowQ[j].set(count);
            for(int j=0;j<4;++j)if(!(gaps[j]&~miss))noPrivate[j].set(count);
            for(int j=0;j<6;++j){
                auto& p=pairs[j];
                if(popcount((gaps[p.i]|gaps[p.j])&~miss)<2)sparse[j].set(count);
            }
            for(int j=0;j<6;++j){
                auto& p=pairs[j];
                bool weak=(gaps[p.i]&gaps[p.j])||((dirty>>p.i&1)||(dirty>>p.j&1));
                for(U z=miss;;z=(z-1)&miss){
                    allow[j][1][z].set(count);
                    if(weak)allow[j][0][z].set(count);
                    if(!z)break;
                }
            }
            ++count;
        }
        nlive=count;if(alive.any())go();
    }
    void masks(U from=1){
        if(int(slots.size())==16-nx){
            fillMasks();return;
        }
        int room=8-(16-nx-int(slots.size()));
        for(int j=0;j<4;++j)room-=popcount(gaps[j]);
        if(!common)room=0;
        U bit=1u<<slots.size();
        for(U s=from;s<15;++s){
            if(popcount(s)>1+room)continue;
            bool ok=true;
            for(int j=0;j<4;++j)if((s>>j&1)&&popcount(gaps[j])>=2)ok=false;
            if(!ok)continue;
            Slot a{slots.empty()||slots.back().mask!=s,s,{}};
            map<U,U> distinct;
            for(int j=0;j<9;++j)distinct[rows[j]&~columns[s]]=1u<<j;
            assert(int(distinct.size())==9-2*popcount(s));
            for(auto [r,v]:distinct)a.choices.push_back({r,v});
            slots.push_back(move(a));
            for(int j=0;j<4;++j)if(s>>j&1)gaps[j]|=bit;
            masks(s);
            for(int j=0;j<4;++j)gaps[j]&=~bit;
            slots.pop_back();
        }
    }
};
int main(int argc,char** argv){
    ios::sync_with_stdio(false);cin.tie(nullptr);
    assert(3<=argc&&argc<=5);
    nx=stoi(argv[1]);assert(nx>=8&&nx<=10);
    int mode=stoi(argv[2]);assert(0<=mode&&mode<=1);
    int lo=argc>=4?stoi(argv[3]):0,hi=argc>=5?stoi(argv[4]):632;
    seen.resize(limit);
    Count c;
    int n=0;
    array<string,9> tab;
    while(n<hi&&cin>>tab[0]){
        for(int i=1;i<9;++i)cin>>tab[i];
        assert(cin);
        if(n++<lo)continue;
#ifdef STOP_FILE
        if(ifstream("pause4").good()){cerr<<"Paused before "<<n-1<<endl;return 3;}
#endif
        Task t(c,tab);
        t.generate();t.common=mode;t.masks();
        if(n<lo+5||!(n%5)){cerr<<n<<" records "<<output;c.log();}
    }
    assert(n==hi&&cout);
    cerr<<"Final "<<n<<" records "<<output;c.log();
}
```

### ninefast.cpp

SHA-256 with LF line endings is `aa77501d6ec9a1776927b667e5a1bca3c86014fe6551376e14e1587f177bc0fd`.

```cpp
// Common ternary gap at nine complete labels. Projection stage. C++20.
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
constexpr U all=65535, bin=15;
using Gaps=array<U,4>;
using Ternary=array<U,3>;
using Mat=array<Ternary,4>;
struct Binary {U a,b;U pin=0;};
using Family=array<Binary,4>;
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
        if(nx+marked<=12)special(y,0);
    }
    void special(U rest,U met){
        if(!rest){visit(0,met,0,0,0);return;}
        int room=12;
        U prev=0,free=0;
        for(int i=0;i<4;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        U x=low(rest);
        for(U j=free;j;j=(j-1)&free){
            if(prev&j&~(j<<1))continue;
            if(room-popcount(j)<nx+popcount(rest)-1)continue;
            for(int i=0;i<4;++i)if(j>>i&1)g[i]|=x;
            special(rest-x,met|j);
            for(int i=0;i<4;++i)g[i]&=~x;
        }
    }
    // X labels are ordered by cell. Within a cell prefer smaller owner masks.
    // In each group of indistinguishable binary columns take a prefix.
    void visit(int t,U met,U paired,U single,U own){
        int room=12;
        U free=0,prev=0;
        for(int i=0;i<4;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            else if(!(met>>i&1))return;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        if(room<nx-t+(4-popcount(met)+1)/2)return;
        if(popcount(single)>9)return;
        if(t==nx){
            if(met!=bin)return;
            U bad=0,unavailable=0;

            for(U f:cells){
                U pr=f&single;

                if(!pr)continue;
                U oi=0;
                for(U h=pr;h;h&=h-1)oi|=m[countr_zero(h)];
                if(popcount(oi)>1){
                    if(!(mix&f)||popcount(f)>3)return;
                    if(popcount(single)>=7&&popcount(pr)>2)return;
                }
                for(U h=oi;h;h&=h-1)if(f&~g[countr_zero(h)]){
                    unavailable|=low(h);bad|=f;
                }
            }
            if(popcount(paired)+popcount(paired|unavailable)>4)return;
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
            for(int i=0;i<4;++i)if(j>>i&1)g[i]|=x;
            visit(t+1,priv?met:met|j,pa,priv?single|x:single,o);
            for(int i=0;i<4;++i)g[i]&=~x;
        }
    }
};
struct Ass{
    const Pattern& p;
    const Patterns& P;
    U target[4]{},cut[4]{};
    int nr=0;
    set<array<U,4>> ways;
    void go(int pos=0,U avoid=0){
        if(pos==int(p.needs.size())){
            ++nr;ways.insert({target[0],target[1],target[2],target[3]});
            return;
        }
        auto [a,no]=p.needs[pos];
        U f=P.cell[countr_zero(a)];
        if(f&avoid)return;
        for(int i=0;i<4;++i)if(!(no>>i&1)&&target[i]==f&&popcount(cut[i]&a)==1){
            go(pos+1,avoid);return;
        }
        for(int i=0;i<4;++i)if(!(no>>i&1)&&!target[i]){

            U more=avoid;
            target[i]=f;
            U pool=f&~(p.g[i]|a);
            for(U u=pool;;u=(u-1)&pool){
                cut[i]=u|low(a);
                go(pos+1,more);
                if(!u)break;
            }
            target[i]=cut[i]=0;
        }
    }
};

struct Scheme{
    U irr=0,mix=0;
    array<U,4> code{};
    auto operator<=>(const Scheme&) const=default;
};
struct Rules{
    vector<Scheme> rules;
    Rules(const vector<int>& sz,int q){
        Patterns P(sz,q,all,all);
        set<Scheme> allrules;
        U x=(1u<<P.nx)-1;
        for(auto& p:P.out){
            Scheme b{};
            U privateSet=x&~p.shared;
            for(int j=0;j<int(sz.size());++j){
                auto cell=P.cells[j];
                if(!(cell&p.irregular))continue;
                b.irr|=1u<<j;
                int m=0;
                for(U g:p.g)m+=!!(g&privateSet&cell);
                if(m>1)b.mix|=1u<<j;
            }
            Ass a{p,P,{},{},0,{}};
            a.go();
            for(auto targets:a.ways){
                Scheme r=b;
                int n=0;
                for(int i=0;i<4;++i)if(targets[i]){
                    // Target cell index, packed above 2 10-bit masks
                    U k=find(P.cells.begin(),P.cells.end(),targets[i])-P.cells.begin();
                    U mask=p.g[i]&x,priv=mask&privateSet,sp=popcount(p.g[i]&~x);
                    if(!priv)continue;
                    r.code[n++]=(k<<22)|(sp<<20)|(mask<<10)|priv;
                }
                sort(r.code.rbegin(),r.code.rend());
                allrules.insert(r);
            }
        }
        rules.assign(allrules.begin(),allrules.end());
    }
};
using LL=long long;
constexpr U full=4095;
#include <deque>
#include <fstream>
inline int idx(U x){return countr_zero(x);}
struct Reqs{
    U zero=0,one=0,two=0,irr=0,mix=0;
    auto operator<=>(const Reqs&) const=default;
};
struct Regime{
    vector<Reqs> ok[5];
    U present=0,tight=0;
};
map<pair<vector<int>,int>,Rules> cache;
void compile(Regime& out,const array<U,10>& x,int nx){
    vector<int> sizes;
    U w[9]{};
    for(int j=0;j<nx;){
        int k=j+1;
        while(k<nx&&x[k]==x[j])++k;
        w[sizes.size()]=x[j];sizes.push_back(k-j);j=k;
    }
    U m=0,d=0;
    for(int j=0;j<nx;++j){d|=m&x[j];m|=x[j];}
    for(int q=(nx==8?2:0);q<=20-2*nx;++q){
        auto& r=cache.try_emplace(make_pair(sizes,q),sizes,q).first->second;
        vector<Reqs>& ok=out.ok[q];
        for(auto& a:r.rules){
            Reqs b;
            b.irr=a.irr;b.mix=a.mix;bool possible=true;
            for(U t:a.code){
                if(!t)break;
                U f=w[t>>22],gp=(t>>10)&1023,pv=t&1023;
                U sp=(t>>20)&3,values=0;
                for(U p=pv;p;p&=p-1)values|=x[idx(p)];
                values&=~f;
                if(!sp&&(values&~d)){possible=false;break;}
                for(U p=((1u<<nx)-1)&~gp;p;p&=p-1)
                    if(x[idx(p)]&values){possible=false;break;}
                if(!possible)break;
                if(!sp)b.zero|=values;
                if(sp==1)b.one|=values;
                if(sp==2)b.two|=values;
            }
            if(!possible)continue;
            b.one&=~b.zero;b.two&=~(b.zero|b.one);
            if(!b.irr&&!b.zero&&!b.one&&!b.two){
                ok.clear();ok.push_back(b);break;
            }
            if(find(ok.begin(),ok.end(),b)==ok.end())ok.push_back(b);
        }
        if(!ok.empty())out.present|=1u<<q;
        for(auto& b:ok)if(!b.irr){out.tight|=1u<<q;break;}
    }
}
struct Subsets{
    uint64_t w[8]{};
    void add(U s){w[s>>6]|=1ull<<(s&63);}
    void take(const Subsets& s){for(int i=0;i<8;++i)w[i]&=s.w[i];}
    bool empty()const{return !(w[0]|w[1]|w[2]|w[3]|w[4]|w[5]|w[6]|w[7]);}
};

struct Pair{
    int i,j,k,l;
    U hub_i=0,hub_j=0,leaf_i=0,leaf_j=0;
    U val[512]{},twice[512]{};
    U links=0;
    Subsets miss[512]{};
    Pair(int a,int b,const U* rows):i(a),j(b){
        k=0;l=3;
        while(k==a||k==b)++k;
        while(l==a||l==b)--l;
        U v[9]{},r[3]{},s[3]{};
        for(int z=0;z<9;++z){
            int u=idx(rows[z]>>(3*i)),w=idx(rows[z]>>(3*j));
            v[z]=1u<<(u*3+w);r[u]|=1u<<w;s[w]|=1u<<u;
        }
        for(int u=0;u<3;++u){
            if(popcount(r[u])==2)links|=1u<<(3*i+u);
            if(popcount(s[u])==2)links|=1u<<(3*j+u);
            if(popcount(r[u])==1)leaf_i|=1u<<(3*i+u);
            if(popcount(s[u])==1)leaf_j|=1u<<(3*j+u);
            if(r[u]==7)hub_i=1u<<(3*i+u);
            if(s[u]==7)hub_j=1u<<(3*j+u);
        }
        for(U t=1;t<512;++t){val[t]=val[t-low(t)]|v[idx(t)];twice[t]=twice[t-low(t)]|(val[t-low(t)]&v[idx(t)]);}
        assert(popcount(val[511])==5);
        for(U x=val[511];;x=(x-1)&val[511]){
            for(U t=1;t<512;++t)if((val[t]|x)!=val[511])miss[x].add(t);
            if(!x)break;
        }
    }
};
int nx;
struct Plan{U extra,twos;array<U,10> x;U X[12]{},repeat[5]{};int r=0;Regime* regime=nullptr;};
struct Count{
    LL bad=0,y=0,viable=0,raw=0,ok=0,sized=0;
    LL k[10]{},d[10]{};
    void log(){
        cerr<<" irr "<<bad<<" y "<<y<<" viable "<<viable<<" raw "<<raw<<" ok "<<ok<<" sized "<<sized;
        for(int j=2;j<=9;++j)cerr<<" k"<<j<<" "<<k[j]<<"/"<<d[j];
        cerr<<endl;
    }
};

#include <unordered_set>
#include <cstring>
using Finger=array<uint8_t,16>;
struct Hash{
    size_t operator()(const Finger& f)const{
        uint64_t a,b;
        memcpy(&a,f.data(),8);memcpy(&b,f.data()+8,8);
        a=a*0x9e3779b185ebca87ULL+rotl(b,27);
        a=(a^(a>>31))*0xd6e8feb86659fd93ULL;
        return a^(a>>32);
    }
};
U limit=1u<<26;
vector<Finger> seen;
U recorded=0;
long long output=0;

// Sorting by marginal counts suffices. Retain any remaining duplicates.
Finger signature(const array<U,10>& x,const U* y){
    int cnt[12]{};
    U data[16]{};
    for(int j=0;j<nx;++j)data[j]=x[j];
    for(int j=nx;j<16;++j)data[j]=y[j-nx];
    for(int j=0;j<16;++j)for(U m=data[j];m;m&=m-1)cnt[idx(m)]+=j<nx?16:1;
    int state[4][3]{};
    unsigned code[4]{};
    for(int i=0;i<4;++i){
        int* t=state[i];t[0]=3*i;t[1]=3*i+1;t[2]=3*i+2;
        sort(t,t+3,[&](int a,int b){return cnt[a]<cnt[b];});
        for(int j=0;j<3;++j)code[i]=256*code[i]+cnt[t[j]];
    }
    int order[4]={0,1,2,3};
    sort(order,order+4,[&](int i,int j){return code[i]<code[j];});
    U table[12]{};
    for(int i=0;i<4;++i)for(int j=0;j<3;++j)table[state[order[i]][j]]=(3u-j)<<(2*i);
    Finger f{};
    for(int i=0;i<16;++i){
        U v=255;
        for(U m=data[i];m;m&=m-1)v^=table[idx(m)];
        f[i]=v;
    }
    assert(8<=nx&&nx<=10);
    for(int i=1;i<16;++i){
        int lo=i<nx?0:nx;
        for(int j=i;j>lo&&f[j]<f[j-1];--j)swap(f[j],f[j-1]);
    }
    return f;
}
void accept(const Plan& p,const U* y){
    auto f=signature(p.x,y);
    if(recorded>=limit*3/4){fill(seen.begin(),seen.end(),Finger{});recorded=0;cerr<<"reset"<<endl;}
    U k=Hash{}(f)&(limit-1);
    while(seen[k]!=Finger{}){
        if(seen[k]==f)return;
        k=(k+1)&(limit-1);
    }
    seen[k]=f;
    ++recorded;++output;
    cout.write((const char*)f.data(),16);
}
struct Live{
    uint64_t x=0,y=0;
    void set(int p){
        assert(p<128);
        if(p<64)x|=1ull<<p;else y|=1ull<<(p-64);
    }
    bool any()const{return x||y;}
    void intersect(Live w){x&=w.x;y&=w.y;}
    bool has(Live w)const{return (x&w.x)||(y&w.y);}
    bool same(Live w)const{return x==w.x&&y==w.y;}
};
struct Option{
    U row,where;
};
struct Slot{
    int start;
    U mask;
    vector<Option> choices;
};
struct Task{
    Count& c;deque<Regime> regimes;
    U rows[9]{},hs[512]{},ds[512]{};
    vector<Pair> pairs;
    Subsets contains[4096]{};
    U y[8]{},rep[8]{},gaps[4]{},columns[16]{};

    bool common=false;
    int pos[8]{};
    vector<Slot> slots;
    Live alive{};
    Live allow[6][2][256]{};
    U hits[6]{},doubleY[6]{},joint[6]{};
    Live sparse[6]{},noPrivate[4]{};
    Live lowQ[5]{};
    // A degree-two vertex containing the only pending label.
    U jointGaps=0;
    Live twiceAllowed[4],twoActive[6];
    U noMore(U b,int i,int j){
        for(int h=0;h<4;++h)if(h!=i&&h!=j)b&=~gaps[h];
        return b;
    }

    void partial(int i,bool good,U used,Live& z){
        const auto& p=pairs[i];
        if(!p.links||!gaps[p.i]||!gaps[p.j]||good)return;
        U x=gaps[p.i]&gaps[p.j];
        if(!x){
            if(p.links&columns[1u<<p.i])z.intersect(twiceAllowed[p.j]);
            if(p.links&columns[1u<<p.j])z.intersect(twiceAllowed[p.i]);
            return;
        }
        if(!has_single_bit(x)||!noMore(x,p.i,p.j))return;
        // If a vacant vertex has a leaf neighbor, the other T blocks
        // both belong to a single branch.
        bool possible=true;
        for(int u:{p.i,p.j})if(U f=p.links&columns[1u<<u]){
            U other=p.i+p.j-u;
            U ok=f&~used;
            if(popcount(ok)!=1){possible=false;continue;}
            U otherLeaf=columns[1u<<other]&(p.leaf_i|p.leaf_j);
            bool near=false;
            for(U m:rows)if((m&ok)&&(m&otherLeaf))near=true;
            if(near)possible=false;
        }
        if(!possible)z.intersect(twoActive[i]);
    }
    U markedMask[128]{};
    U nlive=0;
    Live withMarks[256]{};
    void markExtra(U yb,int pos){
        markedMask[pos]=yb;
        for(U z=yb;;z=(z-1)&yb){
            withMarks[z].set(pos);
            if(!z)break;
        }
        for(int u=0;u<4;++u){
            U unique=gaps[u]&~jointGaps;
            if(!(unique&~yb) && popcount(yb)+popcount(unique)<=12-nx)
                twiceAllowed[u].set(pos);
        }
        for(int i=0;i<6;++i){
            const auto& p=pairs[i];
            U a=gaps[p.i],b=gaps[p.j];
            if(a&b&yb)twoActive[i].set(pos);
        }
    }
    Live commonLive{};
    U optionBlock[12]{};
    Live optionLive[12]{};
    int nopt=0;
    void option(U b,U l){
        if(popcount(b)!=2||!withMarks[b].any())return;
        int i=idx(b),j=idx(b-low(b)); assert(i<8&&j<8);U m=y[i]&y[j]&l;
        if(!m||m&d3)return;
        assert(nopt<12);
        optionBlock[nopt]=m;
        optionLive[nopt++]=withMarks[b];
    }
    bool canIrregular(U t,Live w){
        if(w.has(commonLive))return true;
        for(int i=0;i<nopt;++i)if(!(optionBlock[i]&hs[t])&&w.has(optionLive[i]))return true;
        return false;
    }
    int qmin=0;
    Task(Count& stats,const array<string,9>& table):c(stats){
        for(int z=0;z<9;++z)for(int i=0;i<4;++i)rows[z]|=1u<<(3*i+table[z][i]-'0');
        for(int z=0;z<9;++z)for(int i=0;i<4;++i)posByRoot[z][i]=idx(rows[z]&(7u<<(3*i)));
        for(int i=0;i<4;++i)for(int j=0;j<i;++j)pairs.emplace_back(j,i,rows);
        for(int i=0;i<16;++i)for(int j=0;j<4;++j)if(i>>j&1)columns[i]|=7u<<(3*j);
        for(U t=1;t<512;++t){
            auto prior=t-low(t),v=rows[idx(t)];
            hs[t]=hs[prior]|v;
            ds[t]=ds[prior]|(hs[prior]&v);
            if(popcount(t)<3||popcount(t)>nx)continue;
            for(U sub=hs[t];;sub=(sub-1)&hs[t]){
                contains[sub].add(t);
                if(!sub)break;
            }
        }
    }
    vector<Plan> plans[512],standard[512][5];
    void make(U t,U avail,int room,U* freq,U extra){
        if(room){
            for(U a=avail;a;a&=a-1){
                auto z=idx(a);
                if(freq[z]>=5)continue;
                ++freq[z];make(t,a,room-1,freq,extra|rows[z]);--freq[z];
            }
            return;
        }
        Plan p{extra,0,{}};
        for(int j=0;j<9;++j)if(freq[j]>1)p.twos|=1u<<j;
        int b=0;
        for(int sz=5;sz;--sz)for(int j=0;j<9;++j)if(int(freq[j])==sz){
            if(sz>1)p.repeat[p.r++]=j;
            for(U z=0;z<freq[j];++z){
                for(U h=rows[j];h;h&=h-1)p.X[idx(h)]|=1u<<b;
                p.x[b++]=rows[j];
            }
        }
        regimes.emplace_back();p.regime=&regimes.back();
        compile(*p.regime,p.x,nx);
        if(!p.regime->present)return;
        assert(b==nx);
        plans[t].push_back(p);
        int cap=0,count=0,multi=0;
        for(U j=0;j<9;++j){
            if(freq[j]>3)continue;
            count+=freq[j]>0;multi+=freq[j]>1;cap+=min(2u,freq[j]);
        }
        for(int q=0;q<=20-2*nx;++q)if(min(cap,count+min(2,multi))>=2*nx+q-12)
            standard[t][q].push_back(p);
    }
    void generate(){
        for(U t=1;t<512;++t)if(popcount(t)>=3&&popcount(t)<=nx){
            U f[9]{};
            for(int j=0;j<9;++j)f[j]=t>>j&1;
            make(t,t,nx-popcount(t),f,0);
        }
    }
    U Y[12]{},hh=0,dd=0;
    Live exact[5];
    bool ready=false;
    Live whole(U mask)const{return withMarks[mask>>nx];}
    void getY(){
        if(ready)return;
        ready=true;
        fill(begin(Y),end(Y),0);
        for(int j=0;j<16-nx;++j)
            for(U r=y[j];r;r&=r-1)Y[idx(r)]|=1u<<(nx+j);
    }
    // Fast path at nine complete labels, only with a common gap.
    // Record once per set of incomplete rows the options possible
    // for an irregular root on each of the nine outline vertices.
    struct Seed { U i,j,u,v,held,needed; };
    Seed seeds[9][48]{};
    U nseed[9]{},hasSeed=0;
    U posByRoot[9][4]{};
    void pair9(int h,int n,int ca,int cb){
        // If there is no common gap in this pair, ca is the
        // row block on precisely the two gaps of n, cb=-1.
        U yn=0;
        if(cb<0)yn=gaps[n];
        else yn=((((1u<<16)-1)^511u)&~(Y[ca]|(gaps[h]<<9)))>>9
               |((((1u<<16)-1)^511u)&~(Y[cb]|(gaps[n]<<9)))>>9;
        if(!withMarks[yn].any())return;
        for(int t=0;t<9;++t){
            U i=posByRoot[t][h],j=posByRoot[t][n];
            if(int(i)==ca||int(j)==cb)continue;
            if(cb<0){
                if(Y[i]||Y[j])continue;
            }
            U u=cb<0?ca:9*h+3-ca-i;
            U v=cb<0?12:9*n+3-cb-j;
            assert(nseed[t]<48);
            seeds[t][nseed[t]++]={i,j,u,v,yn,(Y[i]|Y[j]|Y[u]|(v<12?Y[v]:0))>>9};
            assert(seeds[t][nseed[t]-1].needed==yn);
            hasSeed|=1u<<t;
            if(cb>=0){commonLive.x|=withMarks[yn].x;commonLive.y|=withMarks[yn].y;}
        }
    }
    void pre9(){
        getY();
        commonLive=Live{};
        fill(begin(nseed),end(nseed),0);hasSeed=0;
        int big[4]={-1,-1,-1,-1};
        for(int i=0;i<12;++i)if(popcount(Y[i])>=3){
            assert(big[i/3]==-1);
            big[i/3]=i;
        }
        for(int h=0;h<4;++h)for(int n=0;n<4;++n)if(h!=n){
            // At least three of the five active Y rows in each
            // coordinate are not marked, and must use its large block.
            if(gaps[h]&gaps[n]){
                if(big[h]>=0&&big[n]>=0)pair9(h,n,big[h],big[n]);
            }else{
                for(int u=3*h;u<3*h+3;++u)if(Y[u]==(gaps[n]<<9))pair9(h,n,u,-1);
            }
        }
    }
    void imask(const Plan& p,U& irr,U& mix,Live w){
        for(int k=0;k<p.r;++k){
            U t=p.repeat[k];
            for(int m=0;m<int(nseed[t]);++m){
                auto [i,j,u,v,mask,needed]=seeds[t][m];
                if(!w.has(withMarks[mask]))continue;
                if(v==12&&p.X[u])continue;
                U a=p.X[i]|Y[i],b=p.X[j]|Y[j];
                if(!(a&~b)||popcount(a|b)>6)continue;
                U c=p.X[u]|Y[u];
                if(v<12)c|=p.X[v]|Y[v];
                if(popcount(c)>4)continue;
                irr|=1u<<k;
                if(popcount(a|b|c)<=6){mix|=1u<<k;break;}
            }
        }
    }
    bool keep(const Plan& p,Live w,bool may,int q){
        auto& m=*p.regime;
        U candidates=may?m.present:m.tight;
        if(!(candidates>>q))return false;
        U irr=0,mix=0;
        bool init=false;
        for(int i=q;i<=20-2*nx;++i)if((candidates>>i&1)&&w.has(exact[i])){
            for(auto& z:m.ok[i]){
                if((z.zero&hh)||(z.one&dd)||(z.two&d3))continue;
                if(z.irr){
                    if(!may)continue;
                    if(!init){imask(p,irr,mix,w);init=true;}
                    if((z.irr&~irr)||(z.mix&~mix))continue;
                    ++c.bad;
                }
                return true;
            }
        }
        return false;
    }
    void emit(U t,U need,Live w,U vary,bool irr){
        int k=popcount(t),q=qmin;
        while(!w.has(lowQ[q]))++q;
        auto& pool=irr?plans[t]:standard[t][q];
        for(auto& p:pool)if(!(need&~p.extra)){
            auto z=w;
            if(vary){
                for(U v=vary;v;v&=v-1){
                    int j=idx(v);
                    auto& r=pairs[j];
                    if(popcount(joint[j]|r.val[p.twos])>=2)z.intersect(sv[j]);
                }
                if(!z.any())continue;
            }
            if(!keep(p,z,irr&&(p.twos&hasSeed),q))continue;
            ++c.sized;++c.d[k];accept(p,y);
        }
    }
    Live sv[6];
    void place(U h,U d){
        ++c.y;
        Subsets a=contains[full^h];
        if(a.empty())return;
        Live passes[6];
        ready=false;hh=h;dd=d;nopt=0;U marked=0,check=0;
        for(int i=0;i<6;++i){
            const auto& p=pairs[i];
            U required=0,used=0;
            bool good=p.hub_i&&p.hub_j;
            bool li=false,lj=false;
            for(U b=gaps[p.j]&~gaps[p.i];b;b&=b-1){
                U v=y[idx(b)];
                if(!(v&p.hub_i))good=false;
                used|=v&(7u<<(3*p.i));
                if(v&p.leaf_i){required|=low(b);li=true;}
            }
            for(U b=gaps[p.i]&~gaps[p.j];b;b&=b-1){
                U v=y[idx(b)];
                if(!(v&p.hub_j))good=false;
                used|=v&(7u<<(3*p.j));
                if(v&p.leaf_j){required|=low(b);lj=true;}
            }
            auto w=allow[i][good][required];Live z=w;
            if(li)z.intersect(noPrivate[p.i]);
            if(lj)z.intersect(noPrivate[p.j]);
            if(!(gaps[p.i]&gaps[p.j])&&(p.links&~used)){
                z=Live{};w.intersect(sparse[i]);
            }
            partial(i,good,used,z);
            option(gaps[p.j],7u<<(3*p.i));option(gaps[p.i],7u<<(3*p.j));
            if(z.same(alive))continue;
            U hit=0,twin=0;
            for(U b=((1u<<(16-nx))-1)&~(gaps[p.i]|gaps[p.j]);b;b&=b-1){
                U v=p.val[rep[idx(b)]];
                twin|=hit&v;hit|=v;
            }
            if(popcount(twin)>=2)w=z;
            if(!w.any()){
                a.take(p.miss[hit]);
                if(a.empty())return;
            }else{
                marked|=1u<<i;hits[i]=hit;passes[i]=w;sv[i]=z;
                doubleY[i]=twin;
                if(!w.same(z))check|=1u<<i;
            }
        }
        ++c.viable;pre9();
        for(int j=0;j<8;++j)for(auto b=a.w[j];b;b&=b-1){
            U t=64*j+countr_zero(b);
            bool irr=(t&hasSeed)&&canIrregular(t,alive);
            if(!irr&&standard[t][qmin].empty())continue;
            ++c.raw;
            U need=full^(d|ds[t]|(hs[t]&h));
            if(nx==popcount(t)&&need)continue;
            Live w=alive;
            U vary=0;
            for(U z=marked;z;z&=z-1){
                int k=idx(z);auto& p=pairs[k];
                if((hits[k]|p.val[t])!=p.val[511])continue;
                auto use=passes[k];
                if(check>>k&1){
                    U db=doubleY[k]|p.twice[t]|(hits[k]&p.val[t]);
                    if(popcount(db)>=2)use=sv[k];
                    else{vary|=1u<<k;joint[k]=db;}
                }
                w.intersect(use);
                if(!w.any())break;
            }
            if(w.any()){
                ++c.ok;
                ++c.k[popcount(t)];
                emit(t,need,w,vary,irr&&canIrregular(t,w));
            }
        }
    }
    U d3=0;
    void go(int i=0,U h=0,U d=0,U e=0){
        if(i==16-nx){d3=e;place(h,d);return;}
        auto &o=slots[i];
        for(int j=(!i||o.start)?0:pos[i-1];j<int(o.choices.size());++j){
            auto w=o.choices[j];
            pos[i]=j;y[i]=w.row;rep[i]=w.where;
            go(i+1,h|w.row,d|(h&w.row),e|(d&w.row));
        }
    }
    void fillMasks(){
        U repeated=0;
        for(int i=0;i<4;++i)for(int j=0;j<i;++j)repeated|=gaps[i]&gaps[j];
        if(bool(repeated)!=common)return;
        alive=Live{};
        qmin=5;
        fill(begin(exact),end(exact),Live{});
        fill(begin(lowQ),end(lowQ),Live{});
        fill(begin(noPrivate),end(noPrivate),Live{});
        fill(begin(sparse),end(sparse),Live{});
        int count=0;
        for(auto& a:allow)for(auto& b:a)fill(begin(b),end(b),Live{});
        jointGaps=repeated;
        fill(begin(withMarks),end(withMarks),Live{});
        fill(begin(twiceAllowed),end(twiceAllowed),Live{});
        fill(begin(twoActive),end(twoActive),Live{});
        for(U yb=0;yb<(1u<<(16-nx));++yb){
            if(popcount(yb)>20-2*nx)continue;
            U miss=repeated|yb;
            U dirty=0;
            for(int i=0;i<4;++i)if(gaps[i]&&!(gaps[i]&~miss))dirty|=1u<<i;
            if(!common&&!dirty)continue;
            exact[popcount(yb)].set(count);alive.set(count);markExtra(yb,count);
            qmin=min(qmin,popcount(yb));
            for(int j=popcount(yb);j<=4;++j)lowQ[j].set(count);
            for(int j=0;j<4;++j)if(!(gaps[j]&~miss))noPrivate[j].set(count);
            for(int j=0;j<6;++j){
                auto& p=pairs[j];
                if(popcount((gaps[p.i]|gaps[p.j])&~miss)<2)sparse[j].set(count);
            }
            for(int j=0;j<6;++j){
                auto& p=pairs[j];
                bool weak=(gaps[p.i]&gaps[p.j])||((dirty>>p.i&1)||(dirty>>p.j&1));
                for(U z=miss;;z=(z-1)&miss){
                    allow[j][1][z].set(count);
                    if(weak)allow[j][0][z].set(count);
                    if(!z)break;
                }
            }
            ++count;
        }
        nlive=count;if(alive.any())go();
    }
    void masks(U from=1){
        if(int(slots.size())==16-nx){
            fillMasks();return;
        }
        int room=8-(16-nx-int(slots.size()));
        for(int j=0;j<4;++j)room-=popcount(gaps[j]);
        if(!common)room=0;
        U bit=1u<<slots.size();
        for(U s=from;s<15;++s){
            if(popcount(s)>1+room)continue;
            bool ok=true;
            for(int j=0;j<4;++j)if((s>>j&1)&&popcount(gaps[j])>=2)ok=false;
            if(!ok)continue;
            Slot a{slots.empty()||slots.back().mask!=s,s,{}};
            map<U,U> distinct;
            for(int j=0;j<9;++j)distinct[rows[j]&~columns[s]]=1u<<j;
            assert(int(distinct.size())==9-2*popcount(s));
            for(auto [r,v]:distinct)a.choices.push_back({r,v});
            slots.push_back(move(a));
            for(int j=0;j<4;++j)if(s>>j&1)gaps[j]|=bit;
            masks(s);
            for(int j=0;j<4;++j)gaps[j]&=~bit;
            slots.pop_back();
        }
    }
};
int main(int argc,char** argv){
    ios::sync_with_stdio(false);cin.tie(nullptr);
    assert(3<=argc&&argc<=5);
    nx=stoi(argv[1]);assert(nx>=8&&nx<=10);
    int mode=stoi(argv[2]);assert(nx==9&&mode==1);
    int lo=argc>=4?stoi(argv[3]):0,hi=argc>=5?stoi(argv[4]):632;
    seen.resize(limit);
    Count c;
    int n=0;
    array<string,9> tab;
    while(n<hi&&cin>>tab[0]){
        for(int i=1;i<9;++i)cin>>tab[i];
        assert(cin);
        if(n++<lo)continue;
#ifdef STOP_FILE
        if(ifstream("pause4").good()){cerr<<"Paused before "<<n-1<<endl;return 3;}
#endif
        Task t(c,tab);
        t.generate();t.common=mode;t.masks();
        if(n<lo+5||!(n%5)){cerr<<n<<" records "<<output;c.log();}
    }
    assert(n==hi&&cout);
    cerr<<"Final "<<n<<" records "<<output;c.log();
}
```

### detail4.cpp

SHA-256 with LF line endings is `025be6c7b820c68d587c62fcafe882329c3e4d780974544219589bb1ff179d32`.

```cpp
// Complete tables of four ternaries on sixteen labels. C++20.
#include <algorithm>
#include <array>
#include <bit>
#include <cassert>
#include <cstdint>
#include <iostream>
#include <fstream>
#include <map>
#include <numeric>
#include <set>
#include <string>
#include <tuple>
#include <utility>
#include <vector>
using namespace std;
using U=unsigned;
constexpr U all=65535, bin=15;
using Gaps=array<U,4>;
using Ternary=array<U,3>;
using Mat=array<Ternary,4>;
struct Binary {U a,b;U pin=0;};
using Family=array<Binary,4>;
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
        if(nx+marked<=12)special(y,0);
    }
    void special(U rest,U met){
        if(!rest){visit(0,met,0,0,0);return;}
        int room=12;
        U prev=0,free=0;
        for(int i=0;i<4;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        U x=low(rest);
        for(U j=free;j;j=(j-1)&free){
            if(prev&j&~(j<<1))continue;
            if(room-popcount(j)<nx+popcount(rest)-1)continue;
            for(int i=0;i<4;++i)if(j>>i&1)g[i]|=x;
            special(rest-x,met|j);
            for(int i=0;i<4;++i)g[i]&=~x;
        }
    }
    // X labels are ordered by cell. Within a cell prefer smaller owner masks.
    // In each group of indistinguishable binary columns take a prefix.
    void visit(int t,U met,U paired,U single,U own){
        int room=12;
        U free=0,prev=0;
        for(int i=0;i<4;++i){
            room-=popcount(g[i]);
            if(popcount(g[i])<3)free|=1u<<i;
            else if(!(met>>i&1))return;
            if(i&&g[i]==g[i-1])prev|=1u<<i;
        }
        if(room<nx-t+(4-popcount(met)+1)/2)return;
        if(popcount(single)>9)return;
        if(t==nx){
            if(met!=bin)return;
            U bad=0,unavailable=0;

            for(U f:cells){
                U pr=f&single;

                if(!pr)continue;
                U oi=0;
                for(U h=pr;h;h&=h-1)oi|=m[countr_zero(h)];
                if(popcount(oi)>1){
                    if(!(mix&f)||popcount(f)>3)return;
                    if(popcount(single)>=7&&popcount(pr)>2)return;
                }
                for(U h=oi;h;h&=h-1)if(f&~g[countr_zero(h)]){
                    unavailable|=low(h);bad|=f;
                }
            }
            if(popcount(paired)+popcount(paired|unavailable)>4)return;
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
            for(int i=0;i<4;++i)if(j>>i&1)g[i]|=x;
            visit(t+1,priv?met:met|j,pa,priv?single|x:single,o);
            for(int i=0;i<4;++i)g[i]&=~x;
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
  for(int i=0;i<4;++i){
   int g=all^(T[i][0]|T[i][1]|T[i][2]),x=g&-g,y=g-x;
   assert(popcount((unsigned)g)<=2);
   for(int a=0;a<3;++a)for(int b=0;b<3;++b){
    Ternary t=T[i];t[a]|=x;t[b]|=y;
    for(int j=0;j<3;++j)dom[i].emplace_back(t[j],t[(j+1)%3]);
   }
  }
  for(int i=0;i<4;++i){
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
struct Ass{
    const Pattern& p;
    const Patterns& P;
    U target[4]{},cut[4]{};
    int nr=0;
    set<array<U,4>> ways;
    void go(int pos=0,U avoid=0){
        if(pos==int(p.needs.size())){
            ++nr;ways.insert({target[0],target[1],target[2],target[3]});
            return;
        }
        auto [a,no]=p.needs[pos];
        U f=P.cell[countr_zero(a)];
        if(f&avoid)return;
        for(int i=0;i<4;++i)if(!(no>>i&1)&&target[i]==f&&popcount(cut[i]&a)==1){
            go(pos+1,avoid);return;
        }
        for(int i=0;i<4;++i)if(!(no>>i&1)&&!target[i]){

            U more=avoid;
            target[i]=f;
            U pool=f&~(p.g[i]|a);
            for(U u=pool;;u=(u-1)&pool){
                cut[i]=u|low(a);
                go(pos+1,more);
                if(!u)break;
            }
            target[i]=cut[i]=0;
        }
    }
};

using Step=tuple<U,U,U>;
struct Node{
    vector<pair<int,int>> next;
    vector<int> values;
};
struct Book:Patterns{
    vector<Node> nodes;
    vector<Step> code;
    vector<uint64_t> used;
    Book(const vector<int>& sz,int ext,U ir,U mi):Patterns(sz,ext,ir,mi){
        map<Step,int> ids;
        nodes.emplace_back();
        for(int j=0;j<int(out.size());++j){
            auto& p=out[j];
            Ass a{p,*this,{},{},0,{}};
            a.go();
            for(auto target:a.ways){
                vector<Step> order;
                for(int i=0;i<4;++i)if(target[i])
                    order.emplace_back(p.g[i],target[i],p.g[i]&~p.shared);
                sort(order.begin(),order.end());
                int n=0;
                for(auto [g,f,h]:order){
                    auto [it,nw]=ids.emplace(Step{f,g,h},int(code.size()));
                    if(nw)code.emplace_back(f,g,h);
                    int key=it->second,to=-1;
                    for(auto [k,id]:nodes[n].next)if(k==key){to=id;break;}
                    if(to<0){
                        to=int(nodes.size());nodes[n].next.emplace_back(key,to);nodes.emplace_back();
                    }
                    n=to;
                }
                nodes[n].values.push_back(j);
            }
        }
        used.resize(out.size());
    }
};

struct Menu{
    vector<Binary> list;
    U split[16]{}; // labels separable from each label
    long long ready=0;
    U stamp=0;
};
struct Counts{
    long long tables=0,patterns=0,fit=0,tested=0,conn=0,display=0,rejected=0;
    void log(){
        cout<<"tables "<<tables<<" patterns "<<patterns<<" fit "<<fit
            <<" tested "<<tested<<" connected "<<conn<<" display "<<display
            <<" left "<<rejected<<endl;
    }
};
struct Condition{U roots, interval, Nroot; bool common;};
struct Local{
    Mat T{};
    U gaps[4]{};
    U y=0,complete=0,binary=0,irr=0,mix=0,cellmask=0;
    vector<Condition> cond[12];
    Local(const Mat& m,int nx,int q):T(m){
        complete=(1u<<nx)-1;binary=(1u<<(nx+q))-1;y=binary^complete;
        for(int j=0;j<4;++j)gaps[j]=all^T[j][0]^T[j][1]^T[j][2];
    }
    bool prepare(const vector<U>& cells,int pmin){
        irr=mix=0;
        int cap=0,mixed=0,tmarks=0;
        for(U f:cells){
            int x=popcount(f);
            if(x==1){++cap;++tmarks;continue;}
            U b[4]{};
            for(int j=0;j<4;++j)for(U g:T[j])if(g&f)b[j]=g;
            for(int h=0;h<4;++h)for(int n=0;n<4;++n)if(h!=n){
                U r=b[h]|b[n];
                if(!(b[h]&~b[n])||(r&~binary)||popcount(r)>6)continue;
                for(U a:T[h])if(a!=b[h]&&!(a&~binary)&&popcount(a)<=4){
                    auto add=[&](U interval,bool common){
                        if((interval&~binary)||popcount(interval)>4)return;
                        if(interval&f)return;
                        if(popcount((r|interval)&~complete)>20-2*popcount(complete))return;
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
    bool consistent(const Pattern& pat,const Patterns& lib,const Gaps& g)const{
        if(!pat.irregular)return true;

        for(U f:lib.cells)if(pat.irregular&f){
            for(U t=f&~pat.shared;t;t&=t-1){
                U x=low(t);
                int i=0;while(!(g[i]&x))++i;
                for(U l=f&~g[i];l;l&=l-1){
                    U v=low(l),M=1u<<i;
                    for(int j=0;j<4;++j)if(v&g[j])M|=1u<<j;
                    bool ok=false;
                    for(auto [r,d,w,common]:cond[countr_zero(f)]){
                        bool roots=false;
                        for(int j=0;j<4;++j)if((v&g[j])&&subset(r,g[i]|g[j]))roots=true;
                        if(!roots)continue;
                        for(int a=0;a<4;++a)if(M>>a&1)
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

struct Solve{
    const Mat& T;
    const Local& L;
    Family f{};
    const U* gaps;
    U joint=0;
    int nx;
    U X;
    // Confinement of gaps at any required target.
    U link[4][16][16]{};
    struct Assignment{U bits[16]{};U marks=0,strong=0;};
    Assignment arr[64]{};
    vector<uint64_t> good;
    Book* book=nullptr;
    int nassign=0;
    Counts& c;
    inline static Menu cache[65536];
    Solve(const Local& table,int n,Counts& cnt):T(table.T),L(table),gaps(table.gaps),nx(n),X((1u<<n)-1),c(cnt){
        for(int i=0;i<4;++i)for(int j=0;j<i;++j)joint|=gaps[i]&gaps[j];
    }
    bool allowed(Binary& q,U g,U strong)const{
        for(int i=0;i<4;++i){
            int ca=0,cb=0,d=0;
            for(U r:T[i]){
                ca+=!!(r&q.a);cb+=!!(r&q.b);d+=crosses(q,r);
            }
            if(d>=2)return false;
            if(ca+cb==4){
                // All leaves of the ternary must be free of binary gaps
                // by mobility. Two active links are then impossible.
                if(ca==2){if((strong>>i&1)&&!(g&gaps[i]))return false;continue;}
                q.pin|=(ca==1?q.a:q.b)&gaps[i];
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
    Menu& options(U g,U strong,U priv){
        auto& menu=cache[g];
        assert(g&&g<65536);
        U stamp=(strong<<16)|priv;
        if(menu.ready==c.tables&&menu.stamp==stamp)return menu;
        menu.stamp=stamp;
        menu.ready=c.tables;
        menu.list.clear();
        fill(menu.split,menu.split+16,0);
        // Merge forced equality classes before splitting.
        U part[16],joined=0;
        int n=0;
        for(int j=0;j<4;++j){
            const auto& t=T[j];
            U marked=0;int k=0;
            U force=(strong>>j&1)?g:priv;
            for(U r:t)if((r&force)&&(r&~g)){marked=r;++k;}
            if(!k)continue;
            for(U b:t)if((k>1||b!=marked)&&(b&~g)){
                U a=b&~g;
                for(int i=n-1;i>=0;--i)if(a&part[i]){
                    a|=part[i];part[i]=part[--n];
                }
                part[n++]=a;
                joined|=a;
            }
        }
        for(U z=all&~(g|joined);z;z&=z-1)part[n++]=low(z);
        for(U m=1;m<(1u<<(n-1));++m){
            U a=0;for(U z=m;z;z&=z-1)a|=part[countr_zero(z)];
            U b=all^a^g;
            if(popcount(a)<2||popcount(b)<2)continue;
            Binary q{a,b};
            if(allowed(q,g,strong)){
                menu.list.push_back(q);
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
    const Menu* choices[4]{};
    Gaps privateG{},order{};
    U marks=0;
    vector<U> extra;
    vector<pair<U,U>> comp;
    void pairs(const vector<U>& cells){
        for(U f:cells)if(popcount(f)>=2){
            int u=countr_zero(f);
            for(int i=0;i<4;++i)for(U r:T[i])if(!(r&f))
                for(U x=r;x;x&=x-1)link[i][u][countr_zero(x)]|=r;
        }
        // Ordered pairs where a can be restored beside b in the ternaries.
        for(U x=all&~X;x;x&=x-1){
            U a=low(x),ok=all^a;
            for(auto& t:T)for(U r:t)if(r&a)ok&=r;
            for(U b=ok;b;b&=b-1)comp.emplace_back(a,low(b));
        }
    }
    void search(int lev,const Pattern& p){
        if(lev==4){
            for(U w:extra){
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
            if(q.pin&~(marks|joint))continue;
            bool ok=true;
            for(int k=0;k<lev;++k){
                U j=order[k];
                if(!mobility(q,f[j],privateG[i])||!mobility(f[j],q,privateG[j])){ok=false;break;}
            }
            if(!ok)continue;
            f[i]=q;
            for(auto [xy,no]:p.needs){
                assert(xy>0&&xy<65536);
                bool done=false;
                for(int k=0;k<4;++k){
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

    U expand(U g,int z)const{
        return (g&X)|arr[z].bits[g>>nx];
    }
    uint64_t check(int k){
        auto& valid=good[k];
        if(valid!=~uint64_t{})return valid;
        auto [f,m,pv]=book->code[k];
        int u=countr_zero(f);
        U must=0;
        for(U x=pv;x;x&=x-1)for(int i=0;i<4;++i)must|=link[i][u][countr_zero(x)];
        if(must&~m&X)return valid=0;
        if(!(m&~X)&&(must&~m))return valid=0;
        valid=0;
        for(int z=0;z<nassign;++z){
            U g=expand(m,z);
            if(must&~g)continue;
            bool ok=true;
            for(U x=g&~pv;x&&ok;x&=x-1){
                int b=countr_zero(x);
                for(U s=arr[z].strong;s;s&=s-1)if(link[countr_zero(s)][u][b]&~g){
                    ok=false;break;
                }
            }
            if(ok)valid|=uint64_t(1)<<z;
        }
        return valid;
    }
    void tree(int node,uint64_t avail){
        auto& r=book->nodes[node];
        for(int j:r.values){
            auto todo=avail&~book->used[j];
            book->used[j]|=avail;
            for(;todo;todo&=todo-1)one(book->out[j],countr_zero(todo));
        }
        for(auto [step,child]:r.next)if(auto ok=avail&check(step))tree(child,ok);
    }
    void assign(int need,U bits,U left){
        if(!need){
            U strong=0,gapped=0;
            for(int i=0;i<4;++i){
                if(gaps[i])gapped|=1u<<i;
                if(gaps[i]&~(joint|bits))strong|=1u<<i;
            }
            if(!joint&&strong==gapped)return;
            assert(nassign<63);
            auto& a=arr[nassign++];
            a.marks=bits;a.strong=strong;
            U p=1;
            for(U x=bits;x;x&=x-1,p*=2)for(U t=0;t<p;++t)a.bits[t|p]=a.bits[t]|low(x);
            return;
        }
        for(U a=left;a;a&=a-1)assign(need-1,bits|low(a),a-low(a));
    }
    void run(Book& B,int q){
        if(B.out.empty())return;
        book=&B;
        nassign=0;assign(q,0,all&~X);
        if(!nassign)return;
        fill(B.used.begin(),B.used.end(),0);
        good.assign(B.code.size(),~uint64_t{});
        tree(0,(uint64_t(1)<<nassign)-1);
    }
    void one(const Pattern& p,int z){
        marks=arr[z].marks;
        Gaps g{};
        for(int j=0;j<4;++j)g[j]=expand(p.g[j],z);
        if(!L.consistent(p,*book,g))return;
        ++c.patterns;
        for(int j=0;j<4;++j){
            privateG[j]=p.g[j]&~p.shared&X;
            choices[j]=&options(g[j],arr[z].strong,privateG[j]);
            if(choices[j]->list.empty())return;
        }
        for(auto [pair,no]:p.needs){
            assert(pair>0&&pair<65536);
            bool ok=false;
            for(int i=0;i<4;++i)if(!(no>>i&1)&& (choices[i]->split[countr_zero(pair)]&pair)){ok=true;break;}
            if(!ok)return;
        }
        extra.clear();
        for(auto [a,b]:comp){
            bool comparable=true;
            for(U v:g)if((b&v)&&!(a&v)){comparable=false;break;}
            if(!comparable)continue;
            bool ok=false;
            int j=countr_zero(a);assert(0<=j&&j<16);
            for(auto m:choices)if(m->split[j]&b){ok=true;break;}
            if(!ok)return;
            extra.push_back(a|b);
        }
        ++c.fit;
        iota(order.begin(),order.end(),0);
        sort(order.begin(),order.end(),[&](U a,U b){return choices[a]->list.size()<choices[b]->list.size();});
        search(0,p);
    }
};
int nx;
struct Input{
    Mat T{};
    vector<int> sizes;
    void add(U row,int id){
        for(int i=0;i<4;++i){
            U val=(row>>(2*i))&3u;
            if(val<3)T[i][val]|=1u<<id;
            else assert(id>=nx);
        }
    }
    Input(const array<unsigned char,16>& data){
        vector<pair<int,U>> mult;
        for(int i=0;i<nx;){
            int k=i+1;while(k<nx&&data[i]==data[k])++k;
            mult.emplace_back(k-i,data[i]);i=k;
        }
        sort(mult.rbegin(),mult.rend());
        int a=0;
        for(auto [n,row]:mult){
            sizes.push_back(n);
            for(int j=0;j<n;++j)add(row,a++);
        }
        assert(a==nx);
        for(int j=nx;j<16;++j)add(data[j],j);
        for(auto& t:T){
            for(auto r:t)assert(popcount(r)>=2);
            assert(popcount(t[0]|t[1]|t[2])>=14);
        }
    }
};
map<tuple<vector<int>,int,U,U>,Book> pool;
int main(int argc,char** argv){
    ios::sync_with_stdio(false);cin.tie(nullptr);
    assert(argc>=2);
    nx=stoi(argv[1]);assert(nx>=8&&nx<=10);
    int lo=argc>2?stoi(argv[2]):0,hi=argc>3?stoi(argv[3]):2000000000,at=0;
    int from=argc>4?stoi(argv[4]):(nx==8?2:0);
    int to=argc>5?stoi(argv[5]):20-2*nx;
    array<unsigned char,16> data;
    Counts stats;
    while(at<hi&&cin.read((char*)data.data(),16)){
        if(at++<lo)continue;
#ifdef STOP_FILE
        if(!(at%8192)&&ifstream("pause4").good()){cerr<<"Paused before "<<at-1<<endl;return 3;}
#endif
        Input r(data);
        ++stats.tables;
        vector<U> f;
        int at0=0;
        for(int m:r.sizes){f.push_back(((1u<<m)-1)<<at0);at0+=m;}
        Local L(r.T,nx,16-nx);
        if(!L.prepare(f,2*nx+from-12))continue;
        Solve s(L,nx,stats);
        s.pairs(f);
        for(int q=from;q<=to;++q){
            auto [it,newly]=pool.try_emplace(make_tuple(r.sizes,q,L.irr,L.mix),r.sizes,q,L.irr,L.mix);
            s.run(it->second,q);
        }
        if(stats.tables<=10||stats.tables%10000==0){cout<<at<<" ";stats.log();}
    }
    assert(at==hi||(cin.eof()&&!cin.gcount()));
    cout<<"Final "<<at<<" ";stats.log();
    assert(!stats.rejected);
}
```

### audit_four.py

SHA-256 with LF line endings is `35548cb495aa8813b233b6dce551ac128bf4f1da39f5a09fe1366b8203d48181`.

```python
"""Build the three readers with a separate subset DP checking the final decisions."""
from pathlib import Path
import subprocess
import sys

insert=r'''// Select leaf 15 as the outgroup and build a full binary tree on the rest.
// An edge is permitted iff no character has two nonsingleton blocks spanning
// that edge. In a binary tree two intersecting hulls with disjoint leaf sets
// must share an edge: two paths through a trivalent vertex use a common edge.
// Thus the recurrence below is necessary and sufficient.
struct EdgeAudit{
    const Mat& t;
    const Family& f;
    unsigned live;
    signed char memo[32768]{};
    static bool spans(unsigned subset,unsigned block){
        return (subset&block)!=0 && ((~subset)&block)!=0;
    }
    bool valid(unsigned piece)const{
        for(int j=0;j<4;++j)
            if(live&(16u<<j)){
                if(spans(piece,f[j].a)&&spans(piece,f[j].b))return false;
            }
        for(int j=0;j<4;++j)
            if(live&(1u<<j)){
                int k=0;
                for(unsigned block:t[j])k+=spans(piece,block);
                if(k>=2)return false;
            }
        return true;
    }
    bool sub(unsigned piece){
        if(!(piece&(piece-1)))return true;
        auto& result=memo[piece];
        if(result)return result==1;
        result=-1;
        if(!valid(piece))return false;
        // Enumerate each division once, omitting the low bit in the left child.
        unsigned free=piece&(piece-1);
        for(unsigned left=free;left;left=(left-1)&free)
            if(sub(left)&&sub(piece^left)){result=1;return true;}
        return false;
    }
};
static unsigned long long audits[9]{};
static void audit4(const Mat& t,const Family& f,unsigned live){
    EdgeAudit test{t,f,live};
    const bool displayed=test.sub(32767);
    if(displayed!=(live==255)){
        cerr<<"EDGE DP MISMATCH "<<live<<'\n';
        for(const auto& r:t)for(auto a:r)cerr<<a<<' ';
        for(auto q:f)cerr<<q.a<<'/'<<q.b<<' ';
        cerr<<'\n';abort();
    }
    ++audits[live==255?8:countr_zero(255u^live)];
}
static void summary4(){
    cerr<<"edge DP confirmations:";
    for(auto a:audits)cerr<<' '<<a;
    cerr<<'\n';
}'''
def sub(t,a,b):
    assert t.count(a)==1,a
    return t.replace(a,b)
for name in sys.argv[1:]:
    assert name in ('detail4','clean4b','marked4')
    text=Path(name+'.cpp').read_text()
    text=sub(text,'struct CSP{',insert+'\nstruct CSP{')
    text=sub(text,'{++c.display;return;}','{audit4(T,f,255);++c.display;return;}')
    text=sub(text,'if(!solver.check(255^(1<<j)))return;', 'if(!solver.check(255^(1<<j))){audit4(T,f,255^(1<<j));return;}')
    text=sub(text,'assert(!stats.rejected);','assert(!stats.rejected);summary4();')
    if 'pause4' not in text:
        text=sub(text,'Input r(data);','if(!(at%8192)&&std::ifstream("pause4").good())return 3;\n        Input r(data);')
        text='#include <fstream>\n'+text
    subprocess.run(['g++','-std=c++20','-Wall','-Wextra','-Wpedantic','-O3','-march=native','-DSTOP_FILE','-x','c++','-','-o',name+'audit'],input=text.encode(),check=True)
```
