# Formal Foundations of the Theory of Perspectival Being (TPB)

Author: Kroza Andrey

This document separates the proven algebraic core of TPB from its structural regularity postulates and the open physical research program.

---

## Part I. Structural Postulates and Lie-Algebraic Realization

### 1. Perspectival Space and the Krozaster Principle ($`\mathrm{KrP}`$)

- Definition 1.1 (Boundary and Perspectives): Let $`\mathcal{P}`$ be a set of potential perspectives anchored at a distinguished boundary element $`N \in \mathcal{P}`$ representing undivided non-differentiation (Singular Nothing = Singular Everything).
- Definition 1.2 (Elementary Krozaster Act): A Krozaster act relative to $`N`$ is an ordered pair $`(N, x)`$ with $`x \in \mathcal{P} \setminus \{N\}`$, representing a non-trivial distinction $`\delta_x : N \to x`$. The trivial distinction is $`\delta_N = 0`$.
- Postulate R (Smooth Lie Realizability): Active perspectival transitions form a connected finite-dimensional real Lie group $`G`$ acting transitively and effectively on the manifold of realized perspectives around $`N \equiv e \in G`$.
- Axiom $`\mathrm{KrP}`$ (Formalized Relational Conditions on $`G`$):
  1. $`KR_R`$ (Relationality and Inversion-Invariance): Identity is defined solely through mutual transitions. In the Lie-group realization, inverting a transition ($`g \mapsto g^{-1}`$, exchanging observer and observed) preserves the relational measure $`\mu`$: $`\mu(A^{-1}) = \mu(A)`$ for all measurable $`A \subset G`$.
  2. $`KR_C`$ (Closure): The composition of mutual transitions closes associatively in $`G`$.
  3. $`KR_F`$ (Non-Degeneracy): Independent infinitesimal distinctions cannot decouple into commuting one-parameter subgroups; formally, if $`u, v \in T_e G`$ are linearly independent ($`u \wedge v \neq 0`$), then $`[u, v] \neq 0`$.
  4. $`KR_E`$ (Exhaustiveness / Measure Conservation): The space of transitions carries a non-zero smooth positive Borel measure $`\mu`$ that is left-invariant under transition composition: $`\mu(gA) = \mu(A)`$ for all $`g \in G`$ and measurable $`A \subset G`$.

---

### 2. Lemma 1 (Reciprocal Completeness Implies Unimodularity)

Statement: Let $`G`$ be a connected real Lie group carrying a non-zero smooth positive Borel measure $`\mu`$ that is:
1. left-invariant ($`KR_E`$): $`\mu(gA) = \mu(A)`$ for all $`g \in G`$ and measurable $`A \subset G`$;
2. inversion-invariant ($`KR_R`$): $`\mu(A^{-1}) = \mu(A)`$ for all measurable $`A \subset G`$.

Then $`G`$ is unimodular, and its Lie algebra $`V = T_e G`$ satisfies $`\mathrm{tr}(\mathrm{ad}_u) = 0`$ for all $`u \in V`$.

Proof:
1. For any $`g \in G`$ and measurable $`A \subset G`$, applying inversion-invariance and left-invariance sequentially gives right-invariance:

   ```math
   \mu(Ag) = \mu\big((Ag)^{-1}\big) = \mu\big(g^{-1} A^{-1}\big) = \mu(A^{-1}) = \mu(A).
   ```

   Thus $`\mu`$ is bi-invariant (simultaneously a left and right Haar measure).
2. Consequently, $`\mu`$ is invariant under every inner automorphism (conjugation) $`C_g(h) := g h g^{-1}`$:

   ```math
   \mu\big(C_g(A)\big) = \mu(g A g^{-1}) = \mu(A g^{-1}) = \mu(A).
   ```

3. The differential $`d(C_g)_e : T_e G \to T_e G`$ is the adjoint operator $`\mathrm{Ad}_g : V \to V`$. Since $`\mu`$ is given by a smooth positive volume density on $`G`$, the invariance $`C_g^*\mu = \mu`$ evaluated at $`e`$ forces:

   ```math
   |\det(\mathrm{Ad}_g)| = 1 \qquad \forall g \in G.
   ```

4. Because $`G`$ is connected and $`\det(\mathrm{Ad}_e) = +1`$, continuity implies $`\det(\mathrm{Ad}_g) = +1`$ for all $`g \in G`$.
5. Setting $`g(t) = \exp(tu)`$ ($`u \in V`$) and differentiating at $`t = 0`$:

   ```math
   0 = \left.\frac{d}{dt}\right|_{t=0} \det\big(\exp(t\,\mathrm{ad}_u)\big) = \left.\frac{d}{dt}\right|_{t=0} e^{t\,\mathrm{tr}(\mathrm{ad}_u)} = \mathrm{tr}(\mathrm{ad}_u) \qquad \forall u \in V. \quad \blacksquare
   ```

---

### 3. Proposition 1 (Induced Lie Algebra of Infinitesimal Distinctions)

Statement: Under Postulate R and $`\mathrm{KrP}`$, the tangent space at the boundary $`V := T_e G`$ equipped with the Lie bracket $`\beta(u, v) := [u, v]`$ induced by the group commutator $`[g, h]_G = g h g^{-1} h^{-1}`$ is a finite-dimensional real Lie algebra satisfying:
- (C1 — Formalization of $`KR_F`$): $`\beta(u, v) = 0 \iff u \wedge v = 0`$;
- (C2 — Unimodularity derived from $`KR_E + KR_R`$): $`\mathrm{tr}(\mathrm{ad}_u) = 0`$ for all $`u \in V`$.

Proof:
1. By Postulate R, $`V = T_e G`$ is a finite-dimensional real Lie algebra with skew-symmetric bracket $`\beta(u, v) = [u, v]`$.
2. Condition (C1) is the direct Lie-algebraic formalization of $`KR_F`$ (since $`[u, v] = 0`$ is equivalent to $`\exp(tu)\exp(sv) = \exp(sv)\exp(tu)`$ for all $`t, s \in \mathbb{R}`$), combined with skew-symmetry.
3. Condition (C2) follows directly from Lemma 1. $`\blacksquare`$

---

## Part II. Proven Core: 3D Selector, Metric, Orientation, Spinor Realization of $`\mathbb{R}^{1,3}`$, and Casimir Spectrum

### 4. Theorem 1 (Uniqueness of Dimension $`d = 3`$ and Classification of $`V`$)

Statement: Let $`(V, \beta)`$ be a finite-dimensional real Lie algebra of dimension $`n \ge 2`$ satisfying:
- (C1): $`\beta(u, v) = 0 \implies u \wedge v = 0`$;
- (C2): $`\mathrm{tr}(\mathrm{ad}_u) = 0`$ for all $`u \in V`$.

Then:

$$
\dim_{\mathbb{R}} V = 3, \qquad \text{and either} \quad V \cong \mathfrak{so}(3) \quad \text{or} \quad V \cong \mathfrak{sl}(2, \mathbb{R}).
$$

Remark: Without (C2), the 2D non-abelian affine algebra $`\mathfrak{aff}(1, \mathbb{R})`$ with $`[h, e] = e`$ satisfies (C1), since any two linearly independent vectors fail to commute. However, $`\mathrm{tr}(\mathrm{ad}_h) = 1 \neq 0`$, reflecting that left and right Haar measures on $`\mathrm{Aff}(1, \mathbb{R})`$ differ and inversion $`g \mapsto g^{-1}`$ violates $`KR_E + KR_R`$.

Proof:
1. (Absence of center and higher-dimensional abelian ideals) If $`u \in \mathfrak{z}(V) \setminus \{0\}`$, since $`n \ge 2`$, pairing $`u`$ with any linearly independent $`v \in V`$ gives $`\beta(u, v) = 0`$ with $`u \wedge v \neq 0`$, violating (C1). Hence $`\mathfrak{z}(V) = \{0\}`$. Likewise, $`V`$ contains no abelian ideal $`\mathfrak{a}`$ with $`\dim_{\mathbb{R}} \mathfrak{a} \ge 2`$.
2. (Exclusion of solvable radicals) Let $`V = \mathfrak{s} \ltimes \mathfrak{r}`$ be the Levi decomposition with solvable radical $`\mathfrak{r}`$. Suppose $`\mathfrak{r} \neq \{0\}`$, and let $`\mathfrak{a} = \mathfrak{r}^{(k)}`$ be the last non-zero term in the derived series of $`\mathfrak{r}`$. Because $`\mathfrak{r}`$ is a characteristic ideal of $`V`$ and its derived series is preserved by all derivations of $`\mathfrak{r}`$ — in particular by all inner derivations $`\mathrm{ad}_u\vert_{\mathfrak{r}}`$ ($`u \in V`$) — the subspace $`\mathfrak{a}`$ is a non-zero abelian ideal of $`V`$. By Step 1, $`\dim_{\mathbb{R}} \mathfrak{a} = 1`$, say $`\mathfrak{a} = \mathbb{R} e_0`$. Since $`\mathfrak{a}`$ is an ideal, $`\beta(u, e_0) = \lambda(u) e_0`$ for a linear functional $`\lambda \in V^*`$. Since $`\mathfrak{z}(V) = \{0\}`$, $`\lambda \neq 0`$, so $`\dim_{\mathbb{R}} \ker(\lambda) = n - 1`$, and $`e_0 \in \ker(\lambda)`$ because $`\beta(e_0, e_0) = 0`$.
   - If $`n \ge 3`$, then $`\dim_{\mathbb{R}} \ker(\lambda) = n - 1 \ge 2`$, so there exists $`w \in \ker(\lambda) \setminus \mathbb{R} e_0`$ with $`\beta(w, e_0) = \lambda(w) e_0 = 0`$ and $`w \wedge e_0 \neq 0`$, violating (C1).
   - If $`n = 2`$, choose $`h \in V`$ with $`\lambda(h) = 1`$, so $`[h, e_0] = e_0`$ and $`V \cong \mathfrak{aff}(1, \mathbb{R})`$. Then $`\mathrm{ad}_h(h) = 0`$ and $`\mathrm{ad}_h(e_0) = e_0`$, giving $`\mathrm{tr}(\mathrm{ad}_h) = 1 \neq 0`$, violating (C2).
   Hence $`\mathfrak{r} = \{0\}`$, and $`V = \mathfrak{s}`$ is semisimple.
3. (Absolute rank restriction) Since $`V`$ is non-zero and semisimple, it possesses a non-zero real Cartan subalgebra $`\mathfrak{h} \subset V`$, which is nilpotent. Every non-zero nilpotent Lie algebra has a non-trivial center $`\mathfrak{z}(\mathfrak{h}) \neq \{0\}`$. By (C1), no non-zero element of $`\mathfrak{z}(\mathfrak{h})`$ can be linearly independent of another element of $`\mathfrak{h}`$. Hence $`\dim_{\mathbb{R}} \mathfrak{h} = 1`$. Its complexification $`\mathfrak{h}_{\mathbb{C}} = \mathfrak{h} \otimes_{\mathbb{R}} \mathbb{C}`$ is a 1-dimensional Cartan subalgebra of $`V_{\mathbb{C}}`$, so the absolute rank of $`V`$ (i.e., $`\mathrm{rank}_{\mathbb{C}} V_{\mathbb{C}}`$) equals $`1`$.
4. (Classification of real forms) The unique complex semisimple Lie algebra of rank $`1`$ is $`\mathfrak{sl}(2, \mathbb{C})`$ ($`\dim_{\mathbb{C}} = 3`$), hence $`V_{\mathbb{C}} \cong \mathfrak{sl}(2, \mathbb{C})`$. Its real forms are exclusively the compact form $`\mathfrak{su}(2) \cong \mathfrak{so}(3)`$ and the split form $`\mathfrak{sl}(2, \mathbb{R})`$. Therefore $`\dim_{\mathbb{R}} V = 3`$ and $`V \cong \mathfrak{so}(3)`$ or $`\mathfrak{sl}(2, \mathbb{R})`$. $`\blacksquare`$

---

### 5. Theorem 2 (Canonical Killing Metric, Uniqueness, and Signature Bifurcation)

Statement: On any 3D selector algebra $`V`$ ($`V \cong \mathfrak{so}(3)`$ or $`\mathfrak{sl}(2, \mathbb{R})`$), every $`\mathrm{Ad}`$-invariant symmetric bilinear form $`g`$ on $`V`$ is a scalar multiple of the Killing form $`B(u, v) := \mathrm{tr}(\mathrm{ad}_u \circ \mathrm{ad}_v)`$. Furthermore:
- For $`V \cong \mathfrak{so}(3)`$, $`B`$ is negative-definite, inducing Euclidean signature $`(3, 0)`$;
- For $`V \cong \mathfrak{sl}(2, \mathbb{R})`$, $`B`$ is indefinite of Lorentzian signature $`(1, 2)`$, isolating a single distinguished causal axis.

Proof:
Let $`g`$ be any symmetric bilinear form on $`V`$ satisfying infinitesimal $`\mathrm{Ad}`$-invariance:

$$
g([w, u], v) + g(u, [w, v]) = 0 \qquad \forall u, v, w \in V.
$$

1. Compact branch ($`V \cong \mathfrak{so}(3)`$): In the standard basis $`\{e_1, e_2, e_3\}`$ with $`[e_i, e_j] = \varepsilon_{ijk} e_k`$:
   - Setting $`w = e_1, u = v = e_2`$ gives $`2g(e_3, e_2) = 0 \implies g(e_2, e_3) = 0`$. By cyclic symmetry, $`g(e_i, e_j) = 0`$ for all $`i \neq j`$.
   - Setting $`w = e_1, u = e_2, v = e_3`$ gives $`g(e_3, e_3) + g(e_2, -e_2) = 0 \implies g(e_3, e_3) = g(e_2, e_2)`$. By cyclic symmetry, $`g(e_i, e_j) = c\,\delta_{ij}`$ for a constant $`c \in \mathbb{R}`$.
   - Direct trace calculation gives $`B(e_i, e_j) = -2\delta_{ij}`$, hence $`g = -\frac{c}{2} B`$. Choosing the standard positive-definite normalization $`g_{\mathfrak{so}(3)} := -\frac{1}{2} B`$ yields $`\mathrm{diag}(+1, +1, +1)`$ of Euclidean signature $`(3, 0)`$.

2. Split branch ($`V \cong \mathfrak{sl}(2, \mathbb{R})`$): In the standard basis $`\{h, e, f\}`$ with $`[h, e] = 2e`$, $`[h, f] = -2f`$, $`[e, f] = h`$:
   - Setting $`w = h`$ for the pairs $`(h, e)`$, $`(h, f)`$, $`(e, e)`$, $`(f, f)`$ yields:

     ```math
     2g(h, e) = 0, \quad -2g(h, f) = 0, \quad 4g(e, e) = 0, \quad -4g(f, f) = 0.
     ```

   - Setting $`w = e, u = h, v = f`$ gives $`g(-2e, f) + g(h, h) = 0 \implies g(h, h) = 2g(e, f)`$.
   - Direct trace calculation gives $`B(h, h) = 8`$, $`B(e, f) = B(f, e) = 4`$, and zero for all other basis pairs, hence $`g = \frac{g(e, f)}{4} B`$.
   - Passing to the basis

     ```math
     T := \frac{1}{2\sqrt{2}}(e - f), \qquad X_1 := \frac{1}{2\sqrt{2}} h, \qquad X_2 := \frac{1}{2\sqrt{2}}(e + f),
     ```

     direct evaluation gives $`B(T, X_1) = B(T, X_2) = B(X_1, X_2) = 0`$ and:

     ```math
     B(T, T) = \frac{1}{8}\big(B(e,e) - 2B(e,f) + B(f,f)\big) = -1,
     ```

     ```math
     B(X_1, X_1) = \frac{1}{8} B(h, h) = +1, \qquad B(X_2, X_2) = \frac{1}{8}\big(B(e,e) + 2B(e,f) + B(f,f)\big) = +1.
     ```

   Thus $`B = \mathrm{diag}(-1, +1, +1)`$, which has Lorentzian signature $`(-, +, +)`$. $`\blacksquare`$

---

### 6. Theorem 3 (Canonical Orientation, Volume 3-Form, and Cross Product — Level 5)

Statement: On the compact branch $`V \cong \mathfrak{so}(3)`$ equipped with the normalized Euclidean metric $`g_{\mathfrak{so}(3)} = -\frac{1}{2} B`$, the trilinear map $`\omega(u, v, w) := g_{\mathfrak{so}(3)}(u, \beta(v, w))`$ is a non-zero $`\mathrm{Ad}`$-invariant alternating 3-form (orientation and volume form), and $`\beta`$ coincides with the standard Euclidean cross product on $`\mathbb{R}^3`$.

Proof:
1. Trilinearity follows directly from the bilinearity of $`g_{\mathfrak{so}(3)}`$ and $`\beta`$.
2. For any $`u, v \in V`$, skew-symmetry of $`\beta`$ gives $`\omega(u, v, v) = g_{\mathfrak{so}(3)}(u, \beta(v, v)) = 0`$.
3. By infinitesimal $`\mathrm{Ad}`$-invariance of $`g_{\mathfrak{so}(3)}`$, setting $`u = v`$ gives:

   ```math
   \omega(u, u, w) = g_{\mathfrak{so}(3)}(u, [u, w]) = -g_{\mathfrak{so}(3)}([u, u], w) = 0.
   ```

   Because $`\omega`$ vanishes whenever two adjacent arguments coincide, $`\omega \in \Lambda^3 V^*`$ is completely alternating.
4. In the oriented orthonormal basis $`\{e_1, e_2, e_3\}`$ with $`[e_i, e_j] = \varepsilon_{ijk} e_k`$, we have $`\omega(e_1, e_2, e_3) = g_{\mathfrak{so}(3)}(e_1, e_1) = 1 \neq 0`$, and $`\beta(u, v)`$ satisfies $`g_{\mathfrak{so}(3)}(w, \beta(u, v)) = \omega(w, u, v)`$, uniquely characterizing the standard oriented cross product $`u \times v`$ in $`\mathbb{R}^3`$. $`\blacksquare`$

---

### 7. Theorem 4 (Canonical Spinor Realization of Flat 4D Minkowski Space $`\mathbb{R}^{1,3}`$)

Statement: The simply connected Lie group $`\mathrm{SL}(2, \mathbb{C})`$ corresponding to the common complexification $`V_{\mathbb{C}} \cong \mathfrak{sl}(2, \mathbb{C})`$ of both selector branches acts canonically on the real vector space $`\mathcal{H}_2(\mathbb{C})`$ of $`2 \times 2`$ Hermitian matrices. This space has real dimension $`4`$, and the determinant $`\det(X)`$ endows it with an $`\mathrm{SL}(2, \mathbb{C})`$-invariant Minkowski metric of signature $`(1, 3)`$, yielding the double cover $`\mathrm{SL}(2, \mathbb{C}) \to \mathrm{SO}^+(1, 3)`$.

Remark: This theorem constructs a canonical 4-dimensional Lorentzian representation of $`V_{\mathbb{C}}`$. Proving that physical spacetime must necessarily realize this specific representation (rather than another representation of $`\mathrm{SL}(2, \mathbb{C})`$) requires an additional selection principle (see Open Bridge A).

Proof:
1. Let $`\mathcal{H}_2(\mathbb{C}) := \{X \in M_2(\mathbb{C}) \mid X^\dagger = X\}`$. Every $`X \in \mathcal{H}_2(\mathbb{C})`$ decomposes uniquely over $`\mathbb{R}`$ in the Pauli basis $`\{I, \sigma_1, \sigma_2, \sigma_3\}`$ as:

   ```math
   X = x^0 I + x^1 \sigma_1 + x^2 \sigma_2 + x^3 \sigma_3 = \begin{pmatrix} x^0 + x^3 & x^1 - i x^2 \\ x^1 + i x^2 & x^0 - x^3 \end{pmatrix}, \qquad (x^0, x^1, x^2, x^3) \in \mathbb{R}^4.
   ```

   Hence $`\dim_{\mathbb{R}} \mathcal{H}_2(\mathbb{C}) = 4`$.
2. The determinant defines a real quadratic form on $`\mathcal{H}_2(\mathbb{C})`$:

   ```math
   Q(X) := \det(X) = (x^0)^2 - (x^1)^2 - (x^2)^2 - (x^3)^2,
   ```

   whose polarization $`\eta(X, Y) := \frac{1}{2}\big(Q(X + Y) - Q(X) - Q(Y)\big)`$ is the flat Minkowski inner product of signature $`(1, 3)`$.
3. Define the action of $`A \in \mathrm{SL}(2, \mathbb{C})`$ on $`\mathcal{H}_2(\mathbb{C})`$ by $`\Phi_A(X) := A X A^\dagger`$. Since $`(A X A^\dagger)^\dagger = A X^\dagger A^\dagger = A X A^\dagger`$, $`\Phi_A`$ preserves $`\mathcal{H}_2(\mathbb{C})`$. Moreover,

   ```math
   \det(\Phi_A(X)) = \det(A)\det(X)\overline{\det(A)} = |\det A|^2 \det(X) = \det(X).
   ```

   Thus $`\Phi : \mathrm{SL}(2, \mathbb{C}) \to \mathrm{SO}^+(1, 3)`$ is a surjective Lie group homomorphism with kernel $`\{\pm I\}`$, realizing $`\mathcal{H}_2(\mathbb{C})`$ as flat 4D Minkowski space $`\mathbb{R}^{1,3}`$. $`\blacksquare`$

---

### 8. Theorem 5 (Discrete Casimir Spectrum of Finite-Dimensional Irreducible Representations)

Statement: In the universal enveloping algebra $`U(\mathfrak{so}(3))`$ of the compact branch, the quadratic Casimir element $`C_2 := -(e_1^2 + e_2^2 + e_3^2)`$ lies in the center $`Z(U(\mathfrak{so}(3)))`$. On every finite-dimensional irreducible representation $`W_j`$ of the complexified Lie algebra $`\mathfrak{so}(3)_{\mathbb{C}} \cong \mathfrak{sl}(2, \mathbb{C})`$, the highest weight is $`j \in \frac{1}{2}\mathbb{Z}_{\ge 0}`$ ($`\dim_{\mathbb{C}} W_j = 2j + 1`$), and $`C_2`$ acts as the discrete scalar invariant:

$$
C_2\vert_{W_j} = j(j + 1)\,\mathrm{Id}_{W_j}.
$$

Half-integer representations ($`j \in \mathbb{Z}_{\ge 0} + \frac{1}{2}`$) integrate to global representations of the simply connected cover $`\mathrm{SU}(2)`$, whereas only integer representations ($`j \in \mathbb{Z}_{\ge 0}`$) integrate to $`\mathrm{SO}(3)`$.

Remark: This establishes the discreteness of finite-dimensional irreducible representation labels of the selector algebra. Deriving physical spin quantization in TPB further requires proving why physical states must realize these representations.

Proof:
1. Using $`[e_i, e_j] = \varepsilon_{ijk} e_k`$ in $`U(\mathfrak{so}(3))`$, we verify centrality for $`e_1`$:

   ```math
   [e_1, e_2^2 + e_3^2] = [e_1, e_2]e_2 + e_2[e_1, e_2] + [e_1, e_3]e_3 + e_3[e_1, e_3] = e_3 e_2 + e_2 e_3 - e_2 e_3 - e_3 e_2 = 0.
   ```

   Since $`[e_1, e_1^2] = 0`$, $`[e_1, C_2] = 0`$, and by cyclic symmetry $`[e_k, C_2] = 0`$ for $`k = 1, 2, 3`$. Hence $`C_2 \in Z(U(\mathfrak{so}(3)))`$.
2. Passing to the complexified basis $`J_k := i e_k`$ ($`[J_1, J_2] = i J_3`$ cyclically) and ladder operators $`J_\pm := J_1 \pm i J_2`$, we have $`C_2 = J_1^2 + J_2^2 + J_3^2 = J_- J_+ + J_3^2 + J_3`$.
3. By the classification of finite-dimensional irreducible representations of $`\mathfrak{sl}(2, \mathbb{C})`$, each $`W_j`$ has a unique (up to scale) highest-weight vector $`v_j \neq 0`$ satisfying $`J_+ v_j = 0`$ and $`J_3 v_j = j v_j`$ for $`j \in \{0, \frac{1}{2}, 1, \frac{3}{2}, \dots\}`$. Evaluating $`C_2`$ on $`v_j`$ yields:

   ```math
   C_2 v_j = (J_- J_+ + J_3^2 + J_3) v_j = j(j + 1) v_j.
   ```

   Since $`C_2`$ commutes with the representation action and $`W_j`$ is irreducible over $`\mathbb{C}`$, $`C_2 = j(j + 1)\,\mathrm{Id}_{W_j}`$ on all of $`W_j`$. Under $`\exp(2\pi i J_3)`$, $`W_j`$ transforms by $`(-1)^{2j}`$, which equals $`+1`$ on $`\mathrm{SO}(3)`$ if and only if $`j \in \mathbb{Z}_{\ge 0}`$. $`\blacksquare`$

---

## Part III. Open Research Program (Bridges to Curved 4D Physics and Cosmology)

The following steps outline the open mathematical program required to connect the proven algebraic core (Theorems 1–5) to curved four-dimensional spacetime dynamics and cosmological observables:

1. Open Bridge A (From Spinor Realization $`\mathbb{R}^{1,3}`$ to a Curved 4D Spacetime Manifold $`M^4`$):
   - Proven foundation: Theorem 4 provides the canonical spinor realization $`\mathbb{R}^{1,3} \cong \mathcal{H}_2(\mathbb{C})`$ with Lorentz symmetry $`\mathrm{SO}^+(1, 3)`$ from $`V_{\mathbb{C}} \cong \mathfrak{sl}(2, \mathbb{C})`$.
   - Open requirement: Establish the selection principle singling out $`\mathcal{H}_2(\mathbb{C})`$ and formulate the exact geometric soldering conditions (principal $`\mathrm{SO}^+(1, 3)`$-bundle and coframe $`e^a_\mu`$) demonstrating how relational updates (Level 4) glue local flat Minkowski fibers into a curved 4D observer manifold $`(M^4, g_{\mu\nu})`$ with $`g_{\mu\nu} = \eta_{ab}\, e^a_\mu e^b_\nu`$.

2. Open Bridge B (Variational Principle and the $`KR_E`$ Cosmological Term):
   - Open requirement: Define the explicit functional density $`\rho_{KR_E}`$ of un-actualized perspectives and prove that extremizing the relational consistency action ($`KR_C + KR_E`$) uniquely selects the Einstein-Palatini action:

     ```math
     S[e, \omega] = \frac{1}{16\pi G} \int_{M^4} \left( \frac{1}{2}\varepsilon_{abcd}\, e^a \wedge e^b \wedge R^{cd} - \frac{\Lambda_{KR_E}}{12}\varepsilon_{abcd}\, e^a \wedge e^b \wedge e^c \wedge e^d \right) + S_{\mathrm{matter}},
     ```

     deriving the scaling or value of $`\Lambda_{KR_E}`$ from first principles rather than inserting it phenomenologically.

3. Open Bridge C (Perspectival Charge Conservation on Horizons):
   - Open requirement: Define the conserved Noether or Komar perspectival charge $`Q_{\mathrm{TPB}}`$ associated with $`KR_E`$ and prove its conservation law across Killing horizons $`\mathcal{H}`$ where local internal resolution degenerates ($`g(\xi, \xi) \to 0`$).

---

# Формальные основания Теории перспективного бытия (TPB)

Автор: Кроза Андрей

Этот документ разделяет доказанное алгебраическое ядро TPB, структурные постулаты регулярности и открытую физическую исследовательскую программу.

---

## Часть I. Структурные постулаты и реализация в алгебре Ли

### 1. Пространство перспектив и Принцип Крозастера ($`\mathrm{KrP}`$)

- Определение 1.1 (Граница и перспективы): Пусть $`\mathcal{P}`$ — множество потенциальных перспектив с выделенным граничным элементом $`N \in \mathcal{P}`$, обозначающим нераздельную потенциальность (Единое Ничто = Единое Всё).
- Определение 1.2 (Элементарный акт Крозастера): Актом Крозастера относительно $`N`$ называется упорядоченная пара $`(N, x)`$ с $`x \in \mathcal{P} \setminus \{N\}`$, задающая нетривиальное различие $`\delta_x : N \to x`$. Тривиальное различие обозначается $`\delta_N = 0`$.
- Постулат R (Гладкая реализуемость группой Ли): Активные перспективные переходы образуют связную конечномерную вещественную группу Ли $`G`$, действующую транзитивно и эффективно на многообразии реализованных перспектив в окрестности $`N \equiv e \in G`$.
- Аксиома $`\mathrm{KrP}`$ (Формализованные реляционные условия на $`G`$):
  1. $`KR_R`$ (Реляционность и инвариантность при обращении): Идентичность определяется исключительно через взаимные переходы. В групповой реализации обращение перехода ($`g \mapsto g^{-1}`$, смена ролей наблюдателя и наблюдаемого) сохраняет реляционную меру $`\mu`$: $`\mu(A^{-1}) = \mu(A)`$ для всех измеримых $`A \subset G`$.
  2. $`KR_C`$ (Замкнутость): Композиция взаимных переходов ассоциативно замкнута в $`G`$.
  3. $`KR_F`$ (Невырожденность): Независимые инфинитезимальные различия не могут распадаться на коммутирующие однопараметрические подгруппы; формально, если $`u, v \in T_e G`$ линейно независимы ($`u \wedge v \neq 0`$), то $`[u, v] \neq 0`$.
  4. $`KR_E`$ (Полнота / сохранение меры): Пространство переходов обладает ненулевой гладкой положительной борелевской мерой $`\mu`$, левоинвариантной относительно композиции переходов: $`\mu(gA) = \mu(A)`$ для всех $`g \in G`$ и измеримых $`A \subset G`$.

---

### 2. Лемма 1 (Взаимная полнота влечёт унимодулярность)

Утверждение: Пусть $`G`$ — связная вещественная группа Ли с ненулевой гладкой положительной борелевской мерой $`\mu`$, которая является:
1. левоинвариантной ($`KR_E`$): $`\mu(gA) = \mu(A)`$ для всех $`g \in G`$ и измеримых $`A \subset G`$;
2. инвариантной относительно обращения ($`KR_R`$): $`\mu(A^{-1}) = \mu(A)`$ для всех измеримых $`A \subset G`$.

Тогда группа $`G`$ унимодулярна, а её алгебра Ли $`V = T_e G`$ удовлетворяет условию $`\mathrm{tr}(\mathrm{ad}_u) = 0`$ для всех $`u \in V`$.

Доказательство:
1. Для любого $`g \in G`$ и любого измеримого $`A \subset G`$ последовательное применение инвариантности при обращении и левой инвариантности даёт правую инвариантность:

   ```math
   \mu(Ag) = \mu\big((Ag)^{-1}\big) = \mu\big(g^{-1} A^{-1}\big) = \mu(A^{-1}) = \mu(A).
   ```

   Следовательно, $`\mu`$ двусторонне инвариантна (является одновременно левой и правой мерой Хаара).
2. Отсюда следует инвариантность $`\mu`$ относительно любого внутреннего автоморфизма (сопряжения) $`C_g(h) := g h g^{-1}`$:

   ```math
   \mu\big(C_g(A)\big) = \mu(g A g^{-1}) = \mu(A g^{-1}) = \mu(A).
   ```

3. Дифференциал $`d(C_g)_e : T_e G \to T_e G`$ совпадает с присоединённым оператором $`\mathrm{Ad}_g : V \to V`$. Поскольку $`\mu`$ задаётся гладкой положительной плотностью объёма на $`G`$, условие $`C_g^*\mu = \mu`$ в единице $`e`$ даёт:

   ```math
   |\det(\mathrm{Ad}_g)| = 1 \qquad \forall g \in G.
   ```

4. Так как группа $`G`$ связна и $`\det(\mathrm{Ad}_e) = +1`$, по непрерывности $`\det(\mathrm{Ad}_g) = +1`$ для всех $`g \in G`$.
5. Подставляя $`g(t) = \exp(tu)`$ ($`u \in V`$) и дифференцируя при $`t = 0`$:

   ```math
   0 = \left.\frac{d}{dt}\right|_{t=0} \det\big(\exp(t\,\mathrm{ad}_u)\big) = \left.\frac{d}{dt}\right|_{t=0} e^{t\,\mathrm{tr}(\mathrm{ad}_u)} = \mathrm{tr}(\mathrm{ad}_u) \qquad \forall u \in V. \quad \blacksquare
   ```

---

### 3. Предложение 1 (Индуцированная алгебра Ли инфинитезимальных различий)

Утверждение: При выполнении Постулата R и аксиомы $`\mathrm{KrP}`$ касательное пространство в границе $`V := T_e G`$, снабжённое скобкой Ли $`\beta(u, v) := [u, v]`$, индуцированной групповым коммутатором $`[g, h]_G = g h g^{-1} h^{-1}`$, является конечномерной вещественной алгеброй Ли, удовлетворяющей условиям:
- (C1 — формализация $`KR_F`$): $`\beta(u, v) = 0 \iff u \wedge v = 0`$;
- (C2 — унимодулярность, выведенная из $`KR_E + KR_R`$): $`\mathrm{tr}(\mathrm{ad}_u) = 0`$ для всех $`u \in V`$.

Доказательство:
1. По Постулату R пространство $`V = T_e G`$ является конечномерной вещественной алгеброй Ли с кососимметрической скобкой $`\beta(u, v) = [u, v]`$.
2. Условие (C1) является прямой алгебраической формализацией $`KR_F`$ (так как $`[u, v] = 0`$ эквивалентно $`\exp(tu)\exp(sv) = \exp(sv)\exp(tu)`$ для всех $`t, s \in \mathbb{R}`$) в сочетании с кососимметричностью.
3. Условие (C2) следует непосредственно из Леммы 1. $`\blacksquare`$

---

## Часть II. Доказанное ядро: 3D-селектор, метрика, ориентация, спинорная реализация $`\mathbb{R}^{1,3}`$ и спектр Казимира

### 4. Теорема 1 (Единственность размерности $`d = 3`$ и классификация $`V`$)

Утверждение: Пусть $`(V, \beta)`$ — конечномерная вещественная алгебра Ли размерности $`n \ge 2`$, удовлетворяющая условиям:
- (C1): $`\beta(u, v) = 0 \implies u \wedge v = 0`$;
- (C2): $`\mathrm{tr}(\mathrm{ad}_u) = 0`$ для всех $`u \in V`$.

Тогда:

$$
\dim_{\mathbb{R}} V = 3, \qquad \text{и либо} \quad V \cong \mathfrak{so}(3), \quad \text{либо} \quad V \cong \mathfrak{sl}(2, \mathbb{R}).
$$

Замечание: Без условия (C2) двумерная некоммутативная аффинная алгебра $`\mathfrak{aff}(1, \mathbb{R})`$ с соотношением $`[h, e] = e`$ удовлетворяет (C1), так как любые два линейно независимых вектора в ней не коммутируют. Однако $`\mathrm{tr}(\mathrm{ad}_h) = 1 \neq 0`$, что отражает несовпадение левой и правой мер Хаара на $`\mathrm{Aff}(1, \mathbb{R})`$ и нарушение $`KR_E + KR_R`$ при обращении $`g \mapsto g^{-1}`$.

Доказательство:
1. (Отсутствие центра и абелевых идеалов размерности $`\ge 2`$) Если $`u \in \mathfrak{z}(V) \setminus \{0\}`$, то в силу $`n \ge 2`$ найдётся линейно независимый от $`u`$ вектор $`v \in V`$, для которого $`\beta(u, v) = 0`$ при $`u \wedge v \neq 0`$, что противоречит (C1). Значит, $`\mathfrak{z}(V) = \{0\}`$. Аналогично $`V`$ не содержит абелевых идеалов $`\mathfrak{a}`$ размерности $`\dim_{\mathbb{R}} \mathfrak{a} \ge 2`$.
2. (Исключение разрешимого радикала) Пусть $`V = \mathfrak{s} \ltimes \mathfrak{r}`$ — разложение Леви с разрешимым радикалом $`\mathfrak{r}`$. Предположим, что $`\mathfrak{r} \neq \{0\}`$, и пусть $`\mathfrak{a} = \mathfrak{r}^{(k)}`$ — последний ненулевой член производного ряда $`\mathfrak{r}`$. Поскольку радикал $`\mathfrak{r}`$ характеристичен в $`V`$, а его производный ряд сохраняется всеми дифференцированиями $`\mathfrak{r}`$ — в частности, всеми внутренними дифференцированиями $`\mathrm{ad}_u\vert_{\mathfrak{r}}`$ ($`u \in V`$), — подпространство $`\mathfrak{a}`$ является ненулевым абелевым идеалом всей алгебры $`V`$. По шагу 1 имеем $`\dim_{\mathbb{R}} \mathfrak{a} = 1`$, то есть $`\mathfrak{a} = \mathbb{R} e_0`$. Поскольку $`\mathfrak{a}`$ — идеал, $`\beta(u, e_0) = \lambda(u) e_0`$ для некоторого линейного функционала $`\lambda \in V^*`$. Из $`\mathfrak{z}(V) = \{0\}`$ следует $`\lambda \neq 0`$, значит $`\dim_{\mathbb{R}} \ker(\lambda) = n - 1`$, причём $`e_0 \in \ker(\lambda)`$, так как $`\beta(e_0, e_0) = 0`$.
   - Если $`n \ge 3`$, то $`\dim_{\mathbb{R}} \ker(\lambda) = n - 1 \ge 2`$, поэтому существует $`w \in \ker(\lambda) \setminus \mathbb{R} e_0`$ с $`\beta(w, e_0) = \lambda(w) e_0 = 0`$ при $`w \wedge e_0 \neq 0`$, что противоречит (C1).
   - Если $`n = 2`$, выберем $`h \in V`$ с $`\lambda(h) = 1`$, так что $`[h, e_0] = e_0`$ и $`V \cong \mathfrak{aff}(1, \mathbb{R})`$. Тогда $`\mathrm{ad}_h(h) = 0`$ и $`\mathrm{ad}_h(e_0) = e_0`$, откуда $`\mathrm{tr}(\mathrm{ad}_h) = 1 \neq 0`$, что противоречит (C2).
   Следовательно, $`\mathfrak{r} = \{0\}`$, и алгебра $`V = \mathfrak{s}`$ полупроста.
3. (Ограничение абсолютного ранга) Поскольку $`V`$ ненулевая и полупростая, она обладает ненулевой вещественной подалгеброй Картана $`\mathfrak{h} \subset V`$, которая нильпотентна. Всякая ненулевая нильпотентная алгебра Ли имеет нетривиальный центр $`\mathfrak{z}(\mathfrak{h}) \neq \{0\}`$. По условию (C1) ни один ненулевой элемент $`\mathfrak{z}(\mathfrak{h})`$ не может быть линейно независим от какого-либо другого элемента $`\mathfrak{h}`$. Следовательно, $`\dim_{\mathbb{R}} \mathfrak{h} = 1`$. Её комплексификация $`\mathfrak{h}_{\mathbb{C}} = \mathfrak{h} \otimes_{\mathbb{R}} \mathbb{C}`$ является одномерной подалгеброй Картана в $`V_{\mathbb{C}}`$, поэтому абсолютный ранг $`V`$ (то есть $`\mathrm{rank}_{\mathbb{C}} V_{\mathbb{C}}`$) равен $`1`$.
4. (Классификация вещественных форм) Единственная комплексная полупростая алгебра Ли ранга $`1`$ — это $`\mathfrak{sl}(2, \mathbb{C})`$ ($`\dim_{\mathbb{C}} = 3`$), откуда $`V_{\mathbb{C}} \cong \mathfrak{sl}(2, \mathbb{C})`$. Её единственными вещественными формами являются компактная форма $`\mathfrak{su}(2) \cong \mathfrak{so}(3)`$ и расщепимая форма $`\mathfrak{sl}(2, \mathbb{R})`$. Таким образом, $`\dim_{\mathbb{R}} V = 3`$ и $`V \cong \mathfrak{so}(3)`$ или $`\mathfrak{sl}(2, \mathbb{R})`$. $`\blacksquare`$

---

### 5. Теорема 2 (Каноническая метрика Киллинга, единственность и бифуркация сигнатуры)

Утверждение: На любой трёхмерной алгебре селектора $`V`$ ($`V \cong \mathfrak{so}(3)`$ или $`\mathfrak{sl}(2, \mathbb{R})`$) всякая $`\mathrm{Ad}`$-инвариантная симметрическая билинейная форма $`g`$ на $`V`$ пропорциональна форме Киллинга $`B(u, v) := \mathrm{tr}(\mathrm{ad}_u \circ \mathrm{ad}_v)`$. Кроме того:
- для $`V \cong \mathfrak{so}(3)`$ форма $`B`$ отрицательно определена, что задаёт евклидову сигнатуру $`(3, 0)`$;
- для $`V \cong \mathfrak{sl}(2, \mathbb{R})`$ форма $`B`$ индефинитна и имеет лоренцеву сигнатуру $`(1, 2)`$, выделяя одну причинную ось.

Доказательство:
Пусть $`g`$ — произвольная симметрическая билинейная форма на $`V`$, удовлетворяющая условию инфинитезимальной $`\mathrm{Ad}`$-инвариантности:

$$
g([w, u], v) + g(u, [w, v]) = 0 \qquad \forall u, v, w \in V.
$$

1. Компактная ветвь ($`V \cong \mathfrak{so}(3)`$): В стандартном базисе $`\{e_1, e_2, e_3\}`$ с $`[e_i, e_j] = \varepsilon_{ijk} e_k`$:
   - Подстановка $`w = e_1, u = v = e_2`$ даёт $`2g(e_3, e_2) = 0 \implies g(e_2, e_3) = 0`$. По циклической симметрии $`g(e_i, e_j) = 0`$ для всех $`i \neq j`$.
   - Подстановка $`w = e_1, u = e_2, v = e_3`$ даёт $`g(e_3, e_3) + g(e_2, -e_2) = 0 \implies g(e_3, e_3) = g(e_2, e_2)`$. По циклической симметрии $`g(e_i, e_j) = c\,\delta_{ij}`$ для некоторой константы $`c \in \mathbb{R}`$.
   - Прямое вычисление следа даёт $`B(e_i, e_j) = -2\delta_{ij}`$, откуда $`g = -\frac{c}{2} B`$. Выбор стандартной положительно определённой нормировки $`g_{\mathfrak{so}(3)} := -\frac{1}{2} B`$ даёт $`\mathrm{diag}(+1, +1, +1)`$ евклидовой сигнатуры $`(3, 0)`$.

2. Расщепимая ветвь ($`V \cong \mathfrak{sl}(2, \mathbb{R})`$): В стандартном базисе $`\{h, e, f\}`$ с $`[h, e] = 2e`$, $`[h, f] = -2f`$, $`[e, f] = h`$:
   - Подстановка $`w = h`$ для пар $`(h, e)`$, $`(h, f)`$, $`(e, e)`$, $`(f, f)`$ даёт:

     ```math
     2g(h, e) = 0, \quad -2g(h, f) = 0, \quad 4g(e, e) = 0, \quad -4g(f, f) = 0.
     ```

   - Подстановка $`w = e, u = h, v = f`$ даёт $`g(-2e, f) + g(h, h) = 0 \implies g(h, h) = 2g(e, f)`$.
   - Прямое вычисление следа даёт $`B(h, h) = 8`$, $`B(e, f) = B(f, e) = 4`$ и нули для остальных пар базисных векторов, откуда $`g = \frac{g(e, f)}{4} B`$.
   - В базисе

     ```math
     T := \frac{1}{2\sqrt{2}}(e - f), \qquad X_1 := \frac{1}{2\sqrt{2}} h, \qquad X_2 := \frac{1}{2\sqrt{2}}(e + f)
     ```

     прямая проверка даёт $`B(T, X_1) = B(T, X_2) = B(X_1, X_2) = 0`$ и:

     ```math
     B(T, T) = \frac{1}{8}\big(B(e,e) - 2B(e,f) + B(f,f)\big) = -1,
     ```

     ```math
     B(X_1, X_1) = \frac{1}{8} B(h, h) = +1, \qquad B(X_2, X_2) = \frac{1}{8}\big(B(e,e) + 2B(e,f) + B(f,f)\big) = +1.
     ```

   Таким образом, $`B = \mathrm{diag}(-1, +1, +1)`$, что имеет лоренцеву сигнатуру $`(-, +, +)`$. $`\blacksquare`$

---

### 6. Теорема 3 (Каноническая ориентация, 3-форма объёма и векторное произведение — Уровень 5)

Утверждение: На компактной ветви $`V \cong \mathfrak{so}(3)`$, снабжённой нормированной евклидовой метрикой $`g_{\mathfrak{so}(3)} = -\frac{1}{2} B`$, трилинейное отображение $`\omega(u, v, w) := g_{\mathfrak{so}(3)}(u, \beta(v, w))`$ является ненулевой $`\mathrm{Ad}`$-инвариантной кососимметрической 3-формой (ориентацией и формой объёма), а скобка $`\beta`$ совпадает со стандартным евклидовым векторным произведением в $`\mathbb{R}^3`$.

Доказательство:
1. Трилинейность следует непосредственно из билинейности $`g_{\mathfrak{so}(3)}`$ и $`\beta`$.
2. Для любых $`u, v \in V`$ кососимметричность $`\beta`$ даёт $`\omega(u, v, v) = g_{\mathfrak{so}(3)}(u, \beta(v, v)) = 0`$.
3. Из инфинитезимальной $`\mathrm{Ad}`$-инвариантности $`g_{\mathfrak{so}(3)}`$ при $`u = v`$ получаем:

   ```math
   \omega(u, u, w) = g_{\mathfrak{so}(3)}(u, [u, w]) = -g_{\mathfrak{so}(3)}([u, u], w) = 0.
   ```

   Поскольку $`\omega`$ обращается в ноль при совпадении любых двух соседних аргументов, $`\omega \in \Lambda^3 V^*`$ полностью кососимметрична.
4. В ориентированном ортонормированном базисе $`\{e_1, e_2, e_3\}`$ с $`[e_i, e_j] = \varepsilon_{ijk} e_k`$ имеем $`\omega(e_1, e_2, e_3) = g_{\mathfrak{so}(3)}(e_1, e_1) = 1 \neq 0`$, а соотношение $`g_{\mathfrak{so}(3)}(w, \beta(u, v)) = \omega(w, u, v)`$ однозначно задаёт стандартное ориентированное векторное произведение $`u \times v`$ в $`\mathbb{R}^3`$. $`\blacksquare`$

---

### 7. Теорема 4 (Каноническая спинорная реализация плоского 4D-пространства Минковского $`\mathbb{R}^{1,3}`$)

Утверждение: Односвязная группа Ли $`\mathrm{SL}(2, \mathbb{C})`$, отвечающая общей комплексификации $`V_{\mathbb{C}} \cong \mathfrak{sl}(2, \mathbb{C})`$ обеих ветвей селектора, канонически действует на вещественном векторном пространстве $`\mathcal{H}_2(\mathbb{C})`$ эрмитовых матриц $`2 \times 2`$. Это пространство имеет вещественную размерность $`4`$, а определитель $`\det(X)`$ задаёт на нём $`\mathrm{SL}(2, \mathbb{C})`$-инвариантную метрику Минковского сигнатуры $`(1, 3)`$, индуцируя двулистное накрытие $`\mathrm{SL}(2, \mathbb{C}) \to \mathrm{SO}^+(1, 3)`$.

Замечание: Эта теорема строит каноническую четырёхмерную лоренцеву реализацию $`V_{\mathbb{C}}`$. Доказательство того, что физическое пространство-время обязано реализовывать именно это представление (а не какое-либо иное представление $`\mathrm{SL}(2, \mathbb{C})`$), требует дополнительного принципа отбора (см. Открытый мост A).

Доказательство:
1. Пусть $`\mathcal{H}_2(\mathbb{C}) := \{X \in M_2(\mathbb{C}) \mid X^\dagger = X\}`$. Любая матрица $`X \in \mathcal{H}_2(\mathbb{C})`$ однозначно раскладывается над $`\mathbb{R}`$ по базису Паули $`\{I, \sigma_1, \sigma_2, \sigma_3\}`$:

   ```math
   X = x^0 I + x^1 \sigma_1 + x^2 \sigma_2 + x^3 \sigma_3 = \begin{pmatrix} x^0 + x^3 & x^1 - i x^2 \\ x^1 + i x^2 & x^0 - x^3 \end{pmatrix}, \qquad (x^0, x^1, x^2, x^3) \in \mathbb{R}^4.
   ```

   Отсюда $`\dim_{\mathbb{R}} \mathcal{H}_2(\mathbb{C}) = 4`$.
2. Определитель задаёт на $`\mathcal{H}_2(\mathbb{C})`$ вещественную квадратичную форму:

   ```math
   Q(X) := \det(X) = (x^0)^2 - (x^1)^2 - (x^2)^2 - (x^3)^2,
   ```

   поляризация которой $`\eta(X, Y) := \frac{1}{2}\big(Q(X + Y) - Q(X) - Q(Y)\big)`$ является плоским скалярным произведением Минковского сигнатуры $`(1, 3)`$.
3. Определим действие $`A \in \mathrm{SL}(2, \mathbb{C})`$ на $`\mathcal{H}_2(\mathbb{C})`$ формулой $`\Phi_A(X) := A X A^\dagger`$. Поскольку $`(A X A^\dagger)^\dagger = A X^\dagger A^\dagger = A X A^\dagger`$, действие сохраняет $`\mathcal{H}_2(\mathbb{C})`$. Кроме того,

   ```math
   \det(\Phi_A(X)) = \det(A)\det(X)\overline{\det(A)} = |\det A|^2 \det(X) = \det(X).
   ```

   Таким образом, $`\Phi : \mathrm{SL}(2, \mathbb{C}) \to \mathrm{SO}^+(1, 3)`$ — сюръективный гомоморфизм групп Ли с ядром $`\{\pm I\}`$, реализующий $`\mathcal{H}_2(\mathbb{C})`$ как плоское 4D-пространство Минковского $`\mathbb{R}^{1,3}`$. $`\blacksquare`$

---

### 8. Теорема 5 (Дискретный спектр Казимира конечномерных неприводимых представлений)

Утверждение: В универсальной обёртывающей алгебре $`U(\mathfrak{so}(3))`$ компактной ветви квадратичный элемент Казимира $`C_2 := -(e_1^2 + e_2^2 + e_3^2)`$ принадлежит центру $`Z(U(\mathfrak{so}(3)))`$. На каждом конечномерном неприводимом представлении $`W_j`$ комплексифицированной алгебры Ли $`\mathfrak{so}(3)_{\mathbb{C}} \cong \mathfrak{sl}(2, \mathbb{C})`$ старший вес равен $`j \in \frac{1}{2}\mathbb{Z}_{\ge 0}`$ ($`\dim_{\mathbb{C}} W_j = 2j + 1`$), а оператор $`C_2`$ действует как дискретный скалярный инвариант:

$$
C_2\vert_{W_j} = j(j + 1)\,\mathrm{Id}_{W_j}.
$$

Полуцелые представления ($`j \in \mathbb{Z}_{\ge 0} + \frac{1}{2}`$) интегрируются до глобальных представлений односвязного накрытия $`\mathrm{SU}(2)`$, тогда как на группу $`\mathrm{SO}(3)`$ интегрируются только целочисленные представления ($`j \in \mathbb{Z}_{\ge 0}`$).

Замечание: Это утверждение устанавливает дискретность меток конечномерных неприводимых представлений алгебры селектора. Вывод физического квантования спина в TPB дополнительно требует обосновать, почему физические состояния обязаны реализовывать именно эти представления.

Доказательство:
1. Используя $`[e_i, e_j] = \varepsilon_{ijk} e_k`$ в $`U(\mathfrak{so}(3))`$, проверяем центральность для $`e_1`$:

   ```math
   [e_1, e_2^2 + e_3^2] = [e_1, e_2]e_2 + e_2[e_1, e_2] + [e_1, e_3]e_3 + e_3[e_1, e_3] = e_3 e_2 + e_2 e_3 - e_2 e_3 - e_3 e_2 = 0.
   ```

   Так как $`[e_1, e_1^2] = 0`$, получаем $`[e_1, C_2] = 0`$, и по циклической симметрии $`[e_k, C_2] = 0`$ для $`k = 1, 2, 3`$. Значит, $`C_2 \in Z(U(\mathfrak{so}(3)))`$.
2. Переходя к комплексифицированному базису $`J_k := i e_k`$ ($`[J_1, J_2] = i J_3`$ циклически) и лестничным операторам $`J_\pm := J_1 \pm i J_2`$, имеем $`C_2 = J_1^2 + J_2^2 + J_3^2 = J_- J_+ + J_3^2 + J_3`$.
3. По классификации конечномерных неприводимых представлений $`\mathfrak{sl}(2, \mathbb{C})`$ каждое $`W_j`$ содержит единственный (с точностью до скаляра) вектор старшего веса $`v_j \neq 0`$, удовлетворяющий $`J_+ v_j = 0`$ и $`J_3 v_j = j v_j`$ для $`j \in \{0, \frac{1}{2}, 1, \frac{3}{2}, \dots\}`$. Действие $`C_2`$ на $`v_j`$ даёт:

   ```math
   C_2 v_j = (J_- J_+ + J_3^2 + J_3) v_j = j(j + 1) v_j.
   ```

   Поскольку $`C_2`$ коммутирует с действием представления, а $`W_j`$ неприводимо над $`\mathbb{C}`$, на всём $`W_j`$ выполняется $`C_2 = j(j + 1)\,\mathrm{Id}_{W_j}`$. При действии $`\exp(2\pi i J_3)`$ пространство $`W_j`$ преобразуется с множителем $`(-1)^{2j}`$, который равен $`+1`$ на $`\mathrm{SO}(3)`$ тогда и только тогда, когда $`j \in \mathbb{Z}_{\ge 0}`$. $`\blacksquare`$

---

## Часть III. Открытая исследовательская программа (мосты к искривлённой 4D-физике и космологии)

Следующие пункты фиксируют открытую математическую программу, необходимую для перехода от доказанного алгебраического ядра (Теоремы 1–5) к искривлённому четырёхмерному пространству-времени и космологическим наблюдаемым:

1. Открытый мост A (от спинорной реализации $`\mathbb{R}^{1,3}`$ к искривлённому 4D-многообразию $`M^4`$):
   - Доказанная основа: Теорема 4 даёт каноническую спинорную реализацию $`\mathbb{R}^{1,3} \cong \mathcal{H}_2(\mathbb{C})`$ с лоренцевой симметрией $`\mathrm{SO}^+(1, 3)`$ из $`V_{\mathbb{C}} \cong \mathfrak{sl}(2, \mathbb{C})`$.
   - Открытая задача: установить принцип отбора, выделяющий именно $`\mathcal{H}_2(\mathbb{C})`$, и сформулировать точные геометрические условия припайки (главное $`\mathrm{SO}^+(1, 3)`$-расслоение и корепер $`e^a_\mu`$), показывающие, как реляционные обновления (Уровень 4) склеивают локальные плоские слои Минковского в искривлённое 4D-многообразие наблюдателя $`(M^4, g_{\mu\nu})`$ с метрикой $`g_{\mu\nu} = \eta_{ab}\, e^a_\mu e^b_\nu`$.

2. Открытый мост B (вариационный принцип и космологический член $`KR_E`$):
   - Открытая задача: явно определить функциональную плотность $`\rho_{KR_E}`$ неактуализированных перспектив и доказать, что стационарность действия реляционной согласованности ($`KR_C + KR_E`$) однозначно выделяет действие Эйнштейна — Палатини:

     ```math
     S[e, \omega] = \frac{1}{16\pi G} \int_{M^4} \left( \frac{1}{2}\varepsilon_{abcd}\, e^a \wedge e^b \wedge R^{cd} - \frac{\Lambda_{KR_E}}{12}\varepsilon_{abcd}\, e^a \wedge e^b \wedge e^c \wedge e^d \right) + S_{\mathrm{matter}},
     ```

     выводя масштаб или значение $`\Lambda_{KR_E}`$ из первых принципов, а не вводя его феноменологически.

3. Открытый мост C (сохранение перспективного заряда на горизонтах):
   - Открытая задача: определить сохраняющийся заряд Нётер или Комара $`Q_{\mathrm{TPB}}`$, связанный с $`KR_E`$, и доказать закон его сохранения через горизонты Киллинга $`\mathcal{H}`$, где локальная внутренняя различимость вырождается ($`g(\xi, \xi) \to 0`$).
