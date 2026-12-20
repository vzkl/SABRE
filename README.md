# SABRE: Selection-Aware Boundary Rollout Estimation for Process Reward Model Training

Process reward models (PRMs) guide stepwise mathematical reasoning by scoring candidate steps during search. The value of a step depends on the language model that continues it: the same partial solution can lead to different outcomes under different generators. SABRE builds training supervision from continuations sampled by the target generator.

SABRE concentrates rollouts near the boundary between candidates that search would retain and those it would discard. After each rollout, it updates the estimated success intervals and revisits which candidates are near the boundary. It allocates the next rollout to a candidate in the boundary pair and stops once their intervals separate.

This adaptive allocation gives candidates different numbers of observations. SABRE trains the PRM on both the number of successful rollouts and the total number sampled, so estimates with more evidence constrain the model more strongly. It also uses the intervals to identify pairs with enough evidence to train the model to rank one candidate above the other.

- **Technical report** · Coming soon
