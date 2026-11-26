## The Isomorphism Between Human Cognitive Load Pacing and LLM Curriculum Learning

A core architectural discovery of `logic-compounds` is that **human mastery pacing and LLM post-training schedules obey the same structural laws**. Both a human learner and a neural network updating its weights operate as finite-bandwidth compression engines attempting to extract durable causal invariants from sequential experience without overfitting to surface syntax.

When the **Modified Anchor Plan** (Complexity-Tapered Pacing with 3-day Integration Sabbaticals) is mapped alongside modern **Reinforcement Learning with Verifiable Rewards (RLVR) and Prompt Curriculum Learning**, four direct structural isomorphisms emerge:

| Curriculum Dimension | Human Pacing (`Modified Anchor Plan`) | LLM Post-Training (`RLVR / Prompt Curriculum`) | Shared Computational Principle |
| --- | --- | --- | --- |
| **Dependency Ordering** | **Tiers 1 $\rightarrow$ 5 progression** (`Epistemic Gating` before `SMT / State Compression`) | **Easy-to-hard prompt ordering** ($d(x_i) \le \theta(t)$) | **Compositional prerequisites:** Higher-order invariants cannot stabilize until foundational representations are locked in. |
| **Throughput Tapering** | **3/day $\rightarrow$ 2/day $\rightarrow$ 1/day** as element interactivity scales | **Adaptive rollout & batch sizing** as reasoning depth and variance increase | **Bandwidth & variance control:** High-complexity tasks require deeper per-sample compute (debugging or rollouts); forcing volume induces collapse. |
| **Zone of Proximal Difficulty** | **60–90 min/day** calibrated to engage working memory without flooding | **Intermediate difficulty targeting ($\tau \approx 0.5$)** to avoid zero-gradient or zero-reward prompts | **Peak learning signal:** Both human germane load and policy-gradient norms peak at the boundary of current competence. |
| **Consolidation Checkpoints** | **3-day Tier Sabbaticals** to refactor templates into system prompts | **Offline evaluation, replay buffers, and checkpoint consolidation** | **Preventing catastrophic forgetting:** Pausing new intake to compress patterns into durable schemas prevents upstream drift. |

### Why Unified Alignment Matters

1. **Eliminating Impedance Mismatch:** Traditional prompt engineering forces humans to translate structured intent into ad-hoc conversational prose while models are optimized against opaque benchmark heuristics. Training both human practitioners and models on the same 5-tier dependency graph and 22 causal-mechanism methods establishes a shared intermediate representation.
2. **Preventing Brittle Memorization:** Rushing through templates without consolidation creates an *illusion of competence* in human learners, mirroring *mode collapse* and surface overfitting in unpaced model training. Exposure to 20 causal-mechanism variants per method—paced to allow schema abstraction—forces both systems to internalize the underlying invariant rather than local phrasing.
3. **Compounding Returns Across Generations:** Because human mental models and model post-training targets align on the same formal primitives—epistemic gates, typed grammars, reflexive verification, and state crystallization—expertise transfers cleanly across model checkpoints. *Syntax decays; logic compounds.*
