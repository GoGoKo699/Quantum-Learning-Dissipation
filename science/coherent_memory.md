# How much coherent memory does optimal work require?

[Model](MODEL.md) · [Results](results.md) · [Attaining construction](coherent.md)

Suppose a register of dimension at most $`D`$ can retain quantum information at each boundary between specimens. The controller may also keep an unrestricted classical record, returned with the register. For $`N`$ copies of a fixed unknown pure qubit, the optimum deficit $`\ln(N+1)`$ is attainable exactly when $`D\ge N`$. A smaller coherent register incurs a positive excess even in the ideal expected-work limit:

```math
D_{\rm Q}^{\rm av}(N;D)-\ln(N+1)
\;\ge\;
\sum_{t=1}^{N}\frac{2(t-D)_+}{t^2(t+1)},
\qquad (u)_+=\max(u,0).
```

The second argument $`D`$ specifies the allowed coherent dimension. The same lower bound holds for the minimax deficit. The sum is an explicit lower bound on the excess. Determining the optimum below the threshold requires more than this estimate.

## Each cut charges lost correlations

Draw the unknown state from Haar measure. Let $`B_t`$ be the incoming specimen in round $`t`$, $`A_{\lt t}`$ the original first $`t-1`$ copies, and $`M_{t-1}`$ the whole retained controller immediately before the arrival. The joint $`M_{t-1}B_t`$ state is obtained by applying a channel on $`A_{\lt t}`$ to the Haar-averaged input marginal. The channel includes every earlier adaptive operation, fresh independent ancillary state and discard.

For a round with outgoing qubit $`O_t`$, the [Gibbs work bound](MODEL.md#thermodynamic-convention) and subadditivity give

```math
\beta\mathbb E W_t
\le \ln 2 + S(M_t)-S(M_{t-1})-S(B_t|M_{t-1}).
```

Returning $`M_N`$ contributes at most $`S(M_0)-S(M_N)`$ to dimensionless work. The sum therefore bounds the deficit below by the sum of conditional entropies $`S(B_t|M_{t-1})`$. The chain rule on the input copies gives $`\sum_t S(B_t|A_{\lt t})=\ln(N+1)`$ because their joint Haar average is uniform on the symmetric subspace. Thus

```math
D_{\rm Q}^{\rm av}(N;D)-\ln(N+1)
\;\ge\;
\inf_{\rm protocols}\sum_{t=1}^N
\bigl[I(A_{\lt t}:B_t)-I(M_{t-1}:B_t)\bigr].
```

Every summand is nonnegative by data processing. The final restoration can occur during the last round by taking $`M_N`$ already returned. This entropy accounting still applies in that case.

## The Haar marginal couples two spin sectors

For one cut with $`t>D`$, abbreviate $`d=t`$ and $`j=(d-1)/2`$. The support $`A`$ of the past state is the spin-$`j`$ symmetric subspace of dimension $`d`$. Write $`J_a`$ for its angular-momentum operators in units of $`\hbar`$, and $`\sigma_a`$ for the three Pauli matrices on the next qubit $`B`$. Set

```math
L=\sum_{a=x,y,z}J_a\otimes\sigma_a .
```

Adding the spin $`1/2`$ to $`j`$ gives total spin $`j+1/2`$ or $`j-1/2`$. Expanding the total squared angular momentum gives eigenvalues $`j`$ and $`-(j+1)`$ for $`L`$ on the two sectors. The upper sector is the fully symmetric $`t`$-qubit subspace of dimension $`d+1`$. The Haar state and the lower-sector projector are therefore

```math
\omega_{AB}=\frac{(j+1)I+L}{d(d+1)},
\qquad
\Pi_-=\frac{jI-L}{d},
\qquad
\omega_A=\frac{I}{d},\quad\omega_B=\frac{I}{2}.
```

The lower sector has probability zero before the memory channel. Its probability after recovery supplies a witness for lost correlations.

## A smaller register forces lower-sector leakage

Let $`\Lambda:A\to M`$ be a memory channel with a classical output and a quantum output of dimension at most $`D`$ for each classical value. Denote the mutual information loss by $`\delta`$. Apply [universal recovery](../references/PRIORITY.md#coherent-memory-and-correlation-compression) for relative-entropy data processing to $`\omega_{AB}`$ and $`\omega_A\otimes\omega_B`$ under $`\Lambda\otimes\operatorname{id}_B`$. The rotated Petz maps for a product reference and this local channel factor as maps on $`M`$ tensored with the identity on $`B`$. Their average supplies a recovery $`\mathcal R:M\to A`$ such that $`\Phi=\mathcal R\circ\Lambda`$ fixes $`I/d`$ and

```math
\delta\ge -2\ln F\bigl(\omega_{AB},(\Phi\otimes\operatorname{id}_B)(\omega_{AB})\bigr),
```

where $`F`$ is root fidelity. For finite records, the memory and recovery each have a Kraus representation per classical value. Composing these representations gives Kraus operators $`K_k`$ for $`\Phi`$ of rank at most $`D`$, regardless of how many classical outcomes occur. The bound below is uniform in the size of this record, so it survives the finite-controller limits in the model.

For an operator $`K`$ on $`A`$, the commutators with the three $`J_a`$ are the generators in the conjugation representation. The spin decomposition of the operator space is the tensor product of spin $`j`$ and its dual, containing spins $`0,1,\ldots,2j`$. Its scalar component is the span of $`I`$. The squared generator sum has eigenvalue $`\ell(\ell+1)`$ on spin $`\ell`$, hence at least $`2`$ on every traceless component. With $`\lVert\cdot\rVert_2`$ the Hilbert–Schmidt norm,

```math
\sum_a\lVert[J_a,K]\rVert_2^2
\ge 2\left(\lVert K\rVert_2^2-\frac{|\operatorname{Tr}K|^2}{d}\right).
```

The trace bound $`|\operatorname{Tr}K_k|\le\lVert K_k\rVert_1\le \sqrt D\,\lVert K_k\rVert_2`$ follows by Cauchy–Schwarz on the nonzero singular values. Trace preservation gives $`\sum_k\lVert K_k\rVert_2^2=d`$. Expanding the commutator norms and using trace preservation and unitality gives

```math
\begin{aligned}
G
&=\sum_a\bigl[\operatorname{Tr}J_a^2-
                     \operatorname{Tr}(J_a\Phi(J_a))\bigr]\\
&=\frac12\sum_{a,k}\lVert[J_a,K_k]\rVert_2^2
\;\ge\; d-D .
\end{aligned}
```

For $`\widetilde\omega=(\Phi\otimes\operatorname{id}_B)(\omega)`$, use $`\operatorname{Tr}(\sigma_a\sigma_b)=2\delta_{ab}`$ and $`\operatorname{Tr}(\Pi_-\omega)=0`$ to obtain

```math
p_-=\operatorname{Tr}(\Pi_-\widetilde\omega)
=\frac{2G}{d^2(d+1)}.
```

Measuring the two spin sectors maps the reference state to the deterministic upper-sector outcome. Root fidelity is monotone under this measurement and is thus at most $`\sqrt{1-p_-}`$ before the measurement. Consequently

```math
\delta\ge -\ln(1-p_-)\ge p_-\ge\frac{2(d-D)}{d^2(d+1)} .
```

Summing over the cuts proves the stated bound. When $`D\lt N`$ the final summand is positive, which precludes equality even along sequences of protocols with arbitrarily many classical outcomes or increasing thermal resources. The [streaming construction](coherent.md) attains the global optimum with dimension $`N`$, and its work guarantee is the same for every fixed input. An implementation with binary quantum registers therefore needs exactly $`\lceil\log_2 N\rceil`$ persistent qubits to reach the optimum.
