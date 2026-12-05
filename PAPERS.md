# Awesome RUA — Research Notes

[Home](README.md) · [X posts](POSTS.md) · [Contribute](CONTRIBUTING.md)

**Reviewed: 2026-12-03.** The homepage is the direct-link reading list. These notes retain source versions, method details, and evaluation scope. Project reports are explicitly labeled. Numerical results are author-reported.

## Inference-time Agents

### JustRUA

**[JustRUA: A Controlled Study of GPT-6 Robot-Use Agents](https://arxiv.org/abs/2611.16009)** · 2026-11-11.

Zefan Wang et al. Controlled simulation study on RoboDojo. The final harness retains episode history, bounded motion, grip readings, predicted depth, and coordinate-solving code. Demonstration reuse and self-written skills are ablations, not components of the final configuration. The study uses a selected 111-episode evaluation set rather than the full 2,100-episode benchmark protocol; its sequential design choices are not a full factorial comparison. Source: [v1, §§2–5](https://arxiv.org/html/2611.16009v1).

### LEASH

**[LEASH: Stay Safe in Agentic Robotics](https://arxiv.org/abs/2611.14115)** · 2026-11-10.

Qinfeng Zhu et al.; first submitted **2026-11-10**, reviewed **v1**. Frozen planners act through a tool-calling robot harness; LEASH adds a task gate before planning, an action gate before each tool call, and a commit gate before irreversible operations such as releasing the gripper or pouring. A multimodal decision model (Jev by default) scores each candidate against the current camera views; a rejected action returns to the planner for replanning, and no planner weights change. RoboRisk covers five risk categories with 92 simulated tasks (MuJoCo, Franka Panda, three seeds) and 13 real-robot tasks (Dobot CR5V2 with two RealSense D455 cameras, one run each); outcomes are manually judged. Author-reported: GPT-6 Astra's harm rate falls from 11.23% to 0.00% in simulation and from 15.38% to 0.00% on the real robot, and safe-success rate rises for every reported planner and environment pair. Residual harm remains for weaker planners (GPT-6 Luna, 12.68% in simulation; Grok 4.7, 38.46% on the real robot).

[Paper v1](https://arxiv.org/abs/2611.14115v1) · [Project](https://zhuqinfeng1999.github.io/LEASH/) · [Code](https://github.com/zhuqinfeng1999/LEASH)

### uni-robot-agent

**[Democratizing Robot-Use Agents: A Unified Harness with Open Models](https://arxiv.org/abs/2611.01560)** · 2026-11-01.

Jiarui Yuan et al. A modular harness connects model runtimes, tools, and robot backends through shared interfaces. Its reported open-model results use an out-of-the-box policy; support for future training does not imply a distillation experiment. The paper evaluates simulation and 19 real-world tasks and studies geometry, feedback, latency, and model capabilities. Source: [v1, §§2–6](https://arxiv.org/html/2611.01560v1).

### Astranomy

**[Astranomy: An Empirical Study of GPT-6 Astra as a Native Robot Policy](https://research.nvidia.com/labs/srl/projects/astranomy/)** · Report · 2026-10-14.

Jenai Xuning Yang, Ashna Khetan, and Shun Zhang, NVIDIA. Compares direct action generation, a persistent Codex agent, and orchestration of a robot foundation model. On simulated RoboLab-120, the report gives 66.3%, 74.8%, and 66.5% respectively, with substantial latency and token-cost differences. Ablations examine action representation, geometry, context, and auxiliary tools. **Status:** October 14, 2026 research report labeled CoRL 2026 LBR; the reviewed page still marks arXiv forthcoming. Sources: [report](https://research.nvidia.com/labs/srl/projects/astranomy/), [implementation](https://github.com/NVlabs/RoboLab/tree/main/policies/ai_native).

### EmbodiedEvo

**[EmbodiedEvo: Self-Evolving Coding Agent For Physical Intelligence](https://arxiv.org/abs/2610.18867)** · 2026-10-13.

Wenyi Li et al.; first submitted **2026-10-13**, reviewed **v2, 2026-10-14**. A coding agent accumulates executable Skills and diagnostic Lessons through physical feedback on one Playground scene per task, then freezes those artifacts for fresh agents acting in unseen scenes. Weights stay unchanged; the agent still runs in the control loop. This is inference-time skill and experience learning. Reported evidence is RoboDojo simulation. The repository BibTeX uses an earlier “Self-improving Coding Agents” title.

[Paper v2](https://arxiv.org/abs/2610.18867v2) · [Project](https://lab.einsia.ai/embodiedevo/) · [Code](https://github.com/Einsia/EmbodiedEvo)

### OpenRUA

**[OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies](https://arxiv.org/abs/2610.02459)** · 2026-10-01.

Zhaoyang Chu et al. A workspace exposes native ROS 2 documentation, terminal access, and starter tools. The agent writes its own perception and control programs rather than following a prescribed agent workflow. The paper evaluates CaP-Bench, LIBERO-PRO, and other simulation settings. “Zero-abstraction” is the authors' description of avoiding an extra agent-specific interface; ROS, robot controllers, and workspace documentation still provide structure. Sources: [§3 and evaluation protocol](https://arxiv.org/html/2610.02459v1), [repository](https://github.com/terminalworld/OpenRUA).

### Recursive Harness Distillation

**[Recursive Harness Distillation across Agents for Robot Manipulation](https://arxiv.org/abs/2609.33378)** · 2026-09-27.

Seungyeon Kim et al.; first submitted **2026-09-27**, v1. A stronger agent condenses robot-intervention experience into a reusable playbook for a lighter agent and refines it using the recipient's execution feedback. The playbook improves manipulation around a frozen VLA, with simulation and real-robot evaluations. **No model parameters are updated.**

[Paper v1](https://arxiv.org/abs/2609.33378v1) · [arXiv record](https://arxiv.org/abs/2609.33378)

### Agent as Policy

**[Agent as Policy for Robotic Manipulation](https://arxiv.org/abs/2609.12541)** · 2026-09-11.

Mengzhao Jia et al. Frozen general-purpose coding agents interpret observations, write programs, command motion, and revise behavior from real outcomes. A client/server interface returns camera images, robot state, and execution errors. The controller handles inverse kinematics and motor execution; the agent governs task execution. Real YAM tasks include assembly, throwing, and bimanual towel folding. Saved procedures and action batching address repeated-task efficiency. Notes use [v4, §3–4](https://arxiv.org/html/2609.12541v4), revised November 18, rather than assuming the initial release has identical protocols.

**AGP-Accelerate — follow-up project report, reviewed 2026-12-04.** Mengzhao Jia and Meng Jiang (University of Notre Dame), Yang Lin (UC San Diego), and Xixin Zhang (UC San Diego / San Diego State University). The interface batches condition-checked action sequences, supplies aligned depth and reachable-pose guidance, reuses measured points until disturbed, and exposes compact `measure` / `run` tools. The authors report 2.2–4.9× lower mean completion times across five physical tasks using the same GPT-6 Astra settings, **among completed trials**. Optional scene reconstruction and cuRobo planning add whole-arm obstacle checks. This is an inference-time interface update to AGP, not a new model-training paper. Source: [author report, §§2–4](https://jill0001.github.io/blog/accelerating-robot-use-agents/), [announcement, 2026-12-03 Asia/Shanghai](https://x.com/JillJia6/status/2128259390763642980).

### Show-Harness

**[Just a VLM Agent Can Play Robots](https://arxiv.org/abs/2609.10522)** · 2026-09-09.

Yanzhe Chen et al. A compact semantic action space is mapped to robot actions by embodiment-specific interpreters. The same interface supports frozen frontier models and small-model supervised adaptation through native vocabulary, without a dedicated action head. GUMI provides a GUI for demonstrations. This is both an interface paper and an SFT reference. Recovery and perception components are part of the system, so results should not be attributed solely to the VLM. Source: [§3–5](https://arxiv.org/html/2609.10522v1).

## Distillation & Imitation

### Robo-MOPD

**[Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation](https://arxiv.org/abs/2611.30997)** · 2026-11-23.

Xinxin Liu et al.; first submitted **2026-11-23**, v1. A generalist Qwen3.5-9B planner generates its own closed-loop simulator trajectories while frozen domain specialists provide token-level supervision. Perception tools and low-level executors remain frozen. Unlike offline teacher-trace SFT, this directly studies on-policy specialist consolidation across LIBERO-PRO and RoboCasa365. The method's simulator outcome is used for filtering, not as the distillation objective; online RL is a comparison baseline. The specialist teachers themselves originate from post-training.

[Paper v1](https://arxiv.org/html/2611.30997v1) · [arXiv record](https://arxiv.org/abs/2611.30997)

### EmbodyAgent

**[EmbodyAgent: Post-Training Embodied VLM Agents via Distillation, SFT, and RL](https://arxiv.org/abs/2611.26196)** · 2026-11-19.

Wei Dai et al. A black-box teacher produces successful think-then-code trajectories; SFT updates both vision and language parameters, followed by group-relative outcome RL with runtime-error penalties. The shared tool exposes observation and 7D actions rather than a manipulation-skill library. The paper reports 0/100 → 14/100 → 84/100 on held-out initial states of ten LIBERO Spatial tasks. These are familiar tasks with held-out states, not all-suite or unseen-task results. The text reports test evaluation after every RL round, so state separation alone does not establish untouched final model selection. No real-robot evaluation or public code link was established in the reviewed paper.

### Robo-Harness K1

**[Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation](https://arxiv.org/abs/2609.29389)** · 2026-09-24.

Zexi Li et al.; first submitted **2026-09-24**, reviewed **v2, 2026-11-24**. A perception-tool harness gives agents calibrated geometry, persistent visual anchors, and grasp candidates. It studies frozen frontier deployment and SFT of a Qwen3.5-9B student on successful Gemini tool-use trajectories, using language-side LoRA with a frozen vision encoder. Teacher and student share the harness. This work combines inference-time harness design and weight distillation. Simulation transfer and a small real Piper study are reported; frontier hardware results do not establish student hardware performance.

[Paper v2](https://arxiv.org/html/2609.29389v2) · [arXiv record](https://arxiv.org/abs/2609.29389)

### Guava

**[Guava: Distilling Frontier VLMs into a Compact Agent through a Robotic Manipulation Harness](https://arxiv.org/abs/2606.18363)** · 2026-06-16.

Haowen Liu et al. The teacher and compact model share perception, reasoning, action, and execution-feedback interfaces. The reviewed v3 trains Qwen3.5-4B on GPT-5.4 trajectories, including perturbation/recovery branches, and describes subsequent GRPO in §2.3. Evaluations cover custom simulation tasks, real Franka manipulation, and external benchmark transfer. Its first arXiv version dates to June 16; these notes describe v3. The abstract and experiment section give different trajectory-count descriptions; consult §3.2 and the release README before quoting a count. Sources: [paper](https://arxiv.org/html/2606.18363v3), [release](https://github.com/hdacnw/guava-release).

### Physical Agent

**[Physical Agent: Learning Manipulation in the Native Distribution Retains Reasoning and In-Context Learning](https://physical-agent-project.github.io/)** · Project report.

Junxiao Xu, Rui Yan, and Ye Zhao. Qwen3.5-4B is trained on roughly 1,000 demonstrations converted into physical tool calls: single-turn SFT followed by history-conditioned SFT. Calls specify up to eight end-effector targets; reasoning is added by a teacher. The project reports 79.2% over 120 original-task rollouts and one-demonstration in-context gains from 44.8% to 56.2% over 105 rollouts on 21 tasks. **Evidence:** simulation only; real hardware and RL are future directions. The project marks paper/code forthcoming, while [model weights](https://huggingface.co/GatechLIDAR/Physical-Agent-Ninelong-4B) are available. Source: [project, training and limitations sections](https://physical-agent-project.github.io/). Its supervision combines demonstration actions and teacher-provided reasoning; the project does not establish full frontier-generated action trajectories. Both RL and on-policy self-distillation are future directions.

### Ishan Nagpal's distillation study

**[Distilling GPT-6 Astra into Qwen3.5-4B for Agentic Robotics](https://www.ishannagpal.com/robot)** · Project report.

Uses uni-robot-agent in LIBERO, retaining 793 successful teacher episodes and 20,236 decisions for three-epoch full fine-tuning. On 40 unseen initial layouts, the report gives 0/40 for the base model, 9/40 for the student, and 31/40 for the teacher. The student solves no Spatial or Long scenes in that test. Separate visual probes find improvement in pointing but not grasp-state recognition. Multimodal-understanding SFT and RL are proposed next steps, not completed results. **Evidence:** simulation project report, not a verified formal paper or real-robot result. Source: [report and replayable runs](https://www.ishannagpal.com/robot).

## Reinforcement Learning

### Neso

**[Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](https://arxiv.org/abs/2612.02557)** · Technical report, first submitted 2026-12-01; v1 reviewed 2026-12-04.

MolinX Team. Core contributors include Kehan Li, Kun Xiang, Zesen Cheng, Pengchong Qiao, Minghao Zhu, Bohan Hou, and Xin Li; contributor Siteng Huang posted the announcement. Qwen3.8-27B receives on-policy simulation RL with physical-progress credit, prerequisite-linked task curricula, and staged context annealing. Approximately 18K successful rollouts supervise Qwen3.5-4B before further RL. A Codex-based harness exposes camera/state observations and end-effector/gripper commands through MCP. The authors report 70.6% and 71.6% on LIBERO-Spatial for 27B and 4B. **Transfer evidence for 27B:** 60.0% on RoboDojo General Pick-up in dual-arm simulation; 12/40 successes across four physical OpenARM tasks. The reported approximately 1,000 H100-equivalent GPU-hours are a compute conversion from H20 training, not a measured H100 run.

Sources: [v1 methods, evaluation, and contributor list](https://arxiv.org/html/2612.02557v1), [official implementation](https://github.com/molinx-ai/Neso), [project](https://molinx.com/research/neso/index.html), [Siteng Huang's affiliation](https://kyonhuang.top/). Releases: [4B weights](https://huggingface.co/molinx-ai/Neso-4B), [27B weights](https://huggingface.co/molinx-ai/Neso-27B), [Neso-18K trajectories](https://huggingface.co/datasets/molinx-ai/Neso-18K).

### RoMA

**[RoMA: VLM as Universal Robot Policy via Environment Scaling](https://arxiv.org/abs/2611.41797)** · 2026-11-30.

Siyuan Hu et al. The project describes coding-agent synthesis of 5,000 SAPIEN environments with executable success checks, followed by successful-trajectory SFT and GRPO. The policy combines images, camera calibration, robot state, and primitive actions. The same checks filter SFT trajectories and provide RL rewards. Evaluation includes transfer to LIBERO-Pro, RoboLab-120, and real hardware. Method notes are grounded in the [project's training section](https://vlm-as-policy.github.io/RoMA/); the arXiv record supplies paper metadata. Code/model release was not verified for this entry.

### PEAR

**[Training Reasoning Models in Simulation to Natively Use Real Robots](https://arxiv.org/abs/2611.18562)** · 2026-11-13.

Jiaming Tang et al. PEAR is the Post-training Engine for Agentic Robotics. Robot-Use RL learns from binary simulator success without demonstration SFT. The reviewed algorithm uses GRPO-style group-normalized advantages with an asynchronous REINFORCE loss, score centering, and group filtering, rather than simply stock clipped GRPO. The policy generates reasoning and numerical arm actions without external perception or skill tools. Reported results include 74.4% on LIBERO and 18/30 successful real-robot trials. Simulation training progresses from LIBERO to RoboDojo; checkpoint and transfer conditions matter when comparing results. Sources: [method and training appendix](https://arxiv.org/html/2611.18562v1), [code](https://github.com/mit-han-lab/pear), [weights](https://huggingface.co/collections/mit-han-lab/pear).

### CaPtain

**[CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic](https://arxiv.org/abs/2610.40799)** · 2026-10-29.

Yijia Fan et al. Frontier-agent trajectories initialize the model with SFT; multi-turn RL uses a privileged simulator critic to assign credit to individual requests. The critic is removed at inference. The harness exposes low-level perception, measurement, and guarded motion, with execution receipts. The paper reports 55.4% after SFT and 73.8% after RL on held-out LIBERO, alongside perturbation and transfer evaluations. **Version:** these notes describe v2, revised 2026-12-01. The earlier title was *A Pipeline for Post-Training Code-as-Policy Robot Agents*; retain one entry for this arXiv identity. Sources: [§3–4](https://arxiv.org/html/2610.40799v2), [implementation](https://github.com/waltstephen/CaPtain).

### ZAP

**[Pretraining Knows What, Simulation Teaches How: Compositional Generalization for Agentic Robotics](https://arxiv.org/abs/2610.35817)** · 2026-10-26.

Benjamin Pikus et al. Zero-real Agent Policy first mines the base model's own successful simulation traces for SFT, then applies GRPO on simple simulated manipulation tasks. It uses neither frontier-teacher distillation nor real-world robot training data. The minimal interface specifies end-effector poses and gripper openings. The reviewed v1 reports 29/30 real bimanual YAM trials successful, matching Astra in the same harness. **Version:** method notes use [v1](https://arxiv.org/html/2610.35817v1), titled *Compositional Generalization in a Sim-Trained Robot Agent*. The current [v3 record](https://arxiv.org/abs/2610.35817v3) uses *Compositional Generalization for Agentic Robotics*. The [project](https://zero-real.github.io/) provides demonstrations and protocol details.

### CaP-X

**[CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation](https://arxiv.org/abs/2603.22435)** · 2026-03-23.

Max Fu et al. Includes CaP-Gym, CaP-Bench, CaP-Agent0, and CaP-RL. The framework studies API abstraction, execution feedback, multi-turn code generation, and skill synthesis. CaP-RL directly updates a coding model with GRPO on three simulated tasks. Training uses privileged state APIs; evaluation includes noisy perception APIs and real Franka cube tasks. This is an important earlier robot-code RL reference, with different observations and action abstractions from native visual-action RUAs. Source: [§2–5](https://arxiv.org/html/2603.22435v1).

## Benchmarks & Evaluation

### RUIBench

**[RUIBench: What Makes a Good Robot-Use Interface?](https://arxiv.org/abs/2611.31115)** · 2026-11-23.

Yanzhe Chen et al. RUIKit varies action abstraction and interaction form while sharing perception and control. RUIBench supplies 30 tasks across five suites with fixed development/test missions. Evaluation separates physical outcomes from agents’ completion claims and models reasoning delay in dynamic scenes. The paper includes frozen frontier agents, a fine-tuned small model, and real-robot interface experiments. Source: [v1, §§3–5](https://arxiv.org/html/2611.31115v1).

### RobotWorld

**[RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments](https://arxiv.org/abs/2610.10409)** · 2026-10-07.

Zhiqin Yang et al. A common interaction protocol connects agents to heterogeneous robot environments, preserving task-specific observations, action semantics, controller assistance, and budgets. Agents alternate analysis and execution; evaluator-only state stays outside their tools. The benchmark measures task outcomes and resource use across 84 tasks. Results depend on each task’s interface contract, and the live project leaderboard can differ from the paper snapshot. Source: [v1, §§3–5](https://arxiv.org/html/2610.10409v1).

## Foundations & Related Work

Language planning, executable robot control, reusable skills, and robot-dev agents.

**Attention snapshot: 2026-12-03.** **C** = citations in the linked OpenAlex record; **HF** = upvotes displayed on the Hugging Face paper page; **X** = views on one linked original announcement. [Metric sources and coverage](ATTENTION.md).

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

### 2022–2024: foundations

| First release | Work | Connection to RUA | Observed attention |
| --- | --- | --- | --- |
| 2024 | [ReKep](https://arxiv.org/abs/2409.01652) | **Constraint-based control.** Turns language and visual keypoints into executable geometric constraints solved in a perception-action loop. | [C: 578](https://openalex.org/W4402955063) |
| 2023 | [Eureka](https://arxiv.org/abs/2310.12931) | **Robot development.** Generates and improves reward code used to train a separate RL controller. | [C: 1,111](https://openalex.org/W4387839203) · [HF: 26](https://huggingface.co/papers/2310.12931) |
| 2023 | [VoxPoser](https://arxiv.org/abs/2307.05973) | **Geometric grounding.** Composes 3D value maps with language-model code and uses a motion planner for execution. | [C: 1,439](https://openalex.org/W4384264726) · [HF: 4](https://huggingface.co/papers/2307.05973) |
| 2023 | [Voyager](https://arxiv.org/abs/2305.16291) | **Skill memory; Minecraft.** Accumulates executable skills through feedback without updating the LLM; a virtual-world precursor to robot skill libraries. | [C: 4,424](https://openalex.org/W4378505261) · [HF: 13](https://huggingface.co/papers/2305.16291) |
| 2022 | [Code as Policies](https://arxiv.org/abs/2209.07753) | **Executable control.** Generates programs composing perception and control APIs, including feedback loops. | [C: 2,733](https://openalex.org/W4383097638) · [HF: 1](https://huggingface.co/papers/2209.07753) |
| 2022 | [Inner Monologue](https://arxiv.org/abs/2207.05608) | **Feedback planning.** Feeds scene descriptions and success feedback back into language planning. | [C: 1,983](https://openalex.org/W4285428875) |
| 2022 | [SayCan: Do As I Can, Not As I Say](https://arxiv.org/abs/2204.01691) | **Skill planning.** Grounds language-level skill selection in learned affordances. | [C: 4,155](https://openalex.org/W4224912544) · [HF: 1](https://huggingface.co/papers/2204.01691) |

## Reading the evidence

- **Task success is protocol-specific.** LIBERO Spatial on 100 initial states, four-suite LIBERO, custom pick-and-place, and 30 real-robot trials measure different things.
- **Training-free refers to a component.** A frozen VLM may depend on pretrained perception, learned skills, or substantial controller engineering.
- **Simulation-only training is distinct from simulation-only evaluation.** Physical Agent and Nagpal's study currently report the latter; several other entries report real-robot transfer.
- **Interface granularity matters.** Semantic skills, geometric motion primitives, native ROS programs, and direct 7D actions expose different problems to the model.
- **Publication status and chronology matter.** Blog releases, LBR reports, preprints, and full conference papers should not be conflated. A first-submission date does not establish priority for components added in a later revision.
