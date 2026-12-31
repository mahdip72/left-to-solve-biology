# Seven-locality for five states through twelve taxa

*A supplementary research note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

**Finite result.** On any set of at most twelve labels, an incompatible family of characters with at most five states has an incompatible subfamily of size at most seven. The calculation below tests obstructions of **every** size from eight upwards. No arity bound on a smallest failure, hypothesis of taxon minimality or result about larger taxon sets is needed for this part.

**Conditional consequence.** With [desk 23522](https://github.com/mahdip72/left-to-solve-biology/blob/d41c7ef7f55f88d19571ff27274baefa933735fb/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-7.md) and the [eight-column reduction R](https://github.com/mahdip72/left-to-solve-biology/blob/d9a10a6456c7fb8de76589e79cec96fe4eeeb260/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-6.md) (desk 23511), if seven-locality fails for five states, a counterexample minimizing first the number of characters, then taxa, then total states has **eight characters on 13 through 17 taxa**. This leaves existence open. The present result is a finite exclusion. It gives no new lower-bound witness.

## Scope and credit

For the omission display and cover argument see greenpendulum's [PR 1280](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1280). TanmayPatil-1's [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478) §4 gives a calculation including the twelve-label exclusion and uses the interchange test and split recursion. The present note supplies a separate implementation of that exclusion. Its profile list counts only exact five-state columns, using expansion first. Its pivot total need not match a calculation handling additional questions. We make no assessment of the larger claim of PR 1478.

Compared with Part I of desk 23522, the program optimizes a more discriminating tree score and uses two-edge moves, a dynamic program keeping potential private witnesses, and a joint count over subsets of the resulting obligations. Of 3,535,345 cases, twelve survive the relaxed search. For each one, **a single explicitly given tree displays the pivot and every candidate surviving the filter**. A small replay checks this directly. A separate counting program checks the enumeration by Burnside's lemma.

## 1. Target and ordinary rows

A character is a partition of the taxon labels. A block is a nonsingleton state. A gap is a singleton state or its label. A display has the labels as leaves and vertex-disjoint hulls of the states of each character. Resolve higher degrees to three, which preserves a display. In a binary tree it suffices to check that no edge separates members of two different blocks of a character. Indeed two hulls meeting at an internal vertex each use at least two of its three incident edges. Thus any failure has a quartet witness, two labels in each of the two offending blocks on opposite sides of an edge.

Start with a character-minimal incompatible family of at least eight characters. Pad to twelve labels if necessary by copying a taxon. Attaching a sibling and pruning the copy give equivalence on each subfamily. Replace each character by all nonvacuous weakenings with exactly five states formed by splitting off singleton labels. Their conjunction is equivalent to the character. Hulls can only shrink, and any specified quartet failure can be preserved by leaving its two pairs intact while splitting off other labels until five states are reached. One could go as far as ten states with these two pairs intact. Keep track of the original owner of each copy. Shrinking the expanded list to an inclusion-minimal incompatible subfamily still uses every original owner, as omitting one would give a display. No identical columns survive together. This proves the reduction.

Order the profiles first by block count and then lexicographically by sorted block sizes. Take a pivot p of maximum profile, and a binary tree T displaying every other member, chosen optimally as in §2. It must fail p. Candidates are all exact five-state nonvacuous characters displayed by T with profile at most that of p. Write C for the actual companions, m for their number and g for the required lower bound on m. We use g = 7, and g = 6 for positive controls.

A row is the set of candidates displayed by a binary tree displaying p. Every row must be hit by C, meaning it omits at least one member. Each q in C requires a *private row* containing every other companion and missing q, supplied by the display after deleting q. Enlarging it to an attainable maximal row preserves this property since it cannot also display q. These m witnesses stay distinct after projecting onto any universe containing C.

Generate shapes by the edge splitting the leaves equally, or in its absence the unique vertex at which each branch has strictly less than half the leaves. Following a direction with more than half the leaves finds this center. Enumerate rooted branches recursively by unordered pairs. Symmetries permute equal branches at the center and within branches. Check their action on splits and the sum of the orbit sizes. For each shape process candidates cumulatively in profile order. Generate block masks in increasing order with the sum of block sizes minus one per block equal to twelve minus five. Enumerate failing pivots modulo the shape symmetries. Every pair (T,p) is covered up to simultaneous relabelling.

To get rows, root away from the last leaf. Enumerate clusters permitted by a reference pivot of each profile and relabel to the actual pivot matching blocks and gaps. At a cluster take all unordered bipartitions into smaller clusters. Intersect a mask from each child with the candidates permitting the cluster cut, with leaves initially permitting all candidates. Union the lists over bipartitions. Inclusion-maximal masks suffice by monotonicity of intersection. At the root this gives exactly the maximal rows. The screening version below also prunes within clusters.

## 2. The tree score and the groups of candidate blockers

For a split with side $s$, put $u_B=|B\cap s|\,|B\setminus s|$ for each block of $p$. Write $a=\sum_B u_B$, $b=\sum_{B<D}u_Bu_D$, and $k=\min(|s|,n-|s|)$. Minimize over companion displays the sum over internal cuts of
$$
10^6 [b>0]+1000b+20a-k .
$$
This finite minimum is invariant under simultaneous relabelling and under complementing cuts. Consequently the same orbit reduction applies. The first term still prioritizes the number of cuts failing the pivot. Indeed $a\le\sum_B\lfloor |B|^2/4\rfloor\le13$ at up to twelve taxa. For the last inequality, the increments of $\lfloor t^2/4\rfloor$ are nondecreasing, so the sum over five state sizes with at least two nonsingletons is at most the value on $(7,2,1,1,1)$. Hence $b\le a^2/2\le84.5$, and the variation of the last three terms over at most nine cuts is at most $9(84000+260+6)<10^6$. Only strict score improvement is needed below.

For any improving change of one or two cuts, a selected companion must fail some added cut. Otherwise the new tree displays the companions and has smaller score. Call the candidates failing at least one added cut a **group**. Thus $C$ must meet every group. This uses the single interchange observation of PR 1478 §4 and adds two-cut changes, including changes in which an added split conflicts with both deleted splits.

Here is a direct verification of `changes`. Orient each split away from the last taxon. Two splits clash precisely when their oriented sides overlap and neither contains the other, since their complements share the last taxon. For each proposed split record its mask of clashes with old splits. A single proposed split with mask size one can replace the indicated old split. For a pair the proposed splits are distinct, mutually compatible and each has a nonempty mask. The union of the masks identifies two old splits to remove. In either case this leaves $n-3$ distinct pairwise compatible nontrivial splits. These give a binary tree. Indeed add the singleton clusters and the cluster of all non-outgroup labels, then join each proper cluster to its least strict superset. The family is laminar. Every internal node has at least two children, and counting forces exactly two. Attach the outgroup at the root. The program tries only pairs with intersecting masks. Skipping possible improvements cannot exclude a real solution.

An empty group rejects the orbit. A superset of another group adds no constraint. The program keeps at most nine groups, favoring small ones. Keeping a subset is safe even when ties depend on the representative, since an optimal display in the chosen labelling satisfies all the improvements.

## 3. The initial candidate filter

The bipartite incidence graph of two displayed characters is a forest. To see this, first consider the intersection graph of their state subtrees. Root the tree and choose a remaining subtree whose topmost vertex is deepest. Every remaining neighbor contains that vertex. So there is at most one neighbor, since the opposite character's states have disjoint hulls. Repetition proves the forest assertion, and the incidence graph is a subgraph. Singleton states cannot lie on a cycle.

Each actual candidate is jointly displayed with $p$ after deleting a different companion. The routine `Gate::compatible` adds each candidate block to the incidence forest by joining the components of the pivot blocks it meets. A repeated component creates a cycle. With two candidate blocks it suffices to check that they have at most one common pivot neighbor. Thus all members of $C$ remain eligible.

### Which rows can be private

Fix a current candidate universe $L\supseteq C$. For $R\subseteq L$ write $D(R)$ for the groups it fails to meet. If $R$ is private to $q$ then
$$
 |R|\ge g-1,\qquad q\in (L\setminus R)\cap\bigcap_{G\in D(R)}G .
$$
Indeed every selected blocker of a group absent from $R$ must be the sole omitted member. The table `Gate::omit` stores the intersection with $L$ for each subset of groups. The empty subset has intersection $L$.

### Cluster masks

During cluster recursion require size at least $g-1$ and a common blocker in $L$ of the absent groups. At this stage the common blocker need not be outside the partial row. These weaker tests are monotone upwards. Each cluster mask in a realization of a private row contains that final row and therefore passes. If the current cut mask fails the common-blocker test, every row below that cut fails it too.

The usual cluster recursion intersects the two child masks and the mask for the current cut. Replacing a mask by a larger attainable one cannot decrease any later intersection. It therefore suffices to retain inclusion maxima after these tests. Realizing the cut's own mask settles that cluster because it is an upper bound. At the root all retained masks are attained by pivot displays. Each private row has an attainable superset there, which still omits its owner. This proves that pruning within the recursion preserves the required witnesses.

`Dense` packs the bits at the positions of $L$ in increasing order. Each extracted word range meets at most two destination words, and expanding reverses this packing. Inclusion, population and intersections are unchanged. To take maxima, the program scans in order of nonincreasing population. Any possible strict superset occurs earlier and is either kept or dominated by an earlier kept superset. Looking in the posting list of any one present bit suffices. The choice of bit affects cost only.

### Joint support of several groups

For any subset of $a$ groups choose one actual blocker per group, allowing repetitions. At least $m-a$ distinct private rows contain all these blockers. Only the owners of the chosen blockers can lose one. Given a particular member $q\in C$, at least $m-a-1$ such rows also contain $q$.

This proves the following iteration in `Gate::filter`.

1. Project the rows to $L$ and drop a row if it has no possible owner in the displayed formula above. Remove any candidate that cannot own a retained row.
2. For each subset of $a$ groups require at least $g-a$ rows meeting all those groups. When $a\le g-2$, remove every candidate absent from the union of those rows. The code first groups rows by the exact mask of groups met, then adds contributions from supersets to get the counts and unions.
3. Replace $L$ by the survivors and repeat until it stabilizes. Reject if fewer than $g$ candidates or rows survive.

All actual companions and their private rows survive each round by the preceding bounds. Projection can create duplicates. Counting those duplicates only overestimates the available rows. The actual private witnesses remain distinct because all of $C$ is still present.

### Cover recursion on the retained rows

The retained rows are attained by pivot displays after projection. Each must be hit. Every actual companion must have a retained private row. Group candidates with the same incidence on these rows. No two actual companions can belong to the same class by their private rows. A class receives credit for a group or a permitted private row if any representative supplies it. Different credits may use different representatives. This relaxes the test, so a zero result is decisive and a positive result needs further analysis. Any selected class must occur on at least $g-1$ rows and miss at least one.

At depth $d$, store the currently unhit rows and each chosen class's possible private rows. Adding a class intersects the old private sets with its support. Its new private set consists of previously unhit rows on which its class has an allowed owner, as recorded in `may`. A row enters this set only if a representative is absent and can meet all its absent groups simultaneously. Every actual owner satisfies this. A branch is impossible if any private set is empty or fewer than $g-d$ unhit rows remain, since all future owners require distinct fresh witnesses.

Branch on an unhit row or unmet group. Testing only a few rows to choose a short branch is safe since any chosen row must be hit. Exclude earlier alternatives from later siblings. Each completion remains in the branch of its first eligible class for that requirement. Stop only after all ordinary rows are hit and then require all groups and at least $g$ owners. Once ordinary rows are covered no further owner can have a private row. In particular the search does not impose a maximum number of companions.

The first pass adds another test in Search::branch. For each earlier owner with at most four possible private rows left, intersect the unused candidates with the union of those rows. Any later member must be present in at least one of them or that earlier owner loses its last private witness. Skipping larger unions only weakens the test. If the number already selected plus the remaining candidate count falls below the target, reject.

## 4. Every provisional case has one common display

The filter preserves C but a row discarded as a possible private witness might still be impossible to hit. Thus a provisional result requires a separate check. In fact the twelve surviving cases have an especially simple certificate. For each case there exists a binary tree displaying p **and the entire final live set** in Gate::filter, before grouping candidates with equal supports. This excludes every possible C for that orbit.

The table gives the job, the zero-based pivot index within its full profile, the number of live candidates, and nine internal splits of such a tree. An integer encodes the side avoiding label 11 as a mask, starting with bit 0 at label 0. The nine subsets in each row are distinct, nested or disjoint, proper in the eleven non-root labels and of size at least two. Thus each list specifies a binary tree.

```text
5 60783 19 : 1791 127 125 117 101 37 5 1664 640
5 60886 19 : 1919 1407 127 125 117 101 37 5 1280
5 61014 53 : 1535 127 125 117 101 37 5 1408 1280
6 90733 19 : 127 125 117 101 37 5 1920 1408 1280
17 60786 13 : 1919 383 127 125 117 101 37 5 1536
17 60886 19 : 1919 639 127 125 117 101 37 5 1280
18 90643 127 : 127 125 117 101 37 5 1920 896 768
20 121152 32 : 127 125 117 101 37 5 1920 640 1280
131 112132 175 : 63 62 30 10 20 1984 384 1600 576
258 95640 24 : 1791 1663 639 127 123 91 89 25 9
272 136733 25 : 127 36 91 89 25 9 1920 640 1280
282 98830 9 : 384 1663 1662 638 126 36 90 26 10
```

The short replay in hits12.cpp reapplies the screening filter on just these twelve pivots. It then constructs a tree directly on subsets, using a separate crossing test, without either cover search. Singletons are possible, and a larger subset is possible if its cut passes every column and it is the disjoint union of two possible subsets. Recording the first such decomposition gives the displayed splits. This replay uses the screening code for the candidate sets, so the argument that the filter preserves C is essential.

### Second check by complete row search

For another check the main program recomputes the full maximal ordinary rows from the original candidates on these twelve pivots. All strictly improving tested changes are rebuilt as groups, called guards in the code. There is no nine-group limit at this step. This procedure also runs on *every* nine-label pivot for the diagnostic controls. It is independent of the first pass's projected rows and candidate reductions, but uses the same tree representation.

### Safe reductions for the independent confirmation

The bit vector of ordinary rows passing a candidate must have at least $g-1$ ones and at least one zero. Discard candidates failing this test. Merge two others only when their full ordinary supports **and all their guard memberships** agree. Two actual companions cannot have the same ordinary support. Replacing a selected member by the representative of its exact class preserves all ordinary hits, private positions and guard credits. The representative is also displayed by $T$.

Retain the original full rows throughout the next iteration. Let $L$ be the current set of candidate representatives. For an ordinary row $R$ put $P=L\cap R$ and $H=L\setminus R$.

1. An empty $H$ rejects the orbit immediately. So does a guard with no live member.
2. If $|P|<g-1$, the row has no possible private owner. Otherwise the possible owners are the elements of $H$ lying in every guard disjoint from $P$. Indeed a private row contains all other selected representatives, so its owner alone must meet any such guard.
3. A row is called viable when this owner set is nonempty. Retain precisely the candidates that are possible owners somewhere and occur in at least $g-1$ viable rows. Each actual representative survives since the private rows of all other members supply those positions. Reject if there are too few candidates or viable rows, and repeat if any candidate was removed.

By induction every true guarded cover has a representative cover throughout this iteration. In particular a row with zero possible owners remains a coverage obligation at every step. The iteration terminates because the live set decreases whenever it changes.

### Branching and checking the result

`Confirmation::branch` starts with every ordinary row unhit and every guard unmet. It can branch on any unmet guard or unhit ordinary row. It stores the unhit mask separately from the possible private sets. After choosing a candidate the new unhit mask is the old mask intersected with its ordinary support. Its own private set consists of the previously unhit rows for which it is a possible owner. Earlier private sets are intersected with the new candidate's support. A branch with an empty private set or too few viable unhit positions to witness the remaining required owners cannot succeed. Each additional class must hit a fresh ordinary row even when chosen to meet a guard. Stop only when all ordinary rows have been hit, all guards have been met and there are at least $g$ chosen companions.

A surviving cover is checked directly by `Confirmation::verify` against the original full rows and all guard groups. It must hit every ordinary row and have a private row for each selected candidate. Every binary display of the pivot is contained in a maximal ordinary row, so these conditions exclude a common display. The private rows supply all companion deletions, and $T$ supplies the pivot deletion. Conversely, for a minimal obstruction represented using an optimum $T$, the guard conditions and both stages of necessary tests hold. This establishes the validity of combining the zero jobs of the reviewed first pass with the confirmed outcomes of its positive orbits, using the same profile order and score.

## 5. Reproduction and counts

Extract the three named sources below into one directory. We used GCC 13.3 and Python with assertions enabled. These commands use the portable bit operations. Our twelve-label run added `-march=native -DFAST_BMI2` on an x86-64 machine with BMI2, to select hardware parallel bit extract and deposit. For the complete search do not define CHECK_PILOT, which truncates each job.

```sh
g++ -std=c++20 -O3 bound12x.cpp -o census
./census weak > full.log
python3 -I -B audit12x.py full.log
g++ -std=c++20 -O2 hits12.cpp -o hits
./hits
```

For shorter jobs use `./census weak FIRST LAST` with integer endpoints and LAST exclusive. Job number is twelve times the zero-based shape index plus the zero-based profile index. We ran the 37 ranges of length twelve, one per shape, and provided the 37 complete logs together to the Python audit. For an isolated shape use e.g. `./census weak 12 24 > part.log` followed by `python3 -I -B audit12x.py --partial part.log`. Running the Python audit without logs gives just the census. The C++ mode name weak refers to the screening procedure. The recorded hits include only confirmed cases.

| Profile | Columns | Trees per pivot | Failing pivot orbits | Screening nodes | Provisional | Confirmation nodes |
|---|---:|---:|---:|---:|---:|---:|
| 2,7 | 7,920 | 50,363,775 | 30,549 | 855 | 0 | 0 |
| 3,6 | 18,480 | 13,735,575 | 67,964 | 2,575 | 0 | 0 |
| 4,5 | 27,720 | 7,630,875 | 95,639 | 942 | 0 | 0 |
| 2,2,6 | 41,580 | 4,578,525 | 133,417 | 50,960,400 | 0 | 0 |
| 2,3,5 | 166,320 | 1,526,175 | 475,137 | 156,772,084 | 0 | 0 |
| 2,4,4 | 103,950 | 1,090,125 | 286,793 | 218,645,452 | 5 | 0 |
| 3,3,4 | 138,600 | 654,075 | 367,752 | 20,474,022 | 4 | 152 |
| 2,2,2,5 | 83,160 | 508,725 | 219,672 | 86,308,017 | 0 | 0 |
| 2,2,3,4 | 415,800 | 218,025 | 997,396 | 86,539,637 | 2 | 26 |
| 2,3,3,3 | 184,800 | 130,815 | 424,629 | 8,935,560 | 0 | 0 |
| 2,2,2,2,4 | 51,975 | 72,675 | 124,915 | 5,371,403 | 0 | 0 |
| 2,2,2,3,3 | 138,600 | 43,605 | 311,482 | 2,053,756 | 1 | 444 |
| **Total over shapes** | | | **3,535,345** | **636,064,703** | **12** | **622** |

The twelve provisional cases give **zero** confirmed hits. The full-row solver rejected four by a row admitting all remaining representatives, two by an empty guard, one for too few viable candidates, and five by exhaustion. All twelve also have the shorter certificates in §4.

### Independent check of the enumeration

The Python code generates unrooted binary shapes by taking rooted binary trees on eleven leaves, adjoining one leaf and erasing the choice of root using the graph center. It orders the resulting distinct shapes by the leaf centroid just to match the C++ job indices. The sum of the 37 labelled orbit sizes is 654,729,075.

Color the leaves by block names, with one special color for all singleton positions. Count the colorings with specified sizes and the subset passing all cuts, keeping a histogram of colors within each branch. A cut fails if at least two nonsingleton colors occur strictly between zero and their full counts. For ordered leaves this gives the number of columns and candidate widths after dividing out the permutations of equal-sized block names.

For the pivot count quotient also by symmetries of the tree. Permutations of colors commute with permutations of identical branches. To count child tuples modulo branch permutations fixed by a color permutation π, average the fixed counts of the joint actions over the allowed branch permutations. This is Burnside averaging with a commuting action. Indeed an orbit fixed by π contributes its size times the stabilizer size divided by the group order. Other orbits contribute zero. For a branch cycle of length L the first child must be fixed up to symmetry by π raised to L, and its successive images supply the rest. Average at the root over equal-sized color permutations. Subtract the displayed count from the total to obtain the failing pivot orbits. Double-counting displayed tree-column pairs gives trees per column.

All **444** cumulative candidate widths and pivot counts, and the profile and labelled tree totals, matched. The audit checks accounting including the confirmation lines. It does not repeat either cover recursion.

### Regression and positive controls

```sh
g++ -std=c++20 -O3 -DLABELS=9 -DCHECK_ALL bound12x.cpp -o nine
./nine control
./nine weak
for n in 10 11
do
    g++ -std=c++20 -O3 -DLABELS=$n bound12x.cpp -o test
    ./test weak
done
```

| Labels | Required companions | Cases | Screening nodes | Confirmation nodes | Confirmed positive cases |
|---:|---:|---:|---:|---:|---:|
| 9 | 6 | 3,962 | 558,836 | 872,335 | 79 |
| 9 | 7 | 3,962 | 302,538 | 435,674 | 0 |
| 10 | 7 | 39,974 | 2,314,052 | 0 | 0 |
| 11 | 7 | 379,795 | 21,907,903 | 0 | 0 |

With CHECK_ALL the full-row solver tests every orbit, aborting for a missed positive. On nine labels the provisional and confirmed hits agreed. A portable run with confirmation only for provisional cases also found the same 79 positives, with 53,715 confirmation nodes. Counts of positive orbits can differ from an earlier program because the score and guard constraints change which omission trees are retained. The eleven-label widths and orbit counts match all 162 jobs of desk 23522.

This completes the finite result. The consequence for a smallest counterexample uses the previous reductions cited at the beginning.

## Source appendix

Extract the code blocks verbatim with LF line endings and one final newline. SHA-256 hashes are given for a transcription check.

### bound12x.cpp

    02d35f1c8ff48c436f9cd7a9849481ea688b118a65fdd34f54a59446ffd059d2  bound12x.cpp

```cpp
// Full verification of positive orbits from the bound12.cpp filter.
// Ordinary coverage and potential private witnesses are separate below.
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
#define LABELS 12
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
            if(compatible(qs[j],touches))live[j>>6]|=Word(1)<<(j&63);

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
                if(!possible)continue;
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

    vector<Bits> may;
    bool run(const Gate& gate) {
        if(n<goal)return false;
        for(int i=0;i<n;++i)positions(rows[i],[&](int j) {
            support[j][i/64]|=Word(1)<<(i%64);
        });
        guards.resize(gate.groups.size(),Row{});
        map<Bits,int> done;
        Row idle{};
        vector<int> rep(support.size(),-1);
        may.resize(support.size());
        positions(gate.live,[&](int j) {
            int ct=0;for(Word v:support[j])ct+=popcount(v);
            if(ct<goal-1||ct==n)return;
            int k=done.emplace(support[j],j).first->second;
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
        return branch(0,idle,n,gate.all);
    }
    bool branch(int d, Row idle, int free_count, unsigned missing) {
        ++nodes;
        deepest=max(deepest,d);
        if (free_count==0) return d>=goal && !missing;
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
            if (valid && branch(d+1,idle,remaining,missing&~guardhits[64*z+i])) return true;
        }
        return false;
    }
};

// Independent confirmation after a positive first pass. Start again
// with the complete maximal rows and the original candidate columns.
// A row can be unusable as a private witness and still require coverage.
struct Confirmation {
    const vector<Row>& full;
    int n, words, width, goal;
    vector<Row> guards, owners;
    vector<Bits> support, may;
    Bits viable;
    Row live{};
    struct Frame {
        vector<Bits> masks; // index 0 = all unhit rows, others = private sets
        vector<int> missing;
    };
    vector<Frame> frames;
    vector<int> chosen, witnesses;
    uint64_t nodes=0;
    int deepest=0, owner_rows=0, failed_row=-1;
    const char* reason="not_started";

    Confirmation(const vector<Row>& rows,int bound,int target)
        : full(rows),n(int(rows.size())),words((n+63)/64),width(bound),goal(target),
          owners(n),support(width,Bits(words)),may(width),viable(words) {}

    bool fail(const char* message,int row=-1) {
        failed_row=row;
        reason=message;
        return false;
    }
    // Unlike the first pass, there is no limit on the number of guard
    // groups. Keep each strictly improving change, including duplicates.
    void build_guards(const Column& p,const vector<Change>& moves,const Tests& pass) {
        for(auto [a,b,x,y]:moves) {
            if(score(a,p)+score(b,p)<=score(x,p)+score(y,p))continue;
            Row g{};
            for(int z=0;z<WIDTH;++z) {
                Word ok=pass[x][z];
                if(y)ok&=pass[y][z];
                g[z]=pass[leaves][z]&~ok;
            }
            guards.push_back(g);
        }
    }
    bool candidates() {
        if(n<goal)return fail("too_few_ordinary_rows");
        for(int i=0;i<n;++i)positions(full[i],[&](int j) {
            support[j][i/64]|=Word(1)<<(i%64);
        });
        // Two members of a cover cannot have equal ordinary support.
        // Identify them only if all their guard memberships also agree.
        set<Bits> seen;
        for(int j=0;j<width;++j) {
            int ct=0;
            for(Word v:support[j])ct+=popcount(v);
            if(ct<goal-1||ct==n)continue;
            Bits key=support[j];
            key.resize(words+(guards.size()+63)/64);
            Word bit=Word(1)<<(j&63);
            for(int k=0;k<int(guards.size());++k)
                if(guards[k][j/64]&bit)key[words+k/64]|=Word(1)<<(k&63);
            if(seen.insert(move(key)).second)live[j/64]|=bit;
        }
        return count_bits(live)>=goal||fail("too_few_initial_classes");
    }
    bool trim() {
        for(;;) {
            for(const Row& g:guards)if(!meet(g,live))return fail("empty_guard");
            Row next{};
            fill(viable.begin(),viable.end(),Word(0));
            owner_rows=0;
            for(int i=0;i<n;++i) {
                Row present{},miss{};
                for(int z=0;z<WIDTH;++z) {
                    present[z]=live[z]&full[i][z];
                    miss[z]=live[z]&~full[i][z];
                }
                // This test precedes any private-row restrictions.
                if(!count_bits(miss))return fail("unhittable_ordinary_row",i);
                owners[i]={};
                if(count_bits(present)<goal-1)continue;
                for(auto& g:guards)if(!meet(g,present))
                    for(int z=0;z<WIDTH;++z)miss[z]&=g[z];
                if(!count_bits(miss))continue;
                owners[i]=miss;
                viable[i/64]|=Word(1)<<(i%64);
                ++owner_rows;
                for(int z=0;z<WIDTH;++z)next[z]|=miss[z];
            }
            if(owner_rows<goal)return fail("too_few_owner_rows");
            // Each retained candidate must pass distinct possible
            // witnesses of at least goal-1 other selected owners.
            positions(next,[&](int j) {
                int ct=0;
                for(int w=0;w<words;++w)ct+=popcount(viable[w]&support[j][w]);
                if(ct<goal-1)next[j/64]&=~(Word(1)<<(j%64));
            });
            if(next==live)break;
            live=next;
            if(count_bits(live)<goal)return fail("too_few_viable_candidates");
        }
        positions(live,[&](int j){may[j].assign(words,0);});
        for(int i=0;i<n;++i)positions(owners[i],[&](int j) {
            may[j][i/64]|=Word(1)<<(i%64);
        });
        return true;
    }

    bool branch(int d,Row idle,int unhit,int fresh) {
        ++nodes;deepest=max(deepest,d);
        auto& cur=frames[d];
        if(unhit==0)return d>=goal&&cur.missing.empty();
        if(!fresh||d+fresh<goal)return false;
        // All unmet improvement groups are eligible for branching.
        // Every ordinary row also stays in masks[0] until it is hit,
        // whether or not it could serve as a private witness.
        Row choice{};
        int best=64*WIDTH+1;
        auto consider=[&](const Row& r,bool hit) {
            Row options{};
            for(int z=0;z<WIDTH;++z)
                options[z]=idle[z]&(hit?~r[z]:r[z]);
            int ct=count_bits(options);
            if(ct<best){choice=options;best=ct;}
            return ct!=0;
        };
        for(int k:cur.missing)if(!consider(guards[k],false))return false;
        int limit=12;
        for(int w=0;w<words&&limit>0;++w)
            for(Word b=cur.masks[0][w];b&&limit>0;b&=b-1,--limit)
                if(!consider(full[64*w+countr_zero(b)],true))return false;
        auto& next=frames[d+1];
        if(next.masks.empty())next.masks.assign(d+2,Bits(words));
        for(int z=0;z<WIDTH;++z)for(Word b=choice[z];b;b&=b-1) {
            int i=countr_zero(b),j=64*z+i;
            Word bit=Word(1)<<i;
            idle[z]&=~bit;
            const Bits& pass=support[j];
            int remaining=0, future=0;
            Word witness=0;
            for(int w=0;w<words;++w) {
                Word a=cur.masks[0][w];
                Word v=a&pass[w];
                next.masks[0][w]=v;
                remaining+=popcount(v);
                future+=popcount(v&viable[w]);
                witness|=(next.masks[d+1][w]=a&may[j][w]);
            }
            if(!witness||d+1+future<goal)continue;
            bool valid=true;
            for(int k=d;k>0&&valid;--k) {
                Word remain=0;
                for(int w=0;w<words;++w)
                    remain|=(next.masks[k][w]=cur.masks[k][w]&pass[w]);
                valid=remain!=0;
            }
            if(!valid)continue;
            next.missing.clear();
            for(int k:cur.missing)if(!(guards[k][z]&bit))next.missing.push_back(k);
            chosen.push_back(j);
            if(branch(d+1,idle,remaining,future))return true;
            chosen.pop_back();
        }
        return false;
    }
    // Recheck a reported cover directly, using only unprojected rows
    // and the original membership of each guard.
    bool verify() {
        if(int(chosen.size())<goal)return false;
        Row picked{};
        for(int j:chosen)picked[j/64]|=Word(1)<<(j%64);
        if(count_bits(picked)!=int(chosen.size()))return false;
        for(const Row& g:guards)if(!meet(g,picked))return false;
        witnesses.assign(chosen.size(),-1);
        for(int i=0;i<n;++i) {
            int owner=-1;
            for(int k=0;k<int(chosen.size());++k) {
                int j=chosen[k];
                if(full[i][j/64]&(Word(1)<<(j%64)))continue;
                if(owner>=0){owner=-2;break;}
                owner=k;
            }
            if(owner==-1)return false;
            if(owner>=0)witnesses[owner]=i;
        }
        return find(witnesses.begin(),witnesses.end(),-1)==witnesses.end();
    }
    bool run(const Column& p,const vector<Change>& moves,const Tests& pass) {
        build_guards(p,moves,pass);
        if(!candidates()||!trim())return false;
        frames.resize(min(count_bits(live),n)+1);
        auto& root=frames[0];
        root.masks.emplace_back(words,~Word(0));
        if(n%64)root.masks[0].back()=(Word(1)<<(n%64))-1;
        root.missing.resize(guards.size());
        iota(root.missing.begin(),root.missing.end(),0);
        if(!branch(0,live,n,owner_rows))return fail("exhausted");
        if(!verify()) {
            fputs("ERROR invalid cover from confirmation\n",stderr);
            abort();
        }
        reason="verified_cover";
        return true;
    }
};

void print_masks(const Column& p) {
    for(int b:p)printf(" %d",b);
    putchar('\n');
}

int main(int argc, char** argv) {
    string mode = argc>1 ? argv[1] : "weak";
    if (mode!="control" && mode!="weak") return 2;
    int goal = mode=="weak" ? 7 : 6;
    int first=argc>2 ? atoi(argv[2]) : 0;
    int last=argc>3 ? atoi(argv[3]) : 10000;
    if (argc>4) return 2;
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
    uint64_t total_nodes=0,total_extra=0;
    long long total_provisional=0;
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
        array<Row,leaves+1> pass{};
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
        h=-1;
        for (const auto& [profile,cols] : pivots) {
            ++h;
            add(cols);
            int index=job++;
            if (index<first || index>=last) continue;
            set<Column> seen;
            int orbits=0, hits=0, maxrows=0, deepest=0;
            uint64_t nodes=0,extra_nodes=0;
            int provisional_hits=0;
            double extra_time=0.0;

            for(auto& p:cols) {
                if (displays(sh.t,p) || seen.contains(p)) continue;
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
                        Search search(rows,width,goal);
                        provisional=search.run(gate);
                        deepest=max(deepest,search.deepest);
                        nodes+=search.nodes;
                    }
                }
                ++orbits;
                size_t column0=size_t(&p-&cols[0]);
                if(provisional) {
                    ++provisional_hits;
                    printf("provisional job %d orbit1 %d column0 %zu pivot",index,orbits,column0);
                    print_masks(p);
                    fflush(stdout);
                }
#if defined(CHECK_PILOT) || defined(CHECK_ALL)
                bool confirm=true;
#else
                bool confirm=provisional;
#endif
                if(confirm) {
                    double t0=seconds();
                    // Use the original universe and ordinary DP, even if
                    // the first pass removed candidates or witness rows.
                    auto full=clusters[h].compute(pass,width,relabel(cols[0],p));
                    Confirmation exact(full,width,goal);
                    bool hit=exact.run(p,moves,pass);
                    if(hit&&!provisional) {
                        fprintf(stderr,"ERROR lost exact hit job %d orbit1 %d column0 %zu\n",
                            index,orbits,column0);
                        abort();
                    }
                    double elapsed=seconds()-t0;
                    extra_time+=elapsed;
                    extra_nodes+=exact.nodes;
                    if(provisional) {
                        int projected_unhittable=-1;
                        for(int i=0;i<int(full.size());++i)if(subset(gate.live,full[i])) {
                            projected_unhittable=i;break;
                        }
                        printf("confirmation job %d orbit1 %d column0 %zu result %s rows %d "
                               "guards %zu candidates %d viable_rows %d failed_row0 %d "
                               "filter_unhittable_row0 %d nodes %llu seconds %.6f\n",
                               index,orbits,column0,exact.reason,exact.n,exact.guards.size(),
                               count_bits(exact.live),exact.owner_rows,exact.failed_row,
                               projected_unhittable,(unsigned long long)exact.nodes,elapsed);
                        if(hit&&mode=="weak") {
                            for(int u=0;u<int(exact.chosen.size());++u) {
                                int j=exact.chosen[u];
                                printf("verified member0 %d private_row0 %d masks",j,exact.witnesses[u]);
                                print_masks(qs[j]);
                            }
                        }
                        fflush(stdout);
                    }
                    hits+=hit;
                }
#ifdef CHECK_PILOT
                if(orbits>=CHECK_PILOT)break;
#endif
            }
            total_hits+=hits;
            total_provisional+=provisional_hits;
            total_extra+=extra_nodes;
            total_orbits+=orbits;
            total_nodes+=nodes;
            printf("validation job %d provisional %d verified %d confirm_nodes %llu confirm_sec %.6f\n",
                   index,provisional_hits,hits,(unsigned long long)extra_nodes,extra_time);
            printf("job %d width %d pivots %d hits %d rows %d depth %d nodes %llu sec %.3f\n",
                index,width,orbits,hits,maxrows,deepest,(unsigned long long)nodes,seconds());
            fflush(stdout);
        }
    }
    printf("validation total provisional %lld verified %lld confirm_nodes %llu\n",
           total_provisional,total_hits,(unsigned long long)total_extra);
    printf("total pivots %lld hits %lld nodes %llu\n",total_orbits,total_hits,(unsigned long long)total_nodes);
    return mode!="control" && total_hits>0;
}
```

### hits12.cpp

    c5a6ee5c3e7545f383a7978880a74c90fe6d4d84080bd2e21b8a2a71380968a0  hits12.cpp

```cpp
// Reconstruct the twelve flagged candidate sets without any cover search.
// Print an ordinary tree displaying every member left in each set.
#define main census_entry
#include "bound12x.cpp"
#undef main
static_assert(N==12);
#ifdef NDEBUG
#error Run with assertions enabled
#endif

struct Case {int job, index; Column pivot;};
const Case cases[]={
    {5,60783,{101,1536,2328}},
    {5,60886,{101,792,2176}},
    {5,61014,{101,384,2584}},
    {6,90733,{101,896,2072}},
    {17,60786,{101,1536,2200}},
    {17,60886,{101,792,2176}},
    {18,90643,{101,1792,2072}},
    {20,121152,{101,640,1280,2072}},
    {131,112132,{10,20,33,1600,2432}},
    {258,95640,{88,1570,2432}},
    {272,136733,{88,640,1280,2086}},
    {282,98830,{82,1572,2432}}
};

bool clean(int cut,const vector<Column>& family){
    for(auto& p:family) {
        int count=0;
        for(int block:p) {
            int a=cut&block;
            if(a!=0 && a!=block && ++count>1)return false;
        }
    }
    return true;
}
void tree(const vector<Column>& family){
    int take[leaves+1]={};
    for(int s=1;s<=leaves;++s){
        if((s&(s-1))==0){take[s]=s;continue;}
        if(!clean(s,family))continue;
        for(int u=(s-1)&s;u;u=(u-1)&s)
            if(take[u]&&take[s^u]){take[s]=u;break;}
    }
    assert(take[leaves]);
    vector<int> todo{leaves}, out;
    while(!todo.empty()){
        int s=todo.back(); todo.pop_back();
        int u=take[s]; assert(u);
        if(s==u)continue;
        if(s!=leaves)out.push_back(s);
        todo.push_back(u);todo.push_back(s^u);
    }
    assert(out.size()==N-3);
    for(int s:out){
        assert(clean(s,family));
        printf(" %d",s);
    }
    puts("");
}

int main(){
    const auto reps=shapes();
    Classes classes;Column temp;
    make_columns(classes,temp,taxa,N-5,1);
    assert(classes.size()==12);
    for(auto& c:cases){
        auto& t=reps.at(c.job/12).t;
        int j=0;
        Tests pass{};
        vector<Column> cand;
        for(auto& [key,cols]:classes){
            for(auto& q:cols)if(displays(t,q)){
                int v=int(cand.size());assert(v<64*WIDTH);
                cand.push_back(q);
                for(int s=1;s<=leaves;++s)if(allows(s,q))pass[s][v/64]|=Word(1)<<(v%64);
            }
            if(j++!=c.job%12)continue;
            auto& p=cols.at(c.index);
            assert(p==c.pivot&&!displays(t,p));
            Gate gate;
            assert(gate.setup(p,changes(t),pass,cand,7));
            gate.build_omit();
            auto rows=Dense(gate).compute(Clusters(cols[0]),pass,relabel(cols[0],p));
            assert(gate.filter(rows));
            vector<Column> family{p};
            positions(gate.live,[&](int k){family.push_back(cand.at(k));});
            printf("%d %d %zu :",c.job,c.index,family.size()-1);
            tree(family);
            break;
        }
    }
    return 0;
}
```

### audit12x.py

    7451673d0de5567768a79164545b167595d31c1570dbde3cd91964068fa014b3  audit12x.py

```python
# Independent 12-label census for bound12x.cpp. Python 3.9+ standard library.
#   python audit12x.py                 # per-profile and per-shape table
#   python audit12x.py --jobs          # one width/pivot pair per job
#   python audit12x.py run.log         # compare one complete weak-mode run
#   python audit12x.py a.log b.log     # combine several complete job ranges
#   python audit12x.py --partial a.log # compare only the jobs in one range
# Explicit logs must use bound12x.cpp's header and complete per-job output.
# A partial check still expects full pivot counts in every job present.
# For a full log, compile with -DLABELS=12, run weak without CHECK_PILOT.
#
# We independently generate the unlabeled trees by graph-center peeling.
# Only the presentation order uses the C++ leaf-centroid convention.
# Burnside averages count the failing pivot orbits for each tree shape and
# profile. These checks do not repeat the cover search or certify its hits.

import argparse
import re
from collections import Counter, defaultdict
from functools import cache
from itertools import combinations_with_replacement, permutations
from math import factorial, prod
from pathlib import Path

N = 12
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


def job_key(t):
    """Order the independently generated trees as in bound12x.cpp::shapes."""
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


def audit_logs(paths, header, jobs, partial):
    found = set()
    totals = [0, 0, 0, 0]
    reasons = Counter()
    for path in paths:
        lines = path.read_text(encoding="utf-8").splitlines()
        assert lines[:len(header)] == header, f"{path} has a different census"
        assert lines[len(header)].startswith(f"n {N} mode weak setup "), path
        subtotal = [0, 0, 0, 0]
        data = iter(lines[len(header) + 1:-2])
        for line in data:
            records = []
            while line.startswith("provisional job "):
                m = re.fullmatch(
                    r"provisional job (\d+) orbit1 (\d+) column0 (\d+) pivot((?: \d+)+)", line
                )
                assert m, (path, line)
                job, orbit, col = map(int, m.groups()[:3])
                masks = list(map(int, m[4].split()))
                bits = 0
                for mask in masks:
                    assert 0 < mask < 2**N and not (bits & mask)
                    bits |= mask
                assert tuple(sorted(bin(b).count("1") for b in masks)) == PROFILES[job % len(PROFILES)]
                line = next(data)
                m = re.fullmatch(
                    rf"confirmation job {job} orbit1 {orbit} column0 {col} result (\w+) "
                    r"rows \d+ guards \d+ candidates \d+ viable_rows \d+ failed_row0 -?\d+ "
                    r"filter_unhittable_row0 -?\d+ nodes (\d+) seconds [\d.]+", line
                )
                assert m and m[1] in {
                    "too_few_ordinary_rows", "too_few_initial_classes", "empty_guard",
                    "unhittable_ordinary_row", "too_few_owner_rows",
                    "too_few_viable_candidates", "exhausted"
                }, (path, line)
                reasons[m[1]] += 1
                records.append((job, orbit, col, int(m[2])))
                line = next(data)
            m = re.fullmatch(
                r"validation job (\d+) provisional (\d+) verified 0 "
                r"confirm_nodes (\d+) confirm_sec [\d.]+", line
            )
            assert m, (path, line)
            job, count, extra = map(int, m.groups())
            assert count == len(records) and extra == sum(r[3] for r in records)
            assert job not in found and job < len(jobs), (path, line)
            found.add(job)
            line = next(data)
            m = re.fullmatch(
                rf"job {job} width (\d+) pivots (\d+) hits 0 rows \d+ "
                r"depth \d+ nodes (\d+) sec [\d.]+", line
            )
            assert m, (path, line)
            width, pivots, nodes = map(int, m.groups())
            assert (width, pivots) == jobs[job], (path, line, jobs[job])
            previous = (0, -1)
            for j, orbit, col, _ in records:
                assert j == job and previous[0] < orbit <= pivots and previous[1] < col
                previous = (orbit, col)
            subtotal = [a + b for a, b in zip(subtotal, (pivots, nodes, count, extra))]
        p, n, c, e = subtotal
        assert lines[-2] == f"validation total provisional {c} verified 0 confirm_nodes {e}", path
        assert lines[-1] == f"total pivots {p} hits 0 nodes {n}", path
        totals = [a + b for a, b in zip(totals, subtotal)]
    assert found, "No jobs"
    if not partial:
        assert len(found) == len(jobs), f"Missing {len(jobs) - len(found)} jobs"
    p, n, c, e = totals
    print(f"Matched {len(found)} of {len(jobs)} jobs with {p} pivot cases.")
    print(f"Logs report 0 verified hits, {n} screening nodes, {c} provisional hits, {e} confirmation nodes.")
    print("Rejections", sorted(reasons.items()))


def main():
    if not __debug__:
        raise RuntimeError("Run with Python assertions enabled.")
    parser = argparse.ArgumentParser(description="Check the twelve-label census.")
    parser.add_argument("--jobs", action="store_true", help="print individual jobs")
    parser.add_argument("--partial", action="store_true", help="allow missing jobs")
    parser.add_argument("logs", nargs="*", type=Path)
    args = parser.parse_args()
    if args.partial and not args.logs:
        parser.error("--partial requires at least one log")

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
        for sig, (w, p) in zip(signatures, counts):
            previous = sig[-1][0] if sig else 0
            sig.append((previous + w, p))

    jobs = [pair for sig in signatures for pair in sig]
    print(f"total jobs {len(jobs)} pivots {total_pivots}")
    if args.jobs:
        for j, (w, p) in enumerate(jobs):
            print(f"job {j} width {w} pivots {p}")
    elif not args.logs:
        k = len(PROFILES)
        print(f"Each shape lists width/pivots in profile order. Job = {k}*shape + type.")
        for j, sig in enumerate(signatures):
            print(f"shape {j:02} " + " ".join(f"{w}/{p}" for w, p in sig))
    if args.logs:
        audit_logs(args.logs, header, jobs, args.partial)


if __name__ == "__main__":
    main()
```
