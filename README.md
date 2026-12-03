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

| Year | Work | Connection to RUA | Primary source |
| --- | --- | --- | --- |
| 2023 | [VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models](https://voxposer.github.io/) | Generated code composes grounded value maps; a motion planner supplies closed-loop trajectories. | [Project and paper](https://voxposer.github.io/) |
| 2022 | [Code as Policies: Language Model Programs for Embodied Control](https://code-as-policies.github.io/) | Language models generate programs composing perception and control APIs, including feedback loops. | [Project and paper](https://code-as-policies.github.io/) |
| 2022 | [Inner Monologue: Embodied Reasoning through Planning with Language Models](https://innermonologue.github.io/) | Replans from language feedback about scenes, success, and human input. | [Project and paper](https://innermonologue.github.io/) |
| 2022 | [Do As I Can, Not As I Say: Grounding Language in Robotic Affordances (SayCan)](https://say-can.github.io/) | Combines language-level usefulness with learned skill affordances; foundational skill-selection approach. | [Project and paper](https://say-can.github.io/) |

Years here refer to initial public work, not necessarily conference publication. Foundation descriptions are based on the linked author project explanations; these are not exhaustive paper reviews.

### Adjacent work

- **[RHO: Your Coding Agent is Secretly a Roboticist](https://arxiv.org/abs/2606.16458v1)** (2026-06-15) — Searches and improves multi-file policy repositories using execution/reward feedback. Important for the distinction between an agent developing a policy and an agent remaining in the control loop. **Reading status:** abstract screened; detailed methods not reviewed in this catalog pass.
- **Cléo / robot-dev agents** — [Author announcement](https://x.com/junyi42/status/2127845681163599947) describes generating simulation, data, and a separate reactive policy. Retained as a discussion lead in [POSTS.md](POSTS.md), not as a method-reviewed paper.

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
