# Awesome RUA — Papers and Research Reports

[← Home](README.md) · [X posts](POSTS.md) · [Contribute](CONTRIBUTING.md)

**Reviewed: 2026-12-03.** Dates in the paper tables are first arXiv submission dates. Versioned links identify the text used for the notes. Project reports are listed separately. Numerical results below are author-reported, not independently reproduced.

## Index

- [Post-training robot-use agents](#post-training-robot-use-agents)
- [Inference-time agents and interfaces](#inference-time-agents-and-interfaces)
- [Project reports](#project-reports)
- [Foundations](#foundations)
- [Adjacent work](#adjacent-work)
- [Reading the evidence](#reading-the-evidence)

## Post-training robot-use agents

| First release | Work | Model and adaptation | Interface / evaluation | Resources |
| --- | --- | --- | --- | --- |
| 2026-11-30 | [RoMA](#roma) | Qwen3.8-27B; SFT + GRPO | Primitive actions; generated simulation → unseen simulation and real robot | [Paper v1](https://arxiv.org/abs/2611.41797v1) · [Project](https://vlm-as-policy.github.io/RoMA/) |
| 2026-11-19 | [EmbodyAgent](#embodyagent) | Qwen3.5-9B; teacher synthesis → SFT → outcome RL | Python + raw 7D control; LIBERO Spatial | [Paper v1](https://arxiv.org/html/2611.26196v1) |
| 2026-11-13 | [PEAR / Robot-Use RL](#pear) | Qwen3.8-27B; RL without demonstrations | Native numerical actions; simulation and real dual-arm evaluation | [Paper v1](https://arxiv.org/html/2611.18562v1) · [Project](https://mit-han-lab.github.io/pear-blog/) · [Code](https://github.com/mit-han-lab/pear) |
| 2026-10-29 | [CaPtain](#captain) | Qwen3.5-4B; SFT + multi-turn RL with physics critic | Python + low-level primitives and receipts; simulation and real arms | [Paper v2](https://arxiv.org/html/2610.40799v2) · [Code](https://github.com/waltstephen/CaPtain) |
| 2026-10-26 | [ZAP](#zap) | Qwen3.6-27B in reviewed v1; self-success SFT + GRPO | End-effector poses and gripper openings; simulation → real YAM | [Paper v1](https://arxiv.org/html/2610.35817v1) · [Current record](https://arxiv.org/abs/2610.35817) · [Project](https://zero-real.github.io/) |
| 2026-06-16 | [Guava](#guava) | Qwen3.5-4B; frontier distillation + GRPO | Shared manipulation tools; simulation and real Franka | [Paper v3](https://arxiv.org/html/2606.18363v3) · [Code](https://github.com/hdacnw/guava-release) |
| 2026-03-23 | [CaP-X / CaP-RL](#cap-x) | Qwen2.5-Coder-7B; GRPO | Executable programs over perception/control APIs; simulation → real Franka | [Paper v1](https://arxiv.org/html/2603.22435v1) |

### RoMA

**VLM as Universal Robot Policy via Environment Scaling.** Siyuan Hu et al. The project describes coding-agent synthesis of 5,000 SAPIEN environments with executable success checks, followed by successful-trajectory SFT and GRPO. The policy combines images, camera calibration, robot state, and primitive actions. The same checks filter SFT trajectories and provide RL rewards. Evaluation includes transfer to LIBERO-Pro, RoboLab-120, and real hardware. Method notes are grounded in the [project's training section](https://vlm-as-policy.github.io/RoMA/); the arXiv record supplies paper metadata. Code/model release was not verified for this entry.

### EmbodyAgent

**Post-Training Embodied VLM Agents via Distillation, SFT, and RL.** Wei Dai et al. A black-box teacher produces successful think-then-code trajectories; SFT updates both vision and language parameters, followed by group-relative outcome RL with runtime-error penalties. The shared tool exposes observation and 7D actions rather than a manipulation-skill library. The paper reports 0/100 → 14/100 → 84/100 on held-out initial states of ten LIBERO Spatial tasks. These are familiar tasks with held-out states, not all-suite or unseen-task results. The text reports test evaluation after every RL round, so state separation alone does not establish untouched final model selection. No real-robot evaluation or public code link was established in the reviewed paper.

### PEAR

**Training Reasoning Models in Simulation to Natively Use Real Robots.** Jiaming Tang et al. PEAR is the Post-training Engine for Agentic Robotics. Robot-Use RL learns from binary simulator success without demonstration SFT. The reviewed algorithm uses GRPO-style group-normalized advantages with an asynchronous REINFORCE loss, score centering, and group filtering, rather than simply stock clipped GRPO. The policy generates reasoning and numerical arm actions without external perception or skill tools. Reported results include 74.4% on LIBERO and 18/30 successful real-robot trials. Simulation training progresses from LIBERO to RoboDojo; checkpoint and transfer conditions matter when comparing results. Sources: [method and training appendix](https://arxiv.org/html/2611.18562v1), [code](https://github.com/mit-han-lab/pear), [weights](https://huggingface.co/collections/mit-han-lab/pear).

### CaPtain

**Post-Training Open Robot-Use Agents with a Physics Critic.** Yijia Fan et al. Frontier-agent trajectories initialize the model with SFT; multi-turn RL uses a privileged simulator critic to assign credit to individual requests. The critic is removed at inference. The harness exposes low-level perception, measurement, and guarded motion, with execution receipts. The paper reports 55.4% after SFT and 73.8% after RL on held-out LIBERO, alongside perturbation and transfer evaluations. **Version:** these notes describe v2, revised 2026-12-01. The earlier title was *A Pipeline for Post-Training Code-as-Policy Robot Agents*; retain one entry for this arXiv identity. Sources: [§3–4](https://arxiv.org/html/2610.40799v2), [implementation](https://github.com/waltstephen/CaPtain).

### ZAP

**Pretraining Knows What, Simulation Teaches How.** Benjamin Pikus et al. Zero-real Agent Policy first mines the base model's own successful simulation traces for SFT, then applies GRPO on simple simulated manipulation tasks. It uses neither frontier-teacher distillation nor real-world robot training data. The minimal interface specifies end-effector poses and gripper openings. The reviewed v1 reports 29/30 real bimanual YAM trials successful, matching Astra in the same harness. **Version:** method notes use [v1](https://arxiv.org/html/2610.35817v1), titled *Compositional Generalization in a Sim-Trained Robot Agent*. The current [v3 record](https://arxiv.org/abs/2610.35817v3) uses *Compositional Generalization for Agentic Robotics*. The [project](https://zero-real.github.io/) provides demonstrations and protocol details.

### Guava

**Distilling Frontier VLMs into a Compact Agent through a Robotic Manipulation Harness.** Haowen Liu et al. The teacher and compact model share perception, reasoning, action, and execution-feedback interfaces. The reviewed v3 trains Qwen3.5-4B on GPT-5.4 trajectories, including perturbation/recovery branches, and describes subsequent GRPO in §2.3. Evaluations cover custom simulation tasks, real Franka manipulation, and external benchmark transfer. It belongs under both distillation and RL. Its first arXiv version dates to June 16, but the catalog does not assert field-wide priority or assume all v3 components existed in v1. The abstract and experiment section give different trajectory-count descriptions; consult §3.2 and the release README before quoting a count. Sources: [paper](https://arxiv.org/html/2606.18363v3), [release](https://github.com/hdacnw/guava-release).

### CaP-X

**A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation.** Max Fu et al. Includes CaP-Gym, CaP-Bench, CaP-Agent0, and CaP-RL. The framework studies API abstraction, execution feedback, multi-turn code generation, and skill synthesis. CaP-RL directly updates a coding model with GRPO on three simulated tasks. Training uses privileged state APIs; evaluation includes noisy perception APIs and real Franka cube tasks. This is an important earlier robot-code RL reference, with different observations and action abstractions from native visual-action RUAs. Source: [§2–5](https://arxiv.org/html/2603.22435v1).

## Inference-time agents and interfaces

| First release | Work | Mechanism | Evidence | Resources |
| --- | --- | --- | --- | --- |
| 2026-10-01 | [OpenRUA](#openrua) | Coding agent + native ROS 2 workspace | Simulation benchmarks | [Paper v1](https://arxiv.org/html/2610.02459v1) · [Code](https://github.com/terminalworld/OpenRUA) |
| 2026-09-11 | [Agent as Policy](#agent-as-policy) | Runtime programming and feedback | Real manipulation | [Paper v4](https://arxiv.org/html/2609.12541v4) · [Code](https://github.com/agent-as-policy-2026/agent-as-policy) |
| 2026-09-09 | [Show-Harness](#show-harness) | Semantic action interface; frozen and fine-tuned modes | Simulation and hardware experiments | [Paper v1](https://arxiv.org/html/2609.10522v1) |

### OpenRUA

**Robot-Use Agents Are Zero-Shot Visuomotor Policies.** Zhaoyang Chu et al. A workspace exposes native ROS 2 documentation, terminal access, and starter tools. The agent writes its own perception and control programs rather than following a prescribed agent workflow. The paper evaluates CaP-Bench, LIBERO-PRO, and other simulation settings. “Zero-abstraction” is the authors' description of avoiding an extra agent-specific interface; ROS, robot controllers, and workspace documentation still provide structure. Sources: [§3 and evaluation protocol](https://arxiv.org/html/2610.02459v1), [repository](https://github.com/terminalworld/OpenRUA).

### Agent as Policy

**Agent as Policy for Robotic Manipulation.** Mengzhao Jia et al. Frozen general-purpose coding agents interpret observations, write programs, command motion, and revise behavior from real outcomes. A client/server interface returns camera images, robot state, and execution errors. The controller handles inverse kinematics and motor execution; the agent governs task execution. Real YAM tasks include assembly, throwing, and bimanual towel folding. Saved procedures and action batching address repeated-task efficiency. Notes use [v4, §3–4](https://arxiv.org/html/2609.12541v4), revised November 18, rather than assuming the initial release has identical protocols.

### Show-Harness

**Just a VLM Agent Can Play Robots.** Yanzhe Chen et al. A compact semantic action space is mapped to robot actions by embodiment-specific interpreters. The same interface supports frozen frontier models and small-model supervised adaptation through native vocabulary, without a dedicated action head. GUMI provides a GUI for demonstrations. This is both an interface paper and an SFT reference. Recovery and perception components are part of the system, so results should not be attributed solely to the VLM. Source: [§3–5](https://arxiv.org/html/2609.10522v1).

## Project reports

These entries have substantive author-provided methods or experiments but are not all arXiv papers.

### Physical Agent

**Learning Manipulation in the Native Distribution Retains Reasoning and In-Context Learning.** Junxiao Xu, Rui Yan, and Ye Zhao. Qwen3.5-4B is trained on roughly 1,000 demonstrations converted into physical tool calls: single-turn SFT followed by history-conditioned SFT. Calls specify up to eight end-effector targets; reasoning is added by a teacher. The project reports 79.2% over 120 original-task rollouts and one-demonstration in-context gains from 44.8% to 56.2% over 105 rollouts on 21 tasks. **Evidence:** simulation only; real hardware and RL are future directions. The project marks paper/code forthcoming, while [model weights](https://huggingface.co/GatechLIDAR/Physical-Agent-Ninelong-4B) are available. Source: [project, training and limitations sections](https://physical-agent-project.github.io/).

### Ishan Nagpal's distillation study

**Distilling GPT-6 Astra into Qwen3.5-4B for Agentic Robotics.** Uses uni-robot-agent in LIBERO, retaining 793 successful teacher episodes and 20,236 decisions for three-epoch full fine-tuning. On 40 unseen initial layouts, the report gives 0/40 for the base model, 9/40 for the student, and 31/40 for the teacher. The student solves no Spatial or Long scenes in that test. Separate visual probes find improvement in pointing but not grasp-state recognition. Multimodal-understanding SFT and RL are proposed next steps, not completed results. **Evidence:** simulation project report, not a verified formal paper or real-robot result. Source: [report and replayable runs](https://www.ishannagpal.com/robot).

### Astranomy

**An Empirical Study of GPT-6 Astra as a Native Robot Policy.** Jenai Xuning Yang, Ashna Khetan, and Shun Zhang, NVIDIA. Compares direct action generation, a persistent Codex agent, and orchestration of a robot foundation model. On simulated RoboLab-120, the report gives 66.3%, 74.8%, and 66.5% respectively, with substantial latency and token-cost differences. Ablations examine action representation, geometry, context, and auxiliary tools. **Status:** October 14, 2026 research report labeled CoRL 2026 LBR; the reviewed page still marks arXiv forthcoming. Sources: [report](https://research.nvidia.com/labs/srl/projects/astranomy/), [implementation](https://github.com/NVlabs/RoboLab/tree/main/policies/ai_native).

## Foundations

| Year | Work | Connection to RUA | Primary source |
| --- | --- | --- | --- |
| 2023 | VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models | Generated code composes grounded value maps; a motion planner supplies closed-loop trajectories. | [Project and paper](https://voxposer.github.io/) |
| 2022 | Code as Policies: Language Model Programs for Embodied Control | Language models generate programs composing perception and control APIs, including feedback loops. | [Project and paper](https://code-as-policies.github.io/) |
| 2022 | Inner Monologue: Embodied Reasoning through Planning with Language Models | Replans from language feedback about scenes, success, and human input. | [Project and paper](https://innermonologue.github.io/) |
| 2022 | Do As I Can, Not As I Say: Grounding Language in Robotic Affordances (SayCan) | Combines language-level usefulness with learned skill affordances; foundational skill-selection approach. | [Project and paper](https://say-can.github.io/) |

Years here refer to initial public work, not necessarily conference publication. Foundation descriptions are based on the linked author project explanations; these are not exhaustive paper reviews.

## Adjacent work

- **[RHO: Your Coding Agent is Secretly a Roboticist](https://arxiv.org/abs/2606.16458v1)** (2026-06-15) — Searches and improves multi-file policy repositories using execution/reward feedback. Important for the distinction between an agent developing a policy and an agent remaining in the control loop. **Reading status:** abstract screened; detailed methods not reviewed in this catalog pass.
- **Cléo / robot-dev agents** — [Author announcement](https://x.com/junyi42/status/2127845681163599947) describes generating simulation, data, and a separate reactive policy. Retained as a discussion lead in [POSTS.md](POSTS.md), not as a method-reviewed paper.

## Reading the evidence

- **Task success is protocol-specific.** LIBERO Spatial on 100 initial states, four-suite LIBERO, custom pick-and-place, and 30 real-robot trials measure different things.
- **Training-free refers to a component.** A frozen VLM may depend on pretrained perception, learned skills, or substantial controller engineering.
- **Simulation-only training is distinct from simulation-only evaluation.** Physical Agent and Nagpal's study currently report the latter; several other entries report real-robot transfer.
- **Interface granularity matters.** Semantic skills, geometric motion primitives, native ROS programs, and direct 7D actions expose different problems to the model.
- **Publication status and chronology matter.** Blog releases, LBR reports, preprints, and full conference papers should not be conflated. A first-submission date does not establish priority for components added in a later revision.
