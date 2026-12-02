# AReaL Community Meeting Notes (2026-11-28)

English | [Chinese](README_CN.md)

These notes summarize the discussions, decisions, and action items from the meeting.
Progress, validation results, and timelines reflect the status as of the meeting date.

## Key Decisions and Updates

### 1. Community Release Stability and Cadence

- **Training stability fixes**: The team systematically fixed the training-result drift
  caused by recently merged PRs and completed alignment validation in the AgentSeek
  scenario. Training stability and quality now match the earlier stable release.
- **Stable tag release**: A stable tag will be published for users during the week of
  the meeting. Users are advised to build on the tag rather than the `main` branch to
  ensure stability.
- **Release process**: A regular biweekly release cadence was agreed upon to keep
  user-facing releases stable.

### 2. New Features and Performance Optimizations

- **Dual-image support in Ray scheduling**: Ray scheduling now supports dual images
  (separate images for training and inference). The inference side can use a more
  efficient and more correct image, while the training side stays on a specific version
  to avoid discrepancies. The feature is enabled through configuration files. The
  inference side is not allocated dedicated physical GPU nodes; instead, offload/onload
  enables seamless switching.
- **Multimodal memory optimization**: Deduplicating image tensors lets images within the
  same group share underlying storage. This significantly reduces peak CPU memory usage
  and resolves service crashes previously caused by memory usage exceeding the 95%
  threshold.
- **SGLang upgrade**: SGLang has been upgraded from 0.5.10.post1 to 0.5.20. The related
  images have been published to GitHub Packages and have passed tests such as GSM8K; the
  change will be merged after it passes CI.

### 3. RL-Kernel Training-Inference Consistency Presentation (Huihong Lu)

Slides: [RL-Kernel x AReaL](rl-kernel-x-areal.pptx)

- **Root cause**: Training-inference inconsistency stems from the fact that
  floating-point addition is not associative. Results are therefore affected by factors
  such as batch size and communication algorithms (Ring/Tree switching).
- **Approach**: RL-Kernel fixes the order of additions and the timing of precision
  conversions, and replaces atomic additions (`atomicAdd`) with fixed-order summation
  after all inputs have arrived. This achieves strict numerical consistency for both
  Dense and MoE models.
- **Integration results**: After RL-Kernel was integrated into AReaL, there were 0
  mismatches, compared with 62.5% mismatched tokens in the native setup. However, the
  performance overhead is approximately 1.3x that of the native setup (a single step
  increased from 10 seconds to 13 seconds), mainly due to limited operator optimization
  and Python-level control overhead.
- **Future direction**: Focus on RL post-training scenarios, with plans to support
  models such as DeepSeek-V4 Flash and MiniMax-H3, as well as more Chinese domestic
  hardware.

## Action Items

| Owner                       | Action                                                                                                                                                                                                                                  | Timeline / Status                                         |
| :-------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------- |
| Jiale Li / Community team   | Publish the stable tag planned for the meeting week and establish a regular biweekly release cadence.                                                                                                                                   | Within the week of the meeting                            |
| Huihong Lu / RL-Kernel team | Submit a PR to the AReaL community with more complete experiment charts and documentation.                                                                                                                                              | Near term                                                 |
| Huihong Lu / RL-Kernel team | Complete experimental validation for TP=2 (cross-node parallelism); only TP=1 has been validated so far.                                                                                                                                | Later experiment phase                                    |
| Huihong Lu / RL-Kernel team | Continue optimizing performance by investigating host-side scheduling overhead and communication ring issues, with the goal of approaching native performance.                                                                          | Ongoing                                                   |
| Vensen / RL-Kernel team     | Refine the roadmap with a collaboration plan for AReaL; advance Qwen3.6 and Huawei Ascend support, targeting release by the end of the following month.                                                                                 | By the end of the following month                         |
| Vensen / RL-Kernel team     | Design and run long-horizon comparison experiments (e.g., reaching the same reward in 40 steps versus 60 steps) to clearly show the training-efficiency gains from consistency.                                                         | Added to the roadmap; to run when resources are available |
| Jiale Li                    | Suggested exploring a "partial replacement" mode (Strict/Relaxed Mode) that keeps high-performance native implementations for non-sensitive operators and uses RL-Kernel only on critical paths, balancing performance and consistency. | To be discussed / tested                                  |

## Open Questions and Discussion

### 1. Size of the RL-Kernel Operator Library

The total number of operators required to support all models has not yet been counted.
Huihong Lu estimated it at between several dozen and about one hundred; specific figures
will be published in the README later.

### 2. Performance Overhead Trend on Larger Models

The approximately 1.3x overhead has so far been measured only on an 8B model. It remains
unclear whether the overhead grows linearly with model size for 30B or larger models;
this needs further validation while adapting large models such as DeepSeek-V4.

### 3. Qwen3.5/3.6 and GDN Support Plans

Although the roadmap does not list this in detail, Vensen confirmed that support is
under development and that the team is working with Huawei on Qwen3.6 support, expected
by the end of the following month.

### 4. Final Form of User Integration

Integration currently relies on launch scripts. Jiale Li suggested making integration
more seamless in the future through a subprocess or configuration parameters, to avoid
errors when users modify scripts. The specific implementation is still to be determined.
