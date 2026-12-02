# Streaming coherent compression and the exact entropy benchmark

[Model](MODEL.md) · [Results](results.md) · [Minimum memory](coherent_memory.md) · [Sources](../references/PRIORITY.md)

## The global lower bound is inherited

For Haar-distributed pure qubits,

```math
\int P^{\otimes N}\,dP=\frac{\Pi_N}{N+1},
\qquad S\!\left(\frac{\Pi_N}{N+1}\right)=\ln(N+1).
```

Even an unrestricted collective controller that returns its ancillas cannot extract more than k_B T times [N ln 2 - ln(N+1)] from this ensemble. Apply the Gibbs entropy bound to all specimens and returned registers together; the outgoing N-qubit entropy is at most N ln 2. This gives the Haar-average deficit lower bound ln(N+1), and therefore the same minimax lower bound.

The symmetric-subspace formula and its use as a Haar erasure/work benchmark are established results. In particular, Zhao, Zhang, and Preskill give the general-dimensional Haar erasure cost. The issue here is not rediscovering that entropy, but attaining it while releasing each specimen before the next arrives.

## A causal compressor

Reserve a register M of dimension N, initially |0>. For a pure qubit |psi> = alpha|0> + beta|1> and t at most N−1, define

```math
|C_t(\psi)\rangle
=\sum_{k=0}^t\sqrt{\binom tk}\,\alpha^{t-k}\beta^k|k\rangle_M.
```

Suppose that before arrival t, M holds C_(t-1). For t from 1 through N, the following t+1 states in M tensor S_t are orthonormal:

```math
|v_{t,k}\rangle
=\sqrt{\frac{t-k}{t}}|k\rangle_M|0\rangle_{S_t}
+\sqrt{\frac{k}{t}}|k-1\rangle_M|1\rangle_{S_t},
\qquad 0\le k\le t,
```

where a term with zero coefficient is omitted. Their orthonormality follows from their disjoint computational supports and unit norms. The actual input has the expansion below. For t=N, interpret C_N as its column of symmetric-basis amplitudes when writing the expansion, since M alone has room for only N levels.

```math
|C_{t-1}(\psi)\rangle|\psi\rangle
=\sum_{k=0}^t\sqrt{\binom tk}\,\alpha^{t-k}\beta^k|v_{t,k}\rangle.
```

For t at most N−1, choose a known unitary U_t sending every v_(t,k) to |k>_M|0>_S. An isometry between these equal-dimensional orthonormal sets extends to a unitary on the whole fixed register. It is independent of alpha and beta. It produces

```math
U_t\bigl(|C_{t-1}(\psi)\rangle|\psi\rangle\bigr)
=|C_t(\psi)\rangle|0\rangle.
```

The just-processed specimen is now pure and independent of M. Expand it isothermally to I/2, extracting k_B T ln 2, and discard it. Only M persists. This induction releases each of the first N−1 specimens before its successor arrives.

## Close the cycle on the last arrival

With specimen $`S_N`$ present, the $`N+1`$ known vectors $`v_{N,k}`$ span the active subspace of the joint system $`M S_N`$. It fits in the joint dimension $`2N`$. The [Haar moment identity](classical_lower.md#2-the-inherited-posterior-identity) makes the Haar input uniform on this subspace. For every fixed input, one may first depolarize within the same subspace at zero energy exchange, using a fresh randomizer and returning it to the bath. This produces the same known uniform state for each input.

Reset the uniform joint state to the pure product with both registers in their zero basis states. This takes ideal work $`k_{\rm B}T\ln(N+1)`$. A known basis change and the usual quasistatic reset implement this on the active subspace. Then expand the outgoing specimen to $`I/2`$, extracting $`k_{\rm B}T\ln 2`$ in the same round. The initially pure memory is returned and the last specimen leaves. Including the work from the first $`N-1`$ pure specimens, the net dimensionless deficit is $`\ln(N+1)`$ for each fixed pure input.

For $`N=1`$, the persistent register is trivial and the last-round cycle already gives the optimum. For any $`N`$, only $`N`$ levels cross a boundary; the $`N+1`$ active levels occur jointly with the last specimen while it is accessible. The [memory converse](coherent_memory.md) shows that fewer than $`N`$ persistent levels cannot achieve the same expected work, even with unrestricted returned classical records.

The compressor is a standard symmetric-state/Schur-compression mechanism made explicit for this chronological task. Its information-theoretic memory bound does not include a claimed optimal gate synthesis, geometric locality, protected storage, or finite-power implementation.
