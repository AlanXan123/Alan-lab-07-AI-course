# JUSTIFICATION — which route, and why

## 1. What was held identical

I implemented `bellman_backup`, `epsilon_greedy` and `q_update`. The shop, transition model, training drivers, sweep, scorer and comparison/export functions were supplied. I ran the notebook in order, one cell at a time, after committing the decomposition.

The saved outputs show that all supplied checks passed. The backup checks cover output shape, zero and constant value vectors, and a nonconstant value vector checked directly against daily shop outcomes. The Q-learning checks cover greedy action selection, legal and varied exploration, mixed exploration/exploitation, the numerical update and changing only the selected table entry. These checks support correct implementation of the tested operations; they do not prove that finite Q-learning training reaches an optimal policy or that the shop represents a real business.

All routes were evaluated on the same shop within each comparison, with gamma = 0.95, starting stock 5 and the same exact expected discounted return for the continuing shop. Part 1 defines these settings. Parts 3 and 4b use seeds 0 through 9 for both stochastic routes; value iteration is deterministic and runs once. Policy evaluation has no simulation noise, but learned policies can vary by seed.

Training resources were different: the main comparisons give the sweep 33,000 simulated days and Q-learning 100,000 days per run. Value iteration receives the model and uses no sampled days. Part 4c addresses experience budgets separately, with the actual sweep days explicitly reported.

## 2. Why each route behaves as it does

**Order-up-to sweep uses simulation-based search over a restricted policy family.** It compares candidate stock targets and chooses the best estimated one. Without a delivery fee, its family contains the optimal policy: all runs selected level 4 and achieved the reference score. With a fixed fee, ordering whenever stock falls below a target can pay for delivery too frequently. The optimum can instead wait for a lower reorder threshold and then replenish to a higher target. More simulations can improve target selection, but cannot remove this restriction. Without a representative simulator, even a well-estimated candidate can be unsuitable for the actual shop.

**Value iteration applies the Bellman optimality principle to a known model.** The backup combines the expected immediate reward with discounted expected next-state value, then the driver takes the best legal action. In a finite discounted MDP with bounded rewards, the Bellman optimality operator is a contraction, so repeated backups converge to the unique optimal value function. The numerical stopping rule gives an approximation to that limit. Its policy changed from replenishing to 4 when stock is at most 3, to replenishing to 6 when stock is at most 2 at the selected fee. The unrestricted state-dependent policy can account for delivery timing. Its guarantee depends on the model: an inaccurate transition table can produce a policy optimal for the wrong shop, and a large state space can make tabular backups expensive.

**Q-learning uses sampled temporal-difference updates without a transition model.** Epsilon-greedy exploration tries legal actions, while the update moves one Q entry toward observed reward plus the discounted best next-state estimate. The supplied driver reduces the step size with visits. I retained its defaults and kept bootstrapping at calendar cutoffs because the shop continues; a truncated episode is not a terminal state.

The method can represent policies outside the order-up-to family, which explains its advantage with delivery fees. However, samples and visits are uneven, and its target also depends on estimates still being learned. Standard tabular convergence results require sufficient visits and suitable step sizes, not merely a large finite day count. The measured deterioration between the larger budgets is therefore not a contradiction. Without representative experience or adequate exploration, useful learning is not assured; a changing shop also weakens stationary-MDP guarantees.

## 3. What was measured

The following are the notebook's printed measurements, rounded as displayed. The main comparisons use ten seeds for each stochastic method, 33,000 days per sweep run, and 100,000 days per Q-learning run. The model-based reference uses one deterministic run. Q-learning keeps the supplied rule `alpha / (1 + n / half_life)`, with alpha = 0.5, half_life = 50 and epsilon = 0.2. These settings are recorded in `results.json`.

| Delivery fee | Route | Mean score | Score sd | Minimum score | Maximum score | Mean regret |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 0 | Order-up-to sweep | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 |
| 0 | Value iteration | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 |
| 0 | Q-learning | 8,421.0 | 41.5 | 8,341.5 | 8,460.2 | 39.2 |
| 200 | Order-up-to sweep | 5,082.2 | 0.0 | 5,082.2 | 5,082.2 | 983.3 |
| 200 | Value iteration | 6,065.5 | 0.0 | 6,065.5 | 6,065.5 | 0.0 |
| 200 | Q-learning | 5,979.3 | 108.2 | 5,691.6 | 6,044.3 | 86.2 |

Scores, their spread and regret are in tenge of expected discounted return, not daily profit. I chose the fee of 200 because Part 4a already shows a clear policy-family gap: the best order-up-to rule has regret 983.3, while the optimal policy waits until stock is at most 2 before replenishing to 6. This is an informative sensitivity case, not evidence that this fee is typical of actual shops.

Regret measures the gap to the optimum for the same shop and remains interpretable if scores become negative. Raw scores across different fees also reflect different business costs. Using the same seeds improves comparability and exposes training variability, though it does not make different methods follow identical actions or eliminate uncertainty.

Part 4c uses fee 200 and the same ten seeds:

| Q-learning days | Q mean regret | Q regret sd | Q worst regret | Actual sweep days | Sweep mean regret | Sweep worst regret |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1,000 | 641.8 | 355.3 | 1,424.8 | 2,200 | 1,004.2 | 1,192.5 |
| 3,000 | 351.4 | 221.3 | 747.6 | 2,200 | 1,004.2 | 1,192.5 |
| 10,000 | 204.6 | 203.2 | 687.3 | 9,900 | 1,004.2 | 1,192.5 |
| 30,000 | 46.2 | 40.5 | 135.5 | 29,700 | 983.3 | 983.3 |
| 100,000 | 86.2 | 108.2 | 373.9 | 99,000 | 983.3 | 983.3 |

This is a comparable-budget experiment, not exactly equal days in every row. The sweep's minimum allocation exceeds the smallest budget, and whole episodes leave unused days in other rows. Q-learning has lower mean regret in every row, but at the smallest budget its worst run is worse than the sweep's worst run. Its mean regret also rises from 46.2 at 30,000 days to 86.2 at 100,000; more experience did not improve the measured result monotonically.

## 4. The choice, and what would reverse it

I recommend **value iteration for the manager of this small, stationary shop who has a trustworthy transition and reward model**, especially when delivery fees matter. At fee 200 it achieves regret 0.0, compared with 983.3 for the sweep and 86.2 for Q-learning in the main comparison. It uses 24,882 expected state-action backups, no sampled days and about 0.04 seconds per run. The sweep takes about 0.62 seconds and Q-learning about 4.87 seconds per run on this Colab session. Those timings exclude obtaining the model, which could be the dominant real cost.

The recommendation reverses if the manager lacks a usable model. With a representative simulator, delivery fees and enough affordable simulated experience, Q-learning is the stronger candidate among these sample-based routes in this run. At the 30,000-day budget its mean regret is 46.2 and worst regret 135.5, while the sweep uses 29,700 days and has mean and worst regret 983.3. This supports trying Q-learning under these conditions, without claiming the observed budget is universally best.

For the fee-free shop and a manager who values a simple rule and only has simulation access, I would choose the sweep: it matched the optimum across the ten seeds using 33,000 days, whereas Q-learning used 100,000 and still had mean regret 39.2. If experience must come from actual trading days, neither large training budget should be treated as cheap. Exploration has a business cost, and the tables evaluate the final policy rather than total profit sacrificed while learning. A manager with scarce experience needs additional validation before deployment, rather than assuming either sampled route is affordable.

## 5. What this comparison cannot settle

The experiment covers one synthetic shop structure with a delivery-fee sensitivity analysis and detailed stochastic comparisons at fees 0 and 200. There are only ten training seeds, and demand, capacity, prices, discount factor, exploration and step-size settings were not varied. The conclusions do not establish performance under demand shifts, delivery delays, multiple products or an inaccurate model.

Some gaps are smaller than the observed seed spread. At fee 0, Q-learning's mean regret 39.2 is smaller than its score standard deviation 41.5; at fee 200, mean regret 86.2 is smaller than score standard deviation 108.2. These are descriptive results, not confidence intervals or significance tests. The larger gap to the sweep at fee 200 supports the conditional recommendation more strongly than a claim about a small difference between similar learning settings.

The apparent benefit at 30,000 rather than 100,000 days needs confirmation with additional seeds and paired budget comparisons. I would next examine visit coverage and vary exploration and step-size settings, then test whether the recommendation survives errors in the demand model. I would also measure training profit if the manager must learn through actual orders. These checks would test reliability and deployment cost; the present results settle neither universal algorithm superiority nor real-shop profitability.

## 6. AI-use declaration

I used OpenAI Codex to help me plan, implement and explain this assignment. Before working on the notebook, Codex drafted `DECOMPOSITION.md` and committed it to my fork. It described the subproblems, their inputs and outputs, data flow, constraints and assumptions, and an alternative way to divide the work.

For the notebook, Codex provided implementations of the Bellman backup, epsilon-greedy action selection and the Q-learning update. I inserted these functions into Google Colab and ran the cells myself, in order and one at a time. Codex inspected the outputs, checked that the supplied tests passed and helped interpret the results. It also suggested choosing a delivery fee of 200 tenge after reviewing the fee comparison table.

All reported measurements came from my own Colab execution. I downloaded the executed notebook and the generated `results.json`.

The supplied checks provide evidence that the implemented functions behave correctly on the tested cases. They do not establish that every learned policy is optimal or that the synthetic shop represents a real business. I remain responsible for checking the submitted work and being able to explain the code, measurements and reasoning.
