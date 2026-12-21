# SABRE: Selection-Aware Boundary Rollout Estimation for Process Reward Model Training

SABRE trains a process reward model (PRM) for each target generator to guide stepwise mathematical reasoning. The same reasoning step can lead to different outcomes depending on which model continues it, so SABRE builds supervision from the target generator's own rollouts.

During annotation, SABRE concentrates rollouts near the boundary between candidates that search would retain and those it would discard. It trains the PRM on both success and trial counts to account for how much evidence supports each estimate. It also uses separated intervals to select candidate pairs for ranking.

## Rollout allocation for one layer

Each candidate starts with warm-up rollouts. A rollout counts as a success if its final answer passes verification. The paper uses equal-tailed Beta posterior intervals.

```text
Input: candidates C, retention width K, warm-up count n0,
       per-candidate cap n_max, layer budget B

For each candidate i in C:
    Sample n0 rollouts with the target generator.
    Record success count k[i] and trial count n[i].
    Compute the interval [L[i], U[i]].

Repeat:
    S = K candidates with the largest lower bounds L[i].
    w = candidate in S with the smallest lower bound.
    r = candidate outside S with the largest upper bound.
    E = candidates in C with n[i] < n_max.

    If L[w] > U[r], sum_i n[i] >= B, or E is empty:
        Return S and the count records (k[i], n[i]) for all candidates.

    If either w or r is eligible:
        Choose the eligible member of {w, r} with the fewest rollouts.
        Break ties uniformly at random.
    Else:
        Choose the eligible candidate with the widest interval U[i] - L[i].

    Sample one rollout for the chosen candidate.
    Update its success count, trial count, and interval.
```

Only the retained candidates are expanded into the next layer. The training records include the observed counts of every candidate in the current layer.

- **Technical report with further details** · Coming soon
