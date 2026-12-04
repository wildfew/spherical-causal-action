# Finite support for the spherical causal action and the sharp threshold on $S^2$

**Qiwei Zhang**

## Abstract

Finster and Schiefeneder conjectured that the spherical causal action on $S^2$ has a finitely supported minimizer for every $\tau\ge1$ and that all minimizers have finite support for $\tau>\sqrt2$. We prove the existence conjecture and show that every minimizer has finite support precisely when $\tau\ge\sqrt{3/2}$. Below this threshold, absolutely continuous and finitely supported minimizers coexist. For $\tau\ge\sqrt2$, every minimizing support has order $\tau^2$. The proof replaces a minimizing measure by finitely many atoms while preserving its potential on the original support, then counts the minima of that potential on the arrangement of cutoff circles. On $S^d$ the replacement gives finitely supported minimizers for every parameter. In the moment regime $h=1-2/\tau^2\le0$, the transition occurs at $h=-1/(d+1)$, and we classify all minimizers from that threshold up to $h=0$. For $h\ge1/2$, a cutoff-contact argument and an exact polynomial certificate give finite support of order $\tau^d$ in every dimension $d\ge2$.

**Keywords.** Causal variational principle, spherical energy, finite support, moment cubature, cutoff contacts, transport stability.

**Mathematics Subject Classification (2020).** Primary 49S05. Secondary 49J30, 52C35.

## 1. Introduction

The spherical causal action of Finster and Schiefeneder [1] is a model for causal variational principles on measure spaces [2]. The state space is the set $\mathcal P(S^d)$ of Borel probability measures on the unit sphere $S^d\subset\mathbb R^{d+1}$, with $d\ge2$. Let $\tau\ge1$ and put

$$
h=1-\frac{2}{\tau^2},\qquad
\theta=\arccos h=2\arcsin(1/\tau),\qquad
k_h(t)=(1+t)(t-h)_+ .
$$

Here $s_+=\max(s,0)$, and $\theta$ is the range of the interaction in geodesic distance $d_S$. The energy and potential are

$$
I_h(\mu)=\iint k_h(x\cdot y)\,d\mu(x)\,d\mu(y),\qquad
U_\mu(x)=\int k_h(x\cdot y)\,d\mu(y).
$$

On $S^2$ the original action is $2\tau^4 I_h$. The same cutoff factor occurs in the $S^4$ Clifford-matrix model studied by Finster, Jonsson, and Kilbertus [3, §4.1].

Finster and Schiefeneder conjectured that a finitely supported minimizer exists for every $\tau\ge1$ on $S^2$ and that every minimizer has finite support when $\tau>\sqrt2$ [1, Conjectures 2.1–2.2 in arXiv:1012.1589v4]. Their Corollary 5.1 proved that all minimizers are generically timelike for $\tau\le\sqrt2$ and have support with empty interior for $\tau>\sqrt2$. Bäuml et al. showed that for $\tau>\sqrt3$ the support lies in a finite union of analytic curves, and for $\tau>\sqrt6$ its Hausdorff dimension is at most $6/7$ [4]. At particular positive cutoffs, polynomial bounds yield the icosahedron and related configurations [5, §7].

**Theorem 1.** On $S^2$ there is a finitely supported minimizer of $I_h$ for every $\tau\ge1$. For $1\le\tau<\sqrt{3/2}$ there are also absolutely continuous minimizers. For $\tau\ge\sqrt{3/2}$ every minimizer has finite support. Moreover, for some absolute constants $0<c<C<\infty$, every minimizer $\mu$ with $\tau\ge\sqrt2$ satisfies

$$
c\tau^2\le\#\operatorname{supp}\mu\le C\tau^2 .
$$

The proof turns a question about arbitrary measures into one about finitely many cutoff circles. On each cap, the kernel is a quadratic in the inner product, so a finite cubature rule can replace the measure there. Minimality then gives equality of potentials on the entire original support. For a nonnegative cutoff on $S^2$, counting the minima of this finite potential controls the original support. For a negative cutoff, the sharp threshold comes from the first and second moments.

**Theorem 2.** Let $d\ge2$. There is a finitely supported minimizer of $I_h$ on $S^d$ for every $\tau\ge1$.

1. In the moment regime $-1\le h\le0$, absolutely continuous minimizers exist for $h<-1/(d+1)$, and every minimizer has finite support for $h\ge-1/(d+1)$. At $h=-1/(d+1)$ the minimizers, up to orthogonal transformations, are the uniform cross-polytope measure and the convex mixtures of the uniform regular simplex measure with its antipodal image. For $-1/(d+1)<h\le0$ the uniform cross-polytope measure is unique up to orthogonal transformations.
2. If $h\ge1/2$, or equivalently $\tau\ge2$, every minimizer has finite support and satisfies $c_d\tau^d\le\#\operatorname{supp}\mu\le C_d\tau^d$ for constants $0<c_d<C_d<\infty$ depending only on $d$.

Section 2 proves the replacement lemma. Sections 3–5 count the minima on $S^2$ for nonnegative cutoffs, and Section 6 gives the moment classification. Section 7 uses curvature of the active branch to control cutoff contacts, atom masses, and the geometry of small clusters. Section 8 extends the support bound to $h\ge1/2$ and gives a local example below that value. Section 9 identifies the remaining questions. Appendix A gives the sharp transport bound at the icosahedral parameter, Appendix B treats the failure of uniform separation, and Appendix C records the algebraic certificates.

## 2. Finite replacement of minimizing measures

The energy is continuous on the weakly compact space $\mathcal P(S^d)$, so the minimum is attained. If $\nu$ is a minimizer with energy $E$, differentiation along $(1-t)\nu+t\delta_x$ at $t=0$ gives $2(U_\nu(x)-E)\ge0$. Integrating this inequality against $\nu$ and using continuity gives

$$
U_\nu\ge E\quad\text{on }S^d,\qquad
U_\nu=E\quad\text{on }\operatorname{supp}\nu .
\tag{1}
$$

Choose a maximal $\theta/4$-separated set of centers. The closed caps $C_1,\dots,C_N$ of radius $\theta/4$ about them cover $S^d$, and the open caps of radius $\theta/8$ are disjoint. Volume comparison gives $N=O_d(\theta^{-d})$. On $S^2$ the cap area formula gives

$$
N\le\frac{2}{1-\cos(\theta/8)}=O(\tau^2).
\tag{2}
$$

Any two points in the same cap have distance at most $\theta/2$, so the kernel on that cap agrees with

$$
Q_h(x\cdot y)=(x\cdot y)^2+(1-h)x\cdot y-h .
\tag{3}
$$

**Lemma 1.** Let $\mu$ be a minimizer with support $S$. There is a minimizing probability $\nu$ supported at no more than $D_{d,2}N$ points of $S$, where $D_{d,2}=(d+1)+(d+1)(d+2)/2$. It satisfies $U_\nu=U_\mu$ on $S$.

**Proof.** Assign each point to the first cap containing it, and denote the corresponding restrictions of $\mu$ by $\sigma_i$. In each cap, choose an atomic measure $\sigma'_i$ on $\operatorname{supp}\sigma_i$ with the same mass and the same first and second moments. To do so, apply Carathéodory's theorem to the moment map formed by the linear coordinates and all quadratic coordinate products except $x_{d+1}^2$. The omitted moment is fixed by $|x|^2=1$. For a nonzero cap mass, the normalized moment vector lies in the convex hull of a compact set in $\mathbb R^{D_{d,2}-1}$, so at most $D_{d,2}$ nodes suffice. This is the finite-dimensional cubature argument of Tchakaloff type [6]. Take $\sigma'_i=0$ if $\sigma_i=0$.

Write $\delta_i=\sigma'_i-\sigma_i$. It has zero mass and zero first and second moments. By (3) its signed self-energy is zero. Indeed, the energy of any signed measure in the cap with mass $m$, first moment $a$, and second moment matrix $B$ is $\operatorname{tr}(B^2)+(1-h)|a|^2-hm^2$. Also $\int U_\mu\,d\delta_i=0$ by (1), since both $\sigma_i$ and $\sigma'_i$ are supported in $S$. Thus $\mu+t\delta_i$ has energy $I_h(\mu)=E$ for $0<t<1$. Its support is $S$, because it is supported in $S$ and dominates $(1-t)\mu$. Applying (1) to this minimizer gives $U_{\delta_i}=0$ on $S$.

Sum the replacements and combine coincident atoms to obtain

$$
\nu=\sum_i\sigma'_i=\sum_{j=1}^m w_j\delta_{a_j},\qquad
w_j>0,\qquad m\le D_{d,2}N,\qquad U_\nu=E\quad\text{on }S.
\tag{4}
$$

Integrating against $\nu$ gives $I_h(\nu)=E$. By (1), $S\subseteq\arg\min U_\nu$. ∎

The argument works on a compact metric space with finitely many compact patches if the continuous symmetric kernel on patch $i$ has the form $F_i(x)^\top A_iF_i(y)$. Here $F_i$ is continuous with $m_i$ components, the first of which is one. Cubature matches the integrals of those components with at most $m_i$ nodes. The signed error has zero self-energy, and the same variation gives equality of potentials on the original support. The resulting minimizing measure has at most $\sum_i m_i$ atoms.

For $d=2$, Lemma 1 also gives the plateau described by Finster and Schiefeneder [1, §2.2 of arXiv:1012.1589v4]. Let $E_m$ be the minimum energy among probabilities with at most $m$ atoms. It is attained by compactness of $(S^2)^m$ times the closed weight simplex. The least $m_0$ with $E_{m_0}=E$ satisfies $m_0\le9N$. Consequently $E_m>E$ for $m<m_0$, and $E_m=E$ for $m\ge m_0$.

## 3. Minima in the faces of the circle arrangement

Assume $0\le h<1$ and let $\nu$ be the replacement on $S^2$ from Lemma 1. Its atomic diagonal contribution makes $E=I_h(\nu)$ strictly positive. Since $U_\nu\ge E$, each point $p$ has at least one strictly active atom, with $p\cdot a_j>h$.

The cutoff circles are $\Gamma_j=\{x\in S^2:x\cdot a_j=h\}$. Distinct circles have at most two points in common. When $h=0$, antipodal atoms define the same circle, which we count once. In an open face of the arrangement the active atoms are fixed. If $\eta$ is the restriction of $\nu$ to these atoms, then $U_\nu$ agrees in that face with

$$
P(x)=x^\top A x+b\cdot x+c,\qquad
A=\int yy^\top\,d\eta(y),\quad
b=(1-h)\int y\,d\eta(y),\quad c=-h\eta(S^2).
$$

For a point $p$ in the face, $b\cdot p>0$ because $\eta$ has positive mass and $p\cdot y>h\ge0$ on its support.

**Lemma 2.** Let $k\ge1$ and let $P(x)=x^\top Ax+b\cdot x+c$ with $A$ symmetric. At a local minimum $p$ on the unit sphere $S^k$ with $b\cdot p>0$, the Hessian of $P|_{S^k}$ is positive definite.

**Proof.** The Hessian is positive semidefinite at a local minimum. If it has a null unit tangent $v$, the second derivative along $p\cos t+v\sin t$ gives $v^\top A v-p^\top A p=(b\cdot p)/2$. The average of $P(p\cos t\pm v\sin t)$, minus $P(p)$, is then

$$
(v^\top A v-p^\top A p)\sin^2t+(b\cdot p)(\cos t-1)
=-\tfrac12(b\cdot p)(1-\cos t)^2 .
$$

For small nonzero $t$, the negative average contradicts local minimality. ∎

A quadratic polynomial on $S^k$ has at most $4(k+1)$ strict local minima. To see this, diagonalize $A$ and use the stationary equation $(\lambda I-A)p=b/2$. When $\lambda$ lies off the spectrum, it determines a unique $p$. Clearing the denominators in the equation $|p|^2=1$ gives a nonzero polynomial in $\lambda$ of degree at most $2(k+1)$, with leading term from the squared denominator. At an eigenvalue, the solution set is the intersection of the sphere with an affine translate of the corresponding eigenspace. Each such intersection has at most two points or is positive-dimensional with $P$ constant on it. Only the intersections with at most two points can contribute strict local minima.

By Lemma 2 and the equality of potentials (4), each point of the original support in an open face on $S^2$ is a strict local minimum of the face polynomial. There are at most twelve such points per face.

## 4. Minima on cutoff circles

Removing the intersections from each $\Gamma_j$ leaves open edges. A circle without intersections is counted as one edge. On an edge of $\Gamma_j$, the contributions from the atoms defining that circle vanish, and the other atoms have fixed activity. Choose coordinates so that $q=a_j=(0,0,1)$ and write

$$
x(s)=(r\cos s,r\sin s,h),\qquad
r=\sqrt{1-h^2},\qquad p=x(0),
$$

where $p$ is any point of the edge. The active-branch polynomial $P(x(s))$ is trigonometric of degree at most two. Its $\cos s$ coefficient is

$$
r\int y_1(1-h+2hy_3)\,d\eta(y).
\tag{5}
$$

For a strictly active $y$, $p\cdot y>h$ implies $r y_1>h(1-y_3)\ge0$. If $h>0$, the triangle inequality gives $d_S(q,y)<2\theta<\pi$, so

$$
y_3>2h^2-1,\qquad
1-h+2hy_3>1-3h+4h^3=(1+h)(2h-1)^2\ge0 .
\tag{6}
$$

At $h=0$ the factor $1-h+2hy_3$ equals one. In both cases the integrand in (5) is positive and $\eta$ has positive mass. Therefore $e^{2is}(P(x(s))-E)$ is a nonzero polynomial of degree at most four in $e^{is}$. By (4), the original support contributes at most four points to that edge. The pairwise intersections account for at most $m(m-1)$ further points.

## 5. Support bounds on $S^2$

The first circle makes two faces, and the $j$th distinct circle adds at most $2(j-1)$ for $j\ge2$. The arrangement has at most $2+m(m-1)$ faces and $m[1+2(m-1)]$ open edges. These upper bounds allow tangencies and concurrent intersections. The counts in Sections 3 and 4 give

$$
\# S\le24+21m(m-1)+4m .
\tag{7}
$$

For the bound of order $\tau^2$, apply the same count in each covering cap $C_i$. An atom at distance greater than $\theta$ from $C_i$ contributes zero on a neighborhood of the cap. An atom within distance $\theta$ of $C_i$ comes from a cap whose center is within $3\theta/2$ of the center of $C_i$. The disjoint caps of radius $\theta/8$ around those centers fit inside a cap of radius $13\theta/8<\pi$, since $\theta\le\pi/2$. The area ratio satisfies

$$
\left[\frac{\sin(13\theta/16)}{\sin(\theta/16)}\right]^2\le169,
$$

by $|\sin(ku)|\le k|\sin u|$ for positive integers $k$. At most $M=9\cdot169$ atoms can therefore contribute. Their potential agrees locally with $U_\nu$ near $C_i$. The face and edge counts apply to the arrangement of these atoms at every point in $S\cap C_i$, giving a bound independent of $\tau$. Summing over the cover and using (2) yields $\#S=O(\tau^2)$.

For an $n$-atom minimizer, the diagonal energy is at least $2(1-h)\sum_j w_j^2\ge2(1-h)/n$. The dot product with a fixed direction under uniform surface probability on $S^2$ has density $1/2$ on $[-1,1]$. Its trial energy is

$$
\frac12\int_h^1(1+t)(t-h)\,dt=\frac{(1-h)^2(5+h)}{12}.
$$

Consequently $n\ge24/[(1-h)(5+h)]\ge2\tau^2$. The trial bound $\limsup_{\tau\to\infty}2\tau^4 E\le4\sqrt3/\pi$ of Finster and Schiefeneder [1, §5.2] also gives $\liminf_{\tau\to\infty}n/\tau^2\ge2\pi/\sqrt3$ for any family of minimizers.

## 6. The sharp threshold in the moment regime

The timelike characterization on $S^2$ has a quadratic-moment form [1, §5.1]. Let $-1\le h\le0$, write $n=d+1$, and set $a=\int x\,d\mu(x)$ and $B=\int xx^\top\,d\mu(x)$. Since $Q_h\le k_h$ and $\operatorname{tr}B=1$,

$$
I_h(\mu)\ge\operatorname{tr}(B^2)+(1-h)|a|^2-h\ge\frac1n-h .
$$

The equally weighted cross-polytope on $\{\pm e_i\}_{i=1}^n$ attains the bound. Equality requires and is implied by

$$
a=0,\qquad B=I_n/n,\qquad
x\cdot y\in\{-1\}\cup[h,1]\quad (x,y\in\operatorname{supp}\mu).
$$

The support condition follows because the continuous nonnegative kernel difference has zero integral against $\mu\otimes\mu$. On $S^2$ this is the complete timelikeness of Finster and Schiefeneder, given by $Q_h=k_h$ on support pairs. The moment identities also make the uncut potential $\int Q_h(x\cdot y)\,d\mu(y)$ constant for all $x\in S^d$.

Suppose a support point $p$ has no antipode in the support. With $s=p\cdot y$, one has $s\in[h,1]$, $\int s\,d\mu=0$, and $\int s^2\,d\mu=1/n$. Therefore

$$
0\le\int(1-s)(s-h)\,d\mu(y)=-1/n-h .
$$

For $h>-1/n$ this is impossible, so the support consists of antipodal pairs. At $h=-1/n$, if such a point $p$ exists, equality in the integral gives $p\cdot q=-1/n$ for every other support point $q$. This precludes any antipodal pair, since its two dot products with $p$ cannot both equal $-1/n$. Thus all distinct support points have dot product $-1/n$. There can be at most $n+1$ of them, since the squared norm of the sum of any $m$ such points is $m(1-(m-1)/n)$. Testing the zero first moment in each vertex direction gives weight $1/(n+1)$ at that vertex. This is the uniform regular simplex.

Now suppose that $-1/n\le h\le0$ and that the support consists of antipodal pairs. If $q$ is different from $p$ and $-p$, testing against both $p$ and $-p$ gives $|p\cdot q|\le-h$. This separates the axes and makes the support finite. Let $v_1,\ldots,v_m$ be unit representatives of the axes with Gram matrix $G$. Isotropy implies $m\ge n$. The trace and rank bound, in the form of the Welch inequality [7], gives

$$
\frac{m^2}{n}\le\operatorname{tr}(G^2)\le m+m(m-1)h^2 .
$$

For $-1/n<h\le0$ this forces $m=n$. If $m=n$, the matrix with columns $v_i$ scaled by the square roots of $n$ times their pair masses is orthogonal, by isotropy. Its column norms give pair masses $1/n$. The mean-zero condition splits each pair mass equally.

At $h=-1/n$ the same bounds give $m\le n+1$. If $m=n+1$, both inequalities are equalities. The Gram matrix is $G=(n+1)(I_m-bb^\top)/n$ for a unit vector $b$, and its diagonal gives $|b_i|=1/\sqrt{n+1}$. Orient each axis so that $b_i>0$. The representatives then form a regular simplex. For its $i$th axis, testing isotropy in direction $v_i$ gives pair mass $p_i$ through $p_i+(1-p_i)/n^2=1/n$, hence $p_i=1/(n+1)$. The only linear dependence of the simplex vertices is their sum. The mean-zero condition therefore makes the mass differences on the pairs equal. This gives exactly the convex mixtures of the uniform simplex measure and its antipodal image, which also satisfy the moment and support conditions.

Finally, if $h<-1/n$, center equal masses of normalized surface measure on small caps around the vertices of a regular simplex. The caps can be chosen with every pair in their union having dot product greater than $h$. The cap means are a common scalar multiple of their centers, and the second moment of a cap centered at $v$ is of the form $bI+c vv^\top$, with $b,c$ independent of the center. Averaging over the simplex makes the first moment zero and the second moment $I_n/n$. These probabilities are absolutely continuous minimizers.

This proves the moment part of Theorem 2. On $S^2$, $h=-1/3$ corresponds to $\tau=\sqrt{3/2}$. Together with Sections 3–5 and finite replacement for all $\tau\ge1$, this proves Theorem 1.

## 7. Cutoff contacts and local support geometry

For $0\le h<1$, consider the energy and potential with kernel $K$ given by a polynomial $P$ on $(h,1]$ and zero on $[-1,h]$. Assume that $P$ has degree $L$, with $P(h)=0$ and $P>0$ on $(h,1]$. Write $B_r(p)$ for the open geodesic ball of radius $r$ about $p$. On each cap from Section 2, the kernel $P(x\cdot y)$ is bilinear in the vectors of monomials of degree at most $L$. The finite replacement argument therefore applies with at most $D_{d,L}$ nodes per cap, where $D_{d,L}$ is the dimension of the restrictions of those polynomials to $S^d$. For any original minimizing support $S$, the resulting minimizer $\nu$ satisfies $\operatorname{supp}\nu\subseteq S\subseteq\arg\min U_\nu$.

**Theorem 3.** Suppose that

$$
tP'(t)>(1-t^2)\max\{P''(t),0\}\qquad (h<t\le1).
\tag{8}
$$

Every minimizer has finite support. At each support point $p$ there are $d$ support points $a_j$ with $p\cdot a_j=h$ whose projections onto $T_pS^d$ are linearly independent. Each cap of radius $\theta/4$ contains at most $C_{d,L}$ support points, and the total support size is $O_{d,L}(\theta^{-d})$.

**Proof.** Take the finite replacement $\nu$. Its diagonal contribution makes the minimum energy positive, so at least one atom is strictly active at every point. Suppose the projections of the cutoff atoms at a minimum $p$ of $U_\nu$ fail to span $T_pS^d$. Choose a unit tangent $v$ orthogonal to them and consider $x(t)=p\cos t+v\sin t$. The cutoff atoms have $x(t)\cdot a_j=h\cos t\le h$, so they contribute zero along the curve. For small $|t|$ the other atoms retain their activity signs. For an active atom with $z=p\cdot a_j>h$ we have

$$
\left.\frac{d^2}{dt^2}P(x(t)\cdot a_j)\right|_{t=0}
=P''(z)(v\cdot a_j)^2-zP'(z)
\le(1-z^2)\max\{P''(z),0\}-zP'(z)<0.
$$

The sum has negative second derivative, which is incompatible with a minimum.

The $d$ independent tangent projections give independent ambient normals, so the equations $p\cdot a_j=h$ cut out an affine line in $\mathbb R^{d+1}$. A line has at most two points on the sphere. In a cap of radius $\theta/4$, as in Section 5, the atoms that can be active or at cutoff come from covering caps whose centers are within $3\theta/2$ of the cap center. Disjoint caps of radius $\theta/8$ around those centers lie inside a cap of radius $13\theta/8$. The volume ratio is bounded in terms of $d$ for $\theta\le\pi/2$, so there are at most $M=O_d(D_{d,L})$ relevant atoms. Each test cap thus contains at most $2\binom{M}{d}$ minima. The original support is contained in this minimum set, the cutoff atoms belong to that support, and the covering uses $O_d(\theta^{-d})$ caps. ∎

The linear branch $P(t)=t-h$ satisfies (8) for all $0\le h<1$. For $P(t)=(\alpha+t)(t-h)$ with $\alpha+h>0$, the difference of the two sides in (8) is $4t^2+(\alpha-h)t-2$. It increases strictly for $t\ge h$, and at $t=h$ it is nonnegative if $h(\alpha+h)\ge2(1-h^2)$. In the causal case $\alpha=1$ this gives $h\ge2/3$, the curvature range used by Bäuml et al. to obtain a lightlike neighbor on $S^2$ [4, §5]. The strict inequality in (8) holds on the active branch even at $h=2/3$.

For the causal kernel, the uniform surface probability has energy at most $C_d k_h(1)\theta^d$ when $h\ge0$, by the volume of a cap and the bound $k_h\le k_h(1)$. The diagonal bound $I_h(\mu)\ge k_h(1)/\#\operatorname{supp}\mu$ for a finite minimizing measure combines with Theorem 3 to give $\#\operatorname{supp}\mu=\Theta_d(\tau^d)$ for $h\ge2/3$. On $S^2$, the contact count in the proof gives at most $M(M-1)$ support points per cap, with $M=9\cdot169$ from Section 5.

The circle argument in Sections 3–4 applies to $P(t)=(\alpha+t)(t-h)$ on $S^2$ if $\alpha>h$ and $\alpha\ge3h-4h^3$. The first inequality gives a positive linear coefficient $\alpha-h$. The factor $\alpha-h+2hy_3$ in the analogue of (5) is positive by (6) when $h>0$ and equals $\alpha$ when $h=0$.

A positive cutoff and finite local rank alone also allow continuous minimizers. To see this, let $N(t)$ be the largest size of a spherical code with distinct inner products at most $t$. This nondecreasing integer-valued function is bounded on compact subintervals of $[0,1)$ by cap packing. Pick $0<h_-<h<h_1<1$ in an interval on which $N(t)=N$. Take a kernel equal to zero on $[-1,h]$, rising linearly to one on $[h,h_1]$, and equal to one on $[h_1,1]$. It is constant on pairs within each sufficiently small cap.

For a finite weighted configuration, draw an edge between sites with inner product at most $h_1$. Its clique number is at most $N$. The Motzkin–Straus theorem bounds the ordered edge weight by $1-1/N$ [8]. The kernel dominates the indicator of inner products above $h_1$, so the energy is at least $1/N$. By weak approximation and continuity, the bound holds for all probabilities. Equal masses on small caps centered at a code for $h_-$ attain it, since the kernel equals one on pairs in the same cap and zero on pairs in different caps.

### 7.1. Local mass and a separated selection of atoms

**Proposition 7.1.** Let $d\ge2$ and $2/3\le h<1$. For each fixed $L\ge1$, every ball of radius $L\theta$ contains at most $C_{d,L}$ support points of any minimizer and has mass at most $C_{d,L}\theta^d$. Every open ball of radius $\theta$ contains an atom of mass at least $c_d\theta^d$, and each atom has mass at most $C_d\theta^d$. From the atoms of mass at least $c_d\theta^d$ one can select a $\theta/2$-separated set with covering radius at most $3\theta/2$.

**Proof.** On each covering cap, $k_h(x\cdot y)\ge c k_h(1)$ for an absolute $c>0$. Indeed the distance is at most $\theta/2$, and

$$
\frac{\cos(\theta/2)-h}{1-h}
=\frac{2\cos(\theta/2)+1}{2(1+\cos(\theta/2))}\ge\frac12,\qquad
\frac{1+\cos(\theta/2)}2\ge\frac12 .
$$

Partition the measure among the caps as in Section 2. Cauchy–Schwarz on their masses gives $E\ge c_d k_h(1)\theta^d$. Since $U_\mu\ge E$ and the kernel is bounded by $k_h(1)$, the mass of every open $\theta$-ball is at least $c_d\theta^d$. For any support point $p$, its diagonal contribution in $U_\mu(p)=E$ gives $w_p\le E/k_h(1)\le C_d\theta^d$. For a cap of radius $\theta/4$ that intersects the support, evaluate the potential at a support point in the cap to obtain $\mu(C)\le E/[c k_h(1)]$.

A ball of radius $L\theta$ is covered by $O_{d,L}(1)$ caps of radius $\theta/4$ by volume comparison. Theorem 3 bounds the atom count in each cap, and the preceding estimate bounds its mass. In particular, each $\theta$-ball contains an atom of mass at least a fixed multiple of $\theta^d$. A maximal $\theta/2$-separated set of these atoms lies within $\theta/2$ of every such atom, so its covering radius on $S^d$ is at most $3\theta/2$. ∎

### 7.2. Isolated atoms and directional stiffness

**Proposition 7.2.** Let $d\ge1$, $0<h<1$, and let $\mu$ minimize $I_h$ on $S^d$. Suppose $B_\theta(p)\cap\operatorname{supp}\mu=\{p\}$ for a support point $p$. Define its free cell and cutoff contacts by

$$
F_p=\{x\in S^d:d_S(x,y)\ge\theta\text{ for all }y\in\operatorname{supp}\mu\setminus\{p\}\},
\qquad C(p)=\{y\in\operatorname{supp}\mu:p\cdot y=h\}.
$$

1. The point $p$ is isolated in $F_p$. More generally, a Borel set $F\subseteq S^d$ of positive diameter less than $\theta$ with $\mu(F)>0$ and zero interaction across $F\times(\operatorname{supp}\mu\setminus F)$ contains at least two support points.
2. The unit tangent directions $n_y$ toward the contacts $y\in C(p)$ positively span $T_pS^d$, in the sense that their convex hull has zero in its interior. In particular, $|C(p)|\ge d+1$.

**Proof.** If $q\in F_p$ and $0<d_S(p,q)<\theta$, then $U_\mu(q)=w_p k_h(p\cdot q)<w_p k_h(1)=U_\mu(p)$, contradicting (1). If $F$ as in part 1 contained just one support point $p$, it would lie in $F_p$ and would contain such a $q$.

For part 2, apply Lemma 1 to $\mu$, using the same argument also in dimension one. At $p$ the replacement $\nu$ satisfies $U_\nu(p)=E>0$. Since $p$ is the only point of the original support at distance less than $\theta$, $\nu$ must retain it. The cutoff contacts of $\nu$ at $p$ form a finite subset of $C(p)$. If their directions fail to positively span the tangent space, a separating unit tangent $v$ satisfies $v\cdot n_y\le0$ for all of them. Along $x(t)=p\cos t+v\sin t$ for small $t>0$, every such contact becomes inactive, since

$$
x(t)\cdot y=h\cos t+\sin\theta\,(v\cdot n_y)\sin t<h .
$$

The other external atoms of the finite replacement stay inactive. Thus $U_\nu(x(t))=\nu(\{p\})k_h(\cos t)<U_\nu(p)$, again contradicting (1). The contacts of $\nu$, and hence those of $\mu$, positively span the tangent space. ∎

Now let $\mu$ be any minimizer of $I_h$ with $h\ge2/3$, and take $p\in\operatorname{supp}\mu$. The right derivative $D_p(v)$ along the unit-speed geodesic from $p$ in unit tangent direction $v$ is

$$
D_p(v)=\sum_{p\cdot y>h}w_y Q_h'(p\cdot y)(v\cdot y)
 +(1+h)\sum_{p\cdot y=h}w_y(v\cdot y)_+ .
$$

For fixed $v$, a cutoff atom on this geodesic becomes active for small positive times precisely if $v\cdot y>0$. By (8) the sum of active branches has strictly negative second derivative there. Since $p$ is a minimum of $U_\mu$, this forces $D_p(v)>0$. The derivative is continuous in $v$ on the compact unit tangent sphere, so $m_p=\min_{|v|=1}D_p(v)>0$. Taylor expansion on the active branch and the Lipschitz property of the positive part give a uniform $O(t^2)$ error in the first-order expansion over unit $v$. Thus for $x$ sufficiently close to $p$,

$$
U_\mu(x)-E\ge\tfrac12 m_p\,d_S(x,p).
\tag{9}
$$

To estimate the energy cost of spreading one atom, replace $w_p\delta_p$ by $w_p\sigma$ with $\sigma\in\mathcal P(B_r(p))$. By (9), the linear term of the energy change is at least $w_p m_p\int d_S(x,p)\,d\sigma(x)$. The signed self-energy can be computed with $k_h(x\cdot y)-k_h(1)$, which is $O(d_S(x,y)^2)$ on sufficiently small caps. The triangle inequality bounds the absolute self-energy by $Cw_p^2 r\int d_S(x,p)\,d\sigma(x)$. For sufficiently small $r$ the change is at least $\tfrac12 w_p m_p\int d_S(x,p)\,d\sigma(x)$.

**Proposition 7.3.** In the setting of Proposition 7.1, put $M_\theta=\sup_x\mu(B_\theta(x))$. Let distinct support points $p_1,p_2$ have distance $\delta<\theta$, and let $\gamma:[0,\delta]\to S^d$ be the unit-speed geodesic from $p_1$ to $p_2$. For $f=U_\mu\circ\gamma$,

$$
D_{p_1}(\dot\gamma(0))+D_{p_2}(-\dot\gamma(\delta))
+\sum_{t_k\in(0,\delta)}J_k
=\int_0^\delta\bigl(-f''_{\mathrm{smooth}}(t)\bigr)\,dt
\le(3-h)M_\theta\,\delta.
\tag{10}
$$

The sum is over times of transverse cutoff crossings, with

$$
J_k=\sum_{\gamma(t_k)\cdot a=h} w_a(1+h)|\dot\gamma(t_k)\cdot a|>0 .
$$

In particular, each support point $p$ satisfies

$$
\inf_{y\in\operatorname{supp}\mu\setminus\{p\}}d_S(p,y)
\ge\min\!\left\{\theta,\frac{m_p}{(3-h)M_\theta}\right\}
\ge\min\!\left\{\theta,\frac{m_p}{C_d\theta^d}\right\}.
\tag{11}
$$

**Proof.** On smooth intervals, condition (8) gives for each active term with $z=\gamma(t)\cdot y$

$$
0<-\frac{d^2}{dt^2}k_h(\gamma(t)\cdot y)
=z(2z+1-h)-2(\dot\gamma(t)\cdot y)^2\le3-h .
$$

Summing with the weights bounds $-f''_{\mathrm{smooth}}(t)$ by $(3-h)\mu(B_\theta(\gamma(t)))$. The derivative jump at a transverse crossing of the cutoff is $w_a(1+h)|\dot\gamma(t_k)\cdot a|$. A tangency contributes zero. Integrate the smooth second derivative and add the jumps to obtain $f'(\delta^-)-f'(0^+)$. The endpoint derivatives are $f'(0^+)=D_{p_1}(\dot\gamma(0))$ and $f'(\delta^-)=-D_{p_2}(-\dot\gamma(\delta))$. This gives (10), with every term on the left nonnegative. For (11), apply (10) with $p_1=p$ and use $m_p\le D_p(\dot\gamma(0))$ and Proposition 7.1. ∎

Thus a uniform lower bound $m_p\ge c_0\theta^{d+1}$ gives separation by a constant times $\theta$. For a pair at distance $\delta<\theta$, (10) also bounds the stiffness at both endpoints by $(3-h)M_\theta\delta$.

### 7.3. Clusters in free cells

**Proposition 7.4.** Let $d\ge2$ and $2/3\le h<1$. Let $\mu$ be a minimizer and let $F_K\subset S^d$ be compact, with Euclidean diameter $\delta<2\sin(\theta/2)$. Assume that $F_K$ is at geodesic distance at least $\theta$ from every point of $\operatorname{supp}\mu\setminus F_K$ and that $K=F_K\cap\operatorname{supp}\mu$ is nonempty.

1. Each $p\in K$ has at least $d$ external cutoff contacts. For $p_1,p_2\in K$ at distance $\delta_{12}>0$ and a cutoff contact $a$ of $p_1$, one has $a\cdot\dot\gamma_{12}(0)\le h\tan(\delta_{12}/2)$ along the unit-speed geodesic from $p_1$ to $p_2$.
2. Let $\sigma=\mu|_K/\mu(K)$, with barycenter $\bar x_\sigma$ and variance $\operatorname{Var}(\sigma)=\int|x-\bar x_\sigma|^2\,d\sigma(x)$. Let $c^*$ and $R$ be the center and radius of the smallest enclosing Euclidean ball of $F_K$. Then

   $$
   |\bar x_\sigma-c^*|^2+\int_{F_K}\bigl(R^2-|x-c^*|^2\bigr)\,d\sigma(x)
   =R^2-\operatorname{Var}(\sigma)
   \le\frac{\delta^4}{4(3-h)} .
   \tag{12}
   $$

   In particular, $|\bar x_\sigma-c^*|\le\delta^2/(2\sqrt{3-h})$. If $\delta>0$, then $(R^2-\operatorname{Var}(\sigma))/R^2\le\delta^2/(3-h)$.

**Proof.** Every pair in $F_K$ has dot product greater than $h$, so the $d$ cutoff contacts given by Theorem 3 lie outside $K$. Since $a\cdot p_1=h$ and $a\cdot p_2\le h$,

$$
a\cdot\dot\gamma_{12}(0)\le h\frac{1-\cos\delta_{12}}{\sin\delta_{12}}
=h\tan(\delta_{12}/2).
$$

The cross-interactions of $F_K$ with the rest of the support vanish. Hence $\sigma$ minimizes $I_h$ over $\mathcal P(F_K)$. For $x,y\in F_K$, substitution of $x\cdot y=1-|x-y|^2/2$ into $Q_h$ gives

$$
k_h(x\cdot y)=2(1-h)-\frac{3-h}{2}|x-y|^2+\frac14|x-y|^4 .
$$

The double integral of $|x-y|^2$ against a probability is twice its variance. The smallest enclosing ball has its center in the convex hull of the boundary contact points of $F_K$ [9]. A probability $\sigma^*$ on those points with barycenter $c^*$ has variance $R^2$. The two energies satisfy

$$
\begin{aligned}
I_h(\sigma)&\ge 2(1-h)-(3-h)\operatorname{Var}(\sigma),\\
I_h(\sigma^*)&\le 2(1-h)-(3-h)R^2+\tfrac14\delta^4 .
\end{aligned}
$$

Since $I_h(\sigma)\le I_h(\sigma^*)$, these bounds give the inequality in (12). Expanding about $c^*$ gives the equality in (12), whose left-hand terms are nonnegative. For $\delta>0$, divide by $R^2\ge\delta^2/4$ to obtain the relative estimate. ∎

## 8. Discreteness at and above $h=1/2$

Let $\mu$ be a minimizer with support $S$ and let $\nu=\sum_{j=1}^m w_j\delta_{a_j}$ be the replacement from Lemma 1. The hyperplanes $H_j=\{x:x\cdot a_j=h\}$ divide the sphere into strata on which the signs of all $x\cdot a_j-h$ are fixed. If $I$ is the set of indices with sign zero, the stratum is relatively open in

$$
M_I=S^d\cap\bigcap_{j\in I}H_j.
$$

Let $r=\dim\operatorname{span}\{a_j:j\in I\}$ and $W_I=(\operatorname{span}\{a_j:j\in I\})^\perp$. For a nonempty $M_I$, write $c_I$ for the minimum-norm point of the affine intersection. The intersection has at most two points of the sphere if $r\ge d$, and is a singleton if $|c_I|=1$. In the remaining case it is the round sphere $M_I=c_I+\rho_I S^k$, where $k=d-r$, $\rho_I=\sqrt{1-|c_I|^2}$, and $S^k$ is the unit sphere in $W_I$. For $I\ne\varnothing$ one has $|c_I|\ge h$.

On a stratum $\Omega$, the potential agrees with the quadratic polynomial $P(x)=x^\top Ax+b\cdot x+c_0$ formed from the strictly active atoms, as in Section 3. Write $\eta$ for their restriction of $\nu$. It has positive mass on every stratum, since $U_\nu\ge E>0$.

### 8.1. Faces and strata of codimension one

**Proposition 8.1.** For every $0\le h<1$ and every finite atomic minimizer $\nu$, its potential has at most $4(d+1)$ minimizing points on each open face of the cutoff arrangement and at most $4d$ on each stratum of codimension one.

**Proof.** For $r=0$, the linear term satisfies $b\cdot p=(1-h)\int p\cdot y\,d\eta(y)>0$. Apply Lemma 2 and the spectral count of Section 3.

For $r=1$, choose any $j_0\in I$ and write $x=ha_{j_0}+\rho_I u$, with $\rho_I=\sqrt{1-h^2}$ and $u\in S^{d-1}\subset a_{j_0}^\perp$. The restriction of $P$ in the coordinate $u$ has linear term $\widetilde b=\rho_I\operatorname{proj}_{a_{j_0}^\perp}(2hAa_{j_0}+b)$. At $p=ha_{j_0}+\rho_I u$,

$$
\widetilde b\cdot u
=\int\bigl(1-h+2h(y\cdot a_{j_0})\bigr)\bigl(p\cdot y-h(y\cdot a_{j_0})\bigr)\,d\eta(y).
$$

For a strictly active $y$ the second factor is positive since $p\cdot y>h$. The first factor is positive by (6) for $h>0$ and equals one for $h=0$. Lemma 2 and the spectral count on $S^{d-1}$ give at most $4d$ minima. ∎

### 8.2. Excluding circles of minima

**Lemma 8.2.** Suppose $1\le r\le d-1$ and that a stratum $\Omega\subset M_I=c_I+\rho_I S^k$ contains more than $4(k+1)$ minima of $U_\nu$. There is a circle in $M_I$ on which $P$ is constant, passing through one such minimum $p$. Its parametrization is

$$
p=c'+\rho u_0,\qquad
C=\{c'+\rho(u_0\cos\varphi+v_0\sin\varphi):0\le\varphi<2\pi\},
$$

where $u_0,v_0\in W_I$ are orthonormal and perpendicular to $c'$, and $c=|c'|\in[h,1)$, $\rho=\sqrt{1-c^2}>0$. For $j\in I$, one has $c'\cdot a_j=h$.

**Proof.** Use $x=c_I+\rho_I u$ to restrict $P$ to a quadratic $\widetilde P(u)=u^\top\widetilde A u+\widetilde b\cdot u+\widetilde c$ on $S^k\subset W_I$. As in Section 3, critical points with multiplier off the spectrum and the zero-dimensional intersections at eigenvalues contribute at most $4(k+1)$ points in total. Some minimum $p=c_I+\rho_I u_p$ therefore lies in a positive-dimensional intersection $S^k\cap(u_p+V)$, with $V=\ker(\widetilde A-\lambda I)$ for a stationary multiplier $\lambda$. The stationary equation implies $\widetilde b\perp V$, so $\widetilde P$ is constant on that intersection.

Write $u_p=u_\parallel+u_V$ with $u_V\in V$ and $u_\parallel\perp V$. The intersection has positive dimension, so $u_V\ne0$ and $\dim V\ge2$. Set $c'=c_I+\rho_I u_\parallel$, $\rho=\rho_I|u_V|$, and $u_0=u_V/|u_V|$. Choose a unit vector $v_0\in V$ perpendicular to $u_0$. Then $c'\cdot a_j=h$ for $j\in I$, so $|c'|\ge h$. The resulting circle is contained in the affine image of $S^k\cap(u_p+V)$. ∎

**Proof of Theorem 2, part 2.** Theorem 3 covers $h\ge2/3$. For $1/2\le h\le2/3$, the angle $\theta$ lies in $[\arccos(2/3),\pi/3]$. Lemma 1 then gives $m=O_d(1)$, and the number of sign patterns is at most $3^m$. A uniform bound on minima per stratum gives a uniform bound on $\#S$ on this parameter interval. The lower bound of order $\tau^d$ follows from the diagonal estimate and uniform trial measure in Section 7.

By Proposition 8.1 it suffices to treat strata of codimension at least two and positive dimension. If such a stratum contains more than $4(k+1)$ minima, take $p,c',\rho,u_0,v_0$ from Lemma 8.2 and put $\widehat c'=c'/c$. For each active atom $y$, define

$$
z_0=y\cdot\widehat c',\qquad s=y\cdot u_0,\qquad q=y\cdot v_0,\qquad
z=y\cdot p=cz_0+\rho s>h .
$$

These coordinates satisfy $z_0^2+s^2+q^2\le1$. Constancy of $P$ on the circle makes the $\cos\varphi$ and $\cos 2\varphi$ coefficients vanish, giving

$$
\int(s^2-q^2)\,d\eta(y)=0,\qquad
\int(2cz_0+1-h)s\,d\eta(y)=0 .
\tag{13}
$$

Now take the unit tangent $w'=-\rho\widehat c'+cu_0$ at $p$. For each cutoff atom $a_j$ with $j\in I$, one has $w'\cdot a_j=-\rho h/c<0$. Along $p\cos t+w'\sin t$ for small positive $t$, these atoms become inactive and the other activity signs stay fixed. At the minimum $p$ this forces $\nabla P(p)\cdot w'\ge0$. Expanding the derivative and using (13) gives

$$
0\le\rho^{-1}\nabla P(p)\cdot w'=\int L(z_0,s,q)\,d\eta(y),\qquad
L(z_0,s,q)=c(s^2+q^2-2z_0^2)-(1-h)z_0-2\rho z_0s .
\tag{14}
$$

The contradiction comes from a square completion after adding multiples of the two vanishing integrals. Put

$$
\begin{gathered}
w=\frac{8\rho}{7c+2},\qquad t=\frac{3w^2}{2-w^2},\qquad K=\frac{6c}{2-w^2},\qquad
\alpha=-ct,\qquad \beta=\frac{\rho}{c}-\frac{6w}{2-w^2},\\
\Delta=\rho-cw=\rho\frac{2-c}{7c+2},\qquad U=z_0+ws,\qquad
P_z=\frac{(1-h)(w+\beta)}{\Delta},\qquad P_U=-\frac{(1-h)(\rho+c\beta)}{\Delta}.
\end{gathered}
$$

For $1/2\le c<1$, we have $2-w^2=N(c)/(7c+2)^2>0$, with $N(c)=162c^2+56c-56$. In particular, $K>0$, $c-\alpha=c(1+t)>0$, and $\Delta>0$. The identity verified in Appendix C.1 is

$$
\begin{aligned}
L+\alpha(s^2-q^2)+\beta(2cz_0+1-h)s
={}&-(c-\alpha)(1-z_0^2-s^2-q^2)
-K\left(U-\frac{P_U}{2K}\right)^2\\
&+c(1+t)+\frac{P_U^2}{4K}+P_zz .
\end{aligned}
\tag{15}
$$

The sign of the last line can be checked with rational polynomials. With

$$
\begin{aligned}
N_1(c)&=68+28c-15c^2,\\
\nu_1(c)&=78c^3-180c^2-920c-112,\qquad
\nu_u(c)=2N(c)-48c(7c+2),
\end{aligned}
$$

the definitions give

$$
P_z=\frac{(1-h)\nu_1(c)}{c(2-c)N(c)},\qquad
c(1+t)+\frac{P_U^2}{4K}+P_zh=\frac{F(c,h)}{24c(2-c)^2N(c)},
$$

where

$$
F(c,h)=48c^2(2-c)^2N_1(c)+(1-h)^2\nu_u(c)^2
       +24h(1-h)(2-c)\nu_1(c).
$$

The Bernstein coefficients in Appendix C.2 give $\nu_1(c)<0$ on $[1/2,1]$, so $P_z<0$. For fixed $c$, $F$ is strictly convex in $h$ because its quadratic coefficient is $\nu_u(c)^2-24(2-c)\nu_1(c)>0$. The same table gives $F(c,h)<0$ at the endpoints of the admissible interval $1/2\le h\le\min(c,2/3)$ whenever $c<1$. Convexity gives $F(c,h)<0$ throughout this interval. Since $z>h$ and $P_z<0$, the last line of (15) is strictly negative. The first two terms on its right are nonpositive. Integrating (15) against $\eta$ and using (13) now contradicts (14). ∎

### 8.3. A local example below $h=1/2$

**Proposition 8.3.** For every $d\ge3$ and $0<h<1/2$, a probability supported on $d+2$ atoms can have a circle of local minima on the intersection of $d-1$ cutoff hyperplanes with $S^d$. At each point of the circle, the right derivative in every unit tangent direction normal to the circle is strictly positive.

**Proof.** Since $1-3h^2-(1-h)h=(1-2h)(1+h)>0$, choose $\beta<\theta$ sufficiently close to $\theta$ that $1-3\cos^2\beta-(1-h)\cos\beta>0$. Choose $0<\gamma<\theta-\beta$ so small that $\cos\gamma(1-3\cos^2\beta)-(1-h)\cos\beta>0$. Set $c=\cos\gamma$, $\rho=\sin\gamma$, and $\alpha=\arccos(h/c)$. Let $u_1,\ldots,u_{d-1}$ be the unit vertices of a regular simplex in $\mathbb R^{d-2}$. Use the atoms

$$
\begin{aligned}
a_j&=(\cos\alpha,\sin\alpha\,u_j,0,0), &1\le j\le d-1,\\
y_k&=(\cos\beta,0,\ldots,0,\sin\beta\cos(2\pi k/3),\sin\beta\sin(2\pi k/3)), &k=0,1,2 ,
\end{aligned}
$$

with weights $(1-\varepsilon)/(d-1)$ for each $a_j$ and $\varepsilon/3$ for each $y_k$. The cutoff equations for the $a_j$ give the circle

$$
M_I=\{(c,0,\ldots,0,\rho\cos\varphi,\rho\sin\varphi):0\le\varphi<2\pi\}.
$$

On $M_I$ all three $y_k$ are strictly active, since their dot products with points of the circle are at least $\cos(\beta+\gamma)>h$. The first and second moments of the three $y_k$ in the last two coordinates make their combined active quadratic invariant under rotations of these coordinates. It follows that the potential is constant on the circle. The three atoms remain active in a neighborhood of the circle, where this same rotation invariance holds for the potential.

It suffices to compute the transverse derivatives at $p=(c,0,\ldots,0,\rho,0)$. A unit vector in $T_pS^d$ perpendicular to the tangent of the circle is $v=(0,v_\perp,0,0)+\lambda w'$, with $w'=(-\rho,0,\ldots,0,c,0)$ and $|v_\perp|^2+\lambda^2=1$. The active polynomial has derivative zero in the $v_\perp$ directions and $\nabla P(p)\cdot w'=\varepsilon\kappa_0$, where

$$
\kappa_0=\sin\gamma\big[\cos\gamma(1-3\cos^2\beta)-(1-h)\cos\beta\big]>0 .
$$

The right derivative of the full potential is therefore

$$
D_p(v)=\lambda\varepsilon\kappa_0+
\frac{(1-\varepsilon)(1+h)}{d-1}\sum_{j=1}^{d-1}
   \bigl(\sin\alpha\,v_\perp\cdot u_j-\lambda\rho\cos\alpha\bigr)_+ .
$$

If $\lambda>0$, the first term gives strict positivity. For $\lambda\le0$, the maximum of the positive parts has a positive minimum on the compact half-sphere of such $(v_\perp,\lambda)$. Indeed, the $u_j$ positively span their space and $-\lambda\rho\cos\alpha>0$ if $\lambda<0$. Taking $\varepsilon>0$ sufficiently small gives $D_p(v)>0$ on this half-sphere as well. The first-order expansion is uniform on the unit normal directions along the compact circle. Every sufficiently close point outside the circle lies on a short normal geodesic from the circle, so has strictly larger potential. The construction has $U_\nu(-e_1)=0<U_\nu|_{M_I}$. ∎

## 9. Discussion

Local moment constraints and finite rank also enter support theorems for spherical energies [10, 11]. Local variations constrain the geometry of minimizing supports for mildly repulsive interactions [12]. In the causal action, the change from the zero branch to the active quadratic gives explicit contact conditions. Those conditions bound the number of nearby atoms and control the geometry of a cluster in a free cell.

For $d\ge3$, finiteness for $0<h<1/2$ remains open. Proposition 8.3 gives local minima along a circle in this interval. A minimizing measure also imposes conditions across its entire support, including positive semidefiniteness of the kernel matrix on finite subsets of the support [4, §3].

The local mass estimates of Proposition 7.1 apply in the short-range limit. Zhang uses these estimates to study triangular order in rescaled views of the $S^2$ minimizers [13, Theorem 6]. On $S^2$ the leading constant in the total support size is still open, as is the question of whether distinct atoms can approach each other at distances $o(\theta)$ as $\tau\to\infty$. Appendix B gives such loss of separation in the short-range circle and flat torus models and in limits toward special cutoffs on the sphere.

## Appendix A. Sharp transport stability at the icosahedral parameter

Böröczky et al. bound the displacement of a twelve-point spherical code from a regular icosahedron in terms of its separation deficit [14]. For arbitrary probability measures, a change of weights also contributes to the transport distance.

**Proposition A.1.** Let $h=a=1/\sqrt5$ on $S^2$. The minimizers are the uniform icosahedral measures. Denote this set by $\mathcal M$ and their common energy by $E$. There is a constant $c>0$ such that every $\mu\in\mathcal P(S^2)$ satisfies

$$
I_a(\mu)-E\ge c\,d_{W_2}(\mu,\mathcal M)^4,\qquad
d_{W_2}(\mu,\mathcal M)=\inf_{\nu\in\mathcal M}W_2(\mu,\nu),
\tag{16}
$$

where $W_2$ uses geodesic distance. The exponent four is optimal even in a neighborhood of a uniform icosahedral measure.

**Proof.** In the present normalization, the polynomial minorant of Bilyk et al. [5, Proposition 7.2] is

$$
f(t)=\frac{(1+t)(t+a)^2(t-a)}{(1+a)^2}.
$$

Its constant Legendre coefficient is $k_a(1)/12$, and the other coefficients, in degrees one through four, are positive. The positive-definite spherical expansion gives $I_f(\mu)\ge k_a(1)/12$ [15], where $I_f$ is the energy with kernel $f$. The uniform icosahedral measure attains this lower bound for $I_a$ because its off-diagonal inner products are $-1$ and $\pm a$. In particular, $E=k_a(1)/12$. The defect $D(t)=k_a(t)-f(t)$ has zeros precisely at $\{-1,-a,a,1\}$. From the factors of $D$ on either side of $a$ it follows that $D(t)\ge c_s(t-s)^2$ near each zero $s$, and that $D(t)\ge c_1(1-t)$ near $1$. For $g=I_a(\mu)-E$ we then have $\iint D(x\cdot y)\,d\mu(x)\,d\mu(y)\le g$.

For a minimizer, continuity makes $D$ vanish on all support pairs. Projectors $uu^\top$ onto the distinct support axes have Gram matrix, for the trace inner product, with diagonal one and off-diagonal $a^2$. These projectors are linearly independent in the space of symmetric $3\times3$ matrices, so there are at most six axes and twelve points. The off-diagonal energy vanishes, and $E=k_a(1)/12$ forces twelve equal masses. The support is therefore antipodal. Fix one vertex $u$, and on each of the other five axes choose the representative with inner product $a$ with $u$. Project the five representatives onto $u^\perp$ and normalize. Their pairwise inner products are

$$
\frac{\pm a-a^2}{1-a^2}=\frac{-1\pm\sqrt5}{4},
$$

the cosines of $2\pi/5$ and $4\pi/5$. Relative to any one of them, the other four directions must have angles $\pm2\pi/5$ and $\pm4\pi/5$, so they form a regular pentagon. Together with their antipodes and the pair $\pm u$, these points give the regular icosahedron up to an orthogonal transformation.

For the estimate, fix a minimizing measure $\nu=12^{-1}\sum_{i=1}^{12}\delta_{u_i}$. Choose disjoint open caps $C_i$ about its vertices so small that the dot products on $C_i\times C_j$ lie in the corresponding defect neighborhoods. If $\mu$ is weakly close to $\nu$, the cap masses $w_i$ are bounded below. On the compact complement of the caps, $\sum_iD(x\cdot u_i)$ has a positive minimum, since a zero there would give a seventh axis with the same equiangular Gram condition. The lower bound persists when each $u_i$ varies in a smaller cap, and these smaller caps also have masses bounded below near $\nu$. Integrating the defect between the smaller caps and the exterior thus bounds the exterior mass by $O(g)$.

Put $z_i=w_i^{-1}\int_{C_i}x\,d\mu(x)$. On $C_i\times C_i$ the linear defect bound at $1$ gives $1-|z_i|^2=O(g)$. On $C_i\times C_j$, Jensen's inequality with the quadratic defect bound gives $|z_i\cdot z_j-u_i\cdot u_j|=O(\sqrt g)$. Map three independent vertices $u_i$ to the corresponding $z_i$ by a linear map $T$. The Gram estimate gives $T^\top T=I+O(\sqrt g)$. For small $g$ the orthogonal factor $R$ in its polar decomposition satisfies $T-R=O(\sqrt g)$. Inner products with the three basis vectors then give $|z_i-Ru_i|=O(\sqrt g)$ for every $i$.

The same-cap energies give $I_a(\mu)\ge k_a(1)\sum_iw_i^2-O(g)$ by Lipschitz continuity of $k_a$ and the cap variance bound. Since $\sum_i w_i=1-O(g)$, it follows that $\sum_i(w_i-1/12)^2=O(g)$. Moving the cap masses to $Ru_i$ and the exterior mass to one of the vertices costs $O(g)$ in squared transport distance. Indeed,

$$
\int_{C_i}|x-Ru_i|^2\,d\mu(x)
=w_i\bigl(1-|z_i|^2+|z_i-Ru_i|^2\bigr),
$$

and $d_S(x,y)\le(\pi/2)|x-y|$. Redistributing the masses to equal weights costs $O(\sqrt g)$, since their total imbalance has that order and the sphere has bounded diameter. The transport triangle inequality yields $d_{W_2}(\mu,\mathcal M)^2=O(\sqrt g)$ near $\nu$. A finite weak cover of $\mathcal M$ makes the constants uniform there. On its compact complement the energy gap is bounded away from zero, and all transport distances are at most $\pi$.

For sharpness, move mass $\varepsilon$ between two vertices of a uniform icosahedral measure. The new measure $\mu_\varepsilon$ has gap $2k_a(1)\varepsilon^2$. Fix $0<r<\arccos(a)/2$. Every minimizer has mass at most $1/12$ in the ball of radius $r$ about the vertex receiving the additional mass. Any coupling to a minimizer must therefore carry at least $\varepsilon$ mass from that vertex through a distance at least $r$. Hence $d_{W_2}(\mu_\varepsilon,\mathcal M)^2\ge r^2\varepsilon$, which rules out a smaller exponent. ∎

## Appendix B. Splitting and failure of uniform separation

Local support bounds can hold even when the distance between neighboring atoms becomes small relative to the interaction range. We use the same splitting argument for the circle, flat tori, and special cutoffs on the sphere. For a support $S$ with at least two points write $\operatorname{sep}(S)=\inf\{d(x,y):x,y\in S,\ x\ne y\}$, using the distance of the underlying space.

**Lemma B.1.** Let $d\ge1$. Write $E(h)$ for the minimum of $I_h$ and $\mathcal M(h)$ for its minimizing measures on $S^d$. Suppose at $h_*\in[0,1)$ that $E(h_*)=k_{h_*}(1)/N_*$, with $N_*\ge2$, and that every minimizer $\mu_*$ has $N_*$ support points and satisfies $\arg\min U_{\mu_*}=\operatorname{supp}\mu_*$. For every $h>h_*$, every minimizer has at least $N_*+1$ support points, and

$$
\lim_{h\downarrow h_*}\sup_{\mu\in\mathcal M(h)}
\operatorname{sep}(\operatorname{supp}\mu)=0 .
$$

**Proof.** Equality in the diagonal estimate at $h_*$ gives equal weights and zero off-diagonal interactions. At $h>h_*$ the distinct sites thus have inner products strictly below $h$. Split one atom into two equally weighted sites near it, keeping their interactions with the other sites zero. This yields energy strictly below $k_h(1)/N_*$, as $k_h(\cos r)<k_h(1)$ for nonzero small distances $r$. The diagonal estimate excludes any minimizer with at most $N_*$ sites.

If the separation limit failed, there would be $h_j\downarrow h_*$ and minimizers $\mu_j$ with separation at least $\delta_0>0$. Pass to a weak limit $\mu_*$ along a subsequence. Uniform kernel convergence gives $E(h_j)\to E(h_*)$ and $\mu_*\in\mathcal M(h_*)$. Also $U_{\mu_j}$ converges uniformly to $U_{\mu_*}$ by uniform continuity of the limiting kernel on the compact product. On the complement of the $\delta_0/3$-balls about the support of $\mu_*$, the limiting potential is strictly above $E(h_*)$. The variational condition (1) puts all the support of $\mu_j$ in those $N_*$ balls for sufficiently large $j$. Two points must then lie in the same ball, contradicting the separation bound. ∎

**Example.** At $h=0$ the cross-polytope on $S^d$ has energy $k_0(1)/(2d+2)$ and is the unique minimizer up to rotation by Theorem 2. In its coordinate axes its potential is $(1+\|x\|_1)/(2d+2)$, which is minimized precisely at the vertices. Lemma B.1 therefore gives splitting as $h\downarrow0$ in every $d\ge2$.

**Lemma B.2.** Let $d\ge1$ and let $v_0,\ldots,v_d\in S^d$ be the vertices of a regular spherical simplex, with $v_i\cdot v_j=h\in[0,1)$ for $i\ne j$. For any nonvertex point $x$ in the spherical simplex,

$$
\sum_{i=0}^d k_h(x\cdot v_i)>k_h(1).
$$

**Proof.** Write $x=\sum_i\lambda_i v_i$ with $\lambda_i\ge0$ and set $\Lambda=\sum_i\lambda_i$. The identity $1=(1-h)\sum_i\lambda_i^2+h\Lambda^2$ gives $\Lambda>1$ away from the vertices. Then $x\cdot v_j=(1-h)\lambda_j+h\Lambda\ge h$, so every term uses the quadratic branch. Set $V=\sum_i v_i$ and $u=x\cdot V/|V|$. The matrix $\sum_i v_i v_i^\top$ has eigenvalue $1+dh$ on $V$ and $1-h$ on $V^\perp$. Consequently

$$
\sum_{i=0}^d Q_h(x\cdot v_i)=(1-h)+(d+1)hu^2+(1-h)|V|u-(d+1)h .
$$

This is strictly increasing in $u\ge0$. Since $u=(1+dh)\Lambda/|V|$ and the sum equals $k_h(1)$ at a vertex, the inequality follows. ∎

**Proposition B.3.** Short-range separation can fail on the circle and on a flat hexagonal torus in the following senses.

1. On $S^1$, set $h_m=\cos(2\pi/m)$ for integers $m\ge8$. At $h_m$ the uniform regular $m$-gon is the unique minimizer up to rotation, and

   $$
   \lim_{h\downarrow h_m}\sup_{\mu\in\mathcal M(h)}
   \frac{\operatorname{sep}(\operatorname{supp}\mu)}{\arccos h}=0 .
   $$

2. Let $\Lambda_\triangle=\mathbb Z(1,0)+\mathbb Z(1/2,\sqrt3/2)$ and let $\mathcal M_{\mathbb T^2}(\theta)$ be the minimizing probabilities on $\mathbb T^2=\mathbb R^2/\Lambda_\triangle$ for the kernel $W_1(d_{\mathbb T^2}(x,y)/\theta)$, where $W_1(r)=(1-r^2)_+$. For every integer $M\ge3$,

   $$
   \lim_{\eta\downarrow0}\sup_{\mu\in\mathcal M_{\mathbb T^2}(1/M-\eta)}
   \frac{\operatorname{sep}(\operatorname{supp}\mu)}{1/M-\eta}=0 .
   $$

**Proof.** For the circle, an explicit chain formula of Finster and Schiefeneder [1, Theorem 4.4] already gives short-range loss of separation. We prove part 1 from the splitting lemma. For $h\ge2/3$, $k_h(\cos\varphi)$ has strictly negative second derivative on $0<\varphi<\theta$ by (8). It lies above the tent $k_h(1)(1-|\varphi|/\theta)_+$, with equality at zero and outside the open interaction range. At $\theta_m=2\pi/m$ the tent factor is a normalized self-convolution of the indicator of $[-\theta_m/2,\theta_m/2]$. Its Fourier coefficients are $m^{-1}\operatorname{sinc}^2(\pi k/m)\ge0$, with $\operatorname{sinc}u=\sin(u)/u$ and $\operatorname{sinc}0=1$. Thus $I_{h_m}\ge k_{h_m}(1)/m$, attained by the regular $m$-gon. Equality requires zero defect from the tent on all support pairs, so distinct support points are at least $\theta_m$ apart. At most $m$ such points fit on the circle, and the diagonal bound forces exactly $m$ equal weights. The gaps around the circle must all equal $\theta_m$. Lemma B.2 on the arcs of this polygon shows that the potential is minimized precisely at its vertices, so Lemma B.1 applies.

For part 2, rescale lengths by $M$ at $\theta=1/M$. The torus is then $\mathbb R^2/(M\Lambda_\triangle)$ of area $M^2b$, where $b=\sqrt3/2$. Its injectivity radius is $M/2>1$, so the torus-distance kernel agrees with the periodization of the planar range-one kernel. The periodic equality statement in Zhang's Tammes preprint [13, Theorem 5] gives minimum energy $b/(M^2b)=1/M^2$ for mass one in a cell, and every minimizer is uniform on an isometric unit triangular lattice modulo the periods. Each has $M^2$ sites. For a point $x$ in a unit equilateral triangle with vertices $p_1,p_2,p_3$ and centroid $c$, the vertex contributions sum to $2-3|x-c|^2$. This is strictly greater than one away from the vertices, so the minimum set of the potential is precisely the lattice quotient. For $\theta<1/M$, the sites are at distances strictly greater than the range. Splitting one site into a sufficiently close pair yields energy strictly below $1/M^2$. The diagonal bound now forces at least $M^2+1$ support points. The same compactness argument as in Lemma B.1 proves the limit in part 2. ∎

Letting $m$ and $M$ tend to infinity gives examples with $\theta\to0$ on both spaces.

**Proposition B.4.** For the cutoffs $h_*$ specified below,

$$
\lim_{h\downarrow h_*}\sup_{\mu\in\mathcal M(h)}
\operatorname{sep}(\operatorname{supp}\mu)=0 .
$$

1. On $S^2$, $h_*=1/\sqrt5$.
2. On $S^3$, $h_*=h_{120}=(1+\sqrt5)/4>2/3$, or $\tau=1+\sqrt5$. At this cutoff the uniform $600$-cell measure is the unique minimizer up to orthogonal transformations.

**Proof.** For part 1, Appendix A gives uniqueness up to orthogonal transformations and energy $k_{h_*}(1)/12$. The radial projections of the icosahedral faces give a triangulation by regular spherical triangles. Lemma B.2 shows that the potential is strictly above its minimum off the vertices, and Lemma B.1 applies.

For part 2, put $\phi=(1+\sqrt5)/2$ and $h=\phi/2$. The $600$-cell has $120$ vertices with distinct-site inner products in the set

$$
\mathcal S=\{-1,-\phi/2,-1/2,-1/(2\phi),0,1/(2\phi),1/2,\phi/2\}.
$$

In the linear-programming framework of Delsarte, Goethals, and Seidel [16], Andreev's sharp code bound at this angle uses a degree-$17$ polynomial [17]. For the causal energy we use the harmonic vanishing property recorded by Cohn and Kumar [18, §7]. On $S^3$ the zonal polynomials of degree $k$ are proportional to the Chebyshev polynomials $U_k$ of the second kind. The uniform $600$-cell makes the double integral of $U_k(x\cdot y)$ vanish in degrees $1,\ldots,11$ and $13,\ldots,19$.

Define

$$
\begin{aligned}
P_{12}(t)&=t^2\left(t^2-\tfrac14\right)^2
               \left(t^2-\tfrac{1}{4\phi^2}\right)^2\left(t+\tfrac\phi2\right)^2,\\
q(t)&=-\frac{55421}{450}+\frac{3053}{50}\sqrt5
      +\left(\frac{20983}{150}-\frac{10183}{150}\sqrt5\right)t
      -\frac{64}{5}t^2+12t^3,\\
f(t)&=(1+t)(t-h)P_{12}(t)q(t).
\end{aligned}
$$

Then $f(s)=0$ for $s\in\mathcal S$ and $f(1)=k_h(1)$. The certificate in Appendix C.3 gives $q>0$ on $[-1,1]$ and $(1-P_{12}q)/(1-t)>0$ on $[h,1]$, using the polynomial value at $t=1$. Hence $f\le k_h$ with equality precisely on $\mathcal S\cup\{1\}$. In $f=\sum_{k=0}^{17}c_k U_k$ it also gives $c_0=k_h(1)/120$, $c_{12}=0$, and all other coefficients positive.

The positive-definite expansion yields $I_h(\mu)\ge I_f(\mu)\ge c_0$ [15]. The uniform $600$-cell attains equality in the harmonic bound and at the kernel contacts. For any minimizing measure, every support pair has inner product in $\mathcal S\cup\{1\}$. The support is a finite code of separation at least $\arccos h=\pi/5$. If there are $N$ sites, applying the same lower bound to uniform weights on those sites gives $k_h(1)/N\ge k_h(1)/120$. The diagonal estimate for the original weights gives $N\ge120$ and then forces equal weights. Since $c_1,\ldots,c_{11}>0$, equality in the harmonic bound forces the corresponding harmonic energies to vanish. By the spherical harmonic addition formula these energies are positive multiples of sums of squares of harmonic means. Thus the uniform support is a spherical $11$-design on $S^3$, and the uniqueness theorem of Boyvalenkov and Danev [19] identifies it as the $600$-cell. Radial projection of its tetrahedral facets tiles $S^3$ by regular spherical tetrahedra. Lemmas B.2 and B.1 now give the separation limit. ∎

## Appendix C. Algebraic certificates

### C.1. The square completion in (15)

Add $(c-\alpha)(1-z_0^2-s^2-q^2)$ to the left-hand side of (15). This cancels $q^2$ and gives constant term $c-\alpha=c(1+t)$. The quadratic terms in $(z_0,s)$ are

$$
(\alpha-3c)z_0^2+2(c\beta-\rho)z_0s+2\alpha s^2
=-K(z_0+ws)^2=-KU^2,
$$

since $\alpha-3c=-K$, $c\beta-\rho=-Kw$, and $2\alpha=-Kw^2$. Solving $z=cz_0+\rho s$ and $U=z_0+ws$ gives $z_0=(\rho U-wz)/\Delta$ and $s=(z-cU)/\Delta$. The linear terms are therefore

$$
-(1-h)z_0+\beta(1-h)s=P_zz+P_UU .
$$

Completing the square in $U$ gives (15).

### C.2. Bernstein coefficients for the sign of $F$

For a polynomial $p$ of degree $n$ on $[L,R]$, write $p(L+(R-L)u)=\sum_{j=0}^n d_j u^j$. Its Bernstein coefficients on the interval are

$$
B_i=\sum_{j=0}^i d_j\frac{\binom i j}{\binom n j},
\qquad
p(L+(R-L)u)=\sum_{i=0}^n B_i\binom n i u^i(1-u)^{n-i}.
$$

Positive coefficients imply strict positivity throughout the closed interval. In the third row below, the quotient is evaluated as a polynomial.

| Polynomial | Interval | Degree | Bernstein coefficients |
| :--- | :---: | :---: | :--- |
| $N(c)$ | $[1/2,1]$ | $2$ | $\frac{25}{2},\;67,\;162$ |
| $-\nu_1(c)$ | $[1/2,1]$ | $3$ | $\frac{2429}{4},\;\frac{4685}{6},\;\frac{2879}{3},\;1134$ |
| $-F(c,1/2)/(1-c)$ | $[1/2,1]$ | $5$ | $\frac{1961}{2},\;\frac{5842}{5},\;\frac{6006}{5},\;1120,\;\frac{4936}{5},\;864$ |
| $-F(c,c)$ | $[1/2,2/3]$ | $6$ | $\frac{1961}{4},\;\frac{29057}{36},\;\frac{15773}{15},\;\frac{32960}{27},\;\frac{1595264}{1215},\;\frac{35840}{27},\;\frac{102400}{81}$ |
| $-F(c,2/3)$ | $[2/3,1]$ | $6$ | $\frac{102400}{81},\;\frac{286720}{243},\;\frac{1326592}{1215},\;\frac{136448}{135},\;\frac{1147088}{1215},\;\frac{24176}{27},\;864$ |

### C.3. Sign certificate for the $600$-cell minorant

Use $h$, $P_{12}$, $q$, and $f$ from Proposition B.4. Substitution gives $P_{12}(1)q(1)=1$, so $R(t)=(1-P_{12}(t)q(t))/(1-t)$ is a polynomial of degree $14$. If $f(t)=\sum_j a_jt^j$, the recurrence for $U_k$ gives the Chebyshev coefficients as

$$
c_k=\sum_{j=0}^{\lfloor(17-k)/2\rfloor}
\frac{a_{k+2j}}{2^{k+2j}}\left[\binom{k+2j}{j}-\binom{k+2j}{j-1}\right],
$$

with $\binom n{-1}=0$. This gives $c_0=(3-\sqrt5)/240=k_h(1)/120$ and $c_{12}=0$.

For the remaining Chebyshev coefficients and the Bernstein coefficients, the following bounds are strict for every index in the indicated range.

| Coefficient | Index or interval | Rational lower bound |
| :--- | :--- | :--- |
| $c_k$ | $0\le k\le17$, $k\ne12$ | $11/10^6$ |
| $B_i(q)$ | $[-1,1]$, $0\le i\le3$ | $489/10^3$ |
| $B_i(R)$ | $[h,1]$, $0\le i\le14$ | $4449/10^3$ |

To reproduce the bounds, use the formula in Appendix C.2 for the two Bernstein expansions. Each coefficient is of the form $A+B\sqrt5$ with rational $A,B$. Bound it from below by substituting the left endpoint when $B\ge0$ and the right endpoint when $B<0$ in the interval

$$
\frac{2236067977499789696}{10^{18}}<\sqrt5<
\frac{2236067977499789697}{10^{18}} .
$$

The interval follows by squaring its endpoints. All the comparisons in the table then use rational arithmetic.

## Data and code availability

Appendix C gives the coefficients, transformations, and rational bounds needed to reproduce the algebraic checks.

## Use of generative AI

Generative AI tools, including OpenAI Codex, assisted with the literature search, development and review of proofs, preparation of the manuscript, and computational checks. The author takes full responsibility for the final manuscript, including the mathematical statements and proofs, computational results, and references.

## References

1. Finster, F., Schiefeneder, D. On the support of minimizers of causal variational principles. *Arch. Ration. Mech. Anal.* **210**, 321–364 (2013). [doi:10.1007/s00205-013-0649-1](https://doi.org/10.1007/s00205-013-0649-1). [Revised preprint](https://arxiv.org/abs/1012.1589v4).

2. Finster, F. Causal variational principles on measure spaces. *J. Reine Angew. Math.* **646**, 141–194 (2010). [doi:10.1515/crelle.2010.069](https://doi.org/10.1515/crelle.2010.069).

3. Finster, F., Jonsson, R. H., Kilbertus, N. Numerical analysis of the causal action principle in low dimensions. *Commun. Math. Sci.* **23**(8), 2041–2076 (2025). [doi:10.4310/CMS.250930022107](https://doi.org/10.4310/CMS.250930022107).

4. Bäuml, L., Finster, F., Schiefeneder, D., von der Mosel, H. Singular support of minimizers of the causal variational principle on the sphere. *Calc. Var. Partial Differential Equations* **58**, 205 (2019). [doi:10.1007/s00526-019-1652-7](https://doi.org/10.1007/s00526-019-1652-7).

5. Bilyk, D., Glazyrin, A., Matzke, R., Park, J., Vlasiuk, O. Optimal measures for p-frame energies on spheres. *Rev. Mat. Iberoam.* **38**(4), 1129–1160 (2022). [doi:10.4171/RMI/1329](https://doi.org/10.4171/RMI/1329).

6. Bayer, C., Teichmann, J. The proof of Tchakaloff's theorem. *Proc. Amer. Math. Soc.* **134**(10), 3035–3040 (2006). [doi:10.1090/S0002-9939-06-08249-9](https://doi.org/10.1090/S0002-9939-06-08249-9).

7. Welch, L. R. Lower bounds on the maximum cross correlation of signals. *IEEE Trans. Inform. Theory* **20**(3), 397–399 (1974). [doi:10.1109/TIT.1974.1055219](https://doi.org/10.1109/TIT.1974.1055219).

8. Motzkin, T. S., Straus, E. G. Maxima for graphs and a new proof of a theorem of Turán. *Canad. J. Math.* **17**, 533–540 (1965). [doi:10.4153/CJM-1965-053-6](https://doi.org/10.4153/CJM-1965-053-6).

9. Lim, T., McCann, R. J. Isodiametry, variance, and regular simplices from particle interactions. *Arch. Ration. Mech. Anal.* **241**(2), 553–576 (2021). [doi:10.1007/s00205-021-01632-9](https://doi.org/10.1007/s00205-021-01632-9).

10. Bilyk, D., Glazyrin, A., Matzke, R., Park, J., Vlasiuk, O. Energy on spheres and discreteness of minimizing measures. *J. Funct. Anal.* **280**(11), 108995 (2021). [doi:10.1016/j.jfa.2021.108995](https://doi.org/10.1016/j.jfa.2021.108995).

11. Park, J. Discreteness, finite rank, and stability of p-frame energy minimizers. *arXiv preprint* (2026). [arXiv:2609.32973](https://arxiv.org/abs/2609.32973).

12. Carrillo, J. A., Figalli, A., Patacchini, F. S. Geometry of minimizers for the interaction energy with mildly repulsive potentials. *Ann. Inst. H. Poincaré C Anal. Non Linéaire* **34**(5), 1299–1308 (2017). [doi:10.1016/j.anihpc.2016.10.004](https://doi.org/10.1016/j.anihpc.2016.10.004).

13. Zhang, Q. A power-law improvement of the Tammes bound and coordination defects on curved surfaces. *Zenodo preprint* (2026). [doi:10.5281/zenodo.24830703](https://doi.org/10.5281/zenodo.24830703).

14. Böröczky, K., Böröczky, K. J., Glazyrin, A., Kovács, Á. Stability of the simplex bound for packings by equal spherical caps determined by simplicial regular polytopes. In *Discrete Geometry and Symmetry*, Springer Proc. Math. Stat. **234**, pp. 31–60 (2018). [doi:10.1007/978-3-319-78434-2_2](https://doi.org/10.1007/978-3-319-78434-2_2).

15. Schoenberg, I. J. Positive definite functions on spheres. *Duke Math. J.* **9**(1), 96–108 (1942). [doi:10.1215/S0012-7094-42-00908-6](https://doi.org/10.1215/S0012-7094-42-00908-6).

16. Delsarte, P., Goethals, J. M., Seidel, J. J. Spherical codes and designs. *Geom. Dedicata* **6**(3), 363–388 (1977). [doi:10.1007/BF03187604](https://doi.org/10.1007/BF03187604).

17. Andreev, N. N. A spherical code. *Russ. Math. Surv.* **54**(1), 251–253 (1999). [doi:10.1070/RM1999v054n01ABEH000123](https://doi.org/10.1070/RM1999v054n01ABEH000123).

18. Cohn, H., Kumar, A. Universally optimal distribution of points on spheres. *J. Amer. Math. Soc.* **20**(1), 99–148 (2007). [doi:10.1090/S0894-0347-06-00546-7](https://doi.org/10.1090/S0894-0347-06-00546-7).

19. Boyvalenkov, P., Danev, D. Uniqueness of the 120-point spherical 11-design in four dimensions. *Arch. Math.* **77**(4), 360–368 (2001). [doi:10.1007/PL00000504](https://doi.org/10.1007/PL00000504).
