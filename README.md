# Awesome RUA

A curated collection of **Robot-Use Agents**: language and vision-language agents that observe, reason, execute robot actions through tools or code, and use feedback to continue.

[Research notes](PAPERS.md) · [X posts & discussions](POSTS.md) · [Contribute](CONTRIBUTING.md)

In [Phillip Isola's framing](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html), an agent uses a robot as a tool, much as a computer-use agent uses a computer. This list covers simulation and real robots, with earlier planning and code-as-policy work as foundations.

## Contents

- [Inference-time Agents](#inference-time-agents)
- [Distillation & Imitation](#distillation--imitation)
- [Reinforcement Learning](#reinforcement-learning)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [Foundations & Related Work](#foundations--related-work)
- [Resources](#resources)
- [Contributing](#contributing)

## Organization

Three broad method families keep the list easy to browse. Each work has one primary home; short labels preserve overlapping training stages. Benchmarks and foundations are supporting reading, not additional learning paradigms. Paper titles open the paper directly; report titles open the original article.

| Method family | Organizing principle | Examples |
| --- | --- | --- |
| Inference-time Agents | Improve robot use through interfaces, reasoning, context, memory, or executable skills while keeping agent weights fixed. | OpenRUA, Agent as Policy, uni-robot-agent, JustRUA |
| Distillation & Imitation | Transfer teacher behavior, reasoning, or demonstrations into agent weights. | Physical Agent, EmbodyAgent, Guava |
| Reinforcement Learning | Improve the agent using rewards from its own interactions, with or without an SFT initialization. | PEAR, ZAP, CaPtain, RoMA |

This is a browsing taxonomy, not a claim that the methods are mutually exclusive. EmbodyAgent and Guava combine distillation with RL; CaPtain appears under RL and also uses teacher SFT. Physical Agent belongs in the broad distillation/imitation family: its demonstrated actions are converted into tool calls and augmented with teacher reasoning. Interface granularity, generated environments, and simulation-to-real transfer are described per entry.

## Inference-time Agents

Frozen-agent methods, including harness design and experience stored in context or external skills. Show-Harness also studies supervised adaptation.

- **[JustRUA: A Controlled Study of GPT-6 Robot-Use Agents](https://arxiv.org/abs/2611.16009)** (2026-11-11). Studies history, action duration, experience reuse, and scene geometry with a frozen model. [Project](https://zefanw.github.io/JustRUA/)

- **[Democratizing Robot-Use Agents: A Unified Harness with Open Models](https://arxiv.org/abs/2611.01560)** (2026-11-01). Unified tools and execution feedback enable out-of-the-box open-model robot use. [Code](https://github.com/Open-RUA/uni-robot-agent)

- **[Astranomy: An Empirical Study of GPT-6 Astra as a Native Robot Policy](https://research.nvidia.com/labs/srl/projects/astranomy/)** (Report · 2026-10-14). Compares direct, agentic, and orchestrated robot policies.

- **[EmbodiedEvo: Self-Evolving Coding Agent For Physical Intelligence](https://arxiv.org/abs/2610.18867)** (2026-10-13). Accumulates executable skills and lessons while keeping model weights fixed. [Project](https://lab.einsia.ai/embodiedevo/) · [Code](https://github.com/Einsia/EmbodiedEvo)

- **[OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies](https://arxiv.org/abs/2610.02459)** (2026-10-01). Frozen coding agents use a native ROS 2 workspace. [Code](https://github.com/terminalworld/OpenRUA)

- **[Recursive Harness Distillation across Agents for Robot Manipulation](https://arxiv.org/abs/2609.33378)** (2026-09-27). Transfers and refines external playbooks around a frozen VLA; no weight updates.

- **[Agent as Policy for Robotic Manipulation](https://arxiv.org/abs/2609.12541)** (2026-09-11). Frozen agents write and execute control programs with real-robot feedback. [Code](https://github.com/agent-as-policy-2026/agent-as-policy)

- **[Just a VLM Agent Can Play Robots](https://arxiv.org/abs/2609.10522)** (2026-09-09). Semantic action interfaces support frozen agents and supervised adaptation. `Also: imitation`

## Distillation & Imitation

Teacher trajectories, reasoning supervision, and demonstration learning. A later RL stage is marked explicitly. Project reports are labeled alongside papers.

- **[Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation](https://arxiv.org/abs/2611.30997)** (2026-11-23). Frozen specialist teachers supervise the generalist on its own rollouts.

- **[EmbodyAgent: Post-Training Embodied VLM Agents via Distillation, SFT, and RL](https://arxiv.org/abs/2611.26196)** (2026-11-19). Teacher trajectories → multimodal SFT → outcome RL. `Also: RL`

- **[Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation](https://arxiv.org/abs/2609.29389)** (2026-09-24). Perception-augmented harness and frontier-trajectory SFT. `Also: inference-time`

- **[Guava: Distilling Frontier VLMs into a Compact Agent through a Robotic Manipulation Harness](https://arxiv.org/abs/2606.18363)** (2026-06-16). Shared teacher/student harness, trajectory distillation, and GRPO. `Also: RL` [Code](https://github.com/hdacnw/guava-release)

- **[Physical Agent: Learning Manipulation in the Native Distribution Retains Reasoning and In-Context Learning](https://physical-agent-project.github.io/)** (Project report). Demonstration-based physical tool-call SFT with teacher-added reasoning.

- **[Distilling GPT-6 Astra into Qwen3.5-4B for Agentic Robotics](https://www.ishannagpal.com/robot)** (Project report). Successful teacher episodes supervise a compact robot-use agent.
## Reinforcement Learning

Reward-driven updates to the agent itself. Teacher-SFT → RL and self-success-SFT → RL are retained within this broad family. Distillation-first hybrids are listed above with an `Also: RL` label.

- **[RoMA: VLM as Universal Robot Policy via Environment Scaling](https://arxiv.org/abs/2611.41797)** (2026-11-30). Successful-trajectory SFT and RL in generated simulation environments. [Project](https://vlm-as-policy.github.io/RoMA/)

- **[Training Reasoning Models in Simulation to Natively Use Real Robots](https://arxiv.org/abs/2611.18562)** (2026-11-13). PEAR / Robot-Use RL: reinforcement learning without demonstration SFT. [Project](https://mit-han-lab.github.io/pear-blog/) · [Code](https://github.com/mit-han-lab/pear)

- **[CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic](https://arxiv.org/abs/2610.40799)** (2026-10-29). Teacher SFT followed by multi-turn RL with simulator-based credit assignment. `Also: distillation` [Code](https://github.com/waltstephen/CaPtain)

- **[Pretraining Knows What, Simulation Teaches How: Compositional Generalization for Agentic Robotics](https://arxiv.org/abs/2610.35817)** (2026-10-26). ZAP: self-success SFT followed by GRPO; no frontier teacher. [Project](https://zero-real.github.io/)

- **[CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation](https://arxiv.org/abs/2603.22435)** (2026-03-23). CaP-RL improves executable robot programs with GRPO. `Also: benchmark`

## Benchmarks & Evaluation

Task suites and controlled evaluation resources. JustRUA and Astranomy, listed above, also provide controlled studies.

- **[RUIBench: What Makes a Good Robot-Use Interface?](https://arxiv.org/abs/2611.31115)** (2026-11-23). 30 tasks and 13 interfaces isolate action abstraction, feedback, and completion judgment.

- **[RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments](https://arxiv.org/abs/2610.10409)** (2026-10-07). 84 simulation tasks span manipulation, mobile manipulation, locomotion, driving, and flight. [Project](https://robotworldai.github.io/)

## Foundations & Related Work

A reading path from grounded language planning to executable skills, robot foundation models, and current robot-use / robot-dev systems. Entries are selected for their connection to RUA and observed academic or community attention. The three method categories above remain unchanged; the time periods below provide historical context.

**Attention snapshot: 2026-12-03.** **C** = citations in the linked OpenAlex record; **HF** = upvotes displayed on the Hugging Face paper page; **X** = views on one linked original announcement. These are separate signals, not a combined score. Older papers have had longer to accumulate citations. [Metric sources and coverage](ATTENTION.md).

### 2026: recent robot-use and robot-dev work

| First release | Work | Connection to RUA | Observed attention |
| --- | --- | --- | --- |
| 2026-12-02 | [Cléo: From Robot-Use To Robot-Dev Agents](https://cleo.blog/) | **Project report; robot development.** Builds simulation, generates teacher data, trains a separate reactive policy, and iterates using rollout failures. The frontier agent runs during development; the deployed student controls the robot. | [X: 84,267](https://x.com/junyi42/status/2127845681163599947) |
| 2026-11-30 | [RoMA](https://arxiv.org/abs/2611.41797) | **RUA environment scaling.** Generated simulation environments supply training tasks for a robot-use policy. | [HF: 9](https://huggingface.co/papers/2611.41797) |
| 2026-11-13 | [PEAR / Robot-Use RL](https://arxiv.org/abs/2611.18562) | **RUA post-training.** Reward-based training updates the agent itself; see the RL section for method details. | [X: 121,321](https://x.com/jmtang42/status/2121303649976455502) |
| 2026-10-29 | [Gym-Anything for Robotics: Scaling physical simulations with digital agents](https://arxiv.org/abs/2610.40565) | **Environment and data construction.** Coding agents build and audit simulation environments for agent evaluation and policy learning. Its RoboWorld differs from the 84-task RobotWorld benchmark. | Not verified |
| 2026-10-16 | [HexaShell: A Universal Harness for Robot Coding Agents in Simulation and the Real World](https://arxiv.org/abs/2610.23479v3) | **Robot-use harness.** Reviewed v3 uses a shared Python interface and 14 generic tools across simulation and real robots. | [HF: 54](https://huggingface.co/papers/2610.23479) |
| 2026-06-30 | [ASPIRE: Agentic /Skills Discovery for Robotics](https://arxiv.org/abs/2607.00272) | **Reusable robot skills.** Repairs executable robot programs from feedback and retains validated skills in an external library. | [HF: 23](https://huggingface.co/papers/2607.00272) |
| 2026-06-18 | [ENPIRE: Agentic Robot Policy Self-Improvement in the Real World](https://arxiv.org/abs/2606.19980) | **Robot development.** Agents manage physical evaluation and policy-improvement loops, including resets, verification, and training changes. | [HF: 14](https://huggingface.co/papers/2606.19980) |
| 2026-06-17 | [Playful Agentic Robot Learning (RATs)](https://arxiv.org/abs/2606.19419) | **Exploration and skill memory.** Invents play tasks, revises code through feedback, and accumulates skills for downstream tasks without gradient updates. | [HF: 48](https://huggingface.co/papers/2606.19419) |
| 2026-06-15 | [RHO: Your Coding Agent is Secretly a Roboticist](https://arxiv.org/abs/2606.16458) | **Robot development.** Improves multi-file policy repositories using execution and reward feedback. Abstract-screened; detailed methods not reviewed here. | Not verified |

### 2025: embodied reasoning and generalist policies

| First release | Work | Connection to RUA | Observed attention |
| --- | --- | --- | --- |
| 2025-07-02 | [RoboBrain 2.0 Technical Report](https://arxiv.org/abs/2507.02029) | **Embodied-reasoning substrate.** Combines spatial perception, trajectory prediction, and planning capabilities for robot-agent systems. | [HF: 36](https://huggingface.co/papers/2507.02029) |
| 2025 | [π0.5](https://arxiv.org/abs/2504.16054) | **VLA comparison and student policy.** Uses heterogeneous co-training for open-world manipulation; also a policy substrate in robot-dev work. | [C: 2,625](https://openalex.org/W4414674749) · [HF: 5](https://huggingface.co/papers/2504.16054) |
| 2025 | [Gemini Robotics](https://arxiv.org/abs/2503.20020) | **Embodied reasoning + VLA.** Pairs embodied-reasoning capabilities with a robot action model; relevant to agent/controller decomposition. | [C: 778](https://openalex.org/W4409015946) · [HF: 31](https://huggingface.co/papers/2503.20020) |
| 2025 | [Magma](https://arxiv.org/abs/2502.13130) | **Digital/physical agent model.** Joint spatial-temporal grounding for UI navigation and robotic manipulation. | [C: 274](https://openalex.org/W4413147337) · [HF: 58](https://huggingface.co/papers/2502.13130) |

### 2022–2024: foundations

| First release | Work | Connection to RUA | Observed attention |
| --- | --- | --- | --- |
| 2024 | [ReKep](https://arxiv.org/abs/2409.01652) | **Constraint-based control.** Turns language and visual keypoints into executable geometric constraints solved in a perception-action loop. | [C: 578](https://openalex.org/W4402955063) |
| 2024 | [OpenVLA](https://arxiv.org/abs/2406.09246) | **VLA comparison.** Open generalist action policy and adaptation baseline; useful when comparing agentic control with learned visuomotor execution. | [C: 5,406](https://openalex.org/W4399695759) · [HF: 46](https://huggingface.co/papers/2406.09246) |
| 2023 | [Eureka](https://arxiv.org/abs/2310.12931) | **Robot development.** Generates and improves reward code used to train a separate RL controller. | [C: 1,111](https://openalex.org/W4387839203) · [HF: 26](https://huggingface.co/papers/2310.12931) |
| 2023 | [RT-2](https://arxiv.org/abs/2307.15818) | **VLA comparison.** Co-trains robot action tokens and web vision-language tasks; a direct-action comparison for tool-using agents. | [C: 4,149](https://openalex.org/W4385473486) · [HF: 34](https://huggingface.co/papers/2307.15818) |
| 2023 | [VoxPoser](https://arxiv.org/abs/2307.05973) | **Geometric grounding.** Composes 3D value maps with language-model code and uses a motion planner for execution. | [C: 1,439](https://openalex.org/W4384264726) · [HF: 4](https://huggingface.co/papers/2307.05973) |
| 2023 | [Voyager](https://arxiv.org/abs/2305.16291) | **Skill memory; Minecraft.** Accumulates executable skills through feedback without updating the LLM; a virtual-world precursor to robot skill libraries. | [C: 4,424](https://openalex.org/W4378505261) · [HF: 13](https://huggingface.co/papers/2305.16291) |
| 2023 | [PaLM-E](https://arxiv.org/abs/2303.03378) | **Multimodal reasoning.** Integrates sensor observations into a language model for embodied reasoning and planning. | [C: 4,461](https://openalex.org/W4323572061) |
| 2022 | [Code as Policies](https://arxiv.org/abs/2209.07753) | **Executable control.** Generates programs composing perception and control APIs, including feedback loops. | [C: 2,733](https://openalex.org/W4383097638) · [HF: 1](https://huggingface.co/papers/2209.07753) |
| 2022 | [Inner Monologue](https://arxiv.org/abs/2207.05608) | **Feedback planning.** Feeds scene descriptions and success feedback back into language planning. | [C: 1,983](https://openalex.org/W4285428875) |
| 2022 | [SayCan: Do As I Can, Not As I Say](https://arxiv.org/abs/2204.01691) | **Skill planning.** Grounds language-level skill selection in learned affordances. | [C: 4,155](https://openalex.org/W4224912544) · [HF: 1](https://huggingface.co/papers/2204.01691) |

The VLA entries are comparison points and possible execution/student policies. Voyager is a Minecraft agent. Robot-dev entries train or improve a separate controller. Including them here does not classify every work as a direct robot-use policy. Dates use initial public release, which can precede the conference year in OpenAlex.

## Resources

### Implementations & harnesses

- [PEAR](https://github.com/mit-han-lab/pear) — Robot-use RL training infrastructure and simulation/real-robot workflows.
- [Guava](https://github.com/hdacnw/guava-release) — Manipulation harness, simulation trajectory collection, recovery branches, and SFT/GRPO tools.
- [CaPtain](https://github.com/waltstephen/CaPtain) — Harness and post-training implementation accompanying the CaPtain paper.
- [OpenRUA](https://github.com/terminalworld/OpenRUA) — Workspace and native ROS 2 access for coding agents.
- [Agent as Policy](https://github.com/agent-as-policy-2026/agent-as-policy) — Runtime robot interface for general-purpose coding agents.
- [uni-robot-agent](https://github.com/Open-RUA/uni-robot-agent) — Unified robot-use harness with its own open-model study; also used in Nagpal's distillation study. This is a separate project from terminalworld/OpenRUA.
- [Astranomy implementation](https://github.com/NVlabs/RoboLab/tree/main/policies/ai_native) — Native AI policy configurations in RoboLab.
- [Inspect Robots](https://github.com/robocurve/inspect-robots) — Evaluation framework used by Robocurve's real-arm reports.

### Models & data

- [PEAR model collection](https://huggingface.co/collections/mit-han-lab/pear) — Released checkpoints associated with Robot-Use RL.
- [Physical-Agent-Ninelong-4B](https://huggingface.co/GatechLIDAR/Physical-Agent-Ninelong-4B) — Qwen3.5-4B adapted to native physical tool calls.
- [CaPtain collection](https://huggingface.co/collections/YijiaFan/captain-6ae3314bcf088fae95904168) — Author-maintained model collection.
- [Guava release](https://github.com/hdacnw/guava-release) — Links to the Guava-4B checkpoint and trajectory collection workflow.
- [Agent as Policy dataset](https://huggingface.co/datasets/Agent-as-Policy/agent-as-policy) — Author-linked execution data.

Resource links describe released or author-linked artifacts, not independent reproduction of their results.

### Additional evaluation resources


- [CaP-X / CaP-Bench](https://arxiv.org/html/2603.22435v1) — Evaluates executable policies across API abstraction and interaction settings.
- [LIBERO and perturbation evaluations](https://mit-han-lab.github.io/pear-blog/) — PEAR documents original tasks, instruction changes, robustness, and transfer separately.
- [RoboLab-120](https://research.nvidia.com/labs/srl/projects/astranomy/) — Astranomy provides interface ablations and runtime/token-cost analysis.
- [Real-arm trial records](https://openai.robocurve.org/gpt-6-astra/) — Robocurve exposes trial transcripts, videos, and scoring for two manipulation tasks.

For comparisons, record the task subset, initial-state split, observation privileges, action primitives, model/version, inference budget, and whether success is judged by a simulator or a human.

### Articles & demonstrations

- [Robot-Use Agents — Phillip Isola](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html) — Conceptual framing, September 2026.
- [Claude plays robotics — Anthropic](https://www.anthropic.com/research/claude-plays-robotics) — Studies how control abstraction changes capability across robot bodies; includes simulation and a real quadruped.
- [GPT-6 Astra on robotic manipulation — Robocurve](https://openai.robocurve.org/gpt-6-astra/) — Real-arm comparison: strong block placement does not imply equally strong insertion.
- [Physical Agent](https://physical-agent-project.github.io/) — Simulation SFT and in-context learning report; weights linked, paper/code marked forthcoming at review.
- [Distilling GPT-6 Astra into Qwen3.5-4B — Ishan Nagpal](https://www.ishannagpal.com/robot) — Simulation study with failure analysis and replayable trajectories.
- [Astranomy — NVIDIA](https://research.nvidia.com/labs/srl/projects/astranomy/) — Research report comparing direct, agentic, and orchestrated policies.

See [POSTS.md](POSTS.md) for author announcements and substantive discussion on X.

## Contributing

Open a [resource suggestion](https://github.com/LambdaHumanoid/Awesome-RUA/issues/new/choose) or a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for inclusion criteria and entry formats.

Reviewed through **2026-12-03**. Dates refer to first arXiv submission when available. Project reports are labeled explicitly. Results and resource availability belong to their original protocols and source versions; see [research notes](PAPERS.md) for details.

Maintained by [LambdaHumanoid](https://github.com/LambdaHumanoid). List layout inspired by [awesome-humanoid-robot-learning](https://github.com/YanjieZe/awesome-humanoid-robot-learning) and [Awesome-UMI](https://github.com/LambdaHumanoid/Awesome-UMI). Linked work belongs to its respective authors.
