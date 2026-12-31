# Five-state characters on thirteen taxa and the block sizes required for a failure of seven-locality

*A supplementary mathematical note for the [Left to Solve team](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states), prepared with AI assistance.*

**Finite result.** Suppose a finite family of characters on thirteen labels has at most five states per character. If each subfamily of at most seven characters has a perfect phylogeny but the whole family does not, take any incompatible subfamily minimal under removal of a character. A block means a nonsingleton state. The subfamily must satisfy one of the following two conditions.

* There is a five-block character with at least two blocks of size at least three. Its block sizes are $2,2,2,3,4$ or $2,2,3,3,3$.
* There is no five-block character. At least one character has four blocks and **every** four-block character has a block of size two.

In particular seven-locality holds for any number of characters if each has at most three nonsingleton states. It still holds if we allow, in addition, four blocks all of size at least three or five blocks of sizes $2,2,2,2,5$.

The number of characters is unrestricted. No reduction in arity is assumed. [Desk 23526](https://github.com/mahdip72/left-to-solve-biology/blob/7e315a23e72a1e66ae298dee6b4244083fe68645/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-8.md) covers up to twelve labels without any limit on the number of nonsingletons beyond the state count. The calculation here is on exactly thirteen labels. Padding by copying could add a nonsingleton state, so we do not use padding.

## Method and credit

The argument develops the [twelve-label computation](https://github.com/mahdip72/left-to-solve-biology/blob/7e315a23e72a1e66ae298dee6b4244083fe68645/notes/perfect-phylogeny-local-obstructions-four-states/mahdip72-8.md). For the omission display and cover method see greenpendulum's [PR 1280](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1280). We use the interchange observation and split recursion of TanmayPatil-1's [PR 1478](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1478) §4, together with the score, two-edge changes and private-row tests of desk 23526. The search does not rely on any larger arity or five-state claim.

There are 66 binary tree shapes. We test the nine profiles with two or three blocks and two further profiles, for 11,162,420 pivot orbits in 726 jobs. Even the necessary test has zero survivors. The appendix includes the search and a different enumeration checking the job counts. The six untested profiles are open in this calculation.

## 1. Target and ordinary rows

A character is a partition of the taxon labels. A block is a nonsingleton state. A gap is a singleton state or its label. A display has the labels as leaves and vertex-disjoint hulls of the states of each character. Resolve higher degrees to three, which preserves a display. In a binary tree it suffices to check that no edge separates members of two different blocks of a character. Indeed two hulls meeting at an internal vertex each use at least two of its three incident edges. Thus any failure has a quartet witness, two labels in each of the two offending blocks on opposite sides of an edge.

Start with a character-minimal incompatible family of at least eight characters. Replace each character by its nonvacuous weakenings with exactly five states formed by splitting off singleton labels. For a four-state character with four blocks of sizes $3,3,3,4$, use only the four ways of splitting off one label from the large block. Their conjunction is equivalent to the character. Hulls can only shrink, and any specified quartet failure can be preserved by leaving its two pairs intact while splitting off other labels until five states are reached. One could go as far as eleven states with these two pairs intact. In the special four-state case at most two labels of the large block occur in the quartet, so one of the four allowed choices preserves it. Splitting off singletons never increases the number of nonsingleton states. Keep track of the original owner of each copy. Shrinking the expanded list to an inclusion-minimal incompatible subfamily still uses every original owner, as omitting one would give a display. No identical columns survive together. This proves the reduction.

Order the profiles first by block count and then lexicographically by sorted block sizes. Take a pivot p of maximum profile, and a binary tree T displaying every other member, chosen optimally as in §2. It must fail p. Candidates are all exact five-state nonvacuous characters displayed by T with profile at most that of p. Write C for the actual companions, m for their number and g for the required lower bound on m. We use g = 7, and g = 6 for positive controls.

Here is why the eleven pivot profiles suffice for the stated conclusions. A five-block character already has exactly five states and remains unchanged in the minimal expansion. If any such character is present, but none has two blocks of size at least three, the maximum profile has to be $(2,2,2,2,5)$, index 14. If there is no five-block character and some four-block character has every block of size at least three, its sizes are $(3,3,3,3)$ with a singleton, or $(3,3,3,4)$ with none. Either way its owner contributes $(3,3,3,3)$ to the expansion. This is the largest four-block profile, index 13. Finally, if no original character has four or five blocks, only the profiles numbered 0 through 8 are possible. In the cases with a high pivot **all** lower profiles are allowed as companions, including those not tested as pivots.

A row is the set of candidates displayed by a binary tree displaying p. Every row must be hit by C, meaning it omits at least one member. Each q in C requires a *private row* containing every other companion and missing q, supplied by the display after deleting q. Enlarging it to an attainable maximal row preserves this property since it cannot also display q. These m witnesses stay distinct after projecting onto any universe containing C.

Generate shapes at the unique centroid vertex at which each branch has strictly less than half the leaves, since thirteen is odd. Following a direction with more than half the leaves finds this center. Enumerate rooted branches recursively by unordered pairs. Symmetries permute equal branches at the center and within branches. Check their action on splits and the sum of the orbit sizes. For each shape process candidates cumulatively in profile order. Generate block masks in increasing order with the sum of block sizes minus one per block equal to thirteen minus five. Enumerate failing pivots modulo the shape symmetries. Every pair (T,p) is covered up to simultaneous relabelling.

To get rows, root away from the last leaf. Enumerate clusters permitted by a reference pivot of each profile and relabel to the actual pivot matching blocks and gaps. At a cluster take all unordered bipartitions into smaller clusters. Intersect a mask from each child with the candidates permitting the cluster cut, with leaves initially permitting all candidates. Union the lists over bipartitions. Inclusion-maximal masks suffice by monotonicity of intersection. At the root this gives exactly the maximal rows. The screening version below also prunes within clusters.

## 2. The tree score and the groups of candidate blockers

For a split with side $s$, put $u_B=|B\cap s|\,|B\setminus s|$ for each block of $p$. Write $a=\sum_B u_B$, $b=\sum_{B<D}u_Bu_D$, and $k=\min(|s|,n-|s|)$. Minimize over companion displays the sum over internal cuts of

$$
10^6 [b>0]+1000b+20a-k .
$$

Choose any minimizing tree. The score is invariant under relabelling and under complementing an individual cut. We only need strict score improvements. With thirteen taxa one can have $a=17$ on a split of profile $(2,8)$. No bound on the size of the tie terms relative to the leading term is necessary.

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

1. Project the rows to $L$. Reject the case if any such row contains every member of $L$, since then an actual pivot display also displays $C$. Discard a row as a potential private witness when the possible owner intersection in the displayed formula is empty. The size test on rows need not be repeated after projection. Remove any candidate that cannot own a retained row.
2. For each subset of $a$ groups require at least $g-a$ rows meeting all those groups. When $a\le g-2$, remove every candidate absent from the union of those rows. The code first groups rows by the exact mask of groups met, then adds contributions from supersets to get the counts and unions.
3. Replace $L$ by the survivors and repeat until it stabilizes. Reject if fewer than $g$ candidates or rows survive.

All actual companions and their private rows survive each round by the preceding bounds. Projection can create duplicates. Counting those duplicates only overestimates the available rows. The actual private witnesses remain distinct because all of $C$ is still present.

### Cover recursion on the retained rows

The retained rows are attained by pivot displays after projection. Each must be hit. Every actual companion must have a retained private row. Group candidates with the same incidence on these rows. No two actual companions can belong to the same class by their private rows. A class receives credit for a group or a permitted private row if any representative supplies it. Different credits may use different representatives. This relaxes the test, so a zero result is decisive and a positive result needs further analysis. Any selected class must occur on at least $g-1$ rows and miss at least one.

At depth $d$, store the currently unhit rows and each chosen class's possible private rows. Adding a class intersects the old private sets with its support. Its new private set consists of previously unhit rows on which its class has an allowed owner, as recorded in `may`. A row enters this set only if a representative is absent and can meet all its absent groups simultaneously. Every actual owner satisfies this. A branch is impossible if any private set is empty or fewer than $g-d$ unhit rows remain, since all future owners require distinct fresh witnesses.

Branch on an unhit row or unmet group. Testing only a few rows to choose a short branch is safe since any chosen row must be hit. Exclude earlier alternatives from later siblings. Each completion remains in the branch of its first eligible class for that requirement. Stop only after all ordinary rows are hit and then require all groups and at least $g$ owners. Once ordinary rows are covered no further owner can have a private row. In particular the search does not impose a maximum number of companions.

The first pass adds another test in Search::branch. For each earlier owner with at most four possible private rows left, intersect the unused candidates with the union of those rows. Any later member must be present in at least one of them or that earlier owner loses its last private witness. Skipping larger unions only weakens the test. If the number already selected plus the remaining candidate count falls below the target, reject.

## 4. Sizes of the search tables

A row has 65 words of 64 bits. For profiles 0 through 8 the largest cumulative widths over the 66 shapes are 1,158, 1,653, 1,946, 2,002, 2,670, 3,190, 3,498, 3,595 and 3,640, checked by the independent count. At the end of the binary profiles each tree has $\binom{13}3\cdot7=2002$ candidates. Deleting three gaps gives ten leaves and seven internal edges. After the ternaries there are $2002+\binom{13}2\cdot21=3640$. To see the 21, restrict to the eleven active leaves. Choose two of the eight internal edges to cut. Every three-block display arises this way by extending the disjoint hulls to connected regions. Two consecutive edges at a degree-two vertex of the internal skeleton isolate just one taxon, while the three pairs at a degree-three vertex yield one and the same three-block partition. Otherwise the middle block is nonpendant, so the two outer blocks specify the cut edges uniquely. If $d_i$ count vertices of degree $i$ in the skeleton, $d_2+2d_3=2\cdot8-9=7$. Thus $\binom82-7=21$.

### Offsets

The source asserts the unsigned bound on temporary pool offsets. The retained word offsets in `Dense` use signed 32-bit indices. For $w$ words after compression and $s$ retained masks, it suffices that $ws<2^{31}$. For profiles 13 and 14 the maximum width is 4,110, or 65 words. For these two profiles the number of pivot displays is at most 712,215. This bounds the number of masks at **any** cluster for a fixed pivot. Indeed every permitted cluster realization extends by putting the remaining labels on the other side grouped by state, since at most one pivot block crosses the cluster cut. The following details are for profiles 0 through 8, where $w\le57$.

* On at most ten leaves there are at most $17!!=34,459,425$ rooted binary trees, enough even at 57 words. At twelve leaves, the root of the recursion, the reported maximum number of rows over all eleven profiles is 18,234, checked by the audit. This count itself fits a signed integer, since each row has an attaining tree and the largest pivot display count is 916,620,705.
* At eleven leaves the two outside labels are a cherry. Each permitted realization gives a distinct pivot display by adjoining it. For profiles 5 through 8 the total number of pivot displays is at most 19,229,805. For profiles 0 through 4 the width is at most 42 words. If one cherry member is a gap, removing it gives at most $916,620,705/21=43,648,605$ realizations, since reinsertion at any of 21 edges preserves the pivot. Two members of different nonsingleton states are impossible. Contracting a cherry in one state gives a twelve-leaf pivot with five states. Unless just one block remains, this gives at most 50,363,775 displays by the twelve-label count, and $42\cdot50,363,775<2^{31}$.
* The exception is the pair of profile $(2,8)$ itself forming the cherry. Here every candidate also has profile $(2,8)$. Its two-element block lies together on the small side of a cut of the companion tree $T$, containing at most the two labels and three gaps. Root $T$ at its centroid and partition the leaves by the maximal pendant clusters of size at most five, allowing singletons. This small side is contained in one such group. Let $W$ be the union of the one or two groups meeting the pivot pair, so $|W|\le10$.

In this exception take any attaining tree for a retained mask on eleven leaves, with the pivot cherry adjoined. Root it at its centroid and restrict to $W$, refining to a rooted binary tree if necessary, keeping the cherry. Reattach the groups outside $W$ as their original rooted subtrees of $T$, using a fixed binary joining order with $W$ also a subtree. Every candidate displayed before whose small pair lies in $W$ stays displayed, since its witnessing pendant cluster only shrinks on restriction and still excludes its eight-block. If it becomes all of $W$, the attachment edge suffices. Every other candidate has its witnessing cluster in one of the reattached groups. Thus the new tree attains a superset of the mask. At the eleven-leaf node its outside cherry is unchanged, so the mask comparison is on precisely the original cluster. The tests on cluster masks are monotone in this direction. Each retained maximum is therefore attained by one of at most $17!!$ rooted choices for $W$.

## 5. Reproduction and counts

Save the two source blocks from the appendix as `bound13.cpp` and `audit13.py`. Run with assertions on. We used GCC 13.3 on a machine with BMI2 and enabled `-march=native -DFAST_BMI2 -DSTOP_FILE`. The last flag only checks for an absent pause file. Here are the portable commands in Bash. The upper endpoint of each job range is exclusive.

```sh
set -e
g++ -std=c++20 -O3 bound13.cpp -o run13
for i in {0..65}
do
    ./run13 weak "$((17*i))" "$((17*i+9))" > "shape-$i.log"
    ./run13 weak "$((17*i+13))" "$((17*i+15))" > "shape-$i-high.log"
done
python3 -I -B audit13.py --eleven-profiles shape-*.log
```

The full header describes all 17 profiles on thirteen labels, including the six not tested as pivots here. A job is indexed by seventeen times the zero-based shape number plus the zero-based profile index. Use indices 0 through 8, 13 and 14. For the result with at most three blocks alone use just the first range for each shape, and give its logs to the audit with `--through-ternary`. This checks 594 jobs and 9,798,094 pivot orbits. The search uses `weak` for at least seven companions. Do not set `CHECK_PILOT`, which truncates the search.

For each profile, the orbit and search counts are summed over all 66 shapes. Screening nodes count visits to the cover recursion. A zero preliminary count implies that the secondary confirmation code in the source is never needed.

| Blocks | Columns | Trees per pivot | Failing pivot orbits | Screening nodes | Provisional hits |
|---|---:|---:|---:|---:|---:|
| 2,8 | 12,870 | 916,620,705 | 97,150 | 795 | 0 |
| 3,7 | 34,320 | 211,527,855 | 239,477 | 1,645 | 0 |
| 4,6 | 60,060 | 96,149,025 | 381,869 | 1,128 | 0 |
| 5,5 | 36,036 | 74,782,575 | 222,374 | 59 | 0 |
| 2,2,7 | 77,220 | 70,509,285 | 471,938 | 446,832,710 | 0 |
| 2,3,6 | 360,360 | 19,229,805 | 1,912,906 | 1,758,523,721 | 0 |
| 2,4,5 | 540,540 | 10,683,225 | 2,677,910 | 18,567,505,353 | 0 |
| 3,3,5 | 360,360 | 6,409,935 | 1,721,389 | 675,758,730 | 0 |
| 3,4,4 | 450,450 | 4,578,525 | 2,073,081 | 560,407,259 | 0 |
| 3,3,3,3 | 200,200 | 549,423 | 780,207 | 28,111,188 | 0 |
| 2,2,2,2,5 | 135,135 | 712,215 | 584,119 | 142,677,091 | 0 |
| **Total** | | | **11,162,420** | **22,179,819,679** | **0** |

### Independent enumeration

The Python audit generates unrooted binary shapes by taking rooted binary trees on twelve leaves, adjoining one leaf and erasing the choice of root by graph-center peeling. It orders the shapes by the leaf centroid to match the C++ job indices. The orbit sizes sum to $21!!=13,749,310,575$ labelled trees. As a short shape check the centroid branch sizes are $(1,6,6),(2,5,6),(3,4,6),(3,5,5),(4,4,5)$, contributing $21+18+12+6+9=66$ shapes.

Color the leaves by block names, with one special color for all singleton positions. Count the colorings with specified sizes and the subset passing all cuts, keeping a histogram of colors within each branch. A cut fails if at least two nonsingleton colors occur strictly between zero and their full counts. For ordered leaves this gives the number of columns and candidate widths after dividing out the permutations of equal-sized block names.

For the pivot count quotient also by symmetries of the tree. Permutations of colors commute with permutations of identical branches. To count child tuples modulo branch permutations fixed by a color permutation π, average the fixed counts of the joint actions over the allowed branch permutations. This is Burnside averaging with a commuting action. Indeed an orbit fixed by π contributes its size times the stabilizer size divided by the group order. Other orbits contribute zero. For a branch cycle of length L the first child must be fixed up to symmetry by π raised to L, and its successive images supply the rest. Average at the root over equal-sized color permutations. Subtract the displayed count from the total to obtain the failing pivot orbits. Double-counting displayed tree-column pairs gives trees per column.

The audit checks that the logs contain each of the 726 required job indices exactly once and no others, that widths and orbit counts agree in every job, that provisional and verified hits are zero and that the job and file totals agree. This checks the enumeration and accounting independently of the C++ code. It does not reimplement the search.

### Positive and negative controls

```sh
g++ -std=c++20 -O3 -DLABELS=9 -DCHECK_ALL bound13.cpp -o nine
./nine control
./nine weak
```

With `CHECK_ALL` a complete maximal-row search checks every orbit, aborting on a missed hit. Both runs had 3,962 pivot orbits. The control requiring at least six companions found 79 positive orbits, with 558,836 screening and 872,335 confirmation nodes. Requiring seven companions gave zero, with 302,538 screening and 435,674 confirmation nodes.

With zero provisional orbits in the eleven profiles, the maximum-profile argument in §1 proves both necessary conditions in the alternative stated at the beginning.

## Appendix. Replay programs

### bound13.cpp

SHA-256 with LF line endings is `ba95009e64bf71b158b278fa82d03cdc2d6637eb331aaabdec143d64ed31f6e7`.

```cpp
// Full verification of positive orbits, extended to thirteen labels.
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
#define LABELS 13
#endif
constexpr int N=LABELS;
static_assert(9<=N && N<=13);
using Tree = array<int, N-3>;
using Perm = array<int, N>;
using Column = vector<int>;
using Bits = vector<Word>;
constexpr int taxa = (1<<N)-1, leaves = taxa>>1;  // root at leaf N-1
constexpr int WIDTH = N==13 ? 65 : N==12 ? 41 : N==11 ? 24 : N==10 ? 13 : 6;
constexpr long long ntrees = N==13 ? 13749310575LL : N==12 ? 654729075 : N==11 ? 34459425 : N==10 ? 2027025 : 135135;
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
        printf(" columns %zu trees %lld\n",cols.size(),clusters.back().order.back().count);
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
#ifdef STOP_FILE
                if(orbits%512==0) {
                    if(FILE* f=fopen("pause13","r")){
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

### audit13.py

SHA-256 with LF line endings is `43b65761e99cea0c2d6b1660b57fc185a36d4387897bc32b2cd351eb887d84fe`.

```python
# Independent 13-label census for bound13.cpp. Python 3.9+ standard library.
#   python audit13.py                 # per-profile and per-shape table
#   python audit13.py --jobs          # one width/pivot pair per job
#   python audit13.py run.log         # compare one complete weak-mode run
#   python audit13.py a.log b.log     # combine several complete job ranges
#   python audit13.py --partial a.log # compare only the jobs in one range
#   python audit13.py --eleven-profiles *.log  # all 726 jobs in this note
#   python audit13.py --through-ternary shape-*.log  # all 594 jobs with 2 or 3 blocks
# Explicit logs must use bound13.cpp's header and complete per-job output.
# A partial check still expects full pivot counts in every job present.
# For a full log, compile with -DLABELS=13, run weak without CHECK_PILOT.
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

N = 13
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
    """Order the independently generated trees as in bound13.cpp::shapes."""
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


def audit_logs(paths, header, jobs, partial, through_ternary, extended):
    found = set()
    totals = [0, 0, 0, 0]
    reasons = Counter()
    counts = Counter()
    sizes = Counter()
    peak = 0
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
            counts[job % len(PROFILES)] += nodes
            sizes[job % len(PROFILES)] += pivots
            peak = max(peak, int(line.split()[9]))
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
    if through_ternary or extended:
        assert len(PROFILES) == 17 and len(jobs) == 66 * 17
        assert [j for j, p in enumerate(PROFILES) if len(p) <= 3] == list(range(9))
        assert PROFILES[13:15] == [(3, 3, 3, 3), (2, 2, 2, 2, 5)]
        wanted = list(range(9)) + ([13, 14] if extended else [])
        expected = {17 * s + j for s in range(66) for j in wanted}
        assert found == expected, (sorted(expected - found), sorted(found - expected))
        assert {jobs[17 * s + 3][0] for s in range(66)} == {2002}
        assert {jobs[17 * s + 8][0] for s in range(66)} == {3640}
        assert totals[0] == (11162420 if extended else 9798094) and totals[2:] == [0, 0], totals
        limits = [max(jobs[17 * s + j][0] for s in range(66)) for j in range(9)]
        assert limits == [1158, 1653, 1946, 2002, 2670, 3190, 3498, 3595, 3640]
        if extended:
            assert sum(sizes[j] for j in range(9)) == 9798094
            assert (sizes[13], sizes[14]) == (780207, 584119)
            assert max(jobs[j][0] for j in found) == 4110
        assert peak * 65 < 2**31
        print("Maximum root rows", peak)
        for j in wanted:
            print("Profile", j, "pivots", sizes[j], "nodes", counts[j])
        print(f"Complete, {len(expected)} jobs, no provisional hits.")
    elif not partial:
        assert len(found) == len(jobs), f"Missing {len(jobs) - len(found)} jobs"
    p, n, c, e = totals
    print(f"Matched {len(found)} of {len(jobs)} jobs with {p} pivot cases.")
    print(f"Logs report 0 verified hits, {n} screening nodes, {c} provisional hits, {e} confirmation nodes.")
    print("Rejections", sorted(reasons.items()))


def main():
    if not __debug__:
        raise RuntimeError("Run with Python assertions enabled.")
    parser = argparse.ArgumentParser(description="Check the thirteen-label census.")
    parser.add_argument("--jobs", action="store_true", help="print individual jobs")
    scope = parser.add_mutually_exclusive_group()
    scope.add_argument("--eleven-profiles", action="store_true", help="require the eleven profiles of the note")
    scope.add_argument("--through-ternary", action="store_true", help="require exactly the low nine profiles")
    scope.add_argument("--partial", action="store_true", help="allow missing jobs")
    parser.add_argument("logs", nargs="*", type=Path)
    args = parser.parse_args()
    if (args.partial or args.through_ternary or args.eleven_profiles) and not args.logs:
        parser.error("the requested check requires at least one log")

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
        audit_logs(args.logs, header, jobs, args.partial, args.through_ternary, args.eleven_profiles)


if __name__ == "__main__":
    main()
```
