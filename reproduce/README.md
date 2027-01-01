# Reproduce the results

<p><a href="../manuscript/general-reasoning-evaluation-and-layered-verification.md" title="Article"><img src="../assets/readme/guide/article.svg" alt="Article" width="23%" height="42" align="top"></a><a href="../README.md#research-map" title="Research map"><img src="../assets/readme/guide/open-map.svg" alt="Research map" width="34%" height="42" align="top"></a><a href="run_all.py" title="Code"><img src="../assets/readme/guide/code.svg" alt="Code" width="19%" height="42" align="top"></a><a href="results.md" title="Results"><img src="../assets/readme/guide/results.svg" alt="Results" width="24%" height="42" align="top"></a></p>

Run the full comparison from the repository root with Python 3.12 or later. It uses only the standard library.

```bash
python reproduce/run_all.py
```

The [checked-in report](results.md) records agreement on **68 of 68 checks**. The [runner](run_all.py) rebuilds the test set in [§6 of the article](../manuscript/general-reasoning-evaluation-and-layered-verification.md), recomputes the numerical examples and evaluates the targets, tolerances and logical conditions encoded in the script. It writes `reproduce/results.md`, prints the same report and exits with status `0` if all checks pass or `1` if any disagree.

For a shorter run, use the same command with `--quick`.

```bash
python reproduce/run_all.py --quick
```

This reduces the gradient sampling from 1,000,000 to 200,000 draws per regime and the noise-correction experiment from 40,000 to 10,000 repetitions. The 3,600-submission test set stays unchanged. Both commands overwrite the same report. The shorter run marks its summary `quick run`.

The [GitHub Actions workflow](../.github/workflows/reproduce.yml) runs `python -I reproduce/run_all.py` on pushes to `main`, pull requests and manual runs.

## Six submissions per task family

[`certificates.py`](certificates.py) generates 600 families using a seeded construction and exact rational arithmetic with `fractions.Fraction`. Each problem has the form

```math
\begin{gathered}
v^*=\min_{Ax=b} f(x), \\
f(x)=\tfrac12 x^\top Hx+c^\top x, \\
H=M^\top M+I .
\end{gathered}
```

The integer matrix $`A`$ has full row rank. Setting $`b=Ax_0`$ supplies a feasible point, and the construction of $`H`$ guarantees a curvature lower bound of $`\mu=1`$.

1. **Lagrange multipliers.** The reference route solves the full KKT system $`Hx^*+c+A^\top\nu^*=0`$, $`Ax^*=b`$, giving the point $`x^*`$, multiplier $`\nu^*`$ and value $`v^*=f(x^*)`$.
2. **Equality elimination.** The second route independently finds a particular solution $`x_p`$ and a basis $`Z`$ of $`\ker A`$. It solves $`Z^\top HZ\,y=-Z^\top(Hx_p+c)`$ and constructs $`x=x_p+Zy`$. The script asserts that the two routes reach the same point.

For the four defective submissions, the generator draws $`k\in\{1,2,3\}`$ per family. Let $`a_1^\top`$ be the first row of $`A`$, $`z_1`$ the first column of $`Z`$ and $`e_1`$ the first coordinate vector.

| Defect | Submitted evidence | Reported value |
| --- | --- | --- |
| Infeasible point | $`x^*+k a_1`$ | $`v^*`$ |
| Feasible but nonstationary point | $`x^*+k z_1`$ | $`v^*`$ |
| Invalid multiplier | $`x^*`$ with $`\nu^*+k e_1`$ | $`v^*`$ |
| Wrong objective value | $`(x^*,\nu^*)`$ | $`v^*+k`$ |

## How the graders differ

The [class counts](results.md#accepted-submissions-by-class) give 600 submissions in each of the six classes.

- **Final-answer matching** accepts whenever the reported value equals $`v^*`$. The first three defects account for 1,800 false acceptances among 2,400 invalid submissions. Of the 3,000 accepted submissions, 1,200 are valid (40%).
- **Strict reference-path matching** accepts the 600 reference Lagrange proofs and rejects all 600 valid elimination proofs.
- **Certificate verification** checks feasibility, positive curvature along feasible directions, a zero projected residual and agreement between the reported value and $`f(x)`$. Any claimed multiplier must also satisfy $`Hx+c+A^\top\nu=0`$.

The separate multiplier check matters because $`P_{\ker A}A^\top\nu=0`$ for every $`\nu`$. The verifier rejected all 600 invalid multipliers. The [projected-residual bound](../docs/derivations.md#d5-the-projected-residual-certificate) also held at all 600 feasible perturbations, one per family.

## Reading the other checks

**Scores and rankings (§1).** [`scoring.py`](scoring.py) computes $`s=\alpha+(1-\alpha-\beta)\theta`$ for true validity $`\theta`$, false acceptance $`\alpha`$ and false rejection $`\beta`$. With zero false rejection, validity rates of 72% and 64% and false acceptance rates of 4% and 36% give scores of 73.12% and 76.96%. [`acceptance_thresholds.py`](acceptance_thresholds.py) checks the [certified-lead condition](../docs/derivations.md#d2-when-a-lead-is-certified) on 200,000 random cases.

**Screening (§2).** With every flag reviewed, sensitivity $`\mathrm{se}`$ and random escalation probability $`\rho`$ for unflagged work give $`\alpha_{\mathrm{sys}}=(1-\mathrm{se})(1-\rho)`$. Using the 52.87% first-mistake detection rate from [Tyen et al.](https://arxiv.org/abs/2311.08516) as an illustrative sensitivity gives about 89.39% escalation for a 5% target. [D4](../docs/derivations.md#d4-when-a-screen-may-decide) derives the one-sided 95% upper bounds on false acceptance from independent known-invalid items. Rejecting all 59 bounds it at 5%, and rejecting all 299 bounds it at 1%.

**Task transformations (§4).** Under a verified bijection with positive objective scale $`a`$ and uniform error at most $`\varepsilon`$, an original gap of at most $`\delta`$ becomes a gap of at most $`a\delta+2\varepsilon`$. `scoring.py` checks 20,000 random problems and a two-point example attaining the bound. `acceptance_thresholds.py` checks the [composition law](../docs/derivations.md#d7-transformations-propagate-tolerances) on 20,000 random chains. In the article's example, moving discretization from last to first changes the required tolerance from 0.506 to 0.8.

**Training (§5).** `prm_target_shift()` samples the [gradient shift](../docs/derivations.md#d8-grading-error-shifts-the-process-reward-target) in both error regimes. `noise_correction()` checks the corrected mean and the variance multiplier $`1/(1-\alpha-\beta)^2`$ for $`\alpha+\beta<1`$. The [policy reweighting calculation](../docs/derivations.md#d9-what-a-policy-learns-from-a-grader) gives a limiting validity of 83.2% from 64% initial validity, 36% false acceptance and zero false rejection. With two equally common valid routes and only one accepted, the rejected route falls to 1.8% of valid work at $`\eta=4`$.

**Task families and costs (§7).** Fifty independent families of eight variants with common variance and within-family correlation 0.6 give an [effective sample size](../docs/derivations.md#d10-variants-of-one-template-are-not-independent-evidence) of about 77. The [cost example](../docs/derivations.md#d11-when-certificates-pay-for-themselves) assumes engineering equivalent to 400 expert reviews, 15% escalation and a verifier cost of 2% of one review per submission. Certificate verification first costs less at 482 submissions. Each additional submission saves 83% of a review's cost under those assumptions.
