<!--             
<style>
  .texttt {
    font-family: Consolas;
    font-size: 1em;
    color: teal;
    letter-spacing: 0;
  }
</style> -->

<h1 align="center">
  <span style="color: teal; font-family: Consolas;"></span> Bayesian Belief and State Modeling for Robust Multi-Agent Reinforcement Learning
</h1>

<div align="center">
  <b>BSMR</b>: Bayesian Belief and Robust State Modeling for Byzantine-Resilient Cooperative MARL
</div>






### Abstract

> Existing robust MARL remains vulnerable to deceptive Byzantine attacks because many defense mechanisms lack explicit intention-cognitive capability. Minimax defense treats neighboring agents in an intention-agnostic manner and often produces overly conservative policies that degrade cooperation, whereas passive Bayesian inference updates posterior beliefs only after sufficient abnormal evidence has been observed. Under staged camouflage, insufficient discriminative evidence leads to delayed intention recognition, which further allows malicious injections to poison latent representations and impair cooperative decision-making. To address this limitation, we propose ABIDE, an Active Bayesian Intention-Cognitive Defense and Exploration framework. The key idea of ABIDE is to preserve Bayesian inference as the formal reasoning mechanism while interpreting latent Byzantine types as hidden cooperative or adversarial intentions. Formulated as an SBAR-Dec-POMDP, ABIDE jointly optimizes intention belief inference, active evidence acquisition, representation filtering, and cooperative policy learning. On the exploration side, an intrinsic reward based on belief entropy reduction encourages agents to actively probe intention-ambiguous neighbors and acquire discriminative evidence during camouflage phases, thereby alleviating cognitive belief lag. On the defense side, an intention-aware belief-gated variational filter isolates malicious injections at the perceptual source and prevents cognitive representation poisoning, while preserving useful cooperative information under benign conditions. Theoretical analyses show that ABIDE guides agents toward an ex interim Robust Markov Perfect Bayesian Equilibrium. A convergence proof under robust Harsanyi-Bellman iteration further provides guarantees for stable learning and secure cooperation in adversarial environments.


### Overview

This repository contains the implementation of **ABIDE**, an active Bayesian intention-cognitive framework for robust cooperative multi-agent reinforcement learning under Byzantine attacks.

Existing robust MARL methods often suffer from two key limitations:

1. **Intention-agnostic defense**  
   Minimax or worst-case defenses may treat all neighbors as potentially adversarial, resulting in overly conservative policies.

2. **Passive belief inference**  
   Bayesian belief-based methods usually update beliefs only after sufficient abnormal evidence appears, which leads to delayed detection under staged or camouflage attacks.

ABIDE addresses these issues by modeling latent Byzantine types as hidden cooperative or adversarial intentions. Each agent maintains posterior intention beliefs over its neighbors, actively acquires discriminative evidence when beliefs are uncertain, filters suspicious information at the representation level, and learns robust cooperative policies end to end.

---
### Baselines

The paper compares ABIDE with both standard cooperative MARL methods and robust MARL methods.

- Cooperative MARL Baselines：QMIX、MAPPO、SMPE² 和 A2PO；
- Robust MARL Baselines：EIR-MAPPO 和 ROMANCE；

### Environments

BSMR is evaluated on cooperative MARL benchmarks with Byzantine disturbance:

**SMAC**  和  **MPE** 

### SMAC command line

```bash
python3 main.py --config=abide_smac --env-config=sc2 with  seed=3
```

 


### MPE command line

```bash
python3 main.py --config=abide_mpe --env-config=gymma with env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=3  name="abide" seed=2 
```


> Note: Please adjust the environment keys, attack settings, and config file names according to the released code structure of this repository.

### Main Results

ABIDE achieves strong robustness and stable learning under Byzantine interference.

1. SMAC
- ABIDE obtains higher final win rates and more stable convergence than QMIX, MAPPO, SMPE², A2PO, EIR-MAPPO, and ROMANCE.

- The advantage becomes more evident as task difficulty and intention uncertainty increase.

2. MPE

On simple_spread with 3, 4, 5, and 8 agents, ABIDE achieves stronger final returns and better scalability than competing methods under Byzantine disturbance.

 

 