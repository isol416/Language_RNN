# Language_RNN
Exploratory project
## Project ideas

⭐⭐github.com/fmastrogiuseppe/lowrank⭐⭐⭐


### 1. Subject–verb agreement and attraction errors (rank 1) 
stucy) Bock & Miller, 1991 (Broken agreement) Linzen, Dupoux & Goldberg, 2016

Humans make far more errors when a singular head noun is followed by a plural distractor ("the key to the cabinets are…") than in the reverse configuration. Can this asymmetry be reproduced by connectivity structure alone, i.e. by the overlap of m and n and the arrangement of the input vectors, without any explicit "markedness" feature?

**Plan.**
1. Hand-design a rank-1 network and analyze κ(t) with the mean-field equations.
2. Train a rank-1 network on agreement with distractors, then reverse-engineer κ(t).
3. Compare error rates against the human attraction effect, and vary g, the number of distractors, and the distance between head and verb.

---

### 2. Finite-state grammar learning (Reber grammar), varying the rank

How does the minimal rank needed to solve the task scale with the number of grammar states? Do the learned populations correspond to states or to transitions of the automaton?

**Plan.**
1. Train on Reber strings and sweep the rank to find the minimal r that reaches a given accuracy.
2. Analyze the latent trajectories (κ₁, …, κᵣ) as a function of the automaton state.
3. Run population analysis on (m, n, W_in) to link the number of clusters to the grammar.
4. Compare the learning curve and the errors with the human data.
