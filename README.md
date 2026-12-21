# SABRE: Selection-Aware Boundary Rollout Estimation for Process Reward Model Training

SABRE trains a process reward model (PRM) for each target generator to guide stepwise mathematical reasoning. The same reasoning step can lead to different outcomes depending on which model continues it, so SABRE builds supervision from the target generator's own rollouts.

During annotation, SABRE concentrates rollouts near the boundary between candidates that search would retain and those it would discard. It trains the PRM on both success and trial counts to account for how much evidence supports each estimate. It also uses separated intervals to select candidate pairs for ranking.

## Algorithm 1: SABRE supervision generation for one problem

From Appendix C of the submitted supplementary material.

```text
Input: problem x; target generator π; checker 𝒥; maximum depth D;
       retained width K; root candidates m; child branching factor b;
       warm-up count n_0; cap n_max; layer budget B; interval level 1 − α;
       prior parameters ρ, c.
Output: count records 𝒟 for value learning and interval-gated ranking.

 1: Initialize frontier 𝓕 ← {∅} and records 𝒟 ← ∅.
 2: for d = 1, …, D do
 3:     if 𝓕 = ∅ then break.
 4:     if d = 1 then sample m root candidates to form C.
 5:     else sample b children from each retained parent in 𝓕 and pool them as C.
 6:     for each candidate i ∈ C do
 7:         Initialize the Beta prior with Beta(1, 1) at the root or Eq. (6) for a child.
 8:         if i is terminal then verify its final answer and set (k_i, n_i) ← (y_i, 1).
 9:         else set (k_i, n_i) ← (0, 0), run n_0 target-generator continuations,
            and update the counts.
10:         Compute posterior interval [L_i, U_i].
11:     while budget remains and some nonterminal i has n_i < n_max do
12:         S ← the K candidates with largest L_i, including terminal candidates.
13:         w ← arg min L_i over i ∈ S; r ← arg max U_j over j ∈ C ∖ S.
14:         if L_w > U_r then break.
15:         Among nonterminal, below-cap members of {w, r}, choose one with fewer rollouts.
16:         if neither is eligible then choose the eligible nonterminal candidate in C
            with largest interval width.
17:         Sample one continuation for the chosen candidate and update its (k_i, n_i)
            and [L_i, U_i].
18:     Add all real count records (x, s_i, a_i, k_i, n_i) to 𝒟.
19:     Set 𝓕 to the final retained set S after removing terminal candidates.
20: return 𝒟.
```

- **Technical report with further details** · Coming soon
