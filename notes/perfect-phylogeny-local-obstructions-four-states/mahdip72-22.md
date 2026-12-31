# A unique repeated pair and a disconnected graph at sixteen taxa

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

Consider a finite family of characters with at most five states each. Suppose all subfamilies of at most seven characters display, yet the entire family does not. Minimize the number of characters, then the number of taxa, then the sum of the state counts. We work with eight characters on sixteen taxa in this minimum.

Assume five characters have three nonsingleton states and three have two, with exactly one nonprivate singleton among the five ternaries. By [desk 23669](https://github.com/mahdip72/left-to-solve-biology/blob/d69f2a62dea4484c6dea5c985698310c93b0b0a4/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-15.md) all columns have five states. By [desk 23679](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md), the singleton has one binary coowner and there must be a repeated complete signature on the ternaries. The only remaining pattern is D of [desk 23680](https://github.com/mahdip72/left-to-solve-biology/blob/b221497c5c0bdd8e7bac2e0859b94abaa0c2745e/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-19.md) and [desk 23681](https://github.com/mahdip72/left-to-solve-biology/blob/488f19010786ccee5a28f707df377b5da2e60f22/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-20.md). In D [desk 23682](https://github.com/mahdip72/left-to-solve-biology/blob/763832f11cca3cfab75b92b3e51fe7cd2bb6f2e9/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-21.md) allows just two possible repeated pairs.

**Result.** Exactly one pair repeats, the two labels shared between the binaries. Consider all other labels. Join the members of each ternary block away from that pair, and join all labels active in both endpoint binaries. The graph has exactly two components. The component away from that last clique contains the shared ternary singleton and at most three other labels. Also at most two joint binary corners occur on the clique. The proof is analytic.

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

A four-intersection contradiction means two blocks of each of two columns meeting in all four combinations. For two ternaries having five active contacts a vertex of degree two is impossible by the double-star result. In particular, if a pair block already has two contacts then the entire pair of ternaries has at most four contacts.

## The private pair in D

Continue with

$$
G_i=\{a,z,w\},\qquad G_j=\{b,y,z\},\qquad G_k=\{c,d,w\},\qquad G_H=\{y,h\}.
$$

Here $a,b,c,d,z,w$ are the six complete labels. By [the endpoint argument](https://github.com/mahdip72/left-to-solve-biology/blob/763832f11cca3cfab75b92b3e51fe7cd2bb6f2e9/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-21.md) the only possible repeated cells are $\{c,d\}$ and $\{z,w\}$. At least one is needed. If $c,d$ agree then they are separated in $i$ alone.

Suppose $F=\{c,d\}$ is a cell. Put $G=G_i$ and let $C$ be the eleven labels outside $F+G$. We call the block containing $F$ the root in each ternary and in $j$. All such roots cross $i$. The other blocks are called away blocks.

### A private label and two shared labels

In any clean row an away block meeting $G$ is confined to $G$, by clean mobility. In $H$ this holds for an away block through $a$ by privacy. Any two confined pairs in the clean rows are identical by four intersections using $F$, since every member of $G$ is complete.

The same conclusion holds if one of the pairs is in $H$. To see the extra issue, suppose $T$ is clean with one pair and $H$ has a different pair. The remaining member of $G$ in $H$ cannot be in its root, by the four intersections just used. Therefore that remaining member must be a shared gap $u$, with an exterior contact $t$ in its block. The $H$ pair is $a,x$ with $\{x,u\}=\{z,w\}$. The $T$ pair contains $u$. The contacts at $F,a,x,u$ are four distinct ones with a degree-two vertex at the $T$ pair. Thus the third $T$ block equals $y,h$, the two gaps of $H$.

In the five omissions retaining $i,T,H$, the two $H$ blocks and the $T$ pair connect $a,x,u,t$ away from the cut of $i$. Thus $a$ is forced to the side of $t$. Another clean row carrying the same pair or the triple would give this force also on omitting $T$, exceeding the private cap. Consequently every other clean row groups $F+G$. Now drop $H$ and merge $u$ into the side of $t$ in $i$. Only members of $F$ and at most $t$ as a sole contact can be lost. The private $h$ must gain a singleton, impossible in $T$ since $y$ survives. Hence $t$ is the sole contact and some other clean $U$ has the pair $h,t$. Compare $H,U$ at $F,a,u,t$. These are four contacts with the $H$ pair $u,t$ of degree two. The remaining $U$ block cannot have a contact, impossible since one of the two $H$ gaps is already in $h,t$. This proves the conclusion.

We claim $a$ never occurs in an away pair. Suppose there is such a pair $a,x$ in $T$, where $\{x,u\}=\{z,w\}$. Every clean row keeps $a,x$ together. Thus $H$ distinguishes them by the endpoint result. In particular $T$ is clean. In $H$ the label $a$ is in the root by confinement and the exclusion of another pair. The label $x$ lies in an away block with at least one exterior contact $t\in C$, since the pair $x,u$ is excluded too.

In all five omissions retaining $i,T,H$ the contact through $x$ forces $a$ to the side of $t$ in $i$. This exhausts the private cap, so no other clean row has $a,x$ off root together. Hence all other clean rows group $F+G$. Since $u$ differs from $F$ somewhere, it is also away in $H$. It cannot be with $x$ there, by four intersections with $T$ at $F,a,x,u$.

Drop $T$ and make the merger of $a$. As in [the two-row force](https://github.com/mahdip72/left-to-solve-biology/blob/763832f11cca3cfab75b92b3e51fe7cd2bb6f2e9/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-21.md#when-j-separates-a-cell), at least six columns are essential, with only $H$ possibly dropped as well. Only the two members of $F$ and $x,t$ can be lost. Thus $a$ needs a new singleton, possible only in $H$, whose root is then exactly $F+a$. One of the two away blocks there has at least two exterior contacts. Now drop $H$ and merge the gap $x$ or $u$ from that block in $i$ to the side of its contacts. By the [seven-column test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#result-for-seven-columns) only the members of $F$ can be lost. The private $h$ cannot gain a singleton, since even $T$ has the surviving $u$ in the root. This proves the claim.

In particular there is a ternary with the whole triple $G$ as an away block, since $a$ differs from $F$. Also some row has $a$ in the root with $z,w$ off root together, unless these two shared labels are in separate away blocks in $H$. Indeed $a$ differs from each of them, and in clean rows the only possible distinction uses an away pair $z,w$.

### Ruling out separate away blocks in H

Suppose $H$ has separate away blocks on $z,w$, each with exterior contacts, and $a$ in the root. Let $T$ have the triple $G$, necessarily in a clean row. In the pair $T,H$ there are four contacts at $F,a,z,w$. There cannot be a fifth. Otherwise the saturated pair would have the triple as a center and the $H$ root as the other center, since the latter has at least two contacts. Each $H$ leaf would then have to lie wholly inside the triple. But each needs an exterior label.

The third $T$ block therefore equals the gaps $y,h$ of $H$, and the two exterior sets of the $H$ away blocks consist of the two gaps of $T$, one each. Denote these contacts by $t,u$. They have the same $i$ value since the two $H$ blocks attach through the triple away from the $i$ cut in a joint display. They both force $a$ to their side.

Drop $T$ and make that private merger as above. Only the members of $F$ can be lost now, since deleting a label of either route through $z,t$ or $w,u$ preserves the other. No other clean row can have the triple off root, by the five-omission cap. The $H$ root is large, so a new singleton at $a$ requires a clean $P$ with root $F+a$ and away pair $z,w$. But $P,T$ have five contacts with degree two. Three contacts are at $F,a,z$, a fourth at $y$ between the third blocks, and the large $T$ root meets the large third $P$ block. The triple has degree two. This is impossible.

### Agreement in the third binary

Thus there is a ternary $P$ whose root contains $a$ and with $z,w$ together away. Its away block on $z,w$ may be larger if $P=H$. We have

$$
a\text{ belongs to the root in }j.
$$

Otherwise the $P$ root crosses $j$, leaving its gap $z$ with its active label $w$. This is impossible by clean mobility unless $P=H$. In that case remove $H$ and merge $z$ toward $w$ in $j$. Only $a,w$ may be lost, since either member of $F$ gives the opposite witness to $a$. In a clean row $w$ always agrees with $z$, and $a$ is either in the root with $F$ or with $z$. Thus the private $h$ cannot gain its required singleton.

### Finishing the private pair

We give the assignment argument to specify why the two additional $j$ gaps $b,y$ cause no difficulty. Use the graph on $G+C$ with a clique for each away block of the five ternaries and $j$. The triple connects $G$. Each clique joining $G$ to $C$ is in a column with $a$ in its root. In fact it can only meet $G$ through $z,w$ in $H$ or $w$ in $j$. Every ternary has at most one away block meeting $G$, by the exclusions above.

By omitting $k$, each clique avoids the path between the two members of $F$, so each component meets at most one sign of $i$ in $C$. Write $C=S+O$ according to the two signs, naming $S$ the sign reached by $G$ if one is. Both signs occur by the minimum block size.

Use [the two assignments in desk 23679](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md#the-two-assignments-at-a-private-pair) with owner $k$ and separator $i$. At either member of $F$, assignment to the same block $A$ of $k$ fails weakly. The other block $B$ passes weakly. Omitting $i$ or deleting the companion forces the assignment to $A$. In the weak failure the $k$ left set $B$ must connect the signs, since the graph cliques cannot and the $i$ left set only joins one sign to the companion. Thus $B$ meets $O$. The cuts of $i,k$ have at most two active corners by the private-pair test. For instance a third would allow filling the fourth by assigning the appropriate member of $F$ in $k$, using a passing admission retaining $i$ or deleting the companion. Thus $C\subseteq B$, or $B\cap C=O$ and $A\cap C=S$.

If $C\subseteq B$, then $A=\{a,z\}$. Some graph clique must join $G$ to $C$ by the right contact for $k$ in the weak failure. For the passing assignment take the left sets $A$, the block of $P$ on $z,w$, and this joining clique, using a repeated requirement just once. They connect and meet all weak right sets via $a$ and an exterior contact. This is impossible.

So the cuts align, and $B\cap G$ has a graph path to $S$. If $|O|\ge2$, delete one label there and take $p$ to be the member of $F$ on that sign and $q$ its companion. The weak failure at $p$ persists. Use the surviving part of $B$, $q+S$, and the cliques of that path. Their right contacts are $S$, a surviving member of $O$, and $q$ respectively. Thus the deletion admits the assignment to $B$. Drop $i$, remove the remaining members of $O$ and reattach $O$ at $p$ using a display on $O+p$. This works since $O$ is in $B$ and only the root blocks can span the join in the graph columns. It contradicts the forced assignment on omitting $i$.

We obtain $O=\{o\}$, so $o$ is in no graph clique. Take $p$ on that side and use the [orders after deleting $q$](https://github.com/mahdip72/left-to-solve-biology/blob/3a7e7abb23a3de4147b72d674c84ea41e3a9c4a6/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-18.md#the-order-after-deleting-the-companion). In the deletion display the separating edge of $i$ with $p,o$ near and $S$ far is used by $A+p$, so all of $B$ is near. Restore $q$ beside $p$ and drop $i$, then switch to assignment $B$ with those same orders. In a minimal full conflict the left union contains $A$, hence $S$, misses $o$ and meets $B$ at some label of $G$. Some ternary root must miss the union since the weak test passes. But the indicated near contact is active in **every** ternary. In a row with missed root it therefore lies in the unique away block meeting $G$. This block comes first because the other away block is wholly in $S$. That later block is redundant, being contained in the selected $A$, so it cannot supply the necessary strengthening. This contradiction excludes $c,d$.

## The shared pair

Thus $F=\{z,w\}$ is a cell and the other four complete signatures are distinct. In the rest of the note roots are on this new $F$. Use side 0 in $j$ at $w$ and in $k$ at $z$. Let

$$
L=\{b,y,c,d\},\qquad \Omega=\{\text{ten labels active in both }j,k\}.
$$

In particular $a$ is in $\Omega$. The graph on $L+\Omega$ has a clique on $\Omega$ and a clique on each away block in the five ternaries. Here and below an exterior label is a member of $\Omega$.

Call a column omission or single-label deletion outside $F$ denying if the resulting table has no display with a cherry on $F$. By the [split cap](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#a-five-omission-bound-for-private-gaps), at least two distinct column omissions deny. Neither $j$ nor $k$ can deny, by copying. In any denial their cuts must occur on the $w,z$ path, in that order with disjoint 0 sides. Otherwise the cherry could be put where the two 0 sides meet, since every ternary root occupies the path and both labels are gaps of $i$. See [the cut argument in Part I](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#displays-without-the-pair). In particular 00 is absent from $\Omega$, and each away block is monochromatic in $j,k$ wherever active. For the latter assertion use a denying omission retaining its ternary.

A useful consequence of private confinement is that an away block containing $b$ with a $j$-active contact forces its root to avoid all $j$-side-1 labels, since $w$ is there. The analogous rule for $c$ or $d$ uses $k$ and $z$. In particular a block with $b$ and either $c$ or $d$ forces the root to avoid all of $\Omega$.

### Three occupied corners are impossible

Suppose 01,11,10 all occur in $\Omega$. By the leaf test $b$ has $k$ value 1 and $c,d$ have $j$ value 1. In every joint display $z$ is on side 1 of $j$ since it belongs to the leaf on the $k$ side. Drop $k$ and make this merger in $j$. As in [the corner argument of desk 23669](https://github.com/mahdip72/left-to-solve-biology/blob/d69f2a62dea4484c6dea5c985698310c93b0b0a4/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-15.md#the-two-shared-labels-cannot-form-a-cell), all seven columns are essential and only sole witnesses of the three corners can be lost. The singleton cover therefore applies. Both $c,d$ must acquire singletons.

If $T$ supplies the singleton for $c$, its block is away, since both members of $F$ survive. It has at least one other label and each such label is a lost exterior contact. Its root avoids side 1 of $k$. Hence $b$ is in the third $T$ block. In particular $T$ cannot supply both singletons. No 01 label can be active in $T$. It cannot be in the root by its $k$ value, or with $c$ by its $j$ value. In the third block with $b$, it would force $d$ into the root by monochromaticity, pinning the private gap $b$ in $j$ by the crossing of that root. Thus every 01 label must be a gap in both distinct ternaries supplying singletons, impossible.

### Consequences if the graph is connected

We now assume connectivity. We show it leads to a contradiction, accounting for the incomplete label $y$ among the four vertices in $L$. For a deletion, keep the remaining cliques, restricting their labels in a taxon deletion.

In any denial each away clique stays in one of the three regions 01,11,10 since its hull avoids the path. Thus any member of $L$ in a region missing from $\Omega$ is disconnected from all surviving exterior labels. The artificial clique on $\Omega$ causes no difficulty since the path to the first exterior label would have to stay in that region.

* If an outer region is missing, choose one such region. Its terminal block contains a fixed nonempty subset of $L$ besides its member of $F$. In a denial every surviving member of this subset must be disconnected and at least one survives. Otherwise there is no remaining terminal constraint on that member of $F$.
* If both outer regions occur, the middle 11 is missing. A denial must put at least one $j$-active and one $k$-active member of $L$ there, necessarily distinct. Without one of these the cuts can be made to coincide and allow the cherry, by [the same path argument](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#displays-without-the-pair).

Consequently omission of $i$ cannot deny and at least two ternary omissions deny. For a vertex $v$, say another label is below $v$ if it is separated from the surviving $\Omega$ on deleting $v$ in this graph. This is the usual cut-vertex order away from a common source attached to the exterior vertices. The vertices below any one vertex are in $L$, and incomparable vertices have disjoint sets below them.

Let $D$ consist of all denying taxon deletions outside $F$. In the outer case its members are on a chain above one fixed required member of $L$. Choose such a required member with no other required member below it. Its own deletion cannot deny. Thus at most one member of $D$ is exterior. In the middle case every member of $D$ has at least two labels below it. There can be at most two exterior members. If there are two then each has a disjoint pair below it, one from $b,y$ and one from $c,d$, and no other deletion can deny. If there is only one exterior member all other denying vertices are below it, since an incomparable interior cut with two vertices below it would require a fifth vertex of $L$. There are at most two interior denying vertices in the middle case. These facts also follow from [the order argument](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#few-taxon-deletions-can-deny-the-pair) without its extra chain restriction.

### Excluding four losses

Thus $|D|\le3$ unless there is a chain

$$
r,A,B,C,d_0
$$

with $r$ exterior followed by the four vertices of $L$ in some order, each below its predecessor. Along this chain all four consecutive edges must be present and be entire away blocks. In fact a path from the source to $d_0$ passes through them in order with no available intermediate vertex, and a third label in the same clique would bypass a cut. No nonconsecutive pair among them can be in an away block. In particular a ternary block meeting $L$ away from the root must be one of the four pairs on the path.

Take ternaries $T,U,V$ with blocks $A,B$, $B,C$, $C,d_0$, respectively. If a row has both end pairs, choose $T=V$. Its root then contains at least eight exterior labels. Neither end pair can contain $b$ and a private $k$ gap by the confinement rule, so the end pairs must be $b,y$ and $c,d$ in some order. In comparison with $U$, the contacts at $F,A,B,C,d_0$ are five distinct contacts with degree two unless $U=H$ and $y$ is $A$ or $d_0$. In that exception $B,C$ include $b$ and a private $k$ gap. Hence the root of $U$ has no exterior label. Its remaining block must meet the large root of $T$, again giving a fifth contact with degree two at the end pair not containing $y$.

We can therefore take the three rows distinct, with no row having both end pairs. Wherever active $C$ is in the root of $T$, $B$ in that of $V$, and $d_0$ in that of $U$. The four intersections at $F,B,C,d_0$ of $U,V$ are impossible unless $y=d_0$ with $U=H$, or $y=B$ with $V=H$. In either case $A$ is active in $U$ and cannot be in its root, by four intersections with $T$ at $F,A,B,C$. Thus $U$ has the pair $r,A$ and its root contains at least seven exterior labels.

If $y=d_0$, the pair $B,C$ cannot contain $b$ by this large root. Thus $A=b$, so the $T$ root has no exterior label. The large third $T$ block meets the $U$ root. This adds a fifth contact to those at $F,A,B,C$, with the pair $A,B$ of degree two.

If $y=B$, then $A=b$ would force the $U$ root to avoid $j$-side 1 by $r,A$ and $k$-side 1 by $B,C$, impossible. Thus the pair $C,d_0$ contains $b$ and a private $k$ gap. The root of $V$ has no exterior label, so its third block contains at least eight of them. In particular $A$ is in its root. Now $U,V$ have four contacts at $F,A,C,d_0$ and a fifth between the large $U$ root and the large third $V$ block, with $C,d_0$ of degree two. This finishes the chain argument.

### The marker count

Identify $F$ to a marker $m$ with its two active binary values and a gap in $i$. The table has fifteen labels and sixteen inherited gaps, with the only repetition at $y$. A root formerly equal to $F$ counts as losing a block if it shrinks to a singleton. The marker displays precisely when the cherry is admitted, also for the omissions and deletions considered here.

Apply [the marker count of desk 23681](https://github.com/mahdip72/left-to-solve-biology/blob/488f19010786ccee5a28f707df377b5da2e60f22/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-20.md#profile-c-with-f-and-a-missing-corner). We detail why the position of $y$ is harmless for this count. For any denying ternary omission take a column-minimal incompatible subfamily after that omission and then a taxon-minimal incompatible restriction $K$. All three binaries survive, as does $m$. All lost labels belong to $D$, so at least twelve remain. The singleton cover holds, including for families with at most five columns, by [the shortened-column argument](https://github.com/mahdip72/left-to-solve-biology/blob/d69f2a62dea4484c6dea5c985698310c93b0b0a4/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-15.md#accounting-for-the-shortened-column).

Let $q$ be the number of missing ternaries, $\epsilon$ indicate that $H$ is missing, and $s$ count discarded labels that were private gaps of missing ternaries. Then

$$
E(K)\le5-3q+\epsilon+s,\qquad E(K)+e(K)\le6-3q+s .
$$

There are $2q-\epsilon-s$ surviving private gaps to replace with new singletons. In the state count only the $s$ discarded labels could have lacked a gap among the retained columns. In particular even if $H$ is missing the label $y$ still has its $j$ gap. Since $s\le2$, the bounds give $q=1$ exactly as in the cited calculation. In brief $q\ge3$ would give negative excess, and $q=2$ leaves at most one ternary on at least twelve labels unless $s=2$. In that exception at least thirteen labels remain and $E+e\le2$, so the [six-column bounds](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#one-nonbinary-column-in-a-smaller-obstruction) and [two-ternary bound with private gaps](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#two-ternaries-without-repeated-gaps) exclude it too.

Every denying clean ternary $T$ has a gap in $D$. Otherwise $E(K)\le2,\ E(K)+e(K)\le3$, and by the seven-column bounds $K$ has twelve labels with $E(K)=2$. Thus all three members of $D$ are lost and both block losses must supply singletons at the two gaps of $T$.

In this event the three members are comparable and there is another member of $L$ below the last. In the middle case this uses the two labels required below each denying vertex and the count of four vertices in $L$. Follow a shortest path from the highest of the three to the last, through the middle one. The away cliques on this path have at most one label outside the three. Indeed no other exterior label can occur, no label below the last can occur, and if all three are in $L$ there is no spare vertex at all. On deleting the three, any such clique costs a block without giving a singleton at either private gap of $T$, since any spare vertex lies in $L$. Thus all these path edges would have to come from $T$. This is impossible for the two edges at the middle vertex of a shortest path. This proves the assertion.

### One exterior member

There is at least one exterior member of $D$ since there are at least two denying ternaries and at least one is clean. If there is just one, say $r$, the only denying ternaries are a clean $T$ with gaps $r,u$ and $H$ with gaps $y,h$. In particular $u,h$ are exterior labels distinct from $r$.

There are exact away pairs $r,u$ in a row $R$ and $r,h$ in a row $S$. Indeed each surviving private gap needs a new singleton in its marker obstruction. It cannot come from a root since $m$ survives, and no other loss besides $r$ can share an away block with $u$ or $h$, since all others are below $r$. The row $S$ is clean. Take any row $W$ with an away edge from $r$ to a vertex $x$ below it. That block has no other exterior label. Also $u$ is active in $W$ since $W\ne T$.

If $R$ is clean, the contacts of $R,S$ at $F,r,u,h$ imply that every other jointly active label is in both roots. In fact the pair $r,u$ already has degree two, and the only one of the four contacts capable of receiving another label is the root contact. Thus $x$ is in the $R$ root and the other away block of $R$ is contained in $\{h\}+G_S$. Comparing $R,W$ at $F,r,u,x$ gives four contacts with the same degree-two block, so that other away block of $R$ lies in $G_W$. But $W\ne S$ and the gaps are disjoint, impossible.

So $R=H$. First suppose $x\ne y$. Again $H,W$ have four contacts at $F,r,u,x$. If $x$ belongs to the root of $H$, the remaining $H$ block lies in $G_W$. Otherwise it contains $x$ and its $W$-active members all lie in the $W$ block of $r$. In that latter case it contains no exterior labels and hence lies in the $W$ block of $r$, except possibly for $y$ which is absent from $H$. In the former case $W$ is clean and $G_W\subseteq\Omega$. Either way removing $H$ does not disconnect the graph, a contradiction.

The only possible first step from $r$ toward its descendants is therefore the pair $r,y$ in a clean $W$. Now use the marker obstruction after omitting $H$. It must lose $r$ for $h$ to gain its singleton. It also loses a block at the pair $r,y$ in $W$, whether $y$ is retained or lost. These are different losses. Thus $E(K)\le2$ and $E(K)+e(K)\le3$. As before, exactly three labels must be lost, all of $D$, and $E(K)=2$. There is no room for another block loss.

Take the shortest path from $r$ to the lowest of the three lost vertices through the middle one. Its first step is $r,y$. Any later step costs another block if its ternary is retained. Indeed the same spare vertex argument applies, and neither the pair $r,y$ nor the pair $r,h$ can supply a later edge. In particular the second step must come from $H$, impossible since it involves $y$. This excludes one exterior member.

### Two exterior members

In the only remaining case each of the two exterior vertices $r,s$ cuts off a disjoint pair. Take the pair containing $b$ and name its other member $c$. These two have value 1 wherever active in $j,k$, as seen in the middle region on deletion of their exterior vertex. They must themselves form an away block. Indeed the exterior vertex is in 01 or 10 and can join only one member by monochromaticity. They need an edge between them for connectivity, and this edge cannot take a third label. The same argument gives middle values for $y,d$ on the other branch.

In a row with block $b,c$, the root has no exterior contact. Nor can it contain $d$, since $d$ has $j$ value 1. Thus the third block contains $d$ with at least eight exterior labels. This bypasses its cut vertex. The contradiction finishes the connected case.

## Consequence

If the one-shared-ternary-gap profile survives, $z,w$ form its unique repeated cell. In the graph just used there must be a component inside $\{b,y,c,d\}$. Every such component contains $y$. Indeed without it all members are complete, with distinct signatures different from $F$. Restrict a ternary display to the component and $z$. In a binary refinement rooted at $z$ a cherry in the component has identical signatures, since every away block meeting the component is confined there and is nonsingleton. A singleton component is also impossible for a complete label since it has some away occurrence. Thus the sole component off the exterior clique contains the unique nonprivate ternary gap $y$.
