# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Alvarez–Losada–Portesi–Bosyk on simultaneous convergence of the coherence vector and spectrum to the majorization bottom

## Original statement

    Does there exist a fixed integer $d \ge 2$ and a sequence of density matrices $(\rho_n)_{n\in\mathbb N}$ on $\mathbb C^d$ whose coherence vectors $\nu(\rho_n)$ and decreasing spectra $\lambda(\rho_n)$ both converge componentwise to the uniform vector $\mathbf{0}_d=(1/d,\ldots,1/d)$?
    
    Equivalently, can such a sequence satisfy
    $$\lim_{n\to\infty}\nu_1(\rho_n)\lambda_1(\rho_n)=\frac{1}{d^2}\,?$$

## Source or original work

    Yanet Alvarez, Marcelo Losada, Mariela Portesi and Gustavo M Bosyk, “Complementarity between quantum coherence and mixedness: a majorization approach,” Communications in Theoretical Physics 75(5), 055102 (2023), DOI 10.1088/1572-9494/acc92f. Journal pp. 4–5, the closing paragraph of Section 3.1 and Lemma 2 in Section 3.2.

## Definitions and assumptions

    Use a single orthonormal incoherent basis for the whole sequence. Each $\rho_n$ is a complex positive semidefinite matrix of trace one. The vector $\lambda(\rho)$ lists the eigenvalues of $\rho$ in decreasing order, with $\lambda_1(\rho)$ denoting its largest eigenvalue.
    
    For each finite pure-state decomposition $\rho=\sum_j p_j\psi_j\psi_j^*$, the weights $p_j$ are nonnegative and sum to one, and the vectors $\psi_j$ have norm one. In the fixed basis, let $\mu^\downarrow(\psi_j)$ be the decreasing rearrangement of the squared moduli of the coordinates of $\psi_j$. The coherence vector $\nu(\rho)$ is the least upper bound in the majorization order on decreasing probability vectors of all ensemble averages $\sum_jp_j\mu^\downarrow(\psi_j)$. In this order an upper bound has at least as large a sum of its first $k$ entries for every $k$. The first entry $\nu_1(\rho)$ is the largest component.
