# AReaL 社区周会纪要（2026-12-12）

[English](README.md) | 简体中文

本纪要记录会议当日的讨论、结论与行动事项。文中的进展、验证结果及时间安排均以会议日期为准。

## 一、关键结论与进展

### 1. 社区版本与功能更新

- **新版本发布**：已发布 v2.1.2 版本。该版本经过了大量对齐实验和性能对齐实验，是一个比较稳定的版本。
- **镜像升级**：已发布 SGLang 0.5.20 镜像，支持大量模型；底层库的大版本从 CUDA 12 升级到 CUDA 13。
- **Trace 功能增强**：在 SGLang 侧增加了大量 Trace，打通了 proxy 中的 Trace ID 与 SGLang 中的 UUID/RID
  之间的关联。用户可以通过日志查看进度轨迹（如推理请求变慢或环境交互 Bug），并在 Time Profile 曲线中看到更细粒度的分类（如将 rollout 拆分为
  tool call、generate、prepare 等）。
- **环境 Backend 接入**：接入 OpenEnv 作为环境 Backend，并向 Example 贡献了 Agent Workflow（如 Grid
  World、Echo Agent），旨在扩展对更多 Backend（如 Harbor、TB2.1）的支持。
- **轨迹管理优化**：支持使用不完整轨迹进行训练（`min_usable_group_size` 参数）。若无效轨迹数量超出阈值，系统会提前中断
  Rollout，以减少资源占用；但若选择自动重试，则无法起到这一作用。

### 2. 论文分享：SWE-Growth（灵磐）

分享材料：[SWE-Growth 幻灯片](swe-growth.pptx)

论文：[SWE-Growth: Teacher-Guided Adaptive Self-Play for Software Engineering Agents](https://arxiv.org/abs/2611.23876)

- **研究动机**：传统 Self-play 在软件工程场景中的有效学习信号较少（失败率高），且缺乏干净的 SWE 数据（Clean SWE Data）。引入 Teacher
  指导 Student 可以解决这一问题。
- **方法框架**：由 Teacher 修复 Student 失败的轨迹并生成 SFT 数据，再通过 RL（GRPO）进一步强化。筛选标准为：Student 未能解决，而
  Teacher 至少有一半尝试成功（即存在正向 Gap）。
- **实验结果**：该方法在 SWE-bench Pro 和 TerminalBench 2.1 上取得了较好的增益。即使使用整体能力弱于 Student 的“弱
  Teacher”（仅在部分题目上强于 Student），也能带来能力提升。
- **NeurIPS 2026 Insight 分享**：
  - NVIDIA 的最佳论文（Cascaded RL）指出了 RL 学习顺序的重要性（如先 Math 再 Code 等）。
  - Google DeepMind 认为，Reward Hacking 源于 Reward Function 设计片面；World Model
    应同时学习好的与坏的答案，以提供约束。
  - KAIST 的 Oral 报告指出，在多 Agent 协作中，通过增加 Diversification Module 和差异化的信息提示，可以避免单一强 Agent
    主导导致的错误扩散。

## 二、行动事项

| 负责人        | 行动内容                                                                                       | 时间安排 / 状态 |
| :------------ | :--------------------------------------------------------------------------------------------- | :-------------- |
| 社区贡献者    | PR 提交规范：修复类 PR 需附带实验论证（如 Example 或曲线），证明修复有效且未引入回归问题。     | 长期执行        |
| 李家乐 / 团队 | 发布 Qwen MoE 支持：提供完整的端到端 Agent RL 训练及对应镜像，并在 GitHub 上同步标注可用镜像。 | 下周            |
| 灵磐          | 分享论文 PPT：将分享的论文 PPT 发送给明城，以便上传至社区网站。                                | 会后            |
| 李家乐 / 明城 | 上传论文链接：将论文放到 AReaL 网站上，供社区查看。                                            | 会后            |

## 三、待确认事项

### 1. Harness 适配性实验

- 能否让弱模型搭配强 Harness，从而学到 Harness 的能力？
- 若 RSI 出现新的 Harness，模型能否直接学会？
- **状态**：灵磐表示目前尚未尝试，后期可作为重点实验方向进行验证。

### 2. 3D 场景应用可行性

- 当前的 Teacher-Student 框架能否应用到 3D 场景？
- **难点**：3D 场景的 Bug 注入比 SWE 更复杂，形式化程度较低。
- **状态**：灵磐正在探索中，尚无定论。

### 3. 泛化性具体数据

- 在其他 SWE Benchmark（非 Pro 版或多语言版）上的具体提升幅度如何？
- **状态**：灵磐提到在多语言简单题上有提升，但未给出具体数值；并指出简单题可能因未针对性地注入多语言 Bug 而效果有限。
