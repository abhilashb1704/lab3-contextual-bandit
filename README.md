# Student Submission Checklist (Lab 3)

Before submitting your Lab 3 assignment, ensure that **all items below are completed**. Submissions that do not follow this checklist may receive partial or no credit.

---

## 🔹 Repository and Branching

* [ ] The repository is correctly created on GitHub.
* [ ] All work is committed to **exactly one branch** named
  `firstname_U20230xxx`.
* [ ] **No work is pushed to `master`**.
* [ ] The correct branch is pushed to GitHub.

---

## 🔹 Notebook Submission

* [ ] Exactly **one** Jupyter Notebook (`.ipynb`) is submitted.
* [ ] The notebook is placed at the **root of the repository**.
* [ ] The notebook is named **exactly**:
  `lab3_results_<roll_number>.ipynb`.
* [ ] The notebook runs **top to bottom without errors**.
* [ ] All outputs (plots, tables, metrics) are visible in the notebook.

---

## 🔹 Sampler Usage

* [ ] The provided `sampler` package is used **without modification**.
* [ ] The sampler is initialized using your correct roll number `i`.
* [ ] Rewards are obtained **only** via `sampler.sample(j)`.
* [ ] No hard-coded or synthetic rewards are used.

---

## 🔹 Contextual Bandit Implementation

* [ ] User category is treated as the **context**.
* [ ] News category is treated as the **bandit arm**.
* [ ] The arm index mapping follows the specification in the lab handout.
* [ ] All three algorithms are implemented:

  * Epsilon-Greedy
  * Upper Confidence Bound (UCB)
  * SoftMax

---

## 🔹 Evaluation and Plots

* [ ] Classification accuracy is reported on `test_users.csv`.
* [ ] Reinforcement learning simulation is run for **T = 10,000 steps**.
* [ ] Plots include:

  * Average Reward vs. Time (per context)
  * Hyperparameter comparison plots
* [ ] All plots have labeled axes, legends, and titles.

---

## 🔹 README.md Requirements

* [ ] README.md is present at the repository root.
* [ ] It explains the overall approach and design decisions.
* [ ] It summarizes key results and observations.
* [ ] It includes clear instructions to reproduce the experiments.
* [ ] All external references (if any) are properly cited.

---

## Important Note

> Submissions that do not follow the specified branch name, notebook naming convention, or sampler usage rules may not be evaluated.


Final Report – Contextual Bandit News Recommendation System
1. Overview

This project implements a Contextual Multi-Armed Bandit (CMAB) framework to recommend news categories based on predicted user context. The system integrates:

A supervised classifier to detect user type (User1, User2, User3).

Three bandit strategies (Epsilon-Greedy, UCB, and SoftMax).

A reward sampler simulating user engagement.

A recommendation engine combining classification and learned bandit policies.

The experiments were conducted over a time horizon of T = 10,000 steps.

2. Classification Performance

A Decision Tree classifier was trained using an 80/20 train-validation split.

Validation Accuracy: 0.8725

The classifier predicts user context, which determines which bandit policy is used.

Classification accuracy directly impacts the final reward, since incorrect context predictions lead to suboptimal arm selection.

Overall, the classifier provided reliable context detection, enabling effective contextual bandit learning.

3. Bandit Algorithm Comparison
3.1 Epsilon-Greedy

Tested values: ε ∈ {0.01, 0.1, 0.2}

Smaller ε reduced exploration and led to faster convergence.

Larger ε increased exploration but slowed convergence.

Best-performing configuration: ε = 0.01

Final Average Reward: ~5.7

Epsilon-Greedy is simple and effective but sensitive to the choice of ε. A fixed exploration rate may either under-explore or over-explore depending on the environment.

3.2 Upper Confidence Bound (UCB)

Tested values: C ∈ {0.5, 1, 2}

UCB dynamically adjusts exploration using confidence intervals.

It prioritizes arms with high uncertainty.

Best-performing configuration: C = 0.5

Final Average Reward: ~5.95

UCB consistently outperformed Epsilon-Greedy across all tested hyperparameters. Its adaptive exploration strategy allows more efficient learning and better long-term reward maximization.

3.3 SoftMax (τ = 1)

SoftMax selects arms probabilistically based on estimated rewards.

Provides smooth exploration.

Achieved competitive but slightly lower final performance compared to UCB.

SoftMax offers stable behavior but may converge more slowly when reward gaps are significant.

4. Hyperparameter Sensitivity

Epsilon-Greedy is highly sensitive to ε.
Too small → insufficient exploration.
Too large → slow convergence.

UCB depends on proper tuning of C.
Moderate C values provided the best balance.

SoftMax depends on temperature τ.
Fixed τ = 1 provided stable performance.

Among all tested configurations, UCB showed the least sensitivity and most stable performance.

5. Per-Context Observations

All three algorithms learned distinct reward structures across User1, User2, and User3.

UCB demonstrated faster convergence in all contexts.

Performance varied slightly across contexts, indicating differences in reward distributions.

This validates the importance of contextual modeling rather than a single global bandit.

6. Overall Comparison
Algorithm	Strength	Limitation	Final Performance
Epsilon-Greedy	Simple, fast	Fixed exploration rate	Moderate
UCB	Adaptive exploration	Slightly more complex	Best
SoftMax	Smooth probabilistic selection	Slower convergence	Competitive

Best Overall Algorithm: UCB

UCB achieved the highest final average reward and demonstrated consistent performance across hyperparameters.

7. Conclusion

The UCB algorithm proved to be the most effective strategy for this contextual news recommendation problem. Its confidence-bound driven exploration enabled efficient learning and superior reward maximization.

The overall system performance is influenced by both:

Context classification accuracy

Bandit policy effectiveness

Future improvements may include:

Decaying exploration schedules

Thompson Sampling

More expressive context models

This implementation successfully demonstrates how contextual bandits can be applied to personalized recommendation systems.

