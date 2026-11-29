# DECOMPOSITION — the task in named parts, before any code

## 1. The subproblems

**A. Define the shared experiment.** Identify the supplied shop's states, legal orders, reward rules, initial stock and discount factor. Fix the scoring rule, seed list and training settings. This produces a common specification, not a policy.

**B. Find an order-up-to policy.** Use the supplied simulator and sweep driver to compare candidate stock targets. Return the selected target and policy. This route searches only the order-up-to family, so its best policy need not be optimal among all legal policies.

**C. Find a policy with value iteration.** Implement the Bellman backup using the supplied transition and reward model. Use the supplied driver to iterate to its convergence tolerance and extract a legal greedy policy. This provides the optimal reference for the specified discounted model, within numerical tolerance.

**D. Find a policy with Q-learning.** Implement epsilon-greedy action selection and the sampled Q update. Use the supplied driver to learn from simulated days, then extract a legal greedy policy. Training uses experience and legal actions, without access to transition probabilities or the exact scorer.

**E. Evaluate and compare policies.** Validate each policy and score it using the same supplied exact evaluator. Aggregate the stochastic routes across the shared seeds and compare return, regret, variability and resource use. Evaluation is separate from policy construction.

**F. Test sensitivity.** Inspect the supplied delivery-fee analysis, select a positive fee and repeat the comparison. Then run the supplied experience-budget experiment, recording the actual days each sample-based route uses. Keep value iteration as a model-based reference and report its backups separately.

**G. Save evidence and justify a choice.** Save notebook outputs and the final cell's results file. Use the measurements to recommend a route for a stated shop manager, explain the underlying computing principles, and discuss reversal conditions and limitations.

These parts cover setup, the three routes, common measurement, changed conditions, limited experience and the written recommendation. B through D own policy construction; E owns scoring; F owns experimental variations; G interprets saved evidence. The three policy-construction parts could be grouped together, but keeping them separate makes their different information requirements visible.

## 2. Inputs, outputs and data flow

Let `n_states` and `n_actions` denote the state count and action-index count supported by the supplied shop. These are symbolic sizes to check against its interfaces after this document is committed. A policy is an integer array of shape `(n_states,)`, mapping each state to a legal order. A value vector has shape `(n_states,)`; a Q table has shape `(n_states, n_actions)`. Illegal actions must be excluded from maximization and random selection.

| Part | Inputs | Outputs | Validation and failure handling |
| --- | --- | --- | --- |
| A: specification | Shop configuration; floating-point discount factor; integer seed list; integer budgets | Shared settings, legal-action definition and evaluation specification | Require valid budgets, initial stock and discounted setting. Resolve inconsistent settings before comparison. |
| B: sweep | Simulator, integer candidate targets, budget, seed and shared settings | Selected target, policy array and supplied resource counters | Reject illegal targets or actions. Record actual days used, including any driver minimum. |
| C: value iteration | Transition probabilities, rewards, legal actions, value vector, discount factor and convergence settings | Backup Q table; final values, policy and supplied iteration/backup counters | Follow the supplied model's indexing and reward convention. Pass the provided backup checks. Report non-convergence rather than claiming an optimum. |
| D: Q-learning | Integer state and next state, legal actions, scalar reward, Q table, supplied step size, exploration probability, seed and budget | Updated Q entries, final greedy policy and sample/update counters | Pass the supplied checks; validate legal actions and finite values. A finite training run does not certify convergence. |
| E: evaluation | Valid policies, evaluation model, starting stock, discount factor, reference score and per-run records | Exact scores; regret; seed mean, standard deviation, minimum and maximum; resource comparison | Check policy shape and legality. Investigate non-finite scores or a score exceeding the reference beyond numerical tolerance. |
| F: sensitivity | Shared specification, supplied fee range, selected positive fee and experience budgets | Baseline, changed-fee and budget comparison tables | Hold other conditions fixed. Preserve seeds and report any difference in actual days used. |
| G: evidence | Printed tables, metadata and saved notebook outputs | Generated `results.json`, executed notebook and `JUSTIFICATION.md` | Check completeness. Quote only measurements printed by this notebook and identify their fee, seeds and training budget. |

The model in C conceptually specifies `P(next_state | state, action)` and the rewards for an expected backup. Its physical array layout and whether rewards depend on the next state must follow the supplied function contract, rather than an assumed layout.

Data flows in this order:

1. Commit this document before opening or editing the notebook.
2. Establish A from the supplied notebook, then run B and implement/check C and D in notebook order.
3. Feed the policies from B, C and D into E. Use C's score as the regret reference.
4. F supplies changed-fee and budget settings and reuses B through E for each required comparison. Recompute the reference when the shop changes.
5. Feed the resulting tables into G, execute the final export cell and save the required artifacts.

An invalid policy or failed implementation check stops the affected comparison until corrected. It must not be silently replaced or recorded as a successful run.

## 3. Constraints, assumptions and the reason for the split

All methods must use the same shop, discount factor, initial stock and exact expected discounted-return scoring rule. The stochastic routes use the same ten seeds. Keep baseline and changed-fee results distinct, and record hyperparameters and actual experience budgets.

The sweep requires simulation and is restricted to its candidate policy family. Value iteration requires a full model and performs expected backups without sampling shop days. Q-learning receives experience and legal actions, without model access during training. A shared model-based evaluator does not remove these differences in training requirements.

I assume the simulator, transition model and scorer describe the same stationary shop, and that stock is a sufficient Markov state. Model consistency matters for C and E; representative experience matters for B and D. The tabular discounted formulation also assumes finite state/action spaces and bounded rewards.

The shop is continuing. A calendar cutoff in the driver is truncation rather than a terminal business state, so Q-learning must retain the future-value term at such a cutoff. Evaluation of a fixed policy has no simulation noise, but different training seeds may produce different policies. More days will be tested rather than assumed to improve every run.

For F, choose a positive delivery fee after inspecting the supplied fee analysis, explain the choice and change no other shop condition. Report the sweep's minimum feasible budget wherever it prevents exactly equal day counts. Runtime depends on the machine, while sampled days and backups measure different resources. Model availability must therefore be part of the final recommendation.

I considered three independent end-to-end reports, each with its own setup, scoring and conclusion. I rejected that split because it duplicates settings and makes inconsistent scoring or budgets easier to overlook. One shared specification and evaluator make the comparison auditable while separate policy-construction parts preserve each method's boundary.

The most damaging assumption would be that the model and simulated experience represent the shop for which a recommendation is made. If this is false, a policy can score well in the experiment and still be unsuitable in practice. The recommendation must be conditional on access to a trustworthy model or representative simulator and cannot establish general superiority for real shops.
