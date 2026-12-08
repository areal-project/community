# AReaL Community Meeting Notes (2026-11-14)

English | [Chinese](README_CN.md)

These notes summarize the discussions, decisions, and action items from the meeting.
Progress, validation results, and timelines reflect the status as of the meeting date.

## Key Decisions and Updates

### 1. Community Performance Optimizations and Feature Updates (Jiale Li)

- **MTP (Multi-Token Prediction) support**: MTP is now supported on the inference side,
  with next-token log-probability alignment. MTP weights previously had to be stitched
  together manually; AReaL now handles this automatically when saving checkpoints by
  copying the model in chunks on the CPU and completing the Hugging Face configuration.
  Experiments showed approximately 20% higher end-to-end training efficiency, and no
  issues have been found so far in training-quality validation or alignment.
- **Load balancing**: To address uneven GPU load (long-tail effects) in multi-turn agent
  training, vLLM Router has been integrated to distribute requests, and pluggable local
  router policies are supported. Efficiency currently improves by approximately 5%-6%,
  with larger gains when large batch sizes cause request queuing.
- **FP8 quantization support**: FP8 training and inference are supported. FP8 inference
  works as expected and is implemented through online quantization. **FP8 training is
  not currently recommended** because of the risk of training crashes, which still needs
  to be fixed. On Hopper and newer architectures, the DeepGEMM format delivers
  approximately 5% higher throughput; for small batches, FlashInfer DeepGEMM performs
  best.
- **Eliminating long-tail bubbles (colocated setups)**: The related PR proposes a Stream
  Trainer mode that lets idle GPUs form DP groups and start training early, without
  waiting for all rollouts to finish, so that training overlaps with inference. Tests on
  Pixel-Reasoner multimodal agent data showed a 10%-20% improvement, depending on how
  long-tailed the data is. **Limitation: this mode requires a multi-DP configuration.**
- **Dependency upgrades**: SGLang (S2) will be upgraded from 0.5.18/0.5.19 to a unified
  0.5.20 to fix bugs affecting multimodal models such as Qwen2.5-VL. The community will
  also remove the previous temporary patches and standardize on a single version
  baseline.

### 2. Game Policy Research Presentation (Zipeng Qiu)

- **Key finding**: In real-time visual games such as Snake and Stack, Code as Policy
  (modifying code between games) significantly outperformed Model as Policy (direct
  model control with in-game inference).
- **Results**: Model as Policy with a 2B model reached approximately 30.9%-44.57%
  Progress. Code as Policy, with a Coding Agent driven by a 27B model, reached 47.8%
  Progress and up to 65.21% for the best result, above the 64% average of novice human
  players.
- **Technical details**: RTC (Real Time Chunking) is used to handle latency and maintain
  an action queue. The code-based approach benefits from decoupling thinking (offline)
  from execution (online). It is sensitive to initial conditions, and four independent
  development tracks outperformed mutual review.
- **Generalization**: The code-based approach transfers poorly, but hierarchical
  designs, in which a large model makes decisions and invokes skills or code, can handle
  complex tasks.

### 3. Community Benchmark Mechanism (Early Discussion)

- **Mechanism design**: The community decided to build a mechanism similar to Proof
  Bench, using an online dashboard to display learning curves and reproduction settings
  (commit, config, GPU count, and dataset).
- **Metric recommendations**: Beyond throughput, focus on how many GPUs and how much
  time are needed to complete training, or the steps and time required to reach a target
  score, to reflect user cost more directly.
- **Data contributions**: External contributors are encouraged to submit benchmark data
  to the database for direct visualization, without requiring the community to rerun the
  experiments.

## Action Items

| Owner                       | Action                                                                                                                                 | Timeline / Status |
| :-------------------------- | :------------------------------------------------------------------------------------------------------------------------------------- | :---------------- |
| Jiale Li                    | Fix the FP8 training crash and update the corresponding PR with the fix.                                                               | TBD               |
| Jiale Li                    | Run the Skill tests to validate the PR that eliminates long-tail bubbles, then mark it ready for review.                               | In progress       |
| Community / Jiale Li        | Upgrade SGLang (S2) to a unified 0.5.20 and remove the previous temporary patches.                                                     | Next step         |
| Community / Huawei partners | Evaluate and help upgrade vLLM from 0.19 to a more stable version, such as 0.30 or later, to meet the community's compatibility needs. | To be confirmed   |
| Wei Fu / Community          | Set up baseline benchmarks, such as STEM single step and SWE-bench, and integrate data from external contributors into the dashboard.  | Ongoing           |

## Open Questions and Discussion

### 1. vLLM Upgrade Target

Jiale Li proposed upgrading vLLM to 0.30 or another more stable version. The specific
target still requires input from Huawei and other partners, as well as confirmation of
compatibility.

### 2. OpenSandbox Support Details

The meeting agreed to support OpenSandbox for open-source use cases. However, externally
submitted tasks must not modify `pyproject.toml` or add dependencies, so that the
environment stays clean.

### 3. Effectiveness of IC in Agent Scenarios

IC (Importance Correction) is currently effective in reproduced LLM pretraining
experiments. In agent scenarios with added noise, however, training still crashes, and
IC only delays the crash. Further work is needed to explore combining IC with algorithms
such as SPoP.

### 4. Generalization of Game Policies

For unseen, complex spatial decision-making scenarios, the code-based approach has
limited generalization. A hierarchical architecture in which a large model makes
decisions and invokes skills or code may be needed in the future (similar to Voyager,
but requiring custom state extraction). No perfect solution exists yet.
