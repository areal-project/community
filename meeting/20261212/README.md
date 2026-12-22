# AReaL Community Meeting Notes (2026-12-12)

English | [Chinese](README_CN.md)

These notes summarize the discussions, decisions, and action items from the meeting.
Progress, validation results, and timelines reflect the status as of the meeting date.

## Key Decisions and Updates

### 1. Community Releases and Feature Updates

- **New release**: v2.1.2 has been released. It went through extensive alignment and
  performance-alignment experiments and is a relatively stable release.
- **Image upgrade**: The SGLang 0.5.20 image has been released and supports a wide range
  of models. The underlying libraries have been upgraded by a major version, from CUDA
  12 to CUDA 13.
- **Tracing enhancements**: Extensive tracing has been added on the SGLang side, linking
  trace IDs in the proxy with UUIDs/RIDs in SGLang. Users can follow progress through
  the logs (for example, slow inference requests or environment-interaction bugs) and
  see a finer-grained breakdown in the Time Profile curves (for example, rollout is
  split into tool call, generate, prepare, and other phases).
- **Environment backend integration**: OpenEnv has been integrated as an environment
  backend, and agent workflows (such as Grid World and Echo Agent) have been contributed
  to the examples, with the aim of extending support to more backends (such as Harbor
  and TB2.1).
- **Trajectory management improvements**: Training on incomplete trajectories is now
  supported (the `min_usable_group_size` parameter). If the number of invalid
  trajectories exceeds the threshold, the system interrupts the rollout early to reduce
  resource usage. This does not help, however, when automatic retry is selected.

### 2. Paper Presentation: SWE-Growth (Songshi Liang)

Slides: [SWE-Growth](swe-growth.pptx)

Paper:
[SWE-Growth: Teacher-Guided Adaptive Self-Play for Software Engineering Agents](https://arxiv.org/abs/2611.23876)

- **Motivation**: Conventional self-play in software engineering yields few useful
  learning signals (the failure rate is high), and clean SWE data is lacking.
  Introducing a Teacher to guide the Student addresses this problem.
- **Method**: The Teacher repairs the Student's failed trajectories to generate SFT
  data, followed by further reinforcement with RL (GRPO). The selection criterion is
  that the Student fails to solve a task while the Teacher succeeds in at least half of
  its attempts (a positive gap).
- **Results**: The method achieved good gains on SWE-bench Pro and TerminalBench 2.1.
  Even a "weak Teacher" whose overall capability is below the Student's (it is stronger
  only on some tasks) can still improve the Student's capability.
- **Insights from NeurIPS 2026**:
  - An NVIDIA best paper (Cascaded RL) highlighted the importance of RL training order
    (e.g., Math before Code).
  - Google DeepMind argued that reward hacking stems from one-sided reward function
    design, and that a world model should learn both good and bad answers to provide
    constraints.
  - A KAIST oral presentation showed that, in multi-agent collaboration, adding a
    Diversification Module and differentiated prompts can prevent the error propagation
    caused by a single strong agent dominating.

## Action Items

| Owner                  | Action                                                                                                                                                                | Timeline / Status          |
| :--------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------- |
| Community contributors | PR submission guideline: bug-fix PRs must include experimental evidence (such as examples or curves) showing that the fix is effective and introduces no regressions. | Ongoing                    |
| Jiale Li / team        | Release Qwen MoE support: provide complete end-to-end Agent RL training with the corresponding image, and mark the available images on GitHub.                        | The week after the meeting |
| Songshi Liang          | Share the paper slides: send the presented paper's slides to Mingcheng for upload to the community website.                                                           | After the meeting          |
| Jiale Li / Mingcheng   | Upload the paper link: post the paper on the AReaL website for the community to view.                                                                                 | After the meeting          |

## Open Questions

### 1. Harness Adaptation Experiments

- Can a weak model paired with a strong harness learn the harness's capabilities?
- If a new harness emerges through RSI, can the model learn it directly?
- **Status**: Songshi Liang said this has not been tried yet and could be validated
  later as a key experimental direction.

### 2. Feasibility for 3D Scenarios

- Can the current Teacher-Student framework be applied to 3D scenarios?
- **Challenge**: Bug injection in 3D scenarios is more complex than in SWE and less
  formalized.
- **Status**: Songshi Liang is still exploring this, and there is no conclusion yet.

### 3. Specific Generalization Data

- What are the specific gains on other SWE benchmarks (non-Pro or multilingual
  versions)?
- **Status**: Songshi Liang mentioned improvements on simple multilingual tasks but did
  not give specific numbers, and noted that gains on simple tasks may be limited because
  multilingual bugs were not specifically injected.
