# Six nonbinary characters at sixteen taxa

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

Suppose a finite family of complete characters with at most five states each has no display although every subfamily of at most seven characters displays. Minimize first the number of characters, then the number of taxa, then the total number of states. Write c for the number of characters with at least three nonsingleton states.

**Theorem.** This minimum cannot have eight characters on sixteen taxa with exactly six nonbinary characters.

Separately, consider any taxon-minimal family of seven essential characters, each with at most five states, that fails to display. If the sum of the state counts is at most the number of taxa plus sixteen, no character can be a full binary split. With a budget larger by one, a character with two nonsingleton states cannot have a single private singleton and no others. On at least thirteen taxa the latter exclusion applies even if the singleton is shared. These estimates do not need minimality in the state counts.

## Context and conventions

The earlier notes [R, desk 23511](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md), [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md), [desk 23526](https://github.com/mahdip72/left-to-solve-biology/blob/7e315a23e72a1e66ae298dee6b4244083fe68645/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-8.md) and [desk 23535](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md) restrict the minimum to eight characters on thirteen through sixteen taxa. On sixteen taxa, [desk 23627](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md) and [desk 23629](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md) leave four through six nonbinary columns. [Desk 23649](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md) excludes the four-ternary profile. We treat the case of six nonbinary columns here. All results are subject to review. These are necessary conditions on a hypothetical five-state example. They do not establish existence or improve a lower-bound witness.

Use **M** for Part M of R and **Part IV** for that of desk 23522. As there we use the work of 0thomas, greenpendulum, mettavector, Alex-Bouchet, the rooted tests of ururk in [PR 358](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/358) and the private merger method of TanmayPatil-1, [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478) §15. We do not assume the latter's seven-character arity result or five-state bound.

A block is a nonsingleton state. Each singleton is called a gap and has its own state. Each label is a gap in some column by M §1, and a private gap in one column if that is its only gap. A binary has two blocks, a ternary three. A display is a tree on the labels in which each column has disjoint hulls for its blocks. A block crosses a split when it meets both sides. A binary separates two labels if they lie in its two different blocks. A separator of a cell separates two of its labels. Every omission of one column or deletion of one label displays. In particular, the active incidence graph of any two columns, with edges for nonempty intersections of blocks, is a forest. See [Part A of the seventeen-taxon note](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-framework).

Throughout, Part J means [the six-ternary section of desk 23535](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#j-six-ternaries). When adapting this or a seven-ternary argument we use the same names for the labels and blocks local to that argument. An admission refers to an omission for which a display can be chosen with the stated cut. A word specifies sides for singleton labels of a binary and is allowed when no column has two blocks crossing the resulting full split. A blocked word is admitted at most once. We use the [private merger bound](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md#a-five-omission-bound-for-private-gaps) and [the connected-pair test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#connected-ternary-pairs-at-sixteen-labels). Taxon sets are written additively for disjoint unions.

## Guide to the cases

First count the shared gaps. We deal with the loss of a singleton in a binary or ternary, and with shared gaps at two ternaries. The different-owner argument in that case also applies to the separate section on a four-block column. For six ternaries we treat disjoint binary gap sets with two different co-owners, one shared binary gap and an extra incidence, and the triple gap. Then we take two common binary gaps. Finally we return to disjoint binary gap sets with the same co-owner. The only new enumeration is the small six-column check in this last case. Its source and an independent orbit count are at the end.

| Question | Where to start |
|---|---|
| What are the possible shared gaps? | [Initial count](#six-nonbinary-columns-on-sixteen-labels) |
| What if a character uses fewer than five states? | [Short binary](#a-binary-with-just-two-gaps-is-impossible) and [short ternary](#a-ternary-with-just-one-gap-is-impossible) |
| Can one character have four blocks? | [Four-block column](#six-nonbinaries-including-a-four-block-column) |
| What if the binaries share a gap and two ternaries also share? | [Common gap between ternaries](#connected-ternaries-with-a-common-gap) |
| What if a binary shares once with each of two columns? | [One common binary gap and a further binary–ternary gap](#one-common-binary-gap-and-a-further-binaryternary-gap) |
| Can three columns share one label? | [Triple gap](#the-single-triple-ijt) |
| Can the binaries share twice? | [Two common binary gaps](#two-binary-columns-with-two-common-gaps-at-sixteen-labels) |
| What if binary gap sets are disjoint? | [Mixed words](#disjoint-binary-gap-sets-mixed-words), [different co-owners](#two-different-ternaries-sharing-with-different-binaries), [common co-owner grouping a pair](#a-common-ternary-sharing-separately-with-the-two-binaries) and [common co-owner separating a pair](#six-ternaries-with-one-co-owner-separating-a-private-pair) |
| Which estimates apply outside this case? | [Seven columns and a gapless split](#seven-essential-columns-with-a-gapless-split), [a single undecided label](#seven-essential-columns-with-a-one-gap-binary) and [the resulting test](#a-test-for-splits-specified-by-two-columns) |
| How is the third branch marked in desk 23627? | [Clarification for the earlier proof](#clarification-of-the-third-attachment-in-the-seven-ternary-argument) |
| How can I repeat the enumeration? | [Method and commands](#one-ternary-and-five-binaries) and [programs](#appendix-replay-programs) |

## Six nonbinary columns on sixteen labels

Use the eight-column minimum and the conventions of [seventeen, Part A](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md). Write $i,j$ for the two binaries. Every column has at least three states, so the private merger bound is five admissions and the shared merger bound is six. We use [M](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md), especially the private moves of §2 and the two-gap marker test of §§3–4.

The singleton cover gives at most two excess gap incidences. Each binary has at least one gap and at least one shared gap. With one excess incidence the two binaries share a single gap and just one gap incidence is lost from the maximum, either in a binary or a ternary or by replacing a ternary with a four-block column. With two excess incidences all columns have five states, six are ternaries, and the shared gap owners are one of the following up to symmetry. Here $T,U$ stand for ternaries.

* A single triple $i,j,T$.
* Two double occurrences $ij,ij$, $ij,iT$, $ij,TU$ or $iT,jU$. In the last case $T=U$ is also possible.

### A binary with just two gaps is impossible

Here $i$ has blocks $A,B$ and gaps $p,z$, with $p$ private and $z$ shared only with $j$. The other gaps of $j$ are private. Write $0,1$ for the two sides $A,B$, and write a word for the placements of $p,z$ in that order.

For each fixed value of $z$, at most one word is allowed by private adjacency at $p$. An omission admitting this value can always use that allowed word if present. Each value of $p$ must be compulsory in at least two omissions retaining $i$. Thus there is an allowed word for each value of $p$. Indeed if neither layer has one for a given value, a layer with no allowed word can contribute at most one compulsory admission of that value and a layer with an allowed word contributes none. Both layers cannot be entirely blocked since there are seven omissions. Thus the allowed words are opposite, and every omission admits one of them.

Let $L$ be the block of $j$ on $p$, and $S$ its other block. The block $S$ stays on one fixed side since otherwise $L$ could not reach either side besides $p$, by the two allowed placements. Name the sides with $S\subset A$.

Suppose the two mixed words are allowed. The marked exchange of [Part J](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#exchanging-a-collapsed-pair-with-another-label) with $x=z,y=p$ applies without collapsing any labels. If $L$ misses $B$, that exchange converts $10$ to $01$ since the only possible singleton $x$ outside $i$ is in $j$, with no $B$ anchor for $y$. If $L$ meets $B$, then $01$ converts to $10$ by adjoining $z$ to $L$ along the $B$ side and applying M §2. This side has no $S$ labels and $L$ reaches the cut via $p$. Both words remain allowed after this merger as $S\subset A$. Without $j$ the exchange is immediate. Either direction alone contradicts the private merger bound.

Consequently $00,11$ are allowed. Now $L$ meets $B$. Otherwise $B$ consists precisely of the two private gaps of $j$, and $00$ isolates that pair. No other column can separate the pair since this would block $00$. This contradicts copying.

Use the anchor types, pure cliques and conflicts of M §3 on the other six columns. Include $j$ with $z$ formally added to $L$, hence as a joint state with no separate link. It contributes just the pure clique $S$ on $A$. The following checks justify this use of the formal merger.

* In either far marking adjoining $z$ to $L$ makes no difference, since $p,z$ are both on the exterior.
* A near $B$ marking has no contact of $S$, so the merger is free there. On near $A$, $L$ already contains $p$ and the exterior marker since it meets $B$. Thus $S$ stays off the tripod median even without merging $z$. This proves the necessary near conflict test. On compression the new connection of $L$ uses the old median and existing paths to it, so again no merger was required beforehand.
* Expansion gives a near display even with the formal merger, and therefore a valid near display with the original gap.

There is a separator of $p,z$ among the six columns by copying. If only one anchor type occurs, all separators have the same orientation and there is no separate link. The mixed word placing $p,z$ with their respective anchors is then allowed, since $S$ stays on one side. This is impossible.

Otherwise one side is conflict-free. Indeed two opposite conflict witnesses together use at most six columns by M §3, and an omission retaining both still admits an aligned word. Every anchor column uses at least two states on the conflict-free side, hence at most three on the other. In any omission retaining two anchor types, compression at the median on the latter side and expansion on the conflict-free side therefore give the aligned word on the conflict-free side. There is at most one omission with only a link type, since that omission must lose all separators. If only a separator type remains, gluing at $p$ as in M §4 gives the aligned word placing $p$ opposite its anchor, since $S$ stays on one side. Now changing $p$ alone gives the locally allowed mixed word placing both gaps with their anchors. Thus either value of $p$ is available. This gives the same value of $p$ in at least six omissions, a contradiction.

### A ternary with just one gap is impossible

In this profile both binaries have two private gaps and the same third gap $z$. All other labels are private gaps of the six ternaries, one of which has one gap. Apply [Part J](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#j-six-ternaries), equivalently Part J of the seventeen-label argument, with $|Y|=11$. Here is the transfer in detail.

1. The admission and movement bounds are unchanged. Every pair of ternaries has disjoint gaps and a private gap each, so [the double-star test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#connected-ternary-pairs-at-sixteen-labels) applies to all of them. Use [the weak test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa) for weak passage with a companion. For different private owners the projection has $|G|=5$ as before. There are eleven labels outside $G$, so the two large away blocks still meet, and a gap of both ternaries is impossible. The two repeated-pair arguments use only disjointness of ternary gaps and the double-star test. The two large blocks in the last one cover $Y$ with intersection of size at least seven.
2. For the mixed-word exclusion, the large $A$ block in the exchange with $|B|=2$ has at least nine labels, enough to meet the opposing third block. The two-label $S$ case when one side consists of the other owner's gaps requires at least two gaps in $T$, so $T$ automatically has both. All marked comparisons and all private-pair counts are unchanged. In the adjacent-corner exclusion four gaps still cannot cover $Y$.
3. In the common form with disjoint sides and in the four-admission argument, an anchor forced into the gaps of another ternary is still active everywhere else. All claims using two gaps to cover an entire side of size at least two imply equality, so none apply to the shortened column. The sizes in the marker compressions are upper bounds on states, still at most five. The constant and remaining adjacent cases need only a common active $Y$ label and the double-star test. References to a block covering $Y$ except for two gaps here mean except for its own gaps, at most two.
4. In the diagonal proof a degree-one large block still supplies at least seven jointly active $Y$ labels. When $A$ is all in the gaps of $T$, its opposite large block contains at least nine $B$ labels. Every $A$ label is active in $U$ by disjointness. The remainder uses no gap counts in ternaries. This finishes the transfer.

### Connected ternaries with a common gap

Consider the distribution $ij,TU$, with ternary gaps $\{w,x\}$ in $T$ and $\{w,y\}$ in $U$. Thus $x,y$ are private. The double-star conclusion of [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#connected-ternary-pairs-at-sixteen-labels) holds for $T,U$ as well.

Suppose the incidence forest on active labels is connected. It has five edges, all witnessed after ignoring $w$. Extending the disjoint block hulls to partitions in a display gives exactly five pieces, one per edge. Thus a leaf contains no opposite private gap, by the six joint omissions and the private merger bound. In particular there are at least two repeated incidence edges.

Call a degree-two vertex vacant if it has no opposite gap. On a side with degrees $2,2,1$ at least one degree-two vertex is vacant, since the opposite column has just one gap other than $w$. At such a vertex $V$, the two contacts in its part of the display are adjacent. The edge between them gives a split of all labels other than $w$, with sides given by the two branches of the incidence tree at $V$. Only $V$ crosses this split in its own column, and no block crosses in the opposite column. Both sides have size at least two by the leaves in the two branches.

#### Both completions of a vacant split are allowed

Replace $T,U$ by this binary with singleton $w$. Every six of the resulting seven columns display. If the seven were incompatible, a minimal incompatible restriction $K$ could lose at most the three sole incidence witnesses. Indeed every other label deletion preserves the five incidences and hence the indicated binary split on the remaining labels, keeping the names of shrunk blocks. In particular $x,y,w$ all survive. Of the four remaining ternaries at least two must become binary to supply new singleton states at $x,y$ by singleton cover. No binary can lose a block by essentiality. Thus $E(K)\le2$. The original seven modified columns have at most $33$ states in total, and each discarded label costs at least one state since it was a gap in some retained column. Hence $E(K)+e(K)\le33-14-16=3$, contradicting the [seven-column bound](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#result-for-seven-columns) at thirteen or more labels.

Consequently the seven display. Replace just $T$ by the binary split ignoring $w$. Every seven columns now display, by the preceding conclusion and the original omissions. State minimality gives a display of all eight modified columns. Likewise for $U$. Thus all eight original omissions admit the indicated partial split. If one completion at $w$ were blocked, the other full split would occur in at least seven omissions, impossible. Both completions are allowed.

In particular, every block avoiding $w$ outside $T,U$ is confined to a single side. Indeed such a block crossing between the two sides would be joined by the nonsingleton block on $w$ in crossing at least one completion.

#### Moving the common gap

Call the sides $L,D$. To change a display with $w$ in $L$ to one with $w$ in $D$, the only task is to merge the exterior marker $r$ and $w$ on the marked $L$ side. The resulting marker represents $V$ in the crossing column and the state of $w$ in each other column outside $T,U$ having a contact of that state on $L$. The opposite column of $T,U$ has no crossing. The marked $D$ display expands freely by splitting its old marker into a cherry $w,r'$. In the crossing column $r'$ represents $V$ and $w$ is a gap. Elsewhere the two new leaves are together or at least one is a singleton. The same argument applies in omissions with any of these columns absent.

If $V$ is the only block of its column meeting $L$, this merge is free. Keep $w$ and drop $r$, since the crossing column has no competitor on $L$, while in all other helpers $r$ was together with $w$ or a singleton. This would put $w$ outside $L$ in all eight omissions, impossible. In particular a vacant degree-two vertex cannot be adjacent to a leaf. Such an adjacent leaf has no opposite gap and its arm gives precisely this choice of $L$.

If only one part of the incidence tree has degrees $2,2,1$, its two degree-two vertices each have a leaf neighbor in the opposite part with degrees $3,1,1$, already impossible. If both parts have degrees $2,2,1$, the tree is a path. The two degree-two vertices nearest the ends contain the opposite private gaps, so both middle vertices must be vacant. Number the five contacts along the path and let $L$ be the first two together with the private gap there, $R$ the last two with the other private gap, and $C$ the middle contact. Both $L,R$ have at least four labels and $C$ is nonempty. The two vacant splits isolate $L$ and $R$ respectively. By the two allowed completions of each, all blocks avoiding $w$ outside $T,U$ are confined to one of $L,C,R$.

For the split at $L$, now try merging $r,w$ by keeping $r$ and dropping $w$. This already works for $T,U$. In any other column it also works if the state on $w$ has a contact in $L$ and an exterior contact, since it then contains $r$. If it has no contact in $L$, no new connection on $L$ is needed. Thus the only possible obstruction is a column with its $w$ block confined to $L+w$, and a competing block inside $L$. It needs a third block on $R$ since $|R|\ge4$. It is a ternary and $C$ consists entirely of its gaps. A corresponding obstruction on $R$ would require a different ternary also missing $C$. This is impossible since the other ternaries have disjoint gaps.

Thus at one end the move always works and the same full split occurs in all eight omissions, the last contradiction. This proves the double-star conclusion for the common gap.

### Distinct owners in a complete cell

Suppose $i,j$ have two private gaps each and their remaining gap $z$ in common, active in every nonbinary column. This includes $ij,TU$ as well as the profile with one four-block column. Write their private pairs as $\{a,p\},\{b,r\}$ respectively. Let $Y$ be the other eleven labels. We show that $a,b$ cannot agree in all six nonbinary columns.

Suppose they agree. By [the weak test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa) the passing assignment of $a$ puts it with $b$ in $i$. Fix an omission denying this assignment by the private bound. Use [the projection from $a$ to $b$](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#projection-along-the-path-from-x-to-y). For clarity we detail the changes for a common ternary gap or a fourth block.

#### The only possible deficient connection

Write $P,Q$ for the $i$ blocks, $b\in Q$. Choose the $i$ edge in the omission display, so its $P$ side contains $a$. Reverse $i$ to the passing assignment. The resulting conflict has connected left union $W$ missing an entire nonbinary root block by weak passage. In particular it misses $a,b$. As in the cited projection, the other binary $j$ must be retained, and its edge is strictly before the $i$ edge along this path. Write $C,D$ for its two blocks, with $a\in C$. Its $C$ side is toward $a$, since the $j$ left set is $D$.

Put $S=P\cup D$. The three intervals along the path need connections between $P,C$, between $P,D$, and between $Q,D$, in that order. Every label in $Y$ belongs to $S$, and a label of $Y$ in an interval gives the direct connection there. Each other left set lies in one interval since its root block contains $a,b$. In particular each interval needs two distinct members of $\{p,r\}$ as endpoints if it has no direct connection. These are the only two labels outside $Y$ and $a,b$ active in one of the two binaries. Thus at most one such interval $I$ exists. At least one is needed since the three direct connections alone give a weak conflict.

Choose the comparison orders with every away block in $I$ before all away blocks outside $I$. This is permissible since their projections are different. The argument above still applies to these orders, since the two binary edges are fixed. Every nonbinary column has at most one away block in $I$, which outside $a,b$ contains at most $p,r,z$. Consequently all the left sets in $I$ used by the new conflict have their **weak** right contact in $W$.

In this conflict take a shortest chain connecting $p$ and $r$ in $I$. Together with $P,D$ its left union includes all of $W$ except possibly $z$. If it includes all of $W$ this is a weak conflict, since the remaining connections are direct. Thus the chain is a single block $\{p,r\}$, and $z$ belongs to $W$ outside this smaller union. The chain block requires $z$ as its weak right contact, or the same weak contradiction follows. Its column $R$ therefore has the two exact blocks

$$
\{a,b,z\},\qquad\{p,r\}.
$$

Some selected left set contains $z$ and meets the smaller union by connectivity. Adding that left set would give a weak conflict if its root met $W$. Thus its column $N$ has root exactly $\{a,b\}$. Its selected left set on $z$ lies outside $I$, since it required strengthening. The two labels $p,r$ are active there in the column $N$ and must form its exact away block in $I$. Thus $N$ has blocks

$$
\{a,b\},\qquad\{p,r\},\qquad
     \{z\}\cup Z,\qquad \varnothing\ne Z\subseteq Y
$$

and possibly a fourth block. In particular these two columns are distinct. The proof gives such a pair in **every** omission denying the passing assignment.

#### The exterior intervals

Let $I$ be the first interval. Then $p\in C,r\in P$, $C=\{a,p\}$, and the other two intervals have direct contacts, so both $P,Q$ meet $Y$. In the completion cube of $j$ use the order $b,r,z$ and sides $C,D$ numbered $0,1$. Both words $00s$ are blocked by $i$. Each word $11s$ is blocked by **both** $R,N$, using the pairs $a,b$ and $p,r$, so has no admission.

At least one word is globally allowed by M §7, hence some mixed word, say $01s$ up to naming $b,r$. Its opposite $10(1-s)$ is blocked, since otherwise every nonbinary column groups $z$ with one fixed member of $b,r$ by the opposite-word argument, permitting copying of $z$. Every admission with final coordinate $s$ converts to $01s$ by private moves. Thus the two omissions requiring $b$ on side 1 would both have to admit the blocked opposite word, impossible. The third interval case exchanges the binaries and reverses the path.

#### The middle interval

Now $p\in D,r\in P$. The common active labels occupy exactly two corners, $A=P\cap C$ and $B=Q\cap D$, both nonempty. Thus

$$
i=A+r\mid B+b,\qquad j=A+a\mid B+p.
$$

Every joint omission retaining $R,N$ has one of the two strict orders of the binary edges from $A$ to $B$ in [the diagonal argument](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#the-diagonal-case). Indeed both completions of $A+a+r\mid B+b+p$ at $z$ are blocked by the pairs $a,b$ and $p,r$. If the $i$ edge comes first then $a,b$ must lie between the edges. If the $j$ edge comes first then $p,r$ must lie between them. The former is impossible, since $p,r$ then span both cuts. Hence $R$ requires $z$ between them, but $N$ requires it on the side of its nonempty $Z$ in $Y$.

In the second order the $a,b$ path spans both cuts. The $N$ block on $z$ must stay to one side, and the path between $p,r$ in the middle avoids the $a,b$ path. Thus $p,r$ are a pendant pair. Each of the other nonbinary columns can be retained with $i,j,R,N$, so all six nonbinary columns group $p,r$.

Repeat the argument for that pair, denying the passing assignment of $p$ toward $r$. The principal edges must now be in the opposite order. The new pair of columns $R',N'$ has the same description with the two pairs interchanged, so $R'$ groups $p,r,z$ and $N'$ has $z$ with some $Y$ label. Retain $i,j,R,N,R',N'$ together in one omission. The first pair of columns excludes one order and the second excludes the other, a contradiction.

Thus distinct private binary owners have distinct complete signatures. This argument used only the common binary gap, the two private pairs, activity on these five labels in every other column, and weak passage.

### Finishing the distribution $ij,TU$

Here the binaries have their common gap $z$ and private pairs $P_i,P_j$. The only other shared label $w$ is a gap in two ternaries. In this section letters for ternaries are local to the cited steps of [Part J](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#j-six-ternaries). Thus $T,U$ in a particular step need not be the owners of $w$.

Use the preceding distinct-owner result and the double-star test for **every** ternary pair, including the two with common gap $w$. We transfer the argument of Part J with eleven labels in $Y$. The size changes are as in the short-ternary transfer above. The following details address the uses of disjoint ternary gap sets.

#### Repeated pairs

In [the single repeated pair](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-repeated-private-pair) case the incidence test on $T,U$ still has its last contact. When $U$ has the two exact pairs $P_i$ and $P_j$, its remaining block on $z$ contains all active $Y$ labels. The remaining argument there needs no disjointness.

For [two repeated pairs](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#two-repeated-pairs), two distinguishing coordinates with disjoint gaps are impossible since their large blocks cover $Y$ and intersect. Thus there are at most two distinguishing coordinates. Each has the two pair blocks, possibly extended by $z$, and its large block $D$ stays in one arm. Use the same clique construction of the arms and central display as there, retaining **both** distinguishing coordinates when present as well as the two binaries and any one witness attaching $z$ to an arm.

If $z$ is central, retain it and both pairs in the center as before. Otherwise attach the arm of $z$ at its old position in the center, hence on the two correct binary sides by the retained witness. Any second arm attaches beside a member of the pairs in its own region. There is such a member since the two cuts lie on the respective disjoint pair paths. For the arm of $z$, take its proper taxon restriction with one representative of each pair, say $a,b$. Replace the two representatives by a single exterior marker at the median of $a,b,z$. For any column grouping the pairs, the old path between the representatives already contained the median. A distinguishing column can require an extension to the exterior only from $z$, and the median belongs to both paths from $z$ to the chosen representatives. Thus this marker works even if different coordinates extend different pairs. Restrictions within arms need only the nonbinary columns since the central cuts already handle both binaries. This proves the same gluing contradiction, and all five signatures are distinct.

#### The mixed-word exchange

In [the exchange at $101$](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#no-allowed-completion-splits-the-private-pair), use the names $d,T,H,F,G,D$ there. Suppose first $|B|\ge3$. The nonempty $A$ contacts of $G$ are gaps of $T$, and the nonempty $A$ contacts of the $T$ block on $q$ are gaps of $d$. As soon as one contact of $G$ in $A$ is active in $H$, the original five-edge contradiction follows. Otherwise the former set is just $\{w\}$, common to the gaps of $T,H$. To avoid two further edges from $D$ to the two $B$ anchors of $H$, at least one gap of $d$ lies in $B$. Thus $A$ has only one other label, a gap of $d$ active in $H$. The third $H$ block must be pure by the two mixed cuts, and this would leave it a singleton in $A$.

For $|B|=2$, if $D$ meets $B$ it contains both labels and gives the two extra edges as before. Otherwise $d$ has both in its gaps. At least one is active in $T$, so the pure third block of $T$ is all of $B$. Compare $T$ directly to $H$. Its $p,z$ pair meets the corresponding $H$ block, its $q$ block meets the other anchored $H$ block and the third via a common $A$ label, and its $B$ block meets both anchored blocks. This is a connected path of five edges, impossible. These checks replace the only privacy step of this exchange. The rest of the mixed-word exclusion and the first adjacent-corner argument carry over.

#### Disjoint sides

For [the conversion of $110$ to $001$](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-common-form-with-disjoint-sides), retain the notation $A_1,A_2,d,T,H$ there. In fact $A_1=\varnothing$. Every placement except $110,111$ converts to the allowed $001$ by the private moves and the merger on side 0. Thus at least two omissions must use $110$ or $111$ while excluding $p$ on side 0. Only the omission of $d$ can use $110$. Hence $d$ allows $111$, which proves the assertion by the two crossings that $A_1,A_2$ would otherwise produce.

As proved there, $A_2$ consists of gaps of $T$. If any is active in $H$, use the original five-edge contradiction. Otherwise $A_2=\{w\}$, common to the gaps of $T,H$. The rest of $A$ consists of gaps of $d$, so all are active in $H$. This rest is nonempty since $|A|\ge2$. It must have two labels since it forms the pure third block of $H$. Thus both $d$ gaps are spent, and $D$ meets both $B$ anchors of $H$, giving five edges with a degree-two vertex again.

For [four admissions](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#four-admissions-are-impossible), once $A$ consists of the two gaps of $V$, at least one label of $A$ is active in **both** of the two mixed blockers. Each such common label must still be with $q$ in one blocker and $p$ in the other, since a single remaining $A$ label cannot form a pure third block by itself. This suffices for the incompatible quartets. All the other tests up to and including the case of both binaries constant use only the double-star result, the state bounds, and the existence of common active $Y$ labels when at most two ternaries are specified.

#### Remaining adjacent corners

Use [the isolation of $G$](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-cut-isolating-all-gaps-of-j) through the choice of $W$. There is a shorter conclusion. Every omission retaining $i$ except the omission of the unique $V$ admits $z$ on side 0, as already proved in that argument. The omission of $V$ admits $011$. The column $W$ has blocks

$$
\{r,s\},\quad\{z\}\cup Z,\quad\{p,q\}\cup P
$$

where $Z,P$ are nonempty subsets of $Y$. For $P$, nonemptiness follows already from $Z$ lying in the two gaps of $V$ by the single exterior incidence of $V,W$. In particular, whenever $W$ is retained and $z$ takes value 0, its block crosses and $p,q$ must take value 1. Together with $011$ this gives $q$ on side 1 in every omission retaining $i$ except possibly the omission of $W$. This violates the private bound.

#### Diagonal

In [the two-crossing argument](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#no-ternary-has-two-crossings-of-n-even-before-z-is-placed) when $A$ is entirely in the gaps of $T$, write $A'$ for its active part in $U$. The three $U$ blocks, apart from the placement of $z$, become $A'+p,\ r+q,\ B'+s$. In particular $A'\ne\varnothing$ by nonsingularity since $z$ lies in the second or third block. Thus exactly the same two blocks forbid assigning both $p,q$ to side 1, and the closing argument applies. The subsequent blocker tests use no privacy of ternary gaps. This excludes the distribution $ij,TU$.

### Disjoint binary gap sets. Mixed words

Suppose the binary gaps are $p,q,z$ in $i$ and $u,v,w$ in $j$, with $z$ shared with $T$ and $w$ shared with $U$. The ternaries $T,U$ may coincide. Call the five ternaries other than $T$, and $j$, ordinary helpers for $i$. All ordinary helpers are active at $p,q,z$. The ordinary ternaries have pairwise disjoint gaps and each has a private gap, so the double-star test holds among them.

**No allowed word separates $p,q$.** Apply [the mixed-word argument with seven ternaries](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#no-allowed-word-separates-pq). The basic reductions use only that the ordinary helpers separate $p,z$ somewhere and $q,z$ somewhere, by copying. We give the checks for the ordinary binary and the possible absence of a private gap in $T$.

* In the entirely blocked second layer, use the notation $A,B,d,R,H,f$ there. Neither $d$ nor $R$ can be $j$. If one were, $B$ would consist of its gaps, hence have size two or three with at least one private $j$ gap. The other column is active on that label, so its pure third block must be on $B$. Their two disjoint $A$ contacts would then cover all active $A$ labels of the respective columns, impossible as $|A|\ge10$. Likewise $H=j$ would put $A$ entirely inside its gaps, including a private gap of $j$ active in both $d,R$, contradicting the same disjointness since $B$ is large. When $H=T$ and $|B|=2$, both $B$ labels are gaps of one of $d,R$, so $f=j$ is impossible too. Indeed its two $A$-anchored states leave no $B$ contact, requiring both those labels as gaps of $j$. All the incidence and marker arguments in that layer therefore apply. Distinct ternaries still have disjoint gaps even when $T=U$.
* If $001,111$ are allowed, retain the notation $K,H,F,V$ there. The helper $H$ requires three blocks, since $p$ cannot be in either of its two $B$ anchors. If $K=j$, then $B$ consists of its gaps, yet the $A$ contacts of $K,H$ must be disjoint in the marked display, again impossible by $|A|\ge10$. Thus $K,H$ are ternaries and the same proof gives $A=F+\{a\}$ where $F$ is the gap pair of $H$. Some ordinary helper $V$ separates the two labels of $F$. Otherwise they agree wherever active outside $H$, and one of them is private in $H$, permitting copying of the other. This $V$ must be active at $a$ since the allowed $111$ isolates $A$, and with just the two active $F$ labels its two blocks would both have to cross. Thus the pair consisting of $a$ and one member of $F$ is again a whole block.
* If $V=j$, its remaining block contains $p,q,z$. In the incidence graph with $H$ it meets all three blocks and the pair meets just the $H$ block of $p$, through $a$. In this connected forest the two other $H$ blocks are leaves and cannot contain private $j$ gaps by the partition argument of the split and incidence estimates. But the $H$ block of $p$ is exactly $\{p,a\}$, both active in $j$, and $H$ is active at both private $j$ gaps. This is impossible. Hence $V$ is a ternary and the original five-edge contradiction applies.

The assertion holds symmetrically at $j$.

### Two different ternaries sharing with different binaries

Continue with $iT,jU$, now with $T\ne U$. Let $t$ be the other gap of $T$ and $t'$ the other gap of $U$. Both are private. In particular $t$ is active in every ordinary helper, including $j$. The only common gap of two ordinary helpers is $w$ in $j,U$. All the other ordinary gap sets are disjoint. Every ternary pair satisfies the double-star result, and two distinct active links between $T,j$, or between $U,i$, are impossible by [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#two-active-binary-links).

We give a transfer of the remaining cases of [the seven-ternary proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#seven-ternaries-at-sixteen-labels), where the ordinary helpers were all ternary. Its arms, block names and local helper letters are used in the corresponding cases below. In discussing the transfer $j$ always denotes the ordinary binary and $U$ its co-owner of $w$, even when those letters are used locally for other helpers in the original proof.

#### A co-owner grouping the private pair

Suppose $T$ groups $p,q$ in $L$. First, the [two active links](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#two-active-links-from-i-to-t) from $i$ to $T$ are impossible by the simpler partial split test above. With $t$ in $A$ the split isolating $G$ after ignoring $z$ is forced in all joint omissions. Replace $i,T$ by that binary with gap $z$. A minimal incompatible restriction of the resulting seven columns could discard only the possible sole contacts of $A',B'$ since every other single-label deletion preserves the four links' contacts, keeping block names even at singleton restrictions. Both outside blocks $F,G$ have at least two labels. Thus at least fourteen labels survive, and $p,q,t,z$ all survive. The first three require new gaps, so at most two of the five remaining ternaries stay ternary. The state count gives $E+e\le3$ as above. This is impossible, so the seven display. As before all eight original omissions then admit one completion of this split and both completions are allowed. The side $G$ has only one active $i$ block, and $T$ has no crossing. Moving $z$ off $G$ is free by the earlier marker merge, a contradiction.

In the [separate-link case with $t$ on the side of the third block](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#a-separate-link-with-t-on-the-side-of-the-third-block) the only extra care concerns a retained separator with exact pair $p,z$ and $q$ anchored only on $B$, in the conversion of a $pz$ omission. For a ternary separator the incidence test and the bound of two pure $A$ states are unchanged. A binary such separator has $A$ contained in its three gaps. The same two-state bound applies unless $|A|=3$. Thus the only possible exception to this transfer is

$$
A=G_j=\{u,v,w\},\qquad j=\{p,z\}\mid B+q
$$

up to interchanging the private labels. Here and below $G_j$ denotes the gap set of $j$. The remainder of this case uses only the marker tests, the private moves, the nonsingularity of ordinary $p,q,z$ states and at most five states per ordinary helper.

For [one side contained in $L$](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#when-one-side-is-contained-in-l) we have $|B|\ge5$. In the $110$ to $001$ exchange of Part J call the ordinary helpers $d,R,H$, with $R$ having the exact pair $p,q$ and $H$ having the two separate $B$ anchors. The blocker $d$ of $110$ needs its third block for $B$, so is ternary. Again $A_1=\varnothing$ by the second omission requiring $p$ on side 1. The set $A_2$ is contained in the gaps of $R$ by the original five-edge test for ternary $R$, using a common active $B$ label. For $R=j$ this follows directly from four intersections, since every active $A$ label in $R$ is with $z$.

If some $A_2$ label is active in $H$, then $H$ is ternary and the five-edge test works using the common active $B$ contact again. Otherwise $R,H$ are the two columns $j,U$ in some order and $A_2=\{w\}$. Now $A-\{w\}$ is nonempty and consists of gaps of $d$, active in $H$. Thus $H$ is ternary, and these labels form its pure third block. This spends both $d$ gaps, so its large block meets both $B$ anchors of $H$, impossible again. All the remaining steps in excluding $001$ and $111$ are the two- and three-gap tests with the ordinary helpers having at most five states.

The following checks cover the word counts both in this case and for the other configurations with $T$ grouping $p,q$.

1. For [both $000,110$](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#both-000-and-110-cannot-be-allowed), the blocker of $111$ permitting $011,110$ needs three blocks since $q$ is in neither of the two blocks with sole side-1 contacts $z,p$. A column with just the pair $p,q$ and $z$ anchored only on $B$ causes no competing hull on $B$ if it has no third block. The exceptional $H$ there needs a third block and so is ternary. A second column separating the two labels of $A$ would still block $111$. A binary separator of $p,q$ must put $z$ in its $A+z$ anchor since it has no third state active on $z$. A ternary such separator sees both $A$ labels since its gaps and those of $H$ are disjoint. This proves the same conflict with $H$, including when $H=U$.
2. For [the sole-word exclusions](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-sole-word-argument-in-the-other-configurations) a binary blocker of $111$ allowing $110$ has its $z+A_1$ state and one other state. If this other state reaches $B$ it forbids $z$ on side 1 outright. If it misses $B$ both private labels are in it, giving the same one-word limit in that layer. In the four distinct omissions of $001,011,101,111$ the blocker of $111$ needs three blocks since $z$ is separate from both private labels. If the blocker of $001$ were binary, it would have the pair $q,z$ and $p$ with all its active $B$ labels, missing all of $A$. Hence $|B|\ge10$, incompatible with disjoint $B$ anchors by the same opposing quartets. Both blockers are therefore ternaries, and the two-component argument at the end of the sole-word argument in the seven-ternary proof works even when $B$ is small. These are the only contact bounds required for the sole-word count.
3. In [the neighboring alignments](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-two-neighboring-aligned-placements-are-insufficient) the conclusion that the $q$ block of $e$ contains all active $B$ labels, including $t$, holds also for a binary $e$ with pair $p,z$ since it has only one further block and $t$ is private in $T$. The fixed-$z$ test and the tests for opposite words with no separate link use only five-state upper bounds, the given form of $T$, and activity of $t$ in every ordinary helper. Here the earlier two-link exclusion ensures $L$ cannot meet both sides when the other two blocks are on opposite sides.
4. For [opposite words with a separate link](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#opposite-alignments-with-a-separate-link-in-t) the uniformity and branch arguments use the same activity of $t$. In the short compression for additional $001$, a separator with $q,z$ alone and $p,t$ alone is necessarily ternary, since four labels and three gaps could not cover the table. As $|B|\ge3$ its third block covers its active $B$ labels and the nonempty set $H$ is in its gaps. The uniqueness assertion therefore follows from disjointness among ternary gaps. The other marker tests need only the five-state bound.

This proves the grouped-pair exclusion with just the possible exception displayed above.

#### A co-owner separating the pair

If $T$ separates $p,q$, its anchors cannot be on the same side by [the exposed-pair argument](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-two-anchors-cannot-be-on-the-same-side). All ordinary helpers have $p,q,t,z$ active, so each test on the exposed pairs and the requirements on single identities apply. A binary blocker with two anchors has no third block, preserving the purity requirement. Thus the [opposite-anchor form](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-two-opposite-anchors) is necessary after naming the sides appropriately.

$$
A=L+t,\quad B=M+N,\qquad
      T=L+p\mid M+q\mid N
$$

where $|L|,|M|\ge1$ and $|N|\ge2$.

This also disposes of the possible grouped-pair exception. In that exception the ordinary binary $j$ has a side of size two consisting of $p,z$. Its co-owner $U$ cannot separate $u,v$ since in the opposite-anchor form a side of size two must contain the other $U$ gap $t'$, distinct from $p,z$. Nor can it group $u,v$. The only exceptional form in this direction would require $i$ to have a side of size two, whereas its two sides have sizes three and ten. Thus **both** pivots must have the opposite-anchor form.

#### The ordinary binary in the two orders

Use $D,E$ and the two orders of the seven-ternary proof at $i,T$. Both counts and the common quartets apply since all ordinary helpers have the four labels $p,q,t,z$ active. We check the possible extra forms of the ordinary binary.

* **No block of $j$ is a pair among those four labels.** Indeed its size-two side would have to contain $t'$. Thus whenever subject to the common quartet restrictions, $j$ groups $q,t$, since a separation would need the exact pair $q,z$ or $t,z$. It cannot have form Z since that uses the exact pair $p,z$.
* If $j$ separates $p$ from $q,t$ in those restrictions, the common quartet test gives $p$ with contacts only in $N$, necessarily with some such contact by the pair prohibition. The $q,t$ block has no arm contact, so $j$ has precisely the form $\mathrm R_x$ with $X=\{q,t,z\}$, $Y$ containing $p$ and all active $N$ labels, and no $W$. Both $L,M$ are in $G_j$. Otherwise $j$ is a J column with one block other than its common block.
* If this binary $\mathrm R_x$ and $U$ both have the common restrictions, then $U$ is a **tagged R** with tag $L$ or $M$. To see this, name the opposite-anchor form of $U$ as $L'+u\mid M'+v\mid N'$, with the side containing $t'$ given by $L'+t'$. Then $M'+N'=\{q,t,z\}$ with $|M'|=1, |N'|=2$. The first $U$ block contains $p$ and at least one $N$ label, since $L,M$ use at most three labels and $t'$ is the sole gap of $U$ outside $G_j$. If $N'=\{q,z\}$, the common test requires $p,t$ together, impossible. If $N'=\{t,z\}$, the test requires $p,q$ together or $p$ anchored only on $L$, again impossible. These are the tests at [the common-constraint test for pairs with z](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-last-case-with-at-least-two-omissions-of-each-order). Thus $N'=\{q,t\}$. The $p$ block meets only $N$ among the arms, so $u\in N$. Consequently $L,M$ are the two singletons $v,w$ and $M'+v=\{z,v\}$ gives the claimed tag.
* For any ordinary R **with a $W$ block**, or any Z or any helper separating $q,t$, all the two-gap counts and the disjointness among such helpers are unchanged, since these helpers are ternaries. This includes the restrictions on the number and positions of tagged R columns. A binary J needs just one pure local block. A binary $\mathrm R_x$ uses the paths $q,t,z$ and $p,N$ exactly as in the table, with no further local requirement.

Here are the applications to the individual constructions.

1. When $D,E$ each have at least two members and every ordinary helper groups $q,t$, use [the E assembly and D assembly](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#assembly-in-order-e). The exceptional choice of marker on $N$ involves a Z and a possible R with $W$ in $N$, both ternaries. A binary $\mathrm R_x$ is already covered by the E assembly. It cannot occur when a pair excludes E, since any tag in that pair would exclude D with it. Thus the two special R or Z columns of the D assembly, when present, are ternaries. In case 3 a binary J has no third state, so any restriction on a third pure state is vacuous. In the alternative with a helper separating $q,t$, the exact pair and the tagged R in [the incidence tests](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-last-case-with-at-least-two-omissions-of-each-order) again require ternaries. A J tag on $N$ uses only the marker of its common state, including for binary J.
2. For [at least three E omissions](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#three-or-more-e-omissions), when all helpers group $q,t$ we use the E argument even in the absence of a D test. The binary still cannot have $p,z$ alone. If its separate $p$ block reaches $N$, an $L$ contact of its $q,t$ block would make the two binary blocks link the two pairs $L+p,M+q$ and $L+p,N$ in $T$, impossible by the two-link bound for $T,j$. The proof there for a third block on $N$ again concerns two ternaries. Thus in E the binary can use the indicated extra $M$ contacts without any new marker condition. When the common restrictions hold and some helper separates $q,t$, all exact pairs and tagged R columns are again ternary. This gives the same constructions using a common tag.
3. In the [sole D omission](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#one-d-omission-and-at-least-three-e-omissions) case the five retained helpers cannot include a binary $\mathrm R_x$. They have both orders in common, so such a binary precludes any tag by the D table. Without tags there must also be an $\mathrm R_y$, or all five would keep $z$ with a single fixed label. It must miss $L$ or $M$, which are both in the gaps of the $\mathrm R_x$ binary. Thus it can only be $U$, which would be tagged as proved above. Consequently every R in the five is ternary, giving the same choices of templates and the same bounds on missing contacts. The omitted column itself uses at most three blocks on the poles as required.
4. In [the branch with a $W$ constraint](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-branch-with-a-w-constraint) a possible single label $h$ on the arm but missing in its R column must be active in every retained J. The only new possibility to check is $h=w$, R equal to $U$, and J equal to $j$. The block $X$ of this R is $q,t$ with possibly $z$. It contains neither private gap $u,v$ of $j$, so in the opposite-anchor form of $U$ it is $N'$. The $p$ block of $U$ is on the same $j$ side as $q,t$, since $j$ is J. Hence this block is $M'+v$, and $W=L'+u$. The side $L'+t'$ of $j$ avoids $p,q,t$, so is local to the same arm as $W$ apart from possible $z$. It follows that $t'$ lies on this arm outside $W$. The sole missing label $h$ must therefore be $t'$, active in $j$. This verifies the marking even when the separated label $h$ is used as the marker.
5. The final singleton E proof uses only that each ordinary helper groups $q,t$, already ensured by three D omissions and the ordinary activity of $q,t,z$.

This transfers the exclusion of the two orders, and finishes the case $iT,jU$ with $T\ne U$.

### One common binary gap and a further binary–ternary gap

In this section $i$ has private gaps $p,q$ and common gap $z$, while $j$ has gaps $u,v,z$, with $u$ private and $v$ also a gap in $V$. The six ternaries are active at $p,q,z,u$ and their gap sets are pairwise disjoint. Every ternary pair satisfies the double-star test. Let $Y$ be the eleven labels outside the two binary gap sets, so every member of $Y$ is active in both binaries.

#### A grouped pair on a regular side

Suppose $j$ groups $p,q$ in $L$, its other block $S$ is on the $B$ side of $i$, and $L$ meets the $A$ side. Necessarily $u\in B$. If $L$ meets $B$, then $B$ crosses $j$, so an $A$ containing $u$ and a label of $L$ would force a private merger. Otherwise the two binaries have the same unordered split on $Y$. If $u\in A$, take a joint omission forcing $u$ to the $S$ side of $j$. Along the path from the $A$ to the $B$ group the $j$ edge precedes the $i$ edge. Thus $p,q$ are on the $A$ side of $i$, and the $i$ cut can itself serve for $j$, allowing $u$ on the $L$ side, impossible.

The proof of [the mixed-word exclusion](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#no-allowed-completion-splits-the-private-pair) applies through the first two exchanges with $S$ pure. Indeed $p,q,z$ have distinct ternary signatures by copying. All three helpers in the collapsed-pair exchange are ternaries since $j$ groups $p,q$. For $S$ on side 1 that argument moves $010$ to $001$. For $S$ on side 0 the reverse move uses precisely that $L$ meets the side opposite $S$.

Now use [the disjoint-side argument](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-common-form-with-disjoint-sides) through the exclusion of $001,111$, for the pivot $i$ alone. Every use of the two private $j$ gaps to provide a common active $B$ contact in the conversion at $110$ needs only $u$, which is active in all the helpers. The gluing and compression tests use $j$ only through $L,S$ and the gap at $z$. With $000,110$ the only possible allowed words, apply the exclusions starting at [the two allowed words](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#both-000-and-110-cannot-be-allowed) through the general sole-word argument. Here the co-owner of $z$ has just one pure block $S$ besides $L$. The movement into $L$ still uses $L$ on the mixed cut and the marked $B$ median, and on near $A$ the co-owner requires only its one active block. All ordinary helpers are ternaries with disjoint gaps, so no changes are needed in the blocker or contact counts. This excludes the indicated configuration.

In particular if both binaries vary on $Y$, $j$ must separate $p,q$. Otherwise its other block either crosses $i$, forcing $L$ to be $p,q$ alone and $j$ constant on $Y$, or is on one side with $L$ reaching the other, just excluded. There are then two occupied corners on $Y$ by the private crossing rule. Also $i$ must separate $u,v$. If it grouped them, choose a joint omission forcing the private $i$ gap in the matching $j$ block toward the opposite side of $i$. Then $u,v$ both remain on their original side of the $j$ edge, and that edge serves for $i$, as in [the two-corner order test](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#when-both-binaries-are-nonconstant-on-y).

#### No mixed word in the diagonal case

Write $i=A+r\mid B+s,\ j=A+p\mid B+q$, where $A,B$ partition $Y$ into nonempty sets and $\{r,s\}=\{u,v\}$. Code $i$ words by $p,q,z$. The only possible globally allowed mixed words have $p=0,q=1$ by the four corners with $j$. Name the sides so that $010$ is allowed. Call the corresponding split $N_0$ and write $N_1$ for the change of $z$ alone, word $011$.

The initial mixed-word argument of Part J still forces $001,111$ both allowed. The opposite $101$ is blocked by copying at $z$. In the collapsed-pair exchange if $H=j$, the whole side $A+r$ would have to consist of $j$ gaps, impossible. All other incidence tests in that exchange involve ordinary ternaries with disjoint gaps. Consequently $N_1$ is blocked by private adjacency. For every blocker of $N_1$, changing $z$ alone or $q$ alone removes a crossing. Thus its two crossing states have respectively $z,q$ as their sole side-1 contacts, and $p$ is the sole side-0 contact of one of these states by $111$.

Take a joint omission requiring $q$ on side 0. It admits $001$, since any word with $z=0$ converts to $010$ and any other word with $z=1$ to $111$. Some blocker of $N_1$ remains, or the neighbor move at $q$ gives $N_1$. The $j$ edge precedes the $i$ edge from $A$ toward $B$. It must put $r$ on side 1, since otherwise it exposes $N_1$. Thus changing $r$ alone also removes a crossing. The retained blocker has two exact pairs, each with one of $p,r$ and one of $q,z$. Its pure third block contains $s$ when active. If $s$ is a gap, its third block still contains at least one active label of $B$ unless $B$ is a singleton gap. In particular one of $A,B$ is contained in this blocker's gaps. More strongly the third block must be on side 1 when $s$ is active.

Take next a joint omission requiring $p$ on side 1. It admits $111$ and retains some blocker of $N_1$ by the analogous neighbor move at $p$. The $i$ edge now precedes the $j$ edge, which puts $s$ on side 0 to avoid admitting the preferred placement of $p$. It cannot give $z$ value 1 since moving $s$ alone at $N_1$ does not remove either crossing. Thus this $j$ cut is $N_0$ with $s$ moved to 0. This implies $s=v$, as a private move at $s$ would give $N_0$. Moreover every retained blocker has $s$ as a gap. Otherwise its third block contains $s$ and at least one other side-1 label, and moving $s$ to 0 would make it cross in addition to the block of $q$. Hence the sole retained blocker is $V$.

In the first joint omission above either a blocker other than $V$ survives, forcing $|A|\le2$ since $s=v$ is active there, or $V$ itself has the two exact pairs. Thus the pure third block of $V$ has at least seven labels. Indeed if $|A|\le2$, all the active $B$ labels belong to it, and otherwise it has the two exact pairs as the other blocks.

We can now move $v$ to side 1 of the second $j$ cut. In the marked side $A+r+p+z+v$ merge $v$ with the exterior marker by retaining the marker, and on the opposite side expand the marker to a cherry as in [the common-gap move](#moving-the-common-gap). In $V$ the block of $q$ is the same crossing block before and after, since the $z$ state is now local and the third state is pure. There is no crossing in $j$ itself. All other helpers have $v$ active. As before the move can fail only for a helper with a block of $v$ confined to this marked side. This cannot be $i$ since its $v$ block reaches $B$.

Suppose such a ternary $W$ remains. Its $v$ block crosses $N_0$, so $q$ has a partner in $B$ and no contact on side 0 there. At the allowed $001$ this $q$ block crosses. The $v$ block must therefore be exactly $v,z$, since $A,r,p$ all stay on side 0. Its other blocks are $p,r$ with all active $A$ labels, and $q$ with all active $B$ labels, by allowance of $N_0$. In $V$ the labels $p,r$ belong to different crossing blocks of $N_1$, since $r=u$ is active, $p$ is the sole side-0 contact of one, and the two crossing blocks together must contain both labels when the third is on $B$. If the third is on $A$, we already proved $V$ has the exact pairs. Thus the labels $p,r,q,z$ give four distinct incidence edges of $W,V$. Their large pure block contact gives a fifth, since $W$ misses only two labels of the pure third block of $V$. Both $V$ blocks on $q,z$ have degree two, impossible. This proves the move and contradicts the choice of the second omission. Hence neither mixed word can be allowed.

#### Two crossings before the common gap is placed

Name $r=u,s=v$ from now on and ignore $z$ in the cut

$$
N=(A+p+u)\mid(B+q+v).
$$

Both full completions are blocked. Suppose a ternary $H$ already has two crossings at $N$. Every joint omission retaining $H$ has one of the orders of [the diagonal case](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#the-diagonal-case).

* In order $+$, the $i$ edge comes first, with $p,v$ between the edges. The cuts respectively move $p$ alone and $v$ alone relative to $N$, ignoring $z$.
* In order $-$, the $j$ edge comes first, with $q,u$ between. The two changes are $q$ alone and $u$ alone.

All four changes must be permitted by $H$. If both orders occur this is immediate. If all five omissions use $-$, the omission of $j$ requires $p,q$ both on side 1 by the private bound, giving the change at $p$. The omission of $i$ requires $u$ on side 0. This gives the change at $v$ since leaving $v$ at 1 would retain both crossings. This also excludes $H=V$, since a change at $v$ could not remove a crossing there. The same exclusion holds whenever order $+$ occurs.

If all five use $+$, the omission of $j$ gives the change at $q$. In the omission of $i$, $u$ must be on side 1. We show that $v$ can be put on side 1 too. Otherwise in that omission use $j$ words in the order $u,v,z$. We have $10s$, and at least one of $000,001$ is globally allowed by the five $+$ admissions. With $i$ absent, $u,z$ both admit private moves, so allowance of $001$ or the choice $s=0$ would already give $u$ on side 0. There remains $101$ against the allowed $000$.

Each of the five $+$ omissions admits $000$. Indeed if starting from $001$, move $z$ from the side $B+q$ to the other side at the $j$ cut. The sole crossing in $i$ is $B+v$, and it has no competitor on $B+q$. The same free marker merge as before applies since both placements are allowed on the retained columns. Now use M §§3–4 moving $u,z$ with $v$ fixed on side 0 in the omission of $i$. The six ternaries have a separator by copying at $z$. With just the separator type gluing converts $101$ to $000$. With at least two types the near side-1 display gives at least two side-1 states in each anchor column. A conflict on side 0 therefore costs at most four columns and is excluded by the five $000$ admissions. Median merge and expansion again give $000$, the desired contradiction.

Thus the two crossings of $H$ are two pairs matching $p,u$ to $q,v$, apart from a possible inclusion of $z$. Its third block $D$ contains every active $Y$ label. Hence one $Y$ side lies in the two gaps of $H$.

#### The small side has just one label

Suppose that side has two labels. Here we may exchange the sides for the argument, renaming the private binary labels of $i$ accordingly, and keeping track of which of the two labels of $j$ is private. Call the small side $A$, the large one $B$. Then $D=B$ or $B+z$. In every display retaining $i,j,H$ the split isolating $D$ is exposed. Indeed in either order each binary cut is spanned by one of the two pair blocks, so $D$ lies on the $B$ side of both. The hulls of the two binary blocks on $A$ meet there and avoid $D$, and each pair block meets one of those hulls. Their connected union covers the whole exterior of $D$. This forcing survives any deletion of a label of $A$ or $B$, as both sides remain nonempty and both crossing pairs remain.

The marked exterior displays by deleting a label of $B$ preserving a contact in each of the at most five other crossing columns. The binary contacts in $B$ are repeated. To get the marked $D$ display delete one of the two labels of $A$. Suppose a label $a$ needs protection, so some other ternary $K$ has a crossing block whose only exterior contact is $a$ and at least two blocks active on $D$. If that crossing block meets $B$, it crosses both binary cuts on active labels. Thus both private gaps of $i$ must be in a pure $i$-gap block and the private gap of $j$ in a distinct pure $j$-gap block, by the private merger bound. No block can then accommodate the other $A$ label, which is active in $K$ by privacy. Otherwise $z\in D$ and the crossing block is exactly $a,z$. One remaining block must be pure in $D$, so the other contains both private $i$ labels and the other $A$ label. Both labels of $A$ cannot need protection this way. The two witnesses would give opposing quartets on $z$, the two $A$ labels and a private $i$ gap.

Therefore a deletion on $A$ does give the marked $D$ display. The two binaries are constant where active on $D$, and $H$ has no crossing. The two marked displays glue, impossible. Thus a two-crossing blocker at $N$ requires the smaller $Y$ side to be a singleton.

#### The singleton side and its marked displays

Continue to name the small side $A$, so $A=\{a\}$. Write $i=a+r\mid B+s,\ j=a+p\mid B+q$, with $\{r,s\}=\{u,v\}$ in either order. The other gap of $H$ is $t\in B$. Put $B_*=B-\{t\}$, of size nine. The blocks of $H$ are $D$ containing $B_*$ and two pairs $P,Q$, with $z$ added in any one of the three. The underlying pairs are $pq,rs$ or $ps,qr$.

Every display retaining $i,j,H$ isolates $D$ up to the position of $t$, by the same connected union as above. At least one full split is therefore allowed. Both cannot be allowed, since gluing at $t$ would display the family. Indeed $H$ has no crossing, $t$ is private there, and every other block avoiding $t$ would be local. Let $S$ be the unique allowed side $D$ or $D+t$, and $E$ its exterior.

The marked $E$ display follows by deleting one label of $B_*$. Preserve a contact on $S$ of each crossing block in the five other ternaries. Both binaries have repeated contacts on $B_*$. Also preserve a blockage of the alternative position of $t$, protecting at most two more labels by a witnessing quartet. This costs at most seven labels. The same forcing then gives the required cut in this deletion and hence the marked display.

It remains to get the marked $S$ display. Only the other five ternaries can impose a constraint there. A crossing column $K$ needs the exterior marker only when another block also reaches $S$, and only such columns are considered in the following argument.

**When $z$ is exterior.** Each deletion of one of $q,s,z$ still gives the cut up to $t$. Indeed $D=B_*$ is on the $B$ side of both binary cuts independently of the crossing pairs. The two hulls through $a$ still connect $a,p,r$ and avoid $D$. Each remaining pair block meets that union, and avoids $D$ in $H$. We only need the columns constraining the marked $S$ display, so we may discard those having just one active block there.

Call a candidate label protected if it is the sole exterior contact of a needed crossing. If that crossing reaches $B_*$, both pair blocks of $H$ are unsplit on the active contacts with $K$ whenever $D$ has degree at least two. Indeed both pair blocks have positive degree, and an additional edge would give a connected incidence graph with a degree-two vertex. Here $D$ has degree at least two since a second $S$ block cannot be just $t$. Hence $z$ cannot be protected this way, and neither $q$ nor $s$ can unless its mate is the missing $v$ in $K=V$. For $q$ this would require $r=v$, and the remaining exterior block contains $a,s$, crossing $i$ and forcing $q$. For $s$ it would again require $r=v$, and the remaining exterior block contains $p,q$, crossing $j$ and forcing the private $s$. Both are impossible. Thus protection can arise only from an exact pair of $t$ with the candidate, when $t\in S$.

For $t\in S$ three protected labels would give three witnesses, at least two of them having $v$ active. In each the other exterior labels lie in a single block, since no second crossing is allowed and there must be a pure $S$ block. Thus the two witnesses give opposing quartets on $t$, their two protected labels and $a$.

Delete an unprotected candidate. If necessary move $t$ at the restricted cut by gluing at $t$. The target cut is allowed and the starting one is displayed. Every block avoiding $t$ is local unless its column has a gap there. The original owner $H$ has no crossing. If $t$ has become a gap in a further retained column $K$, this requires a pair of $t$ with the deleted candidate. For $t\in S$ a separate crossing in $K$ would then have blocked the original target cut. For $t\notin S$, in a column with at least two active blocks on $S=D$ the same unsplit-pair argument as above excludes this pair altogether. The reduced pair cases in $V$ would again have the remaining exterior labels all together, since both other blocks reach $D$ and at most one crosses. Thus the gluing works on the needed columns, giving the marked $S$ display.

**When $z\in D$.** For a needed crossing write $X\subseteq E$ for its exterior contact. Call it full if it contains every $K$-active exterior label. Otherwise the remaining active exterior labels form one block $Y'$ of size at least two, and the third block is pure in $S$. If $D$ has degree at least two in the active incidence graph with $K$, each of the pairs $P,Q$ is unsplit in $K$ on its active members, as above.

We first classify the proper contacts. For $S=D+t$ every such crossing has contact on $S$ exactly $t$ or exactly $z$. For $S=D$ every such crossing either has $X=\{t\}$ or has contact on $S$ exactly $z$.

To verify this consider a proper crossing reaching some label of $B$, including $t$ if present in that block. Exclude the case in which its only contact on $S$ is $t$. Now $D$ has degree at least two, so both pairs are unsplit. Suppose first $t\in Y'$, only possible for $S=D$. Then $X$ contains neither pair. Indeed if $a$ is in the crossing, that crossing spans both binaries, so $Y'$ with its active $t$ cannot contain any private binary gap. Each pair includes such a gap, even after excluding $v$, so this leaves $Y'$ too small. If $a\in Y'$, the same reasoning with the roles exchanged leaves $X$ empty.

We can therefore ignore any $t$ on the exterior when checking the split of $a,P,Q$. If $a$ belongs to the crossing, it spans both binary cuts. The other block $Y'$ must contain a private binary gap and be confined to the corresponding binary gaps. But $pq$ crosses $j$, $rs$ crosses $i$, and a reduced pair has only one member. So no such $Y'$ exists.

Suppose $a\in Y'$. If neither pair lies in $X$ we have precisely the exception $X=\{t\}$. Both pairs there would leave $Y'$ a singleton. For a single pair in $X$ the four possibilities give contradictions as follows, always using only its active members.

* For $pq$, the crossing spans $j$, forcing the private $u$ in $Y'$ with $a$.
* For $rs$, the block $Y'$ spans $j$ via $p,q$, forcing $u$ in the crossing with its $B$ contact.
* For $ps$, both blocks span $j$ via $p,B$ and $a,q$.
* For $qr$, if $r$ is active the crossing spans $i$, forcing $p$ in $Y'$. Otherwise $s$ is active and $Y'$ spans $i$, forcing $q$ in the crossing.

This proves the classification. In particular a proper crossing on $z$ alone has some exterior contact other than $v$, since $D$ has degree two there and $v$ if active belongs to an unsplit pair.

For $S=D+t$ the two kinds of proper crossings cannot coexist. The two columns would have three distinct incidences through $t,z$ and a jointly active $B_*$ label, using their crossing and pure $S$ blocks. There are at least two more through the exterior, since at least one column has the entire exterior active and the other has two active exterior blocks. These exterior edges are new since at most one crossing can meet the other crossing, and that contact has not yet been counted. Five incidences are impossible. Indeed the three original incidences already form a path with two degree-two vertices, the two pure $S$ blocks, and neither of those can gain further edges.

For $S=D$, suppose a proper contact $X=\{t\}$ reaches $B_*$. Then every needed crossing contains $t$. Otherwise a proper crossing in another column has its $S$ contact just $z$ and an exterior contact excluding $t$. The exterior contributes three edges through $t$, that other contact, and a remaining exterior label. All three are jointly active. Indeed the latter two groups each contain a member other than $v$, since the pairs are unsplit and the remaining exterior block containing $t$ is nonsingleton. The first column's pure exterior block has degree two. The contacts at $z$ and at a common $B_*$ label give two further edges. This is impossible by the same incidence test. Hence in this case we may just use the actual label $t$ for the exterior marker in a proper taxon restriction.

In every other case all proper crossings have the same one-label contact $d$ on $S$, either $t$ or $z$. If there are no proper crossings use $a$ as the marker. For $d=z$, display $S$ with $E-\{v\}$ by taxon minimality. Attach the exterior marker at the nearest point from $z$ to the hull of these retained exterior labels, then drop the latter. Every full crossing contains that point in its hull, as does each proper crossing by its retained contact. For $d=t$, display $S$ with $p,q,u,v$ by dropping $a$. Attach the marker at the nearest point from $t$ to the hull of $p,q,u$. Every full crossing uses that hull. A proper crossing with $t$ must reach one of $p,q,u,v$, since $t,a$ alone would span both binaries and leave $p,q$ crossing $j$ in $Y'$. If this contact is only $v$ among the four, extend from $v$ to its mate in $H$. This path avoids the whole $D$ hull, hence the competing pure $S$ block which in this case is contained in $D$. Thus the path from $t$ to the selected point is safe also in this case. The block $Y'$ disappears in the marking.

These constructions give the required marked $S$ display in all cases. The marked displays glue, excluding the last two-crossing blocker of $N$.

#### When opposite orders would be possible

Restore $r=u,s=v$ with $u$ private and $v$ shared with $V$. A blocker of $N_0$ has a crossing block $C$ of $N$, a block $Z$ comprising $z$ and one or more side-1 contacts, and a pure third block $D$. A blocker of $N_1$ has the reversed description. They are distinct columns by the preceding result.

Here is one local obstruction used below. There cannot be a pair of ternaries of the following form, where a prime indicates some subset and $D_T,D_V$ are each confined to one side of $Y$.

$$
\begin{array}{c|ccc} T & pqu+Y' & vz & D_T\\ V & qh+B' & kz & D_V \end{array} \qquad \{h,k\}=\{p,u\}.
$$

In the second row the gap $v$ is understood. The contact beyond $pqu$ in $T$ is allowed in $A$ only, unless $B'=\varnothing$. We use this obstruction when order $+$ with $z$ between the cuts is possible in at least one omission retaining both.

First, $Y'$ is confined to the single $Y$ gap of $V$. Indeed the $pqu$ block has contacts with both first blocks of $V$, and the $vz$ block has one with $kz$. The third $T$ block has positive degree, since it has at least two $Y$ labels. A contact of the first $T$ block with $D_V$ would give five edges and a degree-two vertex $kz$. It follows that $D_T$ has at least eight labels. Also $D_V$ has positive degree against every ternary besides $T,V$. If it misses $D_T$ it consists of both gaps of $T$. Otherwise $D_T$ has degree one, so $D_V$ contains at least seven of its labels.

**If $h=u$.** Some ternary $K$ separates $q,u$. Otherwise apply [the deficient connection argument](#the-only-possible-deficient-connection) with $a=q,b=u$, stopping immediately after finding $R$. The private companion and projection arguments apply verbatim with the remaining binary gaps $p,v,z$. The fact that $v$ is missing in $V$ is harmless. The root block still contains $q,u$ and at most one away block can lie in the deficient interval even if $v$ is missing. The required $R$ has $quz$ and $pv$ as exact blocks, already two crossings of $N$.

The separating $K$ must keep $v,z$ together by incidence with $T$, and $p,z$ together by incidence with $V$. In both tests one block has degree two and the large or private third block has positive degree, so the other cannot split by the double-star test. The resulting $pvz$ block cannot contain $q$, since this would span $j$ and force $u$ in another block. It cannot contain $u$, since this would span $i$ and force $q$. An $A$ contact or a $B$ contact is impossible by the same tests. Thus the block is exactly $pvz$. The $u$ block has no $B$ contact by the $i$ crossing rule, and the $q$ block has no $A$ contact by the $j$ rule. Consequently

$$
K=pvz\mid A''+u\mid B''+q
$$

with both indicated $Y$ sets nonempty.

In the five joint omissions retaining $K$, the $i$ cut always has $q$ on side 1. Both values 0 would cross two $K$ blocks and $p=1,q=0$ crosses both $j$ blocks. The three joint omissions also retaining $T,V$ therefore use $+$. In them $z$ is on side 1 of the $i$ edge since $p,v$ lie between the edges and $T$ has the pair $v,z$ off the block $pqu$ spanning both. Thus $111$ is allowed in $i$. In the omission of $j$ we require $q$ on side 0 by the private bound. The $q$ block in $K$ crosses, hence $p,v,z$ are all on side 1. The private move from $101$ to $111$ contradicts this requirement.

**If $h=p$.** Every other ternary keeps $p,q$ together. A separator would have to group $u,v,z$ by the two degree tests, thus spanning $i$ and forcing at least one of $p,q$. Also every ternary except $V$ keeps $u$ with $p,q$. Indeed the block of $p,q$ crosses $j$. A different block on $u$ has to be confined to $j$ gaps. If it contains $v$ this already gives two crossings of $N$. If it is $u,z$, comparison with $T$ gives four edges through $p,u,z,v$. In detail $v$ cannot join $p,q$ by acyclicity, so the $pqu$ and $vz$ blocks each have degree two. The positive degree of $D_T$ is impossible.

For any other ternary call a contact of $z$ or $v$ with $Y$ outside the $pqu$ block an anchor. With $i,j,T,V$ retained, the $j$ cut puts $u,v,z$ on the same side, by the pairs $vz,uz$ off the crossing blocks of $T,V$. It must respect every retained anchor, since the $pqu$ block crosses it. In order $+$ the three labels are on side 0 of $j$, and $v,z$ are between the cuts. The $pqu$ block spans both cuts, so no anchor is possible then. Thus any anchor requires order $-$ and is on $B$, since a joint omission retaining it with $T,V$ exists. There can only be one column $K$ with anchors, by the stipulated $+$ omission.

An anchor gives $u$ value 1 in the four omissions retaining $j,T,V,K$. It gives the same admission when $V$ is omitted. Indeed $v$ has value 1 at the $j$ cut, and all ternaries have $p,q,u$ together. Move $u$ onto a subdivision of this cut, with the new $j$ cut putting $u$ on side 1 and the $i$ cut putting it on side 0. Since $B,v$ are together opposite $A$, this works for $i$. Each ternary already uses the old cut for $p,q$.

If $z$ is anchored or a second ternary has the pair $v,z$ off the common block, omitting $T$ still permits $u$ on side 1 by $V$. Otherwise only $v$ is anchored, $K$ has $z$ with $pqu$, and all ternaries other than $T,V,K$ keep the five labels together. In the omission of $T$ use the same move, this time putting $u,z$ as a cherry at the $j$ edge. This respects their pair in $V$. Either way there are six admissions, impossible.

With no anchors, take a central display in the stipulated order $+$, retaining just the five binary gaps and the two cut positions. Every ternary other than $T,V$ displays there since it groups all five or has $pqu$ against $vz$ as in $T$. Graft $A$ beside $u$ and $B$ beside $q$, using taxon restrictions with these respective labels as markers. The two cut positions are correct, and all blocks extending from either side use the designated marker. Indeed outside $V$ the $pqu$ block spans $j$, and in $V$ only $B$ can have an extension, through $q$. This contradiction establishes the local obstruction.

#### Determining and reversing the order

Use the following extreme-position tests.

* For a blocker of $N_0$, order $+$ with $z$ on side 0 of both edges requires that changing $p$ alone or $v$ alone from $N_0$ removes a crossing. Thus $p$ is the sole side-0 contact in $C$, and $v$ the sole side-1 contact in $C$ or $Z$. The latter alternative gives $p,q$ in $C$ crossing $j$ and $u$ with active $A$ labels in the third block, a private forcing. Thus $C=pv$ and $D=u+A'$ with a nonempty anchor. Order $-$ is impossible, since its $j$ cut crosses both.
* For the same blocker with $z$ extreme 0 in order $-$, the changes are $u,q$. Here $D=p+A'$ with a nonempty anchor. If $Z=qz$, the block $C$ on $u$ reaches the opposite side of $i$ even if $v$ is missing, forcing $p$. Hence $C=uq$, ruling out $+$ by its $i$ cut.
* For a blocker of $N_1$ with $z$ extreme 1 in order $+$, the changes are $v,p$. Here $v$ must be active, $D=q+B'$ with a nonempty anchor, and $Z=pz$ would give $u,v$ in $C$ forcing $q$. Hence $C=vp$, ruling out $-$ by its $i$ cut.

We will not need the unrestricted fourth test. Suppose a blocker $U$ of $N_1$ occurs with $z$ extreme 1 in order $-$ and in the middle in order $+$. Its two crossings of $N_1$ are each removed by one of the changes at $p,u$, so those labels give their sole side-0 contacts. The sole side-1 contact in $C$ is $q$, since changing $q$ alone is possible. If active, $v$ would have to be in $D$ with another side-1 label. At the $j$ edge in order $+$ this would cross besides $C$. Thus $U=V$ and it has the two exact pairs $qh,kz$ of the local obstruction.

In fact this combination cannot occur when the $+$ display also retains any blocker $T$ of $N_0$. The $T$ crossing $C$ contains $p$. Otherwise $p$ is in the pure third block which would cross in addition to $C$ on changing $p$ from $N_1$. Also $v$ alone is the side-1 contact of $C$ or $Z$. If of $C$, then $q$ and $u$ cannot be together in $D$ by purity. If $u$ is in $C$, then $q$ must be in $Z$ or $D$. The latter case is impossible because $C$ contains $u,v$, forcing $q$ in a pure $i$-gap block. In $Z$, $q$ together with $z$ would give the four intersections with the two $V$ pairs since $C$ contains $p,u$. If $u$ is in $D$, then $Z$ contains $q,z$. The four contacts on $p,u,q,z$ are distinct, with both pair blocks of $V$ of degree two, and the large third block gives a forbidden fifth. Consequently $Z=vz$. Now $C$ contains both $q,u$. Indeed if $q$ is in $D$, then $C$ contains $u$ and a $B$ label, forcing $q$. If $u$ is in $D$, the $p,q$ contact in $C$ forces $u$. This is the excluded local obstruction.

Fix a blocker $T$ of $N_0$ and $U$ of $N_1$. The four joint omissions retaining both all use the same order. Otherwise the preceding tests show that both orders occur with $z$ in the middle. Hence in $T$ the two side-1 contacts in $C,Z$ are the singletons $q,v$ in some order, by the cuts changing either one from $N_0$. Also $p,u$ are both in $C$ since either can be changed from $N_1$. Symmetrically $U$ has the singleton side-0 contacts $p,u$ and its crossing block contains $q$ and also $v$ if active. The four intersections on the two pairs of blocks $C,Z$ now give a cycle unless $U=V$ and $T$ has $Z=vz$. In that exception the $C$ block of $T$ can additionally reach only $A$ in $Y$, and that of $V$ only $B$. The local obstruction again applies.

The order is common to all choices of the two blockers by retaining any two choices together. If it is $+$, take a joint omission requiring $q$ on side 0. It uses $-$ and must lose all blockers of one completion $N_d$. Neither edge can put $z$ on side $d$, since changing $q$ or $u$ alone to the locally allowed cut would give that completion by privacy. Thus $z$ is extreme at the other value. For $1-d=0$ the retained blocker cannot occur with $+$. For $1-d=1$ it must occur with $+$ in the middle alongside an $N_0$ blocker, just excluded.

If the common order is $-$, take a joint omission requiring $p$ on side 1. It uses $+$, losing all blockers of some $N_d$. Its $i$ edge cannot put $z$ on side $d$ by privacy of $p$, and neither extreme is possible by the three extreme tests and the presence of a blocker at $1-d$. Hence $d=0$ and $z$ is between the edges. At the $j$ edge we can try moving $v$ alone to give $N_0$. Merge the marker and $v$ on the side $A+p+u+z+v$ by keeping the old marker, then expand the other side by a cherry as in the earlier mixed-word move. The gap at $v$ in $V$ is respected, and failure requires another retained ternary $W$ with the $v$ block confined to this side.

In $W$ the $v$ block crosses the locally allowed $N_0$, so $q$ is grouped with a $B$ label and has no side-0 contact there. Retain $W$ and the two blockers in a usual $-$ omission. The $i$ cut crosses the $q$ block, so the $v$ block must be exactly $vz$, with $z$ on side 1. This puts $z$ at extreme 1 in order $-$. The retained blocker of $N_1$ also occurs with $+$ in the middle, so it is $V$ with the exact pairs $qh,kz$. But $W$ has its other blocks on $p,u$ with the active $A$ labels and $q$ with the active $B$ labels, by $N_0$. The contacts on $p,u,q,z$ again give degree two for each pair of $V$, and the large third block supplies a forbidden fifth edge. Thus the move succeeds, a contradiction.

This excludes the diagonal, and therefore excludes both binaries varying on $Y$ in the distribution $ij,jV$.

#### If $i$ is constant on $Y$

Here $i=uv\mid Y$, with $uv$ the side 0 as usual. Write $G=\{u,v,z\}$. Some ternary other than $V$ separates $u,v$ by copying $v$ from $u$. Thus $111$ is blocked, as it isolates this pair.

If a mixed word were allowed, the exchange at the start of [Part J](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#no-allowed-completion-splits-the-private-pair) again gives both aligned choices of $p,q$ in the other $z$ layer. Indeed the opposite mixed word is blocked by copying $z$ from the private gap paired with it. In the exchange the possibility $H=j$ requires the whole $A$ side to be $uv$. The two disjoint nonempty $A$ contacts in that proof would both contain $u$, active in every ternary, since $B=Y$ is large. The remainder involves only ternaries with disjoint gaps. Consequently a mixed word requires $z=1$ and both $000,110$ allowed. In particular no mixed word is allowed if $j$ separates $p,q$, since it then blocks $00s$ for both $s$. Nor is one allowed if $110$ is blocked.

**The case of allowed $110$.** It isolates $G$, so $V$ groups $u,z$, and every other ternary splitting $G$ has a pair of its labels as a whole block and the remaining label reaching outside $G$. There are at least two different pair types. Only $uv$ would allow copying $v$ beside $u$. Only $uz$ would allow copying $z$ beside $u$. If only $vz$ occurs, mark the exterior by the actual label $u$ since every crossing of $G$ uses it. Mark $G$ by a tree pairing $v,z$ against $u$ with the marker. This satisfies all ternaries splitting $G$, and the remaining columns have at most one active block on that side. The resulting gluing is impossible.

Two ternaries with different pair types have just one incidence outside $G$ on jointly active labels. The three incidences on $G$ form a three-edge path whose two pair blocks have degree two and cannot gain any further edges. A fourth edge between the two single blocks closes a cycle. Two further edges are impossible by the double-star test. In particular every ternary splitting $G$ groups $p,q$.

An omission denying $z$ side 0 must exist by state minimality. It cannot use $111$, since the private neighbor gluing at $z$ works with $j$ having no crossing on $uv\mid Y+p+q$. No ternary separating $u,v$ can remain. In such a column the pair with $z$ crosses the cut, so the other member of $u,v$ would have to stay with $p,q$ on side 0, and only with them. Its third block then covers all its active $Y$ labels. This gives two exterior incidences with any column using a different pair type, impossible. Thus the omission is unique, dropping the only separator $T$ of $u,v$.

If $j$ separates $p,q$, both $00s$ require its omission, and $110$ is the only allowed word. The two omissions requiring $p$ on side 0 must be the omission of $j$ and one admitting $011$, since $010$ converts to $110$. Likewise the two requiring $q$ on side 0 need an omission admitting $101$. These two mixed admissions have to occur in distinct omissions denying $z$ side 0 since either one violates the other's requirement, a contradiction.

So $j$ groups $p,q$. Some ternary $U$ separates them by copying, and cannot be $T$. In the omission of $T$ just found, $001$ is impossible by the opposite-word argument with $110$ in $U$. Name the admission $011$. Column $U$ groups all of $G$ where active, so that block crosses. It must contain $p$ as there is no partner for $p$ on side 0 otherwise. It cannot meet $Y$, since it would cross $i$ forcing $q$ in another block with a $Y$ contact. Thus $U$ has $G+p$ with $v$ removed if $U=V$, then $q+Q$ and $D$ with $Q,D\subseteq Y$.

Some retained ternary $W$ must separate $z$ from $p$, or we could restore $z$ beside $p$ giving it side 0. By the same crossing test this requires the pair $uv$, a block $z+Z$ with $\varnothing\ne Z\subseteq Y$, and a block containing $p,q$. Comparing $W$ with $T$ shows $Z$ consists of gaps of $T$, since there is just one exterior incidence and that uses $p,q$. But in the $U,W$ incidence graph the first block of $U$ meets all three of $W$, even if $v$ is missing, and the second meets the last by $q$. The second cannot meet $z+Z$ by acyclicity and the third cannot by the double-star test. Thus $Z$ consists of gaps of $U$ too, a contradiction.

**The case of blocked $110$.** Only $000,001$ can be allowed, and $j$ groups $p,q$ by existence of an allowed word. We first show no ternary $T$ can contain a matching of $u,v$ with $p,q$ in different blocks. Each matched block is confined to those four labels and possibly $z$, since a $Y$ contact in either forces a private $i$ gap in the other.

An admission with $z=0$ other than $110$ converts to an allowed $000$ or $001$ whenever the relevant target is allowed. For $000$ use private moves. For $001$ use that the block of $p,q$ in $j$ meets side 0 and the other block misses it. We can add $z$ to the former on this side. It already spans the cut if it meets side 1 and otherwise has no competitor on side 0. Thus the necessary neighbor or mixed exchange is available exactly as in [Part J](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#the-word-110-must-be-allowed).

If $z$ lies in one matched block, the private $i$ gap of the other has to stay on side 0 when $z=1$ and $T$ remains. The word $110$ is blocked in $T$ too. Hence that private gap has six admissions of side 0, impossible.

Otherwise $z$ lies with all active $Y$ labels of $T$. If $001$ is allowed every admission in the $z=1$ layer except $111$ converts to $001$. Together with the $z=0$ conversions this gives six admissions, since $T$ blocks both $11s$. So only $000$ is allowed. To require $p$ on side 1 twice we must have the omission of $T$ and an omission admitting $101$ alone, since $T$ blocks both $11s$. Likewise we need a different omission admitting $011$ alone. The omission of $T$ admits $111$. In the remaining four omissions $000$ is available. Thus every other ternary groups $u,v$ wherever active, and both $000,111$ are allowed on these ternaries.

Apply the single-label description of M §11 to the triple $p,q,z$ in these ternaries. In a split triple there is a single label separate from the other two. Singles reaching $Y$ all have one identity, by the four $000$ admissions, and singles reaching $uv$ likewise by $111$. A blocker of $011$ permitting $101$ must have single $q$ reaching $uv$ or single $p$ reaching $Y$ with the pair reaching $uv$. This follows by counting crossings at the two mixed cuts. Similarly the other blocker interchanges $p,q$. A grouped triple would block both. The two blockers therefore have the same single $x$, one reaching $Y$ and the other $uv$. Write $y$ for the other private gap. In the former blocker $F$ the pair $yz$ reaches $uv$. In the latter $L$ this pair cannot reach $Y$. Indeed retain both in a $000$ display with exterior marker $m$. Column $F$ requires $x,m$ against $u,z$, whereas $L$ would require $x,u$ against $z,m$.

Now $L$ has its exact pair $yz$, the active part of $uv$ with $x$, and all active $Y$ in the third block. If $L\ne V$, this splits one matched block of $T$ and also the third block of $T$ on $z$ and $Y$, impossible by the double-star test. In $F$ the active part of $uv$ with $yz$ is one block, and $x$ is separate. If $F\ne V$ the same two splittings occur. This would require $F=L=V$, a contradiction.

**Finishing when $110$ is blocked.** With a matching excluded, every separator of $u,v$ has an exact pair of one of them with $z$. Indeed if one of their blocks reaches $Y$, a private $i$ gap in the other would be forced. If neither reaches $Y$, the two blocks cannot both contain such gaps. This leaves the stated pair.

The proof of [necessity of $110$](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#the-word-110-must-be-allowed) now gives an omission $d$ admitting only $110$ and dropping the unique ternary separating $p,q$. For detail, if $001$ is allowed, an omission denying $z$ side 1 must have only $110$ by the conversions above. The opposite-word test groups $p,q$ throughout the remaining ternaries. Otherwise only $000$ is allowed. A separator of $u,v$ with its pair on $z$ rules out any placement in the layer $z=1$ giving a specified private gap value 1. Its other block on $u,v$ either reaches $Y$ or contains such a gap. Thus a different omission requiring this private gap on side 1 has only $110$. With the separator retained at most one word of the layer $z=1$ can occur, as in the cited proof. This leaves at least four admissions of $000$. Apply M §§3–4 to $p,q$ at fixed $z=0$ in the omission of $d$. There are at most two states on $G$ in any ternary, also in $V$ since $v$ is a gap there. The binary $j$ has no contact on $G$ except its gaps. A target conflict costs at most three columns. Two anchor types therefore permit compression and expansion, and a separator type alone permits gluing, both giving $000$. Thus only $d$ can separate $p,q$. Some ternary does by copying.

As in the cited proof, deleting either one of $p,q$ then restoring it beside the other in the omission of $d$ forces the restricted placement at $110$. Thus each crossing in $d$ has a different private label as its sole exterior contact. Column $d$ cannot separate $u,v$ by the exact pair form above. Up to names its two blocks are $p,u,v$ and $q,z$, omitting $v$ if $d=V$. For $d\ne V$ these give four intersections with any separator of $u,v$, since that separator groups $p,q$. For $d=V$ every such separator must have the pair $vz$, since $uz$ gives the same cycle.

In this last case every other ternary groups $p,q$ and respects $110$. In any separator $T$ of $u,v$, the block $vz$ leaves $u$ with $p,q$. Otherwise $T$ would split both $pu$ and $qz$ of $V$, impossible with a further contact on $Y$. Since $T$ splits $qz$, all the $V$-active $Y$ labels shared with $T$ have a single value there. This is the third block of $T$, for that block has at least two labels and $V$ misses only one on $Y$. Thus $T$ has at least eight labels there. No other pair type in $G$ is possible, as this gives two jointly active exterior incidences, one on $p,q$ and one on $Y$. Finally any column grouping $G$ must group it with $p,q$, or it gives four intersections with $pu,qz$ in $V$.

Display $Y$ marked by $p$ using the proper taxon restriction. Every extension from $Y$ uses $p$ since any $vz$ pair is exact. On the other side use cherries $p,u$ and $v,z$, with $q$ and the marker between them, attached at separate points in either order. This respects the pairs in $V$ and every other column, including $j$ which groups $p,q$. Gluing gives a display, the final contradiction when $i$ is constant on $Y$.

#### If $j$ is constant on $Y$

It remains to treat $j=pq\mid Y$ with $i$ varying on $Y$. Write $A,B$ for the two blocks of $i$, each meeting $Y$. In this section the six ternaries are the ordinary columns, and $j$ plays the role of $T$ in [the seven-ternary proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#seven-ternaries-at-sixteen-labels). The only change to that role is that it has the exact pair $p,q$, a separate link **equal to $Y$**, and singleton gaps $u,v,z$. Thus there is no other block competing with the link, and both far markings of this binary are vacuous in the three-gap test. In a near marking the exterior marker lies with the $Y$ labels against $p,q$. Use $g_A,g_B$ for the counts of $u,v$ in $A,B$ respectively.

Every joint omission groups $p,q$ in the $i$ cut, since the $Y$ link crosses it. The ordinary signatures of $p,q,z$ are distinct by copying. Use the coordinate order $p,q,z$. The following paragraphs give details of the transfer of the grouped-pair proof from the seven-ternary proof, first in either orientation.

* A single allowed word is impossible by [the sole-word arguments](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-sole-word-cannot-be-110) through the subsection treating the other configurations. Here only the omission of $j$ can admit a mixed word. In particular the bounds and marker tests with $p,q$ moving and $z$ fixed keep $j$ simply as one link column of arity five. A test moving $z$ with just one private gap would require $j$ absent in the mixed admission, and in that omission all three labels are private. The four distinct exceptions using the layer $z=1$ are impossible already since both mixed admissions would require omission of $j$. No stated size condition on the two sides or third block of $T$ is needed.
* The allowed set cannot be precisely $110,111$ or its reversal. Apply [the neighboring-word proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-two-neighboring-aligned-placements-are-insufficient). Here $j$ is always the link of that proof. The two exceptions both retain $j$, whose link contains the exterior marker and has no extra block besides $p,q$. Every anchor uses at least two states on the source side when there are two anchor types. Thus the four-column conflict bound applies unchanged. In the last case with an exact $pz$ and no ordinary $U$, use directly the final pendant expansion there, since the far $A$ requirement from $j$ is vacuous.

**Fixed $z$.** Suppose precisely $000,110$ are allowed. The proof in [the seven-ternary proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#a-fixed-value-of-z-cannot-give-the-only-allowed-alignments) with the separate link applies under the following count adjustment. In the $p,q$ test the anchor $Y$ of $j$ uses $2+g_A$ states on $A+z$ and $1+g_B$ on $B$. Thus the two compressed conflict witnesses together cost at most six. A possible exceptional $001$ still omits the unique separator, belonging to both witnesses. An omission outside them would have to admit $111$. If any retained pure clique joins $z$ to an $A$ label, that display detects the $B$ conflict exactly as there. The median of $p,q,r$, with $r$ marking $A$, also lies at the median of $p,q,z$, and the $j$ link is on its $r$ branch.

Otherwise $z$ is isolated on $A+z$ in the retained pure cliques. For a conflict elsewhere on that side the compression uses $j$ and its $1+g_A$ non-$z$ classes. A conflict at $z$ itself needs only two anchors. These bounds give a union with the $B$ witness of size at most five except possibly for a conflict at $z$ when $g_A=0$. In that last case one of the two anchors is a separator $e$. On $B$ it supplies a nonempty anchor of a different type from $j$. After keeping $j,e$, at most two further columns are needed for a $B$ conflict. Indeed contract the $Y$ anchor of $j$, leaving only $u,v$ besides this vertex. If a conflict component meets one of the two prescribed anchors, start a path at the anchor and follow it to an anchor of a different type. A two-edge path must encounter the other prescribed anchor, unless the conflict was already witnessed sooner. A path missing it needs at most one edge and an additional endpoint column. A conflicting component disjoint from both is one vertex and needs only two anchors. Thus the union again costs at most five.

This gives the same shorter-union contradiction. The [opposite-admission conversion](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#converting-the-opposite-admission) now uses just the link at $j$, or its absence in that omission. The exceptional three-projection case uses a retained $j$ only as an ordinary link at fixed $z$, so that argument is unchanged as well.

**Opposite alignments.** We now have both $000,111$ allowed, since $001,110$ together would identify $p,q$ in every ordinary column. Choose the side names with $u\in A,v\in B$ if they are separated, and with $u,v\in B$ otherwise.

When $u\in A,v\in B$ use [the separate-link proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#opposite-alignments-with-a-separate-link-in-t) to its end with

$$
t=u,\qquad H=A-\{u\},\qquad R=B-\{v\}, \qquad G=\{v\}.
$$

Here the last piece counts as a singleton state in $j$. The following checks cover the size and activity hypotheses.

1. The uniform-identity argument on $A$, including the $t,z$ cherry, uses only that $t$ is active in every ordinary column and $z$ can be copied beside $t$ if all those columns agree. Both hold. The $B$-side witness still costs at most three using $j$ as prescribed anchor, or four in the test with $z$ adjoined. In particular the case with $110$ also allowed transfers directly.
2. In the case with $001$ also allowed, the shorter-union step involving $|B|\ge3$ only requires uniqueness of a separator with blocks $p+t,qz$ and a pure third block. Such a separator misses all of $H$ or all of $B$. Since these sets have total size twelve and both are nonempty, only one of them can fit in two gaps. Two separators missing that same set are excluded by disjoint gaps. This also covers $|B|=2$.
3. With an ordinary $J$, the proof that $t$ is on the branch of $H$ when it belongs to a pure state uses only $A=H+t$. The moves and the pendant expansion retain a vacuous far $A$ requirement for $j$. Without any ordinary $J$, both anchor counts on $A,B$ remain two. In the near merge the labels of $B$ off the $R$ branch are confined to the one leaf $v$. Also the far $B$ marking of $j$ is vacuous. Thus the two private identity tests and the last different-identity argument there apply, including the median and pure-clique bounds. No activity of $v$ in an ordinary column is needed in any of these uses of the $B$ side.

Finally let $u,v\in B$, so $A\subseteq Y$. Here is a direct shortening of the opposite-alignment argument. All singles reaching $A$ in M §11 have one identity. Indeed in a $000$ or $001$ display retaining $j$, all $A$ labels belong to the same branch as the exterior marker at the median used in the [uniform-identity proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#singles-reaching-a-have-a-uniform-identity). For $111,110$ use the same quartet and crossing tests there. Every two ordinary columns can be retained in some joint omission.

The omission of $j$ admits $111$. To verify this, if it does not then it admits $000$, using private neighbors and swaps since all three gaps are private in that omission. Consequently the singles reaching $B$ there have only one identity too. The two identities exist and differ by distinctness of the signatures. With no ordinary $J$, gluing at the remaining third label, with the two singles on their respective anchored sides, then using private moves, gives $111$. With an ordinary $J$ use the [compression for this omission](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#opposite-words-alone-with-an-ordinary-j). In detail the $A$ anchors of a single reaching $A$ and a $J$ are disjoint by the $000$ display, so a conflict on $B$ has a witness of at most four ordinary columns including that single and a $J$. At least two joint omissions retain them, neither admitting $111$ by this conflict nor a split triple by $J$. Hence each admits $000$. But each must lose every single reaching $B$, since otherwise the $A$ single must lie off the branch containing the exterior marker, which now contains all $A$. This is impossible. Thus the conflict-free conversion of M §11 gives $111$ outside $j$ as claimed.

At least two joint omissions must now deny side 1 to the private pair. Take one retaining a separator. The occurrence $001$ is impossible there. The $p,q$ path avoids the connected $Y$ hull, which includes all of $A$ and reaches the exterior marker. Thus it would give a cherry $p,q$. In $000$ the same argument gives this cherry on ignoring $z$. Hence the actual display has a cherry $p,z$ or $q,z$, say $p,z$. All ordinary columns retained group that pair, and all separators have it as a bare pair since the three labels form a pendant group and $q$ has a further contact. Take the far $A$ display from the omission of $j$, and in the $B$ marking from $000$ expand the marker into a pendant tree with the new exterior marker nearest $B$, then $q$, then $p,z$. The link of $j$ reaches the new marker and avoids the private pair, each separated $q$ can reach either its $B$ contacts or the marker against $p,z$, and a joint triple or $J$ is respected. This gives $111$, a contradiction.

The distribution $ij,jV$ is therefore excluded.

### The single triple $ijT$

Let $z$ be a gap of both binaries and of a ternary $T$ whose other gap is $t$. The binaries have private pairs $p,q$ and $u,v$, respectively. The other eleven labels $Y$ are active in both binaries. Call the five ternaries outside $T$ ordinary. All ternary pairs satisfy the double-star test, since each has a private gap and their gap sets are disjoint.

The [distinct-owner argument](#distinct-owners-in-a-complete-cell) still separates two private gaps of different binaries on the six ternaries. In the deficient interval projection one away block at most fits in the three labels $p,r,z$ of that argument, also in $T$ which misses $z$. The exact root blocks there are unchanged, and neither of the new witnesses $R,N$ can miss $z$. In the second-order pendant-pair argument all ternaries are active on the pair of private labels as required.

As in [Part J](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#when-both-binaries-are-nonconstant-on-y), if both binaries vary on $Y$ and one separates the other's pair, the two partitions agree on $Y$ and both pairs are separated.

#### Triple gap in the diagonal case

Write $i=A+u\mid B+v,\ j=A+p\mid B+q$, with $A,B$ nonempty. The signatures of $p,q,u,v$ are all distinct over the six ternaries. To see this, it remains to rule out a repeated private pair. Suppose $p,q$ are repeated and $u,v$ distinct. Every ternary containing $p,q$ together crosses $j$ in that block, so any other block containing a $j$ gap which is private must be pure in $j$ gaps. A separator $K$ of $u,v$ thus has, say, $u,z$ as a pair and $v$ with $p,q$, and is ordinary. By copying $z$ beside $u$, there is an ordinary $L$ separating them. In such a column $L$, if $u,v$ are an exact pair they span $i$. The $p,q$ block must then be pure in $i$ gaps, and cannot also contain $z$ by four intersections with $K$. This gives an ordinary coordinate with the two pure pairs and $z$ in the third block. Otherwise $u$ is with $p,q$, hence $v$ too, and $z$ is off this block with active $Y$ labels. Thus in either case $z$ is forced to a fixed side of $j$. There cannot be a second tie placing $u,z$ together off a crossing $p,q$ block. This would force $u$ in six omissions. Nor can a pair $v,z$ occur off that block by the four intersections with $K$. Since $v$ has a different signature from $p,q$, some ternary has the pure pair $u,v$, possibly extended by $z$. The extension is excluded by the tie test. If the pure pair is in an ordinary column, its $p,q$ block is also a pure pair by the $i$ crossing. Its large $Y$ block with $z$ and its two pure pairs give the forbidden five-edge test with $K$ in [the repeated-pair proof](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-repeated-private-pair). If only $T$ has the pure pair, its blocks are $pq,uv,Y-\{t\}$. This last alternative will be checked separately below.

If both private pairs are repeated, use [the two-pair gluing](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#two-repeated-pairs). Every distinguishing coordinate has the two pairs with at most $z$ added and one pure $Y$ block with all its active $Y$ labels, possibly also $z$. There is at most one such coordinate by disjoint gaps. The gluing still applies when the distinguishing coordinate is $T$, since then there is no extension from $z$ in that coordinate and every other coordinate is active on all five labels. If $T$ groups the pairs it needs no attachment from $z$ either.

Consider the last exception in the first paragraph, a pure $uv$ pair only in $T$. All ternaries other than $T,K$ keep $p,q,u,v$ together. Because $T$ has the two pure pairs, its remaining block $Y-\{t\}$ lies on one binary side. Indeed the pair on each of $p,q$ and $u,v$ spans its respective binary. The two sides of $Y$ therefore have sizes one and ten. Write $a=t$ and $D$ for the large side, without fixing the names of $u,v$ relative to these sides.

In $K$ the large third block contains all its active $D$ labels. Indeed the $u,v$ block of $T$ has degree two, forcing $D$ to have degree one. The third block of $K$ cannot be supplied by $a$ alone. It also cannot include $a$ since that would cross $j$ along with the $p,q$ block. Thus $K$ has $uz$, $a+p+q+v$ and the active part of $D$. In each other ordinary ternary the common block containing $p,q,u,v$ also contains $a$. Indeed a separate block on $a$ cannot reach $D$ since that crosses both binaries, and the pair $a,z$ gives four intersections with $K$. In particular there is an ordinary column $L$ with the five labels together and $z$ reaching $D$ in a different block, by copying $z$ beside $u$.

Now $D+z$ is an edge side in a display retaining $i,j,T,K,L$. The hull of the five small labels avoids $D$, since the two small binary hulls meet at $a$ and are joined to both pair paths in $T$, all avoiding $D$. It avoids the path from $z$ to $D$ by $L$. Use this display for the marked exterior. All ordinary columns other than $K$ are constant on the five labels there. For $D+z$ take the restriction with $u$ as the exterior marker. It represents $K$ through $uz$ and every other ordinary crossing through the common block. The two binaries are constant on $D$ with $z$ a gap, and $T$ needs no connection. This gluing contradiction proves the claimed distinctness.

The two completions of $N=A+p+u\mid B+q+v$ at $z$ are blocked. Suppose $N_0$ is allowed after naming the sides. In $i$ this is $010$. The private counts at the start of Part J give both $001,111$ allowed. In fact the only difficult case there would need a unique admission of $101$. That admission must omit $j$, by the four corners on $A,B,p,q$. The opposite $010,101$ on the remaining ordinary columns would allow copying $z$ beside $p$, since $z$ is a gap in $i,j,T$. Thus this case is impossible. The same argument at $j$ gives its two corresponding allowed words. But $N_1$ is blocked by private adjacency, and the blockage must be in an ordinary column since $T$ misses $z$. Changing $z$, $q$, or $v$ individually removes a crossing, requiring different sole contacts of the same crossing block as in [the end of the mixed-word proof](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#no-allowed-completion-splits-the-private-pair).

Now apply [the diagonal argument](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#the-diagonal-case). In an ordinary blocker before placing $z$, choose a pair lacking $z$ and a separating ternary as there. Even if that separator is $T$, the other pair and large block have degree one in the separator, and the exact same crossing and private-forcing tests apply. Simply omit $z$ in the separator. The position of $z$ in the final private move in the omission of $j$ is fixed by the original blocker, which is ordinary. The large block has at least nine active $Y$ labels. Thus this case is excluded. Once no two-crossing blocker remains, the last three steps of the cited argument use only ordinary blockers and the private status of all four moving labels.

It suffices then to check a two-crossing blocker equal to $T$. By the four single changes from $N$ in the cited argument, $T$ consists of two pairs matching $p,u$ with $q,v$, and the third block contains all of $Y-\{t\}$. Thus one $Y$ side is just $t$. Reverse the sides and the names within each pair of private gaps to make $A=\{t\}$. Both pairs of $T$ have separators by the signature result. In each such separator the other pair is intact and all active $B$ labels occur in a single block by incidence with $T$. All six labels $p,q,u,v,z,t$ are active there. Each $T$ pair has a member active on the small side of a binary. The block of the separator containing the large $B$ contact cannot contain $t$. Such a crossing of both binaries would require every other block containing a private gap to lie in the corresponding binary gaps. In particular an intact $pq$ or $uv$ apart from this block would give two crossings in one binary, and an intact $pv$ or $qu$ would force a private gap. If the intact pair were itself in the large block, just the split pair and $z$ would remain for two nonsingleton blocks.

For pairs $pq,uv$, a separator of $pq$ groups $u,v$, crossing $i$. Thus one of $p,q$ is paired with $z$, and the other is with $u,v$. The latter block contains $t$ since the large block cannot. Similarly a separator of $uv$ has a different pair with $z$, and all four other small labels together. These give four intersections.

For pairs $pv,qu$, a separator of $pv$ has one of two forms.

* There is a pair $pz$ or $vz$, and all four other small labels are together. Indeed with $pz$, if the remaining $v$ were in the large block, $q,u,t$ would span $j$ forcing $v$. If $q,u$ were in the large block then $v,t$ would cross $i$ besides that block. With $vz$ the same argument exchanges the binaries.
* Otherwise the blocks are $v+B'$, $pt$, $qu$, with $z$ added to any of them. Indeed the $qu$ block can contain neither $p$ nor $v$ nor a $Y$ label by the crossing tests and the absence of a pair with $z$. The $v$ block cannot contain $t$ since it would cross $i$ forcing $p$ with $B'$.

The two forms for a separator of $qu$ exchange the binaries, hence exchange $p,u$ and $q,v$. Two first forms give four intersections. Two second forms preclude both orders, since one forbids $11$ for $p,q$ in $i$ and the other forbids $11$ for $u,v$ in $j$. For a second form separating $pv$ and a first form separating $qu$, the $qu$ block meets both small blocks of the first form. Its $pt$ block meets the four-label block, and its $v+B'$ block meets this same block and the large block. Thus we have at least five edges with two degree-two vertices or a cycle. This is also impossible. The diagonal case is excluded.

#### Triple gap with a constant binary

Suppose $i=uv\mid Y$, with $uv$ side 0. Both binaries cannot be constant on $Y$, by [the two constant binaries proof](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#both-binaries-cannot-be-constant-on-y). Indeed the matching exclusion there uses only the two private pairs, and every separator of either private pair in that argument needs a pair with $z$, so is automatically ordinary. Thus $j$ varies on $Y$.

If $j$ groups $p,q$, any ternary separating $u,v$ has an exact pair of one of them with $z$, by [the separator argument](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#separators-of-r). A matching of $u,v$ with $p,q$ would put both $u,v$ on the $p,q$ side of $j$ in five joint omissions, whereas the omission of $i$ would then require both on the other side. If one block reaches $Y$, the other cannot contain a private $i$ gap by the crossing test. In particular $T$ groups $u,v$ in this case.

The word $111$ for $i$ is blocked by copying $v$ beside $u$ if no separator exists. As before, an allowed mixed word requires both alignments in the opposite $z$ layer. To check the exchange of $101$ and $010$ in the orientation of Part J, the opposite pair would group $p,z$ in every retained ordinary ternary. Thus the omitted separator of $p,z$ must be ordinary by copying. The collapsing argument uses the state of $p$ in **both** $j,T$, each with $z$ a gap. If an obstruction occurs the exact $pz$ column and the omitted separator have disjoint nonempty contacts on one $i$ side as in the cited argument. This is impossible here since both are active on $u,v$ and have active $Y$ labels. The third pure blocks must be on the opposite side, so the contacts would contain every jointly active label on the indicated side. Consequently if $110$ is blocked there is no allowed mixed word.

We claim $110$ is blocked. Otherwise $T$ groups $u,v$ by this cut, and each ordinary ternary splitting $G=\{u,v,z\}$ has an exact pair and a single reaching outside $G$. A pair type separating $u,v$ exists, and a second type is needed by copying $z$. As proved above in [the case of constant $i$](#if-i-is-constant-on-y), two different pair types have just one jointly active exterior incidence. Thus each ordinary splitting column groups $p,q$ with at least seven $Y$ labels. In one with pair $uz$ the single $v$ must also be in this block. Otherwise it would reach $Y$ in a different block, forcing $p,q$ in that large block. Call this column $W$, interchanging $u,v$ if needed. The other type cannot have pair $vz$ since its large block would contain $u,p,q$, giving four intersections. It must have pair $uv$ and $z$ separate from its large block, again by four intersections. Thus this other column has $z$ with a nonempty $Y$ contact. Retain the two columns with $i$. Column $W$ forces $z$ to side 0, since $v$ crosses with $Y$. The other column then forces $p,q$ to side 1 since $z$ crosses with $Y$. But at $110$ the two columns give incompatible quartets on $u,v,z$ and the exterior marker.

It follows that $000$ or $001$ is allowed, and $j$ must group $p,q$, since otherwise it blocks both. We can now use the exact-pair form of the separators of $u,v$ established above.

Suppose $001$ is allowed. A separator $W$ with pair $uz$ has $v$ with $p,q$ alone and its third block on the active $Y$ labels. Indeed the pair crosses $001$, so $v$ has to be with one or both private gaps, and an isolated remaining private gap would have to reach $Y$. Take a blocker $d$ of $110$. It is ordinary and groups $u,v$. Its block on $u,v$ is separate from $z$, since both must cross. In the $W,d$ forest the $uz$ pair has degree two, so the $W$ block on $v,p,q$ has degree one by the double-star test and the positive degree of the large $W$ block. Thus $d$ groups $u,v,p,q$, and $z$ reaches $Y$ in a separate block.

The five omissions retaining $i,W,d$ put both $p,q$ on side 0. With $z$ on side 1 this follows from $W$, and on side 0 it follows from $d$. Thus the omission of $d$ must admit $110$, forcing every other ordinary ternary to group $p,q$ by opposition to $001$. Hence $T$ must separate them by copying. In $T$ the $uv$ block cannot reach $Y$ since it would force a private gap in a different block. If $uv$ is a whole block, comparison with $W$ gives two incidences there, two more through $p,q$ in distinct $T$ blocks, and at least one more through $Y$. This contradicts the double-star test. Thus the $T$ block is $uvp$ up to names, with $q$ reaching $Y$.

Retain $i,W,d,T$. In $001$, with $m$ marking the exterior, $W$ requires $u,m$ against $p,q$ and $T$ requires $u,p$ against $q,m$. In $000$, $T$ requires $u,v$ against $q,m$. Column $d$ puts $u,v,q$ together against $z,m$. Together these imply $u,v$ against $q,z$, whereas $W$ requires $u,z$ against $v,q$. Both admissions are impossible.

Finally, if only $000$ is allowed, use the last fixed-$z$ conversion in [the argument requiring $110$](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#the-word-110-must-be-allowed). The ordinary separator $W$ of $u,v$ has its pair with $z$. Its other block on $u,v$ either reaches $Y$ or contains a specified private gap, requiring an exceptional omission admitting only $110$ as in that argument. The count gives four admissions of $000$. On $G$ there are at most two states in every ternary, also in $T$ since $u,v$ are together and $z$ is singleton. The $p,q$ test at fixed $z$ therefore gives the same conclusion. The omitted blocker is the unique separator of $p,q$. It cannot be $T$ by the cut $110$. The two taxon deletions force its blocks $puv$ and $qz$ up to names, giving four intersections with $W$, which groups $p,q$. This excludes constant binaries.

#### Triple gap with both private pairs grouped

We are left with the disjoint sides of [Part J](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-common-form-with-disjoint-sides). Use

$$
i=A\mid B,\quad B=S+C+u+v,\qquad j=S\mid A+C+p+q .
$$

Here $A,S,C$ partition $Y$, the first two have size at least two, and $C$ can be empty. The existence of this form follows by the same crossing and order tests there, using just the two private pairs. In particular $p,q$ are separated in some ternary by copying. Each of $p,z$ and $q,z$ is separated in an ordinary ternary by copying $z$.

We first exclude all mixed words for $i$, using temporary sides $D,E$ numbered 0,1 in either order of $A,B$. Suppose $010$ is allowed up to names. Both $001,111$ are then allowed by [the mixed-word proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#no-allowed-word-separates-pq). Here are the checks in the entirely blocked second layer. The opposite $101$ cannot be globally allowed by copying $z$. Its possible unique admission missing $d$ requires $d$ ordinary for the same reason. In the collapsed exchange use the state of $p$ in both $j,T$ since $z$ is absent. The exact $pz$ column $R$ is ordinary, the opposing $H$ cannot be $j$ since it groups $p,q$, and the cases $H=T$ or $H$ ordinary are precisely those in the cited proof. In the two-label case for $E$ the additional blocker $f$ there is ordinary too, since $T$ is already $H$ in that case and $j$ allows every placement. The sizes of the two sides still sum to thirteen.

Take an ordinary blocker $K$ of $011$, necessarily ordinary because $010$ is allowed and $T,j$ miss $z$. As in the same proof its blocks are a pair $pq$ or $pz$, the leftover label with a nonempty $D$ contact, and a pure third block. There are two omissions requiring $q$ on side 0, each admitting $001$, two requiring $p$ on side 1 with $111$, and one requiring $z$ on side 0 with $010$. These statements use only the private moves and the shared cap. Choose a $001$ denial of side 1 for $q$ retaining $K$. The exchange from $001$ to $010$ has the moving labels $z,q$. By [the exchange test](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#exchanging-a-collapsed-pair-with-another-label) there must be an ordinary $H$ with $q,z$ separately anchored in $E$, its third block containing $p$ and every active $D$ label. In the $D$ marking with $p,q$ and exterior marker $m$, these latter labels are in the $p$ branch at their median, whereas the $K$ contacts in its block of the leftover label are on the $q$ or $m$ branch.

**Orientation $D=A$.** Since $E=B$ is large, the incidence count in [the two allowed words case](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#if-001-and-111-are-allowed) applies through the one-label $H$ contact $a$ on $D$. Explicitly, the three contacts $p,q,z$ are distinct and the $K$ pair has degree two. One of the two $H$ anchors must be wholly among the $K$ gaps, leaving just one $K$ gap for the nonempty $H$ anchor on $D$. All other $D$ labels are the $K$ anchor and lie in the gaps of $H$. Thus $|D|\le3$ and $t\in E$.

We need a pure $T$ block $F$ on $D$. If $T$ separates $p,q$, their anchors must be opposite by $001,111$, respectively on $D,E$ by $010$. The third block must lie on $D$ since otherwise a joint omission retaining $i,T$ and denying $q$ side 1 requires $t\in D$ by [the exposed-pair argument](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#an-exposed-pair-after-ignoring-z). If $T$ groups $p,q$, the other blocks are pure by $010$. In the $010$ omission denying $z$ on side 1, merge $z$ into the $p,q$ block of $j$ whenever present. This is free on side $D$ since $S\subseteq E$. The reverse exchange to $001$ would now work unless $T$ is retained and its $p,q$ block reaches $E$. Moreover, if $T$ has no other block in $D$, merge $z$ into this block as well on that side and exchange, again impossible. Both formal mergers leave $001$ allowed.

If $D=F$, a $001$ denial retaining $T$ is impossible. Some ordinary $H'$ must again provide separate anchors of $q,z$ in $E$. In the marked display all $D$ is on the $p$ branch, since $F$ avoids the $q,m$ path and some $D$ contact is with $p$ in $H'$. This gives a cut with $q$ on side 1. Therefore $|D|=3$ and $|F|=2$.

If the $T$ block of $p,q$ also reaches $D$, there are two active links from $i$ to $T$ with $F$ the vacant terminal side, as $t\in E$. The [partial split argument above](#a-co-owner-grouping-the-private-pair) applies. The split isolating $F$ up to $z$ persists except possibly for the two sole contacts in the central $T$ block, with $p,q,t$ surviving and requiring new gaps. All eight omissions admit the partial split, so both completions are allowed. Moving $z$ off $F$ works for both $i$ and $j$, whose only active contacts on $F$ are respectively $A$ and the $p,q$ block. Hence one full completion has eight admissions, impossible. This also excludes a grouped pair with $D\ne F$ unless another pure $D$ block fits, which it cannot at size three.

So $T$ separates $p,q$. The $p$ block has the one $D$ label outside $F$. If this is not $a$, compare $T,K$. The $p$ block has degree two through $p$ and this $D$ label. The block $F$ has a contact with the $K$ anchor through its other label besides $a$. The $q$ block has degree two through $q$ and $E$. This is impossible. Thus $F=D-\{a\}$ is the $H$ gap pair, and the ordinary separator of $F$ obtained by copying is outside $T,H,K$ since $j$ groups $A$. The last five-edge test of [the mixed-word proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#if-001-and-111-are-allowed) now gives the contradiction.

**Orientation $D=B$.** Both $u,v$ are active in $H,K$. Since their $D$ contacts in the two anchors above are disjoint, the pure third block of $K$ has to lie in $D$. Hence $E=A$ consists of both $K$ gaps, say $a,b$. The two $H$ anchors have the exact pairs $q,a$ and $z,b$.

In any $001$ denial, $z$ can be merged into the $p,q$ block of $j$ on side $E$, since $S\subseteq D$. Thus the exchange requires $T$ retained, with its $q$ block reaching $D+p$. If $T$ separates $p,q$, their opposite anchors have $q$ reaching only $E$, so this is impossible. If they are grouped, the $p,q$ block of $T$ must leave a competitor on $E$, or $z$ could be merged there as well. This competitor is the exact block $a,b$, since the other blocks are pure by $010$. This holds whether or not the $p,q$ block has an additional contact.

There is no $010$ with $H,T$ retained, since in the marking on $E+q$ the pairs $q,a$ and $b,m$ of $H$ oppose $a,b$ and $q,m$ in $T$. Here $m$ marks the other side. Nor is there a $111$ with $H,T,K$ retained. In that marking $H$ groups $p,m$, and has pairs $q,a$ and $z,b$. The quartet $pq\mid zm$ or $pz\mid qm$ of $K$ places $q,z$ at distinct projections on the $p,m$ path. Thus $a,b$ also project at those respective points. Their path meets the $p,q$ path, contradicting $T$.

The four omissions retaining $i,H,T,K$ must therefore admit $001$. They cannot admit any word at $z=0$ or any private neighbor of $111$ at $z=1$, by the private moves. Of the other three omissions one must deny side 1 for $z$, and two must deny side 0 for $p$. In particular the omission of $K$ admits $111$ and denies $p$ on side 0 since $H,T$ are both retained. Every other ordinary ternary besides $K$ either has the same pairs as $H$ or groups $a,b,z$. Indeed a separator of $a,b$ must have pairs with $q,z$ by $010,001$, in the same order by compatibility with $H$. If grouping $a,b$ it must put $z$ with them by a $001$ display retaining it and $H$, since otherwise it gives the opposite quartet in the $E+z$ marking.

In the omission of $K$ use the two-gap test at fixed $z=1$. Every separator of $p,q$ has $q$ anchored to $E+z$ and $p$ to $D$. For an ordinary column grouping $a,b,z$ a reverse separator would force $p,a$ against $q,m$ in the $111$ marking, opposite to $H$. All other columns group $p,q$ with no separate link, including $j,T$. Thus the only anchor type is a separator, and gluing gives $001$ in the omission of $K$, the desired contradiction.

This rules out mixed words in both orientations.

#### Two configurations of $T$ in the grouped case

Return to the native numbering $A$ side 0, $B=S+C+u+v$ side 1 for $i$. Write $P=\{p,q\},\ R=\{u,v\}$. The same statements hold on interchanging the binaries with the native side 0 then $S$. We prove two exclusions by the grouped-pair arguments of [the seven-ternary proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#seven-ternaries-at-sixteen-labels).

**First configuration.** The block $L$ of $T$ containing $P$ cannot contain every active member of $A$. In that case $t\in B$, since if $t\in A$ it can join $L$ in all six omissions retaining $i,T$. Indeed $L$ meets the $A$ side and no competing block reaches that side. Now $L$ contains all $A$, the two other blocks lie in $B$ and $|B|\ge5$.

Use [one side contained in $L$](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#when-one-side-is-contained-in-l) through [the second sole-word exclusion](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-sole-word-cannot-be-000). Here there are two columns $T,j$ with a gap at $z$ and a block containing $A,p,q$, all their other blocks pure in $B$. These two blocks will be called $L_T,L_j$. The proof there still works as follows.

1. Whenever $z$ is on side 0 it can be merged into **both** of $L_T,L_j$ that are retained in the display. No other block of either column reaches that side. This adds no blockage to the tested cuts. In the $110$ to $001$ exchange in the proof excluding $001$, the obstructing exact pair and the two $B$ anchors are ordinary, and the unique blocker of $110$ is ordinary too. Thus all three have disjoint gaps and $|B|\ge5$ gives the requisite common active contacts. All separators of $p,q$ are ordinary and there is at least one by copying.
2. The two- and three-gap tests for excluding $111$ in that proof, from [the two-coordinate exception](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-useful-two-coordinate-exception) through the two cases with $111$, have two joint columns without separate links. In a near $B$ test without prior merger, the $L$ block of each contains the private moving marker and the exterior marker in the two-gap test, or $p,q$ and the exterior marker in the three-gap test. Hence the necessary median or fork belongs to each. On $A$ both markings are vacuous. Expansion may use the formal joint state for both, then remove $z$ from it. In a gluing at $z$ where all retained ordinary columns keep $z$ with $p$ or $q$, move $z$ to the nearest point in the intersection of the retained $L$ hulls. This intersection contains the $p,q$ path, so all required ordinary paths only shorten. This realizes both mergers at once. All the conflict counts remain on seven nonpivot columns, including both nonanchor columns, with each pure-clique link still needing only one column. An exceptional unique separator is always ordinary since neither $j$ nor $T$ blocks a word.
3. In [the exclusion of both $000,110$](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#both-000-and-110-cannot-be-allowed), for an exceptional mixed $011$ move $z$ toward the common intersection of the $L$ hulls in the $B$ marking. Each retained one contains $q,r$, with $r$ marking $A$ and $p$, so this point is reached no later than the median of $q,r,z$. The proof for the ordinary columns, including an exceptional exact $pq$ with $z$ anchored in $B$, is unchanged. For the possible exceptional $111$ the same intersection contains $p,q,r$. It suffices for that step to require at least one co-owner retained, and an ordinary $H$ with $A$ its two gaps. Both $T,j$ group $A$, so the final separator and compression argument applies without change.
4. Finally both sole-word arguments have the same counts. A blocked word's witnesses are ordinary. The test at fixed $z$ uses both $L$ columns as joint on $p,q$, and any test at a weight-two exception moving $z$ uses both as joint in the near marking or the expansion as in step 2. Neither can be a separate link in such a test. Thus all signature, uniqueness and three-projection tests there apply.

This proves the first exclusion.

**Second configuration.** Suppose $L=P$ in $T$, the next block contains all $A$ and a nonempty part of $B$, the third lies in $B$, and $t\in B$. Apply [the separate link with $t$ on the side of the third block](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#a-separate-link-with-t-on-the-side-of-the-third-block). The count of cherries there still holds since the ordinary columns separate all three pairs among $p,q,z$, and $j$ cannot be the unique separator of any of them. The $pz$ omission expansion on $B$ respects $j$, whose $p,q$ block reaches the exterior marker and whose competing block $S$ is pure there. The $A$ marking of $j$ is vacuous. The two-state bound for converting a $pz$ omission only concerns an ordinary separator, which is ternary, so still follows by comparison with $T$. Every two-gap test at fixed $z$ uses $j$ as a joint column with no link.

If $111$ is allowed, the conversion from $110$ merges $z$ into both retained crossing blocks on side $A$, the separate link of $T$ and the $p,q$ block of $j$. Both lack a competitor there in $110$. The separate link remains the only crossing in $T$ after the move, and the new position also respects $j$. Finally the three-gap test for $000$ in the omission of $T$ uses the same joint-column checks for $j$ as in step 2 above. In particular a gluing at $z$ with a single identity on each side and no ordinary link can merge $z$ into the $p,q$ block of $j$ first. A last move of $z$ from $A$ to $B$ is free by that same merger. This transfers the second exclusion.

#### Finishing the triple gap

We use three immediate tests in addition to the two exclusions.

* If $T$ separates a private pair, all its blocks are pure for the corresponding binary on active labels. Otherwise a private gap outside a crossing would have to be in a pure block of that binary's gaps, impossible with $z$ missing and the pair separated. Each private label therefore has a nonempty anchor. If they are opposite and the third block is on side 1, $t$ must be on side 0 by the exposed-pair argument above.
* If $T$ groups $P$ with a label of $B$, its $A$ side cannot be exactly a different $T$ block. Indeed in every joint display the union of the $B$ hull with the $P$-block hull is connected and disjoint from the $A$ hull. Thus both private gaps can join $B$ six times.
* If the two $i$ blocks give two active links in $T$, one from an outer block to a central block containing $P$, the other from that central block to the remaining outer block, consider the terminal outer block on the side without $t$. When this outer block meets at most one active $j$ block, the partial split argument already used in the mixed-word proof excludes it. Namely the partial split through the two links persists except possibly for two central sole contacts. The three lost gaps $p,q,t$ all survive, giving $E\le2$, $E+e\le3$ on at least fourteen labels in a putative seven-column obstruction. Thus all eight omissions admit the partial split and both completions are allowed. On the terminal side both $i,j$ have at most one active block, and $T$ has no crossing. Moving $z$ off that side is therefore free. This test applies equally with the two binaries interchanged.

If $T$ separates **both** pairs, its blocks are pure on active contacts for both binaries. A block on $A$ and a block on $S$ exist, since only $t$ is missing there. The $A$ block cannot contain a member of $R$, and the $S$ block cannot contain a member of $P$. Since both pairs are split, the three blocks must therefore be $A'$ with one member of $P$, $S'$ with one member of $R$, and $C'$ with the other member of each. Primes omit $t$ if present. The first test puts $t$ in both $A,S$, impossible.

Suppose $T$ groups $P$ in $L$ and separates $R$. If $L=P$, the two remaining blocks necessarily contain respectively the active $A+C$ labels and the active $S$ labels, by purity for $j$. The first test puts $t$ in $S$. Thus the second configuration applies at $i$. Otherwise $L$ has an active $i$ contact, so neither other block can span $i$. The active $A$ labels cannot all lie in $L$ by the first configuration. A block meeting $A$ outside $L$ therefore misses $R$. Thus one member of $R$ is in $L$, and the other with all active $S$ labels, since $L$ meets $P$ and is pure for $j$. The third block is contained in $A$. Again $t\in S$ by the first test. If $L$ meets $A$, the two links from $i$ have the pure $A$ block as their terminal without $t$, impossible. Otherwise $A$ is exactly that block, contrary to the second test.

Finally let $T$ group both pairs. If in the same block $L$, the two other blocks each stay pure for both binaries. By the first configuration we need one of them in $A$ and one in $S$. If $L$ also touches $A$, the two links from $i$ are impossible since either outer block is pure for $j$. Likewise $L$ misses $S$ by interchanging the binaries. One of $A,S$ omits $t$ and is therefore exactly an outer block, contrary to the second test since $L$ contains both pairs.

If the two blocks $L,H$ containing $P,R$ are different and each has a contact besides its pair, $H$ misses $A$ by the private forcing in $L$, and $L$ misses $S$ by the forcing in $H$. The third block is pure for both binaries. Yet it would have to meet both $A,S$ by the first configuration. So take $L=P$. If $H=R$ too, choose the binary whose native side 0 omits $t$. The second configuration applies since the third block contains all active labels of $Y$.

Otherwise the last block $F$ must meet $S$ by the first configuration at $j$. It is wholly in $S$ since $H$ has an active $j$ contact. Thus $H$ includes all active $A+C$. If $H$ also meets $S$, the two links from $j$ are impossible. Each of $P,F$ meets at most one active $i$ block. If it does not, $t\in S$ by the second test at $j$. Now $H$ contains all $A$ and $R$, and the second configuration applies at $i$.

This completes the exclusion of the single triple $ijT$.

## Six nonbinaries including a four-block column

Work at sixteen labels in the eight-column minimum, with one four-block column, five ternaries and two binaries $i,j$. Use the notation of Part J of the seventeen-label proof, writing $P_i,P_j$ for the respective pairs of private binary gaps and $z$ for the common binary gap. The set $X=P_i\cup P_j\cup\{z\}$ is active in each nonbinary column. Each of the other eleven labels in $Y$ is a private gap in one of those columns, with one gap in the four-block column and two in each ternary. All columns have five states.

### A connected four-by-three pair

As with two ternaries, any connected incidence graph of a four-block column and a ternary is a double star.

Indeed, in a connected pair extend the two connected partitions after ignoring their singleton states. All six occupied pairs of blocks must correspond to different regions cut off by the five partition edges, so these edges are distinct, no other pair occurs and the regions are connected. Any leaf block is entirely active in the other column by the private merger bound and supplies a repeated contact.

Suppose a block $B$ of degree two in one column contains just one gap $x$ of the other. Call its two neighbors $L,R$. The edge between the two regions in $B$ separates the branches at $B$ in the incidence tree. All labels but $x$ have a determined branch, including any other gap of the opposite column. Each of the six joint omissions therefore admits one of two neighboring full splits. A blocked split occurs in at most one omission. Both cannot be allowed. Indeed $x$ is private, so every block avoiding it outside its gap column would have to be confined to one branch. The gap column respects the branches by construction. Gluing the two proper restrictions at $x$ would display the family.

Thus one split is allowed, say the one putting $x$ on the $L$ side. In every joint omission admitting this split from the partition edge, $x$ lies in the $L$ region and can merge there. In a joint omission producing the other split both are locally allowed. Glue the restrictions to the two sides with $x$ included, at $x$. The merger into $L$ survives this operation. To see this directly take on the $L$ side the old edge attachment as the position of $x$. The path to the old $x$ passed through that attachment, so all old $x$ states are still respected there. The attachment was in $L$, allowing the new merger. On the other side just retain the restriction with $x$ as marker. No block avoiding $x$ spans the join. This would give six admissions, impossible.

If the ternary degrees are $2,2,2$, the unique gap of the four-block column is in a degree-two block, excluded. Otherwise there are at least three leaves. Any vacant degree-two block (one containing no opposite gap) gives a full split which persists on deleting any label except possibly the at most three sole contact witnesses. Each branch has at least two labels. As in the cost of a full split and the gapless split bound of desk 23629, this is impossible. In fact the six remaining columns and the split would have an incompatible taxon-minimal restriction on at least thirteen labels with $E+e\le2$, since every discarded label had a gap in the six columns. This excludes ternary degrees $3,2,1$ as well. For degrees $4,1,1$ the only alternative to the double star is $2,2,1,1$ on the other side. Two ternary gaps cannot supply both degree-two blocks with two gaps each. This proves the assertion.

### The five complete signatures

Use the different-owner conclusion above and the copying argument for $z$. Suppose $P_i$ is one cell, so $j$ separates it. Follow Part J, “A repeated private pair”, down to the unique columns $T,U$ when $P_j=\{p,q\}$ has distinct signatures. Those steps use just crossings and counting admissions, with no condition on the number of further blocks. In particular $T$ has the pair $\{p,z\}$, $U$ has the pair $\{p,q\}$ and forces $z$ to side 0 of $j$. Every other nonbinary column groups $X$. If $i$ groups $p,q$, the cherry relocation in that argument gives a contradiction without any change.

Suppose instead that $i$ separates $p,q$. On $Y$ the binary splits agree up to naming, with both sides nonempty. Indeed $i$ must vary there since each of its blocks has size at least two and only one of $p,q$. Each pair crosses the other binary, so $U$ has *both* $P_i,P_j$ as exact blocks. Its block on $z$ has a $Y$ contact. Display the omission of $T$. In $U$ the two pair paths are disjoint, and each binary cut lies on one of these paths. All blocks avoiding $P=P_i\cup P_j$ in the retained columns therefore lie on single sides of both cuts. Here and below this assertion concerns the nonbinary columns. In a column grouping $P$, both paths lie in a single hull. In $U$ each is a block hull. Include $z$ with the side of $Y$ containing its $U$ contact, giving two arms.

We may rebuild this omission with either order of the cuts. Make a path from the arm of value 0 to the arm of value 1 of $j$. In the order along it place the two leaves of $P_j$ in their required $i$ order, then the two of $P_i$ in their required $j$ order. Use distinct consecutive attachment points. The two cuts separate their respective pair members. In particular both $p,q$ are now on side 0 of $j$. Each arm attaches at the end toward its values, using the adjacent leaf of $P$ as marker. More precisely take the display on that arm with this one marker, from the original omission. Delete the marker leaf of this restriction and attach its incident branch to a subdivision of the pendant edge of the actual marker in the center. Thus the actual marker stays outside the arm as a leaf. In columns grouping $P$, every spanning state contains the marker. In $U$ neither exact pair meets an arm, and each other block is confined to an arm. The two binary cuts still display the binaries. This gives a sixth admission of $p$ on side 0, together with the five retaining $T,U,j$, impossible.

Finally let both pairs be cells. A coordinate distinguishing them has the two pairs as blocks with at most $z$ added, and has one or two blocks avoiding $P$. For a ternary the latter block covers $Y$ apart from its two gaps and lies on one side of the common split, so at most one ternary can so distinguish by disjointness of gaps. Together with the four-block column there are at most two distinguishing coordinates.

Apply the arm construction of Part J, “Two repeated pairs”, retaining **both** distinguishing coordinates if present throughout the choice of center and the comparisons of the cliques avoiding $P$. There is room even for the two witnesses of neighbors of $z$, using at most six columns in all. Each exterior block of a distinguishing coordinate lies in one arm. If $z$ is central the chosen display handles the distinguishing coordinates and all others group $P$ together with $z$. If it belongs to an arm and extends a pair in some distinguishing coordinate, it cannot extend the opposite pair in another. Indeed both pair paths are disjoint. Each binary separates the other pair, and the two cuts occur in sequence between the two nonempty $Y$ sides. A label extending both pairs would lie on the side of each cut containing the path of its own gap pair, thus between the two cuts. No member of $Y$ is there. Hence the marker prescription is consistent. The same grafts as in Part J now give a full display. This proves distinctness.

### The mixed words

Keep the notation and moves of Part J, “No allowed completion splits the private pair”. We give shorter arguments at both points where a fourth block might interfere. We call a nonbinary column a coordinate, use $p,q,z$ in the binary $i$, and retain its names $A,B$ for the sides. Suppose $010$ is allowed. The counting argument through the necessity of $001,111$ uses no arity restriction apart from the following exchange.

In the blocked layer, with distinct omissions $e,d,f$ admitting $001,101,111$ respectively, collapse $p,z$ in the omission of $d$ and apply the marked exchange of Part J. If this fails, a coordinate $T$ has the exact pair $\{p,z\}$ and a state containing $q$ with an $A$ contact. The second obstruction $H$ blocks $001$, so it is $e$ and $T$ must allow $001$. The $q$ state thus has no $B$ contact. All other $T$ blocks are pure by $010$. In particular $T$ permits $111$, and is retained in the omission of $f$.

As in Part J, deleting $z$ removes the double crossing in $d$ at $101$, since restoring $z$ beside $p$ works in its omission and that omission admits only $101$. By $001,111$ and this deletion, each of $p,z$ is the sole contact on side 1 of a different crossing state, and $q$ is the sole contact on side 0 of one of them. Hence one state is the exact pair of $q$ and one of $p,z$, the other joining the remaining label to a nonempty subset of $A$. In the display of $111$ omitting $f$, mark side 1 by the exterior leaf $a$ for $A$. Column $T$ requires the quartet $pz\mid qa$, whereas $d$ requires either $pq\mid za$ or $zq\mid pa$. This contradiction proves the required exchange even with four blocks.

Next suppose $j$ groups $p,q$ in $L$. The exchanges of Part J leave just $B=P_j=\{u,v\}$, $A=Y$. Some coordinate $T$ separates $u,v$. The two allowed cuts $010,001$ require exact pairs $\{u,q\},\{v,z\}$ there, up to names, regardless of its other blocks. At least two omissions retaining $i$ deny $q$ on side 1. Each can use only $001$, since the layer with $z$ on side 0 converts to $010$, and a word with $q$ on side 0 and $z$ on side 1 other than $001$ converts to $111$.

Take such an omission retaining $T$. Its displayed $001$ isolates $G=\{u,v,z\}$. Each retained coordinate splitting $G$ has an exact pair in it and the single label with an exterior contact. The marked quartet on $G$ and the exterior marker from $T$ forces that pair to be $v,z$. As it separates $u,v$ its other pair is $u,q$. In a coordinate grouping $G$, the $G$ block must contain $q$. Otherwise it crosses $010$ as does the separate nonsingleton $q$ block. Consequently in every retained coordinate **any** block linking $G$ to the exterior contains $q$. We can attach the old marked $G$ subtree beside $q$, keeping the exterior restriction. The binary $i$ still has $001$, and $j$, if present, has only gaps in $G$. We can now merge $z$ into $L$ in $j$. Both $001,010$ are still allowed with the merger since the other $j$ side is confined to $Y$. The private swap of $q,z$ yields $010$, a contradiction.

With $j$ separating $p,q$, the rest of the mixed-word argument in Part J depends only on the two binary cuts and the labels of the two crossing blocks of a blocker. It excludes $010$, proving that no allowed word divides a private pair.

### Adjacent corners with a separated pair

Use the setup of Part J, “Two adjacent corners cannot accompany a separated private pair”. Its counting and quartet tests apply without change until the two opposite anchor columns in the case $w=s$. Write $P_j=\{r,t\}$. As there we must have $s=0$. The two columns have respectively the blocks

$$
pr,\ tz,\ q+V;\qquad qt,\ rz,\ p+W
$$

where $V,W$ are nonempty subsets of $Y$. One column may have an additional block. Each $V$ label lies on the $j$ side of $q$, since otherwise $pr$ would force the private gap $r$ by crossing. Similarly $W$ lies on the side of $p$, so $V,W$ are disjoint. The five labels of $X$ give a path of five edges on these six blocks. If both columns are ternaries this contradicts the double star. Otherwise every common active $Y$ label meets the extra block, since $V,W$ are disjoint. There are such labels, so we have a connected tree with a degree-two vertex, again impossible. The other choices of $w,s$ are excluded by the single identities and the two aligned cuts in Part J, which use only purity of the remaining blocks.

### With disjoint outer sides

Use the naming of Part J, “A common form with disjoint sides”. It applies both to the three occupied corners and to the two nonconstant corners where both private pairs are grouped on opposite sides. We first exclude $001$ by a shorter form of M §9.

Suppose $001$ is allowed. Every word except $110,111$ converts to $001$ by the private moves with $z$ merged into $L$ on side 0 if needed. As in Part J there is an omission $d$ admitting only $110$. All coordinates outside $d$ group $p,q$. The marked exchange for the collapsed pair needs a coordinate $T$ with exact pair $p,q$ and a state containing $z$ with an $A$ contact, and a coordinate $H$ with separate $B$ anchors for the pair and $z$. Otherwise the exchange already gives $001$. Also $d$ blocks $110$ by the opposite-word test. Deleting either of $p,q$ and restoring it beside the other works in the omission of $d$, so this deletion removes the double crossing of $110$ in $d$. There are precisely two crossing blocks with $p,q$ respectively as sole side-1 contacts.

There must be an admission of $111$ retaining $d$. Indeed at least two omissions deny $p$ on side 0, and only $d$ can admit $110$. Therefore one of the two crossing blocks just described loses its crossing on moving $z$, giving exactly $\{p,z\}$ after renaming. The second is $q+V$ with $\varnothing\ne V\subseteq A$. The $A$ contacts of the $z$ block in $T$ are disjoint from $V$, by the four intersections with $p,q,z$. Thus at least one other state of $d$ is pure on $A$, allowing singletons here. All other states are pure by the two deletions. Hence there are at most two states covering $B$ in $d$.

No admission of $111$ can retain both $T,d$, by the incompatible quartets with the exterior $A$ marker as in the mixed-word proof. Thus at least five omissions admit $001$. More particularly, every omission outside $i,d,T$ does.

For detail, delete $q$. The remaining placement of $p,z$ is $1,0$ because we can restore $q$ in the omission of $d$. On the marked $B$ side name the exterior marker $z$, and write $t$ for $p$, representing the collapsed $p,q$. For $001$ instead, $z$ is local and $t$ is the exterior marker. In either table $d$ joins $t,z$ and its classes in $B$ are unchanged. These classes each project to a single point of the $t$–$z$ path.

As in “Comparing the marked tables” of M §9, the old $A$ table in the omission of $d$ already suffices for $001$. If $j$ occurs, merge $z$ with $L$ for the old placement, then drop this requirement for $001$. On $B$ this column needs no additional connection since $z$ is a gap in $j$. Among the coordinates other than $d$ the only possible strengthening on $B$ is to join $t$ to $z$ in a column $h$ with $p,q$ alone and $z$ reaching $A$. If all such connections succeeded in the deletion display we would obtain $001$ omitting $d$, impossible. Thus a pure $B$ block of some $h$ occupies the $t$–$z$ path. It meets two classes of $d$ with distinct projections.

Take a $001$ admission retaining $d,h,H$. Each class of $d$ again projects singly. The same two classes must now project together, since the pure $B$ block of $h$ avoids the path. The two nonempty anchors of $H$ have different projections, as their respective paths to the two markers are disjoint. This needs at least three $B$ classes of $d$, a contradiction. Thus $001$ is excluded.

The two-coordinate exception and both tests for $111$ in Part J carry over. The anchor and conflict bounds of M use the total of at most five states throughout. In particular the pure states on one side need not form a single block. We obtain just $000,110$ as possible allowed words for either binary, with the same bounds $b_i,b_j\le4$, $b_i+b_j\ge6$ on omissions admitting $z$ on side 1.

#### Counting the admissions

If $110$ is allowed, take a blocker of $111$. Its state on $z$ uses an $A$ label and is confined to $A+z$. There is exactly one more crossing at $111$, since moving just $z$ removes the blockage. In the layer $z=1$ there can be no other crossing if the blocker is retained. Thus every one of $p,q$ has to take the side of its active anchor. Indeed the second crossing at $111$ must reach $A$, and if it also reaches $B$ the entire layer is impossible. Otherwise it contains a private gap anchored in $A$. The other private gap, if separate, also has an active anchor by nonsingularity. This proves $b_i\le2$, since all words of the layer are blocked globally.

Suppose $b_i=4$. Then $000$ is allowed, and the four words with $z=1$ have distinct unique blockers, each permitting the other three words. Consider a blocker of $011$. By $001,111$, one crossing state has $q$ as its sole side-1 contact and a second has $p$ as its sole side-0 contact. These cannot be the same state, since then it would equal $\{p,q\}$ and the other crossing would persist at $101$ as well. Thus $q$ has a nonempty $A$ anchor. If $z$ were separate from $p$ it would have a $B$ anchor and no $A$ contact, by the crossing count at $011$. This would block $000$ together with the state of $p$, which would also need a $B$ anchor. So $p,z$ are together. The blocker of $101$ gives $q,z$ together with $p$ anchored in $A$. Both survive the admission of $111$, where they give incompatible quartets on $p,q,z$ and the exterior marker. Hence $b_i=b_j=3$, so that $110$ is blocked for each binary.

#### Two opposed blockers

Use $I=A\cup P_i,\ J=S\cup P_j,\ C=Y\setminus(A\cup S)$ as in Part J. Both $I+z,J+z$ are allowed. The case $C=\varnothing$ is excluded by the gluing at $z$ there. In a blocker $T$ of $I$ alone, there is a state $Z$ joining $z$ to a nonempty subset of $I$, and a state $M$ linking $I$ to $C$, avoiding $J$. Indeed $M$ is the unique remaining crossing at $I+z$ and $Z$ already crosses at $J+z$. Thus every other block is confined to one of $I,J,C$.

We check that $Z,M$ each contain one member of $P_i$, even for a four-block column. At least two words with $z=1$ have to be permitted by $T$, since $b_i=3$ and each word is blocked. If $Z$ meets $A$, it crosses throughout the layer. Hence $M$ must miss $A$ and contain at least one private gap, necessarily set to 1. If the other private gap were in $M$ or a pure $I$ block its assignment would also be fixed, impossible. If $Z$ misses $A$, it contains a private gap. Unless the other lies in $M$, the latter crosses the active binary, forcing that other private gap if in a pure $I$ block. If both are in $Z$, only $111$ can be permitted. This proves the claim.

Take an opposed blocker $U$ of $J$ alone with corresponding $Z',M'$. It is different, since $T$ permits $J$ alone. We may suppose $U$ is ternary. Its third block $R'$ contains both $P_i$ labels and all its active $I$ labels. Every $U$-active label of $C$ lies in $M'$. If the $P_j$ labels are together in a block of $T$, the five labels of $X$ already give the six-vertex path of Part J. If they are separate, the five edges on $X$ give two paths, one of length four through $M,R',Z,Z'$ and the block on the private $j$ gap of $Z'$, the other of length one at $M'$. No edge between $M,M'$ is possible. It would close a cycle in the first case, or give a connected tree with a degree-two vertex in the second.

It follows that $U$ spends at least one gap on the $C$ contact of $M$. The case with both $P_j$ labels together is impossible. For a ternary $T$ we already have a connected path on all six vertices. For a four-block $T$ its extra block cannot consist of the at most one remaining gap of $U$, so a sixth contact gives the same contradiction.

Thus $T$ has four blocks. Besides $Z,M$ it has two blocks in $J$, each with a private $j$ gap and a nonempty $S$ anchor. At least one of $Z,M$ meets $A$, since $|A|\ge2$ and $T$ has just one gap. Therefore $T$ permits at most two words with $z=1$ for $i$. If $Z$ reaches $A$, the gap in $M$ must take value 1. If $M$ reaches $A$, the gap in $Z$ must take value 1. Thus the omission of $T$ contributes to $b_i$. Similarly $U$ spends at least one gap off $S$, so $Z'$ or $M'$ meets $S$. Among words with $z=1$ for $j$ it permits at most two, one of which must be $111$ since two admissions retaining $U$ are needed. But $T$ blocks that word by its two $S$ anchors. The omission of $T$ would have to contribute also to $b_j$. This is impossible. The two sets of three joint omissions counted by $b_i,b_j$ cover all six joint omissions by disjointness of the outer sides, hence are disjoint.

### Constant cases

When both binaries are constant on $Y$, the matching and crossing argument of Part J gives a coordinate $T$ with the exact pairs $p,z$ and $r,s$, and $U$ with $r,z$ and $p,q$, where $P_i=\{p,q\}, P_j=\{r,s\}$. Here are the details relevant to the arity. In a coordinate separating $p,q$, if neither separating block reaches $Y$, at least one is its label with $z$ by exclusion of the matching. If the other contains just one of $r,s$ besides its label, the remaining $r$ or $s$ must be with a $Y$ contact, which would cross $i$ and force that private $i$ gap. When one separating block reaches $Y$, the other must again be its label with $z$, and $r,s$ agree as in Part J. The blocks on the opposite pairs in $T,U$ are disjoint by the four intersections and therefore exact, by the crossing with the remaining $q,s$ respectively. Now the five labels of $X$ give a five-edge path. An additional common active $Y$ contact gives a cycle or a connected non-star tree with a degree-two vertex, impossible.

#### The remaining adjacent corners

Let $i$ have blocks $R=\{r,s\}$ and $Y$, denoted 0 and 1. Column $j$ varies on $Y$ and groups $p,q$. Put $G=R\cup\{z\}$. Use Part J, “Separators of $R$” and “The word $110$ must be allowed”. Every separator $V$ of $R$ has

$$
\{r,z\},\qquad\{s\}\cup K
$$

up to names, with $p,q$ together if $K$ meets $Y$. The same proof works with a fourth block. Indeed if $110$ is blocked and its unique separator exception occurs, the two crossing states are still the ones in Part J, as $G$ is covered by them and the only exterior contacts are the respective private gaps. If the pair $s+K$ is $s+p$, the remaining $q$ block necessarily reaches $Y$. In the two-coordinate test every coordinate has at most two states on $G$ by the separator form or the grouping of $R$. This gives the same conflict bound. Thus $110$ is allowed.

Each coordinate splitting $G$ has an exact pair there and the third label with exterior contacts. At least two pair types occur. Two coordinates using different pairs cannot together admit $110$, since they give different quartets with the exterior marker. In their active incidence forest the three labels of $G$ give a three-edge path, with both pair vertices already of degree two. An exterior label active in both cannot meet both single-label blocks by acyclicity. There is at most one distinct exterior contact for two ternaries and at most two if one has four blocks. Otherwise we have a connected tree containing one of the indicated degree-two vertices.

#### A separator must reach $Y$

First exclude $K=\{p\}$, up to names. Take a coordinate $W$ using a different pair in $G$. In $V$ the $q$ block has a $Y$ contact. The exterior incidences of $p,q$ are distinct and therefore exhaust the two possibilities. Consequently all jointly active $Y$ labels belong to the $q$ block of *each* coordinate.

Column $W$ must have pair $r,s$. Indeed if its pair were $s,z$, its block on $r$ could not contain $p$ by acyclicity. If this block reaches $Y$ the other two $i$ gaps $p,q$ would have to be together either within that block or as a pure pair, both impossible. Otherwise it is $r,q$, which is also impossible by the common $Y$ contacts. Thus the single $z$ in $W$ has an exterior contact and is separate from $p$. Its block meets $Y$, since even if it contains $q$ the latter has a $Y$ contact. The $p$ block likewise meets $Y$, since its only possible companion outside $Y$ is $q$. Hence $W$ blocks $000,010$.

In the five omissions retaining $i,V,W$, $V$ permits only $000,010,011,110$, and $110$ cannot occur with the different pair types. Thus these five have $011$ only. In the omission of $W$, the private bounds now require $p$ on side 1 and $q$ on side 0. Column $V$ forbids this.

Next suppose $K=\{p,q\}$. Again choose $W$ with a different pair. It groups $p,q$, since otherwise their two distinct contacts would leave none for a common active $Y$ label. Their $W$ block misses $G$ by acyclicity. Hence $W$ blocks $010,100$, by the split of this pair and the single $G$ label reaching $Y$. Column $V$ with $z=1$ requires $001$. Thus the five omissions retaining $i,V,W$ allow only $000,001$. The omissions of $V,W$ must each place both private gaps on side 1, and each admits $110$. Here we use that $111$ converts to $110$ by gluing at $z$, since in $j$ both $r,s$ are gaps. In particular every other coordinate groups $G$, since it must permit both displayed pair types in these two omissions.

There is an omission $d$ denying $z$ on side 0 by the shared merger bound. This retains $V,W$ and admits only $001$. Every retained coordinate groups $p,q$ by the opposite words $001,110$, so $d$ is their unique separating coordinate. It groups $G$. Deleting either $p$ or $q$ forces the other to 0 and $z$ to 1, since the deleted leaf can be restored beside the other in the omission of $d$. But the block on $G$ crosses that cut even after either deletion. At least one of $p,q$ is outside this block. It is with a $Y$ label, so deleting the other leaves a second crossing. This excludes the case and proves that $K$ meets $Y$ for every separator of $R$.

#### The unique missing separator

An omission $d$ denying $z$ on side 0 must now omit every separator of $R$, since the blocks $r,z$ and $s+K$ otherwise both cross. There is a unique such separator $V=d$, and it groups $p,q$. The opposite word $001$ cannot be admitted since some retained coordinate distinguishes $p,q$, and $111$ converts to $110$. Thus the omission admits $011$ up to names.

Any coordinate splitting $G$ with pair $R$ also groups $p,q$. Otherwise these labels would exhaust the two possible exterior incidences with $V$, requiring every jointly active $Y$ label to have the $V$ value of $p,q$. This value cannot be a pure pair. Hence $p,q$ are in the block $s+K$ of $V$. If $V$ is ternary the other coordinate has four blocks and just one gap, too few to hide the remaining $V$ block. If $V$ has four blocks two further blocks would have to be hidden by two gaps. Both are impossible.

Consequently some retained coordinate $U$ separating $p,q$ groups $G$. Its $G$ block crosses $011$, so it contains $p$ and has no $Y$ contact by the private crossing rule at $q$. Its second block is $q+Q$ with $Q$ a nonempty subset of $Y$. Some retained coordinate $W$ separates $p,z$, since otherwise restoring $z$ beside $p$ gives side 0 for $z$. As in Part J this requires the blocks

$$
R,\qquad z+Z,\qquad \{p,q\}+P,
$$

where $\varnothing\ne Z\subseteq Y$ and $P\subseteq Y$.

In fact $P\ne\varnothing$. Suppose otherwise. The $V,W$ exterior incidences include one on $p,q$ and at least one more on $Y$. Thus one of $V,W$ has four blocks and $U$ is ternary. The $U,W$ incidences on $X$ already join the first $U$ block to all three indicated $W$ blocks and its second to the pair $p,q$. A member of $Z$ active in $U$ can only be in its third block, by acyclicity. If $W$ is ternary, any such contact gives a connected tree with a degree-two vertex, yet $Z$ then contains every $W$-active $Y$ label. If $W$ has four blocks the two sets $Z$ and its fourth block partition its active $Y$ labels. Exactly one is entirely hidden by the gaps of $V$, by the two-contact bound with $V$. Each therefore meets $U$, by gap privacy on the hidden set and by size on the other. This gives a six-edge tree with a degree-two vertex, again impossible.

Now in every omission retaining $i$ except that of $V$, the label $z$ can take side 0. If $W$ is present its $z$ block then crosses, so $p,q$ must be on side 1 by $P\ne\varnothing$. Together with $011$ omitting $V$, this gives at least six admissions of $q$ on side 1, a contradiction.

### The diagonal without a degree assumption

The names are $i=A+r\mid B+s,\ j=A+p\mid B+q$, with both $A,B$ nonempty. Use $N=A+p+r\mid B+q+s$, omitting $z$, and the two completions $N_t$. Both are blocked by the mixed-word result. As in Part J, in a joint display that cannot use $N_t$ the two possible orders along the path from $A$ to $B$ are

* $+$ with the $i$ cut before the $j$ cut and $p,s$ strictly between them,
* $-$ with the $j$ cut before the $i$ cut and $r,q$ strictly between them.

Here “between” refers to the projection of a leaf onto that path. The only other possible label between the two cuts is $z$.

Suppose a coordinate $T$ has two crossing blocks of $N$ even before assigning $z$. As in the first paragraph of the two-crossing test in Part J, all four separate changes of a private binary label from $N$ are possible with $T$, ignoring $z$. This uses both orders or, if only one order occurs, the five-omission bound in the omissions of the two binaries. The crossing blocks must therefore be pairs matching $p,r$ to $q,s$, with at most $z$ added. We give a direct argument on the middle of the path, allowing arbitrary further blocks.

#### Pairs $p,s$ and $r,q$

In order $+$, the path from $r$ to $q$ runs through the middle. The path between $p,s$ avoids it. Thus $p,s$ must lie in a single branch off the middle. This branch can have only $p,s$ and possibly $z$. If $z$ belongs to any block of $T$ other than the block on $p,s$, it must have another contact outside this branch. If $z$ is inside, its path to the exterior avoids the $p,s$ path, so the induced quartet is $ps\mid z,\text{exterior}$. In either case $p,s$ are a pendant pair, excluded by retaining one coordinate distinguishing them. All five members of $X$ are active in every coordinate, so a coordinate separating a pendant pair would have intersecting hulls.

If $z$ belongs to the block on $p,s$, all three lie in this branch since their hull avoids the $r,q$ path. Retain two coordinates splitting this triple into different pair types, available by signature distinctness. In detail, if a separating coordinate has three distinct blocks on the triple it already forbids the pendant triple. Otherwise every splitting coordinate has one exact pair there and the single with an exterior contact. The same pair throughout would violate distinctness, while two different pairs force incompatible quartets with the exterior marker.

Use the symmetric test in order $-$ with $r,q$. At most one of the two tests requires two coordinates. Thus retaining the two binaries, $T$ and at most three further coordinates excludes both orders, impossible.

#### Pairs $p,q$ and $r,s$

Whenever $T$ is present, the two gaps $p,q$ must be together in $i$ because the $r,s$ path already spans its cut. The same holds for $r,s$ in $j$. In the omission of $T$ both binaries are present, and putting $p$ on 1 and $q$ on 0 would cross both blocks of $j$. Hence in **every** omission retaining $i$, putting $q$ on 0 implies $p$ on 0 and putting $p$ on 1 implies $q$ on 1. Thus there are at least two omissions with both gaps on each side, by the private bounds. In particular every single other coordinate must permit both aligned placements in $i$ ignoring $z$, and likewise in $j$.

There is a coordinate $U$ separating both pairs. Otherwise choose one separating $p,q$, another separating $r,s$. In the first, $r,s$ cross $i$, so one of $p,q$ must be paired with $z$ alone, the other joining $r,s$. The second has the analogous form interchanging pairs. These columns give four intersections via $z$, its two partners and either remaining private label.

In $U$, $p,s$ are separate. Otherwise the state containing $p,s$ crosses the $i$ cut with $p,q$ on 0 and the $j$ cut with $r,s$ on 1. Thus the state on $q$ avoids $B$, and that on $r$ avoids $A$. They are distinct, since $ps\mid qr$ would conflict with $T$. Nor can the state on $q$ meet $A$. It would cross $j$ and force the private gap $s$ through $p$. Similarly the state on $r$ cannot meet $B$. Each would need $z$ as partner, impossible. By symmetry $q,r$ are separate as well.

Consider order $+$ retaining $T,U$, on a binary refinement. Along the middle of the path the projection of $s$ must be strictly before that of $p$, since the $r,s$ and $p,q$ paths are disjoint. If the state of $p$ in $U$ reaches left of the middle, its hull uses the projection of $s$. Then the $U$ block of $s$ is confined to its pendant branch, where only $z$ can join it. This forces an exact pair $s,z$ in $U$ and a pendant pair there. Likewise a contact of $s$ to the right forces $p,z$ as a block of $U$ and a pendant pair.

If neither occurs, $p$ cannot reach $B$ in $U$. Such a block would cross $j$, with $r,s$ both outside it since $r$ is to the left. These two labels, separated by $U$, would each need $z$ as partner in a block of $j$ gaps. Similarly $s$ cannot reach $A$. Now $p,s$ are separate with neither having an exterior contact, again impossible. This proves that the order needs a pendant pair containing $z$ which is an exact block of $U$. The same proof applies to the other order.

There can be at most one such block in $U$. If present retain a coordinate separating it, possible by signature distinctness. Together with $T,U,i,j$ this excludes both orders. Thus no coordinate has two crossings of $N$.

#### Finishing the diagonal

Use the extreme and middle positions and loss of the last blocker exactly as in Part J with the following details about arity. In a blocker of $N_0$ besides its unique crossing $C$ of $N$ there is one state $Z$ joining $z$ to the side $B+q+s$. In order $+$ putting $z$ on 0 in both cuts, $p$ is the sole side-0 contact of $C$, and $s$ the sole side-1 contact of $C$ or $Z$. Thus $r$ is in a pure state with an $A$ neighbor. If $s$ is the sole side-1 contact of $Z$, then $C$ connects $p$ to $B$ or $q$, crossing $j$ and forcing $r$, impossible. So $C=\{p,s\}$, and the opposite order would cross both this state and the one on $r$ in $j$. This proves the extreme rule with any number of pure states.

In the middle-position test the same argument as in Part J requires both $p,r$ to lie in $C$. Indeed moving either of them from any separate pure state would create a second crossing in the indicated change from $N_1$. The two blockers again yield the four intersections. Losing the last blocker uses just a private neighbor move and the extreme rule. This excludes the diagonal and finishes the four-block profile.

## Two binary columns with two common gaps at sixteen labels

Work in the eight-column minimum of [M](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md). The binary columns $i,j$ have gaps $p,x,y$ and $q,x,y$, respectively. All six other columns are ternaries with two private gaps each. Write $Y$ for those twelve gap labels. A full cut is allowed if no column has two blocks crossing it. We use the five-admission bound at a private gap, the six-admission bound at a shared gap and the private adjacent move of [M §2](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#2-placements-of-two-private-gaps).

### The four complete signatures

The labels $p,q,x,y$ have distinct signatures in the ternaries. For any pair except $p,q$ this follows by deleting a common binary gap and restoring it beside the other member. For $p,q$, if they have the same signature, [the weak test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#weak-passage-at-sixteen-taxa) gives the passing assignment of $p$ toward $q$. Take a retaining omission denying that assignment. Use the projection of [Part B](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-restriction-on-two-different-owners) from $p$ to $q$. The other binary is necessary. Between or outside the two principal edges every required connection without a direct contact needs two distinct endpoint labels other than $p,q$, each active in one binary and a gap of the other. Here neither $x$ nor $y$ is active in either binary, so all three connections are direct. This gives a weak conflict, impossible.

### Orientation of the binaries

Both blocks of each binary meet $Y$, since there is only one active label outside $Y$ in each. If three corners occur on $Y$, the two blocks meeting just one other block there are disjoint. Each of $p,q$ belongs in its active binary to the block meeting both opposite blocks. Otherwise placing that label on one of the two sides in its gap column gives four intersections, forcing the other side in six omissions.

If only two corners occur, the binaries give the same split on $Y$. The placements of $p,q$ in the respective opposite columns must be on opposite sides of it. Indeed suppose both are in the blocks at the first side. Take a joint omission requiring $p$ on the second side in $i$, possible by the private bound. On the path from the first side to the second the edge of $i$ must precede the edge of $j$, since $p$ is on the first side of $j$. Then $q$ is on the first side of $j$ too, so that edge itself serves for $i$, contradicting the required placement.

In either case the binaries thus have the form

$$
i=A\mid B,\qquad B=D\cup E\cup\{q\},\qquad j=E\mid L,\qquad L=D\cup A\cup\{p\},
$$

where $Y=A\sqcup D\sqcup E$ and $D$ may be empty. Each of $A,E$ has at least two labels. Call $A,E$ the outer sides of $i,j$ and use bit zero for each. In any joint display their completed outer sides may be taken disjoint. If the outer sides overlap, compatibility requires their union to cover all labels. Then $D$ is empty, and $p,q$ already lie on their respective outer sides in $i,j$, so either cut can serve for both columns.

### A shared gap cannot be pinned on an outer side

Suppose a ternary $T$ has a block meeting $A,B$ and a different block containing $x$ and a member of $A$. Use three active witnesses in $T$, the two crossing contacts and this last member of $A$. In every display retaining $i,T$, the separating edge of $i$ puts $x$ in $A$. If $j$ is retained, also merge $x$ into $L$. This can be done simultaneously because the path from $x$ to a member of $A$ stays on the outer side of $i$, away from the entire $E$ hull. The same forcing persists on deleting any one label other than $x$ or the three witnesses, retaining block names even for singleton restrictions.

Drop $T$ and impose both mergers to form seven columns $H$. They are incompatible. Otherwise the weaker merger only in $i$ would give a strengthened eight-column family displaying on every seven columns, contrary to state minimality. Every six of $H$ display by this forcing except possibly the omission of $i$.

Suppose $H-i$ fails. Every five display, so in a taxon-minimal incompatible restriction $K$ the singleton cover applies, and every column retains at least two blocks. Only the three witnesses can disappear. Indeed deletion of $x$ removes the change, and on any other deletion outside the three witnesses the original display still permits the merger in $j$ by way of $i,T$. Thus at least thirteen labels survive. The two private gaps of $T$, together with $p,x$, survive uncovered and each costs a lost block. In the notation of [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#transferring-the-split-and-incidence-bounds-to-sixteen-labels) we get

$$
E(K)\le5-4=1,\qquad E(K)+e(K)\le29-12-16=1.
$$

Every potential discarded witness has a gap in the six columns, since it is active in $i,T$ and is not $x$. These bounds contradict the all-binary and single-ternary results there. Thus $H-i$ displays too.

Now take a taxon-minimal incompatible restriction of $H$. Again only the three witnesses may disappear. The gaps of $T$ and $x$ survive uncovered, giving

$$
E(K)\le5-3=2,\qquad E(K)+e(K)\le33-14-16=3.
$$

This contradicts the [result for seven columns](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#result-for-seven-columns). The same proof works with $y$, or with the binaries interchanged.

In particular if a ternary block crosses $i$, any other block meeting $A$ avoids **all three** gaps of $i$. For $p$ this is the private-merger bound.

### Links at a binary

A ternary $T$ cannot have the two sides of $i$ linking two different pairs of its blocks. Acyclicity would give one crossing block and one leaf for each side in their incidence tree. The leaf on the $A$ side contains no gap of $i$, by the preceding result. The repeated-edge version of [Two active binary links](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#two-active-binary-links) now applies. Consequently each ternary is constant where active on $A$ or on $B$, possibly both. If it splits both, the two links are either different as just excluded, or identical, giving four intersections. The same applies to $j$.

### Placement moves

Write words in the order $p,x,y$ for the completions of $i$. In an omission retaining $i$, we can always change $p$ when the new word is allowed in the retained family. A shared gap on side zero may also be moved to one, or exchanged with $p$ on side one, when the resulting word is allowed in the retained family. Indeed merge this gap into $L$ in $j$ beforehand if present. Its side contains no $E$ label. The merger permits the starting display and creates no blockage on changing the word, since $E$ stays on side one. The private moves of [M §2](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#2-placements-of-two-private-gaps) now apply, including the mixed exchange with the third gap fixed. In that exchange the two markings of $j$ agree as required since $p$ and the moved gap are together in $L$.

No two words differing only at $p$ are globally allowed by adjacent gluing at the private label. Nor are two opposite words other than $000,111$ globally allowed, by the two-crossing count of [M §7](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#7-the-placement-cube-for-three-private-gaps) applied to the six ternaries. They would force the two coordinates kept together in both words to agree in every ternary. At least one word is globally allowed by the eight-word counting argument there, which needs no privacy. All blockers are ternaries because $E$ stays on one side.

In particular $011$ is blocked. Otherwise any admission with $p$ on side one converts to $011$ except possibly $100$. The latter is its blocked opposite, with at most one admission. Yet at least two omissions require $p$ on side one by the private bound.

### An inward assignment forced at a crossing

A ternary crossing $i$ cannot force both $x,y$ into $B$ by putting each with a $B$ label off the crossing block. Indeed in the six omissions retaining $i,T$, either $011$ or $111$ must then occur. The former is blocked, hence $111$ is globally allowed and occurs in all six by moving $p$, a contradiction.

Suppose $T$ has a crossing block $C$ and a different block $X$ containing $x$ and a $B$ label. Then the omission of $T$ alone must deny $x$ in $B$, by the shared merger bound. Name the gaps of $T$ as $u,v$. Delete $T$ and impose $x$ in $B$ in $i$, giving a seven-column obstruction $H$. Every six display by the forcing, and display of $H$ would contradict state minimality. In an incompatible restriction only three labels can be lost, one witness each of $C\cap A,C\cap B,X\cap B$. This follows as in the outer-side proof by single-label deletions. A witness can be lost only when its indicated intersection is a singleton, since we may choose witnesses arbitrarily.

At least two witnesses must be lost on passing to a minimal restriction. Here and below we can choose the restriction by applying the component argument below first at $u$, then at $v$. Each of these is uncovered and cannot be lost. In a current incompatible restriction the graph of blocks avoiding the chosen uncovered label is disconnected by [M §1](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#1-the-graph-at-a-private-gap). Some component together with the chosen label stays incompatible. Only that label can newly become a singleton. This proves the two-deletion requirement. If only two witnesses can be lost, they are lost one at each step. Each discarded label agrees, wherever active, with its corresponding uncovered label throughout $H$. Indeed every block containing the discarded label at its step must contain the chosen label, and the discard could not have become a singleton at the previous step. In particular each discard lies on the same binary side as its mate in $i$.

Suppose first that every block of $T$ has an active contact with $i$. Both $p,y$ must lie in $C$ by the private, outer and simultaneous forcing exclusions. The third block $W$ cannot meet $A$, since $X$ already meets $B$ and there cannot be two active links. So $A$ meets only $C$. Neither $u$ nor $v$ is in $A$. Indeed the four active contacts of $T,i$ saturate their incidence tree, so a gap in $A$ would be assigned to $C$ in six omissions, as in [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#connected-ternary-pairs-at-sixteen-labels). Thus $C\cap A=A$ is repeated. The two necessary discards give precisely

$$
C=A\cup\{p,y,b\},\qquad X=\{x,c\},\qquad W=B\setminus\{b,c,u,v\}
$$

with $b,c,u,v$ distinct in $B$, matched as $b,u$ and $c,v$ on renaming. In a display after deleting $b$, the edge of $i$ must put $x$ in $A$, since $H-b$ fails. The block $X$ now crosses so $p,y$ also lie on the $A$ side. Restoring $b$ beside $u$ with $T$ omitted preserves all the other columns and this edge. **Thus the omission of $T$ admits $000$.**

If a block has no active contact with $i$, it must be $\{p,y\}$. Here $C\cap A$ must be a singleton unless $C\cap B,X\cap B$ are both singletons. Thus either $|A|\le3$ or $|B|\le4$.

### A mixed exchange of the two shared gaps

In an omission retaining $i$ and admitting $010$, if both $001$ and $111$ are allowed in the retained columns, then the omission admits a word putting $y$ on side one. This statement also holds with $x,y$ interchanged.

Suppose otherwise. Then some retained ternary $U$ blocks $011$, since otherwise we can move $y$ to side one. For each retained ternary separating $x,y$, the other labels in their blocks must all lie on the same side of $A+p\mid B$, by the two allowed mixed words. Each other block is local. A ternary grouping them has every other block local too. Thus a blocker $U$ of $011$ must separate them with both anchors in $A+p$. Its three blocks are

$$
P=A_1\cup\{p,z\},\qquad K=A_2\cup\{z'\},\qquad H=B',
$$

where $\{z,z'\}=\{x,y\}$, $A_1$ may be empty, $A_2\ne\varnothing$, and primes on sides such as $B'$ mean the labels active in the indicated column.

There is also a retained ternary $V$ separating $x,y$ with both anchors in $B$, and $j$ is retained with $D\ne\varnothing$. Indeed the marked tables of the two mixed words agree for the ternaries, naming the marker by the missing label in each piece as in [M §2](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#2-placements-of-two-private-gaps). The marking on $A+p$ is unconstrained by $j$, and so is that on $B$ if $D$ is empty. Otherwise $j$ in the old $B$ marking joins the marker to $D$, disjoint from $E$, with $x$ free. If there is no such $V$, the marker and $x$ are together in every ternary in this marking. Replace $x$ by a copy beside the marker. The marking can now use either of this pair as the marker in $j$, giving the desired exchange.

Write the blocks of $V$ as

$$
R=A'\cup\{p\},\qquad S=B_1\cup\{z\},\qquad N=B_2\cup\{z'\},
$$

where $B_1,B_2$ are nonempty. In the active incidence graph of $U,V$ there are edges $PR,PS,KN$, and $H$ meets $S$ or $N$ via $q$. Five edges are impossible by [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#connected-ternary-pairs-at-sixteen-labels), since $P$ has degree two. Thus every label of $A_2$ is a gap of $V$, and one of $B_1,B_2$ consists of gaps of $U$. In particular $U$ has a gap in $B$.

In fact $U$ has **only one** gap in $B$ if $A_1$ is empty, since $R$ needs a label of $A$ which must then be a gap of $U$. In this case, writing $b$ for the gap in $B$, one of $B_1,B_2$ is $\{b\}$. Since $H$ meets $E$, it cannot meet $D$, or $P,K$ would force both shared gaps inward in $j$. Thus $D=\{b\}$ and $H=E\cup\{q\}$. Neither $U$ nor $V$ can block $011$ in $j$, the cut isolating $H$. Any blocker $W$ must split $H$. It must keep each of $P,K$ together on their active labels. Indeed $H$ has degree at least two in the active incidence with $W$, the other two vertices have positive degree via $z,z'$, and five edges would require a double star. Both $z,z'$ are therefore in $W$-blocks meeting $L$, by $p$ and by the nonempty set $A_2$ of private gaps of $V$. If $W$ splits $E$, it is constant on $L$ where active, so there is only one possible crossing of the cut isolating $H$. Otherwise a blockage requires one block from $E$ and a different one from $q$, each meeting $L$. This violates the private forcing bound at $q$. This proves the asserted exchange **whenever $111$ is also allowed in the omission**, since it then requires $A_1$ empty.

#### The obstruction at $E+q$

The last argument will be used in the following form. Suppose $U$ has a block $H=E\cup\{q\}$ and its remaining two blocks contain $x,y$, one in each. Suppose each of the latter blocks contains either $p$ or a gap of a specified other ternary $V$ belonging to $L$, and $V$ does not split $H$. This is impossible. Indeed any blocker of $011$ in $j$ differs from $U,V$, splits $H$ and hence keeps the other two blocks together where active. This puts both shared gaps with $L$ contacts, giving the same contradiction as above.

### Crossings with two different pairs

There cannot be two ternaries $U,V$ crossing $i$ on active labels with respective blocks

$$
P=\{p,x\},\qquad Q=\{p,y\}.
$$

Write $Y_0$ for the $U$-block on $y$, $X_0$ for the $V$-block on $x$. Three incidences are $PQ,PX_0,Y_0Q$. Five are impossible since $P$ has degree two. There is one more incidence via $q$, necessarily different from $Y_0X_0$ by acyclicity. Thus all labels in $Y$ active in both ternaries belong to their respective $q$-blocks. There are eight such labels.

First suppose that in one of the two ternaries the block of the unpaired shared label misses $q$ and does not cross $i$. Name this block $Y_0$ in $U$. It consists of $y$ and one or both gaps of $V$, on the $B$ side by absence of outer forcing. The crossing block $Z$ of $U$ contains $q$ and all eight common labels. By the two-deletion requirement for forcing $y$, we have $Y_0=\{y,b\}$ with $b\in B$ a gap of $V$, and either $Z\cap B=\{q\}$ or $Z\cap A=\{a\}$. Write $R$ for the $q$-block of $V$ and $S$ for the remaining block besides $Q,R$.

* If $Z\cap B=\{q\}$, the gaps $u,v$ of $U$ are in $B$, with $u$ matched to $q$. Thus $u\in R$ and $S=\{v,x\}$, since its only possible labels are $v,x$. The crossing block $R$ meets both sides repeatedly, on $B$ via $q,u$. Its forcing of $x$ cannot have two deletions.
* If $Z\cap A=\{a\}$, the gaps $u,v$ of $U$ are matched to $a,b$ respectively, so $A=\{a,u\}$, $v\in B$. If $a$ is active in $V$, then both $a,u\in R$, again giving $S=\{v,x\}$ and a crossing block $R$ repeated on each side. Thus $a$ is a gap of $V$. In this case $u\notin R$. Otherwise the homogeneous pair $a,u$ with respective owners $V,U$ would have intersecting opposite blocks $R,Z$ via $q$. As in [the eight-ternary proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#eight-ternaries-at-sixteen-labels), in every omission one could put the pair as a cherry at the median of $a,u,q$, violating the full-split bound. Thus $u\in S$. The crossing of $V$ must use $S$, so $v\in S$ too. If $v\in E$, this crossing also crosses $j$ while $q$ in $R$ has other active $j$ contacts, impossible by private forcing. Thus $v\in D$ and $b\in D$ by the matching in $j$. But $Z$ now meets $A,E$, and $P,Y_0$ would force both shared gaps inward in $j$.

It remains that any block $Y_0$ or $X_0$ missing $q$ crosses $i$. At least one misses $q$, say $Y_0$. Thus $Y_0=\{a,b,y\}$ with $a\in A,b\in B$ the two gaps of $V$. The remaining block $Z$ of $U$ contains $q$ and the eight common labels, all in $B$. Again write $R,S$ for the other two blocks of $V$ besides $Q$, with $q\in R$.

If $R$ crosses $i$, it uses at least one $U$-gap in $A$. Thus $S$ can only be the other $U$-gap with $x$, contrary to the remaining case. Hence $S$ crosses $i$ using the two gaps $u\in A,v\in B$ of $U$. Neither $b$ nor $v$ can lie in $E$, or a crossing of $j$ would pin $q$ via $Z$ or $R$. Now $Z$ contains all of $E$. It cannot meet $D$, since this would force both shared gaps inward in $j$ via $P,Y_0$. Consequently $Z=E\cup\{q\}$ and $V$ keeps it together in $R$. The obstruction at $E+q$ applies with $p$ and $a$, proving the claim.

### When $111$ is globally allowed

First, neither $001$ nor $010$ can be globally allowed. Suppose $001$ is. In any omission denying $y$ on side one, $000$ converts to $001$ by moving $y$, and $100$ converts by exchanging $p,y$. The word $110$ converts to $111$. The remaining possibility $010$ is excluded by [the shared exchange](#a-mixed-exchange-of-the-two-shared-gaps). This contradicts the shared merger bound.

#### An aligned exception

Suppose an omission $U$ retaining $i$ admits $010$ but not $111$. Assume at least five omissions admit $111$, or four do with some other omission denying $111$ an anchor column in the following test. Then $U$ is the unique ternary separating $p,y$, and a retained ternary has a block $\{p,y\}$ with another block meeting both $A$ and $B+x$.

Use the aligned test of [M §§3,8](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#3-a-test-on-the-two-marked-sides) for $p,y$ with $x$ fixed in $B$, on the columns outside $i,U$. These columns permit both aligned words. Formally include $j$ with $y$ in $L$. The starting display with $010$ permits this merger since $y$ is outside $B+x$. In the near marking on $B+x$ of any display with $111$, the original $L$ already contains $p$ and the exterior marker, so the pure states of $j$ avoid the marker median as required in the conflict test. Thus the necessary conflict exclusions are valid without assuming that the merger is already made there. Expansion with the formal merger suffices, and $j$ is not an anchor.

If two anchor types occur, each anchor column has at least two states on $A$ by the near $010$ display, hence at most three on $B+x$. A conflict on $B+x$ costs at most four columns, including a prescribed anchor. The stated admissions exclude it. The resulting absence of conflict implies at least two states on $B+x$ in each anchor column and hence at most three on $A$. The median merge on $A$ and expansion on $B+x$ give $111$. A sole separator type, or no anchors, gives $111$ by the gluing argument of [M §4](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#4-reduction-to-six-joint-columns). Thus only link anchors remain. Distinct signatures supply the unique separator $U$.

#### At least one of $000,100$ is allowed

Suppose both are blocked. The only possible admissions in omissions denying $111$ are $000,100,010,001$. Indeed $011,110,101$ convert to $111$. All four exceptional words are blocked. A blocker of $000$ blocks some weight-one word too, by keeping one outer witness for each of two crossings. Hence at most three exceptional omissions occur, and at least four admit $111$.

The aligned exception applies to every exceptional $010$ or $001$. For the extra anchor check when three omissions are exceptional, take the test at $010$. A nonanchor ternary keeps $p,y$ together with every other block local to $A\mid B+x$. If it blocks either of $100,001$, it blocks both, since a separate block must reach $B$ via $x$ on moving $x$ to side zero. A nonanchor blocking $000$ also blocks both weight-one words for the same reason. Among two other exceptional omissions admitting distinct words from $000,100,001$, one must therefore be an anchor. The test at $001$ is symmetric.

Two exceptional words $010,001$ cannot occur in the same omission. All retained ternaries would group $p,x,y$, leaving no link with block $\{p,y\}$. If both occur in distinct exceptional omissions $U,V$, the only possible link for the first test is $V$ and for the second is $U$, since all other ternaries group the triple. Thus $V$ has $\{p,y\}$ and $U$ has $\{p,x\}$. Both must cross $i$ on active labels. For example $V$ blocks $001$, where $p,y$ are split but $x$ is on the outer side. Its link across $A\mid B+x$ must reach $B$, or the other crossing would be impossible, since the third block is local to $A\mid B+x$ and avoids $x$ if the link uses $x$. This contradicts [the two different pairs](#crossings-with-two-different-pairs).

At least two omissions require $p$ on side zero. Thus after interchanging $x,y$, one omission $U$ admits $010$ alone and a different omission $T$ admits $000$ alone. The aligned exception gives $U$ as the unique separator of $p,y$. Both $000,111$ are allowed in $U$. It cannot use three different blocks for $p,x,y$, since each would need a further contact and the two cuts together allow just two crossings counted with multiplicity. Thus $x$ joins one of $p,y$. The other has a contact with $B$, since $U$ blocks $010$. Indeed if a third block met both $A,B$, the single member of the triple would already force another crossing at $000$ or $111$.

We construct the far $A$ marking for $111$ in the omission of $U$, using a display with $000$ in the omission of $T$. In the latter display, on the side $A+p+x+y$ the quartet of the three gaps and the exterior marker has $x$ paired with one of $p,y$, by $U$. Every other retained ternary $S$ grouping $p,y$ but separating $x$ therefore has no $B$ contact in its $x$-block. Such a contact would require the opposite quartet pairing $p,y$. Its $x$-block meets $A$, so its $p,y$ block cannot reach $A$ by allowance of $111$, or $B$ by allowance of $010$. It is precisely $\{p,y\}$. The remaining block is local to $A\mid B$. In the ternaries grouping the triple, every other block is local by allowance of $010$.

Consequently restricting this display to $A+x$, with $x$ as the marker, realizes the far $A$ marking for all those columns. Column $j$ imposes no condition there. Column $T$ also imposes none. Indeed $T$ blocks $000$ but allows $010$, so its $x$-block reaches $B$ and has no other contact with $A+p+y$, and a second block reaches $B$. Hence $T$ splits $B$ and is constant on $A$ where active. Finally use the far $B+x$ marking of $010$ in the omission of $U$. It expands to the near marking of $111$ because only the link anchor type occurs. This gives $111$ in the omission of $U$, a contradiction.

#### The pair $100,111$ is impossible

Suppose both words are allowed. The two compulsory omissions for $p$ on side zero must admit $010,001$ respectively, since $000$ converts to $100$, and $011$ to $111$. Each indicated word is blocked and occurs just in the one omission.

In the omission admitting $010$, exchanging $p,x$ to reach $100$ must fail. The mixed exchange test of [Part J](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#exchanging-a-collapsed-pair-with-another-label), applied with $y$ fixed on side zero, requires a retained ternary $V$ separating $p,x$ with both anchors in $B$. It also requires that $j$ be retained. The three blocks of $V$ must therefore be

$$
A'\cup\{y\},\qquad B_1\cup\{p\},\qquad B_2\cup\{x\}
$$

with all three contact sets nonempty. Indeed $010,100$ already have one crossing each in the last two blocks. This $V$ blocks $001$ and must be its omitted column. The symmetric test produces $U$ of the same form with $x,y$ interchanged, omitted at $010$.

Each other ternary allows $100,010,001,111$. It either groups the three gaps, or has the form

$$
A'\cup\{t\},\quad B',\quad \{p,x,y\}\setminus\{t\}, \qquad t\in\{p,x,y\}.
$$

Indeed three separate blocks would need further contacts, and either one of the weight-one words or $111$ would have two crossings. In a single and a pair, the single cannot meet $B$, since in either weight-one word splitting the pair it lies on side zero. The word moving the single alone then prevents the pair meeting $B$, and $111$ prevents it meeting $A$.

Now $111$ in $j$ is allowed. In $U,V$ the side $L$ is split, so $E$ is constant where active. The displayed form for other ternaries also keeps $E$ together. In a column grouping $p,x,y$, a blockage would require both the joint block and a different block on $q$ to meet $E$, or two active crossings of $j$, or an active crossing with $q$ in a different block on $E$. These are all impossible by the crossing and private forcing tests, since the joint block meets $L$. Moreover no ternary grouping $p,x,y$ can block $011$ in $j$. All three labels are in a block meeting $L$, so if $E$ is split, $L$ is constant and there is at most one crossing. Otherwise blocking requires a crossing from $E$ to $L$ and another from $q$ to $L$. Nor can the displayed form block $011$ in $j$, since it groups $E\cup\{q\}$ where active. Hence $U$ or $V$ must block it.

This also rules out $000$ in $j$. In $V$, for instance, that cut already has a crossing via $A'\cup\{y\}$. Its allowance would therefore require all of $E\cup\{q\}$ where active in the block on $x$, so $V$ could not supply the blockage. The same holds for $U$. By the preceding subsection applied to $j$, its word $100$ is therefore allowed. Its allowance in $V$ requires the precise form

$$
A'\cup\{y\},\quad D'\cup\{p,q\},\quad E'\cup\{x\},
$$

and likewise for $U$ with $x,y$ interchanged. In particular $U,V$ block the two respective mixed weight-one words in $j$ and are exactly the two distinguished ternaries for the argument applied to $j$.

Intersecting the descriptions of all other ternaries for $i,j$, they either group all four labels $p,q,x,y$ or have blocks

$$
A'\cup\{p\},\qquad E'\cup\{q\},\qquad\{x,y\},
$$

with every member of $D$ a gap. Indeed the two descriptions require either a joint triple or a bare pair in it, and the only possible bare pair common to both descriptions is $x,y$. A bare pair involving just one shared gap would make the other triple have three different blocks. Distinct signatures of $p,q$ require a ternary $T$ of the displayed form. Thus $|D|\le2$.

At least one of $A,E$ has at least five labels. Take it to be $A$, interchanging the binaries and the names of $U,V$ if needed. In the $010$ display omitting $U$, take $a\in A$ active in both $V,T$, which exists since they have just four gaps in total. On the outer side marked by $r$, the column $V$ requires the quartet $ay\mid pr$, whereas $T$ requires $ap\mid yr$. This contradiction proves the assertion.

We conclude that if $111$ is allowed then $000$ is allowed as well.

### The two binaries cannot both allow $111$

Suppose both do. Both therefore allow $000$. Any ternary separating $x,y$ must group $p$ with one and $q$ with one, by the two aligned words in each binary. They cannot choose the same one, say $x$. The block containing $p,q,x$ crosses $000$ in each binary. Thus the block of $y$ would have to get all additional labels from $A$ and also from $E$. Hence, up to exchange of $x,y$, the ternary contains $p,x$ together and $q,y$ together. Such a separator exists by distinct signatures.

Take a blocker $V$ of $011$ in $j$. It groups $x,y$. Indeed in a separator the two indicated blocks already cross $000$ in $i,j$ respectively, the $q,y$ block in $i$ and the $p,x$ block in $j$. Thus the $p,x$ block has no $E$ contact, the $q,y$ block has no $L$ contact, and the third block cannot cross $E\mid L$. This allows $011$ in $j$.

The precise possibilities for $V$ are

$$
(A'+p,\ D'+E',\ \{q,x,y\}),\qquad (A'+p,\ D'+q,\ E'+x+y).
$$

Here all $A',D',E'$ are nonempty active contacts. To see this, first let $q,x,y$ be together. There must be a separate link between $E,L$. Allowance of $000,111$ in $j$ leaves the triple alone. Its block already crosses $000$ in $i$, so the link must avoid $A,p$ and the remaining block on $p$ must avoid $B$. If $q$ is separate, then the two crossings at $011$ must be the $q$-block reaching $L$ and the $x,y$-block reaching $E$. A separate static crossing would require $q$ to have no other contact by the two aligned words. The $x,y$-block now crosses $000$ in $i$, so the $q$-block avoids $A,p$. The aligned words give exactly the second form. Likewise a blocker $U$ of $011$ in $i$ has one of the interchanged forms

$$
(E'+q,\ D'+A',\ \{p,x,y\}),\qquad (E'+q,\ D'+p,\ A'+x+y).
$$

In particular $U,V$ are distinct. Their active incidence has three different edges from $p,q,x$. Each of $A,D,E$ containing a label active in both gives a separate additional edge. This follows directly from either form, since no two of the three regions share a block in both columns. Five edges cannot occur. When there is a bare triple its degree is two, and with no bare triple all degrees are at most two. Thus at least two regions are covered by the four gaps of $U,V$. Each has an active label in each column, so both covered regions have exactly two labels and use up all four gaps. The third has eight labels.

Now take the separator $T$ of $x,y$ from the start of the proof. Each region has a label active in $T,U$, since it either has eight labels or has only gaps of $U,V$. In $T$ the $q,y$ block crosses $000$ in $i$, and $p,x$ crosses $000$ in $j$. Consequently all active $D$ labels belong to the third block. It cannot touch $A,E$, so the form of $T$ is $A'+p+x,\ E'+q+y,\ D'$. In the first form of $U$, the bare triple touches both of the first two blocks of $T$, the $E'+q$ block touches the second and $D'+A'$ touches the first and third. In the second form the same five incidences come from $A'+x+y,\ E'+q,\ D'+p$. Both violate the double-star condition.

### Neither binary can allow $111$

Suppose $i$ allows $111$, hence also $000$, while $j$ blocks $111$. The notation for a word below is relative to the binary under discussion.

#### The two blockers for $j$

Take a blocker $V$ of $011$ in $j$, the cut isolating $E+q$. Of the two crossing blocks at least one has all its other contacts in $D$, since otherwise both would cross $000$ in $i$. In particular $D\ne\varnothing$. This block cannot meet both $E$ and $q$. If so it would cross $j$ on active labels, and the second crossing of the cut would require either two active crossings or an outer forcing. The forms for $V$ are therefore

$$
(A'+p+\bar S,\ D'+E',\ q+S),\qquad (A'+p+\bar S,\ D'+q,\ E'+S),
$$

where $\varnothing\ne S\subseteq\{x,y\}$ and $\bar S=\{x,y\}\setminus S$. Indeed if the first identified block meets $E$, the other crossing must use $q$ with shared gaps alone by the outer and private forcing rules. If it meets $q$, the second crossing must use $E$ with shared gaps alone, by the private rule at $q$. This second crossing in each case occupies the one crossing of $000$ in $i$, so the block on $p$ avoids $B$. The contacts $D',E'$ are nonempty, and $A'$ can be empty only when $\bar S$ is nonempty.

A blocker $T$ of $111$ in $j$ cannot cross $j$ on active labels, again by the outer and private rules. There must be two different blocks meeting $E$ and meeting $\{q,x,y\}$, with all active $L$ contacts in the remaining block. Only one of the two can use a shared gap, since each such block crosses $000$ in $i$. The remaining block contains $p$, so it has no $D$ contact. Thus all of $D$ consists of gaps of $T$, giving a unique such $T$, distinct from $V$. Write its form as

$$
(A'+p+\bar Z,\ E_1+q,\ E_2+Z)
$$

with $\varnothing\ne Z\subseteq\{x,y\}$ and both $E_1,E_2$ nonempty.

The first form of $V$ with $S$ a singleton is impossible. It forces the complementary shared gap inward at $j$, via the three contacts $E',D',A'+p$. Since $|E|\ge2$, if $A'$ is empty the two gaps of $V$ are in $A$ and $E'$ is repeated. Otherwise $A'+p$ is repeated. Thus the two-deletion requirement forces exactly two singleton contacts, one being $D'$. Its member must be matched to a gap of $V$ on the same active sides in both binaries, hence in $D$. But all $D$ labels are private gaps of $T$.

Also $000$ must be blocked in $j$. Otherwise both binaries allow $000$. Applying the displayed forms for $V$ in both directions, the set $S$ must be the entire shared pair, since otherwise the block on $p$ contributes an additional crossing of $000$ in $j$. The same holds on interchanging $i,j$. Consequently the two blockers have precisely the forms $U,V$ of [the preceding section](#the-two-binaries-cannot-both-allow-111). Their incidence argument requires two entire regions covered by their gaps, of sizes $2,2$, the third of size eight. But $D$ is nonempty, has size at most two, and is covered by the gaps of the different column $T$, a contradiction.

#### Remaining placements in $j$

The following table lists the words allowed by one indicated ternary, from its displayed blocks, interchanging $x,y$ when appropriate.

| Column and set | Words |
|---|---|
| $T,\ Z=\{x,y\}$ | $000,100,010,001,011$ |
| $T,\ Z=\{x\}$ | $000,001,101,011$ |
| first $V,\ S=\{x,y\}$ | $000,111$ |
| second $V,\ S=\{x,y\}$ | $000,100,110,101,111$ |
| second $V,\ S=\{x\}$ | $001,100,101,111$ |

The first form of $V$ with the full pair would leave only $000$ in five omissions retaining $j,T,V$, impossible.

Suppose first that $V$ has the second form with the full pair. If $Z$ is also the full pair, the joint words are $000,100$, so $100$ must be globally allowed as $000$ is blocked. No omission retaining $V,j$ would then require $q$ on side zero, since the only available word on that side converts to $100$. Thus take $Z=\{x\}$. The joint words are $000,101$, forcing $101$ globally allowed and at least four admissions of it. In omissions retaining $j,T$, the only possibilities requiring $q$ on side zero are $000,011$, since $001$ converts to $101$. More generally $V$ alone allows just $000$ with $q$ on side zero. Thus the two compulsory omissions must be that of $V$, and that of a unique blocker $W$ of $000$, which admits $000$ alone. The omission of $V$ admits $011$ and denies $101$.

Apply [the aligned exception](#an-aligned-exception) to the two moving labels $q,y$ with $x$ fixed on the outer side, converting $000$ to $101$ in the omission of $W$. The proof there is unchanged. The starting placement allows the merger of $y$ into $B$ in $i$, and at the target near marking $B$ contains $q$ and the exterior marker. Column $V$ is an anchor and is omitted in an exception, so four target admissions suffice. There are opposite separator types $T,V$, since $T$ joins $q$ outward and $y$ inward, and $V$ does the reverse. This is impossible.

Finally take $V$ of the second form with $S=\{x\}$. The case $Z=\{y\}$ leaves no joint word. If $Z=\{x\}$, the joint words are $001,101$, so one is globally allowed. In the first case no omission retaining $T,j$ requires $q$ on side one, since its sole such word $101$ can change to $001$. In the second case no omission retaining $V,j$ requires side zero.

Thus $Z=\{x,y\}$ and the joint words are $001,100$. If $001$ were globally allowed, the only word $100$ placing $q$ on side one in $T$ could exchange $q,y$ to reach it. Thus $001$ is blocked, $100$ is globally allowed, and the two omissions requiring $q$ on side zero are those of $V$ and of a unique blocker $W$ of $001$. The latter omission admits $001$ alone. In the omission of $V$, the choices are $010,011$, since $000$ converts to $100$.

If $010$ occurs, the same failed mixed exchange as in [the pair $100,111$](#the-pair-100111-is-impossible) requires a retained ternary separating $q,x$ with anchors in $L$. It has form $E'+y,L_1+q,L_2+x$ and blocks $001$, so it is $W$. Since $000$ in $i$ is allowed, its $q$-block cannot meet $A,p$, already using a crossing at $E'+y$. Thus both $V,W$ keep $A+p$ together where active. Each ternary other than $T,V,W$ permits $100,010,001,111$ in $j$. As in the argument for that pair, none can block $011$ in $i$. But $T,V,W$ cannot either, since each keeps $A+p$ together where active.

Otherwise the omission of $V$ admits only $011$. Since its opposite $100$ is globally allowed, every retained ternary groups $x,y$ by the opposite mixed word test. Delete $y$ and then restore it beside $x$ with $V$ omitted, possible since both are gaps in both binaries. Thus in the deletion $q$ lies on side zero and $x$ on side one. Yet $D'+q$ and $E'+x$ are still two crossings of that cut in $V$. This final contradiction excludes the mixed case.

### Both outer cuts blocked

Call a blocker of $111$ in $i$ an outer blocker at $A$. Its form is

$$
(A_1+S_1,\ A_2+S_2,\ B'+S_3)
$$

where the $A_1,A_2$ are nonempty subsets of $A$, and $S_1,S_2,S_3$ partition $\{p,x,y\}$ with $S_1,S_2$ nonempty. Indeed a crossing on active labels would force an additional gap outward. Thus $B$ is constant where active and the two crossings at $111$ require separate groups at $A$. The analogous form holds at $E$.

If the third block meets $E$ and also meets $L$, it crosses $j$. Both shared gaps cannot then occur among $S_1,S_2$. Thus the form, after exchanging names, is

$$
(A_1+p,\ A_2+x,\ B'+y).
$$

The crossing forces $x$ into $L$, with all three blocks active in $j$. By [the inward assignment](#an-inward-assignment-forced-at-a-crossing), the third block contains $E,q,y$ and just one member of $D$, the second has just one member of $A$ besides $x$, and the two gaps are their mates, one in $D$, one in $A$, by agreement in $i$. In particular $|D|=2$. Hence an outer blocker at $A$ either has the entire set $E$ as its two gaps, has all of $D$ among its gaps, or has precisely this crossing form.

#### Three or more middle labels

Suppose $|D|\ge3$. Then the outer blockers $T,U$ at $A,E$ have respective gap pairs $E,A$. Thus $|A|=|E|=2$ and $|D|=8$. No other ternary can split $A$ or $E$. Indeed splitting a side of size two requires both crossing blocks at its outer cut, hence another outer blocker, impossible by privacy.

Let $W$ split $D$. Such a ternary exists since three or more homogeneous labels are impossible by the median argument of [the eight-ternary proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#eight-ternaries-at-sixteen-labels). In the active incidence of $T,W$, the third block of $T$ is split, so each of its first two blocks must be constant where active in $W$. Indeed each meets $W$ through its member of $A$. Two split blocks would give at least five edges and violate the double-star condition. Thus $W$ groups $A$ with $S_1\cup S_2$, and likewise $E$ with the corresponding set of at least two labels in $\{q,x,y\}$.

These two sets of companions intersect. Otherwise they would be $\{p,x\}$ and $\{q,y\}$ up to exchanging $x,y$. The incidence of $T,U$ would have five edges, four via $p,q,x,y$ from a leaf on one side to the opposite center and one between the centers via $D$. But the private gaps of $T$ lie in the two leaves of $U$, impossible in a double star. Thus $W$ groups $A,E$ in one block. It also groups all four remaining exterior labels there. If $p$ or $q$ is not yet accounted for, both shared gaps are accounted for, and a separate block with that private label would force it under the corresponding binary crossing. If a shared gap is not accounted for, only that one label can remain. Putting it off the common block requires a $D$ contact and hence an inward forcing in $i$ with all three blocks active, impossible since the crossing block meets $B$ repeatedly via $E$.

Consequently every column is constant where active on $D$ or on its complement. For a marker in $D$ use a gap of any ternary splitting $D$, active in all columns constant on $D$. For a marker outside $D$ use $p$, active in every splitter. Restrict to each side with the opposite marker and glue at the two positions of the markers. In a column constant on one side, the marker from that side already represents the unique crossing block when there is one, and the incoming marker on the constant side can be added freely. This displays the whole family, a contradiction.

#### Crossing on both sides

Suppose an outer blocker $T$ at $A$ has the crossing form above, with $D=\{d,e\}$ and $e$ a gap of $T$. An outer blocker $U$ at $E$ cannot use both $D$ labels as gaps by privacy. Nor can it have all of $A$ as gaps, since $A$ has at least three labels in the crossing form. Thus $U$ has the crossing form too, with $d$ a gap. The matching of $d,e$ in the forcing argument shows they agree wherever both active.

The $T$-block $R$ on $d$ consists of $E,q,d$ and a shared gap, and the $U$-block $P$ on $e$ consists of $A,p,e$ and a shared gap. If these blocks intersect, the homogeneous pair $d,e$ gives the forbidden cherry by the median argument of [the eight-ternary proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#eight-ternaries-at-sixteen-labels). Otherwise $P,R$ partition the labels.

In any column $W\ne T,U$ the block of $d,e$ crosses this partition. No further block can cross. Indeed otherwise the two blocks $P,R$ would link the same two blocks of $W$. Their hulls in every joint display would contain the bridge between those two $W$-hulls. By [the second homogeneous pair restriction](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#a-second-restriction-on-homogeneous-pairs) this is impossible. Explicitly, the median of a common point with $d,e$ allows a cherry in every omission retaining $W,T,U$, as does copying in the omission of either owner. This gives the same split in seven omissions. Hence $P\mid R$ is allowed, and in each $W$ its crossing is marked on the two sides by $d,e$ themselves. The same markers work for $T,U$, where there is no crossing and the corresponding side is either constant or has the marker as a gap of that column. Gluing the restrictions to $P+d$ and $R+e$ therefore displays the family.

#### One or two middle labels without a crossing outer blocker

Suppose $1\le |D|\le2$, and neither outer blocker has the preceding crossing form. We may assume $E=\{e,f\}$ consists of the gaps of the outer blocker $T$ at $A$, while $D$ consists of one or both gaps of the outer blocker $U$ at $E$. Indeed both cannot have all of $D$ as gaps, nor can both opposite outer sides have size two. We have $|A|\ge8$. Every remaining ternary $W$ has both gaps in $A$. It keeps $E$ together, since splitting this pair would require another outer blocker at $E$, impossible by the already proved alternatives.

No such $W$ can force a shared gap inward from a crossing of $i$. If all blocks are active there, both its gaps would be in $B$, impossible. Otherwise the two active-contact blocks are the crossing and the one supplying the forcing. The two necessary discarded witnesses must be matched to gaps in $A$. This is impossible since the $A$ contact is repeated, leaving at most the two contacts in $B$ eligible. Nor can $W$ force a shared gap inward in $j$ via a crossing meeting $D$. The crossing contains all of $E$, so the two necessary singleton contacts are both on $L$, one in the crossing and one in the forcing block. The former is therefore a label in $D$, which cannot match an $A$ gap by agreement in $i$.

The block of $U$ containing $p$ is $A'+p$ possibly with shared gaps, where $A'$ is the set of $U$-active labels of $A$. In particular it cannot contain $q$, or it would cross $i$ and the two other blocks with $e,f$ would force both shared gaps inward. We distinguish two cases.

* Suppose just one shared gap, say $x$, lies off this block. Then the blocks of $U$ are $e+q,f+x,A'+p+y$. A blocker $V$ of $011$ in $j$ is necessary, distinct from $T,U$, since $T$ has no active $E$ labels. It splits $E+q$, hence splits $B$ and is constant on $A$ where active. It must keep $A'+p+y$ together where active. Otherwise the two other $U$-blocks would both have to be constant in $V$ by the double-star rule, since all three are active via $q,x,p$. This would group $E+q$. Thus $V$ groups all its active $A$ labels with $p,y$, since $A'$ has at least seven labels.

  The gap $x$ cannot also be in that block, since then a blockage would require two contacts from $E,q$ to $L$, contrary to the private bound. The block on $A,p,y$ avoids $B$, since a crossing of $i$ would force $x$ inward in its other block. Thus $V$ splits $E,q$ between the two remaining blocks. The block on $E$ cannot reach $D$, as this would force $y$ inward at $j$. Hence $V$ has blocks $A''+p+y,D+q,E+x$, with $A''$ its active part of $A$. This is exactly the already excluded joint pattern in [the preceding placement table](#remaining-placements-in-j), with $U$ in the role of the singleton $Z=\{x\}$ and $V$ in the role of the second singleton $S=\{x\}$. In detail the five joint omissions require $001$ or $101$ in $j$, so one is globally allowed. In $U$ the only word with $q$ on side one is $101$, and in $V$ the only word with $q$ on side zero is $001$. The allowed neighbor therefore contradicts the private bound.

* Otherwise $U$ has third block $A'+p$, and its outer blocks on $e,f$ carry the three labels $q,x,y$. We claim that $T$ must block $011$ in $i$. Column $U$ does not, since it has all its active $A$ labels and $p$ together. If another ternary $W$ splits $A$, it keeps all of $B$ together. This crosses $j$ at $E,D$, so $x,y$ are in that block or form a bare pair, by the forcing exclusions. Thus $W$ cannot supply two crossings of $011$ in $i$. If $W$ is constant on $A$ where active, a blockage requires it to separate $p$ from $A$. It then splits $A'+p$, so both $U$-blocks on $e,f$ must be constant in $W$ by the double-star rule. Hence $E,q,x,y$ are all together. A second crossing would require a $D$ contact. The two crossings would therefore put $p$ with a $B$ label off an active crossing of $i$, impossible by private forcing.

  Thus $T$ has $x,y$ in different blocks on $A$. There are already two incidences with the different outer blocks of $U$ if they separate $x,y$, or two with the same outer block if they group $x,y$. There is another from the $D+q$ block of $T$ to the block on $q$ in $U$. Each of the two $A$-blocks of $T$ touching $A'+p$ gives another incidence. They cannot both touch it, since then there would be at least five edges with a degree-two vertex on the $T$ side. At least one touches it through $A'$. If $p$ were in the third block, it would supply the fifth edge there, again impossible. Thus $p$ is in the $A$-block meeting $A'$, and the other uses a nonempty set of $A$ labels entirely absent from $U$. Consequently $D=\{d\}$, $U$ has just one further gap $a\in A$, and, after exchanging $x,y$, the blocks of $T$ are

$$
A'+p+x,\qquad a+y,\qquad d+q.
$$

Put $P=A'+p$. Any ternary $W$ splitting $P$ also splits the first block of $T$. Thus it keeps $a+y,d+q$ together by the double-star rule, since all three blocks have active contacts. From $U$ it also keeps $E,q,x,y$ together. Hence the entire complement of $P$ is constant in $W$. Every other column, including the binaries, is constant on $P$ where active. A splitter exists by the homogeneous triple exclusion. Its two gaps lie in $A'$, so either is a marker for $P$ active in every column constant there. Use $e$ as a complementary marker active in every splitter. Gluing as before gives a contradiction.

This finishes all nonempty middle regions.

### Empty middle region

Finally let $D=\varnothing$. A **common cut** puts $A+p$ and $E+q$ on opposite sides with $x,y$ assigned arbitrarily. The four words with initial zero in $i$ are exactly the common cuts. They have initial zero in $j$ too, with the other bits complemented. No common cut is admitted when just one binary is omitted, since it would serve for both and display the whole family. In each of the six joint omissions, admission of a common cut is equivalent to permitting the private label on the outer side in either binary.

All common cuts are blocked. This holds for $011$ from either perspective. If $010$ in $i$ were allowed, take the omission of $j$. It cannot admit $111$ or $101$, blocked respectively by an outer blocker and the opposite mixed word test. Thus it must admit $100$ or $110$, each converting to the common cut $010$ by the private mixed exchange or adjacency. The same excludes $001$. Hence each binary has at least one globally allowed word in $100,110,101$, by the omission of the other. Call the last two the mixed words with initial one.

For any joint omission choose the two edges with disjoint completed outer sides. If neither binary admits $011$ or $111$, some shared gap must be on each outer side, so they divide $x,y$ between them. We will use the word **mixed** for this placement of the shared gaps, regardless of the initial bit.

#### Each binary has a globally allowed mixed word

Suppose $100$ is the only globally allowed word in $i$. First suppose $011$ is admitted in some omission $K$. Opposite mixed words $100,011$ in this omission require every ternary except $K$ to group $x,y$. The blocker $K$ must separate them by distinct signatures. Among the other five joint omissions at least three deny both $011,111$ in $j$. In these three the shared gaps cannot both be outer in $i$, so the options in $i$ are $111$ or a mixed word. As all these words are globally blocked, each admission requires omission of its blocker, a ternary grouping $x,y$ since $K$ is retained. Such a blocker treats $010,001$ alike, and $110,101$ alike. Thus the mixed words with either specified initial bit can occur in at most one of these omissions. If $111$ occurs too, its blocker groups $x,y$ and hence has both $x,y$ on one $A$-block and $p$ on the other. It also blocks $110,101$, so $111$ and the mixed words with initial one together still have at most one omission. This accounts for at most two of the three required omissions.

Thus $011$ does not occur. The two joint omissions requiring $p$ on side zero must admit $010,001$ respectively, since $000$ converts to $100$. In the first the exchange to $100$ fails. As before this requires a retained ternary of form $A'+y,B_1+p,B_2+x$ with both $B$ contacts nonempty. It blocks both $001,101$. The symmetric failure at $001$ gives a ternary blocking both $010,110$. This accounts for all mixed admissions in at most two omissions. But outside the at most three joint omissions admitting $111$ in $i$ or $011,111$ in $j$, a mixed admission is necessary. This proves the claim for $i$, and symmetrically for $j$.

#### There must be complementary globally allowed mixed words

Suppose the two binaries cannot choose globally allowed mixed words putting different shared gaps on their respective outer sides. By the last result both must therefore have the same single choice, say $101$, putting $x$ outward. Choose one blocker of each of $011,111$ in each binary. Outside the at most four chosen omissions there are at least two joint omissions, requiring complementary mixed assignments.

In each binary the chosen outer blocker must allow $101$. Its possible forms in $i$, with the mixed words putting $y$ outward that it allows, are as follows. This follows by placing $p,x,y$ among the three blocks in [the outer-blocker form](#both-outer-cuts-blocked).

| Outer blocker at $A$ | Allowed among $010,110$ |
|---|---|
| $A_1+p,\ A_2+x,\ B'+y$ | Neither |
| $A_1+p+y,\ A_2+x,\ B'$ | $010$ |
| $A_1+x,\ A_2+y,\ B'+p$ | $110$ |

Thus at most one of these two words survives in each binary. Both words are globally blocked in that binary, so outside the chosen omissions at most one omission per binary can put $y$ outward. This accounts for at most two joint omissions. Equality forces all four chosen blockers to be different for any choice, so in particular the chosen outer blocker at $A$ cannot also block $011$ in $i$. The only row permitting $011$ is the first. It eliminates both words putting $y$ outward in $i$, a contradiction.

#### The final exchange

After renaming, take $110$ in $i$ and $101$ in $j$ globally allowed, with $|A|\ge6$. This last convention is possible by exchanging both the binaries and the shared labels if necessary. The common cut $001$ in $i$, which is $010$ in $j$, cannot occur. It is opposite to both globally allowed words. Thus all retained ternaries would group $p,x$ and group $q,y$. Grouping $p,x$ in an outer blocker at $A$ would put $p,x$ on one outer block and $y$ on the other. This is impossible since that other block cannot also have $q$, which is in $B$. Likewise no outer blocker at $E$ could remain. But the two blockers are different, since no ternary splits both $A,E$.

The common cut $010$ in $i$ permits each initial bit to move to one in the respective binary, by the globally allowed neighbors. Hence $000,011$ in $i$ must both occur, each in a different joint omission requiring the private label outward in **both** binaries. Indeed each binary needs two such omissions for its own private label, and these two blocked cuts supply at most two in total.

In the omission admitting $011$ in $i$, the exchange of $p,y$ to $110$ must fail. The mixed exchange test with $x$ fixed in $B$ requires a retained ternary $V$ separating $p,y$ with both other contacts in $B+x$. These are the only two blocks meeting $B+x$, since each mixed cut already has a crossing in one of them and their anchors are confined there. The third block contains the active part of $A$. The globally allowed $101$ in $j$ isolates $E+x$, so only one of the two blocks on $p,y$ can meet $E+x$. The other must therefore have $q$ as its only anchor. Thus $V$ has form

$$
A',\qquad q+z,\qquad E'+x+z', \qquad \{z,z'\}=\{p,y\}.
$$

Now take an outer blocker $U$ at $E$. Its block on $L$ contains $p$ and some member of $A$, since $|A|\ge6$. It therefore already crosses the globally allowed $110$ in $i$, the cut isolating $A+y$. Thus $y$ cannot be with an $E$ contact. This forces the form

$$
E_1+q,\qquad E_2+x,\qquad A''+p+y.
$$

In $V$ each of the two blocks on $z,z'$ has at least two indicated contacts, and the exact pair $q,z$ has degree two in the incidence with $U$. Each meets the third block via $z$ or $z'$, and one of the first two via $q$ or $x$. The remaining block $A'$ of $V$ has an active contact in $U$, since $A$ has at least six labels and the two columns have only four gaps altogether. This violates the double-star condition, completing the exclusion.

## One undecided label with three units of excess

We first prove a small auxiliary result. Columns in this section have at most five states. Essential means that deleting any column gives a display. Taxon-minimal means that deleting any label gives a display. Neither hypothesis requires minimality in the total number of states. Put $E$ equal to the total number of nonsingleton blocks in excess of two per column, and $e$ equal to the total number of singleton incidences over one per label. In each essential taxon-minimal obstruction considered here $E,e\ge0$, by essentiality and the singleton cover of M §1. We will use the following extension of the two-gap argument of M.

### Six binary columns on ten labels

There is no taxon-minimal essential obstruction of six binary columns on ten labels with $e\le1$. In the presence of a gapless split the conclusion also holds at every larger size.

**A gapless binary.** Suppose there is a gapless split. Mark the opposite side of an incompatible marking by a single label $m$. Write $Q$ for the exterior and $D$ for the real labels of the incompatible side. Exactly as in [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#transferring-the-split-and-incidence-bounds-to-sixteen-labels), “A gapless split leaves a side of two”, each member of $Q$ is a sole exterior contact of a distinct crossing state. In its column all other members of $Q$ are gaps. Thus $|Q|=2$, since three or more witnesses would already give excess at least three. Every remaining column has a crossing state. Otherwise it has to have both exterior labels as gaps, since both blocks survive on the marked side. Both gaps would be repeated.

On the $d\ge8$ labels of $D$ make a clique for the block away from $m$ in each of the five remaining columns. The graph is connected. Otherwise restrict to the components with $m$ and glue at $m$, using taxon minimality of the marking. All five colors are needed to connect it, since every marked column deletion displays and every state of $m$ has a real contact. Indeed in a display rooted at $m$, no away block could cross between the two root branches. Each clique has size at most $d-4$, since starting with it and adding a color per further connection must need all five colors.

Every noncut vertex of this graph is the only real contact of a crossing state. Otherwise deleting it would still leave a connected graph with every such state meeting the remaining labels, although that deletion displays. Its assigned column therefore has at least three gaps on $D$ since its away block has size at most $d-4$. Equality holds, and the away block has size at least four. There is a noncut vertex. Hence there are at least three, since a spanning tree starting with a star in a four-clique keeps at least three leaves. These assignments use distinct columns.

Any two such cliques intersect in at least $d-5$ labels. If they are disjoint then $d=8$, they cover $D$, and one further clique would connect them. If they meet, their union has size at most $d-3$, since starting with both must still require at least three colors. This proves the intersection bound. Thus the assigned gap sets, of size three each, meet, since both lie among at most five other labels. Three pairwise intersecting sets of gaps in distinct columns require $e\ge2$, impossible.

**A merger test.** We are left with ten labels and no gapless column. Merging a private gap $x$ into a prescribed block cannot be possible in all five retaining omissions. If it were, the six modified columns would be essential. In a taxon-minimal incompatible restriction $x$ must survive since deleting it undoes the merger. Every binary must keep both blocks and cannot acquire any new gap. Thus $x$ is uncovered, contrary to the singleton cover in [M §1](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md), which needs only every five columns displaying.

In particular no column can have just one gap, private. For such a column with blocks $A,B$, a block of another column avoiding the gap label and spanning $A,B$ forces the label onto a fixed side, since the label has a companion in that column. All such forces agree by three-column compatibility. In any retaining omission without such a block we can display either placement by gluing at the label. Thus one prescribed merger would work in all five.

We have at most eleven gap incidences. With no gapless column, at least one binary has just one gap. Each such gap is shared, so at most two binaries can have just one gap. Hence at most one binary has three gaps, and at least one binary $i$ has exactly two gaps $x,y$, both private.

**The two private gaps.** Use the placements, anchors, conflicts and compression of [M §§2–4](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md) at this column, with $A,B$ its blocks. We supply all changes to the omission counts. Call a placement allowed if no column has two blocks crossing the full split. Every disallowed one occurs in at most one omission, so there is an allowed placement among the four possibilities. Adjacent placements cannot both be allowed, and in any retaining omission a displayed placement can be exchanged for a globally allowed neighbor. The two mixed placements can also be exchanged whenever both are allowed in that omission. The merger test therefore leaves only the following cases, after naming $A,B$.

* Both aligned placements $AA,BB$ are allowed, where $AA$ puts both labels with $A$. Every retaining omission admits at least one of them.
* Only $AA$ is allowed. Exactly one retaining omission, say of $f$, admits $BB$ alone, and the other four admit $AA$. Indeed all placements except the opposite can move to the allowed one. The opposite is disallowed globally, and the mixed exchange rules out the case of an allowed mixed cut.

In either case some column separates $x,y$ by copying. In the first case at least two anchor types occur, since a single separator type without a link permits gluing the two restrictions at one of $x,y$ in the full family. Recall that an anchor column is either a separator or a column with a block spanning $A,B$ separate from the joint pair $x,y$. Here each has just its anchor and gaps on each of $A,B$.

We claim in the first case that one side is conflict-free. Choose an anchor column $d$ with at most two gaps, possible as at most one column has more. If it has $a,b$ gaps on $A,B$, respectively, the compressed conflict witnesses, when both exist, take at most $a+2,b+2$ columns including $d$ on the respective sides. If their union has at most four columns, a retaining omission keeps both, impossible. Thus $a+b=2$.

If $a=0$ its anchor fills $A$, so a witness on $B$ including $d$ already has an $A$ conflict too. Indeed it includes some anchor of a different type. The same holds for $b=0$ by symmetry. If $a=b=1$, an anchor of another type must intersect that of $d$ on at least one side, since among the eight labels of $A,B$ it misses at most three. Hence one conflict has a two-column witness including $d$, again giving a union of at most four. This proves the claim.

Say $A$ is conflict-free. Each anchor column has at least one gap on $A$, since otherwise its anchor meets every other type. Thus it has at most three states meeting $B$. In an omission admitting $BB$ but not $AA$, two remaining types would allow the median merge on $B$ and conflict-free expansion on $A$ of [M §3](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md). Just a separator type without links would permit gluing. Therefore such an omission, necessary by the merger test, drops the sole separator $f$.

In the second case consider the four columns besides $i,f$, on which both aligned placements are allowed. No two different anchor types can occur. Two such columns would have intersecting anchors on at least one side, since together they miss at most six of the eight labels of $A,B$. Intersection on $B$ prevents $BB$ in the omission of $f$, and intersection on $A$ prevents $AA$ in a different omission keeping both. A single separator type without links would permit $AA$ in the omission of $f$. Thus $f$ is again the only separator.

In both cases the omission of $f$ admits $BB$ but not $AA$, with all four columns besides $i,f$ keeping $x,y$ together. Its far marking on $A$ expands to the near one, since only links can give anchors. The far marking required on $B$ for $AA$ displays as well. Simply restrict a display omitting $i,f$ to $B+x$, using $x$ as the exterior marker. If a block other than the joint block crosses $B$ toward $A$, it is a link, and the far marking has only one block in that binary. Otherwise the restriction already has the required marker state. Thus both markings display, giving $AA$ in that omission. This proves the six-column estimate.

### A binary estimate at eleven labels

The preceding estimate for six binary columns on ten labels with $e\le1$ also holds on eleven. The gapless case and the merger test are unchanged. For clarity, with no gapless column write $a,b$ for the counts with one and three gaps. We have $12-a+b=11+e$, $a\le2e$, and when $e=0$ no one-gap column can occur. Thus $e=1,\ b=a\in\{0,1,2\}$. In every case we may choose $i$ with two private gaps and no others. Apply the rest of the ten-label proof. The bounds on the total side size only improve, from eight to nine. If an anchor with at most two gaps exists, the same conflict compression applies.

Otherwise the only issue is the first, two-allowed-placements case. There are at least two anchor types. Hence $b=a=2$ and the two three-gap columns are the two anchors, of different types. Their gaps are disjoint since the only repetition is the shared gap of the two one-gap columns. On each side their anchor sets therefore cover that side. If a conflict occurs, the anchors meet or one further pure clique connects them. Two conflicts would use at most four columns together, again impossible. This proves the extension.

### Nine labels and six binaries

The ten-label estimate also holds on nine. In the gapless case again the exterior has size two and every other binary has a crossing state. The connected graph of the five away cliques on seven real labels requires all five colors and has clique sizes at most three. At least one is a triangle, since otherwise at most five edges connect seven vertices. A spanning tree can include three edges incident to a vertex of that triangle, choosing a vertex adjacent to the exterior of the triangle and extending this star. So there are at least three noncuts. As above their three distinct assigned columns need three gaps each inside the side. The exterior witnesses supply at least two more gaps, exceeding the ten incidences available.

Without a gapless binary the same merger test forbids a one-gap column with a private gap. Six columns have at most ten gap incidences. Thus exactly two have a single common gap and the other four have two private gaps each. Choose one of the latter as $i$. The two-private-gap proof above applies since every anchor has at most two gaps and the two sides together have seven labels, still more than the sum of the gap bounds of any two anchors.

### Eight labels or fewer

Suppose six essential binary columns form a taxon-minimal obstruction with $e\le1$ and at most eight labels. Without a gapless column, at most two columns have one gap, since such a gap must be shared by the merger test. Thus the columns have at least ten gap incidences, exceeding the nine available.

With a gapless column, use the above connected graph with five necessary colors. Since its cliques have at least two vertices and at most $d-4$, we need $d\ge6$ real labels in the incompatible marked side. There must be exactly six, and two exterior labels. Each of at least two noncut vertices requires a different column with three gaps on the real side. These two columns have no exterior gap. The two exterior witnesses are therefore different from these columns. They have one gap apiece, on different exterior labels. This accounts for at least eight incidences.

Neither witness can have just its one private gap, by the merger test. To avoid this, each needs either an additional gap of its own or another column missing its exterior gap label. A single extra incidence cannot suffice for both. Indeed a witness must be active at the exterior label missed by the other witness. This contradicts the budget of nine.

We have thus excluded the six-binary obstruction at $e\le1$ for **every size through eleven**.

### One ternary and five binaries

There is no essential obstruction on at most eleven labels with one ternary, five binaries and exactly one gap at each label. Here ternary and binary refer to the numbers of nonsingleton states, so the numbers of singleton states can vary. This assertion is a small finite check. The ternary requires at least six labels. Taxon minimality is unnecessary for this check.

Here is the algorithm and its justification. It uses the omission-tree method of [the twelve-label note](https://github.com/mahdip72/left-to-solve-biology/blob/7e315a23e72a1e66ae298dee6b4244083fe68645/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-8.md) following the cluster recursion of [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478). We give full source because this test needs more than a change of parameters. We do not split states to force five states per column. We choose the unique ternary for the omitted pivot $p$, allowing three through five states. Each of the five binary companions has two through five states.

Choose a fully resolved display of the companions. It must fail $p$. Minimize the sum of edge scores among these displays. For a split let $u_i$ count the pairs in the $i$th pivot block separated by the split, $U=\sum u_i$, $V=\sum_{i<j}u_i u_j$, and $s$ the smaller side size. The score is $10^6[ V>0]+1000V+20U-s$. Only strict improvement matters. We need one representative per unlabelled tree and per orbit of failing pivots under its symmetries. Combine rooted branches in pairs at a central edge for equal halves, or triples at the unique vertex with all branch sizes below half. Equal branches can be exchanged and the same rule applies recursively to their automorphisms.

A binary tree displays a column exactly when no edge has two blocks meeting both sides. Necessity follows from disjoint hulls, and at a common internal vertex two such hulls would share an incident edge. Any display can be resolved. The companion universe consists of the binaries displayed on the chosen tree. At size $n$ there are

$$
\sum_{g=0}^3 \binom ng (n-g-3)
$$

of these. After choosing the $g$ gaps and suppressing degree-two vertices one may use any internal edge on the remaining leaves. Remove companions sharing a pivot gap, and those whose two blocks both meet the same two pivot blocks, impossible in a common display.

Each compatible replacement of one or two internal edges examined in the code which strictly lowers the score must violate a chosen companion, by minimality. This gives sets of companions that must be met. Replacing the same number of splits while preserving pairwise compatibility gives a binary tree, by the rooted cluster representation. Each active pivot label also gives a mandatory set, the companions with a gap there. Keeping at most nine requirements weakens the test. All label requirements are enforced separately in the search.

For every tree displaying $p$, take the row of companions displayed on it. A solution of size $k=5$ is contained in no row. Each chosen companion has a private witness row containing every other chosen companion. Witnesses must be distinct. Maximal rows suffice, since a larger row still contains the other chosen members and cannot contain them all. The dynamic program builds a subtree from a pair of smaller ones and intersects their rows with the companions passing the top edge. Its clusters range over all subsets of the leaves except a fixed outgroup, keeping edges allowed by the pivot. One prototype is relabelled for each profile. Dominance holds throughout because intersection preserves inclusion.

A witness row needs at least $k-1$ companions. The mandatory sets missing from that row must have a common candidate for the omitted member. Failure persists under further intersection. Discard any partial or final row failing either test. This may make some compatible choices look incompatible at the end, so each complete choice is tested from scratch.

Repeat the tests as the candidate set shrinks. Each surviving candidate must be able to own a row, being absent from it but meeting all requirements the row misses. For a collection of $h$ requirements, at least $k-h$ of the $k$ witnesses meet them all. Indeed choose one selected member serving each requirement and omit members other than these. When $k-h\ge2$, each chosen member lies on one such row, so the union must contain the solution. Each chosen member must also lie on at least $k-1$ retained rows and cannot lie on every row. A retained row containing every possible companion rules out a solution immediately.

Branch on one unsatisfied requirement, an uncovered gap, or a row still containing the whole current choice. For the last option we need a member outside the row. Try all currently possible answers, excluding earlier answers in subsequent branches of this node. Never select companions with intersecting gap sets. Keep a list of possible private rows for each selected member, intersecting with the rows supported by the next choice. Its own witnesses must come from previously unhit rows, meaning those still containing all earlier choices. At least one such row per remaining member is needed. Each later choice must support at least one witness of each earlier member. The shortcut with up to four rows simply takes their union, skipping the shortcut on longer lists. Companions are kept distinct even with identical row supports. At a leaf covering the required labels and meeting every requirement, a subset recursion over permitted edges tests the full family and each deletion. The deletion of the pivot is already witnessed by the starting tree.

For an independent census, the Python program forms shapes by removing leaves repeatedly to locate the graph center, and counts orbits by Burnside averaging on child permutations and equal-size block colors. For a cycle of length $d$ use a child fixed by the $d$th power of the color permutation, adding the $d$ consecutive images of its histogram. Keeping counts with and without the permitted-edge condition gives the failing orbits by subtraction.

For replay use GCC 13.3 with assertions enabled, Bash and Python 3.10 or later. The optional `-DFAST_BMI2 -march=native` uses hardware bit packing on machines with BMI2. The ten- and eleven-label cases were also run with this option and gave identical node counts per job. For a positive control, use four companions at nine labels.

```sh
set -euo pipefail
for n in 6 7 8 9 10 11
do
    g++ -std=c++20 -O3 -Wall -Wextra -Wpedantic -DLABELS="$n" sixclean.cpp -o "sixclean$n"
    "./sixclean$n" weak >"out$n.log"
    python3 -I -B census_six.py "$n" "out$n.log"
done
./sixclean9 control >ctrl.log
python3 -I -B census_six.py 9 ctrl.log --control
```

| Labels | Shapes | Width | Jobs | Failing pivot orbits | Search nodes | Final tests | Positive |
|---|---:|---:|---:|---:|---:|---:|---:|
| 6 | 2 | 30 | 2 | 6 | 0 | 0 | 0 |
| 7 | 2 | 102 | 4 | 63 | 22 | 0 | 0 |
| 8 | 4 | 233 | 16 | 740 | 863 | 0 | 0 |
| 9 control | 6 | 447 | 36 | 6,441 | 9,650 | 66 | 66 |
| 9 | 6 | 447 | 36 | 6,441 | 4,362 | 0 | 0 |
| 10 | 11 | 772 | 99 | 50,120 | 16,666 | 0 | 0 |
| 11 | 18 | 1,240 | 216 | 356,299 | 61,257 | 0 | 0 |

Counts after the pivot orbits refer to visits. A positive control job for an orbit stops at its first hit. For example the control has the five columns with block bit masks `24 33 70 | 25 416 | 28 450 | 6 481 | 63 448`. Unused bits among the nine labels are singleton gaps in that column. All the counts of orbits agree with the independent computation. None of the six target sizes reached even a final test.

### Seven essential columns with a gapless split

Suppose there are seven essential columns, taxon-minimal, with a gapless binary split and $E+e\le2$. **This is impossible at every size.** For $n\ge13$ and for the following description of the exterior we use [the gapless split argument in the note on few nonbinary columns](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#a-gapless-split-leaves-a-side-of-two).

Suppose $n\le12$. Take an incompatible marked side of the split. The exterior consists of two labels. The other six columns on the marked side are essential and taxon-minimal, on $n-1$ labels. Two distinct witnesses, each with just one exterior contact in a crossing block, lose a singleton state apiece when the two exterior labels are replaced by the marker. No column increases its number of states, even one with a singleton marker, since the latter loses at least one wholly exterior state. Thus the marked family $M$ satisfies

$$
E(M)+e(M)\le (14+n+2)-2-2-12-(n-1)=1 .
$$

If binary throughout, this contradicts the binary estimates above. Otherwise $E(M)=1,\ e(M)=0$, the case of the preceding computation.

### Seven essential columns with a one-gap binary

**Claim.** In a taxon-minimal essential obstruction on seven columns with $n\ge13$ and $E+e\le3$, no binary can have just one gap. The same conclusion holds at **every** size for a binary with a single private gap and no other gaps, still assuming $E+e\le3$.

For $n\ge13$, by the seven-column theorem in the [note on few nonbinary columns](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md), $E\ge3$. Thus $e=0$, and every gap is private. At any size suppose a binary has blocks $D,L$ and sole gap $x$, private. At least one of its two completions is allowed, as each blocked completion can occur only at an omission of its blocker. Both cannot be allowed. Every block avoiding $x$ would then be confined to one side, permitting gluing the restrictions on $D+x,L+x$ at $x$.

Replace this binary by the allowed completion. Every omission still displays. If the originally blocked completion is used, both are allowed in that omission, so the same gluing gives the allowed one. The whole family remains incompatible by strengthening.

In a taxon-minimal incompatible restriction of the strengthened family $x$ survives, since deleting it undoes the merger. The merger lowered $E+e$ by one, and every lost label costs a gap in some unchanged column. Thus the restriction has $E+e\le2$. The strengthened split retains both blocks by essentiality. This contradicts the preceding gapless estimate.

### A test for splits specified by two columns

Take the eight-character minimum on sixteen taxa and two columns $T,U$. Let $S$ be a binary with sides of size at least two, either full or with just one gap $x$. Assume that $T,U$ each have more states than $S$. Suppose every omission retaining both admits $S$, and every single-label deletion admits the restricted $S$ except possibly for a set $W$ of labels. Let $\delta$ be the total deficit from five states in the six remaining columns. At most $\delta$ members of $W$ may lack singleton states in those six columns. In particular, $W$ may consist of any labels active in both $T,U$, since then each has a gap elsewhere. In the one-gap case assume $x\notin W$.

* A full split is impossible, with **no size restriction** on $W$.
* For a one-gap split, $|W|\le3$ forces both completions to be allowed, and on **each** side there must be a column with gap $x$ having both a block spanning the sides and another block on that side. This conclusion also holds for any $|W|$ if, in each of the six remaining columns, $x$ has a companion outside $W$ in its state.

Indeed, remove $T,U$ and add $S$. Every six of these seven columns display. In a taxon-minimal incompatible restriction only members of $W$ can be lost, since every other deletion displays. Each such loss costs at least one state among the retained originals except for at most $\delta$ losses paid for by the initial deficit. By the state count the excess $E+e$ is at most $6\cdot5+2-14-16=2$ for a full split, or at most three for a one-gap split. The restriction would still have two blocks in the split column by essentiality, and the possible gap $x$ survives. This contradicts, respectively, the gapless estimate or the one-gap estimate. Indeed in the latter case either thirteen labels survive or the surviving gap of $S$ is private.

Thus the seven display. Replacing just one of $T,U$ by $S$ now gives a family with every seven displaying. By state minimality this family displays as well. Applying this to both replacements shows that **all eight omissions** admit $S$. For a full split this contradicts the [admission bound in Part IV](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md). In the one-gap case apply [the competition test](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#moving-the-undecided-label). In particular no assumption on the number of nonbinary columns among the six retained ones is needed for this test.

### A consequence for incidence trees of arbitrary degrees

Suppose $T,U$ both have at least three states and their active incidence tree is connected. If their gap sets are disjoint, then every degree-two vertex on the $T$ side must contain a gap of $U$, and conversely. This applies to all block counts under the five-state cap.

Indeed suppose $B$ is a degree-two vertex on the $T$ side with no gap of $U$. As in the [connected-pair argument](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#connected-ternary-pairs-at-sixteen-labels), extend both sets of block hulls to connected partitions of a joint display, ignoring gaps. If the block counts are $r,s$, the $r+s-2$ cuts counted with multiplicity must give at least $r+s-1$ regions by the occupied intersections. Hence they are distinct and give precisely those regions. Inside $B$ the two regions must be adjacent. Their common edge realizes the full split into branches at $B$. Every label has a block other than $B$ telling us its branch. Each side contains a nonsingleton $U$ block. This works at all joint omissions and at all label deletions except possibly sole witnesses of occupied intersections, keeping names for blocks reduced to one label. All these exceptional labels are active in both columns. The full-split test applies, a contradiction.

### Two active links when the ternary has no private gap

Return to the eight-column minimum on sixteen labels. The gaps of the binaries $i,j$ are respectively $p,q,z$ and $u,v,w$, all distinct. A ternary $T$ has gaps $z,w$. All other gaps are private in five further ternaries. The two blocks of $i$ cannot each meet the same central block of $T$ and a different outer block. The same holds for $j$.

Indeed, in this four-edge incidence tree neither private gap of $i$ is in an outer block. Such a leaf would force a private merger in all six joint omissions by the partition argument. Thus up to orientation the blocks are

$$
i:\ A=F+A'+w,\quad B=G+B',\qquad
    T:\ F,\quad L=A'+B'+p+q,\quad G
$$

with $A',B'$ nonempty. In a joint display the two links use distinct partition edges of $T$, so $F,G$ are terminal. The label $w$ cannot go to $G$ since it belongs to $A$. Hence every joint omission admits the partial split $S$ isolating $G$ with $z$ undecided. The same holds after each single label deletion except possibly a sole contact in $A'$ or $B'$, since all four intersections persist otherwise.

Replace $i,T$ by $S$. Every six of the seven columns display. In a taxon-minimal incompatible restriction at least fourteen labels survive and $z$ survives. Each discarded label already cost a singleton from the six retained columns, giving

$$
E+e\le 33-14-16=3 .
$$

The new binary must retain both blocks, with just the gap $z$. The preceding claim rules this out.

Thus the seven display. Replacing either $i$ or $T$ alone by $S$ gives eight columns with every seven displaying. Each replacement displays by state minimality. Now all eight original omissions admit $S$, impossible by the [competition test for an undecided label](https://github.com/mahdip72/left-to-solve-biology/blob/bf06feb62007f98e02ccab74f04bdcd6d6a625f3/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-12.md#moving-the-undecided-label). The only columns with a gap at $z$ are $T$, which does not span the sides, and $i$, which is binary and can supply competition on at most one side.

## A common ternary sharing separately with the two binaries

Here $T$ has gaps $z,w$. The binary $i$ has blocks $A,B$ and gaps $p,q,z$. The binary $j$ has blocks $C,D$ and gaps $u,v,w$. Write $P=\{p,q\}, V=\{u,v\}$, $I=P+z$, $J=V+w$. Call the five remaining ternaries ordinary ternaries. Each has two private gaps and is active throughout $I+J$. For the argument at $i$, ordinary helpers comprise the ordinary ternaries and $j$. Their gap sets are pairwise disjoint. Write $t=w$, so $t$ is active in every ordinary ternary but missing in the ordinary binary. Keep the notation of [the seven-ternary note](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#seven-ternaries-at-sixteen-labels) for the words of $i$, and use the same convention at $j$.

The mixed-word exclusion above applies to both binaries. We first reduce the case where $T$ groups $P$ in one block $L$. This part does not require it to group $V$. The signatures on ordinary helpers of $p,q,z$ are distinct by copying, and we use the exclusion of two active links just proved. We give the changes needed in the [grouped-pair proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#a-separate-link-with-t-on-the-side-of-the-third-block) and its [transfer with an ordinary binary](#a-co-owner-grouping-the-private-pair).

### A separate link and the third block on the side of t

If an outer block distinct from $L$ spans $A,B$, $L$ must be the exact pair $P$. Otherwise a contact anchors the pair to its side in all six joint omissions, since the other block already crosses, contrary to the private merger bound. When $t$ is on the side of the third block, name the blocks

$$
L=P,\qquad F=A+R,\qquad G,\qquad B=R+G+t .
$$

Use the separate-link proof cited above. The only exception in its transfer with an ordinary binary would require $A$ to consist of all three gaps of $j$, impossible since $t=w$ is on $B$.

For the five-intersection test there, a ternary separator with exact pair $p,z$, with $q$ covering all $B$ and third block on $A$, would give a connected incidence tree with degree two at $L$. The contacts at the third block in $F$ and at $G$ in the block of $q$ are both repeated. The latter contact includes all $G$, and the former includes the entire third block. In fact $L=P$ has no gap of this separator. The edge between the two regions in $L$ therefore fixes a full split. With two repeated contacts there are at most three sole witnesses, each active in both columns. Apply the full-split test above. This does not require a private gap of $T$. If the separator is binary and the $q$ block reaches only $B$, at most two gaps remain for $A$ as just noted. All other steps of the conversion, the cherry count, and the two- and three-gap tests there use only the pairwise distinct signatures, activity of $p,q,z$ in the ordinary helpers, and their five-state cap. The case is excluded.

### Both outer blocks on the same side

Name the side of the two other blocks $B$. Thus $L$ contains $P$ and every active member of $A$. Use [the case with one side contained in L](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#when-one-side-is-contained-in-l). We cannot place $t$ by the private bound. Still $L$ has an $A$ contact, since $|A|\ge2$, and $|B|\ge4$. Every required merger of $z$ with $L$ on side zero remains available. Indeed all other blocks of $T$ stay on $B$, and an extra singleton on $A$ gives no competition.

For the exclusion of $001$ recall the [collapsed exchange](https://github.com/mahdip72/left-to-solve-biology/blob/7c1acee5b51f1abee9decddf2572cc5c0617614a/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-9.md#a-common-form-with-disjoint-sides). A denial of side one for $z$ admits only $110$. Its omitted helper $d$ is the unique separator of $p,q$. The two retained helpers needed to prevent the exchange are $R$ with exact $p,q$ and $z$ reaching $A$, and $H$ with $p,q$ together and $z$ separate, both blocks anchored in $B$. The two crossing blocks of $d$ in $110$ have $p,q$ respectively as their only side-one contacts by the two deletions followed by copying. Its remaining block contains all active $B$, so $d$ is ternary. Name its first two blocks $\{p,z\}+A_1,\ \{q\}+A_2$, with $A_2\ne\varnothing$. Here $A_1$ is empty. In a second omission requiring $p$ on side one, the moves to $001$ exclude all words except $110,111$ with $p$ there. The former is blocked by $d$ and the latter would be too if $A_1$ were nonempty.

Suppose $|B|\ge5$. We need a common active $B$ member of $d$ and another helper only when the latter is ternary, so four gaps cannot prevent it. Indeed $A_2$ misses the $z$ block of $R$ by the four intersections on $p,q,z$ and a common label. If $R=j$, this already puts $A_2$ in its gaps. Otherwise if $A_2$ meets the pure third block of $R$, the $z$ block contains all active $B$ members and the common contact with $d$ gives the five-edge contradiction with a degree-two vertex at the exact pair. Thus $A_2$ consists of $R$ gaps in either case. Every member is active in $H$. The two anchors of $H$ have no $A$ contact by $110,001$, so $H$ is ternary with its pure third block meeting $A_2$. Again a common $B$ contact gives five edges with a degree-two vertex, this time at the exact $p,z$ pair of $d$.

If $|B|=4$, $t\in A$. Now $|A_2|\ge7$. In particular $R=j$ is impossible, and $H$ must have a pure third block meeting $A_2$. A common $B$ contact of $d$ with either of these two ternaries therefore gives the corresponding contradiction. They cannot both miss all active $B$ labels of $d$, since their gap sets are disjoint.

This excludes $001$. In the exclusion of $111$, the near markings for $T$ still have the private markers together with the exterior marker on $B$. The $A$ marking of $T$ is vacuous when there is no contact of $L$ in $B$, and otherwise its only nonsingleton is the joint state. A gluing moving $z$ toward the common $p,q$ path and all the two- and three-gap tests thus apply unchanged. The [exclusion of both $000,110$](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#both-000-and-110-cannot-be-allowed) and the two sole-word exclusions apply with items 1 and 2 of the ordinary-binary transfer. In the only step requiring both $A$ labels to be active together in $T$, an ordinary ternary has exactly $A$ as its gap pair. Thus $t\notin A$ in that step. These arguments need no other placement of $t$. The case is excluded.

### The only remaining grouped configurations

In particular the private pair is in the only block which may span the sides unless it is an exact pair. Two active links are impossible. Apply the sole-word, neighboring and fixed-$z$ exclusions of [the seven-ternary note](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-sole-word-argument-in-the-other-configurations) with the ordinary-binary transfer. For clarity the check in the neighboring case that used activity of $t$ in a separator $e$ still works. In that step $e$ has the exact pair $p,z$, the $q$ anchor only on $B$, and $|A|\ge3$ with $t\in B$. A binary $e$ would require all of $A$ among the two remaining gaps of $j$. So $e$ is ternary, active at $t$, as required. No other step of these word exclusions needs $t$ to be private.

Consequently both $000$ and $111$ are allowed. Indeed at least one allowed word exists, none is mixed, neither a single one nor a neighboring pair suffices, and $001,110$ cannot both be allowed by opposition since some ordinary helper separates $p,q$. Each ordinary helper now obeys the [single and pair rules of M §11](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md#11-tests-for-two-distinct-singles) on $I$, obtained by counting crossings of those two aligned cuts.

Without a separate link the two outer blocks lie on opposite sides. If $L=P$, the [exact pair argument](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-exact-pair-in-l) works verbatim with ordinary helpers. The cherry identifications use the three distinct ordinary signatures. The two tests in the omission of $T$ use only the single and pair rules, and the pendant expansion for the last $pz$ omission needs no third block of a separator when that helper is binary. There is no call to activity at $t$. Otherwise $L$ touches one side only, say $A$, by the two-link exclusion. Necessarily $t\in B$, since if $B$ is itself a block of $T$, the connected union of the hulls of $A,L$ avoids the $B$ hull and puts $p,q$ with $A$ in all six joint omissions.

Thus after naming sides independently at each binary, the only possibilities when $T$ groups the pair are

* **N.** $T=P+A'\mid F\mid G,\quad A=A'+F,\ B=G+w,\quad A'\ne\varnothing.$
* **S.** $T=P\mid H+R\mid G,\quad A=H+w,\ B=R+G,\quad H,R\ne\varnothing.$

The latter is the remaining case of a separate link. The same assertion applies with $u,v,w$ in place of $p,q,z$, $C,D$ in place of $A,B$, and $z$ in place of $t$.

### The six labels of the two binaries

Suppose $T$ groups both private pairs. We give a shortcut that uses no further information about the sizes of the outer blocks. It is impossible that $j$ separates $P$ from $z$ and $i$ separates $V$ from $w$.

Indeed some ordinary ternary $U$ separates $p,q$ by copying. By the two allowed alignments of $i$, on the three labels $I$ it has, say, $p,z$ together and $q$ separate. The $p,z$ block spans $C,D$. Hence neither of the other blocks can contain both a member of $J$ and an active $j$ label, by the two allowed alignments of $j$. In particular the $q$ block avoids $J$ and has a further label active in $i$.

The $p,z$ block cannot contain all of $J$. This would make it span $A,B$, while one alignment of $i$ makes the $q$ block cross too. So the remaining $J$ labels form the whole third block. It lies on one side of $i$ for the same reason, hence it is exactly $V$. Thus on these six labels the three blocks are

$$
q\mid pzw\mid uv .
$$

Likewise an ordinary ternary separating $u,v$ gives, up to order,

$$
v\mid uwz\mid pq .
$$

They are distinct. Already on these labels the five occupied intersections form a path on all six vertices, contrary to the double-star conclusion for ordinary ternaries.

This excludes **N at both binaries**. To see it, $z$ is on side $D$ of $j$. If the block containing $P$ also contains $V$ then $P$ lies on $C$. Otherwise if $P$ is in $D$, we have $D=P+A'+z$. The other two $T$ blocks $F,G$ each meet $C$, since even the one with $V$ has a further $C$ contact by N. Then $C$ spans $A,B$ although $D$ contains $I$ with an active $A$ contact. This blocks $111$ at $i$. Thus $j$ separates $P$ from $z$, and likewise $i$ separates $V$ from $w$, as prohibited.

### Two separate links or one

We treat the two remaining configurations involving a separate link. We use the eight-column minimum on sixteen labels, with all columns having five states. The binaries $i,j$ have disjoint gap sets $P+z,V+w$, where $P=\{p,q\}$ and $V=\{u,v\}$. The ternary $T$ has gaps $z,w$. The ten remaining labels $X$ supply the private gap pairs of the five ordinary ternaries, so all six binary gap labels are active in each ordinary ternary. Here $+$ denotes disjoint union.

Assume that $T$ groups each of $P,V$ and that both alignments $000,111$ are globally allowed for each binary. A word gives the sides of the three gaps in the orders $p,q,z$ and $u,v,w$, numbering the two displayed blocks by $0,1$. An allowed cut has at most one crossing block in each column. We use [the double-star test](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#connected-ternary-pairs-at-sixteen-labels) for **two ordinary ternaries**. We will not need that test for $T$.

For $i$ take the separate link configuration

$$
i=A\mid B,\qquad A=H+w,\qquad B=R+G,\qquad T=P\mid H+R\mid G,
$$

where $H,R$ are nonempty. For $j=C\mid D$ take either this configuration with the names interchanged or the configuration

$$
C=M+F,\qquad D=N+z,\qquad T=V+M\mid F\mid N
$$

with $M$ nonempty.

We use three observations.

* If an ordinary ternary separates $p,q$, it puts $z$ with one of them. Otherwise all three blocks have further contacts in $A+B$, forcing two crossings of one alignment. The same applies at $j$.
* In any column with a block spanning both active sides of a binary, the other blocks meeting its gap triple must be wholly inside that triple. Indeed an additional active contact would force a second crossing in one of the two allowed alignments.
* If $A=\{w,u\}$ up to exchanging $u,v$, then its isolation by $111$ in $i$ forces every ordinary ternary to group $w,u$. Delete $w$ and restore it beside $u$. This respects $i$ and both gap columns $j,T$, contradicting taxon minimality. The same argument applies with the binaries exchanged.

#### Two separate links

Here $T=P\mid V\mid X$. In $i$ the central block $H+R$ cannot be $V$, since $H,R$ would then be singletons, excluded by the third observation. Likewise in $j$. Therefore

$$
i=H+w\mid R+V,\qquad
    j=K+z\mid L+P
$$

for two partitions $H,R$ and $K,L$ of $X$ into nonempty parts. These partitions agree up to order. Indeed neither $K$ nor $L$ can meet both $H,R$, since then that block crosses both alignments and the other block crosses at least one.

In either order we have exactly the situation of the six-label shortcut above. Thus two separate links are impossible.

#### One separate link

Now $C=M+F,\ D=N+z,\ T=V+M\mid F\mid N$. Thus $P=F$ or $P=N$.

#### The pair lies in $C$

Suppose $P=F$. The two blocks of $j$ have respective contacts $M,N$ away from $P,z$. They must be on opposite active sides of $i$ by its two allowed alignments. In particular $N\ne H+R$, so $N=G$, $M\subseteq H$, and $H+R=M+V$. In particular $\varnothing\ne R\subseteq V$.

Again choose an ordinary ternary $U$ separating $p,q$, with $q,z$ in one block. It exists by copying since $j,T$ group $P$. That block spans $j$, so the $p$ block avoids $V+w$ and has a contact in $M$. Thus the $p$ block crosses $111$ in $i$. Consequently $w$ cannot join $q,z$, and lies in the third block, which is confined to $V+w$ and misses $R$ by $111$ in $i$. Thus all of $R$ joins $q,z$. Now $P,M+V$ of $T$ meet both of the $U$ blocks on $p,q$, through the two private labels and the contacts in $M,R$. This is a four-cycle, impossible.

#### The pair lies in $D$

Suppose $P=N$. Write $I=V+w,\ J=P+z$. Thus $C=X,\ D=J$. The cut isolating $J$ is allowed by $000$ in $j$. The three labels of $J$ have distinct signatures on the ordinary ternaries. For $p,q$ copy one beside the other, and for either with $z$ copy $z$ beside that label. Consequently two ordinary ternaries $U,W$ split $J$ in different ways. A splitter has an exact pair in $J$ and a single member with exterior contacts, since all three labels are active and at most one block can leave $J$.

In their incidence forest the three $J$ labels give a path of three edges with both exact pair vertices of degree two. Thus there is at most one more incidence by the double-star test. There is one through the labels outside $J$, so each of $U,W$ groups all of $I$ and at least six members of $X$ in a single block. This block already crosses the other allowed cut in $j$, namely $111$ which isolates $X$. Consequently the single member of $J$ in each splitter must be in this same block. Otherwise it needs an additional contact, necessarily in $X$, giving a second crossing. But now the two exact pair blocks and the two blocks containing $I$ give four intersections through the three members of $J$ and any label of $I$. This contradiction excludes the last case.

## Six ternaries with one co-owner separating a private pair

The gaps of the two binaries $i,j$ are $p,q,z$ and $u,v,w$, respectively. The gaps of $T$ are $z,w$. The other five ternaries have disjoint private gap sets. Suppose $T$ separates $p,q$. Work in the eight-column minimum at sixteen labels. All proper taxon restrictions and single-column omissions display. We use the private merger cap of five admissions, the shared cap of six and the private move at a single allowed neighbor. Use [the mixed-word exclusion](#disjoint-binary-gap-sets-mixed-words) at each binary. The words at $i$ are in the order $p,q,z$, with sides $A,B$ numbered 0,1. We use also the exclusion of two active links from either binary to $T$.

### The two anchors must be opposite

The [initial argument and exposed-pair test](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#when-t-separates-pq) apply with $t=w$. The five remaining ternaries are active at $p,q,w,z$. The ordinary binary $j$ sees only $p,q,z$ of these.

Suppose both anchors are on $B$. In the notation of [the same-side proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-two-anchors-cannot-be-on-the-same-side), let $11s$ be the sole allowed word, $v_0=1-s$. The omission of $T$ requires both private gaps on 0 and admits $00h$, say. One further omission $d$ requires $p$ on 0 and admits $01v_0$, and a distinct one $e$ requires $q$ on 0 and admits $10v_0$. The two blockers separate $p,q$. These deductions, and the two arguments for $h\ne s$, use activity at $p,q,z$ only. In the case $s=1,h=0$, the ordinary binary has no third block, so the single-against-pair test and its quartet comparisons apply without change.

Take $h=s$. The same proof gives opposite pure anchors for each of $d,e$ at fixed $z=s$, with $p$ reaching side 1 and $q$ side 0 in $d$, reversed in $e$. If both are ternaries the exposed pairs yield the same contradiction at the median. Thus up to exchanging $p,q$ take $d=j$. The exposed pair gives $w\in A$. Write

$$
A=A'+w,\qquad B=B_p+B_q,\qquad T=A'\mid p+B_p\mid q+B_q,
$$

where both $B_p,B_q$ are nonempty and $|A'|\ge2$. Put $U=\{u,v\}$. The two blocks of $j$ are $p+(B\setminus U)$ and $q+(A'\setminus U)$, with $z$ added to the first if $s=1$ and the second otherwise.

If $s=0$, the two exposed-pair displays have $z$ on side 1. Thus each of the four ternaries other than $T,e$ groups $p,q,w$. In the omission of $e$ with word $101$, changing $q$ to 1 is allowed locally. The common block in each of the four already crosses, $T$ permits the change, and the $p$ block of $j$ stays pure on side 1. The private move gives a contradiction.

Now $s=1$. In $j$ the set $A'\setminus U$ is nonempty by the anchoring of $q$ on side 0. In $e$ the block on $p$ contains $w$ by the exposed-pair test, just as in the same-side proof. The block containing $z$ in $e$ reaches side 1 independently of $z$. Otherwise $z$ would be paired just with $q$, and neither that pair nor the remaining pure block would supply a second crossing at $100$.

The four other ternaries group $p,q,w,z$. Indeed in the omission of $j$ at $010$ we have the cherry $p,w$ after dropping $z$. Reinserting $z$ inside this cherry is impossible, since its path to $B$ in $e$ must avoid the $p,w$ path. In the omission of $e$ at $100$, the cherry $q,w$ after dropping $z$ also persists. Here the path from $z$ to $p$ in $j$ must avoid the path from $q$ to $A'\setminus U$. Thus the four ternaries group $p,q,w$. Each of their omissions admits $111$, since $T$ blocks $00*$, $j$ blocks $010,110$, $e$ blocks $100$, and a mixed word in the layer ending in 1 converts to $111$. A retained common block on $p,q,w$ already crosses at $010$ and at $111$. The change of $z$ forces it to belong to this block too. Every other block of one of the four lies wholly in $A'$ or wholly in $B$.

At $001$ omitting $T$, the $p$ block of $j$ and the $q$ block of $e$ both reach the exterior of the $A$ side. Thus $A'\setminus U$ and any $A'$ contacts of the $p$ block of $e$ are disjoint, by the median of $p,q$ and that exterior. At $111$, use the median of $p,q$ and the exterior of the $B$ side. The $p$ branch contains $z$ and all of $B\setminus U$ by $j$, while the $q$ branch contains all $B$ contacts $R$ of the $q$ block of $e$. In particular $R\subseteq U$, and $z$ lies in the third block $F$ of $e$. Since this block is pure at the fixed value $z=1$, all labels in $A'\setminus U$ are gaps of $e$, and $R\ne\varnothing$ by the anchoring of $q$. Thus $|A'|\le4$ and $|B|\ge8$. Also $B_q\subseteq U$. Otherwise the two blocks of $j$ link the $p,q$ blocks of $T$ and the $q,A'$ blocks respectively.

In fact $F\setminus\{z\}\subseteq B_p$. At $111$ the path of $F$ avoids the path from $p$ to the exterior, so lies on the $p$ branch, further on the $z$ branch at the median of $p,z$ and the exterior. It contains a member of $B_p$, since the only possible exceptions among $B\setminus U$ are two gaps of $e$. If it also met $B_q$, both blocks of $T$ on $p,q$ would have to cross into that $z$ branch.

We can therefore assemble a display. Make a central fork with one branch for $w,A'$, one for $p$ beside the group $z+(B_p\setminus R)$, and one for $q+B_q$ with $R\setminus B_q$ attached at the base of this last branch. This last difference has size at most one. The first branch gives the $i$ cut. The $p$ block of $T$ may reach to the base of the third branch without hitting $q+B_q$. The $q$ block of $j$ extends between the first and third branches while its other block stays on the second. In $e$ the $p$ block extends between the first and second, the $q$ block stays on the third and $F$ stays with $z$.

For the four remaining ternaries any block outside the common one in $B$ is contained in $B_p$ or $B_q$ by the quartet with $p,q$ in $T$. Such a block cannot connect $R\setminus B_q$ to $B_p\setminus R$. Indeed if the former is present then it and $B_q$ already exhaust $U$, so the latter set lies in $B\setminus U$. They lie on opposite branches of the median in every $111$ display retaining that ternary. Use proper restrictions for $A'$, $B_p\setminus R$, $B_q$ with respective markers $w,z,q$, grafting beside the marker. Every extending state of the four contains all three markers. For the other columns each attached set has at most one active block per column. This gives the full display and excludes equal anchors.

### Opposite anchors

Use the [two opposite anchors](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-two-opposite-anchors), writing

$$
A=L+w,\quad B=M+N,\qquad T=P\mid Q\mid N,\quad P=L+p,\quad Q=M+q .
$$

Here $L,M\ne\varnothing,\ |N|\ge2$. The sets $D,E$ consist of omissions retaining $i,T$ with a display in which no $i$ edge can put $q$ on 1 for D, or no such edge can put $p$ on 0 for E. The displays may differ. Both are nonempty, their union has at least four members, and a singleton in either set lies outside the other. After deleting $z$ the two orders in $E$ are, for $a\in L,b\in M,c\in N$,

$$
bq\ \text{—}\ aw\ \text{—}\ p\ \text{—}\ c \quad\text{or}\quad bq\ \text{—}\ p\ \text{—}\ aw\ \text{—}\ c .
$$

In $D$ the three branches contain $L+p,\ q+w,\ M+N$. The only common quartets are $ap\mid bq,\ aw\mid bc,\ pc\mid qw$. Call the five other ternaries ordinary. A column has both tests when it must be compatible with the D shape and with an E shape, ignoring $z$. In an assembly, an attachment with exterior marker $a$ uses a display restricted to the attached labels and $a$, grafting by the edge formerly leading to $a$. This records any required extension out of that set by a block containing the marker. A column having only one active block there can extend freely. Unlike them the binary $j$ misses $w$.

We use the following preliminary reductions when $T$ groups $u,v$, independently of this separation argument. In the notation at $j$ the two possibilities are

* N, with $T=(\{u,v\}+H)\mid F\mid G$, $j=H+F\mid G+z$, $H\ne\varnothing$.
* S, with $T=\{u,v\}\mid(H+R)\mid G$, $j=H+z\mid R+G$, $H,R\ne\varnothing$.

In each, both uniform words are allowed at $j$. In S necessarily $N=\{u,v\}$, and $H=L$ or $M$. Indeed $i$ separates $w$ from $u,v$, so its two blocks have to reach opposite sides of $j$ on their active parts $L,M$, which are both nonempty. In N if $G=Q$ then $u,v\in L$, since otherwise $N\setminus\{u,v\}$ and $L$ would both be opposite $M$ in $j$, violating one uniform word. If $G=N$ and $u,v\in M$ the same argument gives $M=\{u,v\}$.

If instead $T$ separates $u,v$, the result on equal anchors and its exposed-pair consequence apply at $j$ too. Its side containing $z$ is $G\setminus\{u\}$ together with $z$, for one $T$ block $G$, after naming $u,v$ accordingly. The other two blocks together lose just $v$. Thus in all cases apart from S, the side with $z$ consists exactly of $z$ and the active part of one arm block $G=P,Q,N$. The active part of $N$ is nonempty. When $G=P$ and $j$ is retained in $E$, the whole of $L$ must be gaps of $j$, by $ap\mid cq$. Similarly $G=Q$ and retention in $D$ require all of $M$ missing by $bq\mid cp$.

#### The extra merger when the ordinary columns group $q,w$

Suppose all five ordinary ternaries group $q,w$. The $j$ block on $q$ then misses $L$. Otherwise in every omission retaining $j$ we could merge $w$ into that block. Without $i$, attach $w$ beside $q$. With $i$, slide $w$ along the path toward $q$, stopping just on the $A$ side of the $i$ cut if $q$ is beyond it. The $j$ path from $q$ to its contact in $L$ then reaches the attachment. The new $i$ paths stay on their own side of the cut. All ordinary paths to $w$ can use the old subtree containing $w,q$, and $T$ has a gap at $w$. This contradicts state minimality.

Write primes for the active parts in $j$. When $j$ occurs in an $E$ display, the preceding reductions leave just

| Form | Two blocks of $j$ | Extra information |
|---|---|---|
| A | $p,q,M$ against $z,Y$ | $Y=L$ or $N'$. The other one of $L,N$ is missing. |
| B | $p,z$ against $q,M',N'$ | $L'= \varnothing,\ N'\ne\varnothing$. |
| C | $q,z,M'$ against $p,L',N'$ | $N'\ne\varnothing$. If retained in $D$, then $M'=\varnothing$. |

For A with $Y=N'$, the whole of $L$ is missing and $M$ is active, either by the reduction for N or by the two different missing blocks in the separating case. In S only $Y=L$ survives. In C with $L'$ empty, the separated case has one gap in each of $L,M$. In the grouped case N both gaps $u,v$ make up $L$. Both possibilities have $N'=N$.

#### Ordinary columns in order E

First assume every ordinary ternary groups $q,w$ and every ordinary ternary and $j$ occurs in some E display. In particular this includes every case with at least two E omissions and that grouping. Use the forms J, Z and R of [the seven-ternary proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#allowing-the-missing-arms). In J the common block contains $p,q,w$. In Z the pair $p,z$ is exact and $X$ contains $q,w$ and an arm contact. In R, apart from $z$, we have $X=q,w$, $Y=p$ with a subset of $N$, and $W$ local to an arm. Call R respectively $\mathrm R_x,\mathrm R_y$ for $z$ in $X,Y$. A tag names the arm contacted by $z$ in a block outside the J common block or in the R block $W$. A state avoiding the $q,w$ block and having contacts in two arms would have two distinct projections on the $q,w$ path. A block on $p$ separate from $q,w$ with an arm contact must reach $N$ and requires the first order. Its opposing $q,w$ block cannot then have any $L$ or $M$ contact in the common test. Even in the E test alone an $M$ contact would cross the original $i$ cut, forcing the private gap $p$ by its $N$ contact. An $N$ contact is impossible since it would have to cross into $N$ together with the block on $p$.

We can allow additional $L$ contacts of $X$ in R in the E test alone. They extend through the marker $w$ and do not weaken any E exclusion in the table of the seven-ternary proof. Such a column has its third block $W$ in $M$. Indeed if $W$ meets $L$ or $N$, all of $M$ is missing and $Q$ is a leaf in a five-contact graph with a private gap. The five contacts are $X$ at $P,Q$, the $p$ block at $P,N$ and $W$ at its arm. This observation avoids requiring a double-star assertion without a count of repeated contacts.

Here is the incidence check for the choice of exterior marker on $N$ in [the E assembly](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#assembly-in-order-e). Suppose R has $W$ in $N$ and Z has both $X$ and its third block meeting $N$. Then $L,M$ are singleton gaps of R, both seen by Z. Hence Z has $X$ meeting $P,Q,N$, its pair $p,z$ meeting $P$, and its third block meeting $N$. This leaves all Z gaps in $N$. The degree-two vertex $P$ is vacant, so we have a full split as in [the split and incidence estimates](https://github.com/mahdip72/left-to-solve-biology/blob/919bf81c0714e2539063bfdd6dfbd26ae94be85c/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-11.md#connected-ternary-pairs-at-sixteen-labels). The $T$ leaf $Q$ and the Z leaf in $N$ give two repeated contacts. At most the three sole witnesses may be lost from a minimal obstruction after replacing $T$ and Z by the full split. Both Z gaps survive and require new singleton states. They cost two of four remaining excess blocks, so $E\le2$ at thirteen or more labels, with $E+e\le2$ by counting the 32 states available. This contradicts the seven-column bound and justifies the choice without assuming that $T$ has a private gap.

#### Incorporating the binary into the two orders

For the ordinary columns, use [the table of excluded pairs](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#allowing-the-missing-arms). Its D entries are used only for columns with both tests, and the E entries allow the extra $L$ contacts described above. These are the rules for inserting $j$.

* Form B has the exclusions and assembly of Z reaching $N$. In E its $q,N'$ path forces the pair $p,z$ to stay on the $p$ branch. In D the block from $q$ to $N'$ occupies the fork. No internal marker constraint arises in any arm since all active arm labels of $j$ are in one block.
* Form C with $L'$ present behaves in E as a tag $M$. The paths connecting $p,L',N'$ require $z$ to stay on the $q,M$ branch. With $L'$ absent it has the E exclusions of $\mathrm R_x$, using $q,z,M'$ against $p,N'$. In particular it forbids a tag $N$ and a Z reaching $N$, as seen directly from the path $p$ to $N'$. In either version, if retained in D, $M'$ is empty and $z$ must be on the $q,w$ branch, by the same path. Thus its D exclusions are those of $\mathrm R_x$. For the E construction a tag $M$ puts $z$ with $M$ beside $q$, or the rule for $\mathrm R_x$ puts it with $L$, with $M$, or on the open stem between the two forks. These positions work since in the latter case $j$ has no contact in $L$. Again each separate arm has at most one active block of $j$.
* Form A has the D rule of a tag on its arm $Y$, by avoidance of the path $p,q$. In the first E order the same avoidance puts $z$ on that arm's branch. In the second it may lie on either of the two branches $L+w,N$, or their intervening stem on the far side of $p$. In particular tag $M$ is impossible with A. The second E order here does not allow any Z or $\mathrm R_y$, since $p,z$ would have to be paired against $q,w$.

There is just one adjustment to treating A as a tag also in E. Suppose an ordinary column bears the opposite tag among $L,N$. This pair excludes D and requires the second order in E. If an ordinary column requires the first E order, or pairs $p,z$ against $q,w$, retaining all three would now exclude E too. But the D omissions belong to the pair and the E omissions would belong to the triple, contrary to the union count. An $\mathrm R_x$ requires the first order since its $p$ block must have an $N$ contact. Thus all ordinary columns are J, with any tags on a single arm whenever any two can be retained in E. In this situation use the second E order with $z$ in that arm, attaching $M,L,N$ with markers $q,w,p$ respectively. In $j$ the connection of $z$ to the other arm stays beyond $p$, avoiding $p,q,M$. The J extensions use the specified markers, and $T$ has $L+p$ between $M+q$ and $N$. If there are only two E omissions, an ordinary tag matching A would pair with the opposite tag to exclude both D and E by the ordinary rules, impossible. An ordinary tag $M$ would exclude both orders with whichever of A and the opposite tag is on $L$. Thus the same construction works then too.

With that adjustment, if no pair excludes E, use [the E assembly](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#assembly-in-order-e) with the indicated binary roles. The exceptional marker on $N$ when some Z reaches $N$ is needed only if that Z has another block there. Form B never needs it, and the incidence check above covers any ordinary Z needing it. For C acting as a tag $M$, it suffices to put $z$ in the $M$ attachment beside $q$. For A the whole active part of its tagged arm is in the $z$ block. A tagged arm includes $z$ in the set being grafted unless an explicit different placement is given. Thus these attachments create no new requirement on the internal display of an arm.

In particular this excludes at least three E omissions when all five ordinary columns group $q,w$.

#### Two omissions of each order with this grouping

Assume each order has at least two omissions. All six helpers have both tests. If a pair excludes E it consists of the two E omissions. Any pair excluding D and meeting it would reduce the union to at most three, so is impossible. The preceding adjustment handles opposite tags involving A.

For clarity, $j$ must itself occur in the E-excluding pair. The ordinary exclusions leave only Z with tag $L$, $\mathrm R_y$ with tag $L$ or $M$, or tags $M,N$, by [the pair reduction](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#reducing-the-pairs-that-exclude-e). In each such pair there is a tag. C conflicts in D with that tag. An extra B would make another excluded pair with it, as would A with one of the two columns, using the adjustment for opposite tags. The remaining possibilities are the following. Each uses the D tree with branches $L+p$, $q+w$, $M+N$, with $M$ on the exterior side against $N$ in the last branch. The unmentioned ordinary columns are untagged J, except as specified.

1. B with tag $L$, or A tagged $L$ with Z. Put $z$ on the $L+p$ branch. In B, $L$ consists solely of the missing label $u$, so the tagged block contains $z$ and this label. In A, the entire $L$ is together with $z$ in $j$, against $p$ and the exterior. The Z block on $q,w$ cannot reach $L$ in A, since its extension toward such a contact would conflict with the pairing $p,z$ against that contact and the exterior. More explicitly, the D display retaining both would require $p,\mathrm{ext}\mid z,a$ and $p,z\mid\mathrm{ext},a$ for such $a$. In B the binary itself has no $L$ contact. Thus attach $L+z$ beside $p$, with $p$ as marker. The tagged state is local there and the $p,z$ path does not meet the $q,w$ state. Use $q$ for separate attachments of $M,N$. In B the tagged column, if R, has $M$ missing and every active $N$ label with $p$, so needs no internal marking there.
2. A tagged $L$ with $\mathrm R_y$. Put $z$ with $L$. Use $p$ as marker on each arm. The R block joining $p,z$ extends freely, its $q,w$ block is local to the cherry and its third block local to one arm.
3. A tagged $N$ with tag $M$. The latter is J since an R so tagged would miss $L$, already missing in $j$. Mark the $M+N$ branch by $r$ outside. In a D display retaining this pair, every $M$ contact in $j$ belongs with $r$ against $z,N'$. Thus along $r$ to $z$ every $M$ projection precedes every $N'$ projection. Since the $N$ hull avoids $r+M$ by $T$, this puts all $N$ beyond the last $M$ projection. The tagged J has $z$ with an $M$ contact, so no $N$ contact can be in its state on $r$. Use the proper restriction on $M+p+z$, with $p$ representing $r$, inserting the $N$ attachment on the final edge to $z$. The $N$ marker is $z$. This realizes the two indicated constraints and the $T$ constraint. Every untagged J has $p,z$ together, with any other block local to an arm. Attach $L$ beside $p$ as usual.
4. C with $L'$ present and an $\mathrm R_y$. This is already impossible. Since $M'$ is empty, $M=\{u\}$ is active in every ordinary column. In $\mathrm R_y$ the $u$ label can only belong to $W$, which cannot be a whole nonsingleton inside this one-label arm.

These exhaust the pair list. Indeed B cannot have a tag $M,N$ partner by its D exclusion, C with $L'$ absent cannot have any such partner, and any additional Z, R or tag in cases 1–3 would yield another E exclusion or a D exclusion meeting this pair. In case 4 any tag or Z would exclude D with C, and a further $\mathrm R_y$ would exclude E with C. Hence the grouping case with at least two omissions of each order is excluded.

### A single E omission

Write $e$ for this omission. Then at least three omissions belong to D. We give the argument separately to allow an ordinary column missing from the E test.

#### When an ordinary column separates $q,w$

In a D display retaining such a column, the exposed cherry after dropping $z$ forces one of $q,z$ and $w,z$ to be an exact block and an actual cherry. If it were $q,z$, at least two D omissions retain the column, forcing every other ordinary ternary and $j$ to group $q,z$. This would permit copying $z$ beside $q$. Hence the exact pair is $w,z$, and all ordinary columns group $w,z$. Any D display retaining this column and $j$ requires $j$ to have the exact block $q,z$. Indeed a side $G=P$ carrying $z$ would have $p,z$ against $q$ and a contact in $N$, impossible at the fork. A side $G=N$ or the S form would have $z$ with an arm contact against $p,q$, also impossible since that arm contact lies outside the branch $q,w,z$. For $G=Q$ the active part of $M$ must be empty. The only possible source of this pair is the opposite-anchor case at $j$, with $M=\{u\}$.

We treat this together with the same binary pair when all ordinary columns group $q,w$.

#### The pair $q,z$ in the binary

Here $j$ has $q,z$ against $p,L',N'$, with $N'\ne\varnothing$ and $M=\{u\}$. In any D display retaining $j$, the path $p$ to $N'$ forces $z$ onto the branch $q,w$. For each ordinary column take such a display retaining that column as well. Under either grouping in the preceding paragraphs each ordinary column satisfies one of the following descriptions.

1. When $p,q$ are together their block extends through the fork. Any other block on the three labels $q,w,z$ is the local pair $w,z$. Other blocks are local to $L$ or to $B=M+N$. For a column grouping $q,w$, the remaining possibility of $z$ outside the $p,q,w$ block is impossible, since reaching an arm from $z$ would hit the fork.
2. When $p,q$ are separate, the block of $p$ can reach $L$ only, reach $B$ only, or use the exact pair $p,z$. It cannot reach both sides since crossing the active cut of $i$ would force the private $q$ whenever $q$ has an active companion there. Such a companion is $w$ in the grouping case, or an arm label when $w,z$ is an exact block.
3. If $w,z$ are an exact block with $p,q$ separate, the $q$ block has to reach an arm. Thus the $p$ block cannot reach $B$ as that would also use the fork. It follows that $p$ has all active $L$ labels and $q$ all active $B$ labels. Indeed $u$ is active, and reaching both $L$ and $B$ from $q$ would force $p$ by its active companion in $L$.
4. With $q,w$ together and $p$ separate, if the $p$ block reaches $B$ or contains $z$, the $q,w$ block is local to its branch since the $p$ block uses the fork. The third block is local to $L$ or $B$ and cannot contain $z$, since it would also need the fork to reach its arm. When the $p$ block reaches $B$ in a column with the E test too, the $p$ block has contacts only in $N$, so the third block must contain $u$ and be local to $M$, impossible since $M=\{u\}$. The exact $p,z$ with $q,w$ local would require a third block covering both $M$ and an active $N$ contact or leaving $L,M$ entirely missing in the common test. Both are impossible. Thus only the exceptional column $e$ can require a $p$ connection out to $B$. If instead $p$ reaches $L$ and misses $z$, the $q,w$ block cannot meet $B$ since the crossing would force $p$. It can meet $L$, or else that entire active side belongs with $p$ or with the third block. The third block cannot cross $L,B$ by the same private argument, and contains every active $B$ label.

For the construction put $z$ immediately above the cherry $q,w$ if all ordinary columns group $q,w$. If some separate $q,w$, use the cherry $w,z$ beside $q$, since all five then group $w,z$. Attach $L+p$ and $M+N$ as the two other branches. Normally use the restriction on $L+p+q$, with $q$ as exterior. The possible exception is a column extending from $p$ out to $B$ or $z$ with a competing pure $L$ block. It can only be $e$ by the preceding tests. Attach $L$ beside $p$ using $p$ as marker in that case. Every other column extends there through $p$, since aside from the exceptional column the common tests give either a $p,q$ block or the separated form of item 3. The other possible extension into $L$ from $q,w$ with $p$ separate would itself fail the common test. In the binary $j$ only its $p$ block meets this branch.

Use a proper restriction to $B+q$, grafting the $B$ branch by the marker $q$. This records both the $T$ requirement and any ordinary extension through $q$. The binary sees only its $p$ block in $B$. The sole possible exception is an extension from $p$ to $B$ in $e$ with a competing block in $B$. In that case the $q,w$ state is local to its branch and the third block cannot join $u$ to $N$, since the extending block would then have to meet $N$ as well, impossible in a D display with $T$. Attach $M=\{u\}$ and $N$ separately with marker $p$ in $N$. Every other ordinary column then extends through $p,q$ together or, in item 3, has only one active block in $N$. The required paths on the central fork are disjoint within each column by the descriptions above. This constructs a display.

#### The other possibilities when the ordinary columns group $q,w$

The binary in D with $G=Q$ has just been handled. Form A remains possible, or $G=P$ with any active part of $L$. This list also covers an omitted $j=e$, by the extra merger and the preliminary reductions.

For A, at least two omissions deny $q$ on 0. Outside the sole E omission, in a joint omission doing this the displayed cut would have $p=0,q=1$. Changing $q$ to 0 causes no new double crossing. Each ordinary $q,w$ block already crosses, as does the $p,q$ block of $j$ if present, and $T$ allows the change. Thus omission of $T$ denies $q$ on 0. For the same reason it must use $p=q=1$, with the $z$ block of $j$ spanning the cut. This means $z$ is opposite its tag $Y$.

Every ordinary column must then group $z$ with $q,w$. For $Y=N'$, in this omission the $q,w$ block crosses and a separate $z$ block must reach only $L$, as $p$ is on side 1. In a D display retaining this column and $j$, the latter puts $z$ on the $M+N$ branch. The $z$ block uses the fork. Thus the $q,w$ block is local there, and $p$ needs a separate block, which must reach $B$ by the omission of $T$. This too uses the fork. For $Y=L$, the omission of $T$ forbids grouping $p,z$ against $q,w$, since $j$ pairs $p,q$ against $z$ and the exterior of the side 1 branch. Hence any separate $z$ block must reach $B$. In D, $z$ is on the $L+p$ branch, so the very same fork argument forces another use of the fork by the $p$ block. This proves the grouping. In the omission of $T$ move $z$ just across the cut to the side of its tag. The paths of its ordinary block all reach this cut, as does its block in $j$. After this, $j$ no longer prevents the private move of $q$ to 0, impossible.

It remains to consider $j$ with $p,L',z$ against $q,M',N'$. The $q$ block reaches $N'$, so $z$ is on the $L+p$ branch in every D display retaining $j$. If $L'$ is nonempty, necessarily $e=j$. First treat $e=j$ whether or not $L'$ is empty. Every ordinary column has both tests. Since D can retain $j$ with any one of them, there are no tags $M,N$ and no $\mathrm R_x$. E retains all five ordinary columns, so if a tag $L$ occurs there is no Z or $\mathrm R_y$. In that case attach $L+z$ beside $p$, using $p$ as marker. A tagged R uses its $p$ block out to $N$, without any other active block there. Otherwise make $p,z$ a cherry and attach $L$ beside it, with marker $q$. In this case every ordinary Z records its $L$ contacts through $q$ and every $\mathrm R_y$ sees at most one block in $L$. The cherry can extend in $\mathrm R_y$ without meeting the $q,w$ cherry. In either case the whole first branch is local to the $p$ block of $j$. Attach $M,N$ separately using $q$ as marker. If an $\mathrm R_y$ has its third block in $N$, instead use $p$ there. Then no Z can need a marker in $N$ by the earlier incidence check. This gives a display.

Finally let $e\ne j$, so $L=\{u\}$ and $j$ has the pair $p,z$. Every other ordinary column with both tests is untagged J or Z. Indeed the D pair rules and E with $j$ forbid all tags and $\mathrm R_x$. An $\mathrm R_y$ cannot miss $L$ and its pure third block cannot fit there. A Z contains $u$ in the $q,w$ block, forcing $p,z$ together against $u$ and the exterior in D. Choose a D display retaining $j,e$. If any Z occurs, the same pairing is permissible for $e$, by a D display retaining $e$ and that Z. The placement on the first branch does not require $j$ there as a witness. The Z forces $z$ on the first branch by the fork test. Use that pairing, or the placement in the chosen $j,e$ display in the absence of Z. This realizes the first branch, since the other ordinary columns group $p,q,w,z$ or have exactly the indicated Z pairing. The $q,w$ cherry gives the second branch.

For the $B$ branch at most one state of $e$ extends to the exterior. If it contains $q$, use $B+q$ with marker $q$, simultaneously recording the $T$ requirement. This also works when no state extends. If the extending state does not contain $q$, it uses the fork, so the $q,w$ state is local to the cherry. The extending state cannot contain $u$, since the crossing of $i$ would force the private $q$ by its companion $w$. Hence $u$ belongs to the third block, which cannot itself extend to $B$. Thus there is just one active block of $e$ in $B$ and no internal constraint. Use the same restriction on $B+q$. The other ordinary J and Z extensions are all recorded through $q$. The binary uses just one block in $B$. This finishes the single E case.

### Ordinary separators of $q,w$ with at least two E omissions

Suppose some ordinary column separates $q,w$ and $|E|\ge2$. At least one D omission retains a separator unless the sole separator itself is the sole D omission. Defer this last situation. If $|D|\ge3$, the argument for a single E omission already applies. It gives the binary pair $q,z$ with all ordinary columns grouping $w,z$. The construction there has no exceptional ordinary column when every column occurs in E. Thus take $|D|\le2$.

For every ordinary column with both tests, use the [common quartets and the exact-pair analysis](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-last-case-with-at-least-two-omissions-of-each-order). In particular a separator in a D display requires a cherry $q,z$ or $w,z$, an exact block of that column. With $q,z$ exact it groups $p,w$, and its third block is local to one arm. With $w,z$ exact it either groups $p,q$ with the third block local to an arm, or has $p$ with $L$, $q$ with $M$ and all $N$ missing. These conclusions follow from the displayed common quartet list even if the D test is a display after deleting $z$. Two separators with different exact pairs cannot be retained together in E. In the case of two genuine pairings the quartets already disagree. In the remaining case the split at $L+w$ needs $z$ outside for the $q,z$ column and inside for the $w,z$ column.

#### A retained cherry $q,z$

Every helper in the D display groups $q,z$. A helper $V$ separating $q,z$ is necessary by copying and is the omitted column of that display. If D has two members they are $V$ and the specified separator $U$ with the exact pair. If D has just one member, deletion of $z$ in the full family gives a D display ignoring $z$, since $z$ can be restored beside $q$ after omitting $V$, and this omission denies $q$ on 1. Thus every ordinary column has the common tests. In either count U and V occur together in E, by the union count or because $V\notin E$ in the singleton case.

If $V$ is ordinary it cannot split $q,w$, by the two-pair test. Since $j$ groups $q,z$ and was retained in D, it has precisely the pair $q,z$, with $M=\{u\}$. In that D display every other ordinary column groups $q,w,z$ or uses the exact pair $q,z$. With two D omissions, $U$ is the only exact pair of this type, by the D display omitting $U$. The triple groups are untagged J or $\mathrm R_x$. In fact $\mathrm R_x$ cannot occur since it must miss $M$, or have a whole block in the singleton $M$. Column $V$ has a tag, as $p,z$ against $q,w$ contradicts $p,w$ against $q,z$. By projection in E that tag is $M$. This excludes a second D omission retaining $V,j$, since $j$ puts $z$ on the $q,w$ branch and $V$ on the $M+N$ branch. In the remaining case build the first E order. Attach $M+q+z$ with marker $w$, $L$ beside $w$ and $N$ beside $p$ with those markers. The exact $q,z$ pairs are local. The only extensions of the indicated ordinary columns from $M+q+z$ contain $w$. The binary has just the local pair and its other state, and does not constrain the internal marking in any arm. This realizes all columns.

If $V=j$, all other ordinary columns group $q,w,z$ or use the exact pair $q,z$, so are untagged J, $\mathrm R_x$, or have that pair. The binary separates $q,z$. Its $z$ side cannot be $G=P$, since retention in E would require the pair $p,z$ against $q,N'$, forcing $z$ onto the $p$ branch and contradicting the pairing $q,z$ against $p,w$. A $z$ block with contacts in $L$ or $N$ against $p,q$ is impossible as well. In the first order its path must avoid the $p,q$ path and therefore cannot put $z$ nearer $q$ than $p$ projects on the $q,w$ path. In the second order either contact is beyond $p$. This leaves S with the side $M+z$ against $p,q,L$, and $N=\{u,v\}$.

Use the first E order again, now attaching $M+q+z$ with marker $p$. The $p,w$ blocks of the ordinary pairings and the common blocks of J are recorded, as is the binary connection of $q$ to the exterior. In an $\mathrm R_x$ one must extend $q,z$ past a possible pure block in $M$. This extension can use the path from $q$ to $p$, since the binary keeps that path off the entire hull of $M+z$. The other two arms use their usual markers $w,p$. This gives the contradiction.

#### A retained cherry $w,z$

We may now assume that no D display retaining a splitter uses the other cherry. Any D display retaining both this cherry and $j$ requires the exact binary pair $q,z$ and $M=\{u\}$, as before.

First suppose this is the binary. Whenever $j$ and a splitter with $w,z$ occur together in E, $L'$ must be empty. Otherwise the path joining $p,L',N'$ puts $z$ on the $q,M$ branch. This is incompatible with $w,z$ against $p,q$, and with $z$ inside $L+w$ for the other form. Such simultaneous retention in E follows when there is a sole D omission from $|E|\ge3$. For two D omissions we use a direct argument instead.

With two D omissions, all ordinary columns have the common tests. Every ordinary column grouping $q,w$ also groups $z$ with them. Otherwise it must be a tag, Z or $\mathrm R_y$. The last is impossible at $M=\{u\}$. A tag or Z is incompatible in D both with $j$ and with the specified cherry. Indeed both put $z$ on the $q,w$ branch and the tag or Z requires another branch. The two D omissions could not cover both of these pairs. Thus all ordinary columns group $w,z$. Use the earlier D assembly for the binary pair, with all ordinary columns having both tests.

With a sole D omission and $j$ retained there, we have $L'=M'=\varnothing$, hence $L=\{v\}$, $M=\{u\}$, and $N$ has ten labels. Let $d$ be the omitted ordinary column. Every other ordinary column is untagged J or has the exact $w,z$ against $p,q,u,v$. Indeed the triple groups cannot be $\mathrm R_x$, since neither singleton arm can be missed, and a split $p,q$ in a $w,z$ column would require missing $N$. The third block of each pairing must lie in $N$. Take an E display retaining a pairing and $j$, necessarily also retaining $d$. It has the first order because the second would put the $p,N$ path of $j$ across the connection of $z$ to $q$ if $w,z$ pair against $p,q$. In this first order $w,z$ are a cherry, since their path avoids the subtree on $p,q,u,v$. Preserve the entire tree after contracting the $N$ attachment to a leaf, ignoring $z$ initially to identify the attachment. The cherry keeps $z$ outside $N$.

Rebuild $N$ by a proper restriction. Any extending block of $d$ from $N$ contains one of $p,q,u,v$. Otherwise it joins $N$ only to $w$ or $z$, occupying the path between these branches. The three labels $p,q,v$ on distinct branches off that path would have to belong to at most two other blocks of $d$, impossible. Use such a member of $p,q,u,v$ as marker, or $p$ when no $d$ extension is needed. Every other ordinary extension contains all four, while $j,T,i$ have only one active block each there. The retained skeleton and this attachment give the full display.

Finally suppose the binary does not have the pair $q,z$. Then the indicated D display omits $j$. All five ordinary columns have the common tests, and each groups $w,z$. Each therefore has an exact pair as described above or is untagged J or $\mathrm R_x$. With two D omissions the specified splitter and $j$ are those omissions. With one D omission there are at least three E omissions, all retaining $j$. Thus an E display retains $j$ with any specified splitter. Use the preliminary binary list and the following cases.

* A binary with $G=P$ would require $p,z$ as an exact pair against $q,N'$, putting $z$ on the $p$ branch in E. This cannot realize either form of the splitter. S with $M+z$ is also impossible since it puts $z$ on the $q,M$ branch.
* For $G=Q$, the $q,z,M'$ block forces $L'$ empty as in the binary-pair case. In the separating case $L=\{v\}$ and $M$ contains $u$, so there is no $\mathrm R_x$. In the grouped case N, $L=\{u,v\}$ and $M'=M$. Here any $\mathrm R_x$ misses $M$ and has $W=L$. Use the first E order with $w,z$ as a cherry beside $L$. The binary joins $q,z,M'$ against $p,N$, as does an $\mathrm R_x$ with $q,w,z$ against its $p,N$ block. Use markers $p,q,p$ in $L,M,N$. In an ordinary column with the exact pair $w,z$ and $p,q$ separate, its two other blocks extend through $p,q$ and miss $N$. In a pairing column the extension uses their joint state. The third blocks are local, as required.
* For S with $L+z$, the split version missing $N=\{u,v\}$ is impossible. Use the first E order attaching $L+w+z$ with marker $q$, $M$ beside $q$, $N$ beside $p$. The binary uses only one active state on this attachment. All ordinary extensions from it contain $q$, including those of $\mathrm R_x$.
* For $G=N$, the attachment of $z$ against $p,q$ requires the second E order with any splitter retained. No $\mathrm R_x$ is possible. With two D omissions a second D display would retain it and $j$ with incompatible branches for $z$. With one D omission we can retain it, $j$ and a splitter in E, yet it requires the first order. If $L'$ is empty, put $w,z$ together beside $L$, with markers $p,q,p$ in $L,M,N$ as above. The binary reaches from $z$ into $N'$ beyond the attachment of $p$, against $p,q,M'$.
* For $G=N$ with $L'$ present, $z$ must be on the $N$ branch in the second order, by the path connecting $p,q,L'$. Only the paired version against $p,q$ is possible in an ordinary splitter. Its $p,q$ block cannot reach $L$ or $N$, by the path $w,z$. This holds for every such column by retaining it with $j$ in E. Use the second order with $z$ on $N$, attaching $M$ beside $q$, $L$ beside $w$ and $N+z$ with marker $w$. The binary reaches $L'$ and $M'$ through its $p,q$ state and keeps $N',z$ local. The pairing states extend into $N+z$ through $w$, and untagged J uses all the markers.

This eliminates all cases with an ordinary separator retained in D.

### Clarification of the third attachment in the seven-ternary argument

This observation also applies to [the template in the seven-ternary proof](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#one-d-omission-and-at-least-three-e-omissions), with its $t$ in place of $w$. In the first E order let $N^*=N$, adding $z$ if assigned there by a tag $N$. Use $p$ as exterior marker for $N^*$, attaching it beside $p$.

To justify the choice, the $N$ hull avoids the path from $p$ to $L$ in $T$. Thus after dropping $z$, $N$ is a single pendant branch at the fork on the way from the exterior to $p$. There is no other arm in that branch in the first E order. For a tag $N$, $z$ belongs to the same branch. For J the connection to its tag avoids the subtree on the three poles. For a tagged R, its tagged block must avoid the path from $p$ to the $N$ contact of the other block. This forces $z$ beyond the $p$ fork as well. In the present case a binary tag $N$ avoids the path from $p$ to $q$, giving the same conclusion.

In particular $N^*$ itself is pendant in the template. If a block of the exceptional ordinary column $d$ extends out of $N^*+p$ without containing $p$, the block on $p$ must have another label there. Indeed $p$ is active, and two blocks cannot cross the attachment. The path from $p$ to that other label in $N^*$ would meet the extending path at the $p$ fork. Thus any extension contains $p$. A proper restriction to $N^*+p$ now records all the $d$ requirements with this marker. The $J$ extensions contain $p$, and the R separations within this branch are recorded, since any R extension out of $N^*$ also contains $p$. In particular the untagged $\mathrm R_y$ connection toward $z$, when needed, uses $p$ on this branch. The attachment keeps $N$ clear of the extension from $p$ required by $T$.

### The sole separator omitted in D

The remaining case has a sole D omission $d$, an ordinary ternary separating $q,w$. All four ordinary columns retained there group $q,w$. There are at least three E omissions, none equal to $d$. Thus every pair of the five retained helpers is seen together in each order. Use the common tests for the four ordinary columns. The binary is one of

* $p,z$ against $q,M',N'$ with $L=\{u\}$,
* $q,z$ against $p,L',N'$ with $M=\{u\}$,
* a tag on $L,M$ in form S, or on $N$ with $G=N$.

Indeed it occurs in both orders, and the preliminary list applies without the extra merger.

In the first case the four columns are untagged J or Z. The D test excludes tags $M,N$ and $\mathrm R_x$, the E test excludes a tag $L$, and $\mathrm R_y$ cannot miss or use as an entire block the single private $u$. All five retained helpers group $p,z$. Delete $z$ and restore it beside $p$ in the omission of $d$. This forces the D test for $d$ after deleting $z$, since omission of $d$ denies $q$ on 1. Thus $d$ requires the exact pair $q,z$ or $w,z$ and has the corresponding common restrictions. Neither is compatible with the binary in E, which requires the pair $p,z$ to stay on the $p$ branch.

In the second case the four columns are untagged J. The binary in D forbids all tags and Z, and ordinary R without a tag cannot occur at $M=\{u\}$. Now restore $z$ beside $q$ to obtain the common restrictions on $d$. The exact pair $q,z$ would allow copying $z$ in the full family. The exact pair $w,z$ requires $L'$ empty as before. Use the D construction with $L=\{v\}$, $M=\{u\}$, cherry $w,z$ beside $q$, and $N$ attached separately from $M$ with marker $q$. In $d$ the block on $p,q$ contains $u,v$, and the only other block besides the cherry lies in $N$. All J extensions in $N$ contain $q$.

#### A retained binary tag

For a binary tag all other tags agree with it. Indeed opposite $L$ and $M,N$ tags are impossible in D, and tags $M,N$ are incompatible in E. There is no $\mathrm R_x$ by D. Z conflicts with a binary tag $M,N$ in D and with a binary tag $L$ in E. The latter conflict holds even in the second order since $p,z$ would have to be paired against $q,w$. An $\mathrm R_y$ is possible only with tag $N$, by the E rule.

At least one retained ordinary column is R. Otherwise use the cut in D putting $z$ on the side indicated by its tag. Moving $q$ alone to 1 then preserves local allowance. All other blocks outside the $p,q,w$ blocks in J stay pure, the binary keeps its $z$ block pure, and $T$ allows the move. This contradicts the denial of $q$ on 1.

There is just one such R, with its third block $W$ in $L$ or $M$.

* For tag $L$ or $M$ the R is tagged on that arm, missing the whole other one. It is unique by privacy.
* For tag $N$, one of $L,M$ contains a private gap of $j$ by the preliminary list. In particular a tagged R on $N$ cannot miss both arms. Any R is therefore $\mathrm R_y$, missing the arm of $L,M$ not containing such a private gap. Again there is at most one.

The block of R on $p$ has a nonempty contact in $N$, since at least one gap is used by the missed arm. At least four omissions belong to E. Indeed in each joint omission besides $d$ the placement $q=1$ is available, and at least four retain R. In those displays $p=0,q=1$ would cross both the $q,w$ and the $p,N$ blocks of R, and $p=1,q=0$ is excluded by $T$. The two distinct switching points on the path of candidate cuts therefore imply $p=1$ is compulsory in that display, as in [the union count](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-two-opposite-anchors).

Take an E display retaining $j$ and R and, if desired, any one additional J. It has the first order by the $p,N$ contacts of R. Use the three branches

$$
L+w,\qquad M+q,\qquad N+p
$$

with $z$ on the indicated tagged branch. Rebuild $N+p$ using the marker $p$ as just proved. For the two other branches use the following details of [the single-W construction](https://github.com/mahdip72/left-to-solve-biology/blob/234c17878f233e3ab4f28f7fe2b171b2e9f07bad/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-10.md#the-branch-with-a-w-constraint).

On the arm without $W$, the R column misses all arm labels. Use the pole of this branch or another pole in an extending $d$ block as marker. Indeed $p,q,w$ are active in $d$ and it has only three blocks. A block joining branches must contain a pole, since otherwise two poles in another block would also need the central fork. Only one block can cross the cut of a branch. If the pole inside is used, graft the rest beside it. If a pole outside is used, graft by its former edge. The J extensions are thereby preserved. For a binary tag on $M$, the tagged branch $M+q+z$ itself has the entire $M+z$ against $q$ and the exterior. In this case use $q$ as marker for $M+z$, by exactly the pendant argument at $p$. The R requirement is then automatic since $W$ is local to that attachment against $q$.

For any remaining branch with $W$, let its pole be $a$. Project its other labels onto the path from $a$ to the exterior in the chosen E template. The $W$ labels, including $z$ when tagged there, have one projection since they must avoid the R path from $a$ to the other pole of its $q,w$ block. Apart from $W$ there is at most one more label $h$, an R gap. If a pure J block connects $h$ to $W$, use the template retaining that J too. This puts all remaining labels at one projection. Otherwise if $h$ has a separate projection it lies in the pole state of every J, since it is active there and another block containing it would have to meet $W$. Rebuild the single projection of $W$, including $h$ if colocated, by a proper restriction. Use a pole or the separately placed $h$ in its extending $d$ state as marker, or any pole if there is none. Such a marker exists by the pole observation when $d$ extends to another main branch and by the list of remaining labels when it extends only within this branch. Every extending J state includes the chosen marker, since pure states are local to this projection. Retain any separate $h$ on the indicated path. This realizes the $d$ connections and keeps $W$ off the R path.

For the binary with tag $L$, all contacts in $L+z$ belong to the same block and $w$ is a gap, so it has no internal requirement there. For the tag $M$ the separate marking above handles the only competing binary blocks. For tag $N$ the competition was already handled by the $p$ marker. In the other two arms only one block of that binary occurs. Thus all binary requirements hold. The central connections are those of the template, the J blocks extend through their common poles, and R connects $q,w$ against the local $W$ and the $p,N$ branch. The first branch gives the $i$ edge and $T$ extends $p$ toward $L$ clear of $N$ and $M+q$. This supplies a display of all eight columns.

Consequently the common ternary cannot separate either binary's private pair, subject to the two-link and grouped preliminary reductions stated above.

## Conclusion

The initial count lists a short binary, a short ternary, a four-block column or two excess singleton incidences among six ternaries and two binaries. The first three have been excluded. A triple incidence, two binary overlaps or just one binary overlap together with another shared label were handled separately. With the two binary gap sets disjoint, the co-owners are either distinct or the same. In the last case the ternary either groups both private pairs or separates at least one. This exhausts the distributions and proves the theorem.

Together with the earlier bounds, at sixteen taxa this leaves only four or five nonbinary characters. In the case of four nonbinary characters at least one of the four must have four or more nonsingleton states. This statement is conditional on the preceding notes, including the searches cited there.

## Appendix. Replay programs

### sixclean.cpp

SHA-256 with LF line endings is `0a29294e75eff8acdb6d409a48edbebe9da6001a039bccfc1adc040c8749deae`.

```cpp
// Six essential columns. One ternary, all gaps private.
#ifdef FAST_BMI2
#include <immintrin.h>
#endif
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
#include <utility>

using namespace std;
using Word = uint64_t;
#ifndef LABELS
#define LABELS 10
#endif
constexpr int N=LABELS;
static_assert(6<=N && N<=11);
using Tree = array<int, N-3>;
using Perm = array<int, N>;
using Column = vector<int>;
using Bits = vector<Word>;
constexpr int taxa = (1<<N)-1, leaves = taxa>>1;  // root at leaf N-1
constexpr int WIDTH=N==11?20:N==10?13:8;
constexpr long long ntrees = N==11 ? 34459425 : N==10 ? 2027025 : N==9 ? 135135 : N==8 ? 10395 : N==7 ? 945 : 105;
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
    if(c.size()>3)return;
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
        long long count=0;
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

struct Change {int a,b,c,d;};
bool clashes(int a,int b) {
    return (a&b)&&(a&~b)&&(b&~a);
}
// Include all replacements of one cut and those two-cut replacements
// in which some added cut clashes with both deleted ones.
vector<Change> changes(const Tree& t) {
    struct Added{int split,mask;};
    vector<Added> added;
    vector<Change> out;
    for(int s=1;s<=leaves;++s) {
        int m=0;
        for(int i=0;i<N-3;++i)if(clashes(t[i],s))m|=1<<i;
        int ct=popcount(unsigned(m));
        if(!ct||ct>2)continue;
        added.push_back({s,m});
        if(ct==1)out.push_back({t[countr_zero(unsigned(m))],0,s,0});
    }
    assert(int(out.size())==2*(N-3));
#ifndef ONLY_SINGLE
    for(auto [x,m]:added)for(auto [y,n]:added)
        if(x<y&&(m&n)&&popcount(unsigned(m|n))==2&&!clashes(x,y)) {
            int z=m|n, i=countr_zero(unsigned(z));
            int j=countr_zero(unsigned(z^(1<<i)));
            out.push_back({t[i],t[j],x,y});
        }
#endif
    return out;
}
inline int score(int s,const Column& p) {
    if(!s)return 0;
    int pairs=0,quartets=0;
    for(int b:p) {
        int through=popcount(unsigned(b&s))*popcount(unsigned(b&~s));
        quartets+=pairs*through;pairs+=through;
    }
    int k=popcount(unsigned(s));k=min(k,N-k);
    int penalty=(quartets!=0)*1000000;
#ifndef NO_TIES
    penalty+=quartets*1000+pairs*20-k;
#endif
    return penalty;
}
inline bool meet(const Row& a,const Row& b) {
    for (int z=0;z<WIDTH;++z) if (a[z]&b[z]) return true;
    return false;
}
int gaps(const Column& p){
    int g=taxa;
    for(int b:p)g^=b;
    return g;
}
struct Gate {
    Row live{};
    vector<Row> groups;
    int goal, all;
    // A necessary condition for pair compatibility. Adding a neighbour
    // set to the bipartite incidence forest must link distinct components.
    static bool compatible(const Column& q, const int* touches) {
        unsigned connected=0;
        int part[5]={1,2,4,8,16};
        for(int b:q) {
            int x=touches[b];
            if ((x&(x-1))==0) continue;
            if(q.size()==2) {
                if(popcount(connected&unsigned(x))>=2) return false;
                connected|=unsigned(x);
                continue;
            }
            int adj=0;
            while(x) {
                int i=countr_zero(unsigned(x));x&=x-1;
                if(adj&part[i])return false;
                adj|=part[i];
            }
            for(int s=adj;s;s&=s-1)part[countr_zero(unsigned(s))]=adj;
        }
        return true;
    }
    bool setup(const Column& p,const vector<Change>& moves,const Tests& pass,
               const vector<Column>& qs,int target) {
        goal=target;
        int touches[taxa+1]={};
        for(int i=0;i<int(p.size());++i)
            positions(Word(p[i]),[&](int j){touches[1<<j]=1<<i;});
        for(int s=1;s<=taxa;++s)
            touches[s]=touches[s&-s]|touches[s&(s-1)];
        for(int j=0;j<int(qs.size());++j)
            if(!(gaps(p)&gaps(qs[j]))&&compatible(qs[j],touches))live[j>>6]|=Word(1)<<(j&63);

        int costs[leaves+1]={};
        auto price=[&](int s){
            if(!s)return 0;
            if(!costs[s])costs[s]=score(s,p);
            return costs[s];
        };
        for(auto [a,b,x,y]:moves) {
            if(price(a)+price(b)<=price(x)+price(y))continue;
            Row g{};
            for(int z=0;z<WIDTH;++z)g[z]=live[z]&~(pass[x][z]&pass[y?y:leaves][z]);
            if(!count_bits(g))return false;
            bool redundant=false;
            for(auto& u:groups)if(subset(u,g)){redundant=true;break;}
            if(redundant)continue;
            groups.erase(remove_if(groups.begin(),groups.end(),
                [&](const Row& u){return subset(g,u);}),groups.end());
            groups.push_back(g);
        }
        for(int u=1;u<=taxa;u<<=1)if(!(u&gaps(p))){
            Row g{};
            positions(live,[&](int j){if(gaps(qs[j])&u)g[j/64]|=Word(1)<<(j%64);});
            if(!count_bits(g))return false;
            groups.push_back(g);
        }
        if(groups.size()>9) {
            stable_sort(groups.begin(),groups.end(),
                [](const Row& a,const Row& b){return count_bits(a)<count_bits(b);});
            groups.resize(9);
        }
        assert(groups.size()<=9);
        all=(1<<groups.size())-1;
        return count_bits(live)>=goal;
    }
    int met(const Row& r) const {
        int x=0;
        for(int g=0;g<int(groups.size());++g)
            if(meet(r,groups[g]))x|=1<<g;
        return x;
    }

    // A private row can fail to exhibit a blocker for several
    // requirements only when a single omitted column can meet them all.
    vector<Row> omit;
    void build_omit() {
        omit.assign(all+1,Row{});
        omit[0]=live;
        for(int i=1;i<=all;++i){
            int a=countr_zero(unsigned(i));
            for(int z=0;z<WIDTH;++z)omit[i][z]=omit[i&(i-1)][z]&groups[a][z];
        }
    }
    bool filter(vector<Row>& rows) {
        vector<int> count(all+1),hist(all+1);
        vector<Row> union_at(all+1);
        for(;;) {
            fill(hist.begin(),hist.end(),0);
            fill(union_at.begin(),union_at.end(),Row{});
            build_omit();
            Row candidate{};
            size_t m=0;
            for (auto& r:rows) {
                for(int z=0;z<WIDTH;++z)r[z]&=live[z];
                int present=met(r);
                const Row& miss=omit[all^present];
                bool possible=false;
                for(int z=0;z<WIDTH;++z){
                    Word q=miss[z]&~r[z];
                    possible|=bool(q);candidate[z]|=q;
                }
                if(!possible){
                    // Every discarded witness is still an ordinary display.
                    if(subset(live,r))return false;
                    continue;
                }
                rows[m++]=r;
                ++hist[present];
                for(int z=0;z<WIDTH;++z)union_at[present][z]|=r[z];
            }
            rows.resize(m);
            if(m<size_t(goal))return false;
            // Count rows having a superset of each requirement mask,
            // and collect all candidates occurring on such rows.
            count=hist;
            for(int b=1;b<=all;b*=2)for(int i=0;i<=all;++i)if(!(b&i)){
                count[i]+=count[i|b];
                if(count[i|b])for(int z=0;z<WIDTH;++z)
                    union_at[i][z]|=union_at[i|b][z];
            }
            for(int i=0;i<=all;++i) {
                int need=goal-popcount(unsigned(i));
                if(count[i]<need)return false;
                if(need>=2)for(int z=0;z<WIDTH;++z)candidate[z]&=union_at[i][z];
            }
            if(candidate==live)return true;
            live=candidate;
            if(count_bits(live)<goal)return false;
        }
    }
};

// Dense representation after pair compatibility. Compile with FAST_BMI2
// to use parallel extract/deposit on hardware with BMI2.
inline Word gather_bits(Word src, Word mask){
#ifdef FAST_BMI2
    return _pext_u64(src,mask);
#else
    Word out=0, dst=1;
    for(;mask;mask&=mask-1,dst<<=1)if(src&mask&-mask)out|=dst;
    return out;
#endif
}
inline Word scatter_bits(Word src, Word mask){
#ifdef FAST_BMI2
    return _pdep_u64(src,mask);
#else
    Word out=0;
    for(;mask;mask&=mask-1,src>>=1)if(src&1)out|=mask&-mask;
    return out;
#endif
}
struct Dense {
    const Gate& gate;
    int width, w;
    struct Piece{int from,to,shift;Word mask;bool split;};
    vector<Piece> pieces;
    vector<Bits> groups;
    vector<unsigned char> possible;
    vector<vector<int>> postings;
    vector<int> touched;
    Bits pool, order;
    explicit Dense(const Gate& f):gate(f),width(count_bits(f.live)),w((width+63)/64),
          groups(gate.groups.size(),Bits(w)),possible(gate.all+1),postings(width){
        int idx=0;
        for(int z=0;z<WIDTH;++z)if(Word mask=f.live[z]) {
            int size=popcount(mask),shift=idx%64;
            pieces.push_back({z,idx/64,shift,mask,shift+size>64});
            idx+=size;
        }
        for(int g=0;g<int(groups.size());++g)compress(f.groups[g],groups[g].data());
        for(int i=0;i<=gate.all;++i)possible[i]=count_bits(f.omit[i])!=0;
    }
    void compress(const Row& r,Word* out) const{
        fill(out,out+w,0);
        for(auto& p:pieces) {
            Word v=gather_bits(r[p.from],p.mask);
            out[p.to]|=v<<p.shift;
            if(p.split)out[p.to+1]|=v>>(64-p.shift);
        }
    }
    Row expand(const Word* r) const{
        Row out{};
        for(auto& p:pieces){
            Word v=r[p.to]>>p.shift;
            if(p.split)v|=r[p.to+1]<<(64-p.shift);
            out[p.from]=scatter_bits(v,p.mask);
        }
        return out;
    }
    bool viable(const Word* r) const{
        int absent=0;
        for(int g=0;g<int(groups.size());++g) {
            auto a=groups[g].data();
            int z=0;while(z<w&&!(a[z]&r[z]))++z;
            if(z==w) {
                absent|=1<<g;
                if(!possible[absent])return false;
            }
        }
        return true;
    }
    bool contained(const Word* a,const Word* b) const{
        for(int z=0;z<w;++z)if(a[z]&~b[z])return false;
        return true;
    }
    // Sort row offsets by descending population rather than sorting
    // whole masks. Superset checks use one posting list.
    void maxima(Bits& kept){
        sort(order.rbegin(),order.rend());
        if(order.size()<=48){
            for(Word id:order){
                auto r=pool.data()+unsigned(id);
                size_t at=0;
                for(;at<kept.size();at+=w)if(contained(r,&kept[at]))break;
                if(at==kept.size())kept.insert(kept.end(),r,r+w);
            }
            return;
        }
        for(Word id:order) {
            auto r=pool.data()+unsigned(id);
            int best=-1;
            for(int z=0;z<w;++z) {
                Word v=r[z];if(!v)continue;
                int idx=64*z+countr_zero(v);
                if(best<0||postings[idx].size()<postings[best].size())best=idx;
                idx=64*z+63-countl_zero(v);
                if(postings[idx].size()<postings[best].size())best=idx;
                if(postings[best].empty())break;
            }
            assert(best>=0);
            bool found=false;
            for(int i:postings[best])if(contained(r,&kept[i])){found=true;break;}
            if(found)continue;
            for(int z=0;z<w;++z)positions(r[z],[&](int i){
                auto& posting=postings[64*z+i];
                if(posting.empty())touched.push_back(64*z+i);
                posting.push_back(int(kept.size()));
            });
            kept.insert(kept.end(),r,r+w);
        }
        for(int i:touched)postings[i].clear();
        touched.clear();
    }
    vector<Row> compute(const Clusters& c,const Tests& pass,const SplitImages& im) {
        vector<Bits> sets(c.order.size());
        sets[0].resize(w);compress(pass[leaves],sets[0].data());
        Bits top(w),v(w);
        for(int j=1;j<int(c.order.size());++j){
            const auto& node=c.order[j];
            auto& kept=sets[j];
            compress(pass[im[node.split]],top.data());
            if(!viable(top.data()))continue;
            pool.clear();order.clear();
            for(auto [l,r]:node.choices){
                const auto& a=sets[l];const auto& b=sets[r];
                if(a.empty()||b.empty())continue;
                for(size_t x=0;x<a.size();x+=w)for(size_t y=0;y<b.size();y+=w){
                    int ct=0;Word diff=0;
                    for(int z=0;z<w;++z) {
                        v[z]=a[x+z]&b[y+z]&top[z];
                        ct+=popcount(v[z]);diff|=v[z]^top[z];
                    }
                    if(ct<gate.goal-1)continue;
                    if(!diff){kept=top;goto next_node;}
                    if(!viable(v.data()))continue;
                    assert(pool.size()<(Word(1)<<32));
                    order.push_back((Word(ct)<<32)|Word(pool.size()));
                    pool.insert(pool.end(),v.begin(),v.end());
                }
            }
            maxima(kept);
            next_node:;
        }
        auto& final=sets.back();
        vector<Row> out;
        out.reserve(final.size()/w);
        for(size_t j=0;j<final.size();j+=w)out.push_back(expand(&final[j]));
        return out;
    }
};
// Independent display decision at completed branches.
bool possible(const vector<Column>& tab){
    signed char memo[leaves+1]={};
    auto sub=[&](auto&& self,int s)->bool{
        if(!(s&(s-1)))return true;
        signed char& v=memo[s];
        if(v)return v==1;
        v=-1;
        for(auto& c:tab)if(!allows(s,c))return false;
        int a=s&(s-1);
        for(int h=a;h;h=(h-1)&a)if(self(self,h)&&self(self,s^h)){
            v=1;return true;
        }
        return false;
    };
    return sub(sub,leaves);
}
struct Search {
    const Column& pivot;
    const vector<Column>& companions;
    int selected[5]{};
    Row hole[N]{};
    int checked=0;
    bool exact(){
        vector<Column> tab={pivot};
        for(int k=0;k<goal;++k)tab.push_back(companions[selected[k]]);
        ++checked;
        if(possible(tab))return false;
        for(int j=1;j<=goal;++j){
            auto t=tab;t.erase(t.begin()+j);
            if(!possible(t))return false;
        }
        printf("countercase");
        for(auto& c:tab){printf(" |");for(int b:c)printf(" %d",b);}
        puts("");return true;
    }
    const vector<Row>& rows;
    int n, words, goal;
    vector<Bits> support;
    vector<vector<Bits>> layer;
    vector<Row> guards;
    vector<unsigned> guardhits;
    uint64_t nodes=0;
    int deepest=0;
    Search(const Column& x,const vector<Column>& q,const vector<Row>& r,int width,int target):
        pivot(x),companions(q),
        rows(r), n(int(r.size())), words((n+63)/64), goal(target),
        support(width,Bits(words)), layer(n+1), guardhits(width) {}

    vector<Bits> may;
    bool run(const Gate& gate) {
        if(n<goal)return false;
        for(int i=0;i<n;++i)positions(rows[i],[&](int j) {
            support[j][i/64]|=Word(1)<<(i%64);
        });
        guards.resize(gate.groups.size(),Row{});
        Row idle{};
        vector<int> rep(support.size(),-1);
        may.resize(support.size());
        positions(gate.live,[&](int j) {
            int ct=0;for(Word v:support[j])ct+=popcount(v);
            if(ct<goal-1||ct==n)return;
            int k=j;
            positions(Word(gaps(companions[j])),[&](int l){hole[l][j/64]|=Word(1)<<(j%64);});
            rep[j]=k;
            if(k==j)may[k].assign(words,0);
            idle[k/64]|=Word(1)<<(k%64);
            for(int g=0;g<int(guards.size());++g)
                if(gate.groups[g][j/64]&(Word(1)<<(j%64))){
                    guards[g][k/64]|=Word(1)<<(k%64);
                    guardhits[k]|=1u<<g;
                }
        });
        if(count_bits(idle)<goal)return false;
        for(int i=0;i<n;++i) {
            auto& r=rows[i];
            const Row& omit=gate.omit[gate.all^gate.met(r)];
            for(int z=0;z<WIDTH;++z)positions(omit[z]&~r[z],[&](int a) {
                int k=rep[64*z+a];
                if(k>=0)may[k][i/64]|=Word(1)<<(i%64);
            });
        }
        layer[0].emplace_back(words,~Word(0));
        if(n%64)layer[0][0].back()=(Word(1)<<(n%64))-1;
        return branch(0,idle,n,gate.all,taxa^gaps(pivot));
    }
    bool branch(int d, Row idle, int free_count, unsigned missing, int vacant) {
        ++nodes;
        deepest=max(deepest,d);
        if (!free_count) return d==goal && !missing && !vacant && exact();
        if (d>=goal||popcount(unsigned(vacant))>3*(goal-d))return false;
        if (free_count+d<goal) return false;
        auto& cur=layer[d];
        // Any later member has to display at least one remaining
        // private row of EVERY earlier owner. Use the whole union
        // when at most four rows remain. Larger unions are skipped.
        for(int k=d;k>=1;--k) {
            int ids[4], size=0;
            for(int w=0;w<words && size<=4;++w)
                for(Word v=cur[k][w];v;v&=v-1) {
                    if(size==4){++size;break;}
                    ids[size++]=64*w+countr_zero(v);
                }
            if(size>4)continue;
            if(size==0)return false;
            if(size==1){
                for(int z=0;z<WIDTH;++z)idle[z]&=rows[ids[0]][z];
            }else {
                Row allow=rows[ids[0]];
                for(int j=1;j<size;++j)
                    for(int z=0;z<WIDTH;++z)allow[z]|=rows[ids[j]][z];
                for(int z=0;z<WIDTH;++z)idle[z]&=allow[z];
            }
        }
        if(d+count_bits(idle)<goal)return false;
        auto& next=layer[d+1];
        if (next.empty()) next.assign(d+2,Bits(words));
        // Branch on the most constrained of the first few unhit rows.
        int limit=8, best=64*WIDTH+1;
        Row choice;
        for(int h=vacant;h;h&=h-1){
            const Row& r=hole[countr_zero(unsigned(h))];
            Row possible;
            for(int z=0;z<WIDTH;++z)possible[z]=idle[z]&r[z];
            int ct=count_bits(possible);
            if(!ct)return false;
            if(ct<best){best=ct;choice=possible;}
        }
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
            int remaining=0;Word witness=0;
            for (int w=0;w<words;++w) {
                next[0][w]=cur[0][w]&pass[w];
                witness|=(next[d+1][w]=cur[0][w]&may[64*z+i][w]);
                remaining+=popcount(next[0][w]);
            }
            if (!witness || d+1+remaining<goal) continue;
            bool valid=true;
            for (int j=d;j>=1 && valid;--j) {
                Word used=0;
                for (int w=0;w<words;++w)
                    used|=(next[j][w]=cur[j][w]&pass[w]);
                valid=used!=0;
            }
            if(!valid)continue;
            int j=64*z+i,g=gaps(companions[j]);
            assert(!(g&~vacant));
            Row rest=idle;
            for(int h=g;h;h&=h-1){
                auto& r=hole[countr_zero(unsigned(h))];
                for(int l=0;l<WIDTH;++l)rest[l]&=~r[l];
            }
            selected[d]=j;
            if(branch(d+1,rest,remaining,missing&~guardhits[j],vacant^g))return true;
        }
        return false;
    }
};
int main(int argc, char** argv) {
    string mode = argc>1 ? argv[1] : "weak";
    if (mode!="control" && mode!="weak") return 2;
    int goal=mode=="weak"?5:4;
    int first=argc>2 ? atoi(argv[2]) : 0;
    int last=argc>3 ? atoi(argv[3]) : 10000;
    if (argc>4) return 2;
    auto start=chrono::steady_clock::now();
    auto seconds=[&](){ return chrono::duration<double>(chrono::steady_clock::now()-start).count(); };
    auto reps=shapes();
    Classes pivots,companions,tmp;Column c;
    for(int states=2;states<=5;++states)make_columns(tmp,c,taxa,N-states,1);
    for(auto& [profile,cols]:tmp)
        (profile[0]==2 ? companions : pivots)[profile]=move(cols);
    vector<Clusters> clusters;
    int h=0;
    for (const auto& [profile,cols] : pivots) {
        clusters.emplace_back(cols[0]);
        printf("type %d sizes",h);
        for (int k=1;k<int(profile.size());++k) printf(" %d",profile[k]);
        printf(" columns %zu trees %lld\n",cols.size(),clusters.back().order.back().count);
        ++h;
    }
    printf("n %d mode %s setup %.3f\n",N,mode.c_str(),seconds());
    fflush(stdout);
    long long total_orbits=0, total_hits=0;
    uint64_t total_nodes=0,total_extra=0;
#ifdef CHECK_PILOT
    static_assert(CHECK_PILOT>0);
    printf("PILOT ONLY, at most %d orbits per job, confirming every tested orbit\n",CHECK_PILOT);
#endif
    int job=0;
    for (const auto& sh : reps) {
        if (job>=last) break;
        if (job+int(pivots.size())<=first) {
            job+=int(pivots.size());
            continue;
        }
        static Tests pass;
        pass.fill(Row{});
        auto moves=changes(sh.t);
        int width=0; vector<Column> qs;
        auto add=[&](const vector<Column>& cols){
            for (auto& q:cols) if (displays(sh.t,q)) {
                assert(width<64*WIDTH); qs.push_back(q);
                for (int s=1;s<=leaves;++s) if (allows(s,q))
                    pass[s][width/64]|=Word(1)<<(width%64);
                ++width;
            }
        };
        for(auto& [typ,cs]:companions)add(cs);
        h=-1;
        for (const auto& [profile,cols] : pivots) {
            ++h;
            int index=job++;
            if (index<first || index>=last) continue;
            set<Column> seen;
            int orbits=0, hits=0, maxrows=0, deepest=0;
            uint64_t nodes=0,extra_nodes=0;

            for(auto& p:cols) {
                if (displays(sh.t,p) || seen.contains(p)) continue;
#ifdef STOP_FILE
                if(orbits%512==0) {
                    if(FILE* f=fopen("pausesix","r")){
                        fclose(f);
                        fprintf(stderr,"Stop requested, unfinished job %d orbit %d\n",index,orbits);
                        return 3;
                    }
                }
#endif
                for (auto& perm:sh.group) {
                    auto q=p;
                    for (auto& b:q) b=image(b,perm);
                    sort(q.begin(),q.end());
                    seen.insert(q);
                }
                bool provisional=false;
                Gate gate;
                if(gate.setup(p,moves,pass,qs,goal)){
                    gate.build_omit();
                    auto im=relabel(cols[0],p);
                    auto rows=Dense(gate).compute(clusters[h],pass,im);
                    maxrows=max(maxrows,int(rows.size()));
                    if(gate.filter(rows)) {
                        Search search(p,qs,rows,width,goal);
                        provisional=search.run(gate);
                        deepest=max(deepest,search.deepest);
                        nodes+=search.nodes;
                        extra_nodes+=search.checked;
                    }
                }
                ++orbits;
                hits+=provisional;
#ifdef CHECK_PILOT
                if(orbits>=CHECK_PILOT)break;
#endif
            }
            total_hits+=hits;
            total_extra+=extra_nodes;
            total_orbits+=orbits;
            total_nodes+=nodes;
            printf("validation job %d complete %llu\n",index,(unsigned long long)extra_nodes);
            printf("job %d width %d pivots %d hits %d rows %d depth %d nodes %llu sec %.3f\n",
                index,width,orbits,hits,maxrows,deepest,(unsigned long long)nodes,seconds());
            fflush(stdout);
        }
    }
    printf("validation total complete %llu\n",(unsigned long long)total_extra);
    printf("total pivots %lld hits %lld nodes %llu\n",total_orbits,total_hits,(unsigned long long)total_nodes);
    return mode!="control" && total_hits>0;
}
```

### census_six.py

SHA-256 with LF line endings is `421b9da0421818aaeee0c7ca6f7f6b75dcd4320efa562909d81c5a5342ac82b1`.

```python
# Orbit count and job log check. Usage: python3 census_six.py 10 sixclean10.log
# The color-counting recurrence is the independent Burnside count.
import re
from collections import Counter, defaultdict
from functools import cache
from itertools import combinations_with_replacement, permutations
from math import comb, factorial, prod
from pathlib import Path

import sys

N = int(sys.argv[1])
assert 6 <= N <= 11
STATES = 5
PROFILES = [
    sizes
    for k in (3,)
    for sizes in combinations_with_replacement(range(2, N + 1), k)
    if N - STATES <= sum(sizes) - k <= N - k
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


def job_key(t):
    """Order the independently generated trees as in sixclean.cpp::shapes."""
    graph = defaultdict(set)

    def grow(branch):
        v = len(graph)
        graph[v] = set()
        for child in branch:
            u = grow(child)
            graph[v].add(u)
            graph[u].add(v)
        return v

    root = grow(t)
    if len(graph[root]) == 2:
        # Undo the artificial root inserted in the center of an edge.
        a, b = graph.pop(root)
        graph[a].remove(root)
        graph[b].remove(root)
        graph[a].add(b)
        graph[b].add(a)

    @cache
    def side(v, parent):
        # A branch ID increases first with leaf count, then with the
        # lexicographically ordered pair of child IDs.
        parts = tuple(sorted(side(u, v) for u in graph[v] if u != parent))
        return (sum(p[0] for p in parts) if parts else 1, parts)

    for v in graph:
        parts = tuple(sorted(side(u, v) for u in graph[v]))
        sizes = tuple(p[0] for p in parts)
        # Balanced halves are enumerated before all vertex-centered shapes.
        for u in graph[v]:
            if 2 * side(u, v)[0] == N:
                return (0, tuple(sorted((side(u, v), side(v, u)))))
        if 2 * max(sizes) < N:
            return (1, sizes, parts)
    raise AssertionError("Missing leaf centroid")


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

trees = sorted(set(map(unroot, rooted(N - 1))), key=job_key)
assert len(set(map(job_key, trees))) == len(trees)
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
    for sig, (_, p) in zip(signatures, counts):
        sig.append(p)

jobs = [p for sig in signatures for p in sig]
width = sum(comb(N,g)*(N-g-3) for g in range(4))
print(f"width {width} jobs {len(jobs)} pivots {total_pivots}")
if len(sys.argv)>2:
    log=Path(sys.argv[2]).read_text().splitlines()
    assert log[:len(header)] == header
    mode = "control" if N==9 and "--control" in sys.argv[3:] else "weak"
    assert log[len(header)].startswith(f"n {N} mode {mode} setup ")
    data=iter(log[len(header)+1:])
    found=nodes=complete=0
    for j,p in enumerate(jobs):
        line=next(data)
        counters=0
        while line.startswith("countercase "):
            assert mode=="control"
            counters+=1
            line=next(data)
        m=re.fullmatch(rf"validation job {j} complete (\d+)",line)
        assert m
        complete+=int(m[1])
        line=next(data)
        m=re.fullmatch(rf"job {j} width {width} pivots {p} hits {counters} rows \d+ depth \d+ nodes (\d+) sec [\d.]+",line)
        assert m, (j,width,p,line)
        found+=counters
        nodes+=int(m[1])
    assert next(data)==f"validation total complete {complete}"
    assert next(data)==f"total pivots {total_pivots} hits {found} nodes {nodes}"
    assert next(data,None) is None
    assert (found>0)==(mode=="control")
    print(f"matched {len(jobs)} jobs, {nodes} nodes, {complete} completed, {found} hits")
```
