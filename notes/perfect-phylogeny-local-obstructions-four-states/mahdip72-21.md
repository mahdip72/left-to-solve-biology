# The endpoint case with one shared ternary singleton

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

Consider a finite family of characters with at most five states each. Suppose all subfamilies of at most seven characters display, yet the entire family does not. Minimize the number of characters, then the number of taxa, then the sum of the state counts. We work with eight characters on sixteen taxa in this minimum.

Assume there are five ternaries and three binaries and that exactly one ternary singleton is nonprivate. By [desk 23669](https://github.com/mahdip72/left-to-solve-biology/blob/d69f2a62dea4484c6dea5c985698310c93b0b0a4/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-15.md) all columns have five states. By [desk 23679](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md), the singleton has one binary coowner and there must be a repeated complete signature on the ternaries. The only remaining binary gap pattern is D from [desk 23680](https://github.com/mahdip72/left-to-solve-biology/blob/b221497c5c0bdd8e7bac2e0859b94abaa0c2745e/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-19.md) and [desk 23681](https://github.com/mahdip72/left-to-solve-biology/blob/488f19010786ccee5a28f707df377b5da2e60f22/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-20.md).

**Result.** The binary owning the shared ternary singleton cannot separate any two labels active and equal in all five ternaries. Neither of the two labels shared between binaries can have a private companion. Only two specific pairs can repeat, separately or together. This is a necessary condition for a minimum obstruction. The proof is analytic.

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

In particular, for five active contacts a vertex of degree two in the active incidence graph is impossible. We often identify three or four contacts first. When excluding a fifth via degree two we use a block whose only possible active neighbors are the two identified. We spell out the other steps as the unique nonprivate ternary gap now lies in the endpoint binary.

## First exclusions in D

From now on take

$$
G_i=\{a,z,w\},\quad G_j=\{y,z,b\},\quad G_k=\{w,c,d\}, \qquad G_H=\{y,h\}.
$$

The other four ternaries are clean. In this note an agreement of complete labels means agreement in all five ternaries. A root on a cell in a ternary is its block containing the cell. All other blocks are called away blocks. When the labels of a cell are separated by a binary, the root crosses that binary in every ternary.

The cell $a,z,w$ cannot occur. It would require $k$ to separate $a,z$ and $j$ to separate $a,w$. By the [two-private-gap separator lemma](https://github.com/mahdip72/left-to-solve-biology/blob/b221497c5c0bdd8e7bac2e0859b94abaa0c2745e/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-19.md#a-separator-with-two-private-gaps-and-one-complete-shared-gap), $c,d$ agree, since neither can agree with $w$ in that cell. Thus $i$ separates $c,d$. The private label $b$ must differ from the triple somewhere. Its only possible away block is $b,y$, since $z$ is in the root. So $b,y$ agree in every clean ternary. One of $i,k$ separates them since otherwise one could copy $y$ beside $b$. But in the clean row with the pair $b,y$ this would give two crossings, using $c,d$ for $i$ and the triple for $k$.

### No private companion of z

Suppose $z$ agrees with $x$, either $a$ or $b$, with private owner $R$, either $i$ or $j$ respectively. These are the only choices by regularity. The remaining one of $i,j$ will be called $U$. Then $k$ separates $x,z$. By the separator lemma there is a repeated cell in $G_k$.

If this is $c,d$, then $R$ cannot separate it by reciprocal separation. If it contains $w$ and say $c$, then $j$ must separate $c,w$. For a triple $c,d,w$, $j$ would need to separate both $c,w$ and $d,w$. Thus it cannot separate $c,d$, and $i$ separates that pair. For the pair $c,w$ alone, $j=R$ is impossible. To see this, consider the third gap $d$ of $k$. In any ternary grouping the two cells it has to join them by private confinement. Where the two cells differ, the block of $x,z$ is confined to $G_j$ by the crossing at $c,w$. Then $d$ must be with $c,w$ by confinement at the crossing of $k$, contrary to the pair being the entire cell.

Thus in all cases some two members of the cell in $G_k$ must be separated by $U$. This includes the triple case regardless of the name of $U$. In every clean ternary the two cells must be grouped. Otherwise outside the crossing of $U$ there is its gap $z$ with the active label $x$. Hence $H$ distinguishes the cells. Drop $H$ and merge $z$ with the side of $x$ in $U$. As in [desk 23679](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md#the-label-z-has-no-companion) only $x$ and the two crossing witnesses can be lost. The private $h$ must gain a singleton. Every block in a clean ternary containing a possible lost label still has $z$, impossible.

### A restriction on joint binary corners

In the next sections suppose $j$ separates a cell $F$. Take any other binary $L$ such that $F$ contains a gap of $L$. If the two active binary partitions have three occupied intersections, the incidence tree has a leaf on the $j$ side. This leaf contains **no gap of $L$**.

Indeed such a gap could be merged in $L$ to its unique neighboring side after choosing any joint display. This follows by taking the two cuts, whose three occupied regions already account for all possible regions. Drop $j$ and perform the merger. The seven columns fail by state minimality and the six common admissions, and any six display. In a taxon-minimal restriction the only possible losses are sole witnesses of the three active contacts. Thus the singleton cover applies. Now $b$ has lost its only gap, and a binary cannot lose a block. In every ternary $b$ lies either with a member of $F$ which is a gap of $L$, or with another gap of $j$, by private confinement. Neither companion can be lost. This is impossible.

### When j separates a cell

We now exclude **all** separations of complete cells by $j$, allowing any other cells consistent with the preceding conclusions. The pair $z,w$ cannot be separated by $j$ because $z$ is a gap. The only possibilities left are

$$
\{a,w\},\quad\{c,w\},\quad\{c,d,w\},\quad\{c,d\},
$$

up to renaming $c,d$. For the triple, $j$ separates $w$ from both private members and $i$ must separate them from one another. In the first three cases use $p=a$ or $p=c$ and $q=w$ as opposite witnesses. For the last pair take $p,q$ to be $c,d$ in either order. Write $R$ for the private owner of $p$, and $U$ for the other binary besides $j,R$. Put $G=G_j$. The pair $j,R$ has at most two active contacts by the preceding restriction, since both $p,q$ are gaps of $R$.

In a clean row every away block meeting $G$ lies inside $G$, and all such blocks are nested across these rows. Indeed two different pairs give four intersections with the roots. In $H$ either $b,z$ are in the root, $b,z$ are an away pair, or $b$ is in the root and $z$ is in an away block with a $j$-active contact.

We record an observation used several times. Suppose $H$ has $b$ in the root and $z$ in an away block with a $j$-active label $t$. If a clean row $T$ has $b,z$ together away from the root, we will need the following consequences.

For the proof, the two away blocks through $z$ force $b$ into the side of $t$ in all five omissions retaining $j,T,H$. This exhausts the private cap. Thus $T$ is unique, since a second such row would also give this force on omitting $T$. Drop $T$ and merge $b$. The essential subfamily can drop at most $H$ in addition. In a minimal incompatible restriction only $p,q,z,t$ can be lost, by persistence of the force. Thus $b$ has to acquire a singleton in a ternary. There are just two possibilities.

* It comes from $H$, whose root must then be exactly $\{p,q,b\}$. Comparing $T,H$ on $p,b,z$ already gives three contacts with a degree-two vertex at the block of $b,z$ in $T$. The third $T$ block has a contact since of the two gaps of $H$ only $h$ can be in it. So the $T$ root lies in $\{p,q,y,h\}$.
* It comes from a clean $P$ with root contained in $\{p,q,b,t\}$ and away pair $y,z$. Indeed $y$ survives, and if $b$ were off root without $y$ this would violate uniqueness. Then $T$ has the triple $G$ by nesting.

In either case the $H$ block of $z$ cannot be exactly $z,t$ with $t$ complete. Suppose it were. As above $p,b,z$ use three contacts of $T,H$ and the third $T$ block needs a contact. Thus $t$ is in this third block, since it is active in $T$ and its presence in the root would use the fourth contact. That third block must be exactly $t,h$ since its only active contact is with $z,t$. This is impossible in the first case, since the $T$ root is small. In the second case compare $T,P$ on $p,b,z$. Again there are three contacts and a degree-two vertex. Both $t$ and a common contact of the large $T$ root with the large third $P$ block give further distinct contacts, impossible.

## A pair in a clean ternary

**Some clean row distinguishes $b,z$.** Suppose otherwise. They must differ in $H$ since $z$ has no private companion. Thus the $H$ block on $z$ has an active contact $t$ in $j$, with $b$ in the root. Also $b$ has to differ from $F$ somewhere by regularity, so some clean $T$ has $b,z$ together off root. We are in the first case of the observation, since the second case distinguishes $b,z$ in $P$. All other clean rows group $F+G$. In particular a triple $F$ is impossible here, since the $H$ root is exactly $p,q,b$.

The argument is close to [the clean distinction in desk 23679](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md#the-pair-required-in-a-clean-row). If $T$ has the triple $G$, then $b,y$ agree in every clean row. So one of $i,k$ separates them, or $y$ can be copied beside $b$. The $T$ root then lies inside the gap set of this separator. Indeed $w$ is a gap of either separator and is complete. It cannot lie in the large third block, which cannot be confined to three gaps, and it lies outside $G$. Hence it is in the root, which is confined by clean mobility. Thus the separator also owns $p$, and $h$ lies in the large third block. If $T$ has the pair $b,z$ instead, its root contains $y$.

Now drop $H$ and merge $z$ in $j$ toward $t$. By mobility only $p,q$ and at most $t$, as a sole contact, can be lost. The private $h$ needs a new singleton. The stated positions of $h,y$ prevent it in $T$. Thus some other clean row has the block $h,t$, so the $H$ block on $z$ is exactly $z,t$, and $h,t$ have the same value in $j$ since they are outside the crossing root.

The large third blocks of $H,T$ have the same $j$ value by overlap. Its opposite needs a member beyond $p,q$, so $h,t$ have this opposite value by the shape of $H$. Thus $h$ belongs to the $T$ root since the ternary gaps are disjoint. Only the pair $b,z$ case remains. On $p,b,z,h,t$ the row with pair $h,t$ has $p,b,z$ in its root. This gives a cherry on $h,t$ in the restricted tree, whereas $T$ requires $ph\mid bz$ and $H$ requires $pb\mid zt$. Identifying the cherry leaves incompatible quartets. This proves the claim.

There is therefore a clean pair $b,y$ or $y,z$ outside the root. If it is $b,y$ then $b,y$ agree in every clean row by nesting and $i$ or $k$ must separate them. The root, containing $z$, is confined to the gaps of this separator by clean mobility. For $k$ the root would have to contain both a $k$ gap and the $k$-active $z$, impossible. Hence the separator is $i$, $F=\{a,w\}$, and the root is exactly $F+z$.

### Excluding the pair b,y

In this paragraph take $F=\{a,w\}$ and $T$ with blocks $F+z$, $b,y$, and $D$ large. Put $W=F+G$. In any other clean row with $b,y$ off root together, their block also crosses $i$, forcing the root into $F+z$. The two large third blocks agree in $i$ and cover every active label besides $b,y$ by disjointness of the ternary gaps. This leaves only one label opposite, impossible. Thus all other clean rows group $W$.

Suppose $H$ has $b$ in the root and $z$ off root with a $j$-active contact $t$. Dropping $H$ and merging $z$ toward this contact again requires a pair $h,t$ in one of the other clean rows, with the same $j$ value and $t$ the sole contact. Compare $T,H$ at $p,b,z$. There are already three contacts and a degree-two block. The third $H$ block must meet $D$, since otherwise it equals the two $T$ gaps and $D$ meets both the $H$ root and its block on $z$. Thus $t$ is a $T$ gap and its $j$ value agrees with $D$ via $h$. The other $T$ gap is needed in the $H$ root to supply a second opposite label. Hence the third $H$ block is exactly $D-h$, contrary to the nested-block exclusion at the private gap $h$ with three complementary contacts.

In the remaining cases $k$ groups all its active labels in $W$. The root of $T$ cannot cross $k$ since $D$ contains $c,d$ with active labels. Also $b,y$ cannot be separated in $k$, as observed above. If the two values on $a,z$ and $b,y$ differ, each other clean row has a crossing root in $k$. Thus $c,d$ agree in each, by private confinement since $w$ is already in the root. In $H$ either the root groups $F,b,z$ or the pair $b,z$ crosses $k$. In the latter case neither $c$ nor $d$ can be in the root with $a$, so they are together again. This gives a private pair $c,d$, which would need $i$ as separator since $j$ already separates $F$. But $D$ cannot cross $i$ in addition to $b,y$.

On the labels outside $W$, $i,j$ are active and agree up to orientation. Both sides occur there in both, and three corners were excluded above for $j,R=i$. We can now use [the relocation in desk 23679](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md#excluding-the-pair-ay). For clarity, take a display omitting $T$, and relocate $W$ on subdivisions of the cut of $j$. Starting from one end put $p,q$ in $j$ order, then $z$, then $b,y$ in $i$ order, orienting by the exterior partition. This displays both binaries and $T$, whose large block is wholly on one side. The other clean rows already had the relevant block using that cut.

For $k$, the other block than that of $a$ cannot cross $j$. If it did, the block of $a$ would meet only the $a$ side of $j$, and the opposite leaf of $j$ would contain the $k$ gap $w$, a forbidden corner configuration. There is a $k$-active exterior label on the $w$ side of $j$, since that side contains $D$ or a gap of $T$. If the block of $a$ reaches that side it already uses the cut. Otherwise the other $k$ block lies on that side, and the $k$ cut can be made just beyond the relocated group on that side. Thus $k$ displays too.

If $H$ groups $F,b,z$ we are done. Otherwise it has the pair $b,z$. Start the relocation from the end having all exterior labels of the $H$ root. To see one end suffices, compare $T,H$ at $p,b,z$, again leaving only one other contact. If the third $H$ block misses $D$, it equals the $T$ gaps and the exterior root contacts lie in $D$. If it meets $D$, it contains $D-h$. At least one $T$ gap must be in the root to supply a second label on the opposite $j$ side. If both are there the third block is $D-h$, again forbidden. So in this case the root has one exterior label. With the chosen order the root reaches $p,q$ before the path on $z,b$. The third block avoids the cut since the old root crossed it. Hence all columns display, a contradiction.

## The clean pair y,z and the graph of away blocks

Fix a clean row $P$ with away pair $y,z$, so $b$ is in its root. Every clean row groups $y,z$. This pair contains a gap and an active label of $i$, hence no other block of $P$ can cross $i$. In particular $i$ cannot separate $c,d$. Thus the triple $c,d,w$ is impossible. When $F=\{a,w\}$ there cannot even be a second cell $c,d$, since $j$ already separates $F$.

We have one of the following three rows. In each case $F=\{p,q\}$. Let $C$ denote the eleven labels outside $F+G$. The symbol $r$ denotes the third gap of $R$ when it is in $C$, with a dash if that gap is $z$ instead. Write $C'$ for $C$ less $r$ when present.

$$
\begin{array}{c|ccccc}
 F & R & U & G_R & G_U & r\\ \hline
 aw & i & k & awz & cdw & -\\
 cw & k & i & cwd & azw & d\\
 cd & k & i & cdw & azw & w
\end{array}
$$

Call the $U$ block on $p$ its root, and its other block $N$. In the last row the $U$ root contains both $p,q$ since $i$ cannot separate the pair. In the other two rows $q=w$ is a gap of $U$. We use three facts.

1. The labels $y,z$ agree in $k$. Otherwise the pair of $P$ crosses $k$ and its root has both an active $b$ and a gap of $k$, impossible by clean mobility.
2. When $U=i$, its root contains $b$ by the noncrossing at $P$. When $U=k$, either the root contains $b$, or $N$ contains all of $G$. To see this last assertion suppose $k$ puts $a,y,z$ together opposite $b$. An away triple $G$ is impossible in a clean row since it would cross $k$ with the gap $w$ beside the active $a$. Thus each clean row has $a,b,w$ in the root. They force $c,d$ to agree there by private confinement. In $H$, either $b$ is again in the root or $b,z$ form an away pair crossing $k$. Then $c,d$ again agree, since the crossing pair cannot contain either and neither can be with $a$ in the latter case. This would be the excluded second private pair.
3. $N$ does not meet both signs of $j$ on $C$. For the private pair the root already crosses. For the others a crossing by $N$ would give three active contacts with the leaf of $j$ on the $w$ side, containing the gap $w$ of $U$.

Make a graph on $C+G$ by putting a clique on every away block of the five ternaries and on $N$. Both signs of $j$ occur on $C$ by the minimum binary block size. No component meets both signs. Indeed in a display omitting $R$, take a cutting edge of $j$ on the $p,q$ path. Every ternary clique avoids that path. For the private pair the $U$ clique does too. For a mixed pair $N$ may fail to avoid the path even though it does not meet both signs. The following check handles the placements of the $j$ gaps.

The set $G$ is connected already by ternary cliques. The pair $y,z$ is an edge and $b$ must differ from $F$ somewhere. Any such away occurrence includes $z$, since in clean rows it requires the triple and in $H$ it requires the pair $b,z$. The only possible ternary exit from $G$ to $C$ is an $H$ block through $z$ with $b$ in the root. If there is such an exit, a clean row has the triple $G$. In a mixed pair it cannot cross $U$ since its root has both a gap $w$ and an active member $p$. So if $N$ meets $G$, the second fact above gives $U=k$ and $G\subseteq N$. But then the $H$ root crosses $U$ through $p,b$. Every exterior contact of the $H$ exit is in $N$, since it cannot cross as well and any private $k$ gap there would be pinned through $z$. Thus the two exits have the same sign. This proves the component assertion even in the mixed cases.

Every sign of $j$ has a contact in $C'$. Otherwise its only exterior label is $r$. This complete label differs from $F$, hence has an away occurrence in a ternary. It could only be $z,r$ in $H$, since a clean away block meeting $G$ is confined to $G$. Then $b$ is in the $H$ root and there must be a clean triple $G$. This contradicts the observation about a sole complete contact. In particular when $R=k$, every exit from $G$ has a contact of $C'$ or is the single possibility $N=\{y,r\}$. Indeed $z$ is a gap of $U=i$, its root contains $b$, and a sole contact $r$ in $H$ was just excluded.

### The assignments at p

Use the [weak passage and order argument](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md#the-two-assignments-at-a-private-pair). Root at the private label $p$. For each column its block containing $p$ is its root, using the chosen assignment of $p$ in $R$. Each away block is a left set, with weak right set the root less $p$. A conflict has connected intersection graph of its left sets, with their union meeting every associated right set. For the full test order the two away blocks of each ternary and add the earlier one to the right set of the later one. A display with the assignment exists exactly when some such orders have no conflict.

Write $A$ for the weakly failing assignment block in $R$, $B$ for the passing one. Both deleting $q$ and omitting $j$ force assignment to $A$. Indeed a full conflict for the passing assignment needs a strengthening, hence misses an entire ternary root and avoids $q$. It cannot use $j$ since its left set contains $q$. In the private pair case the two choices of $p$ give the same $A$ by using one cut of $R$ in the omission of $j$.

A weak conflict for assignment to $A$ needs $j,R$. It connects both signs on $C$, since the $j$ left set contains $q$ and one sign, and its right contact is on the other sign. Thus the left clique $B$ must supply a bridge. Write $S,O$ for the two signs, naming $S$ to be the one reached from $G$ if there is one. In particular $B$ meets $O$. Since $j,R$ have at most two active corners, either

* $C'\subseteq B$, or
* $A\cap C'=S\cap C'$ and $B\cap C'=O\cap C'$.

In the second case the bridge requires $B\cap G$ to be joined to $S$ in the graph. In the first case the right contact for $R$ requires a link from $G$ to $C$. Thus in both cases there is an exit to $S$.

### Alignment of the two cuts

First let $R=i$ and suppose $C'\subseteq B$, so $A=\{b,y\}$. An exit in $N$ with $G\subseteq N$ would cross $R$. This pins $p$ via any active label in the $U$ root. There is such a label, since $q$ is a gap of $U$, $z$ belongs to $N$, and the root is nonsingleton. Thus any exit, in $N$ or $H$, has $b$ in its root. Now $A$, the pair $y,z$ of $P$ and that exit give a weak conflict for assignment to $B$. The three left sets connect, the latter two right sets contain $b$ and the exit meets $B$, impossible.

Let $R=k$, still with $C'\subseteq B$. Then $A$ is either $y,z$ or all of $G$, since $y,z$ agree in $k$. The first option is impossible by the [full-split test](https://github.com/mahdip72/left-to-solve-biology/blob/24810619475a5a4cc9495964e501b27a01d7b0b8/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-13.md#a-test-for-splits-specified-by-two-columns). Indeed $P$ has exactly this pair as a block. Its other blocks both meet $B$, one at $b$, the other since only $r$ among the gaps of $k$ could be there. Together with $B$ they connect the complement, including the three $R$ gaps which are complete, while avoiding the common pair hull. The only possible exceptions on deletion are sole contact witnesses, all active in both rows.

For $A=G$, an exit touching $C'$ now gives a weak conflict with $A$ since its root contains $b$ and it meets $B$. The only alternative, $N=\{y,r\}$, requires $r=d$ since $w$ is a gap of $U$. The $U$ root would cross $R$ through $b$ and labels of $C'$, pinning the private gap $d$ via $y$. This too is impossible.

We have proved alignment, with $B\cap G$ joined to $S$.

### The side away from the exit

Suppose $|O|\ge2$. We can delete a single label of $O$ and preserve the weak failure for $A$ as follows. Keep at least one member of $O\cap B$. Use the surviving left sets of $R,j$, all the ternary cliques connecting $G$, and an exit into $S$. These connect because $B$ meets both $O$ and $G$, and the $j$ left set joins at $O$ or $S$. Every ternary has right contact $q$, and the two binaries have contacts on the required signs, provided the exit includes a label of $S\cap C'$. If the only possible exit is $N=\{y,r\}$, use also a path of graph cliques from $r$ to $S\cap C'$. Such a path exists since $r$ differs from $F$ in a ternary, and its away block cannot be $z,r$ in $H$. These cliques avoid $O$.

If $N$ is needed, its right set contains $b$ unless $U=k$ and $G\subseteq N$. In that exception $R=i$, so all of $O$ belongs to $B$. There is a $U$-active member of $O$. Otherwise $O=\{c,d\}$, and these two complete labels would agree in every ternary, since an away block through either would have to be their pair. Keep that active member, which lies in the $U$ root since $N$ meets $S$. This gives the remaining right contact.

The display deleting the chosen label must therefore admit assignment of $p$ to $B$. Drop $j$ and reattach the whole of $O$ at $p$, using a display on $O+p$. Indeed all $R$-active labels of $O$ are in $B$, and in every graph column an away block meeting $O$ stays inside $O$. Formally restrict the deletion display to the complement of $O$, then join the two edges toward $p$ at one node with a single pendant leaf $p$. This realizes $B$ on omitting $j$, impossible.

Thus $O=\{o\}$. This label belongs to the root or is a gap in every graph column. It cannot be complete, since then it would agree with $F$. Hence it is a gap in exactly one ternary, say $T_o$, and active in every binary.

### Orienting the private label

For the private pair take $p$ on the side of $o$. We show that in both mixed cases $p$ is also on that side. Suppose otherwise, so $q=w$ and $o$ are the entire small block of $j$.

Now $N$ cannot meet $S$. Otherwise the $U$ root on $p,o$ and $N$ give three contacts, with the $w$-side leaf containing the $U$ gap $w$. So there is an exit through $z$ in $H$, $b$ is in its root, and some clean $T$ has the away triple $G$. Apply the observation on merging $b$ after dropping $T$. The row supplying its singleton must be $T_o$. Indeed $o$ is in the root of every other ternary and survives since the sole possible exterior loss $t$ belongs to $S$. Thus $T_o$ is either $H$ or a clean pair row with $b$ in the root. In particular $T\ne T_o$.

Take a binary refinement of a display deleting $p$. The $j$ cut puts $S$ together off the path from $q$ to $o$. Let $v$ be the attachment on this path of the branch containing $S$. In $T$ the root contains $q,o$, so $b,y,z$ lie in one branch off this path. It must be the branch attached at $v$ toward $S$. Otherwise the path from $z$ to $t\in S$ and the path from $q$ to $b$ would intersect on the $q,o$ path, contrary to $H$.

Insert $p$ just off $v$ on the edge into this branch. This puts it on the required side in $j$. Every ternary other than $T_o$ has its root on $q,o$, so its root can extend along that first edge. The root of $T_o$ already uses the edge through $q,b$. So does the $U$ root through $o$ and an active member of $S$. Since $p$ is a gap of $R$, this is a full display. The contradiction proves the orientation.

### The final conflict

Delete $q$. In a display with the forced assignment of $p$ to $A$, take a cutting edge $e$ of $j$ with $p,o$ near and $S$ far. Since $A+p$ uses $e$ and $o\in B$, the whole of $B$ is near.

Take the orders on the away blocks by increasing depth of the highest vertex of their hulls rooted at $p$. Thus if one block reaches the near side and the other lies entirely in $S$, the former comes first. Drop $j$ and restore $q$ beside $p$, retaining those orders and the assignment to $A$. This works also when $q$ is a gap of $U$. Now change to the passing assignment $B$. A full conflict for the same orders must exist. Take one minimal in its requirements, with left union $V$. It uses $R$ since the other requirements display. Thus $V$ contains $A$, in particular $S\cap C'$, and meets $B$. It misses $p,q,o$, since these belong to no available left set. Hence $V$ meets $B\cap G$. Some later away block must be selected whose ternary root misses $V$. Otherwise this would be a weak conflict. A left set contained in another selected one is redundant, since removing it preserves the union and connectivity.

**Suppose first $R=i$.** Then $S\subseteq V$. A ternary with missed root cannot be clean. Indeed a contact in $V\cap B\cap G$ lies in its confined away block, which comes first since it reaches the near side. The other away block is wholly in $S$ and redundant. The same argument excludes $H$ whenever $V$ contains a near $b$ or $z$. In fact in $H$ there is at most one away block meeting $G$.

We must therefore have $V\cap B=\{y\}$ with $H$ the missed root. A selected graph block through $y$ includes $z$, by the clean pair and the agreement in $U=k$. If $z$ is near we are done. Otherwise this selected block crosses $e$, so its root lies on the near side. It needs an unstrengthened right contact in $V$, since it is binary or the earlier block in a clean ternary. This contact can only be $b$. Thus $b$ is near and in $V$, again a contradiction.

**Suppose $R=k$.** Then $y,z$ cannot be in $B$. Indeed an exit to $S\cap C'$ would cross $R$ by using $y$ or $z$, while its root contains both $b$ and the private gap $p$ of $R$. For $N=\{y,r\}$ alone we must have $r=d$, but the $U$ root crosses $R$ through $o$ and members of $S\cap C'$. This pins $d$ via $y$. There are no other possibilities for an exit.

Consequently $B\cap G=\{b\}$ and $b\in V$. Each ternary putting $b$ off root has $b,z$ together in that block, so it crosses $R$. Its root cannot contain $o$ by private confinement at $p$. Hence only $T_o$ can put $b$ off root. The $U$ root contains $b$ too. The selected block supplying $b$ must therefore be the one in $T_o$. It is first since it reaches the near side and the other away block lies entirely in $S$. Its root must meet $V$ without strengthening. Every other ternary root contains $b$, so no missed root is possible. This contradiction completes the exclusion of $j$ as a separator.

## What remains

A private companion of $z$ has been excluded. The complete shared label $w$ cannot have a private companion either, since only $j$ could separate it from that companion. Thus the only possible repetitions are the incomparable pair $z,w$ and the private pair $c,d$. If $c,d$ agree, only $i$ can separate them. At least one of the two repetitions is required by [desk 23679](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md). This argument allows both simultaneously.
