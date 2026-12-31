# A tighter axial time-constant certificate for the Eden model

For independent rate-one exponential times on the undirected nearest-neighbor edges of $\mathbb Z^2$, let $\mu$ be the limiting time per unit distance along the first axis. The computed interval is
$$
\boxed{\frac{40169401041071}{100000000000000} \le \mu \le \frac{10^{17}}{244722630338783178}}.
$$
Rounding the endpoints outward gives **$0.401694010410710 \le \mu \le 0.408625879272238$**.

This extends our [PR 1523](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1523), desk candidate 22527, independently reviewed by winsid96 in 22807. Each endpoint has its own proof and embedded integer data. The new upper certificate uses 722 nonzero skew coefficients on the actual neighboring rows with a scalar read at relative height 5. The new transfer also uses 2,573 coefficients indexed by the incoming threshold. The row kernels and drift comparison are unchanged. The speed numerator increases by 13,200,000,000,000 at scale $10^{17}$ over PR 1523. The optimizer is used only for discovery.

For the lower endpoint we refit 31 price slopes and use all six local payments. The previous numerical current and skew adjustments are due to Jerry1-cell (desk 23398), and the six-payment method builds on [PR 1502](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1502) and [PR 1517](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1517). The lower proof includes a rounding-error analysis for every group comparison. A failed singleton aborts verification.

This refines our [desk candidate 23491](https://github.com/mahdip72/left-to-solve-biology/tree/d2f4bfe228158e18f96a16945e64eaeb9c23b22a/evidence/eden-fpp-time-constant-z2/mahdip72-2). The lower bound now redistributes part of the payment across neighboring gaps. Section U4a gives the new upper transfer.

### Reproduction

Run `python -I run.py` under Python 3.12 with the repository's pinned NumPy, on one core with assertions enabled. The script needs no downloads, other files, random seed or solver. Its last line contains the two exact rationals as strings. Both embedded tables are compressed JSON of integers. Reproduction checks the inequalities at those integers, independently of any accuracy of the search. The upper and lower sections use local notation, in particular different integer scales.

### How the upper coefficients were found

We kept the row kernels, marks, masks and cutpoints of [PR 1329](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1329). We used the physical transfer of [mahdip72-1](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1523) at relative height 5 and extended it with a dependence on the incoming threshold as described in U4a. The final speed numerator is $s=244722630338783178$, starting from $s_0=244709030338783178$.

Fixing the two central rows and the two exterior labels gives an affine inequality in the adjusted coefficients. We varied 12 speed coefficients and 49 auxiliary current coefficients, together with skew terms for each of the 11 masks. A unit change of a skew entry applied to signals $p,r$ gives the derivative $p_i r_j-p_j r_i$ times its weight in the contact. The physical variables use the products of the two scalar reads. A threshold coefficient on the exterior side uses the threshold of its label. On the opposite side the derivative sums over atoms with that threshold, weighted by their masses, with a minus sign. Both orientations contribute.

The basic skew coordinates used 120 bin pairs, 345 convolved pairs and 153 raw pairs per mask. In a final stage we also allowed general raw skew increments on the three channels at levels $-11,\ldots,8$. For this search basis take successive differences of the scalar coordinate, keeping its first value, then apply
$$
 \frac16\begin{pmatrix}0&3&1\\0&-3&1\\6&0&-2\end{pmatrix}
$$
to each resulting triple. If $T_*$ denotes this fixed change of coordinates, a skew matrix $W$ on them adds $T_*^\top W T_*/4$ to the raw skew in U3. This leaves the row kernels unchanged. Combining the raw entries gives 1491 stored pairs per mask. The physical tables have 722 nonzero independent skew entries and 2573 nonzero threshold entries.

Measure coefficient changes and contacts in units of $10^{-6}$. At a current center write the sampled contacts as $b_i$ and their derivatives as $a_i$. For an additional speed gain $t$ we parameterized the change by
$$
 \Delta=t e_1+(I-e_1q^\top)D y,\qquad
 q=(1,\ldots,8,1,\ldots,4,0,\ldots,0)^\top,
$$
where $D$ is a diagonal scaling. Since $q^\top e_1=1$, we have $q^\top\Delta=t$. We sought small $\|y\|_2$ with $f b_i+a_i\Delta\ge0$ for $0<f<1$, reserving a fraction of each positive slack. Writing the normalized constraints as $A_i y\ge c_i$ gives the dual of the least-norm problem
$$
 \min_{\lambda\ge0}\ \tfrac12\lambda^\top A A^\top\lambda-c^\top\lambda.
$$
Indeed minimizing the Lagrangian over $y$ gives $y=A^\top\lambda$. The numerical solver added violated constraints and removed multipliers reaching zero, with a small diagonal regularization of the active systems.

We alternated these fits with scans of difficult labels, optimization over one side at a time and grouped scans of the allowed rectangles. From a center with a speed gain of $92\cdot10^{-6}$, we sought another $44\cdot10^{-6}$ using $f=0.84$. We searched for violated constraints at $1.08$ times that additional gain. The final numerical fit used 24,135 sampled contacts. We rounded to integer ticks at scale $10^{17}$ and corrected the first speed coefficient to achieve the stated $s$. Only the resulting integers are used in the proof. The independent one-sided check in U6–U8 covers all 3,900,739,005,715 admissible pairs.

The proofs and code extend our earlier certificate with OpenAI Codex assistance. Credit and references for the mathematical methods appear in each section.

## Upper bound for the axial time constant

For independent mean-one exponential times on the undirected nearest-neighbor bonds of $\mathbb Z^2$, let $T(S,z)$ be the infimum over finite paths from $S$ to $z$. Each bond keeps its weight. We prove
$$
\mu(e_1)\le B/s,\qquad B=10^{17},\qquad
s=\sum_{k=1}^8 k\,\mathtt{shifts}_k+
\sum_{k=1}^4 k\,\mathtt{rim\_pp}_k.
$$
Here both arrays are indexed from one and $s$ is the positive integer checked by the verifier. Write $v=s/B$. It suffices to bound the limiting mean time per unit distance. Indeed the almost sure deterministic limit in the problem is at most the lower limit of the means by Fatou's lemma.

**Credit.** The retained rows and eleven masks come from [s-d-h](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1184). The comparison and numerical method build on work by mrcoven94, lettuceclashroyale-dev, [Anton Standrik with Codex](https://doi.org/10.83249/7p4k-9p26), 0thomas (desk 18391), [tanaeem-moosa](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1277) and [justinehler, PR 1329](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1329). We use the [pinned justinehler-2 data and verifier](https://github.com/justinehler/left-to-solve-biology/tree/75ea7c39549b0372af198cb8bdf449c31b3b4198/evidence/eden-fpp-time-constant-z2/justinehler-2) (original `run.py` SHA-256 `7c6fa5b3a4692ebd12126fa54a17f57d95f8826a61961d0ffd287a8e78ebc6a5`) and the current and connectivity arguments of Anton Standrik's [*A current adjustment for the axial Eden time constant*](https://github.com/astandrik/left-to-solve-biology/tree/ea7a125c0040b7586f3b02e620bf318d6b5acf57/evidence/eden-fpp-time-constant-z2/astandrik-16) (desk 22239, astandrik-16, original verifier SHA-256 `b868860c4dd5c61a56ca5b29d3d8f8a933f7a08d2f4125e58c3e300d8c15c582`). Below we give a stopped-chain proof of the axial comparison and justify the 828-code check for the supplied coefficients. The proof uses no optimality claim about how they were found.

### U1. From a finite record to a point on the axis

A record consists of consecutive nonempty rows spanning row zero. Row $r=(h_r,u)$ retains $h_r-j$ for $j\in J_r$, where $0\in J_r$ and $1\le j\le4$ belongs exactly when bit $j-1$ is clear in mask $u$ of the zero-based list
$$
(8,9,10,11,12,13,14,15,0,4,6).
$$
Start with the four sites $[-3,0]$ in row zero. From every retained site use all four directed nearest-neighbor arrows, including duplicates of an update and self-loops. Insert the destination and discard lags above four relative to the new leader. Discard lag four as well if needed to get a listed mask. A new row starts with one site. Write $S$ for the retained set, $w$ for the number of rows, $X=\max h_r$, $m=4|S|$ and $\mathcal L f=\sum_p(f_p-f)$ over arrows. Both $X$ and $w$ increase by at most one and never decrease. We have $m\le20w$ and $\mathcal Lw\le10$ by counting arrows at the two ends.

For fixed $z$ put $H(S)=\mathbb E T(S,z)$. If $z\notin S$, first infecting a neighbor of $S$ gives
$$
\sum_{p:S\to S^c}\big[H(S\cup\{\operatorname{dest}p\})-H(S)\big]=-1.
$$
Indeed in a finite box the minimum of the leaving weights has mean the reciprocal of their number, its index is uniform, and the remaining boundary weights after subtracting the minimum are fresh independent exponentials. Equivalently, reveal each bond when its first endpoint is infected and run its clock once. The resulting infection times are shortest-path distances by the minimum-distance algorithm. Take expanding boxes containing all immediate neighbors. Distances decrease to the full-lattice infima and are dominated by the time along a fixed path. Each update retains a subset of the enlarged set, so $\mathcal LH\ge-1$, also when $z\in S$ since then $H(S)=0$.

Suppose $F$ on these records satisfies
$$
\mathcal L F\ge v,\qquad F\le X+C_\eta+\eta w/2\quad(\eta>0).
$$
Choose an arrow uniformly at each step and charge $1/m$ before taking it. Stop when $X=n\ge1$, at step $\tau$. Let $A_t$ be the cumulative charge through $t$ steps. For $t=\min(\tau,l)$, summing conditional mean increments up to this bounded time gives
$$
v\mathbb E A_t\le \mathbb E F_t-F_*,\qquad
\mathbb E w_t\le1+10\mathbb E A_t,\qquad
\mathbb E A_t\le\frac{n+C_\eta+\eta/2-F_*}{v-5\eta}
$$
for $0<5\eta<v$, with $F_*$ the initial value. All finite-step states form a finite set. By monotone convergence the charge bound persists as $l\to\infty$. On $\tau=\infty$ the charges dominate $\sum_{i\ge0}1/(20(i+1))$ because $w_i\le i+1$. Thus $\tau<\infty$ almost surely and $\mathbb E w_\tau<\infty$.

Likewise $H(S_*)\le\mathbb E[A_t+H(S_t)]$. A path from a rightmost site bounds $H(S_t)$ by $\|z\|_1+n+w_\tau$, so we may pass to $\tau$. Choose a rightmost site $(n,J)$ deterministically from the stopped record. Starting from a single site costs at most three extra in expectation to reach the initial segment, by the path along it. Using the same inequality at any translation and averaging its two vertical reflections gives, for $h(u,z)=\mathbb E T(\{u\},z)$,
$$
h(u,z)\le 3+\mathbb E A_\tau+\mathbb E h(u+(n,D_1),z),
$$
where $D_1$ is $J$ times an independent uniform sign. This is an inequality of deterministic means, so it can be iterated with independent copies $D_i$. The final vertical route yields
$$
h(0,(kn,0))\le k(3+\mathbb E A_\tau)+\mathbb E\Big|\sum_{i=1}^kD_i\Big|.
$$
The last term is $o(k)$ since $|D_i|\le w_\tau$ in each copy and the law is symmetric. Truncating at absolute value $R$ bounds the ratio by $R/\sqrt k+\mathbb E[|D_1|\mathbf1_{|D_1|>R}]$. Send $k$, then $n$, to infinity and finally $\eta$ to zero. This proves $\mu(e_1)\le1/v$.

### U2. A potential with controlled growth

Write $A=10^{12}$ and $D=10^{16}$. At level $x$ index channels by $3x+c$, $c=0,1,2$. Let $e=(1,0,0)$ also denote the constant blank, $\Pi$ scalar projection, and $s_x(t)=e\mathbf1_{t\ge x}$. An atom $a(x,i)$ equals $s_x$ with auxiliary values $\ell_i-\beta_1,m_i-\beta_2$ at $x$, where $\ell=(1,-1,0)$, $m=(1,1,-2)$ and $\beta_j=\mathtt{bias}[j]/A$. For scalar jump $d$ and auxiliary values $y,z$, the masses
$$
p_i=d/3+\ell_i(y+\beta_1d)/2+m_i(z+\beta_2d)/6
$$
recover the jump and both values by direct substitution. An ordinary message is a finite probability mixture of atoms.

The convolution $P$ uses the matrices $\mathtt{steps}[b+7]/D$ on input at level $t-b$, $|b|\le7$. It is symmetric, with only scalar-to-scalar taps at $|b|=7$. The scalar taps are a centered probability law, so $\Pi Pe=e$. Row $r$ acts by $G_r=K_rP$. In coordinates relative to $h_r$, $K_r$ uses the symmetric block $\mathtt{sites}[u]/B$ on scalar levels $-3,\dots,6$ and auxiliary levels $2,3$. Elsewhere it vanishes through level six and acts as $\Pi$ above six.

For all masks and marks the verifier checks the masses of $G_ra(h_r+p,i)$ for $-10\le p\le14$, plus $p=15$ with mask index zero. All are nonnegative and sum to one on relative levels $-3,\dots,22$. For $p\le-10$ the input after convolution agrees with $Pe$ on the block and above, including equality by the extreme tap condition. For $p\ge14$ the block reads zero and the output is just $\Pi Pa(h_r+p,i)$, a translate of the law for 15. Hence each $G_r$ maps the blank and ordinary messages to ordinary messages.

With rows in order put $f=G_1\cdots G_w e$ and $F=\langle Pe,s_0-f\rangle$. This difference has finite support. An atom costs its threshold plus a bounded mark-dependent constant. For $H=X+14$ the first row applied to the blank has no jump above $H$. At each subsequent application, output jumps strictly above $H$ equal the previous scalar jumps convolved with the scalar taps, since both consecutive levels read above every auxiliary output. For a shift $\xi$ with this centered law,
$$
\mathbb E(x+\xi-H)_+^2\le\mathbb E((x-H)_++\xi)^2\le (x-H)_+^2+49.
$$
The final scalar jump law thus has second moment of its excess at most $49w$. By Cauchy–Schwarz, $F\le X+14+C_0+7\sqrt w$, giving U1 with $C_\eta=14+C_0+49/(2\eta)$.

### U3. Changes in price and current

On each side of a row or pair, build the exterior message from the blank, applying the nearest exterior row last. Insertion at $x$ in row $r$ changes $K_r$ to $K_{r'}$. Put $\Delta_r(x)=K_r-K_{r'}$. With exterior messages $a,b$, the change in $F$ is $\langle Pa,\Delta_r(x)Pb\rangle$ by transposing the common prefix against a finitely supported difference. Define
$$
H_r=\sum_{j\in J_r}\big(\Delta_r(h_r-j-1)+\Delta_r(h_r-j+1)\big),\qquad
D_{rt}=\sum_{j\in J_t}\Delta_r(h_t-j).
$$

Let $U_k f(x)=f(x+k)-f(x-k)$ and $S_k=\Pi U_k$. Divide the two speed arrays by $B$ to get $c_k,w_k$ respectively. For each raw specification $(b,i,j)$ let its operator read channel $j$ at $x+b$ into channel $i$ at $x$. Sum these with weights $\mathtt{rim\_raw}/B$ and subtract the transpose to obtain $V$, supported on auxiliary channels with shifts at most 12. Define
$$
J(a,b)=\sum_k c_k\langle Pa,U_k b\rangle+\sum_k w_k\langle Pa,S_k Pb\rangle+\langle a,Vb\rangle.
$$
Shift differences and auxiliary parts are finitely supported. Since $P$ commutes with shifts and $V$ is skew,
$$
\begin{aligned}
\nabla_r J(a,b)&=J(a,G_r b)-J(G_r a,b)\\
&=\langle Pa,(N_r+B_r)Pb\rangle+
\langle a,VG_r b\rangle+\langle b,VG_r a\rangle,\\
N_r&=\sum_k c_k(U_kK_r-K_rU_k),\\
B_r&=\sum_k w_k(S_k P K_r-K_r P S_k).
\end{aligned}
$$
In particular both auxiliary terms have positive signs **before** subtraction in the contact. The matrices $N_r,B_r$ are symmetric by transposition on finite inputs. Their output supports are within $[-11,14]$ and $[-14,17]$ respectively, by the ranges of the factors and cancellation outside the block where $K_r$ is zero or $\Pi$. Symmetry gives the same input supports.

Form skew matrices $Y_r,Z_r$ from the flux and raw flux entries divided by $B$ at the listed pairs, with the opposite negatives at transposed positions. The respective level windows lie in $[-4,8]$ and $[-11,15]$. Let $p_r(a)$ list scalar jump masses in the bins defined by the cutpoints, with the first bin extending to $-\infty$ and the last ending at the inclusive upper cutoff. Equivalently take successive scalar endpoint differences starting from zero, so the blank puts unit mass in the first bin. Put $L_u=\mathtt{skew}[u]/B$. Define
$$
\begin{aligned}
E_r(a,b)&=2\langle Pa,H_rPb\rangle+4\langle Pa,Y_rPb\rangle+4\langle a,Z_rb\rangle
+p_r(a)^\top L_u p_r(b)-\nabla_r J(a,b),\\
L_{rt}(a,b)&=E_r(a,G_t b)+4\langle Pa,D_{rt}P G_t b\rangle,\\
C_{rt}(a,b)&=L_{rt}(a,b)+L_{tr}(b,a).
\end{aligned}
$$
The terms involving $V$ between $G_r a$ and $G_t b$ cancel by skew symmetry. The verifier therefore uses just $-\langle a,VG_rG_t b\rangle$ and its reverse.

### U4. The two ends and the drift identity

At an exposed row $t$ with inside message $b$, use a virtual singleton $r$ at $h_t-40$ and $C_{rt}(e,b)$. The signal $PG_t b$ vanishes below $h_t-10$. Thus the low horizontal, skew and current terms vanish by separation, $K_r P G_t b=\Pi P G_t b$, and $G_r e$ agrees with the blank on all high reads. Arrows from $r$ cannot change $t$. Each arrival from $t$ makes a singleton $n_j$ at $h_t-j$, so
$$
C_{rt}(e,b)=E_t(b,e)+4\sum_{j\in J_t}\langle Pe,(\Pi-K_{n_j})P G_t b\rangle .
$$
These are exactly the end births. At the front of the product $\langle Pe,f-\Pi P f\rangle=0$ for an ordinary $f$. For $s_0$ this is centering of the scalar taps, and on $f-s_0$ it follows by transposition and $\Pi Pe=e$. At the back, inserting the virtual row first leaves the product unchanged since $G_tG_r e=G_t e$. Transposing the difference upon replacing that row by $n_j$ gives the same expression. This includes a one-row record.

Sum the internal contacts and both ends. Each row's horizontal terms occur twice with weight two, and each vertical arrival once with weight four. The two orientations of a row cancel all three skew forms, and subtract twice its symmetric $\nabla_r J$. The consecutive differences telescope to $J(e,f)-J(f,e)=2v$. Indeed $J(f,e)=0$, each scalar step difference sums to $2k$, and differences of auxiliary components sum to zero. Consequently
$$
\sum_{\text{cuts}} C=4(\mathcal L F-v).
$$
We will redistribute part of each contact once more before checking its sign.

### U4a. A skew term that can read both neighboring rows

The three skew forms above see the incoming signals. We give a fourth one access to the **actual masks and leader positions** of the two neighbors. These data need not be recoverable from a signal. The following choice keeps the exterior reduction finite.

At a row $r=(h,u)$, for an integer $0\le k\le12$, label each of its neighbors $s$ by
$$
 \ell_k(s;r)=
 \begin{cases}
  1+11(z-k+6)+w,& z=h_s-h\in[k-6,k+3],\ s=(h_s,w),\\
  0,&\text{otherwise, including absence}.
 \end{cases}
$$
Let $D_{k,u}$ be the skew matrix of these labels. A record $[k,u,i,j,m]$ in `bond` sets its $(i,j)$ entry to $m/B$ and the reverse to $-m/B$. All unspecified entries vanish. We use $D_{k,u}$ only in this subsection and the implementation of the new terms.

Consider the cut from $r$ toward $t$ with the other neighbor $s$ on the outside, its inward message $a$ and the inward message $b$ on the far side of $t$. Add to $L_{rt}$ the quantity
$$
 \sum_k D_{k,u}[\ell_k(s;r),\ell_k(t;r)]\,
     a_0(h+k)\,(G_t b)_0(h+k).
$$
Add the corresponding reverse term to $L_{tr}$. At an absent neighbor use the blank with scalar value one. Each physical row now contributes two extra terms per $k$ in the sum over cuts. Their scalar factors are the same in reverse order and their matrix entries are opposite. Thus **the same drift identity holds with the modified contacts**. The next sections check nonnegativity for these modified contacts.

For a gap of at least 19, the lower row's extra term vanishes because its high-side signal begins no lower than $h_t-3$. For the higher row the lower neighbor has label zero, and its incoming scalar value is $(Pa)_0(h_t+k)$, independent of the low row, since the read is above the low block. At a virtual end this scalar is one. These observations give exactly the same gap reduction and boundary convention as for the original contact. At smaller gaps the additional reads are contained in the windows of U5.

In the notation of U5a, changing or raising the immediate exterior row at threshold $p\ge14$ also preserves the new term. The incoming output begins no lower than $x-7\ge h_s+7$. This holds at both the old and replacement leaders. If the scalar at $h+k$ is nonzero, both labels must therefore be zero. If it is zero the label is immaterial. At $p\le-10$ we keep the mask. At $z<-43$ both original and representative give label zero and scalar one. At $z>34+\delta$ the incoming law is beyond all reads and the contact vanishes. The distinguished pure scalar marks require no new labels.

#### Signed and nonnegative parts

Fix the central triple and a term for $r$. The label of $t$ is fixed. Subtract the minimum $m_*$ of that column of the signed integer table $BD_{k,u}$ from each entry. The minimum is nonpositive by the zero diagonal. Put the signed part into the original sheet using
$$
 10^{77}m_*\,\mathbf1_{\{x\le h+k\}}\,[BAD (G_t b)_0(h+k)] .
$$
Here $x$ is the threshold of the input atom on the $r$ side, and $b$ is the atom on the other side. The quantity in square brackets is a nonnegative entry of `G0`. The scale is correct because $10^{77}B(BAD)=10^{139}$. The remaining addition is the product of two nonnegative factors. On one side take $10^{77}(m-m_*)$ times the cumulative mass of the exterior law through $h+k$, using the actual label to select $m$. On the other, project the bracketed vector with the opposite law. The full-law scale on each side is $M$. These reads are unchanged by blank padding and omission beyond the high cutoff.

The first projection adds any nonnegative terms whose label has already been selected. For the remaining terms, use the minimum of the projected nonnegative vector over the current group of labels. Multiply by the other factor only when checking that opposite law. These separate minima give a lower bound even when attained at different labels. U7 details the rounding allowances.

#### Threshold-dependent transfer

We extend the physical skew term of U4a. The decomposition below replaces the preceding column split in the verifier.

For a neighbor $s=(h_s,w)$ of $r=(h,u)$ fix $k$ and put $i=\ell_k(s;r)$. Decompose the message entering $s$ into atoms at $h_s+p$ of marks $c$, with masses $\alpha_{p,c}$. Write $y_s(p,c)$ for the scalar read at $h+k$ of the output of $G_s$ on that atom. The additional integer table $\theta_{k,u,i,p}$, abbreviated to $\theta_i(p)$ here, is zero unless $i\ne0$ and $-8\le p\le13$. A record $[k,u,i,p,a]$ in `selector` sets $\theta_i(p)=a$. Define
$$
 Y_s=\sum_{p,c}\alpha_{p,c} y_s(p,c),\qquad
 Q_s=\sum_{p,c}\alpha_{p,c}\theta_i(p)y_s(p,c).
$$
At a blank input take $p=-10$, mark zero. For an absent neighbor put $Y_s=1$, $Q_s=0$. On the other neighboring row $t$ use the same definitions. Add
$$
 (Q_sY_t-Y_sQ_t)/B
$$
to the oriented contact from $r$ toward $t$, at each selected height. Exchanging the two neighbors negates this term. All additions therefore cancel in the sum over cuts, including cuts at exposed rows. The dependence on the two atom laws entering the immediate exterior rows is bilinear, with no assumption that the threshold of an input atom is recoverable from its output.

At a gap of at least 19 the low row's high-side read is zero. Because all atom masses and scalar reads are nonnegative, $Y=0$ implies $Q=0$ as well. The high row sees label zero on its low side, so that side has $Q=0$ and the same gap-independent $Y$ as above. At exterior thresholds $p\ge14$ a positive read $y_s(p,c)$ forces label zero before and after the row replacement. The selector is also zero for $p\le-10$. It does not separate the marks of a special scalar mixture. On the opposite input, thresholds below the raw window have zero selector and the same scalar read as $G_t e$, which can differ from one. Thresholds above the window have zero read. The same applies to the clipped slide tails. These facts preserve U5 and U5a.

For a fixed opposite label $j$ write $d_i=B D_{k,u}[i,j]$ and
$$
 m=\min_i\left(d_i+\min_p \theta_i(p)\right),
$$
including zero bins. At opposite input atom $b$, take $q_b=\lfloor b/3\rfloor-21$, clipped to $[-10,15]$, and write $X_b=BAD\,(G_t b)_0(h+k)$. On raw rows through $h+k$ add $10^{77}(m-\theta_j(q_b))X_b$. This is nonpositive by $d_j=0$. The exterior law on the $s$ side selects one relative threshold $p$, including when it is a special scalar mixture. Multiply the cumulative mass of this law through $h+k$ by the nonnegative factor $10^{77}(d_i+\theta_i(p)-m)$. Pair it with the projection of $X_b$ just as in the original transfer. Adding the two parts recovers the full coefficient $d_i+\theta_i(p)-\theta_j(q_b)$.

The bounds $|d_i|,|\theta_i(p)|\le B/16$ give $|m|\le B/8$, $|m-\theta_j(q_b)|\le3B/16$ and $0\le d_i+\theta_i(p)-m\le B/4$. Both differences are computed as integers before conversion. There is still at most one signed contribution and one nonnegative product per orientation and height, within the same U7 limits.

### U5. Locality and the gap reduction

Order the leaders $h_r\le h_t$. At gap at least 19 set $Q=K_t P K_r=K_t P\Pi$, since its lowest possible read of $K_r$ is $h_t-10$. Also $G_rG_t b=\Pi PG_t b$. The low horizontal and skew terms vanish since $PG_t b$ is zero through $h_r+8$ and $G_t b$ through $h_r+15$. High horizontal and skew terms see $G_r a=\Pi Pa$ from $h_t-11$ up and $PG_r a=P\Pi Pa$ from $h_t-4$ up. No arrival from below changes $t$, and each arrival from above makes a singleton independent of $r$, with old term using $K_rPG_t b=\Pi PG_t b$. In the paired current terms, for $B_{rk}=S_kPK_r-K_rPS_k$, expansion gives
$$
\begin{aligned}
K_tP[U_k,K_r]+[U_k,K_t]PK_r&=[U_k,Q],\\
K_tP B_{rk}+B_{tk}PK_r&=S_kP Q-QP S_k.
\end{aligned}
$$
Here $[U,K]=UK-KU$. The surviving auxiliary term is $-\langle b,V G_t\Pi Pa\rangle$ since $V\Pi=0$. The contact is therefore independent of the low row at fixed absolute exterior messages. For gap above 20 raise that row to gap 20 with mask index zero, including at virtual ends.

Translate the leaders to $0,d$ and sort masks at equal leaders. There are $66+20\cdot121=2486$ triples. For either side write $h$ for its central leader, $H=d$, $\delta=H-h$. Its exterior message $a$ is read directly on $[h-14,H+17]$ and through $Pa$ on $[h-14,H+24]$. Indeed a site change extends at most to the new leader plus six. The current matrices have the U3 windows, and $VK_r$ has output levels $[-10,15]$ relative to $h$. Reading $PG_r a$ through $H+17$ uses $G_r a$ through $H+24$, with $K_r$ zero below its block. Hence raw levels $[h-21,H+31]$ suffice. At thresholds $\le h-21$ all marks agree with the blank on the required reads, using the extreme tap condition at equality. Thresholds above $H+31$ give zero.

### U5a. Four-row connectivity and the 828 labels

For connectivity only, add the ray $x\le h_r-4$ to each row. Every retained site has a path to a ray in this completed set. The initial segment does, and each update keeps every old completed site, since discarded sites lie on the new ray. The new site is adjacent to an old one. Raising a row and making it dense through its new leader (mask index zero) preserves all old paths and connects all its new sites to its ray. Adding a dense row at an absent end does so too. This justifies testing the reduced gap in U5.

Take the two central rows and their immediate exterior rows, when present. Form a graph of retained sites at lags zero through three with nearest-neighbor edges. Give a component an exit if it contains lag three, touches another row's ray within these four rows, or can meet the next row outward under the following upper bound on its leader. Every component must have an exit, by following its path to a ray.

Let $s$ be the exterior row on one side, $q$ the next one out. Expand the input to $G_s$ from $G_q$ at level $x=h_s+p$. Necessarily $h_q\le x+3$. For $x\ge h_q+2$ we can use $h_q\le x-2$. Below $h_q+2$ the jump is purely scalar, so we can keep it intact under a special scalar label. An outward exit at lag $k$ is allowed if $-k\le p+3$ for a special label and $-k\le p-2$ for an ordinary mark. The special label is needed only when $s$ has an occupied lag $k\le2$ with $k+1$ missing and
$$
p-2<-k\le p+3 .
$$
Indeed a component losing its last exit under the stronger test must contain such a site at its largest exterior lag. Lag three would itself be an exit. There are 47 such mask-threshold pairs, all with $-5\le p\le1$. For these pairs keep any jump below $h_q+2$ intact through the test. Elsewhere the scalar jump can first be split into ordinary marks by U2. Evaluation of a special label uses the U2 masses for $(1,0,0)$, with exact divisibility checked.

For $q$ absent or $p\le-10$ take $p=-10$ and mark zero. The law is identical and no relevant outward edge is lost. At $p=14$ one can make $s$ dense, and for $p\ge15$ replace it by a dense row at $x-15$ using threshold 15. These changes preserve the law by U2 and only raise or fill the row. The 828 initial laws consist of $25\cdot11\cdot3+3$ labels. The $22$ redundant marks at $-10$ and $30$ redundant masks with marks at 14 free 52 slots, of which 47 are reused for special labels.

Put $z=h_s-h$. For $z>34+\delta$ the lowest output threshold exceeds $H+31$, so the contribution is zero. For $z<-43$ the highest threshold is at most $h_s+22<h-21$ and the output acts as the blank. Here, or for $s$ absent, use the dense row at $h-43$ with threshold $-10$ and mark zero. This covers the virtual ends as well.

The component test can be done separately on each half of the graph. Discard components with exits. A component left without a central site forbids that side. Otherwise record its central lags as one group. Join groups across the central link at equal columns, marking exits to rays or discarded groups. A negative lag on the opposite row is above its leader and gives no link. Every joined component must reach an exit. This is precisely the test of `side_signature` and `linked`. Clipping $p$ for special labels or $p-5$ for ordinary labels to $[-6,-3]$ before adding three leaves the exit test unchanged for lags zero through two. Grouping left signatures with identical allowed right signatures partitions the allowed pairs into disjoint rectangles. Only necessity of the test is used.

### U6. What the verifier checks

For each triple evaluate the bilinear contact on ordinary atoms at relative levels $-21,\ldots,31+\delta$ in level-major order, giving a sheet of size $(159+3d)\times159$. The common integer scale is $A^2B^3D^4=10^{139}$. The signal scales of $a,Pa,G_t b,PG_t b$ are $A,AD,BAD,BAD^2$. The matrix scales in the ordered products $(Pa,PG_t b),(a,PG_t b),(a,G_t b)$ are respectively $B^2D,B^2D^2,B^2D^3$. The bin term multiplies a selected skew row scaled by $AB^2D^3$ by endpoint differences scaled by $BAD$. The first matrix includes all arrows with multiplicity and the negatives of both symmetric current matrices. The second uses $-VK_r$ and the third $4Z_r$. Add the transpose of the reverse orientation. The working levels $[-14,26]$ contain these operators since the largest new leader is 20 above its row. The larger assembly range $[-35,39]$ covers all intermediate stencil reads.

The site table is extended through level 53 for the integer convolution. For output level $t$, lag $b$ and input channel $r$, the input column is $102+3(t-b)+r$. The largest input level is $46+7=53$. Scalar input vanishes below level $-3$, auxiliary input outside levels $2,3$. We cache the rate-scaled arrow differences on squares containing their nonzero rows and columns, still counting every occurrence. We also cache the products of the raw atom table with $R_u,F_u$ and the corresponding products of absolute values. Rows are selected only after multiplication. Omitting zero columns of $F_u$ removes zero summands in both contractions. No dot length increases in the sheet assembly.

Each exterior law is a nonnegative integer vector of 78 masses, sum $M=6BA^2D$, on levels $-3,\dots,22$. At slide $j=z+43$ with $0\le j<78+\delta$, send mass number $i$ (zero-based) to coordinate $\max(0,3j+i-75)$, omitting coordinates $\ge159+3\delta$. This is the blank and zero padding of U5. The result is $R_\delta$. For every allowed pair the required sign is
$$
R_d^\top C^d R_0\ge0
$$
where $C^d$ includes the U4a terms for the fixed exterior labels. Equivalently, take the sheet with the two signed threshold terms and add the nonnegative remainders of U4a after projection. The verifier checks 2,601 rectangles comprising 3,900,739,005,715 allowed pairs. Since the product is $A^2B^3D^4 M^2$ times the true contact and all mixture weights are nonnegative, these checks imply U4 and hence U1.

### U7. One-sided arithmetic and coverage

Use IEEE binary64 rounded to nearest with ordinary full-precision dot products. Reordering sums and using fused multiply-adds are allowed. All input laws, coefficients and operator blocks are assembled with exact integers before conversion. Let $u=2^{-53}$ and $\gamma_j=ju/(1-ju)$. A product of at most $j$ rounding factors lies within $\gamma_j$ of one by the geometric series bound.

For a sheet entry $Z$ expand the contraction into monomials, keeping the arrow additions separate. The second contraction uses absolute values throughout, including the sum of the absolute arrow contributions. Write $T$ for that exact absolute sum of monomials. Include the at most eight U4a signed threshold terms with their absolute values. Each path uses at most three conversions, at most 15 arrow additions, two dots of length at most 123 or a bin dot of length at most 27, and the remaining additions. Even charging twice each dot length costs fewer than 600 factors. Thus
$$
|\widehat Z-Z|\le\gamma_{600}T,\qquad
|\widehat T-T|\le\gamma_{600}T.
$$
With $e_0=2^{-42}$ the rounded subtraction $\operatorname{fl}(\widehat Z-e_0\widehat T)$ exceeds $Z$ by at most
$$
[\gamma_{600}+u(1+\gamma_{600})-e_0(1-u)(1-\gamma_{600})]T\le0.
$$

For each exterior law, 24 triples factor as a nonnegative integer times the same three weights of sum $6A$. The verifier checks these identities in integers and keeps the other six entries individually. This gives 30 terms per projection. Put $a=2^{-44}$ and $d(x)=\operatorname{fl}(x-a|x|)$. Before each projection apply $d$ to every input sheet entry. This monotone map commutes with minima. In the first projection append up to four nonnegative physical factors to the compressed weights and append the corresponding debited vectors to the window. Each such contribution is a factor times $d$ of a vector entry. In the second projection, and in the preliminary screens, apply $d$ to each separate nonnegative product before adding it. Multiplication of a nonnegative $x$ by the exactly representable $1-a$ gives the same rounded result as $d(x)$ on the stated grids.

For nonnegative weights $w_i$, signed inputs $x_i$ and nonnegative corrections $q_h$, the rounded projection exceeds $\sum_i w_i x_i+\sum_h q_h$ by at most
$$
 [\gamma_{160}(1+a)-a]\left(\sum_i w_i|x_i|+\sum_h q_h\right)\le0.
$$
Indeed each signed monomial has the stated debit and at most 160 rounding factors. Each nonnegative monomial has the factor $1-a$ and the same bound on the number of rounding factors. The main dot has length at most 34, so even charging twice its length allows room for conversions, three-term combinations, debit, factor products and additions. A path involving an auxiliary projection uses a dot of length 30, fewer than 80 factors up to that projection and fewer than 160 in all. The cumulative mass and coefficient difference are computed in integers. Taking a minimum of computed nonnegative factors gives the requisite upper estimate relative to every member of the group, even when different members supply the minima. The argument allows either sign of a sheet entry.

For range control, converted operands have magnitude below $L=2\cdot10^{95}$ by the input check. Even bounding all raw terms by $1000\cdot123^2 L^3$ leaves room for rounding below $10^{294}$. After the sheet check entries are below $2\cdot10^{149}$ in magnitude. Each projection increases the bound by at most $2M$ including rounding, with the intermediate three-term weights summing to $6A$. The split heuristic uses only the first projection, an extra factor at most $2M$ and a midpoint. In addition, the scaled signed threshold coefficients $10^{77}(m-\theta_j(q_b))$ before multiplication by $X_b$ are bounded by $2.5\cdot10^{93}$, the differences by $5\cdot10^{93}$ and the scalar values before projection by $10^{45}$. The factors in a correction before the final multiplication have magnitude below $4\cdot10^{151}$ and $7\cdot10^{102}$, respectively. All projections and split scores are below $10^{267}$. Rounded integer inputs and their sums and products lie on the integer grid. Subsequent binary scalings refine the grid at most to $2^{-42},2^{-86},2^{-130}$, and a split midpoint can cost one more bit. Every nonzero value on these grids is normal.

Finally a sheet with no negative lower entry is done. For each orientation, the coordinatewise minimum of the columns containing negatives bounds each such column below. A law with nonnegative lower projection of this minimum is safe against every opposite law, including the omitted nonnegative columns. One can project either unresolved list first. The implementation sometimes omits a preliminary screen, which only adds work. Discard nonnegative vectors. For the rest, project each group's coordinatewise minimum against every allowed opposite law, skipping only windows without negative entries and replacing forbidden answers by zero. Nonnegative minima discharge the whole group. For an individual rectangle, otherwise split into disjoint nonempty subgroups or abort on a failed singleton. The verifier checks total coverage. The split criterion itself is never used to infer a sign.

An optional finer screen partitions the columns containing negatives into nonempty blocks. With the selected side as the first index, for each block $J$ project the coordinatewise lower envelope and include all already selected physical factors $F_h$ using the column minima of their nonnegative vectors $X_h$. The exact comparison is
$$
  \sum_i w_i \min_{j\in J}Z_{ij}
  +\sum_h F_h\min_{j\in J}X_{hj}
  \ \le\ \sum_i w_i Z_{i\ell}+\sum_h F_h X_{h\ell}
  \qquad(\ell\in J).
$$
Each minimum is exact selection. The same first-projection debit and arithmetic bounds apply. A nonnegative lower result for every block discharges this law, since the other columns and omitted physical terms are nonnegative.

At the second projection a nonnegative uncorrected bound already suffices. Corrections can therefore be restricted to negative entries with allowed labels. In the flattened result, index $((b m+j)828+c)$ identifies group $j$ and address $828\,\mathrm{sel}[b]+c$. Taking the minimum with zero for each group preserves every negative minimum. Any tied minimizer is a valid witness. Group splitting may permute labels, projected rows and auxiliary rows together within a group. If there are $k$ high entries, swap the low entries among the first $k$ with the high entries in the rest. These sets have equal size and are disjoint. Split after the first $k$ entries, or at the midpoint when all decisions agree. This always partitions a nonsingleton group into two nonempty parts.

### U8. Checking several gaps together

For a batch with maximum gap $D_0$, let $b=D_0-d$ at gap $d$. Shift each left slide $j$ to $j+b$ and prepend $3b$ copies of the first sheet row. This preserves the projected contact. For mass $i$ the old index is $\max(0,t)$ for $t=3j+i-75$. The new index $\max(0,t+3b)$ reads exactly that row after padding. Omission above the upper limit is equivalent since both index and limit increase by $3b$. Right slides are unchanged.

Take the coordinatewise minimum over the aligned sheets, and the unions of left and right gates separately. This gives a lower bound on a superset of the required pairs by nonnegativity of the exterior weights. A minimum of finite machine numbers is an exact selection.

For the nonnegative remainders retain the shortest list length on each side, pairing terms by position. Dropping extra terms only decreases the answer. Take separate minima of the two nonnegative factors over that position, shifting the left label table by $b$ and padding a vector on the left by $3b$ copies of its first entry. Anchors before a table's shift impose no constraint from that table. The bound holds term by term for each original sheet even if the two minima arise from different sheets. The relative upper error of a nonnegative factor remains valid for its minimum, with no extra arithmetic.

The coarse test may defer an unsuccessful group of projected labels. The recursive splits are disjoint, and the code checks that the counts of certified and deferred labels add to the number still under test. Each original rectangle is then intersected with the deferred labels on the corresponding side, reversing the slide shift when required. These residuals are checked individually without further deferral. Thus no original pair is lost by grouping.

## Lower bound for the axial time constant

This computer-assisted proof uses the tables and inequalities checked by `lower_verified`. The search for coefficients plays no role in validity.

### Sources and scope

Our starting point is [mahdip72-1, PR 1523](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1523), including the four-mask kernels, contact arithmetic and crossing argument. The six-payment comparison builds on [winsid96-1, PR 1517](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1517) and [C3lly91-1, PR 1502](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1502). We use the current multiplier and the 59 numerical skew adjustments from Jerry1-cell, desk candidate 23398, whose `run.py` has SHA-256 `031e671f9bebaee34cd7a67f5067673640db7af64f9cc58a5d4df917e8ba10dd`.

The new price has 31 independently chosen central slopes and a geometric tail. With kernels, current, skew and a trial signed correction fixed, each local payment is linear in the slopes and tail mass. We used a linear program to raise a common divisor of the drift charge on samples of difficult contacts. We constrained the gains and the fraction of the old payments retained. Before integer rounding, the 31-slope family can absorb an extra convolution with $p$ in a shorter trial price. Indeed the trial's geometric tail begins at 22 and the support of $p$ ends at 9, so all terms contributing from index 31 onward have the same geometric ratio. We rounded the fitted slope parameters to integers at scale $10^{12}$. We alternated price fits with linear programs redistributing a fraction of each payment between adjacent contacts at fixed slopes. They favored small transfers while increasing the divisor on the sampled inequalities. We rounded the fractions to parts per billion. Those sampling and retention constraints served only for fitting. We then chose a divisor that passes all contact checks, enlarged the lag budget for the signed correction and reserved a fraction of each payment for rounding. The checker subtracts all six payments in three stages, preserving the dependence on the exterior messages until the required average. The remaining high free square is checked with integers.

For PR 1523 the immediate source for the tables, current, skew, price grid and grouped verifier is [mcmorrod-web-4, PR 1457](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1457). The [pinned input](https://github.com/mcmorrod-web/left-to-solve-biology/tree/4b99b559e5f12430831e98c38f3ced15fa4124d5/evidence/eden-fpp-time-constant-z2/mcmorrod-web-4) has original verifier SHA-256 `93868221ba17aed28f9791de80b14546ba5ec4032ce26788967e3154b801f551`. We retain the fixed ends of [Alex-Bouchet-1, PR 1361](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1361), building on [justinehler-3](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1339), [mcmorrod-web-3](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1333), [justinehler-1](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1312) and [mcmorrod-web-2](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1298). The four masks are from [tanaeem-moosa-2, §1](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1285). The skipped-row payments, recursion, reductions and crossings follow [tanaeem-moosa-1, §§1–7](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1277), including the work credited there to 0thomas-5, Tysxnj, cornels-lab, [mellon6767](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1252) and [Anton Standrik with Codex](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1220). Our earlier free-input split adapts PR 1277 §5 to the one-scale four-mask certificate.

### 1. Physical comparison

In $[-10N,3T]\times[-T,T]$, $N=2T$, occupy the left edge and all sites up to column zero in rows $|y|\le w$. Write $D(T,w,\ell)$ for the expected time to column $\ell$, $0<\ell\le T$. Initially each physical row has leader $h$ at its last source site and mask zero. A row owns the sites through $h$ except for offsets $\varnothing,\{-1\},\{-1,-2\},\{-2\}$ respectively for masks $0,1,2,3$. Pad the word by a fixed dense row of leader $-10N-100$ at either end. The physical reached set $A$ includes ownership and also every hole whose two adjacent leaders reach at least its column. Neither physical end has automatic filling.

For an edge from $A$ to a missing site of column $x$ update just its receiving row.

* At $h+1$ move to $x$ with mask 3 from masks 1 or 2, otherwise mask 0.
* At $h+2$ move to $x$ with mask 1. At $x\ge h+3$ use mask 2.
* For hole repairs keep $h$. From mask 2 use mask 3 when repairing $h-1$, mask 1 when repairing $h-2$. All other repairs give mask 0.

Ownership persists, leaders never decrease, and the new reached set contains the old one and the hit. A donor above the receiving leader must own that site because the lower receiver cannot support its automatic filling.

Two witness properties hold for each column $x$.

1. Every nonempty subset of rows with leader $x$ and mask 1 or 2 has an adjacent row outside the subset owning $x$.
2. Every nonempty subset of rows with a hole at $x$ has an adjacent row outside the subset with leader strictly above $x$.

Initially both are vacuous. Witnesses persist unless a newly eligible row enters the subset. Such entry requires a vertical jump. Its donor witnesses the property if outside the subset. Otherwise use the old witness for the nonempty remainder, since the jumping row was too low to witness it.

An unreached hole has exactly one neighboring leader below it by property 2. The high neighbor supplies a vertical edge even if it too has a hole there, since property 2 on the pair then forces its far neighbor high enough for automatic filling. Charge repairs to the low-neighbor pair. A single active hole has three donors. For mask 2, low neighbor at $h-2$ leaves only the front hole active with three donors, and below $h-2$ both holes have two donors each. These rules include the physical ends. Vertical jumps above a leader occur once per owning neighbor and column. Each row also has one forward horizontal edge. These counts give `face` and `check_padded_ends`.

### 2. Potential and current

Write $D=10^{26}$, $D_g=2D^2$. Inputs are blank or $(x,s)$ with $s=0,1,2,3$. Apply the row kernel $G_i$ of `profile` in coordinates relative to leader $h_i$, dividing weights by $D_g$ and translating back. All expressions on laws mean independent averages unless an insertion chain is indicated. The blank law applies through relative height $-12$ and is supported on $[-2,4]$. From 13 on the law is a translated free step with displacement in $[-9,9]$ of mean zero. All outputs have relative height at least $-2$, and ordinary inputs do not lose mean. The mean absolute deviation from $\max(x,h_i)$ is at most $97/100$.

Here $V=248941780220867456005936800$ after scaling the old current and its plateau by $9999999800/10^{10}$. Let $I$ be `height_cost` divided by $D$, a symmetric maximum plus a correction at distances at most eight. Pairing with blank returns the ordinary height. Let $j$ be `flux` divided by $D^2$, antisymmetric with $j(\bot,b)=v=V/D$ for ordinary $b$ and saturated at signed distance 27. Use $S_i$ equal to `make_skew` divided by $D^3$, skew in the two arguments, with the slots in `slot`. For each additional record $(m,i,j,w)$ add $4D^2 w$ at $(i,j)$ and subtract it at $(j,i)$ in matrix $m$ before dividing by $D^3$. The changed indices are all in $[1,100]$. The blank and high slots are untouched. In particular the skew vanishes when either relative height exceeds 13.

The row identity $I(a,G_i b)=I(b,G_i a)$ follows from symmetry of `X` in `make_forms` on $[-46,65]$. Below that range both the input law and its pairing with all outputs have stabilized to blank. Above it, an input against one at most 12 returns the high height on one side and its free mean on the other. Two free inputs reduce by translation to checked representatives at distances through 17, and larger distances use the maximum and mean alone. Thus the potential $F$ is two plus the expected join at any cut of the messages run inwards from blank. At an outer cut it is two plus the final mean. The padding leaves $F$ unchanged, since the first dummy gives a blank-equivalent input and the last sees a free input at least 98 above its leader. At the target $F\ge\ell$ by the output floor and mean bound.

For row $i$ with outside inputs $a,b$ let $\Delta_i$ be the change in $I(a,G_i b)$ under the indicated substitution, and put
$$
 E_i(a,b)=2\Delta_i^{\rm fwd}+S_i(a,b)-j(a,G_i b)-j(b,G_i a).
$$
A contact $C_{ij}$ between consecutive rows $i,j$ adds $E_i(a,G_j b)$ and $E_j(b,G_i a)$ and four times the corresponding jump and repair increments with multiplicities from §1. The two mixed currents cancel. The remaining directed expressions are exactly `face` divided by $2D^4$ before averaging the opposite row. In the sum over contacts add one outer $E$ per end with outside input blank. Each row then has both orders of its arguments. The skew cancels and each orientation of the current telescopes across the word, giving
$$
4\mathcal L_+ F=4v+E_{\rm left}+E_{\rm right}+\sum C_{ij}.
$$
Here $\mathcal L_+$ sums formal increments including moves into the dummies, evaluated only at the original padded state. Each outer $E$ vanishes since its inward input is at least 98 above the dummy, the forward step preserves its mean, the skew vanishes and the currents saturate with opposite signs. At the outer cut every omitted move into a dummy has nonnegative increment by nonloss of mean. Hence the actual edge sum satisfies $\mathcal L F\le\mathcal L_+ F$.

### 3. Nonnegative payments and their total

Use $\rho=24/25$, $u(x)=\rho^{|x|}$ and $K=2^{60}$. Put $M=10^{12}$, $J=31$, $q_0,\ldots,q_{J-1}$ equal to `QDIGITS` in order and $r=M-\sum_j q_j=205336396804$. For nonnegative integer $k$ define
$$
 f(-k)=\frac{\sum_{k\le j<J}q_j+r\rho^{\max(0,k-J)}}{2M},
 \qquad f(k)=1-f(-k).
$$
This gives $f(0)=1/2$. On the nonnegative ray its unit slopes $\Delta f(k)=f(k+1)-f(k)$ are $q_k/(2M)$ through $J-1$, then $r(1-\rho)\rho^{k-J}/(2M)$. The slopes on the other ray are their reflections.

Let $p$ be the symmetric scalar walk from the top-left stencil entries divided by $D$, and $\nu_s(k)$ the difference of `smooth(0,s,3*k)` and `smooth(0,s,3*k-3)` divided by $D$. These are laws on $[-9,9]$. Define $P(a,b)$ as the average of $f(y-x+Z)$ for $a=(x,s)$, $b=(y,t)$ and noise of law $(-\nu_s)*\nu_t$, where the minus denotes reflection. For $Q$ add one more independent $p$ step. Each price plus its reversal equals one. Use one for blank followed by ordinary, zero in reverse, and half for two blanks.

Set $c$ to zero off $[4,12]$ and take
$$
 10^9(c(4),\ldots,c(12))=(-1600,0,20,15,5,5,5,5,5).
$$
Define
$$
 W_i(a,b)=P(a,G_i b)-Q(a,b)+u(x-h_i)c(y-h_i).
$$
The correction is zero for a blank. We will use
$$
 W_i(a,b)\ge u(x-h_i)\alpha_i(b)\ge0. \tag{1}
$$
Here the right side is zero for a blank first input. For each row mask, relative second height $y-h_i\in[-12,13]$ and second mark, `check_prices` recomputes $\alpha_i(b)$ as the minimum of one and all the ratios $W_i(a,b)/u(x-h_i)$ rounded down to multiples of $1/K$. It takes all four first marks and the 145 relative first heights from $-72$ through $72$. The program evaluates these 241,280 payments as exact fractions, also keeping their floors at scale $10^{38}$.

For a representative second slot, the difference of price averages integrates $f$ against a zero-mass measure supported in $[-40,40]$ in leader coordinates, shifted by the first input. Indeed the inserted height is in $[-2,22]$ and $P$ uses two noise laws on $[-9,9]$. The $Q$ term uses the input in $[-12,13]$ and three such laws. On each ray $|x-h_i|\ge72$, every argument is in the geometric tail. Thus $W_i/u$ is constant along the ray. At slot 13 the payment is identically zero, and translation gives the same for all higher second inputs. Clamping a lower second height to $-12$ leaves insertion unchanged and can only increase $Q$, hence decreases the payment. For a blank second input use the bottom slot with mark zero. The blank cases follow directly or by taking limits. At $y\le h_i-12$ we may also apply (1) using any smaller leader still at least $y+12$, since raising the blank insertion law increases $P$.

For $n+1$ rows numbered from zero, let $A_{<k}$ be the prefix message before $k$ and $B_{\ge k}$ the suffix starting there, with indices clipped to the word. Use
$$
 R_i=W_i(A_{<i-1},B_{\ge i+1}),\qquad
 L_i=W_i(B_{\ge i+2},A_{<i}),
$$
zero outside the word. Omitting corrections, $R_k+L_{k-1}$ is the difference of consecutive $P(A_{<k-1},B_{\ge k})$ by complementarity. The uncorrected sum is one, including the zero differences at the ends.

Let $\tau_0=4000/10^9$, $\tau_{k+1}=\max(1,\lfloor80000(4/5)^k\rfloor)/10^9$ for $0\le k<170$, $\delta=\sum_t\tau_t=404090/10^9$ and $\beta=12102384893/10^{41}$. We will bound the correction in $R_i$ by
$$
 \beta+\tau_0 L_{i-1}+\sum_{t=1}^{170}\tau_t R_{i+t}. \tag{2}
$$
Translate $h_i$ to zero. Condition on the prefix atom $(x,s)$ of $R_i$ and call its suffix $Y$. Blanks give zero correction. If $h_{i-1}>x$, positive correction requires $6\le Y\le12$ in height. Apply (1) to $W_{i-1}(Y,(x,s))$ at leader $\min(h_{i-1},x+12)$. The test $\max c\le\tau_0\rho^{24}\min_{r<0}\alpha(r)$ suffices by the triangle inequality.

Otherwise start with $a_0=c$, $H_0=12$. At step $t$ let $B_t=0$ for $t\le2$ and $H_{t-3}+2$ later. For every row $J'$ of leader $j\le H_{t-1}+2$ and input $b$, `advance` verifies
$$
 \mathbb E a_{t-1}(G_{J'} b)\le a_t(b)+\tau_t\rho^{t+\max(|j|,|B_t-j|)}\alpha_{J'}(b)+10^{-36}. \tag{3}
$$
Each $a_t$ vanishes off heights $[4,H_t]$ and on blank. Write $H=H_{t-1}$. Exterior to the anchor range $[-5,H+14]$, where the anchor is $\max(j,\mathrm{height}(b))$, insertion misses the support and the new envelope will also be zero at $b$. Within the range, for a representative input at relative height $d$ the leaders run from $-5-\max(0,d)$ through $\min(H+2,H+14-\max(0,d))$. Thus $-18$ is sufficient as the lowest leader. For free inputs at the same anchor use slot 13 since the gain is zero. For slot $-12$ take the suffix maximum over possible representative input heights at least as large as the actual height. In this slot the residual is also checked nonpositive for blank. The verifier checks nonpositivity below four and takes upper bounds at each remaining height and mark, allowing negative values.

Use scale $S=10^{41}$ for envelope values and $P_0=2^{104}$ for probabilities. Floor each nonnegative transition weight at scale $P_0$. Assign all missing mass to $U=\max(0,\max S a_{t-1})$ in envelope units, an upper bound even with signed values. The deduction in (3) is rounded down by flooring $S\tau_t\rho^{t+\max(|j|,|B_t-j|)}$ to get `cuts[j]`, multiplying by the integer gain $K\alpha_{J'}(b)$, then dividing by $K$ and flooring. Start every new maximum at $-C_*$ with $C_*=\min(S,10000U)$. A profile can be skipped if the deduction using the smallest cut is at least $U+C_*$. Its residual is then at most $-C_*$ for every tested leader. This also establishes the required nonpositivity for that profile.

For simultaneous integer evaluation use radix $B=2^{256}$ in this paragraph. A value at $y$ starts at digit $y-4$. Shifting by $22-k$ digits with weight for relative output $k$ puts it at digit $j+18$ for leader $j=y-k$. Products and sums are signed integer operations. Biasing by $3SP_0$ per digit and subtracting the rounded deduction in units of $1/(SP_0)$ gives coefficients in $[SP_0,4SP_0]$ on the leader range, strictly below $B/2$. Thus no carries or borrows distort the extracted digits. Each cut times a gain fits in a digit, so the shift by 60 bits and mask implement the individual floors. For comparisons, adding $B/2$ in every digit before subtraction makes the top bit indicate weak ordering. Shifts by $1,2,4,\ldots$ digits with successive maxima implement the suffix maxima. Taking the ceiling after division by $P_0$ commutes with the maximum.

The new cutoff $H_t$ is the larger of $H$ and the last height with a residual above $10^5$ envelope units, with $H_t=H$ if none. Truncating to this cutoff costs at most $10^5/S=10^{-36}$, as in (3). The check visits 4,603,905 representative cases after pruning. At step 170 the cutoff is 202 and the maximum is $12085384893/S$. This maximum plus all 170 truncation allowances equals $\beta\le10^{-30}$.

Expand the suffix through $J=i+t$. Stop on missing row or leader above $H_{t-1}+2$, when the remaining term is zero. The prefix for $R_{i+t}$ from the conditioned atom traverses $i-1,\ldots,i+t-2$. Replacing each insertion by its maximum with the leader changes the final height in mean absolute distance by at most $t$ by the Lipschitz inequality. The first leader is at most $x$, the next zero, and the remaining ones at most $B_t$ since previous steps continued and cutoffs are nondecreasing. Thus the actual prefix height $X_t$ has $\mathbb E|X_t-j|\le |x|+t+\max(|j|,|B_t-j|)$. This holds conditional on the suffix entering $J$ by independence of disjoint segments. Jensen for $\rho^z$ and (1) show that $\tau_t R_{i+t}$ covers the deduction term of (3) multiplied by $u(x)$. Iterating, removing the conditioning and using nonnegativity of unused payments proves (2). Reflect and sum. Each oriented payment occurs at most once per lag, hence
$$
 \sum_i(R_i+L_i)\le\frac{1+2(n+1)\beta}{1-\delta}. \tag{4}
$$

### 4. Reducing contacts to finite rectangles

For consecutive rows $l,i,j,r$, central pair $i,j$, condition on entering messages $a,b$ outside the four. Write $Y=G_l a$, $X=G_r b$, $V'=G_iY$, $U'=G_jX$. Allocate the six payments
$$
 B=W_l(U',a)+W_i(X,Y)+W_j(b,V')+
 W_r(V',b)+W_j(Y,X)+W_i(a,U').
$$
After averaging these are $L_l,L_i,L_j,R_r,R_j,R_i$. Each occurs at most three times across contacts. Without corrections their sum is
$$
 P(a,G_i G_j G_r b)+P(b,G_j G_i G_l a)-1. \tag{5}
$$
A missing exterior supplies blank and has no payment. Equivalently take a dense exterior with matching input and leader tending to minus infinity. Its payment tends to zero, the other terms have their blank limits, and the contact stabilizes by the low plateau below. A blank entering an exterior is likewise a limit.

An exterior with leader $l$ and input height $x$ is strong if dense, or $x-l\ge-2$ for masks 1 and 2, or $x-l\ge-3$ for mask 3. Otherwise its farther neighbor has leader below $l$ in the first marked case, below $l-1$ in the second, by the output floor. Thus the adjacent central row must respectively own $l$ or have leader at least $l-1$ by §1. A central mask 3 at height $h$ with opposite central leader at most $h-2$ needs exterior leader at least $h-1$.

A central mask 1 or 2 at $h$ whose opposite central row does not own $h$ needs a strong exterior owner. Two such masks at equal height need a strong owner on at least one side. To see this, suppose the contrary and adjoin all weak exterior owners to the singleton or pair. Weak owners of masks 1 and 2 must be at $h$. Weak owners of mask 3 are at $h$ or $h+1$. At $h$ they could not have advanced from mask 1 or 2 at $h-1$ since neither neighbor could ever own $h-1$ (the central row still has this hole). They must have repaired mask 2 at $h$. At $h+1$ they could not have repaired mask 2 there because neither neighbor could donate $h+1$, so they advanced from mask 1 or 2 at $h$. Consequently every included row first owned $h$ by a vertical jump to $h$ from below $h-1$, needing a prior owner. The outer neighbors never owned $h$, contradicting earliest acquisition. This justifies the strong-owner tests in `valid`.

Translate and reflect so the central leaders are $-d,0$ with $d\ge0$, ordering masks at ties. We give the reductions explicitly, since the signed correction need not be monotone.

* **Exterior normalization.** For $x-l\ge13$ use a dense exterior at $x-13$, preserving the free law, leaving its exterior payment zero and only adding ownership. For $x-l<-12$ raise $x$ to $l-12$. The output is unchanged, (5) decreases, and only the correction in $W_i(a,U')$ can change. When nonzero, $U'$ is 4 through 12 above $h_i$, hence $G_iU'$ lies from $-2$ to 21 relative to $h_i$. Price noise in $P$ is bounded by 18 and thus by 27. Write $s_*=\min_{0\le k\le J}\Delta f(k)/\rho^k$. This ratio is constant from $J$ onwards. The unit step adjacent to the endpoint with larger $u(x-h_i)$ saves at least $s_*\rho^{48}$ times that larger value, since the slope index is at most $|x-h_i|+48$ there. The test $s_*\rho^{48}\ge\max|c|$ covers the correction change. Reflect for the other side.

* **Central gap.** At $d\ge16$ replace the low row by dense at $-16$. This only adds ownership. Outputs at relative heights at least five agree with the free law by `check_edges`. Thus changes to its output are at most $-12$ in absolute height, where the high insertion is constant. In reverse order the high output is at least $-2$, making the low insertion free. Both compositions and (5) persist. In the high face, substitutions at leaders zero or one still see the same low slot and repair counts. The low skew vanishes on the high output. Forward and jumps through $-15$ act freely there and jumps from $-13$ up have mask 2. Only at $-14$ can the old mask 2 differ from the new mask 1, and only on high output $-2$. The difference of the two join matrices at second height 12 is negative on first inputs $-12,\ldots,12$ by `check_edges`, constant below and zero above by moving the cut. Thus the old contact is at most the new one.

The central replacement increases $B$ by at most a factor $1+\xi$, $\xi=1/10000$. Write $a(k)$ for the minimum $\alpha$ through relative slot $\max(-12,k)$ over all masks and marks. Use $c_-=1600/10^9$, $c_+=20/10^9$ and
$$
 C_0=\rho^{-12}\left(1+(\rho^{-14}-1)/14\right).
$$
With $b$ denoting also its height, $\mathbb E u(X-t)\le C_0 u(b-t)$ for fixed $t$. Indeed $|X-b|$ is bounded by 12 plus a deviation in $[0,14]$ of mean at most one, so use the chord bound for $\rho^{-z}$. Couple old and new $V'$ above $-12$, leaving unmatched heights $v_0\le-12$ and $-18\le v_1\le-12$. Only corrections in $W_i(X,Y)$ and $W_r(V',b)$ can increase. In particular $U'\ge-2$ gives zero correction in $W_i(a,U')$ on both sides of the replacement.

* Losing a negative term in the first requires $Y=-d+4$. Put $z=V'-Y$ in heights. Then $-6\le z\le9$ and $\mathbb E(|z|\mid Y)\le1$. Apply (1) to the old $W_j(b,V')$ at leader $\min(0,V'+12)$. Its distance to $-d$ is at most $16+z$. The checked bound $\rho^{16+z}a(-12+z)\ge(610-90|z|)/10000$ gives a conditional lower estimate $520u(b+d)/10000$. Gaining a positive correction requires $-10\le Y\le-4$. Then $-14\le z\le9$ with the same moment bound. Use leader zero and $a(-4+z)\ge(500-135|z|)/10000$ to get $365u(b)/10000$. The respective increases are at most $c_-C_0u(b+d)$ and $c_+ C_0\rho^{-16}u(b)$.
* For the other correction on unmatched mass, losing a negative term requires $b-h_r=4$. Apply (1) at $v_0+12$ to the old high payment. The two height factors differ by a shift of eight, giving a ratio at most $\rho^{-8}$. Gaining a positive term requires $6\le b-h_r\le12$. Apply (1) at zero with ratio at most $\rho^{-30}$. The two cases are disjoint.

The total increase relative to the old $W_j(b,V')$ is therefore bounded by
$$
 C_0\left(\frac{10000c_-}{520}+\frac{10000c_+\rho^{-16}}{365}\right)
 +\frac{\max(c_-\rho^{-8},c_+\rho^{-30})}{a(-12)}\le\xi.
$$

**Plateaux.** An input to a central row at or below relative height $-29$ is equivalent to blank by the output floor, current saturation and constant slots. At absolute height at least 31, every substitution acts freely on that input and the skew vanishes there. For the two currents of its row, the other insertion can be replaced by the free law because differences occur only through relative height four, already in saturation. The two resulting terms cancel by `check_edges` on distances through 35, then by saturation. With blank opposite they cancel directly. An input at least 40 still leaves at least 31 after a free step, so the whole contact is zero.

An exterior anchor $z=\max(x,l)\ge54$ therefore gives zero contact, since outputs are in $[z-14,z+9]$. For $z<h_i-38$ replace the exterior by a dense one with matching input at $h_i-38$. Neither supplies required support and both reach the low plateau. The compositions in (5) are unchanged. The last unit of the input increase ends in $[-54,-38]$, the opposite final output lies in $[-18,80]$, and noise is bounded by 27. The price argument on that step is between $-161$ and $162$, with absolute slope index at most 161. The minimum of the unit slopes through that index covers $12\max(c_-,c_+)$ by `check_prices`. There are six corrections before and six after the change. Reflect as necessary. The resulting ranges $h_i-38\le z\le53$ and $-12\le x-l\le13$ are exactly the tested anchor and profile ranges subject to `valid`. Equal leaders give ten ordered masks and three additional choices of support side. Distances 1 through 15 give 240 cases and distance 16 gives four, for 257 rectangles.

#### Moving part of a payment between adjacent contacts

For an oriented payment on a row of leader $h$ and mask $m$, let $g$ be the leader of the row skipped on the side of the first argument $(x,s)$. Denote the second argument by $(y,t)$. Take $w(m,k,s)$ from `SHARES` in units of $10^{-9}$, with absent entries zero. Define
$$
 D_h((x,s),(y,t);g)
   = \mathbf1_{\{h-g\ge-15,\ 6\le x-h\le24,\ -11\le y-h\le7\}}\,
      w(m,x-h,s)\,W_h((x,s),(y,t)).
$$
Here the subscript identifies the row, including its mask. Take zero on a blank or for a missing row. Every fraction is between zero and $1/2$, so $0\le D_h\le W_h$.

For the six payments in §4 let $D_N$ denote the sum of the two transfers on $W_i(X,Y)$ and $W_j(Y,X)$ with skipped rows $j$ and $i$ respectively. Let $D_I$ denote their counterparts on $W_j(b,V')$ and $W_i(a,U')$ with skipped rows $r$ and $l$ respectively. We take expectations over inserted arguments as before. The local comparison in §5 uses
$$
 B'=B-D_N+D_I.
$$
After averaging the entering messages, the two global sums of transfers agree. For instance the inward term on $W_j(b,V')$ in contact $(i,j)$ is the middle term on the same row $j$ in contact $(j,r)$ with the same skipped row and laws in the two arguments. More explicitly, write $T^L_s,T^R_s$ for the transferred parts of $L_s,R_s$. On contact $(s,s+1)$ the averaged difference is
$$
 D_N-D_I=T^L_s+T^R_{s+1}-T^L_{s+1}-T^R_s .
$$
This telescopes to zero since the boundary terms have a blank argument. Translation and reflection of the row order do not affect the rule. The reserve in §6 still comes from $B$.

The reductions preserve both transfers whenever they are needed.

* Clamping the input slot of an exterior with leader $g$ leaves its output law unchanged. At or below slot $-12$ the condition $h-g\ge-15$ implies $x-h\le3$. At or above slot 13 the replacement $g=x-13$ keeps $h-g\ge-15$ both before and after whenever $x-h\le24$. The inward transfer on the central row is therefore unchanged.
* For $d\ge16$ the low middle transfer is zero by its gap test and the high middle transfer is unchanged. The low inward transfer has second height at least 14 above its row and is zero. Only heights at most $-12$ can change in the high inward transfer's second argument, and these are outside its support.
* Below the low-anchor cutoff the low entering height cannot activate its inward transfer. Before and after replacement the first output is at most $h_{\rm near}-29$, hence at most $h_{\rm far}-13$, too low for either middle term. The opposite inward term sees the same two-insertion law. At or above the upper cutoff a first output at least 40 cannot activate either middle term, so the zero contact suffices without the inward terms. In the final high free square both first outputs are at least eight, again making the middle transfers zero.

### 5. Numerical comparison

Use
$$
 A=2^{75},\quad e=12,\quad b_*=\frac{1349}{1000},\quad
 \lambda=\frac{7062}{10^8 b_*},\quad \chi=\frac{9999}{10000} .
$$
Here $C$ is the contact averaged over the two exterior insertions and $B$ is the sum of the six payments in §4, on a normalized rectangle. The finite checks first prove
$$
 AC\le e+\chi A\lambda B'.
$$
Section 6 absorbs $e$ using the reserved fraction $1-\chi$ or a separate exact comparison.

**Rounding justification.** The two directed faces contracted with the opposite law have combined numerator over $4D^6$. In `raw`, split the face components after removing 256 low bits, and the nonnegative law weights after removing 75. Let $m$ be the total multiplicity of positive-coefficient components in the two faces, counting translation steps as in `_face_5limb`. Negative-coefficient floors can only help an upper bound. Total omitted positive error before normalization is at most
$$
 m2^{256}D_g+2\cdot284\cdot 2^{256+99+75}<4D^6/A
$$
by the checked top digit, column count and remainder test. The five base-$2^{20}$ digits multiply exactly. The signed top shift by $2^{19}$ is removed using the weight sum. Each product sum $p$ is replaced by $2^{100}(1+\lfloor p/2^{100}\rfloor)$, with the bottom 100 zero bits implicit. For the sum $u$ of these two rounded multiples the required multiplier is $2^{61+256+75+190}/(4D^6)$ followed by division by $2^{190-14}$. Round that multiplier up for $u\ge0$, down otherwise. In the split $q=2^{30}q_H+q_L$, `hi_part` retains the integer parts of $uq_H/2^{160}$ and $uq_L/2^{190}$. `lo_part` restores the first 30 fractional bits of each, adds three units there to cover both discarded fractions, rounds up after scaling by $2^{14}$ and adds one for the original remainder. This yields an upper bound on the scaled raw contact.

For each face digit the sum of absolute coefficients is at most 341, from at most 35 positive component copies including skew and signed current, 33 base copies and 273 translation units. Cases with repairs have no upward jumps and fit the same bounds. The face accumulation with carry has magnitude below $2^{29}$. The split projections multiply at most 284 pairs of 20-bit limbs per dot product, with absolute sum less than $2^{49}$ per dot and at most five such terms per digit. Thus ordinary IEEE binary64 products and sums are exact here. With weight-sum correction below $2^{39}$ and the carry, each accumulated digit has magnitude below $2^{52}$, leaving room in signed 64-bit arithmetic to sum the two faces before the top-digit check.

In the reciprocal multiplication the high input has magnitude below $2^{29}$ and $q_H<2^{32}$. Lower products with carry are below $2^{52}$. With $q_L<2^{30}$ the two top products including carries have magnitude below $2^{59}$ and $2^{61}$ respectively. The final whole part is below $2^{62}$ in magnitude, the low adjustment below $2^{16}$ and the reassembled low block below $2^{61}$.

An exterior anchor $z$ has 96 possible output coordinates, four marks for each height from $z-14$ through $z+9$. The two exterior leaders are in $[-67,53]$, and the two entering heights in $[-66,53]$. In quantities involving the second insertion we may omit contributions from first outputs above 39 as described below. The remaining second outputs have absolute heights in $[-18,48]$. Thus all first-input distances used by the payment arrays fit within $[-120,120]$.

#### Floating-point checks of the 257 rectangles

Put $\chi=\texttt{CUT}$, $\kappa=\chi A\lambda$ and $e=12$. We show that acceptance by the screens implies
$$
 AC\le e+\kappa B'.
$$
All bounds below hold for $999/1000\le\chi\le1$. Write $Z(Y,X)$ for the signed integer upper bound from `raw` on the scaled contact conditional on the exterior outputs $Y,X$.

**Order of the projections.** Fix the two exterior profiles and write
$$
\begin{aligned}
 D_0(Y,X)&=W_i(X,Y)+W_j(Y,X),\\
 D_r(V')&=W_r(V',b)+W_j(b,V'),\\
 D_l(U')&=W_l(U',a)+W_i(a,U').
\end{aligned}
$$
In these three definitions multiply each payment in $D_0$ by one minus its applicable transfer fraction, and each inward payment in $D_r,D_l$ by one plus its applicable fraction. Inapplicable fractions are zero. This makes all terms nonnegative with total expectation $B'$. For fixed right profile $q$, first bound
$$
 F_q(Y)=\mathbb E_X[Z(Y,X)-\kappa D_0(Y,X)]
       -\kappa\,\mathbb E_{V'\mid Y}D_r(V').
$$
The remaining comparison is
$$
 \mathbb E_Y[F_q(Y)-e]-\kappa\,\mathbb E_{U'}D_l(U')\le0.
$$
Here $V'=G_iY$ and $U'=G_jX$. Set $Z=0$ on the upper plateau. When $X\ge40$ the verifier can replace the first integrand and the contribution to the law of $U'$ by zero. When $Y\ge40$ it can replace $F_q(Y)-e$ by zero. These changes only increase the residual. At the low plateau the insertion law and the raw bound remain valid. For a clamped first argument of a central payment `central_debit` drops that payment, and for a low second argument the slot $-12$ is a lower estimate.

For any exterior law $p$ put $r_j=\lfloor Kp_j\rfloor/K$ on its 96 positions. The signed projection is bounded above by
$$
 \sum_j r_j x_j+\left(1-\sum_jr_j\right)\max_j x_j.
$$
This follows by assigning each discarded fraction to the maximum. The resulting 97 weights sum to one. In a nonnegative payment we can instead omit the discarded fractions. The first signed projection uses `windows97` on the central residual. The second uses the componentwise maximum of the right profiles' bounds on $F_q$, less $e$. For the last payment, `two_steps` projects the output law of $G_j$ with the 96 weights only. Each group uses its componentwise minimum of these projected laws. Thus group comparisons suffice for every member, with the rounding qualifications proved below.

**Arithmetic model.** Use round-to-nearest IEEE binary64 and binary32 conversions and arithmetic, with ordinary full-precision products and sums. Reordering the additions and fusing multiply-adds are allowed. Write $u_{64}=2^{-53}$, $u_{32}=2^{-24}$ and $\gamma_{m,t}=m u_t/(1-m u_t)$. Expanding a computed sum of products assigns to each signed term a product of rounding factors $1+\delta$, $|\delta|\le u_t$. For at most $m$ factors this product is between $1-\gamma_{m,t}$ and $1+\gamma_{m,t}$ by the geometric series. An ordinary length-$n$ dot product costs at most $n$ such factors per term. We account separately for possible binary32 underflow below.

**The six payments.** The integer in `prices` is the floor of $10^{38}$ times the corresponding payment. Past distance 72 the exact geometric extension of this floored endpoint, with ratio $24/25$, is still a lower bound in the same units. The largest distance used by `tensor` is at most 120. The conversion, ray multiplication and scaling by $\kappa/10^{38}$ include the additional factor $1-2^{-36}$. Dropping scaled entries below $2^{-40}$ and dropping `two_steps` entries below $2^{-66}$ are conservative.

For a central row at $-d$, `output_laws` retains the four marks at each relative height $-2,\ldots,4$ and combines the masses of marks 0 and 1 at $5,\ldots,48+d$. The two masses there are equal by the free-law checks, so `halves` uses the arithmetic mean of their costs. There are $72+d\le88$ coordinates. The same description with $d=0$ gives the 72 coordinates of the last payment.

Every nonnegative binary64 payment path has fewer than 512 rounding factors. There are fewer than 32 scalar conversions and operations for a table entry, its scaling, the mark average, the addition of two costs and the law weights (each occupied output slot combines at most two marks). The count includes forming the transfer multipliers from integers bounded by $10^9$, applying them and summing the extra inward cost. The fraction is independent of the second mark, so the transfer also commutes with the equal-mark average. The matrix products are either a single dot of length at most 88 in `right_debit`, or dots of lengths 96 and 72 in `two_steps` and the last payment. The central sum needs no matrix product. In particular
$$
 (1-2^{-36})(1+u_{64})^{512}<1.
$$
This proves the required lower estimates, including the final binary64 payment dot. Indeed, for each member one may bound each selected minimum above by that member's own computed law coordinate before applying the factor estimate. The computed law by itself need not be rounded downward. The same argument applies to the individual products before the final binary32 conversions.

**Signed sums and differences.** For $t=64,32$ let $\epsilon_t$ be the code's $4.5\cdot10^{-14},\,2.2\cdot10^{-5}$ respectively. The signed adjustment is $x+\epsilon_t|x|$, formed in binary64. Allowing for representation of the constant and the multiplication by $|x|$, its effective coefficient is at least $a_{64}=4.4\cdot10^{-14}$ or $a_{32}=2.1\cdot10^{-5}$. The explicit profile multiplier is $1+b_t$, with $b_{64}=0$ and $b_{32}=2^{-22}$ from rounding $1+2\cdot10^{-7}$ to binary32. For both precisions,
$$
 (1+a_t)(1-\gamma_{256,t})>1,\qquad
 (1-a_t)(1+b_t)(1+\gamma_{256,t})<1 .
$$
Here $\gamma_{256,64}=1/(2^{45}-1)$ and $\gamma_{256,32}=1/(2^{16}-1)$. Thus, treating offsets and possible underflow separately, a positive signed input contributes at least its unadjusted term, and a negative input contributes no more in absolute value. This holds term by term even under cancellation. For a maximum coordinate the stored maximum dominates the stored candidate at any chosen index, in particular an index attaining the exact maximum.

Here is the factor count for these applications.

* In reconstructing $Z$ by Horner's rule in base $M=2^{20}$, the first two limbs form an exact integer of modulus at most $2^{35}$. Let $T$ be the exact three-limb prefix, so $Z=MT+z_0$, $0\le z_0<M$. If $T$ rounds inexactly, $|T|>2^{53}$ and $|MT|\le2|Z|$. Scaling by $M$ is exact. Including the final addition, the reconstruction error is at most $4u_{64}|Z|$, also for $Z=0$. The first binary64 adjustment therefore gives an upper bound before subtraction of `central_debit`.
* A new adjustment follows each rounded subtraction of the central payment, the right payment, or $e$. Charge the subtraction to the following adjustment. For the initial projection, the adjusted central residual is an upper bound both on its own and in the binary64 dot. The binary32 test adjusts it again before narrowing. For the second projection each precision adjusts the difference with $e$ directly. The extra $1/2$ in the binary32 adjustment is a nonnegative summand.
* The first dots have length 97. The second binary32 dot has $97+72=169$ terms, the last 72 nonpositive. Their left factors are multiplied by $1-\epsilon_{32}$ before narrowing. This gives at most $1-a_{32}$ before the remaining rounding factors, so the second inequality above protects those terms too. The second binary64 test uses separate dots of lengths 97 and 72. Its final subtraction preserves the sign of any positive difference. Besides a dot, fewer than 20 factors per term suffice for the preceding difference, the adjustment, conversions, weight inflation or cost deflation, and scalar additions or subtraction. Division of a converted profile weight by $K=2^{60}$ is exact. These counts fit within 256 even charging binary64 operations at binary32 precision in a mixed step.

**Range and decisions.** The raw top-limb check gives $|Z|\le2^{75}$. A price before scaling is below $2\cdot10^{38}$, and a single scaled payment is below $2^{63}$ since $(3/2)\,2^{75}(7062/10^8)(1+20/10^9)<2^{62}$, including the largest possible transfer multiplier. The binary64 preparation therefore stays below $2^{140}$ in magnitude. Even bounding profile and law weights by two and using absolute sums for both projections keeps the scaled computations below $2^{100}$.

Binary64 rounding preserves multiples of $2^{-s}$ for $s\le1022$ in this range. Indeed, such a multiple is exactly representable until the spacing of the format exceeds $2^{-s}$, and thereafter the spacing is itself a multiple of $2^{-s}$. Profile weights are multiples of $2^{-60}$. The positive output probabilities are at least $1/(2\cdot10^{52})$ before rounding, so their rounded values are multiples of $2^{-230}$. Table conversion and scaling use normal factors (the ray factor exceeds $2^{-3}$ and the scale exceeds $2^{-68}$). After thresholding, $s=100$ suffices for the prices, mark averages and adjustment constants. A separately formed extra inward cost uses a transfer fraction at least $10^{-9}>2^{-30}$ when nonzero. Its nonzero base cost is at least $2^{-41}$, so $s=124$ suffices for the rounded product. This product is added to its nonnegative base before projection or narrowing, returning to the $s=100$ grid. A nonzero reduced middle cost is also at least $2^{-41}$. The right payment therefore needs at most $s=330$, and the projected law at most $s=290$. The two initial adjustments and the first dot need at most $100+100+60=260$. After subtracting the right payment, two more adjustments and the final dot need at most $330+100+100+60=590$. Hence all nonzero binary64 quantities remain normal.

In binary32 allow an additional absolute error $2^{-126}$ per rounding, which covers subnormal results. Nonzero profile weights, retained costs and retained law entries remain normal on conversion, by the respective scales $2^{-60},2^{-40}$ (possibly halved), and $2^{-66}$. Only a signed conversion, product or addition could need this extra error. A conversion error is multiplied by a profile weight below two, and subsequent rounding factors multiply errors by less than two. Even four such errors per term in 169 terms contribute less than $2^{-110}$ per dot.

The preliminary coordinate cutoff is below $e$ and tests a maximum, so every omitted first average is safe. In the first binary32 test a result at most 12 after adding $2.5$ means the stored dot was below 11. In the second, a result at most zero after adding 2 means the stored dot was below $-1$. These margins cover the absolute errors above. Binary64 positive offsets can only increase the stored values. If the second window's binary32 maximum is nonpositive, every represented residual before projection is nonpositive, since a positive difference with $e$ would give a stored entry of at least $1/2$. The omitted payment is nonnegative.

Finally the comparisons cover every admissible left profile for each accepted right group. A failed comparison sends the entire group to disjoint nonempty halves, and an unresolved singleton fails the verification. Hints and the choice of splitting coordinate affect only the order of work. Thus success certifies all rectangle inequalities.

### 6. Absorbing the preliminary allowance

We prove
$$
 C+\chi\lambda D_N\le\varepsilon_*+\lambda B+\chi\lambda D_I,\qquad \varepsilon_*=10^{-46}.
$$
Write $a_*=\min_{y<13}\alpha(y)$ over all masks and marks, using relative height. For a normalized exterior denote its anchor by $z$. Its first output differs from $z$ in mean absolute distance by at most one. Its second output differs from $\max(z,h_{\rm near})$ in mean absolute distance by at most two, by applying the Lipschitz bound for the maximum. Since both central leaders are nonpositive, $|\max(z,h_{\rm near})|\le |z|$. The entering height has modulus at most 66. Thus all three possible first arguments of the payments have expected absolute height at most 66. Jensen yields $\mathbb E u(X'-h)\ge \rho^{66+|h|}$ for each such argument $X'$. The first and second arguments of any individual payment are independent.

* If some exterior input is nonfree, its exterior payment is at least $a_*\rho^{133}$ by (1) since the exterior leader has modulus at most 67. The check in `initialize` gives $(1-\chi)A\lambda a_*\rho^{133}\ge e$.
* Suppose both inputs are free and at least one anchor is at most 16. Its first insertion gives a height at most 12 with probability at least $1/200$, by the check of displacements at most $-4$. If the near central leader is zero, use its payment with this second argument. Otherwise the far central leader is zero and we use its payment. The intervening near insertion stays at or below the larger of its input and its leader with conditional probability at least $1/2$, by the 416 profile checks and translation or clamping. Thus the selected payment is at least $a_*\rho^{66}/400$. Again `initialize` checks that $(1-\chi)A\lambda a_*\rho^{66}/400\ge e$.

* Otherwise a free anchor at least 49 yields zero contact by the upper plateau. For anchors 17 through 48, free outputs have heights at least eight and marks 0 and 1 with equal masses at each height. Before any rescaling let $W_0$ record the numerator of the mass of **one** mark on heights 8 through 39 for the 128 anchor-mark inputs. At omitted higher heights the contact vanishes, and we may drop nonnegative gains. Sum each directed face and the opposite input matrix over the two marks before contraction, omitting columns zero for every opposite input. Let $J$ be the sum of the resulting matrix and the reflected transpose. The contact numerator $W_0 J W_0^\top$ has denominator $4D^6 D_g^2$. The exterior gain is zero. The two inner gains, summed over marks and averaged by $W_0$, have denominator $KD_g^2 25^{16}$ since $|h|\le16$.

  The code checks divisibility and uses $W=W_0/D$. This divides the contact denominator by $D^2$ and each gain denominator by $D$. For an inexpensive test of all sixteen mark pairs at each anchor pair, replace $J$ by its entrywise positive part and replace each row of $W$ by its componentwise maximum over the four marks at that anchor. The resulting upper bound is compared to the sum of the two smallest applicable payments, using the common factor $\rho^{50}$ and retaining the $\varepsilon_*$ allowance. Indeed, the entering heights are the free anchors, at most 48 in absolute value. After at most two insertions the expected absolute height is at most 50, so (1) and Jensen give the factor $\rho^{50}\rho^{|h|}$ for a row at $h$. If that test fails, use the exact signed product and individual payments. Both comparisons clear the denominators in integers, rounding the nonnegative additive allowance down. This proves $C\le\varepsilon_*+\lambda B$ on the final region. There $D_N=0$ and $D_I\ge0$, so the required comparison follows.

### 7. Drift and flat initial condition

There are $n=N+2$ contacts including the two padded ones. The reductions increase the six-payment sum by at most the factor $1+\xi$ and preserve the transfers, except in zero-contact cases with $D_N=0$. Thus on each original contact
$$
 C+\chi\lambda D_N\le \varepsilon_*+\lambda(1+\xi)B+\chi\lambda D_I .
$$
The transfers cancel upon summation. By §§2–6, (4) and the three uses per oriented payment,
$$
 v_* = v+\frac14\left[n\varepsilon_*+
 3\lambda(1+\xi)\frac{1+2(n+1)\beta}{1-\delta}\right]
 \quad\text{satisfies}\quad \mathcal L F\le v_* .
$$
For the actual expected hitting time $H(A)$ from a set with $b$ boundary edges, the exponential race and monotonicity in the source give $bH(A)\ge1+\sum_e H(A_e)$ for the enlarged successors of §1. Each strictly enlarges $A$. Backward induction using $F\ge\ell$ at stopping and the drift bound gives $H(A)\ge(\ell-F)/v_*$.

Write $\sigma^2=\sum k^2p(k)$ and $\pi_0=3.1415926535897$. At the initial configuration the recessed rows give a blank-equivalent input to the central block, then act freely after it, since their separation $10N$ exceeds $9T+20$. For the flat block, `check_flat` verifies that two consecutive dense insertions agree in height law above 9 with one followed by an independent $p$ step. The test through input 22 covers the free tail by translation. Thus after the first height (at most four) each successive height law is stochastically bounded by replacing the previous height $x$ with $\max(9,x+Z)$ for $Z\sim p$. Iteration and reversal of the steps bound the final mean by $9+\mathbb E\max_{j\le 2w} S_j$ for the corresponding walk from zero. Conditional on first reaching any positive level, symmetry gives probability at least half to finish at or above that level. Hence the expected maximum is at most $\mathbb E|S_{2w}|$.

For even $m=2w>0$ and characteristic function $\phi$ of $p$, the cosine integral for absolute value gives
$$
 \mathbb E|S_m|=\frac2\pi\int_0^\infty\frac{1-\phi(t)^m}{t^2}\,dt
 \le\sigma\sqrt{2/\pi}\,\frac{\Gamma(m+1)}{\Gamma(m+1/2)}
 \le\sigma\sqrt{(2m+1)/\pi}.
$$
Indeed $\phi(t)^m\ge(1-\sigma^2t^2/2)_+^m$ by the cosine bound. Integration by parts and the beta integral give the first estimate and Cauchy–Schwarz in the gamma integral the second. The alternating Machin series in `price` certifies $\pi>\pi_0$. Consequently
$$
 B(w)=11+\left\lceil\sqrt{(4w+1)\sigma^2/\pi_0}\right\rceil,\qquad
 D(T,w,\ell)\ge(\ell-B(w))/v_* .
$$

### 8. From finite crossings to the axial limit

For $B$ the minimum cost of a nonempty finite family of finite edge sets,
$$
 \mathbb E e^{-sB}\le \exp[-\log(1+s)\mathbb E B]\quad(s>0). \tag{6}
$$
To prove this, fix all costs but one exponential variable $t$. Then $B=a+\min(t,u)$ for some $0\le u\le\infty$. Write $l=\log(1+s)$, $\kappa=(1+s)l-s$, $r=e^{-(1+s)u}$ and $\mathrm{Ent}(f)=\mathbb E(f\log f)-\mathbb Ef\log\mathbb Ef$. Direct integration gives
$$
 (1+s)e^{sa}\left(\mathrm{Ent}_t(e^{-sB})-
 \kappa \mathbb E_t[t\mathbf1_{t<u}e^{-sB}]\right)
 =(1+s)lr+(s-l)r\log r-(1+sr)\log(1+sr)\le0.
$$
The right side vanishes at zero and one, its derivative vanishes at one, and its second derivative $(s-l)/r-s^2/(1+sr)$ changes once from positive to negative. Tensorize over independent edges by iterating the conditional entropy identity and convexity of entropy. The indicated edges belong to every minimizer. Thus $g(s)=\log\mathbb E e^{-sB}$ satisfies $sg'-g\le-\kappa g'$, making $g(s)/l$ nonincreasing with limit $-\mathbb E B$ at zero. This proves (6), also for a countable infimum by dominated convergence using the first set's cost.

Use $R=21\cdot10^{22}$, $T=5R$, $N=10R$, $c=1.609438$, $s=1/\lceil\sqrt{2R/(v_*c)}\rceil$, $a=41/s$, $X=4R-a$, $Y=4R$. Put $z=s/(2+s)$ and $q=2(z+z^3/3+z^5/5)\le\log(1+s)$ by the positive series. The exact rational readout is
$$
 L=10^{-14}\left\lfloor10^{14}\frac{q(X-B(R))/v_*-c}{sX}\right\rfloor
 =\frac{40169401041071}{10^{14}},\qquad \theta=sL.
$$
The checks give $1/s=323768950641$, $B(R)=684781142641$ and $B(R+a)=684781142663$. They verify $q(X-B(R))/v_*\ge\theta X+c$, $q(Y-B(R+a))/v_*\ge\theta X+c+16$, $\theta(X-2R)\ge40$, and $e^c>5+2e^{-16}+13e^{-40}$ using positive Taylor lower sums.

Use simple paths from zero to $(kX,0)$ by loop erasure. Initially center a square of radius $T$ at $(-R-a,0)$. Stop recording when the target is at most $T$ to the right of the center or after $2k$ marks. Otherwise follow the path until first hitting the boundary. Record its side and the nearest tangential coordinate $b$ in $\{-4R,-2R,0,2R,4R\}$ with deterministic ties. Shift the center by $(\pm X,b)$ for horizontal exits and by $(\mathrm{clip}(b,-X,X),\pm Y)$ for vertical exits. The current point remains in $[-R-a,R+a]\times[-R,R]$ relative to the center by the rounding and clipping bounds. Rotate or reflect each piece eastward, placing the old center at $(-R-a,0)$ or $(-R,0)$ respectively. Each piece lies in the physical rectangle and starts within its source for width $R$ or $R+a$, reaching column $X$ or $Y$.

For a fixed mark list the rectangles are deterministic. Each path cost dominates the sum of the crossing minima pointwise since its pieces have disjoint edges. Thus the mean infimum for that list is at least the sum of the crossing means, even for overlapping rectangles. Write $D_j$ for the mean associated to mark $j$, $d_j$ for its horizontal shift and $A(t)=\sum_{j=1}^{20}\exp(td_j-\log(1+s)D_j)$. Five east and two vertical marks attain $X$, and all other shifts are at most $2R$. The preceding inequalities imply $A(\theta)\le1$ and $A(0)\le20e^{-\theta X-c}\le e^{-\theta X/2}$. A shorter list advances at least $(k-1)X$. With $T_m$ unrestricted passage time to $(m,0)$, Jensen, (6) for each nonempty path family and summation over lists give
$$
 e^{-s\mathbb E T_{kX}}\le
 e^{-\theta(k-1)X}\sum_{j=0}^{2k-1} A(\theta)^j + A(0)^{2k}
 \le 2k e^{-\theta(k-1)X}+e^{-k\theta X}.
$$
Taking logarithms and the subadditive limit of the means proves $\mu(e_1)\ge L$.
