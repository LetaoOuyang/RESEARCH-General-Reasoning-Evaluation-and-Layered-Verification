<p align="center"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/RESEARCH-General-Reasoning-Evaluation-and-Layered-Verification/main/assets/cover-mobile.webp"><img src="assets/cover.webp" alt="Cover: General Reasoning Evaluation and Layered Verification" width="100%"></picture></p>

# General Reasoning Evaluation and Layered Verification

**Letao (Theodore) Ouyang** · Researcher · Duke University × Frontier AI Research Laboratory · September 2023 – September 2026

<p><a href="manuscript/general-reasoning-evaluation-and-layered-verification.md" title="Article"><img src="assets/readme/article.svg" alt="Article" width="20%" height="48" align="top"></a><a href="paper/paper.pdf" title="PDF"><img src="assets/readme/pdf.svg" alt="PDF" width="14%" height="48" align="top"></a><a href="reproduce/README.md" title="Reproduce"><img src="assets/readme/reproduce.svg" alt="Reproduce" width="27%" height="48" align="top"></a><a href="reproduce/run_all.py" title="Code"><img src="assets/readme/code.svg" alt="Code" width="17%" height="48" align="top"></a><a href="reproduce/results.md" title="Results"><img src="assets/readme/results.svg" alt="Results" width="22%" height="48" align="top"></a></p>

In a controlled test of 3,600 submissions, the certificate verifier I built **accepted all 1,200 valid proofs and rejected all 2,400 flawed submissions** without consulting a reference solution.

<p><a name="research-map"></a><a href="https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=proof-verification" title="Explore this study in the Research Atlas"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/RESEARCH-General-Reasoning-Evaluation-and-Layered-Verification/main/assets/readme/research-map-mobile.svg"><img src="assets/readme/research-map.svg" alt="How can a grader accept a different proof? 1,800 flawed submissions still reported the right value. Check how each claim follows from its premises. A fixed reference path rejected 600 valid proofs by elimination. Let different methods satisfy the same obligations. One false step breaks its descendants’ support. Other branches can stand. Certify each branch on its own evidence. The verifier kept all 1,200 valid proofs across both methods and rejected all 2,400 flawed ones." width="100%" align="top"></picture></a><br>
<a href="https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=proof-verification&amp;step=R6#path" title="Trace the decision in the interactive atlas"><img src="assets/readme/atlas.svg" alt="Explore the interactive atlas · Expert review" width="54%" height="66" align="top"></a><a href="#argument-network" title="Full research map · 40 steps and 38 connections"><img src="assets/readme/outline.svg" alt="Full research map · 40 steps and 38 connections" width="46%" height="66" align="top"></a></p>

<details>
<summary>How much work still needs a specialist?</summary>

I used a published first-error detection rate of **52.87%** as the screening sensitivity in a calculation. To keep false acceptance at 5%, specialists would still have to check about **89% of unflagged work** at random. That calculation gave the model a screening role and left disputed steps to specialists.

</details>

I constructed the test in exact rational arithmetic across 600 families of strongly convex quadratic programs. Each family has two valid proofs, one using Lagrange multipliers and one eliminating the equality constraints. Three of its four deliberately flawed submissions still report the exact optimal value.

<p align="center"><a href="reproduce/certificates.py"><img src="assets/grading-errors.svg" alt="Final-answer matching accepts 1,800 flawed submissions. Exact reference-path matching rejects 600 valid proofs. Certificate verification makes neither error on this controlled test." width="100%"></a></p>

Final-answer matching admitted **1,800 flawed submissions**. Strict reference-path matching rejected all **600 valid elimination proofs**. The [verification code](reproduce/certificates.py) and [verdicts by class](reproduce/results.md#accepted-submissions-by-class) show how the three rules differ. [All 68 checks](reproduce/results.md) reproduce the article’s figures.

## What a proof has to establish

I designed the acceptance rule around [proof obligations](docs/derivations.md#d3-proof-obligations-soundness-and-failure-propagation). Each claim must follow from the task's assumptions and the claims it depends on. When a step fails, I mark its descendants *unverified*. Independent branches retain their support.

Consider a submission that gives the correct minimizer and objective value but claims an invalid multiplier. For a feasible point $`x`$ with $`Ax=b`$ and a verified curvature lower bound $`\mu>0`$ along feasible directions, the [projected residual](docs/derivations.md#d5-the-projected-residual-certificate) bounds the optimality gap.

```math
\begin{gathered}
0 \le f(x)-v^* \le \frac{\|P_{\ker A}r\|_2^2}{2\mu},\\
r=\nabla f(x)+A^\top\nu .
\end{gathered}
```

Projection removes $`A^\top\nu`$ for every multiplier $`\nu`$. A zero projected residual certifies the point. To verify a claimed multiplier, I also check $`r=0`$. A proof by elimination needs no multiplier.

The [same certificate template](docs/derivations.md#d6-the-certificate-template-for-other-task-types) covers convex programs, linear systems, symmetric eigenvalue problems and fixed points of contractions.

## How grading errors affect decisions

**Specialist review.** In the [three-layer design](docs/design-notes.md), code and certificates check formal obligations, an LLM flags gaps and specialists adjudicate disputed claims. Suppose specialists review every flag and their verdicts serve as the reference. At 90% screening sensitivity, a 5% false-acceptance target still requires random review of [at least half the unflagged steps](docs/derivations.md#d4-when-a-screen-may-decide).

**Rankings.** Suppose both models have zero false rejection and false acceptance rates bounded by $`\bar\alpha`$. A lead of $`g`$ over a rival scoring $`s_B`$ [certifies the ranking](docs/derivations.md#d2-when-a-lead-is-certified) exactly when $`\bar\alpha < g/(1-s_B)`$. A three-point lead requires a bound below 15% against an 80% score and below 6% against a 50% score.

**Training.** The [policy model](docs/derivations.md#d9-what-a-policy-learns-from-a-grader) reweights trajectories by $`e^{\eta V}`$ for a binary acceptance verdict $`V`$. As $`\eta`$ grows, the score approaches 100%. True validity approaches the grader's positive predictive value under the starting policy. For this test mix the limit is **40%** with final-answer matching and **100%** with either of the other graders. Strict path matching loses the elimination route in the limit. Certificate verification retains both routes.

<p><a name="argument-network"></a><a href="assets/route.webp"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/RESEARCH-General-Reasoning-Evaluation-and-Layered-Verification/main/assets/readme/network.svg"><img src="assets/route.webp" alt="How can a grader accept a different proof? The full network links 40 steps of the argument. The accompanying research notes explain each connection." width="100%"></picture></a></p>

[Read the reasoning behind each connection](docs/research-route.md) · [Explore the interactive map](https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=proof-verification&view=map#path)

## From the test to weekly reviews

Our team produced roughly 500 scientific reasoning tasks a week. I cross-checked visible reasoning against tool calls, return values and intermediate outputs, recording correctness, compliance and efficiency separately. Later programs reused the layered design.

The [research route](docs/research-route.md) traces how the findings changed the design. The [literature review](docs/literature.md) and [bibliography](docs/bibliography.md) place the work alongside process supervision and certifying algorithms.

I developed this approach through a Duke University collaboration with a frontier AI research laboratory. The public [test set](reproduce/certificates.py) uses controlled cases. The partner’s identity and production records are covered by a nondisclosure agreement.

<details>
<summary>Proofs and research notes</summary>

- [Derivations](docs/derivations.md)
- [Research notes](docs/research-route.md)

</details>

## Citation

Letao (Theodore) Ouyang, [*General Reasoning Evaluation and Layered Verification*](https://www.theodoreoy.com/experience/general-reasoning-evaluation-and-layered-verification/) (Duke University, 2026). See [CITATION.cff](CITATION.cff).

<p align="center"><sub><a href="mailto:theodore.oy2025@gmail.com">theodore.oy2025@gmail.com</a> · <a href="mailto:10@alumni.duke.edu">10@alumni.duke.edu</a></sub></p>

© Letao (Theodore) Ouyang. All rights reserved.
